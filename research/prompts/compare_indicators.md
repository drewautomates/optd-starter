# Do two versions of an indicator agree? The indicator comparison prompt (v1)

Ships with video 17 (RE2: TradingView's CVD vs Sierra Chart's, tested on almost 7 years of NQ).
One prompt for plain Claude Code. Give it two CSV exports of indicators that claim to measure the same thing,
and it lines them up and tells you, in plain words, how often they agree and where they don't.

**Use it on:** TradingView CVD vs Sierra Chart CVD (the video), two VWAPs, two RSIs, your port of an indicator vs
the original, the same study on MT5 or NinjaTrader. Anything where two platforms say they're showing you the same
number.

**What it gets you:** the files checked before anything is compared (columns, time zones, bar stamps), the bars
matched and the prices confirmed to agree, then bar-by-bar direction agreement, per-session correlation, the
sessions where the two run opposite, the size of the gap, and two overlay charts (the best and the worst session).
It saves the script, so you can rerun it on next week's exports.

**What it does not get you:** a signal or an edge. It tells you whether two lines are the same line. Whether either
one trades is a separate test (in the video, none of six common CVD setups passed on either version).

## How to use it

1. Export the indicator from both platforms with the price bars:
   - **TradingView:** the chart's name menu → *Download chart data* (keep the UNIX timestamp, it lines up easier).
   - **Sierra Chart:** *Edit → Export Bar and Study Data to File*.
2. Put both files in an empty folder and open Claude Code in it.
3. Paste the prompt below and fill in the five lines under *Files*, or leave them blank and Claude Code will find
   the two files and ask what it can't work out.
4. Read step 1's answer before anything else. If the time zones are off by an hour, every number after that is
   garbage and it still looks like a real answer.

## The prompt

```text
I have two CSV files exported from two charting platforms. Each one has price bars plus an
indicator that is supposed to measure the same thing. I want to know how closely the two
indicators agree, and where they don't. I'm a trader, not a programmer, so explain the
results in plain words.

Files:
- File A: <path to first export>   (platform: <e.g. TradingView>)
- File B: <path to second export>  (platform: <e.g. Sierra Chart>)
- Indicator: <e.g. CVD / cumulative volume delta>
- Symbol and bar size: <e.g. NQ futures, 1-minute>
- Session I care about: <e.g. regular hours 09:30–16:00 New York, or 24h>

Do this in order, and stop and ask me if anything is unclear:

1. Look first, change nothing. For each file: list the columns, the first and last
   timestamp, the number of bars, and which column you think is the indicator. Tell me
   the time zone each file seems to use and whether timestamps mark the bar's open or
   close. Don't guess silently: if you're not sure, show me why and ask.

2. Line them up. Convert both to the same time zone and the same bar stamping, then
   match bars by timestamp. Report how many bars matched, how many are only in A, and how
   many are only in B. Don't fill gaps or drop bars without telling me. Check the price
   columns agree on the matched bars first, so we know the alignment is right before
   comparing the indicator.

3. Handle resets. If the indicator is cumulative (it adds up and resets, like CVD or
   VWAP), find where each version resets and tell me whether they reset at the same time.
   Compare each session separately, and compare the bar-to-bar change as well as the level,
   because two lines can start at different numbers and still move the same way.

4. Measure agreement, and explain each number in one sentence:
   - Bar by bar: on what % of bars does the change point the same direction in both?
   - Per session: how closely do the two lines move together (correlation)? How many
     sessions do they run in opposite directions (negative correlation)?
   - End of session: how often do both finish on the same side of zero / the same direction?
   - The size of the gap: typical and worst difference, in the indicator's own units.

5. Show me. Make one overlay chart (both lines, price underneath) for the session where
   they agree most and one for the session where they disagree most. Save them as PNGs.

6. Summarise in 5 lines or less: do these two indicators agree well enough to treat them
   as the same thing? If not, on what kind of bars or days do they split?

Save the script you wrote as compare_indicators.py next to the files, so I can rerun it on
new exports. Don't edit or overwrite my original CSVs.
```

## Notes

- It never edits your CSVs. Everything it writes goes next to them.
- Cumulative indicators (CVD, VWAP) reset. If the two versions reset at different times (TradingView's anchor vs
  Sierra's session times), the levels will differ even when the moves agree, which is why it compares the bar-to-bar
  change as well as the level.
- Two weeks of exports is a small sample. In the video, two weeks said TradingView's CVD ran the wrong way 4 days in
  10; almost 7 years of tick data said about 1 day in 9. A short sample will lie to you in either direction.
