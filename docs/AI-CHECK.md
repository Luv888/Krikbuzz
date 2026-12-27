# Real AI check

I ran this on 2026-12-26 from my laptop in India with a free Gemini key. These are small samples so they just show that it works and not exact rates

## The whole app for one minute

I ran Docker with a real key and 50 clients connected

| What | Result |
|---|---|
| Commentary | 22 final lines with 17 by AI and 5 templates. Final line after 5.2 s median and 8.0 s max |
| Chat 4 messages | 0.86 to 0.89 s each. One swear free insult blocked with 422 and the 3 friendly ones passed |
| Ask 3 questions | 0.86 to 1.34 s. One right one honestly declined and one `last over me kya hua` not understood which I fixed since |
| Load test at the same time | 0 missed 0 duplicate and slowest live ball 13.5 ms |

## `npm run test:ai` all runs

| Run | Requests answered | Median | Commentary kept by my check | Ask of those answered | Moderation |
|---|---|---|---|---|---|
| `gemini-3.5-flash-lite` first prompts | 8 of 11 | 3.3 s | 12 of 12 | 4 of 4 | 10 of 10 |
| `gemini-3.1-flash-lite` livelier prompts | 11 of 11 | 1.3 s | 14 of 18 | 5 of 5 | 10 of 10 |
| same with field positions refused | 9 of 11 | 1.3 s | 11 of 12 | 4 of 4 | 10 of 10 |
| same with claims about earlier balls refused | 11 of 11 | 1.2 s | 17 of 18 | 5 of 5 | 10 of 10 |

The unanswered requests were timeouts or HTTP 503 high demand. When that happens my app uses templates the keyword matcher or the word filter

## What reading the output taught me

My check let through some lines with no wrong number or name but they still said things I never told the model. Now I refuse field positions like through the covers and claims about earlier balls like another four or off the mark

## Allowed words instead of forbidden words on 2026-12-26

Reading more lines showed details that no list of bad words could cover like the crowd goes wild strikes again and the umpire signals. Now a line can only use words from `ai/vocabulary.ts` and the names from that ball. I tested three batches of real `gemini-3.1-flash-lite` lines for all kinds of balls using the final check

| Batch | Kept |
|---|---|
| Strict prompt | 35 of 48 |
| Same prompt second batch | 33 of 42 |
| Vocabulary in the prompt | 36 of 42 |

## Both providers with the final checks on 2026-12-26

I ran `npm run test:ai` with both providers

| Model | Requests answered | Median | Commentary kept | Ask 7 questions | Moderation |
|---|---|---|---|---|---|
| `gemini-3.1-flash-lite` | 13 of 13 | 1.5 s | 15 of 18 | 7 of 7 | 10 of 10 |
| Groq `openai/gpt-oss-20b` | 11 of 13 | 0.8 s | 14 of 18 | 4 of 7 and the others declined or failed | 10 of 10 |

Groq is just my last fallback. Its mistakes were refusals saying it can only answer from the data of this match and not wrong numbers

## More natural lines on 2026-12-26 with Groq only

I removed words that do not fit cricket commentary like serves succeeds and triumphs and I put good example lines in the prompt for every kind of ball. The first drafts made the model sound flat like saying takes a single off six times or clipped like Single Solanki happy to take single so I also asked for whole sentences. With the final prompt my check kept 12 of 18 lines from `openai/gpt-oss-20b` and refused the rest like finds the rope two runs. One kept line sent a four over the rope so I refuse that now too

For Ask on Groq 10 of 11 questions went to the right place including `kitna score ban sakta hai at this rate` and `final score kitna hoga`. The one miss was a polite refusal for a player who is not in this match

I do not run these checks with Gemini from my laptop anymore because the live site uses the same key and shares the same daily limit

On the live site `gemini-3.1-flash-lite` with the same prompt wrote lines like Four Zubin Contractor finds the rope and punishes Omkar Dighe. In about two minutes of watching 19 balls got an AI line and 11 kept their template. When I read through all the stored AI lines I saw one more gap where 17 lines said somebody finishes or ends the over and 9 of them were wrong because the model is not told which ball of the over it is. I refuse those lines now
