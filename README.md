> [!WARNING]
> **Deprecated and archived.** This repository is no longer maintained or deployed.
> The platform is now managed with CloudFormation, Flux and Crossplane, starting from
> [core-bootstrap](https://github.com/LogisticsPet/core-bootstrap).
> See the [documentation](https://docs.logisticsonline.nl).

![build](https://github.com/LogisticsPet/cdk-tf-infra-stacks/actions/workflows/build.yml/badge.svg?branch=main)

## CDKTF Infrastructure Stack

CDKTF (TypeScript) that provisions the bootstrap layer of the Logistics platform: network, DNS, an EKS Auto Mode cluster and Flux.
Everything that runs on top of that is reconciled by Flux from the [gitops-seed](https://github.com/LogisticsPet/gitops-seed) repository.

---

## What This Stack Owns

`main.ts` creates one platform, `core`, which consists of these Terraform stacks:

| Stack | Creates | Implementation |
|---|---|---|
| `core-route53-zone` | Public Route53 hosted zone for `<STAGE>.<ROOT_DOMAIN>` | [`terraform-aws-route53`](https://github.com/LogisticsPet/terraform-aws-route53) |
| `core-cloudflare-dns` | NS records in Cloudflare that delegate the subdomain to Route53 | [`terraform-cloudflare-dns-records`](https://github.com/LogisticsPet/terraform-cloudflare-dns-records) |
| `core-vpc` | VPC `10.0.0.0/16` with public, private and intra subnets, NAT and flow logs | [`terraform-aws-vpc`](https://github.com/LogisticsPet/terraform-aws-vpc) |
| `core-core-eks` | EKS cluster `core-eks` in Auto Mode, with subnet and security group discovery tags | [`terraform-aws-eks`](https://github.com/LogisticsPet/terraform-aws-eks) |
| `core-flux-image-iam-role` | IRSA role for the Flux image-reflector controller | `IamRoleForKubernetesSA` |
| `core-crossplane-aws-iam-role` | IRSA role for the Crossplane AWS IAM provider | `IamRoleForKubernetesSA` |
| `core-flux` | Flux controllers (Helm), Git SSH secret, `platform-vars` ConfigMap | `FluxStack` |
| `core-flux-config` | Flux `GitRepository` and `Kustomization` resources | `FluxConfigStack` |
| `core-cleanup` | Script that runs before the cluster is destroyed | `CleanupStack` |

Nodes come from EKS Auto Mode: the module enables the built-in `general-purpose` node pool and there are no managed node groups.

### Bootstrap IAM roles

These are the only two IRSA roles created here. Platform tool roles are created in the cluster by Crossplane.

| Role | Policy | Trusted service account |
|---|---|---|
| `<STAGE>-flux-image-reflector-irsa` | `AmazonEC2ContainerRegistryReadOnly` | `flux-system:image-reflector-controller` |
| `<STAGE>-crossplane-aws-provider-irsa` | `AdministratorAccess` | `crossplane-system:provider-aws-iam*` (wildcard, because Crossplane adds a hash suffix) |

---

## What Flux Deploys

`core-flux-config` points Flux at the `main` branch of the GitOps repository and creates five `Kustomization` resources.
Each one waits for the one before it.

| Order | Kustomization | Path in gitops-seed | Contents |
|---|---|---|---|
| 1 | `platform-bootstrap` | `platforms/<STAGE>/platform-bootstrap` | Crossplane |
| 2 | `platform-providers` | `platforms/<STAGE>/platform-providers` | Crossplane AWS IAM provider |
| 3 | `platform` | `platforms/<STAGE>/platform` | Node configuration, cert-manager, external-dns, Istio, network policies, IAM roles for the tools |
| 4 | `platform-post` | `platforms/<STAGE>/platform-post` | cert-manager `ClusterIssuer` |
| 5 | `apps` | `platforms/<STAGE>/apps` | Application workloads (none yet) |

The shared manifests live in `base/` in gitops-seed, mainly in `base/platform/`. Platform tools are added there, with no change to this repository.

### Platform variables

Flux replaces `${VAR}` placeholders in the manifests with values from the `platform-vars` ConfigMap, which `FluxStack` writes:

| Group | Variables |
|---|---|
| Environment | `ENV_PREFIX` (equals `STAGE`), `AWS_ACCOUNT_ID`, `AWS_REGION` |
| Cluster | `CLUSTER_NAME`, `VPC_ID`, `EKS_NODE_ROLE_NAME` |
| IAM | `OIDC_PROVIDER_ARN`, `OIDC_PROVIDER_URL`, `CROSSPLANE_ROLE_ARN`, `FLUX_IMAGE_ROLE_ARN` |
| DNS | `HOSTED_ZONE_ID`, `HOSTED_ZONE_ARN` |
| Certificates | `CERT_ISSUER_NAME` (`<STAGE>-acme-cert-issuer`), `ACME_EMAIL`, `ACME_SERVER` |

---

## Directory Structure

```
main.ts                          Entry point: reads env vars, configures providers
deployer.js                      Runs cdktf deploy or destroy for one platform
platforms/
  CorePlatform.ts                Wires all stacks together, configures S3 state
stacks/
  CustomTerraformStack.ts        Base class that records cross-stack dependencies
  aws/
    VirtualPrivateCloud.ts
    ElasticKubernetesService.ts
    Route53HostedZone.ts
    IamRoleForKubernetesSA.ts    Generic IRSA role
  cloudflare/
    CloudFlareDnsRecords.ts
  kubernetes/
    FluxStack.ts                 Flux controllers, SSH secret, platform-vars
    FluxConfigStack.ts           GitRepository and Kustomizations
    CleanupStack.ts              Pre-destroy cleanup
util/
  constants.ts                   Cluster name, CIDR, GitOps path, role names
__tests__/
  CorePlatform.test.ts           Jest tests and snapshots
```

---

## Prerequisites

- Node.js at the version in `engines.node` in `package.json`
- Terraform 1.14.8, the exact version the LogisticsPet modules require
- AWS CLI, plus AWS credentials in the environment
- An existing S3 bucket for Terraform state
- A Cloudflare zone for the root domain, and an API token that can edit its DNS records
- An SSH deploy key for the GitOps repository, stored in AWS Secrets Manager: the private key and the `known_hosts` content as two secrets

## Environment Variables

| Variable | Description |
|---|---|
| `STAGE` | Environment name, used in the subdomain, role names, state keys and GitOps path (`core`) |
| `ROOT_DOMAIN` | Apex domain managed in Cloudflare |
| `S3_BACKEND_BUCKET` | Terraform state bucket |
| `AWS_REGION` | Region for all AWS resources |
| `AWS_ACCOUNT_ID` | AWS account ID, passed to Flux to build IAM ARNs |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token |
| `GITOPS_REPO_URL` | SSH URL of the GitOps repository, `ssh://git@github.com/<owner>/<repo>` |
| `ACME_EMAIL` | Contact email for the ACME account |
| `ACME_SERVER` | ACME directory URL |
| `FLUX_SSH_PRIVATE_KEY_SECRET_ID` | Optional. Defaults to `logistics/flux/ssh-private-key` |
| `FLUX_SSH_KNOWN_HOSTS_SECRET_ID` | Optional. Defaults to `logistics/flux/ssh-known-hosts` |

`main.ts` does not validate these, so a missing value is not reported there. `AWS_ROLE_ARN` is read but not used.

State for each stack is stored under `<STAGE>/<AWS_REGION>/<stack>.tfstate`.

---

## Deploy and Destroy

```bash
npm install
npm run get           # generate provider bindings into .gen/
npm run deploy core
```

The argument selects the platform, so `core` deploys every `core-*` stack. It is not the value of `STAGE`.
Stacks are applied in dependency order: DNS and network, then EKS, the IAM roles, Flux, the Flux resources and the cleanup stack.
Deploy runs with `--auto-approve`.

```bash
npm run destroy core
```

Destroy runs in reverse order and also needs `kubectl` and `jq`. Run it with an identity that has access to the cluster.
Before the cluster is removed, the cleanup script:

1. Suspends the Flux Kustomizations
2. Deletes the Crossplane IAM resources, so the AWS roles and policies are not orphaned
3. Deletes the `istio-ingress` HelmRelease and polls, for up to about 7 minutes, until its load balancer is gone, so the VPC subnets can be deleted

`FluxStack` then strips finalizers from the Flux resources before uninstalling Flux.

### GitHub Actions

| Workflow | Trigger | Does |
|---|---|---|
| `build.yml` | Push or pull request to `main` | Tests and synth |
| `lint.yml` | Pull request to `main` | ESLint |
| `deploy.yml` | Manual | Deploy or destroy |

`deploy.yml` passes its `stage` input both as `STAGE` and as the platform argument, so only `core` matches any stack.

---

## Local Development

```bash
npm install
npm run get
npm run lint
npm test
STAGE=core ROOT_DOMAIN=example.com S3_BACKEND_BUCKET=example-bucket AWS_REGION=eu-central-1 npm run synth
```

`synth` writes Terraform JSON to `cdktf.out/` and needs no AWS or Cloudflare credentials.

