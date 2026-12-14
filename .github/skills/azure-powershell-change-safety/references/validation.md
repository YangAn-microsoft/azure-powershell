# Change Safety validation and troubleshooting

Validate the requested behavior, not a proxy. Use existing build/test scripts; do not install new tooling merely to run a documentation or metadata check.

## 1. Freeze the evidence boundary

Record:

- Source commit and exact PR head/base, including the actual head repository for forks.
- Owning resource path, public command, declared parameter sets, selected private variant.
- Generator package version, pinned Swagger commit/API, Accounts manifest version, and loaded Common assembly version.
- Host and platform, fixture lifecycle, and whether evidence is fresh or reuses unchanged compiled code.

Report projects and unique modules separately. Record the denominator for every coverage number.

## 2. Build the actual route

For AutoRest, use the project's current documented generation command and existing module build script. A previously verified invocation was:

```powershell
autorest --use=<verified-generator-package-or-local-package-path> --max-memory-size=8192
.\build-module.ps1 -DisableAfterBuildTasks -NoDocs
```

Replace the illustrative package value; do not run it literally. The flags deliberately omit documentation/post-build tasks, so this command alone does not prove help generation or all static analysis passed.

For SDK changes, use the repository's scoped build and .NET test workflow. Run only the affected project/tests first. Dependency-floor preparation should also be checked independently of feature enablement.

Import the artifacts built from the intended source, not a stale globally installed module. Fresh PowerShell processes avoid already-loaded assembly/version conflicts. Inspect the executable generated module-loading code as well as the native manifest.

## 3. Inspect real public metadata

After importing the built module:

```powershell
$command = Get-Command 'New-AzExample' -ErrorAction Stop
foreach ($set in $command.ParameterSets) {
    $names = @($set.Parameters.Name)
    [pscustomobject]@{
        Command = $command.Name
        ParameterSet = $set.Name
        AcquirePolicyToken = 'AcquirePolicyToken' -in $names
        ChangeReference = 'ChangeReference' -in $names
    }
}
```

Replace the illustrative command and **assert** the expected rows; printing a table is not a passing test.

Check:

- Both names, types, dynamic status, and availability on every affected supported set.
- Public -> generated proxy -> custom wrapper -> actual backend, not only the private command.
- Explicit mappings for expanded, identity, JSON-string, and JSON-file variants where supported.
- Negative getter and object-constructor checks.
- Metadata discovery without invocation arguments and normal invalid-argument error behavior.
- The feature-off/non-opted-in route where the wrapper self-gates.

For raw REST discovery, the verified approach is:

```powershell
$command = Get-Command 'Az.Accounts\Invoke-AzRestMethod' -ErrorAction Stop
$instance = [System.Activator]::CreateInstance($command.ImplementingType)
$instance.Method = 'POST'
$parameters = $instance.GetDynamicParameters()
$parameters.Keys
```

This is metadata inspection, not a request or proof of token acquisition. Check the actual version and client/pipeline path before forwarding the parameters.

## 4. Exercise bound values and execution paths

For each relevant backend/parameter-set mapping:

| Input | Expected AutoRest bridge acquisition intent | Forwarding assertion |
|---|---|---|
| Neither bound | Inactive | Do not manufacture either entry. |
| Switch true | Active | Preserve the switch value. |
| Switch explicitly false | Inactive | Preserve the bound false value. |
| Non-empty reference only | Active | Preserve the original reference. |
| False switch plus non-empty reference | Active | Preserve both entries. |
| True switch plus reference | Active | Preserve both; do not add duplicate pipeline steps. |
| Empty/whitespace reference, no true switch | Inactive in the AutoRest bridge | Do not silently rewrite SDK semantics; inspect that route separately. |

Capture the actual write splat and the actual preliminary/result read splats. Verify reads exclude the two parameters and writes preserve them after identity/body/parameter renaming.

For Functions, cover:

- Main app write.
- Flex plan, deployment container, and monitoring creation.
- Each compensating delete.
- Monitoring failure with acquisition active versus the existing inactive fallback.
- WhatIf/no-write behavior and the required public plan-delete route.

Preserve expected exceptions, output, confirmation, asynchronous behavior, and explicitly unsupported variants.

## 5. Prove the transport behavior

Use focused shared-runtime tests and, when authorized, live/record transport observers. An observer must see the actual outgoing write after the policy handler, not a pre-handler request or a prerecorded placeholder.

Assert:

1. An active eligible write obtains a non-empty, non-filtered policy header.
2. The acquisition payload represents the correct original operation URI, HTTP method, body, and change reference.
3. Authentication, auxiliary authorization, correlation headers, body readability, and cancellation remain correct.
4. Acquisition failure prevents the intended write from being reported successful.
5. Polling/final GET and other ineligible methods carry no inherited policy header through the corrected Common path and do not request new tokens.
6. Cleaning cloned reads does not change the original write.
7. Eligible writes with acquisition inactive retain an existing header, as required by the shared contract.
8. No-write WhatIf routes send neither a protected write nor an acquisition request.

Do not persist policy tokens, authorization headers, secrets, or signed polling credentials. Blacklist/filter values in recorded output without removing the runtime assertion.

## 6. Regenerate recordings honestly

- Compare the generated API version and pinned Swagger with recorded requests before trusting playback.
- Use the original scenario Record workflow against the current API; update matching fixture metadata.
- Keep fixtures isolated, supported in their chosen location, and owned by explicit setup/cleanup.
- Preserve unselected recordings: some harnesses initialize files even for scenarios not selected to run.
- Do not rewrite API versions, responses, or resource state to simulate a successful regeneration.
- Separate genuine recording from deterministic secret sanitization. Only redact recognized sensitive polling parameters, consistently across lookup keys, request URLs, and `Azure-AsyncOperation`/`Location` headers.
- Preserve case-sensitive keys, URL forms, body content, arrays, and cardinality. Detect duplicate normalized keys and malformed entries before replacing a file atomically.
- Validate sanitization on both Windows PowerShell and PowerShell Core when these hosts are supported.
- Playback confirms replay compatibility; it cannot re-prove an acquired token or current service policy behavior.

The historical Key Vault and Redis fixes are examples of genuine regeneration, not permission to hand-edit old API payloads.

## 7. Diagnose CI at the failing layer

1. Read checks for the current head; identify the failed platform/job/task, not just the overall failure.
2. Read its log and precise assertion. Separate generation, build, import, static-analysis, fixture/playback, transport, policy, and environment failures.
3. Reproduce the smallest failing behavior before editing.
4. Fix the layer that owns it; do not weaken policy assertions, disable tests, or alter recordings to hide it.
5. Run relevant existing tests and focused regressions, push to the actual PR source repository, then inspect the newly triggered checks.

### AsJob playback race

In the recorded Functions macOS failure, 100 calls to playback's non-sleeping `Start-TestSleep` exhausted a nominal 300-second timeout in milliseconds. The job still legitimately ran asynchronously.

The fix uses real `Wait-Job -Timeout ($WaitTimeInSeconds * $MaxNumberOfTries)`, returns the completed/failed job state, and throws explicitly on timeout. Validate delayed completion, an already-completed job, failure, and bounded timeout; do not fake a completed state.

The fix passed eight existing playback tests and four real-job checks on each PowerShell host. Subsequent CI on the exact fix head passed macOS, Linux, Windows Core, and Windows PowerShell. These are job-wait/playback results, not live Change Safety transport coverage.

## 8. Report coverage without overstating it

Use separate statuses:

- Source enabled.
- Public metadata verified.
- Forwarding behavior tested.
- Live acquisition observed.
- Read/LRO isolation observed.
- Policy outcome verified.
- Blocked, intentionally unsupported, or not tested.

State exact commands/sets, versions, source, hosts, and cleanup. Do not count an API/model-construction error as successful acquisition, an accepted parameter as an observed header, or one passing set as all sets. Reused older evidence must identify the unchanged code boundary and cannot certify a newly added path.
