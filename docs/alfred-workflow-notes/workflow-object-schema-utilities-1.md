---
description: "Alfred workflow の info.plist における Utility 系オブジェクト前半（Arguments and Variables、Conditional、Debug、Delay、Dialog、Expression、File Conditional、Filter）の config キー、値による分岐の使い方、実際の export から得た dict の例をまとめた参考資料。変数の受け渡しや分岐を native ノードで組むときに読む。"
---
# Alfred Workflow Object Schema: Utilities, Part 1

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Utilities

### `alfred.workflow.utility.argument`

[Arguments and Variables](https://www.alfredapp.com/help/workflows/utilities/)

Useful for injecting one of Alfred's own placeholders — e.g. `{clipboard}` —
as a named variable without the downstream script needing to read that
source itself. `alfred-quick-txt-save` sets `text` to `{clipboard}` here so
its Go binary never calls `pbpaste`; the binary only reads `$text` from the
environment, keeping clipboard access entirely on Alfred's side.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argument</key><string>{query}</string>
        <key>passthroughargument</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.argument</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.conditional`

[Conditional](https://www.alfredapp.com/help/workflows/utilities/)

The native mechanism for branching on a *value* — as opposed to branching on
a modifier key (see "Connection graph gotchas" in [workflow-object-schema.md](workflow-object-schema.md#connection-graph-gotchas)) or on a script's exit
code (which nothing can do — see Run Script in [workflow-object-schema-actions-2.md](workflow-object-schema-actions-2.md)). A script that needs
different downstream nodes to run (not just different text on the same
unconditional node) sets a variable describing the outcome, and this node
routes on it. Not yet used to replace an existing Go-side branch in this
ecosystem; several existing Go-side notification calls avoid needing this
node entirely because they can drive an *unconditional* downstream node's
text via a variable instead (again see Run Script in [workflow-object-schema-actions-2.md](workflow-object-schema-actions-2.md)) — reach for this
node when the outcome needs to change which node runs next, not just what
one node displays.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>conditions</key>
        <array>
            <dict>
                <key>inputstring</key><string></string>
                <key>matchcasesensitive</key><false/>
                <key>matchmode</key><integer>0</integer>
                <key>matchstring</key><string></string>
                <key>outputlabel</key><string></string>
                <key>uid</key><string>…</string>
            </dict>
        </array>
        <key>elselabel</key><string>else</string>
        <key>hideelse</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.conditional</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.debug`

[Debug](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argument</key><string>'{query}', {variables}</string>
        <key>cleardebuggertext</key><false/>
        <key>processoutputs</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.debug</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.delay`

[Delay](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>seconds</key><string>1</string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.delay</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.dialog`

[Dialog Conditional](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>button1</key><string>Ok</string>
        <key>button2</key><string>Cancel</string>
        <key>button3</key><string></string>
        <key>description</key><string></string>
        <key>title</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.dialog</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.expression`

[Expression](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>expression</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.expression</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.file`

[File Conditional](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>fileutivariablename</key><string></string>
        <key>outputfileuti</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.file</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.filter`

[Filter (legacy)](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>inputstring</key><string></string>
        <key>matchcasesensitive</key><true/>
        <key>matchmode</key><integer>0</integer>
        <key>matchstring</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.filter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
