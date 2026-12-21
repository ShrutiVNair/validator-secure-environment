# Isolated review environments for external code validators

Research, architecture and an operating workflow for letting external human reviewers inspect and run private code-benchmark tasks in isolated browser IDEs, plus a queue that gives every task three independent reviews before QC.

> **Case study.** Source code is proprietary to my employer and is not included. This repository is a write-up with generalised design documents.

## Context

June 2026, Deccan AI (a data-services company producing evaluation data for AI labs). We were generating coding tasks from a client's private repository (see the companion case study `pr-to-benchmark-pipeline`) and needed external senior engineers to review each task package before it entered the benchmark.

## Problem

Each task package holds private client code, hidden tests and the reference solution. Reviewers need to read all of it and run Docker-based checks. At the same time:

- reviewers should not clone the code to their own laptops or into personal accounts;
- the agent-facing part of a task must never include the tests or the solution;
- every review needs evidence (commands run, reward before and after the fix, rubric answers) that QC can audit;
- access has to be easy to give per batch and easy to take away;
- one reviewer's view of a task should not influence another's.

No environment fully prevents a person who can read code from copying it. The goal is to make misuse hard, make normal work easy, and make every session auditable.

## What I did / my role

**AI-assisted research and design, done in Cursor at my direction.** I set the requirements, reviewed the options, made the calls and wrote the operating documents.

- Compared five environment options on containment, reviewer effort, Docker support, evidence capture, offboarding and relative cost ([docs/environment-options.md](docs/environment-options.md)).
- Wrote the target architecture and an ops playbook: setup, per-task reviewer flow, admin flow, access matrix, offboarding and a pilot plan ([docs/secure-workflow.md](docs/secure-workflow.md)).
- Stood up a pilot of the self-hosted option: one cloud VM, one Linux user and one browser IDE process per reviewer, reachable only through an SSH tunnel ([docs/multi-user-browser-ide.md](docs/multi-user-browser-ide.md)).
- Designed the assignment model: a central queue that locks each task to exactly three independent reviewers, then a QC stage that opens only when all three have submitted ([docs/task-queue-and-qc.md](docs/task-queue-and-qc.md)).
- When a platform team built the production review IDE, argued for these alignment requirements: the IDE must mirror the task structure, keep the base repository isolated in its own folder, and limit edits to the files reviewers are allowed to change.

## Architecture

```mermaid
flowchart LR
    Laptop["Reviewer laptop<br/>thin client only"] --> WS["Controlled workspace<br/>browser IDE / remote desktop"]
    IdP["Company identity provider<br/>SSO + MFA, per-batch groups"] --> WS
    IdP --> Git["Private task repos<br/>read access per batch"]
    WS --> Git
    WS --> Run["Docker / test runtime"]
    WS --> Plat["Review platform<br/>task card, rubric, evidence"]
    Policy["Network policy<br/>repos reachable only from<br/>approved workspace egress"] --> Git
    Laptop -. "blocked" .-> Git
    Plat --> Queue["Task queue<br/>3 reviewers per task"]
    Queue --> QC["QC<br/>opens after 3 submissions"]
```

Per-task flow for a reviewer:

```mermaid
sequenceDiagram
    participant R as Reviewer
    participant P as Review platform
    participant W as Isolated IDE
    participant T as Test runtime
    R->>P: Start session (monitoring on), request next task
    P->>W: Generate IDE link for this task
    R->>W: Read task.toml, instruction.md, tests, then solution
    R->>T: Run verifier on untouched repo
    T-->>R: reward 0 expected
    R->>T: Apply reference solution, run verifier
    T-->>R: reward 1 expected
    R->>P: Submit rubric, logs, rewards, decision
    P->>P: Mark assignment submitted; at 3/3, open QC
```

## Stack

Self-hosted browser IDE (code-server) on a cloud VM, Linux user isolation, systemd, SSH port forwarding, Docker; options also covered managed cloud dev environments, enterprise-managed Git identities with IP allow lists, and virtual-desktop / app-streaming services. Mermaid for diagrams. Built with Cursor.

## Results

- A written recommendation with two tiers: a quick-start option for a small, trusted, NDA-bound group, and a security-first option (company-managed identities, repos reachable only from the controlled workspace, transfer paths disabled in the workspace) for stricter needs.
- A multi-user pilot of the self-hosted browser IDE, with worker accounts created per reviewer, used to try the reviewer flow.
- A review operating model: three independent reviews per task and a QC stage with per-reviewer and per-task decisions. The queue-based assignment was written up as a design and had not been built when this was written.

No quantitative results are published here.

## What I learned

- **Pick the threat model first.** "Easiest for reviewers" and "hardest to exfiltrate" lead to different answers. One concrete conflict: a hosted dev-environment product we liked for convenience cannot be used when the Git organisation restricts access to an IP allow list, which is the main containment control.
- **Isolation is only as strong as the weakest grant.** Separate Linux users and file permissions isolate reviewers from each other only if they do not also get admin rights. Docker access needs the same care, because it can be root-equivalent.
- **Evidence beats trust.** Since copying cannot be fully prevented, the control set is NDA + least privilege + short-lived access + monitoring + logs attached to every submission + fast offboarding.
- **Independence needs to be enforced by the system.** Letting reviewers pick tasks invites duplicates and anchoring. A queue that assigns, counts to three, and blocks QC until all three submit makes independence the default.
- **The review IDE has to match the task's shape.** If the environment flattens the task files and the repository together, reviewers cannot tell what the agent sees from what it does not, which is exactly what they are asked to judge.

## Repo layout

```
.
├── README.md
└── docs/
    ├── environment-options.md      # five options compared, recommendation
    ├── secure-workflow.md          # target architecture, phases, admin + reviewer flow, offboarding
    ├── multi-user-browser-ide.md   # pilot design: one Linux user + IDE process per reviewer
    └── task-queue-and-qc.md        # queue assignment, 3 reviewers per task, QC stage, data model
```

---

By [Shruti Vinod Nair](https://github.com/ShrutiVNair) · Portfolio: [shrutivnair.vercel.app](https://shrutivnair.vercel.app) · [LinkedIn](https://www.linkedin.com/in/shrutivnair/)
