# Handshake Streaks: Duolingo for internship applications

A prototype of a game layer built into Handshake's **Tracker** page. It's a concept project, not an official Handshake product.

**Live demo:** _add your GitHub Pages link here after you publish_

## The problem
Applying to internships is lonely, and it's easy to put off. Students open Handshake when they're already motivated and forget about it otherwise. The tracker records what you did, but it gives you no reason to keep going.

## My take
Streaks, points and a friends league inside the existing tracker page, so students keep applying:
- **Daily streak:** opening Handshake each day builds a streak.
- **Points for real progress:** applying gives +50, getting an interview +100, and getting an offer +200.
- **Daily quests:** these complete on their own from what you do in the tracker, such as "Apply to 3 internships".
- **Weekly league:** compete with friends. The top 3 move up.
- **Nudges:** remind a friend who's slipping to apply.

## How to run it (no coding needed)
1. Click the green **Code** button on this GitHub page, then **Download ZIP**.
2. Double-click the ZIP to unzip it.
3. Open the unzipped folder and double-click **`index.html`**. It opens in your browser. There's nothing to install.

Or with git:
```
git clone https://github.com/lorentz-wq/handshake-streaks.git
cd handshake-streaks
open index.html
```
(On Windows, use `start index.html` instead of `open index.html`.)

## How to try it
1. Click **Open Handshake today +10**. Your streak goes up.
2. Click **Apply** on a saved job. You get +50, the status becomes Applied, and the quest bars fill.
3. Click **Got interview** on an applied job, then **Got offer**.
4. Watch your rank change in the league card.
5. Click the 👋 next to a friend outside the top 3 to send a nudge.
6. Refresh the page. Your progress is still there. Use **Reset demo data** at the bottom to start over.

## Publish it yourself (GitHub Pages)
1. On the repo page, go to **Settings → Pages**.
2. Under "Branch", choose **main** and **/ (root)**, then **Save**.
3. After about a minute, your link appears at the top of that page. Paste it above.

## What's real and what's faked
- **Fake:** all people, companies and jobs are made up. Friends' scores are fixed numbers.
- **Fake:** applying doesn't submit anything, and nudges don't send anything. A message just appears on screen.
- **Real:** the streak, points, quests, league ranking and status changes all run in the page. Progress is saved in your browser with `localStorage`.
- **Design:** the layout is modeled on the Tracker page. It uses no official Handshake assets, and the icons are simple stand-ins.

## How it could work in the real product
Each tracker status change would send an event to a points service. Quests would be rules over those events. The league would use friend connections Handshake already has. Nudges would use the existing notifications.

## How I used AI
I chose the problem, the idea and the features. I used Claude Code to write the HTML, CSS and JavaScript from my descriptions and a screenshot of the real tracker page.

## Files
- `index.html`: the whole prototype (HTML, CSS and JS in one file)
- `README.md`: this file
