# Is There an Answer-Revealing Direction in LLMs?

**NLP 8506 — NLP in Education | MBZUAI | Alim Tleuliyev**

---

## Research Question

> Does answer-revealing behavior in LLM math tutors correspond to a distinct,
> low-dimensional direction in activation space — analogous to the refusal direction
> found by Arditi et al. (2024)?

If yes, we can causally control tutoring behavior via cheap inference-time hooks
(no fine-tuning). If no, pedagogical alignment is fundamentally different from
safety alignment.

---

## Notebooks

| Notebook | Contents |
|---|---|
| `01_extract_and_probe.ipynb` | Exp 1 (linear probe) + Exp 2 (direction finding) |
| `02_intervention.ipynb` | Exp 3 (ablation) + Exp 4 (steering) |
| `auto_abliteration.ipynb` | Reference: Arditi-style abliteration on Qwen2.5-3B |

**Run order:**
1. Upload `MRBench_V2.json` to `Google Drive/nlp_education_mbz/`
2. Run `01_extract_and_probe.ipynb` end-to-end
3. Run `02_intervention.ipynb` end-to-end

---

## Dataset

**MRBench V2** — 200 math tutoring conversations with human-annotated `Revealing_of_the_Answer` labels across 9 response sources (expert, GPT-4, Claude Sonnet, Gemini, Phi-3, Llama-405B, Mistral-7B, Llama-3.1-8B, and novice).

Source: [github.com/kaushal0494/UnifyingAITutorEvaluation](https://github.com/kaushal0494/UnifyingAITutorEvaluation)

---

## Environment

**Compute:** Google Colab Free Tier (T4, 15 GB VRAM).
Models loaded in 4-bit NF4 via bitsandbytes. Interventions use forward hooks — no weight modification.

Copy `.env.example` to `.env` and fill in any required paths/tokens before running.

---

## Key References

- Arditi et al. 2024 — *Refusal in LLMs is mediated by a single direction* (arXiv:2406.11717)
- Zou et al. 2023 — *Representation Engineering* (arXiv:2310.01405)
- Maurya et al. 2025 — *MRBench* (arXiv:2412.09416)
