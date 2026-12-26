# Azure Storage Security, SAS & Network Access

**AZ-104 Portfolio Project #3 | Rollin Francois | December 2026**

## Overview
Implemented Azure Storage security controls and validated private blob access, user delegation SAS, immutability, Azure Files, and storage firewall restrictions in a personal training subscription. Based on [Microsoft Learn AZ-104 Lab 07](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_07-Manage_Azure_Storage.html).

## Architecture
See [`AZ104-Project3-Storage-Security-AsBuilt.drawio`](AZ104-Project3-Storage-Security-AsBuilt.drawio) for the editable as-built architecture. Export a PNG from diagrams.net and add it to this repository.

## Resources and controls
- Resource group: `az104-rg7`; storage account: `az104sa2026` (StorageV2, Standard, RA-GRS, East US / West US).
- Private blob container: `data`; blob prefix: `securitytest/`.
- 180-day **Unlocked** container immutability policy.
- Lifecycle rule: `Movetocool`, base block blobs older than 30 days to Cool tier.
- File share: `share1`, classic SMB, Transaction optimized.
- Network: `vnet1` (`10.0.0.0/16`), `default` (`10.0.0.0/24`), `Microsoft.Storage` service endpoint.
- Storage firewall: selected networks only; client public IP rule removed.
- Data-plane RBAC: Storage Blob Data Contributor and Storage File Data Privileged Contributor.

## Test results
| Test | Result |
| --- | --- |
| Anonymous direct blob URL | **Denied**, `PublicAccessNotPermitted` |
| Read-only user delegation SAS | **Passed**, private HEIC downloaded |
| Immutability enforcement | **Passed**, blob deletion blocked |
| Azure Files upload | **Passed**, desktop Storage Explorer upload verified in portal |
| External client after IP removal | **Denied**, HTTP 403; firewall diagnostic |
| Lifecycle rule | Configured, not aged 30 days to observe transition |
| RA-GRS | Configured, failover not tested |
| Allowed subnet | Rule configured, in-VNet access not functionally tested |

## Troubleshooting
- A blob initially uploaded at the container root could not be deleted under an active 180-day immutability policy. The unlocked policy was removed temporarily, the misplaced blob deleted, and the policy re-added.
- Initial `share1` creation returned an empty portal error; a second attempt with the same settings succeeded. Root cause was not established.
- After removing the Mac client's IPv4 allow rule, Storage Browser returned HTTP 403 with a storage firewall diagnostic.

## Security and cleanup
**Never commit SAS URLs, account keys, signatures, or unredacted credentials.** The SAS was tested successfully, but the full token is intentionally omitted. The lab resources are **not yet confirmed cleaned up**. Before deletion, verify the 180-day policy remains unlocked and remove it if needed. Delete `az104-rg7` only after evidence is preserved, then verify resource removal and update this section with the actual date.

## Evidence to add
- [X] Architecture PNG export
- [X] Redacted screenshots: private URL denial, SAS success, immutability error, Azure Files upload, final 403
- [X] Confirm and document Azure resource cleanup

## Skills demonstrated
Azure Storage, Blob Storage, Azure Files, user delegation SAS, Microsoft Entra RBAC, immutable storage, lifecycle management, Azure virtual networks, service endpoints, storage firewall troubleshooting.
