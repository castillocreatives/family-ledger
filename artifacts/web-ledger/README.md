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
- **Start date** per chore: no auto-misses before a chore existed.

### Money
- **Minimum savings.** `settings.minSavePct` (default 25): every payout saves at least this share, even on "spend it all".
- **Changing a kid's base** also updates the current open week's opening balance (keeping any rolled-over debt).

### Goals
- **Priority order** (`order`): payouts fill the top incomplete goal first; ↑ ↓ reorder.
- **Edit** name, target and picture. Lowering the target to or below the amount saved marks the goal reached.
- **Remove** archives (`removedAt`) instead of deleting, and the goal's earmark returns to unallocated savings.
- **Shared goals** (`kidIds: [...]`, `contrib: {kidId: cents}`): several kids save toward one goal. Each kid's payouts fill it, `contrib` records who put in what, and each kid's earmark is their own contribution. Marking it bought takes each kid's share out of their own savings.
- **Past goals** (bought or removed) can be restarted with **Get again**.

### Close-out
- **Money talk.** After closing, a weekly lesson (10 rotating topics) with a question for the older kid, a simpler prompt for the younger one, and a goal check ("$30 more, about 7 weeks of saving").

### Earned-so-far view
- **Earned, not spent down.** Home cards and the kid view lead with what's been *earned* so far: each day's share is earned as its required chores get done. Future days are still to earn. Earned plus still-to-earn always equals the ledger total (opening + entries), shown as "Can still reach".
- **Day-by-day strip:** seven bars, green for earned, red for lost, a gold outline for today, hatched for still to earn, plus any bonus shown on the day.

### Kid view
- **Full-screen page per kid:** the week total counts up, a goal jar fills, and "what happened this week" is listed in plain words, with past weeks shown as bars.

### Daily tracker
- **"Today x/y done"** on the home cards counts required chores only (not optional, bonus or skipped).
