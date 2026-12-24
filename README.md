# Project Portfolio

Things I've built around a self-hosted home lab, mostly Home Assistant integrations and small
self-hosted apps.

## Home Assistant

| Project | What it does |
|---------|--------------|
| [TrueNAS integration](https://github.com/sjfehlen/Truenas-HA) | Monitor and manage TrueNAS SCALE from Home Assistant, with a sidebar panel for storage, apps and tasks. Builds on [@tomaae](https://github.com/tomaae)'s original integration |
| [Comfort Pilot](https://github.com/sjfehlen/hass-comfort-pilot) | Room-aware, learning control for an ordinary thermostat |
| [Dishwasher Monitor](https://github.com/sjfehlen/hass-dishwasher-monitor) | Turns a smart plug's power reading into cycle phases, a countdown and unload reminders |
| [LinknLink Local](https://github.com/sjfehlen/linknlink-local) | LAN-only control of an IR blaster, with no vendor cloud |
| [Medication Tracker](https://github.com/sjfehlen/hass-medication_tracker) | Medication tracking, reminders and adherence, with a management panel |
| [HearthCycle integration](https://github.com/sjfehlen/hearthcycle-ha) | Sensors and a sidebar panel for HearthCycle (below) |
| [Great Hall Themes](https://github.com/sjfehlen/great-hall-ha-theme) | Four castle-hall dashboard themes, each with light and dark modes |

## Apps and tools

| Project | What it does |
|---------|--------------|
| [HearthCycle](https://github.com/sjfehlen/hearthcycle) | Self-hosted menstrual cycle tracker with a Home Assistant API. Originally forked from Ovumcy (AGPL-3.0) |
| [Proton Drive TrueNAS CLI](https://github.com/sjfehlen/proton-drive-truenas-cli) | Container for scheduled one-way backups to Proton Drive, with a web page to manage jobs |

## Maintained forks

| Project | What I added |
|---------|--------------|
| [Switch Manager](https://github.com/sjfehlen/Home-Assistant-Switch-Manager) | New button and cube blueprints and UI refinements on top of [macpit's project](https://github.com/macpit/Home-Assistant-Switch-Manager) |
| [Simple Wyze Vacuum](https://github.com/sjfehlen/simple-wyze-vac) | Active polling, stale-device cleanup and login rate-limit fixes on top of [romedtino's project](https://github.com/romedtino/simple-wyze-vac) |
| [Battery State Card](https://github.com/sjfehlen/battery-state-card) | A visual editor for [maxwroc's card](https://github.com/maxwroc/battery-state-card) |

## The home lab

```mermaid
flowchart LR
    remote([Remote access]) --> edge[Secure tunnel and VPN]
    edge --> sso[Single sign-on]
    sso --> apps
    subgraph server [Storage server: TrueNAS SCALE]
        apps[Containerized apps]
        ha[Home Assistant VM]
        zfs[(ZFS storage)]
    end
    ha --> devices[Smart home devices]
    zfs --> backup[(Onsite and encrypted offsite backups)]
    monitor[Independent monitoring node] -.-> server
```

| Area | What I run |
|------|------------|
| Storage | TrueNAS SCALE with ZFS snapshots and replication |
| Smart home | Home Assistant, with Matter and Thread devices, MQTT and ESPHome |
| Apps | Media, photos, recipes, budgeting, home inventory and workflow automation (Jellyfin, Immich, Mealie, Actual Budget, Homebox, n8n) |
| Network | Segmented UniFi network with filtered DNS and a failover resolver |
| Identity | Authentik single sign-on |
| Observability | Grafana, Loki, Prometheus and Uptime Kuma |
| Backups | Local snapshots, replication and encrypted cloud copies |

### Principles

- Security and reliability come first
- No inbound web ports; web access goes through a tunnel
- Secrets live in a password manager, never in a repo
- Everything is documented well enough to rebuild from scratch
