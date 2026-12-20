# Task queue, three independent reviews, and QC

Moving from placing tasks into reviewers' folders by hand to a controlled queue: a reviewer opens their IDE, asks for the next task, and the platform assigns one. Every task is locked to exactly three different reviewers, and QC opens only when all three have submitted.

Status: design. Written as a plan; not built at the time of writing.

## Why a queue

Manual placement caused confusion about who had which task and risked one reviewer getting the same task twice. A queue gives:

- **fairness**: tasks are drawn at random from those still open;
- **control**: every assignment is recorded;
- **independence**: no reviewer gets a task twice, and no one sees the other reviews before QC.

```mermaid
flowchart LR
    Admin["Admin uploads task batch"] --> Q["Central task queue"]
    W["Reviewer opens browser IDE"] --> Req["Request next task"]
    Req --> AS["Assignment service"]
    Q --> AS
    AS --> F["Create reviewer's task folder"]
    F --> Work["Reviewer works independently"]
    Work --> Sub["Submit logs + review"]
    Sub --> Agg["Wait for 3 reviews"]
    Agg --> QC["QC + final decision"]
```

## Assignment rule

When a reviewer asks for a task, pick at random from tasks where:

- `assigned_count < 3`, and
- this reviewer has not been assigned the task before.

Increment `assigned_count`, record the assignment, create `tasks/<task-id>/` in the reviewer's home (task files, repo, `logs/`, review form, `submit` script). After the third assignment the task closes to new reviewers.

## Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> available
    available --> assigned_1: 1st reviewer
    assigned_1 --> assigned_2: 2nd reviewer
    assigned_2 --> assigned_3: 3rd reviewer
    assigned_3 --> in_qc: all 3 submitted
    in_qc --> complete: QC decision
    complete --> [*]
```

Capacity example: with 20 reviewers and 3 per task, 6 tasks can be under review at once, with 2 reviewers free to start the next tasks.

## Reviewer flow

1. Connect (VPN or tunnel as the environment requires) and open the browser IDE.
2. Run `get_task`. A task folder appears.
3. Review, run the verifier before and after the reference fix, fill the form.
4. Run `submit`. The assignment is marked submitted.

## Minimal data model

Start with SQLite or CSV.

| Table | Columns |
|---|---|
| `tasks` | `task_id`, `repo_url`, `instructions_path`, `status`, `max_reviews` (3), `assigned_count`, `created_at` |
| `assignments` | `task_id`, `worker_id`, `status`, `assigned_at`, `submitted_at`, `submission_path` |
| `workers` | `worker_id`, `linux_user`, `port`, `status`, `current_task_id` |

Constraint: unique (`task_id`, `worker_id`) on `assignments`.

## QC stage

QC sees one task with four tabs: one per reviewer and one for the task overall.

```mermaid
flowchart TD
    T["Task with 3 submitted reviews"] --> R1["Reviewer 1 tab"]
    T --> R2["Reviewer 2 tab"]
    T --> R3["Reviewer 3 tab"]
    R1 --> D1{"Per question:<br/>agree / disagree + justification"}
    R2 --> D2{"Per question:<br/>agree / disagree + justification"}
    R3 --> D3{"Per question:<br/>agree / disagree + justification"}
    D1 --> A1["Rate review + justify<br/>accept or reject reviewer"]
    D2 --> A2["Rate review + justify<br/>accept or reject reviewer"]
    D3 --> A3["Rate review + justify<br/>accept or reject reviewer"]
    A1 --> O["Overall task tab"]
    A2 --> O
    A3 --> O
    O --> J["Quality justification"]
    J --> C["Corrections needed / made"]
    C --> V{"Task decision"}
    V --> Acc["Accept"]
    V --> AccC["Accept with corrections"]
    V --> Rej["Reject"]
```

- **Per reviewer**: QC goes through each of the rubric questions that reviewer answered, marks agree or disagree with a justification, rates the review, and accepts or rejects that reviewer's work. Accepting a review is what makes it payable; the rule is per review, not per task.
- **Per task**: QC writes why the task is or is not of benchmark quality, lists every correction needed (and makes them if the task can be saved), then chooses Accept, Accept with corrections, or Reject. "Accept with corrections" exists so it is visible which tasks QC changed.
