# Hybrid Athlete Coach

A coach for people who ride, run and lift. It plans all three as one program, so hard days, easy days and recovery fit together instead of fighting each other. It adjusts sessions to how recovered you are and helps you taper for races.

It's an [agent skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview): plain Markdown instructions that an AI assistant loads when you ask about training.

## What it does

- Builds weeks, blocks and seasons that mix cycling, running and strength training around one main goal
- Schedules hard sessions so lifting doesn't wreck your key runs or rides
- Makes daily readiness calls from HRV, resting HR, sleep, soreness and training load
- Analyzes rides, runs and lifting sessions, including what each one costs the next two days
- Plans race tapers, pacing and fueling, and powerlifting meet attempts

It works from whatever data you have, typed in or pasted. If an Intervals.icu or Garmin Connect connection is available, optional guidance in `references/tools.md` covers it.

## Install

```bash
npx skills add abogacki/hybrid-athlete-coach-skill
```

Or copy this folder into your agent's skills directory, for example `~/.claude/skills/hybrid-coach/`.

## Structure

- `SKILL.md`: the core coaching rules, which work on their own
- `references/`: deeper detail per topic (cycling, running, strength, combining the sports, readiness, fueling, platform integrations, evidence notes)

## Credits

Built from the MIT-licensed cycling, running and weight-training skills by [jelmervdm](https://github.com/jelmervdm/skills), combined into one coach and updated against current research. `references/evidence-notes.md` lists what changed and why.

## Disclaimer

This is general training guidance, not medical advice. See a clinician for pain, illness or injury.
