# New Product Onboarding: Source to `registry.redhat.io`

**Status:** End-to-end reference runbook  
**Audience:** Product, release engineering, operator, and security teams  
**Scope:** A new Konflux product with container images, OLM operator bundles, an FBC catalog, an IIB index, staging release, and production release  
**Last updated:** December 23, 2026

This document connects the separate onboarding documents into one sequence. It is a planning and implementation guide; the referenced platform repositories and release-service schemas remain authoritative when they change.

## 1. Overview and outcome

At completion, the product has:

- registered product/security metadata and an onboarded delivery team;
- Pyxis repositories in `registry.stage.redhat.io` and `registry.redhat.io`;
- Konflux components that build application images and OLM bundles;
- a validated FBC catalog containing the intended operator packages;
- an IIB index produced by the FBC release pipeline;
- a staging release usable by QE; and
- an approved production release publishing images to `registry.redhat.io`.

The release path depends on the artifact being delivered:

```mermaid
flowchart TD
    SRC[Source repository] --> BUILD[Konflux component build]
    BUILD --> QUAY[Quay BUILD image]
    QUAY --> ADV[rh-advisories container release]
    ADV --> STAGE[registry.stage.redhat.io]
    STAGE --> PROD[Production approval]
    PROD --> REDHAT[registry.redhat.io]

    QUAY --> BUNDLE[Operator bundle]
    BUNDLE --> FBC[FBC catalog build]
    FBC --> IIB[fbc-release / IIB index]
    IIB --> OLM[CatalogSource / OperatorHub]
    OLM --> QE[QE operator installation]
```

For a standalone image, the path ends after the container release. FBC and IIB are only needed when the product must be installed as an OLM operator through OperatorHub.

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
- Snyk scanning for production;
- Jira vulnerability-ticket fields configured for ProdSec; and
- production release approval.

For development or internal testing, the Quay BUILD image can be used directly. To publish to `registry.stage.redhat.io` or `registry.redhat.io`, use the managed `rh-advisories` release pipeline. Direct `podman push` is not the normal supported product-release path for Red Hat registries.

For the full procedure, continue with the sections below. Start at [Phase 2: Define the product and container repositories](#phase-2-define-the-product-and-container-repositories) for a single image, or follow every phase when creating an operator product.

## 3. Required inputs for the full onboarding path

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
| OLM package/channel plan | package names and `stable-<version>` channels | Operator team |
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

## Phase 1: Product Security and team onboarding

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

## Phase 3: Build the images and operator bundles

### 6. Prepare source repositories

For each component repository, provide the source, Dockerfile/container definition, Konflux pipeline configuration, and branch/version convention. For each operator bundle, provide:

```text
bundle/
├── manifests/
│   ├── <operator>.clusterserviceversion.yaml
│   └── <owned-crd>.yaml
└── metadata/
    └── annotations.yaml
```

The CSV must contain:

- the final OLM package and CSV names;
- supported install modes and owned CRDs;
- the correct channel and version;
- controller and other `relatedImages` with immutable digests when required;
- subscription/license/feature metadata; and
- dependencies on other OLM packages where applicable.

Keep package names consistent across:

```text
CSV metadata.name / packageName
FBC package.json
FBC channel entry
FBC RPA allowedPackages
```

### 7. Build and validate component images

Build each controller, bundle, and runtime image through Konflux. Confirm that successful builds produce immutable BUILD pullspecs and that the bundle CSV references the intended image digests.

For every bundle, validate at minimum:

```bash
opm validate bundle/
operator-sdk bundle validate ./bundle
```

Use the repository’s supported validation commands where they differ. Check the rendered bundle rather than only the source YAML.

Record the successful BUILD image digests. The catalog should consume digests, not floating tags.

## Phase 4: Configure Konflux release orchestration

### 8. Create the tenant application and components

In `konflux-release-data`, create the product application and one Component for each buildable artifact. A typical application contains:

- controller components;
- operator bundle components;
- sidecars and base images;
- console/UI images; and
- a separate FBC catalog application/component.

Keep the FBC catalog in a separate application from the container release application. The container application publishes product images; the FBC application builds and releases the operator index.

Use [WORKSPACE_SETUP_GUIDE.md](../WORKSPACE_SETUP_GUIDE.md) for general component concepts and [RHDRFBCApplicationGitOps.md](./RHDRFBCApplicationGitOps.md) for the FBC GitOps pattern.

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

## Phase 5: Build the FBC catalog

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

## Phase 6: Release the catalog to IIB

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

## Phase 7: QE staging validation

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

## Phase 8: Production release to `registry.redhat.io`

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

## Completion checklist

### Product and security

- [ ] Product stream/CPE registered with Product Security.
- [ ] Product Jira project has the `Vulnerability` issue type and all required security fields.
- [ ] ProdSec can create and populate a test vulnerability ticket in the product project.
- [ ] Product/team registered with the approved Red Hat Snyk/SAST service.
- [ ] `SAST_SNYK_LICENSE_KEY` or the current approved equivalent is available to production pipelines.
- [ ] A representative production-mode PipelineRun completes Snyk without a skipped-test exception.
- [ ] Product definition merged.
- [ ] Team onboarding, contacts, permissions, and service accounts confirmed.

### Images and operators

- [ ] Every controller/runtime image builds in Konflux.
- [ ] Every operator bundle validates.
- [ ] CSV package names, channels, dependencies, and `relatedImages` are correct.
- [ ] BUILD digests are recorded and reproducible.

### Registry and release configuration

- [ ] Pyxis staging repositories exist.
- [ ] Pyxis production repositories exist.
- [ ] Constraints and staging/production Enterprise Contract policies are merged.
- [ ] Container staging and production RPAs are configured.
- [ ] FBC application, component, PAC, FBC RPA, and ReleasePlan are configured.

### Catalog and IIB

- [ ] Catalog contains only approved OLM packages.
- [ ] `make validate` and FBC validation pass.
- [ ] FBC release succeeds and produces an IIB index.
- [ ] Red Hat QE staging access (VPN/proxy, registry credentials, and cluster pull credentials) is confirmed, or a no-VPN mirror plan is prepared.
- [ ] QE can discover and install the operators from the IIB index.
- [ ] Every index/CSV image digest is available to the QE cluster or mirror.

### Production

- [ ] QE and product approvals are complete.
- [ ] Production release succeeds.
- [ ] Images are pullable from `registry.redhat.io` by digest.
- [ ] Production catalog/index and release notes are archived with the release evidence.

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
