# Tradelume GitOps

What runs on k3s. Argo CD keeps the cluster like the `main` branch.

| Path | What |
|---|---|
| `argocd/tradelume.yaml` | The Argo CD application, applied once by hand |
| `apps/tradelume/kustomization.yaml` | Image tags and settings |
| `apps/tradelume/sealed-secret.yaml` | Passwords, encrypted for this cluster only |

## Server
`server/cri-containerd.apparmor.d` goes to `/etc/apparmor.d/` on servers with Ubuntu 26.04. Without it, containers there can't signal their own processes, and PostgreSQL does not start.

## Release
Change both tags in `apps/tradelume/kustomization.yaml`, commit and push. Argo CD notices within a few minutes.

## Roll back
`git revert` the commit and push. Database migrations are not undone, so check first that the older version works with the newer database.

## Rules
- No plain secrets. Only `kubeseal` output.
- Never delete the namespace or the volumes: they hold the database and the screenshots. Backups are in S3 for 30 days (`apps/tradelume/backup.yaml`); check them with `jobs/restore-check.yaml`.
- The database password in the sealed secret is only used when the database is created. To change it, change it in PostgreSQL too.
- Keep a copy of the sealing key outside the cluster. Without it, the sealed secrets can't be opened on a new server.
