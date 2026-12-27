# Load test results

I run this with `npm run test:load -- --url <base> --clients 50 --duration 120`

## Live link final runs on 2026-12-26

Clients ran on my laptop in India and the server was on Render free plan in Singapore. From the second run on the contract test ran at the same time. The last row is my final code

| Clients | Duration | Balls | Delivered (live) | Cuts | Missed | Duplicate | p50 / p95 / max | Longest gap | Result |
|---|---|---|---|---|---|---|---|---|---|
| 50 | 120 s | 53 | 2900 (2356) | 130 | 0 | 0 | 85.5 / 165.5 / 495.5 ms | 2307 ms | pass |
| 50 | 120 s | 53 | 2900 (2349) | 129 | 0 | 0 | 83.0 / 173.0 / 512.0 ms | 2372 ms | pass |
| 50 | 120 s | 53 | 2900 (2379) | 128 | 0 | 0 | 86.5 / 112.5 / 637.5 ms | 2304 ms | pass |
| 50 | 120 s | 53 | 2900 (2365) | 132 | 0 | 0 | 86.0 / 117.0 / 213.0 ms | 2384 ms | pass |
| 50 | 120 s | 53 | 2900 (2386) | 130 | 0 | 0 | 86.5 / 137.5 / 572.5 ms | 2307 ms | pass |

## Local runs

All the other runs below are local with the server Postgres in Docker and clients on my MacBook Air from 2026-12-25 so latency here does not include a real network

| Run | Balls | Delivered (live) | Cuts | Missed | Duplicate | p50 / p95 / max | Longest gap between balls | Result |
|---|---|---|---|---|---|---|---|---|
| 50 clients 120 s | 48 | 2430 (2204) | 121 | 0 | 0 | 0.5 / 3.5 / 7.5 ms | 2574 ms | pass |
| 50 clients 45 s SIGTERM and restart halfway | 19 | 1200 (828) | 42 plus all by restart | 0 | 0 | 1.5 / 4.5 / 5.5 ms | 2514 ms | pass |
| 50 clients 45 s SIGKILL and restart halfway | 16 | 810 (723) | 44 plus all by crash | 0 | 0 | 1.5 / 3.5 / 4.5 ms | 7480 ms | fails the 3 s ball gap check |

That crash run used my old lease which lasted 6 s and renewed on each ball. Now the lease lasts 1.8 s and renews every 0.5 s on its own timer

| Run after the lease change | Result |
|---|---|
| 50 clients 45 s one instance SIGKILL and restart halfway | pass with 0 missed 0 duplicate and longest gap 2506 ms |
| `npm run test:crash` lease takeover by a standby across 8 kills | 1538 / 1661 / 1908 ms min median max |
| `npm run test:crash` process start to first healthy answer across 8 starts | 406 / 455 / 459 ms |
| `npm run test:crash` longest gap between balls | 4032 ms with no ball lost or repeated |

The worst case is killing the server right before a ball is due since up to 2.5 s is already waited plus the takeover. So a hard crash can still go past 3 s between balls by a second or two

## Phase 6 production Docker image on 2026-12-26 still local

I ran 50 clients for 120 s against the container. It bowled 48 balls delivered 2650 with 2200 live and had 127 random cuts. Result was 0 missed 0 duplicate with p50 / p95 / max at 2.5 / 4.5 / 6.5 ms and longest gap 2509 ms. Pass. The container used 69 MB of memory after

Storage back then was about 1.1 KB per ball including indexes. I shrank that later as I noted in `docs/DEPLOY.md`

## Phases 7 to 10 Docker image still local on 2026-12-26

| After phase | Duration | Balls | Delivered (live) | Cuts | Missed | Duplicate | p50 / p95 / max | Longest gap |
|---|---|---|---|---|---|---|---|---|
| 7 predictions | 60 s | 24 | 1325 (1099) | 57 | 0 | 0 | 3.5 / 5.5 / 7.5 ms | 2506 ms |
| 8 chat | 60 s | 24 | 1300 (1093) | 67 | 0 | 0 | 3.5 / 5.5 / 8.5 ms | 2506 ms |
| 9 AI features no LLM key set | 120 s | 48 | 2475 (2183) | 134 | 0 | 0 | 1.5 / 4.5 / 7.5 ms | 2512 ms |
| 10 UI polish | 60 s | 24 | 1450 (1105) | 58 | 0 | 0 | 3.5 / 6.5 / 9.5 ms | 2507 ms |

## Growth with the number of clients on 2026-12-26 local

Production build without Docker with server and clients on the same MacBook Air for 25 s each. CPU is what my server used including new connections and replays. One ball message is 844 bytes on average and 921 at most across 32 balls

| Clients | Delivered | Cuts | Missed | p50 / p95 / max | Server CPU | Server memory |
|---|---|---|---|---|---|---|
| 50 | 510 | 16 | 0 | 2.5 / 4.5 / 6.5 ms | 0.41 s | 132 MB |
| 500 | 5600 | 179 | 0 | 7.5 / 16.5 / 19.5 ms | 0.82 s | 106 MB |
| 1000 | 12200 | 359 | 0 | 11.5 / 25.5 / 32.5 ms | 1.13 s | 154 MB |
