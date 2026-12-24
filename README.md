# Project Portfolio

Home Assistant integrations and self-hosted tools, built to solve real problems in my own home lab.

**Focus:** smart home integration · self-hosting · infrastructure and backups · local control over cloud dependence

**Works with:** Python · JavaScript · TypeScript · Docker · Home Assistant · TrueNAS SCALE

[Featured](#featured-projects) · [More projects](#more-projects) · [Forks and contributions](#maintained-forks) · [Home lab](#the-home-lab) · [Wiki](https://github.com/sjfehlen/portfolio/wiki)

## Featured projects

### [TrueNAS integration for Home Assistant](https://github.com/sjfehlen/Truenas-HA)

Brings TrueNAS SCALE monitoring and management into Home Assistant. Builds on
[@tomaae](https://github.com/tomaae)'s original integration.

- Updated for the TrueNAS SCALE 25.10 API
- Sidebar panel covering pools, datasets, disk health, apps and scheduled tasks
- Surfaces problems such as failed jobs and failing disks in one place

![TrueNAS panel overview](images/truenas.png)

### [Comfort Pilot](https://github.com/sjfehlen/hass-comfort-pilot)

Room-aware, learning control for an ordinary thermostat.

- Averages the rooms you choose, weighted by time of day
- Learns preferred temperatures from manual changes and "too hot / too cold" feedback
- Presents the whole house as a single thermostat

![Comfort Pilot panel](images/comfort-pilot.png)

### [HearthCycle](https://github.com/sjfehlen/hearthcycle)

A self-hosted menstrual cycle tracker, so health data stays on your own server. Originally forked
from Ovumcy (AGPL-3.0).

- API keys and a companion [Home Assistant integration](https://github.com/sjfehlen/hearthcycle-ha)
- Sensors and a sidebar panel for cycle day, phase and predictions

![HearthCycle calendar with sample data](images/hearthcycle.png)

### [Great Hall Themes](https://github.com/sjfehlen/great-hall-ha-theme)

Four castle-hall themes for Home Assistant, each with light and dark modes.

![Great Hall theme, dark mode](images/great-hall.png)

## More projects

| Project | What it does |
|---------|--------------|
| [Dishwasher Monitor](https://github.com/sjfehlen/hass-dishwasher-monitor) | Turns a smart plug's power reading into cycle phases, time remaining and unload reminders |
| [LinknLink Local](https://github.com/sjfehlen/linknlink-local) | LAN-only control of an IR blaster through Home Assistant's native infrared platform |
| [Medication Tracker](https://github.com/sjfehlen/hass-medication_tracker) | Medication schedules, reminders and dose history, with a web panel and calendar |
| [Proton Drive TrueNAS CLI](https://github.com/sjfehlen/proton-drive-truenas-cli) | Scheduled, resumable one-way backups to Proton Drive, managed from a web page (v0) |

## Maintained forks

| Project | What I added |
|---------|--------------|
| [Switch Manager](https://github.com/sjfehlen/Home-Assistant-Switch-Manager) | New button and cube blueprints and UI refinements on top of [macpit's project](https://github.com/macpit/Home-Assistant-Switch-Manager) |

## Upstream contributions

| Project | What I contributed |
|---------|--------------------|
| [Simple Wyze Vacuum](https://github.com/romedtino/simple-wyze-vac) | Faster polling while cleaning and stale-device cleanup, [merged](https://github.com/romedtino/simple-wyze-vac/pull/115) into the upcoming 2.0 release |

## The home lab

For more detail, see the [home lab wiki page](https://github.com/sjfehlen/portfolio/wiki).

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
