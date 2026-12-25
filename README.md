<div align="center">

# Website Won't Load: DNS Fault

**Reading a Wireshark packet capture to work out why customers saw "destination port unreachable" and could not open a website, completed as part of the Google Cybersecurity Professional Certificate**

![Wireshark](https://img.shields.io/badge/Wireshark-Packet_Capture-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-DNS_UDP_53-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-ICMP-E34F26?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Network_Analysis-A22846?style=for-the-badge)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Certificate-34A853?style=for-the-badge&logo=google&logoColor=white)

---

</div>

## The Incident

Customers reported a **"destination port unreachable"** error when trying to visit a website. I ran packet sniffing tests in Wireshark to find out why.

> IP addresses and the domain are anonymised documentation addresses, so nothing traces back to a real environment.

## The Captured Log

```
13:24:32.192571 IP 198.51.100.23.52444 > 192.0.2.44.domain: 35084+ A? facebook-connect.net. (21)
13:24:36.098564 IP 192.0.2.44 > 198.51.100.23: ICMP 192.0.2.44 udp port 53 unreachable length 254
13:26:32.192571 IP 198.51.100.23.52444 > 192.0.2.44.domain: 35084+ A? facebook-connect.net. (21)
13:27:15.934126 IP 192.0.2.44 > 198.51.100.23: ICMP 192.0.2.44 udp port 53 unreachable length 320
13:28:32.192571 IP 198.51.100.23.52444 > 192.0.2.44.domain: 35084+ A? facebook-connect.net. (21)
13:28:50.022967 IP 192.0.2.44 > 198.51.100.23: ICMP 192.0.2.44 udp port 53 unreachable length 150
```

Also saved as [`dns_capture.log`](./dns_capture.log).

---

## Reading the Log

| Part | Example | Meaning |
|---|---|---|
| Timestamp | `13:24:32.192571` | 1:24 p.m. and 32.192571 seconds |
| Source > destination | `198.51.100.23.52444 > 192.0.2.44.domain` | My machine asking the DNS server. On the ICMP reply this is reversed, because the error is sent back |
| Query ID and flags | `35084+` | Matches the request to its reply; `+` means flags are attached |
| Record type | `A?` | A request for an A record, which maps a domain to an IP address |
| Error | `ICMP ... udp port 53 unreachable` | The UDP packet never reached a DNS listener on port 53 |

The same request was retried twice more and hit the identical error each time.

---

## Analysis

UDP carried the DNS query and ICMP carried the error back. Because port 53 is the DNS port, the repeated **"udp port 53 unreachable"** errors isolate the fault to the DNS service itself: the request never reached a working DNS listener.

## Conclusion and Next Steps

The DNS server is most likely not responding, either down after a successful denial of service attack or misconfigured. The next step is to determine whether the server itself is offline or whether traffic to port 53 is being blocked by the firewall.

---

## How This Relates to IT Support

"The website won't load" is an everyday ticket. The method is the one a service desk needs: start from the user's error, test one step at a time, narrow it to a single service, then hand over with the evidence and a clear next check.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/Wireshark-informational?style=flat-square)
![Skill](https://img.shields.io/badge/tcpdump_Log_Reading-informational?style=flat-square)
![Skill](https://img.shields.io/badge/DNS-informational?style=flat-square)
![Skill](https://img.shields.io/badge/UDP_%26_ICMP-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Root_Cause_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Incident_Reporting-informational?style=flat-square)

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
