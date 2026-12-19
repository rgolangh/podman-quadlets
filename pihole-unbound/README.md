# Pi-hole + Unbound (DNS-over-TLS)

Pi-hole on the host network, forwarding only to a local Unbound that sends
every query over DNS-over-TLS to Cloudflare for Families (1.1.1.3). Built for
a dedicated box such as a Raspberry Pi; use [`../pihole`](../pihole) instead
if the host already runs a DNS server on port 53.

| Unit | Listens on | Notes |
|------|-----------|-------|
| `pihole.container` | `:53` tcp/udp, `:8443` HTTPS UI | upstream `127.0.0.1#5335` |
| `unbound.container` | `127.0.0.1:5335` | DoT to `family.cloudflare-dns.com` |

## Install (rootful)

```console
sudo install -D -m 0644 unbound.conf /etc/containers/unbound/unbound.conf
printf '%s' 'a-long-random-password' | sudo podman secret create pihole_webpasswd -
sudo cp pihole.container pihole.volume unbound.container /etc/containers/systemd/
sudo systemctl daemon-reload
sudo systemctl start unbound pihole
dig @127.0.0.1 example.com
```

Site-specific settings (timezone, local DNS records, image tag) belong in a
drop-in such as `/etc/containers/systemd/pihole.container.d/50-site.conf`,
so this file can stay generic.

Port 53 and 8443 are open on every interface: restrict them with the host
firewall to your LAN and VPN.
