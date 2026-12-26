# Subnetting by Hand and End-to-End HTTPS Packet Trace (`ip`, `ss`, `dig`, `tcpdump`, `curl -v`)

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
Diagnosing network latency, DNS resolution failures, or TLS/HTTP connection drops requires knowing how to calculate IPv4 subnet boundaries manually and trace a single request across DNS, TCP, TLS, and HTTP on the wire.

## Diagnosis
* **Subnetting (`192.168.10.0/26`):** A `/26` prefix locks 26 network bits and leaves `32 - 26 = 6` host bits (`2^6 = 64` total addresses, subnet mask `255.255.255.192`):
  * **Network Address:** `192.168.10.0`
  * **First Usable Host:** `192.168.10.1`
  * **Last Usable Host:** `192.168.10.62`
  * **Broadcast Address:** `192.168.10.63` (`62` usable hosts)
* **Interface & Socket Inspection:** `ip -br a` identified active interface `ens160` (`172.16.101.130/24`), while `ss -tulnp` confirmed active listening sockets prior to initiating outbound traffic.
* **Wire-Level Packet Trace:** Capturing `port 53 or port 80 or port 443` on `ens160` with `tcpdump -nn` while executing `curl -4 -v https://example.com` exposed every layer of the connection lifecycle:
  1. **DNS (UDP `53`):** Query `A? example.com.` to `172.16.101.2:53` resolved to `172.66.147.243`.
  2. **TCP 3-Way Handshake (TCP `443`):** `Flags [S]` (SYN) → `Flags [S.]` (SYN-ACK) → `Flags [.]` (ACK).
  3. **TLS Handshake:** Encrypted `Flags [P.]` exchange (`length 1559` ClientHello followed by multi-segment ServerHello & certificate chain).
  4. **HTTP & Teardown:** Encrypted `GET /` and `200 OK` application data (`Flags [P.]`), followed by graceful `Flags [F.]` / `Flags [FP.]` FIN teardown.

## Fix
1. **Verified Local Network Stack:** Inspected interface addresses (`ip -br a`), routing table (`ip route`), and active sockets (`ss -tulnp`).
2. **Captured Live Traffic (`tcpdump`):** Recorded full packet frames (`-s 0`) without name resolution (`-nn`) on `ens160` to `/tmp/http-trace.pcap`.
3. **Executed Verbose Request (`curl -4 -v`):** Triggered an isolated IPv4 HTTPS request to `https://example.com` and correlated timestamps with `tcpdump -nn -r /tmp/http-trace.pcap`.

![tcpdump packet trace showing DNS, TCP 3-way handshake, TLS, and HTTP teardown](../assets/01-linux/packet-trace.png)

## Prevention
* **Pass `-nn` to `tcpdump` during troubleshooting:** Disabling DNS and port-name lookups prevents `tcpdump` from generating extra DNS traffic that pollutes captures and slows down output.
* **Specify the interface name (`-i ens160`), not the IP address:** `tcpdump -i` binds to the network device name reported by `ip -br a`.
* **Verify subnet boundaries before assigning static IPs:** Never assign the first (Network) or last (Broadcast) address of a CIDR block to a host interface.

## Commands
```bash
# 1. Inspect interfaces, routes, and active sockets
ip -br a
ip route show
ss -tulnp

# 2. Verify DNS resolution
dig +short example.com A

# 3. Capture DNS and HTTP/HTTPS packets to a pcap file
sudo tcpdump -i ens160 -nn -s 0 'port 53 or port 80 or port 443' -w /tmp/http-trace.pcap

# 4. Trigger verbose IPv4 HTTPS request (in second terminal)
curl -4 -v https://example.com -o /dev/null

# 5. Read and analyze the captured packets
tcpdump -nn -r /tmp/http-trace.pcap
```
