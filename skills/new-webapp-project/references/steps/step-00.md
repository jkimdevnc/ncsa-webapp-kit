# Step 0: Tool setup

## Goal
Install the tools every later step needs on the developer's machine. Nothing in the repo changes, so there is no
branch, PR or tag.

## Required deliverables
- A Python tool chain for the backend (or the chosen backend's equivalent, e.g. Node for an Express backend).
- A container runtime with Compose support (`docker` and `docker compose` commands).
- A local Kubernetes option for Stage 2, if the deploy target is Kubernetes (it can be the same app as the container
  runtime).
- Node (a current LTS or newer) for the frontend.
- `gh`, logged in as `<owner>` (the account or org that will own the repo).
- Each install is approved by the user first. Tools that are already installed are only checked, not reinstalled.
- A short note in the session of which versions were found, so Step 1's `make doctor` can check the same tools.
- No browser for E2E tests yet: that comes with the E2E step (Step 10).

## Acceptance checks
1. The backend tool chain prints a version (e.g. `uv --version`).
2. `docker --version` and `docker compose version` print versions.
3. `docker run --rm hello-world` prints its greeting, so the runtime can pull and run images.
4. `node --version` prints the expected major version.
5. `gh auth status` shows a login with `<owner>` (or an account that can create repos under `<owner>`).
6. If Stage 2 is planned on a local cluster: the cluster can be enabled later (no need to enable it now).
7. With Rancher Desktop: `docker context show` prints `rancher-desktop`, and `docker info --format '{{.Name}}'`
   answers (the dockerd engine, not containerd). With containerd, `docker` itself is missing.

## The local runtime (`local_runtime` in `project.yaml`)

**Rancher Desktop (the default).** The user installs it, for example with `brew install --cask rancher` or from
rancherdesktop.io, and it may ask for their password. Print these settings for them to choose in its Preferences:
- **Container Engine: dockerd (moby).** This matters: with moby, k3s sees the images `docker compose build` makes,
  and Step 15's `imagePullPolicy: Never` depends on that. With containerd, those images are invisible to the cluster.
- **Kubernetes: off for now.** Step 15 turns it on.
- Quit OrbStack or Docker Desktop if they run. They compete for the Docker socket and for ports.

**OrbStack (the option).** Install the app; its Docker works at once, and its Kubernetes is turned on in Step 15.

Either way the `docker` command talks to the chosen app through its Docker context, so later steps don't change.

No tests are added: this step has no features. From Step 1 on, `make doctor` re-checks all of these tools.

## Default (Mosaic-Forensic's way)
Mosaic-Forensic ran on a MacBook Pro M1 (arm64). It installed `uv` with Homebrew and OrbStack as the Docker runtime, chosen
because it is lighter than Docker Desktop and includes a local Kubernetes for Stage 2. Node 26 and `gh` were already
installed. Playwright's browser waited for Step 10.

Reference: reference/step-00/ (plan.md only; changes.txt is empty because no files changed).

Adapt: the account name (Mosaic-Forensic used its own GitHub account), the Node major version, the machine's
architecture, and the runtime: a new project installs `local_runtime` (Rancher Desktop by default) instead of
OrbStack. If the machine is not arm64, the "build for both architectures" rule still holds for later steps.

Multi-arch builds on the Mac: OrbStack runs amd64 builds with Rosetta. If a later `make images` fails on Rancher
Desktop with an exec-format error, its VM needs amd64 emulation: say so, and point to Rancher Desktop's
Preferences → Virtual Machine (Rosetta, with the VZ VM type) before changing anything. CI builds the real images either
way.

## Swap notes
Depends on: backend, container/web server (runtime only), frontend (Node), deploy target, CI (`gh`), owner/naming.

- **Backend not Python:** replace `uv` with that language's tool chain (Node + npm/pnpm, Go, JDK + Gradle). The
  doctor checks in Step 1 follow.
- **OrbStack instead of Rancher Desktop:** set `local_runtime: orbstack`. Nothing else changes until Step 15, which
  uses the `orbstack` context.
- **Docker Desktop, Colima or Podman instead:** fine, as long as `docker compose` works and multi-arch builds
  (`docker buildx`) are possible. For Stage 2, pick a local cluster (kind, k3d, Docker Desktop's Kubernetes).
- **Deploy target is not Kubernetes:** skip the local-cluster note.
- **Repo on another host (GitLab):** replace `gh` with that host's CLI; later CI steps change accordingly.

Must not change:
- No repo files in this step, and no commits.
- Every install needs the user's approval.
- The same tools are later checked by `make doctor`, so the list here and the doctor list must match.
