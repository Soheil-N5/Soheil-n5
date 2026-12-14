<h1 align="center">Soheil Nouri</h1>

<p align="center">
  <strong>Computer Science Undergraduate · HCI & AI Researcher · Software Engineer</strong><br/>
  Bridging human cognition, interpretable algorithms, and production-grade web & mobile systems.
</p>

---

### About Me

I am a Computer Science student at the **University of Guilan**, working at the intersection of **Human-Computer Interaction (HCI)**, **Adaptive User Interfaces**, and **Artificial Intelligence**. I enjoy building systems that do not merely function, but understand and respect human agency—pairing empirical research rigor with clean software architecture.

- **Research Focus:** Sensor-free cognitive load modeling, adaptive UIs, human-AI interaction, and combinatorial optimization.
- **Currently Leading:** **CogniMouse** — an end-to-end telemetry SDK, experimental platform, and statistical/ML pipeline for estimating cognitive load through naturalistic mouse dynamics.
- **Industry Background:** 2 years of experience engineering a digital health mobile application (**dlady**) with React Native.

---

### Selected Research & Projects

#### **CogniMouse** — *Sensor-Free Cognitive Load Estimation Platform*
*Research Lead & System Architect*
- Engineered a **100% DOM-free TypeScript Telemetry SDK** (`60–100+ Hz` via `getCoalescedEvents`, IndexedDB double-buffering, zero-data-loss architecture) deployable across web environments and as a Manifest V3 Chrome Extension.
- Built a controlled **2×2 within-subjects experimental platform** (Next.js App Router, TypeScript, Tailwind CSS, Supabase) incorporating ISO 9241-411 motor baselines and psychometric ground-truth instruments.
- Designed the offline analytical pipeline using **Linear Mixed-Effects Models (LMM)** and time-series machine learning to disentangle intrinsic, extraneous, and germane cognitive load.

#### **APEX-TSPTW** — *Hybrid CSP & Metaheuristic Solver for TSPTW*
*Co-Author & Algorithm Designer · Private Academic Repository*
- Designed an interpretable, pure-Python hybrid solver for the **Traveling Salesman Problem with Time Windows** under strict single-core budgets (NeurIPS 2024 PIP benchmark).
- Combined bitwise precedence propagation, topological-frontier CSP search, $O(1)$ subpath-concatenation VND, and adaptive large neighborhood search (ALNS) with simulated annealing and an elite pool.
- Achieved **0.00% failure rate** across all public benchmarks and unseen stress tests, outperforming LKH-3 reference tour lengths (`-0.50%` overall gap on TSPTW Arena,
