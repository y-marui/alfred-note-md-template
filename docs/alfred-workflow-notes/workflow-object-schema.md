---
description: "Alfred workflow の info.plist 内オブジェクト（Script Filter、Keyword、Universal Action など）の非公開スキーマを、実際の export から調べてまとめた参考資料の入口。調べ方、全体構造、category の値、接続グラフの注意点、オブジェクト種別ごとの分割先、出典を扱う。info.plist を手書きするときに最初に読む。"
---
# Alfred Workflow Object Schema (Reverse-Engineered)

Alfred does not publish an official schema for the objects inside a
workflow's `info.plist` — not for Script Filter, not for Keyword, not for
Universal Action Trigger, not for anything. The [Alfred help
pages](https://www.alfredapp.com/help/workflows/) only document the GUI;
the raw plist format is undocumented and has to be learned by building an
object in Alfred and inspecting what it writes. This file records that
knowledge so it doesn't have to be rediscovered per project.

There is no official builder to point at for hand-authoring `info.plist` —
it has to be edited directly, using this reference.

## How this reference was generated

1. In Alfred Preferences → Workflows, create a blank workflow and add one
   of every object from each category in the `+` menu (Triggers, Inputs,
   Outputs, Actions, Utilities, User Interface, Automation). Leave every
   field at its default — the goal is the object's config *keys*, not
   meaningful values.
2. Right-click the workflow → **Export Workflow…**.
3. Unzip the `.alfredworkflow` (it's a zip archive) and read its
   `info.plist` (e.g. `plutil -convert xml1 -o pretty.plist info.plist`,
   or `plistlib.load()` in Python).

Every type below shows the exact `<dict>` for that object taken from
exactly such an export (uids replaced with `…`; array/dict item uids
redacted the same way) — not a hand-typed approximation. If a config
key's meaning here turns out to be wrong, or Alfred has added/renamed
keys since, redo the export and inspect the real plist directly — that
always out-ranks any prose description below, including this one. A key
that's present with an empty/zero value was explicitly serialized by
Alfred; a key that's *entirely absent* means Alfred only writes it once
the corresponding field has actually been touched (see `keyword` on
Script Filter in [workflow-object-schema-inputs.md](workflow-object-schema-inputs.md) and `name` on Universal Action Trigger in
[workflow-object-schema-triggers.md](workflow-object-schema-triggers.md) for concrete
examples of that distinction).

## General structure

Every workflow's `info.plist` is a dict with (at minimum):

- `objects` — an array of objects, each `{config: {...}, type: "alfred.workflow.…", uid: "<UUID>", version: <int>}`. Order in the array is cosmetic only; Alfred re-sorts it on every save. Never rely on array position — always match by `uid`.
- `connections` — a dict keyed by a source object's `uid`, each value an array of `{destinationuid, modifiers, modifiersubtext, vitoclose}` (one entry per outgoing wire, `modifiers` distinguishing plain vs. modifier-key connections).
- `uidata` — a dict keyed by `uid`, each value `{xpos, ypos}`: purely the canvas layout, never functional.
- `bundleid`, `name`, `description`, `category`, `createdby`, `webaddress`, `readme`, `version`, `disabled`, `userconfigurationconfig`, `variablesdontexport` — workflow-level metadata, not object-level.

A `uid` is a stable identifier for that object for as long as the workflow exists — reconnecting objects doesn't change it, but deleting and re-adding one does. When hand-authoring a plist, invent your own UUIDs; Alfred accepts any well-formed UUID string.

## `category`

A single string, one of the values Alfred Preferences → Workflows' own
"Category" dropdown offers (confirmed against a real export — see "How
this reference was generated" above):

`Tools & Utilities`, `Internet`, `Files & Folders`, `Productivity`,
`Communication`, `Music & Audio`, `System`, `Games`, `Academic`,
`Development`

The key is entirely absent from a freshly-exported blank workflow's
`info.plist` until the Category dropdown is touched at least once (same
absent-until-touched behavior as `keyword` on Script Filter, noted in [workflow-object-schema-inputs.md](workflow-object-schema-inputs.md))
— when hand-authoring or scripting this key (e.g. via `PlistBuddy -c "Add
:category string <value>"` when absent, `Set` when present), pick a value
from this exact list rather than inventing a new category string, since
Alfred does not validate it against the list and a mismatched value simply
never surfaces the workflow under any category filter.

## Connection graph gotchas

**A source object's connections are not selective by held modifier unless you add a modifier-specific wire.** Each entry in a source uid's `connections` array carries a `modifiers` bitmask (`0` = no modifier / default catch-all). If a source object has only the default (`modifiers: 0`) wire, *every* keypress variant on a result row — plain Enter, ⌘+Enter, ⇧+Enter, etc. — routes through that same single wire to the same `destinationuid`, carrying whatever `arg`/`variables` that keypress's `mods` override set. To route a specific modifier elsewhere, add a second connection entry for that source uid with the modifier's bitmask (standard macOS `NSEvent.ModifierFlags` values: shift `131072`, control `262144`, option/alt `524288`, command `1048576`, fn `8388608`) and a distinct `destinationuid` — including a self-loop back to the same node it originated from, which is a valid way to re-enter e.g. a Script Filter's `run` on a specific modifier to redo an action with different variables. **Caveat:** the modifier bitmask values above are standard macOS constants, not independently confirmed against a real Alfred export the way the rest of this file's content is (see "How this reference was generated") — if anyone verifies (or refutes) them against an actual exported plist, please correct this entry and remove this caveat.

**Variables set by an Arguments and Variables node (or any node) are only in scope for connections that actually pass through it.** A self-loop or alternate-modifier connection from a downstream node back to an upstream one bypasses any node that doesn't sit on that specific wire — including one that set a variable the downstream node depends on (e.g. `{clipboard}` → `text`). Any variable a re-entrant path needs must be re-set explicitly on that path's own `variables`, not assumed to still be in scope from an earlier hop.

## Object types

Every object type Alfred offers, grouped by its `+` menu category, each
with the UI name Alfred's own help pages use and the real `<dict>` from
the reference export described above.

## Object type index

The per-type reference is split across the following files (each keeps the
original `## Triggers` ... `## Automation` headings). Grouping follows the
`+` menu; Write File sits with the first half of Actions to keep each file
short.

| File | Objects |
|---|---|
| [workflow-object-schema-triggers.md](workflow-object-schema-triggers.md) | Triggers: action, contact, external, fallback, hotkey, remote, snippet, universalaction |
| [workflow-object-schema-inputs.md](workflow-object-schema-inputs.md) | Inputs: dictionaryfilter, filefilter, keyword, listfilter, runningappsfilter, scriptfilter |
| [workflow-object-schema-outputs.md](workflow-object-schema-outputs.md) | Outputs: callexternaltrigger, clipboard, dispatchkeycombo, largetype, notification, playsound, speak |
| [workflow-object-schema-actions-1.md](workflow-object-schema-actions-1.md) | Outputs: writefile; Actions: actioninalfred, applescript, browseinalfred, browseinterminal, buffer, itunescommand, launchfiles |
| [workflow-object-schema-actions-2.md](workflow-object-schema-actions-2.md) | Actions: openfile, openurl, revealfile, script, systemcommand, systemwebsearch, terminalcommand |
| [workflow-object-schema-utilities-1.md](workflow-object-schema-utilities-1.md) | Utilities: argument, conditional, debug, delay, dialog, expression, file, filter |
| [workflow-object-schema-utilities-2.md](workflow-object-schema-utilities-2.md) | Utilities: hidealfred, joinargs, json, junction, random, replace, showalfred, split, transform |
| [workflow-object-schema-ui-automation.md](workflow-object-schema-ui-automation.md) | User Interface: grid, image, pdf, text; Automation: runshortcut, task |

## Provenance

The prose (general structure, gotchas) originates from
[`alfred-clean-invisible-text#22`](https://github.com/y-marui/alfred-clean-invisible-text/pull/22),
generalized to remove project-specific references. The per-type `<dict>`
examples were regenerated from a real Alfred export covering every object
type (2026-09-02), replacing hand-typed approximations with source taken
directly from Alfred's own output. The connection graph gotchas were added
after bugs found while working on
[`alfred-clean-invisible-text#31`](https://github.com/y-marui/alfred-clean-invisible-text/issues/31)/[`#32`](https://github.com/y-marui/alfred-clean-invisible-text/issues/32).
Corrections belong here, not back in the originating project.

The "native vs. Go" notes on Run Script, Run NSAppleScript, Copy to
Clipboard, Post Notification, Write File, Dispatch Key Combo, Arguments and
Variables, and Conditional (2026-09-05) came from comparing how
`alfred-quick-txt-save`, `alfred-markdown-ref`, `alfred-note-md-template`,
and `alfred-clean-invisible-text` each independently decided what stays in
Go versus what a native object can do, during the `alfred-workflow-template`
Go migration effort. One of those notes — Run Script's/Post Notification's
workflow-variables mechanism — reflects a change made on
`alfred-quick-txt-save`'s `work/native-notification` branch that had not yet
been confirmed against a real Alfred run at the time of writing; it's
flagged inline. If you confirm or refute it, update both this file and that
note instead of leaving them to drift apart.
