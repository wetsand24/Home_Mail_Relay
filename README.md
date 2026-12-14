# Home mail server with port 25 blocked

These are the files from my video on running a mailcow server at home when the internet provider blocks port 25. A small VPS takes the mail in and sends it out, and a WireGuard tunnel carries it between the VPS and my house. The VPS stores nothing, so all the mail stays on the home server.

Video: https://youtu.be/AH_m8QoVKyI

## Check your own port 25 first

Run this on your home server. If it times out, your provider blocks port 25.

```
nc -4 -vz -w 10 gmail-smtp-in.l.google.com 25
```

## The two WireGuard configs

- `vps/wg0.conf` goes in `/etc/wireguard/` on the VPS.
- `home/wg0.conf` goes in `/etc/wireguard/` on the home server.

Replace `HOME_PUBLIC_KEY`, `VPS_PUBLIC_KEY` and `YOUR_VPS_IP` with your own values. The keys are made on each machine with:

```
cd /etc/wireguard
umask 077
wg genkey | tee vps.key | wg pubkey > vps.pub
```

On the home server I use `home.key` and `home.pub` instead. The private keys are loaded by the `PostUp = wg set` line, so they never have to be pasted into the config.

`enp1s0` is the network card name on my VPS. Check yours with `ip -br addr` and change it in every line where it appears.

On the VPS I also turned on IP forwarding and opened the WireGuard port:

```
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-wireguard.conf
sysctl -p /etc/sysctl.d/99-wireguard.conf
ufw allow 51820/udp
systemctl enable --now wg-quick@wg0
```

Then the same `systemctl enable --now wg-quick@wg0` on the home server. You don't need to open anything on your home router, because the home server always calls out to the VPS.

## DNS records

My domain is itera.ca and the mail server is mail3.itera.ca. On Cloudflare every one of these is set to DNS only (grey cloud).

| Type | Name | Value |
|---|---|---|
| A | mail3 | your VPS address |
| CNAME | autodiscover | mail3.itera.ca |
| CNAME | autoconfig | mail3.itera.ca |
| MX | @ | mail3.itera.ca, priority 10 |
| TXT | @ | `v=spf1 mx a -all` |
| TXT | dkim._domainkey | the full DKIM value from mailcow's DNS page |
| TXT | _dmarc | `v=DMARC1; p=reject` |

If you are new to this, start DMARC with `p=none` and switch to `reject` once your mail is passing. A domain can only have one SPF record, so edit yours if you already have one.

Reverse DNS is set at the VPS company, not in Cloudflare. In Vultr it is under the server's Settings, IPv4, and it should be the same name as the A record, mail3.itera.ca in my case.

## Sending to Outlook or Hotmail

Microsoft often refuses mail from a new VPS address at first. If your mail to them bounces, their sender form is here: https://olcsupport.office.com/
