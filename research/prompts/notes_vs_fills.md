# Find your trading leaks: the notes vs fills prompt (v1)

Ships with video 18, [How to Build an AI Trading Journal With Sierra Chart (Find Your Leaks)](https://youtu.be/66pMfhPUP2w).
One prompt for plain Claude Code. Give it two files, your fills and your timestamped notes, and it shows you where
what you said and what you did don't match.

**What it gets you:** every note placed next to the trade it belongs to, the time between a loss and your next entry,
every time you added to a loser, your own words quoted next to the fill that contradicts them, and a count for each
pattern so you can tell a leak from one bad day.

**What it does not get you:** trade ideas, a verdict on your strategy, or an edge. It only knows what you said and
what you filled. If there's no note, it has to say so.

## Step 1: talk while you trade

Use any voice-to-text tool, as long as every note ends up with the time on it, to the second if you can. Tag each note
as one of three things:

| Tag | What goes in it |
|---|---|
| **Reflection** | How you're feeling. Mindset. |
| **Market thought** | What you're seeing right now. |
| **Entry** | Why you're getting in, before the trade plays out, with your target and the level where you're wrong. |

Say more than feels necessary. A one-word note gives the AI nothing to work with. A plain text file is fine:

```text
2026-01-05 06:41:12 | reflection     | a bit impatient, nothing has set up yet
2026-01-05 06:48:30 | market thought | buyers keep defending this level
2026-01-05 06:52:05 | entry          | long on the pullback, target the prior high, wrong under the last swing
```

(Made-up notes, to show the format.)

## Step 2: get your fills out of Sierra Chart

1. **Trade > Trade Activity Log**, then the **Trade Activity** tab.
2. In the Display Settings, pick your dates and set **Trade Activity Type** to **Fills**.
3. **File > Save Log As**, and save the text file.

Use **Save Log As**, not **Export**. Per Sierra Chart's
[Trade Activity Log docs](https://www.sierrachart.com/index.php?page=doc/TradeActivityLog.php), Export writes the times
in UTC and the prices in the exchange's raw format. Save Log As writes both the way you see them on screen, in Sierra
Chart's Global Time Zone setting. If your notes are in a different time zone, tell the AI.

If the file has an order ID column, leave it in. The prompt merges split fills from the same order, and the ID makes
that exact.

On another platform, export your fills with the date, time, side, price and quantity.

**Before you share either file with any AI tool, take out your account number and anything else you want private.**

## Step 3: the prompt

Put both files in an empty folder, open Claude Code there, and paste this:

```text
I'm giving you two files from the same trading sessions: my fills, exported from Sierra Chart's
Trade Activity Log, and my timestamped notes. Compare what I said with what I did, and show me
where they don't match. Don't judge my strategy and don't give me trade ideas.

1. LINE THEM UP. Tell me the time zone of each file. If you can't tell, ask me before going on.
   Merge split fills from the same order into one, and tell me how many you merged. Then group
   them into trades, from flat back to flat, and show me the first 5 so I can check them.
2. MATCH. Put each note with the trade it belongs to: just before the entry, during, or just after
   the exit. List the notes with no trade and the trades with no note. Don't guess at a match.
3. AFTER A LOSS. For every losing trade, give the time until my next entry, whether it was the same
   direction, and whether I went bigger. Do the same after winners so I can compare.
4. ADDING TO LOSERS. List every time I added to a position while it was losing.
5. SAID VS DID. Quote my note word for word with its time, then the fill that contradicts it. Never
   paraphrase a note or invent one. If there's no note, write "no note".
6. WHAT WORKED. Do the same for my best trades: what did I say, and how long had I waited?
7. COUNT. For each pattern, say how many times it happened and across how many sessions. Mark
   anything under 30 trades as a small sample. That's something to keep watching, not a conclusion.

Finish with a table: pattern, times it happened, sessions, one example with its timestamps. Then name
the one leak with the most evidence, and suggest one simple rule that would have stopped it. If there
isn't enough evidence to name one, say so. Use points or ticks, not dollars.
```

## Read the answer like this

- **Check the first 5 trades it shows you.** If the times are off, every match after that is wrong and it still looks
  like a real answer.
- **Look at the count before the story.** AI will find a pattern in anything. Nine trades is noise. The same mistake
  across weeks, in your own words, is a leak.
- **Turn one leak into one rule.** Pick the one with the most evidence and make it a hard stop you don't have to
  remember, like no new entry for a set time after a loss.
