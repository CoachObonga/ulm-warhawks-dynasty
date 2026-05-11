# ULM Warhawks Dynasty Hub
**CFB 26 | Head Coach Barack Obonga | 2025–2038**

A fully structured dynasty tracking website covering all 14 seasons, every game, every player, and every record in the ULM Warhawks dynasty.

---

## 🚀 Setting Up on GitHub Pages

### Step 1 — Create the Repository
1. Go to [github.com](https://github.com) and log in
2. Click **New repository**
3. Name it: `ulm-dynasty` (or anything you like)
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Upload the Files
1. On the new repo page, click **uploading an existing file**
2. Drag and drop the entire `ulm-dynasty` folder contents:
   - `index.html`
   - `css/` folder
   - `js/` folder
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to **Settings** → **Pages** (in the left sidebar)
2. Under "Source," select **Deploy from a branch**
3. Select branch: `main` | Folder: `/ (root)`
4. Click **Save**
5. Your site will be live in ~60 seconds at:
   `https://YOUR-USERNAME.github.io/ulm-dynasty/`

---

## 📁 File Structure

```
ulm-dynasty/
├── index.html          ← The entire site (all 11 tabs)
├── css/
│   └── style.css       ← All styling (ULM maroon & gold theme)
├── js/
│   ├── app.js          ← Navigation, drill-down logic
│   └── data.js         ← ALL your dynasty data lives here
└── README.md           ← This file
```

---

## ✏️ Adding Data

**All data goes in `js/data.js`.** You never need to touch `index.html` or `style.css` unless you want to customize something.

### Adding a Season Record
```javascript
2025: {
  record: '11-2',
  conference: 'Sun Belt',
  bowl: 'Sun Belt Champs',
  games: [...]
}
```

### Adding a Game
```javascript
{
  date: 'Sep 6, 2025',
  opponent: 'Louisiana Tech',
  location: 'H',        // H = Home, A = Away, N = Neutral
  result: 'W',
  score: '38-17',
  ulmScore: 38,
  oppScore: 17,
  hasDetail: true,      // Set to true when you have full game data
  quarters: [
    { ulm: 7, opp: 0 },
    { ulm: 14, opp: 10 },
    { ulm: 10, opp: 7 },
    { ulm: 7, opp: 0 }
  ],
  ulmStats: {
    qb: [['J. Williams', '22/31', '287', '3', '0']],
    rb: [['D. Carter', '18', '112', '1', '3', '24']],
    wr: [['T. Johnson', '8', '6', '89', '1']],
    def: [['M. Davis', 'LB', '9', '1.0', '2', '0', '1']],
    st: []
  },
  oppStats: { qb: [], rb: [], wr: [], def: [], st: [] },
  teamStats: {
    ulmTotalYds: 421, oppTotalYds: 288,
    ulmPassYds: 287, oppPassYds: 201,
    ulmRushYds: 134, oppRushYds: 87,
    ulmTO: 0, oppTO: 2,
    ulmPen: '4/35', oppPen: '6/52',
    ulmTOP: '32:14', oppTOP: '27:46',
    ulm3rd: '7/13', opp3rd: '4/12',
    ulmRZ: '3/3', oppRZ: '2/4'
  },
  keyMoments: [
    '1. Williams 54-yard TD pass to Johnson on opening drive.',
    '2. Davis strips the ball at ULM 15 to kill a scoring threat.',
    '3. Carter breaks a 38-yard run to seal the game late in Q4.'
  ],
  coachingNotes: 'Obonga opened with max-protect play-action, exposing LT\'s single-high safety. Adjusted to 4-man rush in Q3 after LT started exploiting man coverage.',
  postGameQuote: {
    text: 'We executed the game plan. Our guys believed from the first snap.',
    attribution: 'HC Barack Obonga'
  },
  starPlayers: [
    { name: 'J. Williams', team: 'ULM', position: 'QB', statLine: '22/31, 287 YDS, 3 TD', note: 'Controlled the game efficiently, no mistakes.' }
  ]
}
```

### Adding an NFL Draft Pick
```javascript
{ round: 1, name: 'Barry Abreu', year: 2033, position: 'QB', notes: 'Heisman winner' }
```

### Adding a National Award
```javascript
{ year: 2032, award: 'Heisman Trophy', player: 'Barry Abreu', note: 'First Heisman for ULM' }
```

### Adding a Hall of Fame Entry
```javascript
{
  name: 'Barry Abreu',
  position: 'QB',
  years: '2029–2032',
  stats: [
    { label: 'Passing Yards', value: '14,221' },
    { label: 'TDs', value: '142' },
    { label: 'Heisman', value: '2032' }
  ],
  note: 'Greatest QB in program history.'
}
```

---

## 🏟️ Navigation Structure

| Tab | What's Inside |
|-----|---------------|
| **Home** | Program summary, quick nav |
| **Seasons** | Cards for 2025–2038 → Schedule → Game Recap |
| **Rosters & Players** | Full roster by season and position |
| **Stats Database** | Career, single-season, single-game records |
| **NFL Draft** | All draft picks with summary stats |
| **Awards & Honors** | Heisman, All-Americans, conference, weekly |
| **Hall of Fame** | Ring of Honor, HOF, Program Legends |
| **Recruiting** | Signing classes, transfer portal, conf comparison |
| **Coaching Staff** | Current staff, history, HC career summary |
| **Conference History** | Sun Belt era, Big 12 era, championship games |
| **National Context** | Champions, CFP brackets, AP rankings |

---

## 🎨 Color Reference

| Color | Hex | Usage |
|-------|-----|-------|
| Maroon | `#861F2F` | Accents, borders, badges |
| Gold | `#C9A84C` | Primary highlights, numbers |
| Dark BG | `#0D0D0D` | Site background |
| Card BG | `#161616` | Cards and tables |

---

*Built for the ULM Warhawks dynasty, CFB 26.*
