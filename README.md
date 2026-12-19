# Overlap

A meeting planner for remote teams that shows people, not hours. Drag the sun, and each teammate's room follows their own local time. Then see what the meeting costs each person, and who keeps paying.

A self-initiated concept project, 2026. Concept, design direction and review by Giulietta Motolese. Built with AI (Claude). The people in it are invented.

## Run it

Needs Node 22.18 or newer.

```bash
npm install
npm run dev     # open the address it prints
npm test        # time and fairness rules
npm run build   # static site in dist
```

## How the points work

This is a design opinion, not science. A meeting lasts one hour, and the worst quarter of that hour counts.

| What the person is doing | Points |
| --- | --- |
| At work anyway | 0 |
| Free time | 1 |
| Free time on a day off | 2 |
| Waking up or winding down | 3 (4 on a day off) |
| Asleep | 8 |

A fair time first makes the worst deal for one person as small as possible, then looks at the group total. "Take turns" protects whoever has paid the most so far.

## Good to know

- Time zones come from the browser's own data (`Intl`), so clock changes and half-hour zones are handled.
- Nothing is stored or sent, and there is no account.
- It assumes eight hours of sleep, weekends on Saturday and Sunday, and a sunrise at 06:00 everywhere.
- It hasn't been tested with users yet.

## Where things are

- `src/overlap.ts`: all the time and fairness rules
- `src/useOverlap.ts`: the shared team, day and time
- `src/components`: the sun, the rooms and the weekly comparison
