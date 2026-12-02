# Install guide: Nuggets on a home server

This guide puts Nuggets on a computer in your home (a spare PC or a mini PC) so everyone in the
house can use it from their phones and computers. It's written for someone who has heard of
Docker but hasn't used it. Every step is a block of text you **copy and paste** into the
server's terminal; you won't need to move files around or edit them in an editor.

Nuggets stays on your home network. Nothing here opens it to the internet, and you don't need
a domain name.

> **The short version:** install Docker, paste four blocks of commands, open
> `https://<your server's address>` and create the first admin. Then trust the server's
> certificate on each phone and computer once. Count on about 30–45 minutes.

---

## Contents

1. [What you need](#1-what-you-need)
2. [How the pieces fit](#2-how-the-pieces-fit)
3. [Give the server a fixed address](#3-give-the-server-a-fixed-address)
4. [Install Docker](#4-install-docker)
5. [Make the folders and secret files](#5-make-the-folders-and-secret-files)
6. [Set up the front door](#6-set-up-the-front-door)
7. [Start Nuggets](#7-start-nuggets)
   - [Option A: with Portainer (recommended)](#option-a-with-portainer-recommended)
   - [Option B: from the command line](#option-b-from-the-command-line)
8. [Create the first admin](#8-create-the-first-admin)
9. [Trust the certificate on each device](#9-trust-the-certificate-on-each-device)
10. [Next steps](#10-next-steps)
11. [Updating Nuggets](#11-updating-nuggets)
12. [When something goes wrong](#12-when-something-goes-wrong)

---

## 1. What you need

- **A computer that stays on**, with a 64-bit processor, running Ubuntu Server 24.04 or
  newer, or Debian 12 or newer. At least 4 GB of memory and 20 GB of free disk space. A mini
  PC or an old desktop works well.

  > **Which processors:** Nuggets' images are published for Intel and AMD processors
  > (*x86-64*) and for 64-bit ARM ones (*arm64*, such as a Raspberry Pi 4 or 5 with 4 GB or
  > more, running a 64-bit system). The project tests on Intel and AMD. To check a computer,
  > run `dpkg --print-architecture` on it: it should say `amd64` or `arm64`. A 32-bit system
  > (`armhf`, as 32-bit Raspberry Pi OS is) can't run Nuggets.

- **A way to type commands on it**: a keyboard and screen plugged into it, or SSH from another
  computer (`ssh yourname@192.168.1.50` in Windows Terminal, or in the Mac's Terminal).
- **Your router's admin page**, to give the server an address that doesn't change (step 3).

**How to paste into the terminal:** in Windows Terminal or PuTTY, right-click or press
**Ctrl+Shift+V**. On a Mac, press **Cmd+V**. Paste a whole block at once, and press **Enter**
if the last line doesn't run by itself. When a command asks for a password, it's your own
password on the server. Nothing appears on screen as you type it; that's normal.

---

## 2. How the pieces fit

Nuggets runs as a few **containers**. A container is a small, packaged program that Docker
downloads and runs, kept apart from the rest of the computer. You don't install Nuggets
itself; Docker downloads it.

| Container | What it does |
|---|---|
| `nuggets_postgres` | The database: every account, transaction and budget |
| `nuggets_backend` | The server: the app's logic and its connections to banks and email |
| `nuggets_frontend` | The web pages you see |
| `nuggets_dozzle` and `nuggets_socket_proxy` | A log viewer for when something goes wrong |
| `nuggets_caddy` | **The front door** (step 6): what your browser talks to |

**Why there's a front door.** Nuggets only signs people in over **HTTPS**, the padlock in the
browser. Its sign-in cookies are marked Secure, and browsers only send those over https. So
the app containers don't listen on the network themselves. A small web server called
**Caddy** does, on the usual ports 80 and 443. It makes an HTTPS certificate for your server's
address and passes each request to the right container.

The certificate is made by Caddy itself, not by a public authority, so at first your browser
won't recognize it. Step 9 has each device trust it once. After that the padlock shows as
normal, and the app can be installed on a phone's home screen.

---

## 3. Give the server a fixed address

The app's address is the server's IP address on your network, such as `https://192.168.1.50`.
If that address changes, the certificate stops matching and nobody can sign in. So first, give
the server an address that doesn't change.

1. On the server, find its current address:

   ```bash
   hostname -I
   ```

   The first number, such as `192.168.1.50`, is usually the one. Write it down.

2. In your router's admin page, find **DHCP reservation**. Routers also call it *address
   reservation*, *static lease* or *fixed IP*. Reserve that address for the server. Every
   router's page is different; search the web for your router's model and "DHCP
   reservation" if you can't find it.

This guide writes **`192.168.1.50`** wherever your address goes. Use your own.

---

## 4. Install Docker

Paste this on the server. It installs Docker with Docker's official install script, and
the small tools the next steps use:

```bash
sudo apt-get update && sudo apt-get install -y curl acl openssl
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

The last command should print **Hello from Docker!** If it does, Docker works.

> The install script runs as the server's administrator. It's Docker's own, from
> `get.docker.com`. If you'd rather read it before it runs, download it first with
> `curl -fsSL https://get.docker.com -o get-docker.sh`, look through it with
> `less get-docker.sh` (press **q** to leave), then run it with `sudo sh get-docker.sh`.

> This guide puts `sudo` before every `docker` command, so you don't need to change any
> groups. `sudo` runs a command as the server's administrator, and asks for your password.

---

## 5. Make the folders and secret files

Nuggets keeps its data in `/opt/nuggets`. It also needs a few **secrets**: long random
passwords that the containers share (the database passwords, the keys that sign people in, and
the key that encrypts your bank connection). This block makes all of them with random values.
You never type them, and they never leave the server.

Paste the whole block, from `sudo bash` to `SETUP`:

```bash
sudo bash <<'SETUP'
set -e
BASE=/opt/nuggets

# The folders: the database, uploads (receipts, documents), backups, scratch space, logs,
# the front door's files, and the secrets.
mkdir -p "$BASE/data/postgres" "$BASE/data/uploads" "$BASE/data/backups" \
         "$BASE/data/temp" "$BASE/data/logs" "$BASE/caddy/data" "$BASE/caddy/config" \
         "$BASE/secrets"

# The containers run as fixed users: 1001 for the app, 1999 for the database.
chown -R 1001:1001 "$BASE/data/uploads" "$BASE/data/backups" "$BASE/data/temp" "$BASE/data/logs"
chown -R 1999:1999 "$BASE/data/postgres"
chmod 700 "$BASE"/data/*
chown root:root "$BASE/secrets" && chmod 700 "$BASE/secrets"

# The secret files. A file that's already there is kept, so this block is safe to run again.
cd "$BASE/secrets"
for f in db_password app_db_password session_secret csrf_secret data_encryption_key; do
  [ -s "$f.txt" ] || openssl rand -base64 32 | tr -d '\n' > "$f.txt"
done
[ -s jwt_secret.txt ] || openssl rand -base64 64 | tr -d '\n' > jwt_secret.txt

# The log viewer's sign-in: user "admin" with a random password, shown once below.
if [ ! -s dozzle_users.yml ]; then
  DOZZLE_PASSWORD=$(openssl rand -base64 18)
  DOZZLE_IMAGE=amir20/dozzle:v11.4.2@sha256:08cd5230e21e364241f3dcf26191f293166f7835654eb7e41168b9c685f0947b
  docker pull -q "$DOZZLE_IMAGE" >/dev/null
  docker run --rm "$DOZZLE_IMAGE" generate admin --password "$DOZZLE_PASSWORD" > dozzle_users.yml
  echo
  echo "Log viewer sign-in:  admin  /  $DOZZLE_PASSWORD"
  echo "Save this password now. It isn't shown again."
  echo
fi

# Only root can read the secret files, plus the container users that need each one.
chown root:root ./*.txt dozzle_users.yml
chmod 600 ./*.txt dozzle_users.yml
setfacl -m u:1001:r ./*.txt dozzle_users.yml
setfacl -m u:1999:r db_password.txt

# The two networks the containers share. These are made once, and the stacks join them.
docker network create frontend >/dev/null 2>&1 || true
docker network create admin >/dev/null 2>&1 || true

echo "Done: /opt/nuggets is ready."
SETUP
```

It ends with **Done: /opt/nuggets is ready.** Above that it shows the **log viewer's
password**: save it in your password manager.

**Keep a copy of one secret off the server.** `data_encryption_key` encrypts your bank and
email connections. If the server's disk dies and you restore a backup onto a new server, the
restored data needs this key. Show it with this command, and copy it into your password
manager (and nowhere else):

```bash
sudo cat /opt/nuggets/secrets/data_encryption_key.txt; echo
```

---

## 6. Set up the front door

This writes Caddy's settings. **Change the first line to your server's address** before you
paste, then paste the whole block:

```bash
NUGGETS_IP=192.168.1.50

sudo tee /opt/nuggets/caddy/Caddyfile >/dev/null <<EOF
{
	# Caddy makes its own certificate authority. Don't try to add it to this server's trust store.
	skip_install_trust
	# A browser doesn't say which site it wants when the address is a number: use this one.
	default_sni ${NUGGETS_IP}
}

# Plain http: hands out the certificate for devices to trust (step 9), and sends everything
# else to https.
http://${NUGGETS_IP} {
	handle /nuggets-certificate.crt {
		root * /data/caddy/pki/authorities/local
		rewrite * /root.crt
		header Content-Type application/x-x509-ca-cert
		file_server
	}
	handle {
		redir https://{host}{uri} permanent
	}
}

# The app, over https with Caddy's own certificate.
https://${NUGGETS_IP} {
	tls internal
	@backend path /api/* /.well-known/*
	handle @backend {
		reverse_proxy nuggets_backend:5000
	}
	handle {
		reverse_proxy nuggets_frontend:3000
	}
}
EOF

sudo cat /opt/nuggets/caddy/Caddyfile
```

It prints the file back, with your address in three places. If you see `default_sni`,
`http://` and `https://` followed by nothing, the first line wasn't set: paste the block again.

---

## 7. Start Nuggets

There are two ways to run the containers. Choose one:

- **Option A: Portainer** gives you a web page for Docker. You can see each container, start
  and stop it, read its logs, and update Nuggets with a click. If you're new to Docker, this
  is the easier way to live with the install. It's what this guide recommends.
- **Option B: the command line**, with four more pasted commands and nothing else installed.

### Option A: with Portainer (recommended)

**1. Install Portainer.** Paste:

```bash
sudo docker volume create portainer_data
sudo docker run -d --name portainer --restart=always -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data \
  portainer/portainer-ce:lts
```

> Portainer controls Docker, and so the whole server: whoever signs in to it can do anything
> on this computer. Give its admin a strong password of its own, and keep it in your password
> manager.

**2. Open it** at `https://192.168.1.50:9443` within **five minutes**: Portainer stops
waiting for its first sign-in after that. The browser warns that the connection isn't
private, because Portainer also makes its own certificate. Choose **Advanced**, then
**Proceed to … (unsafe)** in Chrome or **Continue to … (unsafe)** in Edge. In Safari, choose
**Show Details → visit this website → Visit Website**.

The first screen asks for a **setup token**, which Portainer writes in its log. Show it:

```bash
sudo docker logs portainer 2>&1 | grep -o 'setup_token=[^ ]*' | tail -1
```

Paste the part after `setup_token=`. Then create Portainer's admin user with a strong password.
Choose **Get Started**, then on the Home page choose the **local** environment: **Stacks** is
in its menu.

If the five minutes ran out, Portainer says it timed out. Run `sudo docker restart portainer`,
show the token again (a restart makes a new one), and start over.

**3. Add the Nuggets stack.** A *stack* is a set of containers that Portainer starts together.

1. Choose **Stacks → Add stack**, and name it `nuggets`.
2. Under **Build method**, keep **Web editor**.
3. In another browser tab, open the
   [newest release](https://github.com/plushcap/nuggetsbudgets/releases/latest) and note its
   version, without the `v`: **3.17.0**, say. Then open this address, with that version in
   place of `3.17.0`:
   <https://raw.githubusercontent.com/plushcap/nuggetsbudgets/v3.17.0/docker-compose.portainer.yml>.
   It's the stack file as that release made it. Select all of it (**Ctrl+A**, or **Cmd+A** on
   a Mac), copy it, and paste it into the web editor.
4. Under **Environment variables**, choose **Advanced mode**, and paste these lines. Change
   the version on the first line to the release's, and the address on the second to yours:

   ```text
   NUGGETS_IMAGE_TAG=3.17.0
   DOMAIN_URL=https://192.168.1.50
   SECRETS_BASE_PATH=/opt/nuggets/secrets
   POSTGRES_DATA_PATH=/opt/nuggets/data/postgres
   UPLOADS_PATH=/opt/nuggets/data/uploads
   BACKUPS_PATH=/opt/nuggets/data/backups
   TEMP_PATH=/opt/nuggets/data/temp
   LOGS_PATH=/opt/nuggets/data/logs
   ```

5. Choose **Deploy the stack**. The first deploy downloads about 1.5 GB, which takes a few
   minutes. Under **Containers**, wait until `nuggets_backend` shows **healthy**. That can
   take a minute or two after it starts.

**4. Add the front door stack.** Choose **Stacks → Add stack** again, name it
`nuggets-front-door`, and paste this into the web editor. It needs no environment variables:

```yaml
services:
  caddy:
    image: caddy:2
    container_name: nuggets_caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /opt/nuggets/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - /opt/nuggets/caddy/data:/data
      - /opt/nuggets/caddy/config:/config
    networks:
      - frontend

networks:
  frontend:
    external: true
```

Choose **Deploy the stack**, then go to [step 8](#8-create-the-first-admin).

### Option B: from the command line

**1. Download the Nuggets stack file**, and write its settings. Change the first line to
your address, and the second to the version of the
[newest release](https://github.com/plushcap/nuggetsbudgets/releases/latest), without the
`v`. Then paste:

```bash
NUGGETS_IP=192.168.1.50
NUGGETS_VERSION=3.17.0

sudo curl -fsSL -o /opt/nuggets/docker-compose.yml \
  "https://raw.githubusercontent.com/plushcap/nuggetsbudgets/v${NUGGETS_VERSION}/docker-compose.portainer.yml"

sudo tee /opt/nuggets/.env >/dev/null <<EOF
NUGGETS_IMAGE_TAG=${NUGGETS_VERSION}
DOMAIN_URL=https://${NUGGETS_IP}
SECRETS_BASE_PATH=/opt/nuggets/secrets
POSTGRES_DATA_PATH=/opt/nuggets/data/postgres
UPLOADS_PATH=/opt/nuggets/data/uploads
BACKUPS_PATH=/opt/nuggets/data/backups
TEMP_PATH=/opt/nuggets/data/temp
LOGS_PATH=/opt/nuggets/data/logs
EOF

sudo cat /opt/nuggets/.env
```

Check the first two lines it prints: `NUGGETS_IMAGE_TAG=` with the release's version, and
`DOMAIN_URL=https://` with your address.

**2. Write the front door's stack file:**

```bash
sudo tee /opt/nuggets/caddy/docker-compose.yml >/dev/null <<'EOF'
services:
  caddy:
    image: caddy:2
    container_name: nuggets_caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /opt/nuggets/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - /opt/nuggets/caddy/data:/data
      - /opt/nuggets/caddy/config:/config
    networks:
      - frontend

networks:
  frontend:
    external: true
EOF
```

**3. Start both.** The first start downloads about 1.5 GB, which takes a few minutes:

```bash
cd /opt/nuggets && sudo docker compose up -d
cd /opt/nuggets/caddy && sudo docker compose up -d
```

**4. Wait for the backend to be ready.** Run this until `nuggets_backend` says
**(healthy)**. That can take a minute or two:

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
```

The containers restart by themselves when the server reboots.

---

## 8. Create the first admin

A new install has no users. The first account becomes the admin, so the setup page also asks
for a one-time **setup token**, which only someone with access to the server can read. Have the
server make one:

```bash
sudo docker exec nuggets_backend node dist/scripts/setup-token.js
```

The token is the **last line** it prints: 64 letters and numbers.

Now open `https://192.168.1.50` on a computer. The browser warns that the connection isn't
private, because you haven't trusted the certificate yet (step 9). For now, choose
**Advanced**, then **Proceed to … (unsafe)** in Chrome or **Continue to … (unsafe)** in Edge.
In Safari, choose **Show Details → visit this website → Visit Website**. Nuggets shows its
setup page: enter the token, then your name, email address and a password. That's the
deployment's first admin.

Only the newest token works: each one replaces the one before it, and restarting the backend
makes a new one. If the page says the token isn't valid, make a new one with the command
above. Once the first admin exists, the token stops working. Do this soon after the install:
until then, anyone on your network who opens the page can see that the install hasn't been
claimed. They can't claim it without the token.

---

## 9. Trust the certificate on each device

Do this once on every phone, tablet and computer that will use Nuggets. Afterwards the warning
is gone. Phones can then add Nuggets to the home screen and get its notifications, which a
browser refuses while it doesn't trust the certificate.

The certificate's address is `http://192.168.1.50/nuggets-certificate.crt`. Use plain
`http://` for this one address: it's the file devices need before they can trust https.

**What you're trusting.** The file is Caddy's own certificate authority, made for this server
alone. A device that trusts it accepts any certificate that authority signs, for **any**
website, not only Nuggets. Its private key stays in `/opt/nuggets/caddy/data` on the server,
so keep the server and that folder private, and remove the certificate from a device that
leaves the household.

**Check it's the right file (recommended).** Because the file comes over plain http, someone
else on your network could, in principle, hand a device a different one. Before you trust it,
compare its fingerprint with the one on the server. Show the server's:

```bash
sudo openssl x509 -noout -fingerprint -sha256 \
  -in /opt/nuggets/caddy/data/caddy/pki/authorities/local/root.crt
sudo openssl x509 -noout -fingerprint -sha1 \
  -in /opt/nuggets/caddy/data/caddy/pki/authorities/local/root.crt
```

Each device below says where it shows the fingerprint. The two should be the same, letter for
letter. If they aren't, don't trust the file: download it again, from a device you trust,
and ask for help if they still differ.

**iPhone and iPad**

1. Open the address in **Safari**. It says the website is trying to download a configuration
   profile: choose **Allow**.
2. Within 8 minutes (a profile that isn't installed by then is removed), open **Settings**.
   Choose **Profile Downloaded** near the top. To check the fingerprint, choose **More
   Details**, then the certificate: compare its **SHA-256** fingerprint with the server's.
   Then choose **Install**, and enter your passcode.
3. Go to **Settings → General → About → Certificate Trust Settings**, and turn on the switch
   for **Caddy Local Authority - 2026 ECC Root** (the year is when it was made).

**Android** (the menu names vary by maker)

1. Open the address in **Chrome**. It downloads the file.
2. Open **Settings → Security & privacy → More security settings → Encryption & credentials →
   Install a certificate → CA certificate**. On a Samsung, it's **Settings → Security and
   privacy → Other security settings → Install from device storage → CA certificate**. Or
   search Settings for **CA certificate**. Android asks you to set a screen lock first if the
   phone has none.
3. Choose **Install anyway**, and pick the downloaded `nuggets-certificate.crt`. Android
   doesn't show the fingerprint before installing; check the file on a computer first if you
   want to be sure.

**Windows**

1. Download the file in your browser, and open it from the Downloads folder. To check it,
   open the **Details** tab: its **Thumbprint** is the server's SHA-1 fingerprint, without the
   colons.
2. On the **General** tab, choose **Install Certificate → Current User → Next**, then **Place
   all certificates in the following store → Browse → Trusted Root Certification Authorities
   → OK**. Choose **Next → Finish**, then **Yes** to the security warning.
3. Close every browser window and open the browser again. Chrome and Edge use this store.
   Firefox does too, unless someone has changed its settings.

**Mac**

1. Download the file, and drag it from the Downloads folder onto **Keychain Access** (in
   Applications → Utilities). It's added to the **login** keychain.
2. In Keychain Access, double-click **Caddy Local Authority - 2026 ECC Root**. Under
   **Details**, compare its **SHA-256** fingerprint with the server's. Open **Trust**, and set
   **When using this certificate** to **Always Trust**. Close the window, and enter your Mac's
   password.
3. Quit the browser and open it again.

Now open `https://192.168.1.50`: the padlock shows, with no warning.

> **Keep `/opt/nuggets/caddy/data`.** It holds the certificate authority that every device
> now trusts. Caddy renews the server's own certificate by itself. If that folder is deleted,
> Caddy makes a new authority, and every device has to trust it again.

---

## 10. Next steps

Sign in with the admin you just made, and set up the household:

- **Your time zone:** Settings → General. It decides what "today" is for budgets and bills.
- **Backups:** Settings → Backups. Backups are encrypted to your own backup keys; see
  [[Backups]] and [[Backup keys|Backup-keys]]. Set them up before you rely on Nuggets.
- **Your bank:** Settings → Bank connection connects through SimpleFin.
- **Email:** Settings → Email delivery takes your mail server's settings.
- **Your family:** three steps for each person.
  1. Make them an account: **Settings → Users → Add user**, with a temporary password they
     change when they first sign in.
  2. Invite them to the family's organization: **Settings → Organization → Invite member**
     gives a one-time link to send them. They open it signed in, and accept.
  3. Add them to the ledger: **Settings → Ledger & members**.

  Adding a user, inviting someone, setting a password or making someone an admin asks for
  **your own password again** if you haven't entered it in the last five minutes. That's on
  purpose: someone who borrowed your signed-in browser can't give themselves a way in.

Then set up your accounts and your first month: see [[How Nuggets budgets|How-Nuggets-budgets]]
and [[Recommended accounts|Recommended-accounts]].

**Passkeys** need a name rather than a number for the address, so they don't work at
`https://192.168.1.50`. Sign in with a password. A later guide covers giving the server a
name on your network.

**The log viewer** (Dozzle) is at `http://192.168.1.50:3200`. Sign in with `admin` and the
password from step 5. It shows what each container is doing, which helps when something goes
wrong. It's plain http, so its password crosses your home network unencrypted. If you'd
rather keep it on the server only, add `DOZZLEPORT=127.0.0.1:3200` to the environment
variables and apply the change (see [step 12](#12-when-something-goes-wrong)). Then reach it
from your computer through SSH: run `ssh -L 3200:localhost:3200 yourname@192.168.1.50`, and
open `http://localhost:3200` while that window stays open.

---

## 11. Updating Nuggets

A new release of Nuggets is a new set of images. Updating downloads them and restarts the
containers, and your data stays. The backend brings the database up to date as it starts.
Make a backup first: **Settings → Backups → Create backup**. It needs a backup key, set up
in step 10.

Your stack stays on the release it names (`NUGGETS_IMAGE_TAG`) until you choose to move. The
[releases page](https://github.com/plushcap/nuggetsbudgets/releases) says what changed in
each release, and what to do before an upgrade when there's anything. To update, take the
new release's version, without the `v` (**3.18.0**, say):

**With Portainer:** open **Stacks → nuggets → Editor**.

1. Open the new release's stack file, with its version in the address:
   `https://raw.githubusercontent.com/plushcap/nuggetsbudgets/v3.18.0/docker-compose.portainer.yml`.
   Copy all of it, and paste it into the editor in place of what's there.
2. Change `NUGGETS_IMAGE_TAG` in the environment variables to the new version (add it, if
   your stack was set up without it). Leave the others as they are.
3. Choose **Update the stack**, turn on **Re-pull image and redeploy**, then **Update**.

**From the command line** (change the version on the first line):

```bash
NUGGETS_VERSION=3.18.0
cd /opt/nuggets && sudo curl -fsSL -o docker-compose.yml \
  "https://raw.githubusercontent.com/plushcap/nuggetsbudgets/v${NUGGETS_VERSION}/docker-compose.portainer.yml" \
  && sudo sed -i '/^NUGGETS_IMAGE_TAG=/d' .env \
  && printf '\nNUGGETS_IMAGE_TAG=%s\n' "$NUGGETS_VERSION" | sudo tee -a .env >/dev/null \
  && sudo docker compose pull && sudo docker compose up -d
```

If the version is mistyped, the download fails and nothing is changed.

> **Only ever move forward.** Never set `NUGGETS_IMAGE_TAG` to a release older than the one
> you run: each release brings the database up to its own version, and an older release
> refuses to start on it. To go back, restore the backup you made before the update, on the
> release it was made with.

---

## 12. When something goes wrong

**First, look at the backend's last lines.** Most problems explain themselves there:

```bash
sudo docker logs --tail 50 nuggets_backend
```

| What you see | What to do |
|---|---|
| The browser can't reach `https://192.168.1.50` at all | Check the front door is running: `sudo docker ps` should list `nuggets_caddy`. If it doesn't, start it (step 7). |
| The browser says the **secure connection failed**, or `curl` says `tlsv1 alert internal error` | The Caddyfile doesn't have this server's address after `default_sni`. Paste step 6 again with the right address, then `sudo docker restart nuggets_caddy`. |
| **502 Bad Gateway** or a blank page | The backend isn't ready yet, or has stopped. Wait a minute, then check `sudo docker ps` and the backend's log. |
| Deploying fails with `manifest unknown` or `not found` for a `nuggets-` image | `NUGGETS_IMAGE_TAG` names no release. Check it against the releases page: the version without the `v`, such as `3.17.0`. |
| Deploying fails with `no matching manifest` | The server runs a 32-bit system (step 1). Install the 64-bit version of its operating system. |
| Deploying fails with `bind source path does not exist` | A secret file is missing. Paste step 5 again: it keeps what's already there. |
| Deploying fails with `network frontend declared as external, but could not be found` | Make the networks: `sudo docker network create frontend` and `sudo docker network create admin`. |
| Deploying fails with `range of CPUs is from 0.01 to 1.00` | The server has one processor. Add `POSTGRES_CPU_LIMIT=1` to the environment variables, then apply the change (below). |
| The backend's log says `DOMAIN_URL must be an https:// address` | `DOMAIN_URL` has to start with `https://`. Fix it in the environment variables, then apply the change (below). |
| Caddy doesn't start, with `address already in use` or `port is already allocated` for port 80 or 443 | Something else on the server already uses that port, often another web server. Stop that program, or ask for help on the project's GitHub page. |
| Sign-in fails, or the page keeps returning to sign-in | Open the app at exactly the address in `DOMAIN_URL`, with `https://`. Also check the server's clock: run `date`, which should show the right time. |
| The server's address changed | Reserve the address on the router (step 3). Or paste step 6 again with the new address, change `DOMAIN_URL` to it and apply the change (below), and restart Caddy. Devices keep trusting the certificate. |

**Applying a changed environment variable.** Restarting a container doesn't read new
settings. In Portainer, open **Stacks → nuggets → Editor**, change the variable, and choose
**Update the stack**. From the command line, change it in `/opt/nuggets/.env`
(`sudo nano /opt/nuggets/.env`; **Ctrl+O**, **Enter** to save, **Ctrl+X** to leave), then:

```bash
cd /opt/nuggets && sudo docker compose up -d
```

To restart everything (after a Caddyfile change, say):

```bash
sudo docker restart nuggets_backend nuggets_frontend nuggets_caddy
```

Back to [[Installation and Setup|Installation-and-Setup]].
