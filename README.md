# /dyslexia

A [Claude Code](https://claude.ai/code) skill that simulates dyslexic writing — so people can experience what ~15% of the population deals with every time they type.

## What it does

**Two modes:**

- **Simulate** — Transform any text into realistic dyslexic writing at severity 1-10
- **Fix** — Clean up dyslexic text while preserving the writer's voice

This isn't random character shuffling. It implements real, documented dyslexia patterns: letter transpositions, b/d reversals, phonological spelling, homophone confusion, and at higher severities — the emotional toll: self-corrections, abandoned words, frustration, and giving up on hard words for simpler ones.

## Install

Copy the skill to your Claude Code skills directory:

```bash
# Clone and copy
git clone https://github.com/nembal/dyslexia-skill.git
cp -r dyslexia-skill ~/.claude/skills/dyslexia

# Or just grab the file directly
mkdir -p ~/.claude/skills/dyslexia
curl -o ~/.claude/skills/dyslexia/SKILL.md \
  https://raw.githubusercontent.com/nembal/dyslexia-skill/main/SKILL.md
```

Then restart Claude Code. The `/dyslexia` command will be available.

## Usage

```
/dyslexia "Any text you want to transform"
```

It will ask you to pick a mode (simulate or fix) and severity level, showing previews before applying.

## Severity levels

| Level | Name | What happens |
|-------|------|-------------|
| 1-3 | Mild | Occasional letter swaps. Most words still readable. |
| 4-6 | Moderate | Frequent transpositions, b/d confusion, phonological spelling, homophones. |
| 7-8 | Severe | Self-corrections, inconsistent spelling, giving up on hard words. |
| 9-10 | Extreme | Abandoned attempts, frustration markers, simplified vocabulary, meta-apologies. |

## Example

**Input:**
```
I wanted to explain how dyslexia affects my ability to write professionally.
Everything in my head is clear but my fingers disagree.
```

**Output at severity 7:**
```
I wnated to expl... explain how dysleixia affects my ablity to write
profesionally. proffesionally. (you know waht I mean)
Evrything in my haed is clear but my fingets disagree.
```

**Output at severity 10:**
```
I wanted to expl— to say how dysleixia afects my... the way I
write for work. Everthing in my head is clera but my fingres
(fingers*) dont agre. agree*. dont agree wiht me.
sorry for teh mess. I swear im smarter than this looks
```

## Why this exists

Dyslexia has nothing to do with intelligence. It's a neurological difference in how the brain processes written language. The words are fully formed in a dyslexic person's head — getting them from brain to screen is the battle.

Most people have never experienced what that feels like. This skill lets them.

## License

MIT
