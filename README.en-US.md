

# 图鉴.skill / curator.skill

> "Distilled so many minds — but who should you turn to?"

```bash
npx skills add Aar0nPB/curator-skill -g -y
```

## What is this

A persona skill compendium that intelligently recommends and invokes the right persona while you're conversing with an AI.

You might have several persona skills installed (Naval, Munger, Steve Jobs, colleague, ex...), but you don't always remember which one to activate. `curator` automatically matches your input to the best fit from 30 cross-author persona skills.

## After Installation

Just speak naturally in Claude Code / Cursor / Codex CLI:

> **"What would Naval think about this?"**
>
> → Intelligently matches `naval-skill` (a complete cognitive framework distilled from 30+ works). The AI recommends it and installs it with one click upon your approval.

> **"What are some fun persona skills?"**
>
> → Displays by category: Thought Leaders 17 · Relationship Continuations 10 · Self-Reflection 3

> **"My ex just reached out to me..."**
>
> → Listens to you first, then gently recommends `ex-skill`

## Collection

| Category          | Count | Includes                                                                                                                                                                                |
| ----------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Thought Leaders** | 17    | Naval · Munger · Taleb · Paul Graham · Karpathy · Ilya · Feynman · MrBeast · Steve Jobs · Elon Musk · Trump · Zhang Yiming · Zhang Xuefeng · Hu Chenfeng · Buffett · Selected Works of Mao · Qiushi |
| **Close Contacts** | 10    | Colleague · Ex(titanwings) · Ex(XiaomanChu) · Crush · Parents · Senior · Mentor · Boss · Immortal · Reunion                                                                             |
| **Self**          | 3     | Yourself · Immortal · Digital Life                                                                                                                                                      |

Full catalog: [`persona-recommendations.json`](./persona-recommendations.json). The curated library is continuously updated.

## Ecosystem & Specialization

`curator` focuses solely on discovery and recommendation. For everything else, use the right tool:

- **Want to distill a new persona** → [Nuwa nuwa-skill](https://github.com/alchaincyf/nuwa-skill)
- **Want to create colleague/friend/family roles** → [Colleague colleague-skill](https://github.com/titanwings/colleague-skill)
- **Want to view the full ecosystem** → [dot-skill Gallery](https://titanwings.github.io/colleague-skill-site/gallery/)

## Installation

```bash
npx skills add Aar0nPB/curator-skill -g -y
```

Supports 12+ agent runtimes including Claude Code · Cursor · Codex CLI · Gemini CLI · OpenCode.

## Acknowledgments

- [titanwings](https://github.com/titanwings) — colleague-skill, dot-skill
- [alchaincyf](https://github.com/alchaincyf) — nuwa-skill + persona skills
- [therealXiaomanChu](https://github.com/therealXiaomanChu) · [notdog1998](https://github.com/notdog1998) · [xiaoheizi8](https://github.com/xiaoheizi8) · [agenmod](https://github.com/agenmod)

## License

[MIT](./LICENSE)
