# Secure review workflow

Target model: **company-managed identity + network-restricted repository access + controlled workspace + review platform + required session evidence.**

## Target architecture

```mermaid
flowchart LR
    Laptop["Reviewer laptop<br/>thin client"] --> WS["Controlled workspace"]
    Laptop --> Mon["Session monitoring<br/>time tracking + screen recording"]
    WS --> Plat["Review platform"]
    WS --> Git["Private task repos"]
    WS --> Run["Docker / test runtime"]
    IdP["Identity provider<br/>SSO + MFA"] --> WS
    IdP --> Git
    Pol["Git org controls<br/>managed identities + IP allow list"] --> Git
    Egress["Approved workspace egress"] --> Pol
    Laptop -. "blocked" .-> Git
    Personal["Personal Git account"] -. "not used" .-> Git
    Plat --> Ev["Evidence<br/>rubric + logs + reward output + recording"]
```

Rule: private repositories are reachable only from the controlled workspace network.

## End-to-end setup

```mermaid
flowchart TD
    A["Write access policy"] --> B["Set up private repo access"]
    B --> C["Create IdP users and reviewer groups"]
    C --> D["Set up controlled workspaces"]
    D --> E["Harden transfer controls"]
    E --> F["Prepare and scan task repos"]
    F --> G["Configure review platform links"]
    G --> H["Onboard reviewer after NDA"]
    H --> I["Reviewer starts monitored session"]
    I --> J["Review task, run verifier"]
    J --> K["Submit rubric + evidence"]
    K --> L["QA spot-check"]
    L --> M{"Batch done?"}
    M -- "no" --> I
    M -- "yes" --> N["Revoke access, reset workspaces, archive evidence"]
```

## Phases and exit checks

| Phase | Goal | Exit check |
|---|---|---|
| 1. Control level | Pick quick-start or security-first; write the access policy | Policy, workspace type, identity model and evidence policy agreed |
| 2. Identity | No personal accounts; MFA; groups for reviewers, admins, auditors; expiry per batch | No repo access before group assignment; disabling the IdP user removes workspace and repo access |
| 3. Repositories | Dedicated org; private repos per batch; IP allow list; read-only; solutions only in reviewer repos; no forks | Repo fails to open from a normal network and opens from the workspace |
| 4. Workspace | Browser, Docker, toolchains, editor inside the workspace; outbound limited | Docker and tests run; no file download, drive mount, USB or printing to local |
| 5. Review platform | Each task card links straight to the task, the checklist and the rubric | Reviewer reaches the exact task folder in under 2 minutes; submit blocked until evidence fields are filled |
| 6. Onboarding | Access only after NDA; rules briefed; dry run on a synthetic task | Reviewer completes the synthetic task; admin confirms no access from outside the workspace |

Task card fields: task ID, task type, language, task folder, base commit, run instructions, rubric, and evidence fields (session recording link, reward before the fix, reward after the fix, verifier logs, decision).

## Admin flow

```mermaid
flowchart TD
    A["Create task batch"] --> B["Scan: secrets, PII, internal URLs, history, solution leakage"]
    B --> C{"Clean?"}
    C -- "no" --> D["Fix / redact / repackage"] --> B
    C -- "yes" --> E["Publish to private reviewer repo"]
    E --> F["Grant batch access to reviewer group"]
    F --> G["Create and assign review tasks"]
    G --> H["Monitor sessions and evidence"]
    H --> I["Spot-check low-confidence or risky decisions"]
    I --> J["Export accept / revise / reject report"]
    J --> K["Revoke batch access, reset workspaces"]
```

## Access matrix

| Actor | Repo access | Workspace | Review platform | Local download |
|---|---|---|---|---|
| Reviewer | Assigned batch repos, approved network only | Own workspace | Assigned tasks | No |
| Review admin | Batch repos | Admin workspace | All tasks in batch | Only if approved |
| Auditor | Evidence and reports, read-only | Optional | Read-only | No |
| Coding agent | No access to solution repos | Separate environment | None | No |

## Offboarding

```mermaid
flowchart LR
    A["Batch complete or reviewer leaves"] --> B["Remove review assignments"]
    B --> C["Remove IdP group membership"]
    C --> D["Revoke repo access"]
    D --> E["Delete / reset workspace"]
    E --> F["Archive recordings, logs, rubric evidence"]
    F --> G["Confirm no active sessions or tokens"]
```

## Pilot before rollout

- 2 reviewers, 5 to 10 synthetic or low-risk tasks, 1 admin, 1 QA checker.
- Success means: tasks completed without local cloning; repo access fails outside the workspace; Docker and tests run inside; evidence captured every time; offboarding removes access cleanly.
- If reviewers struggle with the secure workspace but requirements stay strict, improve the workspace experience, not the security model.

## Suggested four-week rollout

1. Policy, workspace choice, managed identity path, network restriction.
2. Workspace image, runtimes, platform launch links, synthetic pilot tasks.
3. Pilot; fix gaps; write reviewer and admin SOPs.
4. First real batch; daily audit sample; track time per task, setup failures and rubric consistency.
