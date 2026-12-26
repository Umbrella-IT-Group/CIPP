# Merging our open pull requests on CyberDrain/CIPP

Sixteen pull requests, mostly for Microsoft Defender. Checked on 26 December 2026 against `dev` `9cfd963fc`.

## In short

- **Any order works, with two exceptions:** [1919](https://github.com/CyberDrain/CIPP/pull/1919) goes before [1935](https://github.com/CyberDrain/CIPP/pull/1935), and [1924](https://github.com/CyberDrain/CIPP/pull/1924) before [1926](https://github.com/CyberDrain/CIPP/pull/1926). With a merge commit, the second of each pair needs no rebase.
- **Merged all together they pass:** backend 19,661 passed, 1 failed (a test that needs outside DNS, the same on plain `dev`); frontend 4,103 passed. That run used the order below, with the two generated files rebuilt.
- **Only generated files can conflict:** `backend/Config/openapi.json` and `backend/Config/baselineStandards.json`, between [1917](https://github.com/CyberDrain/CIPP/pull/1917) and either 1926 or [1931](https://github.com/CyberDrain/CIPP/pull/1931). Keep either side, then start the workflows **Update OpenAPI Spec** and **Update Baseline Standards JSON**. Each opens a pull request that rebuilds its file; they also run daily. Until the API file is rebuilt, one backend test (`OpenApiSpec.Tests.ps1`) fails, because it wants every endpoint listed. In the order below only `openapi.json` conflicts, once, at the last step.
- **After several baseline pull requests**, `baselineStandards.json` can merge cleanly and still have two entries in a different order than the script writes. The same workflow fixes that.
- **You can also leave a conflict to us:** we will rebase the branch with both files rebuilt.
- **Taking one back:** each can be reverted alone, except 1919 once 1935 is in, and 1924 once 1926 is in.

## Suggested order

| | Pull request | What a technician gets | Good to know before merging |
| --- | --- | --- | --- |
| 1 | [1939](https://github.com/CyberDrain/CIPP/pull/1939) fix | Templates saved from the Defender deployment page no longer overwrite the default Defender policies | Three files. Templates saved earlier keep the old name |
| 2 | [1941](https://github.com/CyberDrain/CIPP/pull/1941) fix | **Create Tenant Override** opens with what the baseline sets | Touches the shared baseline engine and the settings form |
| 3 | [1919](https://github.com/CyberDrain/CIPP/pull/1919) | Scan schedule, file hash and exclusion visibility in the Defender antivirus baseline | Blank by default |
| 4 | [1935](https://github.com/CyberDrain/CIPP/pull/1935) | Defender policy baselines can target a group and leave one out | **After 1919.** Shared Defender policy writers gain optional parameters |
| 5 | [1914](https://github.com/CyberDrain/CIPP/pull/1914) | DMARC handling in the anti-phishing baseline | Off until chosen |
| 6 | [1922](https://github.com/CyberDrain/CIPP/pull/1922) | Teams reports go where reported mail goes | Only when the new choice is picked |
| 7 | [1916](https://github.com/CyberDrain/CIPP/pull/1916) | Spoofed senders on the Tenant Allow/Block Lists page | Changes one existing baseline: **Allow Phishing Simulations in Spoof Intelligence** no longer counts blocked pairs as allowed. Permission checks on buttons now ignore letter case |
| 8 | [1918](https://github.com/CyberDrain/CIPP/pull/1918) | Classification on Defender incidents and alerts | On Defender Alerts, "Set status to active" becomes "new" |
| 9 | [1920](https://github.com/CyberDrain/CIPP/pull/1920) | Priority accounts: row action, column, two baselines | The column is empty in cached views until the next mailbox sync |
| 10 | [1921](https://github.com/CyberDrain/CIPP/pull/1921) | Alert: email clean-up waiting for approval | Opt-in |
| 11 | [1933](https://github.com/CyberDrain/CIPP/pull/1933) | Alert: Defender devices that need attention | Opt-in. The first run in a tenant that is part-way through onboarding lists every computer still to do |
| 12 | [1938](https://github.com/CyberDrain/CIPP/pull/1938) | Defender threats in client reports | **Starts by itself:** one more nightly Intune export for every Intune tenant |
| 13 | [1924](https://github.com/CyberDrain/CIPP/pull/1924) | Custom detection rules page | **New Graph permission,** `CustomDetection.ReadWrite.All`. Until a tenant's permissions are refreshed, the nightly run logs an error for it, if it has a Defender XDR licence |
| 14 | [1926](https://github.com/CyberDrain/CIPP/pull/1926) | Custom detection templates and their baseline | **After 1924.** The largest one |
| 15 | [1931](https://github.com/CyberDrain/CIPP/pull/1931) | Defender web content filtering: page and baseline | Uses the Defender portal's undocumented back end |
| 16 | [1917](https://github.com/CyberDrain/CIPP/pull/1917) | Defender indicator templates and their baseline | Last, because of the generated files. Tenants on Defender for Endpoint Plan 1 start being collected |

Every new baseline and alert does nothing until somebody adds it. Only 1924 asks for a new permission.

## How this was checked

All sixteen were merged one after another onto `dev` in a scratch copy, the two generated files were rebuilt with `build/tools/build-openapi.ps1` and `build/tools/Update-BaselineStandardsJson.ps1`, and both whole test suites were run on the result. Every pair was also merged on its own to look for conflicts.
