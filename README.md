# Kubernetes GitOps Policy Gate

![Kubernetes Policy Gate — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/kubernetes-gitops-policy-gate)

**Portfolio reference lab · standalone repository · sandbox only**

A deterministic, offline pre-deployment gate for Kubernetes JSON manifests. It demonstrates DevSecOps controls, workload hardening, machine-readable evidence and safe failure before deployment; it is not a replacement for admission control, schema validation or an image scanner.

## Walkthrough

```text
Pull request -> schema validation (add in real CI) -> policy gate
             -> build + SBOM + image scan + image signing (next integration)
             -> reviewed GitOps promotion -> admission policy -> AKS
```

Run using Python 3.10+ and no external packages:

```bash
python -m unittest discover -s tests -v
python gate.py examples/compliant.json
python gate.py examples/noncompliant.json  # expected nonzero exit
python gate.py examples/compliant.json --json
```

The gate handles Pod, Deployment, StatefulSet, DaemonSet, Job and CronJob, including init/ephemeral containers. Services and other non-workload objects are not evaluated; a bundle containing no recognized workloads fails. JSON is supported directly; convert YAML to JSON with a trusted parser before evaluation.

Checks: no host namespaces/hostPath; token automount disabled; Linux non-root and runtime-default seccomp; no privilege escalation or privileged mode; read-only root filesystem; drop ALL capabilities; no added capabilities; digest-pinned image references; CPU and memory requests/limits. Probe checks are recommended for long-running services but are not enforced here.

The compliant fixture uses a synthetic image digest and is **not a deployable release**. Substitute the digest of your own built, inspected image and validate the manifest against the target Kubernetes API before deployment.

## CI integration

`azure-pipelines.yml` is a standalone opt-in Azure DevOps pipeline definition: select this YAML when creating a test pipeline. It runs the unit tests and fixture gate; it does not deploy or use a cloud credential. Configure branch validation separately.

## Next steps

- Use Kubernetes schema validation with the target API version, image scanning, SBOM, signature verification and registry allow-listing.
- Translate policy into admission controls (e.g., Kyverno/Gatekeeper) and validate all workload paths including custom resources.
- GitOps reconciliation and verified rollback in a disposable AKS cluster.
- Add protected environment approval, documented exceptions and expiration checks.

## Engineering scope

**Problem addressed:** Prevent insecure Kubernetes workloads before promotion.

**Technical flow:** Manifest JSON → deterministic rule evaluation → evidence / exit code → reviewed deployment.

**Verification target:** Compliant fixture passes; noncompliant fixture fails; no deployment occurs.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `azure-pipelines.yml`
- `examples/compliant.json`
- `examples/noncompliant.json`
- `gate.py`
- `tests/test_gate.py`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
python -m unittest discover -s tests -v
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
