# budget-hotel-skills

A free sample AI agent skill for **small and budget hotels and guest houses** that sell on Booking.com, Agoda and to walk-ins. Written from day-to-day practice by a manager running around ten budget hotels in South India.

| Skill | What it does |
|---|---|
| [`no-show-handling`](skills/no-show-handling/SKILL.md) | Handles a guest who didn't arrive: call an hour before check-in, hold the room for a late guest and call again, apply your refund policy, resell the room the same night, and mark the no-show only after complaints and refund requests are settled. Includes call and message scripts. |

## Make it yours

Every timing and policy is a setting at the top of the skill: check-in time, when to call, which channels to resell on and when to mark the no-show. Lines marked *(Suggestion)* are extra good practice added to the author's own method.

## Install

**Claude Code**

```bash
/plugin marketplace add razackabbu1998/budget-hotel-skills
/plugin install budget-hotel-skills
```

Or copy the `skills/no-show-handling` folder into `~/.claude/skills/`.

**Other agents**: the skill is a plain `SKILL.md` file with frontmatter, so it works with any agent that reads Agent Skills.

## License

MIT
