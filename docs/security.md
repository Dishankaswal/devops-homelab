# Security and secret-handling guide

## Local configuration

Copy `.env.example` to `.env` for non-secret local Terraform inputs. `.env` is ignored. Do not place passwords, private keys, API tokens, or production addresses in it; environment variables are easy to expose through shell history and process inspection.

## Runtime secrets

The automation generates runtime material under `.secrets/` with restrictive permissions: database/Grafana credentials, MUNGE key material, and the power API token. That directory is ignored by Git. Kubernetes secrets are created at deployment time rather than committed as manifests or Helm values.

Before any push, run `git status --ignored` to confirm no secret is staged and `gitleaks detect --source . --no-git` when Gitleaks is installed. CI runs the equivalent check on every change.

## Scanner policy

Secret scanning is blocking. The Trivy configuration scan is currently advisory: it identifies inherited sample-workload findings around default security contexts and writable container root filesystems. Enforcing `runAsNonRoot`, `allowPrivilegeEscalation: false`, dropped capabilities, and read-only roots requires validating the runtime users and writable paths in the upstream application images first. Do that image-level validation before changing this scan to a blocking gate; do not silence individual findings without a documented risk decision.

## Network posture

The optional power API binds only to a discovered local Multipass gateway and explicitly refuses wildcard addresses. Its node allow-list prevents arbitrary Multipass command execution. The default Ansible SSH settings are appropriate only for short-lived local VMs; use known-host verification, a non-default firewall policy, and a secret manager for persistent or shared infrastructure.

## Incident response

If a credential is committed, revoke or rotate it immediately, remove it from Git history using an approved history-rewrite process, and notify any affected service owner. A later commit that deletes a secret does not make it safe.
