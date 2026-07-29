# Chain-of-Thought & Persona Prompting — Before/After Comparison

## 📌 Task Description

Chain-of-Thought (CoT) prompting is a technique where you ask a model to "think step by step" before answering. Combined with a strong persona (e.g. *"You are a senior data analyst"*), it tends to produce sharper, more structured, and more accurate answers — especially on problems that need reasoning.

This repo demonstrates that effect with a real before/after comparison on a classic reasoning-trap problem.

**Concepts covered:** Chain-of-Thought (CoT) prompting, persona/role prompting, reasoning models vs. standard chat models.

---

## 🧩 Problem Chosen

> A bat and a ball cost $1.10 in total. The bat costs $1.00 more than the ball. How much does the ball cost?

This is a well-known reasoning trap — it *feels* trivial, so a fast, non-reasoning response is very likely to get it wrong. That makes it a great test case for showing what CoT actually unlocks.

---

## Run 1 — Plain, Direct Prompt

**Prompt:**
```
A bat and a ball cost $1.10 in total. The bat costs $1.00 more than the ball. How much does the ball cost?
```

**Output:**
```
The ball costs $0.10.
```

❌ **Wrong.** This is the intuitive but incorrect answer — the same one most people give on first instinct. No work is shown, so there's nothing to audit or catch the error.

---

## Run 2 — Chain-of-Thought + Persona Prompt

**Prompt:**
```
You are an expert mathematician who double-checks every answer algebraically.
Think step-by-step before answering:
A bat and a ball cost $1.10 in total. The bat costs $1.00 more than the ball.
How much does the ball cost?
```

**Output:**
```
Let the ball cost x dollars. Then the bat costs x + 1.00.

Together: x + (x + 1.00) = 1.10
          2x + 1.00 = 1.10
          2x = 0.10
          x = 0.05

The ball costs $0.05, and the bat costs $1.05.
Check: 0.05 + 1.05 = 1.10 ✓, and 1.05 − 0.05 = 1.00 ✓
```

✅ **Correct**, with a verifiable derivation and a self-check step at the end.

---

## 📊 Comparison

| Aspect            | Plain Prompt        | CoT + Persona Prompt              |
|-------------------|----------------------|-------------------------------------|
| Answer            | $0.10                | $0.05                               |
| Correct?          | ❌ No                 | ✅ Yes                               |
| Reasoning shown   | None                  | Full algebraic derivation           |
| Verifiable        | No                    | Yes (includes a check step)         |
| Clarity           | One-line guess        | Structured, auditable steps         |

---

## 💡 Why CoT + Persona Changed the Result

The plain prompt invites a pattern-matched, "System 1" answer — the model (like most people) latches onto the surface-level subtraction of $1.00 from $1.10, without ever setting up the actual constraint that the bat costs *$1 more than the ball*, not *$1 total*. Adding "think step-by-step" forces the model to externalize intermediate reasoning (defining variables, writing an equation, solving it) rather than jumping straight to a surface-level answer, which is exactly where the arithmetic trap gets caught. The persona ("expert mathematician who double-checks") reinforces a verification habit, prompting the model to add a final check step that confirms correctness instead of just asserting it. Together, the two techniques shift the model from retrieving a plausible-sounding answer to actually *computing* one and validating it — which is why both correctness and clarity improved.

---

## 🛠️ How to Reproduce

1. Pick any reasoning problem (logic puzzle, math word problem, or business scenario).
2. Run it with a plain, direct prompt — no reasoning instruction.
3. Re-run it with: *"You are a [relevant expert persona]. Think step-by-step before answering: [problem]"*
4. Compare correctness, structure, and clarity of both outputs.

---

*Prepared as a demonstration of Chain-of-Thought and persona prompting techniques.*
# Chain-of-Thought-Persona-Prompting
Chain-of-Thought &amp; Persona Prompting
