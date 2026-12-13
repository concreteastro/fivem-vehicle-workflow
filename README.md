# fivem-vehicle-pipeline

Add-on vehicles for FiveM / GTA V Enhanced, built the way Rockstar builds theirs: LOD split, lamp IDs, glass, gauges, extras, mod kits and generic mod parts, engine audio, the resource files and metas, limits and a symptom table, plus CodeWalker.Core tools that dump vanilla vehicles and kits to check against.

It is packaged as a [Claude Code](https://claude.com/claude-code) skill: [SKILL.md](SKILL.md) is the full manual, and
it reads fine as a plain guide too.

## Install

```bash
git clone https://github.com/cuppacodes/fivem-vehicle-pipeline ~/.claude/skills/fivem-vehicle-pipeline
```

The skill folder must be named `fivem-vehicle-pipeline`.

## Companion skills

These skills point at each other by name; install the ones you need:

- [blender](https://github.com/cuppacodes/blender-skill)
- [fivem-prop-workflow](https://github.com/cuppacodes/fivem-prop-workflow)
- [fivem-mlo-pipeline](https://github.com/cuppacodes/fivem-mlo-pipeline)

Rockstar's way is the default: check a vanilla asset instead of guessing. Keep game dumps out of repos (they are
Rockstar's data).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
