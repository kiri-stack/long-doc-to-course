# Interactive Elements Reference

Implementation patterns for every interactive element in long-doc-to-course. These patterns are pre-built into `assets/shell.html` — you only need to provide the correct HTML structure and CSS classes. The JS engine handles all interactivity automatically.

## Table of Contents
1. [Source ↔ Plain Language Blocks](#source--plain-language-blocks)
2. [Key Number Cards](#key-number-cards)
3. [Multiple-Choice Quizzes](#multiple-choice-quizzes)
4. [Debate Animation](#debate-animation)
5. [Argument Chain Animation](#argument-chain-animation)
6. [Glossary Tooltips](#glossary-tooltips)
7. [Callout Boxes](#callout-boxes)
8. [Finding Cards](#finding-cards)
9. [Step Cards](#step-cards)
10. [Document Structure Map](#document-structure-map)
11. [One-Page Summary Card](#one-page-summary-card)
12. [Retell Exercise](#retell-exercise)
13. [Learning Objectives Checklist](#learning-objectives-checklist)
14. [Reading Time Badge](#reading-time-badge)

---

## Source ↔ Plain Language Blocks

The most important teaching element. Shows a verbatim quote from the source document on the left and a plain-language interpretation on the right.

**HTML:**
```html
<div class="translation-block animate-in">
  <div class="translation-code">
    <span class="translation-label">原文</span>
    <pre>从2023年至2026年，该市场的复合年增长率（CAGR）达到34.7%，
远超此前分析师预期的22-25%区间。主要驱动因素包括
企业级客户的加速采购周期和中小企业市场的渗透率提升。</pre>
    <span class="source-ref">— 原文第12页，第3段</span>
  </div>
  <div class="translation-english">
    <span class="translation-label">简明解读</span>
    <div class="translation-lines">
      <p class="tl">📈 这个市场过去三年每年增长约35%，比专家们之前预测的快了一大截。</p>
      <p class="tl">🏢 增长的两个引擎：大公司买得更快了 + 小公司开始买了。</p>
    </div>
  </div>
</div>
```

**Rules:**
- Left side: verbatim source text, NEVER modified. Include page/section reference.
- Right side: 1-2 sentence plain-language interpretation per key point
- Use emoji sparingly to add visual anchors to interpretations
- Highlight the "so what" not just the "what" — e.g., "比专家预测的快了一大截" not just "增长率34.7%"

---

## Key Number Cards

For highlighting the most important data points from the document. Use 3-5 across the course, concentrated in the Overview and Core Findings modules.

**HTML:**
```html
<div class="key-numbers animate-in">
  <div class="key-number-card">
    <span class="key-number-value">47%</span>
    <span class="key-number-label">市场渗透率</span>
    <span class="key-number-context">较去年 +12pp</span>
    <span class="key-number-source">原文 P.23</span>
  </div>
  <div class="key-number-card">
    <span class="key-number-value">$12B</span>
    <span class="key-number-label">预计市场规模</span>
    <span class="key-number-context">2026年预测值</span>
    <span class="key-number-source">原文 P.8</span>
  </div>
  <div class="key-number-card">
    <span class="key-number-value">3.2亿</span>
    <span class="key-number-label">月活用户</span>
    <span class="key-number-context">同比增长 68%</span>
    <span class="key-number-source">原文 P.15</span>
  </div>
</div>
```

**Rules:**
- Value: large, bold, accent color — the eye-catcher
- Label: what this number measures
- Context: comparison that makes it meaningful (YoY change, benchmark, ranking)
- Source: page/section reference for credibility

---

## Multiple-Choice Quizzes (Scenario-Based)

The primary learning tool. Every quiz question must place the reader in a **real-world scenario** — a meeting, a decision, a presentation, a negotiation — and ask them to apply the report's insights.

**Density:** 2-3 per body module, placed immediately after the concept they test. NOT bunched at the end.

### Type A: Decision Scenario (most common)

```html
<div class="quiz-container" id="quiz-m1-a">
  <div class="quiz-question-block" data-correct="option-b">
    <div class="quiz-scenario">
      <span class="quiz-scenario-label">🏢 会议场景</span>
      你的公司正在考虑进入这个市场。CEO 问你："报告里的数据支持我们现在进入吗？"
      基于报告中34.7%的增长率但也提到了监管不确定性，你会怎么回答？
    </div>
    <h3 class="quiz-question">你的建议是？</h3>
    <div class="quiz-options">
      <button class="quiz-option" data-value="option-a" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"数据很好，建议全力投入"</span>
      </button>
      <button class="quiz-option" data-value="option-b" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"增长确实快，但有监管风险，建议先从细分市场验证"</span>
      </button>
      <button class="quiz-option" data-value="option-c" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"风险太大，建议观望"</span>
      </button>
    </div>
    <div class="quiz-feedback"
      data-correct-text="<strong>很好！</strong>这正是报告数据支持的判断——增长趋势明确（P.12），但监管风险不可忽略（P.31）。细分市场切入是风险收益比最优的表达方式。"
      data-incorrect-text="<strong>再想想。</strong>报告同时给出了增长数据（34.7% CAGR）和风险提示（监管不确定性）。单纯看多或看空都忽略了报告的完整画面。最准确的回答需要同时体现机会和风险。">
    </div>
  </div>
</div>
<button class="quiz-check-btn" onclick="checkQuiz('quiz-m1-a')">检查答案</button>
<button class="quiz-reset-btn" onclick="resetQuiz('quiz-m1-a')">重试</button>
```

### Type B: Quick Judgment Check (lightweight inline quiz)

A lighter-weight quiz for maintaining engagement rhythm. 1 question, immediate feedback, embedded in content flow.

```html
<div class="quiz-container quiz-inline" id="quiz-m1-inline">
  <div class="quiz-question-block" data-correct="option-b">
    <h3 class="quiz-question">⚡ 快速判断：报告称"市场将在2027年达到$20B"。这个预测的可信度如何？</h3>
    <div class="quiz-options">
      <button class="quiz-option" data-value="option-a" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>很可信——有历史数据支撑</span>
      </button>
      <button class="quiz-option" data-value="option-b" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>有条件地可信——依赖政策稳定假设</span>
      </button>
      <button class="quiz-option" data-value="option-c" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>不可信——纯属推测</span>
      </button>
    </div>
    <div class="quiz-feedback"
      data-correct-text="<strong>准确！</strong>报告的预测模型在P.29有说明，其核心假设是政策环境不变。这让预测'有条件地可信'——如果假设成立则合理，否则需要大幅修正。读报告时永远要看预测背后的假设。"
      data-incorrect-text="<strong>差一点。</strong>关键在于看预测背后的假设条件。报告P.29说明了这个预测依赖政策稳定假设——所以既不是'很可信'也不是'不可信'，而是'有条件地可信'。">
    </div>
  </div>
</div>
<button class="quiz-check-btn" onclick="checkQuiz('quiz-m1-inline')">检查</button>
<button class="quiz-reset-btn" onclick="resetQuiz('quiz-m1-inline')">重试</button>
```

### Type C: Presentation/Retell Scenario

```html
<div class="quiz-container" id="quiz-m2-present">
  <div class="quiz-question-block" data-correct="option-b">
    <div class="quiz-scenario">
      <span class="quiz-scenario-label">🎤 汇报场景</span>
      你在给客户做季度汇报，客户问："我看了你们引用的那份报告，
      但我觉得35%的增长率不可持续，你怎么看？"
    </div>
    <h3 class="quiz-question">以下哪个回应最专业？</h3>
    <div class="quiz-options">
      <button class="quiz-option" data-value="option-a" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"报告是权威机构出的，数据应该没问题"</span>
      </button>
      <button class="quiz-option" data-value="option-b" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"您说得有道理，报告自己也提到了增速依赖几个关键假设。我们可以看看如果增速降到20%的情况..."</span>
      </button>
      <button class="quiz-option" data-value="option-c" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>"那我们换一份更乐观的报告作为依据"</span>
      </button>
    </div>
    <div class="quiz-feedback"
      data-correct-text="<strong>专业！</strong>承认局限性反而增强你的可信度。报告确实在P.31提到了假设条件，主动提出敏感性分析（降到20%会怎样）说明你真正理解了报告，而不是盲目引用。"
      data-incorrect-text="<strong>再想想。</strong>专业的回应不是'保卫报告'也不是'逃避质疑'，而是展示你对报告的深度理解——包括它的局限性。主动承认假设条件 + 提出替代情景分析，才是最有说服力的回应。">
    </div>
  </div>
</div>
<button class="quiz-check-btn" onclick="checkQuiz('quiz-m2-present')">检查答案</button>
<button class="quiz-reset-btn" onclick="resetQuiz('quiz-m2-present')">重试</button>
```

### Scenario types to rotate across a course:

| 场景类型 | 场景标签 | 示例开头 |
|----------|----------|----------|
| 决策 | 🏢 会议场景 | "CEO问你这份报告是否支持..." |
| 汇报 | 🎤 汇报场景 | "你在给客户/领导汇报时..." |
| 质疑 | 🤔 质疑场景 | "同事/客户质疑了报告中的某个结论..." |
| 竞争 | ⚔️ 竞品场景 | "竞争对手刚做了X，根据报告..." |
| 预算 | 💰 预算场景 | "团队在讨论明年预算分配..." |
| 谈判 | 🤝 谈判场景 | "你在和合作方谈条件，对方引用了..." |
| 判断 | ⚡ 快速判断 | "这个数据/结论的可信度如何？" |

**What to quiz (in order of value):**
1. **Decision scenarios** — "Based on the report, what would you recommend?"
2. **Presentation/defense scenarios** — "How would you respond when someone challenges this?"
3. **Quick judgment checks** — "How credible is this specific claim?"
4. **Implication reasoning** — "If finding X is true, what should you do about Y?"

**What NOT to quiz:**
- Specific numbers ("What was the CAGR?")
- Page references ("Which chapter discussed X?")
- Definitions ("What does TAM stand for?") — that's what tooltips are for

---

## Debate Animation

Replaces the original "group chat." Shows different perspectives discussing a controversial finding. Messages appear one by one with typing indicators.

**HTML:**
```html
<div class="chat-window" id="chat-debate-1">
  <div class="chat-header">⚖️ 观点交锋：市场增长能否持续？</div>
  <div class="chat-messages" id="chat-debate-1-messages">
    <div class="chat-message" data-msg="0" data-sender="optimist" style="display:none">
      <div class="chat-avatar" style="background: var(--color-actor-5)">📈</div>
      <div class="chat-bubble">
        <span class="chat-sender" style="color: var(--color-actor-5)">乐观方</span>
        <p>报告数据很清楚：34.7% 的 CAGR 远超预期，而且驱动因素是结构性的。</p>
      </div>
    </div>
    <div class="chat-message" data-msg="1" data-sender="skeptic" style="display:none">
      <div class="chat-avatar" style="background: var(--color-actor-1)">🤔</div>
      <div class="chat-bubble">
        <span class="chat-sender" style="color: var(--color-actor-1)">质疑方</span>
        <p>但报告自己在第31页承认，监管政策变化可能显著影响增速。这不是小风险。</p>
      </div>
    </div>
    <div class="chat-message" data-msg="2" data-sender="data" style="display:none">
      <div class="chat-avatar" style="background: var(--color-actor-2)">📊</div>
      <div class="chat-bubble">
        <span class="chat-sender" style="color: var(--color-actor-2)">数据裁判</span>
        <p>客观来看：历史数据支持增长趋势，但报告的预测模型假设了政策稳定。如果这个假设不成立，实际增速可能回落到 18-22%。</p>
      </div>
    </div>
  </div>
  <div class="chat-typing" id="chat-debate-1-typing" style="display:none">
    <div class="chat-avatar" id="chat-debate-1-typing-avatar">?</div>
    <div class="chat-typing-dots"><span class="typing-dot"></span><span class="typing-dot"></span><span class="typing-dot"></span></div>
  </div>
  <div class="chat-controls">
    <button onclick="playChatNext('debate-1')">下一条</button>
    <button onclick="playChatAll('debate-1')">自动播放</button>
    <button onclick="resetChat('debate-1')">重播</button>
    <span class="chat-progress" id="chat-debate-1-progress">0 / 3 条消息</span>
  </div>
</div>
```

**Three standard roles:**
- 📈 **乐观方** (color-actor-5, green) — argues for the report's positive conclusions
- 🤔 **质疑方** (color-actor-1, vermillion) — challenges with counter-evidence or limitations
- 📊 **数据裁判** (color-actor-2, teal) — provides objective context, reconciles both sides

---

## Argument Chain Diagram (Static — No Clicking Required)

A visual diagram showing how a conclusion is derived from data. Displays the full chain at once — the reader sees the complete picture without needing to click anything. This is the "so how did they get there?" element.

**Design principle:** The reader should glance at it and immediately understand the logic flow. Like a well-designed infographic — no interaction needed, the visual structure tells the story.

### Style A: Vertical Chain (default — for linear reasoning)

```html
<div class="argument-chain animate-in">
  <div class="chain-title">🔗 论证链：为什么报告认为增长将持续？</div>

  <div class="chain-level chain-data">
    <div class="chain-label">📊 数据基础</div>
    <div class="chain-items">
      <div class="chain-item">2023-2025年 CAGR 34.7%</div>
      <div class="chain-item">中小企业渗透率 12% → 31%</div>
      <div class="chain-item">企业采购周期缩短40%</div>
    </div>
  </div>

  <div class="chain-arrow">↓ 说明了</div>

  <div class="chain-level chain-evidence">
    <div class="chain-label">🔍 关键推理</div>
    <div class="chain-items">
      <div class="chain-item">增长驱动力从大企业扩展到中小企业 = 市场进入主流期</div>
      <div class="chain-item">采购周期缩短 = 产品价值被快速验证</div>
    </div>
  </div>

  <div class="chain-arrow">↓ 因此得出</div>

  <div class="chain-level chain-conclusion">
    <div class="chain-label">💡 核心结论</div>
    <div class="chain-items">
      <div class="chain-item"><strong>市场已过拐点，增长具有结构性基础</strong></div>
    </div>
  </div>

  <div class="chain-caveat">
    <span>⚠️ 前提条件：</span>上述推理假设监管政策保持稳定（报告 P.31）
  </div>
</div>
```

### Style B: Side-by-Side Comparison (for competing arguments)

```html
<div class="argument-compare animate-in">
  <div class="chain-title">⚖️ 两种解读：增长是否可持续？</div>
  <div class="compare-columns">
    <div class="compare-col compare-yes">
      <div class="compare-header" style="background: var(--color-success); color: white;">
        📈 支持增长持续
      </div>
      <ul>
        <li>CAGR 34.7%，远超预期</li>
        <li>中小企业渗透率快速提升</li>
        <li>采购周期缩短表明价值认可</li>
      </ul>
      <div class="compare-source">报告 P.12-18</div>
    </div>
    <div class="compare-col compare-no">
      <div class="compare-header" style="background: var(--color-error); color: white;">
        📉 质疑可持续性
      </div>
      <ul>
        <li>监管政策变化可能影响增速</li>
        <li>基数效应：高增长率难以维持</li>
        <li>竞争加剧压缩利润空间</li>
      </ul>
      <div class="compare-source">报告 P.28-33</div>
    </div>
  </div>
</div>
```

### Style C: Timeline Flow (for temporal/process arguments)

```html
<div class="argument-timeline animate-in">
  <div class="chain-title">📅 市场演进路径</div>
  <div class="timeline-flow">
    <div class="timeline-node">
      <div class="timeline-dot" style="background: var(--color-actor-2)"></div>
      <div class="timeline-content">
        <strong>2022-2023 起步期</strong>
        <p>大企业试水，渗透率 &lt;15%</p>
      </div>
    </div>
    <div class="timeline-connector"></div>
    <div class="timeline-node">
      <div class="timeline-dot" style="background: var(--color-actor-4)"></div>
      <div class="timeline-content">
        <strong>2024-2025 爆发期</strong>
        <p>中小企业涌入，CAGR 34.7%</p>
      </div>
    </div>
    <div class="timeline-connector"></div>
    <div class="timeline-node">
      <div class="timeline-dot" style="background: var(--color-accent)"></div>
      <div class="timeline-content">
        <strong>2026+ 预测</strong>
        <p>$20B 市场规模（前提：政策稳定）</p>
      </div>
    </div>
  </div>
</div>
```

**Rules:**
- Always show the FULL chain at once — no step-by-step clicking needed
- Use clear visual hierarchy: data (blue) → reasoning (purple) → conclusion (red/accent)
- Always include a caveat/assumption note at the bottom when applicable
- Pick the style that best fits the argument's shape: linear → Style A, competing → Style B, temporal → Style C

---

## Glossary Tooltips

Same as original skill, but for **industry/domain terms** instead of CS terms.

**HTML:**
```html
<p>该市场的
  <span class="term" data-definition="CAGR（复合年增长率）是衡量一段时间内平均年增长速度的指标。如果你投入100元，3年后变成200元，CAGR就是约26%。它比简单平均更准确，因为考虑了'利滚利'效应。">CAGR</span>
  达到 34.7%。
</p>
```

**Be aggressive with tooltips.** Domain-specific terms that need tooltips include:
- Financial: CAGR, EBITDA, P/E ratio, ARR, MRR, LTV, CAC, ROI, IRR
- Market: TAM, SAM, SOM, market penetration, market share, ARPU
- Product: PMF, NPS, DAU/MAU, retention rate, churn rate, conversion rate
- Strategy: moat, flywheel, network effect, platform economy, first-mover advantage
- Any acronym or abbreviation used in the source document

---

## Callout Boxes

Three variants for different types of information:

**Insight (key takeaway):**
```html
<div class="callout callout-accent">
  <div class="callout-icon">💡</div>
  <div class="callout-content">
    <strong class="callout-title">关键洞察</strong>
    <p>这个发现的真正含义是：市场增长的驱动力正在从大企业转向中小企业——这意味着竞争格局即将重塑。</p>
  </div>
</div>
```

**Author's View (attributed opinion):**
```html
<div class="callout callout-info">
  <div class="callout-icon">👤</div>
  <div class="callout-content">
    <strong class="callout-title">作者观点</strong>
    <p>报告作者认为这一趋势将在未来2-3年内加速。注意：这是预测，不是已证实的事实。</p>
  </div>
</div>
```

**Limitation / Caveat:**
```html
<div class="callout callout-warning">
  <div class="callout-icon">⚠️</div>
  <div class="callout-content">
    <strong class="callout-title">需要注意</strong>
    <p>这个结论基于2025年之前的数据。报告自己在附录中承认，如果监管环境变化，增速可能显著放缓。</p>
  </div>
</div>
```

---

## Finding Cards

Grid of cards for presenting key findings. Each card = one finding + one supporting data point.

```html
<div class="pattern-cards stagger-children">
  <div class="pattern-card animate-in" style="border-top: 3px solid var(--color-actor-1)">
    <div class="pattern-icon" style="background: var(--color-actor-1)">📈</div>
    <h4 class="pattern-title">发现一：增长拐点已到</h4>
    <p class="pattern-desc">CAGR 34.7% 远超预期。中小企业渗透率从12%跃升至31%。</p>
  </div>
  <!-- more cards -->
</div>
```

---

## Step Cards

For sequences, timelines, or numbered processes mentioned in the document.

```html
<div class="step-cards">
  <div class="step-card animate-in">
    <div class="step-num">1</div>
    <div class="step-body">
      <strong>第一阶段：市场教育期（2022-2023）</strong>
      <p>早期采用者以大企业为主，渗透率缓慢增长至15%</p>
    </div>
  </div>
  <!-- more steps -->
</div>
```

---

## Document Structure Map

For the Overview module. An interactive map showing the document's structure with clickable nodes.

```html
<div class="doc-map animate-in">
  <div class="doc-map-title">📑 文档结构地图</div>
  <div class="doc-map-nodes">
    <div class="doc-map-node" data-module="module-1" onclick="scrollToModule('module-1')">
      <div class="doc-map-node-icon" style="background: var(--color-actor-1)">💡</div>
      <div class="doc-map-node-info">
        <strong>核心发现</strong>
        <p>3个关键结论及数据支撑</p>
      </div>
      <div class="doc-map-node-status" id="map-status-module-1">⏳</div>
    </div>
    <!-- more nodes -->
  </div>
</div>
```

The engine automatically updates node status icons (⏳→✅) as modules are scrolled through.

---

## One-Page Summary Card

For the Summary module. A beautifully designed card that can be screenshot or copied.

```html
<div class="summary-card animate-in">
  <div class="summary-card-header">
    <h3>📋 一页纸总结</h3>
    <div class="summary-meta">
      <span>📰 来源：报告标题</span>
      <span>📅 日期：2026.03</span>
    </div>
  </div>
  <div class="summary-section">
    <h4>💡 核心结论</h4>
    <p>1-3 sentences with the main takeaway</p>
  </div>
  <div class="summary-section">
    <h4>📊 关键数据</h4>
    <ul><li>Data point 1</li><li>Data point 2</li><li>Data point 3</li></ul>
  </div>
  <div class="summary-section">
    <h4>⚠️ 需要注意</h4>
    <p>Key caveats and limitations</p>
  </div>
  <div class="summary-section">
    <h4>🎯 So What</h4>
    <p>What this means for you / what to do next</p>
  </div>
  <div class="summary-actions">
    <button onclick="copySummary()">📋 复制文本</button>
  </div>
</div>
```

---

## Retell Exercise

A special quiz format for the Summary module. Tests whether the learner can accurately retell the report.

```html
<div class="retell-exercise animate-in">
  <div class="retell-scenario">
    <span class="retell-icon">🛗</span>
    <p><strong>电梯测试：</strong>你的老板在电梯里问你"那份报告讲了什么？"你只有30秒。</p>
  </div>
  <div class="quiz-container" id="quiz-retell">
    <div class="quiz-question-block" data-correct="option-b">
      <h3 class="quiz-question">以下哪个回答最准确？</h3>
      <div class="quiz-options">
        <button class="quiz-option" data-value="option-a" onclick="selectOption(this)">
          <div class="quiz-option-radio"></div>
          <span>Option A — too vague</span>
        </button>
        <button class="quiz-option" data-value="option-b" onclick="selectOption(this)">
          <div class="quiz-option-radio"></div>
          <span>Option B — accurate and concise</span>
        </button>
        <button class="quiz-option" data-value="option-c" onclick="selectOption(this)">
          <div class="quiz-option-radio"></div>
          <span>Option C — describes format not content</span>
        </button>
      </div>
      <div class="quiz-feedback" data-correct-text="..." data-incorrect-text="..."></div>
    </div>
  </div>
  <button class="quiz-check-btn" onclick="checkQuiz('quiz-retell')">检查答案</button>
  <button class="quiz-reset-btn" onclick="resetQuiz('quiz-retell')">重试</button>
</div>
```

---

## Learning Objectives Checklist

For the Overview module (initial state) and Summary module (completion state).

```html
<div class="objectives-checklist animate-in">
  <h3>🎯 学完这个课程你将能够：</h3>
  <div class="objective-item" data-module="module-1">
    <span class="objective-check" id="obj-check-1">☐</span>
    <span>说出这份报告的3个核心结论及其数据支撑</span>
  </div>
  <div class="objective-item" data-module="module-2">
    <span class="objective-check" id="obj-check-2">☐</span>
    <span>解释最关键的结论是如何从数据推导出来的</span>
  </div>
  <div class="objective-item" data-module="module-3">
    <span class="objective-check" id="obj-check-3">☐</span>
    <span>识别报告的局限性和需要谨慎对待的结论</span>
  </div>
  <div class="objective-item" data-module="module-summary">
    <span class="objective-check" id="obj-check-4">☐</span>
    <span>向同事用30秒准确转述报告要点</span>
  </div>
</div>
```

The engine auto-updates ☐→✅ when the corresponding module is scrolled past.

---

## Reading Time Badge

Place in every module header.

```html
<div class="reading-time-badge">
  <span>⏱️ 约3分钟</span>
</div>
```
