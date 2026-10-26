# Azure Cloud Infrastructure Architect / Engineer - 10+ Years Enterprise Handbook (Questions 1 – 68)

## SECTION A: Azure Architecture and Networking

### 1. Explain Azure regions, availability zones, region pairs, subscriptions, management groups, and resource groups.

```
                   [ Root Management Group: Tenant Root ]
                                     |
              +----------------------+----------------------+
              |                                             |
   [ Platform Management Group ]               [ Landing Zones (Workloads) ]
         /         \                                   /               \
   [ Connectivity ] [ Management ]             [ Corp / Prod ]   [ Online / Non-Prod ]
          |               |                            |                   |
   (Subscription)   (Subscription)               (Subscription)      (Subscription)
                                                       |
                                               [ Resource Group ]
                                                       |
               +---------------------------------------+---------------------------------------+
               | Azure Region (e.g., East US)                                                  |
               |   [ Availability Zone 1 ]   [ Availability Zone 2 ]   [ Availability Zone 3 ] |
               |     (Isolated Power/Net)      (Isolated Power/Net)      (Isolated Power/Net)  |
               +-------------------------------------------------------------------------------+
                                      | Cross-Region Replication (Low Latency Dedicated Fiber)
               +-------------------------------------------------------------------------------+
               | Azure Paired Region (e.g., West US)                                           |
               +-------------------------------------------------------------------------------+
```

* **Management Groups**: Hierarchical governance containers above subscriptions. Support up to 6 levels of depth. Used to apply Azure Policies, RBAC, and budget guardrails at scale.
* **Subscriptions**: Units of management, billing, and scale limits (e.g., max 250 public IP addresses per subscription, max 800 cores). Act as hard security and isolation boundaries.
* **Resource Groups**: Logical containers for resources sharing the same operational lifecycle, deployment cadence, and administrative ownership.
* **Regions**: Geographic perimeters containing multiple datacenters connected via dedicated low-latency fiber.
* **Availability Zones (AZs)**: Physically separate locations (independent power, cooling, and networking) within an Azure region. Round-trip network latency between AZs is $\le 2\text{ ms}$.
* **Region Pairs**: Static pairs within the same geography situated at least 300 miles apart (e.g., East US and West US). Platform updates are sequenced across pairs, and select storage services offer automatic asynchronous replication across them.

---

### 2. How would you design an enterprise Azure landing zone for a large organization?

#### Microsoft Cloud Adoption Framework (CAF) Architecture

```
                                  [ Tenant Root Group ]
                                            |
         +------------------+---------------+------------------+------------------+
         |                  |                                  |                  |
   [ Decommissioned ]   [ Sandboxes ]                     [ Platform ]     [ Landing Zones ]
                                                    /     |      \          /          \
                                          [ Connectivity ][ Identity ][ Mgmt ] [ Corp ]   [ Online ]
```

1. **Hierarchy**: Implement the Cloud Adoption Framework (CAF) Management Group structure separating **Platform** (Connectivity, Identity, Management) from **Application Landing Zones** (Corp for internal routing, Online for internet-facing).
2. **Identity**: Centralized Active Directory Domain Services (AD DS) / Entra Domain Services in the Identity subscription, with Microsoft Entra ID as the single identity authority.
3. **Connectivity**: Centralized hub VNet (or Azure Virtual WAN hub) containing Azure Firewall, VPN/ExpressRoute gateways, and Azure DNS Private Resolver.
4. **Management & Operations**: Dedicated Management subscription hosting central Log Analytics Workspaces, Azure Monitor alerts, and automation accounts with diagnostic settings configured via Azure Policy (`DeployIfNotExists`).
5. **Subscription Vending Machine**: Automate workspace and subscription provisioning using Terraform or Bicep with pre-allocated IP subnets, default UDRs, and mandatory tags.

---

### 3. Explain the hub-and-spoke network topology. When would you use Azure Virtual WAN?

#### Hub-and-Spoke vs. Azure Virtual WAN

```
TRADITIONAL HUB-AND-SPOKE                     AZURE VIRTUAL WAN (vWAN)
+------------------------------------+        +------------------------------------+
| Hub VNet (Cust-Managed NVAs/UDRs)  |        | Microsoft-Managed Virtual Hub      |
|  - Azure Firewall / NVA Clusters   |        |  - Fully managed Gateway routers   |
|  - ExpressRoute / VPN Gateways     |        |  - Any-to-Any automated routing   |
+------------------------------------+        +------------------------------------+
         | VNet Peering                            | Hub-VNet Connections
    +----+----+                               +----+----+
    |         |                               |         |
[ Spoke 1 ] [ Spoke 2 ]                   [ Spoke 1 ] [ Spoke 2 ]
(Requires custom UDRs per subnet)         (Routing configured via Hub Route Tables)
```

* **Hub-and-Spoke**: Customer provisions and manages hub VNets, UDRs, peering connections, and NVA scaling manually or with IaC. Ideal for $<30\text{ VNets}$, single/dual regions, custom multi-tier firewall appliances, or complex stateful inspection requirements.
* **Azure Virtual WAN**: Fully managed software-defined network (SDN). Scales up to 500 connections per hub and simplifies any-to-any, branch-to-Azure, and multi-region transit routing. Use when managing large-scale global deployments ($>30\text{ spokes}$), multiple branch SD-WAN locations, or when you want to avoid maintaining manual User-Defined Routes (UDRs).

---

### 4. Compare VNet peering, VPN Gateway, and ExpressRoute.

| Criterion | VNet Peering | VPN Gateway (VNet-to-VNet / S2S) | ExpressRoute |
| :--- | :--- | :--- | :--- |
| **Transport** | Azure Private Backbone (Direct) | Encrypted tunnel over Public Internet | Private dedicated Layer 2/Layer 3 circuit (Telco) |
| **Max Bandwidth** | Line-rate interface limit (up to $100\text{ Gbps}$) | Up to $10\text{ Gbps}$ (VpnGw5AZ) | Up to $100\text{ Gbps}$ (ExpressRoute Direct) |
| **Latency** | Extremely low ($<2\text{ ms}$ intra-region) | Variable (subject to internet congestion) | Deterministic, ultra-low |
| **Encryption** | None by default (MACsec on DC links) | IPsec / IKEv2 (AES-256) | Optional MACsec (Direct) or IPsec-over-ER |
| **SLA** | 99.99% | Up to 99.99% (Zone-redundant) | 99.95% (Dual active-active MSEE connections) |

---

### 5. Explain private endpoints, private link services, service endpoints, and private DNS zones.

```
Service Endpoints:
  [ VM: 10.1.0.4 ] ---> [ Subnet Service Endpoint Flag ] ---> [ Public IP of PaaS: Storage ]
                        (Traffic leaves VNet; uses Microsoft Backbone; routes via Public IP)

Private Endpoints:
  [ VM: 10.1.0.4 ] ---> [ NIC: 10.1.0.10 ] (In Subnet) -----> [ Private Link: Storage PaaS ]
                               |
                        [ Private DNS Zone: privatelink.blob.core.windows.net ]
                        (Maps storage.blob.core.windows.net -> 10.1.0.10)
```

* **Service Endpoints**: Optimizes traffic to PaaS services over the Azure backbone using public IPs. Does not provide private IP addresses within your VNet and cannot be reached from on-premises over VPN/ExpressRoute.
* **Private Endpoints**: Injects a virtual network interface (NIC) with a private IP (`10.x.x.x`) from your subnet directly into the PaaS service, eliminating public exposure.
* **Private Link Service**: Your own service (backed by an Azure Standard Internal Load Balancer) published over Private Link to other tenants or VNets.
* **Private DNS Zones**: Overrides public FQDNs (e.g., `db.privatelink.database.windows.net`) to point to the Private Endpoint's private IP, preventing DNS queries from returning public IPs.

---

### 6. How do you troubleshoot connectivity between an Azure VM and a private endpoint?

```
                      STEP-BY-STEP CONNECTIVITY CHECK
                                     |
 1. DNS Check: Run `nslookup <resource>.blob.core.windows.net` from VM
    - Does it resolve to the 10.x.x.x Private Endpoint IP?
      * NO  --> Missing/Unlinked Private DNS Zone or wrong custom DNS resolver.
      * YES --> Proceed to Layer 3/4.
                                     |
 2. Routing Check: Inspect Effective Routes on VM NIC
    - Does 0.0.0.0/0 route to an NVA/Firewall?
    - If routed to Firewall: Has /32 route or Private Endpoint network policy been modified?
                                     |
 3. Network Security Rules: Check NSG and Firewall Rules
    - Are outbound ports (e.g., 443) allowed from VM subnet to the Private Endpoint IP?
    - Check Network Watcher IP Flow Verify / Connection Troubleshoot.
                                     |
 4. PaaS Firewall: Verify PaaS Resource Networking Configuration
    - Is "Public network access" set to "Disabled" while allowing trusted Private Endpoints?
```

---

### 7. Explain NSGs, ASGs, Azure Firewall, route tables, and user-defined routes.

* **Network Security Groups (NSGs)**: Stateful Layer 4 packet filters applied at the subnet or NIC level. Evaluated using numeric priorities ($100-4096$).
* **Application Security Groups (ASGs)**: Object-based abstractions for NSGs. Allows grouping VMs logically (e.g., `ASG-Web`, `ASG-DB`) to write declarative security rules without managing raw IPs:
  ```
  ALLOW Source: ASG-Web -> Destination: ASG-DB -> Port: 1433 -> Action: ALLOW
  ```
* **Azure Firewall**: Managed, stateful Layer 3–Layer 7 firewall with built-in high availability, threat intelligence, TLS inspection, and FQDN filtering.
* **User-Defined Routes (UDRs)**: Custom routing entries in Route Tables that override Azure default system routes (e.g., routing `0.0.0.0/0` to an Azure Firewall's private IP instead of default Internet egress).

---

### 8. How would you connect an on-premises data center to Azure securely and redundantly?

```
+--------------------------+                         +--------------------------+
|  ON-PREMISES DATA CENTER |                         |    AZURE CLOUD HUB       |
|                          |                         |                          |
|  [ Primary Edge Router ] |--(Primary Cross-Connect)---| [ ExpressRoute Gateway ] |
|                          |                         |     (Dual MSEEs)         |
|  [ Standby Edge Router ] |--(Secondary X-Connect)---|                          |
|                          |                         |                          |
|  [ VPN Appliance ]       |===(IPsec over Internet)====| [ Zone-Redundant S2S   ] |
|                          |     (Failover / Backup) | [ VPN Gateway ]          |
+--------------------------+                         +--------------------------+
```

1. **ExpressRoute Active-Active**: Deploy an ExpressRoute circuit with redundant cross-connects terminate across distinct Meet-Me points to dual Microsoft Enterprise Edge (MSEE) routers.
2. **Site-to-Site VPN as Automated Backup**: Deploy a zone-redundant VPN Gateway (`VpnGw3AZ`) alongside ExpressRoute in the hub VNet.
3. **BGP Dynamic Routing**: Configure Border Gateway Protocol (BGP) with Autonomous System (AS) path prepending. Advertise on-premises routes via both paths, making ExpressRoute preferred. If the circuit drops, traffic automatically fails over to the IPsec S2S tunnel.

---

### 9. How do you design network segmentation for production, development, and restricted workloads?

* **Subscription-Level Isolation**: Place Production, Non-Production, and Restricted workloads into dedicated subscriptions.
* **VNet Segregation**: Maintain distinct non-peered VNets per environment. Inter-VNet routing is enforced through a centralized inspection firewall in the Hub.
* **Strict Route Tables**: Production subnets inherit default routes (`0.0.0.0/0`) pointing to Azure Firewall. Restricted workload subnets run **Zero Trust** egress (`0.0.0.0/0 -> None`), disabling internet access entirely and accessing platform services exclusively via Private Endpoints.

---

### 10. How do you diagnose asymmetric routing, DNS resolution failures, and unexpected traffic drops?

* **Asymmetric Routing**:
  * *Symptom*: Outbound packets traverse a local gateway/firewall, but return packets bypass it (or vice versa), causing stateful firewalls to drop traffic (e.g., TCP RST).
  * *Diagnosis*: Run packet captures at the source, destination, and firewall. Check Effective Routes for missing UDRs or multiple BGP paths with equal costs (ECMP).
  * *Fix*: Configure Source NAT (SNAT) on the firewall or add `/32` UDRs to force symmetric return paths.
* **DNS Failures**: Test resolution using `nslookup` or `dig`. Verify virtual network links on Private DNS Zones, check custom DNS configurations on VNets, and inspect forwarder rules in Azure DNS Private Resolver.
* **Unexpected Drops**: Query Azure Firewall and NSG Flow Logs with Log Analytics:
  ```kusto
  AzureDiagnostics
  | where Category == "AzureFirewallNetworkRule"
  | where msg_s has "DENY"
  | project TimeGenerated, msg_s
  ```

---

### 11. Explain Azure DNS Private Resolver and hybrid DNS forwarding between on-premises and Azure.

```
On-Premises DNS Server                    Azure DNS Private Resolver (Hub VNet)
+-----------------------+                 +---------------------------------------------+
| Forwarder rule:       |                 |  [ Inbound Endpoint (10.0.1.4) ]            |
| *.azure.internal ---> |===(VPN/ER)====> |           | Queries Private DNS Zones       |
+-----------------------+                 |                                             |
                                          |  [ Outbound Endpoint (10.0.1.5) ]           |
+-----------------------+                 |           |                                 |
| Corporate AD DNS      | <====(VPN/ER)===|  [ Forwarding Ruleset ]                     |
| (corp.contoso.com)    |                 |  Rule: corp.contoso.com -> 192.168.1.10     |
+-----------------------+                 +---------------------------------------------+
```

* **Inbound Endpoint**: Exposes a private IP in the Azure VNet. On-premises DNS servers forward queries for Azure-hosted domains (`*.privatelink.database.windows.net`) to this IP over ExpressRoute/VPN.
* **Outbound Endpoint & Rulesets**: Allows Azure workloads to resolve on-premises domains. Rules define conditional forwarding targets (e.g., `corp.contoso.com` forwards to on-premises DNS `192.168.1.10`).
* Replaces the need to maintain self-hosted Windows Server/BIND DNS forwarder VMs.

---

### 12. What are NAT Gateway, SNAT port exhaustion, and outbound connectivity options?

```
OUTBOUND TRAFFIC OPTIONS:
1. Default Egress (Deprecated): High risk, indeterminate public IPs.
2. Load Balancer Outbound Rules: Fixed SNAT pool; prone to port exhaustion under load.
3. NAT Gateway (Recommended): Dynamic SNAT allocation across up to 16 static public IPs.
```

* **SNAT Port Exhaustion**: Occurs when multiple concurrent outbound connections from a subnet exhaust available ephemeral Source NAT (SNAT) ports (64 default ports per VM behind standard Load Balancers), causing outbound TCP connections to drop.
* **Virtual Network NAT Gateway**: Fully managed outbound egress service. Provides up to $50\text{ Gbps}$ throughput and 64,000 concurrent UDP/TCP flows per public IP (scalable up to 16 public IPs). Dynamically allocates SNAT ports across all VMs within a subnet on demand.

---

### 13. Which Network Watcher tools do you use, and when?

* **IP Flow Verify**: Tests whether a packet is allowed or denied based on 5-tuple parameters, identifying the specific NSG rule causing drops.
* **Next Hop**: Determines whether traffic is routing to the intended destination (e.g., VirtualAppliance, VirtualNetworkGateway, or Internet), identifying UDR and routing misconfigurations.
* **Connection Troubleshoot**: Validates end-to-end Layer 4 reachability (TCP round-trip latency, hop-by-hop path, and intermediate network security drops).
* **NSG Flow Logs / VNet Flow Logs**: Captures raw IP flow data (traffic volume, source/dest, allow/deny status) into storage/Log Analytics for security auditing and traffic analysis.

---

### 14. Explain Azure Bastion, Just-in-Time VM access, and DDoS Protection.

* **Azure Bastion**: Fully managed PaaS proxy deployed inside a dedicated subnet (`AzureBastionSubnet`). Provides secure RDP and SSH access over TLS (port 443) directly in the Azure portal without assigning public IPs to VMs.
* **Just-in-Time (JIT) VM Access**: Microsoft Defender for Cloud feature that locks down inbound management ports (3389, 22) via NSG rules. Access is requested via RBAC/PIM for an approved window (e.g., 3 hours), after which ports are automatically closed.
* **Azure DDoS Protection**:
  * *Network Protection*: Dedicated per-VNet profiling using machine learning to mitigate Layer 3/4 volumetric attacks with cost protection guarantees.
  * *IP Protection*: Per-public-IP billing model designed for smaller environments.

---

## SECTION B: Compute, Storage, and Platform Services

### 15. Compare Azure Virtual Machines, Virtual Machine Scale Sets, Azure App Service, Azure Functions, and Azure Container Apps.

| Service | Abstraction | Scaling Model | State / Storage | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Azure VM** | IaaS | Manual or via basic automation | Managed Disks (Persistent) | Legacy monolithic apps, specific OS kernel requirements |
| **VMSS** | IaaS (Fleet) | Autoscaling based on metrics/schedules | Ephemeral or attached persistent disks | Large-scale homogeneous compute, big data nodes |
| **App Service** | PaaS (Web) | Autoscaling worker instances | Built-in network shared storage | Multi-tier web apps, REST APIs |
| **Azure Functions** | Serverless (FaaS) | Event-driven (scales down to 0) | Stateless (External DB/Storage) | Event processing, queue processing, scheduled tasks |
| **Container Apps** | Microservices PaaS | Dynamic scaling via KEDA (to 0) | Ephemeral / Azure Files mount | Microservices, containerized workers without AKS complexity |

---

### 16. When would you choose AKS over Azure Container Apps or App Service?

```
                     CONTAINER HOSTING DECISION TREE
                                    |
            Do you require complete control over the Kubernetes API,
            custom CNI plugins, service meshes (Istio), or daemonsets?
                               /                 \
                             YES                  NO
                             /                     \
                   [ Choose AKS ]             Are you hosting microservices
                                              scaling on event triggers (KEDA)?
                                                /                 \
                                              YES                  NO
                                              /                     \
                                   [ Azure Container Apps ]   [ App Service Containers ]
```

* Choose **AKS** when:
  * You need complete Kubernetes API access and direct control over orchestration mechanics.
  * You require advanced networking architectures (e.g., custom CNI plugins, Calico network policies, Istio/Linkerd service meshes).
  * You need to run workloads with DaemonSets, customized admission controllers, or specialized hardware (heterogeneous GPU node pools).
* Choose **Container Apps** when you want serverless containers with KEDA-based autoscaling, Dapr integration, and no control plane management overhead.

---

### 17. Explain managed disks, disk caching, disk tiers, and availability options for Azure VMs.

* **Disk Types**:
  * *Ultra Disk*: Sub-millisecond latency; supports dynamic IOPS and throughput adjustment without restarting the VM.
  * *Premium SSD v2*: Cost-effective high performance; IOPS and throughput scale independently of capacity.
  * *Premium SSD (v1)*: Backed by solid-state drives; baseline IOPS and throughput scale with disk size.
  * *Standard SSD / HDD*: Dev/test and non-critical batch workloads.
* **Host Caching**:
  * *None*: Standard for write-heavy database transaction logs.
  * *Read-Only*: Caches reads on the local host SSD; recommended for database data files.
  * *Read/Write*: Caches reads and writes; only recommended for workloads with built-in write flushing to prevent data corruption.
* **Availability**: Deploy disks across **Availability Zones** alongside corresponding VMs. For disaster recovery, use asynchronous cross-region disk replication via Azure Site Recovery.

---

### 18. Compare Azure Blob Storage, Azure Files, Managed Disks, and Azure Data Lake Storage Gen2.

* **Azure Blob Storage**: Object storage designed for unstructured data (images, logs, backups) accessed via REST APIs.
* **Azure Files**: Fully managed serverless file shares accessible via standard **SMB 3.0** and **NFS 4.1** protocols with Active Directory authentication.
* **Managed Disks**: Raw block-level virtual hard drives (VHDs) attached directly to virtual machines.
* **Azure Data Lake Storage Gen2 (ADLS Gen2)**: Object storage with a **hierarchical namespace (HNS)** enabled on top of Azure Blob Storage. Supports atomic directory operations and POSIX ACLs, optimized for big data analytics engines (Spark, Databricks, Synapse).

---

### 19. Explain storage account redundancy options: LRS, ZRS, GRS, and GZRS.

```
LRS (Locally Redundant)         ZRS (Zone-Redundant)            GZRS (Geo-Zone-Redundant)
+-------------------------+     +-------------------------+     +-------------------------+
| Single Data Center      |     | Zone 1   Zone 2  Zone 3 |     | Region A (ZRS)          |
| [Copy 1][Copy 2][Copy 3]|     | [Copy1]  [Copy2] [Copy3]|     |   Zone 1, Zone 2, Zone 3|
+-------------------------+     +-------------------------+     |           | Async       |
Durability: 99.999999999%       Durability: 99.9999999999%      | Region B (LRS)          |
(11 nines)                      (12 nines)                      |   [Copy 1][Copy 2][Copy3|
                                                                +-------------------------+
                                                                Durability: 16 nines
```

* **LRS**: 3 synchronous copies within a single physical facility in a single region. Vulnerable to datacenter loss.
* **ZRS**: 3 synchronous copies across three distinct Availability Zones in the primary region. Protects against zone failures.
* **GRS**: 3 copies in the primary region (LRS), replicated asynchronously to a secondary paired region (3 copies via LRS).
* **GZRS**: 3 copies across three distinct Availability Zones in the primary region (ZRS), replicated asynchronously to a secondary paired region (3 copies via LRS). Offers the highest level of durability and regional fault tolerance.

---

### 20. How do you design a highly available application across availability zones?

```
                                [ Azure Front Door / App Gateway ]
                                  (Zone-Redundant Frontend VIP)
                                                |
                 +------------------------------+------------------------------+
                 |                              |                              |
      [ Zone 1 Compute Pool ]        [ Zone 2 Compute Pool ]        [ Zone 3 Compute Pool ]
      VMSS Instance (Zone 1)         VMSS Instance (Zone 2)         VMSS Instance (Zone 3)
                 |                              |                              |
                 +------------------------------+------------------------------+
                                                |
                                    [ Zone-Redundant DB ]
                                (Azure SQL Business Critical /
                                 Cosmos DB Multi-Region Write)
```

1. **Load Balancing**: Use an Azure Application Gateway v2 or Standard Public Load Balancer deployed in **Zone-Redundant** mode.
2. **Compute Tier**: Use a Virtual Machine Scale Set (VMSS) configured with `platformFaultDomainCount = 1` and spanning zones 1, 2, and 3.
3. **Data Tier**: Use zone-redundant managed databases (e.g., Azure SQL DB with Zone Redundancy enabled, which maintains synchronous replicas across AZs using SQL Always On availability groups).
4. **Storage Tier**: Use Zone-Redundant Storage (ZRS) for persistent files, disks, and state.

---

### 21. How would you choose between Azure Load Balancer, Application Gateway, and Azure Front Door?

```
                     LOAD BALANCING DECISION TREE
                                  |
              Is your traffic global or regional?
                     /                   \
               [ GLOBAL ]             [ REGIONAL ]
                   |                       |
          HTTP(S) or Non-HTTP?         HTTP(S) or Non-HTTP?
          /               \            /                 \
     [ HTTP(S) ]       [ Non-HTTP ]  [ HTTP(S) ]       [ Non-HTTP ]
          |                 |             |                 |
  Azure Front Door   Traffic Manager   Application     Azure Load Balancer
  (Global Anycast,   (DNS Based)       Gateway v2      (Layer 4 TCP/UDP,
   WAF, CDN, TLS)                      (Layer 7, WAF,  ultra-low latency)
                                        URL rewrite)
```

---

### 22. How do autoscaling and capacity planning work for different Azure compute services?

* **VMSS Autoscaling**: Scales out based on metric thresholds (e.g., Average CPU $>75\%$ over 5 minutes) or schedule-based scaling. Always configure scale-in cooling periods (e.g., 10 minutes) and target tracking to prevent thrashing.
* **App Service**: Autoscale based on CPU percentage, Memory percentage, or HTTP Queue Length. Scale out instances horizontally before scaling up service plan tiers vertically.
* **AKS Autoscaling**:
  * *Horizontal Pod Autoscaler (HPA)*: Scales pod replica counts based on observed CPU/Memory utilization or custom Prometheus/KEDA metrics.
  * *Cluster Autoscaler*: Scales worker VM nodes out when pods enter a `Pending` state due to insufficient CPU/memory capacity on existing nodes.

---

### 23. Explain AKS networking (kubenet, Azure CNI, CNI Overlay), node pools, and workload identity.

* **Kubenet**: Pods receive private IP addresses from an internal overlay subnet; nodes run NAT to route traffic off-node. Saves VNet IP space, but introduces route table overhead (capped at 400 nodes) and added latency.
* **Azure CNI (Traditional)**: Every pod receives a direct, routable IP address from the Azure VNet subnet. Fast performance, but requires massive subnet allocations and risks subnet IP exhaustion.
* **Azure CNI Overlay (Recommended)**: Nodes receive routable IPs from the Azure VNet; pods receive private overlay IPs from a distinct private CIDR block. Eliminates VNet IP exhaustion while scaling clusters to thousands of nodes.
* **Workload Identity**: Replaces pod-managed identities (AAD Pod Identity). Uses native Kubernetes Service Accounts federated with Microsoft Entra ID via OIDC, eliminating node-level token-daemon overhead.

---

### 24. Explain RA-GRS / RA-GZRS, customer-initiated storage failover, and their effect on RPO.

* **RA-GRS / RA-GZRS (Read-Access Geo-Redundant Storage)**: Exposes a secondary read-only endpoint (e.g., `accountname-secondary.blob.core.windows.net`) in the paired region.
* **Customer-Initiated Failover**: Promotes the secondary storage endpoint to become the primary write endpoint in the event of an unrecoverable regional disaster.
* **Effect on RPO**: Because geo-replication is **asynchronous**, any data written to the primary region that has not yet replicated to the secondary is permanently lost upon failover. The **Last Sync Time** metric defines the effective Recovery Point Objective (RPO) (typically $<15\text{ minutes}$).

---

### 25. Compare Traffic Manager with Front Door for global routing.

* **Azure Traffic Manager**: Operates at the **DNS Layer**. Resolves DNS queries to healthy endpoint IPs using policies like Priority, Performance, or Geographic. Once the DNS query resolves, client traffic flows directly to the target IP without passing through Traffic Manager.
* **Azure Front Door**: Operates at the **Application Layer (Layer 7)**. Uses global Anycast routing to terminate client TLS connections at the nearest Microsoft edge point-of-presence (PoP). Proxies HTTP/HTTPS traffic over Microsoft's private global fiber network to backend pools. Features built-in Web Application Firewall (WAF), caching, SSL offloading, and instant health-probe-based failover.

---

## SECTION C: Identity and Security

### 26. Explain Microsoft Entra ID, managed identities, service principals, and app registrations.

```
[ App Registration ] (Defines global identity template & API permissions)
        |
        v Instantiates
[ Service Principal ] (Local enterprise application object inside an Entra Tenant)
        ^
        | Replaced by
[ Managed Identity ] (Azure-managed credential tied directly to resource lifecycle)
```

* **App Registration**: The global architectural blueprint and definition of an application within the Microsoft Entra tenant (defines client ID, API permissions, and signing keys).
* **Service Principal**: The physical identity object created in a specific tenant to enforce access control (RBAC) and permissions for an App Registration.
* **Managed Identity**: A managed service principal whose authentication certificates and secrets are rotated and managed automatically by the Azure platform, eliminating hardcoded credentials in source code and configurations.

---

### 27. When should you use a system-assigned managed identity versus a user-assigned managed identity?

* **System-Assigned**:
  * Tied directly to the lifecycle of a single Azure resource (e.g., an individual VM or Function App).
  * Automatically deleted when the parent Azure resource is destroyed.
  * *Use Case*: Workloads requiring dedicated 1:1 resource permissions.
* **User-Assigned**:
  * Created as an independent, standalone Azure resource.
  * Can be shared across multiple resources (e.g., assigned across all 50 instances in a VM Scale Set).
  * Persists independently of the resources it is assigned to.
  * *Use Case*: Standardized infrastructure fleets requiring identical RBAC assignments during automated scale-out operations.

---

### 28. How do you implement least-privilege access with Azure RBAC?

1. **Avoid Broad Built-in Roles**: Never assign `Owner` or `Contributor` at the subscription level for day-to-day operations.
2. **Use Fine-Grained Built-in Roles**: Use specialized roles (e.g., `Virtual Machine Contributor`, `Key Vault Secrets Officer`).
3. **Build Custom RBAC Roles**: Restrict actions to specific management-plane operations:
   ```json
   {
     "Name": "Restart-VM-Operator",
     "Actions": [
       "Microsoft.Compute/virtualMachines/read",
       "Microsoft.Compute/virtualMachines/restart/action"
     ],
     "NotActions": [],
     "AssignableScopes": ["/subscriptions/00000000-0000-0000-0000-000000000000"]
   }
   ```
4. **Target Role Assignments**: Apply assignments at the lowest viable scope (Resource Group or Resource level) rather than the subscription root.

---

### 29. Explain the difference between Azure RBAC and Microsoft Entra directory roles.

```
+-----------------------------------+-----------------------------------+
| Azure RBAC                        | Microsoft Entra Directory Roles   |
+-----------------------------------+-----------------------------------+
| Manages Azure Resources           | Manages Identity and Directory    |
| (VMs, VNets, Storage, Web Apps).  | (Users, Groups, Domains, Intune). |
| Assigned via Management Groups,   | Assigned via Microsoft Entra ID   |
| Subscriptions, Resource Groups.   | Tenant admin portals.             |
| Examples: Contributor, Reader.    | Examples: Global Admin, User Admin|
+-----------------------------------+-----------------------------------+
```
* Directory roles grant administrative access across the identity tenant; Azure RBAC roles grant authorization across cloud infrastructure resources within subscriptions.

---

### 30. How do Azure Key Vault, managed identities, and secret rotation work together?

```
+----------------+      1. Authenticates & gets token      +-----------------------+
|  Azure WebApp  | --------------------------------------> |   Microsoft Entra ID  |
|  (User Identity|                                         +-----------------------+
|   Assigned)    | <---------------------------------------+
+----------------+      2. Returns access token
        |
        | 3. Requests secret with Bearer Token
        v
+-------------------------------+
|       Azure Key Vault         |
|  (Secret: DB-Password)        |
+-------------------------------+
        ^
        | 4. Triggers EventGrid on SecretNearExpiry
+-------------------------------+
|     EventGrid -> Function     | ---> Rotates password in DB & writes new version to Key Vault
+-------------------------------+
```

---

### 31. How would you secure workloads that must not have public internet access?

1. **Disable Public IPs**: Block the creation of public IP addresses on all workload subnets via Azure Policy.
2. **Private Endpoints**: Route all PaaS dependencies (SQL, Storage, Key Vault) through Private Link endpoints.
3. **Default Egress Lockdown**: Apply a default UDR (`0.0.0.0/0 -> None`) or route all egress traffic through an internal Azure Firewall.
4. **Secure Ingress & Access**: Use **Azure Bastion** or private VPN/ExpressRoute tunnels for administrative access, and publish web apps via an internal Application Gateway or private reverse proxy.

---

### 32. How do you implement Conditional Access, Privileged Identity Management, and privileged access controls?

* **Privileged Identity Management (PIM)**:
  * Eliminates standing administrative access. Users are granted **eligible** roles rather than permanent active roles.
  * Elevation requires MFA verification, business justification, ticket numbers, and administrative approval.
  * Maximum activation window enforced (e.g., 4–8 hours).
* **Conditional Access Policies**:
  * Evaluates contextual telemetry at login (e.g., user risk, IP location, compliant device status).
  * Blocks non-compliant devices, enforces Phishing-Resistant MFA (FIDO2) for administrative portals, and isolates untrusted access sessions.

---

### 33. Explain Microsoft Defender for Cloud, Azure Policy, and Microsoft Sentinel and how they complement each other.

```
PREVENTION: Azure Policy
  - Enforces guardrails at resource evaluation/deployment (Blocks non-compliant IaC).
       |
DETECTION & POSTURE: Microsoft Defender for Cloud (CSPM / CWPP)
  - Identifies runtime vulnerabilities, missing patches, and cloud misconfigurations.
       |
INVESTIGATION & RESPONSE: Microsoft Sentinel (SIEM / SOAR)
  - Ingests alerts and telemetry across all systems to run threat analytics and automated playbooks.
```

---

### 34. How would you investigate a suspected credential compromise in an Azure subscription?

1. **Identity Lockdown**: Identify the compromised account in Microsoft Entra ID. Revoke active refresh tokens (`Revoke-AzureADUserAllRefreshToken`) and reset the password.
2. **Audit Activity Logs**: Query Azure Activity Logs and Entra Sign-In Logs for anomalous IP ranges, new location logins, or elevated actions:
   ```kusto
   AzureActivity
   | where Caller == "compromised-user@company.com"
   | where OperationNameValue has "write" or OperationNameValue has "action"
   | project TimeGenerated, OperationNameValue, ResourceGroup, CallerIpAddress
   ```
3. **Inspect Resource State**: Check for newly created service principals, unexpected RBAC role assignments, created SSH keys, or modified firewall and NSG rules.
4. **Credential Rotation**: Rotate all secrets, keys, and connection strings the compromised account had access to read in Key Vault.

---

### 35. What is workload identity federation (OIDC) for GitHub Actions / Azure DevOps, and why is it better than client secrets?

* **Mechanism**: The CI/CD pipeline requests a short-lived OpenID Connect (OIDC) identity token from its platform (GitHub/Azure DevOps). The platform presents this token to Microsoft Entra ID, which validates the issuer, subject, and tenant claims and exchanges it for a short-lived Azure resource access token.
* **Why It Is Better**:
  * **No Static Secrets**: Eliminates long-lived client secrets stored in code repositories.
  * **No Rotation Overhead**: Tokens are generated on demand and expire in minutes.
  * **Zero Breach Risk from Stale Secrets**: Compromising the source repo secrets store does not grant persistent access to the Azure subscription.

---

### 36. Compare Key Vault access policies with Key Vault RBAC, and explain soft delete and purge protection.

* **Key Vault Access Policies (Legacy)**: Single security policy per vault. Lacks fine-grained scoping; permissions are assigned vault-wide (a user granted secret access can read every secret in that vault).
* **Azure RBAC for Key Vault (Modern Standard)**: Allows permissions to be granted at the individual key, secret, or certificate level using roles like `Key Vault Secrets Officer` or `Key Vault Secrets User`.
* **Soft Delete**: Retains deleted vaults and secrets for a configurable retention window (default 90 days), allowing accidental deletions to be recovered.
* **Purge Protection**: Enforces the retention period and prevents administrators from permanently deleting vaults or secrets before the window expires (critical protection against ransomware).

---

### 37. How do you use customer-managed keys (CMK) and double encryption for storage and databases?

* **Customer-Managed Keys (CMK)**: The service encryption key is wrapped using a key stored in an enterprise Azure Key Vault that the customer manages. This enables the customer to revoke access or rotate keys on demand.
* **Double Encryption**:
  * *Storage*: Combines standard platform-managed encryption (Layer 1) with an independent hardware-level encryption layer (Layer 2) using distinct keys.
  * *Azure SQL Database*: Combines **Transparent Data Encryption (TDE) with CMK** at the storage layer with **Always Encrypted** at the client application layer to keep data encrypted in memory and in transit.

---

## SECTION D: Infrastructure as Code and DevOps

### 38. Compare Terraform, Bicep, and ARM templates.

| Feature | HashiCorp Terraform | Azure Bicep | ARM Templates (JSON) |
| :--- | :--- | :--- | :--- |
| **Ecosystem** | Multi-Cloud / Hybrid | Azure Native | Azure Native |
| **State Tracking** | External state file (`.tfstate`) | Stateless (Reads Azure Resource Graph) | Stateless (Reads Azure Resource Graph) |
| **Day-0 Support** | Fast (AzAPI / AzureRM Provider) | Immediate (All Azure Resource APIs) | Immediate (Direct ARM API) |
| **Syntax** | HCL (HashiCorp Config Lang) | Clean, domain-specific language | Verbose JSON |
| **Tooling** | Terraform CLI, Terragrunt | Azure CLI, native VS Code extension | Native |

---

### 39. How do you structure reusable Terraform modules for multiple environments and subscriptions?

```
terraform-enterprise-root/
  |-- modules/
  |     |-- networking/hub_spoke/
  |     |-- compute/aks_cluster/
  |     |-- security/key_vault/
  |-- environments/
        |-- dev/
        |     |-- main.tf (Calls modules sourcing specific Git tags)
        |     |-- variables.tf
        |     |-- terraform.tfvars
        |     |-- backend.tf (State: dev.terraform.tfstate)
        |-- prod/
              |-- main.tf
              |-- terraform.tfvars
              |-- backend.tf (State: prod.terraform.tfstate)
```
* **Immutability via Versioning**: Modules are sourced using explicit Git commit SHAs or semantic version tags (`?ref=v2.1.0`).
* **Environment Parameterization**: Environments supply configuration values through environment-specific `.tfvars` files rather than conditional flags embedded inside core modules.

---

### 40. Explain Terraform state, state locking, drift detection, and state recovery.

* **State**: The mapping file (`terraform.tfstate`) linking declared code definitions to real-world cloud resource IDs and tracking resource metadata.
* **Remote Backend with State Locking**: Store state in an encrypted **Azure Storage Account container** with lease locking enabled to prevent concurrent pipeline runs from corrupting state:
  ```hcl
  terraform {
    backend "azurerm" {
      resource_group_name  = "rg-terraform-mgmt"
      storage_account_name = "sttfstatemgmt"
      container_name       = "tfstate"
      key                  = "prod.core.tfstate"
      use_azuread_auth     = true
    }
  }
  ```
* **Drift Detection**: Run `terraform plan -detailed-exitcode` in a daily scheduled pipeline. Return code 2 indicates configuration drift between deployed resources and state.
* **State Recovery**: Use the Blob Storage versioning feature on the backend storage account to roll back state if a state write is corrupted.

---

### 41. How do you prevent secrets from appearing in pipeline logs or infrastructure state?

1. **Avoid Storing Secrets in State**: Use Azure Key Vault to generate secrets and keys dynamically rather than managing them inside Terraform definitions.
2. **Mark Variables as Sensitive**:
   ```hcl
   variable "db_password" {
     type      = string
     sensitive = true
   }
   ```
3. **Automated Scanning in CI**: Use pre-commit hooks (e.g., `git-secrets`, `trufflehog`) to scan code commits for hardcoded credentials.
4. **Mask Secrets in Pipelines**: Configure CI/CD runners to automatically mask secret variables from console output and deployment logs.

---

### 42. Design a CI/CD pipeline for provisioning Azure infrastructure across development, test, and production.

```
[ Developer Branch ] ---> Pull Request Opened
                                 |
                                 v
                     [ CI Validation Pipeline ]
                     1. `tflint` / `terraform fmt -check`
                     2. Security Linting: `tfsec` / `checkov`
                     3. Run `terraform plan` against Dev
                                 |
                          [ PR Approved & Merged ]
                                 |
                                 v
                     [ CD Deployment Pipeline ]
                     1. Deploy to DEV: `terraform apply`
                     2. Automated Integration / Smoke Tests
                     3. Deploy to TEST: `terraform apply`
                     4. Manual Approvals / PIM Role Gate
                     5. Deploy to PROD: `terraform apply`
```

---

### 43. How would you implement policy-as-code and automated compliance checks?

1. **Pre-Deployment Checks (Static Analysis)**: Run **Checkov** or **tfsec** in your CI pipeline to catch misconfigurations before deployment (e.g., blocking storage accounts with public access enabled).
2. **In-Flight Validation (Conftest / OPA)**: Use Open Policy Agent (OPA) to evaluate generated `terraform plan` JSON files against organizational compliance rules.
3. **Runtime Guardrails (Azure Policy)**: Deploy Azure Policies across management groups in `Deny` mode to block non-compliant deployments made via the portal or CLI:
   ```json
   {
     "if": {
       "field": "Microsoft.Storage/storageAccounts/allowBlobPublicAccess",
       "equals": "true"
     },
     "then": {
       "effect": "Deny"
     }
   }
   ```

---

### 44. How do you safely deploy network or identity changes that could lock out administrators?

1. **Maintain Break-Glass Accounts**: Retain at least two cloud-only global administrator accounts excluded from Conditional Access and PIM policies, secured with FIDO2 hardware keys.
2. **Test Changes in Staging Subscriptions**: Test routing updates, firewall rules, and NSG changes in isolated test environments before promoting to production.
3. **Use Scoped Canary Deployments**: When deploying new User-Defined Routes (UDRs), apply them to a single canary subnet first, verify routing and connectivity, and then promote across subnets.
4. **Use Staged Azure Policy Rollouts**: When introducing new Azure Policies, deploy them in `Audit` mode first. Review compliance logs to verify there are no unintended impacts before switching to `Deny`.

---

### 45. How do you manage configuration drift and emergency changes made manually in production?

1. **Scheduled Drift Detection**: Run scheduled daily pipelines executing `terraform plan -detailed-exitcode` to detect unmanaged changes and send alerts when drift occurs.
2. **Emergency Change Process (Break-Glass)**:
   * Require an emergency change ticket to access production consoles via PIM.
   * After the incident is resolved, export the manual changes into code and state immediately.
3. **Enforce IaC Reconciliation**: For unauthorized drift, trigger an automated `terraform apply` to overwrite manual modifications and restore the documented state.

---

### 46. How do you use `terraform import`, `moved` blocks, and `lifecycle` (`prevent_destroy`, `ignore_changes`) safely?

* **`moved` Blocks**: Refactor modules and rename resource blocks without destroying and recreating resources:
  ```hcl
  moved {
    from = azurerm_resource_group.rg
    to   = module.core_network.azurerm_resource_group.rg
  }
  ```
* **`lifecycle { prevent_destroy = true }`**: Protects critical resources (e.g., core production databases, central storage vaults) from accidental deletion during pipeline runs.
* **`lifecycle { ignore_changes = [ tags, app_settings ] }`**: Prevents Terraform from reverting runtime properties managed by external services or other deployment pipelines.
* **`terraform import`**: Brings unmanaged Azure resources into Terraform state tracking safely:
  ```bash
  terraform import azurerm_storage_account.storage /subscriptions/.../storageAccounts/stprod
  ```

---

### 47. What are Azure Verified Modules (AVM), and how do they fit into a landing zone strategy?

* **Azure Verified Modules (AVM)**: Microsoft-supported, officially vetted IaC modules (available in Bicep and Terraform) that follow Microsoft Cloud Adoption Framework (CAF) standards.
* **Role in Landing Zones**:
  * Accelerates deployments using tested, compliant infrastructure blocks.
  * Reduces module maintenance overhead for internal platform teams.
  * Enforces security standards out of the box (e.g., telemetry enabled, public access disabled, diagnostic settings standardized).

---

### 48. How do resource locks (CannotDelete, ReadOnly) interact with IaC deployments?

* **`CannotDelete`**: Allows authorized modifications and configuration changes, but prevents the resource from being deleted.
* **`ReadOnly`**: Blocks all update and delete actions, restricting access to read operations only.
* **IaC Interaction**: If a Terraform update requires recreating a locked resource (destroy and re-create), the deployment will fail.
* **Operational Pattern**:
  ```hcl
  # Temporarily remove or bypass lock via automation wrapper during approved update windows
  resource "azurerm_management_lock" "resource_group_lock" {
    name       = "rg-delete-lock"
    scope      = azurerm_resource_group.prod.id
    lock_level = "CanNotDelete"
  }
  ```

---

## SECTION E: Reliability, Monitoring, and Cost

### 49. Explain RTO and RPO. How do they influence infrastructure design?

```
[ Normal Operation ] ----> [ Incident Occurs ] ----------> [ Service Restored ]
         |                         |                                |
         |<------- RPO ----------->|<------------ RTO ------------->|
         | (Max Acceptable Data Loss) (Max Acceptable Down Time)    |
```

* **Recovery Point Objective (RPO)**: The maximum acceptable age of data that can be lost following an outage. Dictates data replication mechanisms (e.g., synchronous replication across AZs yields $\text{RPO} \approx 0$; asynchronous cross-region replication yields $\text{RPO} \le 15\text{ minutes}$).
* **Recovery Time Objective (RTO)**: The maximum acceptable duration of system downtime. Dictates compute redundancy models (e.g., Active-Active hot standby yields $\text{RTO} \approx 0$; cold DR with automated infrastructure rebuilding yields $\text{RTO} \ge 4\text{ hours}$).

---

### 50. Design disaster recovery for a critical application distributed across two Azure regions.

```
                                [ Azure Front Door ]
                             (Global Anycast Routing)
                                        |
                 +----------------------+----------------------+
                 | (Active)                                    | (Passive Standby)
+------------------------------------+        +------------------------------------+
| PRIMARY REGION: East US            |        | SECONDARY REGION: West US          |
|  - App Gateway v2 (Zone-Redundant) |        |  - App Gateway v2 (Zone-Redundant) |
|  - Compute: VMSS / AKS (Active)    |        |  - Compute: Scaled Down Standby    |
|  - Azure SQL (Primary Read/Write)  | ==Sync==> Azure SQL (Read Replica/Auto-FO)  |
|  - Storage: GZRS                   | ==Async=> Secondary Storage Endpoint        |
+------------------------------------+        +------------------------------------+
```

1. **Routing**: Use Azure Front Door with active health probes to handle automated traffic failover between regions.
2. **Data Tier**: Use Azure SQL Failover Groups. Synchronous replication within the primary region ensures local fault tolerance; asynchronous replication to the secondary region supports cross-region disaster recovery.
3. **Compute Tier**: Maintain warm standby compute in the secondary region with minimal instance counts, scaling out automatically via metrics or failover runbooks.

---

### 51. How would you monitor infrastructure health using Azure Monitor, Log Analytics, and Application Insights?

```
+-------------------------------------------------------------------------------+
|                            AZURE MONITOR PLATFORM                             |
|                                                                               |
|  [ Metrics Engine ]                         [ Log Analytics Workspace ]       |
|  - Real-time CPU, RAM, IOPS, Network        - Diagnostic Logs, Syslog,         |
|  - Sub-minute Alert Evaluation              - Azure Activity Logs, NSG Flows  |
+-------------------------------------------------------------------------------+
        ^                                               ^
        | Diagnostic Settings                           | App Insights Tracing
+-----------------------+                       +-----------------------+
|  INFRASTRUCTURE IaaS  |                       |  APPLICATIONS (APM)   |
|  VMs, Disks, Networks |                       |  Code, Dependencies  |
+-----------------------+                       +-----------------------+
```

* **Azure Monitor Metrics**: High-frequency, low-latency numerical data used for real-time alerting and autoscaling triggers.
* **Log Analytics Workspace**: Centralized repository for structured logs, queryable using KQL for root-cause analysis and long-term audits.
* **Application Insights**: Application Performance Monitoring (APM) tool providing distributed request tracing, dependency call mapping, and exception monitoring.

---

### 52. Explain the use of Azure Monitor alerts, action groups, diagnostic settings, and workbooks.

* **Diagnostic Settings**: Routing configurations that send platform metrics and resource logs to destinations like Log Analytics Workspaces, Event Hubs, or Storage Accounts.
* **Azure Monitor Alerts**: Automated monitoring rules based on metric thresholds, KQL log queries, or platform health events.
* **Action Groups**: Collections of notification preferences and automated response actions (e.g., sending emails, paging on-call teams via PagerDuty, or triggering Azure Functions and Automation Runbooks) executed when an alert fires.
* **Workbooks**: Interactive visualization canvases that combine text, analytics queries, metrics, and parameters into operational reporting dashboards.

---

### 53. How do you troubleshoot CPU saturation, memory pressure, disk latency, and network bottlenecks?

* **CPU Saturation**: Inspect top processes using Azure Monitor Agent or OS tools (`top`, Task Manager). Scale up the VM size or scale out the instance count.
* **Memory Pressure**: Check committed memory percentages. If the OS is heavily utilizing swap or pagefiles, identify memory-leaking processes or upgrade the VM series (e.g., switch from D-series to E-series).
* **Disk Latency**: Compare IOPS and throughput against the disk model's limits. High latency combined with disk queue depths $>2$ indicates the workload is hitting IOPS caps. Enable Host Read-Caching or upgrade to Premium SSD v2 / Ultra Disks.
* **Network Bottlenecks**: Check for VM-level network bandwidth throttling. Enable **Accelerated Networking** (SR-IOV) on the VM NIC to bypass the host virtualization switch, reducing latency and CPU overhead.

---

### 54. How would you optimize Azure infrastructure spending without compromising availability?

1. **Commitment Models**: Purchase **Azure Savings Plans** for elastic compute workloads and **Reserved Instances (RIs)** for baseline infrastructure (1-year or 3-year commitments yielding 40–72% savings).
2. **Apply Azure Hybrid Benefit (AHB)**: Leverage existing on-premises Windows Server and SQL Server licenses to waive OS and software fees.
3. **Storage Lifecycle Management**: Transition infrequently accessed blobs to Cool or Archive access tiers using automated lifecycle rules.
4. **Clean Up Unused Resources**: Identify and delete unattached Managed Disks, unused Public IPs, idle test databases, and orphaned load balancers.
5. **Right-Size Resources**: Downsize over-provisioned VMs and storage accounts based on Azure Advisor utilization telemetry.

---

### 55. Explain Azure reservations, savings plans, Azure Hybrid Benefit, and spot capacity.

* **Reservations (RIs)**: Significant discounts applied in exchange for committing to a specific VM family and region for 1 or 3 years.
* **Savings Plans**: Flexible discount model committed to an hourly spend threshold (e.g., \$50/hour) across compute services globally (VMs, Container Apps, App Service, Azure Functions).
* **Azure Hybrid Benefit (AHB)**: Brings on-premises Software Assurance licenses for Windows Server and SQL Server to Azure, reducing base compute charges.
* **Spot Capacity**: Access unused Azure compute capacity at discounts of up to 90%. Instances can be evicted by Azure with a 30-second warning; best for fault-tolerant, stateless batch jobs.

---

### 56. How do you implement tagging, budgets, cost allocation, and chargeback?

1. **Tagging Policy**: Enforce mandatory resource tags via Azure Policy (`CostCenter`, `Environment`, `Owner`, `BusinessUnit`):
   ```json
   {
     "if": { "field": "tags['CostCenter']", "exists": "false" },
     "then": { "effect": "Deny" }
   }
   ```
2. **Cost Management Budgets**: Configure subscription and management-group-level budgets with alerts triggered at $50\%$, $80\%$, and $100\%$ of allocated spend.
3. **Cost Allocation Rules**: Distribute shared platform costs (e.g., ExpressRoute, Hub Azure Firewalls) across workload subscriptions within Microsoft Cost Management for departmental chargeback.

---

### 57. How would you manage subscription limits and regional capacity constraints?

* **Subscription Limits (Quotas)**:
  * Deploy multiple subscriptions using the CAF landing zone model to distribute resource quotas.
  * Monitor quota consumption using the Azure Quotas REST API or portal, and programmatically request quota increases before reaching scale boundaries.
* **Regional Constraints**:
  * Spread multi-tier architectures across paired regions.
  * Use Azure Resource Graph to check capacity across SKUs before provisioning:
    ```kusto
    ResourceContainers
    | where type == "microsoft.resources/subscriptions"
    ```

---

### 58. Compare Azure Site Recovery and Azure Backup. What does each one protect?

| Feature | Azure Site Recovery (ASR) | Azure Backup |
| :--- | :--- | :--- |
| **Primary Goal** | Business Continuity & Disaster Recovery (BCDR) | Data Protection, Archiving & Compliance |
| **Mechanism** | Real-time block-level replication to secondary region | Point-in-time snapshots and file-level recovery |
| **RPO** | Low (Seconds to minutes) | Hours (Scheduled snapshot intervals) |
| **RTO** | Low (Automated failover runbooks) | Higher (Requires restoring data from vaults) |
| **Protects Against** | Datacenter or regional outages | Accidental deletion, corruption, ransomware |

---

### 59. How do you use Azure Advisor, Service Health, and Resource Health in operations?

* **Azure Advisor**: Automated engine offering recommendations across Cost, Security, Reliability, Operational Excellence, and Performance.
* **Azure Service Health**: Dashboard tracking platform-level incidents, planned maintenance schedules, and advisory events affecting the specific Azure regions and services your tenant uses.
* **Azure Resource Health**: Diagnostic view indicating the availability status of an individual resource (e.g., Available, Degraded, Unavailable), distinguishing between user-induced issues and underlying Azure infrastructure failures.

---

### 60. How do you write KQL queries for common infrastructure investigations?

#### Failed Operations in Azure Activity Log
```kusto
AzureActivity
| where TimeGenerated >= ago(24h)
| where ActivityStatusValue in ("Failed", "Failure")
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup, _ResourceId
| order by TimeGenerated desc
```

#### High CPU Virtual Machines (Performance Counter)
```kusto
Perf
| where TimeGenerated >= ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer
| where AvgCPU > 85
| order by AvgCPU desc
```

#### Azure Firewall Denied Network Connections
```kusto
AZFWNetworkRule
| where Action == "Deny"
| summarize Count = count() by SourceIP, DestinationIP, DestinationPort, Protocol
| order by Count desc
```

---

## SECTION F: Senior-Level Practical Scenarios

### 61. Design an Azure landing zone for a regulated enterprise with 20 subscriptions, centralized networking, and strict security requirements.

```
+----------------------------------------------------------------------------------------------------+
|                                    AZURE TENANT ROOT                                               |
|                                            |                                                       |
|                     +----------------------+----------------------+                                |
|                     |                                             |                                |
|          [ Platform Mgmt Group ]                       [ Regulated Landing Zones ]                 |
|          /          |          \                             |                   \                 |
|   [ Identity ] [ Management ] [ Connectivity ]        [ Banking Prod ]      [ Payment Processing ] |
|        |            |                |                       |                       |             |
|   (Sub: Id)    (Sub: Log)       (Sub: NetHub)         (Sub: Reg-01)           (Sub: Reg-02)        |
+----------------------------------------------------------------------------------------------------+
                                       |                                               |
                                       +====== ExpressRoute / Private VNet Peering ====+
                                       |
                       +--------------------------------+
                       | Central Network Hub Subnet     |
                       | - Azure Firewall Premium (TLS) |
                       | - DDoS Network Protection      |
                       | - Azure Bastion Subnet         |
                       | - Azure DNS Private Resolver   |
                       +--------------------------------+
```

1. **Governance & Isolation**: Deploy an enterprise management group hierarchy separating Platform subscriptions from Workload subscriptions. Enforce regulatory frameworks (PCI-DSS 4.0, HIPAA) using Azure Policy initiatives.
2. **Zero-Trust Network Architecture**:
   * Spokes connect to a centralized Connectivity Hub using VNet Peering with Gateway Transit.
   * Hub contains an **Azure Firewall Premium** cluster running TLS inspection, IDPS, and URL filtering.
   * All subnets have UDRs (`0.0.0.0/0 -> 10.0.1.4`) forcing all inter-spoke and outbound traffic through the firewall.
3. **Data Protection**: Enforce customer-managed keys (CMK) across all databases and storage accounts with soft delete and purge protection enabled.
4. **Operations & Auditing**: Route all diagnostic logs across subscriptions to a hardened, append-only Log Analytics Workspace in the dedicated Management subscription.

---

### 62. A private application works from one subnet but fails from another. Explain your troubleshooting approach.

```
                      TROUBLESHOOTING STEP MATRIX
                                   |
           +-----------------------+-----------------------+
           |                                               |
[ Working Subnet A (10.1.1.0/24) ]       [ Failing Subnet B (10.1.2.0/24) ]
           |                                               |
           +-------------------> [ Destination: 10.2.1.4 ] <+
```

1. **Test DNS Resolution**: Run `nslookup` from both subnets. Verify that Subnet B resolves the target private IP rather than a public fallback IP.
2. **Review Network Security Rules**:
   * Inspect the NSG attached to Subnet B. Use **Network Watcher IP Flow Verify** to test packet delivery on the target port.
   * Check the destination NSG to ensure its inbound allow rules include Subnet B's CIDR (`10.1.2.0/24`) and not just Subnet A.
3. **Review Route Tables (UDRs)**: Check **Effective Routes** on Subnet B's VM NIC. Confirm traffic intended for the destination IP is routing to the expected Next Hop (e.g., Hub Firewall or VNet Peering).
4. **Inspect Firewall Logs**: If traffic routes through an Azure Firewall, check Log Analytics for drops:
   ```kusto
   AZFWNetworkRule | where SourceIP == "10.1.2.x" and Action == "Deny"
   ```
5. **Check Subnet-Level Private Endpoint Policies**: Verify whether `PrivateEndpointNetworkPolicies` are enabled or disabled on the subnet, as this affects how route tables and NSGs evaluate Private Endpoint traffic.

---

### 63. A regional outage affects a production application. Walk through failover, validation, and recovery.

```
PHASE 1: INCIDENT ASSESSMENT
 - Confirm the regional failure on Azure Service Health.
 - Declare an outage if the downtime exceeds the defined RTO.
              |
              v
PHASE 2: EXECUTE DISASTER RECOVERY
 1. Storage Failover: Execute customer-initiated failover on GRS storage.
 2. Database Failover: Promote the read replica in the secondary region to primary.
 3. Traffic Redirection: Point Azure Front Door / Traffic Manager to the secondary region.
              |
              v
PHASE 3: SERVICE VALIDATION
 - Execute automated integration tests against the secondary endpoint.
 - Validate data integrity and verify the effective RPO against the Last Sync Time.
              |
              v
PHASE 4: POST-RESTORATION FAILBACK
 - Re-establish replication from the secondary back to the primary once the outage resolves.
 - Schedule a maintenance window to fail back traffic safely.
```

---

### 64. A Terraform deployment accidentally modifies production networking. How would you recover and prevent recurrence?

#### Recovery Steps
1. **Identify the Scope of the Change**: Run `git diff` and review the pipeline's `terraform apply` logs to determine the exact resources and rules that were modified.
2. **Roll Back the Code**: Revert the commit in Git and trigger the deployment pipeline to re-apply the last known good configuration from source control.
3. **Emergency Fixes via Portal**: If connectivity is completely severed, make manual changes via the portal using break-glass credentials, then import or reconcile the changes in Terraform immediately after.

#### Prevention Measures
* Require mandatory code reviews (at least 2 reviewers) and successful `terraform plan` CI runs on all pull requests.
* Run automated static analysis tools (`checkov`, `tflint`) to flag breaking network changes.
* Apply `lifecycle { prevent_destroy = true }` to core network resources (VNets, ExpressRoute Gateways, Firewalls).
* Implement Azure Resource Locks (`CannotDelete`) on critical networking infrastructure.

---

### 65. Your Azure monthly spend increased 40% without a corresponding increase in workload. How would you find the root cause?

```
INVESTIGATION RUNBOOK
 1. Open Microsoft Cost Management -> Cost Analysis.
 2. Group expenses by "ServiceName", "ResourceGroupName", and "Meter".
 3. Compare the current billing period to the previous month.
```

* **Common Culprits**:
  * *Storage Growth*: Snapshots running without lifecycle management or unattached managed disks left behind after VM deletions.
  * *Data Transfer Fees*: High inter-region or egress bandwidth caused by misconfigured cross-region routing or backups.
  * *Scale-Out Policies*: Misconfigured autoscaling rules that scaled out compute instances during an alert and never scaled back in.
  * *Log Ingestion Spikes*: Unfiltered diagnostic logging (e.g., debug-level application logging or verbose NSG flow logs) writing terabytes of data to Log Analytics.

---

### 66. Explain a major infrastructure incident you led, including the technical root cause, business impact, and preventive actions.

* **Context**: Production payment processing pipeline began failing intermittently, escalating to complete downtime during a peak promotional campaign.
* **Root Cause**: An update deployed to a Virtual Machine Scale Set caused instances to exhaust their allocated SNAT ports. The VMs were routing outbound API calls to an external payment processor through an Azure Standard Load Balancer without an attached NAT Gateway. The connection spike caused outbound TCP connections to drop.
* **Remediation**:
  1. Deployed an **Azure NAT Gateway** to the VMSS subnet within 20 minutes, dynamically allocating 64,000 SNAT ports across static public IPs.
  2. Verified network stability and confirmed successful transaction processing.
* **Preventive Measures**:
  1. Updated enterprise landing zone architecture standards to mandate NAT Gateways on all subnets requiring direct outbound internet access.
  2. Configured metric alerts for SNAT port usage (`SNAT Connection Count` $>75\%$) in Azure Monitor.
  3. Added pipeline checks to verify outbound SNAT allocation models during architectural reviews.

---

### 67. A Key Vault or storage account was deleted by mistake. How do you recover it?

#### Key Vault Recovery (Soft-Delete Enabled)
```bash
# 1. Check for deleted Key Vault in the location
az keyvault list-deleted --resource-type vault

# 2. Recover the deleted vault and its secrets
az keyvault recover --name "kv-production-core" --location "eastus"
```

#### Storage Account Recovery
1. The storage account can be recovered if the deletion occurred within the **14-day soft-delete retention window**.
2. Navigate to the Azure Portal $\rightarrow$ **Storage Accounts** $\rightarrow$ **Deleted Accounts**, select the deleted account, and click **Restore**.
3. **Prevention**: Apply a `CannotDelete` Azure Resource Lock on all production storage accounts and Key Vaults:
   ```bash
   az lock create --name "LockDelete" --lock-type CanNotDelete --resource-group "rg-storage-prod"
   ```

---

### 68. Design network connectivity for a merger where two companies have overlapping IP address ranges.

```
COMPANY A (10.0.0.0/16)                               COMPANY B (10.0.0.0/16 - Overlapping)
+-----------------------+                             +-----------------------------------+
| App Subnet            |                             | Target Application Subnet         |
| (10.0.1.0/24)         |                             | (10.0.2.0/24)                     |
+-----------------------+                             +-----------------------------------+
           |                                                            ^
           v                                                            |
+-----------------------+                                               |
| NVA / Private NAT GW  |                                               |
| Translates 10.0.1.x   |                                               |
| to NAT Pool:          |                                               |
| 172.16.1.0/24         |                                               |
+-----------------------+                                               |
           |                                                            |
           +====== VNet Peering / Inter-Site VPN Connection ============+
                   (Routes: 172.16.1.0/24 <---> 10.0.2.0/24)
```

1. **Option 1: Private Network Address Translation (NAT)**:
   * Deploy Network Virtual Appliances (NVAs) like Palo Alto, Fortinet, or Azure Virtual Network NAT with custom routing between the two environments.
   * Company A translates its source IPs into an unused non-overlapping pool (e.g., `172.16.1.0/24`). Company B accepts traffic from this translated pool, avoiding routing conflicts.
2. **Option 2: Azure Private Link Service (Recommended for Microservices)**:
   * Company B publishes its shared applications behind an internal Standard Load Balancer exposed via an **Azure Private Link Service**.
   * Company A creates a **Private Endpoint** in its own VNet, assigning the service a non-overlapping IP address (`10.0.1.50`).
   * Eliminates the need for cross-company VNet peering, complex routing tables, or mutual IP space changes.