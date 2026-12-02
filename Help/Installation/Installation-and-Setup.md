# Installation and Setup

Nuggets is **self-hosted**: it runs on a computer you control, and your household's financial
data stays there. Nobody else runs a copy for you, and there's no account to sign up for.

## Install

- **[[On a home server|Install-on-a-home-server]]** (recommended to start): a spare PC or mini
  PC on your home network, reached by everyone in the house from their phones and computers.
  Copy-and-paste steps, about 30–45 minutes, no domain name needed.

Nuggets runs in Docker, on a 64-bit Linux computer: Intel or AMD, or 64-bit ARM such as a
Raspberry Pi 4 or 5 with 4 GB or more. The project tests on Intel and AMD.

## After installing

1. **Create the first admin** with the setup token the server prints (step 8 of the guide).
2. **Set the time zone** (Settings → General). It decides what "today" is for budgets and bills.
3. **Set up backups** before you rely on Nuggets: [[Backups]] and
   [[Backup keys|Backup-keys]].
4. **Add your family**: an account, an invitation to the organization, and a place in the
   ledger for each person (step 10 of the guide).
5. **Learn the method**: [[How Nuggets budgets|How-Nuggets-budgets]].
6. **Set up your accounts**: [[Recommended accounts|Recommended-accounts]].

## Keeping it running

- **Updating**: a new release is new images; see step 11 of the guide. Make a backup first.
- **When something goes wrong**: step 12 of the guide, and the backend's log
  (`sudo docker logs --tail 50 nuggets_backend`).
- **Security**: Nuggets stays on your home network. Keep the server's `/opt/nuggets` folder
  private: it holds the secrets, the database and the certificate authority your devices
  trust. To report a security problem, see the project's
  [security policy](https://github.com/plushcap/nuggetsbudgets/blob/main/SECURITY.md).
