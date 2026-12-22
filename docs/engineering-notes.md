# Kubernetes Policy Gate — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The CLI evaluates supported workload resources and container security policy, with a deterministic exit code.

## Security boundaries

No admission controller, cluster connection or artifact verification is implemented.

Synthetic compliant/noncompliant manifests and unit tests reproduce gate behavior.

## Verification and failure behavior

Gate failures require fixing the manifest or a documented policy exception; do not bypass gates casually.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Integrate actual Kubernetes schema validation, admission policy, signature verification and immutable promotion.
