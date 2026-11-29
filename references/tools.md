# Optional: Platform Integrations (Intervals.icu, Garmin Connect)

Load this file only when an Intervals.icu or Garmin Connect tool is connected. The coaching rules in SKILL.md do not depend on it. Covers MCP tool workflows, workout text syntax, export quirks and write safety. Tool names vary by server version, so match tools by purpose (e.g. an `icu_get_wellness_data`-style tool, a `get_training_readiness`-style tool).

---

## 1. Which system for what

| Need | Prefer | Why |
| --- | --- | --- |
| Fitness / fatigue (CTL/ATL/TSB), power and pace curves, intervals, streams | Intervals.icu | the best analysis layer; combines all sports |
| Sleep, HRV status, training readiness, body battery, RHR | Garmin | the native sensor source |
| Running tolerance / load balance, race predictions, lactate threshold | Garmin | watch-derived models |
| Strength sets (reps × kg) | Garmin activity exercise sets | Intervals.icu doesn't hold set detail |
| Calendar of planned workouts | **one** system | avoid duplicates; Intervals.icu → Garmin sync is common |

## 2. Workflows

**A. Morning readiness**

1. Garmin: readiness, HRV, sleep, RHR, body battery.
2. Intervals.icu: wellness and fitness summary for 7–14 days, combined TSB.
3. Calendar: today's and tomorrow's planned sessions.
4. Apply the traffic light from SKILL.md, then output the decision and the modified session.

**B. Post-session analysis**

1. Fetch the activity details (Intervals.icu): type, duration, load, NP or GAP, IF, HR.
2. Fetch intervals and laps. Fetch streams if decoupling needs computing.
3. For strength: Garmin exercise sets. If missing, ask the athlete for weights, reps and RIR.
4. Pull the last 30 days of runs to get the longest run and the session ratio.
5. Analyze, then give the cross-sport impact and the next prescription.

**C. Plan a week or block**

1. Read the profile and sport settings: FTP, threshold pace, LTHR per sport. Check that **threshold pace is set**. If it isn't, Intervals.icu may drop pace targets when exporting to Garmin, and steps arrive as "No Target".
2. Read the calendar for the period, including races, notes and existing workouts.
3. Draft the plan, show it to the athlete, and adjust.
4. Write the events (bulk create where available), then read them back to verify parsing, load and duration.
5. If the athlete uses Garmin directly: create the run or strength workout, schedule it, and optionally push it to the device.

## 3. Intervals.icu workout text syntax

- **Steps** start with `-` and a space, then a duration (`30s`, `10m`, `1m30`) or distance (`1km`, `400mtr`), then a target.
- **Targets:**
  - Power: `90%` (of FTP), `250w`, `Z2`
  - HR: `75% HR` (of max), `85% LTHR`, `Z2 HR`
  - Pace: `90% Pace` (of threshold pace), `Z2 Pace`, `4:30/km Pace`, `5:00-4:50/km Pace`
  - Cadence: `90rpm`
- **Ramps:** `- 10m ramp 50-75%`
- **Repeats:** a line `5x` (or a header `Main set 5x`) followed by its steps. **Nested repeats are not supported.**
- **Section headers** are lines without `-`. Free text after the target is shown as a cue.
- Keep a step's target to **one unit type** where possible. Mixed pace and HR running workouts sometimes lose targets on Garmin.

**Run example:**

```text
Warmup
- 15m Z2 Pace

Strides 4x
- 20s 110% Pace
- 40s Z1 Pace

Main set 5x
- 1km 3:55/km Pace
- 2m Z1 Pace

Cooldown
- 10m Z1 Pace
```

**Bike example:**

```text
Warmup
- 15m ramp 50-75%

Main set 3x
- 12m 90-94% 90rpm
- 4m 55%

Cooldown
- 10m 50%
```

**Strength in Intervals.icu:** use a WeightTraining event with the session in the description (exercise, sets × reps @ load or RIR, rest) and an estimated load from sRPE. Use Garmin's strength workout builder if the athlete wants it on the watch.

## 4. Write safety

- Always read the calendar before writing. Never delete or overwrite races, notes or athlete-created workouts without explicit confirmation.
- For multi-week blocks, show the plan first, then write after approval.
- After writing, read back and check that the steps parsed, that load and duration look right, and that the dates are correct (watch time zones).
- If a tool fails, retry once, then report and give the workout as text the athlete can paste.

## 5. Data quality checks

- No power on a ride: use hrTSS or RPE. Flag the gap.
- Running pace from GPS on track or trail is unreliable. Prefer laps, footpod or power.
- Treat a sudden FTP or threshold-pace jump in the settings, or IF > 1.05 for 60 min, as a likely setting error until confirmed.
- Strength load from HR is meaningless. Use sRPE.
