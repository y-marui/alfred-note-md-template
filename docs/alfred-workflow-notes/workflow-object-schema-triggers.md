---
description: "Alfred workflow の info.plist における Trigger 系オブジェクト（File Action、Hotkey、External、Universal Action など）の config キーと、実際の export から得た dict の例をまとめた参考資料。Trigger を手書きで info.plist に追加・確認するときに読む。"
---
# Alfred Workflow Object Schema: Triggers

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Triggers

### `alfred.workflow.trigger.action`

[File Action](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>acceptsmulti</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.action</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.contact`

[Contact Action](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key><dict/>
    <key>type</key><string>alfred.workflow.trigger.contact</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.external`

[External](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>availableviaurlhandler</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.external</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.fallback`

[Fallback Search](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key><dict/>
    <key>type</key><string>alfred.workflow.trigger.fallback</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.hotkey`

[Hotkey](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>action</key><integer>0</integer>
        <key>argument</key><integer>0</integer>
        <key>focusedappvariable</key><false/>
        <key>focusedappvariablename</key><string></string>
        <key>hotkey</key><integer>0</integer>
        <key>hotmod</key><integer>0</integer>
        <key>leftcursor</key><false/>
        <key>modsmode</key><integer>0</integer>
        <key>relatedAppsMode</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.hotkey</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>2</integer>
</dict>
```

### `alfred.workflow.trigger.remote`

[Remote (Alfred Remote app)](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argumenttype</key><integer>0</integer>
        <key>workflowonly</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.remote</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.snippet`

[Snippet](https://www.alfredapp.com/help/workflows/triggers/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>focusedappvariable</key><false/>
        <key>focusedappvariablename</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.snippet</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.trigger.universalaction`

[Universal Action](https://www.alfredapp.com/help/workflows/triggers/)

Entirely static — no machine-specific state, no registration step baked into the plist. `name` is the label shown in Alfred's Universal Actions list; like `keyword` on Script Filter (see [workflow-object-schema-inputs.md](workflow-object-schema-inputs.md)), it's omitted entirely until it's actually set rather than stored as `""`. `acceptsmulti` (an integer, not a bool) is `0` for "single selection only", `1` to accept multiple selections as an array. `acceptstext`/`acceptsfiles`/`acceptsurls` gate which selection types Alfred offers this action for.

This object **can** be committed to `workflow/info.plist` and works immediately on import — no one-time manual registration in Alfred Preferences is required, contrary to what its name might suggest.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>acceptsfiles</key><true/>
        <key>acceptsmulti</key><integer>0</integer>
        <key>acceptstext</key><true/>
        <key>acceptsurls</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.trigger.universalaction</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
