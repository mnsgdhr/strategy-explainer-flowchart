---
name: strategy-explainer-flowchart
description: Convert quantitative trading strategy code into a human-readable HTML strategy explanation chart. Use when the user provides strategy code and asks for an explanation, flowchart, strategy diagram, parameter map, tuning guide, or specifically says not to explain by code/functions but by strategy logic. Outputs a self-contained HTML file organized by trading logic, with every important parameter, threshold, score, position rule, and tuning impact.
---

# Strategy Explainer Flowchart

## Goal

Turn trading strategy code into a strategy research style HTML explanation that a non-programmer can understand and a strategy owner can use for parameter tuning.

The output must explain what the strategy does, not what each function does.

## Required Workflow

1. Read the strategy code and infer the actual trading process.
2. Identify the strategy type: market timing, stock selection, scoring, risk control, position sizing, rebalance schedule, and logging/review.
3. Extract all tunable parameters and embedded thresholds, including:
   - stock pool, universe, benchmark, index, industry, factor, or asset scope
   - moving-average periods, lookback windows, RSI/MACD/volume/factor periods
   - buy scores, sell scores, rank cutoffs, score weights, bonus points, penalties
   - stop loss, take profit, drawdown limits, minimum holding days
   - max holdings, single-position limits, base position size, cash allocation rules
   - market-state rules, bull/bear filters, forbidden-buy conditions
   - scheduling and rebalance timing
4. Reorganize the explanation by strategy decision order, not by code order:
   - market environment judgment
   - candidate filtering
   - scoring/ranking rules
   - sell rules
   - buy rules
   - position sizing
   - record/review behavior
5. For every meaningful parameter, state:
   - current value
   - what it controls
   - what happens if increased/tightened
   - what happens if decreased/loosened
6. Create a self-contained `.html` file in the user's workspace unless they request another format.

## HTML Content Standard

Include these sections whenever the strategy contains the corresponding logic:

- `What this strategy does`: one plain-language sentence describing the strategy. Translate the heading into the user's language.
- `Global parameter overview`: universe, holding cap, risk limits, position limits, rebalance cadence. Translate the heading into the user's language.
- `Step 1: Market environment`: index/factor used, thresholds, bull/bear or risk-on/risk-off behavior. Translate the heading into the user's language.
- `Step 2: Candidate filtering/scoring`: every score item, period, threshold, point value, weight, and rank cutoff. Translate the heading into the user's language.
- `Step 3: Sell rules`: stop loss, take profit, minimum hold, score deterioration, trend break, forced exit. Translate the heading into the user's language.
- `Step 4: Buy rules`: when buying is allowed, blocked, or delayed; how candidates become orders. Translate the heading into the user's language.
- `Step 5: Position sizing`: base allocation, score-weighted allocation, caps, cash rules, strong-signal tilt. Translate the heading into the user's language.
- `Parameter tuning guide`: how to make the strategy more conservative or aggressive. Translate the heading into the user's language.
- `One-sentence summary`: strategy style and risk posture. Translate the heading into the user's language.

If a strategy lacks one of these areas, keep the section but mark it as "not present in this strategy" and explain the practical consequence.

## Presentation Rules

- Use the user's language for the HTML and final response.
- Do not explain by function name, class name, or code block structure.
- Do not use code snippets as the main content.
- Do not produce only a rough summary.
- Do not omit thresholds, score values, periods, position sizes, or holding limits.
- Do not bind the output to a specific platform such as JoinQuant, Backtrader, Zipline, or Pine Script; infer the strategy behavior from the code.
- Prefer concise list items and parameter cards over long prose.
- Highlight contradictions or important strategy consequences. Example: a strategy may compute bear-market buy candidates but later block all bear-market buys.

## HTML Design Rules

- Output must be a single self-contained HTML file with inline CSS.
- Do not depend on external CDNs, remote fonts, JavaScript frameworks, or images.
- Use a "strategy report + flowchart" feel: structured, readable, parameter-focused.
- Use cards or panels to group decisions and parameters.
- Make desktop and mobile layouts readable with responsive CSS.
- Make key parameters visually easy to scan.
- Avoid decorative design that hides the parameter logic.

## UI Style Lock

Preserve the visual style of `assets/strategy_explanation_template.html`. Treat it as the canonical UI, not as loose inspiration.

Required visual characteristics:

- Use a warm research-report palette: light paper background, off-white panels, muted brown text, amber/brown accent, green for constructive/risk-on, red for risk/risk-off, gold for focus, blue for data.
- Keep the page structure: centered `.wrap`, top `.hero`, repeated `.section` blocks, `.step` blocks with `.step-head` and `.step-body`, parameter cards inside `.overview`, `.grid-2`, and `.grid-3`.
- Keep rounded report panels: hero/section radius around `26px`, step radius around `24px`, cards around `18px` to `20px`.
- Keep soft shadows and subtle gradients; do not switch to flat tables, dashboard chrome, dark mode, neon, glassmorphism-heavy, marketing hero, or code-documentation styling.
- Keep typography close to the template: Segoe UI / PingFang SC / Microsoft YaHei stack, `32px` hero title, `24px` section title, compact `14px` to `16px` list text.
- Keep the tag chips below the hero summary and use them for strategy dimensions such as market filter, stock scoring, sell rules, and position sizing.
- Keep color-coded cards: `.bull`, `.bear`, `.focus`, and `.data` must be used to separate market/risk states and parameter categories.
- Keep responsive behavior: four-column overview on desktop, two/three-column grids where appropriate, single-column layout below about `980px`.
- Do not add external images, icons, charts, animations, or JavaScript unless the user explicitly asks for them.

Use `assets/strategy_explanation_template.html` as the exact structure and styling baseline. Replace all placeholder strategy content with the actual strategy's logic and parameters, but keep the UI system intact.

## Acceptance Checklist

Before finalizing, verify that:

- The HTML file opens without a server.
- The explanation follows strategy logic rather than code structure.
- All major parameters and embedded thresholds are present.
- Each important parameter has a tuning effect.
- The output helps the user decide which parameters to modify later.
- The final response links to the generated HTML file and briefly states what was produced.
