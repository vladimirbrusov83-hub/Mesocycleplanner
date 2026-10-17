# Mesocycle Planner

**Plan two weeks of training in sets and RIR, and see the effective reps each muscle gets before you lift.**

Mesocycle Planner uses the same program-builder logic as [Effective Log](https://effective-log.vercel.app), but with no weights and no logging. You put exercises on days, give each set an RIR (reps in reserve), and the planner adds up effective reps per muscle per day and per week. Colors show whether each muscle lands in its range.

Live: **https://mesocycleplanner.vercel.app**

By **Vladimir Brusov**, strength coach · [vladimirbrusov83@gmail.com](mailto:vladimirbrusov83@gmail.com)

---

## How a set is scored

An effective rep is a hard rep close to failure. Those are the reps that drive muscle growth.

| RIR | Effective reps |
|---|---|
| 0 | 5 |
| 1 | 4 |
| 2 | 3 |
| 3 | 2 |
| 4 | 1 |
| 5+ | 0. A warm-up: no effective reps, and not counted as a working set |

**Effective reps = 5 − RIR.** Reps aren't planned, so every set is assumed to have at least 5 reps.

**Also works ½.** An exercise can list helper muscles. Each set gives a helper half a set and half its effective reps. For example, Bench Press with 3 sets at RIR 2 gives:

- Chest: 3 sets and 9 effective reps
- Triceps and Front delts: 1.5 sets and 4.5 effective reps each

Because of the half credit, the per-muscle numbers add up to more than the session's real total. Don't add them together.

## Ranges and colors

- **Per day:** every muscle should get **20–40 effective reps** on a day you train it, the standard hypertrophy range. You can change the range for any muscle under **ER ranges**.
- **Per week:** a muscle's weekly range is its per-day range × the days that week trains it. A muscle trained on 2 days at 20–40 has a weekly range of 40–80.

| Color | Meaning |
|---|---|
| Green | In range |
| Amber | Under the low end, or over the high end |
| Red | Under half the low end |

## Features

- **Effective reps switch.** Turn **Effective reps** off in the header to plan in sets only: no RIR buttons, each exercise gets a − / + set counter, and every set counts. Muscles are then scored on a weekly sets range, **10–16** by default and changeable per muscle under **Set ranges**, and more than 10 sets for one muscle in a day is flagged. Your RIRs are kept, so switching back restores them.
- **How this page works.** A collapsible explainer at the bottom of the page.
- **Print / PDF.** Prints a clean sheet with one page per week: each training day's exercises and sets, plus a per-muscle table. Choose **Save as PDF** in the print dialog. Cmd+P gives the same sheet.
- **Two weeks.** Week 1 and Week 2, Monday to Sunday, with no dates and no calendar. Week 2 stays out of the summaries until something is planned in it.
- **Exercises.** Choose from 45 built-in exercises (the Effective Log library), with search, a muscle filter and multi-select. You can make your own exercises with their own "Also works ½" muscles.
- **Muscle groups.** You can add your own groups, such as Forearms or Neck.
- **Sets.** Each set is a row with RIR buttons 0–4 and 5+. **+ Add set** copies the last set's RIR. New exercises start with 1 set at RIR 2.
- **Muscles on an exercise.** Tap the main muscle or a ½ muscle to change it, remove it, or add another ½ muscle.
- **Collapsing.** Exercises fold to one line ("3 sets · RIR 2"); tap the name or empty space in the card. The set rows ignore taps that miss a button. There's also **Collapse all / Expand all**.
- **Top bar.** It stays pinned to the top while you build.
  - Week totals in the header.
  - One bar per trained muscle with its weekly range shaded.
  - Untrained muscles folded into one line.
  - Tap the header to fold the whole bar.
- **Each day.**
  - A compact line of effective reps per muscle. Tap it for a table of sets and ER.
  - Clear the day, or copy it to any other day.
- **Effective reps chart.**
  - **Per day:** columns for up to 4 muscles on each day that trains them.
  - **Per week:** one bar per muscle against its weekly range.
- **Copying.** Copy Week 1 → 2, or copy the whole plan as text.

## Your data

The plan lives in your browser's `localStorage` under the key `programPlanner.v2`. There is no server, no account and no sync. Another browser or phone starts empty, and clearing the site's data deletes the plan.

## Development

The whole app is one file, `index.html`, with its HTML, CSS and JavaScript inline. It has no build step and no dependencies apart from Google Fonts (Barlow and Barlow Condensed).

```
open index.html                # or serve the folder:
python3 -m http.server 8000    # → http://localhost:8000
```

The scoring rules are ported from Effective Log's `lib/effective-reps.ts` and `lib/seed.ts`. If you change a rule, change it in both apps.

## Deploying

Pushing to `main` deploys automatically to Vercel in about 30 seconds.

```
git add index.html && git commit -m "…" && git push
```

---

© 2026 Vladimir Brusov

## License

© 2026 Vladimir Brusov · [vladimirbrusov83@gmail.com](mailto:vladimirbrusov83@gmail.com). Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free to share and adapt with credit, not for commercial use. See `LICENSE`.
