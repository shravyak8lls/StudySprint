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
