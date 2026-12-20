# Environment options for external reviewers

The question: where do external reviewers open private task packages, read the code and run Docker-based checks, so that the code stays inside an environment we control?

## Assumptions

- A task package holds private repository code, tests, a Dockerfile, task metadata and the reference solution.
- Reviewers judge task quality; they do not solve tasks.
- Reviewers have signed an NDA and run the programme's time-tracking and screen-recording tools during each session.
- Prices change; compare current list prices before committing. Relative cost is given below rather than figures.

## Options compared

| Option | Fit | Why it works | Main risks | Relative cost |
|---|---|---|---|---|
| Hosted cloud dev environments on the Git platform, reviewers' own accounts | Fastest start | Browser editor, private repo access, Docker-capable workspaces, organisation billing and policies | Reviewers use personal accounts; anyone with repo access can still clone from their laptop. Not compatible with an organisation IP allow list. | Low to medium |
| Same, with enterprise-managed identities | Strong identity, weaker containment | Company-owned accounts via SSO, central lifecycle, better audit | Still conflicts with IP allow-list containment | Medium |
| Enterprise-managed identities + IP allow list + virtual desktop / app streaming | Safest practical | Company accounts, repos reachable only from the desktop's egress IPs, file transfer, clipboard-to-local, drive and USB redirection and printing can be disabled | Heavier setup; reviewers work in a streamed desktop | Medium to high |
| Cloud VM + local editor over remote SSH / session manager | Feasible, more support | Code and Docker run on the VM; no public SSH needed with a session manager | Reviewers install and debug local tooling; per-user VM assignment and cleanup | Low compute, high support |
| Cloud VM + self-hosted browser IDE | Custom platform | Reviewers need only a browser; we control the VM, auth, task mounting and teardown | We now run an IDE product: auth, routing, patching, session cleanup, logs, scaling | Low compute, high engineering |

## Recommendation

Two tiers, depending on the threat model:

- **Quick start** (small trusted group, speed matters most): hosted cloud dev environments owned and billed by a dedicated organisation, with tight policies: one or two workspaces per reviewer, default 4-core machines, 30-minute idle timeout, 1 to 3 days retention, no public ports, per-batch repo access.
- **Security first** (reviewers must not use personal accounts or reach code from their own machine): enterprise-managed identities from the company identity provider, an IP allow list limited to the controlled workspace's egress, and a virtual desktop or app-streaming workspace with local transfer paths disabled. The laptop is only a thin client.

A self-hosted browser IDE on a cloud VM sits between the two: strong control if you are prepared to operate it. I piloted this one (see `multi-user-browser-ide.md`).

Not recommended as the secure default: a cloud VM with a local editor. Execution stays remote, but reviewers still need local tooling and the support load is high.

## What no option prevents

- Photos of the screen, manual retyping, or summarising logic in notes.
- Screen capture on an unmanaged physical device.

So the full control set is: NDA, least privilege, short-lived access, monitoring, evidence attached to each review, spot audits and fast offboarding.

## Task bundle hygiene (applies to every option)

- Never expose the reference solution to coding agents; reviewers see it only for review.
- Remove `.git` history unless needed and scrubbed.
- Scan for secrets, PII, logs, internal URLs, PR or ticket links, sensitive commit messages and solution leakage before publishing a batch.
- Keep service-account files and credentials out of packages.
