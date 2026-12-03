# Lab 4 Portfolio Presentation

**Target length:** 8–10 minutes  
**Presenter:** Anshdeep Singh  
**Roll number:** 2601060158  
**Section:** D  
**Programme:** BCA, Artificial Intelligence & Data Science  
**University:** K.R. Mangalam University, Gurugram  
**Expected graduation:** 2029

> Replace the GitHub Pages URL below with the live URL after Pages is enabled. State only the platform progress shown in your current `PROGRESS.md`.

## 0:00–1:00 — Introduction

“Good morning/afternoon. I’m Anshdeep Singh, Roll No. 2601060158, Section D. I’m a BCA student in Artificial Intelligence and Data Science at K.R. Mangalam University. I’m especially interested in machine learning and data science. Today I’ll show my CSE103 lab work and the portfolio I’m building to organise my projects and learning goals.”

## 1:00–3:00 — Profiles and Resume

“This is my GitHub profile. My profile README introduces my course, interests, skills, and project links. My GitHub work is organised into repositories so the project files and documentation are easy to find.”

Open the profile README, then the LinkedIn profile. Point out your headline, education, and skills. Open the resume PDF in the CSE103 repository. It is a one-page resume with my education, skills, and project work.

“I’m still building my experience, so I list only skills and work I can explain. My coding-platform tracker shows what I have completed and what is still pending.”

## 3:00–6:00 — Project Demonstration

### CSE103 repository

Open `cse103-lab-LAB3` and show the root README, repository topics, and folders `src/`, `tests/`, and `docs/`.

“This repository contains my CSE103 lab work. The source code is in `src/`, the test placeholder is in `tests/`, and the setup guide is in `docs/`. The `.gitignore` keeps generated files, local settings, and temporary files out of Git.”

Show the commit history with `git log --oneline` if the repository is cloned locally.

“The commit history shows how I recorded changes as I organised the repository and updated its documentation.”

### Lab 2 shell script

Open your own Lab 2 folder and run your system-report script. Use the actual filename from your lab files; the manual’s example is `script6_sysreport.sh`.

“This script gathers system information in one run. I’ll explain the sections it prints, such as processor, memory, disk, processes, or uptime, based on my script’s actual output.”

### API interaction

If `curl` and `jq` are available, run:

```bash
curl https://api.github.com/users/Anshdeeps1504 | jq '.name, .public_repos'
```

“`curl` sends a request to the GitHub API and receives JSON. `jq` selects the name and public repository count from that response.”

## 6:00–8:00 — Roadmap and Learning Progress

Open `LEARNING_ROADMAP.md` and briefly show the semester plan.

“My roadmap starts with programming and computer-science foundations. I chose the Data Science and AI/ML track because it matches my interests. It includes skills, project ideas, and monthly targets that I can review and adjust as I progress.”

Open `PROGRESS.md`.

“This tracker records my HackerRank, LeetCode, and freeCodeCamp links and current progress. I keep pending items marked as pending and update the counts after I complete an activity.”

Tell one specific, real challenge you faced in a lab and how you worked through it.

## 8:00–9:00 — Portfolio Website

Open the live GitHub Pages site after it has been enabled. Expected address:

`https://Anshdeeps1504.github.io/developer-portfolio/`

“This portfolio brings together my introduction, projects, skills, roadmap, and links. I built the page with HTML and CSS and host it using GitHub Pages.”

Show the About, Featured Projects, Skills, Learning Plan, and Contact sections.

## 9:00–10:00 — Conclusion and Questions

“This lab helped me connect my coding practice with version control, documentation, and presenting my work. I plan to keep improving my Python and data-science skills and update my portfolio as I complete more projects. Thank you. I’m happy to answer questions.”

If you are asked about a topic you have not studied yet, answer honestly and connect it to your roadmap rather than guessing.

## Before presenting

- Be ready to describe one real challenge you faced.
- Confirm the live GitHub Pages address works.
- Make sure `PROGRESS.md` reflects your actual platform status.
- Prepare browser tabs for your GitHub profile, CSE103 repository, roadmap, progress tracker, live website, and LinkedIn profile.
- Open your own Lab 2 script in the terminal and confirm the filename and output before presenting.
- Practise twice with a timer and aim for about nine minutes.
