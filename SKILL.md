---
name: long-doc-to-course
description: "Turn any long document (research report, market analysis, product doc, whitepaper) into a beautiful, interactive single-page HTML learning course. Use this skill when users mention 'help me learn this report', 'turn this doc into a course', 'summarize this interactively', 'this is too long, help me get the key points', '帮我学习这份报告', '把这篇长文变成课程', '快速帮我理解这个文档', '这篇太长了帮我抓重点', or 'make this document easier to understand'."
---

# Long-Doc-to-Course

Transform any long document into a stunning, interactive single-page HTML learning course. The output is a single self-contained HTML file that teaches the document's key insights through scroll-based modules, animated visualizations, embedded quizzes, and source-text-with-plain-language side-by-side translations.

## First-Run Welcome

When the skill is first triggered and the user hasn't specified a document yet:

> **I can turn any long document into an interactive learning course — master a 50-page report in 10 minutes.**
>
> Just point me at a document:
> - **A URL** — e.g., "帮我学习 https://example.com/report.pdf"
> - **A local file** — e.g., "把 ./report.md 变成课程"
> - **Paste the text** — just paste it directly into the chat
> - **The current file** — if you have a doc open, just say "帮我学这个"
>
> I'll read through the whole thing, extract the key arguments, data, and insights, then generate a beautiful interactive course with animated diagrams, source-text explanations, and quizzes that test real understanding. Works offline, no setup needed.

## Who This Is For

The target learner is a **busy professional or researcher** who needs to quickly absorb long-form content — research reports, market analyses, product documents, whitepapers, strategy memos, academic papers — without reading every word.

**Their situation:** They have a 30-page report sitting in their inbox. They need to understand it well enough to discuss it in a meeting tomorrow, make a decision based on it, or brief their team. They don't have time to read it cover to cover, but they can't afford to miss the key points.

**Their goals are practical:**
- **Grasp the core conclusions** in minutes, not hours
- **Understand the reasoning** behind each conclusion — not just "what" but "why" and "how confident"
- **Spot the limitations** — know what the report doesn't cover and where its arguments are weak
- **Be able to retell it** — confidently explain the key findings to others
- **Make decisions** — know enough to act on the report's recommendations

**Assume zero domain background.** Industry jargon (CAGR, TAM, PMF, NPS, EBITDA, etc.) needs plain-language tooltips. The tone should be like a smart colleague summarizing a report for you over coffee — clear, direct, opinionated where appropriate.

## Core Principle: Skim First, Deep-Dive on Demand

This skill inverts the traditional "read everything sequentially" approach. Instead:

1. **Start with the punchline** — show the core conclusions first, in big bold text
2. **Then show the evidence** — data, quotes, argument chains that support the conclusions
3. **Then show the cracks** — limitations, controversies, unanswered questions
4. **End with "so what"** — what this means for the reader, what to do next

Every module answers **"so what?"** before "how did they get there?" The reader's first question is always "why should I care?" — answer that immediately, then earn their attention for the details.

---

## The Process (5 Phases)

### Phase 0: Input Processing

Identify the input type and extract text:

1. **URL** → use web_fetch to retrieve content
2. **Local file path** (.md / .txt / .pdf) → use read_file
3. **Pasted long text** → use directly
4. **"Current file"** → read from current workspace

**Length check:** If the input is under 2,000 words, tell the user: "This is fairly short — want me to just give you a concise summary instead of a full course?" Only generate a full course for substantial documents.

**PDF handling:** If the input is a PDF, extract the text content first.

### Phase 1: Deep Analysis

This is where the real value is created. Read the entire document carefully and extract:

1. **Core conclusions** — the 1-3 main takeaways. What is this document really saying?
2. **Argument chains** — for each conclusion, trace: data → evidence → reasoning → conclusion
3. **Key data points** — the 5-8 most important numbers, each with context (comparisons, trends, benchmarks)
4. **Controversy & limitations** — where is the argument weakest? What does the author acknowledge as uncertain? What do critics say?
5. **Industry glossary** — terms that need plain-language tooltips
6. **Source gold** — the 5-10 most quote-worthy original paragraphs (for source↔plain-language blocks)
7. **So What** — what do these findings mean for the reader? What decisions does this inform?

**Do NOT:**
- Fabricate claims the document didn't make
- Over-simplify to the point of losing nuance (nuance is what separates understanding from memorization)
- Ignore the author's own caveats and limitations
- Present opinions as facts — always attribute: "the authors argue..." not "it is true that..."

### Phase 2: Course Design

Structure the course with this arc: **Overview → Deep-Dive Modules → Summary**

**Fixed structure (every course has these):**

| Position | Module | Purpose |
|----------|--------|---------|
| Opening | 🗺️ **Overview Tour** | "30-second version" + structure map + learning objectives |
| Body 1 | 💡 **Core Findings** | Top 3-5 findings with data support and source quotes |
| Body 2 | 🔬 **Deep Dive** | The 1-2 most important/controversial arguments, fully traced |
| Body 3 | ⚖️ **Different Voices** | Limitations, counter-arguments, open questions |
| Body 4 (optional) | 🛠️ **Application** | What this means for the reader's work/decisions |
| Closing | 🎯 **Knowledge Harvest** | One-page summary + retell exercise + radar chart + goal review |

Adapt body modules to the document's complexity. A straightforward product doc might need 3 body modules. A dense research report might need 5. Use judgment.

**Each body module should contain:**
- 3-5 screens (sub-sections)
- At least one source↔plain-language translation block
- **2-3 scenario quizzes** spread across the module (NOT bunched at the end — weave them into the content flow)
- One callout box with a key insight
- Reading time estimate badge

**Quiz density & placement rules:**
- **Minimum 2 quizzes per body module, 3 preferred.** Quizzes are the primary learning tool, not an afterthought.
- **Place quizzes immediately after the concept they test** — not at the module end. The pattern is: learn something → immediately test it in a real scenario → see feedback → learn next thing.
- **Every quiz must be a real-world scenario.** The reader should think "this could actually happen to me." Examples:
  - "你的老板让你基于这份报告做一个投资建议..." (decision scenario)
  - "竞争对手刚发布了类似产品，根据报告的市场分析..." (competitive scenario)
  - "你在给客户做汇报时，客户质疑了这个数据..." (presentation scenario)
  - "团队在讨论明年预算，有人引用了这份报告说..." (meeting scenario)
- **Use varied quiz types across the course** (see interactive-elements.md for all types):
  - Scenario decision quizzes (most common — "你会怎么做？")
  - Quick judgment checks (inline, lightweight — "这个结论可信度如何？")
  - Retell exercises (in Summary module — "你会怎么转述？")

**Mandatory interactive elements (every course must include ALL):**
- **Debate Animation** — at least one. Show different perspectives arguing
- **Argument Chain Diagram** — at least one. Static visual showing data → evidence → conclusion (NO step-by-step clicking — display the full chain at once)
- **Source ↔ Plain Language Blocks** — at least one per module
- **Scenario Quizzes** — 2-3 per body module, woven into content flow
- **Glossary Tooltips** — on every industry term, first use per module
- **Key Number Cards** — at least 3 across the course

**Do NOT present the curriculum for approval — just build it.** Design internally, then generate. If the user wants changes, they'll tell you after seeing the result.

### Phase 3: Progressive Build

**CRITICAL: Do NOT generate the entire HTML in one shot.** Use the pre-built shell template and fill it module by module.

**Step 3.0:** Read `assets/shell.html` from the skill directory. Copy it to the output location (same directory as the source document, or current workspace). This file contains ALL CSS, ALL JavaScript engine code, and placeholder markers for each module. You do NOT need to write any CSS or JS.

**Step 3.1:** Fill the Overview module placeholder (`<!-- PLACEHOLDER:OVERVIEW -->`). Use `replace_in_file` to insert the overview HTML. Then immediately open the file in the browser so the user can start reading.

**Step 3.2-3.N:** Fill each body module placeholder one at a time. After each module, briefly tell the user: "✅ [Module Name] ready. Building next..."

**Step 3.Final:** Fill the Summary module placeholder (`<!-- PLACEHOLDER:SUMMARY -->`).

**Rules for each module's HTML:**
- Use ONLY the CSS classes defined in shell.html — do not invent new classes or write inline styles
- Use the component patterns from `references/interactive-elements.md`
- Keep each module's HTML under 400 lines — if longer, split screens
- All text content must be in Chinese (zh-CN) unless the source document is in another language

### Phase 4: Delivery

After all modules are filled, the course is complete. Tell the user what was built and invite feedback. If they want to modify a specific module, regenerate ONLY that module's placeholder — do not rebuild the entire file.

---

## Content Philosophy

### Source Text is Sacred
The course's credibility comes from "this is what the original document says, not what AI made up." Every key claim must cite the source (page number, section, or paragraph). In source↔plain-language blocks, the left side is verbatim — never modified.

### Conclusions First, Process Second
Readers want "so what?" first. Every module leads with the conclusion (big, bold, unmissable), THEN unfolds the supporting evidence. This is the opposite of academic papers — because our reader isn't a peer reviewer, they're a decision-maker.

### Numbers Need Context
"Market size $12B" alone is meaningless. Always pair with context: "up 23% YoY," "roughly 3x Company X's revenue," "ranked #3 across all sectors." Make numbers feel tangible.

### Criticism is Respect
Don't present every conclusion as gospel truth. Mark "the authors argue..." not "it is true that..." Pointing out weak arguments isn't attacking the report — it's helping the reader make better judgments.

### Visual-First
Same as the original skill: **at least 50% visual per screen**, max 2-3 sentences per text block. Convert lists to cards, sequences to step-cards, arguments to debate animations.

### One Insight Per Screen
No cramming. Each screen teaches exactly one thing. If you need more space, add a screen.

### Metaphors for Difficult Concepts
When a concept is abstract, ground it with an everyday metaphor first. But NEVER reuse the same metaphor across modules, and avoid clichéd ones.

---

## Design Identity

Read `references/design-system.md` for the full token system. The non-negotiable principles:

- **Warm palette**: Off-white backgrounds (aged paper feel), warm grays, NO cold whites
- **Bold accent**: Vermillion (#D94F30) default — or adapt to document's domain
- **Distinctive typography**: Bricolage Grotesque for headings, DM Sans for body, JetBrains Mono for quoted text
- **Generous whitespace**: Modules breathe
- **Alternating backgrounds**: Even/odd modules alternate warm tones
- **Reading time badges**: Every module header shows estimated reading time

---

## Gotchas — Common Failure Points

### Tooltip Clipping
Source↔plain-language blocks use `overflow: hidden`. Tooltips must use `position: fixed` and be appended to `document.body`. Calculate position from `getBoundingClientRect()`. This is the #1 bug.

### Generating Too Much at Once
Do NOT try to write the entire HTML in one pass. Use the shell.html + replace_in_file approach. Each module should be a separate replace_in_file call.

### Losing Nuance
The most common content failure: flattening a nuanced argument into a bumper sticker. If the report says "growth is likely but depends on regulatory approval," don't simplify to "growth is coming." Preserve the conditions and caveats.

### Over-Quoting
The source↔plain-language blocks should feature carefully chosen 3-8 line excerpts, not entire pages. Pick the passages that are most dense with insight.

### Memory-Testing Quizzes
Never quiz "what percentage did the report cite?" Every quiz must be a scenario: put the reader in a real situation (meeting, decision, presentation, negotiation) and ask them to apply the report's insights. If a quiz question doesn't start with a scenario setup, rewrite it until it does.

### Too Few Quizzes
A module with only 1 quiz at the end feels like an exam appendix. Weave 2-3 short scenario quizzes throughout the module, placed right after the concept they test. The rhythm should be: insight → scenario quiz → insight → scenario quiz. This keeps the reader active, not passive.

### Missing the "So What"
Every module must connect back to "why does this matter to me?" If a finding doesn't have practical implications, either find the implication or cut the finding.

### Scroll-Snap Mandatory
Always use `scroll-snap-type: y proximity`, NOT `mandatory`.

---

## Reference Files

- **`references/design-system.md`** — CSS tokens, colors, typography, spacing, animations. Read before writing any HTML.
- **`references/interactive-elements.md`** — Implementation patterns for every interactive element. Read before building any module.
- **`assets/shell.html`** — Pre-built course skeleton with all CSS, JS engine, and module placeholders. Copy this file first, then fill placeholders.
