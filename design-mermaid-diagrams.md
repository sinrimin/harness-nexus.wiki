# Mermaid diagrams in markdown (#93)

`language-mermaid` fences in the app's one markdown stack render as diagrams.
Chat (agent replies), the notes detail view (#88, in flight), and the notes
editor preview all share the fenced-code wrapper, so they all get it from one
interception point. Everything here is about that wrapper; there is no second
markdown stack to update.

- **Issue**: #93 · **Status**: implemented (unit + rig E2E, light & dark).
- **Where**: `apps/web/src/components/chat/mermaid-diagram.tsx` (the renderer)
  and `markdown-text.tsx` (`PreBlock` swaps its body for it when the fence
  language is `mermaid`; the well chrome — language tag + copy-source button —
  is the code block's own, so diagrams and code read as one device).

## The contract

- **Lazy, bundled, never CDN.** mermaid (~1 MB) enters only via dynamic
  `import('mermaid')` on the first fence. Verified in the production build:
  the entry chunk grows ~2.8 kB; mermaid core + every diagram type flow into
  their own chunks. The no-CDN rule (fonts) generalizes to every asset.
- **Strict security.** The source is untrusted (agent/user text):
  `securityLevel: 'strict'` (labels sanitized, click-interactions off) and
  `suppressErrorRendering` so mermaid never dumps its error SVG. The rendered
  markup is inserted as mermaid's own SVG string — no re-stringify of the
  highlighted span tree (that stays the rule for plain code).
- **Theme + fonts follow the app.** Render-time `initialize` with
  `theme: 'dark' | 'neutral'` off `resolvedTheme`, `look: 'classic'` (Signal
  is geometric — v11's default handDrawn look is deliberately overridden),
  and `fontFamily` read from `--app-font-sans` at render time so skin
  switches are honored.
- **Failure = the plain code block.** `parse(code, { suppressErrors: true })`
  gates `render`; any parse failure — including a streaming half-fence, which
  is the common case while a reply is arriving — falls back to the wrapper's
  normal `<pre>` body. The language tag stays `mermaid`, so the fallback is
  honest about what it is.
- **One queue for the singleton.** mermaid is module-level shared state;
  `initialize` (per-diagram theme/font) + `render` pairs are serialized
  through a promise chain so concurrent fences can't interleave a theme
  change into another diagram's render. Unique ids `hnx-mermaid-<seq>`.
- **Accessibility.** The diagram container is `role="img"` with
  `t('common.diagram')` as its accessible name.

## Rig ground truth (2026-10-27)

Local rig (§5c.3: memory-driver server + vite + daemon with the stub ACP
agent — never the deploy instance): a flowchart and a sequenceDiagram render
in light; toggling dark re-renders with dark fills; an invalid source falls
back to the code block; a `ts` fence still highlight-spans with no diagram.

Stub-agent gotcha worth remembering: the fixture echoes `echo: <prompt>`, so
a fence at the START of the prompt never parses — the `echo: ` prefix keeps
```` ```mermaid ```` off column 0. Lead the prompt with a text line and the
fence opens properly.
