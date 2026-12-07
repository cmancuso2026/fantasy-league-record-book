# Fantasy Football League Record Book

The official record book and rulebook for our fantasy football league: every season, every matchup and every rivalry, plus the league rules and this year's playoff race, kept in one place and updated automatically from ESPN each week.

It's a fun project with one real job: **keep the league's history, and give everyone something to talk about.** Who owns whom head to head, the luckiest and unluckiest seasons, the longest losing streaks, the most points left on the bench. Years of group-chat arguments, settled (or started) with a link.

### ▶ [Try the live demo](https://demo-production-bc9d8772.up.railway.app/)

📄 **[How it works: technical details, decisions and tradeoffs](https://demo-production-bc9d8772.up.railway.app/about)**

The demo runs the real site on the league's real results, with **every owner's name replaced by a made-up one**. Pick a name under "Highlight my rows" to see the site the way a league member does.

![Playoff race](screenshots/playoff-race.png)

---

## What it does

**This season**
- **Playoff race:** every team's seed, who has clinched, who is out, and for everyone else exactly which results they need and their odds. Pick winners for the remaining games to play it out.
- **Keepers:** every team's possible keepers for next season, what each would cost under the league's rules, and which ones are the best value.
- **The league rules,** in one place everyone can link to: draft, keepers, free agency, trades, divisions and playoffs. The site checks ESPN's settings against them, and the Keepers and Playoff race pages take their numbers straight from them.

**The league's record source**
- **Every season** from 2017 on: final standings, records, points for and against, playoff results and champions.
- **All-time standings** across every season, with titles, win rates and each owner's best and toughest rival.
- **Updates itself.** Every Tuesday during the season it pulls the latest week from ESPN and republishes the page. No one has to maintain a spreadsheet.
- **Protects history.** Before anything is published, every finished season is checked against what's already on the page. If ESPN ever changes a past result, the update stops and says exactly what changed.

**Conversation starters**
- **Head to head:** pick any two owners and see the all-time series, playoff meetings, biggest wins, streaks and a chart of every game's margin, with a short story of the rivalry written out in plain sentences.
- **Leaderboards** for the stuff people actually bring up: biggest blowouts, highest and lowest scores, and the **luckiest and unluckiest seasons** (actual wins compared with the wins your scoring earned against the whole league each week).
- **Player history:** every player each owner started or benched since 2018, single seasons or careers, with filters by position. Find out who's been leaving the most points on the bench.
- **Highlight my rows:** pick your name and your rows light up on every page.

**Easy to share**
- Every view has its own link (`/h2h/owner-a/owner-b`, `/season/2023`, `/owners?show=unlucky`), so you can drop the exact stat into the group chat.
- Works on phones, since that's where the group chat is.

---

## Screenshots

| | |
|---|---|
| ![Keepers](screenshots/keepers.png) **Keepers**: next year's prices and best values | ![Rules](screenshots/rules.png) **Rules**, checked against ESPN's settings |
| ![Season](screenshots/season.png) **One season**: standings and playoff bracket | ![Head to head](screenshots/head-to-head.png) **Head to head**: the all-time series between two owners |
| ![Rivalry chart](screenshots/rivalry-chart.png) **Every game in a rivalry**, by margin | ![Leaderboards](screenshots/leaderboards.png) **Leaderboards**: blowouts, luck and more |
| ![Owners](screenshots/owners.png) **Owners**: every season for every owner | ![Players](screenshots/players.png) **Players**: started and benched points by owner |
| ![How it works](screenshots/about.png) **How it works**: decisions and tradeoffs | ![Phone](screenshots/phone.png) **On a phone** |

---

## How it's built

- **Front end:** one static HTML page with plain JavaScript and CSS. No framework, no build step for the page itself. The data is embedded in the page, so it loads instantly and every link works on its own.
- **Rules:** a plain-text `rules.md` the whole league can read. The build pulls the numbers out of it (keepers per team, the keeper raise, playoff spots), so changing a rule updates the pages that depend on it.
- **Data:** ESPN's fantasy football API (unofficial), read with the league's own login cookies, which are stored as GitHub secrets. The league itself stays private.
- **Updates:** a scheduled GitHub Actions job runs every Tuesday from September to January. It fetches every season, rebuilds the stats, checks finished seasons against the published page, then commits the new page.
- **Hosting:** Railway, which redeploys the real site and the demo whenever the page changes.
- **Quality:** an offline test builds a fake ESPN from the page's own games and runs the full update against it, so the pipeline is tested on every run without touching ESPN.
- **Demo mode:** a separate deployment of the same code that swaps every name for a made-up one at build time. The build fails if a single real name or the league ID is left anywhere in the page.

See the **[How it works](https://demo-production-bc9d8772.up.railway.app/about)** page for the full technical specs and the reasoning behind each decision.

---

*The source repository is private because the real site names real people in a real league. I'm happy to walk through the code on request.*
