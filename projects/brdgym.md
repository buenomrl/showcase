[← All projects](../README.md)

# BRDGym

Gym management with a student app, a panel for the staff and a public website, all on the same data.

![BRDGym](../img/brdgym.webp)

[Product page](https://brdgym-site.vercel.app)

## What it does

**Student app (Android and iOS)**
- Workout session with a timer that survives closing the app
- Sets, reps and load recorded per exercise
- History, attendance calendar, physical assessments and rankings
- Reminders before the membership expires

**Web panel**
- Students, workouts, assessments, plans and payments
- Equipment maintenance that notifies students automatically
- Dashboard with attendance and busiest hours

## Decisions worth mentioning

- **Permissions live in the database.** Student, trainer and administrator rules are enforced with Row Level Security, not only on the screen.
- **An overdue plan is calculated, not stored.** Renewing the date restores access right away, and no student data is deleted.
- **Updates reach the app over the air**, with a visible notice to the user.
- **One monorepo** shares TypeScript code between the app and the panel.

## Stack

React Native, Expo, React, Vite, TypeScript, Supabase (PostgreSQL, Auth, RLS), Vitest and Vercel.
