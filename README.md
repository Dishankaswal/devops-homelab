# DevOps Homelab

Portfolio-grade infrastructure automation for a disposable local Kubernetes lab and an optional elastic Slurm compute lab. It demonstrates a practical delivery path: Terraform creates the compute layer, Ansible applies secure host configuration, and Kubernetes/Helm deploy workloads and observability.

> This is a learning and portfolio environment, not a production platform. It is designed to be reviewed and validated locally; deployment is optional.

## Objectives and use cases

- Reproducibly provision a three-node k3s lab on Multipass.
- Apply configuration management, SSH hardening, firewall policy, and unattended upgrades.
- Deploy a sample application with PostgreSQL, Prometheus, Grafana, Loki, and Alloy.
- Demonstrate testable elastic compute with Slurm and a token-protected power API.
- Provide CI checks that catch IaC, Ansible, Kubernetes, shell, and Python regressions before merge.

## Architecture

```mermaid
flowchart LR
  Dev[Developer workstation] -->|make / CI| TF[Terraform]
  TF --> MP[Multipass VMs]
  TF --> Inv[Generated Ansible inventory]
  Inv --> AN[Ansible]
  AN --> K3S[k3s control plane + workers]
  AN --> MON[Prometheus • Grafana • Loki • Alloy]
  K3S --> APP[Sample application + PostgreSQL]
  AN --> HPC[Optional Slurm head + compute nodes]
  HPC --> API[Local token-protected power API]
  MON -. scrape .-> HPC
```

## Technology stack

Terraform, Multipass, Ansible, k3s, Helm, Kustomize, Kubernetes, Prometheus, Grafana, Loki, Alloy, Slurm, Python, Bash, GitHub Actions, and k3d for smoke testing.

## Repository structure

```text
terraform/       VM definitions, inventory hand-off, and Terraform tests
ansible/         roles, playbooks, and version-pinned collections
k8s/             Kustomize application and demo manifests
monitoring/      Slurm alert rules and Grafana dashboard
power-api/       local authenticated compute power-control API + tests
scripts/         smoke, idempotency, and workflow helpers
docs/            design, security, and upstream attribution
.github/         CI and security workflows
```

## Install and validate

Deployment is deliberately not required to evaluate this portfolio. The checks below are safe static/unit/smoke validation; the smoke test uses an ephemeral k3d cluster.

```bash
git clone https://github.com/Dishankaswal/devops-homelab.git
cd devops-homelab
cp .env.example .env                 # optional: tailor local settings
make prereqs
make lint
make smoke
```

For a full local lab, install the tools named by `make prereqs`, then run `make up`. This needs Multipass and roughly 9 GB RAM. `make down` destroys only lab VMs represented by Terraform state. The optional `make hpc-up`/`make hpc-down` workflow needs a further ~4.5 GiB.

## Infrastructure and automation workflows

`make infra` provisions the VMs and generates the only Terraform-to-Ansible hand-off: `ansible/inventory/hosts.yml`. `make configure` applies idempotent roles. `make lint` runs formatting, Terraform tests, YAML/Ansible/Kubernetes validation, shell tests, Prometheus checks, and Python tests. GitHub Actions runs those checks plus a k3d application health smoke test on every pull request.

Use `.env` only for local, non-secret Terraform inputs such as `TF_VAR_cpus`. Runtime secrets are generated on demand under `.secrets/`, ignored by Git, and injected as Kubernetes Secrets or root-owned files. See [Security](docs/security.md).

## Security considerations

- SSH password and root login are disabled; UFW and unattended upgrades are configured by Ansible.
- Credentials and tokens are generated locally, excluded from source control, and never stored in Helm values.
- The power API rejects wildcard binds, validates node names, and uses bearer-token authentication.
- CI includes secret scanning and filesystem/IaC vulnerability scanning. Review findings before deployment.
- Host-key checking is intentionally relaxed only because local VMs are disposable. Do not reuse that setting for persistent infrastructure.

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| `make prereqs` reports a missing command | Install the listed tool; use `make lint` if you only need static validation. |
| Terraform cannot find the SSH public key | Run `make keys` or set `TF_VAR_ssh_public_key_path` in `.env`. |
| Ansible cannot connect after a rebuild | Run `make down` then `make up`; inventory is generated, never edited by hand. |
| k3d smoke test port is busy | Set `SMOKE_PORT` to an unused local port before `make smoke`. |
| Secrets appear in `git status` | Stop and remove them from the index; `.secrets/` must remain untracked. |

## Future improvements

- Add a remote state backend and encrypted secret manager for shared or persistent environments.
- Add SBOM/provenance attestation for custom images.
- Replace the disposable-VM SSH exception with a managed known-hosts workflow.
- Add policy-as-code (for example, Conftest) as the platform grows.

## Attribution and licence

This repository is a modified derivative of [ruttantai/homelab](https://github.com/ruttantai/homelab), licensed under MIT. The original copyright notice is retained in [LICENSE](LICENSE); upstream history is preserved. See [UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md) for the change boundary and acknowledgement. Portfolio-specific documentation, configuration ergonomics, CI security checks, and repository hardening are maintained by Dishankaswal.
