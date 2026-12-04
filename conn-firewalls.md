---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: verifying, connection, connectivity

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Configuring firewalls and gateway appliances on {{site.data.keyword.cloud_notm}}
{: #firewalls-gateways}

Learn how to make sure that firewalls and gateway appliances, such as a [Juniper vSRX](/docs/vsrx?topic=vsrx-getting-started-vsrx), are not blocking your traffic on {{site.data.keyword.cloud}} transit gateways.
{: shortdesc}

For instance, the Juniper vSRX is a firewall appliance that sits between {{site.data.keyword.cloud_notm}} classic infrastructure and the BCR. If you perform a trace route and can't get to any address at all, then it could be that the vSRX that is blocking the traffic.
