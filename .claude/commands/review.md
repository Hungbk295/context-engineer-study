# Spaced Repetition Review

Review previously studied skills to reinforce learning and update confidence scores.

**Usage:** `/review [skill-name|all|due]`

## Process

### 1. Identify Review Targets

Based on argument:
- **Specific skill**: Review that skill only
- **`all`**: Review all skills with status `reviewed` or `practiced`
- **`due`** (default): Review skills where Last Reviewed is 3+ days ago, prioritize lowest confidence

Read `03_Resources/Context-Engineering/Learning Roadmap.md` to find review targets.

### 2. For Each Skill to Review

**Phase A: Recall (no peeking)**

Ask the user these questions without letting them see their notes:

1. What problem does **[skill]** solve?
2. What are the 2-3 key patterns or principles?
3. How would you apply this in a real project?
4. What are the common pitfalls?
5. How does it connect to **[related skill]**?

**Phase B: Verify**

After the user answers, compare against the skill's SKILL.md and their study notes:
- What did they get right? Reinforce.
- What did they miss? Explain briefly and re-test.
- Any misconceptions? Correct gently.

**Phase C: Reinforce**

For weak areas:
- Provide a concrete example or analogy
- Ask them to rephrase the concept
- Connect it to something they know well

### 3. Update Scores

For each reviewed skill, update the Learning Roadmap:
- **Confidence**: Adjust based on recall quality
  - All 5 correct → confidence +1 (max 5)
  - 3-4 correct → confidence stays
  - 1-2 correct → confidence -1 (min 1)
- **Status**: Update if appropriate
  - Good recall + can explain → `practiced`
  - Can teach others → `mastered`
- **Last Reviewed**: Set to today

### 4. Summary

Show:
- Skills reviewed and new confidence scores
- Areas that need more practice
- Recommended next review date
- Overall progress (X/13 skills, average confidence)

## Arguments

- `$ARGUMENTS` — `[skill-name]`, `all`, or `due` (default: `due`)
