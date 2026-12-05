# Automated Event Feedback Reporting

An automated workflow that collects event feedback, cleans it, shows it on a dashboard, and uses generative AI to summarise the written comments. It cut the time to produce a committee summary **from 15 minutes to about 7 minutes per event (over 50% faster)**, including the time spent checking the AI's output.

Built for the NSBM Artificial Intelligence Association.

![Power BI report](power-bi-report.png)
*Report showing synthetic sample data only.*

---

## The problem

After each event, a committee member had to tally ratings by hand, read every comment, and write a summary for the committee. This was slow, inconsistent and easy to get wrong.

## The solution

```
Microsoft Forms  →  Power Automate  →  Excel (OneDrive)  →  Power Query  →  Power BI
  (QR code)          (new response        (Responses          (cleaning)      (dashboard)
                      → new row)           table)
                                                   ↓
                                          Generative AI (Claude)
                                     → themes + committee summary
                                     → checked by a person before sharing
```

| Stage | Tool | What it does |
|---|---|---|
| Collect | Microsoft Forms | Anonymous feedback form, shared by QR code |
| Capture | Power Automate | Adds each new response to an Excel table automatically |
| Store | Excel (OneDrive) | Single table of all responses, with a `Source` column marking real or sample data |
| Clean | Power Query (Power BI Desktop) | Sets data types, trims text, removes blanks, adds a `Satisfied` flag |
| Report | Power BI + DAX | One-page dashboard: KPIs, ratings by event, would-return split, requested topics, comments |
| Summarise | Claude | Groups free-text comments into themes and drafts a 5-line committee summary |
| Check | Manual review | Counts and quotes checked against the source data before sharing |

## Results

| | Manual process | Automated process |
|---|---|---|
| Time per event (30 responses, 2 events) | 15 min | ~7 min |
| Includes | Tallying ratings, reading comments, writing the summary | Refreshing the dashboard, running the AI summary, **checking the AI's output**, editing the final summary |

The time saved is measured from one timed run of each process on the same data. Manual time is likely to grow with the number of responses, while the automated process should stay about the same. I haven't measured this at larger volumes yet.

## Real-world use

The form has been used for **2 real AI Association events**. Real responses are kept private and are not included in this repository or in any screenshots.

## Responsible data and AI choices

- **Anonymous form:** no names or emails are collected.
- **Real responses are kept apart from sample data** using a `Source` column (`Form` or `Imported sample`) and a dashboard filter.
- **Real responses are not sent to external AI tools.** The AI summary was tested on synthetic data only.
- **Small samples are flagged:** the dashboard shows the response count, so a few responses aren't read as a firm conclusion. This matters most for ratings about individual speakers.
- **AI output is always checked by a person.** See [`ai-summary-review.md`](ai-summary-review.md) for the prompt, the output, and what the check found: accurate counts and quotes, two questionable category choices, and one pattern across events that the AI missed.

## Screenshots

| Power Automate flow | Power Query cleaning steps |
|---|---|
| ![Flow](flow-success.png) | ![Power Query steps](power-query-steps.png) |

## Dashboard measures (DAX)

```
Total Responses = COUNTROWS(Responses)
Avg Overall     = AVERAGE(Responses[Overall])
Satisfaction %  = DIVIDE(CALCULATE(COUNTROWS(Responses), Responses[Satisfied] = "Yes"), [Total Responses])
Would Return %  = DIVIDE(CALCULATE(COUNTROWS(Responses), Responses[AttendAgain] = "Yes"), [Total Responses])
```

## Repository contents

| File | Description |
|---|---|
| `README.md` | This file |
| `ai-summary-review.md` | AI prompt, output, and verification notes |
| `ai-output-full.txt` | Full AI response |
| `sample-responses.csv` | 30 synthetic responses used for testing |
| `Event Feedback Report.pbix` | Power BI report (sample data) |
| `*.png` | Screenshots |

## Limitations and next steps

- Time saving is based on one timed run of each process. I'd repeat the timing on a larger real event.
- The AI step is still copy-and-paste. Next, I'd automate it inside the approved Microsoft 365 environment (for example, Copilot), so real responses can be summarised without leaving it.
- I'd add a beginner/advanced question to the form, since the comments suggest attendees have mixed skill levels.
