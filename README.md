# Design Products with AI

`design-products-with-ai` is a Codex skill for turning early product ideas, references, interfaces, brands, and visual concepts into coherent, buildable designs.

It helps Codex operate as a design partner across the full product-design loop: frame the intent, synthesize inspiration, define the experience, construct execution prompts, generate the right artifact, critique it against explicit criteria, and refine it without losing approved decisions.

## What the skill adds

The skill gives Codex a reusable design workflow that emphasizes:

- product intent before visual polish;
- one coherent direction instead of an unstructured concept dump;
- buildable flows, states, responsive behavior, and implementation constraints;
- critique grounded in observable evidence rather than generic taste;
- precise continuity across iterative design rounds;
- explicit separation between locked decisions, requested changes, open exploration, and rejected treatments;
- validation against the actual user and product outcome.

The workflow is risk-driven rather than linear. Codex starts at the earliest unresolved design risk and skips stages that are already supported by evidence.

## Good use cases

Use the skill when you want Codex to:

- turn a rough product idea into a working product brief or first artifact;
- translate visual references into an original design direction;
- define a user flow, information architecture, or message hierarchy;
- write a precise prompt for a design or implementation agent;
- generate or implement an interface, identity, or visual concept;
- review a mockup, prototype, logo, flow, or frontend implementation;
- reconcile a design with the code that implements it;
- continue an iterative design conversation without reintroducing rejected ideas;
- preserve exact colors, layout decisions, components, and constraints across rounds.

## How it works

The skill uses a nine-part loop:

1. **Establish the design contract** — identify the user, job, outcome, constraints, accepted decisions, and success condition.
2. **Gather and decompose inspiration** — extract transferable principles from references without copying their expression.
3. **Define the experience** — settle the smallest credible flow, hierarchy, decisive moment, and required states before styling.
4. **Construct execution prompts** — turn decisions into compact, self-checking design specifications.
5. **Generate the smallest useful artifact** — choose fidelity according to the unresolved risk.
6. **Review through explicit lenses** — preserve the strongest element, identify the largest mismatch, and rank concrete corrections.
7. **Refine with a decision ledger** — track what is locked, changing, being explored, and explicitly avoided.
8. **Validate the result** — inspect the real artifact and verify the acceptance criteria before polishing secondary details.
9. **Hand off the next decision** — state the result, evidence, unresolved risk, and most valuable next action.

Formal reviews can use the included [product design review rubric](references/review-rubric.md), which covers intent, evidence, hierarchy, comprehension, trust, interaction, accessibility, responsiveness, feasibility, continuity, and other relevant lenses.

## Installation

Codex discovers personal skills in `$CODEX_HOME/skills`. When `CODEX_HOME` is not set, the default location is `~/.codex/skills`.

### Ask Codex to install it

Give Codex this request:

```text
Clone https://github.com/npuxdev/design-products-with-ai into my Codex skills directory as design-products-with-ai, then validate the installed skill.
```

The skill becomes available on your next Codex turn after installation.

### Install manually on macOS or Linux

If `CODEX_HOME` is not set:

```bash
git clone https://github.com/npuxdev/design-products-with-ai.git ~/.codex/skills/design-products-with-ai
```

If you use a custom `CODEX_HOME`:

```bash
git clone https://github.com/npuxdev/design-products-with-ai.git "$CODEX_HOME/skills/design-products-with-ai"
```

Start a new Codex turn after cloning so the skill can be discovered.

### Confirm the package structure

The installed folder should look like this:

```text
design-products-with-ai/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── review-rubric.md
```

`SKILL.md` contains the behavior and trigger description. `agents/openai.yaml` supplies the user-facing skill metadata. The rubric is loaded when a formal design review is useful.

## Using the skill

Invoke the skill explicitly by mentioning `$design-products-with-ai` in your prompt:

```text
Use $design-products-with-ai to turn this rough product idea into the most useful next design artifact: [idea]
```

The description in `SKILL.md` also allows Codex to select the skill automatically when a request clearly matches its scope.

### Example: shape an early idea

```text
Use $design-products-with-ai to develop an AI meal-planning product for busy parents. I only have the rough idea. Frame the product and produce the smallest artifact that would reduce the biggest design risk.
```

### Example: synthesize references

```text
Use $design-products-with-ai to inspect these references and derive an original design direction for my analytics product. Explain the transferable principles, what not to copy, and the first composition to test.
```

### Example: review without editing

```text
Use $design-products-with-ai to review this checkout flow. Do not modify the files. Preserve the strongest element, identify the largest product risk, and rank observable corrections by impact.
```

### Example: continue an iteration

```text
Use $design-products-with-ai to write the implementation prompt for the next dashboard round.

Locked: dark navy background #07111F, compact density, left navigation.
Change: make alerts easier to scan.
Explore: icon plus color versus label plus color for severity.
Avoid: gradients, glassmorphism, and oversized cards.
```

## The decision ledger

For substantial iterative work, give Codex decisions in four buckets:

| Bucket | Meaning |
|---|---|
| **Locked** | Approved decisions that must remain unchanged |
| **Change** | Corrections to implement now |
| **Explore** | Controlled alternatives that remain unresolved |
| **Avoid** | Rejected treatments that must not return |

Use exact values when continuity matters: hex colors, component names, copy, dimensions, screen regions, state names, or source paths. This makes later design rounds converge instead of restarting from taste.

## Updating the skill

For a standard installation, pull the latest version:

```bash
git -C ~/.codex/skills/design-products-with-ai pull --ff-only
```

If the skill is installed under a custom `CODEX_HOME`:

```bash
git -C "$CODEX_HOME/skills/design-products-with-ai" pull --ff-only
```

Start a new Codex turn after updating.

## Customizing it

Fork the repository when you want to adapt the workflow to your team or product domain.

- Update the `name` and `description` frontmatter in `SKILL.md` if the fork should trigger differently.
- Keep trigger guidance in the frontmatter description; Codex reads the body only after the skill is selected.
- Keep the main workflow concise and place detailed domain guidance in `references/`.
- Update `agents/openai.yaml` when the skill name, purpose, or default prompt changes.
- Preserve imperative instructions and validate the package after material edits.

Avoid embedding project-specific secrets, credentials, private research, or proprietary assets in a public fork.

## Design philosophy

This skill treats AI as an accelerator for synthesis, generation, critique, and implementation—not as a substitute for product judgment. The user remains the author of the idea, direction, feeling, and final decisions.

Polished output is not treated as proof that a product concept is valid. The skill prioritizes comprehension, trust, usability, accessibility, continuity, and implementation quality before decorative refinement.
