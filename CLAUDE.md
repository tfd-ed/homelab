# Homelab Journey — Agent Instructions

Proxmox homelab (Terraform + Ansible + K3s). Not for heavy production: unstable power/internet in Cambodia. See `README.md` and `terraform/README.md`.

## Starting a session

Work happens in the checkout on the user's disk (a `tfd-blog-next` session may edit this repo too, see "Working across the four repos"), so the user can run and test the change locally right where it lives. Do not create git worktrees; worktrees left by earlier sessions are theirs, leave them alone.

Before the first edit **in a repo**, without waiting to be asked, get that repo's latest base branch and branch from it (unless the user is continuing a named branch or pull request: then switch to that branch and bring it up to date with `origin/master`). The base branch here is `master`:

1. `git fetch origin`.
2. `git switch master`, then `git pull --ff-only origin master`.
3. `git switch -c <type>/<short-name>` (`<type>` is `feat`, `fix`, `docs` or `chore`). Work, commit and push from this branch. When a feature spans repos, use the same branch name in each.
4. If uncommitted changes block the switch, or the checkout sits on someone else's unfinished branch, **stop and ask**. Never stash, reset, clean or discard changes on your own: they may be unfinished work. Compare against `origin/master` (`git diff origin/master -- <file>`) to tell files that are already merged (stale) from real unfinished work, and tell the user which is which.
5. Never commit to `master` directly; open a pull request to `master` (this repo has no `develop`).

## Related Repositories

This project is one of four sibling repos that together make up the platform. Each repo's agent instructions should know about the others; keep this section in sync across all four when paths or responsibilities change.

```
Client -> Cloudflare (DNS + Tunnel)   [tfdevs-infra]
       -> Gateway VM (Nginx Proxy Manager)   [tfdevs-infra proxy hosts, VM from homelab-journey]
       -> K3s Ingress   [homelab-journey]
       -> tfd-blog-next (SSR)  <->  tfd-api-next (API)
```

| Role | Repo | Path | Contents |
|---|---|---|---|
| Frontend | `tfd-blog-next` | `/Users/kimang/Documents/ProgrammingProjects/tfd-blog-next` | Nuxt SSR app (tfdevs.com, dev.tfdevs.com) |
| Backend | `tfd-api-next` | `/Users/kimang/Documents/ProgrammingProjects/tfd-api-next` | NestJS API (api.tfdevs.com, api-dev.tfdevs.com) |
| Infra (this repo) | `homelab-journey` | `/Users/kimang/Documents/ProgrammingProjects/homelab-journey` | Proxmox VMs (Terraform), Ansible playbooks, K3s cluster, monitoring, databases, MinIO, n8n |
| Cloud config | `tfdevs-infra` | `/Users/kimang/Documents/ProgrammingProjects/tfdevs-infra` | Terraform for Cloudflare DNS/Zero Trust tunnels and Nginx Proxy Manager proxy hosts (S3 state backend) |

When a task touches another repo's responsibility, read that repo before guessing, and follow **that repo's** own `CLAUDE.md` for any change made there. Look at:

- `tfd-blog-next` — the Nuxt SSR app that runs on the K3s cluster; its `k8s/` manifests and deploy workflows define what the cluster must provide.
- `tfd-api-next` — the NestJS API that runs on the K3s cluster and uses the database VM and MinIO; its `k8s/` manifests and `docker-compose.yml` list the services it needs.
- `tfdevs-infra` — Cloudflare DNS/tunnels and Nginx Proxy Manager host definitions that front the VMs and services provisioned here. Changing a VM IP or service port here usually requires updating the proxy hosts there.

Cross-repo changes: see "Working across the four repos" below. The `tfd-blog-next` session is the hub.

## Working across the four repos

`tfdevs-infra`, `homelab-journey`, `tfd-api-next` and `tfd-blog-next` are one platform, and a feature often needs a change in more than one of them. **A Claude session opened in `tfd-blog-next` is the hub: it may read, edit and branch in all four (paths in "Related Repositories") to complete a feature, and does not ask the user to open another window.** Each repo's own `CLAUDE.md` still decides how code in that repo is written, checked and documented: read it before the first edit there.

1. **Plan the whole feature first.** When a feature may touch more than one repo, write one plan before the first edit in any of them: `tfd-blog-next/docs/<FEATURE>_PLAN.md`, in the style of the existing `*_PLAN.md` files. For every repo it says what changes (or that nothing does), the contract between repos (endpoints and their request and response shapes, headers, env vars, ports, hostnames), the order of work, how each part is tested, and the deploy order. Keep it current as the work moves. A change that stays in one repo needs no plan document.
2. **Order: `tfdevs-infra` -> `homelab-journey` -> `tfd-api-next` -> `tfd-blog-next`**, both for the work and for the deploys. Build against the contract in the plan, the API before the frontend that calls it. Never call an endpoint, header or variable that is in neither the live spec nor the plan.
3. **Git in each repo.** Work in each repo's checkout at its path (no worktrees, so the user can run the change locally where it lives) and follow that repo's "Starting a session". Use the same branch name in every repo the feature touches. One pull request per repo, to that repo's base branch (`develop` for `tfd-blog-next` and `tfd-api-next`, `master` for `homelab-journey` and `tfdevs-infra`); each description links the plan and the sibling pull requests and says what must deploy first.
4. **What does not change.** Protected branches and no direct pushes, no agent merges, secrets never in git, `CODEOWNERS` paths need a person's review, and each repo's own checks must pass. Permission to edit is not permission to apply: `terraform apply`, Ansible against live hosts, cluster changes and deploys happen only when the user asks, after the plan or diff has been shown.
5. **A session opened in another repo** (`tfd-api-next`, `homelab-journey`, `tfdevs-infra`) works in its own repo. A change that belongs to a sibling is stated (which repo, what, why) and left to the `tfd-blog-next` session, unless the user tells it to make that change itself.
