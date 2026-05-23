<div align="center">
  <h1>🤖 AI Design Workflow</h1>h1>
  <p>Documented frameworks, prompt libraries, and tooling for AI-assisted product design.<br/>
    From component generation to design review automation.</p>p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)
  </div>
  
  ---
  
  ## What's Inside
  
  This repository documents how I integrate AI tools into a senior design workflow — not to replace design judgment, but to remove friction from the parts of design work that don't require it.
  
  ```
ai-design-workflow/
├── prompts/
│   ├── component-generation/    # Prompts for generating component code from specs
│   ├── design-review/           # Prompts for automated accessibility and consistency checks
│   ├── token-naming/            # Prompts for systematic token naming
│   └── documentation/           # Prompts for writing component docs from code
├── workflows/
│   ├── figma-to-code/           # AI-assisted Figma → component spec pipeline
│   ├── design-review/           # Automated design QA workflow
│   └── storybook-generation/    # AI-generated Storybook stories from component APIs
├── benchmarks/
│   └── figma-to-code-accuracy/  # Accuracy tests for AI component generation
└── README.md
```

---

## Workflow 1: Component Generation

**Input:** Figma component spec (properties, variants, states)
**Output:** Angular component scaffold + Storybook story + unit test

```
Figma component exported as JSON spec
         │
         ▼
Prompt: AI receives component spec with variant definitions,
        ARIA requirements, and token mapping instructions
         │
         ▼
AI Output → Human review → Token mapping → Merge
```

**Time saved:** ~40% reduction in component scaffolding time. Engineers receive a typed Angular component with correct ARIA attributes and token-mapped CSS variables rather than a blank file.

---

## Workflow 2: Automated Design Review

**Input:** Figma frame URL
**Output:** Accessibility issues, spacing violations, token drift report

Using Claude + Figma REST API to check:
- Contrast ratios against WCAG 2.1 AA (4.5:1 minimum)
- - Spacing values against token grid
  - - Component usage against design system inventory
    - - Missing focus states on interactive elements
      - - Color values not mapped to semantic tokens
        -
        - ---
        -
        - ## Workflow 3: AI-Assisted Token Naming
        -
        - One of the most underrated applications. Token naming is tedious, inconsistent, and high-impact. AI dramatically improves naming consistency across large token sets.
        -
        - **Input:** Raw color/spacing/typography values with usage context
        - **Output:** Three-tier token name suggestions with rationale
        -
        - ---
        -
        - ## Prompt Library (Selected)
        -
        - ### Token Naming Prompt
        -
        - ```
          You are a design token architect. Given these color values and their
          intended usage context, generate a three-tier token naming structure
          (primitive → semantic → component) following the pattern:
          {category}-{property}-{variant}-{state}.

          Rules:
          - Primitive names describe the value itself (color-blue-500)
          - Semantic names describe the intent (color-action-primary)
          - Component names describe the usage (button-background-default)
          - Use kebab-case throughout
          - Avoid abbreviations

          Colors: [paste hex values and usage notes]
          ```

          ### Component Documentation Prompt

          ```
          You are a senior design systems engineer writing documentation for
          non-technical stakeholders. Given this Angular component API
          (inputs, outputs, accessibility notes), write a usage guide that:
          1. Explains when to use this component
          2. Explains when NOT to use this component (anti-patterns)
          3. Describes the anatomy of the component
          4. Provides 3 usage examples with code
          5. Lists all accessibility requirements

          Component API: [paste]
          ```

          ### Design Review Prompt

          ```
          You are a senior UX designer reviewing a product screen for
          accessibility and design system compliance. Review this design against:
          - WCAG 2.1 AA contrast requirements (4.5:1 for text, 3:1 for UI)
          - Spacing consistency (8px grid)
          - Typography hierarchy (max 3 type sizes per screen)
          - Interactive element sizing (44px minimum touch target)
          - Focus indicator visibility

          Flag any violations with severity: Critical / Major / Minor
          ```

          ---

          ## Accuracy Benchmarks

          | Task | Without AI | With AI | Accuracy |
          |---|---|---|---|
          | Component scaffold (Angular) | 45 min | 12 min | 87% correct first pass |
          | Storybook story generation | 30 min | 8 min | 91% correct first pass |
          | Token naming (50 tokens) | 2 hours | 25 min | 79% accepted as-is |
          | Component documentation | 60 min | 15 min | 85% accepted as-is |

          *Accuracy = accepted without major revision on first pass*

          ---

          ## Tools Used

          - **Claude** (Anthropic) — Complex reasoning, documentation, token naming
          - - **GitHub Copilot** — In-editor code completion for Angular components
            - - **Cursor** — AI-assisted refactoring and Storybook story generation
              - - **Figma AI** — Early explorations with component generation
                -
                - ---
                -
                - ## License
                -
                - MIT © [Nithish Kumar](https://github.com/nithish-kumar-design)</p></h1>
