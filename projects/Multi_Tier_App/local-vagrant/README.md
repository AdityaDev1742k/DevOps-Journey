# Local Setup (Vagrant): Manual Provisioning

A hands-on project where I manually provision a full multi-tier web
application stack across five Vagrant/VirtualBox VMs: no scripts, no
automation, every service installed and configured by hand. The point is
to understand what each tier does and how they connect *before* automating
any of it.

> Based on the open-source
> [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project)
> (branch `local`). The application source and Vagrantfile are theirs; the
> notes, explanations, and troubleshooting in this folder are mine.

## Architecture

```mermaid
flowchart LR
    U[User / Browser] --> N[web01<br/>Nginx<br/>reverse proxy :80]
    N --> T[app01<br/>Tomcat :8080<br/>vprofile WAR]
    T --> M[db01<br/>MariaDB :3306]
    T --> C[mc01<br/>Memcached :11211]
    T --> R[rmq01<br/>RabbitMQ :5672]
```

| VM | Service | Role | Port | OS family |
|---|---|---|---|---|
| `db01` | MariaDB (MySQL) | SQL database | 3306 | RHEL-based (`dnf`) |
| `mc01` | Memcached | DB caching | 11211 | RHEL-based (`dnf`) |
| `rmq01` | RabbitMQ | Message broker / queue | 5672 | RHEL-based (`dnf`) |
| `app01` | Tomcat 10 + Java 17 | Application server | 8080 | RHEL-based (`dnf`) |
| `web01` | Nginx | Web tier / reverse proxy | 80 | Ubuntu (`apt`) |

## Prerequisites

- Oracle VM VirtualBox
- Vagrant
- Vagrant plugin: `vagrant plugin install vagrant-hostmanager`
  (keeps hostnames and `/etc/hosts` entries in sync across all VMs, which is
  why the services can reach each other by name, e.g. `db01`)
- Git Bash (or any equivalent terminal)
- Roughly 4 GB of free RAM for five VMs (check the Vagrantfile for exact sizing)

## Setup order matters

```
MySQL  →  Memcache  →  RabbitMQ  →  Tomcat  →  Nginx
(data)    (cache)      (queue)      (app)       (web)
```

Each layer depends on the ones before it. Tomcat's build and startup expect
the database, cache, and broker to already be reachable, and Nginx only has
something to proxy to once Tomcat is up. Provisioning backend-first avoids
chasing confusing errors.

## Quick start

```bash
git clone -b local https://github.com/hkhcoder/vprofile-project.git
cd vprofile-project/vagrant/Manual_provisioning
vagrant up        # if it stops midway, just run it again
vagrant status    # all five VMs should be "running"
```

Then follow [setup-steps.md](setup-steps.md) service by service.

## Contents

- [setup-steps.md](setup-steps.md): the full manual setup, with what each command does and how to verify each tier
- [troubleshooting.md](troubleshooting.md): common failures and how to diagnose them
- [lessons-learned.md](lessons-learned.md): what this project taught me and what I'd improve

## Notes on scope

- Elasticsearch appears in the original service list but is **not**
  provisioned in this manual setup.
- Passwords here (`admin123`, `test/test`) are throwaway lab values for a
  local, isolated environment. Never reuse them anywhere real.
