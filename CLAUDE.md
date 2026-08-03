# South32 Pain Point Filter

A standalone web application for scoring South32 AI/SAP pain points across five readiness criteria. Supports two groups scoring simultaneously with live sync via Firebase, hosted on GitHub Pages.

## What it does

Presents 10 pain points (green-highlighted rows from the `Team Inputs` sheet of `inputs/South32PainPoints.xlsx`, columns A, B, C) for scoring across 5 criteria. Two groups score independently on Group 1 / Group 2 tabs. Selections sync live between all open browsers via Firebase Realtime Database. Anyone can download a combined Excel at any time. A **Reset** button clears all scores for both groups (with confirmation dialog) and syncs the wipe to Firebase.

## Project structure

```
painpointfilter/
├── inputs/
│   └── South32PainPoints.xlsx   # Source data (read-only reference)
├── output/                       # Legacy output folder (no longer used)
├── index.html                    # The entire app — single file, deploy this
├── server.py                     # DEPRECATED — legacy Python server, not needed
└── CLAUDE.md                     # This file
```

## Deployed location

- **GitHub repo:** https://github.com/amacairns-png/South32AssetMgtPainPoints
- **App URL:** https://amacairns-png.github.io/South32AssetMgtPainPoints/
- **Firebase project:** painpointsfilter (config in `inputs/firebaseconfig.txt`)

## How to deploy (GitHub Pages + Firebase)

### Step 1 — Create Firebase project (~5 min)
1. Go to [console.firebase.google.com](https://console.firebase.google.com) → Add project → name it `painpoint-filter`
2. Left sidebar → Build → **Realtime Database** → Create database → **Start in test mode**
3. Gear icon → **Project Settings** → scroll to "Your apps" → Add app → Web → copy the config object
4. Realtime Database → **Rules** tab → replace with:
   ```json
   { "rules": { "sessions": { "default": { ".read": true, ".write": true } } } }
   ```
   → Publish

### Step 2 — Paste config into index.html (~1 min)
Replace the `PASTE_HERE` values in the `FIREBASE_CONFIG` object near the top of the `<script>` section with the values from Step 1.

### Step 3 — Push to GitHub + enable Pages (~5 min)
```bash
git init
git add index.html
git commit -m "initial"
git remote add origin https://github.com/amacairns-png/South32AssetMgtPainPoints.git
git push -u origin main
```
Then: GitHub repo → **Settings** → **Pages** → Source: `main` / `root` → Save.

Your URL: `https://amacairns-png.github.io/South32AssetMgtPainPoints/`

### Step 4 — Share the URL
Send the URL to both groups. Both open it in their browser. Selections sync live — a green **● Live** indicator appears in the header when connected.

## How to use

1. Open the URL in a browser
2. Group 1 uses the **Group 1** tab, Group 2 uses the **Group 2** tab — both are visible to everyone
3. Select values for each pain point — scores update live across all open browsers
4. Click **Totals** tab to see combined ranking
5. Click **Save to Excel** — downloads a `.xlsx` file with both groups' scores and a ranked summary
6. Click **Reset** to clear all scores — shows a confirmation dialog before wiping

## Source data

Pain points come from the **Team Inputs** sheet in `inputs/South32PainPoints.xlsx`:
- Only rows where **column E is highlighted green** are included (10 pain points)
- **Col A** = Role, **Col B** = Job Stream, **Col C** = Pain Point text
- Dropdown options come from the **Lists** sheet:
  - N:O = Strategic Objective
  - C:D = Business Value
  - E:F = Data Availability
  - G:H = Process Clarity
  - K:L = Human Oversight

## Scoring model

| Criterion | Max score |
|-----------|-----------|
| Strategic Objective | 5 |
| Clear Business Value | 6 |
| Data Availability | 3 |
| Process Clarity | 4 |
| Human Oversight Defined | 3 |
| **Total per group** | **21** |
| **Grand Total (both groups)** | **42** |

Score colours: red (<25%), amber (<50%), green (<75%), blue (≥75%).

## After the session
Delete the Firebase project (or set Rules to deny all) to prevent any further access to the session data.

## Dependencies (all CDN, no install needed)
- Firebase 10.8.0 (app-compat + database-compat)
- ExcelJS 4.4.0

