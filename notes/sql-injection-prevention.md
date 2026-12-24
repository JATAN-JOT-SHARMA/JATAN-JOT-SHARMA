# SQL Injection: Cause, Impact, and Prevention

## Core Idea
SQL injection occurs when untrusted input is embedded directly into a database query, so the database may treat attacker-controlled data as part of the command. The fix is to keep code and data separate.

## How It Happens (Defensive View)
- Queries built by concatenating user input into SQL strings.
- Input trusted because it passed client-side validation only.
- Over-privileged database accounts that can read or modify far more than the application needs.
- Verbose database errors shown to users, leaking schema details.

## Prevention
- Use parameterized queries / prepared statements for every query that includes external input.
- Validate input server-side with allowlists for type, length, and format.
- Apply least privilege to application database accounts.
- Log detailed errors privately; show generic messages to users.
- Keep frameworks, ORM libraries, and database software patched.
- Test only applications you own or are authorized to assess.

## Defensive Checklist
- [ ] No SQL built by string concatenation with user input
- [ ] Parameterized queries used throughout the codebase
- [ ] Server-side input validation in place
- [ ] Database account limited to only the tables and actions it needs
- [ ] Generic error pages for users, detailed logs kept private
- [ ] Dependencies and database software kept up to date

## Key Takeaway
Parameterized queries separate commands from data. That single habit, applied consistently, prevents SQL injection at its root.
