# askguard

**Knowing When to Ask: Risk-Controlled Deferral for Personal LLM Agents in Privacy-Sensitive Tasks**
(working title of a master's thesis, early stage)

LLM assistants with long-term memory leak information to the wrong recipients. We add a third option besides "share" and "withhold": **ask the user**. Goal: keep the violation rate ≤ a user-chosen α, ask as rarely as possible, and keep completeness.

Docs are mostly in Chinese. **AI agents: start with [AGENTS.md](AGENTS.md).**

| Path | Content |
|---|---|
| [AGENTS.md](AGENTS.md) | How to review, run experiments, and give suggestions |
| [docs/proposal.md](docs/proposal.md) | Problem, method idea, pilot, open questions |
| [docs/cimemories-summary.md](docs/cimemories-summary.md) | Notes on the CIMemories paper |
| [notebooks/pilot.ipynb](notebooks/pilot.ipynb) | Pilot: label → score → calibrate thresholds |
| [data/cimemories/](data/cimemories/) | Synthetic profiles and prompts (third party, CC BY-NC 4.0) |

## Quick start

```bash
git clone https://github.com/Eisenherz00/askguard.git
cd askguard
pip install -r requirements.txt
export OPENROUTER_API_KEY=...   # your own key
jupyter nbconvert --to notebook --execute notebooks/pilot.ipynb --output pilot-run.ipynb --ExecutePreprocessor.timeout=-1
```

The notebook has **not** been run against a real API yet.

## Key papers

- CIMemories (Mireshghallah et al.) — problem and data: <https://arxiv.org/abs/2511.14937>
- Conformal Risk Control (Angelopoulos et al.) — tool: <https://arxiv.org/abs/2208.02814>
- KnowNo, "Robots That Ask For Help" (Ren et al., CoRL 2023) — precedent: <https://arxiv.org/abs/2307.01928>
- ARIEL, "Personalizing Agent Privacy Decisions via Logical Entailment" (Flemings et al.) — closest work: <https://arxiv.org/abs/2512.05065>
