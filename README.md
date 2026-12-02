# AI Response Evaluation Sample #1: Fact-Checking & Instruction Following

## Prompt Given to AI
> "Explain how photosynthesis works in exactly 3 bullet points. Keep it simple enough for a 10-year-old."

---

## Model A Output
* Plants take in sunlight, water, and carbon dioxide from the air to make their own food.
* Inside their green leaves, a special helper called chlorophyll traps the sun's energy to turn water and air into sugar for energy.
* As a bonus, the plant releases fresh oxygen back into the air for humans and animals to breathe!

## Model B Output
Photosynthesis is the biological process by which photoautotrophs convert light energy into chemical energy:
* Light-dependent reactions occur in the thylakoid membranes, producing ATP and NADPH.
* The Calvin cycle uses carbon fixation to synthesize glucose.
* Oxygen is released as a byproduct of photolysis.
* Overall, it sustains aerobic life on Earth.

---

## Evaluator Scorecard & Verdict

| Criteria | Model A | Model B | Evaluator Notes |
| :--- | :--- | :--- | :--- |
| **Instruction Following** | Pass | Fail | Model B ignored the "exactly 3 bullet points" limit (used an intro + 4 bullets). |
| **Target Audience** | Pass | Fail | Model B used college-level terms ("photoautotrophs", "thylakoid") too hard for a 10-year-old. |
| **Factual Accuracy** | Pass | Pass | Both models are scientifically accurate. |

**Winner:** **Model A**  
**Reasoning:** Model A followed every negative and formatting constraint while matching the exact reading level requested. Model B failed both length and tone instructions.
