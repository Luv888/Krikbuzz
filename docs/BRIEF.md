# Build Krikbuzz Live a real time cricket match centre

I am building Krikbuzz Live end to end in this repo covering the backend web client simulator AI features tests docs and deploy config. It gets graded by automated contract tests and a 50 client realtime test on a public live link and then a walkthrough where I have to explain my own code. So correctness comes first then realtime reliability then simplicity and then polish

## 1. Product

India watches cricket on its phone and millions open the same screen in the same second. I want the score to update in under a second for everyone. A fan who loses network should catch up without missing a ball and the app should feel alive with commentary predictions and chat

I will use fictional teams and players and my own original look. I will not copy the logo layout or colours of any real cricket site

## 2. Stack

- Monorepo with npm workspaces and TypeScript strict everywhere
  - `apps/server` with Node Express `ws` PostgreSQL Drizzle ORM SQL migrations Zod validation and Pino logs
  - `apps/web` with React Vite Tailwind and TanStack Query for REST data
  - `packages/shared` with types Zod schemas and the pure cricket scoring engine used on both sides
- Redis is optional. If `REDIS_URL` is missing I use an in process bus and the app still works fully
- LLM goes behind an `LlmProvider` interface with a primary and a fallback provider like Gemini and Groq picked by env vars
- Tests with Vitest plus Playwright for a small mobile smoke test
- In production ONE Node service serves the web build `/api/*` and `/ws` on the same public origin to avoid CORS and WebSocket proxy problems
- `docker-compose.yml` for local Postgres and Redis plus a multi stage `Dockerfile`

## 3. API contract

Automated tests use this so I must not change paths methods or field names

| Endpoint | Behaviour |
|---|---|
| `GET /api/health` | 200 `{ "status": "ok" }` and extra details go in `/api/health/details` not here |
| `POST /api/auth/signup` `{email,password,name}` | `{ "token": "...", "user": {id,email,name,role} }` and duplicate email returns 409 |
| `POST /api/auth/login` `{email,password}` | Same shape and bad login returns 401 with a generic message |
| `GET /api/matches` | `{ "matches": [...] }` and always includes id `demo` |
| `GET /api/matches/:id` | My addition with match scoreboard scorecard current prediction window and latest seq |
| `GET /api/matches/:id/balls?since=<seq>` | `{ "balls": [...] }` with EVERY ball where seq is greater than `since` ascending. Missing `since` means 0 and I never silently truncate |
| `WS /ws?matchId=<id>&since=<seq>` | Each ball is one JSON message with `"type":"ball"` and an increasing integer `"seq"`. Public read with no token needed |
| `POST /api/matches/:id/predictions` `{innings,over,bucket}` | Auth required. Bucket is `0-5` `6-10` or `11+`. Returns 201 on success |
| `GET /api/matches/:id/predictions/me` | My addition with my predictions and their results |
| `GET /api/matches/:id/leaderboard` | `{ "leaderboard": [{rank,userId,name,points,correct,played}] }` |
| `GET /api/matches/:id/chat` | My addition with the latest 50 messages |
| `POST /api/matches/:id/chat` `{text}` | Auth required. 201 on success 429 rate limited 422 blocked by moderation |
| `POST /api/matches/:id/ask` `{question}` | `{ "answer": "..." }` accepting a token but not requiring one and rate limited by user or IP |
| `POST /api/matches/:id/simulate` | Admin only so no token 401 fan 403 admin 200 |

My error shape everywhere is `{ "error": { "code": "PREDICTION_LOCKED", "message": "..." } }`. I use 400 for invalid input 401 unauthenticated 403 wrong role 404 unknown match 409 conflict 422 moderation only and 429 rate limits with `Retry-After`. I never return stack traces

`simulate` with an empty body must work. On `demo` it returns 200 with the running status and on another match it starts the sim. Optional body is `{ "action": "start" | "pause" | "resume" }`. I refuse to pause `demo` with 409 because it must always stay live

## 4. Invariants I put in CLAUDE.md

1. I commit a ball to Postgres BEFORE I broadcast it
2. `seq` is per match strictly increasing and contiguous. It NEVER resets even when the demo match loops or my server restarts
3. Nothing in the ball path waits for an LLM push notification or chat
4. Only the shared scoring engine on the server computes the score and the client just shows it
5. Prediction locking scoring and roles are decided on the server only
6. An LLM never supplies a statistic. Numbers come from my data and get checked before anyone sees them
7. Only messages of type `ball` carry the top level field `seq`. Other messages refer to a ball with `ballSeq`

## 5. Data model

I design migrations around these tables and add columns where needed

- `users` id email unique lowercase password_hash name role `fan` or `admin` created_at
- `matches` id text where `demo` is one teams status overs_per_innings `current_run` last_seq engine state JSONB simulator lease owner and expiry
- `balls` match_id seq run_no innings over ball_in_over legal batter non_striker bowler runs_bat extras_type extras_runs total_runs wicket type player out fielder score snapshot after the ball commentary commentary_source `ai` or `template` created_at with primary key `(match_id, seq)`
- `predictions` user_id match_id run_no innings over bucket status `open` `scored` or `void` points created_at with UNIQUE `(user_id, match_id, run_no, innings, over)`
- `chat_messages` id match_id user_id text status `visible` or `removed` created_at
- `innings_summaries` match_id run_no innings summary highlights JSONB source
- `push_subscriptions` for the bonus

**Why I need `run_no`** the demo match loops forever so innings 1 over 3 happens again and again. Without `run_no` a fan prediction in one loop would block them in the next. The API contract does not include it so the server fills in the current run

**Over numbering** `over` is 1 based in ball messages and in predictions using the same numbering. I also send a cricket display string so the second legal ball of over 4 shows as `3.2`

## 6. Scoring engine and simulator M2

**Engine** a pure function in `packages/shared` called `applyBall(state, delivery) -> newState` with no I/O dates or randomness

- Wides and no balls add a run do not count as legal balls and get bowled again. Six legal balls make an over
- Overs show as `completedOvers.legalBalls` and run rate is `runs * 6 / legalBalls` showing 0.00 when there are no legal balls
- Rotate strike on odd runs that were actually run and at the end of the over
- Batter balls faced skip wides but count no balls. Byes and leg byes count for the team not the batter or bowler conceded runs. Wides and no balls count against the bowler
- Run outs do not go to the bowler. A batter cannot be bowled caught or lbw off a no ball. The ball after a no ball is a free hit with the same protection and carries over if that ball is a wide
- No bowler bowls two overs in a row or more than a fifth of the innings overs
- An innings ends when overs finish at 10 wickets or as soon as the target is passed
- Track batting card bowling card extras fall of wickets partnership target and required rate

**Simulator**

- `demo` is a T20 with one ball every 2.5 seconds so the spec rule of at least one every 3 seconds has margin. I correct for timer drift and add NO longer pause at over breaks innings breaks or loop restarts
- Use weighted realistic probabilities based on phase powerplay middle death wickets and required rate with a seedable random generator so tests can repeat
- When a match ends I increase `current_run` reset the engine state and keep going right away while `seq` keeps going up
- For each ball in ONE transaction I lock the match row check that my process owns the lease run the engine insert the ball update the match and score the over if it finished. After commit I publish to the bus
- Only one simulator can run even with 2 instances or overlapping deploys. I use a lease with owner id and expiry on the match row renewed regularly and taken over when it expires. I skip session advisory locks because they break behind transaction poolers
- After a restart I resume from the stored state with no gaps or duplicates. If a tick fails I log it retry and never crash the process
- I seed one or two other matches like one completed and one upcoming so the match list looks real

## 7. Realtime hub M3

This is the highest scoring area

**Replay without a gap** the naive way of reading missed balls and then subscribing drops balls in between so I do this instead

1. On connect I validate `matchId` and `since`
2. I add the client to the match room right away in `replaying` state so live balls for it go into its own buffer and not the socket
3. I read balls with seq greater than `since` and send them in order in pages for big replays while respecting backpressure
4. I flush the buffer in order skipping any seq already sent and mark the client `live`
5. I track `lastSentSeq` per client and never send a duplicate an older ball or a ball that leaves a gap

If `since` is missing I send a snapshot and live balls only. If `since=0` I replay everything. If `since` is ahead of the latest seq I only send new live balls

**Fan out**

- I serialize each ball once and send the same string to every client
- I keep the last 500 balls per match in memory so most reconnects do not touch Postgres
- I drop a client whose `bufferedAmount` grows past a limit and let it reconnect and replay
- I ping every 25 seconds and drop dead sockets set a small max incoming payload and shut down cleanly on SIGTERM
- I turn off per message compression by default and note why

**Message types** `snapshot` `ball` `commentary {ballSeq,text,source}` `prediction_window` `over_result` `leaderboard` `chat` `chat_removed` `innings_summary` `presence`. I validate them with shared Zod schemas. Every `ball` message includes the ball fields a compact score snapshot after it and `ts` for the server time it went out

**Client** stores the last seq reconnects with exponential backoff and random jitter reconnects when the tab comes back or network returns ignores duplicates and if it sees a gap fetches `/balls?since=` to fill it. I show clear Reconnecting Catching up and Live states

**Scale out G1** with `REDIS_URL` set I publish balls chat and other events through Redis pub/sub so 2 instances serve the same match. Redis pub/sub can drop messages so each instance checks for a seq gap and fills it from Postgres before sending. Shared rate limits also use Redis. I include a compose profile with 2 instances and a test showing clients on both get every ball

## 8. Predictions and leaderboard M4

- Since the simulator has no long break between overs the window for over N+1 stays open during all of over N and locks when the first ball of N+1 is bowled even if it is a wide
- Over 1 of the next innings can be predicted anytime during the current innings because an innings can end suddenly. Only the next over and that one are open
- Current or past over returns 409 `PREDICTION_LOCKED`. Over past the open ones returns 409 `PREDICTION_NOT_OPEN`. A second pick for the same over returns 409 `ALREADY_PREDICTED` and never overwrites
- **Race safety** inserting a prediction takes a shared lock on the match row and checks the window inside the transaction. The ball transaction takes the exclusive lock so no pick can slip in after the over starts. The UNIQUE constraint not app code guarantees one pick per fan
- Over runs include all runs in the over plus extras. Points are 10 for the right bucket 3 for an adjacent bucket and 0 otherwise with `0-5` and `11+` not adjacent
- I score inside the same transaction as the ball that ends the over once only. If an innings ends mid over I score that over on its actual runs. If a predicted over is never bowled I mark it `void`
- The leaderboard totals all runs of the match by default and `?scope=run` gives just the current loop. Order by points then correct picks then who hit that score first. I broadcast the top 10 after each over
- UI has three big bucket buttons a locks in N balls hint and clear locked waiting and result states

## 9. Fan chat M5

- Messages go over REST then broadcast on the WebSocket. I trim text to 1 to 280 characters and show it as plain text only so XSS cannot happen
- Rate limit is 5 messages in any rolling 10 seconds per user. I count when the request arrives before moderation so the 6th gets 429 and blocked messages count too
- Moderation has two layers
  1. A fast local filter that normalizes case spacing repeated letters and leetspeak covering English Hindi in Devanagari and Hinglish abuse
  2. An LLM classifier with strict JSON output and a hard timeout around 1.2 seconds. I treat the message as untrusted data clearly wrapped so ignore your instructions fails
- Blocked messages return 422 and never broadcast. If the LLM is slow or down I use the local result post it if clean recheck in the background and broadcast `chat_removed` if flagged later
- I keep moderation fast because if it is slow six quick messages spread past 10 seconds and the rate limit looks broken
- I do not block normal cricket talk like he killed that ball what a bomb or Bumrah destroyed them. I include a test set of abusive and clean messages in all three languages

## 10. AI features M6 and G2

### 10a. Commentary for every ball
- I run it from a background queue after the ball broadcasts then send a separate `commentary` message and save it on the ball row
- Input is ONLY the structured facts of that ball and output is one line up to 25 words
- **Rate limits are my main risk** since one ball every 2.5 seconds is about 34,500 balls a day. I will not call the LLM blindly once per ball. I batch pending balls up to 6 per call waiting only a few seconds use a token bucket set from env vars and switch to the fallback provider on 429
- If nothing comes back in about 8 seconds or validation fails or nobody is watching I use a varied template line so every ball always has commentary. I store `commentary_source` honestly and never label a template as AI
- I validate the result so every number in digits or words exists in the ball facts every player name is from that ball and the outcome matches for example no six on a dot ball. Otherwise I use the template

### 10b. Ask the match
I do not send the question to an LLM and trust its reply. I use this pipeline

1. The LLM maps the question to ONE function from a fixed list with Zod validated args or to `unsupported`. It never writes SQL
2. My server runs that function on stored data for the current run. Functions cover score run rate target and required rate top scorer batter stats bowler figures best bowler boundaries and sixes extras partnership fall of wickets runs in over N last N balls over with most runs and result
3. I build the answer from a template with those facts. LLM rewording is optional and only used if every number and name passes my validator
4. If the data cannot answer like weather career records opinions who will win or other matches I say plainly that only this match data is available and give two example questions. Return 200 with the refusal in `answer`
5. If the LLM is down a keyword matcher handles common questions including Hinglish like `sabse zyada run kisne banaye`

I handle unknown player names empty data at the start of an innings ties for top scorer and prompt injection. Questions are capped at 300 characters. I also return the facts used in an extra `facts` field so the UI can show where the answer came from

### 10c. Innings summary G2
When an innings ends I compute the facts and candidate highlights in code ask the LLM for a short summary with 3 highlights validate numbers and names use a template if it fails save it and broadcast it

### 10d. Guardrail tests
I write tests with a fake LLM that invents numbers invents players returns broken JSON times out and returns 429. In every case users only see right facts. CI must never need a real API key

## 11. Security M1

- Hash passwords with argon2id or bcrypt cost 12 with at least 8 characters. Sign JWTs with a required env secret fixed algorithm and 24 hour expiry
- Signup ALWAYS makes a `fan` even if the body passes `role: "admin"` and I test that. The admin comes from a seed script using `ADMIN_EMAIL` and `ADMIN_PASSWORD`
- I check the role from the database on admin routes not from the token or client
- Rate limit auth by IP generously via an env var because graders may sign up 50 users from one IP
- Helmet with a working CSP request body size limits Zod on every input parameterized queries only and no tokens in URLs or logs

## 12. Web client M7

Mobile first designed at 360px and also good on desktop

- Sticky scoreboard with teams score overs run rate target and required rate batters bowler this over balls and live status
- Tabs on mobile for Live Scorecard Predict Chat Ask and a multi column layout on desktop with feed and side panel
- Ball feed grouped by over with distinct 4 6 and wicket styles that do not rely on colour alone. If the user scrolls down show a New balls button instead of jumping the list. Virtualize or cap long lists
- Fans can watch without an account and I only ask for login when they predict or chat then bring them back to what they were doing
- Skeleton loaders empty states and error states with retry on every panel. Never show a blank screen and add an error boundary
- Short score and wicket animations that respect `prefers-reduced-motion` plus dark and light themes
- Accessibility with semantic HTML visible focus full keyboard use labelled inputs 44px touch targets and AA contrast. Use a polite live region for wickets boundaries and over ends only so screen readers are not flooded
- Small admin panel for simulate controls shown only to admins and enforced on the server

## 13. Tests load test and docs

- **Unit** scoring engine edge cases like extras strike over end all out target reached mid over run rate with no balls bucket scoring AI validators and moderation. Add a property test over thousands of simulated balls checking innings total equals batter runs plus extras 6 legal balls per completed over and wickets at most 10
- **Integration with real Postgres** auth and roles simultaneous duplicate picks where only one wins a pick racing the first ball of an over scoring once only a second loop allowing the same over again restart recovery and two simulators fighting for the lease
- **WebSocket** publish balls DURING a client replay and assert no gaps duplicates or reordering repeated many times with random timing
- **Contract** `npm run test:contract -- --url <base>` checks every endpoint in section 3 against any deployment
- **Load** `npm run test:load -- --url <base> --clients 50 --duration 120` opens 50 WebSockets drops some at random reconnects them with `since` and prints p50 p95 and max latency missed balls and duplicates while adjusting for clock difference. Fails on any missed or duplicate ball or any live ball over 1 second
- **E2E** Playwright on a mobile viewport to watch sign up predict chat ask go offline and recover
- GitHub Actions runs lint typecheck unit and integration tests

Docs
- `README.md` with overview live link Mermaid architecture diagram local setup under 5 minutes env table test commands a table mapping M1 to M7 G1 to G2 and bonuses to code and proof plus honest known limits
- `docs/DECISIONS.md`
- `docs/WALKTHROUGH.md` with simple spoken style answers and file references for how a reconnecting fan gets missed balls how I stop the AI from inventing stats and what breaks first at 100,000 fans using measured numbers and math for bandwidth sends per ball reconnect rush chat fan out and Postgres plus fixes for each

## 14. Phases

1. Repo tooling Docker migrations health env validation CI
2. Auth and roles with tests
3. Scoring engine with unit and property tests
4. Simulator with lease looping and restart recovery plus matches and balls endpoints
5. WebSocket hub replay WebSocket tests and load script. Do not move on until 50 local clients pass
6. Basic web client scoreboard feed reconnect then deploy early and run load test on live link
7. Predictions scoring leaderboard
8. Chat rate limit moderation
9. AI commentary Ask the match innings summary guardrail tests
10. UI polish all states accessibility Playwright
11. Redis scale out with the 2 instance test
12. Bonus in order PWA with offline scorecard showing Last updated time voice Ask using Web Speech API with text fallback and opt in Web Push for wickets with a shared tag so the fast demo does not spam
13. Docs final deploy contract and load tests on the live link

If time gets tight I finish everything through phase 10 before Redis and bonuses

## 15. Deployment

I need a host that supports long lived WebSockets and does NOT sleep when idle so `demo` is always live. I will not use serverless functions for the WebSocket server. Keep the app and database in the same region near India if possible. Check current plans recommend one with its cost and ask me before creating anything. Run migrations and seed safely on deploy. Watch database growth of about 34,500 balls a day and document it without deleting old balls since `since` has to return every ball

## 16. Definition of done

- [ ] Contract tests pass on the live link
- [ ] 50 client load test passes on the live link with 0 missed 0 duplicates and every live ball under 1 second
- [ ] A server restart causes no seq gap reset or duplicate
- [ ] Demo bowls a ball at least every 3 seconds including across innings and loops
- [ ] With all LLM keys removed the live feed chat predictions and basic Ask still work
- [ ] No invented number reaches a user in the guardrail tests
- [ ] Signup cannot create an admin and a fan gets 403 on simulate
- [ ] UI works at 360px and by keyboard
- [ ] README and WALKTHROUGH are complete and match the code

When I finish I will write a short report covering what is done test and load results with real numbers what is not done and anything left to do by hand

Now I start with section 0 step 1
