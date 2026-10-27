# AWS Lift and Shift

The same Vprofile application from the [local Vagrant setup](../local-vagrant/README.md),
moved to AWS with **no code changes**. "Lift and shift" (rehosting) means
moving a workload to the cloud as-is: the same tiers and the same software,
now running on EC2 and fronted by AWS networking services instead of Vagrant
VMs and Nginx.

## Architecture

```mermaid
flowchart LR
    U[Users] -->|HTTPS| GD[GoDaddy DNS<br/>URL → ELB endpoint]
    GD --> ALB[Application Load Balancer<br/>ACM certificate · own SG]
    ALB -->|HTTP 8080| ASG
    subgraph ASG[Auto Scaling Group · app SG]
        T1[Tomcat EC2]
        T2[Tomcat EC2]
    end
    S3[(S3 bucket<br/>WAR artifact)] -.-> ASG
    R53[Route 53<br/>private hosted zone<br/>db01 · mc01 · rmq01] -.-> ASG
    ASG --> DB[(MySQL EC2)]
    ASG --> MC[Memcached EC2]
    ASG --> MQ[RabbitMQ EC2]
    subgraph BE[Backend SG]
        DB
        MC
        MQ
    end
```

![Architecture reference diagram](screenshots/architecture-diagram.png)

## What replaced what

| Role | Local (Vagrant) | AWS |
|---|---|---|
| Entry point / reverse proxy | Nginx on `web01` | **Application Load Balancer** |
| HTTPS | none | **ACM** certificate attached to the ALB |
| Application tier | Tomcat on `app01` (1 VM) | **Tomcat on EC2 in an Auto Scaling group** |
| Database, cache, broker | `db01`, `mc01`, `rmq01` VMs | EC2 instances running MySQL, Memcached, RabbitMQ |
| Internal name resolution | `/etc/hosts` via vagrant-hostmanager | **Route 53 private hosted zone** (`db01`, `mc01`, `rmq01` map to IPs) |
| Public name | local IP | Domain at GoDaddy pointing (CNAME) at the ELB endpoint |
| Build artifact | Built on `app01` with Maven | Built locally with Maven, stored in **S3** |
| Network access control | `firewalld` on each VM | **Security groups** per tier |

## Why this needed no application changes

`application.properties` refers to the backends by name (`db01`, `mc01`,
`rmq01`). The Route 53 private hosted zone gives those same names to the new
EC2 instances, playing the role hostmanager played locally. Because the names
resolve, the app doesn't know it moved.

## Services used

| Service | Purpose here |
|---|---|
| **EC2** | Runs every tier (Tomcat, MySQL, Memcached, RabbitMQ) |
| **Auto Scaling group** | Keeps the desired number of Tomcat instances running and replaces failed ones |
| **Application Load Balancer** | Receives HTTPS traffic, forwards to Tomcat on port 8080 |
| **ACM** | Provides the TLS certificate so the site is served over HTTPS |
| **S3** | Holds the WAR artifact built locally with Maven |
| **Route 53** | Private hosted zone for internal service names |
| **Security groups** | Separate rules for the load balancer, the app tier, and the backend tier |

## Traffic flow

1. A user opens the site over **HTTPS** using the custom domain.
2. DNS (GoDaddy) resolves the domain to the **ALB endpoint**.
3. The ALB terminates TLS using the ACM certificate and forwards **HTTP on 8080** to a healthy Tomcat instance.
4. Tomcat resolves `db01`, `mc01`, and `rmq01` through the **Route 53 private zone** and talks to the backend instances.

## Security group layout

The diagram uses three security groups, one per tier, so each tier only
accepts traffic from the tier in front of it:

| Security group | Should allow inbound from |
|---|---|
| ALB | The internet on 443 (HTTPS) |
| App (Tomcat) | The ALB's security group on 8080 |
| Backend (MySQL, Memcached, RabbitMQ) | The app security group on 3306, 11211, 5672 |

Referencing security groups instead of IP ranges means the rules keep
working when Auto Scaling replaces instances and their IPs change.

## Artifact flow

```
mvn install (local machine)  →  upload WAR to S3  →  Tomcat instances pull the WAR from S3
```

Example commands (adjust the bucket name to yours):

```bash
# on the build machine
mvn install
aws s3 cp target/vprofile-v2.war s3://<your-bucket>/vprofile-v2.war

# on a Tomcat instance
aws s3 cp s3://<your-bucket>/vprofile-v2.war /tmp/vprofile-v2.war
systemctl stop tomcat
rm -rf /usr/local/tomcat/webapps/ROOT*
cp /tmp/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war
systemctl start tomcat
```

The instances need permission to read the bucket, typically through an IAM
role attached to them rather than stored access keys.

## Build order for this architecture

Backends first, entry point last, the same dependency logic as the local setup:

1. Create the three security groups
2. Launch the backend EC2 instances (MySQL, Memcached, RabbitMQ) and configure them
3. Create the Route 53 private hosted zone and add the `db01`, `mc01`, `rmq01` records
4. Build the WAR locally and upload it to S3
5. Create the Tomcat launch template / AMI and the Auto Scaling group
6. Create the ALB, target group (port 8080), and health check
7. Request the ACM certificate and add the HTTPS listener
8. Point the domain (GoDaddy) at the ELB endpoint

## Result

![Login page served over the custom domain](screenshots/login-page.png)

![Welcome page after login, confirming Tomcat reaches the backends](screenshots/welcome-page.png)

Reaching the welcome page after logging in confirms the full chain works:
DNS → ALB → Tomcat → MySQL (and the internal name resolution that connects
them).

## My notes

> Fill in your own details here: instance types, AMI or launch template
> choices, health-check path, security group rules you actually used, and
> any errors you hit. This is the part that makes it yours.

- 

## What I'd improve next

Lift and shift is the first step, not the end goal. Natural next moves:

- Replace self-managed MySQL with **RDS**, Memcached with **ElastiCache**, and RabbitMQ with **Amazon MQ** (a refactor rather than a rehost)
- Move the DNS zone to Route 53 and use certificate validation there
- Store credentials in **Secrets Manager** instead of config files
- Define the whole environment as code (Terraform or CloudFormation)
- Add monitoring and alarms (CloudWatch)
