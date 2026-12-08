# Family Ledger — web ledger (Claude artifact)

A single-file version of Family Ledger that runs as a shared Claude artifact. It's what the family uses day to day while the Expo app is still pre-deployment: both parents open the same link, and every change syncs live.

`index.html` is the whole app: markup, styles and logic in one file, no build step.

## How it runs

The page stores data with the Claude artifact runtime (`window.claude.use("db")` and `use("user")`). Opened outside Claude it shows a "open this in Claude" message. Porting it to the real stack means swapping that store for the API in `artifacts/api-server`.

Collections: `kids`, `chores`, `weeks`, `entries`, `goals`, `moves`, plus `settings/household`. All money is integer cents, same as the Postgres schema.

## What's new compared with the Expo app

These are the rules to carry into `weekEngine.ts` and the mobile screens.

### Chores
- **Share of the day.** Per kid (`missMode: "share"`): each day is worth `base / 7`, split equally across that day's required $0 chores. A missed chore costs its slice. Slices use floor-difference allocation, so a fully missed day sums exactly to that day's share and a fully missed week to the base.
- **Done / Missed / Skip.** A new entry type, `chore_skipped` ($0). Skipped chores drop out of that day's split, so the rest of the day's share is spread over fewer chores.
- **Optional chores** (`optional: true`): only Done or Skip, never auto-missed (bath time, medicine).
- **Bonus chores** (`bonus: true`, value > 0): add their value when done and never subtract (for example, "slept in own bed all night").
- **Pause** (`pausedFrom` / `pausedUntil`): the chore is hidden and free for those dates. `active: false` turns it off until turned back on.
- **Check times.** `time: "am" | "pm" | "any"`: unlogged morning chores auto-miss at 12:00, evening and anytime chores at 22:00, local time. Past days are always final.
- **N times a week** (`perWeek`): shown every day with only Done; the count shows on the home card and kid view. At close-out, each time short costs the chore's value (one `w_` entry per week).
- **Start date** per chore: no auto-misses before a chore existed.

### Money: three jars
- **Savings** (`savedCents`): put aside and kept. It isn't for anything yet.
- **Goals** (`goalCents`): money for things the kid is saving up for. It fills goals in priority order; anything left waits in the jar for the next goal.
- **Spend** (`spendCents`): theirs to spend now.
- **Per-kid split** (`plan: {save, goal, spend}` percents, default 25 / 45 / 30). `settings.minSavePct` (default 25) is the floor for Savings on every payout, even when close-out sends the extra to goals or spending.
- **Move money** between jars (for example, Savings to Goals), log **Spent money** (from Spend) and **Add money** (gifts into any jar). Each is recorded in `moves`.
- **Changing a kid's base** also updates the current open week's opening balance (keeping any rolled-over debt).

### Savings tab
- **This week's saving idea** (rotating), the kid's Savings balance with a bar per week, and "if you keep saving" projections (4 weeks, by June, a year) at the kid's plan.
- **Savings vs Goals vs Spend** explainer (what each is for, when money can come out) and six "why we save" cards with a question to ask.

### Things to pay for (`bills`)
- **Upcoming costs paid from the Spend jar** (book fair, school trip): name, cost, date. Each shows whether the Spend jar covers it, how many weeks of Spend money it needs, or that it won't be ready in time, checked in date order against the jar balance. **Pay it** takes it out of Spend; paying more than the jar holds needs a second tap. The kid view lists them under "Coming up".

### Goals
- **Priority order** (`order`): payouts fill the top incomplete goal first; ↑ ↓ reorder.
- **Edit** name, target and picture. Lowering the target to or below the amount saved marks the goal reached.
- **Remove** archives (`removedAt`) instead of deleting, and the goal's earmark returns to unallocated savings.
- **Shared goals** (`kidIds: [...]`, `contrib: {kidId: cents}`): several kids save toward one goal. Each kid's payouts fill it, `contrib` records who put in what, and each kid's earmark is their own contribution. Marking it bought takes each kid's share out of their own Goals jar.
- **Past goals** (bought or removed) can be restarted with **Get again**.

### Close-out
- **Money talk.** After closing, a weekly lesson (10 rotating topics) with a question for the older kid, a simpler prompt for the younger one, and a goal check ("$30 more, about 7 weeks of saving").

### Earned-so-far view
- **Earned, not spent down.** Home cards and the kid view lead with what's been earned so far: each day's share is earned as its required chores get done. Future days are still to earn. Earned plus still-to-earn always equals the ledger total, shown as "Can still reach".
- **One progress bar**: green for earned, red for missed, hatched for still to earn, with the three amounts written underneath.
- **Day circles**: one per day, filling as that day's required chores get done ("2/3", or a check when all are done). Future days are dashed; days with no chores show a dash.

### Kid view
- **Full-screen page per kid:** the week total counts up, a goal jar fills, and "what happened this week" is listed in plain words, with past weeks shown as bars.

### Daily tracker
- **Grouped by time of day**: Morning (yellow, sun), Evening (lavender, moon), Anytime, A few times a week, and Bonus, each with its own colour and a done count. After noon, Evening shows first. "AM ·" and "PM ·" prefixes are dropped from the names.
- **"Today x/y done"** on the home cards counts required chores only (not optional, bonus or skipped).
