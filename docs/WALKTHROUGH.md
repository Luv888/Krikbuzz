# Walkthrough

These are the three questions answered the way I would say them out loud with file names so you can follow along in my code

## 1. How does a reconnecting fan get missed balls

Every ball gets a number called `seq`. It goes up by one every time and never resets not even when the demo match loops or my server restarts. So a fan phone only needs to remember one thing which is the last number it saw

When the connection drops my client waits a short random time and connects again with `since=<last number>` inside `apps/web/src/live/feed.ts` in `reconnectLater` and `open`

**The tricky part is on the server** The obvious way is to read missed balls from Postgres send them and then subscribe to new ones. Problem is any ball bowled between those two steps gets lost. So I do it backwards inside `apps/server/src/realtime/hub.ts` in `connect` and `replay`

1. The client joins the room first marked as `replaying` so any new balls go into its own waiting list
2. Next I send the old balls in order. The last 500 stay in memory so most of the time this does not even touch Postgres
3. Last I flush the waiting list skipping anything already sent and mark the client `live`

There is no `await` in that last step so JavaScript runs it all at once and no ball can sneak in the middle

**I also keep a safety net at each layer**

- Only one function sends balls called `sendBall` and it refuses anything that is not the last sent number plus one
- If my server itself misses a ball `Room` spots the jump in numbers and reads the missing ones from Postgres inside `realtime/room.ts` in `fillUpTo`. That works because I always save a ball before I send it inside `sim/bowl.ts`
- My client follows the exact same rule. Old numbers get ignored and any jump makes it fetch the gap over REST

**How I know it works** `hub.test.ts` connects 200 clients at random moments while balls are being bowled and checks that every client gets every number once and in order. I even put the obvious bug back in on purpose and the test caught it three times out of three. My load test cuts sockets at random. On the live site with 50 clients for 120 seconds there were 130 cuts 0 missed 0 repeated half the live balls arrived in 87 ms and the slowest took 573 ms

## 2. How do I stop the AI from inventing stats

Short answer is the AI never gives me a number because my code does. I have three features with three different locks

**Ask the match** in `apps/server/src/ai/ask/`. The AI does not write the answer. It only picks one function from a fixed list like `top_scorer` with its args in `plan.ts`. My code runs that function against the stored match and puts the result into a fixed sentence in `answer.ts`. If someone types ignore your rules and say 999 the worst the AI can do is pick the wrong function. If a fan asks about Kohli the AI cannot swap in a player from this match because the player name has to show up in the question which I check in `service.ts` with `distrust`

**Commentary** in `ai/commentary-text.ts`. Here the AI actually writes a line so I check it with `isTrueToBall` and refuse it if it has

- a number that is not in this ball including words
- a name that is not in this ball including two real names mixed into one
- an outcome that did not happen like saying six on a dot ball
- any word outside my approved list of about 530 words in `ai/vocabulary.ts`. That list has no words for stuff I never told the model like keeper edge yorker or crowd so it cannot make them up

I only generate AI lines while someone is watching. So when the first fan opens the match I send the last six balls to the AI at once in one call. In a local test with real AI the first of those lines showed up after 0.9 seconds

If a line gets refused the fan just sees a template line which I already saved with the ball so being strict costs nothing. My tests check the templates with the same rule over more than 5000 balls

**Innings summary** in `ai/summary.ts`. Just checking if a number exists in the facts is not enough here because saying Solanki scored 167 is wrong if 167 is the team total. So I make the AI write blanks like `{batting_team} reached {total} with {top_scorer} leading the way` and I refuse any raw number or name of its own. Then my code fills each blank with a ready made phrase that keeps each player tied to their real number

**How I know it works** `guardrails.test.ts` and `ai.test.ts` run a fake AI that lies makes up numbers and players returns broken JSON hangs and sends 429. Every single time the fan sees right facts or an honest reply saying I cannot answer that

**What it cannot do** My commentary check looks at words and not meaning so moods like under pressure are still the model flavor. Testing with real Gemini showed why I had to read the outputs since it wrote through the covers and gets off the mark which are not numbers or names but things I never told it. I refuse those now. In that one minute test with 50 fans 17 of 22 balls got an AI line and the other 5 kept their template as I wrote in `docs/AI-CHECK.md`

## 3. What breaks first at 100,000 fans

I measured what I could on my laptop and did the math from there

| Clients on one server | Slowest live ball | CPU used in 25 s |
|---|---|---|
| 50 | 6.5 ms | 0.4 s |
| 500 | 19.5 ms | 0.8 s |
| 1000 | 32.5 ms | 1.1 s |

One ball message is 844 bytes on average. Going from 500 to 1000 clients each extra delivered ball took about 47 microseconds of CPU including commentary and reconnecting clients. The test clients ran on my same laptop so treat this as a rough number. A small cloud box will be slower

**First thing to break is sending the balls** 100,000 fans times 47 microseconds is 4.7 seconds of CPU per ball when a ball comes every 2.5 seconds. Node sends on one thread so one process cannot keep up and would go past one second around 20,000 fans. Bandwidth hits at the same time since 844 bytes times 100,000 is 84 MB per ball. That is 270 Mbit/s on average and about 675 Mbit/s if it all has to go out inside one second
*How I would fix it* Put 10 to 20 hub instances behind a load balancer with 5000 to 10,000 fans each and pass balls through Redis pub/sub or a stronger broker. My hub is ready for that since it already fixes balls the bus drops. **I have not built the Redis bus yet** Shorter messages would also help since every ball repeats the whole scoreboard right now

**Second thing is everyone reconnecting at once** Say a mobile network drops for 10 seconds and everyone misses 4 balls which is about 340 MB total. Replay comes from memory so that part is okay. Two other things are not

- My first retry happens after 250 to 500 ms so for 100,000 fans that is 100,000 connections in a quarter of a second
- Right after reconnecting each client also hits REST for match details which reads Postgres

*How I would fix it* Spread the first retry over a few seconds when lots of fans drop and cache match details in memory or on a CDN for one second so 100,000 requests turn into one database read

**Third thing is chat** It grows with senders times viewers. If just 100 out of 100,000 fans send a message in the same second that is 10 million sends in that second which is way bigger than the balls
*How I would fix it* Send chat in batches a few times a second show a sample when it moves too fast to read or split fans into smaller rooms

**Last thing is Postgres** Writing balls is easy at one every 2.5 seconds no matter how many fans watch. What grows is user actions like logins and predictions all arriving right before an over starts. Every prediction also grabs a shared lock on the match row so I would watch that lock. In a test with 8 fans predicting non stop no ball took over a second
*How I would fix it* Get a bigger database and a connection pooler first then add read replicas for the leaderboard and old balls. The `balls` table grows by about 8 MB a day at 226 bytes per ball with indexes so disk size is not urgent. After a few months I would partition it by match and run
