# 💰 Save Money Challenge — 365 Days

A simple, private money-saving challenge for the year **2027**. Cancel all 365 numbers, one deposit at a time, and finish the year with **₹66,795** saved.

**👉 Use it here:** open `index.html` in any browser, or visit the live page (GitHub Pages link, if enabled, is in the repository description / About section). No sign-up, no app install, no server — it just works.

---

## What is this challenge?

The board has **365 numbers: 1, 2, 3, … 365**.

Each number is worth its own value in rupees:

| Number | Amount to save |
|-------:|---------------:|
| 1 | ₹1 |
| 10 | ₹10 |
| 100 | ₹100 |
| 365 | ₹365 |

If you cancel every number, you save:

**1 + 2 + 3 + … + 365 = ₹66,795** 🎉

You do **not** have to save on a fixed schedule. Save every day, save a few times a day, or save whenever you have spare money — small amount or big amount, it all counts. Missed days are never counted as failures.

## How to use it

1. **Enter any amount** in the box (for example `100`) and press **Split & cancel**.
2. Before you submit, a **live preview** shows exactly how your amount will split — for example: *"₹100 will split as: cancel 100"* or *"₹25 will split as: cancel 20, 5"*.
3. The numbers get **cancelled (turned green)** on the board.
4. You can also **tap any number** on the board to cancel that exact number directly.
5. Made a mistake? Press **Undo last** to reverse your last deposit, or **Reset** to start the whole challenge fresh.

## The smart split engine

You never have to do the maths yourself. Whatever amount you enter, the tracker automatically finds the best way to split it across the remaining numbers:

- **Exact match first** — deposit ₹10 and number **10** gets cancelled.
- **Best combination** — deposit ₹100 when 100 is already gone, and it finds a combination like 60 + 40 or 99 + 1 that adds up exactly.
- **Finishes partial numbers first** — if a number is half-saved, your next deposit completes it before opening new ones, so you never end up with lots of half-finished numbers.
- **Partial allocation** — if an exact split isn't possible, the leftover goes into one number as a partial saving, and the board shows exactly how much is left on it (e.g. *"365 — ₹265 left"*). Your next deposit can finish it.
- **Never loses or invents money** — every rupee you enter is allocated exactly once. If you deposit more than the remaining target, the extra is clearly reported as not counted instead of silently disappearing.

## Privacy mode 🔒

This is a **number-completion challenge, not a bank dashboard**. The page deliberately never shows:

- ❌ Total money saved
- ❌ Deposit dates or which days you saved
- ❌ Daily / weekly / monthly history
- ❌ Streaks or calendars

It only shows:

- ✅ The 365-number board (available / partially saved / completed)
- ✅ Total challenge days: **365**
- ✅ Completed, partially completed, and remaining number counts
- ✅ Overall completion percentage with a progress bar

So you can screenshot and share your progress with friends without revealing how much money you've saved or when.

## Progress percentage

Progress is based on **numbers completed**, not money:

```
Progress % = (Completed numbers ÷ 365) × 100
```

Example: 45 numbers completed = **12.33%**. Partially saved numbers don't count until they're fully cancelled. The percentage and counts update automatically after every deposit.

## Your data stays yours

- Everything is saved **privately in your own browser** (`localStorage`).
- Nothing is uploaded to any server. There is no account, no tracking, no ads.
- Your progress survives closing and reopening the page on the same browser/device.
- Note: clearing your browser's site data will clear your progress, and progress doesn't sync between devices — each browser keeps its own board. That's the trade-off for total privacy.

## Run it yourself

It's a single self-contained file — no build step, no dependencies.

```bash
git clone https://github.com/Abhi7849/save-money-challenge.git
cd save-money-challenge
# then just open index.html in your browser
```

Or fork this repo and enable **GitHub Pages** (Settings → Pages → deploy from `main`) to get your own live link.

## Ideas to make it fun

- 🎲 **Random day:** pick a random remaining number and save that amount.
- 📅 **One a day:** cancel one number daily and finish exactly on 31 December 2027.
- 💸 **Spare-change mode:** whenever you get change back, deposit that amount here.
- 🏆 **Big-number first:** knock out 365, 364, 363… early while motivation is high, then cruise through the small ones.

## License

Free to use, copy, and share. If it helps you save, that's the whole point. 💚
