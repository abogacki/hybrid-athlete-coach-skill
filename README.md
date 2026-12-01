# Hybrid Athlete Coach

A coach for people who ride, run and lift. It plans all three as one program, so hard days, easy days and recovery fit together instead of fighting each other. It adjusts sessions to how recovered you are and helps you taper for races.

It's an [agent skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview): plain Markdown instructions that an AI assistant loads when you ask about training.

## What it does

- Builds weeks, blocks and seasons that mix cycling, running and strength training around one main goal
- Schedules hard sessions so lifting doesn't wreck your key runs or rides
- Makes daily readiness calls from HRV, resting HR, sleep, soreness and training load
- Analyzes rides, runs and lifting sessions, including what each one costs the next two days
- Plans race tapers, pacing and fueling, and powerlifting meet attempts

It works from whatever data you have, typed in or pasted. If the agent has access to a training platform, wearable or calendar, it uses that data too.

## Install

The skill's folder must be named `hybrid-coach`, matching the skill's name, so clone the repo into a folder with that name. For Claude Code:

```bash
git clone https://github.com/abogacki/hybrid-athlete-coach-skill ~/.claude/skills/hybrid-coach
```

For other agents, clone it into that agent's skills folder under the same name. To update later, run `git pull` inside that folder.

## Structure

- `SKILL.md`: the core coaching rules, which work on their own
- `references/`: deeper detail per topic (cycling, running, strength, combining the sports, readiness, fueling, worked examples, evidence notes)

## Disclaimer

This is general training guidance, not medical advice. See a clinician for pain, illness or injury.
