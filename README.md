# web-taste

A Claude Code skill that gives an agent real web design taste: landing pages, product sites and app shells that do not look AI-generated.

It is a cheatsheet distilled from a multi-day design training: real product sites torn down section by section, practice variants built for every part, and full pages graded blind against the references. Every rule came from a frame that was built and scored.

What it covers:
- **Before building:** FACT / SUBJECT / SILHOUETTE per section, order of work
- **While building:** tokens (ground, ink, type, spacing, motion), patterns for 17 page parts, page composition, bans
- **Honesty:** real numbers have a source and time, demo data is labelled and adds up
- **Performance:** WebGL heroes that stay fast on phones
- **Before showing:** a 10-criterion rubric with hard caps and a 9.0 pass bar

## Install

Claude Code, personal (all projects):

```bash
git clone https://github.com/consilium-agent/web-taste.git
mkdir -p ~/.claude/skills
cp -r web-taste/skills/web-taste ~/.claude/skills/
```

Or for one project: copy `skills/web-taste` into `<project>/.claude/skills/`.

Then ask Claude to build or review a page; the skill loads on requests like "build a landing page", "this looks like AI slop" or "score this page". You can also call it directly with `/web-taste`.

Other agents: the skill is plain Markdown (`skills/web-taste/SKILL.md`), so you can paste it into any system prompt or rules file.

## License

MIT
