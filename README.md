# Scoutly Accounts

Shared campaign and creator-payout tracker for your team. Everyone signs in, everyone sees the same data, and what one person updates the others see within about 15 seconds.

- Front end: one page (`public/index.html`), same screens, reports and exports as before.
- Back end: small serverless functions in `api/`, data in your Neon Postgres database.
- Sign-in: email and password, kept by this app (the Neon "Auth" service is not used, so you can leave it off).
- Roles: **Owner** (manages the team, can erase or restore everything), **Editor** (changes data), **Viewer** (read-only, can still export).

## 1. Put the code on GitHub

Create a private repository, then from this folder:

```
git init && git add . && git commit -m "Scoutly Accounts"
git branch -M main
git remote add origin https://github.com/<you>/scoutly-accounts.git
git push -u origin main
```

`.env` files are ignored by git. Never commit your database password.

## 2. Create the Vercel project

1. vercel.com > Add New > Project > import the repository.
2. Framework preset: **Other**. Leave build settings empty.
3. Before deploying, open **Environment Variables** and add:

| Name | Value |
|---|---|
| `DATABASE_URL` | Neon dashboard > your project > **Connect** > copy the **pooled** connection string |
| `SESSION_SECRET` | any long random text, e.g. output of `openssl rand -hex 32` |
| `SETUP_KEY` | a one-time key you make up (8+ characters). Needed once, to create the owner account |

4. Deploy. The tables are created automatically the first time the app runs.

## 3. Create the owner account

Open the Vercel URL. You will see "Set up your owner account". Enter the setup key, your name, email and a password (10+ characters). After this, setup is closed for good, and you can delete `SETUP_KEY` from Vercel if you like.

Add teammates from the **account chip at the top right > Manage team**. Give each person a temporary password and share it privately; they can change it under the same chip.

## 4. Use your own subdomain

1. Vercel project > Settings > Domains > add `accounts.yourdomain.com`.
2. Vercel shows a DNS record, normally `CNAME accounts -> cname.vercel-dns.com`. Add it where your domain's DNS is managed (GoDaddy, Cloudflare, Namecheap and so on). If you use Cloudflare, set the record to "DNS only" (grey cloud).
3. Wait a few minutes. Vercel issues the HTTPS certificate by itself.

## 5. Move your existing data in

In the old tool: Reports > Download backup. In the new one, signed in as the owner: Reports > Restore from backup. This is only needed once.

## Speed note

Your Neon project is in AWS US East 2 (Ohio). The team is in India, so every save travels across the world. For a snappier tool, create the Neon project again in Singapore (or Mumbai if offered), restore your data, and in Vercel > Settings > Functions set the region to Mumbai (`bom1`) or Singapore (`sin1`) to match.

## Run it on your own computer (optional)

```
npm install
cp .env.example .env.local     # fill in the three values
npm run dev                    # http://localhost:3000
```

`npm test` runs 28 end-to-end checks (sign-in, roles, shared saving, conflicts, lockout) against an in-memory database in headless Chromium.

## How it behaves

- Changes save automatically about a second after you stop typing. The header shows **Saved**, **Saving…** or **Offline, retrying…**.
- If two people change the same campaign at the same moment, the second save is not allowed to overwrite the first. That person sees a message and the newer version, and redoes their last change.
- Five wrong passwords lock that account for 10 minutes.
- Passwords are stored hashed (bcrypt). Sessions are signed, HTTP-only cookies that last 7 days.
- An `audit` table records sign-ins, team changes and campaign creates/deletes (view it in the Neon SQL editor: `select * from audit order by at desc`).
