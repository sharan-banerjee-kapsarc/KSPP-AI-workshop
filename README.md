# What AI can and cannot do for policy research

Prompt cards, checklists and links for the **KSPP AI Workshop** (KAPSARC): a 90-minute, hands-on session for
policy researchers on free AI accounts.

**Open the page: [https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/)**

Every task in the workshop works on one question: *“What impact has the West-Asia war had on the GCC economy?”*

## The four activities

| | Activity | Goal | What you do | On the page |
|---|---|---|---|---|
| 01 | Plan the briefing | Prompting | Run three versions of one prompt for your group's reader, then agree a five-row research plan. | [Activity 1](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/#a1) |
| 02 | Source race | Research tools | Race one plan row in a chatbot, a paper search and the data, and score what you find. | [Activity 2](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/#a2) |
| 03 | Four fact-check audits | Limits | Ask a chatbot for a briefing paragraph and audit its numbers and sources four ways. | [Activity 3](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/#a3) |
| 04 | Plan your project | Orchestration | Ask a chatbot to plan a research project with agents and skills, and check the plan before anything runs. | [Activity 4](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/#a4) |

After the workshop, the [Keep it](https://sharan-banerjee-kapsarc.github.io/KSPP-AI-workshop/#keep) section has the prompting cheat sheet, the research tools, three
prompts for your own project, a folder template, and what an agent and a skill look like inside.

## How to use the page in the session

1. Open the link on your **laptop**, not your phone: you will paste the prompts into a chat on the laptop.
2. Go to your activity, fill in the highlighted blanks, and press **Copy prompt**.
3. Paste into a **new** chat in ChatGPT, Claude or Gemini.

Never paste confidential, unpublished or personal data into a free AI account. The blanks you fill in on the
page are saved only in your own browser; nothing is sent anywhere.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The whole page: one file, no build step and no outside scripts. |
| `slides/` | The activity slides and a few key slides, exported from the workshop deck. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

The page is generated. Do not edit `index.html` by hand. The text lives in `_build/workshop_content.py` in the
workshop's source folder, which is not in this repository. Edit it there, run
`python _build/build_site.py --slides`, then commit and push the result.

## Credits

Research-tool material adapted from S. M. Sirin, *AI-Research 101* (2026). Prompting and verification material
adapted from Maršál & Hatipoglu, *Generative AI for Evidence-Based Oil Markets* (KAPSARC, 2026). Free tiers and
tool details were checked in December 2026 and change often.
