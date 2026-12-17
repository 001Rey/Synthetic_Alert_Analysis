# Synthetic_Alert_Analysis
# Task 02: Synthetic Alert Analysis (synthetic data)

## Tools
Google Sheets

## Steps
Imported practice-data.csv, added time_value, time_window and check
columns, and built a pivot table by time window and asset.

## Findings
- LAB-01 had the most alerts (9 of 24), then LAB-03 (8) and LAB-02 (7).
- LAB-01 had 3 of the 6 high-severity alerts.
- The window 1 Jan 20:00 to 2 Jan 01:59 had 3 high-severity alerts.
- Each window had 6 alerts. This does not prove an incident.
- 
## Challenges and Resolutions
- Pivot table range started at row 7, leaving out the headings. I changed it to A1:I25.
- "critical" was typed in the alert_id column. I restored ALERT-0005 and entered it under severity.
- The time_window formula gave wrong windows. I refilled it from H2 so each row reads its own time.

## Assumptions
UTC times; 6-hour windows from 1 Jan 2026 08:00; severity is low, medium or high.

## Limitations
Small synthetic dataset; fixed windows can split related alerts.

**Cyber Security Analyst (Intern):** Olusegun Olamilekan Olaniyan
