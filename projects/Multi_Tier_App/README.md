# Multi-Tier Application (Vprofile)

One application, deployed two ways: first built by hand on local VMs to
understand every moving part, then lifted and shifted to AWS.

> Based on the open-source
> [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project)
> (branch `local`). The application source and Vagrantfile are theirs; the
> notes, explanations, and troubleshooting here are mine.

## The application stack

| Tier | Software | Role |
|---|---|---|
| Web | Nginx | Reverse proxy to the app |
| Application | Tomcat 10 (Java 17) | Runs the Vprofile WAR |
| Database | MySQL / MariaDB | Stores application data |
| Cache | Memcached | Database caching |
| Queue | RabbitMQ | Message broker |

## Two deployments, compared

| | [Local (Vagrant)](local-vagrant/README.md) | [AWS lift and shift](aws-lift-and-shift/README.md) |
|---|---|---|
| Where it runs | 5 VirtualBox VMs on my laptop | EC2 instances |
| Entry point | Nginx on `web01` | Application Load Balancer |
| HTTPS | No | Yes (ACM certificate) |
| App tier | 1 Tomcat VM | Tomcat in an Auto Scaling group |
| Internal DNS | `/etc/hosts` (vagrant-hostmanager) | Route 53 private hosted zone |
| Artifact | Built on the app VM | Built locally, stored in S3 |
| Network rules | `firewalld` per VM | Security groups per tier |
| Purpose | Learn each service by installing it manually | See how the same workload maps onto cloud services |

## Result

The AWS version serving the app over HTTPS on a custom domain:

![Login page](aws-lift-and-shift/screenshots/login-page.png)

![Welcome page after login](aws-lift-and-shift/screenshots/welcome-page.png)

## Contents

**Local setup (Vagrant)**
- [local-vagrant/README.md](local-vagrant/README.md): architecture, prerequisites, setup order
- [local-vagrant/setup-steps.md](local-vagrant/setup-steps.md): step-by-step manual setup of all five tiers
- [local-vagrant/troubleshooting.md](local-vagrant/troubleshooting.md): real issues I hit (502 Bad Gateway, connection refused, RabbitMQ firewall) and the debugging pattern
- [local-vagrant/lessons-learned.md](local-vagrant/lessons-learned.md): takeaways and what I'd improve

**AWS lift and shift**
- [aws-lift-and-shift/README.md](aws-lift-and-shift/README.md): architecture, service mapping, security groups, artifact flow

## Notes on scope

- Elasticsearch appears in the original service list but is not provisioned in either deployment.
- Passwords in the local setup are throwaway lab values. Never reuse them.
