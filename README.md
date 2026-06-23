\# homelab



Personal Proxmox-based homelab running on a Beelink ME Pro N95 (mini-PC, 12GB RAM). What started as a media server has grown into a multi-VM/LXC environment with monitoring, network services, and structured backups. I use it daily for personal services and as a hands-on learning environment for infrastructure work.



\## Stack overview



```

Beelink ME Pro N95 — Proxmox VE

├── VM "servarr" (Ubuntu 24.04) — Docker host for personal services

│   ├── Media library: Jellyfin, Beets (music tagging + ReplayGain)

│   ├── Photos: Immich

│   ├── Documents: Paperless-NGX (OCR + indexed PDF archive)

│   ├── Bookmarks/notes: Karakeep, Memos

│   ├── Recipes: Mealie

│   └── Dashboards: Homepage, Glance

│

├── LXC "media" (Ubuntu 22.04) — Samba file server

│   └── Shares /data from the ZFS mirror to clients on the LAN

│

├── LXC "monitoring" (Ubuntu 22.04)

│   ├── Prometheus (30-day retention)

│   ├── Grafana

│   ├── cAdvisor (per-container metrics)

│   ├── node-exporter

│   └── Uptime Kuma (service health checks)

│

├── LXC "adguard" (Debian 12)

│   └── AdGuard Home — network-wide DNS + ad blocking

│

├── ZFS mirror — bulk storage (2x 4TB)

├── ZFS mirror — Flash Pool 2x NVMe

├── External USB drive — rotational backups

└── CyberPower UPS — power protection with automated shutdown via NUT

```



Remote access goes through Tailscale (a mesh VPN that connects my devices privately) using Tailscale Serve for HTTPS access to internal services. No port forwarding, no public DNS records.



\## What I've worked through



A few episodes that taught me the most:



\### Tracking down a recurring host crash



The Beelink was crashing every few days, usually during heavier activity like streaming. My first guess was power events, so I added a UPS with graceful-shutdown via NUT. Crashes continued.



Pulled the kernel logs from the previous boot. The stack trace pointed at memory reclaim — the kernel trying to free RAM and failing fast enough to hang the system. I added up the memory I'd allocated:



\- VM: 8GB

\- LXCs: 2GB + 2GB

\- ZFS ARC + Proxmox overhead: \~1.7GB

\- Total committed: \~13.7GB against 11GB of physical RAM



Linux memory overcommit allowed this most of the time, but when everything was actually active at once, it failed.



Fix was right-sizing the VM to its actual peak usage (8GB → 6GB) and trimming the monitoring LXC (2GB → 1GB). Crashes stopped.



Key thing I took away: \*\*VM RAM allocation is a reservation, not opportunistic usage.\*\* A VM allocated 8GB holds 8GB even if processes inside use less.



\### cAdvisor pegging a CPU core



After setting up monitoring, a CPU on the Docker host was constantly at 100%. cAdvisor was running filesystem scans across every container on every scrape, which couldn't finish in time.



Reading cAdvisor's docs and config options led me to:

```yaml

command:

&#x20; - --disable\_metrics=disk,diskIO,referenced\_memory,udp,advtcp,tcp,sched,process

&#x20; - --docker\_only=true

&#x20; - --housekeeping\_interval=30s

```



That stopped the disk scans (I get host-level disk metrics from node-exporter anyway). CPU dropped to under 1%.



\### Moving DNS to its own container



I had Pi-hole running on the Docker VM, but that meant if the VM crashed, the whole house lost DNS. Migrated to AdGuard Home in a dedicated LXC. Now DNS survives VM problems, and the architectural separation makes troubleshooting easier.



Gotcha I hit during a similar migration: Docker pull failed inside the LXC because the system DNS pointed at an IPv6 address (from Tailscale) but the LXC had no IPv6 networking set during set up. Fix was setting explicit IPv4 DNS in the LXC's Proxmox config.



\### Drive health monitoring



Added `smartctl\_exporter` to the Proxmox host (needs root for SMART access) feeding into Prometheus. Recorded baseline values so future degradation is visible. My current drives are showing 0 reallocated sectors and 0 pending sectors at \~600 hours powered-on — healthy.



\## Things I've gotten hands-on with



\- \*\*Linux\*\* — daily CLI work across 4 hosts; comfortable reading logs, managing systemd services, navigating filesystems

\- \*\*Proxmox / virtualization\*\* — running VMs and LXCs (privileged and unprivileged), resource sizing, basic networking

\- \*\*Docker / Compose\*\* — orchestrating \~20 personal services across multiple stacks with compose files

\- \*\*ZFS\*\* — set up mirror pools, configured snapshots and quotas, learned to read pool status

\- \*\*Monitoring\*\* — Prometheus scrape configs, Grafana dashboards, multiple exporters (node, cAdvisor, smartctl)

\- \*\*DNS\*\* — operating AdGuard Home for network-wide ad blocking and resolution

\- \*\*Tailscale\*\* — mesh VPN for remote access; using Tailscale Serve to expose internal services with HTTPS

\- \*\*Backups\*\* — ZFS snapshots, external drive rotation, layered approach

\- \*\*Documentation\*\* — keeping operational notes that I actually use (incident log, project tracker, service reference)



\## What's next



\- Setting up Alertmanager so I get notified about actual issues (drive degradation, services down) rather than checking dashboards manually

\- A secondary Proxmox node eventually, for ZFS replication / actual offsite backup (with a third device acting as a QDevice to keep quorum alive if either node goes down)



\## Why I'm sharing this



I have a library science MS and I'm interested in library systems and DevOps work. I wanted hands-on Linux experience and a real system to maintain, not another tutorial project or made-up app problem. The homelab gives me both, plus the practice of keeping something running over time.

