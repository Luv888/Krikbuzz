# Deploying on Render free plan

I run one Docker web service and one Postgres in Singapore described in [`render.yaml`](../render.yaml). Nothing here costs money. If Render ever shows a price or asks me to pick a paid plan I stop

## What the free plan means for this app

I checked Render docs on 2026-12-26 ([free plan](https://render.com/docs/free) [deploys](https://render.com/docs/deploys) [bandwidth](https://render.com/docs/outbound-bandwidth))

| Limit | What it means for me |
|---|---|
| 512 MB memory 0.1 CPU | See what I measured below |
| Sleeps after 15 minutes with no traffic and takes about a minute to wake | The demo pauses while asleep and picks back up at the next `seq`. My web client sends a message every 4 minutes so it stays awake while someone watches |
| 750 hours a month | Enough for one service all month which is 744 hours but not two |
| 5 GB outgoing traffic a month and without a card they suspend it once used up | One viewer uses roughly 1.5 MB an hour. I compress REST answers and avoid running the load test on the live link over and over |
| Database 1 GB expires 30 days after creation with no backups | I need to move the data before that day using the steps below |
| One free database per workspace | I have to delete the old one before I can make the new one |
| May restart at any time | The match picks right back up from the database |

## Storage

I measured this with 1,280,000 real simulated balls which is 37 days of non stop play from 26 December to 31 January

| | Bytes per ball with indexes | 1.28 million balls |
|---|---|---|
| Before | 898 | about 1.15 GB calculated |
| Now | 226 | 277 MB and whole database 285 MB measured |

## First deployment

1. Sign up at [render.com](https://render.com) with GitHub and stay on the free **Hobby** workspace
2. Click **New > Blueprint** and connect my GitHub repo on branch `main`
3. Render reads `render.yaml` and lists `krikbuzz-live` and `krikbuzz-db`. I make sure both say Free
4. Type in the secrets it asks for like `ADMIN_EMAIL` `ADMIN_PASSWORD` with 8 or more chars `GEMINI_API_KEY` and optionally `GROQ_API_KEY`. The Blueprint sets the rest and generates `JWT_SECRET`
5. Click **Apply**. The first build takes a few minutes and on first boot my app creates the tables and matches
6. Write down the day the database expires and set a reminder five days before it

Then I check the live link

```bash
npm run test:contract -- --url https://<your-app>.onrender.com      # with CONTRACT_ADMIN_EMAIL and CONTRACT_ADMIN_PASSWORD
npm run test:load -- --url https://<your-app>.onrender.com --clients 50 --duration 120
```

**Client addresses** I open `https://<your-app>.onrender.com/api/health/details` and check that `yourIp` matches my real public IP from any what is my IP site. If not I change `TRUST_PROXY_HOPS` in `render.yaml` by counting from the right in `forwardedFor` until I see my IP. A wrong number makes every visitor share one rate limit

**Groq fallback optional** When Gemini fails or hits its daily budget my app asks Groq. Without that key it falls back to templates and keywords. I can make a free key at [console.groq.com/keys](https://console.groq.com/keys). Render only asks for `sync: false` vars when creating the Blueprint for the first time so on an existing service I add it by hand under `krikbuzz-live` **Environment > Add Environment Variable** as `GROQ_API_KEY` then **Save and deploy**. After that `/api/health/details` shows `groq:openai/gpt-oss-20b` under `llm`

**Keeping it awake** `demo` is only live while the service is awake. A free uptime monitor hitting `/api/health` every 5 to 10 minutes stops it from sleeping. Render docs neither forbid nor recommend that

## Later deployments

I just push to `main` and Render deploys once GitHub Actions passes. The new version starts first takes over traffic and the old one stops about a minute later. Migrations run at startup behind a lock. During that minute the old version still bowls and the new one reads the balls from Postgres every half second

So every migration has to work with the previous code too. I add first and remove in a later deploy

## Moving to a new database before the free one expires

I need to do this **before** the expiry date because an expired database cannot be read even for a backup unless I pay. I need Docker and about 20 minutes. The site stays offline from step 2 to step 7

1. I can practice on today's data anytime since steps 3 and 4 change nothing if I resume the app after
2. In Render open `krikbuzz-live` and click **Suspend**. Any ball bowled after the backup would be lost and its number would get reused later. The script refuses to run if data is still changing
3. Open `krikbuzz-db` add my IP under **Networking > Inbound IP rules** and copy the **External Database URL**
   ```bash
   DB_URL='<external url>?sslmode=require' scripts/move-db.sh backup
   ```
4. Prove the backup actually restores using a throwaway local Postgres with 256 MB memory
   ```bash
   scripts/move-db.sh check backups/<file>.dump
   ```
   I only move on if it prints `VERIFIED`. I copy the two backup files somewhere safe and keep them private because they have email addresses inside
5. Delete the old `krikbuzz-db` in Render then open the Blueprint and click **Manual Sync** to make it again. Make sure it says Free
6. Allow my IP on the new database copy its external URL and load the data
   ```bash
   DB_URL='<new external url>?sslmode=require' scripts/move-db.sh restore backups/<file>.dump
   ```
   It refuses a database that is not empty and only says `VERIFIED` if every table matches
7. Check that `DATABASE_URL` on `krikbuzz-live` points to the new database then **Resume** the app. If it booted before the data loaded it would have made its own empty tables so I would suspend it delete and recreate the database and redo step 6
8. Remove my IP from the inbound rules. The demo picks right back up at the next `seq`

## What I measured on the live link

On 2026-12-26 from my laptop in India to Render free plan in Singapore

| | |
|---|---|
| 50 clients 120 s | 52 balls 2900 delivered with 2395 live 129 random cuts **0 missed 0 repeated** |
| Live ball p50 / p95 / slowest | 86 / 224 / 402 ms with clock error at most 51 ms |
| Longest gap between balls | 2.3 s |
| 50 people sign up in the same second | All pass half within 7.3 s last one after 10.3 s. Longest gap between balls 2.3 s |
| Memory | 92 to 108 MB of 512 MB |
| Found and fixed | Before the match got right of way over password hashing signup bursts delayed two balls to 3.7 and 3.8 s |
| Deploy while one fan watched | Balls stayed at most 2.4 s apart with none lost. The old socket went silent and got cut so the fan saw an 11 s pause before missed balls came in. Now the web client checks a silent socket after 5 s |
| Falling asleep | On the night of 26 December nobody visited so demo paused for 178 and 228 minutes. It continued each time at the next `seq`. An uptime monitor stops that |
| Visitor addresses | `X-Forwarded-For` has three entries and the visitor is third from the right so `TRUST_PROXY_HOPS` is 3 |

## What I measured locally under these limits

Local Docker on 2026-12-26 with the app limited to 0.1 CPU and 512 MB and Postgres 17 limited to 0.1 CPU and 256 MB. Except for the last two rows I used the full database of 1.28 million balls. A tenth of my laptop CPU might be faster than a tenth of Render CPU so I always measure the live link too

| Test with 50 clients connected | Missed / repeated balls | Slowest live ball | Longest gap between balls |
|---|---|---|---|
| Normal play | 0 / 0 | 97 ms | 2.8 s |
| 50 people sign up in the same second | 0 / 0 | 200 ms | 2.4 s or 2.8 s right after a restart. Once 3.2 s in the first seconds of a brand new empty system |
| Somebody downloads the full ball list | 0 / 0 | 103 ms | 2.6 s |
| **App killed with SIGKILL** then restarted | 0 / 0 no gap in `seq` | 102 ms | 9.7 s which is the restart time |
| Database killed and restarted | 0 / 0 | | 2.6 s |
| First start together with an empty database | contract test 16 of 16 | | |

- **Memory** 111 MB max on the final build and 137 MB right after a first start out of the 512 MB limit
- **Start** 9 seconds. It used to be 27 before I bundled the server into one file
- **Signups slow down in a rush** because with 50 at once half waited about 15 s and the last up to 35 s. Password hashing is slow on purpose and the live feed goes first. A single signup is fast
- **The full ball list** comes out at 1300 to 1700 balls a second so one day of balls takes about 25 seconds. `since` a recent ball is instant
- **Moving the database** 1.28 million balls restored into a 256 MB Postgres in 16 to 18 seconds and matched row by row at two cache sizes. Normal `pg_restore` crashed that Postgres in several tests
