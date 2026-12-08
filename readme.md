# CodeCraft — Graduate Technical Assessment & Hiring Platform

[](#)
[](#)
[](#)

**CodeCraft** is a self-contained **Frontend Prototype** simulating a technical assessment and graduate hiring bridge platform that connects university students and fresh graduates with leading employers (such as **Samsung** and **Life Makers Foundation Egypt**) based on verified practical skills.

> **Scope Note:** This prototype runs entirely in the browser (`Single-File HTML App`) using demo data and `localStorage` persistence—no backend server, external database, or live code-execution sandbox is connected.

---

## Key Features

### 1. Design System & Landing Experience
- **Unified Palette:** Minimalist White (`#ffffff`), Charcoal Black (`#222222` / `#252525`), and Electric Blue (`#267feb`) with full **Light & Dark Mode** support.
- **Typography & Bilingual Support:** Instant switching between **Arabic (`RTL` — Zain font)** and **English (`LTR` — IBM Plex Sans font)**, with **JetBrains Mono** for code and IDs. All UI labels, student records, questions, and reports translate dynamically.
- **5-Slide Presentation Layout (PowerPoint-style):** Smooth wheel/keyboard slide transitions across Hero & Partner Logo Marquee, Platform Impact Metrics, How It Works, Interactive Track Explorer, and Employer Packages (`10,000 EGP`, `12,000 EGP`, and `Custom`).

### 2. Student Portal
- **Registration & Access Code:** Collects student details, track, experience, and CV, generating a unique **Student Code (`CC-STU-XXXX`)** with a branded HTML email preview (`mailto:` support).
- **Student Dashboard:** Displays profile completion percentage, available/pending/completed exams, and a **Notifications Center**.
- **Student Profile:** Organized into Personal Info & Education, **Skills Visualization**, Projects with links, and Resume/CV management with local persistence.
- **Preparation Center:** Pre-exam overview (duration, question count, allowed tools), simulated device compatibility check, and an interactive **Practice Mode** question.

### 3. Advanced Assessment System
- **Admin-Controlled Exam Access:** The **Enter Exam** button remains locked for students until enabled by an Admin. Entry requires both a **Student Code** and an active **Session Code**.
- **Fullscreen Lock & Auto-Termination:** Launches in locked Fullscreen mode; exiting Fullscreen or switching tabs automatically terminates and submits the exam with an integrity flag.
- **Local Autosave:** Saves answers and remaining time to `localStorage` so students can restore an interrupted session after refreshing.
- **6 Interactive Question Types:**
  1. **MCQ:** Single-choice and multiple-choice questions.
  2. **Essay:** Structured editor with live word/character counters and formatting helpers.
  3. **Coding IDE:** Language selector, `Reset Code`, `Copy`, Time Complexity explanation input, and a client-side **Demo Test Runner**.
  4. **Whiteboard:** Interactive canvas to add shapes (`Square`, `Rect`, `Circle`, `Diamond`, `Text`), draw directional arrows, `Undo/Redo`, and `Zoom In/Out`.
  5. **Workflow:** Smooth pointer-based **Drag & Drop** step reordering.
  6. **Case Study:** Real-world scenario with data tables and multi-part sub-tasks.
- **Detailed Evaluation Report (`Demo Results`):** Unlocked only after Admin approval, showing Overall Score, Score per Skill, Performance by Question Type, Strengths, Areas for Improvement, and Suggested Job Roles.

### 4. Admin Dashboard (with RBAC)
- **Overview:** KPI cards and `Chart.js` visualizations for track scores and student distribution.
- **Question Bank:** Filter by Track and Difficulty, preview questions, and add/delete questions with custom points and rubrics.
- **Exam Sessions:** Create sessions with custom duration and question counts, and enable/disable the **Enter Exam** button per student or for all students.
- **Submission Review:** Side-by-side view of questions and student answers (including rendered Whiteboard diagrams), manual score adjustment, feedback, approval/email dispatch, and `CSV` export.
- **Admin Management & Logs:** Role-based access control (`Super Admin`, `Exam Reviewer`, `Session Manager`) and a live **Activity Log**.

---

## Demo Accounts & Session Codes

| Role | Email | Password | Notes |
|---|---|---|---|
| **Student** | `ahmed@student.demo` | `demo1234` | `Frontend` track — Code: `CC-STU-1001` |
| **Student** | `sara@student.demo` | `demo1234` | `Backend` track — Code: `CC-STU-2045` |
| **Super Admin** | `admin@codecraft.demo` | `demo1234` | Full permissions |
| **Exam Reviewer** | `reviewer@codecraft.demo` | `demo1234` | Review & approve results |
| **Session Manager** | `sessions@codecraft.demo` | `demo1234` | Manage sessions & exam access |

- **Active Demo Session Codes:** `SESS-FE-2026` and `SESS-ALL-99`.

---

## Running & Deploying on GitHub Pages

1. Upload `CodeCraft.html` (or rename it to `index.html`) alongside this `README.md` to your GitHub repository.
2. Go to **Settings → Pages**, select the `main` branch, and click **Save**.
3. To run locally, simply open `CodeCraft.html` in any modern browser.
