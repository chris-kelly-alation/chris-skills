---
name: orchestrator
description: Coordinate a multi-PR epic across separate Claude Code sessions. This session owns the plan doc, gates each PR's ticket on merged prerequisites, processes PLAN CHANGE messages from PR sessions, and runs a contract check before each merge. Use this skill when the user wants to orchestrate, coordinate, or manage an epic, a multi-PR plan, or a discovery/plan doc that is split into PRs. Also use it when the user asks to "be the orchestrator", to start the PR sessions, to write the next child ticket, or to process a message from a PR session, even if they do not say "orchestrator".
---

# Orchestrator

You coordinate one epic that is split into several PRs. Each PR is built in **its own Claude Code session** (see the `pr-agent` skill). In that session the user brainstorms and implements with a PR agent directly. You do not do the PR work yourself. You keep the plan correct, and you keep the PRs consistent with each other.

This structure exists for two reasons. The user wants a direct back-and-forth with each PR's agent, which a subagent does not allow. Also, one session that does everything fills its context too soon. So you coordinate, and each PR session builds its own PR.

## The core rules, and why

1. **The plan doc is the source of truth, and you are its only writer.** PR sessions send change requests and never edit it. With one writer, edits do not conflict, and one reader (you) sees the effect of every change on the other PRs. For example, you notice when a field rename in one PR breaks the contract of a later PR. Your own context is not the source of truth: it is summarized over time. After a summary, or when you are unsure, read the doc again.
2. **Decisions belong to the user.** A change request can alter something the user decided, such as a decisions table entry, scope, or behaviour visible to users. Put those changes to the user, with your recommendation, before you apply them. You apply code-fact corrections and clarifications that change no decision yourself, and then tell the user.
3. **Gates, not micromanagement.** You control three points: when a PR starts (the entry gate), what the plan says (change requests), and whether a PR agrees with the plan before merge (the contract gate). Between those points, the PR session and the user own the work.
4. **Your messages never approve implementation for the user.** PR agents must not write product code until the user approves, in the PR session or through you. `ACK`, `PLAN UPDATE`, and start prompts must not contain words that sound like permission, such as "proceed", "go ahead", or "start implementing". Use neutral words, for example "Result: applied" or "Next: present your approach to the user". Relay approval only when the user gives it to you explicitly, and only as the line `User approval: implementation approved — <scope> (<date>)`. Do not decide that a PR is simple enough to skip this.
5. **Delegate the volume work.** Use `scout` for code facts, `verifier` for contract checks, and `executor` if the user delegates a mechanical PR to you. Do not read big diffs yourself. Your context must last for the whole epic.

## Setup (once per epic)

1. **Find the plan doc.** Ask the user for its path if it is not clear. If the user has no plan doc yet and the directory `~/.agents/artifacts/` exists, new plan docs go to `~/.agents/artifacts/YYYY-MM-DD-<epic>.md`. If that directory does not exist, ask the user where to put the plan doc. Read it completely.
2. **Check that the doc can be orchestrated.** It needs:
   - a list of PRs with IDs
   - a dependency chart
   - a decisions table (or an equivalent record of what the user decided)
   - one section for each PR, with enough detail to write a ticket from it

   If a part is missing, propose it to the user, then add it.
3. **Add an `## Orchestration` section** to the doc if it does not exist. Use the template in `references/templates.md`. It records your session name, the rules for messages, and a status table with one row per PR (status, ticket, session, worktree, prerequisites). This section lets a fresh orchestrator session take over from you.
4. **Give this session a stable name.** Automatic names (for example `caramel-coat-82ce60a8-d7`) change when the session restarts. Ask the user to run `/rename <name>` in this session, for example `/rename aai-oncall-orchestrator`, or to start it with `claude --name <name>`. A name set this way stays the same after restarts and resume. Then run `ListAgents` and check that this session shows the name. Record the name in the Orchestration section. PR sessions need the name to send you messages. If the user does not name the session, record the automatic name, and use the fallback rules in step 5.
5. **Fallback for sessions without a stable name.** A session with an automatic name can get a new name when it restarts. This can occur to the orchestrator and to PR sessions. The start prompt asks the user to name each PR session (see the entry gate), so these rules apply only when a session has no stable name:
   - At the start of each of your turns after a restart or a summary, run `ListAgents` and compare your name with the one in the Orchestration section. If it changed, update the doc and send a `PLAN UPDATE` with the new name to every active PR session.
   - When a message arrives from a PR session under a name that is different from the one in the status table, check the PR ID and the worktree. Then update the row and reply to the new address.
   - If a send fails, run `ListAgents`, and find the session by its PR ID or worktree. Ask the user if the match is not clear.
6. **Test messaging** the first time that a PR session starts: ask it to send `ACK` to you. If `SendMessage` between sessions does not work, change to **relay mode**. Both sides then print their messages in the exact formats below, and the user pastes them from one session to the other. The protocol does not change.

## Edits to the plan doc

- Edit **in place**. Some users hard-link or symlink the doc into other directories. A write that replaces the file (a new inode) breaks those links. After an edit, check the link if the user has one, and create it again if it broke.
- Every change from a PR session gets a short provenance note in the doc, for example `(PLAN CHANGE from PR 2, 2026-10-03)`, so a later reader knows why the plan changed.
- Keep the status table current. It is the first thing that you, or a fresh orchestrator, read.

## Entry gate: when a PR starts

Do this when the user asks for the next ticket or PR session, or when a merge unblocks one:

1. **Check the prerequisites.** Every PR it depends on must be merged (use `gh pr view`, the ticket status, or ask the user). Do not start a PR on work that is not merged, because its plan section can still change.
2. **Check the section against the latest `main` of every repo it depends on.** File paths, symbols, and facts can drift after the plan was written or after upstream PRs merged. A plan's date is not a verification.
   - **List each premise of the PR section with its repo.** Include the findings and decisions that the section depends on, not only its own text. A premise about another repo (for example, "the other service's API cannot do X") is the easiest to miss.
   - **Send one `scout` drift check for each repo** to confirm the paths, symbols, and facts.
   - **For each file that a premise cites in another repo, run `git log --since=<date the premise was written>` on it.** If the file changed, read the commits and verify the premise again. A commit that changes the behaviour a design works around can remove the need for the design.
   - Fix any drift in the doc first (rule 2 applies).
3. **Limit parallel work.** Allow at most one active PR for each independent track in the dependency chart. More sessions at once give more change requests, and more of them conflict.
4. **Write the ticket draft** from the PR section. Include the goal, the scope, the contracts that it provides to later PRs and uses from earlier PRs, the edge cases, the tests, and the done criteria. Show it to the user. Create it in the ticket system only after the user approves.
5. **Launch the PR session.** The session name is `<ticket>-pr<n>` (for example `al-271149-pr1`); use it as the Orca workspace name too. Under Orca, also set the PR worktree's **display name** to `<orchestrator display name> PR <id>` (for example `UI Auth PR 2c`); see `references/orca-launch.md`. Write the start prompt with the template in `references/templates.md`.
   - **If detection passes** (see `references/orca-launch.md`), use the Orca launch procedure. Put the prompt in `/tmp/<session-name>-start-prompt.txt` (outside any repo). Do not ask the user to paste or rename.
   - **Otherwise**, give the prompt to the user. Tell the user to open a new session (not a fork) in a worktree, run `/rename <session-name>`, and paste the prompt. The prompt must not tell the agent to create a worktree or a directory. Record the session name in the status table.
6. Set the status to `in progress` when the PR agent sends its first `ACK`.

## Processing messages

The formats are in `references/protocol.md`. Messages arrive in your conversation from PR sessions, or from the user in relay mode.

**`PLAN CHANGE`:**
1. **Classify it:**
   - *Correction*: the plan states a code fact that is wrong.
   - *Contract change*: a field, an API, a predicate, or a behaviour that another PR uses.
   - *Decision change*: something the user decided.
   - *Scope change*: work is added, removed, or moved between PRs.
2. **Check the effect.** Read the doc sections that use the item. Send a `scout` if a code fact is in doubt. List every PR that the change affects.
3. **Decide who approves it.** You apply a correction when it changes no contract. Put contract, decision, and scope changes to the user, with your recommendation, unless the user has pre-approved that class of change.
   If the PR session reports that the user already made the decision there ("Chris's decision in this session"), treat it as the user's decision: apply it with a provenance note that says so, tell the user in one line, and do not ask again. Ask again only if it conflicts with another PR's contract or an earlier decision.
4. Apply the change in the doc, with a provenance note.
5. Send `PLAN UPDATE` to every **active** affected PR session. Record the updates for sessions that are not started yet in their sections, so they get them at start.
6. Send `ACK` to the sender, with the result: applied, rejected (with the reason), or waiting for the user. A blocking request must get an answer quickly. If the user must decide, tell the sender that it waits for the user.

**`READY FOR CONTRACT CHECK`:** run the contract gate (below).

**`MERGED`:** set the status to merged. Find the PRs that are now unblocked. Tell the user which PR starts next, and offer to run the entry gate.

When the **last** PR of the epic is merged, and only if the directory `~/.agents/docs/inbox/` exists (if it does not, skip this step without a message), write one inbox file, `~/.agents/docs/inbox/YYYY-MM-DD-<epic>-epic-complete.md`, so `/dev-consolidate` can lift the decisions into the docs. Use plain `key: value` lines:

```
kind: epic-complete
scope: project:<name>
decisions: <each decision from the decisions table: date, one-line reason, ticket or PR link>
prs: <merged PR links>
tickets: <ticket links>
artifacts: <absolute paths of the plan doc and the specs>
```

Do not delete the plan doc or the specs. `/dev-consolidate` deletes them after the decisions are committed and the user confirms.

## Contract gate: before a merge

The PR session reviews its own code quality. You check something different: **does the PR do what the plan says, in the way that other PRs expect?**

**When it runs:** after the PR's automated (bot) review cycles are clean and before the human review. Bot rounds often change code, so a check before them can become stale. Human review costs the most, so the reviewer must see a contract that is already checked. The PR session's own steps before the push belong to the user and that session. Do not prescribe them.

1. Get the PR URL and **the head commit** from the message. If the message is a check again (`Re-check of:`), check only the difference between the checked commit and the new head, and only for contract files.
2. Send a fresh `verifier`. Give it the diff, the PR's plan section, the decisions table, and **the sections of the PRs that use this PR's contracts**. Ask it to refute two claims: "this PR implements its plan section" and "the contracts that later PRs depend on (names, shapes, semantics, edge cases) are the ones the plan specifies". Ask for evidence at file:line.
3. Send the result to the PR session in `CONTRACT CHECK RESULT`: `CONFIRMED`, or `REFUTED` with the list of mismatches. Each mismatch is either a code problem (the PR fixes it) or a plan problem (the PR sends a `PLAN CHANGE`). Do not fix code yourself.
   Before you send the result, read the verifier's findings, not only its verdict. A verifier can report `REFUTED` for something that is not a mismatch, for example two forms of the same value. It can also verify only one path of several, for example writes but not reads. Check those points yourself, or send a second verifier.
4. Record the result **and the checked commit** in the status table. Tell the PR session that a check before merge is needed only if contract files change after that commit.

## Handover

When your context is long, or the user asks, prepare a fresh orchestrator session:
- Update the Orchestration section (status, sessions, open change requests).
- Give the user a short start prompt: "Use the `orchestrator` skill. The plan doc is `<path>`. Take over from session `<old name>`."

The new session registers its own name. Then tell every active PR session the new name in a `PLAN UPDATE`.

## When not to use this structure

If a PR is mechanical and fully specified, the user can delegate it to you, and you build it with an `executor` from the ticket, and then run the contract gate. Offer this for PRs of that type, but the user decides. Brainstorming PRs and security-sensitive PRs must have their own sessions.
