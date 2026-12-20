# Pilot: one browser IDE per reviewer on a shared VM

A low-cost pilot of the self-hosted option. One cloud VM hosts several reviewers. Isolation is at the operating-system level: each reviewer is a separate Linux user with their own home directory, their own IDE process and their own port.

## Layout

| Reviewer | Linux user | Home | IDE port (VM loopback) | Opened in browser as |
|---|---|---|---|---|
| admin | `admin` | `/home/admin` | 8080 | `http://localhost:8080` |
| 1 | `worker-01` | `/home/worker-01` | 8081 | `http://localhost:8081` |
| 2 | `worker-02` | `/home/worker-02` | 8082 | `http://localhost:8082` |
| N | `worker-NN` | `/home/worker-NN` | 8080 + N | `http://localhost:8080+N` |

```mermaid
flowchart LR
    subgraph Laptop["Reviewer laptop"]
      B["Browser<br/>localhost:808N"]
      S["SSH client<br/>local port forward"]
    end
    subgraph VM["Cloud VM (no public IDE ports)"]
      SSHD["sshd<br/>key auth per user"]
      CS1["IDE process<br/>user worker-01, loopback:8081"]
      CS2["IDE process<br/>user worker-02, loopback:8082"]
      H1["/home/worker-01"]
      H2["/home/worker-02"]
    end
    B --> S --> SSHD
    SSHD --> CS1 --> H1
    SSHD --> CS2 --> H2
```

## How it is set up

1. **Install the IDE once.** One system-wide code-server binary, shared by all users.
2. **One Linux user per reviewer.** `adduser worker-NN`; the home directory is protected by normal file permissions.
3. **Per-user config.** `/home/worker-NN/.config/code-server/config.yaml` sets the bind address to loopback, the user's port, password auth and a randomly generated password.
4. **Per-user service.** `systemctl enable --now code-server@worker-NN` runs the IDE as that user.
5. **SSH key per reviewer.** The reviewer's public key goes in their own `authorized_keys`. Password SSH stays off.
6. **Reviewer connects** with a local port forward:

   ```bash
   ssh -i <reviewer-key> -N -L 8081:127.0.0.1:8081 worker-01@<vm-host>
   ```

   then opens `http://localhost:8081` and logs in with their IDE password.

Nothing listens on a public port except SSH. The IDE is reachable only through the tunnel of the user who owns it.

## Task delivery

In the queue design (see `task-queue-and-qc.md`), a task is copied into the reviewer's home under `tasks/<task-id>/` with the task files, the repository, a `logs/` folder, the review form and a submit script. I also worked out a terminal-logging step so the commands a reviewer runs, and the reward output before and after the fix, are saved to a file that can be attached to the submission.

## Known limits of this design

- **Admin rights undo the isolation.** If worker accounts get sudo (convenient for installing tools), they can read each other's homes. Keep workers unprivileged and install tools centrally.
- **Docker is privileged.** Membership of the Docker group is effectively root on the host. Rootless Docker or Podman per user, or a separate runner, keeps the user boundary.
- **Per-user runtimes.** Old language versions a task needs may not be installable by an unprivileged user; bake them into the task image instead of the host.
- **Manual operations.** Ports, passwords and keys are handed out by hand, so this does not scale far. It was enough to test the reviewer flow before the production review platform took over.
