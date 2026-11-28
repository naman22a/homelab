# Homelab

Infrastructure-as-Code configuration for a personal homelab running on a single ThinkPad T480. The server is provisioned and managed through Ansible, with all services running as Docker containers and public access provided via Cloudflare Tunnel.

## Architecture

```mermaid
flowchart TD
    subgraph Internet["Internet"]
        User(["Developer / User"])
        GitHub["GitHub<br/>(oj)"]
        DockerHub["Docker Hub"]
        Vercel["Vercel<br/>(Frontend Hosting)"]
    end

    CF["Cloudflare Tunnel<br/>(cloudflared)"]

    subgraph Server["think-server"]
        subgraph OS["Ubuntu Server 26.04"]
            subgraph Docker["Docker Engine / Docker Compose"]
                API["Online Judge API"]
                Worker["Online Judge Worker"]
                PostgreSQL["PostgreSQL"]
                Redis["Redis"]
                Homarr["Homarr<br/>(Dashboard)"]
                Portainer["Portainer<br/>(Docker Management)"]
                Jellyfin["Jellyfin<br/>(Media)"]
                Immich["Immich<br/>(Photos)"]
                UptimeKuma["Uptime Kuma<br/>(Monitoring)"]
            end

            NAS["Samba NAS<br/>(/srv/nas)"]
            Runner["Self-hosted GitHub Actions Runner<br/>(systemd service)"]
            Tailscale["Tailscale<br/>(Private Network / SSH)"]
        end
    end

    %% Public access
    User -->|"HTTPS"| CF
    CF --> API
    CF --> Homarr
    CF --> Jellyfin
    CF --> Immich

    %% Private administration
    User -->|"SSH / VPN"| Tailscale
    Tailscale --> Runner

    %% CI/CD pipeline
    GitHub -->|"Push / PR"| Actions["GitHub Actions"]
    Actions -->|"Run tests"| Actions
    Actions -->|"Build and push image"| DockerHub
    Actions -->|"Deployment workflow"| Runner
    Runner -->|"Pull image and deploy"| Docker
    Docker --> API
    Docker --> Worker

    %% Application dependencies
    API --> PostgreSQL
    API --> Redis
    Worker --> PostgreSQL
    Worker --> Redis
    Worker -->|"Launch execution containers"| Docker

    %% Frontend hosting
    User --> Vercel

    %% Styling
    style CF fill:#f3e5ab,stroke:#e67e22
    style Docker fill:#e8f4f8,stroke:#2980b9,stroke-width:2px
    style Runner fill:#e8f5e9,stroke:#27ae60
    style Tailscale fill:#fff3e0,stroke:#ff9800
    style GitHub fill:#f0f0f0,stroke:#666
    style DockerHub fill:#fafafa,stroke:#555
    style Vercel fill:#fafafa,stroke:#555
```

## Hardware & Server

| Item | Specification |
| --- | --- |
| Hostname | `think-server` |
| Device | ThinkPad T480 |
| OS | Ubuntu Server 26.04 |
| Config Management | Ansible |
| Runtime | Docker Engine + Docker Compose |

![Thinkpad T480](./assets/laptop.jpeg)

The server is intended to be managed entirely through Ansible rather than manual configuration wherever practical.

## Technology Stack

| Category | Technology |
| --- | --- |
| **Configuration Management** | Ansible (with Vault for secrets) |
| **Container Runtime** | Docker Engine, Docker Compose v2 |
| **CI/CD** | GitHub Actions (cloud + self-hosted runner) |
| **Public Access** | Cloudflare Tunnel (cloudflared) |
| **Private Remote Access** | Tailscale (SSH + network extension) |
| **Firewall** | UFW (Uncomplicated Firewall) |
| **Storage / NAS** | Samba (SMB/CIFS) |
| **Docker Management UI** | Portainer CE |
| **Monitoring** | Uptime Kuma |
| **Homelab Dashboard** | Homarr |

## Hosted Services

| Service | Purpose | Access | Type |
| --- | --- | --- | --- |
| **Online Judge** | Competitive programming platform | Cloudflare + LAN | Docker Compose |
| **Homarr** | Homelab dashboard & app shortcuts | LAN / Cloudflare | Docker Compose |
| **Portainer** | Docker container management UI | LAN (port 9443) | Docker Compose |
| **Jellyfin** | Media streaming server | LAN / Cloudflare (8096) | Docker Compose |
| **Immich** | Photo & video backup & management | LAN (2283) | Docker Compose |
| **Uptime Kuma** | Service uptime monitoring | LAN (3001) | Docker Compose |
| **Samba** | Network file sharing (NAS) | LAN | Native system service |
| **Tailscale** | Private SSH & network access | Tailscale network | System service |
| **Cloudflared** | Secure tunnel to public services | Outbound only | System service |
| **GitHub Actions Runner** | Self-hosted CI/CD agent | Outbound (to GitHub) | System service |

> **LAN-only services:** Portainer, Immich, Jellyfin, Uptime Kuma. These are not exposed publicly by default and can be reached from the local network or via Tailscale.

## Repository Structure

```text
.
├── ansible
│   ├── ansible.cfg              # Ansible configuration (inventory + roles path)
│   ├── requirements.yml         # Ansible Galaxy dependencies (community.docker, community.general)
│   ├── .vault_pass              # Vault password file (not committed)
│   ├── inventory
│   │   ├── hosts.ini            # Inventory: think-server
│   │   └── group_vars
│   │       └── all/             # Server variables and secrets (encrypted)
│   ├── playbooks
│   │   └── think-server.yml     # Main provisioning playbook
│   └── roles
│       ├── docker               # Docker Engine installation & daemon configuration
│       ├── tailscale            # Tailscale repository + service setup
│       ├── cloudflared          # Cloudflare Tunnel package + systemd service
│       ├── ufw                  # Firewall rules (SSH, HTTP/HTTPS, LAN, Tailscale)
│       ├── github_runner        # Self-hosted GitHub Actions runner installation
│       ├── samba                # Samba NAS setup with /srv/nas directory tree
│       ├── jellyfin             # Jellyfin Docker Compose deployment
│       ├── immich               # Immich Docker Compose deployment (upstream compose)
│       ├── portainer            # Portainer Docker Compose deployment
│       ├── homarr               # Homarr dashboard Docker Compose deployment
│       └── uptime_kuma          # Uptime Kuma Docker Compose deployment
├── .github
│   └── workflows
│       └── secrets-scan.yml     # GitLeaks secret scanning on push to master
└── assets/
    ├── laptop.jpeg              # Hardware photo
    └── online-judge.png         # Online Judge UI screenshot
```

## Ansible & Infrastructure as Code

The server is provisioned through modular Ansible roles. Each role handles a single service or component and can be run independently.

### Running the playbook

```bash
cd ansible

# Provision the entire server
ansible-playbook playbooks/think-server.yml --vault-password-file .vault_pass

# Run a specific role only
ansible-playbook playbooks/think-server.yml --vault-password-file .vault_pass -t docker

# Dry run to preview changes
ansible-playbook playbooks/think-server.yml --vault-password-file .vault_pass -C
```

### Roles and responsibilities

| Role | Description |
| --- | --- |
| `docker` | Installs Docker CE, containerd, Buildx, and Compose Plugin. Configures journald logging (10 MB, 3 files). Adds users to the `docker` group. |
| `tailscale` | Adds Tailscale APT repository, installs the package, and enables the systemd service. |
| `cloudflared` | Adds Cloudflare APT repository, installs cloudflared, and registers the tunnel using a vault-secured token. |
| `ufw` | Configures firewall rules for SSH, HTTP/HTTPS, LAN CIDR (`192.168.1.0/24`), and Tailscale interface. Defaults: deny incoming, allow outgoing. |
| `github_runner` | Downloads the official GitHub Actions runner, configures it against `naman22a/oj`, and runs it as a systemd service under the current user. |
| `samba` | Installs Samba, creates `/srv/nas` with subdirectories (`media/`, `photos/`, `documents/`, `backups/`), and configures SMB shares. |
| `jellyfin` | Deploys Jellyfin via Docker Compose at `/opt/jellyfin`. Mounts `/srv/nas/media` as read-only media source. Exposes port 8096. |
| `immich` | Downloads the upstream Immich docker-compose.yml, generates a `.env` from vault variables, and starts the compose stack at `/opt/immich`. Postgres data stored at `/opt/immich/postgres`. |
| `portainer` | Deploys Portainer CE via Docker Compose at `/opt/portainer`. Mounts Docker socket and persistent volume. Exposes port 9443 (HTTPS) and optionally edge agent on 8000. |
| `homarr` | Deploys Homarr via Docker Compose at `/opt/homarr`. Mounts Docker socket for container discovery. Exposes port 7575. |
| `uptime_kuma` | Deploys Uptime Kuma v2 via Docker Compose at `/opt/uptime-kuma`. Persistent data at `/opt/uptime-kuma/data`. Exposes port 3001. |

### Secrets management

Sensitive configuration is stored in Ansible Vault and committed encrypted:

- **Vault files:** Encrypted variables under `ansible/inventory/group_vars/all/`
- **Vault password:** Stored in `ansible/.vault_pass` (gitignored, never committed)
- **Docker daemon config:** Log rotation settings via Jinja2 template (`daemon.json.j2`)
- **Immich environment:** Database passwords and upload paths generated from vault at deploy time

## Docker & Docker Compose

All application services are containerized using Docker Compose. Services are deployed through Ansible roles that generate compose files from templates and invoke the `docker_compose_v2` module.

### Common commands (on the server)

```bash
# View running containers
docker ps

# Restart a specific service
docker compose -f /opt/<service>/compose.yml up -d --force-recreate

# View logs
docker compose -f /opt/<service>/compose.yml logs -f

# Update all services to latest images
docker compose -f /opt/portainer/compose.yml pull && docker compose -f /opt/portainer/compose.yml up -d

# Check disk usage
docker system df

# Cleanup unused images
docker image prune -a
```

## Online Judge

The Online Judge is a separate project: [naman22a/oj](https://github.com/naman22a/oj).

It is deployed on this server via the self-hosted GitHub Actions runner, using Docker Compose for orchestration. The platform consists of:

- **API service** (NestJS backend)
- **Background worker** (task processing)
- **PostgreSQL** (database)
- **Redis** (cache & job queue)
- **Docker-based code execution** containers (sandboxed per submission)

The frontend is hosted on Vercel, while the API and execution backend run on `think-server`.

![Online Judge Platform](./assets/online-judge.png)

### Deployment flow

```
Developer → GitHub (push / PR) → GitHub Actions CI → Tests → Build Docker images → Docker Hub → Self-hosted Runner (think-server) → docker compose up -d
```

## CI/CD with GitHub Actions

### Repository workflows

| Workflow | Purpose | Trigger |
| --- | --- | --- |
| `secrets-scan.yml` | GitLeaks secret scanning on repository | Push to `master`, manual dispatch |

### Self-hosted runner

A self-hosted GitHub Actions runner is installed on `think-server` at `/home/naman/actions-runner`. It runs as a systemd service (`github-actions-runner.service`) and targets the `naman22a/oj` repository.

**Labels:** `self-hosted`, `linux`, `x64`, `think-server`

The runner has direct access to Docker on the host, enabling it to build container images and deploy services via `docker compose` without any SSH jump mechanism.

> **Security note:** Because the runner has host-level access to the homelab infrastructure, untrusted or third-party GitHub Actions workflows should not be executed against this runner.

## Networking & Remote Access

| Method | Purpose | Details |
| --- | --- | --- |
| **Cloudflare Tunnel** | Public exposure of services without open firewall ports | cloudflared handles TLS termination; no inbound port forwarding required |
| **Tailscale** | Private SSH and LAN extension | Tailscale network provides secure access regardless of local network configuration |
| **UFW Firewall** | Default-deny inbound, selective allow for HTTP/HTTPS/LAN/Tailscale | Prevents direct public access to non-tunneled services |

Services exposed through the Cloudflare Tunnel include Homarr, Jellyfin, Immich, and the Online Judge API. All other services are LAN-only or accessible via Tailscale.

## Storage & Self-Hosted Applications

### NAS (Samba)

The server serves as a network file system at `/srv/nas` with the following directory structure:

| Path | Purpose |
| --- | --- |
| `/srv/nas/media` | Media library root |
| `/srv/nas/media/movies` | Movies |
| `/srv/nas/media/tv` | TV shows |
| `/srv/nas/media/music` | Music |
| `/srv/nas/photos` | Photo storage (shared with Immich) |
| `/srv/nas/documents` | General documents |
| `/srv/nas/backups` | Backup data |

The Samba share is mounted as `NAS` on the local network. Jellyfin uses this directory as its read-only media source, and Immich uploads directly to `/srv/nas/photos/immich`.

### Docker volumes and persistent storage

| Service | Persistent path |
| --- | --- |
| Portainer | Named volume (`portainer_data`) |
| Immich (Postgres) | `/opt/immich/postgres` |
| Uptime Kuma | `/opt/uptime-kuma/data` |
| Homarr | `/opt/homarr/appdata` |
| Jellyfin | `/opt/jellyfin/config` |

## Setup & Deployment

### Prerequisites

- A machine running Ubuntu Server (tested on 26.04)
- SSH access with a user that has sudo privileges
- Python 3 and pip (for Ansible)
- DNS domain configured on Cloudflare (for tunnel setup)

### Initial server setup

```bash
# Clone this repository onto the server
git clone https://github.com/naman22a/homelab.git ~/homelab
cd ~/homelab/ansible

# Install Ansible dependencies
pip install ansible community.docker community.general

# Create the vault password file (never commit this)
echo 'your-vault-password' > .vault_pass
chmod 600 .vault_pass

# Run the full provisioning playbook
ansible-playbook playbooks/think-server.yml --vault-password-file .vault_pass
```

### Post-provisioning steps

1. **Cloudflare Tunnel:** The tunnel configuration is created automatically by the `cloudflared` role using a vault-secured token. Ensure the DNS records for your services point to the tunnel endpoint.

2. **Tailscale:** Run `tailscale up` manually on first boot to join the Tailscale network, then configure auth keys as needed for other machines.

3. **Portainer:** Navigate to `https://<server-ip>:9443` to initialize Portainer and set the admin password.

4. **Homarr:** Open port 7575 on your local network and configure dashboard widgets and service connections.

5. **Immich:** The Immich setup wizard is accessible at `<server-ip>:2283`. First-time initialization creates the admin user.

6. **Samba:** Add Samba users via the `smbpasswd` command or through Portainer. The share name is `NAS`.

### Adding new services

New Docker-based services can be added by creating a new Ansible role following the existing pattern:

```
roles/<service>/
├── defaults/main.yml    # Variables with sensible defaults
├── tasks/
│   └── main.yml         # Orchestrate install + deploy steps
├── templates/           # Jinja2 compose configs
└── handlers/main.yml    # Service restarts
```

Then add the role to `playbooks/think-server.yml` under the `roles:` section.

## Design Goals

This homelab is a hands-on infrastructure project focused on learning and demonstrating practical DevOps skills:

- **Linux server administration** — user management, networking, firewalling, service configuration
- **Infrastructure as Code with Ansible** — idempotent provisioning through modular roles and templated configs
- **Docker & Docker Compose** — container lifecycle management for all application workloads
- **Self-hosted CI/CD** — GitHub Actions with a self-hosted runner on bare metal
- **Secure remote access** — Cloudflare Tunnel eliminates the need for firewall port forwarding; Tailscale provides encrypted mesh networking
- **Secrets management** — Ansible Vault protects all credentials and tokens at rest
- **Self-hosted applications** — personal tools (media, photos, monitoring, dashboards) run on owned hardware

This is not a production-grade multi-node cluster. It's a single-machine homelab designed to keep infrastructure skills sharp while running real, useful services on inexpensive hardware — all reproducible through code.
