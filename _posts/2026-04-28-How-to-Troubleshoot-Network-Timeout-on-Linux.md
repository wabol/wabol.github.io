---
title: "How to Troubleshoot Network Timeout on Linux"
date: 2026-04-28 20:38:00 -0700
categories: [Network]
tags: [linux, network, timeout, dns, tcp, tcpdump, firewall, mtu, nat, troubleshooting]
---

When curl times out, check the last few lines of verbose output. If curl is still trying to connect to port 443, I start with the TCP path. If it already sent an HTTP GET and received no reply, I check the proxy and the backend.

## 1. Which operation timed out?

A timeout means the operation did not finish before its deadline. For HTTPS, that can happen during DNS resolution, TCP setup, the TLS handshake or the wait for an HTTP response. An SSH client or a database client can also time out while connecting. Sometimes the client gets a 504 because the load balancer gave up waiting for a backend.

Run the test that matches the failing operation. Substitute your own hostname, IP address and port in the examples.

```bash
dig example.com
curl -v https://example.com
ssh -vvv user@example.com
nc -vz example.com 443
```

If the name lookup fails, start with DNS. If the name resolves but the TCP connection never opens, check the route and the handshake before looking at Nginx or application logs.

## 2. Read the last few lines of curl or SSH output

Save the exact command and the error message. For example, this command gives curl five seconds to establish the connection.

```bash
curl -v --connect-timeout 5 https://example.com
```

In this example, curl has an IP address but cannot establish the TCP connection.

```text
*   Trying 203.0.113.10:443...
* connect to 203.0.113.10 port 443 failed: Connection timed out
```

Compare that with a separate request that had a 30-second timeout.

```text
* Connected to example.com (203.0.113.10) port 443
> GET / HTTP/1.1
...
Operation timed out after 30000 milliseconds with 0 bytes received
```

Here curl connected and sent the HTTP GET. It received no response bytes before the deadline. Check the reverse proxy and the time the backend took to process the request. If curl connects but stops during the TLS handshake, check TLS first.

For SSH, enable verbose output and check where it stops.

```bash
ssh -vvv user@203.0.113.10
```

- If SSH hangs at `Connecting to ... port 22`, check the TCP path.
- If TCP connects and SSH then hangs, check the SSH daemon, authentication and server logs.
- An immediate `Connection refused` usually means nothing is listening on that port or a firewall actively rejected the connection.

## 3. Check DNS on the client

When the client uses a hostname, run the lookup on the machine where the timeout occurs.

```bash
dig example.com
dig example.com A
dig example.com AAAA
getent hosts example.com
nslookup example.com
```

Check whether the name resolves to the address you expect. Compare the IPv4 and IPv6 records with the address the client tried. If you see an old address, check for a cached record and confirm which resolver the client uses.

```bash
cat /etc/resolv.conf
resolvectl status
```

Some clients prefer IPv6 when DNS returns an AAAA record. Test each address family separately.

```bash
curl -4 -v https://example.com
curl -6 -v https://example.com
```

If IPv4 works and IPv6 times out, check the AAAA record, the IPv6 route and the firewall rules for IPv6. The problem could also be on the provider's IPv6 path.

## 4. Check the route and gateway

Once you know which IP address the client tried, check how Linux routes traffic to it.

```bash
ip route get 203.0.113.10
ip route
ip addr
```

On a host with several interfaces or a VPN, I usually start with `ip route get` for the specific destination.

```bash
ip route get 203.0.113.10
```

For example, Linux might return this route.

```text
203.0.113.10 via 192.168.1.1 dev eth0 src 192.168.1.20
```

Linux will send packets through gateway `192.168.1.1` on `eth0` with source address `192.168.1.20`. Check that the gateway and interface match the path you expect. A VPN route can send traffic out through a different interface.

If the route looks right, check reachability.

```bash
ping -c 4 203.0.113.10
traceroute 203.0.113.10
mtr -rw 203.0.113.10
```

Many networks block ICMP. If `ping` gets no reply, test the TCP port directly before deciding the server is unreachable.

## 5. Read the TCP handshake

Test the port from the client.

```bash
nc -vz 203.0.113.10 443
```

While the connection attempt is still waiting, check the TCP state.

```bash
ss -tan
ss -tan state syn-sent
```

Connections that stay in `SYN-SENT` are waiting for a SYN-ACK. Start a packet capture on the client and repeat the connection attempt.

```bash
sudo tcpdump -i any host 203.0.113.10 and port 443
```

### Repeated SYN packets with no reply

```text
client.45678 > server.443: Flags [S]
client.45678 > server.443: Flags [S]
client.45678 > server.443: Flags [S]
```

From the client capture alone, we cannot tell whether the SYN reached the server or the reply got lost on the way back.

Confirm the destination IP and check that the server is up. If you can capture traffic at the server too, look for the same connection there. If the SYN never arrives, check the forward route, inbound firewall rules, security groups and network ACLs. If the server sends a SYN-ACK that the client never sees, follow the return path.

### Completed handshake

```text
client.45678 > server.443: Flags [S]
server.443 > client.45678: Flags [S.]
client.45678 > server.443: Flags [.]
```

The client received the SYN-ACK and sent the final ACK. For an HTTPS timeout, check what happened during TLS and whether the client sent the HTTP request.

### Connection reset

```text
server.443 > client.45678: Flags [R.]
```

The RST shows an active rejection or reset. Check for a closed port or a firewall rule that rejects the connection. On the server, confirm that the service is listening.

## 6. Check firewall rules in both directions

On Linux, check the rules that apply to the host.

```bash
sudo iptables -S
sudo iptables -t nat -S
sudo nft list ruleset
sudo ufw status verbose
```

Look at INPUT for traffic to the host, OUTPUT for traffic from the host and FORWARD for packets the host routes between networks.

In the cloud, check the inbound and outbound security group rules, network ACLs, route tables and NAT gateway. If traffic goes through a load balancer, check its listener and the health of the targets in the target group.

For example, the handshake above starts at client port 45678 and goes to server port 443. The SYN-ACK goes back to port 45678. A stateless network ACL can allow inbound traffic to 443 and still block the reply to the client's ephemeral port.

On a Linux router or VPN gateway, check IP forwarding and the rules that handle traffic between networks.

```bash
sysctl net.ipv4.ip_forward
sudo iptables -S FORWARD
sudo iptables -t nat -S POSTROUTING
```

A missing `FORWARD` rule can block traffic at the gateway. If the return path depends on source NAT, a missing `MASQUERADE` rule can leave the server with no route back to the client.

## 7. Check where the service is listening

On the server, check whether the service is running and which port it uses. For Nginx, the last two commands show the service status and recent logs.

```bash
ss -lntp
sudo lsof -i :443
systemctl status nginx
journalctl -u nginx -n 100 --no-pager
```

Pay attention to the listening address. A service can be running and still be unreachable from another host.

```text
LISTEN 0 511 127.0.0.1:8080
```

The service listens only on `127.0.0.1`. A client on another machine cannot connect to that socket directly. If the client uses IPv4, an IPv6-only listener will also be a problem.

For Docker, check that the container is running and that Docker publishes the port on the host.

```bash
docker ps
docker port <container>
```

For Kubernetes, follow the Ingress rule to the Service and check which pods are behind its endpoints. Verify that the pods are healthy.

```bash
kubectl get svc
kubectl get endpoints
kubectl get pods -o wide
kubectl describe ingress
```

## 8. Check TLS and the backend

Once TCP connects, use curl to see how far the HTTPS request gets. OpenSSL lets you check the TLS handshake with the server name the client uses.

```bash
curl -v https://example.com
openssl s_client -connect example.com:443 -servername example.com
```

If the handshake stalls or fails, check the server name sent through SNI, the validity of the certificate and whether the server sends the complete certificate chain.

An HTTP 504 from a reverse proxy or load balancer means the client reached it. The proxy timed out waiting for an upstream response. Check that it selected the right backend and that the backend is up. Compare its response time with the proxy timeout.

For example, Nginx can have different timeouts for connecting to the upstream, sending the request and reading the response.

```nginx
proxy_connect_timeout 5s;
proxy_send_timeout 30s;
proxy_read_timeout 30s;
```

On a load balancer, check the health of the backend targets and confirm that the health check uses the right path. Compare the backend response time with the load balancer timeout. For long-lived connections, also check the idle timeout.

## 9. Timeouts that depend on packet size or load

### MTU

When SSH connects but a file transfer hangs, check whether the problem depends on packet size. You may also find that a small ping works while HTTPS hangs, or that small requests succeed and large responses stall.

This is common on paths that cross a VPN, tunnel or cloud overlay, especially when the same transfer works outside the VPN. Check the path MTU and compare two packet sizes.

```bash
tracepath 203.0.113.10
ping -M do -s 1472 203.0.113.10
ping -M do -s 1400 203.0.113.10
```

If the smaller packets get through and the larger ones fail, check the MTU along the path and the TCP MSS clamping settings.

### Packet loss

Use `mtr` to check for loss along the path.

```bash
mtr -rw 203.0.113.10
```

Check the interface counters for errors on the Linux host as well.

```bash
ip -s link
ethtool -S eth0
```

When TCP has to retransmit lost data repeatedly, the application may reach its timeout before the transfer finishes.

### NAT and conntrack

If new connections time out intermittently under load, check how many entries Linux is tracking and compare that count with the configured limit.

```bash
sudo conntrack -S
sudo sysctl net.netfilter.nf_conntrack_count
sudo sysctl net.netfilter.nf_conntrack_max
```

A full conntrack table can cause new connections to fail or time out. A NAT gateway can also run out of source ports.

If there is enough capacity, check the return route and any required SNAT or MASQUERADE rules. Check for overlapping CIDR ranges between the two networks as well.

## 10. Production checklist

I usually follow the request in this order.

```text
DNS -> Route -> TCP handshake -> Firewall -> Service listen -> TLS -> Application -> MTU/NAT/loss
```

1. Which command timed out, and what was the last successful step?
2. Did DNS return the expected address?
3. Which IP address and port did the client try?
4. Which route did Linux select?
5. Did the SYN reach the server?
6. Did the SYN-ACK reach the client?
7. Could a firewall, security group or network ACL be blocking either direction?
8. Is the service listening on the right interface and port?
9. Did the TLS handshake finish? Did the application respond?
10. Could an MTU mismatch, packet loss, NAT exhaustion or a load balancer timeout explain the failure?
