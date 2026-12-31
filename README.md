# Nursing Action Queue

A Power BI report that shows nurses and charge nurses who needs attention next, across an emergency department and outpatient clinics.

![Walkthrough of the three pages](demo.gif)

*Recorded from the browser mockup in this repo. [Watch the full-size video](demo.mp4).*

> All data is synthetic. There are no real patients, nurses or visits. This is a design demo and is not for clinical use.

## What it answers

| Page | Question |
|---|---|
| Triage board | Who should be seen next, and what is overdue? |
| Team load | Which nurses and departments are stretched, and where are patients waiting? |
| Success | Are waits, returns, walkouts and staffing improving? |

## Pages

### Triage board
One lane per priority. The next 10 patients are numbered in working order, and overdue actions are marked in coral. The view switches between everyone, the next 10 and a table.

![Triage board](triage-board.png)
![Table view](triage-table.png)

### Team load
Each block is one patient assigned to a nurse, and a coral outline means overdue. Department tiles and a waiting-status chart show where work is building up.

![Team load](team-load.png)

### Success
Click a measure to change the trend and the department comparison. Periods are the last 7 days, the last 30 days and since go-live.

![Success](success.png)

## How it works

- **Priority:** the emergency department uses the five Emergency Severity Index levels. The clinic priorities were written for this demo.
- **Order:** highest priority first, then the action due soonest.
- **Visuals:** HTML Content visuals driven by DAX, Deneb (Vega-Lite) for buttons and tiles, and native slicers and page navigation.

### Data model

```mermaid
erDiagram
    DimDepartment ||--o{ DimNurse : DepartmentKey
    DimDepartment ||--o{ FactStaffing : DepartmentKey
    DimNurse ||--o{ FactQueue : NurseKey
    DimNurse ||--o{ FactVisit : NurseKey
    DimPriority ||--o{ FactQueue : PriorityKey
    DimPriority ||--o{ FactVisit : PriorityKey
    DimDate ||--o{ FactVisit : StartDate
    DimDate ||--o{ FactStaffing : StaffDate
```

`DimPeriod`, `DimSuccessMeasure`, `DimView` and `Settings` are not related to other tables. They drive the buttons and hold the report dates.

### Measures

| Measure | Definition |
|---|---|
| Time to first action | Median minutes from arrival or request to first nurse action, P1 to P3 |
| Seen within target | Share of patients seen within the target time for their priority |
| 72-hour returns | Patients who came back within 72 hours, counted once that window has closed |
| Left before care | Visits that ended before a nurse saw or reached the patient |
| Staffing coverage | RN hours worked divided by RN hours needed |

## Try it

**In a browser:** download the repo and open `index.html`. Nothing to install.

**In Power BI Desktop:**

1. Load `nursing_raq_synthetic_data.xlsx`, all tables from `FactQueue` to `Settings`.
2. Create the relationships shown above. Set the date columns to Date.
3. Create the `DimView` table. The formula is in the notes at the top of `nursing_raq_measures.dax`.
4. Paste that file into DAX query view, run it, and choose "Update model with changes".
5. Import `nursing_raq_theme.json`, then add the HTML Content and Deneb visuals. The page map is at the top of the DAX file.
6. Compare the results with the `Checks` sheet in the workbook.

## Files

| File | What it is |
|---|---|
| `nursing_raq_synthetic_data.xlsx` | Synthetic dataset with a Checks sheet for reconciling totals |
| `index.html` | Interactive browser version |
| `nursing_raq_measures.dax` | DAX measures and page map |
| `nursing_raq_theme.json` | Power BI theme |
| `deneb_*.vl.json` | Deneb specs for the buttons and measure tiles |
| `demo.gif`, `demo.mp4` | Walkthrough |

## Limits

- Target times are placeholders and need sign-off from a clinical lead.
- The queue is a single snapshot. Real use would need a live connection to the source system.
- The patient experience measure is a placeholder.