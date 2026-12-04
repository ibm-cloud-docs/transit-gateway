---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: faq, faqs, questions

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# FAQ for {{site.data.keyword.tg_full_notm}}
{: #faqs-for-transit-gateway}

Get answers to common questions about {{site.data.keyword.tg_full}}, including how it differs from Direct Link, pricing, routing, and redundancy groups.
{: shortdesc}

## General
{: #faqs-general}

### What are the differences between {{site.data.keyword.tg_full_notm}} and {{site.data.keyword.cloud_notm}} Direct Link?
{: #differences}
{: faq}
{: support}

[IBM Cloud Direct Link](/docs/dl?topic=dl-get-started-with-ibm-cloud-dl) provides connectivity from an external source into a customer's {{site.data.keyword.cloud_notm}} private network. {{site.data.keyword.tg_full_notm}} provides connectivity between resources within a customer's {{site.data.keyword.cloud_notm}} private network.

### Can I create more than one transit gateway in my account?
{: #gateway_create}
{: faq}
{: support}

You can create more than one transit gateway in your account. Each transit gateway (and its connections) is logically isolated from your other transit gateways.

### What are the service limits that I must keep in mind while using {{site.data.keyword.tg_full_notm}}?
{: #service-limits-faq}
{: faq}
{: support}

For more information, see [Quotas and service limits](/docs/transit-gateway?topic=transit-gateway-service-limits).

### What scalability options do I have for my transit gateway? Does it manage itself? How do I know if it's reaching maximum capacity?
{: faq}
{: #scalability}

The {{site.data.keyword.cloud_notm}} infrastructure manages all transit gateways. No scalability options are available.

### How can I guarantee one of my clients is not going to impact the others?
{: faq}
{: #client-impact}

Capacity management handles the overall available capacity on the transit gateway and is subject to a weekly capacity management review. When the device reaches roughly a 50% load, {{site.data.keyword.IBM_notm}} augments the connectivity to the device.

### How do you prevent Distributed Denial of Service (DDoS) attacks? What restrictions do you have in place?
{: faq}
{: #ddos}

Neither third-parties nor the internet can see your transit gateway traffic. As no critical information, such as IP router addresses, is open to anyone but you, DDoS attacks can't bring down the network. In addition, a typical Multi-protocol Label Switching service (MPLS) uses packet filtering and applies access control lists (ACLs) to limit access. Only the ports with routing protocols from a specific area of the network can access the information.

### How does my transit gateway handle encryption for connectivity between VPCs?
{: faq}
{: #vpc-encryption}

{{site.data.keyword.tg_full_notm}} does not perform encryption; it only provides connectivity. Encryption between VPCs is your own responsibility.

It is an RFC-2547-based platform where the core network and network address are 100% concealed.

### What are the tools for monitoring the consumption of resources associated with the service, as well as the costs and the quality of the service?
{: faq}
{: #account}

{{site.data.keyword.tg_full_notm}} is integrated into the IBM Cloud usage dashboard, which provides a summary of estimated charges for all services and resources that are used per month in your organizations. This includes the number of connections and the amount of traffic flowing across your transit gateways. {{site.data.keyword.tg_full_notm}} usage is billed and reported as part of the [IBM Cloud invoice process](/docs/account?topic=account-managing-invoices).

### Are there notifications through email for events of unavailability of the service?
{: faq}
{: #service-unavailability-notifications}

When the service is unavailable, use the standard [IBM Cloud notification process](/docs/support?topic=support-viewing-notifications) for any maintenance events.

## Pricing and billing
{: #faqs-pricing}

### Where can I find Transit Gateway pricing?
{: #transit-gateway-pricing}
{: faq}
{: support}

You can estimate the cost of a transit gateway using the cost estimator on the provisioning page for {{site.data.keyword.tg_full_notm}}. For example, from the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the Navigation Menu icon ![Menu icon](../../icons/icon_hamburger.svg), then click **Infrastructure** > **Network** > **Transit Gateway**. Click **Create** to open the provisioning page.

The provisioning page also includes a Pricing tab, which provides a high-level overview of the billing model, including monthly connection (connect) fees and per-GB data transfer charges.

For more information, see [Pricing considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#pricing-considerations).
{: note}

### What is changing in billing for GRE traffic?
{: #transit-gateway-gre-billing}
{: faq}
{: support}

Starting 12 January 2026, IBM Cloud Transit Gateway will begin billing for data that is transferred toward GRE tunnels. Previously, only traffic flowing from GRE tunnels toward other connections was billed, while traffic toward GRE tunnels was not. This update aligns GRE connections with the existing usage-based billing model that is applied to other connection types such as VPC, Direct Link, and Power Virtual Server.

This change means:
- If data flows into a GRE tunnel, charges will now apply.
- Traffic from GRE tunnels toward other connections was already billed and remains unchanged.
- GRE traffic is billed at the same rate as other Transit Gateway connection types.

The following table shows the change in billing behavior:

 (Scroll horizontally to view all table columns.)

| Source/Destination | uGRE/rGRE | GRE tunnel | Classic | VPC | Power Virtual Server | Direct Link |
|------------------|-----------|------------|---|---|---|---|
| **uGRE/rGRE**   | 0x → 1x  | 0x → 1x | 1x | 1x  | 1x | 1x |
| **GRE tunnel**  | 0x → 1x  | 0x → 1x | | 1x  | 1x | 1x |
| **Classic**     | 0x → 1x  |   | 1x | 1x  | 1x | 1x |
| **VPC**         | 0x → 1x  | 0x → 1x | 1x | 1x  | 1x | 1x |
| **Power Virtual Server**     | 0x → 1x  | 0x → 1x | 1x | 1x  | 1x | 1x |
| **Direct Link** | 0x → 1x  | 0x → 1x | 1x | 1x  | 1x |  |
{: caption="Comparison of current and upcoming GRE billing behavior" caption-side="bottom"}

**Legend:**
- uGRE = Unbound GRE tunnel; rGRE = Redundant GRE tunnel
- 0x → 1x = Previously not billed, now billed
- 1x = Already billed, remains unchanged

## Connections
{: #faqs-connections}

### Can I create more than two connections for a given transit gateway?
{: #connections-faq}
{: faq}
{: support}

You can connect multiple VPCs in the same region to a single transit gateway with the local routing option, and connect them across regions by using global routing. Keep in mind that all of a transit gateway's network connections are interconnected, so carefully consider all resources that you want to connect. Make sure that each connection receives a unique name in the gateway, and that you choose the appropriate routing type (local or global) based on the location of the connections.

### Can I connect to a VPC or classic infrastructure in another {{site.data.keyword.cloud_notm}} account?
{: #connect-vpc-in-another-account}
{: faq}
{: support}

You can connect to both a VPC or classic infrastructure in another {{site.data.keyword.cloud_notm}} account by providing the appropriate connection information when adding a connection to your transit gateway. The account containing the VPC or classic infrastructure is then able to view the gateway and all of its connections, and must choose to opt in to allow account-to-account interconnectivity for that VPC. For more information, see [Adding a cross-account connection](/docs/transit-gateway?topic=transit-gateway-adding-cross-account-connections).

### How many connection requests can I make from one account to VPCs in other {{site.data.keyword.cloud_notm}} accounts?
{: #connection-requests-account-vpcs}
{: faq}
{: support}

Each gateway is only permitted to have ten outstanding requests for a cross-account connection.

### I connected a VPC to one transit gateway. Can I connect that VPC to a second transit gateway?
{: #connections-two-vpcs}
{: faq}
{: support}

You can connect a VPC to multiple local transit gateways and a single global gateway.

### I connected a classic connection to one transit gateway. Can I connect the classic connection to a second transit gateway?
{: #connections-two-tg}
{: faq}
{: support}

You can connect a classic connection to multiple local transit gateways and a single global transit gateway.

### Can I connect a direct link to both a VPC and a transit gateway simultaneously?
{: #connections-local-tgws}
{: faq}
{: support}

No, you must choose to connect to a direct resource (VPC or classic infrastructure), or bind your direct link to one or more local transit gateways, or one global gateway. Your on-premises network can then access IBM Cloud resources that are connected through the transit gateways.

### Can I connect a VPN or a direct link to a transit gateway?
{: #vpn}
{: faq}
{: support}

Yes, you can connect a VPN or {{site.data.keyword.cloud_notm}} Direct Link to either a local or global transit gateway.

### What is the difference between a zonal and a regional VPN gateway?
{: #faq-zonal-vs-regional-vpn}
{: faq}
{: support}

A zonal VPN gateway deploys both VPN appliances in a single availability zone. If that zone becomes unavailable, the gateway goes offline.

A regional VPN gateway deploys two VPN appliances in separate zones within the same region. If one zone becomes unavailable, traffic automatically fails over to the appliance in the healthy zone using BGP. This provides zone-level resiliency from a single gateway without requiring you to create and manage two separate VPN gateways.

For more information, see [Connecting a regional VPN gateway](/docs/transit-gateway?topic=transit-gateway-vpn-regional-connection).

### Can I attach a regional VPN gateway to more than one transit gateway?
{: #faq-regional-vpn-multiple-tgw}
{: faq}
{: support}

No. A regional VPN gateway can be attached to only one transit gateway at a time. If you attempt to create a connection to a second transit gateway while the VPN gateway is already attached, the request fails.

To connect a regional VPN gateway to a different transit gateway, delete the existing connection first.

### Do I need to specify a zone when connecting a regional VPN gateway?
{: #faq-regional-vpn-zone}
{: faq}
{: support}

No. When you connect a regional VPN gateway to a transit gateway, you do not specify an availability zone. The zone for each set of GRE tunnels is derived automatically from the zone of each VPN member appliance. If you include a zone parameter in your request, the request fails with an error.

### Can I migrate an existing zonal VPN gateway to regional?
{: #faq-regional-vpn-migration}
{: faq}
{: support}

Migration from zonal to regional is available for SAP enterprise accounts only. For all other accounts, create a new regional VPN gateway. For more information, contact [IBM Support](/docs/transit-gateway?topic=transit-gateway-getting-help-and-support).

### Can I use prefix filters on a VPN gateway connection?
{: #faq-vpn-prefix-filters}
{: faq}
{: support}

Yes. VPN gateway connections now support prefix filtering. You can configure prefix filters to control which routes are accepted from or advertised to the VPN peer. Prefix filters can only be configured at the top-level connection; individual tunnels under the connection do not support separate prefix filters. For more information, see [Prefix filtering considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#prefix-filtering-considerations).



[Beta]{: tag-cyan}

### What is a dynamic route server connection?
{: #faq-what-is-drs}
{: faq}
{: support}

A dynamic route server (DRS) is a VPC service that peers with routers using BGP to dynamically update VPC routing tables. When you attach a dynamic route server to a transit gateway, the transit gateway establishes redundant GRE tunnels to the dynamic route server appliances and runs eBGP sessions over those tunnels. The dynamic route server learns routes from the transit gateway but does not carry data-path traffic — it acts as a read-only spoke.

For more information, see [Connecting a dynamic route server](/docs/transit-gateway?topic=transit-gateway-drs-connection).

### Do I need to specify a CIDR when creating a dynamic route server connection?
{: #faq-drs-cidr}
{: faq}
{: support}

No. The CIDR block for GRE tunnel IP addresses is optional. If you do not provide one, a CIDR is automatically assigned from the default pool. If you want to control the IP range used for the tunnels, specify a CIDR at connection creation. The CIDR cannot be changed after the connection is created.

### Do I need to specify a zone when connecting a dynamic route server?
{: #faq-drs-zone}
{: faq}
{: support}

No. Zone placement for GRE tunnels is derived automatically from the zones of the dynamic route server appliance virtual network interfaces (VNIs). Specifying `--zone` is not supported for dynamic route server connections and is ignored if specified.

### Can I attach a dynamic route server to more than one transit gateway?
{: #faq-drs-multiple-tgw}
{: faq}
{: support}

No. In the current release, a dynamic route server can be attached to only one transit gateway at a time. To connect a dynamic route server to a different transit gateway, delete the existing connection first.

### Can I use prefix filters on a dynamic route server connection?
{: #faq-drs-prefix-filters}
{: faq}
{: support}

No. Prefix filters are not supported on dynamic route server connections. Attempting to add a prefix filter to a dynamic route server connection returns the error: `Prefix filters are not supported on Dynamic Route Server connections.`

### What are the prerequisites for connecting a dynamic route server to a transit gateway?
{: #faq-drs-prerequisites}
{: faq}
{: support}

Before connecting a dynamic route server to a transit gateway:

- The dynamic route server instance must be in `Stable` lifecycle state with `Healthy` health status.
- The VPC that hosts the dynamic route server must also be connected to the transit gateway. Without this VPC connection, the connection attempt is rejected.
- The dynamic route server ASN must not conflict with any transit gateway reserved ASN. For the full list, see [Dynamic route server connection considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#drs-connection-considerations).

### What is the correct order to delete a dynamic route server connection and its VPC connection?
{: #faq-drs-deletion-order}
{: faq}
{: support}

The dynamic route server connection must be fully deleted before you can delete the VPC/Transit Gateway connection. Attempting to delete the VPC connection while the dynamic route server connection still exists will fail.

In a cross-account scenario, if the network owner deletes the dynamic route server connection from their side, the gateway owner sees it in a `Detached` state — the relationship is not fully removed. The network owner cannot delete the VPC/Transit Gateway connection until the gateway owner fully deletes the dynamic route server connection from their account.

For more information, see [Dynamic route server deletion considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#drs-deletion-considerations) and [Why can't I delete my VPC connection after removing a dynamic route server connection?](/docs/transit-gateway?topic=transit-gateway-troubleshoot-drs-vpc-deletion).



### Classic access VPCs can't be attached to a transit gateway. How can I connect and access classic resources in those VPCs?
{: #classic-resources}
{: faq}
{: support}

Although [classic-access VPCs](/docs/vpc?topic=vpc-setting-up-access-to-classic-infrastructure) can't be attached to a transit gateway, access to classic resources and classic-access VPC resources can be achieved by adding the classic infrastructure connection to a transit gateway. For more information, see [Classic infrastructure connection considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#classic-infra-connection-considerations).

### How can "VPC peering" be achieved on {{site.data.keyword.cloud_notm}}?
{: #vpc-peering}
{: faq}
{: support}

{{site.data.keyword.tg_full_notm}} can be used to connect multiple VPCs to each other. As such, connecting/peering two VPCs is just a part of the functionality that the transit gateway service offers. {{site.data.keyword.cloud_notm}} does not provide a stand-alone VPC peering service or capability.

### Can I interconnect VPCs using a transit gateway?
{: #faq-interconnecting-vpcs}
{: faq}

You can create a single transit gateway or multiple transit gateways to interconnect more than one IBM Cloud VPCs. You can also connect your IBM Cloud classic infrastructure to a transit gateway to provide seamless communication with classic infrastructure resources. For more information, refer to [Interconnecting VPCs](/docs/vpc?topic=vpc-interconnectivity&interface=cli#interconnecting-vpcs).

### Can I generate a route report for a transit gateway?
{: #faq-route-reports}
{: faq}

Yes, you can. For detailed instructions, see [IBM Cloud Transit Gateway route reports](/docs/transit-gateway?topic=transit-gateway-route-reports).

## Routing
{: #faqs-routing}

### If I connect a classic connection to a transit gateway provisioned with local routing, does that mean I can communicate only with classic infrastructure resources that are in the same location as the transit gateway?
{: #communicate-same-resources}
{: faq}
{: support}

A classic connection allows you to communicate with all of your global classic infrastructure resources across MZRs, even if it is connected to a transit gateway provisioned with local routing.

The routing option that you choose for a transit gateway only determines what VPCs you can connect to it. Local routing restricts you to connecting VPCs in the same MZR as the transit gateway, while global routing allows you to connect any VPC across the MZRs. Select the routing option that is right for your applications - pricing changes accordingly.

### I can only provision a transit gateway in a certain set of locations on the provisioning page. Does that mean that the VPC I want to connect must be located in one of those locations?
{: #connections-locations}
{: faq}
{: support}

By enabling global routing, you can connect VPCs located in different [MZRs](/docs/overview?topic=overview-locations#table-mzr), regardless of the set of locations that you can provision your transit gateway in.

### Can I create a global transit network using the {{site.data.keyword.tg_full_notm}}?
{: #global-transit}
{: faq}
{: support}

{{site.data.keyword.tg_full_notm}} enables standard IP routing between networks (for example, global VPCs) that are connected to it. You can add additional functionality by configuring {{site.data.keyword.IBM_notm}} or third-party virtual network functions, such as VPN, NAT, and firewalls, within one or more of the interconnected networks (for instance, using the "Transit VPC" concept).

### My transit gateway might not support ECMP. What can I do?
{: faq}
{: #faq-ecmp}

Transit gateways created after 27 March 2025 have 4-way ECMP enabled by default. If your gateway was created before this date, it might not have ECMP enabled.

There is currently no way for customers to verify whether ECMP is enabled on a transit gateway. If you are unsure, or if you need ECMP enabled, you can [open a support case](/docs/support?topic=support-open-case&interface=ui) and IBM Support can confirm the status and enable ECMP for your gateway.

### In a Highly Available (HA) configuration, how long after the failover of the primary GRE tunnel does the routing device wait before declaring it inactive?
{: faq}
{: #faq-stale-routes-time}

The waiting time, by default, is set as 5 minutes (300 seconds), and defined by the configuration statement `stale-routes-time`. The `stale-routes-time` statement allows you to set the length of time the routing device waits to receive messages from restarting neighbors before declaring them inactive. This means, during a GRE HA failover to a second GRE tunnel, the traffic takes 5 minutes to be reflected by the second tunnel.

### Can I use multiple local BGP ASNs within the same zone?
{: faq}
{: #faq-multiple-local-bgp-asns}

No. IBM Cloud Transit Gateway assigns a single local ASN per zone because each zone is backed by a specific data center. All connections within the same zone share the same local ASN by design.

If you require different local ASNs for isolation purposes (for example, per tenant), the only workaround is to create connections in different zones. Currently, the platform doesn't support assigning multiple local ASNs within a single zone.

## Redundancy groups
{: #faqs-redundancy-groups}

### Why can't I connect my VPC to multiple transit gateways?
{: faq}
{: #faq-multiple-transit-gateways}

A VPC can only connect to multiple global transit gateways if those gateways are part of the same redundancy group.

If a VPC is already connected to a global transit gateway, it cannot connect to another global gateway unless both gateways belong to the same redundancy group.

### Do redundancy groups automatically replicate connections?
{: faq}
{: #faq-redundancy-groups-auto-replicate-connections}

No. Connections are not automatically shared across transit gateways in a redundancy group.

To achieve redundancy, you must configure the same connections on each transit gateway in the group.

### Why is traffic not failing over as expected?
{: faq}
{: #faq-traffic-not-failing-over}

If traffic is not failing over across regions:

- Ensure that all transit gateways in the redundancy group have the same network connections configured.
- Verify routing using route reports.
- Confirm that alternate gateways are operational.

Traffic can fail over only if equivalent connectivity exists across all gateways in the redundancy group.

### Can I move a transit gateway to a different redundancy group?
{: faq}
{: #move-transit-gateway-to-different-redundancy-group}

No. Transit gateways cannot be reassigned to a different redundancy group after creation.

To use a different group, you must delete and recreate the transit gateway with the new group name.

### Can transit gateways in a redundancy group have different connections?
{: faq}
{: #faq-redundancy-group-different-connections}

Yes, but this setup is not a recommended steady-state configuration. Transit gateways in a redundancy group are designed to carry the same set of connections. If gateways have different connection inventories, connectivity and route propagation can behave differently than expected until the configuration is synchronized across the redundancy group.

### How does GRE enhanced route propagation behave in a redundancy group?
{: faq}
{: #faq-gre-erp-redundancy-group}

When GRE enhanced route propagation is enabled on transit gateways that belong to a redundancy group, GRE routes are shared (leaked) across all transit gateways in the group. This means that traffic destined for a GRE connection on one transit gateway can be routed through a GRE connection on a different transit gateway in the same redundancy group.

Before enabling GRE enhanced route propagation on any transit gateway that is part of a redundancy group, verify that cross-gateway GRE traffic flow is intended for your topology. If your design requires GRE connections to remain isolated to their local transit gateway, do not enable GRE enhanced route propagation.

For more information, see [GRE enhanced route propagation considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#gre-enhanced-route-propagation-considerations) and [Redundancy group considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#redundancy-groups-tips).
