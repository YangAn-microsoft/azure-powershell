---
name: azure-powershell-change-safety
description: Enable, audit, review, or troubleshoot Azure PowerShell Change Safety support. Use for AcquirePolicyToken, ChangeReference, enable-change-safety, SDK and AutoRest parameter discovery, custom-wrapper forwarding, read and LRO header isolation, Accounts dependencies, recordings, Change Safety CI failures, and Az.ChangeSafety change records or stage maps.
---

# Azure PowerShell Change Safety

Implement Change Safety end to end, not just as two visible parameters. Follow repository and path-specific instructions, then use this workflow.

## Read the relevant references

- [Cases and solutions](references/cases.md): the complete case catalogue, including rejected approaches and deferred work.
- [Validation and troubleshooting](references/validation.md): parameter-set matrices, transport assertions, recording safeguards, and CI diagnosis.
- [History and provenance](references/history.md): source commits, rollout boundaries, historical evidence, and prerequisite status.

Read the relevant case sections before editing. For an audit or a new rollout batch, read all three references.

## 1. Establish ownership and scope

Create a small working matrix, not a new repository planning file:

| Resource type and operation | Owning module/project | SDK, AutoRest, or custom route | Public command and parameter sets | Actual write backend | Preliminary/result reads | Auxiliary/rollback writes | Evidence and gaps |
|---|---|---|---|---|---|---|---|

Trace the real ARM resource path and client construction. A provider-name match, module name, changelog entry, or `New-*` verb is not sufficient.

- A module can contain SDK and AutoRest projects with different support requirements.
- Existing SDK support can already cover the requested resource even when a sibling AutoRest project is not opted in.
- Distinguish the `Az.ChangeSafety` resource-management module from adding Change Safety to other modules.
- Identify every write, including helper-created resources and compensation, and every read, including duplicate checks, LRO polling, and final reads.
- The AutoRest flag is project-wide. Explain additional eligible write families; do not silently invent resource-level filtering.
- If the requested resource scope is ambiguous or a migration would expand it, resolve that before editing.

See cases S1-S5 for Synapse, HanaOnAzure, and misleading resource-to-module mappings.

## 2. Verify the implementation route and dependencies

| Route | Required investigation |
|---|---|
| Native SDK cmdlet | Trace `AzureRMCmdlet` / `AzurePSCmdlet` inheritance, overridden `GetDynamicParameters`, and the shared ARM client factory. Preserve base dynamic parameters. |
| Generated AutoRest write | Verify project opt-in, generator eligibility, emitted inline `IDynamicParameters`, generated proxy, and the Accounts pipeline delegate. |
| Custom PowerShell wrapper | Inspect both metadata discovery and execution forwarding. Follow all backend variants and reconstructed splats. |
| Raw REST | Inspect the actual installed `Invoke-AzRestMethod` implementation and dynamic metadata. Do not infer support from static help. |
| `Az.ChangeSafety` resources | Use the existing change-record, stage-map, validation, and error-handling customizations; see cases C1-C6. |

Historical capability floors:

- SDK Change Safety: **Az.Accounts 5.5.0**.
- AutoRest bridge: **Az.Accounts 5.5.2**, introduced by [#29840](https://github.com/Azure/azure-powershell/pull/29840).
- Common read-header cleanup: **1.3.115-preview**, consumed by [#30504](https://github.com/Azure/azure-powershell/pull/30504).
- Argument-independent proxy discovery: published generator **4.0.761**, from [generator #1561](https://github.com/Azure/autorest.powershell/pull/1561).

These are historical capability baselines, not instructions to downgrade or pin current tooling. Verify the repository's current versions and the actual imported binaries.

The native manifest's `RequiredModules` / `ModuleVersion` enforces a minimum; it is not an exact `RequiredVersion` pin and does not automatically install the latest Accounts. Preserve higher existing minimums. Keep README requirements consistent, but remember that the Markdown section itself does not enforce dependencies. Inspect generated module-loading checks too.

Separate dependency alignment and any necessary v3-to-v4 migration from feature enablement. Validate the preparation independently and document merge order. Do not migrate an unrelated AutoRest project merely because its module name appears in the target list.

## 3. Enable generated support deliberately

For an eligible Azure management-plane AutoRest project:

```yaml
enable-change-safety: true
```

Confirm the emitted code, rather than assuming this setting is sufficient:

1. Private write cmdlets expose `AcquirePolicyToken` as `SwitchParameter` and `ChangeReference` as `string`, with appropriate parameter-set availability.
2. The generated module connects `AddChangeSafetyPolicyTokenHandler` after `OnNewRequest`.
3. Public generated proxies preserve dynamic parameters from both compiled commands and custom functions.
4. Read commands and object-construction helpers do not accidentally acquire a new write contract.

Generator exposure uses the PowerShell operation intent, not just the first HTTP request. A read-modify-write command can start with GET; a read-only list operation can use POST. The shared runtime independently gates actual HTTP requests.

Do not add a compile-time dependency on Common's parameter-definition type to generated cmdlets: the generator emits the parameter definitions inline. Keep the existing cross-repository contract tests consistent if changing those definitions.

## 4. Bridge custom wrappers without changing their contract

Reuse nearby module helpers where possible:

- [Compute discovery helper](../../../src/Compute/Compute.Autorest/custom/Get-AzComputeDynamicParameters.ps1).
- [Key Vault supported-read-parameter filter](../../../src/KeyVault/KeyVault.Autorest/custom/Get-AzKeyVaultReadParameters.ps1).
- [EdgeAction bound-dynamic-parameter copier](../../../src/EdgeAction/EdgeAction.Autorest/custom/Add-AzEdgeActionBoundDynamicParameter.ps1).

### Discover metadata without rebinding invocation arguments

For a known compiled backend, the established pattern is:

```powershell
dynamicparam {
    $parameters = [System.Management.Automation.RuntimeDefinedParameterDictionary]::new()
    $backend = Get-Command -Name 'Az.Example.private\New-AzExample_CreateExpanded' -ErrorAction Stop
    if ([System.Management.Automation.IDynamicParameters].IsAssignableFrom($backend.ImplementingType)) {
        $instance = [System.Activator]::CreateInstance($backend.ImplementingType)
        foreach ($entry in $instance.GetDynamicParameters().GetEnumerator()) {
            $parameters.Add($entry.Key, $entry.Value)
        }
    }
    return $parameters
}
```

Replace the illustrative command with a verified backend. Do not paste this into every wrapper when an existing helper serves the same purpose.

- Resolve aliases when required by the existing helper.
- Map public variants to their actual private variants; do not assume matching names.
- Avoid depending on caller arguments for the current argument-independent Change Safety metadata.
- In generator proxy discovery, do not pass `$PSBoundParameters` into `GetCommand`: that previously rebound and validated invocation values during metadata lookup, masking the original validation error.
- Preserve existing parameter types, validation, exports, `ShouldProcess`, `Force`, `PassThru`, `AsJob`, output, and supported parameter sets. Do not fix unrelated identity/JSON variants as part of this feature.

### Preserve actual bound values on writes

Forward by `ContainsKey`, not truthiness. Keep explicit `-AcquirePolicyToken:$false` and the original reference value. Do not add a missing parameter or manufacture `$true`.

The AutoRest bridge requests acquisition when the switch is true **or** the reference is non-whitespace. Thus a false switch plus a non-empty reference still requests acquisition. Historical SDK whitespace handling differs; inspect it rather than silently changing shared behavior in a module rollout.

If a wrapper rebuilds a write splat, copy the supported dynamic entries into that splat. If it clones parameters for reads, keep an independent write dictionary; removing keys from a shared dictionary can lose the write's values.

### Keep reads separate

Use the actual read command's supported parameter names and aliases, or retain an already-correct explicit read whitelist. Adapt renamed identity fields explicitly. Do not splat write-only parameters into preliminary or result reads.

Parameter filtering and HTTP header cleanup solve different problems. A successful read invocation does not prove that a cloned polling request has no policy header.

### Cover orchestration

For multi-resource commands, audit primary creation, auxiliary creation, and compensation separately. Forward to every eligible write; keep reads clean. If acquisition is active, do not swallow an auxiliary policy/acquisition failure and report a successful less-protected workflow. Preserve existing optional fallback behavior when acquisition is inactive.

Functions is the reference case: Flex plan, deployment container, monitoring component, and their three cleanup writes. A public cleanup command can need support even if its standalone resource is not the headline target.

## 5. Respect the shared wire contract

Reuse Accounts/Common; do not implement another acquisition mechanism in a service module.

- The runtime permits PUT, POST, PATCH, and DELETE for acquisition.
- The policy header is `x-ms-policy-external-evaluations`.
- Through the corrected Common processing path, methods outside that set lose inherited policy headers, including polling and final GETs. Unrelated headers remain intact.
- An eligible write with acquisition inactive preserves an already-present policy header; do not replace this with unconditional header removal.
- Preserve authentication, auxiliary authorization, client request ID, cancellation, and request-body semantics.
- A failed acquisition must not become a successful unprotected write. Surface the established error types.
- The acquisition endpoint is itself a POST made by the shared acquirer; do not route it recursively through acquisition.

Consult cases R1-R6 before changing runtime behavior. CLI parity and a proposed API-version update were not equivalent to merged behavior; recheck their current status.

## 6. Validate, document, and deliver

Follow [the layered validation workflow](references/validation.md). At minimum:

1. Generate/build the smallest affected project using its existing scripts.
2. Import actual built artifacts and check all affected public parameter sets, with negative read/object checks.
3. Exercise forwarding, false/reference combinations, RMW reads, auxiliary and cleanup paths, and established error behavior.
4. Run relevant existing playback tests. Regenerate mismatched recordings genuinely; never rewrite API versions to fake compatibility.
5. Use authorized live transport evidence for acquisition/header claims. Metadata, `-WhatIf`, and playback are not substitutes.
6. Record exact source SHA, generator, Accounts/Common binaries, host, command/parameter-set coverage, blocked cases, and fixture cleanup.
7. Keep customer-facing feature notes under the real Upcoming Release section, outside template comments. Do not add an internal dependency bump as a customer-facing feature.
8. Keep preparation and enablement diffs separate. Verify PR scope with a merge-base/three-dot comparison, preserve unrelated work, and verify the actual PR head repository before pushing.

Do not restore tests or recordings explicitly removed from a particular PR merely because historical commits contain them. The case catalogue preserves their lessons without making their restoration a universal requirement.

Report source support, parameter discovery, forwarding, live acquisition, and policy outcomes separately. Do not call a module "fully supported" on the basis of a flag or one successful command.
