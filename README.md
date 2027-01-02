# Hi, I'm Benjamin Abensur

**Communication Systems student at EPFL** (BSc, expected 2028) · **AI Engineer at Biosynex** (part-time) · **Teaching Assistant** in Mechanics and Linear Algebra

I build software end to end and ship it, I teach two first-year courses, and I take on things outside engineering when they are worth doing.

🎯 **Looking for a Summer 2027 internship** in software engineering or applied machine learning.

[![Website](https://img.shields.io/badge/benjaminabensur.com-000000?style=flat&logo=vercel&logoColor=white)](https://benjaminabensur.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/benjamin-abensur)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:abensur.benjamin@gmail.com)
[![CV](https://img.shields.io/badge/CV-PDF-4B5563?style=flat&logo=readthedocs&logoColor=white)](./Benjamin_Abensur_CV.pdf)

---

## 🚀 Projects

**[Gaming Addiction Prediction](https://github.com/Benabens/addiction-classifier-numpy)** — ML from scratch, EPFL CS-233<br>
<sub>Python · NumPy · no ML libraries</sub><br>
Predicts gaming-addiction level (3 classes) and score (0–10) from gaming and mental-health data with KNN, logistic/linear regression, K-Means and an MLP with hand-written backpropagation. An inverse-frequency weighted cross-entropy lifted rarest-class recall from **0 to 0.69** and macro-F1 from **0.55 to 0.76** (held-out test set).

**[ReCHor](https://github.com/Benabens/ReCHor)** — multi-criteria route optimizer for Swiss public transport<br>
<sub>Java · C++</sub><br>
Computes every Pareto-optimal journey (departure, arrival, changes) from 33,500 stations to a destination in one scan of a day's 2.7M connections (Connection Scan Algorithm), on memory-mapped timetables. The core search is rewritten in C++: about 4x faster on one thread, and 37 searches per second on 8 threads (10 on one), with the same results as the Java engine on 110 test destinations.

**[Kairo](https://kairocareer.app)** — AI job-search platform, live subscription product · [code excerpt](https://github.com/Benabens/kairo)<br>
<sub>Python · TypeScript · Next.js · MCP · LLM APIs · PostgreSQL (Supabase) · Stripe · GitHub Actions · Railway · Vercel</sub><br>
Live subscription product since Oct 2026. An MCP server (60+ tools), published in the official Claude and ChatGPT directories, lets users run their job search from their own assistant; its eval suite (tool choice, writes, refusals, prompt injection) exposed failures whose fixes took task success from 63% to 100% on 41 requests. A Python pipeline collects and deduplicates openings from job boards and career pages, and LLM workers score them against each user's profile through a PostgreSQL job queue with atomic claims, crash recovery, schema-checked outputs and spend caps.

**[Cortex](https://cortexexam.com)** — AI exam-preparation platform, live subscription product · [code](https://github.com/Benabens/cortex)<br>
<sub>TypeScript · Next.js · MCP · LLM APIs · PostgreSQL · Stripe · Docker · LaTeX · GitHub Actions · Railway</sub><br>
Learns each course's exam format from past papers and generates practice exams in it. An eval bench (fixed cases, blind LLM judge, regression gate in CI) compares models and prompts on quality, cost and run time. A PostgreSQL job queue runs the long generations: it limits how many run at once, detects dead workers and resumes from the last checkpoint. Its MCP server, with secure sign-in (OAuth), is published in the official Claude and ChatGPT directories and in the MCP registry.

<sub>**Other projects:** [RISC-V processor in Verilog](https://github.com/Benabens/rv32i-cpu) (single-cycle and multicycle, checked against its own simulator) · [Verilog digital-logic library](https://github.com/Benabens/fds-digital-logic) (self-checking testbench for every module) · networking and UNIX-filesystem project in C (EPFL CS-202, in a pair) · VeriReason, a PyTorch Transformer from first principles *(in progress)* · [Reed-Solomon QR-code generator](https://github.com/Benabens/QRCodeGenerator) (Java, CS-107) · [my website](https://benjaminabensur.com) ([code](https://github.com/Benabens/portfolio))</sub>

---

## 💼 Experience

- **Biosynex** *(Euronext-listed rapid diagnostics)* — AI Engineer, part-time · since Oct 2026<br>
  Built a multi-agent harness for long-running work: an orchestrator splits specs into testable tickets, runs parallel coding agents in isolated git worktrees with their own skills and permissions, reviews each pull request and sends failures back. Built its context layer: a long-term memory each agent reads first and updates after, so any agent can resume any task. Made it run unattended: model routing by difficulty, crash recovery, retry and usage limits, and human approval for irreversible actions. Using it to deliver two products, now in design: a B2B ordering platform for pharmacies, and an executive's assistant on Claude Enterprise (nightly agent over email, Teams and calendar; permission-aware RAG on SharePoint documents).
- **EPFL, Digital Epidemiology Lab** *(Prof. Marcel Salathé)* — Undergraduate AI Researcher · Dec 2026 – Jun 2027<br>
  Research on Transformer models that predict a person's blood-glucose curve for the two hours after a meal, from glucose-sensor and meal data of 1,000+ participants. First step: a benchmark on people the models have never seen, to measure how well they work for a new user.
- **EPFL** — Teaching Assistant, Mechanics (PHYS-101) and Linear Algebra (MATH-111) · since Sep 2026<br>
  Mechanics course of 1,000+ students; I lead a weekly exercise session and answer questions on the course forum.
- **NanoSynex** *(Technion medtech spin-off)* — Software Engineer, ML & Statistical Modeling · Jun – Sep 2024<br>
  Modeled bacterial growth in Python and NumPy to compare Wald's sequential probability ratio test (SPRT) with a fixed-threshold rule for antibiotic susceptibility testing; in simulation, the SPRT reached a decision 20% sooner, with a major-error rate below 3%.
- **BABOO** — founder & event producer, Lausanne · 2025<br>
  Produced 3 club nights end to end that brought in CHF 10,000.

**Leadership** — co-directed a one-month summer camp for 80 children with a team of 15 counselors (€80k budget) · co-instructor of a one-week Linear Algebra bootcamp for 30 EPFL first-year students.

---

## 🛠️ Skills

[![Stack](https://skillicons.dev/icons?i=py,ts,js,java,c,cpp,postgres,nextjs,react,nodejs,supabase,pytorch,githubactions,linux,git&perline=15)](https://skillicons.dev)

**Languages** — Python, TypeScript/JavaScript, Java, C/C++, SQL, Verilog, x86/RISC-V assembly<br>
**ML & AI** — PyTorch, scikit-learn, NumPy, pandas, matplotlib<br>
**Agents & LLMs** — agent harnesses, context engineering, agent memory, MCP, tool calling, RAG, LLM evals, guardrails, Claude Code, Codex<br>
**Web & systems** — Next.js, React, Node.js, REST APIs, PostgreSQL, Supabase, Docker, GitHub Actions, Linux, POSIX sockets, Git<br>
**Spoken** — French (native), English (fluent), Spanish (basic)
