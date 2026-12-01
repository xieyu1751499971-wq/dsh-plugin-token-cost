# Third-Party Notices

This bundle is licensed under the MIT License (see [LICENSE](LICENSE)).

It is a plugin for **DeepSeek Harness**, which is itself open source under the MIT
License, `Copyright (c) 2026 DeepSeek`, at
<https://github.com/deepseek-ai/deepseek-harness>. This plugin was written against
the Harness shipped with `@deepseek-ai/dsh` version `0.2.2-rc.5`.

Some contracts, data shapes, markup structure, and styling were read from the
Harness sources listed below. Where CSS was carried over it was renamed under this
plugin's own class prefix and reduced to the shared theme tokens; where behaviour
was carried over (the anchored dialog) it was reimplemented, because Harness Client
packages are not importable from a third-party bundle. Nothing in this file
changes the terms of those projects.

## `@deepseek-ai/dsh-client-ui-chat`

| File | Used for |
|---|---|
| `src/client/chat/StatsPills.tsx` | the composer dock pill pattern; the disjoint prompt-side bucket semantics (`uncachedInputTokens + cacheReadTokens + cacheWriteTokens`); the "no billed input means no reading" gate |
| `src/client/chat/StatsPills.module.css` | pill layout, typography and hover treatment (copied, renamed) |
| `src/client/chat/TurnUsagePanel.tsx` | the per-turn trigger shape and its dialog rows |
| `src/client/chat/TurnUsagePanel.module.css` | trigger geometry in a message icon row (copied, renamed) |
| `src/client/chat/stat-dialog.ts` | anchored dialog behaviour: open state, anchor identity, Escape and outside-click dismissal (reimplemented) |
| `src/client/chat/stat-dialog.module.css` | dialog surface, `@position-try` fallbacks and section layout (copied, renamed) |
| `src/client/apply.ts` | `conversation.composer.dock` registration shape (`id`, `order`, `locale`, `inject`) |
| `src/client/contract/slots.ts` | slot kinds, scopes and the standard Session props a dock entry receives |
| `src/client/chat/MessageIconActions.tsx` | where assistant-action entries are seated relative to the usage trigger |

## `@deepseek-ai/dsh-token-meter`

| File | Used for |
|---|---|
| `src/usage-projection.ts` | the settlement fold this plugin mirrors: one attempt per step boundary, later events replace earlier ones, `llm/retry-started` frees the slot, unseen events must return the same state reference |
| `src/turn-usage.ts` | how an attempt's usage relates to the `assistant/message` that settles it, including route attribution |

## `@deepseek-ai/dsh-session-stats`

| File | Used for |
|---|---|
| `src/projection.ts` | the `ProjectionDefinition` shape (`key`, `stateVersion`, `stateSchema`, `init`, `apply`, `wire.view`) and the immutable-state convention |

## `@deepseek-ai/dsh-agent`

| File | Used for |
|---|---|
| `src/model-selection.ts` | the `modelSelection` wire value (`lastUsed` / `next`) read by the fallback path |

## Other Harness packages

| Package | Used for |
|---|---|
| `@deepseek-ai/dsh-session-projection` | the projection registry registration path |
| `@deepseek-ai/dsh-client-ui-theme` (`src/index.ts`, `src/boot-theme.ts`) | the `webserver/index-inject` boot-injection pattern used to hand the fetched price table to the Client |
| `@deepseek-ai/dsh-client-locale` | the dictionary registration API (`register`, `bind`) |
| `@deepseek-ai/dsh-cordis-client-runner` (`src/client/slot-catalog.ts`) | the published inventory of live slots and their props, used to verify the registrations above |
| `@deepseek-ai/dsh-client-ui-conversation` | the composer dock declaration and `renderSlot` usage |

## Prices

The unit prices shipped in `client.js` come from the DeepSeek API documentation
page <https://api-docs.deepseek.com/zh-cn/quick_start/pricing>. Prices are factual
data, not licensed source; the plugin re-reads that page daily and shows the
capture time in its details panel.

## MIT License of the Harness

```
MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
