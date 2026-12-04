---

copyright:
  years:  2020, 2026
lastupdated: "2026-12-04"

keywords: change log for transit gateway, updates to transit gateway

subcollection: transit-gateway

---

{{site.data.keyword.attribute-definition-list}}

# Transit Gateway CLI change log
{: #cli-change-log}

Learn about the latest changes, improvements, and updates to the {{site.data.keyword.tg_full}} CLI plug-in, including new features and command options.
{: shortdesc}



## 23 October 2026
{: #cli-drs}

Dynamic route server connection support [Beta]{: tag-cyan}

:   Transit Gateway now supports `dynamic_route_server` as a value for `--network-type` on `ibmcloud tg connection-create`. The `--cidr` flag is also valid for dynamic route server connections. The `--zone` flag is ignored for dynamic route server connections, while the `--default-prefix-filter` flag is not supported and returns an error.

   Updated command options for [**`tg connection-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#connection-create):

   - `--network-type`: now accepts `dynamic_route_server`.
   - `--cidr`: now valid for `vpn_gateway` and `dynamic_route_server` connections.
   - `--zone`: not valid for `dynamic_route_server` connections.
   - `--default-prefix-filter`: not valid for `dynamic_route_server` connections; now valid for `vpn_gateway` connections.



## 8 October 2026
{: #cli-regional-vpn}

Regional VPN gateway connection support

:   Transit Gateway now supports connecting regional VPN gateways as spokes. When using `connection-create` with `--network-type vpn_gateway` and a regional VPN gateway, the `--zone` option must not be specified. Zone placement is derived automatically from the VPN gateway's member configuration.

   Updated command option:

   [**`tg connection-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#connection-create) - The `--zone` option is not applicable when connecting a regional VPN gateway (`availability_mode: regional`). If `--zone` is specified for a regional VPN gateway, the request fails with an error.

## 15 September 2026
{: #cli-sept1526}

Redundancy group support for transit gateways

:   You can now create and manage redundancy groups for global transit gateways. Redundancy groups allow multiple transit gateways across regions to share routing behavior and support resilient, multi-region network designs.

   New and updated command options:

   [**`tg gateway-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#gateway-create) - Added a new option `--redundancy-group` to specify or create a redundancy group for global transit gateways.

   [**`tg gateway-update`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#gateway-update) - Added a new option `--redundancy-group` to update the redundancy group name for a gateway that is already in a redundancy group.

   New commands:

    * [**`tg redundancy-groups`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#redundancy-groups) - List all redundancy groups in your account.
    * [**`tg redundancy-group`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#redundancy-group) - Retrieves a redundancy group in your account.
    * [**`tg redundancy-group-update`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#redundancy-group-update) - Renames a redundancy group. Use `ibmcloud tg rgu ID --name NEW_NAME` to update the name of an existing redundancy group. The new name cannot already be in use in the account.

## 06 November 2025
{: #cli-nov0725}

VPN gateway connection support

:   You can now create VPN gateway connections to a transit gateway in IBM Cloud using route-based VPNs over redundant GRE tunnels. Attaching a VPN gateway to a transit gateway requires a dynamic VPN connection.

   New command option:

   [**`tg connection-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#connection-create) - Added a new network connection `vpn_gateway` with optional `--cidr` and `--zone` options that defines the IP range used to allocate addresses on the redundant GRE tunnels (default is `100.64.0.0/10`).

   New command:

   [**`tg acc-connections`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli&interface=cli#connections-list-account-connections) - List all account connections on the transit gateway.

## 27 August 2025
{: #cli-august272025}

GRE enhanced route propagation
:    Allows routes to propagate between all GRE tunnels connected to the same transit gateway. This enables data traffic to flow between GRE tunnels that were previously isolated. GRE tunnels connected to networks that couldn’t communicate before can now exchange traffic. For more information, see [GRE enhanced route propagation considerations](/docs/transit-gateway?topic=transit-gateway-helpful-tips#gre-enhanced-route-propagation-considerations).

   New command options:

    [**`tg gateway-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli&interface=ui#gateway-create) and [**`tg gateway-update`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli&interface=ui#gateway-update) - Added a new boolean option `gre_enhanced_route_propagation` to enable or disable this feature. If not specified, the option is `false`.

## 12 June 2024
{: #cli-june1224}

Redundant GRE tunnel connections support
:    To build in redundancy and eliminate the need to schedule an outage when a Transit Gateway router must go down for maintenance, there is a new redundant GRE type, which is essentially a grouping of at least two GRE tunnels that can connect to classic or VPC networks. This connection type allows GRE tunnels to be placed on different devices in the same zone and not flag overlapping routes that are in the redundant GRE's tunnels. For more information, see [Creating a redundant GRE tunnel](/docs/transit-gateway?topic=transit-gateway-redundant-gre-connection&interface=ui).

   New commands:

    * [**`tg connection-rgre-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#connection-create-redundant-gre) - Create a redundant GRE.
    * [**`tg redundant-gre-tunnel-add`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#redundant-gre-tunnel-add) - Add a tunnel to a redundant GRE.
    * [**`tg redundant-gre-tunnel-remove`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#redundant-gre-tunnel-remove) - Remove a tunnel from a redundant GRE.

## 20 May 2024
{: #cli-may2024}

Pagination support
:    To improve performance and reliability, the [**`ibmcloud tg connections`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#list-connections) command has been enhanced to support pagination. With pagination, if you have more connections than the requested `limit` (default: 100, maximum 500) only the number of connections within the size limit are returned, sorted by date with the oldest first.

   To avoid disruption, upgrade your CLI version and update your tooling that uses CLI to handle the pagination. To test that your tooling handles pagination correctly, set the `limit` size on the [**`ibmcloud tg connections`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#list-connections) command. For more information, see [Preparing for connection lists pagination support](/docs/transit-gateway?topic=transit-gateway-notification-tgw-pagination-support-connections-lists).

## 24 June 2023
{: #cli-june2424}

{{site.data.keyword.powerSys_notm}} connections for transit gateways
:    Transit gateways now support {{site.data.keyword.powerSys_notm}} connections. A {{site.data.keyword.powerSys_notm}} connection allows {{site.data.keyword.powerSys_notm}} networks to connect to other networks (for instance, VPC and classic infrastructure) that are connected to the same transit gateway. For details, see [**`ibmcloud tg connection-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli#connection-create).

## 24 April 2023
{: #cli-apr-2423}

Direct Link multi-account support
:    Changed command: You can now create a connection of type `directlink` to pass into the [**`connection-create`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli&interface=ui#connection-create) command and create a direct link from a different account owner. Previously only connections of type `vpc` and `classic` were allowed.

## 30 November 2022
{: #cli-november3022}

Unbound GRE tunnels
:    You can use an unbound Generic Routing Encapsulation (GRE) tunnel connection to connect endpoints, which allows a transit gateway to connect to overlay networks hosted on classic infrastructure resource.

   New [**`tg connection-create-gre`**](/docs/transit-gateway?topic=transit-gateway-transit-gateway-cli&interface=cli#connection-create-gre) command options:

    * `base-network-type` - Network type of the base connection (classic). For use only with the `unbound_gre_tunnel` network type.
    * `network-account-id` - ID of account to connect to a classic connection. For use only with the `classic` type when the account of the connection is different than the gateway's account.
    * `network-type` - Network type of the GRE connection. Values are `gre_tunnel` or `unbound_gre_tunnel`. The default value is `gre_tunnel`.
