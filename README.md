# CSE103 Lab — Foundations of Computing, Linux & GitHub Workflows

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Version%20Control-Git%20%26%20GitHub-F05032?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/OS-Linux%20%2F%20WSL-FCC624?logo=linux&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

> **Student:** Anshuman Jena (`2601840006`)  
> **Programme:** B.Sc. (Hons.) Data Science | K.R. Mangalam University, Gurugram  
> **Course:** Computer Fundamentals & Career Pathways (`CSE103`)  
> **Portfolio Website:** [anshaj17.github.io/developer-portfolio](https://anshaj17.github.io/developer-portfolio/)

---

## Overview

This repository houses practical laboratory work, shell automation scripts, Python source code, REST API interaction exercises, and documentation completed across **Labs 1 through 4** of the **CSE103** curriculum. It follows standard software engineering repository conventions with modular source, testing, and documentation directories.

---

## Repository Directory Structure

```text
cse103-lab-LAB3/
├── README.md                        # Project overview, badges, and setup guide
├── .gitignore                       # Comprehensive Python, IDE, and OS ignore rules
├── hackerrank_python_basic.pdf      # HackerRank Python (Basic) skill verification certificate
├── src/
│   └── main.py                      # Core Python scripts and lab exercises
├── tests/
│   └── test_main.py                 # Unit test suite placeholder
└── docs/
    └── setup.md                     # Prerequisites and local execution instructions
```

---

## Laboratory Modules Summary

| Lab Module | Core Focus Area | Key Practical Deliverables |
| :--- | :--- | :--- |
| **Lab 1** | Computer Architecture & OS Fundamentals | Hardware specification auditing (CPU/RAM/Storage), hierarchical directory design, algorithmic flowcharts, OS process/resource monitoring, and binary conversions. |
| **Lab 2** | Linux Administration & Shell Scripting | Executable Bash scripts (`variables`, `loops`, `conditionals`), automated file operations, text pipelines (`grep`, `awk`, `sed`, `cut`), permissions (`chmod`/`chown`), and `bash -x` debugging. |
| **Lab 3** | Version Control & GitHub Workflows | Local-to-remote synchronization, PAT authentication, Conventional Commits, feature branching, Pull Requests, REST API queries (`curl` + `jq`), and repository standardisation. |
| **Lab 4** | Skill Profiling & Career Roadmapping | Self-assessment baseline, **Track B (Data Science & AI / ML)** selection, coding platform tracking (`HackerRank` & `LeetCode`), 6-semester roadmap, and GitHub Pages portfolio. |

---

## Getting Started

### Prerequisites
* **Python** `3.8` or higher
* **Git** `2.x` or higher
* **Bash / Linux Shell** (Ubuntu, WSL, or Git Bash)
* **CLI Utilities:** `curl`, `jq` (for REST API exercises)

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Anshaj17/cse103-lab-LAB3.git
   cd cse103-lab-LAB3
   ```

2. **Run the main Python script:**
   ```bash
   python3 src/main.py
   ```

3. **Test GitHub REST API integration via CLI:**
   ```bash
   curl -s https://api.github.com/users/Anshaj17 | jq '.name, .public_repos'
   ```

---

## Coding Profiles & Portfolio Links

* **Developer Portfolio Index:** [github.com/Anshaj17/developer-portfolio](https://github.com/Anshaj17/developer-portfolio)
* **Live Portfolio Website:** [anshaj17.github.io/developer-portfolio](https://anshaj17.github.io/developer-portfolio/)
* **6-Semester Learning Roadmap:** [LEARNING_ROADMAP.md](https://github.com/Anshaj17/developer-portfolio/blob/main/LEARNING_ROADMAP.md)
* **Coding Progress Tracker:** [PROGRESS.md](https://github.com/Anshaj17/developer-portfolio/blob/main/PROGRESS.md)
* **HackerRank:** [hackerrank.com/profile/jena83866](https://www.hackerrank.com/profile/jena83866)
* **LeetCode:** [leetcode.com/u/Anshaj17](https://leetcode.com/u/Anshaj17/)
* **LinkedIn:** [linkedin.com/in/anshuman-jena-21b453430](https://www.linkedin.com/in/anshuman-jena-21b453430)

---

## Commit Convention

All commits in this repository follow the **Conventional Commits** specification (`feat:`, `fix:`, `docs:`, `chore:`) to maintain a clean, auditable history.