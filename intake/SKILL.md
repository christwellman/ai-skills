---
name: intake
description: Turn pasted request text into a parent GitHub issue, clarify it until agent-ready, then publish tracer-bullet child issues labeled ready-for-agent.
disable-model-invocation: true
---

# intake

The user pastes request text: an email, a Webex message, meeting notes or their own idea. Turn it into a parent issue that holds the original text, then a set of child issues that an agent can build without questions. Stop at publish. Building is a separate decision the user makes later.

The user is the requester's proxy. Interview the user. Collect what only the requester can answer.

**Resume:** if the user passes an issue number (`/intake #123`), read that parent's body. Find the first unfinished step from its sections and labels. Continue from there. A pasted reply from the requester goes into **Decisions**, and its questions leave **Open questions**.

## 1. Triage

1. **Repo.** Use the repo the user names. Otherwise use the current working repo. If neither is clear, ask.
2. **Repo rules.** Read the repo's `CLAUDE.md` or `AGENTS.md`. Its issue conventions (labels, specs, priority scheme) override this skill.
3. **Request count.** If the text holds more than one unrelated request, list them and propose one parent per request. Continue only after the user picks.
4. **Duplicates.** Search open and closed issues for the same ask. Show matches. If one covers the request, ask whether to update it instead.

Done when: the repo is fixed, the request is one request, and the user has seen any duplicates.

## 2. Capture

Redact the pasted text:

| Keep | Remove (replace with `[REDACTED: type]`) |
|---|---|
| Body text, internal Cisco names | Secrets, credentials, tokens |
| Source, from, date, subject (when present) | Phone numbers, signature blocks |
| | External customer contact details |

Mark missing metadata as `unknown` or `[DATE?]`. Never infer it.

If redaction removed anything, show the redacted text in chat and wait for "go". If it removed nothing, create the parent at once.

Create the parent with title = short imperative summary of the ask. Use the body template below. Label it `needs-clarification` (see [REFERENCE.md](REFERENCE.md) to check and create labels). Report the number and URL.

Keep the body in a local scratch file. Every later edit changes only the sections below **Original request** and republishes the file with `--body-file`. The original request block stays byte-for-byte as first posted.

```markdown
## Original request
> **Source:** <email | Webex | meeting notes | own idea | unknown>
> **From:** <name or unknown> · **Date:** <date or [DATE?]> · **Subject:** <if any>
>
> <redacted text, verbatim>

## Summary
<2-3 plain sentences: the problem, who benefits.>

## Decisions
- <decision> (<who decided>)

## Open questions
- [ ] <question> — **requester-only** | user

## Acceptance criteria
- [ ] <observable pass/fail condition>

## Out of scope
- <item>

## Related
- #<n> <why related>
```

## 3. Clarify

Read the repo context first: README, glossary, ADRs, docs, related code, related issues. Use the project's vocabulary. Skip any question the text or code already answers.

Ask in batches of 5 or fewer, most blocking first. Give a recommended default for each question, so the user can reply "default".

Probe these areas:

| Area | Probe |
|---|---|
| Goal | The problem and who benefits |
| Scope | Users, and what is out of scope |
| Behavior | Happy path, edge cases, errors, permissions |
| Data | Inputs, outputs, systems, access |
| Acceptance | Observable pass/fail conditions |
| Constraints | Deadline, performance, security, compliance |
| Stakeholders | Who approves, who to contact |
| Risks | Assumptions to confirm with the requester |

Tag a question **requester-only** when the user cannot answer it. After each batch, update **Summary**, **Decisions**, **Open questions** and **Acceptance criteria** on the parent.

Done when (**agent-ready**): every acceptance criterion is pass/fail, scope and out-of-scope are written, and every open question is requester-only.

## 4. Follow up

If requester-only questions remain:

1. Ask the user which channel: Outlook or Webex.
2. Draft the message in the user's Drafting Voice. Outlook: create a reply draft, or a new draft, with the Microsoft 365 tools. Webex: put the text in chat for the user to paste. Never send.
3. Stop. The parent stays `needs-clarification`. Tell the user to run `/intake #<n>` with the reply pasted in.

If none remain, go to step 5.

## 5. Break down

**Size check.** If one agent can build the whole request in one fresh context, propose a single child issue and skip to the approval below.

Otherwise, draft **tracer bullets**:

- Each slice is a narrow, complete path through every layer the request touches. A horizontal layer is not a slice.
- Each slice is demoable or verifiable alone.
- Each slice fits in one fresh context window.
- Prefactoring comes first: make the change easy, then make the easy change.
- For a wide mechanical refactor: expand, migrate in batches, contract.
- Each slice lists its blockers.

Present a numbered list: **Title**, **Blocked by**, **Delivers**. Ask:

- Is the granularity right?
- Are the blocking edges right?
- Should any slice merge or split?

Iterate until the user approves. Publish nothing before approval.

## 6. Publish

Create children in dependency order, blockers first. For each child:

1. Create the issue with the child template below and label `ready-for-agent`.
2. Link it as a sub-issue of the parent.
3. Link each blocker as blocked-by.

[REFERENCE.md](REFERENCE.md) has the commands, and the text fallback for hosts without native links.

```markdown
**Parent:** #<n> <parent title>

## What to build
<End-to-end behavior from the user's point of view.>

## Acceptance criteria
- [ ] <pass/fail condition>

## Blocked by
- #<n> | None (can start immediately)

## Source
Derived from the request in #<parent>.
```

Write behavior, not file paths or code. Exception: a decision-rich snippet that prose cannot express, such as a schema or state machine.

Then update the parent:

1. Remove `needs-clarification`.
2. Post a comment: the children, and the order to work them.
3. Report the parent URL and each child number to the user.

The parent stays open. It closes when its children are done.
