# Backup keys: making them and keeping them safe

Nuggets encrypts every backup with [age](https://age-encryption.org) to your **backup keys**.
A backup key is a key pair:

- the **public key** (`age1pq1…`, very long) is stored on your Nuggets server, which uses it
  to encrypt each backup;
- the **private key** (`AGE-SECRET-KEY-PQ-1…`, one short line) is the only thing that opens
  those backups. It lives in a small text file that **you** keep. The server never sees it,
  not even when you restore.

So the server can't read the backups it makes, and neither can anyone who steals a backup
file, your OneDrive or the server's disk. The other side of that: **if you lose every private
key, no one can open your backups, Nuggets included.** That's why this page asks for two keys.

> **The short version:** make two backup keys. Keep one key file in your password manager,
> and the other offline (an encrypted USB stick, or printed and put away). Never keep a key
> file next to your backups.

---

## Contents

1. [What a key file looks like](#1-what-a-key-file-looks-like)
2. [Option A: make the key on the Backup page (any computer)](#2-option-a-make-the-key-on-the-backup-page-any-computer)
3. [Option B: make the key with age on your own computer](#3-option-b-make-the-key-with-age-on-your-own-computer)
   - [Windows 11](#windows-11)
   - [macOS](#macos)
   - [Linux](#linux)
4. [Where to keep the key files](#4-where-to-keep-the-key-files)
5. [Check your keys now and then](#5-check-your-keys-now-and-then)
6. [Using a key to verify or restore](#6-using-a-key-to-verify-or-restore)
7. [Opening a backup without Nuggets](#7-opening-a-backup-without-nuggets)
8. [If a key is lost or seen by someone else](#8-if-a-key-is-lost-or-seen-by-someone-else)
9. [Post-quantum or classic? Hardware keys?](#9-post-quantum-or-classic-hardware-keys)

---

## 1. What a key file looks like

Whichever way you make it, the private key file is three lines of text, in the format
`age-keygen` writes:

```text
# created: 2026-11-13T12:00:00Z
# public key: age1pq1…(about 1,950 more characters)
AGE-SECRET-KEY-PQ-1…(about 60 more characters)
```

The first two lines are comments. The third line is the private key: it alone opens the
backups, so treat the whole file like the master password to your finances.

## 2. Option A: make the key on the Backup page (any computer)

The easiest way, on Windows, macOS or Linux alike: the key pair is made inside your browser,
and only the public key is sent to the server.

1. Sign in as a deployment admin and open **Settings → Backups**, on its **Keys** tab.
2. Under **Backup keys**, choose **Make a key here**.
3. Give it a name that says where you'll keep it, such as *Password manager*.
4. Leave **Post-quantum (recommended)** selected (see [§9](#9-post-quantum-or-classic-hardware-keys)
   if you're unsure), and choose **Make the key**.
5. Your browser downloads the private key file, named like
   `nuggets-backup-key-password-manager.txt`, usually into your **Downloads** folder.
   **Move it now** to where you'll keep it ([§4](#4-where-to-keep-the-key-files)).
6. Back on the page, choose **Choose the saved file** and pick the file you just saved. The
   page checks that it opens the key it made, and only then sends the public key to the server.
7. Confirm your password or passkey when asked. The key now shows in the list as **checked**.

Then **do it again** for your spare key (name it, say, *Offline spare*), and store that one
somewhere else.

Finally, delete any copy left in **Downloads** (and empty the Recycle Bin or Trash).

## 3. Option B: make the key with age on your own computer

If you'd rather the key pair never exists in a browser at all, make it with the `age-keygen`
command and give Nuggets only the public key. You need **age 1.3 or later** for post-quantum
keys. Older versions (such as the one Ubuntu 24.04 ships, 1.1.1) can only make and open classic
keys.

The steps are the same everywhere:

1. Install age (per system, below), and check it: `age --version` should print `v1.3.0` or
   later.
2. Make the key file: `age-keygen -pq -o nuggets-backup-key.txt`
3. Print its public key: `age-keygen -y nuggets-backup-key.txt`
4. In Nuggets (**Settings → Backups**, **Keys** tab), under **Backup keys**, choose **Add a public key**, give it a name, paste the
   public key (the whole `age1pq1…` line), and choose **Add key**. Confirm your password or
   passkey.
5. The key shows as **not checked** until you prove the private key matches it: choose
   **Check a key** and pick the key file. This runs in your browser and sends nothing.

### Windows 11

**Install age.** Open **Terminal** (or PowerShell) and run:

```powershell
winget install --id FiloSottile.age
```

Close the terminal and open a new one, so it finds the new commands, then check the version:

```powershell
age --version
```

Other ways, if you use them: Scoop (`scoop bucket add extras` then `scoop install age`),
Chocolatey (`choco install age.portable`), or the `windows-amd64` zip from
[age's releases](https://github.com/FiloSottile/age/releases).

**Make the key** in a folder that is **not** synced to OneDrive. Windows 11 often backs up
*Desktop*, *Documents* and *Pictures* to OneDrive on its own, and your Nuggets backups may go to
OneDrive too: the key must never sit beside them. A folder of its own in your user profile is
fine for a moment:

```powershell
mkdir $env:USERPROFILE\nuggets-keys
cd $env:USERPROFILE\nuggets-keys
age-keygen -pq -o nuggets-backup-key.txt
age-keygen -y nuggets-backup-key.txt
```

The last command prints the public key: select it and copy it into **Add a public key**.

Then move the key file to its home ([§4](#4-where-to-keep-the-key-files)) and delete the
folder: `cd ~` then `Remove-Item -Recurse $env:USERPROFILE\nuggets-keys`.

> **PowerShell and binary files:** when you decrypt a backup on Windows, always write the result
> with age's `-o` option (as in [§7](#7-opening-a-backup-without-nuggets)), never with `>`.
> Windows PowerShell's `>` re-encodes output as text and corrupts a binary file.

### macOS

**Install age** with [Homebrew](https://brew.sh):

```bash
brew install age
age --version
```

(MacPorts users: `sudo port install age`.)

**Make the key** in your home folder, readable only by you. Avoid *Desktop* and *Documents* if
iCloud Drive's "Desktop & Documents Folders" is on, since they sync to iCloud:

```bash
mkdir -m 700 ~/nuggets-keys
cd ~/nuggets-keys
age-keygen -pq -o nuggets-backup-key.txt
age-keygen -y nuggets-backup-key.txt | pbcopy
```

The last line copies the public key to the clipboard: paste it into **Add a public key**.

Then move the key file to its home ([§4](#4-where-to-keep-the-key-files)) and remove the
folder: `rm -r ~/nuggets-keys`. Check that no copy is in *Downloads*, and empty the Trash.

### Linux

**Install age 1.3 or later.** Distributions differ:

- **Ubuntu 24.04 and older Debian:** the `age` package is too old for post-quantum keys. Use
  age's own release binary (below), or [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux)
  (`brew install age`).
- **Other distributions:** your package manager may already have 1.3. Install it and check
  `age --version`; if it prints anything older than `v1.3.0`, use the release binary.

The release binary, checked before it's used (replace `amd64` with `arm64` on an ARM machine,
and the version with the newest one):

```bash
cd "$(mktemp -d)"
curl -fsSLO https://github.com/FiloSottile/age/releases/download/v1.3.2/age-v1.3.2-linux-amd64.tar.gz
sha256sum age-v1.3.2-linux-amd64.tar.gz
```

Compare the printed checksum with the one GitHub shows for that file on the
[release page](https://github.com/FiloSottile/age/releases) (each download lists its SHA-256).
Only if they match:

```bash
tar -xzf age-v1.3.2-linux-amd64.tar.gz
sudo install -m 755 age/age age/age-keygen /usr/local/bin/
age --version
```

**Make the key**, readable only by you:

```bash
mkdir -m 700 ~/nuggets-keys
cd ~/nuggets-keys
umask 077
age-keygen -pq -o nuggets-backup-key.txt
age-keygen -y nuggets-backup-key.txt
```

Copy the printed public key into **Add a public key**. Then move the key file to its home
([§4](#4-where-to-keep-the-key-files)) and remove the folder: `rm -r ~/nuggets-keys`.

## 4. Where to keep the key files

Keep each key in a different place, so one mishap can't take both.

**Key 1: your password manager.** Most can hold a file attachment or a secure note:

- attach `nuggets-backup-key-….txt` to an entry named, say, *Nuggets backup key*; or
- create a secure note and paste the file's text into it (all three lines; the
  `AGE-SECRET-KEY-…` line is the part that matters).

Make sure the password manager itself is backed up or synced to more than one device: a key
in a vault you can't open is a lost key.

**Key 2: offline.** Any of these:

- **An encrypted USB stick**, kept somewhere safe at home:
  - Windows 11 Pro, Enterprise or Education: right-click the drive in File Explorer →
    *Turn on BitLocker* (BitLocker To Go). Windows 11 Home can open such a drive but not make
    one: use another computer, or [VeraCrypt](https://veracrypt.fr).
  - macOS: Disk Utility → *Erase* → format *APFS (Encrypted)*, or right-click the drive in
    Finder → *Encrypt*.
  - Linux: a LUKS-encrypted partition (GNOME Disks → *Format Partition* → *Password protect
    volume (LUKS)*).
- **On paper.** The private key line is short enough to print or write down. Keep the paper
  where you'd keep a passport. To use it, type the line into a new text file (the comment lines
  are optional).

**Never:**

- keep a key file in the same OneDrive, iCloud, Dropbox or folder as your backups;
- email it to yourself, put it in a chat, a ticket, or a shared document;
- commit it to a git repository, or paste it into any website but your own Nuggets' Backup
  page (which keeps it in your browser);
- leave copies in *Downloads*, on the Desktop, or in the Recycle Bin/Trash.

## 5. Check your keys now and then

Once or twice a year, and after moving a key somewhere new:

1. **Settings → Backups → Keys → Check a key**, and choose the key file (or
   paste the key). It says which backup key it is, and marks it **checked**. Nothing is sent.
2. **Verify a recent backup** with that key: choose **Verify** on a backup in *Backup history*.
   Nuggets restores it into a scratch database, checks it and throws the copy away, while
   everything keeps running. A backup you've verified is one you know you can restore.

## 6. Using a key to verify or restore

When you choose **Verify** or **Restore**, Nuggets asks for a key: choose the key file, or
paste the private key. It stays in your browser: the page uses it to open the backup's header
and sends the server only a one-time key for that single backup. A wrong key is caught there,
before anything is uploaded.

Any of your backup keys works for the backups made **after** it was added. A key added later
doesn't open older backups, and a key you removed still opens the backups made while it was
listed.

If you'd rather not use the key in a browser at all, decrypt the backup on your own computer
([§7](#7-opening-a-backup-without-nuggets)) and ask whoever runs the server to restore the
decrypted file with the restore command's `--decrypted` option.

## 7. Opening a backup without Nuggets

A backup is an ordinary age file holding an ordinary tar, so it opens with stock tools, even
if Nuggets itself won't run. With age 1.3 installed (see [§3](#3-option-b-make-the-key-with-age-on-your-own-computer)):

```bash
age -d -i nuggets-backup-key.txt -o backup.tar nuggets_backup_20261120_012958_362.tar.age
tar -xf backup.tar
```

On Windows 11 the same two commands work in Terminal (`tar` is built in). You get:

- `database.dump`: the whole database, which `pg_restore` loads into PostgreSQL 18;
- `uploads/`: your statements and attachments;
- `manifest.json` and `manifest.sig`: what the backup holds, and the server's signature.

The decrypted files are your data in the clear: delete them when you're done.

## 8. If a key is lost or seen by someone else

- **Lost, and you still have the other one:** nothing is lost. Remove the lost key on the
  Backup page, then make or add a new one so you have two again.
- **Seen by someone else** (a key file left on a shared computer, sent by mistake): remove it on
  the Backup page right away, so new backups aren't encrypted to it, and add a new key. The
  backups already made to it stay readable to whoever has it: if that matters, delete those
  backups, including their copies on OneDrive or elsewhere, once you have newer ones.
- **Every key lost:** the backups made to them can't be opened. Make a new key at once and take
  a backup, so you have one you can restore.

## 9. Post-quantum or classic? Hardware keys?

- **Post-quantum** (the default, `age-keygen -pq`): protects backups kept for years from a
  future quantum computer. Opening one with the age command needs age 1.3 or later.
- **Classic** (`age-keygen` without `-pq`): opens with any age version, including older ones
  that some Linux distributions still ship. Choose it only if you need that.

All of a server's keys must be of the same kind: age won't mix them, because a classic key in
the same file would undo the post-quantum protection. To switch, remove the old keys, then add
new ones.

**Hardware keys** (a YubiKey, say) work through an age plugin, and only in age 1.3's tag form,
a public key starting `age1tag1…` (or `age1tagpq1…`), not the plugin's own `age1yubikey1…`
form. The browser can't use one, so to verify or restore, decrypt the backup on your own
computer with the plugin ([§7](#7-opening-a-backup-without-nuggets)) and use the restore
command's `--decrypted` option. The Backup page shows a hardware key as checked once such a
verify has opened a backup made to that key alone. A classic hardware key (`age1tag1…`) can only join classic
keys.
