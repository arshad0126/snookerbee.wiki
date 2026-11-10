# 🐝 SnookerBee Wiki

**SnookerBee** is a snooker scorer for your phone that knows the rules, so nobody at the table has to argue about them. It runs in the browser, installs to your home screen, and works offline.

**▶ [Open the app](https://snookerbee.vercel.app)** · Current version: **2.5.0**

---

## Contents

- [Getting started](#getting-started)
- [Match formats](#match-formats)
- [Scoring a frame](#scoring-a-frame)
- [Fouls and free balls](#fouls-and-free-balls)
- [End of frame and the re-spotted black](#end-of-frame-and-the-re-spotted-black)
- [After the match](#after-the-match)
- [Settings](#settings)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [For developers](#for-developers)

---

## Getting started

1. Open **[snookerbee.vercel.app](https://snookerbee.vercel.app)** on your phone.
2. **Install it** (recommended):
   - **iPhone (Safari):** Share → *Add to Home Screen*.
   - **Android (Chrome):** menu ⋮ → *Install app* / *Add to Home screen*.
3. **Pick how to use it:**
   - **Guest:** no account. Your match history stays on this device only.
   - **Sign in with Google:** your matches sync to the cloud and follow you between devices.
4. Tap **New Match**, set it up on one screen, and **turn your phone sideways**. Scoring needs landscape; portrait shows a rotate prompt instead of a cramped table.

> If the app is closed mid-frame (iOS does this to background apps), open it again and the dashboard will offer to **resume** the match.

---

## Match formats

| Mode | Players | How it works |
| --- | --- | --- |
| **1 v 1** | 2 | Standard head-to-head |
| **Teams** | 2v2 or 3v3 | Players alternate between teams each visit |
| **Free-for-All** | 2–8 | Everyone scores for themselves, round-robin |
| **Century** | — | Race to land **exactly** on 50 or 100 |

**Options:** 10 or 15 reds · Best of 1, 3 or 5 frames (odd only, so a match can't end level on frames).

**Who breaks:** the breaker rotates each frame, and everyone else keeps the order you set, so each player follows someone different: `1,2,3` → `2,1,3` → `3,1,2`.

**Every frame is played**, even after someone has already clinched the match. You play for the frames, not just the result.

---

## Scoring a frame

Tap the ball that was potted. Balls that aren't "on" are greyed out so you can't record an illegal pot.

| Ball | Value |
| --- | --- |
| Red | 1 |
| Yellow | 2 |
| Green | 3 |
| Brown | 4 |
| Blue | 5 |
| Pink | 6 |
| Black | 7 |

- **While reds remain:** red, then any colour, then red again. Colours are re-spotted.
- **Two reds in one shot:** allowed. After a red you can tap another red.
- **After the last red:** any colour, then the colours **in order** (yellow → black).
- **Maximum break:** 147 with 15 reds, 107 with 10.
- **End of visit:** tap **PASS** when a player misses, and the table goes to the next player.
- **Undo / Redo:** up to 10 steps. Undone shots stay on the timeline, struck through, and don't count. You can turn on *Ask before undo* in Settings.
- **Milestones:** chimes at 50 and 100 breaks. A break counts once at its highest level, so a 104 is one century, not a century and a fifty.
- **Reset Frame:** throws the frame away entirely and the same player breaks again.

The **timeline** (frame log) shows every shot as a score-led scoresheet, and **Previous frames** lets you look back without leaving the match.

---

## Fouls and free balls

### Fouls (including in-off)

- **Penalty** = the highest of 4, the value of the ball on, and the value of the ball involved. You can override it if the table saw something the app can't.
- The player who fouled scores nothing for that shot and their break ends.
- **Who gets the points:**
  - **1 v 1:** the opponent.
  - **Free-for-All:** **every** other player gets the full penalty.
  - **Teams:** the opposing team.
- A red potted on a foul is taken off the table. If it was the last red, play moves to the colours in order from yellow.

### Free ball

- After a foul that leaves a snooker you can award a **free ball**: any ball is legal for the next pot.
- Potting a colour as the free ball while a red is on scores **1**, like a red, and then a colour is on.
- On the colours, the free ball scores the value of the colour it stands in for.

---

## End of frame and the re-spotted black

If the scores are level at the top after the final black, the **black is re-spotted**:

- **Only the tied players (or teams) play it.** Everyone else sits out.
- **1 v 1 and Free-for-All:** the app does a **toss**, like hiding the ball in one hand, to pick who goes first. In a two-way tie the winner can hand the first shot to the other player with **Swap**, until a shot is played.
- **Teams:** no toss; the side at the table carries on.
- The next pot or foul ends the frame.

**Match result:** the most frames wins. If players finish **level on frames, it's a draw.** Points never decide a match.

---

## After the match

- **Frame and match summary:** score, highest break, time at the table, fouls, fifties and centuries.
- **Share cards:** render the match or a single frame as an image and send it through your phone's share sheet. Cards follow light/dark mode and have a tall **Story** shape.
- **Match page:** every saved match has its own page with per-player totals and a frame-by-frame breakdown.
- **Player stats:** form, breaks, head-to-head, what you pot, fouls by ball, and when you play. **Stats are counted per frame, not per match**, so a 2–1 loss and a 0–2 loss look different.
- **Played together:** pick 2 or 3 players to see stats from only the games where exactly that group played.
- **History:** stored on the device as a guest, synced when signed in, with export and backup.

---

## Settings

- **Colour mode:** a three-way **Dark / Auto / Light** switch. **Auto** (the default for new installs) follows your phone. The scoring screen also has a one-tap light/dark button for dark clubs mid-match.
- **Accent colour:** Club Blue (default), Baize, Claret, Gold, Pink Ball, Slate, Clay.
- **Ask before undo:** off by default.
- **What's new:** in the profile menu. A dot on your profile photo means there are release notes you haven't seen.

---

## FAQ and troubleshooting

**The scoring screen won't show. It just asks me to rotate.**
Turn the phone to landscape. On Android the app locks landscape when a match starts; iOS doesn't allow that, so it shows a rotate prompt.

**My app closed in the middle of a frame.**
Open it again. The match is saved as you play, and the dashboard will offer to resume it.

**My match didn't save to the cloud.**
A finished match is kept on the device until a save succeeds. Check you're online and signed in.

**Sharing an image does nothing on iPhone.**
Wait for the card preview, then tap **Share**. iOS needs a fresh tap for the share sheet, so the card is prepared first. On devices that can't share files, the button becomes **Download**.

**The app doesn't follow my phone's dark mode.**
Set Colour mode to **Auto** in Settings. Using the quick light/dark button on the scoring screen switches you out of Auto.

**Does it need internet?**
No. It works offline after the first load. You only need a connection to sign in and sync.

---

## For developers

Stack: React 19, TypeScript, Vite 8, React Router 7, Supabase (Postgres, Google OAuth, Row Level Security), `vite-plugin-pwa`, Vitest, oxlint. Hosted on Vercel.

```bash
git clone https://github.com/arshad0126/snookerbee.git
cd snookerbee
npm install
npm run dev
```

Optional `.env` for cloud sync (without it the app runs in guest mode):

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_public_key
```

**Where the rules live:**

| Document | What it covers |
| --- | --- |
| [README](https://github.com/arshad0126/snookerbee#readme) | Overview, setup, schema, project layout |
| [docs/SCORING.md](https://github.com/arshad0126/snookerbee/blob/main/docs/SCORING.md) | Every scoring rule the engine enforces |
| [docs/DECISIONS.md](https://github.com/arshad0126/snookerbee/blob/main/docs/DECISIONS.md) | Settled choices and why |
| [docs/DESIGN.md](https://github.com/arshad0126/snookerbee/blob/main/docs/DESIGN.md) | Design direction, tokens, UI kit |
| [docs/schema.sql](https://github.com/arshad0126/snookerbee/blob/main/docs/schema.sql) | Supabase database schema |
| [CLAUDE.md](https://github.com/arshad0126/snookerbee/blob/main/CLAUDE.md) | Contribution rules |

**Release rule:** every change bumps the version in `package.json` and adds an entry at the top of `src/changelog.ts`. `npm run build` fails if they don't match, so Vercel won't deploy a version without release notes.

Before calling a change done: `npm run lint` → `npm test` → `npm run build`.
