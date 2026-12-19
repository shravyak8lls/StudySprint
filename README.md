# StudySprint
# Features (F1–F6)
​F1 — Add an entry: Log study sessions with Date, Subject, optional Topic, Minutes studied, and Confidence (1–5). Inline validation rejects blank fields, zero/negative/non-integer minutes, values above 1,440 minutes, impossible dates, and future dates.
​F2 — Saved history: Displays all saved study sessions sorted newest first. Data persists automatically in the browser via localStorage across refreshes and restarts.
​F3 — Edit and delete: Edit any session in an in-page modal or delete it via an in-page confirmation dialog. Totals, charts, progress bars, weakest subject, streak, and smart alerts update immediately.
​F4 — Filter and search: Filter sessions by Subject, Date range (custom From/To dates or quick presets: All time, Last 7 days, Last 30 days), and live Search across subject, topic, and date.
​F5 — Goal and dashboard: Set a custom weekly study-hours target (last 7 days including today and the 6 days before it). The dashboard displays total hours studied, a progress bar toward the target, the weakest subject based on lowest average confidence, and an interactive Study Analytics bar chart (toggleable between By Subject, Daily Trend, and All Time).
​F6 — Smart alerts: Dynamic alerts update automatically as data changes, including:
​Date-based inactivity reminders (e.g., "You haven’t studied Science for 3 days. Time to revise it!")
​Weekly target shortfall or completion messages (e.g., "You’re 7 hours short of this week’s target.")
​Bonus Features Included
​Focus Timer: Built-in Pomodoro-style countdown timer (15m / 25m / 45m / 60m) with a one-click Log Time shortcut that pre-fills the session form.
​Study Streak: Counts consecutive study days ending today or yesterday.
​Exam Countdown: Add and track upcoming exams with live days-remaining badges stored in localStorage.
​Smart Study Coach: Client-side, rule-based suggestions generated directly from the student's dashboard data (weakest subject, weekly gap pacing, and neglected subjects). No API key required.
Screenshots
​Add your screenshots to a screenshots/ folder and replace the paths below before submitting.
​Dashboard (Desktop):screenshots/Screenshot_20261219_210101_Chrome.jpg
​History & Filters: screenshots/Screenshot_20261219_210106_Chrome.jpg
​Mobile View: screenshots/Screenshot_20261219_210122_Chrome.jpg
​How to Run Locally
​1. Clone or download this repository.
​2. Open index.html (or studysprint.html) directly in any modern web browser.
​3. No build step, installation, or API key is required.
​Sample Data
​On first launch, StudySprint loads fictional sample data (totaling 3 hours over the last 7 days against a 10-hour weekly goal, with Science last studied 3 days ago) so every dashboard metric, chart, and smart alert is immediately visible. No real personal data is used.
​Tools, Libraries & AI Disclosure
​AI Assistant: Gemini (Google) — Used to help design and generate the single-file HTML application and documentation.
​Styling: Tailwind CSS v3.4.17 (via Play CDN)
​Charts: Chart.js v4.4.1 (via jsDelivr CDN)
​Icons: Lucide Icons v0.460.0 (via unpkg CDN)
​Typography: Inter (via Google Fonts)
​Storage: Browser localStorage API (client-side only; zero secrets, passwords, or API keys)

​
