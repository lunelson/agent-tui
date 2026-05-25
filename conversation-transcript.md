# Conversation Transcript

<turn>
Please clone this and let's talk through it as if you were the developer and I was your colleague

https://github.com/earendil-works/pi

I want to talk about extensions to the coding agent
</turn>

<turn>
OK, cloned at `/tmp/pi` and skimmed the bits that matter. Here's where I'm at as your colleague would be — happy to dig deeper anywhere:

**Quick read on the extension model:**
- Factory pattern is clean: `export default function(pi: ExtensionAPI)`, sync or async. Async factory blocks startup, which they actually use for dynamic provider registration (cute).
- The event surface is genuinely big — session lifecycle, agent loop, per-turn, per-tool (with `tool_call` blocking + mutation, `tool_result` middleware-style chaining), `context` for message rewrites, `before_provider_request` for raw payload. There's basically a hook for every meaningful seam.
- "Capabilities" registry: `registerTool` / `registerCommand` / `registerShortcut` / `registerFlag` / `registerProvider`, plus a `ctx.ui` for select/confirm/input/notify/widget/status/custom-TUI.
- Hot reload via `/reload` (extensions, skills, prompts, context files — themes hot-reload always).

**The opinionated bits I find interesting:**
- They ship a 1000-line `subagent` example that spawns *child `pi` processes* rather than offering in-process delegation. Good isolation story; rough on startup cost and on sharing state.
- `plan-mode` is also a userland extension (~340 lines) — they really do mean "core is minimal."
- No MCP. Skills are "CLI tools with READMEs" instead. If you want MCP, you build an extension.
- `tool_call` lets you mutate `event.input` in place with no revalidation. Powerful, easy to footgun.
- No first-class extension state store — you either keep things in module scope (lost on `/reload`) or persist via session entries (`pi.appendEntry`) which couples extension memory to the session.

**Where I'd expect the conversation to go** (totally guessing, redirect me):
1. Building a *specific* extension you have in mind — sub-agents, permission/sandbox, budget caps, MCP bridge, IDE/notification bridge, custom compaction, etc.
2. Critiquing/extending the *API itself* — e.g. a proper extension state store, better parallel-tool semantics in `ctx.sessionManager`, a less-footgun `tool_call` mutation contract.
3. A pattern question — when should X be a skill vs prompt template vs extension vs package.

What's on your mind — got a specific extension you want to build, or do you want to talk about the API design first?
</turn>

<turn>
There's a 'question' extension. I want to understand how it is invoked by the agent, what it does in the TUI and what happens to the session data stored in JSONL when a question is asked and answered with this
</turn>

<turn>
OK — I've got the full picture now. Here's the walkthrough:

## How the agent invokes it

The extension calls `pi.registerTool({ name: "question", ... })` at `question.ts:37`. From that point on it's just a regular tool the model can call by emitting a tool_use block with name `"question"` and arguments matching the typebox schema at line 31:

```ts
{ question: string, options: [{ label, description? }, ...] }
```

The `description` field on the tool (`"Ask the user a question and let them pick from options. Use when you need user input to proceed."`) is what nudges the LLM to reach for it. Nothing special on the agent side — same tool-use plumbing as `read`/`bash`/`edit`.

## What happens in the TUI

`execute()` (line 43) is the entry point. Two non-UI early returns first:
- No UI (print/JSON mode) → returns an error text and `details.answer = null`.
- Empty options → same shape, also `answer: null`.

Otherwise it appends a synthetic `"Type something."` option (line 62) and calls `ctx.ui.custom(...)` — that's the "take over the editor area with a full TUI component" API. The closure it passes back has `render`, `invalidate`, and `handleInput`, and ends by calling `done(value)` to resolve the promise.

Two states inside that custom component:
- **Options mode**: ↑/↓ moves `optionIndex`; Enter selects (or enters edit mode if "Type something." is highlighted); Esc resolves `done(null)` (cancel).
- **Edit mode**: an inline `Editor` from `@earendil-works/pi-tui`. Enter on non-empty → `done({ answer: trimmed, wasCustom: true })`. Enter on empty → falls back to options. Esc → back to options.

`renderCall` (line 230) is what shows up *while* the tool is mid-flight in the message stream — it prints `question <text>` + the numbered options list dimmed. `renderResult` (line 241) is what replaces that block after the user answers — green check + "1. Foo" for a pick, "(wrote) <text>" for a custom answer, or yellow "Cancelled" if `details.answer === null`.

## What lands in JSONL

Two entries get appended to the session file — standard tool-call/tool-result pair, nothing custom:

**1. Inside the assistant entry**, in its `content` array, the usual `ToolCall` (session-format.md:64):
```json
{"type":"toolCall","id":"call_abc","name":"question","arguments":{"question":"…","options":[{"label":"Yes"},{"label":"No"}]}}
```

**2. A separate `toolResult` entry** (session-format.md:93) — this is the interesting one because of `details`:
```json
{
  "type":"message",
  "id":"…","parentId":"…","timestamp":"…",
  "message":{
    "role":"toolResult",
    "toolCallId":"call_abc",
    "toolName":"question",
    "content":[{"type":"text","text":"User selected: 1. Yes"}],
    "details":{
      "question":"…",
      "options":["Yes","No"],
      "answer":"Yes",
      "wasCustom":false
    },
    "isError":false
  }
}
```

The split between `content` and `details` is the key thing to notice:
- **`content`** is what gets sent back to the LLM on the next turn. It's a flat string like `"User selected: 1. Yes"`, `"User wrote: <freeform>"`, or `"User cancelled the selection"`.
- **`details`** is *not* sent to the LLM (session-format.md:271 confirms this for custom tool results). It's there for the TUI's `renderResult` to draw the pretty checkmark on session resume, and for any other extension that wants to introspect past Q&As. That's why the extension stores the whole `QuestionDetails` shape (question, options, answer, wasCustom) — it's a private sidecar.

A cancellation still produces a tool result (`answer: null`, content `"User cancelled the selection"`), so the LLM always sees *something* and the agent loop doesn't deadlock waiting for a tool reply. Same for the non-UI and empty-options error paths — they fabricate a tool-result entry with an error message in `content`, `isError` stays false (arguably a small bug — those probably should set `isError: true`).

Want to go deeper on `ctx.ui.custom`'s lifecycle, or talk about how you'd extend this (e.g. multi-question wizard, returning structured data to the LLM, persisting answers as a "decision log")?
</turn>

<turn>
I'd like to go deeper. I want to understand if the TUI primitives would allow me to create other permutations of question structures, like a simple confirmation or a more complex multi select pattern with optional extra text
</turn>

<turn>
Yes — and the primitives map nicely to a "complexity ladder". Here's the lay of the land:

## The toolkit you have

**Built-in one-liners on `ctx.ui`** (extensions.md:2114-2131, all support `{ timeout, signal }`):
- `confirm(title, message)` → `boolean`
- `select(title, options[])` → `string | undefined`
- `input(label, placeholder?)` → `string | undefined`
- `editor(label, prefill?)` → `string | undefined` (multi-line)
- `notify`, `setStatus`, `setWidget` — fire-and-forget

**`ctx.ui.custom(factory, opts?)`** (extensions.md:2329) — replaces the editor with your component, resolves a promise via `done(value)`. Works as a fullscreen replacement *or* as an overlay (`{ overlay: true }`). Only one custom can be active at a time, so multi-mode UIs are built as state machines inside one component (which is what `question.ts:98-136` and `questionnaire.ts:181-256` do).

**Components from `@earendil-works/pi-tui`** (index.ts:11-29): `Editor`, `SelectList`, `SettingsList`, `Text`, `TruncatedText`, `Box`, `Spacer`, `Markdown`, `Loader`, `CancellableLoader`, `Image`, `Input`. Plus `Key`/`matchesKey` for input handling and `truncateToWidth`/`visibleWidth` for sizing.

## How the permutations map

| Pattern | What to use | Why |
|---|---|---|
| Yes/No confirm (LLM-callable) | `registerTool` wrapping `ctx.ui.confirm()` | ~25 lines. No custom UI needed. |
| 3-way confirm ("Yes / No / Skip") | wrap `ctx.ui.select(title, [...])` | Same, just different return values |
| Single-pick with freeform fallback | what `question.ts` already does | Mode-switch flag + `Editor` for the freeform answer |
| **Multi-select checklist** | `ctx.ui.custom()` with manual render | No built-in `selectMany`; `SelectList` is single-select (`select-list.ts:48` — `onSelect` callback, no toggle semantics) |
| Multi-select + optional comment | one custom component with two regions | Same idea as `question.ts` but the `Editor` is always-present as an "Additional notes" field |
| Multi-question wizard | look at `questionnaire.ts` | It's already a tab-bar multi-question form with per-question optional freeform |
| Timed/auto-cancelling | `{ timeout: 5000 }` on `confirm/select/input`, or `AbortSignal` for manual | `timed-confirm.ts` shows both |

The notable **gap** is multi-select. The `SelectList` component only emits `onSelect` for a single item; there's no built-in checklist primitive. So a multi-select tool means rendering it by hand inside a `ctx.ui.custom` factory — pretty much the same shape as `question.ts`'s render loop, but tracking a `Set<number>` and binding Space to toggle, Enter to confirm.

## Skeleton for "multi-select + optional notes"

You'd literally fork `question.ts` and change four things:

1. State: `const selected = new Set<number>(); let notes = ""` (plus an always-on `Editor` for notes, no mode switching).
2. Input: Space toggles `selected`, ↑/↓ moves cursor, Enter submits, Tab moves focus between the list and the notes editor.
3. Render: in the option loop, prefix `[x]` / `[ ]` based on `selected.has(i)`; render the editor below the list with a header like " Notes (optional):".
4. Result: pack into `{ content: [{ type: "text", text: "User selected: 1, 3\nNotes: ..." }], details: { question, options, selectedIndices, selectedLabels, notes } }`. The LLM only sees `content`; `details` is the structured sidecar (session-format.md:271) for `renderResult` and any other extension that introspects.

The model side is unchanged — typebox schema with whatever fields you want, e.g.:

```ts
Type.Object({
  question: Type.String(),
  options: Type.Array(Type.Object({ label: Type.String(), description: Type.Optional(Type.String()) })),
  minSelected: Type.Optional(Type.Integer()),
  maxSelected: Type.Optional(Type.Integer()),
  allowNotes: Type.Optional(Type.Boolean()),
})
```

## Footguns and constraints to be aware of

- **Non-UI mode**: `ctx.hasUI` is `false` in `-p` and `--mode json`. Always handle it (question.ts:44 returns an error tool result so the agent loop doesn't deadlock). For a multi-select tool you'd probably want a JSON-mode override that picks defaults or returns "no selection" with `isError: true`.
- **RPC mode**: built-in dialogs (`confirm`/`select`/`input`/`editor`) work via the RPC extension-UI sub-protocol. `ctx.ui.custom()` does *not* fully port — the docs are explicit that "Some TUI-specific methods are no-ops or return defaults" in RPC (extensions.md:862). If you care about RPC clients, lean on the built-in dialogs over `custom()`.
- **Only one `custom()` at a time**: composition is by mode flags inside a single factory, not by nesting. That's why `question.ts` has `editMode: boolean` and `questionnaire.ts` has `currentTab + inputMode + inputQuestionId` — all in one closure.
- **No revalidation after mutation**: if the model gives you bad arguments (e.g. `options: []`), you'll catch it at execute-time — handle gracefully like `question.ts:55`.
- **The `content` string is the LLM's view of the answer.** Format it precisely. `"User selected: 1, 3"` parses better than `"User selected: option labels are foo and bar"`. Indices are durable across rewordings.
- **`details` survives in JSONL forever.** If you later add fields, write defensive code in `renderResult` for legacy entries that don't have them (or version your `details` shape).
- **Cancellation must always produce a tool result.** Empty-options, no-UI, and Esc all need to return *something* (even if `details.answer === null`) so the agent loop has a reply for the tool call.

If you want, I can sketch the actual multi-select-with-notes extension end-to-end so you can drop it into `~/.pi/agent/extensions/` and try it — or do you want to talk first about what shape the LLM should see (indices vs labels, single tool with mode flag vs separate `confirm`/`multiselect`/`question` tools)?
</turn>

<turn>
So the JSON RPC modes are the limitation now, I think, that I want to explore. I am trying to create a flow that should be usable over RPC but also usable in the TUI. It's important that there's some way of having a structured interaction that represents the same thing when in RPC mode, as what I would do if I was doing it over the custom TUI
</turn>

<turn>
Got it. Read through rpc.md, the `rpc-demo.ts` extension, and the example RPC client (`rpc-extension-ui.ts`). Here's the lay of the land and what your options actually are.

## What survives the RPC wire

The RPC sub-protocol is small on purpose (rpc.md:984-1005):

**Dialogs (block, take a response):** `select`, `confirm`, `input`, `editor` — each emits `extension_ui_request` and waits for `extension_ui_response`. They all also support a `timeout` field that auto-resolves agent-side.

**Fire-and-forget:** `notify`, `setStatus`, `setWidget` (string arrays only — component factories ignored), `setTitle`, `set_editor_text`.

**Dead in RPC:**
- `ctx.ui.custom()` → returns `undefined` immediately
- `setWorkingMessage`, `setWorkingIndicator`, `setFooter`, `setHeader`, `setEditorComponent`, `setToolsExpanded` → no-ops
- `getEditorText()` → `""`
- `getAllThemes`, `getTheme`, `setTheme` → empty/failure

**And the trap:** `ctx.hasUI === true` in RPC mode (rpc.md:1005). So you can't gate your custom-vs-dialog branch on `hasUI`. There's no first-class "what transport am I on" getter that I can see. The cleanest signal is `event.source === "rpc"` on the `input` event, but that's only available when handling user input, not during tool execution.

That last point is the design-defining one: **a tool's `execute()` can't reliably tell whether the user is on TUI or RPC.** So if you want one tool that works on both transports, it has to assume the lowest common denominator.

## What this means for your design

Three viable patterns. I'd push you toward #2.

### Pattern 1 — One TUI, one fallback, runtime detect

Try `ctx.ui.custom(...)` first; if it resolves immediately to `undefined`, fall back to a dialog sequence. Works, but the detection is awkward (the resolution is async, and you've already entered "custom mode" semantically). You can also probe `ctx.ui.getEditorText()` and compare — if it's always `""`, you're probably in RPC. Both feel like sniffing.

### Pattern 2 — Display channel + response channel (recommended)

Decouple *showing the question* from *collecting the answer*:

- **Display**: `setWidget("ext:question", [...lines])` to show the full structured prompt (numbered options, descriptions, "Notes:" hint). Fire-and-forget. In TUI it renders above the editor. In RPC the client receives the array and renders it however its host UI wants (chat bubble, modal, ignored — its choice).
- **Response**: a single `ctx.ui.editor(title, prefill)` request that captures a structured answer in one shot. Prefill it with a parseable template:

  ```
  selected: 1, 3
  notes:
  ```

- Parse the result. If malformed, loop: `notify("Could not parse; please use 'selected: <nums>'", "warning")` and re-open the editor with the user's previous attempt as prefill.
- On success, `setWidget(key, undefined)` to clear, return the usual `{ content, details }` tool result.

Why this is the right shape:
- It uses *only* RPC-supported primitives, so a TUI build, a chat client, a Slack relay, and a CI script can all implement it.
- The interaction has a single round-trip on the wire (one widget set + one editor dialog + one widget clear), which is much friendlier than emitting N `select` calls for N options.
- The structured "shape" of the question lives in `setWidget`'s lines payload — an RPC client that wants to render a real checkbox UI can parse those lines (or you publish a documented format and put JSON in there; the client decides whether to parse it).
- Same JSONL output regardless of transport — `details` holds the structured truth, `content` holds the LLM-facing string. The session file is portable across transports.

### Pattern 3 — Extend the sub-protocol

Pi's RPC types live in `packages/coding-agent/src/modes/rpc/rpc-types.ts`. You could fork it and add a `question` method with structured params/response. That gives you the cleanest contract but it's a core change, not an extension. Worth doing if you're upstreaming or building a closed-system integration where both ends ship together. Not worth doing for "I want a nicer question tool."

## Concrete sketch for multi-select + notes (Pattern 2)

```ts
async function askMultiSelect(ctx, params): Promise<MultiSelectResult> {
  const widgetKey = "ext:question";
  const lines = [
    `─ ${params.question}`,
    "",
    ...params.options.map((o, i) => `  ${i + 1}. ${o.label}${o.description ? "  — " + o.description : ""}`),
    "",
    "  Reply format:",
    "    selected: <comma-separated numbers>",
    "    notes: <free text, optional>",
  ];
  ctx.ui.setWidget(widgetKey, lines);

  try {
    let prefill = "selected: \nnotes: ";
    for (let attempt = 0; attempt < 3; attempt++) {
      const reply = await ctx.ui.editor(params.question, prefill);
      if (reply === undefined) return { cancelled: true, ... };

      const parsed = parseReply(reply, params.options.length);
      if (parsed.ok) return parsed.value;

      ctx.ui.notify(parsed.error, "warning");
      prefill = reply;  // let the user fix their previous attempt
    }
    return { cancelled: true, reason: "max retries exceeded", ... };
  } finally {
    ctx.ui.setWidget(widgetKey, undefined);
  }
}
```

This same function works whether the user is in `pi` interactive, `pi --mode rpc` driving a custom client, or your `rpc-extension-ui.ts`-style host — because every primitive it uses (`setWidget` strings, `editor`, `notify`) is in the RPC matrix.

If you later decide to add a *prettier* TUI experience for interactive users, you can wrap the function: when you can detect TUI (e.g. via your own `event.source` cache from `input` events), call `ctx.ui.custom(...)` instead; otherwise call `askMultiSelect`. Both paths produce the same `{ content, details }` shape, so the session file and the LLM-facing reply are identical.

## The structural choice you're really making

The `setWidget` lines are your *display protocol*; the `editor` prefill+parse loop is your *response protocol*. Both are app-level conventions on top of pi's primitives — pi doesn't know your tool exists, it just shuttles bytes. That means you can document the format ("ext:question widgets contain lines starting with `  N. ` followed by an editor reply matching `/^selected: ([0-9, ]*)\nnotes: (.*)/s`") and a sophisticated RPC client can render a real native UI from it. A dumb client falls through to the human-readable text. Same wire format.

Want me to actually write this multi-select+notes extension end-to-end (typebox schema, parse with proper validation, structured `details`, retry logic), or do you want to talk first about the reply format — comma-separated indices vs labels, how to encode "no selection", whether to allow free-form additions to the option list?
</turn>

<turn>
Is there no way to tell even from the current session whether the mode is RPC or TUI?
</turn>

<turn>
Yes — there are signals, but no first-class "what mode am I in" getter on the `ExtensionAPI`. Here's what I found.

## The current state of mode awareness

The mode is decided at `pi`'s entry point (`main.ts:100`: `parsed.mode === "rpc"`) and selects which `ExtensionUIContext` implementation gets installed (`rpc-mode.ts:129` vs `interactive-mode.ts:1964`). After that, the runner just calls `setUIContext(...)` and the extension only ever sees the *interface*, not the implementation.

`ExtensionContext` has `hasUI: boolean` (types.ts:302). But — and this is the trap — `hasUI()` is implemented as `this.uiContext !== noOpUIContext` (runner.ts:365-367). RPC installs a *real* UI context (the one that emits `extension_ui_request` JSON), so:

| Mode | `hasUI` |
|---|---|
| Interactive | `true` |
| RPC | `true` |
| Print | `false` |
| JSON | `false` |

So `hasUI` tells you "can I dialog the user at all" but doesn't separate TUI from RPC. The doc comment at types.ts:301 (`"false in print/RPC mode"`) is actually stale — the runtime behavior is what the RPC doc (rpc.md:1005) describes, not the type comment.

## Three ways to detect RPC mode, from cleanest to ugliest

### 1. The `input` event's `source` field (recommended)

`InputEvent.source` is `"interactive" | "rpc" | "extension"` (types.ts:748, 758). The first real user message gives you a definitive answer:

```ts
let transport: "interactive" | "rpc" | "unknown" = "unknown";

pi.on("input", (event) => {
  if (event.source !== "extension") transport = event.source;
});
```

Pros: first-class API surface, semantic, future-proof.
Cons: unknown until the first user prompt. If your tool can fire on the very first turn (e.g. before any user input has been seen — rare, but possible via auto-trigger extensions), you have a gap.

### 2. Probe the degraded methods

RPC's `ExtensionUIContext` documents specific degraded behaviors (rpc.md:996-1003) that you can probe at session start:

```ts
const isRpc = ctx.ui.getAllThemes().length === 0;
```

In interactive mode `getAllThemes()` returns at least `[{ name: "dark" }, { name: "light" }]`; in RPC it returns `[]`. This is a stable behavioral contract (per the RPC docs) and works from the moment your factory runs — no waiting for user input.

Alternative probes: `getTheme("dark") === undefined`, `setTheme("dark").success === false`, or — for a tool, after you've already called it — checking whether `ctx.ui.custom(...)` resolved to `undefined`. Themes is the lightest because it has no side effects.

Pros: works immediately, no event subscription, no side effects.
Cons: relies on an implementation behavior rather than a documented mode field. If pi later makes themes work over RPC, this breaks. Worth wrapping in a `detectTransport()` helper so you can change it in one place.

### 3. Read `process.argv` / env

Extensions run in pi's own Node process, so `process.argv` is right there:

```ts
const isRpc = process.argv.includes("--mode") &&
              process.argv[process.argv.indexOf("--mode") + 1] === "rpc";
```

Pros: definitive, available immediately.
Cons: bypasses the abstraction, breaks if pi's CLI parsing changes, ignores SDK-embedded modes where there's no `--mode` flag at all.

## My recommendation

Layer #1 and #2. At factory time, set `transport = detectByThemes(ctx)`. Refine on the first `input` event with the authoritative `event.source`. Your tool's `execute` reads the current value.

```ts
export default function (pi: ExtensionAPI) {
  let transport: "interactive" | "rpc" = "interactive"; // default

  pi.on("session_start", (_e, ctx) => {
    transport = ctx.ui.getAllThemes().length === 0 ? "rpc" : "interactive";
  });

  pi.on("input", (e) => {
    if (e.source === "interactive" || e.source === "rpc") transport = e.source;
  });

  pi.registerTool({
    name: "ask",
    // ...
    async execute(_id, params, _signal, _onUpdate, ctx) {
      return transport === "rpc"
        ? askViaDialogs(ctx, params)        // setWidget + editor + parse
        : askViaCustomUI(ctx, params);      // ctx.ui.custom() rich render
    },
  });
}
```

Both paths return identical `{ content, details }` shape so the JSONL and the LLM-facing answer are transport-independent. The TUI user gets the pretty version; the RPC client gets the structured one. Same logical interaction.

## The unstated improvement opportunity

If you end up using pi a lot for dual-mode tools, the cleanest fix is upstream: add a `pi.mode` or `ctx.transport` field to `ExtensionAPI`/`ExtensionContext` that returns `"interactive" | "rpc" | "print" | "json" | "sdk"`. It's a one-line change at the call sites in `main.ts` and `agent-session.ts`, plus a field on the interface. Worth raising as an issue/PR to earendil-works/pi if you're going to build serious extension work — the maintainers explicitly say "ask pi to build extensions for your use case", which means the API surface should support common needs like transport detection.

Want me to write the dual-mode `ask` tool as a working extension, with both rendering paths and the detection helper? Or do you want to talk about what the *shared* structured shape should be first — e.g. how the `details` payload describes the question and answer in a way that's identical across transports?
</turn>

<turn>
can you generate a faithful markdown transcript of this entire conversation, placing your turns and my turns contents inside of <turn></turn> blocks?
</turn>
