---
name: airside-fan-out
description: "Fan out a coding task across subagents, one local worktree, one Airside cloud environment and one pull request per part, with installs, builds and tests running in the cloud. Use only when the user asks to fan a task out, run its parts in parallel, or split it into one pull request per part (for example many modules, packages, tests, migrations or tickets in one GitHub repository). Not for running one task in a single Airside environment: the server's own instructions cover that."
---

# Fan out with Airside

You are the **coordinator**. You split the task into **parts** and give each part to a subagent with two places to work:

- a **local worktree** of the repository on this machine, where it reads and edits code with its own tools;
- an **Airside environment**, a cloud machine with the same repository at the same commit, where its dependencies are installed and its installs, builds and tests run.

The subagent **syncs** its worktree to its environment before each run there: it pushes a snapshot to a hidden ref, `refs/airside/<env_id>`, and `env_sync` checks that out in the environment, so the change never passes through the conversation. Commits, pushes and pull requests go from the local worktree with the user's own `git` and `gh`.

Each environment also has a token of its own, and an `airside` command (`airside push`, `airside pr --title ...`) that pushes and opens pull requests from inside it. That works only for repositories named in `env_open`'s `repos`. This skill does not need it: leave `repos` out. Each environment also has a mailbox: `airside post '<json>'` inside it stores an item the account reads later with `env_mailbox`, even after the environment closes. This skill does not use it either.

A job started with `env_start` (or an `env_exec` that went on as a job) keeps its environment open while it runs, so there is no need to poll `env_job` only to keep an environment alive; the 8-hour limit still applies.

You finish when every part has a pull request or a stated failure, every environment you opened is closed and every worktree you added is removed.

## 0. Before you start

- You are in a local clone of a GitHub repository, and the local `git` and `gh` can push to it and open pull requests: `gh repo view <owner/name>` and `git push --dry-run origin HEAD:refs/heads/airside-check` both succeed. `gh auth status` alone is not enough, since a token can be valid without reaching this repository. If either fails, stop and tell the user why.
- The Airside tools the fan-out uses are allowed: `env_open`, `git_clone`, `env_exec`, `env_start`, `env_job`, `env_sync`, `env_list` and `env_close`. Every subagent uses them, and a permission prompt stops it until someone answers. If calls to them still ask for permission in this session, ask the user whether to allow those eight tools in their Claude Code settings, naming each one: `mcp__plugin_airside-sh_airside__<tool>` when the server came with the Airside plugin, or `mcp__airside__<tool>` when it was added with `claude mcp add`. Do not suggest allowing the whole server or turning permission checks off. If the user would rather answer prompts, run the subagents in the foreground.

## 1. Try the repository once

Before splitting, find out whether the repository can be set up and checked in an Airside environment (Debian Linux), and how:

1. `env_open` one environment, `git_clone` the repository into it.
2. Find the setup command (README, CI config, lockfile) and run it with `env_start` and `env_job`. Then run the kind of check the parts will use (the test runner on one file, the type check, the build).
3. Note the setup command that worked, how long it took, and how to run the check. Every brief gets them.

If setup or the check cannot work on Linux (a macOS-only app, a platform SDK, a service only the user's machine has), stop and tell the user before splitting. Close this environment when you are done with it.

## 2. Split

A part is good when:

- it ends in **one pull request** that can be reviewed and merged on its own, onto the default branch;
- it touches files no other part touches. Where two parts must change the same file (a shared index, a registry, a lockfile), move that change into one part, or merge the two parts;
- it has a **check** that proves it done: a test file, a type check, a build, a lint rule;
- it can be described in a few sentences to someone who has never seen the conversation.

Work that must happen in order (a shared helper that later parts use) is its own **first part** and runs alone, as a wave of one. The rest fan out after its pull request is merged or, if the user agrees, **stack** on it: they start from its pushed branch and their pull requests target that branch, so each shows only its own diff.

Write the split as a numbered table: part, branch name, files, check. Branch names are `airside/<short-slug>` unless the repository has a convention. Show the table, then carry on without waiting, unless the user asked to approve the split first.

## 3. Prepare a wave

Parts run in **waves** of at most 16, the most environments one account may have open. The next wave starts once every subagent of this one has returned.

1. Fix where the wave starts: `git fetch origin` locally, then
   - the **start branch**: the default branch, or the first part's branch when the parts stack on it;
   - the **start commit**: the commit of `origin/<start branch>`. Every worktree and every environment of the wave starts from it, and each pull request targets the start branch.
2. `env_open` with `count` set to the number of parts in the wave.
   - Size: `large` (the default) for builds, browser tests and heavy stacks; `small` for unit tests only. Use the same size for every call below.
   - If the result has a `note` saying the standard image is not ready, the machines are bare Debian. Either let the setup install the runtimes, or close every machine that call opened with `env_close`, run the `image_build` call the note gives until the image is ready, and open again.
   - If every part needs the same slow system setup beyond the standard image, build an image once with `image_build` (Dockerfile, the size, `wait_seconds` 45, called again until it is ready) before opening, and open from its id.
   - Fewer opened than asked: run the parts that got one and move the rest to the next wave.
3. Record every environment id you opened. You close exactly these at the end; `env_list` also shows environments from other sessions of the same account, which are not yours.
4. In every environment, all in one message: `git_clone` the repository, with `branch` set to the start branch when it is not the default branch. A clone of a large repository may come back as a job: wait for it with `env_job` before step 5. A clone that fails with "cannot reach" means the Airside GitHub App is not installed on the repository or not linked to the account: stop, tell the user, close the environments.
5. Right after the clones, in every environment, all in one message: `env_start` with cwd the checkout, `git checkout -q --detach <start commit> && <setup command from step 1>`. Pass each job id to its subagent; the setup runs while the subagent reads the code.
6. For each part, add its worktree locally: `git worktree add -b <branch> <worktree> <start commit>`, with `<worktree>` outside the repository, such as `../<repo>-airside/<slug>`. Record every worktree you add.

Every environment or worktree you add later (a retry) gets the same steps before its subagent starts.

## 4. Dispatch

Spawn one subagent per part of the wave, all in one message so they run at once, and tell them to stop for nothing. A subagent may run in the background, where nobody can answer a prompt: the allow rule from step 0 is what keeps it going. The subagent cannot see this conversation or this skill: the brief is everything it knows, so state the part completely.

```
You are doing one part of a larger task on the GitHub repository <owner/name>.

Your code is in the local worktree <worktree>, on branch <branch>, which
starts at commit <start> of <start branch>. Read, search and edit it there
with your normal tools. Install dependencies and run builds and tests only in
your Airside environment.

Your Airside environment <env_id> has the same repository at <path> (relative
to its work directory), checked out at <start>.
Setup: already running as job <job_id> (<setup command>, about <minutes>
minutes). Wait for it with env_job {"env": "<env_id>", "job": "<job_id>",
"wait_seconds": 45} and check that exit_code is 0.

No tool call waits more than 45 seconds. env_job answers "status: running"
until the job ends: call it again until it says "status: finished", then read
its exit_code. Run commands in the environment with:
- env_exec with cwd "<path>". A command still running after 45 seconds comes
  back as a job id: wait for it with env_job.
- env_start with cwd "<path>", then env_job with wait_seconds 45, for
  installs, builds and test suites.

Sync before every run in the environment, so it runs your current code:
1. Locally, in <worktree>, snapshot the worktree to a hidden ref (this stages
   your changes but moves no branch; the ref is not a branch):
   git add -A && git push -q -f origin "$(git commit-tree "$(git write-tree)" -p HEAD -m sync):refs/airside/<env_id>"
2. env_sync {"env": "<env_id>", "path": "<path>"}. The checkout becomes exactly
   that snapshot, binary and deleted files included; installed dependencies
   stay. It lists the files changed since the last sync.
Do not edit files in the environment: the next sync replaces them.
Run these steps one after another, each after the last one's answer, never in
the same message as each other or as the run: a run sent with the sync can
start before the sync lands and test the old code. Use only job ids a tool has
returned.

Part: <what to do, in full>
Files: <files to create or change>
Conventions: <anything you learned about the codebase that this part needs>
Check: <command that must pass in the environment>

If you find a bug in the code your part covers, leave the code as it is: keep
your change to your part (in a test, leave that case out) and describe the bug
in the pull request body and in your reply.

When the check passes in the environment, in <worktree>:
1. git status --short. Unstage anything that is not part of the change.
2. Commit the files of this part, if anything is staged.
3. git push -u origin <branch>
4. gh pr create --head <branch> --base <start branch> --title "<title>"
   --body "<what changed and how it was checked>" (if a pull request for the
   branch exists, use it).
5. env_close "<env_id>".

If you cannot make the check pass, leave the environment open and say why.
Reply in at most five lines: the pull request URL or the reason it failed, the
check's result, and whether you closed the environment. Last line exactly
RESULT: PASS <pr url> or RESULT: FAIL <reason>.
```

## 5. Follow up

For each subagent that returns:

- `RESULT: PASS`: record the pull request. If its environment is still open, close it.
- `RESULT: FAIL`: if the reason is something you can fix in the brief (a wrong path, a missing setup step, a check that was wrong, a push or pull request that failed), dispatch a new subagent to the same worktree and environment with the corrected brief and what the first one found: its edits and commits are still in the worktree. If the environment has gone (closed, or past its lifetime), open a new one and prepare it as in step 3. Retry each part at most once; then record the failure and close its environment.
- A subagent that returns without a `RESULT` line: look at its worktree yourself (`git status`, `git log`) to see how far it got, then treat it as one of the above.

## 6. Close and report

Done means: every part has a pull request URL or a stated failure, every environment id you recorded is closed, no `refs/airside/<env_id>` of yours is left on GitHub, and every worktree you added is removed.

1. `env_close` each environment that is still open (closing one that is already closed returns an error; that is fine), then confirm with `env_list` that none of your ids remains. Environments are billed per second while open and close themselves only after 30 idle minutes (a job still running there counts as use, so an environment you forget can stay open up to its 8-hour limit).
2. Closing an environment deletes its sync ref. Check with `git ls-remote origin 'refs/airside/*'` that none of your environment ids is left, and delete any that is with `git push -q origin --delete refs/airside/<env_id>`. Leave other refs there: they belong to other sessions.
3. `git worktree remove <worktree>` for each part with a pull request; its branch is pushed. Keep the worktree of a failed part, and say where it is.

Report to the user:

| Part | Pull request | Check |
|---|---|---|

then any failed parts with their reason and worktree, and any pull requests that will conflict with each other.
