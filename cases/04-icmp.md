# Case 4: ICMP echo diagnostics

## Objective

Use an ICMP echo test and a focused packet capture to determine whether the local PC receives an echo reply from its default gateway. A successful ping proves only that this IP path and ICMP exchange worked at the time of the test; it does not prove that DNS, TCP services, or internet access are healthy.

## Environment and reproduction

- Host: Windows 11 PC on Wi-Fi.
- Destination: default gateway, 192.168.1.1.
- Command: \`ping 192.168.1.1\`.
- Wireshark display filter: \`icmp && ip.addr == 192.168.1.1\`.

![ICMP Ping Capture](../screenshots/icmp-ping.png)

## Protocol evidence

| Observed packet | Interpretation |
|---|---|
| ICMP Echo Request | The PC sends an echo probe to the gateway. |
| ICMP Echo Reply | The gateway returns a matching reply. |
| ICMP Destination Unreachable | A device reports that the destination or route cannot be reached. |

The capture documents Echo Requests and Echo Replies for the test. Record the actual packet count and round-trip times from a fresh run rather than assuming they are constant.

## Interpretation and limits

- Echo replies confirm gateway reachability using ICMP at the time of capture.
- Missing replies do not, by themselves, prove the gateway is down; ICMP may be filtered or rate-limited.
- High round-trip time or loss should be compared with repeated tests and another destination before attributing the cause to Wi-Fi, congestion, or the gateway.
- A successful gateway ping does not test DNS resolution or application-layer service availability.

## Next diagnostic actions

1. Run \`ipconfig /all\` and confirm the active interface, address, mask, and default gateway.
2. Repeat the ping with a recorded packet count and compare sent, received, and lost packets.
3. Test a known external IP separately, then test a hostname to isolate routing from DNS.
4. If only one destination fails, inspect its local firewall and ICMP policy before changing network configuration.

## Evidence status

The existing screenshot and notes document the original lab observation. Re-run the commands before adding new timing, loss, or resolution claims.

## Privacy

Review screenshots for public IP addresses, hostnames, MAC addresses, and unrelated traffic before publishing.
