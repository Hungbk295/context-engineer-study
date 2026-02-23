# Context Engineering Study Vault

An Obsidian vault for systematic study of 13 Agent Skills for Context Engineering.

## Structure

| Folder | Purpose |
|--------|---------|
| `00_Inbox/` | Daily notes, quick captures |
| `01_Projects/Learning-Context-Engineering/` | Progress log |
| `02_Areas/Study-Practice/` | Study notes, skill summaries, practice logs |
| `03_Resources/Context-Engineering/` | Imported skill content (36 curated files) |
| `04_Archive/` | Completed/archived notes |
| `05_Attachments/` | Images, files |
| `06_Metadata/Templates/` | Note templates |

## Content Organization (03_Resources/Context-Engineering/)

| Tier | Folder | Skills |
|------|--------|--------|
| Overview | `00-Overview/` | README, Root SKILL.md, Template |
| Foundation | `01-Foundation/` | context-fundamentals, context-degradation |
| Architecture | `02-Architecture/` | multi-agent-patterns, memory-systems, tool-design, filesystem-context, hosted-agents |
| Operations | `03-Operations/` | context-compression, context-optimization, evaluation, advanced-evaluation |
| Methodology | `04-Methodology/` | project-development, bdi-mental-states |
| Case Studies | `05-Case-Studies/` | digital-brain-skill examples |
| Reference | `06-Reference-Docs/` | Research papers, case studies, specs |

## Commands

| Command | Shortcut | Purpose |
|---------|----------|---------|
| `/study-session [skill]` | `ss` | Guided deep study with Feynman technique |
| `/review [skill\|all\|due]` | `rv` | Spaced repetition review |
| `/daily-review` | `dr` | Learning progress summary + tomorrow's plan |
| `/thinking-partner` | `tp` | Collaborative thinking/exploration |
| `/research-assistant` | `ra` | Deep research and synthesis |
| `/inbox-processor` | `ip` | Process inbox items |

## Study Workflow

1. **Start**: Run `/study-session` — it auto-selects the next skill from the roadmap
2. **Study**: Follow the Feynman technique prompts (pre-study → deep dive → explain → review prompts)
3. **Practice**: Create practice logs applying skills to real projects
4. **Review**: Run `/review due` to reinforce via spaced repetition
5. **Track**: Run `/daily-review` at end of day to see progress

## Key Files

- `03_Resources/Context-Engineering/Learning Roadmap.md` — Master MOC with progress tracker
- `01_Projects/Learning-Context-Engineering/Progress Log.md` — Daily progress entries
- `06_Metadata/Templates/` — Study Note, Skill Summary, Practice Log, Daily Note templates

## Conventions

- **Study notes**: `02_Areas/Study-Practice/YYYY-MM-DD-study-[skill-slug].md`
- **Practice logs**: `02_Areas/Study-Practice/YYYY-MM-DD-practice-[slug].md`
- **Skill summaries**: `02_Areas/Study-Practice/[skill-slug]-summary.md`
- **Links**: Use `[[wikilinks]]` everywhere
- **Frontmatter**: All files have `type`, `skill`, `status`, `tags`
- **Status flow**: `unread` → `reading` → `reviewed` → `practiced` → `mastered`
