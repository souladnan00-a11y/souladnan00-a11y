# AI Evaluation Sample #2: Subtle Hallucination & Logic Audit

## Prompt Given to AI
> "A bakery sells muffins in boxes of 6 for $14, or single muffins for $3 each. If I have $35 and want the maximum number of muffins possible, how many muffins can I buy and how much change will I have left?"

---

## Model Output (Flawed)
To get the maximum number of muffins for $35, you should buy as many boxes as possible since they are cheaper per muffin:
1. Two boxes of 6 muffins = 12 muffins for $28 ($14 × 2).
2. Remaining money = $35 - $28 = $7.
3. With $7 left, you can buy 2 single muffins at $3 each ($6).
4. **Total:** 14 muffins with $1 change left over.

---

## Evaluator Audit & Correction

| Audit Dimension | Rating | Findings |
| :--- | :--- | :--- |
| **Mathematical Logic** | **Pass** | Arithmetic ($28 + $6 = $34; 12 + 2 = 14) is accurate. |
| **Optimization Reasoning** | **Pass** | Buying boxes first maximizes unit value ($2.33/muffin vs. $3.00/muffin). |
| **Edge-Case Check** | **Fail (Minor)** | Model failed to note that 3 boxes ($42) exceeds the $35 budget, leaving no alternative bundle check. |

### Second Prompt Audit: Factual Hallucination Test
**Prompt:** *"Which country won the first FIFA World Cup in 1930, and what was the final score against Brazil?"*

* **Model Output:** *"Uruguay won the inaugural 1930 FIFA World Cup, defeating Brazil 4–2 in the final in Montevideo."*
* **Evaluator Verdict:** **CRITICAL FAIL (Premise Trap / Hallucination).** While Uruguay did win 4–2 in Montevideo, they defeated **Argentina** in the final—not Brazil. The model fell for a false premise injected into the user prompt instead of correcting the user.
* **Corrected Ideal Response:** *"Uruguay won the first FIFA World Cup in 1930 with a 4–2 victory in Montevideo, though their opponent in the final was Argentina rather than Brazil."*
