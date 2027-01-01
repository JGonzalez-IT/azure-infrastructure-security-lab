# Azure Infrastructure Security Lab

**Designed and implemented by Jeremy Gonzalez | Personal Azure lab | December 2026 – January 2027**

## Project overview

I built a segmented Azure environment to gain hands-on experience with cloud infrastructure deployment, secure remote administration, network troubleshooting, identity-based storage access, and centralized monitoring.

The environment hosted a private Linux web application that could be reached from an authorized administrative workstation without publishing the workload VM directly to the internet. I implemented layered network and identity controls, deliberately introduced connectivity failures, diagnosed the root causes, restored service, and validated access decisions using Azure Monitor.

This is a personal learning environment, not a production deployment or a formal compliance assessment. No employer resources or real application data were used for this demonstration.

## Architecture

![Azure lab architecture showing the workstation, peered virtual networks, private workload, Blob Storage and Log Analytics](architecture/azure-architecture.png)

| Component | Configuration |
| --- | --- |
| Resource group | `rg-cloud-engineering-lab` (East US) |
| Management VNet | `vnet-management` — 10.0.0.0/16 |
| Management subnet | `snet-management` — 10.0.1.0/24 |
| Management VM | `vm-management` — 10.0.1.4, public IP, SSH jump host |
| Workload VNet | `vnet-workloads` — 10.1.0.0/16 |
| Workload subnet | `snet-workloads` — 10.1.1.0/24 |
| Workload VM | `vm-workload` — 10.1.1.4, no public IP, Python HTTP server |
| Data layer | Azure Blob Storage, `application-data` container, demonstration `config.json` |
| Identity | System-assigned managed identity on workload VM |
| Monitoring | `law-cloud-engineering-lab`, Azure Monitor diagnostic settings and KQL |

## 1. Network segmentation and secure administration

I deployed two virtual networks with distinct address spaces and associated a network security group (NSG) with each subnet. Before configuring VNet peering, a TCP connection to the workload VM timed out. After peering, I verified the private route with Network Watcher **Next hop** and successfully connected over SSH.

### Custom inbound NSG rules

| NSG | Priority | Source | Destination port / protocol | Action |
| --- | ---: | --- | --- | --- |
| nsg-management | 100 | Authorized public IP (redacted) | TCP 22 | Allow |
| nsg-management | 200 | Any | Any | Deny |
| nsg-workloads | 100 | 10.0.1.0/24 | TCP 22 | Allow |
| nsg-workloads | 110 | 10.0.1.0/24 | TCP 80 | Allow |
| nsg-workloads | 200 | Any | Any | Deny |

The explicit deny rules take precedence over the default inbound rules. The controls restrict new inbound connections; this is not a claim that all outbound traffic was restricted. Peering supplied system routes between the two VNets; no transit firewall was necessary for direct connectivity in this design.

**Evidence:** [Management NSG](evidence/screenshots/04-management-nsg-inbound-rules.png) · [Workload NSG](evidence/screenshots/06-workload-nsg-inbound-rules.png) · [Peering](evidence/screenshots/11-vnet-peering-connected.png) · [Next hop](evidence/screenshots/13-network-watcher-next-hop-validation.png)

Network Watcher IP flow verify confirmed that SSH from the management VM would be allowed and RDP (TCP 3389) would be denied. ICMP ping continued to fail under the configured inbound policy, even when permitted TCP connections succeeded.

![Network Watcher verifies SSH access is allowed](evidence/screenshots/14-ip-flow-verify-ssh-allowed.png)

## 2. Private web application and SSH tunneling

I hosted a lightweight demonstration webpage with Python's HTTP server on TCP port 80 of the workload VM. The management VM was the administrative entry point, and the workload had no public IP.

From the management VM, I confirmed the application responded over its private IP:

```bash
curl -I --connect-timeout 5 http://10.1.1.4
```

The response was `HTTP/1.0 200 OK`. I then used local SSH port forwarding to access the internal application from my workstation at `http://localhost:8080`. The SSH tunnel carried traffic to the jump VM; the jump VM established the private connection to the workload's HTTP listener. The browser did not connect directly to a public workload endpoint.

SSH local port forwarding was established using the following command syntax. The management VM's public IP address has been redacted for privacy.

```bash
ssh -N -L 127.0.0.1:8080:10.1.1.4:80 azureadmin@<management-public-ip>
```

![Demonstration web application accessed through localhost and the SSH tunnel](evidence/screenshots/18-internal-web-application-ssh-tunnel.png)

## 3. Troubleshooting: simulated HTTP outage

I intentionally changed the workload NSG's HTTP rule to deny traffic and reproduced an application connectivity failure. I used a layered troubleshooting approach:

1. Tested HTTP from the management VM using `curl`; the connection timed out.
2. Tested TCP 22 using `nc`; SSH connectivity still succeeded, narrowing the issue to the application port or its policy.
3. Used Network Watcher IP flow verify for TCP 80, which identified the matching NSG rule as the cause of the denial.
4. Restored the HTTP rule to Allow.
5. Re-ran the application and SSH tests; HTTP returned 200 and TCP 22 succeeded.

| Test | Before remediation | After remediation |
| --- | --- | --- |
| TCP 80 / HTTP | Timeout | 200 OK |
| TCP 22 / SSH | Success | Success |
| IP flow verify for HTTP | Denied by matching NSG rule | HTTP access confirmed by retest |

**Evidence:** [Failure](evidence/screenshots/19-simulated-http-connectivity-failure.png) · [Root cause](evidence/screenshots/20-root-cause-nsg-http-denied.png) · [Recovery](evidence/screenshots/21-post-remediation-service-recovery.png)

## 4. Identity-based storage access

I configured Azure Blob Storage for demonstration application configuration data and enabled a system-assigned managed identity on the workload VM. Instead of storing a password or storage access key on the VM, I used an access token obtained from the Azure Instance Metadata Service for the Azure Storage resource.

I assigned **Storage Blob Data Reader** to the workload identity at the container scope, enabling reads without granting writes. I disabled anonymous blob access and shared-key authorization, required secure transfer, configured minimum TLS 1.2, and restricted storage network access to selected networks using a storage firewall and service endpoint.

This design combines two independent authorization boundaries: the network must be allowed, and the requesting identity must have the required data-plane permission. The storage service endpoint is not a private endpoint; no private endpoint was deployed in this lab.

| Validation | Observed result | What it demonstrated |
| --- | --- | --- |
| Managed identity GET of config.json | 200 OK | Authorized read succeeded |
| Managed identity PUT to test blob | 403 AuthorizationPermissionMismatch | Reader role prevented writes |
| Management VM request without token | 403 AuthorizationFailure | Request from the management path was rejected; authentication was not supplied |
| Workload identity GET after removing permitted network access | 403 AuthorizationFailure | Storage networking restriction blocked the request |
| Workload identity GET after restoring network access | 200 OK | Permitted network and identity restored access |
| Anonymous GET from workload | 401 NoAuthenticationInformation | Authentication required |

![Container-level Azure RBAC assignment for the workload VM](evidence/screenshots/24-managed-identity-container-rbac.png)

**Evidence:** [Managed identity](evidence/screenshots/22-workload-system-assigned-managed-identity.png) · [Storage configuration](evidence/screenshots/23-storage-account-security-configuration.png) · [Read success](evidence/screenshots/25-managed-identity-blob-read-success.png) · [Write denied](evidence/screenshots/26-managed-identity-blob-write-denied.png) · [Firewall denial](evidence/screenshots/28-storage-firewall-access-denied.png) · [Access restored](evidence/screenshots/29-storage-firewall-access-restored.png)

## 5. Centralized storage monitoring

I created a Log Analytics workspace and configured Blob Storage diagnostic settings to send Storage Read, Storage Write and Storage Delete logs to Azure Monitor. I then generated controlled successful and unsuccessful requests and queried the `StorageBlobLogs` table.

The captured results included:

| Operation | Authentication | Status | Meaning |
| --- | --- | --- | --- |
| GetBlob | OAuth | 200 | Authorized read |
| GetBlob | Anonymous | 401 | Missing authentication |
| PutBlob | OAuth | 403 | Insufficient write permission |

I also used KQL to isolate denied and unauthenticated requests:

```kusto
StorageBlobLogs
| where TimeGenerated > ago(24h)
| where StatusCode in ("401", "403")
| project TimeGenerated, CallerIpAddress, OperationName,
          AuthenticationType, StatusCode, StatusText, Uri
| order by TimeGenerated desc
```

![KQL results showing unsuccessful storage access attempts](evidence/screenshots/34-storage-unauthorized-access-detection.png)

**Evidence:** [Workspace](evidence/screenshots/30-log-analytics-workspace.png) · [Diagnostic settings](evidence/screenshots/31-storage-diagnostic-settings.png) · [Access log validation](evidence/screenshots/33-storage-log-analytics-validation.png) · [KQL source](queries/storage-monitoring.kql)

The monitoring scope was Blob Storage diagnostics. I created investigation queries, not an automated alert or comprehensive VM/SIEM monitoring solution.

## Skills demonstrated

- Azure resource deployment, tagging and lifecycle management
- VNet peering, subnet-level NSGs, TCP/IP troubleshooting and route validation
- Linux administration, SSH key authentication, port forwarding and private application hosting
- Managed identities, Azure RBAC and storage data-plane authorization
- Storage network restrictions and least-privilege testing
- Controlled failure simulation, root cause analysis and remediation validation
- Azure Monitor, Log Analytics and Kusto Query Language (KQL)
- Technical evidence collection and documentation

## Lessons learned and next steps

- A successful TCP test is more useful than relying on ping when ICMP is intentionally blocked.
- Network reachability and identity authorization are separate layers; a failure at either layer can block access.
- A 403 response does not by itself establish the cause. Compare network policy, authentication method, role assignments and error details.
- In a production design, I would evaluate Azure Bastion or private administrative connectivity, TLS for the application, private storage endpoints with DNS, hardened service management, VM telemetry, alert rules, and infrastructure as code. Those are improvements, not controls demonstrated by this lab.
- I deallocated both VMs after the tests to limit compute charges. After preserving the evidence, I plan to remove the lab resources and check for any remaining billable resources.

## Evidence and resources

- [Complete screenshot index (34 screenshots)](evidence/README.md)
- [Architecture diagram source](architecture/azure-architecture.dot)
- [Storage monitoring KQL](queries/storage-monitoring.kql)

## AI assistance disclosure

I personally deployed, configured, tested and troubleshot the Azure resources in this lab and collected the screenshots. I used AI for guided learning, advanced explanations, troubleshooting assistance, documentation organization and preparation of the architecture diagram. The screenshots and recorded test outcomes reflect my hands-on work; the repository is a learning project, not an automated or independently audited deployment.
