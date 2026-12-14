# Change Safety cases and solutions

This catalogue records the distinct cases encountered in the audited history. Historical examples are not blanket instructions to expand a new change. Source links are collected in [history and provenance](history.md); use [validation](validation.md) to prove the selected solution.

## S. Ownership, scope, and preparation

### S1. Provider-expanded lists misidentify the owning module

**Symptom:** one resource family is repeated against several modules, or a provider match is treated as coverage.

**Solution:** trace the full resource type to the owning operation/client:

| Listed association | Ownership distinction |
|---|---|
| CloudService with disks, VMs, or VM scale sets | Those targets belong to Compute, not cloud services. |
| EdgeAction with CDN profiles/endpoints | CDN and Front Door CDN commands belong to Cdn; EdgeAction is a separate API. |
| RedisEnterpriseCache with `Microsoft.Cache/Redis` | Classic Redis belongs to RedisCache; Redis Enterprise is different. |
| Fleet with managed clusters/agent pools | Those are Aks resources, not Fleet member operations. |
| Dns, DnsResolver, FrontDoor with all Network families | DNS, DNS Resolver, classic Front Door, Network, PrivateDns, and TrafficManager are distinct ownership paths. |
| Storage private endpoint connections | Trace Network's generic private-endpoint-connection provider and shared ARM handler; the resource's provider name does not alone identify its cmdlet module. |
| Functions/Websites with `Microsoft.Web/connections` | Do not claim a new dedicated connection cmdlet without finding one; generic Resources ARM commands are a different route. |

Count unique target operations and projects, not duplicated provider rows. [Sources: rollout and scope corrections](history.md#rollouts-and-scope).

### S2. A hybrid module is already supported for the requested resource

Synapse workspaces use the native SDK path through `SynapseManagementCmdletBase` and `SynapseCmdletBase : AzureRMCmdlet`. AutoRest Kusto pools and children are not the workspace resource.

**Solution:** retain the existing workspace support; do not infer a Kusto-pool generator migration or Accounts bump is required for it. Verify the native client's shared ARM factory as well as inheritance. [Sources: final scope corrections](history.md#final-batch-and-preparations).

### S3. A project-wide flag covers more than the headline resource

ApplicationInsights includes webtests; FrontDoor includes WAF policies; Functions includes plans/serverfarms. Front Door WAF policies are not Azure Firewall `Microsoft.Network/firewallPolicies`.

**Solution:** state the coherent module/project-wide scope. Removing a few custom bridges does not limit all generated writes. Do not introduce a per-resource generator filter without a separate design decision. [Source: #30537](https://github.com/Azure/azure-powershell/pull/30537).

### S4. An auxiliary target is real but does not justify broad orchestration work

HanaOnAzure's SAP monitor provider-instance workflow really writes Key Vault access policies, although its primary resource is under `Microsoft.HanaOnAzure/sapMonitors`.

**Solution:** distinguish this side effect from missing Key Vault vault CRUD support. The broader SAP orchestration work was implemented experimentally, then removed from the target-focused batch. Do not claim Hana has no vault writes. [Sources: `eca2903a301`, `11681f947a8`](history.md#final-batch-and-preparations).

### S5. Generator migration obscures feature enablement

The experimental Synapse v3-to-v4 preparation:

- Preserved versioned model namespaces with `add-api-version-in-model-namespace: true`.
- Adapted legacy enum-typed custom parameters to generated string contracts while retaining appropriate completion.
- Suppressed newly generated Update commands for Kusto pool attached database configurations, principal assignments, and database principal assignments.
- Built independently without Change Safety, then verified the combined feature.

**Solution:** when genuinely needed, review such a migration separately, including public type/surface compatibility. This particular migration was subsequently removed because Kusto pools were outside the requested workspace scope. It is not a shipped prerequisite for workspace support. [Source: preparation history](history.md#final-batch-and-preparations).

## D. Discovery and parameter-set contracts

| Case | Failure and solution | Source |
|---|---|---|
| D1. Module opt-in | Regeneration alone must not enable an entire repository. Use `enable-change-safety: true` deliberately; the generator defaults it off and excludes configured data-plane projects. | [Generator #1549](https://github.com/Azure/autorest.powershell/pull/1549) |
| D2. GET-first writes / POST reads | Looking only at the first HTTP method misclassifies RMW writes and POST list operations. Use generated PowerShell operation intent for exposure; keep the independent runtime method gate. | [Generator #1549](https://github.com/Azure/autorest.powershell/pull/1549) |
| D3. Custom-fronted proxy | Testing only compiled `IDynamicParameters` misses a custom function's `dynamicparam`. Inspect both `ScriptBlockAst` and `FunctionDefinitionAst.Body`, and permit Cmdlet or Function lookup. | [Generator #1555](https://github.com/Azure/autorest.powershell/pull/1555) |
| D4. Metadata rebind masks validation | Supplying caller bound values to proxy discovery can fail before normal invocation and replace the meaningful validation error with a dynamic-parameter error. Discover the current argument-independent metadata unbound for both functions and cmdlets. The final fix removed an intermediate function-only rebinding path and redundant new null guards. | [Generator #1561](https://github.com/Azure/autorest.powershell/pull/1561) |
| D5. Missing native base parameters | An SDK override that builds a fresh dictionary or hides the base implementation can discard Change Safety, subscription, or AsJob parameters. Merge/call `base.GetDynamicParameters()` using the established module pattern. | [PowerShell #29222](https://github.com/Azure/azure-powershell/pull/29222) |
| D6. Public/private variant names differ | Storage migration maps `CustomerExpanded`, `CustomerViaIdentityExpanded`, `CustomerViaJsonFilePath`, and `CustomerViaJsonString` to the corresponding `Start*` private variants. Verify all four, not just the expanded path. | [Storage mapping and tests](history.md#original-30198-commit-index) |
| D7. Feature work repairs unrelated variants | A static-web-app identity conversion was added, then removed. The retained wrapper support was limited to its supported `CreateExpanded` route rather than inventing identity/JSON behavior. Report unsupported variants, do not claim all declared sets work. | [`54585761be9`, `71e93c2c5e9`](history.md#original-30198-commit-index) |
| D8. Object constructors look like writes | `New-*Object` and model-building functions need not send requests. Inspect the backend and keep negative metadata checks; do not add dynamic parameters merely from the public verb. | [Final metadata evidence](history.md#evidence-and-status-snapshot) |

## F. Forwarding and orchestration

### F1. Read-modify-write and result reads receive write-only arguments

Affected examples: Cdn profile update/remove, EventHub and ServiceBus setters, Network Security Perimeter updates, Key Vault HSM-region operations, and FrontDoor duplicate/result reads.

**Solution:** retain the original write values and construct a separate read splat from the actual getter's parameter names and aliases. Resolve command aliases; adapt name aliases explicitly where necessary. Reuse an existing helper or correct explicit whitelist. Key Vault updates additionally build a separate update dictionary containing the modified HSM object.

**Prove:** preliminary and final getters bind without either Change Safety parameter; the actual write retains both original bound values. [Sources: #30211, Key Vault filtering, #30537](history.md#rollouts-and-scope).

### F2. Namespace/entity/identity branches choose different backends

EventHub authorization rules and ServiceBus namespace/queue/topic rules have several read and write variants, including resource-ID routing.

**Solution:** filter against the getter selected by the real branch; preserve dynamic write values after identity fields are removed/replaced. Do not test one namespace branch and extrapolate to entity or identity branches. [Source: #30211](https://github.com/Azure/azure-powershell/pull/30211).

### F3. Reconstructed splats drop dynamic values

GeoDR break/failover and EdgeAction deployment rebuild invocation dictionaries; declaring dynamic parameters alone did not forward them.

**Solution:** copy bound entries supported by the actual private backend. Existing `Add-Az*BoundDynamicParameter` helpers resolve aliases, inspect dynamic metadata, honor exclusions, and preserve explicit false. Do not accidentally reinsert removed resource-identity fields. [Sources: #30211 and `0e66362d8fe`](history.md#rollouts-and-scope).

### F4. Compute wrappers change payload shape before writing

Gallery application/version wrappers and VM/VMSS run-command local-script wrappers front generated writes. Local-script wrappers read files and then use an expanded backend.

**Solution:** use the module's `Get-AzComputeDynamicParameters` helper with the actual mapped variant; keep existing script-file processing and final splats intact. [Source: `155eab13857`](https://github.com/Azure/azure-powershell/commit/155eab13857ecc1f7655ae1be1d4771647d79b0d).

### F5. Raw REST has dynamic support that static help can hide

`Invoke-AzRestMethod` is a native Accounts cmdlet inheriting `AzureRMCmdlet`. On the verified Accounts 5.5.5 build, both parameters were present in public metadata and the compiled `IDynamicParameters` result.

**Solution:** verify the installed binary, not a static parameter list. CloudService VIP swap creates a compiled instance, sets `Method = 'POST'` for discovery, and forwards only the bound dynamic entries to the POST. Keep its progress GETs separate. Rebuild uses its generated private backend instead; do not confuse the two routes.

**Prove:** actual parameter binding plus shared ARM client/pipeline construction. A parameter's existence alone does not certify the write's HTTP header. [Source: `11b49905803`](https://github.com/Azure/azure-powershell/commit/11b499058033b19613a4f476b3e01345e6c7bdf7).

### F6. Simple wrappers still hide generated parameters

Seven RedisEnterpriseCache wrappers, ordinary ApplicationInsights writes, and CloudService create/rebuild forward to existing internal writes but still require a dynamic-parameter bridge.

**Solution:** expose the backend metadata and preserve existing forwarding. Do not rewrite correct body handling, reads, confirmation, or output merely to add the bridge. [Sources: #30198 and #30537](history.md#rollouts-and-scope).

### F7. Functions creates and compensates multiple resources

`New-AzFunctionApp` can create a Flex Consumption plan, deployment blob container, and Application Insights component before creating the app.

**Solution:** retain read-only `$params` and separate `$writeParams`. Forward the latter to all three auxiliary creates and all three compensating deletes. Give `New-FlexConsumptionAppPlan` and `CreateApplicationInsightsProject` explicit bridge parameters. Keep `Remove-AzFunctionAppPlan` supported because rollback invokes that public command.

**Prove:** creation, failure, and compensation branches independently; do not remove plan support simply because the headline target is sites/slots. [Source: #30537 implementation](https://github.com/Azure/azure-powershell/pull/30537).

### F8. Optional monitoring fallback hides requested protection failure

The existing monitoring helper retries and can return no component, allowing an app without monitoring.

**Solution:** when the switch is true or the reference is non-whitespace, rethrow the auxiliary failure. With acquisition inactive, retain the established optional-monitoring retry/fallback behavior. A false switch plus a reference is active; a false switch alone is inactive.

**Prove:** both branches and explicit-false/reference combinations. Do not turn this targeted fix into removal of all historical fallback behavior. [Source: #30537](https://github.com/Azure/azure-powershell/pull/30537).

### F9. WhatIf and compensation must retain their existing contract

**Solution:** preserve `ShouldProcess` gates for primary and auxiliary writes, skip acquisition/creation when the established WhatIf path skips the request, and keep `Force`, `PassThru`, asynchronous behavior, errors, and output unchanged. The experimental Hana code moved guards before side effects, but was removed with that out-of-scope workflow; do not describe it as shipped.

**Prove:** no actual write or token request on a no-write WhatIf route; do not use that result as evidence of positive acquisition. [Sources: final-batch and deferred history](history.md#final-batch-and-preparations).

## R. Shared runtime and wire behavior

| Case | Solution and invariant | Source |
|---|---|---|
| R1. Separate SDK/AutoRest implementations drift | Common owns the shared `PolicyTokenAcquirer` and parameter definitions; Accounts supplies the AutoRest VTable bridge, while generated cmdlets emit matching inline metadata without a Common compile-time type dependency. | [Common #454](https://github.com/Azure/azure-powershell-common/pull/454), [Accounts #29840](https://github.com/Azure/azure-powershell/pull/29840) |
| R2. LRO clones inherit a write token | In the shared acquirer, remove the policy header from methods outside PUT/POST/PATCH/DELETE before the acquisition-active check. Cover GET, HEAD, OPTIONS, TRACE, and unknown methods; preserve authentication and unrelated headers. Do not mutate the original write while cleaning its cloned reads. | [Common #457](https://github.com/Azure/azure-powershell-common/pull/457) |
| R3. Overbroad cleanup destroys intentional write headers | An eligible write with acquisition inactive must retain an existing policy header. A blanket removal from every request is not the merged solution. Common kept the original `StampPolicyTokenAsync` entry point rather than adding an unnecessary compatibility wrapper. | [Common #457](https://github.com/Azure/azure-powershell-common/pull/457) |
| R4. Auth, body, correlation, or errors are lost | Acquire using the original authority and operation URI/method/content; preserve bearer and auxiliary authorization, client request ID, cancellation, and buffered body. Historical merged code requests synchronous acquisition, requires a non-empty token, rejects 202/empty responses, and uses AzPS exception types. No success-shaped fallback. | [Common #449/#452/#454](history.md#shared-runtime-and-generator) |
| R5. Whitespace semantics are assumed identical | The AutoRest Accounts bridge normalizes whitespace-only references to inactive; the audited SDK base uses `IsNullOrEmpty`, not `IsNullOrWhiteSpace`. Preserve each current contract and test the actual route; changing shared SDK semantics is separate work. | [Accounts #29840](https://github.com/Azure/azure-powershell/pull/29840), [Common source](https://github.com/Azure/azure-powershell-common/blob/dd3d8c29c362caabd6d7f11bb992ce60d6c00181/src/Common/AzurePSCmdlet.cs) |
| R6. Proposed CLI parity is treated as released | Common #458 proposed RG/subscription acquisition scope, API `2026-07-01`, and policy-denial error parity; it was closed in favor of overlapping #455. The audited merged acquirer used `2025-03-01` and subscription scope. The generator request-header-scoping approach was reverted and Common #456 was closed. Recheck status before implementing or claiming any of these proposals. | [Deferred and superseded work](history.md#deferred-and-superseded-work) |

## P. Dependencies, generation, and release hygiene

| Case | Solution | Source |
|---|---|---|
| P1. New bridge works locally with too-low declared Accounts | Audit native manifests across every enabled AutoRest project, not just edited wrappers. Raise floors below 5.5.2, preserve higher requirements, and align README text. A live test using 5.5.5 does not validate compatibility with a declared 4.x/5.5.0 floor. | [#30538](https://github.com/Azure/azure-powershell/pull/30538) |
| P2. Latest, minimum, and documentation are confused | Recommend current compatible Accounts separately from enforcing `RequiredModules.ModuleVersion`. README prose is documentation, generated module checks are executable, and `RequiredVersion` is an exact pin. Inspect each surface rather than treating them as interchangeable. | [Preparation revisions](history.md#final-batch-and-preparations) |
| P3. Generator output or release notes drift | Use pinned Swagger commits and the repository-selected fixed generator. Keep required generation metadata, but do not commit incidental scaffold regeneration or ignored generated C#. Put real feature notes under Upcoming Release; keep internal dependency bumps out of customer-facing notes. | [#30198, #30537, #30538](history.md#rollouts-and-scope) |
| P4. A prerequisite is mixed into enablement | Land/build the dependency or necessary migration preparation independently; then incorporate it before shipping the feature. After scope removal, remove obsolete prerequisites and update both descriptions and validation claims. | [`609a0e74ee7`, `c2a5c9ec90c`, `11681f947a8`](history.md#final-batch-and-preparations) |

## V. Validation, recordings, and CI

| Case | Solution | Source |
|---|---|---|
| V1. Metadata/WhatIf/playback is called live coverage | Track source, metadata, forwarding, acquisition, headers, and policy outcome separately per command and parameter set. A positive path for one set does not certify every set. | [Evidence snapshot](history.md#evidence-and-status-snapshot) |
| V2. Recording API version differs from current generation | Genuinely regenerate with the pinned current API and matching fixture metadata. Key Vault API completion was a prerequisite; Redis changed from an older recording API to `2026-09-01`. Never rewrite request/response versions to manufacture compatibility. | [#30286](https://github.com/Azure/azure-powershell/pull/30286), [`c14f7373dcd`](history.md#original-30198-commit-index) |
| V3. Focused recording provisions or overwrites other scenarios | Isolate scenario fixtures and setup/cleanup, preserve unselected recordings, use a supported service location, and keep fixture identity aligned. Regenerate after relevant upstream API changes rather than retaining stale captured requests. | [`543e54dee3a`, `2211e943559`, `c14f7373dcd`](history.md#original-30198-commit-index) |
| V4. Header filtering hides missing acquisition | In live/record mode, assert a non-empty, non-filtered header at the outgoing write transport and count observed writes. Blacklist token values in persisted recordings. Playback does not prove acquisition; the historical write observer alone also did not prove GET isolation. | [`21ef803d68d`, `07a2a748e71`](history.md#original-30198-commit-index) |
| V5. Sanitizing signed polling URLs breaks replay | Normalize only recognized sensitive polling-query values consistently in lookup keys, request URIs, and response polling headers. Preserve API versions, bodies, case-sensitive keys, URL encoding, arrays, and cardinality; reject malformed input/collisions before atomic replacement. | [`00dbc7e9b26`, `0da21f2f55d`](history.md#original-30198-commit-index) |
| V6. Pester 4 cannot mock a generated dynamic proxy | Historical Storage tests materialized dynamic parameter metadata into a typed capture proxy and isolated/restored aliases. Use this narrow approach only when needed; validate original bound values and route selection, not just "does not throw". Those tests were later removed from the rollout PR. | [`3822afbb544`, `3bc1c885ca8`](history.md#original-30198-commit-index) |
| V7. macOS AsJob race | Playback's `Start-TestSleep` does not sleep. Replace nominal polling with real bounded `Wait-Job`, honor timeout arguments, and report timeout explicitly. Do not fake `Completed`, extend a no-op loop, edit recordings, or disable the failing test. | [`28063ff033c`](https://github.com/Azure/azure-powershell/commit/28063ff033cdd281a6756e6c6990465a3cf19239) |
| V8. Source and published evidence disagree | Compare actual PR head, build artifacts, imported binaries, and source. Mark reuse, removal-only changes, blocked tests, and untested behavior explicitly. Preserve current bot sections when editing a PR's author description. | [Rollout evidence and final revisions](history.md#evidence-and-status-snapshot) |
| V9. A branch diff includes unrelated upstream reversions | Use merge-base/three-dot PR scope, not an old branch's two-dot comparison with current main. Preserve dirty worktrees; use a clean separate worktree. Check `headRepository` before pushing fork branches. | [Final scope corrections](history.md#final-batch-and-preparations) |

The historical polling normalizers used `JsonReaderWriterFactory` and an XML DOM to inspect JSON while preserving case-sensitive keys on both hosts, plus ordinal collision detection. They accounted for recorder keys using `Uri.ToString()` while request fields used `AbsoluteUri`, and redacted only recognized polling-query `t`, `c`, `s`, and `h` values. Redis used exact JSON-string replacements to avoid unrelated serialization changes; DNS used the JSON reader/writer round trip. Do not copy a service-specific URL matcher to another service without validating its polling contract.

## C. Companion Az.ChangeSafety resource commands

These are existing resource-management customizations, not requirements to enable the two parameters in another module. [Source: initial module and packaging history](history.md#companion-module).

| Case | Existing solution to preserve |
|---|---|
| C1. Change-record create/update validation | Validate nonblank names of at least three characters and allowed change/rollout values. Validate supplied times in UTC, including the existing clock-skew allowance and end-after-start rule. Reject updating immutable RolloutType. |
| C2. Omitted create window produces an expired change | The Targets create wrapper defaults start to now and end to start plus eight hours instead of sending `DateTime.MinValue`. Update only forwards bound time fields; do not reset its window as a side effect. |
| C3. A single target becomes a scalar | Require a non-empty list of target dictionaries, normalize/validate optional HTTP methods, and preserve the target list as an array through `IAny` conversion with non-enumerating output. This target-definition method list includes GET/HEAD; it is not the acquisition method gate. |
| C4. Resource-group and subscription variants diverge | Select the actual scoped generated variant. Typed ChangeRecord input derives missing subscription/RG from the decoded resource ID while respecting explicit values. Preserve the existing clear missing-name diagnostic for RG updates. |
| C5. Stage-map GET behavior differs from listing | The existing named lookup falls back to list-and-match only for a not-found condition, rethrows other failures, and still errors if no match exists. Do not broaden this to swallow service failures. |
| C6. Generated errors or packaging disappear | Preserve the generated partial default-response error overrides and shared error helper, custom model handling, module mapping, and manifest packaging. The historical Prerelease change is packaging history, not an instruction to toggle release status for feature work. |
