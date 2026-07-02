# Compensatory Controls Testing Hub
### Mythos Enterprise Security Assurance Platform — v1.1

---

## What's in this package

```
compensatory-controls-hub/
├── index.html            ← Full application (single file, runs offline)
├── controls-data.xlsx    ← Dummy enterprise data — replace with your own
└── README.md             ← This file
```

---

## How to run

### Option 1 — Double-click (recommended)
1. Unzip the package
2. Double-click `index.html`
3. It opens in any browser — fully functional immediately

### Option 2 — Load your own data
1. Open `index.html` in Chrome / Edge / Firefox
2. Click **"Load controls-data.xlsx"** in the toolbar (or the banner)
3. Select `controls-data.xlsx` (or your own spreadsheet)
4. All charts, tables, and heat maps populate from your data instantly

### Option 3 — Local server (for team sharing)
```bash
cd compensatory-controls-hub/
python3 -m http.server 8080
# Open: http://localhost:8080
```

---

## Excel data file: controls-data.xlsx

Five sheets — replace dummy data with real values:

| Sheet | Purpose |
|---|---|
| `Controls_Master` | 24 controls with ID, tower, severity, framework, status, risk score |
| `Tower_Summary` | Aggregated pass/fail/review counts per tower (formulas auto-calculate) |
| `Severity_Breakdown` | Controls grouped by Critical / High / Medium with % pass rate |
| `Run_History` | 10-row trend history — populate with your real run dates + pass rates |
| `Framework_Coverage` | NIST / ISO / SOC2 / PCI-DSS / HIPAA coverage breakdown |

### Columns expected by the app (Controls_Master, row 3+)

| Column | Values |
|---|---|
| Control ID | e.g. `IAM-CC-001` |
| Description | Free text |
| Tower | `IAM`, `Data Sec`, `Infra`, `Network`, `AppSec`, `Endpoint` |
| Severity | `Critical`, `High`, `Medium`, `Low` |
| Framework | `NIST CSF 2.0`, `ISO 27001`, `SOC 2`, `PCI-DSS`, `HIPAA` |
| Owner Team | Free text |
| Test Status | `Pass`, `Fail`, `Review`, `Pending` |
| Risk Score | 1–10 (integer) |
| Last Tested | Date string |
| Evidence Collected | `Yes` / `No` |
| Remediation Status | `Open`, `In Progress`, `Closed` |

### Run_History columns expected
`Run Date`, `Total Tested`, `Pass`, `Fail`, `Review`, `Pass Rate (%)`

---

## Tabs and features

| Tab | What's live |
|---|---|
| Overview | Controls table, filters, run buttons, tower progress bars, evidence log |
| Analytics & Charts | 6 Chart.js charts: Tower bar, Status doughnut, Risk bar, Trend line, Framework radar, Severity stacked |
| Heat Map | Tower risk cells (Critical/High/Medium/Good), risk score table sorted by score |
| Test matrix | Cross-tower × framework grid, click any cell to run that test |
| Evidence vault | Expandable timestamped artifacts per test, export log |
| Remediation tracker | Auto-populates on failures, assign owner + due date + status |
| Run history | Session snapshots, view full per-control breakdown |
| Settings | Simulation mode, connectors, notifications, data management |

---

## Placeholder comments — where to extend

Search `index.html` for `╔══` to find all placeholder blocks:

| Placeholder | Location | Purpose |
|---|---|---|
| `LIVE API TEST CALL` | `runTest()` function | Replace simulation with real API call |
| `READ ADDITIONAL SHEETS` | `loadXlsx()` function | Add parsing for Tower_Summary, Severity_Breakdown etc. |
| `registerCustomChart()` | Analytics tab | Add your own Chart.js chart |
| `ADD SECOND HEAT MAP DIMENSION` | Heat map tab | Tower × Framework intersection heat |
| `API ENDPOINT SETTINGS` | Settings tab | Azure AD / CrowdStrike / Splunk config fields |
| `EMAIL / TEAMS / JIRA TARGETS` | Settings tab | Additional notification channels |
| `ADD CONNECTOR ENTRIES` | CONNECTORS array | New enterprise connector cards |

---

## Connecting to real enterprise APIs

Replace the simulation block in `runTest()`:

```javascript
// LIVE EXAMPLE — replace simulation block
const resp = await fetch('https://YOUR_API_HOST/v1/controls/test', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ controlId: id, tower: ctrl.tower })
});
const data = await resp.json();
results[id] = data.outcome; // expected: 'Pass' | 'Fail' | 'Review'
```

---

Mythos Preview · Enterprise Security Assurance · v1.1
