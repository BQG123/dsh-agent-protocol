# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1] - 2026-12-10

Same code as 0.3.0. Republished because npm's staged publishing left 0.3.0
awaiting an approval that a bypass-2FA token could not perform; 0.3.1 is the
first version actually available on npm.

## [0.3.0] - 2026-12-10

Behaviour change: long messages are now confirmed before work starts, the task line is
written on every message, and skill usage is disclosed.

### Added

- **Task confirmation gate** (`confirmGate`, default on for standard/strict): any user
  message longer than `confirmMinChars` characters is refined, shown to the user, and
  only executed after they confirm. Answering "no" triggers 1–3 focused questions, the
  statement is rewritten from the answers, and confirmation is requested again (at most
  two rounds).
- **`confirmMinChars`** numeric setting, default 10, editable on the plugin page
  (0 confirms every message, capped at 500).
- **Confirmation plan**: the confirmation body now carries four lines — deliverable,
  capabilities, planned skills, first action — and offers three quick corrections when the
  user answers "no" (do not use a skill / wrong deliverable / first step only).
- **Clarification modes** (`clarifyMode`): `deep` (unlimited rounds), `light` (at most 3),
  `direct` (one round, then work). Presets map to direct/light/deep and the mode is asked
  again at the start of every new task, so a per-task choice overrides the default.
- **User-driven clarification loop**: after each clarification round the rewritten statement
  must be confirmed again; if it is still rejected, the user chooses whether to continue —
  with a clear direction they type the aspects, without one they pick from three offered
  directions. Rounds have no cap until the user confirms.
- **Mis-hit rollback**: a loaded skill that turns out not to apply must be announced and
  marked "abandoned" in the delivery summary instead of being used silently.
- **Task line on every message** (`taskLineEveryTurn`): follow-ups write
  `【任务·续】` / `[Task · cont.]` instead of omitting the line; after context
  compaction the turn is treated as a new task.
- **Skill disclosure** (`skillDisclosure`): every skill call is announced in the reply,
  and delivery lists all skills used with their purpose.
- **Skill first** (`skillFirst`): whenever a sub-action falls in a skill domain the skill
  must be loaded and used for that step; the number of skills follows the domains hit.
- **Deliverable normalization in refinement**: colloquial verbs are mapped to a deliverable
  form (document / spreadsheet / deck / PDF / image / code / model) and the statement ends
  with a capability-domain field, so skill matching has something to trigger on.

### Changed

- New `confirm` protocol section, rendered between "refine" and "strict mode".
- `lite` preset keeps confirmation and per-task task lines off; `standard` and
  `strict` enable all three new switches.

- **Direct mode no longer asks clarification questions**: exactly one task confirmation,
  then work; if the user rejects it, the statement is rewritten from their one-line
  correction and work starts without a second confirmation.
- Removed repeated wording: the round limits restated in `confirm.loop`, the delivery
  self-check restated in `routes.selfcheck`, the switch list copied into
  `cordis.patch.yml`, the third "no switch" note in `docs/DETAIL*.md`, two checklist
  items in `PUBLISH.md` that already sat in the preflight list, and the duplicated
  form-control declarations in `client/client.js`.

### Fixed

- The configured `clarifyMode` is now written into the injected text ("本次默认：X" /
  "configured default (X)"); it was resolved before but never rendered, so every mode
  produced identical text and the model had no way to know the default.
- The README task-confirmation row said "max 2 rounds"; light mode allows 3 and deep is
  unlimited.
- The `PUBLISH.md` payload checklist had drifted from `package.json` `files` (it missed
  `client/`); it now points at that list as the single source.
- `docs/DETAIL*.md` said "eight switches"; the count no longer matched the code.

## [0.2.0] - 2026-11-22

Behaviour change: the injected text is different for every existing install. The
goal of this release is less friction — fewer forced questions, less visible ceremony.

### Added

- `preset`: `lite` | `standard` | `strict`. A preset sets the section switches; an
  explicit switch still overrides it. `strict` applies strict mode to every
  non-trivial task.
- `researchClarify` switch (default on): the research-work trigger is now separate
  from the other clarification triggers and no longer re-asks what the user specified.
- `extraRules`: deployment-specific rules appended as a final section.
- Settings page (sidebar entry "Work protocol", also a Settings section): preset,
  language, per-section switches, per-section prompt editing with restore, extra
  rules, and a live preview with character and estimated token counts. Saving applies
  to every session from its next model request, without a restart.
- `sectionText`: per-section body overrides (the page edits these). Page edits are
  stored in `$DSH_HOME/agent-protocol/overrides.json` as a layer over the row config.
- "Cannot reach the user" rule: subagents, background and scheduled runs proceed on
  `[Assumption]`s instead of asking or stalling.
- Exported `Config` schema (schemastery, optional peer) for the settings UI.
- Test suite (`npm test`, `node --test`) and a GitHub Actions workflow.

### Changed

- Task line once per task: on the first reply only, not on follow-ups, not after the
  user answers a question, and not on the final delivery.
- A loaded skill is announced with its own `[Skill]` line in the reply that loads it,
  instead of being appended to a task line that was already written.
- Clarification: vague wording triggers a question only when context cannot resolve
  it; reversible, cheap-to-fix ambiguity proceeds on an `[Assumption]`; "just do it"
  stops further questions; questions go through the host's question tool when present.
  A history guard comes first: anything already asked and answered (including the
  question tool's result) is confirmed, at most one round of questions per task.
  The "rework cost" trigger is folded into the "several interpretations" trigger.
- Strict mode is its own section; file threshold raised from ≥3 to about ≥5 files;
  no constraint list when it is not triggered.
- Delivery self-check is silent outside strict mode and gains the sixth question the
  docs already promised (verified rather than assumed).
- Replies follow the user's language in both `zh` and `en` texts (the `zh` text used
  to force Chinese); "use tables" became "use a table when comparing or enumerating".
- The protocol states that an explicit user instruction overrides it.
- Sections are numbered consecutively whatever is switched off.
- English task line length is no longer "15–40 words" (twice the Chinese length).
- The banner shows the preset; the version is read from `package.json`.
- `cordis.patch.yml` lists `language`, `preset`, `sectionOrder`, `extraRules` only, so
  the preset decides the switches. Existing rows with explicit switches keep working.

### Fixed

- `refine` was documented but missing from the defaults and the bundle patch.
- With `refine: false`, the strict-mode bullet was left dangling under section 0.
- With `taskLine: false`, `[Assumption]` was referenced but never defined.
- String switch values such as `"false"` were treated as enabled.
- `{{…}}` in user-supplied rules can no longer break the host's prompt interpolation.

## [0.1.0] - 2026-11-19

### Added

- Bundle `dsh-agent-protocol` that injects one `agent-protocol` system-prompt section
  (`order: 150`) into every agent of the installing profile.
- Six protocol sections: visibility/task line, one-pass refinement, strict mode,
  capability routing, forced clarification (7 triggers), team policy, efficiency &
  safety, delivery self-check.
- Chinese and English protocol texts (`language`: `zh` | `en`).
- Per-section switches: `taskLine`, `refine`, `strictMode`, `skillRouting`,
  `clarify`, `teamPolicy`, `deliveryCheck`, plus `sectionOrder`.
- Marketplace metadata (`locale/zh.json`, `locale/en.json`), icon and preview assets.
- Documentation: `README.md`, `README.zh-CN.md`, `docs/DETAIL.md`, `docs/DETAIL.zh.md`.

[Unreleased]: https://github.com/BQG123/dsh-agent-protocol/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/BQG123/dsh-agent-protocol/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/BQG123/dsh-agent-protocol/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/BQG123/dsh-agent-protocol/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/BQG123/dsh-agent-protocol/releases/tag/v0.1.0
