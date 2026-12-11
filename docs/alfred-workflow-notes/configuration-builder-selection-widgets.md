---
description: "Alfred の Configuration Builder のうち選択系・範囲系ウィジェット（popupbutton、filepicker、slider）の XML 例と config キーを扱う。ドロップダウン、ファイル・フォルダ選択、スライダーの設定を追加するときに読む。共通の構造や変数の渡し方は configuration-builder.md にある。"
---
# Alfred Configuration Builder: Selection Widgets

Continuation of [configuration-builder.md](configuration-builder.md), which covers the shared entry structure, how variables reach scripts, and the `textfield`, `textarea`, and `checkbox` types.

## Types (continued)

### popupbutton

Drop-down menu. Variable value is the selected `value` string from the chosen pair.

```xml
<dict>
    <key>type</key>      <string>popupbutton</string>
    <key>label</key>     <string>Mode</string>
    <key>variable</key>  <string>mode</string>
    <key>description</key>
    <string>Select operating mode.</string>
    <key>config</key>
    <dict>
        <key>default</key> <string>fast</string>
        <key>pairs</key>
        <array>
            <dict>
                <key>label</key> <string>Fast</string>
                <key>value</key> <string>fast</string>
            </dict>
            <dict>
                <key>label</key> <string>Accurate</string>
                <key>value</key> <string>accurate</string>
            </dict>
        </array>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `default` | string | Must match one of the `value` strings in `pairs` |
| `pairs` | array of dicts | Each dict has `label` (display) and `value` (variable value) |

---

### filepicker

File or folder path picker. Variable value is the selected absolute path.

```xml
<dict>
    <key>type</key>      <string>filepicker</string>
    <key>label</key>     <string>Output Folder</string>
    <key>variable</key>  <string>output_dir</string>
    <key>description</key>
    <string>Folder where results are saved.</string>
    <key>config</key>
    <dict>
        <key>default</key>      <string></string>
        <key>placeholder</key>  <string>Choose a folder…</string>
        <key>required</key>     <false/>
        <key>filtermode</key>   <integer>0</integer>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `default` | string | Default path (usually empty) |
| `placeholder` | string | Ghost text when no path selected |
| `required` | bool | Block workflow if no path selected |
| `filtermode` | integer | `0` = files and folders, `1` = files only, `2` = folders only |

---

### slider

Numeric range picker. Variable value is an integer string.

```xml
<dict>
    <key>type</key>      <string>slider</string>
    <key>label</key>     <string>Result Count</string>
    <key>variable</key>  <string>result_count</string>
    <key>description</key>
    <string>Maximum number of results to show.</string>
    <key>config</key>
    <dict>
        <key>defaultvalue</key>      <integer>5</integer>
        <key>minvalue</key>          <integer>1</integer>
        <key>maxvalue</key>          <integer>20</integer>
        <key>markercount</key>       <integer>4</integer>
        <key>showmarkers</key>       <true/>
        <key>onlystoponmarkers</key> <false/>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `defaultvalue` | integer | Initial position |
| `minvalue` | integer | Minimum value |
| `maxvalue` | integer | Maximum value |
| `markercount` | integer | Number of tick marks shown on the slider |
| `showmarkers` | bool | Show tick marks |
| `onlystoponmarkers` | bool | Snap to tick positions only |

Value is passed as an integer string: `os.environ.get("result_count", "5")` → `"5"`.
