# New Product Onboarding: Source to `registry.redhat.io`

**Status:** End-to-end reference runbook  
**Audience:** Product, release engineering, platform, QE, and security teams
**Scope:** A new product/team onboarding path for one standalone container image, from product registration and Konflux tenant creation through Pyxis/Cicada, staging, and production release
**Last updated:** December 23, 2026

This document connects the separate onboarding documents into one sequence. It is a planning and implementation guide; the referenced platform repositories and release-service schemas remain authoritative when they change.

## 1. Overview and outcome

At completion, the standalone-image product has:

- registered product/security metadata and an onboarded delivery team;
- Pyxis repositories in `registry.stage.redhat.io` and `registry.redhat.io`;
- a Konflux Component that builds and attests the image;
- a staging release usable by QE; and
- an approved production release publishing images to `registry.redhat.io`.

The release path depends on the artifact being delivered:

```mermaid
flowchart TD
    TEAM[Team and product registration] --> TENANT[Konflux tenant via GitOps]
    TENANT --> SRC[Source repository and Konflux Component]
    SRC --> BUILD[Konflux component build]
    BUILD --> QUAY[Quay BUILD image]
    QUAY --> PIPE{Approved release pipeline}
    PIPE --> ADV[rh-advisories]
    PIPE --> PUSH[rh-push-to-registry-redhat-io]
    ADV --> STAGE[registry.stage.redhat.io]
    PUSH --> STAGE
    STAGE --> PROD[Production approval]
    PROD --> REDHAT[registry.redhat.io]

    QUAY --> BUNDLE[Operator bundle]
    BUNDLE --> FBC[FBC catalog build]
    FBC --> IIB[fbc-release / IIB index]
    IIB --> OLM[CatalogSource / OperatorHub]
    OLM --> QE[QE operator installation]
```

For a standalone image, the path ends after the container release. FBC and IIB are only needed when the product must be installed as an OLM operator through OperatorHub; that work is isolated in the optional appendix.

The build registry, staging registry, production registry, FBC catalog image, and IIB index are different artifacts and must not be treated as interchangeable.

## 2. Shortcut: release a single standalone image

If the requirement is only to publish one controller, runtime, sidecar, console, or other standalone image, use the container-release path:

```text
Build image in Konflux
        ↓
Quay BUILD image
        ↓
Pyxis repository and product mapping
        ↓
rh-advisories ReleasePlan
        ↓
registry.stage.redhat.io
        ↓
Production approval
        ↓
registry.redhat.io
```

The build itself must be represented by a Konflux Component. An existing GitHub Actions build that pushes to Quay is not automatically a Red Hat registry release; for the managed Red Hat path, the image build and its release metadata must be visible to Konflux.

### Choose the container release pipeline

There are two supported release patterns. Confirm the correct pattern, product metadata, and pipeline revision with Release Engineering before creating the RPA.

| Pipeline | Use when | Product/security implications |
|---|---|---|
| `rh-advisories` | Customer-facing, advisory/errata-backed, or normal GA product content | Standard product release path; requires advisory metadata, ProdSec stream/CPE, SBOM/Atlas integration, and the full production compliance/review flow |
| `rh-push-to-registry-redhat-io` | Internal/development content or an image that does not need an advisory, where Release Engineering approves direct registry publication | Lighter path; does not create an advisory and does not use the advisory release-notes section, but still requires Pyxis, Konflux, RPA, Enterprise Contract, registry permissions, and staging/production approval |

For internal or development-only images, Release Engineering may direct the team to use the shared Employee SKU engineering ID `1037` with `rh-push-to-registry-redhat-io`. This is not a universal bypass: confirm that the image qualifies, that the SKU is still valid, and that the target registry/repository is approved. Do not use `1037` for customer-facing product content without explicit Release Engineering and Product Security direction.

The pipeline choice is a release-policy decision, not a way to avoid security requirements. In both cases, the image must pass the applicable Enterprise Contract policy, and production must have the required vulnerability scanning, registry access, approvals, and traceability. The direct-push pipeline avoids advisory/CPE work only when Release Engineering confirms that advisory management is not required.

This path does not require:

- an OLM operator bundle;
- an FBC catalog;
- an IIB index;
- a CatalogSource; or
- OperatorHub integration.

It still requires:

- a Pyxis repository definition for the image;
- a Konflux Component and successful build;
- staging and production ReleasePlanAdmission mappings;
- applicable Enterprise Contract and security validation;
- Snyk scanning for production where required by the selected production policy;
- Jira vulnerability-ticket fields configured for ProdSec when the product is subject to ProdSec vulnerability management; and
- production release approval.

For development or internal testing, the Quay BUILD image can be used directly. To publish to `registry.stage.redhat.io` or `registry.redhat.io`, use the approved managed release pipeline. Direct `podman push` is not the normal supported product-release path for Red Hat registries.

### Minimum standalone-image path

The minimum implementation is:

1. Register the image repository in Pyxis.
2. Onboard the Konflux tenant and create an Application/Component pointing to the source repository.
3. Build and attest the image in Konflux; record the immutable BUILD digest.
4. Create an RPA using the pipeline approved for the image (`rh-advisories` or `rh-push-to-registry-redhat-io`).
5. Create the tenant-side ReleasePlan that points the Application at the RPA.
6. Pass the applicable Enterprise Contract and release checks.
7. Release to `registry.stage.redhat.io` and validate with Red Hat QE.
8. For production, complete the selected pipeline’s approvals and release to `registry.redhat.io`.

The full product/CPE/ProdSec path is required when the image is customer-facing, advisory-backed, or otherwise classified as product content. For an internal image using `rh-push-to-registry-redhat-io`, the RPA and policy may use the lighter approved metadata, but the exact requirements must come from Release Engineering.

### Effort and review-cycle expectation

Do not use the standalone-image estimate for an operator product. They are materially different onboarding scopes:

| Scope | Includes | Realistic elapsed estimate | Active engineering effort |
|---|---|---:|---:|
| Standalone image, existing onboarded product/tenant | Konflux image build, Pyxis mapping, RPA, Enterprise Contract, staging, and production registry release | **~3–6 weeks** | **~1–2 weeks**, plus reviews and validation |
| Standalone image, new product/team onboarding | Tenant, Pyxis, security, Jira, Snyk, RPA/ECP, staging, and production approval | **~6–12 weeks** | **~2–4 weeks**, plus review queues and external dependencies |
| Full operator product | Images, OLM bundles, FBC catalog, IIB index, OLM/CatalogSource integration, end-to-end staging validation, and production release | **~2–3 months** | Significant engineering, debugging, and cross-team coordination |

`storage-cert-harness` currently has **none of the onboarding prerequisites**: no Konflux tenant, no onboarded delivery team, no product/engineering ID, no registered Red Hat product/Pyxis product definition, and no ProdSec/security setup. The existing-product estimate does not apply. Even if it uses the lighter approved `rh-push-to-registry-redhat-io` pipeline, plan it as new product/team onboarding: approximately **6–12 weeks elapsed**, subject to team and tenant creation, product-ID assignment, Pyxis, Release Engineering, security, staging, and production approval queues.

#### Standalone-image planning breakdown

These ranges are approximate elapsed time per workstream. Several can run in parallel, so they should not simply be added together:

| Workstream | Typical elapsed time | Main dependency or gate |
|---|---:|---|
| Product registration and engineering-ID assignment | **1–4+ weeks** | Product management/PMM and Release Engineering approval; required metadata before product release configuration |
| Delivery-team onboarding and access | **1–3 weeks** | Team ID, GitLab/release-data access, Konflux roles, and named owners |
| Konflux tenant request and GitOps onboarding | **1–3 weeks** | Platform-team review, namespace/RBAC sync, Quay and service-account setup |
| Pyxis/product repository registration | **1–3 weeks** | Pyxis/Cicada MR review, CODEOWNERS approval, registry provisioning and staging propagation |
| ProdSec stream/CPE registration | **2–6+ weeks** | Product Security response and `product-definitions` MR; required for advisory-backed production content |
| Jira vulnerability workspace setup | **1–4 weeks** | Jira admin/service-ticket work and ProdSec test-ticket validation |
| Snyk/SAST onboarding | **1–4 weeks** | License/API credential, secret setup, pipeline access, and successful non-skipped scan |
| Konflux Component and first successful build | **1–2 weeks** | Pipeline configuration, permissions, attestation, and build debugging |
| RPA, ECP, and tenant ReleasePlan | **1–3 weeks** | Release Engineering, ProdSec, and CODEOWNERS review |
| Staging release and QE validation | **1–2 weeks** | VPN/registry access, credentials, image availability, and test results |
| Production release approval | **1–3 weeks** | Final compliance evidence, approvals, release window, and registry publication |

For a new product, the longest critical path is usually tenant/Pyxis onboarding plus security and release-policy approvals—not the container build itself. A direct-push/internal pipeline may reduce advisory-specific work, but it does not remove tenant, Pyxis, RPA, Enterprise Contract, registry, review, or staging gates. Confirm the applicable ProdSec, Jira, and Snyk requirements with Release Engineering rather than assuming they are waived.

The previously cited “about one week” estimate should not be used for end-to-end onboarding. That figure may represent only hands-on configuration or a support-ticket window, assuming that the product/engineering ID, team, security metadata, repository access, tenant access, and reviewers already exist. It does not include the full approval flow for a new product such as `storage-cert-harness`.

For a new standalone product, the usual critical sequence is:

```text
Product registration / engineering-ID assignment
        ↓
Team and Konflux tenant onboarding
        ↓
Pyxis repository-definition MR and registry provisioning
        ↓
RPA / ECP / ReleasePlan MR review
        ↓
First Konflux build and staging release
        ↓
QE and security validation
        ↓
Production promotion approval
```

Some work can run in parallel, but the queue time compounds because the RPA normally cannot be validated against a repository that has not been registered, staging cannot be validated before the release configuration is merged, and production promotion cannot begin before staging evidence is accepted. There is no general fast lane that bypasses these core registry, compliance, and approval requirements.

The full-operator estimate reflects the practical RHDR experience and should be used for planning. Time is commonly spent on:

- FBC package, channel, and upgrade-graph configuration;
- IIB/FBC release pipeline setup and troubleshooting;
- OLM installation and CatalogSource validation;
- staging validation of the complete image/catalog/operator chain;
- repeated Release Engineering, ProdSec, and operator-foundry reviews;
- security, registry, and Jira integration issues; and
- learning Konflux, Tekton, FBC, and release-data conventions when the team is new to them.

These are planning ranges, not service-level commitments. Review queues, missing permissions, failed validation, product-security registration, and changes discovered during staging can extend either timeline—especially the full operator path.

For the standalone-image procedure, continue with Phase 1 through Phase 6. The operator/FBC/IIB work is intentionally excluded from that flow and begins only in the optional appendix.

## 3. Required inputs for new standalone-product onboarding

Collect these before opening implementation MRs:

| Input | Example | Owner |
|---|---|---|
| Product name and short name | `Red Hat Disaster Recovery` / `rhdr` | Product team |
| Product version and OCP version | `4.22` | Product/release team |
| Product EngID and team ID | `1119` / `<team-id>` | PMM/release engineering |
| Jira project and security component | `VIRTDR` / `Security` | Product Security |
| Product contacts | Doc Owner, Image Owner, Product Manager | Product team |
| Git repositories | controller, bundle, UI, catalog repositories | Engineering |
| Component inventory | controllers, bundles, sidecars, base images, console | Engineering |
| OLM package/channel plan | Only if the product will later be delivered as an operator | Operator team |
| Target registries and repository names | `registry.redhat.io/<namespace>/<image>` | Release engineering |
| Release policy | Tech Preview, GA, subscriptions, terms | Product/release team |

Do not guess registry paths or OLM package names. Derive them from the product definition, release configuration, and bundle CSV metadata.

## Product maturity and release-level requirements

Select the product maturity level before creating the Pyxis definition and release policies. The level controls the required metadata, documentation quality, contacts, QE evidence, and production gates. Use the exact release-category value accepted by the current Pyxis schema; the examples below use the RHDR/RHODF conventions.

| Requirement | Tech Preview | Generally Available (GA) |
|---|---|---|
| Pyxis release category | `Tech Preview` | `Generally Available` |
| Registry flow | BUILD → staging; production may follow approved preview release | BUILD → staging QE → production `registry.redhat.io` |
| Documentation | Product landing page and installation/known-issues documentation may be marked in progress, but must be usable by QE | Published product, installation, upgrade, security, support, and troubleshooting documentation |
| Contacts | Team DL may temporarily cover Doc Owner/Image Owner; Product Manager and QE owner should be identified | Named Doc Owner, Image Owner, Product Manager, QE/support owner, and release/errata contact |
| QE flow | Staging release, install/upgrade validation, acceptance evidence, and explicit preview limitations | Full staging qualification, upgrade/rollback evidence, supportability checks, and release sign-off |
| Security | Staging may use documented Enterprise Contract exceptions, including a temporary Snyk exception | Snyk/SAST must complete; no skipped-test exception; ProdSec/CPE and Jira vulnerability workflow must be verified |
| Terms/subscription | Set `requires_terms` according to the preview distribution policy | Final terms, subscription, entitlement, and customer-facing policy must be approved |
| Release configuration | Stage RPA/ReleasePlan may be sufficient while production onboarding is pending | Separate production RPA/ReleasePlan, production ECP, ProdSec stream/CPE, and production approvals are required |
| Operator delivery | FBC/IIB is optional unless the preview is installed through OperatorHub | FBC/IIB and OperatorHub validation are required when the product is distributed as an OLM operator |

For any intermediate level or program-specific category, confirm the mapping with PMM, Product Security, Pyxis, and release engineering before opening the MR. Do not assume that a staging pass means the product is GA-ready.

> **Staging access assumption:** `registry.stage.redhat.io` is the Red Hat staging registry used by Red Hat QE. Direct access normally requires Red Hat network/VPN access, proxy configuration where applicable, registry credentials, and cluster pull credentials. QE teams without that access must use the mirror-and-IDMS workflow described in [`rhdr-catalog/docs/QE-DELIVERY.md`](../../rhdr/rhdr-catalog/docs/QE-DELIVERY.md); do not distribute private staging pullspecs as if they were public images.

### Required documentation and contacts by level

At minimum, collect and publish the following before release:

- product overview and supported-version matrix;
- installation, upgrade, uninstall, and rollback instructions;
- image/operator prerequisites and required subscriptions;
- known limitations and preview/GA support boundaries;
- security and vulnerability-reporting instructions;
- QE test plan, environment, results, and sign-off owner;
- documentation owner and URL;
- image owner and release owner;
- Product Manager and Product Security contact; and
- support/errata contact and escalation channel.

For Tech Preview, unresolved items must be explicitly labeled with an owner and target date. For GA, replace placeholders and team-DL-only ownership with approved named contacts and published support paths.

## Phase 1: Product, team, security, and Konflux onboarding

### 1. Register the product stream

Register the product stream with Product Security and obtain the CPE/stream values required by the release-data validation. Coordinate in the Product Security support channel or with the assigned security architect.

Prepare the product definition with:

- product/version and RHEL target;
- Jira project and default component;
- exact stream and CPE names;
- lifecycle/release category;
- product contacts and documentation links.

Use [prodsec-onboarding.md](./prodsec-onboarding.md) for the detailed ProdSec workflow. The stream rendered by the release-data template must exactly match the stream registered in `product-definitions`.

### 2. Onboard the delivery team

Confirm the team is onboarded through the current Cicada/GitOps process and has:

- GitLab access to the required release-engineering repositories;
- Konflux tenant and namespace access;
- permission to submit MRs to Pyxis/release-data configuration;
- registry credentials or service-account access where required; and
- named owners for product documentation, images, security, and release approval.

Do not confuse the product EngID with the team ID. Both may appear in product and repository configuration, but they serve different purposes.

### Create and verify the Konflux tenant through GitOps

Tenant creation is a platform onboarding action, not something a product build creates automatically. The product team submits a change to the Konflux `tenants-config` Git repository; ArgoCD applies the merged configuration to the Konflux cluster.

For the RHDR environment, the target is:

```text
Cluster:   stone-prod-p02 / stone-prod-p02.hjvn.p1
Tenant:    rhdr-tenant
```

Create or update these source paths in `konflux-release-data/tenants-config`:

```text
cluster/stone-prod-p02/
├── admin/<product>-tenant/
│   ├── namespace.yaml              # namespace definition
│   ├── resource-quota.yaml         # tenant capacity
│   └── limit-range.yaml             # pod/container limits
├── tenants/<product>-tenant/
│   ├── kustomization.yaml
│   ├── rbac.yaml                   # admins/maintainers/contributors
│   └── <product>-<version>.yaml    # Application, Components, ImageRepositories
└── ...

auto-generated/cluster/stone-prod-p02/
└── .../<product>-tenant/            # generated manifests; commit these too
```

The individual YAML filenames vary with the `tenants-config` repository version; the directory roles and generated-manifest requirement are the stable contract.

The tenant infrastructure change must provision or request:

- the namespace, quota, and limit range;
- admin, maintainer, and contributor RBAC;
- CODEOWNERS entries and platform ownership;
- the tenant’s Quay BUILD organization/path;
- service accounts and required registry credentials;
- integration-test and release-service permissions; and
- the correct cluster/environment registration.

After adding the tenant source files, use the repository-supported generator and validations:

```bash
cd tenants-config
./build-single.sh <product>-tenant       # or ./build-manifests.sh
cd ..
tox
```

Review the generated manifests, commit both the source and `auto-generated/` output, and open the GitLab MR. After approval and merge:

1. ArgoCD detects the `tenants-config` change.
2. ArgoCD synchronizes the namespace and tenant resources to the target cluster.
3. Kubernetes creates the namespace, RBAC, quota, and limits.
4. The Konflux controllers reconcile the Application, Components, and ImageRepositories.
5. The product team can create builds in the tenant.

Verify synchronization with platform-provided `oc` access:

```bash
oc get namespace <product>-tenant
oc get resourcequota -n <product>-tenant
oc get rolebinding -n <product>-tenant
oc get applications -n <product>-tenant
oc get components -n <product>-tenant
oc get imagerepositories -n <product>-tenant
```

For RHDR, the existing tenant source is documented as:

```text
tenants-config/cluster/stone-prod-p02/admin/rhdr-tenant/
tenants-config/cluster/stone-prod-p02/tenants/rhdr-tenant/
tenants-config/auto-generated/cluster/stone-prod-p02/.../rhdr-tenant/
```

Only after the namespace is synchronized should the product team create the Application and Components described later in this guide. Creating an Application in the Konflux UI or applying a Component with `oc` does not create or permanently onboard the tenant; GitOps source remains authoritative.

Use [MR_Description_Template.md](./MR_Description_Template.md) for the tenant-onboarding MR, [WORKSPACE_SETUP_GUIDE.md](../WORKSPACE_SETUP_GUIDE.md) for Application/Component registration, and [TENANT_NAMING_AND_FORK_STRATEGY.md](../TENANT_NAMING_AND_FORK_STRATEGY.md) for naming and repository configuration.

### 3. Register the Snyk/SAST scan

Register the product/team with the Red Hat Snyk security-scanning service before requesting production release. The Konflux task is commonly named `sast-snyk-check-oci-ta`; it must be able to authenticate to the approved Red Hat Snyk workspace and scan every applicable image.

Confirm with the security/platform owners:

- the Snyk project or organization mapping for the product;
- the API/license credential required by the approved task version;
- the secret name and namespace/service-account access used by the Konflux pipeline; and
- the list of components covered, including controllers, bundles, sidecars, base images, and console images.

For the current RHDR issue, the missing configuration is reported as `SAST_SNYK_LICENSE_KEY` (the underlying Snyk API token/license must be obtained from the Red Hat Snyk workspace). Configure it in the production build/release secret path before creating or merging the production RPA. Do not put the token in Git, a Dockerfile, a bundle CSV, or a public pipeline parameter.

Staging may intentionally exclude the blocking Snyk rule while onboarding is in progress, but that is only a staging exception. Treat a skipped Snyk task as a production blocker:

```text
staging:  Snyk may be excluded by the staging Enterprise Contract policy
production: Snyk must run successfully; no skipped-test exception
```

Validate this with a real component PipelineRun and confirm the attestation contains a completed Snyk result. A passing Conforma result that relies on `test.no_skipped_tests` being excluded does not prove production readiness.

See [Conforma/VIOLATIONS_ANALYSIS.md](./Conforma/VIOLATIONS_ANALYSIS.md) for the RHDR failure mode and [ConstraintFileStages.md](./ConstraintFileStages.md) for the staging/production policy split.

### 4. Configure the Jira security workspace

ProdSec must be able to create and maintain CVE/vulnerability tickets in the product Jira project. For RHDR, VIRTDR-173 requires the `VIRTDR` project to provide a `Vulnerability` issue type with these fields:

```text
CVE ID
CVSS Score
CWE ID
Downstream Component Name
Embargo Status
Errata ID
Source
Special Handling
Update Stream
Upstream Affected Component
```

The Jira configuration work was tracked through VIRTDR-173 and service ticket `JIRACONFSD-10136`. A story being closed or the fields existing in the project is not sufficient evidence: verify that a ProdSec user can create a `Vulnerability` issue and populate the required fields. Confirm the workflow, field contexts, permissions, and project security settings with the Jira/ProdSec administrators.

Production onboarding is incomplete until this test passes and the evidence is recorded. This requirement is related to, but separate from, the Snyk scan: Snyk detects and reports vulnerabilities; Jira is the downstream system where ProdSec tracks and manages them.

## Phase 2: Define the product and container repositories

### Create the Red Hat registry repositories

Before a release can publish an image, register its delivery repository in Pyxis. The product team does not normally create these repositories with `podman push`; the repository definitions are reviewed and merged in the Pyxis/Cicada GitOps flow, after which Red Hat registry provisioning and staging synchronization occur.

For each image:

1. Add an entry to `products/<product>/<product>.yaml` in `releng/pyxis-repo-configs`.
2. Set the repository path, image type, RHEL version, release category, contacts, product/team metadata, and content-stream tags.
3. Open the Pyxis MR against the origin repository’s `main` branch.
4. Wait for Cicada/schema validation and merge approval.
5. Verify the production path `registry.redhat.io/<product>/<image>` exists.
6. Verify the staging path `registry.stage.redhat.io/<product>/<image>` is available before running the staging RPA.

The repository name in Pyxis must exactly match the RPA mapping:

```yaml
repositories:
  - image_type: "Operator Controller"
    base_rhel_version: "rhel9"
    repository:
      repository: "<product>/<image>"
```

The resulting registry paths are:

```text
registry.stage.redhat.io/<product>/<image>
registry.redhat.io/<product>/<image>
```

For the full Pyxis schema, MR procedure, required fields, propagation timing, and repository validation, use [CreateContainerRepositories.md](./CreateContainerRepositories.md). Do not continue to release configuration until every component image and every bundle `relatedImage` has a corresponding repository entry.

### 4. Create the product definition

Add the product definition under the appropriate product path in `pyxis-repo-configs`, for example:

```text
products/<product-short-name>/<product-short-name>.yaml
```

For each image repository, define at least:

- image type (`Operator Controller`, `Operator Bundle Image`, or other supported type);
- base RHEL version;
- product/team metadata;
- release category and content stream tags;
- contacts and documentation links;
- subscription/terms requirements; and
- the intended Pyxis repository name.

Include every image that will be released. Typical operator products need separate entries for:

```text
operator controller
operator bundle
sidecar/runtime image
console/UI image
base image
```

The bundle is an OLM artifact. It is not a replacement for the controller or other `relatedImages` that the CSV references.

See [CreateContainerRepositories.md](./CreateContainerRepositories.md) for the Pyxis/Cicada procedure and required fields.

### 5. Verify repository naming

Before merging the product definition, build a registry mapping table:

| Purpose | Pullspec pattern |
|---|---|
| Konflux BUILD | `quay.io/<konflux-org>/<product>/<component>` |
| Staging release | `registry.stage.redhat.io/<product>/<image>` |
| Production release | `registry.redhat.io/<product>/<image>` |

Verify that:

- staging and production repository names are present in Pyxis;
- the RPA repository URLs match the product definition exactly;
- controller repositories have the correct naming convention;
- bundle repositories do not accidentally use controller naming; and
- every bundle `relatedImages` path has a corresponding released image repository.

Repository creation is normally completed through a Pyxis/Cicada MR. It is not performed by the Konflux build itself.

## Phase 3: Build the standalone image

### 6. Prepare the image source repository

Provide the source repository, Dockerfile/container definition, Konflux pipeline configuration, and branch/version convention. The image should be reproducible from a reviewed Git revision and must not depend on a developer workstation build.

```text
<image-repository>/
├── Dockerfile or Containerfile
├── .tekton/                         # Konflux PAC/build definitions
└── source/
```

For an existing GitHub Actions image, identify the equivalent Konflux build inputs and move or reproduce the build in a Konflux Component. A successful Quay push from GitHub Actions alone is not evidence that the image is eligible for managed Red Hat registry release.

### 7. Build and attest the image

Build the Component through Konflux and verify the resulting immutable Quay BUILD image, SBOM/attestations, and image digest. Record the digest for the release request.

At minimum, verify:

```bash
skopeo inspect docker://quay.io/<konflux-org>/<product>/<image>@sha256:<digest>
oc get component <component-name> -n <product>-tenant
oc get snapshot -n <product>-tenant
```

The standalone path has no CSV, OLM package, bundle, FBC catalog, or IIB artifact. Those requirements apply only to the optional operator appendix below.

## Phase 4: Configure Konflux release orchestration

### 8. Create the tenant application and Component

In `konflux-release-data`, create the product Application and one Component for the standalone image. The Component must point to the reviewed Git repository, revision, context, Dockerfile, and approved build pipeline.

Use [WORKSPACE_SETUP_GUIDE.md](../WORKSPACE_SETUP_GUIDE.md) for Application/Component registration. The FBC application is not part of this standalone flow.

### 9. Add constraints and Enterprise Contract policies

Add or update the product constraint file and policies before creating RPAs. The configuration must define:

- allowed tenant origin;
- approved policy names;
- allowed source and destination registries;
- required release pipeline and revision;
- staging versus production exclusions; and
- any product-specific package or registry restrictions.

Use [ConstraintFileStages.md](./ConstraintFileStages.md) as the model for the three layers:

```text
constraints → Enterprise Contract policy → ReleasePlanAdmission
```

Validate the configuration with the release-data repository’s schema and integration checks before merging.

### 10. Create the container ReleasePlanAdmission

Create a staging RPA for the container application. It maps every component to its staging repository:

```yaml
kind: ReleasePlanAdmission
spec:
  applications:
    - <product>-<version>
  origin: <product>-tenant
  policy: registry-<product>-stage
  data:
    intention: staging
    mapping:
      components:
        - name: <component-name>
          repositories:
            - url: registry.stage.redhat.io/<product>/<image>
```

Create the production RPA separately. It must use the production policy, production intention, and `registry.redhat.io` repository mappings. Do not merge staging and production RPAs.

Set the RPA pipeline to the approved choice from [Choose the container release pipeline](#choose-the-container-release-pipeline):

```yaml
spec:
  pipeline:
    pipelineRef:
      resolver: git
      # Use the current release-service-catalog path and revision.
      # Select one of:
      #   rh-advisories
      #   rh-push-to-registry-redhat-io
```

The exact `pipelineRef` path, revision, service account, and required parameters are release-service configuration and can change. Copy them from a current approved RPA using the same pipeline; do not invent a path from the pipeline name alone.

### Create the tenant-side ReleasePlan

The RPA is not sufficient by itself. In the tenant’s GitOps configuration, create a `ReleasePlan` that references the product Application and the selected RPA name. The Application must carry the release-plan admission label expected by the release service, for example:

```yaml
metadata:
  labels:
    release.appstudio.openshift.io/releasePlanAdmission: <product>-<version>-stage
```

Create a separate production ReleasePlan pointing to the production RPA. Run the tenant manifest generator, commit the generated output, and verify that the ReleasePlan is synchronized in the tenant namespace before requesting a release.

For the RHDR-specific source paths and the distinction between tenant ReleasePlans and product-side RPAs, see [RHDRReleasePlanAdmissionRequirements.md](./RHDRReleasePlanAdmissionRequirements.md) and [RHDRReleasePlanAndAdmissionImplementation.md](./RHDRReleasePlanAndAdmissionImplementation.md).

## Phase 5: Release and validate the standalone image in staging

After the staging RPA, ECP, and tenant ReleasePlan are merged and synchronized:

1. Trigger or approve the staging Release for the Application.
2. Confirm the image is published to `registry.stage.redhat.io/<product>/<image>`.
3. Validate the image by immutable digest, not only by tag.
4. Run the product’s QE smoke, compatibility, and security tests.
5. Record the Snapshot, Release, digest, test results, and defects.

Red Hat QE normally accesses `registry.stage.redhat.io` through Red Hat VPN/proxy and credentials. A no-VPN QE team must use the approved mirror/IDMS process; this is a container-image handoff, not an FBC/IIB CatalogSource flow.

```bash
skopeo inspect docker://registry.stage.redhat.io/<product>/<image>@sha256:<digest>
```

Do not request production promotion until staging evidence is accepted by the product/QE and release owners.

## Phase 6: Promote the standalone image to production

Before production promotion, verify:

- the selected pipeline is approved (`rh-advisories` or `rh-push-to-registry-redhat-io`);
- product/team/engineering-ID metadata is complete;
- Pyxis production repository exists;
- production RPA, ECP, and tenant ReleasePlan are merged and synchronized;
- required ProdSec, Jira, Snyk, and compliance gates have passed or an explicit policy exception exists;
- staging QE evidence and release notes are complete; and
- Release Engineering and product owners approved promotion.

After release, verify the exact digest:

```bash
skopeo inspect docker://registry.redhat.io/<product>/<image>@sha256:<digest>
```

Archive the production pullspec, digest, Release object, approvals, security results, and documentation link.

## Optional appendix: operator, FBC, IIB, and OperatorHub delivery

The following sections are not part of the standalone-image path. Use them only when the image is being delivered as an installable OLM operator through OperatorHub.

## Appendix Phase 1: Build the FBC catalog

### 11. Create the catalog repository

Create a dedicated catalog repository with a versioned layout:

```text
<product>-catalog/
├── Makefile
├── README.md
├── bundle-images.env
├── image-mappings.env
├── scripts/
├── v<ocp-version>/
│   ├── catalog.Dockerfile
│   └── catalog/
│       └── <olm-package>/
│           ├── package.json
│           ├── channels/stable-<ocp-version>.json
│           └── bundles/<bundle>.json
└── .tekton/
    ├── <catalog>-on-push.yaml
    └── images-mirror-set.yaml
```

The catalog repository should contain only the OLM packages intended for the product index. Runtime/controller images remain `relatedImages` of bundles unless they are independently installable operators.

### 12. Generate and validate catalog JSON

Render each bundle from its immutable BUILD image and generate the package, channel, and bundle JSON. Do not hand-edit generated bundle JSON.

The generated catalog must be checked for:

- exactly the intended package set;
- valid channel heads and upgrade graph;
- correct `olm.package` and `olm.csv.metadata` properties;
- bundle image and `relatedImages` digests;
- allowed registry paths for the target release stage; and
- OCP/FBC validation success.

Typical workflow:

```bash
make update-digests-staging
make validate
make build
```

For a stage-registry catalog after container release, use the repository’s production/stage-release workflow rather than manually replacing pullspecs.

### 13. Configure the FBC Konflux application

Create a separate FBC Application and Component using the FBC builder pipeline:

```yaml
metadata:
  name: <product>-fbc-<version>
  namespace: <product>-tenant
  annotations:
    build.appstudio.openshift.io/pipeline: '{"name":"fbc-builder","bundle":"latest"}'
spec:
  application: <product>-fbc-<version>
  componentName: <product>-fbc-<version>
  source:
    git:
      url: https://gitlab.cee.redhat.com/<group>/<product>-catalog
      revision: main
      dockerfileUrl: catalog.Dockerfile
      context: v<ocp-version>
```

Add build nudges from the bundle Components if the platform configuration requires the FBC to rebuild after bundle updates. Confirm the PAC triggers include catalog and IDMS changes.

## Appendix Phase 2: Release the catalog to IIB

### 14. Create the FBC release configuration

Create a separate FBC RPA and ReleasePlan for the FBC application. The FBC RPA must:

- reference only the FBC application;
- use the FBC Enterprise Contract policy;
- list the exact OLM package names in `allowedPackages`;
- target the correct staging registry/release stream; and
- select the `fbc-release` pipeline.

The relationship is:

```text
FBC Component
  → fbc-builder
  → validate-fbc / Conforma / FIPS checks
  → fbc-release
  → IIB index image
  → CatalogSource / OperatorHub
```

The catalog build image and the IIB index are different. QE installs from the IIB index, not directly from the FBC build image.

### 15. Verify the IIB artifact

After the FBC release succeeds, retrieve the index image from the Release status:

```bash
oc get release -n <product>-tenant \
  -l appstudio.openshift.io/application=<product>-fbc-<version> \
  --sort-by=.metadata.creationTimestamp | tail -1

oc get release <release-name> -n <product>-tenant -o json | \
  jq -r '.status.artifacts.index_image["v<ocp-version>"].index_image_resolved // .status.artifacts.components[0].index_image_resolved'
```

Verify that the index exposes the expected packages and that its bundle/related image references resolve to the intended stage images.

## Appendix Phase 3: QE validation for an IIB operator index

For a Red Hat QE cluster with Red Hat network/VPN access, proxy configuration, and staging credentials, create a CatalogSource using the released IIB pullspec and install the operators from OperatorHub. The cluster also needs credentials to pull the referenced staging bundle and runtime images.

For a QE cluster without Red Hat VPN/staging-registry access, do not point the cluster directly at `registry.stage.redhat.io`. Use the documented mirror workflow instead:

```bash
make prepare-qe-delivery-mirror
```

The mirroring workflow must copy:

- the IIB index;
- all bundle images; and
- every controller, sidecar, console, and other `relatedImages` digest referenced by the index/CSVs.

Apply generated IDMS before the CatalogSource. Then verify:

```bash
oc get catalogsource -n openshift-marketplace
oc get packagemanifests -n openshift-marketplace | grep <product>
oc get csv -A | grep <product>
```

Follow [`rhdr-catalog/docs/QE-DELIVERY.md`](../../rhdr/rhdr-catalog/docs/QE-DELIVERY.md) for the complete mirror and troubleshooting procedure.

## Appendix Phase 4: Production release of operator content

Production release requires separate approval and policy gates. Before triggering it, confirm:

- staging images passed QE and release acceptance;
- production Pyxis repositories exist;
- the production RPA maps every released component correctly;
- the production Enterprise Contract policy is active;
- product/security approvals are complete;
- image and bundle digests are immutable and traceable;
- release notes contain the correct product/version metadata; and
- the IIB/catalog package set matches the approved product definition.

The production flow is normally:

```text
approved Konflux Snapshot/Release
        ↓
production ReleasePlan + ReleasePlanAdmission
        ↓
production Enterprise Contract
        ↓
rh-advisories / fbc-release approval
        ↓
registry.redhat.io/<product>/*
```

After release, verify representative images from the production registry using digest pullspecs. Do not validate only with a mutable tag:

```bash
skopeo inspect docker://registry.redhat.io/<product>/<image>@sha256:<digest>
```

For an operator product, verify both a bundle and every runtime image referenced by its CSV. Verify the production IIB/index artifact separately from the individual image release.

## Standalone-image completion checklist

### Product and security

- [ ] Product name, release level, product/engineering ID, and team ID are approved.
- [ ] Product stream/CPE is registered when using `rh-advisories` or otherwise required by the product policy.
- [ ] Product Jira project has the `Vulnerability` issue type and all required security fields.
- [ ] ProdSec can create and populate a test vulnerability ticket in the product project.
- [ ] Product/team registered with the approved Red Hat Snyk/SAST service.
- [ ] `SAST_SNYK_LICENSE_KEY` or the current approved equivalent is available to production pipelines.
- [ ] A representative production-mode PipelineRun completes Snyk without a skipped-test exception.
- [ ] Product definition merged.
- [ ] Cicada/team onboarding is complete.
- [ ] Konflux tenant exists through `tenants-config` GitOps and ArgoCD synchronization.
- [ ] Team onboarding, contacts, permissions, and service accounts confirmed.

### Image build

- [ ] Standalone image Component points to the reviewed source and Dockerfile.
- [ ] Image builds and is attested in Konflux.
- [ ] BUILD digests are recorded and reproducible.

### Registry and release configuration

- [ ] Pyxis staging repositories exist.
- [ ] Pyxis production repositories exist.
- [ ] Constraints and staging/production Enterprise Contract policies are merged.
- [ ] Release pipeline selected: `rh-advisories` or approved `rh-push-to-registry-redhat-io`.
- [ ] If using the direct-push pipeline, Release Engineering confirmed the image qualifies and the correct engineering/product ID (including Employee SKU `1037` where applicable).
- [ ] Container staging and production RPAs are configured.
- [ ] Tenant-side staging and production ReleasePlans point to the correct RPAs.
- [ ] No FBC/IIB/CatalogSource work is required for this standalone image.

### Staging and production

- [ ] Red Hat QE staging access (VPN/proxy, registry credentials, and cluster pull credentials) is confirmed, or a no-VPN mirror plan is prepared.
- [ ] Staging image is pullable by immutable digest.
- [ ] QE staging tests and release evidence are complete.
- [ ] QE and product approvals are complete.
- [ ] Production release succeeds.
- [ ] Images are pullable from `registry.redhat.io` by digest.
- [ ] Production pullspec, digest, approvals, security results, and release evidence are archived.

## Optional operator checklist

If the product later becomes an OLM operator, also complete the Appendix FBC/IIB/OperatorHub sections and their separate catalog, index, and installation checks.

## Troubleshooting and source documents

| Problem | Start here |
|---|---|
| Product/CPE/stream validation fails | [prodsec-onboarding.md](./prodsec-onboarding.md) |
| ProdSec cannot create CVE/vulnerability tickets | Jira configuration tracked by [VIRTDR-173](https://redhat.atlassian.net/browse/VIRTDR-173) and service ticket `JIRACONFSD-10136` |
| Registry repository or Pyxis issue | [CreateContainerRepositories.md](./CreateContainerRepositories.md) |
| Constraint, ECP, or RPA validation fails | [ConstraintFileStages.md](./ConstraintFileStages.md) |
| FBC component or catalog issue | [RHDRFBCApplicationGitOps.md](./RHDRFBCApplicationGitOps.md) |
| Bundle/catalog digest issue | [RHDRCatalog.md](./RHDRCatalog.md) and the catalog repository README |
| QE cannot install from OperatorHub | [`rhdr-catalog/docs/QE-DELIVERY.md`](../../rhdr/rhdr-catalog/docs/QE-DELIVERY.md) |
| Individual image verification | [TestingBuildsDeliverables/VerifyBuildImages.md](../TestingBuildsDeliverables/VerifyBuildImages.md) |

When this runbook conflicts with a current Konflux, release-service, Pyxis, or Product Security schema, follow the current platform schema and update this runbook with the discovered change.
