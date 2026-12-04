---

copyright:
  years: 2020, 2026
lastupdated: "2024-05-01"

keywords: verifying, connection, connectivity

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Resolving overlapping VPC prefixes and classic subnets
{: #overlapping-vpc-prefixes-and-classic-subnets}

Resolve overlapping VPC prefixes and classic infrastructure subnets that cause routing issues when you connect networks by using a transit gateway.
{: shortdesc}

During VPC creation, you set up prefixes and subnets for your private network. You might have chosen the default value, **Default address prefixes**. This is fine when the VPCs exist in isolation. However, when a transit gateway is used to connect these formerly isolated networks and the networks have VPC prefixes and classic infrastructure subnets that overlap, this can cause networking issues. If traffic does not appear to be routing to the correct network, this could be the issue.

VPCs created this way don't communicate through a transit gateway because all the traffic stays within the local VPC network. Virtual Machines provisioned on different VPCs with the same IP might appear to ping through the transit gateway, but in reality are only pinging themselves.

When creating VPCs that are intended to be interconnected using a transit gateway, make sure to create the VPCs with non-overlapping VPC prefixes. When creating VPCs that are also intended to be interconnected with your {{site.data.keyword.cloud_notm}} classic infrastructure, don't use prefixes in your VPCs that overlap with the `10.0.0.0/14`, `10.200.0.0/14`, and `10.198.0.0/15` blocks. Also, don't use addresses from your classic infrastructure subnets. To view a list of your classic infrastructure subnets, see [View all subnets](/docs/subnets?topic=subnets-view-all-subnets).
