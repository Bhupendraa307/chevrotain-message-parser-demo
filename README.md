# Chevrotain Message Parser — GSoC 2026

Proof-of-concept for the **Rocket.Chat GSoC 2026 project**:  
*Message Parser TypeScript Rewrite — Replacing PeggyJS with a 
High-Performance Hand-Written TypeScript Parser*

## What this does
Parses Rocket.Chat message strings into typed AST nodes using 
[Chevrotain](https://chevrotain.io/) — the same AST format 
produced by the current PeggyJS parser.

## Supported syntax
| Input | AST Type |
|-------|----------|
| `*bold*` | `BOLD` |
| `_italic_` | `ITALIC` |
| `~strike~` | `STRIKE` |
| `@username` | `MENTION_USER` |
| `:emoji:` | `EMOJI` |
| `plain text` | `PLAIN_TEXT` |

## Example output
Input: `*bold* _italic_ ~strike~ @all :rocket:`
```json
[
  {"type":"BOLD","value":[{"type":"PLAIN_TEXT","value":"bold"}]},
  {"type":"ITALIC","value":[{"type":"PLAIN_TEXT","value":"italic"}]},
  {"type":"STRIKE","value":[{"type":"PLAIN_TEXT","value":"strike"}]},
  {"type":"MENTION_USER","value":{"type":"PLAIN_TEXT","value":"all"}},
  {"type":"EMOJI","value":"rocket","shortCode":"rocket"}
]
```

## Run it
```bash
npm install
npx tsc
node dist/parser.js
```

## Context
This is a proof-of-concept for my GSoC 2026 proposal to rewrite  
Rocket.Chat's `@rocket.chat/message-parser` package from PeggyJS  
to a hand-written TypeScript parser using Chevrotain.

The full implementation will cover all 25+ grammar rules and  
produce 100% identical AST output verified by 200+ test cases.

**Related:** [Rocket.Chat GSoC 2026](https://github.com/RocketChat/google-summer-of-code)"# chevrotain-message-parser-demo" 
