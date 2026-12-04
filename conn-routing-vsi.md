---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: verifying, connection, connectivity

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Configuring routing on classic virtual servers and bare metal servers
{: #routing-classic-vsi}

Resolve routing issues when you access {{site.data.keyword.cloud}} classic virtual server instances or bare metal servers that have private and public interfaces.
{: shortdesc}

On these servers, the private interface is `eth0` and the public interface is `eth1`. The routing tables point the default gateway to the public interface (`eth1`). Transit gateways are connected only to the private networks. You might have to add entries to route the subnets from other VPCs through the private interface.
