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

**[Gaming Addiction Prediction](https://github.com/Benabens/addiction-classifier-numpy)** — ML from scratch, EPFL CS-233 *(team of 3)*<br>
<sub>Python · NumPy · no ML libraries</sub><br>
Predicts gaming-addiction level (3 classes) and score (0–10) from gaming and mental-health data with KNN, logistic/linear regression, K-Means and an MLP with hand-written backpropagation. An inverse-frequency weighted cross-entropy lifted rarest-class recall from **0 to 0.69** and macro-F1 from **0.55 to 0.76** (5-fold CV).

**[ReCHor](https://github.com/Benabens/ReCHor)** — public-transport journey planner, EPFL CS-108<br>
<sub>Java · JavaFX</sub><br>
Finds every Pareto-optimal journey between two Swiss stops (Connection Scan Algorithm) over real CFF timetables (**~258 MB**), with memory-mapped, bit-packed timetable storage and a JavaFX UI with autocomplete and iCalendar export. **44** classes, **~3,600** lines of tests.

**[ICoop](https://github.com/Benabens/ICoop)** — two-player cooperative 2D game, EPFL CS-107<br>
<sub>Java</sub><br>
Fire-and-water co-op game with a boss fight; interactions via double dispatch (visitor pattern).

**[Kairo](https://kairocareer.app)** — internship search and application platform *(code private)*<br>
<sub>Next.js · TypeScript · Python · PostgreSQL (Supabase, row-level security) · GitHub Actions · Railway · Vercel</sub><br>
Live with public users since Oct 2026. A scheduled Python pipeline pulls openings from employers' public job feeds and ATS APIs, deduplicates them, then an LLM worker scores each one against every user's profile. Multi-tenant Postgres isolated by row-level security; an application copilot drafts each form answer with its source and flags uncertain ones; a referral finder links every opening to the user's connections at that company. **160+** tests, CI.

**[Cortex](https://cortexexam.com)** — exam-preparation platform · [code](https://github.com/Benabens/cortex)<br>
<sub>Next.js · TypeScript · PostgreSQL · Drizzle · LaTeX · Railway</sub><br>
Learns each course's exam format from past papers, weights every topic by how heavily it was examined, schedules spaced revision on weak points, and generates faithful practice exams via a multi-pass LLM pipeline. Answers are accepted only if verified by sandboxed code execution or symbolic checks. I used it to prepare my own exams in **3** EPFL courses. **330+** tests.

<sub>**Other projects:** [Verilog digital-logic library](https://github.com/Benabens/fds-digital-logic) (self-checking testbench for every module) · networking and UNIX-filesystem project in C (EPFL CS-202, in a pair) · [VeriReason](https://github.com/Benabens/verireason), a PyTorch Transformer from first principles *(in progress)* · [Reed-Solomon QR-code generator](https://github.com/Benabens/QRCodeGenerator) (Java, CS-107) · [my website](https://benjaminabensur.com) ([code](https://github.com/Benabens/portfolio))</sub>

---

## 💼 Experience

- **Biosynex** *(Euronext-listed rapid diagnostics)* — AI Engineer, part-time · since Oct 2026<br>
  Context engineering for the Claude Enterprise rollout: a Markdown context base per executive wired to email and files via MCP, plus a permission-aware RAG over regulatory SharePoint documents.
- **EPFL** — Teaching Assistant, Mechanics (PHYS-101) and Linear Algebra (MATH-111) · since Sep 2026<br>
  Mechanics course of 1,000+ students; I lead a weekly exercise session and answer questions on the course forum.
- **NanoSynex** *(Technion medtech spin-off)* — Software Engineer, ML & Statistical Modeling · Jun – Sep 2024<br>
  Modeled bacterial growth in Python and NumPy to compare Wald's sequential probability ratio test (SPRT) with a fixed-threshold rule for antibiotic susceptibility testing; in simulation, the SPRT reached a decision 20% sooner, with a major-error rate below 3%.
- **BABOO** — founder & event producer, Lausanne · 2025<br>
  Produced 3 club nights end to end that brought in CHF 10,000.

**Leadership** — co-directed a one-month summer camp for 80 children with a team of 15 counsellors (€80k budget) · co-instructor of a one-week Linear Algebra bootcamp for 30 EPFL first-year students.

---

## 🛠️ Skills

[![Stack](https://skillicons.dev/icons?i=py,ts,js,java,c,cpp,postgres,nextjs,react,nodejs,supabase,pytorch,githubactions,linux,git&perline=15)](https://skillicons.dev)

**Languages** — Python, TypeScript/JavaScript, Java, C/C++, SQL, Verilog, x86/RISC-V assembly<br>
**ML & AI** — PyTorch, scikit-learn, NumPy, pandas, matplotlib<br>
**Web & systems** — Next.js, React, Node.js, REST APIs, PostgreSQL, Supabase, web scraping, GitHub Actions, Linux, POSIX sockets, Git<br>
**Spoken** — French (native), English (fluent), Hebrew (basic), Spanish (basic)
