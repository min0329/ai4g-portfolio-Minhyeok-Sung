# Learning Goal 3

**Title:**
Building and testing a source-based AI assistant for COCO (no coding, in NotebookLM)

---

## 1. What will you achieve?

I will learn how to build an AI assistant that answers newcomers' questions **only from official sources**, and how to test and improve it with measurable results. I will build it in **Google NotebookLM** (free, no coding).

Concretely, I will:

1. **Build** a COCO assistant with at least **15 official sources** (e.g. Gemeente Den Haag, IND, government.nl, Belastingdienst, healthcare and housing pages) on the topics newcomers found hardest in our survey.
2. **Make a test set** of **20 real newcomer questions** from our survey, plus **5 questions the assistant should not answer** (outside its sources), where it should say it does not know and point to an official service.
3. **Compare with a normal chatbot:** first ask the same 20 questions to a general AI chatbot (free ChatGPT) without my sources. This is my comparison point ("round 0").
4. **Test and improve my assistant in 3 rounds** (round 1 = first version). After each round I improve the sources and the assistant's instructions (custom chat settings: tone, step-by-step answers, always citing the source) and test again.
5. **Score every answer** in an Excel sheet: correct / partly correct / wrong, cites a source yes/no, clear for a newcomer yes/no.

**Target:** in the final round at least **16 of 20 answers correct with a cited source**, and at least **4 of 5** out-of-scope questions handled correctly — clearly better than the general chatbot (round 0) and improved compared to round 1.

**I will be finished when:**
My COCO assistant, my test set and my scoring sheet showing all 3 rounds (with the improvement from round 1 to round 3) are in my portfolio and demonstrated to my team.

---

## 2. Why do you want to achieve it?

_[Rewrite this in your own words]_
Our team plans a chatbot that guides newcomers, and I want to understand how such an assistant actually works and how you make it reliable — without needing to code. Our survey showed that newcomers struggle with information that is spread out, outdated or hard to trust, and that they trust official sources most. An assistant that only answers from official sources and always shows where its answer comes from tackles exactly that. I also want to learn how businesses can use AI tools like this to work faster, and how to measure whether an AI tool really does a good job.

**My starting level:** I have used AI chatbots as a normal user, but I have never built an AI assistant, written instructions for one, made a test set, or measured and improved AI answers systematically.

---

## 3. How will you achieve it?

1. **Learn the tool:** go through Google's official NotebookLM help guides (adding sources, chatting with sources, citations, custom chat settings) and try each feature.
2. Choose 4–5 topics from our survey results (e.g. housing, registration/BSN, health insurance, GP registration, toeslagen).
3. Collect at least 15 official sources (web pages or PDFs) and add them to the notebook.
4. Write the test set: 20 newcomer questions + 5 out-of-scope questions; get feedback on it from my supervisor.
5. **Round 0:** ask the 20 newcomer questions to free ChatGPT without my sources and score the answers.
6. **Round 1:** ask all 25 questions to my assistant, check each answer against the official source, score it in Excel.
7. Analyse which answers went wrong and why (missing source? unclear instructions?), then improve sources and instructions.
8. **Rounds 2 and 3:** test again with the same questions and score again.
9. Demonstrate the assistant to my team and agree which parts (test set, sources, instructions) the team reuses for the COCO chatbot.
10. Log every round in my learning log: what I changed, why, and what happened to the scores.

---

## 4. Who or what do you need?

**People:**
- My supervisor: feedback on my test set and scoring method.
- My team: input on which topics matter most; audience for the demo.
- A Dutch-speaking teammate: help checking sources that are only in Dutch.

**Tools & software:**
- Google NotebookLM (free with a Google account): https://notebooklm.google.com/
- Excel for the scoring sheet.

**Courses & resources (all free):**
- Google's official NotebookLM Help Center: https://support.google.com/notebooklm/
- Official sources: Gemeente Den Haag, IND, government.nl, Belastingdienst.
- Our COCO survey findings (to choose topics and questions).

**Possible obstacles, and what I will do about them:**
- *Daily question limit on the free plan* → spread each test round over 2 days and plan my questions in advance.
- *Official sources are in Dutch or very long* → use English pages where possible; ask a Dutch-speaking teammate to check.
- *Scoring is subjective* → use a fixed scoring rubric and check every answer against the official source; ask a teammate to double-check 5 answers.
- *I do not reach the target* → I still report the improvement honestly and explain in my reflection why some questions stayed difficult.

---

## 5. Timeline

**Start date:** 14 December 2026 (Week 15)

**Target completion date:** 15 January 2027 (end of Week 17)

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | NotebookLM learned; 15+ sources added; test set (25 questions) ready | 18 Dec 2026 |
| 2 | Round 0 (general chatbot) and round 1 tested and scored | 20 Dec 2026 |
| 3 | Round 2 improved, tested and scored | 8 Jan 2027 |
| 4 | Round 3 tested and scored; demo to team | 15 Jan 2027 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 3 - Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Build
    Learn NotebookLM + collect sources  :a1, 2026-12-14, 3d
    Write test set (25 questions)       :a2, 2026-12-16, 3d

    section Test and improve
    Round 0 + round 1 + scoring         :b1, 2026-12-18, 3d
    Christmas break                     :crit, br, 2026-12-21, 14d
    Improve + round 2                   :b2, 2027-01-04, 5d
    Improve + round 3                   :b3, 2027-01-09, 4d

    section Deliver
    Demo to team                        :milestone, m1, 2027-01-15, 0d
```

---

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 2026-12-11 | Wrote this plan. Used Claude (AI) to help structure and draft it; I reviewed and adapted the content. | Waiting for supervisor approval |
