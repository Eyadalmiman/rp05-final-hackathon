# Hackathon Team Sign-up

## About

This tool checks whether student hackathon teams meet the registration rules and tracks their 24-hour grace period if a member drops out.

## How to use it

1. Call `can_register(members, has_designer, hours_before_start)` with your team size, whether you have a designer, and hours left before the event starts.

2. Confirm `can_register` returns `True` (3 to 5 members, at least 1 designer, and at least 48 hours before start).

3. If a member drops out, call `team_status(members, hours_since_drop)` to see whether the team is `"active"`, `"waiting"` during its 24-hour grace period, or `"cancelled"`.

## How to add a change

1. Create a new branch from `main` using your name or task (for example `docs-eyad` or `tests-eyad`).

2. Make your edits, commit them with a clear message, and open a Pull Request into `main` using the repository template.

3. Wait for a teammate to review and approve your Pull Request before merging into `main`.

## Team

Eyad Almiman - Product Owner

Eyad Almiman - Software Developer

Eyad Almiman - QA Tester

Eyad Almiman - QA Engineer
