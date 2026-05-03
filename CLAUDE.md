# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Runtime & Kernel

Notebooks run in VS Code using the **Deno Jupyter kernel** (not Node.js directly). TypeScript is executed via Deno — use Deno-compatible imports and APIs inside notebooks.

## Dependencies

Install npm packages with:
```
npm install
```

`deno.json` sets `nodeModulesDir: "auto"` so Deno resolves packages from `node_modules` automatically — no manual import maps needed.

## Environment

Copy or create a `.env` file with:
```
GOOGLE_API_KEY=...
OPENAI_API_KEY=...
```

The `.env` file is gitignored. Both keys are required to run the existing notebooks.

## LangChain: JavaScript/TypeScript Only

All LangChain work in this project uses the **JS/TS packages only**: `langchain`, `@langchain/openai`, etc. Never suggest Python LangChain implementations.

## MCP Servers

`.mcp.json` configures two LangChain documentation servers available to Claude Code:
- `langchain-docs` — narrative docs at `docs.langchain.com/mcp`
- `langchain-reference` — API reference at `reference.langchain.com/mcp`

Both tools are auto-allowed in `.claude/settings.json`.

## Notebooks

| File | Purpose |
|------|---------|
| `google-ai-sdk-notebook.ipynb` | Vercel AI SDK (`ai`, `@ai-sdk/google`) with Gemini models |
| `langchain-notebook.ipynb` | LangChain agents with custom tools, OpenAI backend |
