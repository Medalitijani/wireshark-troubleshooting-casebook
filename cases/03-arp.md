# Case 3: ARP — resolving a local neighbor's MAC address

## Objective

Show how a host discovers the Layer 2 address for an IPv4 neighbor on its local subnet. The case follows a client resolving its default gateway after the ARP cache is cleared.

## Environment and reproduction

- Client: Windows 11 PC on Wi-Fi.
- Target: default gateway 192.168.1.1.
- Commands:

~~~powershell
arp -d *
ping 192.168.1.1
arp -a
~~~

## Display filter

~~~wireshark
arp && (arp.src.proto_ipv4 == 192.168.1.103 || arp.dst.proto_ipv4 == 192.168.1.103)
~~~

## Capture

![ARP packets](../screenshots/arp-packets.png)

MAC addresses are blurred.

## Request and reply

| Packet | Meaning | Delivery |
|---|---|---|
| ARP request | “Who has 192.168.1.1? Tell 192.168.1.103.” | Broadcast on the local Layer 2 segment |
| ARP reply | “192.168.1.1 is at [router MAC].” | Normally unicast to the requester |

The client then learns the mapping:

![ARP table](../screenshots/arp-table.png)

The gateway entry is shown as dynamic in the saved ARP table. Dynamic entries are learned and expire according to the host's neighbor-cache behavior.

The multicast mapping for 224.0.0.22 relates to the IPv4 multicast address used by IGMPv3. It is not evidence of an ordinary unicast neighbor discovered by the gateway ARP exchange.

## Observations

- The router also sent ARP requests for the client address at intervals in this capture. Periodic neighbor discovery or cache maintenance is plausible, but the capture alone does not prove the router's internal reason.
- Other unanswered ARP requests appear in the wider capture. Their target devices and cause were not investigated.

## Diagnostic decision table

| Evidence | Interpretation | Next check |
|---|---|---|
| Repeated ARP request with no reply | Target did not answer at the capture point | Confirm target is on the same VLAN/subnet, powered on, and reachable |
| ARP table entry is incomplete or absent | Neighbor resolution did not complete | Verify interface, VLAN, subnet mask, and target availability |
| Conflicting replies for one IPv4 address | Possible duplicate address, proxy ARP, redundancy protocol, or spoofing | Compare MAC vendors, switch CAM table, gateway design, and repeated captures |
| Gateway MAC changes unexpectedly | Possible gateway redundancy event, topology change, or spoofing | Verify the expected gateway MAC and network change history |

Two different MAC addresses answering for one IP can indicate a conflict or spoofing, but some networks intentionally use virtual MACs or proxy ARP. Confirm the network design before declaring an attack.

## Troubleshooting workflow

1. Confirm the client address, subnet mask, and default gateway with `ipconfig /all`.
2. Verify the destination belongs to the same local subnet; ARP is not routed across Layer 3 boundaries.
3. Clear the neighbor cache and repeat a controlled ping.
4. Inspect the switch port/VLAN and compare the learned MAC address with the authorized device inventory.
5. Investigate repeated conflicting replies with a focused capture and switch CAM table before changing addressing.

## Evidence status and confidence

The saved capture demonstrates an ARP request/reply for the default gateway and a corresponding dynamic cache entry. The periodic router requests and unanswered background requests are observations only; their causes were not confirmed.

## Privacy

MAC addresses are blurred. Review hostnames, device identifiers, and unrelated broadcast traffic before publishing new captures.
