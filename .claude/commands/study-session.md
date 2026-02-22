# Study Session

Guided deep study of a Context Engineering skill using the Feynman technique.

**Usage:** `/study-session [skill-name]`

If no skill name provided, check [[Learning Roadmap]] for the next unread skill in order.

## Process

### 1. Prepare

- Read `03_Resources/Context-Engineering/Learning Roadmap.md` to find current progress
- Identify the target skill and its tier
- Read the skill's SKILL.md file from the appropriate tier folder
- Read any associated reference files in the same tier folder

### 2. Pre-Study Check

Ask the user:
> Before we dive in, what do you already know or expect about **[skill name]**?

Record their answer — this becomes the "Pre-Study" section.

### 3. Guided Study

Walk through the skill content using these phases:

**Phase A: Overview (2 min)**
- What problem does this skill solve?
- Where does it fit in the context engineering landscape?

**Phase B: Deep Dive (10-15 min)**
- Core concepts and patterns
- Key principles and mental models
- Code examples and implementations
- Anti-patterns and pitfalls

**Phase C: Connections (5 min)**
- How does this relate to skills already studied?
- What does this enable in later tiers?
- Real-world applications

### 4. Feynman Check

Ask the user:
> Can you explain [skill name] in your own words, as if teaching someone?

Guide them to fill gaps in understanding.

### 5. Generate Study Note

Create a study note in `02_Areas/Study-Practice/` using the Study Note Template:
- File name: `YYYY-MM-DD-study-[skill-slug].md`
- Fill in: Pre-Study, Key Concepts, Notes, Connections, Review Prompts
- Include the user's Feynman explanation

### 6. Update Roadmap

Update `03_Resources/Context-Engineering/Learning Roadmap.md`:
- Change skill status from `unread` to `reviewed`
- Set initial confidence score (ask user)
- Set "Last Reviewed" date to today
- Link the study note in the "Study Notes" column

Also update the skill file's frontmatter: `status: reviewed`

### 7. Summary

Show the user:
- What they learned today
- How many skills completed (X/13)
- What's next in the roadmap
- Review prompts to remember for next time

## Arguments

- `$ARGUMENTS` — The skill name to study (e.g., `context-fundamentals`, `multi-agent-patterns`). If empty, auto-select next unread skill from roadmap.
