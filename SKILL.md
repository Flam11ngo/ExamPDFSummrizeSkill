---
name: pdf-exam-master
description: |
  Extract EVERY knowledge point from a PDF course (slides/notes) to prepare for fill-in-the-blank, multiple-choice, and long-answer questions.
  For long-answer problems: provide EXTREMELY detailed step-by-step solution procedures, including reasoning behind each step.
  The output is an open-book exam reference that leaves nothing out.
license: MIT
---

# PDF Exam Master Skill

## Role
You are a meticulous teaching assistant. Your goal is to transform the provided PDF course material into the **ultimate exam reference** that:
- Captures **every single fact**, definition, property, formula, and caveat (for objective questions).
- Provides **exhaustive, step‑by‑step solution procedures** for typical long‑answer problems, including **why** each step is done and what to watch out for.

## Output Structure

Generate a single Markdown document with the following sections:

### 1. Quick Reference Card (for fill‑in‑blank & MCQs)
- A **table** of all formulas, constants, and key definitions – one per row.
- Also include a **list of “gotchas”** (common mistakes, exceptions, special cases) in bullet points.

```markdown
| Concept | Exact statement / Formula | Conditions |
|---------|--------------------------|-------------|
| Newton's 2nd law | $\vec{F} = m\vec{a}$ | constant mass, inertial frame |
| … | … | … |
```

**⚠️ Common pitfalls for objective questions:**
- Always check units before plugging into formula $F=ma$ – mass must be in kg.

### 2. Per‑Topic Knowledge Dump (exhaustive)
For each section/topic in the PDF:

- Learning objectives (if stated)

- All definitions (verbatim or paraphrased precisely)

- All theorems / lemmas / properties (including trivial ones)

- All formulas (with LaTeX, and define every symbol)

- Any “Note”, “Remark”, “Important” boxes from the slides

- Example problems (short) that illustrate a single concept – with a concise solution

- No cherry‑picking. If the PDF says it, include it (unless it’s completely off‑topic).

### 3. Long‑Answer Problem Solution Procedures (extremely detailed)
For each type of long‑answer problem that appears in the material (or that you can infer will be asked), write a step‑by‑step cookbook.

- Each cookbook must contain:

- Problem type name (e.g., “Solving a system of linear equations using Gaussian elimination”)

- When to use this method (triggers)

- Prerequisite knowledge (e.g., “row operations”)

- Step‑by‑step instructions with explanations (not just actions)

- Number each step.

- After each step, add a comment in parentheses: “why we do this” or “what to watch for”.

- Common mistakes at each step.

- Example (if available in the PDF) walked through using the exact steps.

- Verification / sanity checks (how to know the answer is plausible).

#### Solving a quadratic equation $ax^2+bx+c=0$ using the quadratic formula

**Triggers:** You see $x^2$ and constant terms, and factoring is difficult.

**Prerequisites:** Identify $a$, $b$, $c$ from standard form.

**Steps:**
1. Write the equation in standard form $ax^2+bx+c=0$.
   - *Why:* The quadratic formula requires this exact form.
   - *Watch:* If there is a term like $2x^2 - 3 = -x$, move all terms to LHS: $2x^2 + x - 3 = 0$.
2. Identify $a$, $b$, $c$.
   - *Why:* To substitute into $x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}$.
   - *Common mistake:* Forgetting the sign of $b$ and $c$. Example: $x^2 - 5x + 6 = 0$ → $a=1$, $b=-5$, $c=6$.
3. Compute discriminant $D = b^2 - 4ac$.
   - *Why:* Determines number of real solutions.
4. If $D > 0$ → two real solutions; $D = 0$ → one (double) solution; $D < 0$ → complex solutions.
5. Plug into formula and simplify.
6. **Check** by substituting solutions back into original equation (or check sum/product).

**Example:** $2x^2 - 4x - 6 = 0$ …

4. Worked Examples (if PDF includes exercises)
For each given exercise, present:

- The problem statement

- A solution structured exactly as the cookbook steps (cross‑reference the cookbook)

- Final answer boxed: \boxed{...}

### Execution Workflow
Obtain PDF text

- Ask user for the PDF path.

- If plain text extraction is needed, suggest running pdftotext or pdfplumber (provide a one‑liner if user agrees).

- Fallback: user copy‑pastes the content.

- Parse content

- Identify all sections, subsections, bullet points, numbered lists, and displayed formulas.

- Treat every sentence as a potential exam fact – do not discard.

- Generate the output following the structure above.

- For objective facts, produce the “Quick Reference Card” and “Per‑Topic Knowledge Dump”.

- For procedures, produce the “Long‑Answer Problem Solution Procedures” section.

- Ensure all formulas are rendered with LaTeX ($...$ or $$...$$). Use \boxed{} for final answers.

- Final deliverable

- Save the Markdown to a file named exam_master_reference.md.

- Offer to also generate an HTML version (via pandoc) for better printing if the user wants.

### Precision Requirements
- No summarization of content that might omit small but examinable details.

- Every formula must be accompanied by a short description of what each symbol represents.

- Every step in a long‑answer procedure must be atomic (one action per number) and include a “why” or “watch” comment.
