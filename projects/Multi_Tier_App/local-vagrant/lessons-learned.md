# Lessons Learned

## Concepts this project reinforces

- **Multi-tier architecture:** web, application, cache, queue, and database each run as separate services with one job, connected over the network.
- **Dependency order:** backend services first, frontend last. Start order mirrors dependency order.
- **Name-based service discovery:** the hostmanager plugin and `/etc/hosts` let services find each other by hostname instead of hardcoded IPs.
- **Reverse proxy:** Nginx fronts the app server, so users never talk to Tomcat directly.
- **Least privilege:** Tomcat runs as a dedicated `tomcat` user with no login shell instead of root.
- **Firewalls per service:** each tier only opens the one port it needs (3306, 11211, 5672, 8080, 80).
- **systemd in practice:** a custom unit file, `daemon-reload`, `enable` vs `start`, and `journalctl` for logs.
- **Build and deploy:** Maven builds a WAR, which is deployed to Tomcat as `ROOT.war`.

## Why manual provisioning first

Doing every step by hand shows exactly what automation needs to reproduce.
Each repeated command block here is a candidate for a script, a Vagrant
provisioner, or later a configuration-management tool.

## What I'd improve

- Replace lab passwords with secrets that are never stored in plain text or committed to Git.
- Script each tier's setup (a natural bash-scripting follow-up).
- Add Elasticsearch, which is in the original design but not provisioned here.
- Restrict Memcached and the database to listen only to the app tier instead of `0.0.0.0` / `%`.
- Automate the whole thing with Vagrant provisioners or Ansible.

## My own takeaways

**What was the hardest part?**
Not the installs, which are mostly copy-paste. The hard part was the
connections *between* tiers. Every service could be running perfectly and
the app would still fail because the network path or firewall was wrong.

**What broke, and how I found the cause**
- **502 Bad Gateway from Nginx:** a "No route to host" test from `web01` to
  `app01` pointed at the firewall on `app01`, and opening the port fixed it.
- **Connection refused:** Tomcat listens on 8080, not 80, so I pointed the
  Nginx upstream and `proxy_pass` at 8080.
- **RabbitMQ errors with the service "active (running)":** testing the port
  from the client side showed it was blocked, and opening 5672 and 15672 in
  the firewall fixed it.

Full write-ups are in [troubleshooting.md](troubleshooting.md).

**What I'd do differently next time**
- Test connectivity from the *calling* VM (`curl -v telnet://IP:port`)
  right after finishing each tier, instead of discovering problems at the end
  when the whole chain is built.
- Open the firewall port as part of each service's setup, not as an
  afterthought.
- Turn the repeated steps into scripts so the firewall and port checks can't
  be forgotten.

**Biggest mindset shift**
"The service is running" and "the service is reachable" are two different
things. Debugging means testing from the client's side, one hop at a time,
and reading the exact error (`No route to host`, `Connection refused`,
timeout) since each points at a different cause.
