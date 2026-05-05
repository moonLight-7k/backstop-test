# This-or-That Visual Testing Setup (Puppeteer + Playwright)

This project uses **BackstopJS** with **both Puppeteer and Playwright** engines to perform visual regression testing on the this-or-that game website across all major phone screen sizes and browsers.

## What's included

- **8 phone viewports**: iPhone SE, iPhone 12/13/14, iPhone 14 Pro, iPhone 14 Pro Max, Pixel 6, Pixel 7 Pro, Galaxy S22, Galaxy S23 Ultra
- **11 game screens**: Splash, Tutorial, Intro, Board, Solved, Results, CardModal, StreakBroken, StreakSafe, GoldPassExpired, Archive
- **Two engines**: 
  - **Puppeteer** (Chrome headless) — `backstop.json`
  - **Playwright** (Chromium headless) — `backstop-playwright.json`
- **Visual regression detection**: Pixel-by-pixel comparison flags CSS breakage, layout shifts, design changes

## Quick start

### 1. Install dependencies
```bash
npm install
```

### 2. Generate baseline screenshots

**Puppeteer baseline:**
```bash
npm run backstop:reference
```

**Playwright baseline:**
```bash
npm run backstop:reference-pw
```

This captures the initial "approved" screenshots for all 11 screens across all 8 phone viewports.

### 3. Run tests

**Puppeteer tests:**
```bash
npm run backstop:test
```

**Playwright tests:**
```bash
npm run backstop:test-pw
```

**Both engines (sequential):**
```bash
npm run backstop:test-both
```

Opens interactive HTML reports in browser for each engine.

### 4. Approve changes (if intentional)

**Puppeteer:**
```bash
npm run backstop:approve
```

**Playwright:**
```bash
npm run backstop:approve-pw
```

**Both:**
```bash
npm run backstop:approve-both
```

## Workflow

After setup, typical workflow is:
```bash
# Make design changes to your app
npm run backstop:test-both       # see what broke on both engines
npm run backstop:approve-both    # accept new baselines (if intentional)
```

## File structure
```
.
├── package.json                  ← npm scripts (with both engine commands)
├── backstop.json                 ← Puppeteer config
├── backstop-playwright.json      ← Playwright config
├── README.md                     ← this file
└── backstop_data/
    ├── bitmaps_reference/        ← approved baseline screenshots
    ├── bitmaps_test/             ← new test captures (ignore in git)
    ├── html_report/              ← visual diff reports (ignore in git)
    └── engine_scripts/           ← helper scripts for cookies, clicks, etc.
```

## Git ignore
Add to `.gitignore`:
```
node_modules/
backstop_data/bitmaps_test/
backstop_data/html_report/
backstop_data/ci_report/
```

## Engine Differences

| Feature | Puppeteer | Playwright |
|---------|-----------|-----------|
| Browser | Chrome (Chromium) | Chromium / Firefox / WebKit |
| Speed | Fast | Slightly slower but more stable |
| Use case | Quick testing | Cross-browser validation |
| Defaults | `backstop.json` | `backstop-playwright.json` |

Both capture identical viewports and scenarios. Use Puppeteer for CI/CD speed, Playwright for cross-browser confidence.

## Screen Configuration

All 11 screens are configured with delays to simulate navigation:

| # | Screen | Delay | Purpose |
|---|--------|-------|---------|
| 1 | Splash | 2s | Logo + loading bar |
| 2 | Tutorial | 3.5s | 3-step "How to Play" slides |
| 3 | Intro | 5s | First play hub |
| 4 | Board | 6s | Main gameplay |
| 5 | Solved | 7s | Correct answer layout |
| 6 | Results | 8s | Score, tier, streak |
| 7 | CardModal | 9s | Card detail overlay |
| 8 | StreakBroken | 10s | Gold Pass upsell |
| 9 | StreakSafe | 11s | Streak preserved confirmation |
| 10 | GoldPassExpired | 12s | Renew subscription upsell |
| 11 | Archive | 13s | Calendar of past puzzles |

## Phone Viewports

| Device | Width | Height |
|--------|-------|--------|
| iPhone SE | 375 | 667 |
| iPhone 12/13/14 | 390 | 844 |
| iPhone 14 Pro | 393 | 852 |
| iPhone 14 Pro Max | 430 | 932 |
| Pixel 6 | 412 | 915 |
| Pixel 7 Pro | 512 | 1024 |
| Galaxy S22 | 360 | 780 |
| Galaxy S23 Ultra | 412 | 915 |

## Testing with interactions

Once the app is live, update both config files to use click/hover selectors instead of delays:

**backstop.json (Puppeteer):**
```json
{
  "label": "Board-with-hint",
  "url": "https://jest.com/g/this-or-that?rl=30825b",
  "clickSelectors": ["[data-testid='hint-button']"],
  "postInteractionWait": 1000,
  "selectors": ["document"],
  "onBeforeScript": "puppet/onBefore.js",
  "onReadyScript": "puppet/onReady.js"
}
```

**backstop-playwright.json (Playwright):**
```json
{
  "label": "Board-with-hint",
  "url": "https://jest.com/g/this-or-that?rl=30825b",
  "clickSelectors": ["[data-testid='hint-button']"],
  "postInteractionWait": 1000,
  "selectors": ["document"],
  "onBeforeScript": "playwright/onBefore.js",
  "onReadyScript": "playwright/onReady.js"
}
```

## Commands reference

| Command | What it does |
|---------|-------------|
| `npm run backstop:reference` | Generate Puppeteer baselines |
| `npm run backstop:reference-pw` | Generate Playwright baselines |
| `npm run backstop:test` | Run Puppeteer tests |
| `npm run backstop:test-pw` | Run Playwright tests |
| `npm run backstop:test-both` | Run both engines (sequential) |
| `npm run backstop:approve` | Approve Puppeteer baselines |
| `npm run backstop:approve-pw` | Approve Playwright baselines |
| `npm run backstop:approve-both` | Approve both engines |
| `npm run backstop:report` | Open Puppeteer report |
| `npm run backstop:report-pw` | Open Playwright report |

## Next steps

1. `npm install` — Install BackstopJS and dependencies
2. `npm run backstop:reference` — Generate Puppeteer baselines
3. `npm run backstop:reference-pw` — Generate Playwright baselines
4. `npm run backstop:test-both` — Run first test on both engines
5. Add to git and version control `backstop_data/bitmaps_reference/`
6. Add `backstop_data/bitmaps_test/` and `backstop_data/html_report/` to `.gitignore`
7. Use `npm run backstop:test-both` on each design change
