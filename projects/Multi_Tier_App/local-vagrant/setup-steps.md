# Setup Steps

Run on each VM in this order. `vagrant ssh <name>` to log in, and commands
marked `#` run as root (use `sudo -i` first).

On every VM, start by checking the hosts file, since the hostmanager plugin
should have filled it in:

```bash
cat /etc/hosts
```

---

## 1. MySQL / MariaDB (`db01`)

```bash
vagrant ssh db01
sudo -i

dnf update -y
dnf install epel-release -y
dnf install git mariadb-server -y
systemctl start mariadb
systemctl enable mariadb
```

**Secure the installation**

```bash
mysql_secure_installation
```

Choices made: set a root password (`admin123`, lab only), remove anonymous
users (Y), disallow remote root login (**n**, kept lab-friendly), remove test
database (Y), reload privileges (Y).

**Create the database and application user**

```bash
mysql -u root -padmin123
```
```sql
create database accounts;
grant all privileges on accounts.* TO 'admin'@'localhost' identified by 'admin123';
grant all privileges on accounts.* TO 'admin'@'%' identified by 'admin123';
FLUSH PRIVILEGES;
exit;
```

The `'admin'@'%'` grant is what lets the Tomcat VM connect from another host.

**Load the schema and seed data**

```bash
cd /tmp
git clone -b local https://github.com/hkhcoder/vprofile-project.git
cd vprofile-project
mysql -u root -padmin123 accounts < src/main/resources/db_backup.sql
mysql -u root -padmin123 accounts
```
```sql
show tables;
exit;
```

**Firewall: open 3306**

```bash
systemctl restart mariadb
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --get-active-zones
firewall-cmd --zone=public --add-port=3306/tcp --permanent
firewall-cmd --reload
systemctl restart mariadb
```

**Verify:** `show tables;` lists the application tables, and
`ss -tulnp | grep 3306` shows MariaDB listening.

---

## 2. Memcached (`mc01`)

```bash
vagrant ssh mc01
sudo -i

dnf update -y
dnf install epel-release -y
dnf install memcached -y
systemctl start memcached
systemctl enable memcached
systemctl status memcached
```

**Listen on all interfaces** (default is localhost only, so Tomcat on another
VM could not reach it):

```bash
sed -i 's/127.0.0.1/0.0.0.0/g' /etc/sysconfig/memcached
systemctl restart memcached
```

**Firewall: open 11211**

```bash
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --add-port=11211/tcp
firewall-cmd --runtime-to-permanent
firewall-cmd --add-port=11111/udp
firewall-cmd --runtime-to-permanent
memcached -p 11211 -U 11111 -u memcached -d
```

**Verify:** `ss -tulnp | grep 11211` shows it bound to `0.0.0.0`.

---

## 3. RabbitMQ (`rmq01`)

```bash
vagrant ssh rmq01
sudo -i

dnf update -y
dnf install epel-release -y
dnf install wget -y
dnf -y install centos-release-rabbitmq-38
dnf --enablerepo=centos-rabbitmq-38 -y install rabbitmq-server
systemctl enable --now rabbitmq-server
```

**Create an admin user**

```bash
sh -c 'echo "[{rabbit, [{loopback_users, []}]}]." > /etc/rabbitmq/rabbitmq.config'
rabbitmqctl add_user test test
rabbitmqctl set_user_tags test administrator
rabbitmqctl set_permissions -p / test ".*" ".*" ".*"
systemctl restart rabbitmq-server
```

The `loopback_users` line allows the `test` user to connect from other hosts
(by default, RabbitMQ restricts the built-in guest user to localhost).

**Firewall: open 5672**

```bash
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --add-port=5672/tcp
firewall-cmd --runtime-to-permanent
systemctl start rabbitmq-server
systemctl enable rabbitmq-server
systemctl status rabbitmq-server
```

**Verify:** `rabbitmqctl list_users` shows `test` with the `administrator`
tag, and `ss -tulnp | grep 5672` shows it listening.

---

## 4. Tomcat and app build (`app01`)

**Install dependencies**

```bash
vagrant ssh app01
sudo -i

dnf update -y
dnf install epel-release -y
dnf -y install java-17-openjdk java-17-openjdk-devel
dnf install git wget -y
```

**Download and install Tomcat 10** (each `wget` must be on ONE line)

```bash
cd /tmp
wget https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.26/bin/apache-tomcat-10.1.26.tar.gz
tar xzvf apache-tomcat-10.1.26.tar.gz
useradd --home-dir /usr/local/tomcat --shell /sbin/nologin tomcat
cp -r /tmp/apache-tomcat-10.1.26/* /usr/local/tomcat/
chown -R tomcat.tomcat /usr/local/tomcat
```

A dedicated `tomcat` user with no login shell is least-privilege in action:
the service doesn't run as root and can't be used to log in.

**Create the systemd service**: `/etc/systemd/system/tomcat.service`

```ini
[Unit]
Description=Tomcat
After=network.target

[Service]
User=tomcat
Group=tomcat
WorkingDirectory=/usr/local/tomcat
Environment=JAVA_HOME=/usr/lib/jvm/jre
Environment=CATALINA_PID=/var/tomcat/%i/run/tomcat.pid
Environment=CATALINA_HOME=/usr/local/tomcat
Environment=CATALINA_BASE=/usr/local/tomcat
ExecStart=/usr/local/tomcat/bin/catalina.sh run
ExecStop=/usr/local/tomcat/bin/shutdown.sh
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl start tomcat
systemctl enable tomcat
```

**Firewall: open 8080**

```bash
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --get-active-zones
firewall-cmd --zone=public --add-port=8080/tcp --permanent
firewall-cmd --reload
```

**Install Maven**

```bash
cd /tmp
wget https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip
unzip apache-maven-3.9.9-bin.zip
cp -r apache-maven-3.9.9 /usr/local/maven3.9
export MAVEN_OPTS="-Xmx512m"
```

**Get the source and point it at the backend**

```bash
git clone -b local https://github.com/hkhcoder/vprofile-project.git
cd vprofile-project
vim src/main/resources/application.properties
```

Confirm the backend hostnames and credentials match what you configured:
`db01` (DB `accounts`, user `admin`), `mc01` (Memcached, 11211),
`rmq01` (RabbitMQ, user `test`).

**Build and deploy**

```bash
/usr/local/maven3.9/bin/mvn install

systemctl stop tomcat
rm -rf /usr/local/tomcat/webapps/ROOT*
cp target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war
systemctl start tomcat
chown tomcat.tomcat /usr/local/tomcat/webapps -R
systemctl restart tomcat
```

Deploying the WAR as `ROOT.war` makes the app serve from `/` instead of a
sub-path.

**Verify:** `systemctl status tomcat`, then
`curl -I http://localhost:8080` on `app01` returns a response.

---

## 5. Nginx (`web01`, Ubuntu)

```bash
vagrant ssh web01
sudo -i

apt update
apt upgrade
apt install nginx -y
```

**Create the reverse-proxy config**: `/etc/nginx/sites-available/vproapp`

```nginx
upstream vproapp {
    server app01:8080;
}

server {
    listen 80;

    location / {
        proxy_pass http://vproapp;
    }
}
```

**Activate it**

```bash
rm -rf /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/vproapp /etc/nginx/sites-enabled/vproapp
nginx -t                     # validate config before restarting
systemctl restart nginx
```

**Verify:** open `http://<web01-ip>` in your browser (the IP is in the
Vagrantfile / `/etc/hosts`) and the Vprofile login page loads.

---

## End-to-end check

| Check | Expected |
|---|---|
| Browser → `web01` | Login page loads |
| Log in with the seeded user | Reaches the app dashboard (confirms Tomcat ↔ MySQL) |
| Pages that use cached/queued features | Work without connection errors (confirms Memcached / RabbitMQ) |
