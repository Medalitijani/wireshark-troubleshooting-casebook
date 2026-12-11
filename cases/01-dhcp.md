# Case 1: DHCP — how a PC obtains an IPv4 lease

## Objective

Document a normal DHCPv4 DORA exchange (Discover, Offer, Request, ACK) and identify which stage to inspect when a client does not obtain the expected lease. This capture is a healthy reference exchange, not a reproduction of a DHCP outage.

## Environment and reproduction

- Client: Windows 11 PC on Wi-Fi.
- DHCP server/default gateway: home router at 192.168.1.1.
- Commands: `ipconfig /release`, then `ipconfig /renew`.
- Wireshark display filter: `dhcp`.
- Transaction filter: `dhcp.id == 0x5c402813`.

## Capture evidence

![DHCP packets](../screenshots/dhcp-packets.png)

| DORA stage | Observed sender | Interpretation |
|---|---|---|
| Discover | Client broadcast from 0.0.0.0 | Client searches for a DHCP server. |
| Offer | Router 192.168.1.1 | Server proposes an address and configuration. |
| Request | Client broadcast | Client requests the offered lease. |
| ACK | Router 192.168.1.1 | Server confirms the lease. |

All four packets share transaction ID 0x5c402813 in the saved capture. The transaction ID and frame values are capture-specific.

## Offer details

![DHCP Offer details](../screenshots/dhcp-offer-details.png)

| Option | Value in the saved capture |
|---|---|
| Offered address | 192.168.1.103 |
| Subnet mask | 255.255.255.0 |
| Router | 192.168.1.1 |
| DNS server | 192.168.1.1 |
| Lease time | 86400 seconds (1 day) |
| Broadcast flag | Set |

## Observations

- Discover-to-Offer was approximately 0.3 seconds; the ACK arrived approximately 3.5 seconds after Discover in this capture.
- The client transmitted Request more than once before the ACK. The capture does not establish why. Wi-Fi reconnection after the release is a possible explanation, not a confirmed cause.
- A later unicast Request/ACK pair shows renewal behavior. A normal renewal does not necessarily repeat the initial four-message DORA sequence.

These timings and packet counts describe this saved trace only; record fresh values from a new capture.

## Diagnostic decision table

| Evidence | What it suggests | What to verify next |
|---|---|---|
| Discover with no Offer | No Offer was observed by this client | Capture point, VLAN/relay, DHCP service, scope availability, and filtering |
| Offer with no Request | Client did not visibly proceed with that offer | Whether the Offer reached the client and whether another server/offer was selected |
| Request with no ACK | Lease was not visibly acknowledged | Server logs, requested address, scope, relay, and address-conflict handling |
| Offers from unexpected servers | Possible unintended DHCP server | Identify server MAC/IP and confirm whether it is authorized |
| Client has 169.254.0.0/16 address | Windows has an IPv4 link-local address | Confirm DHCP exchange and local network configuration; this alone does not identify the cause |

A missing packet in one capture does not prove that a cable, server, or VLAN is faulty. Capture placement, packet loss, filtering, and timing can affect what is observed.

## Troubleshooting workflow

1. Confirm the active interface and link state.
2. Run `ipconfig /all` and record the address, mask, gateway, and DHCP server.
3. Capture a fresh renewal and follow the transaction ID through DORA.
4. Check the DHCP scope and service on the authorized server.
5. In a VLAN environment, verify the client VLAN and DHCP relay/helper configuration.
6. Avoid changing scope or relay settings until the missing stage has been confirmed.

## Evidence status and confidence

The screenshots and packet details document the original lab capture. The trace demonstrates a successful DHCPv4 lease exchange. It does not demonstrate a reproduced DHCP failure or prove the root cause of a hypothetical missing packet.

## Privacy

MAC addresses are blurred in screenshots. Review hostnames, client identifiers, and unrelated traffic before publishing new captures.
