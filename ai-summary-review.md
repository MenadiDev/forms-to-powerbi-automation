# AI Summary Review

How I used generative AI to summarise free-text event feedback, and how I checked its output.

## Setup

| | |
|---|---|
| **Tool** | Claude (chat interface) |
| **Data** | 30 synthetic sample responses across 2 events (`Source = Imported sample`). Real attendee responses were **not** sent to the AI tool. |
| **Input** | Event, "What did you like most" and "What should we improve" columns, copied from the Excel table |
| **Goal** | Group comments into themes with counts and an example quote, then draft a 5-line committee summary with 3 actions |

## Prompt

```
You are helping a student association committee review event feedback.
Below are anonymous attendee comments from two events, with columns:
Event | What they liked most | What we should improve.

Tasks:
1. For each event, group the "improve" comments into 3–5 themes.
   For each theme, give: the theme name, the number of comments in it,
   and one example comment quoted exactly.
2. For each event, list the top 3 themes in "liked most" the same way.
3. Write a 5-line summary for the committee with the 3 most
   important actions for the next event.

Rules: use only what is in the comments. Do not invent numbers or
comments. Put any comment that fits no theme under "Other".

Comments:
[pasted data]
```

Design choices in the prompt:
- **Asked for counts and exact quotes**, so every claim can be traced back to the source data.
- **"Do not invent numbers or comments"**, to reduce made-up output.
- **An "Other" category**, so comments that don't fit aren't forced into a theme.

## AI output (summary)

**Intro to Generative AI Workshop: what to improve**

| Theme | Count | Example quote |
|---|---|---|
| Venue and tech (wifi, mic, projector, room) | 5 | "Wifi kept dropping so I couldn't follow along on my laptop" |
| More hands-on time / longer session | 4 | "More time for hands-on, we only got 15 minutes to try it ourselves" |
| Materials after the session | 3 | "Please share the slides after the session" |
| Late start and slow check-in | 2 | "Started 30 minutes late, I had to leave before the end" |
| Other | 2 | "Speaker spoke a bit fast in some parts" |

**Python for Data Science Bootcamp: what to improve**

| Theme | Count | Example quote |
|---|---|---|
| Setup and installation | 4 | "Send setup instructions in advance, I lost 20 minutes installing" |
| Pace and clarity of teaching | 3 | "Hard to follow, too much code on slides without explanation" |
| Add a break | 2 | "A bit long, a short break in the middle would help" |
| More or longer sessions | 2 | "Longer session or a part 2" |
| Nothing to improve | 2 | "Nothing, it was well organised this time" |
| Other | 2 | "Share the solutions after the session" |

**AI's 3 actions for the committee**
1. Prepare before the day: test the wifi, mic and projector, and send setup instructions in advance.
2. Plan more hands-on time with mentors in the room.
3. Manage timing and materials: start on time, add a break, slow down when explaining code, and share slides and solutions afterwards.

(The full output, including the "liked most" themes, is in `ai-output-full.txt`.)

## Verification

### Full check against the source data
All 30 rows were compared against the AI output. *(This full check was done with a second AI pass, which I then reviewed. See my own hand check below.)*

| Check | Result |
|---|---|
| Theme counts | ✅ All counts match the source rows |
| Quotes | ✅ All 19 quoted examples appear word for word |
| Invented content | ✅ None found |
| Double counting | ⚠️ 2 comments were counted in two themes, so theme totals can add up to 16 for 15 comments. The AI disclosed this itself. The counts are mentions, not comments. |

### Judgement calls I would change
1. **"Content was good"** was counted as *Clear explanations*. That comment says nothing about clarity, so the theme is really 4, not 5.
2. **Action 1 claims to cover 5 workshop comments**, but one of them ("The room was too hot and a bit crowded") isn't fixed by testing the wifi, mic and projector. It covers 4.

### Insight the AI missed
Two comments in different events point the same way:
- Workshop: "Too basic for me, I already use ChatGPT daily"
- Bootcamp: "Some exercises were too hard for complete beginners"

The AI put each one in a minor category. Together they show that **attendees have mixed skill levels**, which suggests an extra action: offer beginner and advanced options, or say the level clearly when advertising each event.

### My own hand check
<!-- Fill this in after counting 2 themes yourself in Excel. -->

| Theme I counted | AI count | My count | Match? |
|---|---|---|---|
| [e.g. Workshop – Venue and tech] | 5 | [ ] | [ ] |
| [e.g. Bootcamp – Setup and installation] | 4 | [ ] | [ ] |

Time taken for my check: [ ] minutes

## Takeaways
- The AI was **accurate on counting and quoting** when the prompt asked for traceable output.
- It was **weaker at spotting patterns across groups**, which needed a person reading the source comments.
- The categories involved judgement calls that a person should review before the summary goes to the committee.
- **Always check before sharing.** The checking time is included in the automated-process timing in the README.
