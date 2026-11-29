# Changelog

All notable changes to this project are documented in this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/) with **infra-impact
semantics**: PATCH for in-place tweaks and docs, MINOR for new resources or
modules, MAJOR for anything that destroys, recreates, or renames an existing
resource. `make release-check` prints the same three lines against the current
`VERSION`.

Add entries under `[Unreleased]` as you work. Do not edit the version headings
by hand: `make release-<level>` renames `[Unreleased]` to the new version and
re-seeds an empty `[Unreleased]` block above it.

`[Unreleased]` is for *changes since the last release only*.

This changelog is the **only** place in the repo that records dated history or
deployment state. Every other document — `README.md`,
`docs/MODULES_DEPENDENCY.md`, the module READMEs and the `bootstrap-backend/`
runbooks — describes how to provision, never what is currently provisioned. Keep
it that way: status notes rot, and a reader who trusts one plans from a false
premise.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.0.83] - 2026-11-29

### Added

### Changed

### Fixed

- `foundry-resource`: storage network access defaults to Deny to satisfy
  tenant policy "Storage accounts should restrict network access".

## [0.0.82] - 2026-11-11

### Added

- Module 15 (`foundry-resource`): "Storage Blob Data Contributor" on the
  Foundry storage account for the Terraform SP and `foundry_user_object_id`.

### Changed

- Module 15 (`foundry-resource`): Foundry storage network default action is
  `Allow`, so the Portal can browse the container.

### Fixed

## [0.0.81] - 2026-11-11

### Added

### Changed

- Module 15 (`foundry-resource`): enable shared key access on the Foundry
  storage account.

### Fixed

## [0.0.80] - 2026-11-09

### Added

- Module 15 (`foundry-resource`): blob container `cnt-<workload>ai` in
  the Foundry storage account, output as `storage_container_name`.
  `aif-resource-destroy.yml` deletes it with the account.

### Changed

### Fixed

## [0.0.79] - 2026-11-09

### Added

- Module 15 (`foundry-resource`): a storage account
  `st<workload>ai<env><region>` per Foundry resource, in the same region,
  with "Storage Blob Data Contributor" for the shared UAMI.
  `aif-resource-destroy.yml` deletes it with the Foundry resource.

### Changed

### Fixed

## [0.0.78] - 2026-11-06

### Added

- Module 20 (`language`): an Azure AI Language resource in the ai RG, with
  "Cognitive Services User" for the shared UAMI. Run `make apply-language`.
- `lang-create.yml` and `lang-destroy.yml` reusable workflows for module 20.

### Changed

- `all-destroy.yml` destroys module 20. `kv-destroy.yml` and
  `foundry-destroy-all.yml` refuse to start while module 20 holds resources.

### Fixed

## [0.0.77] - 2026-11-04

### Added

### Changed

### Fixed

- Module 08 (`storage`): set the storage firewall to `Deny` with the
  `AzureServices` bypass. Tenant policies requiring restricted network access
  rejected the create with `RequestDisallowedByPolicy`. Existing accounts
  update in place.

## [0.0.76] - 2026-11-03

### Added

- Module 19 (`web-iq`): a global Microsoft Web IQ account in the ai RG.
  Run `make apply-web-iq`. Requires a subscription enabled for Web IQ and
  the `Microsoft.WebIQ` provider registered.
- `wiq-create.yml` and `wiq-destroy.yml` reusable workflows for module 19.

### Changed

- `all-destroy.yml` destroys module 19. `kv-destroy.yml` and
  `foundry-destroy-all.yml` refuse to start while module 19 holds resources.
- `docs/INITIAL_SETUP.md`: registers the `Microsoft.WebIQ` provider and
  labels each RBAC heading as user or SP.

### Fixed

## [0.0.75] - 2026-11-01

### Added

### Changed

- **Breaking:** module 17 and 18 state moves to
  `document-intelligence/<region>` and `ai-search/<region>`, so a new region
  adds a resource instead of replacing the existing one. Destroy existing
  Document Intelligence and AI Search resources before upgrading.
- `di-create.yml`, `di-destroy.yml`, `srch-create.yml` and
  `srch-destroy.yml` take an optional `location` input.

### Fixed

## [0.0.74] - 2026-11-01

### Added

### Changed

- Modules 17 and 18 use `TF_VAR_foundry_location` when set, falling back to
  `TF_VAR_location`. Their workflows read it from the Actions variables.

### Fixed

## [0.0.73] - 2026-11-01

### Added

- Module 18 (`ai-search`): an AI Search service in the ai RG and its Blob
  (LRS) storage account. Run `make apply-ai-search`.
- `srch-create.yml` and `srch-destroy.yml` reusable workflows for module 18.

### Changed

- Root 01, not root 17, grants the Terraform SP "Storage Blob Data
  Contributor" on the ai RG, including `make apply-resource-group
  PURPOSE=ai`.
- `all-destroy.yml`, `kv-destroy.yml` and `foundry-destroy-all.yml` cover
  module 18.
- Renamed `aif-create.yml` and `aif-destroy.yml` to `aif-resource-create.yml`
  and `aif-resource-destroy.yml`. Callers must update their `uses:` paths.

### Fixed

## [0.0.72] - 2026-11-01

### Added

- Module 17: a `st<workload>di<env><region>` storage account with a
  `training` container for custom models, CORS for Document Intelligence
  Studio, and blob grants for the resource identity, the shared UAMI and the
  optional `TF_VAR_di_user_object_id`.

### Changed

### Fixed

## [0.0.71] - 2026-10-31

### Added

- `di-create.yml` and `di-destroy.yml` workflows apply or destroy module 17
  `document-intelligence`.

### Changed

### Fixed

## [0.0.70] - 2026-10-31

### Added

- Module 17 `document-intelligence`: an Azure AI Document Intelligence
  resource in the ai RG, Entra ID only, with the shared UAMI granted
  "Cognitive Services User".
- `docs/INITIAL_SETUP.md`: "Cognitive Services User" and "Cognitive Services
  Contributor" grants for the user and the SP.

### Changed

- `make apply`, `make destroy` and `make validate` include module 17.
- `kv-destroy.yml` and `foundry-destroy-all.yml` refuse to start while module
  17 holds resources; `all-destroy.yml` plans its destroy.

### Fixed

- `docs/INITIAL_SETUP.md`: stale module and role counts, the Bot Service
  provider row, and lines over 80 characters.

## [0.0.69] - 2026-10-30

### Added

### Changed

- `aif-create.yml` and `aif-destroy.yml` name their module 15 steps
  `foundry resource` and use double-quoted YAML strings.

### Fixed

## [0.0.68] - 2026-10-30

### Added

### Changed

- **Breaking:** module `foundry` and root `15-foundry` are renamed to
  `foundry-resource` and `15-foundry-resource`, with make targets
  `*-foundry-resource` and state key `foundry-resource/<region>`. Destroy
  existing Foundry resources before upgrading.

### Fixed

## [0.0.67] - 2026-10-30

### Added

- `aif-project-create.yml` and `aif-project-destroy.yml` manage one Foundry
  project, `proj-<workload>ai<name>-<env>-<region>`, under the region's
  Foundry resource (module 16, state per project).
- `make init-|plan-|apply-|destroy-foundry-project` targets for module 16,
  scoped by `TF_VAR_foundry_project_suffix`.

### Changed

- **Breaking:** module 15 and `aif-create.yml` no longer create a Foundry
  project; the `foundry_project_*` outputs are removed from module 15,
  `aif-create.yml` and `foundry-create-all.yml`. Run `aif-project-create.yml`
  after `aif-create.yml`.
- `aif-destroy.yml` refuses while a project remains in the region.

### Fixed

## [0.0.66] - 2026-10-30

### Added

### Changed

- **Breaking:** module 15 renames the Foundry resource and project to
  `aif-<workload>ai-<env>-<region>` and `proj-<workload>ai-<env>-<region>`,
  adding the `ai` purpose of their resource group. Run `aif-destroy.yml`
  before `aif-create.yml`, whose guard rejects the replacement.

### Fixed

## [0.0.65] - 2026-10-29

### Added

### Changed

- **Breaking:** module 15 state moves to `foundry/<region>/terraform.tfstate`,
  so `aif-create.yml` adds a Foundry resource per region instead of replacing
  the existing one. Destroy existing Foundry resources before upgrading.
- `aif-create.yml` fails if its plan destroys a Foundry resource or project.
- `aif-destroy.yml` keeps the storage account while another region's Foundry
  state holds resources.

### Fixed

## [0.0.64] - 2026-10-29

### Added

- `modules/region-code` and `scripts/region-code.sh` map an Azure region to
  its short code (`docs/NAMING.md#region-codes`).

### Changed

- **Breaking:** every top-level resource name ends with the region code,
  e.g. `kv-rgomes-lab-eus2`, `strgomesapplabeus2`; Foundry switches from the
  full region name. Applying recreates the estate, so tear it down first.
- Container app names in `TF_VAR_apps` are capped at 20 characters, and root
  12 now requires `TF_VAR_location`.
- Workflows and the Makefile orphan sweep derive the region code from
  `TF_VAR_location` and fail on a region with no code.

### Fixed

## [0.0.63] - 2026-10-29

### Added

### Changed

- **Breaking:** the Foundry project is renamed to
  `proj-<workload>-<env>-<region>`; applying module 15 recreates it.

### Fixed

## [0.0.62] - 2026-10-28

### Added

### Changed

- `aif-create.yml` applies module 08 (storage) with one blob container,
  `cnt-<workload>app-<env>`; `aif-destroy.yml` destroys it after module 15.
  `foundry-destroy-all.yml` no longer refuses while module 08 holds
  resources.

### Fixed

## [0.0.61] - 2026-10-23

### Added

- `kv-create.yml` applies modules 01 → 04 → 05 → 06 and outputs `kv_name`
  and `kv_uri`.
- `kv-destroy.yml` destroys modules 06, 05, 04 and 01 and purges the
  soft-deleted vault; refuses while modules 02, 03 or 07–15 hold resources.

### Changed

### Fixed

## [0.0.60] - 2026-10-21

### Added

- `aif-destroy.yml` takes an optional `location` input, with the same
  fallback as `aif-create.yml`.

### Changed

- **Breaking:** module 15 names the Foundry resource
  `aif-<workload>-<env>-<region>`, where region is the Foundry location.
  The name is ForceNew and is the custom subdomain, so the next apply
  replaces the resource and project, deletes every model deployment and
  changes the endpoint.

### Fixed

## [0.0.59] - 2026-10-21

### Added

- `foundry-create-all.yml` takes an `app_insights` input (default `true`)
  and passes it to `aif-create.yml`.

### Changed

### Fixed

## [0.0.58] - 2026-10-21

### Added

- `aif-create.yml` takes an `app_insights` input (default `true`). `false`
  skips, or destroys, module 15's Application Insights and its connection.

### Changed

### Fixed

## [0.0.57] - 2026-10-18

### Added

- `12-container-apps` injects `APP_ENV` (the `env` value) into every app.

### Changed

### Fixed

## [0.0.56] - 2026-10-18

### Added

### Changed

- Removed the AI disclaimer paragraph from the `.tf` headers and READMEs of
  modules 05, 14 and 15. `AI_DISCLAIMER.md` is unchanged.

### Fixed

## [0.0.55] - 2026-10-16

### Added

- Module 15 creates `appi-<workload>ai-<env>`, a workspace-based
  Application Insights, and an `AppInsights` connection on the Foundry
  resource for agent tracing. Module 15 now depends on module 03, and
  `aif-create.yml` applies it. `aif-destroy.yml` keeps the workspace.

### Changed

### Fixed

## [0.0.54] - 2026-10-16

### Added

### Changed

- `aif-create.yml`: an empty `location` input uses the
  `TF_VAR_foundry_location` Actions variable before `TF_VAR_location`.

### Fixed

## [0.0.53] - 2026-10-16

### Added

- `aif-create.yml` takes an optional `location` input, passed to module 15
  as `TF_VAR_foundry_location`. Empty keeps `TF_VAR_location`. Changing the
  region of an existing Foundry resource replaces it.

### Changed

### Fixed

## [0.0.52] - 2026-10-15

### Added

### Changed

### Fixed

- `plan-destroy-<name>` and `destroy-<name>` exit 0 when the module's state
  holds no managed resources, and the `aca-`, `acr-`, `cae-`, `aif-` and
  `agw-destroy.yml` plan guards accept the missing `tfplan`. Re-running
  `foundry-destroy-all.yml` on a partially destroyed estate no longer fails
  on outputs of already-destroyed upstream states.

## [0.0.51] - 2026-10-15

### Added

### Changed

### Fixed

- `foundry-create-all.yml` and `foundry-destroy-all.yml` call their nested
  workflows as `rubensgomes-org/azure-iac/...@v0`. The `./` paths resolved
  against the cross-repo caller and failed with "workflow was not found".

## [0.0.50] - 2026-10-15

### Added

- `foundry-create-all.yml` and `foundry-destroy-all.yml`: reusable workflows
  that create or destroy modules 01-07, 11, 12 and 15. The destroy refuses
  to start while modules 08, 09, 10, 13 or 14 hold resources.

### Changed

- Renamed `destroy-all.yml` to `all-destroy.yml`, and its job to
  `all-destroy`.

### Fixed

- `aif-create.yml` applies `04-managed-identities` before `15-foundry`, so
  a run on an estate without module 04 no longer fails at plan with
  "Unsupported attribute".

## [0.0.49] - 2026-10-15

### Added

- `modules/foundry/README.md`: RBAC section listing the roles granted on the
  Foundry resource.

### Changed

- Removed the AI disclaimer comment from the GitHub workflows and the
  `foundry`, `app-configuration` and `app-gateway` modules.

### Fixed

## [0.0.48] - 2026-10-14

### Added

- `15-foundry` grants the shared UAMI "Cognitive Services OpenAI User" on
  the Foundry resource, so container apps can call the model APIs. The root
  now depends on `04-managed-identities`.

### Changed

### Fixed

## [0.0.47] - 2026-10-14

### Added

### Changed

### Fixed

- `container-app-environment`: declare the implicit `Consumption` workload
  profile so applies no longer try to remove it and fail with
  `ManagedEnvironmentInvalidNetworkConfiguration`.

## [0.0.46] - 2026-10-13

### Added

- `scripts/roles.sh`: prints whether each given RBAC role has control-plane
  and data-plane permissions.

### Changed

- `docs/INITIAL_SETUP.md`: role grants are organized by role and plane, with
  commands to inspect a role. Adds `Foundry User` for the user, and
  `Foundry Owner` and `Storage Blob Data Contributor` for the service
  principal.
- `scripts/initvars.sh` manages the optional
  `TF_VAR_FOUNDRY_USER_OBJECT_ID` Actions variable and skips it when empty.

### Fixed

## [0.0.45] - 2026-10-13

### Added

- Module 15 `foundry` (`modules/foundry`, `roots/15-foundry`): an Azure AI
  Foundry resource `aif-<workload>-<env>` and project `proj-<workload>-<env>`
  in the ai RG, with an optional "Foundry User" grant for
  `TF_VAR_foundry_user_object_id`. Destroy purges the soft-deleted resource.
- `aif-create.yml` and `aif-destroy.yml` workflows for module 15.

### Changed

### Fixed

## [0.0.44] - 2026-10-12

### Added

### Changed

- `README.md`: SonarQube Cloud eligibility note rendered as an
  `[!IMPORTANT]` alert.

### Fixed

## [0.0.43] - 2026-10-12

### Added

- Module `14-app-gateway`: Application Gateway v2 and public IP publishing
  one Container App (default `mathagent`) over HTTP.
- `02-networking`: `agw` subnet and NSG.
- Workflows `agw-create.yml` and `agw-destroy.yml`.

### Changed

- `12-container-apps`: `ingress_external_enabled` (all apps) replaced by
  `ingress_external_apps` (per app); `aca-create.yml` input of the same name.
- `env.tfvars.example`: `apps` holds bare app names.

### Fixed

## [0.0.42] - 2026-10-11

### Added

### Changed

- `docs/INITIAL_SETUP.md`: grant your user `Key Vault Reader` and
  `Key Vault Secrets Officer` at subscription scope.

### Fixed

## [0.0.41] - 2026-10-11

### Added

### Changed

- `docs/INITIAL_SETUP.md`: grant `Key Vault Secrets Officer` at subscription
  scope to the Terraform Service Principal.

### Fixed

## [0.0.40] - 2026-10-10

### Added

### Changed

- `docs/INITIAL_SETUP.md`: grant `App Configuration Data Owner` at
  subscription scope to the signed-in user and to the Terraform Service
  Principal, so both can read and write App Configuration key-values.

### Fixed

## [0.0.39] - 2026-10-10

### Added

- `app-configuration` module and root `05-app-configuration`: one `free`
  App Configuration store (`appcs-<workload>-<env>`) per environment, local
  auth disabled, system-assigned identity, and `App Configuration Data
  Reader` for the shared UAMI. Targets: `make *-app-configuration`.
- `06-key-vault` reads `05-app-configuration` and grants the store identity
  `Key Vault Secrets User`.
- `12-container-apps` reads `05-app-configuration` and injects
  `APP_CONFIG_ENDPOINT` into every app.
- `aca-create.yml` applies module 05; `destroy-all.yml` plans its destroy.

### Changed

- Roots renumbered: `05-key-vault` … `12-monitoring` are now `06-key-vault`
  … `13-monitoring`. State keys are name-based, so no state migration. Apply
  `05-app-configuration` before re-applying 06 and 12.

### Fixed

- `plan`, `apply` and `destroy` wait up to `LOCK_TIMEOUT` (default `10m`)
  for a state lock instead of failing when concurrent app-repo workflows
  share a state blob.

## [0.0.38] - 2026-10-07

### Added

### Changed

- `rg-create.yml` and `rg-destroy.yml` are now reusable workflows, following
  `acr-create.yml`'s and `acr-destroy.yml`'s pattern: a `workflow_call`
  trigger alongside `workflow_dispatch`, with inputs `environment_name`,
  `purpose`, `dry_run` and, on destroy, `confirm`. `AZURE_CLIENT_SECRET` is
  required on create; on destroy it may come from the caller's `AZURE`
  Environment, which the caller must define. A guard rejects any `purpose`
  outside the six lifecycle purposes.

### Fixed

## [0.0.37] - 2026-10-07

### Added

- `rg-create.yml` and `rg-destroy.yml` workflows to create or destroy one
  resource group, selected by `purpose`, with `dry_run` and, on destroy, a
  `Yes`/`No` `confirm` dropdown.
- `make plan-|plan-destroy-|apply-|destroy-resource-group PURPOSE=<p>`.

### Changed

- `destroy-all.yml` and `rg-destroy-all.yml` take a `Yes`/`No` `confirm`
  dropdown instead of a typed phrase.
- Module 01 per-purpose outputs return `null` for an absent resource group.

### Fixed

## [0.0.36] - 2026-10-07

### Added

- `rg-create-all.yml` and `rg-destroy-all.yml` workflows to create or destroy
  all resource groups (module 01) for one environment, with `dry_run` and, on
  destroy, a `DESTROY ALL RG <env>` confirmation phrase.

### Changed

### Fixed

## [0.0.35] - 2026-10-07

### Added

- `ai` resource group `rg-<workload>ai-<env>` for Foundry, MCP servers and AI
  agents, with `rg_ai_{name,id,location}` outputs from module 01.

### Changed

### Fixed

## [0.0.34] - 2026-10-06

### Added

### Changed

### Fixed

- `make destroy` skips modules with no managed resources in state, so a
  module whose upstream state is already gone (e.g. 11 after 06) no longer
  fails.

## [0.0.33] - 2026-10-04

### Added

### Changed

### Fixed

- `README.md` Open Source Project Information: correct GitHub org link text
  and SonarQube Cloud link.

## [0.0.32] - 2026-10-04

### Added

- `README.md` Open Source Project Information section (SonarCloud free-plan
  eligibility).

### Changed

### Fixed

## [0.0.31] - 2026-10-02

### Added

### Changed

### Fixed

- Grammar in `AI_DISCLAIMER.md` and `README.md`.

## [0.0.30] - 2026-10-02

### Added

- `LICENSE` file (MIT).

### Changed

- `AI_DISCLAIMER.md` adds third-party, copyright, and liability notices.
- `README.md`: new title and badges, descriptive Links titles, Pricing
  section dropped (still in Links), and proofreading fixes.

### Fixed

## [0.0.29] - 2026-09-29

### Added

### Changed

- `README.md` Links section lists every `docs/` file by full URL.

### Fixed

## [0.0.28] - 2026-09-22

### Added

### Changed

- Dependabot checks GitHub Actions pins daily instead of monthly.

### Fixed

## [0.0.27] - 2026-09-22

### Added

- Module 11 `health_probe_paths` (app name → path): listed apps get HTTP
  startup, readiness, and liveness probes on `target_port`. Exposed as the
  `health_probe_paths` input of `aca-create.yml`.

### Changed

### Fixed

## [0.0.26] - 2026-09-22

### Added

### Changed

### Fixed

- `aca-destroy` verification now checks only the apps in `TF_VAR_apps`,
  instead of failing on other repositories' `ca-*-<env>` apps left
  standing in the shared environment. The pre-destroy inventory no longer
  labels those apps as about to be destroyed.

## [0.0.25] - 2026-09-22

### Added

### Changed

### Fixed

- Module 11's `plan-`/`apply-`/`destroy-container-apps` targets now act
  only on the apps named in `TF_VAR_apps`, passing one `-target` per app.
  `azurerm_container_app.app` is `for_each = toset(var.apps)` and each
  app's repository calls the reusable workflows passing only its own app,
  so the unscoped recipes reconciled the whole `for_each` map against a
  partial list: `apply-container-apps` destroyed every app NOT named
  (silently, under `-auto-approve`, from a workflow called "create"), and
  `destroy-container-apps` ignored `TF_VAR_apps` and destroyed every app
  in state. The whole-estate `apply` now refuses to run when state holds
  an app absent from `TF_VAR_apps`; whole-estate `destroy` is unchanged,
  since a full teardown is meant to remove every app.

## [0.0.24] - 2026-09-21

### Added

### Changed

### Removed

- `apps_without_ingress` (added in 0.0.22, documented in 0.0.23):
  every app now gets an `ingress` block again, provisioned identically.
  Non-HTTP apps must ship a listener on `target_port` instead of
  opting out of ingress. Removed from the `container-apps` module,
  the `11-container-apps` root, `aca-create.yml`, and
  `scripts/initvars.sh`.

### Fixed

## [0.0.23] - 2026-09-21

### Added

- `docs/INITIAL_SETUP.md`: documented `TF_VAR_apps_without_ingress` in the
  Terraform (tfvars) Environment Variables section.
- `scripts/initvars.sh`: manages `TF_VAR_APPS_WITHOUT_INGRESS`, defaulting
  to `[]`.

### Changed

### Fixed

## [0.0.22] - 2026-09-21

### Added

- `container-apps` module: `apps_without_ingress` variable (`set(string)`,
  default `[]`). Apps listed get no `ingress` block at all, so Azure
  never injects the default StartUp probe a non-HTTP app (no listener)
  can never pass.

### Changed

- `aca-create.yml`: accepts an `apps_without_ingress` input, falling
  back to the `TF_VAR_apps_without_ingress` repository variable, then
  `[]`. Forwarded to module 11.

### Fixed

## [0.0.21] - 2026-09-20

### Added

### Changed

- `aca-create.yml`: accepts a `TF_VAR_target_port` override from the
  calling repository's Action Variables, defaulting to `80` (the
  quickstart placeholder image's port) when unset.

### Fixed

## [0.0.20] - 2026-09-19

### Added

### Changed

### Fixed

- `aca-create.yml`, `aca-destroy.yml`, `cae-create.yml`, `cae-destroy.yml`,
  `acr-create.yml`, `acr-destroy.yml`: checkout's `ref:` now uses
  `job.workflow_sha` instead of `job.workflow_ref`. The latter is the FULL
  `owner/repo/.github/workflows/file.yml@ref` string, not a bare ref, and
  `actions/checkout` tried to use it as a refspec verbatim, failing with
  "invalid refspec" on every `workflow_call` run.

## [0.0.19] - 2026-09-19

### Added

### Changed

### Fixed

- `aca-create.yml`, `aca-destroy.yml`, `cae-create.yml`, `cae-destroy.yml`,
  `acr-create.yml`, `acr-destroy.yml`: checkout now resolves the reusable
  workflow's own repo/ref via `job.workflow_repository`/`job.workflow_ref`.
  `github.job_workflow_ref` was observed empty on an actual `workflow_call`
  run, so checkout fetched the CALLER's repo instead of this one, and `make`
  failed with "No rule to make target".

## [0.0.18] - 2026-09-19

### Added

- `release.yml`: publish/move a `vX` major-version tag (e.g. `v0`) to the
  release commit after each GitHub Release, so callers can pin
  `@v0` and track the latest `v0.y.z` release.

### Changed

### Fixed

- `aca-create.yml`, `aca-destroy.yml`, `acr-create.yml`, `acr-destroy.yml`,
  `cae-create.yml`, `cae-destroy.yml`: checkout now resolves this repo and
  ref from `github.job_workflow_ref` instead of defaulting to
  `github.repository`/`github.sha`, which resolve to the CALLER's repo on
  `workflow_call` and checked out a repo with no `Makefile`.

## [0.0.17] - 2026-09-19

### Added

- `aca-create.yml`, `aca-destroy.yml`: optional `apps` input on
  `workflow_call`, forwarded to `TF_VAR_apps`. Falls back to the
  `TF_VAR_apps` repository variable when omitted.

### Changed

- All `.github/workflows/*.yml` reflowed to a maximum line width of 80
  columns. No functional changes.

### Fixed

## [0.0.16] - 2026-09-19

### Added

### Changed

- `modules/container-apps`, `roots/11-container-apps`: Container App names
  no longer fold in the `workload` token — `ca-<app>-<env>` (e.g.
  `ca-api-lab`) instead of `ca-<workload><app>-<env>` (e.g.
  `ca-rgomesapi-lab`). `name` is ForceNew, so applying this destroys and
  recreates every existing Container App under its new name. See
  `docs/NAMING.md`'s second exception.

### Fixed

- `aca-destroy.yml`: the pre-destroy inventory and post-destroy
  verification `az containerapp list` filters no longer match on
  `ca-${TF_VAR_workload}`, which would otherwise have silently stopped
  matching any Container App and turned the post-destroy check into a
  false pass.

### Removed

- `modules/container-apps`: the `workload` input variable, now unused.
  `roots/11-container-apps` no longer forwards it; the root variable is
  retained only for `env.tfvars` parity.

## [0.0.15] - 2026-09-18

### Added

### Changed

### Fixed

### Removed

- `modules/container-app-environment`, `roots/10-container-app-environment`:
  the optional `cae_name` override added in `[0.0.14]`. The environment
  name is once again always `cae-<workload>-<env>`.
- `cae-create.yml`/`cae-destroy.yml`: the `TF_VAR_cae_name` handling and
  its pre-apply/pre-destroy state-matching guards.
- `scripts/initvars.sh`: no longer manages `TF_VAR_CAE_NAME`; added to
  `RETIRED_ACTION_VARIABLES` so an existing repository variable gets
  swept on the next delete pass.

## [0.0.14] - 2026-09-18

### Added

- `modules/container-app-environment`, `roots/10-container-app-environment`:
  optional `cae_name` variable to override the environment's resource name.
  Defaults to `cae-<workload>-<env>` when unset/empty, unchanged from before.
- `cae-create.yml`/`cae-destroy.yml`: read the optional `TF_VAR_cae_name`
  repository variable (same pattern as `TF_VAR_workload`), no workflow input.
  `cae-create.yml` gains a pre-apply guard comparing the resolved name
  against Terraform state (name is ForceNew). `cae-destroy.yml` now resolves
  the target name from Terraform state rather than the `workload`/`env`
  formula, cross-checking `TF_VAR_cae_name` against it, so its dependent-apps
  guard and post-destroy verification can't silently run against the wrong
  name.
- `scripts/initvars.sh`: manages `TF_VAR_CAE_NAME`, but only when
  `TF_VAR_cae_name` is exported locally, so an operator who has never used
  it is not forced to invent one. Documented in `docs/INITIAL_SETUP.md`
  as a note, separate from the required Action Variables list.

### Changed

### Fixed

## [0.0.13] - 2026-09-18

### Added

### Changed

- `modules/container-apps`, `roots/11-container-apps`: `ingress_external_enabled`
  now defaults to `false` (internal-only ingress), matching the environment's
  `internal_load_balancer_enabled = true` (module 10). Comments, READMEs,
  outputs, and `aca-create.yml`'s output description updated to describe
  internal-only reachability by default.

### Fixed

- `modules/container-app-environment`, `roots/10-container-app-environment`:
  comments and READMEs still described external ingress as the default even
  though `internal_load_balancer_enabled = true` was already set; corrected
  to match.
- `cae-destroy.yml`: job `timeout-minutes` raised from 15 to 30. Deleting a
  VNet-integrated Container App Environment routinely exceeds 15 minutes
  while Azure tears down the VNet integration, which was canceling the
  destroy job mid-apply.

## [0.0.12] - 2026-09-17

### Added

### Changed

- `scripts/initvars.sh`: rewritten to also manage GitHub Actions
  *secrets* (`AZURE_CLIENT_SECRET`, `SONAR_TOKEN`), not just
  variables. Deletes and recreates both by default; secret values
  are never printed or logged. Added `-o, --delete-only` (delete
  without recreating) and `-n, --dry-run` (print the plan, change
  nothing).
- `docs/INITIAL_SETUP.md`: added `SONAR_TOKEN` to the Action Secrets
  list and updated the `initvars.sh` note for the above.

### Fixed

## [0.0.11] - 2026-09-17

### Added

- `docs/PRICING.md`: cost model for the ACR, private DNS, Container Apps,
  Key Vault, and Log Analytics resources this estate provisions, linked from
  the README.

### Changed

- `sonar-project.properties`: narrowed `sonar.inclusions` to source files
  (`.hcl`, `.json`, `.tf`, `.yml`), excluded `.md` files, and updated
  `sonar.projectKey`.
- `.gitignore`: ignore Sonar scratch/config directories (`.sonar/`,
  `**/.scannerwork/`, `.sonarlint/`).

### Fixed

- `.gitignore` had unresolved, nested merge-conflict markers left over from
  a bad merge; removed the duplicate blocks.

## [0.0.10] - 2026-09-15

### Added

### Changed

### Fixed

- `acr-destroy.yml` and `cae-destroy.yml` now fail fast with a GUARD step if
  module 11's Container Apps still reference the registry or environment
  being destroyed, instead of either succeeding silently (ACR, which Azure
  does not protect) or failing later with an opaque Azure error mid-apply
  (CAE).

## [0.0.9] - 2026-09-15

### Added

- `aca-create.yml`, a reusable workflow that applies modules 01 → 02 → 03 →
  04 → 05 → 06 → 10 → 11 so the Container Apps exist, following
  `cae-create.yml`'s pattern.
- `aca-destroy.yml`, a reusable workflow that destroys module 11 only (the
  Container Apps), following `cae-destroy.yml`'s pattern.

### Changed

### Fixed

## [0.0.8] - 2026-09-15

### Added

### Changed

- `11-container-apps` now depends on `05-key-vault` instead of
  `07-storage`, `08-service-bus`, and `09-postgresql`. Container apps get
  a `KEY_VAULT_URI` env var in place of the removed `POSTGRES_*`,
  `STORAGE_*`, and `SERVICEBUS_*` env vars, and the now-unused `uami_name`
  module input was dropped.
- Updated `07-storage`, `08-service-bus`, and `09-postgresql` (roots,
  child modules, and READMEs) to stop describing `11-container-apps` as
  their consumer, matching the dependency change above.

### Fixed

## [0.0.7] - 2026-09-15

### Added

- `cae-create.yml`, a reusable workflow that applies modules 01 → 02 → 03 →
  10 so a Container App Environment exists, following `acr-create.yml`'s
  pattern.
- `cae-destroy.yml`, a reusable workflow that destroys module 10 only (the
  Container App Environment), following `acr-destroy.yml`'s pattern.

### Changed

### Fixed

## [0.0.6] - 2026-09-15

### Added

### Changed

- `environment_name` is now required (no default) on `acr-create.yml`,
  `acr-destroy.yml`, and `destroy-all.yml`, and a `dev`/`lab` choice dropdown
  on their `workflow_dispatch` triggers.
- `acr_name` is now required (no default) on `acr-create.yml` and
  `acr-destroy.yml`, and a `crrgomesdev01`/`crrgomeslab02` choice dropdown on
  their `workflow_dispatch` triggers.
- `acr-destroy.yml`'s `confirm` input is now a Yes/No choice dropdown on
  `workflow_dispatch` (was a typed `DESTROY ACR <env> <acr_name>` phrase);
  `workflow_call` now expects the literal string `Yes`.

### Fixed

## [0.0.5] - 2026-09-15

### Added

### Changed

### Fixed

- fixes

## [0.0.4] - 2026-09-15

### Added

### Changed

### Fixed

- several fixes

## [0.0.3] - 2026-09-15

### Added

### Changed

### Fixed

- fixed documentation comments

## [0.0.2] - 2026-09-15

### Added

### Changed

### Fixed

- Document dev's registry as `crrgomesdev01` in `06-acr` and `modules/acr`.
  It had been recorded as `crrgomesdev01`, which is lab's registry; the two
  cannot share a name, since ACR names are globally unique across Azure.

## [0.0.1] - 2026-09-14

### Added

- Initial release.

### Changed

### Fixed

### Removed
