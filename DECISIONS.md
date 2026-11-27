# DECISIONS.md — Ridgeline Weather Network Quality Audit

---

## 1. Technician Visit

**Recommended station: S06 — South Hills Fire Station**

S06's data logger lost its GPS time synchronisation after a battery went flat on 2025-03-24. After the battery was replaced, the logger rebooted with its internal clock 6 hours behind UTC. Every subsequent record — temperature, pressure, humidity, rain, and solar radiation — carries a timestamp that is 6 hours wrong. This means solar noon appears to arrive at 06:00 UTC instead of 12:00 UTC, overnight minima are misattributed to midday, and no diurnal analysis is possible for any channel from 24 March onward. Left uncorrected, the problem will continue for the rest of the season.

**First task on arrival:** synchronise the logger clock to GPS UTC and confirm that GPS auto-sync is re-enabled.

**Second task:** test the battery voltage and charging circuit to prevent a repeat failure.

**Why S07 is less urgent:** Station S07 (Riverbend Farm) also has a problem — a replacement anemometer installed on 2025-03-26 reads wind speeds at roughly one-quarter of the true value because no manufacturer calibration factor is available. However, only the wind channel is affected; temperature, pressure, humidity, rain, and solar radiation from S07 are all reliable. At S06, every single channel is compromised by the clock error.

---

## 2. Least Certain Decision

**Flag: S05 GPS coordinate mismatch (`action = keep`)**

The GPS NMEA file for S05 (Eastside Rec Centre) consistently reports a latitude of 39.754°N — which is exactly the latitude recorded in `stations.csv` for the neighbouring station S04 (Foothills Community Garden), 20.4 km away. This triggered an automatic coordinate-mismatch flag.

*Evidence supporting "GPS is wrong / stations.csv is correct":*
The GPS elevation (1 634–1 652 m) matches S05's metadata elevation of 1 644 m, not S04's elevation of 1 763 m. It is physically implausible for a GPS receiver to report the correct altitude but a latitude 20 km away; this pattern fits a data-preparation error (S04's latitude pasted into S05's NMEA file).

*Evidence supporting "GPS is correct / station is in the wrong place":*
The GPS fix is marked valid (status = A) across all 1 146 records with tight scatter (< 100 m). If the GPS unit is genuinely at that position, the installation sheet could simply be wrong.

*The one piece of information that would resolve this:* A photograph taken at the S05 installation site showing the physical GPS unit next to a recognisable landmark, or a fresh on-site GPS reading.

---

## 3. AI Tool Mistakes

> **[PLACEHOLDER — Complete this section yourself]**
>
> Review your own AI chat sessions (saved in `ai_logs/`) and identify 1–2 instances where the AI gave a plausible-sounding but incorrect interpretation of the data. Quote the exact AI output and explain how you discovered the error (e.g., by cross-checking against the maintenance log, the raw data, or a peer station). Do not invent examples. If you did not use an AI tool or cannot find a verifiable error, write "No verified AI error found during this assignment."

---

## 4. Scaling to 500 Stations

A network of 500 stations would require three main changes.

**Processing:** replace the current sequential loop with Python's `multiprocessing.Pool` (one worker per station). Each station is independent until the cross-station peer-median step; that step can be parallelised per target station with read-only access to a shared in-memory peer cache.

**Configuration:** move all thresholds (flatline duration, spike magnitude, pressure step minimum, wind ratio threshold) into a single `config.yaml` file. This lets a coordinator adjust tolerances for a new region without touching the Python code.

**Storage and alerting:** write flags to a SQLite database (or PostgreSQL for teams) rather than a flat CSV. Add a simple alerting layer: any flag with `action = correct` or any clock offset > 1 hour sends an email or Slack notification to the on-call technician automatically. Daily CI runs (GitHub Actions or similar) re-run the checker on the latest data and post a pass/fail badge.

**Human review:** automate `exclude` decisions only for clear-cut cases (physical range violations, flatlines confirmed by four or more peers). Flag all `correct` actions and ambiguous `keep` actions for a ten-minute human review queue.

---

## 5. Solar Noon Calculation — Manual Section

> **[COMPLETE THIS BY HAND — without code or AI assistance]**
>
> Calculate the approximate UTC time of solar noon at **S04 (longitude = −105.146°)** on **2025-03-20** (the spring equinox).
>
> Steps to follow:
> 1. Convert the station's longitude to a longitude-based UTC offset (each 15° = 1 hour).
> 2. Apply the Equation of Time correction for 20 March.
> 3. State the resulting UTC time of solar noon.
>
> **Why this matters:** Solar noon is the moment when GHI readings should reach their daily peak. If the checker's S04 GHI peak consistently arrives 30–60 minutes before or after the expected solar noon time, this is early evidence of a logger clock offset — even before the GPS NMEA file is examined. Recording your own manually-verified reference time makes the automated clock-offset check independently auditable.
