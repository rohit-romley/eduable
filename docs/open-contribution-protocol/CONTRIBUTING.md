<div align="center">

# Open Contribution Protocol

_How participating schools propose, build, and merge changes to Eduable_

---

**A shared platform deserves a shared process.**
This document defines how any participating school can propose, build, and contribute changes to Eduable — fairly, transparently, and with clear rules that protect everyone.

</div>

---

## Table of Contents

1. [📖 What This Protocol Is](#1-what-this-protocol-is)
2. [📚 Key Terms](#2-key-terms)
3. [🤝 Our Collaboration Principles](#3-our-collaboration-principles)
4. [👥 Who Can Contribute](#4-who-can-contribute)
5. [💡 How to Propose a Change](#5-how-to-propose-a-change)
6. [✅ How Proposals Get Approved](#6-how-proposals-get-approved)
7. [🔨 How to Build Your Change](#7-how-to-build-your-change)
8. [📬 How to Submit Your Changes for Review](#8-how-to-submit-your-changes-for-review)
9. [👁️ How Review and Approval Works](#9-how-review-and-approval-works)
10. [🧪 Testing Requirements](#10-testing-requirements)
11. [⚠️ What Happens When Changes Could Break Things](#11-what-happens-when-changes-could-break-things)
12. [🙋 Getting Help](#12-getting-help)

---

## 1. 📖 What This Protocol Is

Eduable is a shared platform built for and with its participating schools. Because multiple schools use the same platform, any change one school makes can affect everyone else. This document defines how that process works — fairly, transparently, and with clear rules that protect all participants.

Think of it like a shared office building. Any tenant can propose improvements to the building, but there is a process for approval, and the building manager has final say to ensure changes benefit everyone and don't damage anything in the process.

The protocol is intentionally:

- **Open** — every proposal is visible to all participating schools, not just the one who raised it
- **Structured** — the right level of process for the right size of change (a small repair does not need the same paperwork as a structural renovation)
- **Fair** — all schools have equal ability to propose and show support; final decisions rest with the Eduable core team to protect the integrity of the shared platform
- **Tech-stack agnostic** — this protocol is independent of any specific technology used by the platform at any given time; it will remain valid even if the underlying tools change

> [!TIP]
> If you are a school representative reading this for the first time, the most important sections are [5 — How to Propose a Change](#5-how-to-propose-a-change) and [6 — How Proposals Get Approved](#6-how-proposals-get-approved).

---

## 2. 📚 Key Terms

This section defines the technical terms used throughout this document in plain language. You do not need a technical background to understand this protocol — but familiarity with these terms will help.

| Term | Plain English Meaning |
|---|---|
| **Repository (Repo)** | The central location on GitHub where all of the platform's code lives. Think of it as the master copy of the platform. |
| **Branch** | A private working copy of the codebase where a developer makes their changes safely, without affecting the live platform or anyone else's work. |
| **Issue** | A formal record on GitHub describing either a bug or a feature request. Every proposed change starts as an issue. |
| **Pull Request (PR)** | A formal request to incorporate a developer's changes from their working copy into the main codebase. Think of it as submitting a document for review and sign-off before it becomes official. |
| **Merge** | The act of officially accepting approved changes into the main codebase, making them live for all schools. |
| **CI (Continuous Integration)** | An automated system that runs a series of checks on submitted code — catching errors before a human reviewer even looks at it. |
| **RFC (Request for Comments)** | A written proposal document used for significant changes that affect how the platform is fundamentally built. It invites feedback from all schools before any work begins. |
| **Main branch** | The authoritative, production-ready version of the codebase. Only approved, tested changes reach this branch. |
| **Review** | The process by which an Eduable team member reads submitted code, checks it for quality and correctness, and either approves or requests changes. |
| **Version / Release** | A numbered snapshot of the platform (e.g. version 2.1.0). Version numbers communicate whether a release includes new features, bug fixes, or breaking changes. |

---

## 3. 🤝 Our Collaboration Principles

These are the values that guide how schools and the Eduable team work together. They apply to everyone — regardless of technical role or seniority.

### How Decision Authority Works

Every school has an equal voice. The Eduable team has final say. This is not a hierarchy of importance — it is a structure that ensures the shared platform stays coherent, secure, and beneficial to all.

```mermaid
flowchart TD
    A([Participating Schools]) --> B[Propose ideas\nReport problems\nUpvote priorities\nLeave feedback on RFCs]
    B --> C([Eduable Core Team])
    C --> D[Reviews proposals\nWeighs community input\nMakes final decisions\nMerges approved changes]
    D --> E([Platform — shared by all schools])

    style A fill:#cce5ff,stroke:#004085,color:#000
    style B fill:#f8f9fa,stroke:#6c757d,color:#000
    style C fill:#fff3cd,stroke:#856404,color:#000
    style D fill:#f8f9fa,stroke:#6c757d,color:#000
    style E fill:#d4edda,stroke:#28a745,color:#000
```

---

**Build for the many, not the one.**
Changes that benefit a single school at the expense of others will not be approved. Every proposal should solve a problem shared across the community, or at least not create a problem for anyone else.

**Propose before you build.**
No development work should begin until a proposal has been reviewed and approved. This protects schools from investing time and effort into work that may not be accepted — and protects the platform from unsolicited changes.

The diagram below shows why this rule exists. Without it, a school can spend weeks building something only to have it rejected. With it, the outcome is predictable for everyone.

```mermaid
flowchart LR
    subgraph without ["❌ Without this rule"]
        direction LR
        W1([School builds]) --> W2([Submits for review])
        W2 --> W3([Rejected — misaligned\nor not approved])
        W3 --> W4([Wasted effort\nfor everyone])
    end

    subgraph with ["✅ With this rule"]
        direction LR
        P1([School proposes]) --> P2([Eduable approves])
        P2 --> P3([School builds])
        P3 --> P4([Reviewed and merged\ninto the platform])
    end

    style W1 fill:#cce5ff,stroke:#004085,color:#000
    style W2 fill:#cce5ff,stroke:#004085,color:#000
    style W3 fill:#f8d7da,stroke:#721c24,color:#000
    style W4 fill:#f8d7da,stroke:#721c24,color:#000
    style P1 fill:#cce5ff,stroke:#004085,color:#000
    style P2 fill:#fff3cd,stroke:#856404,color:#000
    style P3 fill:#cce5ff,stroke:#004085,color:#000
    style P4 fill:#d4edda,stroke:#28a745,color:#000
```

**Transparency over speed.**
All proposals, discussions, and decisions happen in the open on GitHub so every school can follow along, learn from past decisions, and trust the process.

**Respect the process.**
The Eduable core team holds final approval on all changes. This is not a democracy — it is a guided collaboration. School voices are heard and weighed seriously, but the final decision belongs to Eduable to ensure the platform remains coherent, secure, and beneficial to all.

**Leave things better than you found them.**
Every contribution is an opportunity to improve documentation, testing, or clarity — not just deliver the specific change requested.

---

## 4. 👥 Who Can Contribute

Any participating school can contribute to the Eduable platform. However, to maintain quality and accountability, contributions must come through **registered technical contacts** — the designated developers or technical staff at your school who have been formally registered with Eduable.

**Why registration?**
The platform is shared infrastructure. Knowing who is making changes — and ensuring they are affiliated with a participating school — is a basic quality and security requirement.

**How to register:**
Contact the Eduable team directly to register your school's technical contacts. Registration details will be provided when your school joins the programme. You will need to provide:

- Full name
- GitHub username (the account they will use to submit changes)
- School name
- Role / title

> [!NOTE]
> Accounts that are not registered will be asked to complete registration before any contribution can proceed.

---

## 5. 💡 How to Propose a Change

Not all changes are equal in scope or risk. A small bug fix does not require the same process as a proposal to redesign how the platform stores data. This protocol uses three tracks to match the right level of process to the right size of change.

Use the diagram below to identify which track applies to your situation before opening anything on GitHub.

```mermaid
flowchart TD
    A([I want to contribute]) --> B{What type of change?}
    B --> C[Something is broken]
    B --> D[I want a new feature or improvement]
    B --> E[I want to change how the platform is fundamentally built]
    B --> F[I found a security issue]

    C --> G[Track 1 — Bug Report\nLog the problem on GitHub]
    D --> H[Track 2 — Feature Request\nPropose the idea on GitHub]
    E --> I[Track 3 — RFC\nSubmit a written proposal for community review]
    F --> J[Security — Private\nReport confidentially via\nGitHub Private Reporting]

    style A fill:#cce5ff,stroke:#004085,color:#000
    style B fill:#f8f9fa,stroke:#6c757d,color:#000
    style C fill:#f8f9fa,stroke:#6c757d,color:#000
    style D fill:#f8f9fa,stroke:#6c757d,color:#000
    style E fill:#f8f9fa,stroke:#6c757d,color:#000
    style F fill:#f8f9fa,stroke:#6c757d,color:#000
    style G fill:#d4edda,stroke:#28a745,color:#000
    style H fill:#cce5ff,stroke:#004085,color:#000
    style I fill:#fff3cd,stroke:#856404,color:#000
    style J fill:#f8d7da,stroke:#721c24,color:#000
```

---

### 5.1 🐛 Reporting a Bug (Track 1)

**In plain terms:** Something in the platform is not working as it should. You have found and can describe the problem.

Open a GitHub Issue using the **Bug Report** template. Include:

- A clear description of the problem
- Steps to reproduce it
- What you expected to happen versus what actually happened
- Any relevant screenshots or logs

> [!NOTE]
> One issue per bug. Do not bundle multiple bugs into a single report.

---

### 5.2 ✨ Requesting a Feature (Track 2)

**In plain terms:** You have an idea for something new or improved that would benefit your school — and likely other schools too. You want to propose it for consideration.

Open a GitHub Issue using the **Feature Request** template. Include:

- **Problem statement** — what problem does this solve?
- **Who benefits** — which schools or user types would benefit?
- **Proposed solution** — your suggested approach (this does not need to be technical)
- **Alternatives considered** — what else did you think about?

Other schools can 👍 your issue to signal interest. The Eduable team reviews upvote counts during the monthly backlog review and uses them as one input into prioritisation.

> [!IMPORTANT]
> Do not begin any development work until the issue has been labelled `approved` by the Eduable team.

---

### 5.3 🏗️ Proposing a Fundamental Change (Track 3 — RFC)

**In plain terms:** You want to change something significant about how the platform is architected or built — not just add a feature, but change the foundations. This requires a written proposal that all schools can read and comment on before any work begins.

RFC stands for **Request for Comments**. It is a structured written document that describes the proposed change in enough detail for others to evaluate it thoughtfully. The RFC is submitted as a proposed addition to the repository and remains open for community feedback for two weeks before Eduable makes a decision.

The Eduable team will provide the RFC template and submission instructions when the repository is set up. The RFC document covers:

- **Summary** — a one-paragraph overview of the change
- **Motivation** — why is this change needed?
- **Detailed Design** — how will it work?
- **Drawbacks** — what are the downsides or risks?
- **Alternatives Considered** — what other approaches were evaluated?
- **Unresolved Questions** — what is still unknown or undecided?

The RFC opens a **2-week comment period** during which any school can leave feedback. The Eduable team makes the final decision after the comment period closes.

> [!IMPORTANT]
> No development work may begin until the RFC has been formally approved by the Eduable team.

---

### 5.4 🔐 Reporting a Security Vulnerability

**In plain terms:** You have found something in the platform that could be exploited maliciously — a gap that could expose data or allow unauthorised access. This must never be reported publicly.

> [!CAUTION]
> Do not open a public issue for security vulnerabilities under any circumstances.

Use GitHub's [Private Vulnerability Reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability) feature on the repository. This sends your report directly and confidentially to the Eduable team. They will acknowledge it promptly, fix it privately, and coordinate a public disclosure after the fix is in place.

Security reporters will be credited in the release notes unless they prefer to remain anonymous.

---

## 6. ✅ How Proposals Get Approved

Once a proposal is submitted, here is what happens at each stage. The diagrams below show the full journey from proposal to live change for each track.

### 6.1 Track 1 — 🐛 Bug Fix Journey

A bug is reported, reviewed by Eduable, fixed by the contributing school, and merged after passing automated checks and one reviewer approval.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#cce5ff', 'actorBorder': '#004085', 'actorTextColor': '#000000', 'activationBkgColor': '#fff3cd', 'activationBorderColor': '#856404'}}}%%
sequenceDiagram
    participant School
    participant GitHub
    participant Eduable

    School->>GitHub: Logs bug report as an Issue
    activate Eduable
    Eduable->>GitHub: Reviews and triages
    Eduable->>GitHub: Marks issue as approved or needs discussion
    deactivate Eduable
    School->>GitHub: Builds the fix in an isolated working copy
    School->>GitHub: Submits fix for review (Pull Request)
    GitHub->>GitHub: Automated checks run (tests, quality, security)
    activate Eduable
    Eduable->>GitHub: 1 reviewer approves
    Eduable->>GitHub: Fix is merged and goes live
    deactivate Eduable
```

---

### 6.2 Track 2 — ✨ Feature Request Journey

A feature is proposed, upvoted by the community, reviewed by Eduable in the monthly backlog, built by the contributing school, and merged after automated checks and two reviewer approvals.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#cce5ff', 'actorBorder': '#004085', 'actorTextColor': '#000000', 'activationBkgColor': '#fff3cd', 'activationBorderColor': '#856404'}}}%%
sequenceDiagram
    participant School
    participant Community
    participant GitHub
    participant Eduable

    School->>GitHub: Submits Feature Request as an Issue
    Community->>GitHub: Other schools show support with 👍
    activate Eduable
    Eduable->>GitHub: Monthly backlog review — weighs upvotes and strategy
    Eduable->>GitHub: Marks as approved and adds to roadmap
    deactivate Eduable
    School->>GitHub: Builds the feature in an isolated working copy
    School->>GitHub: Submits changes for review (Pull Request)
    GitHub->>GitHub: Automated checks run (tests, quality, security)
    activate Eduable
    Eduable->>GitHub: 2 reviewers approve
    Eduable->>GitHub: Feature is merged and goes live
    deactivate Eduable
```

---

### 6.3 Track 3 — 🏗️ Architectural Change Journey

An RFC is submitted, discussed by the community for two weeks, approved by Eduable, built by the contributing school, and merged after automated checks and two senior reviewer approvals.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#cce5ff', 'actorBorder': '#004085', 'actorTextColor': '#000000', 'activationBkgColor': '#fff3cd', 'activationBorderColor': '#856404'}}}%%
sequenceDiagram
    participant School
    participant Community
    participant GitHub
    participant Eduable

    School->>GitHub: Submits RFC document as a proposal
    Community->>GitHub: 2-week open comment period begins
    Community->>GitHub: Schools leave feedback and questions
    activate Eduable
    Eduable->>GitHub: Responds to comments and makes final call
    Eduable->>GitHub: Approves or closes the RFC
    deactivate Eduable
    School->>GitHub: Builds the implementation in an isolated working copy
    School->>GitHub: Submits changes for review (Pull Request)
    GitHub->>GitHub: Automated checks run (tests, quality, security)
    activate Eduable
    Eduable->>GitHub: 2 reviewers approve (including 1 senior reviewer)
    Eduable->>GitHub: Changes are merged and go live
    deactivate Eduable
```

---

### 6.4 How Eduable Makes Decisions

The Eduable team is committed to responding to every proposal. Nothing will be silently ignored.

What you can always expect:

- Every proposal will receive a response — approved, declined, or flagged for discussion
- Security reports will be treated as the highest priority
- The monthly backlog review for feature requests happens on a regular, published cadence communicated to all schools
- Decisions will include a reason, especially if a proposal is declined

**Community upvoting:** Schools can signal priority by reacting to Feature Request issues with 👍. Upvote counts are one input into the monthly backlog review — they do not guarantee approval. The Eduable team weighs upvotes alongside platform strategy, technical feasibility, and cross-school benefit.

---

## 7. 🔨 How to Build Your Change

This section is primarily for the developers doing the technical work. It covers what to do — and how to do it — once a proposal has been approved.

### 7.1 Before Writing Any Code

> [!IMPORTANT]
> The golden rule: no development work begins until a proposal is approved. Submitting changes for an unapproved proposal will result in the submission being closed. This rule protects contributors from wasted effort as much as it protects the platform.

Confirm the following before starting:

- [ ] An Issue or RFC exists for this change
- [ ] The Issue or RFC has been labelled `approved` by the Eduable team
- [ ] You are a registered contributor

---

### 7.2 🌿 Working in Isolation (Branch Naming)

All development work happens in an isolated working copy of the codebase called a **branch**. This means your changes cannot affect the live platform or anyone else's work until they are reviewed and approved.

Name your branch using these conventions so it is clear what it relates to:

<details>
<summary>View branch naming conventions</summary>

| Change Type | Format | Example |
|---|---|---|
| Bug fix | `fix/issue-{number}` | `fix/issue-42` |
| Feature | `feature/issue-{number}-short-description` | `feature/issue-87-bulk-enrolment` |
| RFC Implementation | `rfc/XXXX-short-description` | `rfc/0003-new-pricing-model` |

Branch names should be lowercase, hyphen-separated, and always reference the originating issue number.

</details>

---

### 7.3 🏷️ Labelling Your Work (Commit Messages)

As you make changes, each saved checkpoint (called a **commit**) should have a short, descriptive label so reviewers and future developers can understand the history of changes at a glance.

Follow the [Conventional Commits](https://www.conventionalcommits.org/) standard:

```
<type>: <short description>

[optional body explaining the why]

[optional footer referencing the issue]
```

<details>
<summary>View commit types and an example</summary>

**Types:**

| Type | When to use |
|---|---|
| `fix` | A bug fix |
| `feat` | A new feature |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `refactor` | Code change that is neither a fix nor a feature |
| `chore` | Build process, dependency updates |

**Example:**

```
feat: add bulk student enrolment to booking flow

Allows agents to enrol multiple students in a single session.
Closes #87
```

</details>

---

## 8. 📬 How to Submit Your Changes for Review

Once development is complete, the contributor submits their changes via a **Pull Request (PR)** — a formal request for the Eduable team to review and approve the work before it becomes part of the live platform.

### 8.1 The Journey of a Submission

```mermaid
stateDiagram-v2
    [*] --> Draft: Development begins
    Draft --> ReadyForReview: Submitted for review
    ReadyForReview --> ChangesRequested: Reviewer requests improvements
    ChangesRequested --> ReadyForReview: Improvements made and resubmitted
    ReadyForReview --> Approved: All reviewers sign off
    Approved --> Merged: Eduable makes it live
    Merged --> [*]
    ReadyForReview --> Closed: Does not meet standards
    Closed --> [*]

    classDef school fill:#cce5ff,stroke:#004085,color:#000
    classDef eduable fill:#fff3cd,stroke:#856404,color:#000
    classDef success fill:#d4edda,stroke:#28a745,color:#000
    classDef error fill:#f8d7da,stroke:#721c24,color:#000
    classDef neutral fill:#f8f9fa,stroke:#6c757d,color:#000

    class Draft school
    class ReadyForReview neutral
    class ChangesRequested school
    class Approved eduable
    class Merged success
    class Closed error
```

---

### 8.2 ✅ Submission Checklist

Every submission must satisfy the following before it will be reviewed. This checklist protects reviewers' time and ensures contributions are complete.

<details>
<summary>View the full submission checklist</summary>

- [ ] Title clearly describes the change
- [ ] Description explains what changed and why
- [ ] Linked to the approved Issue or RFC that authorised this work
- [ ] All automated checks pass (tests, code quality, type safety)
- [ ] New logic is covered by tests
- [ ] No existing tests are broken
- [ ] Documentation updated where relevant
- [ ] "What Changed" summary included in the description (see Section 8.4)
- [ ] No hardcoded secrets, credentials, or environment-specific values

</details>

> [!WARNING]
> Submissions that do not satisfy the checklist will be sent back without a full review. Complete the checklist before requesting review.

---

### 8.3 🧪 Test Requirements

All submissions must include tests for any new logic introduced. See [Section 10 — Testing Requirements](#10-testing-requirements) for full details.

> [!WARNING]
> Submissions that introduce untested code will not be approved.

---

### 8.4 📝 Documenting Your Change

**Documentation:** If your change affects any documented behaviour — guides, configuration instructions, or inline documentation — update that documentation as part of the same submission.

**What Changed summary:** Include a short plain-English summary under a "What Changed" heading in the PR description. This is used by the Eduable team to compile release notes and communicate changes to all schools.

```markdown
## What Changed
- Added bulk student enrolment to the booking flow
- Fixed incorrect fee calculation for multi-week courses
```

---

## 9. 👁️ How Review and Approval Works

The Eduable team reviews every submission before it goes live. This section explains what happens during review and what is expected of contributors.

### 9.1 Who Does What

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#cce5ff', 'actorBorder': '#004085', 'actorTextColor': '#000000', 'activationBkgColor': '#fff3cd', 'activationBorderColor': '#856404'}}}%%
sequenceDiagram
    participant Contributor as Contributor (School Developer)
    participant Reviewer as Reviewer (Eduable Team)

    Contributor->>Reviewer: Submits completed changes for review
    activate Reviewer
    Reviewer->>Contributor: Reviews the submission
    Reviewer->>Contributor: Requests improvements (if needed)
    deactivate Reviewer
    Contributor->>Reviewer: Makes improvements and resubmits
    activate Reviewer
    Reviewer->>Contributor: Approves the submission
    Reviewer->>Reviewer: Makes the changes live
    Reviewer->>Contributor: Working copy is cleaned up automatically
    deactivate Reviewer
```

---

### 9.2 What Reviewers Look For

Reviewers evaluate submissions against the following criteria:

- **Correctness** — does the code do what the description says it does?
- **Tests** — are new behaviours covered? Do all tests pass?
- **Impact on others** — does this change affect other schools' workflows?
- **Security** — does this introduce any gaps that could expose data or allow unauthorised access?
- **Code quality** — is the code readable, maintainable, and consistent with existing patterns?
- **Scope** — does the submission stay focused on the approved proposal, or does it introduce unrelated changes?

---

### 9.3 Responding to Review Feedback

When a reviewer requests improvements:

1. Read each comment carefully and reply to it directly — explain what you did or why you disagree
2. Make your improvements and push them to the same working copy
3. Re-request review once all feedback has been addressed
4. Do not overwrite the history of a working copy that is under review

If you disagree with reviewer feedback, explain your reasoning clearly in the comment. The Eduable team will make a final call. Disagreements are normal and welcome — they improve the outcome.

---

### 9.4 Who Can Approve and Merge

Only the Eduable core team has the authority to make changes live. No contributor — including Eduable team members who submitted their own changes — may approve their own submission.

All changes are incorporated using a **squash merge**, which means the full history of small checkpoints is condensed into one clean entry in the platform's history. This keeps the record of changes easy to read and understand.

---

## 10. 🧪 Testing Requirements

Testing is not optional. It is how the community can trust that a change does what it claims — and does not break anything else.

**Why testing matters here specifically:** Because multiple schools share this platform, an untested change from one school can break the platform for all schools. Tests are the safety net that prevents this.

> [!IMPORTANT]
> All new logic introduced in a submission must be covered by tests. The platform targets a minimum of **80% test coverage** across the codebase.

<details>
<summary>View testing standards and requirements</summary>

**What types of tests are expected:**

| Test Type | What It Checks |
|---|---|
| Unit tests | Individual pieces of logic in isolation — does this function do what it should? |
| Integration tests | How different parts of the system interact — does A work correctly with B? |
| Edge case tests | Unusual or boundary inputs — what happens with empty data, maximum values, or invalid input? |
| Error path tests | Failure scenarios — what happens when something goes wrong? |

**How tests should be written:**
Tests should follow the Arrange / Act / Assert pattern and be named clearly so that their purpose is obvious:

```
should [expected behaviour] when [condition]
```

For example: `should display an error message when the booking form is submitted without a student name`

**Before submitting:**

- Run the full test suite and confirm everything passes
- Confirm no existing tests have been broken by your change
- If an existing test was intentionally updated, explain why in the submission description

</details>

---

## 11. ⚠️ What Happens When Changes Could Break Things

Some changes are more disruptive than others. A small bug fix is low-risk. A change that removes a feature other schools rely on is high-risk. This section explains how those situations are handled.

### 11.1 What Counts as a Breaking Change?

**In plain terms:** A breaking change is anything that causes something that currently works to stop working — for any school — without giving them time and guidance to adapt.

> [!WARNING]
> Breaking changes require a migration guide before they can be approved. A change that breaks existing behaviour without a clear path forward for affected schools will not be merged.

Examples of breaking changes:
- Removing or renaming something other schools' systems depend on
- Changing how data is structured in a way that is incompatible with the old structure
- Removing a setting or configuration option
- Changing how login or access control works

---

### 11.2 How Versioning Communicates the Impact of a Change

The platform uses a numbering system — called **semantic versioning** — to communicate the significance of each release. The format is `MAJOR.MINOR.PATCH`.

Use the diagram below to determine which type of version change applies to your contribution:

```mermaid
flowchart TD
    A([My change is ready to submit]) --> B{Does it break\nexisting behaviour\nfor any school?}
    B -- Yes --> C{Does it include\na migration guide\nfor affected schools?}
    C -- Yes --> D[Major version bump\nDocument how schools should adapt]
    C -- No --> E[Cannot be approved until\na migration guide is provided]
    B -- No --> F{Does it add\nnew functionality?}
    F -- Yes --> G[Minor version bump]
    F -- No --> H{Is it a\nbug fix only?}
    H -- Yes --> I[Patch version bump]
    H -- No --> J[No version change needed]

    style A fill:#cce5ff,stroke:#004085,color:#000
    style B fill:#f8f9fa,stroke:#6c757d,color:#000
    style C fill:#f8f9fa,stroke:#6c757d,color:#000
    style D fill:#fff3cd,stroke:#856404,color:#000
    style E fill:#f8d7da,stroke:#721c24,color:#000
    style F fill:#f8f9fa,stroke:#6c757d,color:#000
    style G fill:#cce5ff,stroke:#004085,color:#000
    style H fill:#f8f9fa,stroke:#6c757d,color:#000
    style I fill:#d4edda,stroke:#28a745,color:#000
    style J fill:#f8f9fa,stroke:#6c757d,color:#000
```

This project follows [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`

---

### 11.3 Retiring Old Behaviour Safely (Deprecation)

**In plain terms:** If your change removes or replaces something that currently exists, you cannot simply remove it in one go. Schools need advance notice so they can update their setups without disruption.

The process:

1. In one release, mark the old behaviour as **deprecated** — meaning it still works but is flagged as being removed in the future
2. The deprecation notice must clearly explain what replaces it and when it will be removed
3. In a subsequent release, the old behaviour is removed
4. A migration guide explaining how to adapt must be included with the original submission

---

## 12. 🙋 Getting Help

**Not sure which track your change belongs to?**
Reach out to the Eduable team or start a conversation with the community before opening a formal proposal. Describe what you want to achieve and you will be pointed in the right direction.

**Question about an existing proposal or submission?**
Leave a comment directly on the relevant issue or pull request on GitHub. Keep conversations in the open so all schools can see and benefit from the discussion.

**Need to reach the Eduable team privately?**
Contact the Eduable team through the communication channel provided when your school joined the programme.

**Found a security issue?**
Use [GitHub Private Vulnerability Reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability). Do not open a public issue under any circumstances.

---

_This protocol is maintained by the Eduable core team. Suggestions for improving the protocol itself are welcome — submit them as a Track 2 Feature Request._
