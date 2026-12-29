---
name: pr-flow
description: End-to-end pull-request workflow. Creates a PR with a Conventional-Commits title and a structured body, waits for CI with `gh event listen`, fixes failures, requests a GitHub Copilot review, addresses review comments (commits fixes, posts inline replies, resolves threads), and re-requests Copilot review until further rounds stop finding anything that matters. Use this whenever the user asks to "submit", "open a PR", "ship", "create and merge", or otherwise drive a change through review.
license: MIT
metadata:
  audience: maintainers
  workflow: github
---

# pr-flow

Take the current branch from commits to a PR that is ready to merge: CI is
green on the head commit, no Copilot thread is unresolved, and another Copilot
review is not likely to find anything that matters. Then hand back to the user.

If the working tree is dirty or you are on the default branch, ask the user
what to do before you open anything.

## Open the PR

The repo's own conventions come first: its contributor and agent docs, PR
template, commitlint config and recent history. Without other guidance:

- **Title**: Conventional Commits, for the net change in the branch. Squash
  merges often use it as the commit subject.
- **Body**: Summary (why, and the effect on users), Changes, Verification
  (what you ran and the result), and Notes for follow-ups or breaking changes.
  Leave out sections that have nothing to say. Link related issues.

## Wait for events, do not poll

`gh event listen` blocks until something happens on the PR, then exits:

```bash
gh event listen --resource "$PR_URL" --timeout 30m \
  --event com.github.pull_request.check_suite.status.changed.v1,com.github.pull_request.review.submitted.v1,com.github.pull_request.state.changed.v1
```

`gh event listen --help` lists the other event types. These points are easy to
get wrong:

- **Attach first, then read.** Past events are not replayed. Start the listener
  in the background, wait for `Listening for events` on stderr, and only then
  read the PR state. If you read first, you can miss the event and wait for
  nothing. Do this each time you start the listener again.
- **An event is only a cue.** It says that something changed, not that you are
  done. Each check suite sends its own event, and a review can come from
  anyone. Read the checks or reviews after each event, and listen again if work
  is still pending.
- **Use the default one-shot mode if a background command wakes you when it
  exits.** With `--follow` the command does not exit, so it never wakes you.
- **Exit code 8 is a timeout.** Read the state once before you decide what to
  do. Some external checks report as commit statuses and send no check suite
  event.

The command needs gh 2.105.0 or later, github.com, and an account with access
to the Event Streams preview. If it is not available, tell the user once, then
use `gh pr checks --watch` for CI and infrequent reads for reviews.

## Get CI green

Read the logs of each failed check and fix the cause. Rerun a job without a
change only when the failure is clearly flaky or caused by infrastructure. If
a check needs a secret or permission that you do not have, or repeated fixes do
not clear the same failure, stop and ask the user.

## Work through the Copilot review

Request a review, or request one again after fixes, with:

```bash
gh pr edit "$PR_URL" --add-reviewer "@copilot"
```

Do not use the REST `requested_reviewers` endpoint for this. It silently does
nothing after Copilot has reviewed the PR once.

Copilot behaves differently from a human reviewer:

- It submits its reviews as `COMMENTED`, even when the text recommends
  approval. Do not wait for `APPROVED`. Judge by the unresolved threads.
- Its login changes with the API: `copilot-pull-request-reviewer[bot]` on REST
  reviews, `Copilot` on REST inline comments, and
  `copilot-pull-request-reviewer` in GraphQL. A filter that uses the wrong one
  returns nothing, which looks the same as a clean review.

Thread state is available only in GraphQL: read `reviewThreads` on the pull
request, reply with `addPullRequestReviewThreadReply`, and close with
`resolveReviewThread`.

Judge each finding on its merits. Fix it if it is right. If it is wrong, say
why, with evidence. If it is valid but out of scope, open a follow-up issue and
link it. Reply before you resolve, so that the reasoning stays on the record,
and make sure a fix is pushed before you say that it is. Leave a thread open if
it needs an answer from a person.

After you push fixes, get CI green again and decide if another review is worth
it. Copilot nearly always finds something, so a review with no findings is not
the goal. As the rounds go on, its findings usually become more niche: unlikely
edge cases, wording, style preferences, or comments on code that only exists
because of an earlier review fix. When a round has only findings like these,
deal with them, but do not request another review. Hand back, recommend that the
user stops here, and say why, so that they can ask for one more round if they
disagree.

Judge this by the effect of the findings, not by the round number. Request
another review if the last round found a real problem, such as a bug, a security
issue or data loss, or if your fixes changed behaviour in a way that nobody has
reviewed.

If Copilot repeats a finding that you have already dealt with, or still finds
real problems after about five rounds, stop and ask the user.

## Boundaries

- Do not merge unless the user asked for it. If they asked to merge on green or
  to skip the Copilot review, do that instead of the full loop.
- Add new commits to the PR branch. Do not amend pushed commits or force-push
  unless the user asks, because this breaks review history and other checkouts.
- Do not bypass branch protection or hooks (`--admin`, `--no-verify`).

## Hand back

Report the PR URL, the head commit, the CI status, what Copilot raised and how
you handled it, and anything that is still open. If the head commit has changes
that Copilot has not reviewed, say so.
