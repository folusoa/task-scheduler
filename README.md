# Task Scheduler

**Live demo:** [huggingface.co/spaces/folusoa/task-scheduler](https://huggingface.co/spaces/folusoa/task-scheduler) (runs in your browser, no setup)
&nbsp;·&nbsp;
<a href="https://colab.research.google.com/github/folusoa/task-scheduler/blob/main/task_scheduler.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

An AI-powered task scheduler that learns *when* you're most likely to actually get something done.

You write a messy brain dump of everything on your plate. Gemini breaks it into individual tasks and puts each one in a category. You then tell it how you feel about each task. The scheduler uses both signals to decide where each task goes in your day.

## Why

1. **What's not scheduled is not completed.**
2. **People finish tasks that have the least friction.** Some people like to eat the frog first. Others want a few easy wins before the hard stuff. A good scheduler should learn which kind of person you are, not assume.

## How it works

```
brain dump ──► Gemini ──► tasks + category ──► you set eagerness ──► schedule
                                                                       │
                                     user profile (time_matrix) ◄──────┘
```

**1. Categorize with Gemini.** `parse_brain_dump()` sends the raw text to Gemini with a JSON response type. Each task comes back with a type:

| Category | Example |
| --- | --- |
| `menial` | sending an email |
| `multi-step` | finishing slides for a class |
| `early_mountain` | something in unfamiliar territory that's hard to start |

**2. Capture eagerness.** In the UI, each task has an *eager* / *avoiding* toggle. Leaving it blank means *neutral*.

**3. Schedule.** Eagerness is weighted **equally** with the category. The pair is then compared against the other tasks in the same cycle to pick the best time slot (`morning`, `afternoon`, `evening`). For example, a menial task you're eager about is likely to be scheduled early. A menial task you're avoiding might not get priority.

**4. Learn the user.** Each `User` keeps a `time_matrix` profile: a probability distribution over time slots for every `(task_type, willingness)` pair. It starts uniform (≈0.333 per slot). As tasks are completed, it shifts toward when *this* user actually gets each kind of task done.

## Run it

**Easiest:** use the [Hugging Face Space](https://huggingface.co/spaces/folusoa/task-scheduler).

**In Colab:**
1. Click the *Open in Colab* badge above.
2. Get a free API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
3. In Colab, open the key icon (Secrets) in the left sidebar. Add `GEMINI_API_KEY` and turn on notebook access.
4. Run all cells. Gradio prints a public `gradio.live` link.

**Locally:**
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your_key_here
python app.py
```

## Stack

Python · Gemini (`google-genai`) with structured JSON output · Gradio

## Status and next steps

This is a work in progress. Done so far: categorization, eagerness capture and the user profile structure.

- [ ] Update `time_matrix` from completed tasks (`historical_tasks`)
- [ ] Break `multi-step` and `early_mountain` tasks into substeps with small rewards
- [ ] Use deadlines mentioned in the brain dump
- [ ] Learn `keyword_habits` (e.g. "email" → always done in the morning)
- [ ] Measure it: does the learned schedule beat the default "light tasks before noon" rule?
