# FEA / Abaqus Tutor

**Learn and debug finite element analysis in Abaqus: elements, meshing and convergence, Standard vs Explicit, contact, materials, error messages, V&V, scripting, and method guides for indentation, fracture, composites, RVEs and friction stir welding.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Engineering simulation). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Teaches methods and checks reasoning; it does not produce graded coursework for submission.

## What's inside

```
fea-abaqus-tutor/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/contact-materials-convergence.md` | Contact, materials and convergence |
| `references/elements-mesh-solvers.md` | Elements, meshing and solvers |
| `references/recipes.md` | Method guides (teach the method; the user builds and interprets their own model) |
| `references/sources.md` | Sources |
| `references/vv-reporting-scripting.md` | Verification, validation, reporting, scripting |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/fea-abaqus-tutor ~/.claude/skills/fea-abaqus-tutor
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/fea-abaqus-tutor .claude/skills/fea-abaqus-tutor
```

**Claude.ai / Claude desktop app**: download [`dist/fea-abaqus-tutor.skill`](dist/fea-abaqus-tutor.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> My Abaqus job says 'too many attempts made for this increment' — help me debug.

> Which element should I use for an axisymmetric indentation model?

> How do I set up periodic boundary conditions on an RVE?

> Explain how to get J-integral values for an SENB specimen.

> Write a script to extract force–displacement from my .odb.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
