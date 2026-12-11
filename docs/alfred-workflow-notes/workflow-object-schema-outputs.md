---
description: "Alfred workflow の info.plist における Output 系オブジェクト（Call External Trigger、Copy to Clipboard、Dispatch Key Combo、Large Type、Post Notification、Play Sound、Speak）の config キー、Go 側で処理するか native オブジェクトで済ますかの判断メモ、実際の export から得た dict の例をまとめた参考資料。出力ノードを追加・置き換えるときに読む。"
---
# Alfred Workflow Object Schema: Outputs

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Outputs

### `alfred.workflow.output.callexternaltrigger`

[Call External Trigger](https://www.alfredapp.com/help/workflows/outputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>externaltriggerid</key><string></string>
        <key>passinputasargument</key><true/>
        <key>passvariables</key><true/>
        <key>workflowbundleid</key><string>self</string>
    </dict>
    <key>type</key><string>alfred.workflow.output.callexternaltrigger</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.output.clipboard`

[Copy to Clipboard](https://www.alfredapp.com/help/workflows/outputs/)

`clipboardtext` is the only content key, and it's a string — there is no key
for image or file data. A project needing to put an image on the general
pasteboard (e.g. pasting a screenshot into a note-taking app) cannot do it
with this node, and `pbcopy` has no image-type equivalent either (it writes
`public.utf8-plain-text`/rtf/ps only). The workaround seen in this ecosystem
is shelling out to `osascript`'s `set the clipboard to (read (POSIX file
...) as TIFF picture)` from Go — see `alfred-note-md-template`'s
`internal/clipboard.WriteImage`. Plain text writes are unaffected: this node
or `pbcopy` both handle them natively.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>autopaste</key><false/>
        <key>clipboardtext</key><string>{query}</string>
        <key>ignoredynamicplaceholders</key><false/>
        <key>transient</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.output.clipboard</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>3</integer>
</dict>
```

### `alfred.workflow.output.dispatchkeycombo`

[Dispatch Key Combo](https://www.alfredapp.com/help/workflows/outputs/)

A candidate for replacing an `osascript`/System Events `keystroke`/`key
code` call (e.g. simulating ⌘V or Return) with a native node instead of
shelling out from Go — **untested in this ecosystem**.
`alfred-note-md-template`'s `internal/keystroke` still uses `osascript`
because it needs different settle delays between keystrokes depending on
what was just pasted (plain text vs. image vs. a caption needing two
Returns). Whether chaining this node with `alfred.workflow.utility.delay`
nodes reproduces that timing, or whether `count`/`keymod` alone are
expressive enough for a real editor's needs, has not been tried. If tried,
record the result here.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>count</key><integer>1</integer>
        <key>keychar</key><string></string>
        <key>keycode</key><integer>-1</integer>
        <key>keymod</key><integer>0</integer>
        <key>overridewithargument</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.output.dispatchkeycombo</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.output.largetype`

[Large Type](https://www.alfredapp.com/help/workflows/outputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>alignment</key><integer>0</integer>
        <key>backgroundcolor</key><string></string>
        <key>fadespeed</key><integer>0</integer>
        <key>fillmode</key><integer>0</integer>
        <key>font</key><string></string>
        <key>ignoredynamicplaceholders</key><false/>
        <key>largetypetext</key><string>{query}</string>
        <key>textcolor</key><string></string>
        <key>wrapat</key><integer>50</integer>
    </dict>
    <key>type</key><string>alfred.workflow.output.largetype</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>3</integer>
</dict>
```

### `alfred.workflow.output.notification`

[Post Notification](https://www.alfredapp.com/help/workflows/outputs/)

Like any node, it cannot be wired to fire only when an upstream Run
Script/Script Filter exited non-zero (see "Connection graph gotchas" in [workflow-object-schema.md](workflow-object-schema.md#connection-graph-gotchas))
— placed unconditionally after a script step, it fires every time that step
is reached, regardless of that script's own success or failure.

`text`/`title` accept `{variable}` placeholders, though. A script that needs
to show different outcomes (success/empty/failure) can set one variable
(e.g. `message`) to the right string in every case via Alfred's
workflow-variables JSON envelope, and a single, always-reached instance of
this node can display `{message}` — no branching node needed. See the Run
Script entry in [workflow-object-schema-actions-2.md](workflow-object-schema-actions-2.md) for the mechanism and its current verification status.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>lastpathcomponent</key><false/>
        <key>onlyshowifquerypopulated</key><false/>
        <key>removeextension</key><false/>
        <key>text</key><string></string>
        <key>title</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.output.notification</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.output.playsound`

[Play Sound](https://www.alfredapp.com/help/workflows/outputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>soundname</key><string>Hero</string>
        <key>systemsound</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.output.playsound</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.output.speak`

[Speak](https://www.alfredapp.com/help/workflows/outputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>text</key><string></string>
        <key>usevoiceover</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.output.speak</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
