---
description: "Alfred workflow の info.plist における Utility 系オブジェクト後半（Hide Alfred、Join Args、JSON Configuration、Junction、Random、Replace、Show Alfred、Split Arg、Transform）の config キーと、実際の export から得た dict の例をまとめた参考資料。引数の加工や結合を native ノードで行えるか調べるときに読む。"
---
# Alfred Workflow Object Schema: Utilities, Part 2

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Utilities (continued)

### `alfred.workflow.utility.hidealfred`

[Hide Alfred](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>unstackview</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.hidealfred</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.joinargs`

[Join Args](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>delimiter</key><string>
</string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.joinargs</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.json`

[JSON Configuration](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>json</key><string>{
  "alfredworkflow" : {
    "arg" : "{query}",
    "config" : {
    },
    "variables" : {
    }
  }
}</string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.json</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.junction`

[Junction](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key><dict/>
    <key>type</key><string>alfred.workflow.utility.junction</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.random`

[Random](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>type</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.utility.random</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.replace`

[Replace](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>matchmode</key><integer>0</integer>
        <key>matchstring</key><string></string>
        <key>replacestring</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.replace</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>2</integer>
</dict>
```

### `alfred.workflow.utility.showalfred`

[Show Alfred](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argument</key><string></string>
        <key>leftcursor</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.utility.showalfred</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.split`

[Split Arg](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>delimiter</key><string>,</string>
        <key>discardemptyarguments</key><false/>
        <key>outputas</key><integer>0</integer>
        <key>trimarguments</key><true/>
        <key>variableprefix</key><string>split</string>
    </dict>
    <key>type</key><string>alfred.workflow.utility.split</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.utility.transform`

[Transform](https://www.alfredapp.com/help/workflows/utilities/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>type</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.utility.transform</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
