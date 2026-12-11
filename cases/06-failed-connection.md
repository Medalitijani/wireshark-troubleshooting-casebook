# Case 6: TCP connection actively refused

## Objective

Distinguish an actively rejected TCP connection from a silent timeout by examining the response to a connection attempt on TCP port 81.

## Environment and reproduction

- Host: Windows 11 PC on Wi-Fi.
- Destination: 192.168.1.1, TCP port 81.
- Command: \`curl --connect-timeout 10 http://192.168.1.1:81\`.
- Wireshark display filter: \`tcp.port == 81\`.

The original curl output reported that it could not connect to the server.

![Failed TCP Connection](../screenshots/failed-tcp.png)

## Packet observations

| Original frame(s) | Flags | Meaning |
|---|---|---|
| 944 | SYN | Client requests a TCP connection to port 81. |
| 946 | RST, ACK | Destination actively resets the connection attempt. |
| 949, 953, 957, 962 | SYN | Client makes additional connection attempts. |
| 950, 954, 958, 963 | RST, ACK | Destination continues to reset those attempts. |

Frame numbers and ports are capture-specific and should not be reused as universal examples.

## Interpretation

The observed RST, ACK responses indicate an active TCP reset. This behavior is consistent with a closed or non-listening port, or a firewall/device configured to reject the connection. The packet capture alone cannot distinguish those causes.

This differs from a silent timeout, where the client retransmits SYN packets but no response is observed before the timeout.

## Diagnostic comparison

| Capture behavior | What it supports | What it does not prove |
|---|---|---|
| SYN followed by RST, ACK | Active rejection/reset | Whether the port is closed or a firewall rejected it |
| Repeated SYN with no response | No response observed | Whether the cause is filtering, loss, routing, or an offline host |
| SYN, SYN-ACK, ACK | TCP handshake completed | Application or TLS success |

## Next diagnostic actions

1. Confirm the destination IP and port are correct.
2. Check on the destination device whether a service is listening on TCP port 81.
3. Review the destination firewall policy and any intermediate network security device.
4. Test a known listening port on the same destination as a comparison.
5. Correlate the packet trace with the destination service and firewall logs, if authorized and available.

Do not disable firewall rules simply to make the test pass; identify the intended service and access policy first.

## Evidence status

The packet sequence and endpoint values above describe the existing capture. Re-run the test before recording new frame numbers or claiming that a specific service or firewall rule caused the reset.

## Privacy

Publish only the relevant filtered traffic. Sanitize addresses, hostnames, MAC addresses, and unrelated packet details.
