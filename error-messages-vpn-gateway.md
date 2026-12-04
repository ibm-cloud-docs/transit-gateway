---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-04"

keywords: overlapping routes

subcollection: transit-gateway

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why does my VPN gateway fail to connect to the transit gateway?
{: #troubleshoot-vpn-gateway}
{: troubleshoot}
{: support}

Resolve VPN gateway connection failures to a transit gateway in {{site.data.keyword.cloud}} that are caused by conflicting tunnel IPs, subnets, or connection settings.
{: shortdesc}

When creating a VPN connection to a transit gateway, the request fails with a `400 Bad Request` error. Possible error messages include:
{: tsSymptoms}

* `Invalid VPN gateway connection mode.`
* `Tunnel IP range overlaps with VPN gateway subnets. Specify a non-overlapping CIDR block.`
* `Tunnel IPs overlap with VPN gateway connection tunnel IPs. Specify a valid CIDR block.`
* `Tunnel IP overlaps with the VPN gateway peer address. Specify a different CIDR block.`
* `Zone cannot be specified for a regional VPN gateway connection. Remove the zone parameter and try again.`

These errors typically occur due to misconfigurations in the VPN connection setup, including:
{: tsCauses}

* Unsupported or incorrect VPN gateway connection mode.
* Tunnel IP range overlaps with VPN gateway subnets or existing tunnel IPs.
* Tunnel IP overlaps with the peer address.
* A zone was specified when connecting a regional VPN gateway. Regional VPN connections do not accept a zone parameter—zone placement is derived automatically from the VPN member configuration.

To resolve these issues, check all the tunnel IPs and the provided configuration, and select non-overlapping CIDR blocks.
{: tsResolve}

If you are connecting a regional VPN gateway, remove the `zone` parameter from your request and try again.
{: tsResolve}
