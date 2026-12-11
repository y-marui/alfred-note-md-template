---
description: "Alfred workflow の info.plist における User Interface 系（Grid、Image、PDF、Text View）と Automation 系（Run Shortcut、Automation Task）オブジェクトの config キーと、実際の export から得た dict の例をまとめた参考資料。結果表示やショートカット実行のノードを info.plist で扱うときに読む。"
---
# Alfred Workflow Object Schema: User Interface and Automation

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## User Interface

### `alfred.workflow.userinterface.grid`

[Grid View](https://www.alfredapp.com/help/workflows/user-interface/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>columncount</key><integer>4</integer>
        <key>filterable</key><true/>
        <key>fixedorder</key><false/>
        <key>imageaspect</key><integer>0</integer>
        <key>inputfile</key><string></string>
        <key>inputtype</key><integer>0</integer>
        <key>loadingtext</key><string></string>
        <key>showsubtitles</key><true/>
        <key>showtitles</key><true/>
        <key>subtitlesinfooter</key><false/>
        <key>titlesinfooter</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.userinterface.grid</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.userinterface.image`

[Image View](https://www.alfredapp.com/help/workflows/user-interface/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>imageresizemode</key><integer>0</integer>
        <key>stackview</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.userinterface.image</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.userinterface.pdf`

[PDF View](https://www.alfredapp.com/help/workflows/user-interface/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>displaymode</key><integer>0</integer>
        <key>stackview</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.userinterface.pdf</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.userinterface.text`

[Text View](https://www.alfredapp.com/help/workflows/user-interface/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>behaviour</key><integer>0</integer>
        <key>fontmode</key><integer>0</integer>
        <key>fontsizing</key><integer>0</integer>
        <key>footertext</key><string></string>
        <key>inputfile</key><string></string>
        <key>inputtype</key><integer>0</integer>
        <key>loadingtext</key><string></string>
        <key>outputmode</key><integer>0</integer>
        <key>scriptinput</key><integer>0</integer>
        <key>spellchecking</key><integer>0</integer>
        <key>stackview</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.userinterface.text</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

## Automation

### `alfred.workflow.automation.runshortcut`

[Run Shortcut](https://www.alfredapp.com/help/workflows/automations/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>inputmode</key><integer>-1</integer>
        <key>outputmode</key><integer>0</integer>
        <key>shortcut</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.automation.runshortcut</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.automation.task`

[Automation Task](https://www.alfredapp.com/help/workflows/automations/)

```xml
<dict>
    <key>config</key><dict/>
    <key>type</key><string>alfred.workflow.automation.task</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
