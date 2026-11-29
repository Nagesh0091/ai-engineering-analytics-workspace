# Development Log: What We Did So Far

Project: **AI Engineering & Analytics Workspace**
Builder: Nagesh Agrawal
Date: 29 Nov 2026

This log is written in simple words, so that anyone, even without an IT background, can follow what was done and why.

**Status key:** ✅ Done · 🔄 Doing now

---

## Part 1: Planning the project

| # | What we did | Status | Short comment |
|---|---|---|---|
| 1 | Decided the idea: one smart workspace where a person can work like a Data Scientist, Data Analyst, GenAI Engineer and Agentic AI Engineer | ✅ | A clear idea comes before any code. |
| 2 | Wrote the project plan in a document called the README | ✅ | The README is the cover page that explains the project to everyone. |
| 3 | Checked the plan for gaps and improved it (safety, steps, roadmap) | ✅ | Finding mistakes on paper is cheaper than finding them in code. |
| 4 | Decided to start small: build only the Data Scientist part first | ✅ | One finished part is better than four half-finished parts. |
| 5 | Decided to create folders only when we need them | ✅ | A tidy project grows step by step. |

## Part 2: Setting up the tools and GitHub

| # | What we did | Status | Short comment |
|---|---|---|---|
| 6 | Installed the tools: Git (saves versions), Python (the programming language), VS Code (the editor) and GitHub CLI (`gh`, controls GitHub from the terminal) | ✅ | Like gathering your pen, paper and desk before you start writing. |
| 7 | Created the project folder and switched on Git inside it with `git init` | ✅ | Git now remembers every change, like "track changes" in Word. |
| 8 | Created three starter files: `README.md`, `.gitignore` and `.env.example` | ✅ | Every safe project begins with these three. |
| 9 | Filled `.gitignore`, the list of files that must never be uploaded, such as passwords | ✅ | Protects secrets before anything goes online. |
| 10 | Filled `.env.example`, a blank form that shows which settings the project needs | ✅ | Helps anyone set up the project without seeing real passwords. |
| 11 | Signed in to GitHub from the terminal with `gh auth login` | ✅ | A one-time login so the computer can work with your GitHub account. |
| 12 | Created the project's online home on GitHub with `gh repo create`, named `ai-engineering-analytics-workspace` | ✅ | GitHub is like Google Drive for code: a backup that others can see. |
| 13 | Saved the first snapshot with `git commit` and uploaded it with `git push` | ✅ | The first version of the project is now safely online. |

## Part 3: Starting the backend

The backend is the hidden engine of the application. Users never see it, but everything depends on it.

| # | What we did | Status | Short comment |
|---|---|---|---|
| 14 | Created the folders where the backend code will live | ✅ | A tidy folder structure makes the project easy to understand. |
| 15 | Created a private toolbox for this project, called a virtual environment (`.venv`) | ✅ | Keeps this project's tools separate from everything else on the computer. |
| 16 | Allowing Windows to switch on the toolbox | 🔄 | Windows blocks scripts by default, so we give permission once for our own account. |

---

## Small dictionary

| Word | Simple meaning |
|---|---|
| **Git** | A tool that remembers every version of your files, like a time machine. |
| **GitHub CLI (gh)** | A small program that lets you control GitHub by typing commands. |
| **GitHub** | A website that stores your Git projects online, like Google Drive for code. |
| **Repository (repo)** | A project folder that Git is watching. |
| **Commit** | Saving a snapshot of your work with a short note. |
| **Push** | Uploading your saved snapshots to GitHub. |
| **README** | The cover page that explains what the project is. |
| **.gitignore** | A list of files that must never be uploaded. |
| **.env** | A private file for passwords and keys. It is never shared. |
| **Backend** | The behind-the-scenes engine of an app. |
| **Virtual environment** | A separate toolbox for one project. |
| **Terminal** | The window where you type commands to the computer. |

---

*Last updated: 29 Nov 2026*