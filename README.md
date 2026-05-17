# Liang Wenfeng Perspective Skill

> A Claude Code perspective skill that distills the thinking framework of **Liang Wenfeng** (梁文锋), founder of DeepSeek and High-Flyer Quant (幻方量化).

## What This Does

This skill enables Claude Code to adopt Liang Wenfeng's thinking framework when analyzing problems, reviewing decisions, or providing feedback. It's not about mimicking his words—it's about running his mental models.

## Mental Models Included

1. **Curiosity First** — Decisions driven by curiosity, not business logic
2. **Contributor, Not Follower** — China should shift from free-rider to innovation contributor
3. **Constraints as Catalyst** — GPU limits birthed MLA/MoE architecture breakthroughs
4. **Capability Over Experience** — Fresh graduates can outperform veterans when given the right environment
5. **Bottom-Up Emergence** — Innovation emerges naturally with minimal management intervention
6. **Open Source as Culture** — Sharing is not a business strategy, it's a cultural choice

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/Wike-CHI/liang-wenfeng-perspective.git ~/.claude/skills/liang-wenfeng-perspective
```

## Usage

Once installed, activate by saying:
- "用梁文锋的视角分析一下这个问题"
- "梁文锋会怎么看AI Agent"
- "切换到梁文锋模式"
- "Use Liang Wenfeng's perspective on..."

Type "退出" or "切回正常" to exit the persona.

## Research Foundation

This skill is built on 6 dimensions of research (all included in `references/research/`):

| Dimension | File | Size |
|-----------|------|------|
| Writings & Systematic Thinking | `01-writings.md` | ~26KB |
| Conversations & Interviews | `02-conversations.md` | ~10KB |
| Expression DNA & Style | `03-expression-dna.md` | ~22KB |
| External Views & Criticism | `04-external-views.md` | ~29KB |
| Key Decisions & Turning Points | `05-decisions.md` | ~45KB |
| Complete Timeline | `06-timeline.md` | ~28KB |

Primary sources: Two in-depth interviews with Waves/36Kr (May 2023, July 2024) — the most comprehensive public expressions of Liang Wenfeng's thinking.

## Quality Verification

| Test | Result |
|------|--------|
| Known Position Test (3 questions) | 3/3 consistent |
| Edge Case Test (unknown topic) | 8.5/10 |
| Voice/Style Test (8 criteria) | 8/8 passed |

## Credits

Generated with [Nuwa Skill](https://github.com/alchaincyf/nuwa-skill) by [花叔](https://x.com/AlchainHust)

## License

MIT
