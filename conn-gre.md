---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: verifying, connection, connectivity

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Troubleshooting GRE tunnel connectivity on {{site.data.keyword.cloud_notm}}
{: #gre-tunnel-conn-issues}

Resolve transit gateway GRE tunnel connectivity issues on {{site.data.keyword.cloud}} by checking BGP, hold timer, keepalive, MTU, and multi-hop settings on your device.
{: shortdesc}

1. If BGP is not established over the GRE tunnel, first try pinging the BGP peer IP address to ensure layer 2 connectivity exists over the GRE tunnel.
1. Verify BGP hold timer and keepalive configurations. The hold timer should be set to 90 seconds while the keepalive should be set to 30 seconds.
1. If the BGP settings are correct, then check that the MTU setting on your device matches the MTU for the GRE gateway.

   Otherwise, if BGP can use `OpenSent` or `OpenConfirm`, check the BGP multi-hop settings on your device. Some GRE tunnel configurations might not adjust the BGP TCP TTL. As a workaround, set your multi-hop to a value of `64`, which forces the TTL value of the BGP packet to expire after 16 routed hops.

1. For Juniper vSRX, BGP stale-routes-time is 5 minutes by default. The stale-routes-time statement allows you to set the length of time that the routing device waits to receive messages from restarting neighbors before declaring them down. In case of GRE HA failover to a second GRE, the traffic takes 5 minutes to be reflected by the second tunnel.
