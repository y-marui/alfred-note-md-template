---
description: "Alfred workflow の info.plist における Action 系オブジェクト後半（Open File、Open URL、Reveal File、Run Script、System Command、Default Web Search、Terminal Command）の config キー、Run Script の workflow variables による出力制御、実際の export から得た dict の例をまとめた参考資料。Run Script まわりの設計や Action ノードの確認をするときに読む。"
---
# Alfred Workflow Object Schema: Actions, Part 2

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Actions (continued)

### `alfred.workflow.action.openfile`

[Open File](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>openwith</key><string></string>
        <key>sourcefile</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.action.openfile</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>3</integer>
</dict>
```

### `alfred.workflow.action.openurl`

[Open URL](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>browser</key><string></string>
        <key>skipqueryencode</key><false/>
        <key>skipvarencode</key><false/>
        <key>spaces</key><string></string>
        <key>url</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.action.openurl</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.revealfile`

[Reveal File in Finder](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>path</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.action.revealfile</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.script`

[Run Script](https://www.alfredapp.com/help/workflows/actions/)

A plain "Run Script" step with no result list of its own. Like every node, its
outgoing connection cannot branch on this script's own exit code — see
"Connection graph gotchas" in [workflow-object-schema.md](workflow-object-schema.md#connection-graph-gotchas); a downstream node fires every time this one
is reached, whether the script exited 0 or not.

That said, exit code is not the only channel out of this node. If its stdout
is *exactly* Alfred's [workflow-variables JSON
envelope](https://www.alfredapp.com/help/workflows/advanced/variables/) —
`{"alfredworkflow":{"variables":{...}}}` — every variable it sets becomes
available downstream as a `{name}` placeholder, regardless of whether the
script exited non-zero. That turns some cases that look like they need
conditional branching into cases that only need a shared variable: a script
can decide *what a static-looking downstream node says* even though it can't
decide *whether that node runs*. `alfred-quick-txt-save`'s `write` step uses
this — it sets a `message` variable to "Saved to X" / "Clipboard is empty." /
"Failed to save X" depending on outcome, and an unconditional native Post
Notification node downstream displays `{message}` — eliminating what used to
be a Go-side `osascript display notification` call entirely.
**Unverified**: that specific change has not yet been confirmed against a
real Alfred run (see "How this reference was generated" in [workflow-object-schema.md](workflow-object-schema.md#how-this-reference-was-generated) for the verification
bar the rest of this reference holds to) — if you test it, correct or confirm this
note.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>concurrently</key><false/>
        <key>escaping</key><integer>127</integer>
        <key>script</key><string></string>
        <key>scriptargtype</key><integer>1</integer>
        <key>scriptfile</key><string></string>
        <key>type</key><integer>11</integer>
    </dict>
    <key>type</key><string>alfred.workflow.action.script</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>2</integer>
</dict>
```

### `alfred.workflow.action.systemcommand`

[System Command](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>command</key><integer>0</integer>
        <key>confirm</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.action.systemcommand</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>2</integer>
</dict>
```

### `alfred.workflow.action.systemwebsearch`

[Default Web Search](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>browser</key><string></string>
        <key>searcher</key><integer>1635215215</integer>
    </dict>
    <key>type</key><string>alfred.workflow.action.systemwebsearch</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.terminalcommand`

[Terminal Command](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>escaping</key><integer>0</integer>
        <key>script</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.action.terminalcommand</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
