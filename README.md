<div align="center">

# Joseph Jonathan Fernandes

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=620&lines=Software+Engineer+%E2%80%94+Automotive+Embedded+Systems+%26+AI%2FML;AUTOSAR+%C2%B7+Test+Automation+%C2%B7+Edge+AI+%C2%B7+Full-Stack;B.E.+Computer+Engineering+(AI%2FML+Honors)+%C2%B7+CGPA+9.74" alt="Typing SVG" />

Goa, India · **Visteon Corporation** (AUTOSAR Team) · **GATE Qualified** (CSE & DA)

<p>
  <a href="https://jjf-eight.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-jjf--eight.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  &nbsp;
  <a href="mailto:josephfernandes273@gmail.com"><img src="https://img.shields.io/badge/Email-josephfernandes273@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/joseph-jonathan-fernandes/"><img src="https://img.shields.io/badge/LinkedIn-joseph--jonathan--fernandes-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  &nbsp;
  <a href="https://medium.com/@josephfernandes273"><img src="https://img.shields.io/badge/Medium-Technical_Articles-12100E?style=flat-square&logo=medium&logoColor=white" alt="Medium" /></a>
  &nbsp;
  <a href="https://gitroll.io/profile/u4C3j8q7Z5Dfo3CM3DGcEeo9A8Fn2"><img src="https://img.shields.io/badge/GitRoll-Code_Profile-00C853?style=flat-square&logo=git&logoColor=white" alt="GitRoll" /></a>
</p>

<p>
  <a href="#at-a-glance">At a Glance</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#technical-skills">Skills</a> ·
  <a href="#education--achievements">Education & Achievements</a> ·
  <a href="#github-stats">Stats</a>
</p>

</div>

---

## At a Glance

| Production Embedded | Edge AI Research | Academics & Credentials | Hackathons & Writing |
|---|---|---|---|
| **Software Engineer 1** @ Visteon | **Vāksetu** (ISL Recognition) | **9.74 CGPA** · AI/ML Honors | **1st Place** — HackAura 2025 |
| **100% coverage** across 14 AUTOSAR modules | **2.37 ms** p50 CPU inference (~6.2× faster) | **GATE Qualified** — CSE & DA | **Top 7 / 80+** — HackIndia Spark 3 |
| **100,000+** MISRA-C / CERT-C warnings triaged | **IIT Delhi** (EMPOWER) & **NIT Goa** | **55 NPTEL** courses (top tiers) | **Medium** — Embedded C deep dives |

Software Engineer on the AUTOSAR team at **Visteon Corporation** (Goa), focused on test automation, internal tooling, QA, and defect analysis for production automotive software. Joined full-time in August 2026 after an automotive embedded systems internship and graduating in Computer Engineering (AI/ML Honors).

---

## Experience

### Software Engineer 1 · Visteon Corporation
**August 2026 – Present · Goa · AUTOSAR Team**

Test automation, tool creation, scripting, QA, defect finding, and development work on production AUTOSAR software.

- **Internal Tooling:** Built a desktop GUI tool (shipped as an executable) that populates multi-sheet Excel test reports from text and image inputs — featuring drafts, autosave, image pasting, test-case cloning, and reusable templates; **cut a 40–50 minute manual report task to 5–10 minutes**.

**Tools & Standards:** `Robot Framework` · `VectorCAST` · `AUTOSAR` · `MISRA-C` · `CERT-C` · `CANoe` · `CANalyzer` · `UDS` · `Diagnostics` · `Klocwork` · `Python` · `GitLab` · `JIRA` · `Linux` · `Git`

---

### Software Engineering Intern · Visteon Corporation
**July – September 2025 · Pune · Automotive Embedded Systems**

Embedded in a 7-person team responsible for production-grade AUTOSAR ECU modules. Took ownership of unit-testing deliverables ahead of a customer compliance audit within 8 weeks of onboarding.

| Metric | Result |
|---|---|
| Module coverage achieved | **100%** branch / statement / function — 14 AUTOSAR modules |
| Static analysis processed | **100,000+** MISRA-C, CERT-C, and Klocwork warnings |
| Deviation approval rate | **99%+** across reviewed warnings |
| Klocwork fixes proposed | **~5%** of flagged issues targeted for next release |

- Automated Excel-based warning analysis workflows with Python, eliminating manual triaging time
- Authored internal documentation and MS Teams resources adopted by the full embedded team

**Tools & Standards:** `VectorCAST` · `Klocwork` · `AUTOSAR` · `MISRA-C` · `CERT-C` · `Python` · `GitLab` · `JIRA` · `WSL2`

---

## Featured Projects

### [Vāksetu](https://github.com/JosephJonathanFernandes/sign_to_text_module) — Edge-Optimized Indian Sign Language Recognition
`Python` · `PyTorch` · `ONNX Runtime` · `MediaPipe` · `spaCy`
- **Accuracy & Speed:** **93.30%–95.35%** duplicate-filtered accuracy on 300 sign classes (`88.61%` on 301 classes at `< 0.99`); **2.37 ms** p50 ONNX Runtime CPU inference (**~6.2× faster** than PyTorch).
- **Open Science:** Code & weights on [Zenodo (DOI: 10.5281/zenodo.25888902)](https://doi.org/10.5281/zenodo.25888902) · 118,114-sample dataset [released on Zenodo](https://zenodo.org/records/23004815).
- **Recognition:** Paper presented at **EMPOWER 2026 (IIT Delhi)**; accepted for oral presentation at **ICMAI-MAC 2026 (NIT Goa)**.

### [goldbach-simd](https://github.com/JosephJonathanFernandes/goldbach-simd) — High-Throughput SIMD Goldbach Verifier
`C++` · `AVX2` · `Multithreading`
- Cache-blocked segmented bucket sieve with **AVX2 bit-parallel checks**, multithreading, and checkpointing.
- Verifies up to **$10^{12}$ in ~3.3 minutes** (**~4.3B evens/s** peak throughput).

### [realtime-cdag-cosched-sim](https://github.com/JosephJonathanFernandes/realtime-cdag-cosched-sim) — Real-Time Conditional DAG Co-Scheduling Simulator
`C++17` · `Discrete-Event Simulation`
- Simulates real-time co-scheduling and branch-adaptive reprioritization of computational tasks and network messages in conditional DAGs under shared-channel contention.

### [connect4-selective-search](https://github.com/JosephJonathanFernandes/connect4-selective-search) — 64-Bit Bitboard Alpha-Beta Search Study
`C++17` · `Python`
- Reproducible empirical study of lazy evaluation and selective root deepening in Connect Four alpha-beta search, benchmarked against Pascal Pons' exact solver on a CPU-only laptop.

### [DevClean](https://github.com/JosephJonathanFernandes/DevClean) · [autogit-cli](https://github.com/JosephJonathanFernandes/autogit-cli) — Developer Tooling
`Python` · `Go` · `Homebrew` · `Scoop`
- **DevClean:** Filesystem-first storage auditor and transactional cleanup engine for developer workstations (distributed via Homebrew & Scoop).
- **autogit-cli:** Lightweight Go CLI that watches Git repositories, runs pre-commit checks, generates Conventional Commits, and pushes automatically.

### [Exoscope](https://nasaexoscope.vercel.app/) ([Frontend](https://github.com/JosephJonathanFernandes/Nasa-Space-Hackathon-WizCoders-frontend) · [Backend](https://github.com/JosephJonathanFernandes/Nasa-Space-Hackathon-WizCoders-backend)) — NASA Space Apps Challenge
`React` · `TypeScript` · `FastAPI` · `Groq API`
- AI-powered exoplanet detection platform with ML light-curve analysis and a **RAG chatbot** (Team of 4).

<details>
<summary><strong>More Projects (8)</strong> — AI Systems, Full-Stack & Networking</summary>

<br/>

| Project | Description | Stack |
|---|---|---|
| **[TechPulse](https://github.com/JosephJonathanFernandes/TechPulse)** | Personal tech intelligence system with event clustering, knowledge graph, anomaly detection, Flask dashboard & WhatsApp briefings | Python, Flask, NLP |
| **[AstroDesk](https://github.com/JosephJonathanFernandes/astrodesk)** · [Live](https://astrodesk.onrender.com/) | Real-time Near-Earth Object tracking with 3D orbital visualization & multi-agent AI story generation | Python, Flask, Groq, Skyfield |
| **[CrowdSense](https://github.com/JosephJonathanFernandes/CrowdSense)** | Real-time disaster detection analyzing tweets with anomaly detection, spaCy NER, Leaflet & Twilio SMS | Python, Flask, spaCy, Twilio |
| **[PaperTrail](https://github.com/JosephJonathanFernandes/PaperTrail)** | Verifies cited papers against CrossRef, OpenAlex & Semantic Scholar to catch fabricated citations and locate legal open-access copies | Python |
| **[TaskExpert](https://github.com/JosephJonathanFernandes/HackIndia-Spark-3-2025-WizCoders)** *(HackIndia Spark 3)* | Knowledge-graph task scheduler with dependency resolution using symbolic AI (MeTTa) | Python, MeTTa, Hyperon |
| **[EcoSort-AI](https://github.com/JosephJonathanFernandes/EcoSort-AI)** *(Global AI Buildathon)* | 6-class waste classification with gamified eco-points reward system | Python, Flask, PyTorch |
| **[CmdBridge](https://github.com/JosephJonathanFernandes/CmdBridge)** | Cross-platform natural-language terminal assistant | C |
| **[Advanced Port Scanner](https://github.com/JosephJonathanFernandes/advanced-port-scanner)** | Multi-threaded network scanner with GUI, banner grabbing, and export | Python, Tkinter, Matplotlib |

</details>

---

## Technical Skills

<div align="center">

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

| Domain | Technologies |
|---|---|
| **Embedded & Systems** | C · C++ · Embedded C · AUTOSAR · MISRA-C · CERT-C · CAN · UDS · VectorCAST · Klocwork · Linux |
| **Testing & Automation** | Robot Framework · VectorCAST · Unit Testing · Test Automation · Scripting · Internal Tooling · Static Analysis · QA |
| **AI / ML** | PyTorch · ONNX Runtime · MediaPipe · spaCy · Groq API · RAG Pipelines · Streamlit |
| **Backend & Web** | Python · Flask · FastAPI · React · TypeScript · SQL · REST APIs |
| **Dev Practices** | Git · GitLab · GitHub Actions · JIRA · WSL2 · Agile/Scrum |

---

## Education & Achievements

**B.E. Computer Engineering (AI/ML Honors)** — Goa College of Engineering, Farmagudi, Ponda, Goa  
**CGPA: 9.74** · 2022–2026 · **GATE Qualified:** CSE & DA streams

| Year | Achievement |
|---|---|
| 2026 | **EMPOWER 2026 (IIT Delhi)** — Presented the Vāksetu research paper |
| 2026 | **ICMAI-MAC 2026 (NIT Goa)** — Vāksetu abstract accepted for oral presentation |
| 2025 | **HackAura** — 1st place (national hackathon, 30 teams) |
| 2025 | **HackIndia Spark 3** — Top 7 of 80+ teams, Goa region |
| 2025 | **Infofest, Goa University** — 1st place |
| 2025 & 2026 | **GATE** — Qualified in Computer Science (CSE) and Data Analytics (DA) |
| Ongoing | **NPTEL** — 55 courses; Domain Scholar (Programming & Data Science), Superstar, Megastar, Evangelist |
| 2023, 2025, 2026 | **Technix Quiz** — Co-organized state-level technical quiz |
| Multiple | 1st-place and 2nd-place finishes in inter-college debates, quizzes, and coding competitions |
| 2023–2025 | **CodeChef** rating 1025 · **HackerRank** — C, Python, SQL, Java badges |

---

## Writing

Articles on embedded C on [Medium](https://medium.com/@josephfernandes273), including `static` and `volatile` in C and what the compiler does with them.

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats-sigma-five.vercel.app/api?username=JosephJonathanFernandes&show_icons=true&hide_border=true&bg_color=00000000&title_color=58a6ff&icon_color=58a6ff&text_color=8b949e&ring_color=58a6ff" alt="Joseph's GitHub Stats" height="170"/>
&nbsp;&nbsp;
<img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=JosephJonathanFernandes&layout=compact&hide_border=true&bg_color=00000000&title_color=58a6ff&text_color=8b949e" alt="Top Languages" height="170"/>

<br/><br/>

<img src="https://streak-stats.demolab.com?user=JosephJonathanFernandes&hide_border=true&background=00000000&stroke=30363d&ring=58a6ff&fire=58a6ff&currStreakNum=58a6ff&sideNums=8b949e&currStreakLabel=8b949e&sideLabels=8b949e&dates=8b949e" alt="GitHub Streak" />

<br/><br/>

<img src="https://raw.githubusercontent.com/JosephJonathanFernandes/JosephJonathanFernandes/output/github-contribution-grid-snake-dark.svg" alt="Contribution Snake" />

</div>

---

<div align="center">
<sub>Open to discussions about embedded systems, backend engineering, or AI/ML — <a href="mailto:josephfernandes273@gmail.com">josephfernandes273@gmail.com</a></sub>
</div>
