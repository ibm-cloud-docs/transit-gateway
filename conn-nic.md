---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: verifying, connection, connectivity

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Configuring routing for multiple network interface cards
{: #tg-nic}

Learn how to manage multiple network interface cards (NICs) on a virtual server instance to avoid routing and security group connectivity problems.
{: shortdesc}

The default route points to the first NIC. In that case, pinging the address of the first NIC might work, however pinging the address of the second NIC might fail. Your security group might block response traffic that is not associated with inbound traffic.

Depending on your needs, you might need to change your default route to configure where to route traffic from all source addresses. Or, you might need to add a route to your routing table to configure where to send traffic from specific source addresses.
