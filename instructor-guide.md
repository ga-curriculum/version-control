# Instructor Guide: Version Control

## Module Overview
This module introduces the fundamental concepts of version control using Git. For many beginners, this is their first significant exposure to the Command Line Interface (CLI), which can be intimidating. The goal is to demystify the terminal and frame Git as a "time machine" or "save point system" for their code. The AI integration focuses on professional communication: using AI to transform vague updates into clear, standardized commit messages and changelogs.

## Learning Objectives
By the end of this session, students will be able to:
* **Initialize and manage** local Git repositories using the command line (`git init`, `add`, `commit`, `log`).
* **Develop** clear versioning strategies, understanding the distinction between the Working Directory, Staging Area, and Repository.
* **Employ** AI to draft professional, conventional commit messages and maintain project documentation.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| :--- | :--- | :--- |
| **50 min** | **Git Fundamentals & The CLI** | Lecture and Demo. Introduce the CLI (Terminal/Git Bash). Explain the "Three States of Git" (Working, Staging, Committed). Live demo of initializing a project and making the first commit. |
| **20 min** | **AI as a Documentation Assistant** | Live Demo. Make a messy change to a file. Ask AI: *"I updated the header and fixed a typo in the footer. Write a semantic git commit message for this."* Discuss why the AI's output is better than "fixed stuff." |
| **50 min** | **Lab: Collaborative Version Control** | Facilitate the lab. Students simulate a workflow by managing versions of a project locally. They will use AI to generate the commit messages for each "version" they save. |

---

## Delivery Notes & Teaching Tips

### 1. The "Three States" Concept
* **The Analogy:** Use a **Moving House** analogy to explain `add` vs `commit`.
    * **Working Directory:** Your house (messy, things moving around).
    * **Staging Area (`git add`):** Packing a box and sealing it. You can still rip the tape off, but it's ready to go.
    * **Repository (`git commit`):** Loading the box onto the truck. It's gone; it's saved in history.
    * 
* **The "Safety Net":** Emphasize that Version Control is about *freedom*. It allows you to break things without fear because you can always go back.

### 2. The Command Line Interface (CLI)
* **Fear Factor:** Acknowledge that the black screen with white text looks like "hacking" and can be scary.
* **Navigation:** Teach only the essentials: `ls` (list), `cd` (change directory), `pwd` (print working directory), and `mkdir` (make directory). Don't overwhelm them with complex flags yet.

### 3. AI for Professionalism
* **The "WIP" Trap:** Beginners often write commit messages like "oops," "fixed," or "updates."
* **The AI Fix:** Teach them to paste their `git diff` (or a description of changes) into AI to generate **Conventional Commits** (e.g., `fix: correct navigation padding`, `feat: add hero image section`). This builds good habits early.

---

## Common Student Issues & Solutions

* **Issue:** "Git is not recognized as a command."
    * *Solution:* Usually an installation path issue. Ensure they are using **Git Bash** (Windows) or have Zsh configured (Mac).
* **Issue:** Getting stuck in Vim (`:wq`).
    * *Solution:* This is a rite of passage. If they forget `-m` in their commit and enter Vim, guide them explicitly on how to exit (`Esc` -> `:q!`) and retry with `-m`, or how to save (`i` -> type text -> `Esc` -> `:wq`).
* **Issue:** Nested Repositories.
    * *Solution:* Students often run `git init` in their root user folder, then again in their project folder. Explain why this causes issues and how to check for a `.git` folder using `ls -a`.
* **Issue:** Forgetting to Stage (`git add`).
    * *Solution:* They run `git commit` and get "nothing to commit." Remind them of the "Packing the Box" analogy—you can't load an empty truck.

---

## Lab: Collaborative Version Control (Simulation)

**Scenario:**
You are working on a project called "Recipe Book." You need to build the structure, add a recipe, and then fix a typo, documenting every step professionally.

**Requirements:**
1.  **Setup:** Create a folder named `recipe-project`. Initialize it as a Git repository.
2.  **Version 1 (Skeleton):** Create `index.html`. Prompt AI: *"Write a commit message for creating the initial project skeleton."* Commit the file using that message.
3.  **Version 2 (Feature):** Add a recipe for "Toast" in the HTML. Run `git status` to see the change. Prompt AI for a commit message. Stage and commit.
4.  **Version 3 (Fix):** Intentionally break the code (remove a closing tag), then "fix" it. Use AI to generate a "fix" style commit message.
5.  **History:** Run `git log` and take a screenshot of your professional commit history.

---

## Debrief Questions
1.  "Why do we need the 'Staging Area'? Why not just commit everything immediately?" (Answer: To group related changes together logically).
2.  "How did the AI-generated commit messages compare to what you would have written yourself?"
3.  "If you deleted your `index.html` file right now, how would you get it back using Git?" (Answer: `git checkout` or `git restore`).

---

## Resources for the Instructor
* **Reference:** [Git Documentation - The Basics](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)
* **Tool:** [Oh My Zsh / Git Bash](https://gitforwindows.org/)
* **Visual Aid:** [Rogers' "Git Guide"](https://rogerdudler.github.io/git-guide/)
* **AI Prompt Bank:**
    * *"Explain `git rebase` vs `git merge` using a train track analogy."*
    * *"I just added a contact form to my `contact.html` file. Generate 3 options for a professional Git commit message following conventional commit standards."*
    * *"I am stuck in a Vim editor in my terminal. Give me step-by-step instructions to save and exit."*