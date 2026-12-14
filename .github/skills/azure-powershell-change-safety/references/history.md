# Change Safety history and provenance

Audit snapshot: **2026-12-15**. Recheck current code, package releases, and PR state before applying historical details.

This reference covers the SDK/runtime foundations, generator work, initial AutoRest rollout, all 34 original #30198 commits, final-batch/preparation revisions, recording and CI fixes, and companion-module customizations. Implementation, test, configuration, and fixture changes were inspected for distinct cases; large duplicated generated expectations and serialized recording payloads are not reproduced here. Removal/revert commits determine the final solution, not an earlier experimental patch.

## Shared runtime and generator

| Repository / source | Contribution and final disposition |
|---|---|
| [Common `ff99185a7fc` / #449](https://github.com/Azure/azure-powershell-common/commit/ff99185a7fc08ccc0ae1c5f34d1da76ec0e0a341) | SDK dynamic parameters, inherited ARM pipeline handler, synchronous token acquisition, eligible methods, and failure handling. Merged. |
| [Common `b50c5be276f` / #452](https://github.com/Azure/azure-powershell-common/commit/b50c5be276f32c37f00a95442c3764ea53160165) | Forward client request ID and use AzPS exception types. Merged. |
| [Common `917953d8420` / #454](https://github.com/Azure/azure-powershell-common/commit/917953d842040c2a247922b851cec5b4071a60f5) | Extract shared `PolicyTokenAcquirer` / `ChangeSafetyParameters` without changing the existing wire contract. Merged. |
| [PowerShell `dbfadca26c6` / #29222](https://github.com/Azure/azure-powershell/commit/dbfadca26c6e6935c679f21fd92d88547a43a22f) | Consume Common support and preserve base dynamic parameters in SDK overrides, including Accounts config, Network, Resources, Storage, CosmosDB, DataMigration, and IoT paths. |
| [PowerShell `bb17bf72755` / #29671](https://github.com/Azure/azure-powershell/commit/bb17bf72755) | SDK module release-note/dependency integration. Changelog presence alone does not certify every command path. |
| [Accounts `96d8749dd6b` / #29840](https://github.com/Azure/azure-powershell/commit/96d8749dd6b61905e67eb05a1f68a594d93c3024) | AutoRest VTable delegate, optional pipeline step, true-switch/non-whitespace-reference activation, and parameter-contract tests. |
| [Generator `22646ff5` / #1549](https://github.com/Azure/autorest.powershell/commit/22646ff5033eeea2b3d2128ee48ee5af18c6c61e) | Opt-in Azure management-plane inline dynamic parameters and generated module hookup; exclude data-plane/read-only operations. |
| [Generator `45a47470` / #1555](https://github.com/Azure/autorest.powershell/commit/45a47470bb4f34ca47e099cdf4f017d8e447f8fa) | Detect custom-function dynamic blocks as well as compiled interfaces. |
| [Generator #1561](https://github.com/Azure/autorest.powershell/pull/1561): [`47fcc51d`](https://github.com/Azure/autorest.powershell/commit/47fcc51dea70f6aeb881ca4184c3eca32137ee55), [`87715118`](https://github.com/Azure/autorest.powershell/commit/87715118b22cf267f64fdfdf879adf8990f702cc), [`c436ba75`](https://github.com/Azure/autorest.powershell/commit/c436ba755c85b0163e24b2817930b91c39c61bb9) | Progression to unbound discovery for both cmdlets and functions, followed by removal of redundant new null guards and genuine emitter expectation regeneration. Merged as `cc38c826f3738a55692a6c782d07ae5538f2003e`; published as 4.0.761. |
| [Common #457](https://github.com/Azure/azure-powershell-common/pull/457), merged [`dd3d8c29c36`](https://github.com/Azure/azure-powershell-common/commit/dd3d8c29c362caabd6d7f11bb992ce60d6c00181) | Clean inherited policy headers on ineligible methods; preserve inactive eligible writes and the original public method name. |
| [Common #457 commit series](https://github.com/Azure/azure-powershell-common/pull/457/commits) | `309f145a55f` -> `3f8bce0c8af` -> `98962da3431` -> `ecb433cc50f` -> `26880b00263` -> `d9fe38ea70a` -> `3772a051ce5`: broaden cleanup beyond GET/HEAD, avoid a redundant renamed-method compatibility wrapper, remove unrelated README changes, and use already-CI-tested test dependency versions. |
| [PowerShell `7e4cfba148e`](https://github.com/Azure/azure-powershell/commit/7e4cfba148e760cdfc25e8eac1770d8dbb8c4124), merged [`dddde772e25` / #30504](https://github.com/Azure/azure-powershell/commit/dddde772e25) | Consume Common 1.3.115-preview consistently, including the Storage tools package path. |

## Rollouts and scope

- [#29999 / `ddb9169b5cd`](https://github.com/Azure/azure-powershell/commit/ddb9169b5cd78802daf6c81bf25f9e2b432a99c1): Cdn opt-in and custom-fronted profile/migration dynamic bridges.
- [#30117 / `a50c7e5230b`](https://github.com/Azure/azure-powershell/commit/a50c7e5230b3dde104e7f0811c74fa444e809a67): initial additional AutoRest projects, including ContainerInstance, ContainerRegistry, EventGrid, EventHub, Kusto, ManagedServiceIdentity, Monitor DataCollectionRule, Network Security Perimeter, and ServiceBus. Inspect existing project settings for other already-enabled paths rather than inferring a new opt-in from release notes.
- [#30211 / `95c4e29b0c1`](https://github.com/Azure/azure-powershell/commit/95c4e29b0c196f72f12a231cdbd6cb38cff9938c): supported-read-parameter filters and dynamic-value copying for Cdn, EventHub, ServiceBus, and Network Security Perimeter RMW paths.
- [#30286 / `4b50751a269`](https://github.com/Azure/azure-powershell/commit/4b50751a269d2b44109452e5eac95f064372a01a): independent Key Vault API `2026-02-01` completion and genuine recordings; prerequisite to trusting that playback.
- [#30198](https://github.com/Azure/azure-powershell/pull/30198), final head [`3bc1c885ca8`](https://github.com/Azure/azure-powershell/commit/3bc1c885ca875e87e967150790c626d1d8fa89a7), merge [`382a7f18030`](https://github.com/Azure/azure-powershell/commit/382a7f1803050368c814c438e035d24a60b91af9): 12 modules / 13 AutoRest projects: Aks, CloudService, Compute, Dns, DnsResolver, EdgeAction, Fleet, KeyVault, RedisEnterpriseCache, Resources Authorization and DataBoundary, Storage, Websites.

### Original #30198 commit index

The following are all 34 commits returned by the PR commit list. Related mechanical changes and removals are grouped by their lesson in the case catalogue, rather than copied as 34 separate recipes.

| Commit | Change / lesson |
|---|---|
| [`4e7cb6993cb`](https://github.com/Azure/azure-powershell/commit/4e7cb6993cbf29851349a7ec66efbdb18e306729) | Initial additional opt-ins and custom bridges. |
| [`7228ab1d6ab`](https://github.com/Azure/azure-powershell/commit/7228ab1d6abc879ca08673d13af1196044b00127) | Initially broad remaining-module enablement. |
| [`ba3d6f8c12b`](https://github.com/Azure/azure-powershell/commit/ba3d6f8c12be7b14237744a7580270247a972faf) | Defer complex modules instead of claiming unsupported orchestration. |
| [`0e66362d8fe`](https://github.com/Azure/azure-powershell/commit/0e66362d8fe96402c6c0c963ae0a9f38f4ccf0f8) | Generic bound-dynamic-value forwarding for EdgeAction deployment. |
| [`9ca8edf0db6`](https://github.com/Azure/azure-powershell/commit/9ca8edf0db67313dcd48d19078c6519f42f169d3) | Generic supported-parameter/alias read filter for Key Vault. |
| [`efbcb0c426a`](https://github.com/Azure/azure-powershell/commit/efbcb0c426aade3b1aece8586f2e05582520f157) | Temporary Aks deferral; later main/backend support determines final scope. |
| [`50eaae8a21f`](https://github.com/Azure/azure-powershell/commit/50eaae8a21ff43d54ceaef4c0bfc052ae70555a5) | Temporary CloudService deferral pending wrapper investigation. |
| [`85a02cda603`](https://github.com/Azure/azure-powershell/commit/85a02cda603390bc6cce00f4d6ce7af2760a4f79) | Correct handling after signature review; distinguish CloudService generated support from legacy Synapse generation. |
| [`8e35eacfac5`](https://github.com/Azure/azure-powershell/commit/8e35eacfac5c13448775573745468a0bb7329707) | Key Vault API recording refresh, later separated/replaced by prerequisite work. |
| [`54585761be9`](https://github.com/Azure/azure-powershell/commit/54585761be92ad234ae2014d71a46a38d7a567e5) | Experimental static-app identity conversion, not the retained solution. |
| [`71e93c2c5e9`](https://github.com/Azure/azure-powershell/commit/71e93c2c5e9475800efc20f8282ccb0050efbede) | Remove that expansion; keep the supported static-app create path. |
| [`d4712a7daa4`](https://github.com/Azure/azure-powershell/commit/d4712a7daa40b7b2eab6224f0e752daa96f4e754) | Managed HSM LRO recording completeness. |
| [`653782ef903`](https://github.com/Azure/azure-powershell/commit/653782ef90379a6cbbbb020aab98938461a95d3f) | Integrate upstream after Websites parameter cleanup. |
| [`155eab13857`](https://github.com/Azure/azure-powershell/commit/155eab13857ecc1f7655ae1be1d4771647d79b0d) | Compute discovery helper and CloudService create forwarding. |
| [`4a7fd66ac55`](https://github.com/Azure/azure-powershell/commit/4a7fd66ac55b80ea20f59596fb65996b57d8aff2) | Initial Storage migration forwarding tests. |
| [`ed5b1b79f78`](https://github.com/Azure/azure-powershell/commit/ed5b1b79f78d5193ca4c9336a602f1b72dee2748) | Remove invalid Storage test arguments and adjust playback; not a substitute for genuine API recording refresh. |
| [`f323b87cc9a`](https://github.com/Azure/azure-powershell/commit/f323b87cc9adfe6d84609c1fd4eb2ee68ed68c3c) | Remove the initial added Storage tests. |
| [`06c19570747`](https://github.com/Azure/azure-powershell/commit/06c19570747da783667be2dee95e9aa6c59ac5d1) | Remove unrelated Key Vault recording updates. |
| [`f7a0bc23e84`](https://github.com/Azure/azure-powershell/commit/f7a0bc23e8474bad43cc69b22f229585f2867ac8) | Integrate upstream prerequisites without losing feature changes. |
| [`11b49905803`](https://github.com/Azure/azure-powershell/commit/11b499058033b19613a4f476b3e01345e6c7bdf7) | CloudService VIP swap raw-REST bridge and DataBoundary opt-in. |
| [`3822afbb544`](https://github.com/Azure/azure-powershell/commit/3822afbb5445b4417da1c9487e5e7d9cc910887b) | All four Storage variant mappings and five bound-value scenarios; Pester 4 dynamic-proxy capture. |
| [`8fc3931b28e`](https://github.com/Azure/azure-powershell/commit/8fc3931b28e1e7f518a25b05091aa648e911eede) | Merge upstream and retain compatible stable EdgeAction API configuration. |
| [`21ef803d68d`](https://github.com/Azure/azure-powershell/commit/21ef803d68d710253afa9ea0c41d40a5c229fb87) | Genuine DNS/Compute recordings and live write-header observations. |
| [`543e54dee3a`](https://github.com/Azure/azure-powershell/commit/543e54dee3a559f55e44aa2d6d01a2e2aa37d758) | Isolated Redis Change Safety fixtures and recordings. |
| [`07a2a748e71`](https://github.com/Azure/azure-powershell/commit/07a2a748e71365df6fc643bc9ba513789cba7f02) | Genuine EdgeAction recordings and observer coverage. |
| [`f5aa38f0a9b`](https://github.com/Azure/azure-powershell/commit/f5aa38f0a9b63d95e5324c7288a4346b10afdc52) | Upstream integration. |
| [`2211e943559`](https://github.com/Azure/azure-powershell/commit/2211e9435597d576af61bab07f6af1a4f6f628f6) | Align DataBoundary fixture identity with recorded requests. |
| [`00dbc7e9b26`](https://github.com/Azure/azure-powershell/commit/00dbc7e9b26efc59bc93dd88598f96a9ecaf3e14) | Case-sensitive, collision-checked Redis polling-URL sanitization. |
| [`fa926392022`](https://github.com/Azure/azure-powershell/commit/fa926392022a95d8dc8ec57e8a563836d32438ff) | Integrate upstream while preserving Compute release notes. |
| [`5e93a41af20`](https://github.com/Azure/azure-powershell/commit/5e93a41af20ca7f79e7e0169ba74a080550729d4) | Upstream integration. |
| [`c14f7373dcd`](https://github.com/Azure/azure-powershell/commit/c14f7373dcd0d1bb1d8f7c2f612a6290550eb3ca) | Real Redis `2026-09-01` regeneration in a supported location. |
| [`68ec55590f2`](https://github.com/Azure/azure-powershell/commit/68ec55590f2b4218e4da92c2e6e7575c4cd7a849) | Upstream integration. |
| [`0da21f2f55d`](https://github.com/Azure/azure-powershell/commit/0da21f2f55d30b33060bf4c9d152aa1c8df3b856) | DNSSEC polling-URL normalization with replay invariants. |
| [`3bc1c885ca8`](https://github.com/Azure/azure-powershell/commit/3bc1c885ca875e87e967150790c626d1d8fa89a7) | Final production-focused scope: remove test/recording changes and report external live evidence honestly. |

## Final batch and preparations

| Source | Contribution / disposition |
|---|---|
| [`eca2903a301`](https://github.com/Azure/azure-powershell/commit/eca2903a301df764f13245083e52be8edd156f25) | Original five-module implementation: ApplicationInsights, FrontDoor, Functions, HanaOnAzure, Synapse. Includes Functions multi-resource and compensation forwarding. Broader than final target scope. |
| [`21a78fdfcb2`](https://github.com/Azure/azure-powershell/commit/21a78fdfcb2c215044db81f4c172ef8db2e0c2dd) | Remove five Change Safety test files from the feature PR. |
| [`53fed5d9d63`](https://github.com/Azure/azure-powershell/commit/53fed5d9d631a68aa0d8934192584a8cf8f18df8) | Initially separate Accounts preparation plus Synapse v4 migration. The migration is historical, not retained. |
| [`609a0e74ee7`](https://github.com/Azure/azure-powershell/commit/609a0e74ee746d7a8c26df6d73747b21af296fe5) | Remove preparations from feature enablement; document dependency order. |
| [`5674b2198c8`](https://github.com/Azure/azure-powershell/commit/5674b2198c8ed7aea206cb3dc577a7130b782d88) | Remove internal Accounts dependency notes from customer changelogs. |
| [`66e84916f5e`](https://github.com/Azure/azure-powershell/commit/66e84916f5e1da0e94d9fe9b5e3ea63966fda9d3) | Repair previously enabled CloudService, Dns, DnsResolver, and Fleet minimums below 5.5.2. |
| [`c2a5c9ec90c`](https://github.com/Azure/azure-powershell/commit/c2a5c9ec90c0bc45d10b02a05794b1105c7eff5b) / [#30538](https://github.com/Azure/azure-powershell/pull/30538) | Remove all Synapse/Hana preparation. Final Accounts-only scope: five native manifests (ApplicationInsights plus the four above), seven matching requirement READMEs (also FrontDoor/Functions); 12 files. |
| [`11681f947a8`](https://github.com/Azure/azure-powershell/commit/11681f947a8899eff834c69df3da090298371828) / [#30537](https://github.com/Azure/azure-powershell/pull/30537) | Remove all Synapse/Hana enablement. Retain the three coherent module-wide implementations; no generator migration or feature-PR dependency bumps. |
| [`28063ff033c`](https://github.com/Azure/azure-powershell/commit/28063ff033cdd281a6756e6c6990465a3cf19239) | Fix existing Functions playback AsJob waiting with bounded real `Wait-Job`; no production cmdlet or recording changes. |

Accounts preparation snapshot: 25 existing/planned AutoRest modules met the 5.5.2 floor with the preparation applied; 18 higher minimums were preserved. Earlier counts including the subsequently removed Synapse/Hana work are not the final denominator.

## Deferred and superseded work

- [Common #456](https://github.com/Azure/azure-powershell-common/pull/456): proposed explicit request-scoped policy-header metadata; closed, not the retained solution.
- [Generator #1560](https://github.com/Azure/autorest.powershell/pull/1560), revert [`a798412a`](https://github.com/Azure/autorest.powershell/commit/a798412a0bf3406a3cba7a7aa610d055ad502e70): generator-level request-scoped LRO header changes reverted. Use the merged Common cleanup as the reference solution.
- [Common #458](https://github.com/Azure/azure-powershell-common/pull/458): CLI-alignment proposal, closed in favor of overlapping [#455](https://github.com/Azure/azure-powershell-common/pull/455).
- Common #455 was **open** at this audit snapshot. Its API `2026-07-01`, resource-group/subscription acquisition scope, and revised no-token policy-denial semantics must not be presented as released simply because a draft or local tests exist.
- The [audited merged acquirer](https://github.com/Azure/azure-powershell-common/blob/dd3d8c29c362caabd6d7f11bb992ce60d6c00181/src/Common/PolicyTokenAcquirer.cs) used API `2025-03-01`, extracted subscription scope, rejected 202/empty token responses, and did not implement tenant/management-group acquisition scope.

## Companion module

- [`d040e8ad720` / #29651](https://github.com/Azure/azure-powershell/commit/d040e8ad7204a7acf07ee8f8313869f9a201b19e): initial `Az.ChangeSafety` preview, custom Targets wrappers, validation, `IAny`, typed input routing, stage-map fallback, error overrides, tests/help, and bundled service contracts.
- [`11d4dbf50dd` / #29903](https://github.com/Azure/azure-powershell/commit/11d4dbf50ddbb358a7e30288883fd71d69bef4e7): module mapping.
- [`ed189b9cfe9` / #29914](https://github.com/Azure/azure-powershell/commit/ed189b9cfe90fd6a41daba60ec432c530194c374): manifest Prerelease packaging adjustment.
- [Custom source at audited main](https://github.com/Azure/azure-powershell/tree/00139231c2b4c9e94157cd6ee52e6d212bd253e7/src/ChangeSafety/ChangeSafety.Autorest/custom): preserve the actual scoped routing, validation/default windows, target-array conversion, and explicit error behavior when maintaining this module.

## Evidence and status snapshot

- #30198's production-equivalent live investigation accounted for **178 command names / 580 declared parameter sets**. **130 names** completed at least one positive acquisition path. These figures do not mean 178 passing commands or 580 passing parameter sets.
- Its environment included Accounts 5.5.5, Common 1.3.115-preview, generator 4.0.761, and build 381969. Do not reuse this as proof for later ApplicationInsights/FrontDoor/Functions paths.
- The final three-module metadata check covered **24 custom wrappers / 55 parameter sets**, four negative read/object checks, and syntax for 26 retained scripts on both PowerShell hosts. Compiled artifacts from the unchanged retained implementation were reused; no fresh Azure live testing was claimed.
- The AsJob CI fix reproduced the original nominal 300-second wait returning `Running` in **324 ms**. Eight existing playback tests passed, plus four real-job regression cases on each of Windows PowerShell 5.1 and PowerShell 7.
- At head `28063ff033c`, new builds **386337** (Core) and **386338** (Windows PowerShell) subsequently passed, including macOS. This proves the CI repair, not live policy-token transport behavior.
- #30537 and #30538 remained separate open drafts at this audit snapshot. Preparation must be incorporated before shipping the feature.
- Removed historical Change Safety tests/recordings are not in the final feature diff. Its sole later test-infrastructure change is the existing job-wait helper repair.
