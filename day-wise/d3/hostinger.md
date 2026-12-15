# Code Runner on Two Hostinger VPS

Node.js + React + PostgreSQL + Drizzle. Users sign up, sign in (JWT), submit JavaScript, and see the output.

```text
                 HTTPS 443                  WireGuard tunnel (encrypted)
 Browser  ───────────────▶  VPS 1: app   ═══════════════════════════▶  VPS 2: db
                            Caddy or Nginx     10.8.0.1 → 10.8.0.2     PostgreSQL 16
                            React static files                          port 5432 open
                            Node API (PM2) :3000                        ONLY on tunnel
                            └─ spawns node as user "runner"
```

## Contents

1. Placeholders
2. Rent the two VPS
3. First login and hardening (both servers)
4. Private tunnel with WireGuard
5. PostgreSQL on VPS 2
6. The backend
7. The React frontend
8. Run it locally
9. Deploy to VPS 1 with PM2
10. Harden the code runner before going public
11. Reverse proxy A: Caddy
12. Reverse proxy B: Nginx + Certbot
13. Monitor IOPS
14. Load testing
15. Backups
16. Troubleshooting
17. Automate with GitHub Actions

---

## 1. Placeholders

Replace these everywhere:

| Placeholder | Meaning |
|---|---|
| `APP_IP` | Public IPv4 of VPS 1 |
| `DB_IP` | Public IPv4 of VPS 2 |
| `app.example.com` | Your domain or subdomain |
| `you@example.com` | Your email (for certificates) |
| `DB_PASSWORD` | Generate with `openssl rand -hex 24` |

Each command block says where it runs: **laptop**, **VPS 1**, **VPS 2** or **both**.

---

## 2. Rent the two VPS

### 2.1 Pick a plan

**KVM 1** is enough for both: 1 vCPU, 4 GB RAM, 50 GB NVMe, 4 TB bandwidth. A [third-party price listing](https://webhosttraining.com/hostinger-vps/) shows $6.49/month on a 24-month prepaid term, renewing at $11.99/month, before tax. You pay the whole term up front, and shorter terms cost more per month. Check the checkout page for the real figure, and double it for two servers.

### 2.2 Make an SSH key (laptop)

```bash
ssh-keygen -t ed25519 -C "hostinger"      # press Enter to accept the default path
cat ~/.ssh/id_ed25519.pub                 # copy this whole line
```

An SSH key is a login file instead of a password. The `.pub` half goes to the server. Never share the other half.

### 2.3 Buy and set up

1. Go to hostinger.com → **VPS Hosting** → **KVM 1** → choose a term → pay.
2. In hPanel, open **VPS** and start the setup for the new server:
   - **Location:** the one closest to your users (India is available). Use the **same location for both**, so database queries are fast. Changing it later means reinstalling.
   - **Operating system:** plain **Ubuntu 24.04 LTS**, with no control panel.
   - **Root password:** long and unique.
   - **SSH key:** paste the `.pub` line.
   - **Hostname:** `app-server`.
3. Buy a second KVM 1 and repeat with hostname `db-server`.
4. Copy each server's IPv4 address from its overview page.

Menu names in hPanel change now and then. The choices above stay the same.

### 2.4 Hostinger firewall

This filters traffic before it reaches your server. Path: **VPS → server → Security → Firewall → Add Firewall**. It [drops everything you have not accepted](https://www.hostinger.com/support/8172641-how-to-use-a-managed-vps-firewall-at-hostinger/), so add the SSH rule first.

Firewall `app-fw`, attached to VPS 1:

| Action | Protocol | Port | Source |
|---|---|---|---|
| accept | TCP | 22 | anywhere (or your IP) |
| accept | TCP | 80 | anywhere |
| accept | TCP | 443 | anywhere |
| accept | UDP | 443 | anywhere (HTTP/3, Caddy) |
| accept | UDP | 51820 | `DB_IP` |

Firewall `db-fw`, attached to VPS 2:

| Action | Protocol | Port | Source |
|---|---|---|---|
| accept | TCP | 22 | anywhere (or your IP) |
| accept | UDP | 51820 | `APP_IP` |

Port **5432 is never opened** to the internet.

### 2.5 Point your domain

In your DNS provider (for Hostinger domains: **Domains → DNS / Nameservers**), add:

```text
Type: A    Name: app    Value: APP_IP    TTL: 300
```

Check from your laptop (it can take a while):

```bash
dig +short app.example.com      # must print APP_IP
```

If there is an `AAAA` record for this name that does not point to VPS 1, delete it, or certificate checks can fail.

---

## 3. First login and hardening (both servers)

### 3.1 Log in and update

```bash
# laptop
ssh root@APP_IP        # then do the same for root@DB_IP

# both
apt update && apt upgrade -y
timedatectl set-timezone Asia/Kolkata
```

### 3.2 Create a normal user

Working as `root` all day is risky. Create `deploy`:

```bash
# both
adduser deploy                      # set a password (used for sudo)
usermod -aG sudo deploy             # allow sudo
mkdir -p /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
```

#### What each command does

You are logged in as `root` here, so no `sudo` is needed.

**`adduser deploy`** creates a new user. It:

- adds a line to `/etc/passwd` (the list of users)
- creates a group also called `deploy`
- creates the home folder `/home/deploy`
- asks for a password and stores only its hash in `/etc/shadow`

**`usermod -aG sudo deploy`** changes an existing user ("user modify").

| Part | Meaning |
|---|---|
| `-G sudo` | Set the user's extra group to `sudo` |
| `-a` | **Append**: keep the groups the user already has. Without `-a`, they are removed |
| `deploy` | The user to change |

How it works: it adds `deploy` to the `sudo` line in `/etc/group`. The file `/etc/sudoers` says members of `sudo` may run commands as root. It takes effect at the next login.

**`mkdir -p /home/deploy/.ssh`** makes a folder ("make directory"). `-p` also creates missing parent folders and gives no error if the folder exists. A name starting with `.` is hidden.

**`cp /root/.ssh/authorized_keys /home/deploy/.ssh/`** copies a file (`cp source destination`). `authorized_keys` lists the public keys allowed to log in. Copying it lets your laptop key log in as `deploy`.

**`chown -R deploy:deploy /home/deploy/.ssh`** changes who owns files ("change owner"). Because root made the copy, root owns it, and `deploy` must own it.

| Part | Meaning |
|---|---|
| `-R` | Recursive: the folder and everything inside |
| `deploy:deploy` | `owner:group` |

**`chmod 700` and `chmod 600`** change permissions ("change mode"). Every file has permissions for three sets of people: **owner**, **group** and **others**. Each digit is a sum:

| Value | Permission | On a file | On a folder |
|---|---|---|---|
| 4 | read (`r`) | see the content | list the names |
| 2 | write (`w`) | change it | add or delete files |
| 1 | execute (`x`) | run it as a program | enter it |

```text
chmod 700  →  owner 4+2+1 = 7, group 0, others 0  →  rwx------
chmod 600  →  owner 4+2   = 6, group 0, others 0  →  rw-------
chmod 755  →  owner 7, group 4+1 = 5, others 5    →  rwxr-xr-x
chmod 440  →  owner 4, group 4, others 0          →  r--r-----
```

So only `deploy` can open the `.ssh` folder, and only `deploy` can read or change the key file. SSH can refuse a key if the owner is wrong or others can write to these files.

Check the result with `ls -la /home/deploy/.ssh`.

Open a **second terminal** and confirm `ssh deploy@APP_IP` works before the next step.

### 3.3 Disable root and password login

```bash
# both
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
EOF
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'   # both should say no
```

The file starts with `00-` because SSH keeps the **first** value it reads.

### 3.4 Firewall, fail2ban, auto updates

```bash
# both
sudo apt install -y ufw fail2ban unattended-upgrades
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
```

```bash
# VPS 1 only
sudo ufw allow 80/tcp
sudo ufw allow 443
sudo ufw allow from DB_IP to any port 51820 proto udp
```

```bash
# VPS 2 only
sudo ufw allow from APP_IP to any port 51820 proto udp
```

```bash
# both
sudo ufw enable
sudo ufw status verbose
sudo systemctl enable --now fail2ban      # bans IPs that keep failing SSH login
sudo fail2ban-client status sshd
sudo dpkg-reconfigure -plow unattended-upgrades   # choose Yes
```

#### What each command does

**Install**

| Part | Meaning |
|---|---|
| `sudo` | Run as root |
| `apt install` | Download and install software from Ubuntu's repositories |
| `-y` | Answer "yes" to the confirmation |
| `ufw` | "Uncomplicated Firewall", a simple front end to the Linux firewall |
| `fail2ban` | Blocks addresses that keep failing to log in |
| `unattended-upgrades` | Installs security updates automatically |

**Firewall rules** (they take effect once `ufw enable` has run)

| Command | Meaning |
|---|---|
| `ufw default deny incoming` | Block every connection coming in, unless a rule allows it |
| `ufw default allow outgoing` | The server may connect out (updates, certificates). Replies are let back in |
| `ufw allow OpenSSH` | Allow SSH (TCP 22). `OpenSSH` is a ready-made rule name. **Do this before enabling** |
| `ufw allow 80/tcp` | VPS 1: allow HTTP, also used for certificate checks |
| `ufw allow 443` | VPS 1: allow HTTPS. With no protocol given, it opens both TCP and UDP |
| `ufw allow from DB_IP to any port 51820 proto udp` | VPS 1: only the database server may send WireGuard traffic |
| `ufw allow from APP_IP to any port 51820 proto udp` | VPS 2: only the app server may send WireGuard traffic |

Reading the long rule:

```text
ufw allow   from 10.0.3.2     to any               port 51820   proto udp
let in      sent by this IP   any of my addresses  this port    this protocol
```

**Turn on and check**

| Command | Meaning |
|---|---|
| `ufw enable` | Start the firewall now and on every boot. Type `y` if it warns about SSH |
| `ufw status verbose` | Show whether it is active, the defaults and every rule |
| `systemctl enable --now fail2ban` | `systemctl` manages background services. `enable` = start on boot, `--now` = also start now |
| `fail2ban-client status sshd` | Ask fail2ban about the SSH "jail": failed attempts and banned IPs |
| `dpkg-reconfigure -plow unattended-upgrades` | Re-ask the package's setup questions. `-plow` means "show even low-priority questions". Choosing Yes turns automatic updates on |

fail2ban works by reading the login logs. After several failures from one IP in a short time, it adds a temporary firewall block for that IP.

---

## 4. Private tunnel with WireGuard

### 4.0 The example addresses

In sections 4 and 5:

| Server | Its address (outer) | Tunnel address (inner) |
|---|---|---|
| VPS 1, app | `10.0.3.1` (this is `APP_IP`) | `10.8.0.1` |
| VPS 2, database | `10.0.3.2` (this is `DB_IP`) | `10.8.0.2` |

> `10.0.3.x` is a **private** address range, used here as an example. Hostinger gives each VPS a **public** IP, shown in hPanel. Put those real IPs wherever you see `10.0.3.1` and `10.0.3.2`. The `10.8.0.x` addresses stay exactly as written.

- The **outer** address already exists. It is how the servers reach each other over the network.
- The **inner** address is one we invent. It exists only inside the tunnel.

### 4.1 What the tunnel does

Think of a sealed pipe between the two servers. Anything put in one end comes out of the other, and nobody in between can read it.

```text
VPS 1 (10.0.3.1)                                      VPS 2 (10.0.3.2)
┌───────────────────────┐                      ┌───────────────────────┐
│ Node API              │                      │            PostgreSQL │
│   │ to 10.8.0.2:5432  │                      │   10.8.0.2:5432   ▲   │
│   ▼                   │                      │                   │   │
│ wg0 (10.8.0.1)        │                      │        wg0 (10.8.0.2) │
│   │ encrypt           │                      │          decrypt  ▲   │
│   ▼                   │   UDP, port 51820    │                   │   │
│ network card ─────────┼──────────────────────┼──────▶ network card   │
└───────────────────────┘  10.0.3.1 → 10.0.3.2 └───────────────────────┘
```

**Short version:** the API connects to `10.8.0.2:5432`, WireGuard on VPS 1 encrypts it, it travels from `10.0.3.1` to `10.0.3.2` on UDP `51820`, and WireGuard on VPS 2 decrypts it and hands it to PostgreSQL.

One database query travels like this:

1. Node connects to `10.8.0.2:5432`.
2. Linux sees that `10.8.0.x` belongs to the virtual network card `wg0`.
3. WireGuard encrypts the whole packet.
4. It puts the result inside a normal UDP packet sent from `10.0.3.1` to `10.0.3.2`, port `51820`.
5. VPS 2 decrypts it and finds the original packet for `10.8.0.2:5432`.
6. PostgreSQL receives it as if both servers were on one cable. Replies go back the same way.

The network and the Hostinger firewall only see encrypted UDP on port `51820`. That is why `5432` never needs to be opened there.

### 4.2 Create the keys

```bash
# run on BOTH servers
sudo apt install -y wireguard
wg genkey | sudo tee /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
sudo chmod 600 /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key
sudo cat /etc/wireguard/public.key
```

| Command | What it does |
|---|---|
| `sudo apt install -y wireguard` | Installs WireGuard and its tools `wg` and `wg-quick` |
| `wg genkey \| ... \| sudo tee .../public.key` | Creates both keys and saves them (explained below) |
| `sudo chmod 600 /etc/wireguard/private.key` | Only root can read or write the private key |
| `sudo cat /etc/wireguard/private.key` | `cat` prints a file, so you can copy the key |
| `sudo cat /etc/wireguard/public.key` | Prints the public key |

The long line, piece by piece. `|` (a "pipe") passes the output of one command into the next:

| Piece | What it does |
|---|---|
| `wg genkey` | Creates a random private key |
| `sudo tee /etc/wireguard/private.key` | Saves it to a file **and** passes it on |
| `wg pubkey` | Reads the private key and calculates the matching public key |
| `sudo tee /etc/wireguard/public.key` | Saves the public key and shows it on screen |

`tee` is used instead of `>` because `sudo` would not apply to a `>` redirect.

A **public key** is like an open padlock you can hand to anyone. The **private key** is the only thing that opens it. You now have two pairs, four keys:

| Key | Made on | Used in the config of |
|---|---|---|
| `APP_PRIVATE_KEY` | VPS 1 | VPS 1 |
| `APP_PUBLIC_KEY` | VPS 1 | **VPS 2** |
| `DB_PRIVATE_KEY` | VPS 2 | VPS 2 |
| `DB_PUBLIC_KEY` | VPS 2 | **VPS 1** |

Private keys never leave the server that made them.

### 4.3 Write the config files

`wg0` is the name of the new virtual network card. `nano` is a text editor: save with `Ctrl+O`, `Enter`, then exit with `Ctrl+X`.

```bash
# VPS 1 (10.0.3.1)
sudo nano /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = APP_PRIVATE_KEY

[Peer]
PublicKey = DB_PUBLIC_KEY
Endpoint = 10.0.3.2:51820
AllowedIPs = 10.8.0.2/32
PersistentKeepalive = 25
```

```bash
# VPS 2 (10.0.3.2)
sudo nano /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address = 10.8.0.2/24
ListenPort = 51820
PrivateKey = DB_PRIVATE_KEY

[Peer]
PublicKey = APP_PUBLIC_KEY
Endpoint = 10.0.3.1:51820
AllowedIPs = 10.8.0.1/32
PersistentKeepalive = 25
```

`[Interface]` is **me**. `[Peer]` is **the other server**.

| Setting | Meaning |
|---|---|
| `Address` | My address inside the tunnel. `/24` means `10.8.0.0` to `10.8.0.255` is the tunnel network |
| `ListenPort` | The UDP port I wait on |
| `PrivateKey` | My secret, used to decrypt and to prove who I am |
| `PublicKey` | The other server's public key, used to recognise it |
| `Endpoint` | Where to find the other server: its **outer** IP and port |
| `AllowedIPs` | Which inner addresses belong to this peer. `/32` means exactly one. Traffic to it goes to this peer, and from this peer only that source is accepted |
| `PersistentKeepalive` | Send a tiny packet every 25 seconds so firewalls do not forget the connection |

#### VPS 1's file read as sentences

`sudo nano /etc/wireguard/wg0.conf` opens (or creates) the file in the `nano` editor, as root.

| Line | In plain words |
|---|---|
| `[Interface]` | "The settings below are about me" |
| `Address = 10.8.0.1/24` | "Inside the tunnel, I am `10.8.0.1`" |
| `ListenPort = 51820` | "I wait for WireGuard packets on UDP 51820" |
| `PrivateKey = APP_PRIVATE_KEY` | "This is my secret key" (paste the real one) |
| `[Peer]` | "The settings below are about the other server" |
| `PublicKey = DB_PUBLIC_KEY` | "Only trust a server holding the private key that matches this" |
| `Endpoint = 10.0.3.2:51820` | "Send the encrypted packets to this real IP and port" |
| `AllowedIPs = 10.8.0.2/32` | "Traffic for `10.8.0.2` goes to this peer, and this peer may only use that address" |
| `PersistentKeepalive = 25` | "Say hello every 25 seconds so the path stays open" |

VPS 2's file is the mirror image.

### 4.4 Open the WireGuard port

You did this in sections 2.4 and 3.4. With the example addresses it is:

```bash
# VPS 1: accept WireGuard only from VPS 2
sudo ufw allow from 10.0.3.2 to any port 51820 proto udp
```

```bash
# VPS 2: accept WireGuard only from VPS 1
sudo ufw allow from 10.0.3.1 to any port 51820 proto udp
```

### 4.5 Start and test

```bash
# BOTH
sudo chmod 600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
```

`wg-quick@wg0` is the service that reads `wg0.conf`. `enable` starts it on every boot, and `--now` also starts it immediately.

```bash
# VPS 1
ip addr show wg0      # shows 10.8.0.1
ping -c 3 10.8.0.2    # 3 test messages through the tunnel
sudo wg show          # look for "latest handshake"
```

A **handshake** means both sides checked each other's keys and agreed on encryption. If there is none, check these in order: public keys swapped correctly, the `Endpoint` IPs, UDP `51820` in both firewalls. After editing the config, run `sudo systemctl restart wg-quick@wg0`.

---

## 5. PostgreSQL on VPS 2

A connection from the app must pass four checks:

```text
1. UFW             is 10.8.0.1 allowed to reach port 5432 on wg0?
2. listen_address  is PostgreSQL listening on that address?
3. pg_hba.conf     may this user, from this IP, open this database?
4. password        is it correct?
```

### 5.1 Install

```bash
# VPS 2
sudo apt install -y postgresql postgresql-contrib
sudo systemctl status postgresql      # press q to leave
psql --version                        # 16.x on Ubuntu 24.04
```

`postgresql` is the database server, `postgresql-contrib` holds extras such as `pg_stat_statements`, and `psql` is the command-line client. Right after installation it listens only on `localhost`, so no other machine can reach it.

### 5.2 Create the user and database

```bash
# VPS 2
openssl rand -hex 24        # a random password: this is DB_PASSWORD, save it
sudo -u postgres psql
```

`sudo -u postgres` runs the command as the Linux user `postgres`, which the installer created. PostgreSQL trusts that local user as its administrator, so it asks for no password.

```sql
SET password_encryption = 'scram-sha-256';
CREATE ROLE appuser LOGIN PASSWORD 'DB_PASSWORD' CONNECTION LIMIT 30;
CREATE DATABASE appdb OWNER appuser;
REVOKE ALL ON DATABASE appdb FROM PUBLIC;
\q
```

| Statement | Meaning |
|---|---|
| `SET password_encryption` | Store the password as a SCRAM hash, not as plain text |
| `CREATE ROLE ... LOGIN` | A role that can log in, which is a "user" |
| `CONNECTION LIMIT 30` | At most 30 connections at once (our app uses up to 10) |
| `CREATE DATABASE ... OWNER` | `appuser` controls this database, so migrations can create tables |
| `REVOKE ... FROM PUBLIC` | Other ordinary users cannot connect to `appdb` |
| `\q` | Quit `psql` |

`appuser` is not a superuser, so a hacked app cannot administer the whole server.

### 5.3 Configure

Ubuntu reads every `.conf` file in `conf.d`, so we add our own file and leave the original alone. `tee` writes the file with root rights, and everything between `<<'EOF'` and `EOF` is its content.

```bash
# VPS 2
sudo tee /etc/postgresql/16/main/conf.d/custom.conf >/dev/null <<'EOF'
# network: only localhost and the tunnel
listen_addresses = 'localhost,10.8.0.2'
password_encryption = 'scram-sha-256'

# memory, sized for 4 GB RAM
shared_buffers = '1GB'
effective_cache_size = '3GB'
work_mem = '8MB'
maintenance_work_mem = '256MB'
max_connections = 50

# monitoring and logs
track_io_timing = on
shared_preload_libraries = 'pg_stat_statements'
log_min_duration_statement = 500
log_connections = on
log_disconnections = on
EOF
```

#### The command around the file

| Part | Meaning |
|---|---|
| `sudo tee FILE` | Write what is received into `FILE`, with root rights |
| `/etc/postgresql/16/main/conf.d/custom.conf` | Settings folder of PostgreSQL 16, cluster `main` |
| `>/dev/null` | `tee` also prints to the screen. This throws that copy away |
| `<<'EOF'` | "Everything on the following lines is the input, until a line saying `EOF`". The quotes stop the shell from changing `$` or other symbols |
| `EOF` (last line) | End of the file content ("end of file") |

#### Every line inside the file

Lines starting with `#` are comments for humans. PostgreSQL ignores them.

| Line | Meaning |
|---|---|
| `listen_addresses = 'localhost,10.8.0.2'` | Accept connections only on this server itself and on the tunnel address. `10.0.3.2` is left out on purpose |
| `password_encryption = 'scram-sha-256'` | Passwords set from now on are stored as SCRAM hashes, not plain text |
| `shared_buffers = '1GB'` | PostgreSQL's own cache of table and index data, about 25% of the 4 GB RAM. Data found here needs no disk read |
| `effective_cache_size = '3GB'` | Tells the query planner roughly how much data can be cached in total. It reserves no memory |
| `work_mem = '8MB'` | Memory for one sort or hash step. A bigger job spills to disk. One query can use this several times |
| `maintenance_work_mem = '256MB'` | Memory for upkeep jobs: building indexes and `VACUUM` (cleaning up old rows) |
| `max_connections = 50` | At most 50 clients at once. Each one uses memory |
| `track_io_timing = on` | Measure how long disk reads and writes take (used in section 13) |
| `shared_preload_libraries = 'pg_stat_statements'` | Load the query statistics module at startup. Needs a restart |
| `log_min_duration_statement = 500` | Log any query taking 500 milliseconds or longer |
| `log_connections = on` | Log each new connection |
| `log_disconnections = on` | Log each disconnection and how long it lasted |

Now the access list, `pg_hba.conf` ("host-based authentication"):

```bash
# VPS 2
echo "host    appdb    appuser    10.8.0.1/32    scram-sha-256" | sudo tee -a /etc/postgresql/16/main/pg_hba.conf
```

`tee -a` **adds** the line to the end. Without `-a` it would erase the file.

| Column | Value | Meaning |
|---|---|---|
| type | `host` | A network (TCP) connection |
| database | `appdb` | Only this database |
| user | `appuser` | Only this user |
| address | `10.8.0.1/32` | Only VPS 1's **tunnel** address, not `10.0.3.1` |
| method | `scram-sha-256` | A password is required |

Network connections that match no line are refused.

### 5.4 Start order, restart and firewall

On reboot, PostgreSQL could start before `wg0` exists. It then cannot listen on `10.8.0.2`. This small override tells Linux to start the tunnel first:

```bash
# VPS 2
sudo mkdir -p /etc/systemd/system/postgresql@16-main.service.d
sudo tee /etc/systemd/system/postgresql@16-main.service.d/wg.conf >/dev/null <<'EOF'
[Unit]
After=wg-quick@wg0.service
Wants=wg-quick@wg0.service
EOF
sudo systemctl daemon-reload
sudo systemctl restart postgresql@16-main
sudo -u postgres psql -d appdb -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"
sudo ss -tlnp | grep 5432
sudo ufw allow in on wg0 from 10.8.0.1 to any port 5432 proto tcp
```

#### Every line explained

**`sudo mkdir -p /etc/systemd/system/postgresql@16-main.service.d`**
`systemd` is the program that starts services at boot. `postgresql@16-main` is the service for PostgreSQL 16, cluster `main`. A folder ending in `.service.d` holds extra settings for that service, so the original file stays untouched.

**`sudo tee .../wg.conf >/dev/null <<'EOF'`** writes the lines below, up to `EOF`, into a new file called `wg.conf`.

| Line in the file | Meaning |
|---|---|
| `[Unit]` | Section for general information and dependencies |
| `After=wg-quick@wg0.service` | **Order:** start PostgreSQL after the tunnel |
| `Wants=wg-quick@wg0.service` | **Dependency:** when starting PostgreSQL, also start the tunnel. If the tunnel fails, PostgreSQL still tries to start |

**The commands after it**

| Command | Meaning |
|---|---|
| `sudo systemctl daemon-reload` | Make systemd read the new file |
| `sudo systemctl restart postgresql@16-main` | Stop and start PostgreSQL, which applies `custom.conf` and `pg_hba.conf` |
| `sudo -u postgres psql -d appdb -c "..."` | As the `postgres` user, open `psql` on database `appdb` (`-d`), run one command (`-c`) and exit |
| `CREATE EXTENSION IF NOT EXISTS pg_stat_statements;` | Turn on query statistics in this database. No error if already on |
| `sudo ss -tlnp \| grep 5432` | Show who is listening on port 5432 |
| `sudo ufw allow in on wg0 from 10.8.0.1 to any port 5432 proto tcp` | Allow database connections only if they arrive through the tunnel from VPS 1 |

The flags of `ss`: `-t` TCP, `-l` listening only, `-n` show numbers instead of names, `-p` show the program. `| grep 5432` keeps only lines containing `5432`. You should see `127.0.0.1:5432` and `10.8.0.2:5432`, never `0.0.0.0:5432` (which means every address).

The firewall rule, read in order: `allow in` (incoming), `on wg0` (through the tunnel card), `from 10.8.0.1` (sent by VPS 1), `to any port 5432` (to the database port), `proto tcp`.

### 5.5 Test

```bash
# VPS 1
sudo apt install -y postgresql-client
psql "postgres://appuser:DB_PASSWORD@10.8.0.2:5432/appdb" -c "select now();"
```

```text
postgres://  appuser  :  DB_PASSWORD  @  10.8.0.2  :  5432  /  appdb
             user        password        tunnel IP    port     database
```

Seeing the current time means all four checks passed.

```bash
# VPS 1: the same database through the outer address must FAIL
nc -vz -w 3 10.0.3.2 5432
```

With your real public IP, run the same `nc` from your laptop too. It must also fail.

---

## 6. The backend

### 6.1 Create the project (laptop)

Install Node.js 26 LTS on your laptop first.

```bash
mkdir -p coderunner/api/src && cd coderunner/api
npm init -y
npm pkg set type=module
npm pkg set scripts.dev="node --watch src/server.js"
npm pkg set scripts.start="node src/server.js"
npm pkg set scripts.db:generate="drizzle-kit generate"
npm pkg set scripts.db:migrate="drizzle-kit migrate"
npm install express@5 pg drizzle-orm@^0.45 bcryptjs jsonwebtoken dotenv express-rate-limit
npm install -D drizzle-kit@^0.31
```

```text
coderunner/
├── api/
│   ├── drizzle.config.js
│   ├── ecosystem.config.cjs
│   ├── .env
│   └── src/
│       ├── schema.js    # tables
│       ├── db.js        # connection
│       ├── auth.js      # JWT check
│       ├── runner.js    # spawns node
│       └── server.js    # routes
└── web/                 # React
```

### 6.2 `.env`

```ini
PORT=3000
DATABASE_URL=postgres://appuser:dev@localhost:5432/appdb
JWT_SECRET=change_me_use_openssl_rand_hex_32
AUTH_LIMIT=20
RUN_LIMIT=15
```

### 6.3 `src/schema.js`

```js
import { pgTable, serial, integer, text, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  email: text("email").notNull().unique(),
  passwordHash: text("password_hash").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

export const submissions = pgTable("submissions", {
  id: serial("id").primaryKey(),
  userId: integer("user_id").notNull().references(() => users.id),
  code: text("code").notNull(),
  output: text("output").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

### 6.4 `drizzle.config.js`

```js
import "dotenv/config";
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./src/schema.js",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL },
});
```

### 6.5 `src/db.js`

```js
import "dotenv/config";
import pg from "pg";
import { drizzle } from "drizzle-orm/node-postgres";

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 10 });

export const db = drizzle(pool);
```

### 6.6 `src/auth.js`

```js
import jwt from "jsonwebtoken";

export function makeToken(userId) {
  return jwt.sign({ userId }, process.env.JWT_SECRET, { expiresIn: "1d" });
}

export function requireAuth(req, res, next) {
  const token = req.headers.authorization?.replace("Bearer ", "");
  try {
    const data = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ["HS256"] });
    req.userId = data.userId;
    next();
  } catch {
    res.status(401).json({ error: "Please sign in" });
  }
}
```

### 6.7 `src/runner.js`

JavaScript is not compiled ahead of time. Node reads the source and runs it. We start a **second** Node process, type the user's code into it, and read back what it prints.

```js
import { execFile } from "node:child_process";

// On the server we run as the "runner" user. On your laptop we run Node directly.
const onServer = process.env.USE_SANDBOX_USER === "true";
const command = onServer ? "/usr/bin/sudo" : process.execPath;
const args = onServer
  ? ["-n", "-u", "runner", "/usr/local/bin/run-js"]
  : ["--permission", "-"];

const options = {
  env: {},              // the child gets none of our secrets
  timeout: 6000,        // stop after 6 seconds
  killSignal: "SIGKILL",
  maxBuffer: 10_000,    // stop if it prints too much
};

export function runCode(code) {
  return new Promise((resolve) => {
    // 1. start the process; this function runs when it has finished
    const child = execFile(command, args, options, (error, stdout, stderr) => {
      let output = stdout + stderr;
      if (error) output += "\n[program failed or was stopped]";
      resolve({ output, exitCode: error ? 1 : 0 });
    });

    // 2. send the code to the process
    child.stdin.on("error", () => {});  // do not crash if it already exited
    child.stdin.end(code);
  });
}
```

How it works:

| Line | Meaning |
|---|---|
| `execFile(command, args, options, callback)` | Start a program, collect everything it prints, then call `callback` once |
| `"-"` | Tells Node to read the code from **stdin** (its input), so no temporary file is needed |
| `child.stdin.end(code)` | Write the code into that input and close it. Node now runs it |
| `stdout` / `stderr` | Normal prints (`console.log`) / errors |
| `error` | Set if the program crashed, took too long or printed too much |
| `new Promise` | Lets the route write `await runCode(code)` |

On the server, `run-js` (section 9.6) stops the code at 5 seconds. The 6-second `timeout` here is the backup, and the one that works on your laptop.

#### Example: you submit `console.log("Hello world");`

It does the same thing as this terminal command:

```bash
echo 'console.log("Hello world");' | node --permission -
# prints: Hello world
```

**0. When the API starts,** the lines at the top run once. On your laptop `USE_SANDBOX_USER` is not set, so:

```text
command = path to your Node program
args    = ["--permission", "-"]      ("-" means: read the code from input)
```

**1. You click Run.** React sends this to `/api/run`:

```json
{ "code": "console.log(\"Hello world\");" }
```

The server checks your token and limits, then calls `await runCode(code)`.

**2. `execFile` starts the child process.** It waits for code on its input (`stdin`). The function `(error, stdout, stderr) => {...}` does **not** run yet. It is saved for when the child finishes.

**3. `child.stdin.end(code)` sends your code** and closes the input, which means "that is the whole program".

**4. The child runs it.** `console.log` writes `Hello world` to the child's output (`stdout`). The parent captures it, so it does not appear in your API's terminal.

**5. The child exits, and the saved function runs** with:

```text
error  = null                 nothing went wrong
stdout = "Hello world\n"
stderr = ""                   no error messages
```

**6. `resolve` returns the result** to the waiting `await`:

```json
{ "output": "Hello world\n", "exitCode": 0 }
```

**7. The server saves it** in the `submissions` table and sends it to React, which shows `Hello world` in the black box.

**On the VPS,** only the command changes:

```text
API (user: deploy) → sudo → run-js (user: runner) → timeout 5s → node --permission -
```

| You submit | What you get back |
|---|---|
| `console.log("Hi"` (missing bracket) | A `SyntaxError` message plus `[program failed or was stopped]` |
| `while (true) {}` | Stopped after about 5 seconds on the VPS, 6 on your laptop |
| A loop that prints forever | Cut off once it passes the output limit |

The line `child.stdin.on("error", () => {})` covers a rare case: if the child exits before receiving the code, the API ignores the write error instead of crashing.

### 6.8 `src/server.js`

```js
import "dotenv/config";
import express from "express";
import bcrypt from "bcryptjs";
import { rateLimit } from "express-rate-limit";
import { desc, eq } from "drizzle-orm";
import { db } from "./db.js";
import { users, submissions } from "./schema.js";
import { makeToken, requireAuth } from "./auth.js";
import { runCode } from "./runner.js";

const app = express();
app.set("trust proxy", 1);               // we sit behind Caddy or Nginx
app.use(express.json({ limit: "20kb" }));

const authLimit = rateLimit({
  windowMs: 60_000,
  limit: Number(process.env.AUTH_LIMIT || 20),
});
const runLimit = rateLimit({
  windowMs: 60_000,
  limit: Number(process.env.RUN_LIMIT || 15),
  keyGenerator: (req) => String(req.userId),
});

app.get("/api/health", (req, res) => res.json({ ok: true }));

app.post("/api/signup", authLimit, async (req, res) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== "string" || typeof password !== "string" || password.length < 8) {
    return res.status(400).json({ error: "Email and a password of 8+ characters needed" });
  }
  const passwordHash = await bcrypt.hash(password, 10);
  const [user] = await db
    .insert(users)
    .values({ email: email.toLowerCase(), passwordHash })
    .onConflictDoNothing()
    .returning();
  if (!user) return res.status(409).json({ error: "Email already registered" });
  res.status(201).json({ token: makeToken(user.id) });
});

app.post("/api/signin", authLimit, async (req, res) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== "string" || typeof password !== "string") {
    return res.status(400).json({ error: "Email and password needed" });
  }
  const [user] = await db.select().from(users).where(eq(users.email, email.toLowerCase()));
  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ error: "Wrong email or password" });
  }
  res.json({ token: makeToken(user.id) });
});

let running = 0;
const MAX_RUNNING = 2;                    // 1 vCPU: do not start many processes

app.post("/api/run", requireAuth, runLimit, async (req, res) => {
  const { code } = req.body ?? {};
  if (typeof code !== "string" || !code.trim()) {
    return res.status(400).json({ error: "No code sent" });
  }
  if (running >= MAX_RUNNING) {
    return res.status(503).json({ error: "Server busy, try again" });
  }
  running++;
  try {
    const result = await runCode(code);
    await db.insert(submissions).values({
      userId: req.userId,
      code,
      output: result.output.replaceAll("\0", ""),  // Postgres text cannot hold NUL
    });
    res.json(result);
  } finally {
    running--;
  }
});

app.get("/api/history", requireAuth, async (req, res) => {
  const rows = await db
    .select()
    .from(submissions)
    .where(eq(submissions.userId, req.userId))
    .orderBy(desc(submissions.id))
    .limit(10);
  res.json(rows);
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: "Something went wrong" });
});

// 127.0.0.1: only the reverse proxy can reach the API
app.listen(process.env.PORT || 3000, "127.0.0.1", () => console.log("API ready"));
```

---

## 7. The React frontend

### 7.1 Create it (laptop)

```bash
cd ..                       # back to coderunner/
npm create vite@latest web -- --template react
# if it offers to install and start now, answer No
cd web && npm install
```

### 7.2 `vite.config.js`

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: { proxy: { "/api": "http://127.0.0.1:3000" } },  // dev only
});
```

### 7.3 `src/App.jsx`

Replace the whole file. Also empty `src/index.css` so the template styles do not interfere.

```jsx
import { useState } from "react";

async function api(path, body, token) {
  const res = await fetch(`/api/${path}`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      ...(token && { Authorization: `Bearer ${token}` }),
    },
    body: JSON.stringify(body),
  });
  const data = await res.json().catch(() => ({ error: `Error ${res.status}` }));
  if (!res.ok) throw Object.assign(new Error(data.error || `Error ${res.status}`), { status: res.status });
  return data;
}

export default function App() {
  const [token, setToken] = useState(localStorage.getItem("token"));
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [code, setCode] = useState('console.log("Hello from the VPS");');
  const [output, setOutput] = useState("");
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");

  function signOut() {
    localStorage.removeItem("token");
    setToken(null);
  }

  async function login(path) {
    setError("");
    try {
      const data = await api(path, { email, password });
      localStorage.setItem("token", data.token);
      setToken(data.token);
    } catch (e) {
      setError(e.message);
    }
  }

  async function run() {
    setError("");
    setBusy(true);
    try {
      const data = await api("run", { code }, token);
      setOutput(data.output || "(no output)");
    } catch (e) {
      if (e.status === 401) signOut();
      setError(e.message);
    } finally {
      setBusy(false);
    }
  }

  const page = { maxWidth: 700, margin: "40px auto", padding: 16, fontFamily: "sans-serif" };
  const box = { display: "block", width: "100%", boxSizing: "border-box", marginBottom: 8, padding: 8 };

  if (!token) {
    return (
      <div style={page}>
        <h1>Code Runner</h1>
        <input style={box} placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} />
        <input style={box} type="password" placeholder="Password (8+ chars)" value={password}
          onChange={(e) => setPassword(e.target.value)} />
        <button onClick={() => login("signin")}>Sign in</button>{" "}
        <button onClick={() => login("signup")}>Sign up</button>
        <p style={{ color: "crimson" }}>{error}</p>
      </div>
    );
  }

  return (
    <div style={page}>
      <h1>Code Runner</h1>
      <textarea style={{ ...box, fontFamily: "monospace" }} rows={12} value={code}
        onChange={(e) => setCode(e.target.value)} />
      <button onClick={run} disabled={busy}>{busy ? "Running..." : "Run"}</button>{" "}
      <button onClick={signOut}>Sign out</button>
      <p style={{ color: "crimson" }}>{error}</p>
      <pre style={{ background: "#111", color: "#eee", padding: 12, whiteSpace: "pre-wrap" }}>{output}</pre>
    </div>
  );
}
```

> Keeping the token in `localStorage` is the simple option. For a serious product, use an `HttpOnly` cookie.

---

## 8. Run it locally

```bash
# laptop: a throwaway Postgres with Docker
docker run -d --name pg -e POSTGRES_USER=appuser -e POSTGRES_PASSWORD=dev \
  -e POSTGRES_DB=appdb -p 5432:5432 postgres:16

cd coderunner/api
npm run db:generate      # writes SQL files into api/drizzle/ (commit these)
npm run db:migrate       # creates the tables
npm run dev

# second terminal
cd coderunner/web && npm run dev      # open http://localhost:5173
```

Later, to change the database: edit `schema.js` → `db:generate` → `db:migrate`.

---

## 9. Deploy to VPS 1 with PM2

Before you start, the database must be ready: sections 4 and 5, with the test in 5.5 passing.

- **Part A (9.1 to 9.8):** everything needed to get the API running, including the Run button. Do these in order.
- **Part B (9.9 to 9.12):** things the API does not need in order to run. Do them after Part A works.

### Part A: get the API running

### 9.1 Install Node.js

```bash
# VPS 1
sudo apt install -y curl git
curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh
less nodesource_setup.sh                 # look before you run it as root
sudo -E bash nodesource_setup.sh
sudo apt install -y nodejs
node -v && which node                    # v26.x and /usr/bin/node
sudo npm install -g pm2
```

### 9.2 Push the code to GitHub

First create `.gitignore` in the `coderunner/` folder, so secrets and generated files stay out of Git:

```bash
# laptop, inside coderunner/
cat > .gitignore <<'EOF'
node_modules/
dist/
.env
.env.*
EOF
```

Create `api/ecosystem.config.cjs` (section 9.7) and `deploy.sh` (section 9.12) now, so they are in the first commit.

On github.com, click **New repository**, name it `coderunner`, choose **Public**, and do not add a README.

> **Public means anyone can read every file and every old commit.** Never commit `.env`, passwords, the `JWT_SECRET`, SSH keys or WireGuard keys. If a secret is ever pushed, change it immediately: deleting the file later does not remove it from history.

Then:

```bash
# laptop, inside coderunner/
git init -b main
git add .
git status                  # check: no .env and no node_modules in the list
git commit -m "Code runner app"
git remote add origin git@github.com:YOUR_GITHUB_USER/coderunner.git
git push -u origin main
```

If the push says `Permission denied (publickey)`, add your laptop's `~/.ssh/id_ed25519.pub` under GitHub **Settings → SSH and GPG keys**.

Commit `package-lock.json` (needed by `npm ci`) and `api/drizzle/` (the migrations).

| Command | Meaning |
|---|---|
| `git init -b main` | Start a repository with the branch `main` |
| `git add .` | Stage every file that is not ignored |
| `git commit -m` | Save a snapshot with a message |
| `git remote add origin` | Remember the GitHub address under the name `origin` |
| `git push -u origin main` | Upload, and make this the default for later `git push` |

### 9.3 Clone onto VPS 1

The repository is public, so the server can download it over HTTPS with no key or password.

```bash
# VPS 1, as deploy
sudo apt install -y git
sudo mkdir -p /var/www/coderunner
sudo chown deploy:deploy /var/www/coderunner
git clone https://github.com/YOUR_GITHUB_USER/coderunner.git /var/www/coderunner
ls /var/www/coderunner        # api  web  deploy.sh
```

| Command | Meaning |
|---|---|
| `apt install -y git` | Install Git |
| `mkdir -p` | Create the app folder |
| `chown deploy:deploy` | Let `deploy` write into it without `sudo` |
| `git clone URL FOLDER` | Download the repository and its history into the folder |

The server only **reads** from GitHub. You push from your laptop.

### 9.4 Production `.env`

```bash
# VPS 1
cd /var/www/coderunner/api
openssl rand -hex 32          # use as JWT_SECRET
nano .env
```

```ini
PORT=3000
DATABASE_URL=postgres://appuser:DB_PASSWORD@10.8.0.2:5432/appdb
JWT_SECRET=PASTE_THE_RANDOM_VALUE
AUTH_LIMIT=20
RUN_LIMIT=15
USE_SANDBOX_USER=true
NODE_ENV=production
```

```bash
chmod 600 .env
```

### 9.5 Install and migrate

```bash
# VPS 1
cd /var/www/coderunner/api
npm ci                  # install the exact versions in package-lock.json
npm run db:migrate      # create the tables on VPS 2
```

### 9.6 Set up the `runner` user

The API runs submitted code as a separate user called `runner`. Without these three steps the Run button fails.

**Step 1: create a user with nothing.** No home folder and no login.

```bash
# VPS 1
sudo useradd --system --no-create-home --shell /usr/sbin/nologin runner
```

| Part | Meaning |
|---|---|
| `useradd` | Create a user |
| `--system` | A service account, not a person |
| `--no-create-home` | No home folder |
| `--shell /usr/sbin/nologin` | Nobody can log in as this user |

**Step 2: create the run script.**

```bash
# VPS 1
sudo tee /usr/local/bin/run-js >/dev/null <<'EOF'
#!/bin/sh
cd /tmp
exec /usr/bin/timeout -s KILL 5 /usr/bin/node --permission --max-old-space-size=64 -
EOF
sudo chmod 755 /usr/local/bin/run-js
```

| Part | Meaning |
|---|---|
| `#!/bin/sh` | Run this file with the shell |
| `cd /tmp` | Start in a folder every user can enter |
| `exec` | Replace the shell with the next program |
| `timeout -s KILL 5` | Kill the code after 5 seconds, even in an endless loop |
| `--permission` | Node denies file access, child processes and worker threads (and, on Node 26, network) |
| `--max-old-space-size=64` | Limit the JavaScript heap to about 64 MB (not all memory) |
| `-` | Read the code from input |
| `chmod 755` | Root can edit it, everyone can run it |

**Step 3: let `deploy` run only that script as `runner`,** without a password.

```bash
# VPS 1
echo 'deploy ALL=(runner) NOPASSWD: /usr/local/bin/run-js ""' | sudo tee /etc/sudoers.d/runner
sudo chmod 440 /etc/sudoers.d/runner
sudo visudo -cf /etc/sudoers.d/runner      # must say: parsed OK
```

| Part | Meaning |
|---|---|
| `deploy ALL=(runner)` | `deploy` may act as the user `runner` |
| `NOPASSWD:` | No password prompt, because the API cannot type one |
| `/usr/local/bin/run-js ""` | Only this script, with no arguments |
| `chmod 440` | Read-only, as sudo expects |
| `visudo -cf` | Check the file for mistakes |

**Check it before going on:**

```bash
echo 'console.log("Hello world")' | sudo -n -u runner /usr/local/bin/run-js    # Hello world
```

### 9.7 `api/ecosystem.config.cjs`

Create it on your laptop and commit it. It reaches the server with `git clone` or `git pull`.

```js
module.exports = {
  apps: [
    {
      name: "coderunner-api",
      script: "src/server.js",
      cwd: "/var/www/coderunner/api",
      instances: 1,                 // KVM 1 has 1 vCPU
      exec_mode: "fork",
      max_memory_restart: "500M",
    },
  ],
};
```

### 9.8 Start the API and test it

```bash
# VPS 1, as deploy (not root, no sudo)
cd /var/www/coderunner/api
pm2 start ecosystem.config.cjs
pm2 status                                   # should say "online"
curl http://127.0.0.1:3000/api/health        # {"ok":true}
```

Now test the whole path: sign up, then run code.

```bash
# VPS 1
curl -s -X POST http://127.0.0.1:3000/api/signup -H "Content-Type: application/json" \
  -d '{"email":"me@test.com","password":"password123"}'

TOKEN=$(curl -s -X POST http://127.0.0.1:3000/api/signin -H "Content-Type: application/json" \
  -d '{"email":"me@test.com","password":"password123"}' | node -pe 'JSON.parse(require("fs").readFileSync(0)).token')

curl -s -X POST http://127.0.0.1:3000/api/run -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" -d '{"code":"console.log(\"Hello world\")"}'
# {"output":"Hello world\n","exitCode":0}
```

If something fails, read `pm2 logs coderunner-api --lines 50`. This test user has a weak password, so delete it or never reuse that password.

### Part B: after the API works

### 9.9 Start again after a reboot

```bash
# VPS 1
pm2 startup        # prints a "sudo env PATH=..." command: copy and run it
pm2 save           # remember the current process list
```

Reboot once (`sudo reboot`), log back in, and check `pm2 status`.

### 9.10 Build the frontend

The API runs without this. The website needs it, so do it before section 11 or 12.

```bash
# VPS 1
cd /var/www/coderunner/web
npm ci
npm run build       # creates web/dist, which Caddy or Nginx serves
```

### 9.11 Log rotation and everyday PM2 commands

```bash
# VPS 1
pm2 install pm2-logrotate                    # stop logs filling the disk
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
```

| Command | What it does |
|---|---|
| `pm2 restart coderunner-api --update-env` | Restart after code or `.env` changes |
| `pm2 stop coderunner-api` | Stop |
| `pm2 logs coderunner-api` | Follow the logs |
| `pm2 monit` | Live CPU and memory |
| `pm2 describe coderunner-api` | Paths, restarts, uptime |
| `pm2 flush` | Clear logs |

### 9.12 Updating later: `deploy.sh`

Put this file in the root of the repository, `coderunner/deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail          # stop at the first error

{                          # braces: bash reads the whole block before git changes this file
  cd /var/www/coderunner
  git pull --ff-only origin main

  cd api
  npm ci
  npm run db:migrate

  cd ../web
  npm ci
  npm run build

  cd ../api
  pm2 startOrReload ecosystem.config.cjs --update-env
  pm2 save

  # fail the deploy if the API does not answer
  curl -fsS --retry 5 --retry-delay 2 --retry-connrefused http://127.0.0.1:3000/api/health
  echo " deploy OK"
  exit
}
```

Your daily routine is now:

```bash
# laptop
git add . && git commit -m "Describe the change" && git push

# VPS 1
bash /var/www/coderunner/deploy.sh
```

Expect a few seconds of interruption while it rebuilds and restarts. Do not edit tracked files on the server, or `git pull` can refuse to update. Section 17 makes GitHub run this script for you.

---

## 10. Harden the code runner before going public

The Run button already works. These steps protect the server, so **finish them before section 11 or 12 puts the site online**.

### 10.1 Block all network for `runner`

Submitted code must not reach your database or attack other machines.

```bash
# VPS 1
sudo sed -i '0,/^COMMIT/s//-I ufw-before-output -m owner --uid-owner runner -j REJECT\nCOMMIT/' /etc/ufw/before.rules
sudo sed -i '0,/^COMMIT/s//-I ufw6-before-output -m owner --uid-owner runner -j REJECT\nCOMMIT/' /etc/ufw/before6.rules
sudo ufw reload
```

`sed -i` edits a file in place. Here it adds one firewall line before the first `COMMIT`, which rejects all outgoing traffic from `runner`, for IPv4 and then IPv6.

### 10.2 Prove the limits work

```bash
# VPS 1, as deploy
echo 'require("fs").readFileSync("/etc/passwd")' | sudo -n -u runner /usr/local/bin/run-js   # ERR_ACCESS_DENIED
echo 'while(true){}' | sudo -n -u runner /usr/local/bin/run-js; echo "exit $?"                # 137 after 5s
sudo -u runner curl -m 3 http://10.8.0.2:5432                                                # must fail
```

> **Limit of this design:** it is good for learning and trusted users. Node's permission model is not a full sandbox against hostile code. Before opening it to the public, run each submission in a throwaway container with gVisor, or a microVM such as Firecracker.

---

## 11. Reverse proxy A: Caddy

Caddy gets and renews HTTPS certificates **by itself**. Pick Caddy **or** Nginx; both want ports 80 and 443.

### 11.1 Install

```bash
# VPS 1
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

### 11.2 `/etc/caddy/Caddyfile`

```bash
sudo nano /etc/caddy/Caddyfile      # replace everything
```

```caddy
{
	email you@example.com
}

app.example.com {
	encode zstd gzip

	handle /api/* {
		reverse_proxy 127.0.0.1:3000
	}

	handle {
		root * /var/www/coderunner/web/dist
		try_files {path} /index.html
		file_server
	}

	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "DENY"
	}
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl enable --now caddy
sudo systemctl reload caddy
sudo journalctl -u caddy -n 50 --no-pager     # watch the certificate being issued
curl -I https://app.example.com
```

---

## 12. Reverse proxy B: Nginx + Certbot

If Caddy is running, stop it first:

```bash
sudo systemctl disable --now caddy
```

### 12.1 Install

```bash
# VPS 1
sudo apt install -y nginx certbot python3-certbot-nginx
```

### 12.2 `/etc/nginx/sites-available/coderunner`

```bash
sudo nano /etc/nginx/sites-available/coderunner
```

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    root /var/www/coderunner/web/dist;
    index index.html;
    client_max_body_size 32k;

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 15s;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/coderunner /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

### 12.3 Get the Let's Encrypt certificate

```bash
sudo certbot --nginx -d app.example.com --redirect -m you@example.com --agree-tos --no-eff-email
sudo certbot certificates
sudo certbot renew --dry-run                  # test automatic renewal
systemctl list-timers | grep certbot          # the renewal timer
```

Certbot edits your Nginx file to add the `443` block and the HTTP → HTTPS redirect.

| | Caddy | Nginx + Certbot |
|---|---|---|
| Certificates | Automatic, built in | Separate tool and timer |
| Config size | Small | Longer |
| Best for | Getting live quickly | Learning the common industry setup |

To switch back: `sudo systemctl disable --now nginx && sudo systemctl enable --now caddy`.

---

## 13. Monitor IOPS

**IOPS** = disk read and write operations per second. For a database, a busy disk often shows up as slow queries.

### 13.1 Live view (VPS 2)

```bash
sudo apt install -y sysstat iotop fio
lsblk                          # find your disk name: usually sda or vda
iostat -dx 2                   # refresh every 2 seconds, Ctrl+C to stop
sudo iotop -oPa                # which processes are doing the I/O
vmstat 2                       # "wa" column = CPU waiting for disk
df -h                          # free space
```

How to read `iostat`:

| Column | Meaning | Worry when |
|---|---|---|
| `r/s` + `w/s` | **IOPS** | Close to your measured maximum |
| `rkB/s`, `wkB/s` | Throughput | |
| `r_await`, `w_await` | Milliseconds per request | Stays above about 10 ms on NVMe |
| `%util` | Time the disk was busy | Near 100% **and** await is rising |

### 13.2 History

```bash
sudo sed -i 's/ENABLED="false"/ENABLED="true"/' /etc/default/sysstat
sudo systemctl enable --now sysstat
sudo systemctl restart sysstat
# after at least 20 minutes:
sar -d -p               # today's disk activity every 10 minutes
sar -b                  # tps = total I/O operations per second
```

### 13.3 Find your disk's maximum with `fio`

Run when the app is quiet. It writes a 1 GB test file.

```bash
mkdir -p ~/fiotest && cd ~/fiotest

# random read IOPS
fio --name=randread --rw=randread --bs=4k --size=1G --iodepth=32 \
    --ioengine=libaio --direct=1 --runtime=30 --time_based --group_reporting

# random write IOPS
fio --name=randwrite --rw=randwrite --bs=4k --size=1G --iodepth=32 \
    --ioengine=libaio --direct=1 --runtime=30 --time_based --group_reporting

cd ~ && rm -rf ~/fiotest
```

Note the `IOPS=` values. Providers may throttle sustained disk use, so do not run this over and over.

### 13.4 PostgreSQL's own view

```bash
sudo -u postgres psql -d appdb
```

```sql
-- I/O by process type
SELECT backend_type, context, reads, writes, extends, fsyncs,
       round(read_time::numeric, 1)  AS read_ms,
       round(write_time::numeric, 1) AS write_ms
FROM pg_stat_io
WHERE reads > 0 OR writes > 0
ORDER BY reads + writes DESC NULLS LAST;

-- Cache hit ratio (aim for about 99% on a small app)
SELECT round(100.0 * sum(blks_hit) / nullif(sum(blks_hit) + sum(blks_read), 0), 2) AS hit_pct
FROM pg_stat_database WHERE datname = 'appdb';

-- Queries reading the most from disk
SELECT calls, shared_blks_read, round(mean_exec_time::numeric, 2) AS avg_ms,
       left(query, 80) AS query
FROM pg_stat_statements
ORDER BY shared_blks_read DESC LIMIT 5;

-- Connections right now
SELECT state, count(*) FROM pg_stat_activity WHERE datname = 'appdb' GROUP BY state;
```

`/api/history` filters by `user_id`. When the table grows, add this index to `schema.js` to cut disk reads:

```js
// add `index` to the pg-core import, then give submissions a third argument:
// pgTable("submissions", { ...columns }, (t) => [index("submissions_user_idx").on(t.userId, t.id)]);
```

### 13.5 Simple IOPS logger with a warning

```bash
# VPS 2
sudo tee /usr/local/bin/iops-log >/dev/null <<'EOF'
#!/bin/sh
DISK=sda          # change to your disk from lsblk
LIMIT=3000        # set to about 70% of your fio result
IOPS=$(LC_ALL=C iostat -dxy "$DISK" 5 1 | awk -v d="$DISK" '
  $1=="Device" { for (i=1;i<=NF;i++) { if ($i=="r/s") r=i; if ($i=="w/s") w=i } }
  $1==d        { printf "%d", $r + $w }')
echo "$(date '+%F %T') iops=$IOPS" >> /var/log/iops.log
[ "${IOPS:-0}" -gt "$LIMIT" ] && logger -p user.warning "High disk IOPS: $IOPS"
exit 0
EOF
sudo chmod +x /usr/local/bin/iops-log
echo '* * * * * root /usr/local/bin/iops-log' | sudo tee /etc/cron.d/iops-log
```

```bash
tail -f /var/log/iops.log
journalctl -p warning --since today | grep IOPS
```

Each line is a 5-second sample once a minute, so short spikes can be missed. For graphs and alerts by email or chat, look at Netdata, or Prometheus + Grafana, reachable only through the tunnel.

---

## 14. Load testing

Only test servers you own. Keep `iostat -dx 2` open on VPS 2 and `pm2 monit` on VPS 1 while testing.

### 14.1 Raise the rate limits for the test

Otherwise you only measure `429 Too Many Requests`.

```bash
# VPS 1
cd /var/www/coderunner/api
sed -i 's/^AUTH_LIMIT=.*/AUTH_LIMIT=1000000/; s/^RUN_LIMIT=.*/RUN_LIMIT=1000000/' .env
pm2 restart coderunner-api
```

### 14.2 Run the tests (laptop)

```bash
npm install -g autocannon
BASE=https://app.example.com

# create a test user and keep the token
curl -s -X POST $BASE/api/signup -H "Content-Type: application/json" \
  -d '{"email":"load@test.com","password":"password123"}'
TOKEN=$(curl -s -X POST $BASE/api/signin -H "Content-Type: application/json" \
  -d '{"email":"load@test.com","password":"password123"}' | node -pe 'JSON.parse(require("fs").readFileSync(0)).token')

# 1. proxy + Node only: 50 connections, 30 seconds
autocannon -c 50 -d 30 $BASE/api/health

# 2. database reads
autocannon -c 20 -d 30 -H "Authorization=Bearer $TOKEN" $BASE/api/history

# 3. password hashing (CPU heavy)
autocannon -c 5 -d 20 -m POST -H "Content-Type=application/json" \
  -b '{"email":"load@test.com","password":"password123"}' $BASE/api/signin

# 4. code execution: spawns processes, writes to the DB
autocannon -c 2 -d 30 -m POST -H "Content-Type=application/json" \
  -H "Authorization=Bearer $TOKEN" -b '{"code":"console.log(1+1)"}' $BASE/api/run
```

With `-c` above 2 on test 4 you will see `503`. That is the `MAX_RUNNING` guard protecting the server.

**Read the results:** look at `Latency` (the p97.5 and p99 columns), `Req/Sec`, and the count of non-2xx responses and timeouts. Increase `-c` step by step until latency climbs sharply. That is your capacity.

### 14.3 Database only with `pgbench` (VPS 2)

```bash
sudo -u postgres createdb benchdb
sudo -u postgres pgbench -i -s 50 benchdb                  # about 750 MB of test data
sudo -u postgres pgbench -c 10 -j 1 -T 60 -P 5 benchdb     # read + write
sudo -u postgres pgbench -c 20 -j 1 -T 60 -P 5 -S benchdb  # read only
sudo -u postgres dropdb benchdb
```

`tps` is transactions per second. Compare it with the IOPS you see in `iostat` at the same moment.

### 14.4 Put the limits back

```bash
# VPS 1
cd /var/www/coderunner/api
sed -i 's/^AUTH_LIMIT=.*/AUTH_LIMIT=20/; s/^RUN_LIMIT=.*/RUN_LIMIT=15/' .env
pm2 restart coderunner-api
```

---

## 15. Backups

A self-hosted database is **your** job to back up.

```bash
# VPS 2
sudo mkdir -p /var/backups/pg && sudo chown postgres:postgres /var/backups/pg
sudo chmod 700 /var/backups/pg
echo '0 2 * * * postgres pg_dump -Fc appdb > /var/backups/pg/appdb-$(date +\%F).dump && find /var/backups/pg -name "*.dump" -mtime +7 -delete' \
  | sudo tee /etc/cron.d/pg-backup
```

Test a backup now, and test that it **restores**:

```bash
sudo -u postgres sh -c 'pg_dump -Fc appdb > /var/backups/pg/test.dump'
sudo -u postgres createdb restore_test
sudo -u postgres pg_restore -d restore_test --no-owner /var/backups/pg/test.dump
sudo -u postgres psql -d restore_test -c '\dt'
sudo -u postgres dropdb restore_test
```

A backup on the same server is lost with the server. Download copies regularly, or sync them to object storage:

```bash
# laptop
ssh -t deploy@DB_IP 'sudo cat /var/backups/pg/test.dump > ~/test.dump'
scp deploy@DB_IP:test.dump .
ssh deploy@DB_IP 'rm test.dump'
```

---

## 16. Troubleshooting

| Problem | Check |
|---|---|
| Locked out over SSH | Use the browser terminal in hPanel, then check `ufw status` and the Hostinger firewall |
| No WireGuard handshake | `sudo wg show`; keys swapped? UDP 51820 allowed in **both** firewalls? |
| `ECONNREFUSED 10.8.0.2:5432` | On VPS 2: `sudo ss -tlnp \| grep 5432`, then restart `postgresql@16-main` |
| `no pg_hba.conf entry` | The line in section 5.3 is missing or has the wrong IP |
| 502 Bad Gateway | `pm2 status`, `pm2 logs`, `curl 127.0.0.1:3000/api/health` |
| Run says `sudo: a password is required` | Redo section 9.6, step 3; PM2 must run as `deploy` |
| Certificate fails | `dig +short app.example.com`, ports 80 and 443 open, no stray `AAAA` record |
| Blank page | Was `npm run build` run? Does `web/dist/index.html` exist? |
| Disk full | `df -h`, `sudo du -xh /var \| sort -h \| tail` |

Useful logs:

```bash
pm2 logs coderunner-api
sudo journalctl -u caddy -f
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/postgresql/postgresql-16-main.log
```

---

## 17. Automate with GitHub Actions

Do this only after `bash deploy.sh` works by hand.

```text
git push → GitHub checks the code → connects to VPS 1 over SSH → runs deploy.sh
```

Pulling the code needs no key because the repository is public. GitHub Actions does need one key to log in to VPS 1 and start the deploy.

### 17.1 Create the Actions key

```bash
# laptop
ssh-keygen -t ed25519 -f ~/.ssh/actions_key -N "" -C "github-actions"
cat ~/.ssh/actions_key.pub
```

On VPS 1, add it to `deploy`'s allowed keys **with a restriction**:

```bash
# VPS 1, as deploy: replace the ssh-ed25519 part with your public key line
echo 'restrict,command="bash /var/www/coderunner/deploy.sh" ssh-ed25519 AAAA... github-actions' >> ~/.ssh/authorized_keys
```

`command=` means this key can only run the deploy script, whatever it asks for. `restrict` turns off terminals and port forwarding.

Test it from your laptop. It should deploy and then disconnect:

```bash
ssh -i ~/.ssh/actions_key -o IdentitiesOnly=yes deploy@APP_IP
```

### 17.2 Save the secrets

Get the server's identity, so GitHub can be sure it is talking to your VPS:

```bash
# laptop
ssh-keyscan -t ed25519 APP_IP
ssh-keyscan -t ed25519 APP_IP | ssh-keygen -lf -      # its fingerprint

# VPS 1: this fingerprint must match the one above
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

In the repository: **Settings → Secrets and variables → Actions → New repository secret**.

| Name | Value |
|---|---|
| `VPS_HOST` | `APP_IP` (the same text you gave `ssh-keyscan`) |
| `VPS_SSH_KEY` | The whole content of `~/.ssh/actions_key` (the **private** file) |
| `VPS_KNOWN_HOSTS` | The line printed by `ssh-keyscan -t ed25519 APP_IP` |

Port 22 must be open to anywhere in both VPS 1 firewalls, because GitHub's machines have changing IPs. Password login is already off.

### 17.3 The workflow file

Create `.github/workflows/deploy.yml` in the repository root:

```yaml
name: Test and deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:        # adds a "Run workflow" button

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 26

      - name: Check the API
        working-directory: api
        run: |
          npm ci
          for file in src/*.js; do node --check "$file"; done

      - name: Build the frontend
        working-directory: web
        run: |
          npm ci
          npm run build

  deploy:
    needs: check            # only if the checks passed
    if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    concurrency: production # never two deploys at once
    steps:
      - name: Set up SSH
        env:
          SSH_KEY: ${{ secrets.VPS_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.VPS_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          echo "$SSH_KEY" > ~/.ssh/key
          chmod 600 ~/.ssh/key
          echo "$KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Deploy
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
        run: ssh -i ~/.ssh/key "deploy@$VPS_HOST"
```

| Part | Meaning |
|---|---|
| `on` | When the workflow runs |
| `jobs` | `check` runs first, then `deploy` |
| `runs-on` | A temporary Ubuntu machine provided by GitHub |
| `uses` | A ready-made step: download the code, install Node |
| `run` | Normal shell commands |
| `secrets.*` | The values from 17.2, hidden in logs |

```bash
# laptop
git add .github && git commit -m "Add deploy workflow" && git push
```

Watch it in the repository's **Actions** tab. Standard GitHub-hosted runners are free for public repositories.

### 17.4 Rollback and safety

```bash
# laptop: undo the last commit with a new commit, which deploys automatically
git revert HEAD
git push
```

**Because the repository is public:**

- Keep server details and keys only in **Actions secrets**. They are not visible to people reading the repository.
- Pull requests from strangers' forks run the `check` job without your secrets, and the `deploy` job is skipped. Do not change the trigger to `pull_request_target`, which can expose secrets to their code.
- Read a pull request before merging it, including changes to `deploy.sh`, `package.json` and `.github/`. Merging into `main` runs it on your server.
- Actions logs are public too, so never `echo` a secret or `.env`.

This rolls back code, **not** database migrations. Anyone who can push to `main` can run code on your server, so protect your GitHub account with two-factor authentication.

| Problem | Check |
|---|---|
| `Permission denied (publickey)` in Actions | `VPS_SSH_KEY` is the private file, and the public line is in `authorized_keys` |
| `Host key verification failed` | `VPS_HOST` and `VPS_KNOWN_HOSTS` use the same IP |
| `git pull` refuses | On VPS 1 run `git status` and undo local edits |
| `npm ci` fails | Commit the updated `package-lock.json` |

---

## Final checklist

- [ ] Root login and password login disabled on both servers
- [ ] Hostinger firewall and UFW active on both
- [ ] Port 5432 unreachable from your laptop
- [ ] `.env` is `chmod 600` and not in Git
- [ ] No password or key appears anywhere in the public repository
- [ ] A push to `main` deploys through GitHub Actions
- [ ] Runner tests in section 10.2 behave as described
- [ ] HTTPS works with Caddy or Nginx
- [ ] App survives a reboot of both servers
- [ ] A backup has been restored successfully
- [ ] Rate limits restored after load testing