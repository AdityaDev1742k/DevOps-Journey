# Troubleshooting

General approach: work **backwards from the symptom, one tier at a time**.
Confirm each service is running, listening on its port, reachable from the
tier that depends on it, and not blocked by the firewall.

## Generic checks (any VM)

```bash
systemctl status <service>        # is it running?
journalctl -u <service> -n 50     # recent logs
ss -tulnp | grep <port>           # is it listening, and on which address?
firewall-cmd --list-all           # is the port open?
cat /etc/hosts                    # can this VM resolve the others by name?
```

## Reachability between VMs

From a dependent VM, test the next tier directly:

```bash
ping db01
nc -zv db01 3306       # from app01
nc -zv mc01 11211      # from app01
nc -zv rmq01 5672      # from app01
curl -I http://app01:8080   # from web01
```

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| `vagrant up` stops midway | Slow download/timeout | Run `vagrant up` again; it resumes |
| VM won't start, VT-x / Hyper-V errors (Windows) | VirtualBox conflicting with Hyper-V/WSL2 | Disable the conflicting feature or adjust virtualization settings, then retry |
| Hostnames don't resolve between VMs | hostmanager plugin missing or `/etc/hosts` not updated | `vagrant plugin list`; run `vagrant hostmanager`; add entries manually if needed |
| `wget` fails for Tomcat/Maven | URL pasted across multiple lines | Paste each `wget` as a single line |
| App can't connect to MySQL | Missing `'admin'@'%'` grant, port 3306 closed, wrong credentials in `application.properties` | Re-run grants, open firewall port, verify properties |
| Memcached unreachable from app01 | Still bound to `127.0.0.1` | Re-check `/etc/sysconfig/memcached`, restart, open 11211 |
| RabbitMQ connection refused / auth error | `test` user missing, loopback restriction, port 5672 closed | Re-run `rabbitmqctl` user commands, check config and firewall |
| Tomcat service won't start | Java missing/wrong `JAVA_HOME`, file ownership wrong | `journalctl -u tomcat`; confirm Java 17 installed; `chown -R tomcat.tomcat /usr/local/tomcat` |
| `mvn install` fails | Wrong Java version, no network, bad config | Check `java -version`; read the first error in the Maven output, not the last |
| App shows old/blank page after deploy | Old `ROOT` folder left in webapps | Remove `ROOT*`, redeploy `ROOT.war`, restart Tomcat |
| Nginx shows default page or 502 | Default site still enabled, or Tomcat down/unreachable | Remove `sites-enabled/default`; `nginx -t`; check `app01:8080` |

## Useful logs

- Tomcat: `/usr/local/tomcat/logs/catalina.out` (or `journalctl -u tomcat`)
- Nginx: `/var/log/nginx/error.log`, `/var/log/nginx/access.log`
- MariaDB: `journalctl -u mariadb`
- RabbitMQ: `journalctl -u rabbitmq-server`

## My own issues

Real problems I hit while building this project, and how I diagnosed them.

### 1. 502 Bad Gateway from Nginx (web01 to app01)

- **Symptom:** the browser showed `502 Bad Gateway` from Nginx.
- **Diagnosis:** from `web01`, tested the connection to `app01` and got
  `No route to host`.
- **Root cause:** the firewall on `app01` was blocking the traffic. By default
  firewalld rejects unlisted ports, and the rejection message shows up as
  "No route to host" even though the network path is fine.
- **Fix:** opened the port on `app01`'s firewall and reloaded:
  ```bash
  sudo firewall-cmd --permanent --add-port=8080/tcp
  sudo firewall-cmd --reload
  ```
- **Takeaway:** a 502 from Nginx means Nginx is working but can't reach its
  upstream, so debug the upstream (network, firewall, service), not Nginx.

### 2. Connection refused: Tomcat listens on 8080, not 80

- **Symptom:** after the firewall fix, the connection test to `app01` was
  refused.
- **Diagnosis:** the test was hitting port 80, but Tomcat listens on **8080**.
- **Root cause:** nothing was listening on the port being tested.
- **Fix:** pointed Nginx at the right port in the config:
  ```nginx
  upstream vproapp {
      server app01:8080;
  }
  ```
  (`proxy_pass http://vproapp;` then forwards to it.) Tested with
  `nginx -t` and restarted Nginx.
- **Takeaway:** "Connection refused" means the host is reachable but nothing
  is listening on that port, so check the port number and `ss -tulnp`.

### 3. RabbitMQ errors even though the service was active

- **Symptom:** the app reported RabbitMQ connection errors, but
  `systemctl status rabbitmq-server` showed `active (running)`.
- **Diagnosis:** tested the port from another VM:
  ```bash
  curl -v telnet://<rmq01-IP>:5672
  ```
  The connection failed, which pointed at the network layer, not the service.
- **Root cause:** the firewall on `rmq01` did not allow the broker ports.
- **Fix:**
  ```bash
  sudo firewall-cmd --permanent --add-port=5672/tcp
  sudo firewall-cmd --permanent --add-port=15672/tcp
  sudo firewall-cmd --reload
  ```
  `5672` is the AMQP port apps connect to; `15672` is the management web UI.
- **Takeaway:** "service is running" does not mean "service is reachable".
  Always test from the client's side.

### Pattern across all three

| Error you see | What it usually means | Where to look |
|---|---|---|
| `No route to host` | Firewall rejecting the port | `firewall-cmd --list-all` on the destination |
| `Connection refused` | Host reachable, nothing listening on that port | Service status, `ss -tulnp`, port number in config |
| `Connection timed out` | Packets silently dropped or no path | Firewall drop rules, routing, security groups |
| `502 Bad Gateway` (Nginx) | Nginx is up, upstream is not reachable | Upstream service, port, firewall |

Useful test commands, run from the *calling* VM:

```bash
curl -v telnet://<destination-IP>:<port>
nc -zv <destination-IP> <port>
```
