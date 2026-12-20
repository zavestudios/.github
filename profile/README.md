# ZaveStudios

I’m [Xavier Lopez](https://xavierlopez.me/). I built and operate ZaveStudios, a Kubernetes platform running on my own hardware. I use it to test which deployment decisions application teams can make safely and which ones the platform should enforce.

## Follow a release

Rigoberta is a Rails app. Its [workload contract](https://github.com/zavestudios/rigoberta/blob/main/zave.yaml) requests public HTTP access, PostgreSQL storage and rolling updates. The [build workflow](https://github.com/zavestudios/rigoberta/blob/main/.github/workflows/image-build.yml) calls a [shared pipeline](https://github.com/zavestudios/platform-pipelines/blob/main/.github/workflows/container-build-dispatch.yml) that sends the new image digest to the GitOps repository for promotion.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zavestudios/.github/main/profile/delivery-dark.png">
  <img width="960" src="https://raw.githubusercontent.com/zavestudios/.github/main/profile/delivery.png" alt="GitHub Actions proposes an update to Git. Inside the k3s cluster, Flux reads Git to reconcile platform resources and Argo CD reads Git to reconcile tenant workloads.">
</picture>

Flux manages the platform, including Argo CD itself. Argo CD applies tenant changes once they merge into Git. When a build succeeds but the old version keeps serving traffic, I [compare the contract, Git and the running workload](https://zavestudios.com/operations/) to find where the release stopped.

## Explore the implementation

| Engineering question | Start here |
| --- | --- |
| How do I rebuild the cluster on my own hardware? | [Terraform and libvirt](https://github.com/zavestudios/kubernetes-platform-infrastructure/blob/main/terraform-libvirt/main.tf) |
| What can a workload request? | [Contract schema](https://github.com/zavestudios/platform-docs/blob/main/_platform/CONTRACT_SCHEMA.md) · [Repository generator](https://github.com/zavestudios/zave-cli/blob/main/src/zave/generator.py) |
| Where do image checks and signing happen? | [Shared build workflow](https://github.com/zavestudios/platform-pipelines/blob/main/.github/workflows/container-build.yml) · [Image factory example](https://github.com/zavestudios/image-factory/tree/main/example-tenant-app) |
| What happens when a worker dies mid-job? | [PostgreSQL job leases and recovery](https://github.com/zavestudios/oracle/blob/main/src/oracle/worker.py) |

## Engineering notes

- [How a request reaches a workload through an outbound tunnel](https://zavestudios.com/architecture/substrate-and-ingress/)
- [Why Flux manages the platform and Argo CD manages applications](https://zavestudios.com/architecture/inside-the-cluster/)
- [Where a trace can disappear in the OpenTelemetry Collector](https://zavestudios.com/studies/observability-and-policy/otlp-and-the-collector-pipeline/)

[Platform documentation](https://zavestudios.com/) · [Architecture handbook](https://github.com/zavestudios/platform-docs) · [My GitHub profile](https://github.com/eckslopez)
