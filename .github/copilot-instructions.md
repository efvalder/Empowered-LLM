# Copilot Instructions

## Project Overview

This repository contains a **Quarto document** (`.qmd`) that generates architecture diagrams and explanatory content for a RAG + LLM Research Agent workflow. The document covers: the shift from prompt–response LLMs to modern agentic pipelines, two Mermaid diagrams of the pipeline (detailed TD and swimlane LR), a comparison of AI tools (GitHub Copilot CLI, Claude Code, open-source agents), and academic references.

## Rendering

```bash
# Render to HTML (configured output format)
quarto render Empowered_LLM_Understanding-Question_Updating-Context_Recreating-Question_Planning_thinking_evaluating_validating.qmd

# Preview live in browser
quarto preview <filename>.qmd
```

Output is an `.html` file with a table of contents (`toc: true`, depth 2). Diagrams are exported as `.png` via `fig-format: png` and `mermaid-format: png`.

## Document Structure

1. **Introduction** — comparison table: old prompt–response loop vs modern agentic system
2. **Pipeline Architecture: Detailed View** — top-down (`flowchart TD`) with 7 colored subgraph layers
3. **Pipeline Architecture: Swimlane Overview** — left-right (`flowchart LR`) high-level view
4. **How Modern AI Agents Implement This Pipeline** — per-tool layer tables for Copilot CLI, Claude Code, and **OpenClaw** (Ollama-based personal AI assistant that bridges messaging apps to local/cloud AI agents via a gateway daemon)
5. **References** — academic papers (RAG, ReAct, Toolformer, autonomous agents survey) + tool docs

## Diagram Conventions

- All diagrams use **Mermaid** syntax inside ` ```{mermaid} ` fenced blocks
- Font size set via `%%{init: {'themeVariables': { 'fontSize': '14px'}}}%%`
- Subgraph layers use `style SubgraphId fill:#hex,stroke:#hex` for color coding:
  - `UNDERSTAND` — blue `#dbeafe`
  - `PLAN` — purple `#ede9fe`
  - `RETRIEVE` — green `#dcfce7`
  - `ASSEMBLE` — orange `#ffedd5`
  - `REASON` — pink `#fce7f3`
  - `VALIDATE` — yellow `#fef9c3`
  - `SYNTHESIZE` — teal `#ccfbf1`
- **Known rendering fix:** browser-side Mermaid (no `mermaid-format` in execute) embeds inline SVG; add this block once before the first diagram to prevent invisible node text:
  ````
  ```{=html}
  <style>
    .mermaid .nodeLabel, .mermaid .label, .mermaid span,
    .mermaid svg text, .mermaid svg tspan {
      color: #1e293b !important;
      fill:  #1e293b !important;
    }
  </style>
  ```
  ````
  Do **not** use `mermaid-format: svg` or `mermaid-format: png` for HTML output — pre-rendered formats embed as `<img>` which blocks CSS and causes invisible text on colored subgraph backgrounds.
