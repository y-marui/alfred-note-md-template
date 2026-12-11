---
description: "Alfred の Configuration Builder（info.plist の userconfigurationconfig）の仕組み、各エントリの共通キー、変数が環境変数としてスクリプトに渡る仕方、textfield・textarea・checkbox の config キーを扱う。ワークフローにユーザー設定を追加するときに読む。popupbutton・filepicker・slider は別ファイルにある。"
---
# Alfred Configuration Builder

Alfred's Configuration Builder (`userconfigurationconfig` in `info.plist`) lets users
configure workflow settings through Alfred Preferences without editing plist files directly.

## Structure

Each entry in `userconfigurationconfig` is a dict with these top-level keys:

| Key | Required | Description |
|---|---|---|
| `type` | yes | Widget type (see below) |
| `label` | yes | Display name shown in Alfred Preferences |
| `variable` | yes | Environment variable name passed to scripts |
| `description` | no | Help text shown below the widget |
| `config` | yes | Type-specific settings (see per-type tables) |

## How variables reach scripts

Alfred sets each `variable` as an environment variable before running the script.
Access them in Python via `os.environ.get("variable_name", default)`.

```python
import os

value = os.environ.get("my_variable", "fallback")
```

Checkbox values are `"1"` (checked) or `""` empty string (unchecked) — not `"true"`/`"false"`.

```python
enabled = os.environ.get("use_uv", "") == "1"
```

---

## Types

### textfield

Single-line text input.

```xml
<dict>
    <key>type</key>      <string>textfield</string>
    <key>label</key>     <string>API Base URL</string>
    <key>variable</key>  <string>api_base_url</string>
    <key>description</key>
    <string>Base URL for the external API.</string>
    <key>config</key>
    <dict>
        <key>default</key>      <string>https://api.example.com/v1</string>
        <key>placeholder</key>  <string>https://</string>
        <key>required</key>     <false/>
        <key>trim</key>         <true/>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `default` | string | Initial value |
| `placeholder` | string | Ghost text when empty |
| `required` | bool | Block workflow if empty |
| `trim` | bool | Strip leading/trailing whitespace before passing to scripts |

---

### textarea

Multi-line text input.

```xml
<dict>
    <key>type</key>      <string>textarea</string>
    <key>label</key>     <string>Prompt Template</string>
    <key>variable</key>  <string>prompt_template</string>
    <key>description</key>
    <string>Multi-line template. Use {query} as placeholder.</string>
    <key>config</key>
    <dict>
        <key>default</key>      <string></string>
        <key>required</key>     <false/>
        <key>trim</key>         <true/>
        <key>verticalsize</key> <integer>0</integer>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `default` | string | Initial value |
| `required` | bool | Block workflow if empty |
| `trim` | bool | Strip whitespace |
| `verticalsize` | integer | Height hint (0 = default) |

---

### checkbox

Boolean toggle. Variable value: `"1"` (checked) or `""` (unchecked).

```xml
<dict>
    <key>type</key>      <string>checkbox</string>
    <key>label</key>     <string>Use uv</string>
    <key>variable</key>  <string>use_uv</string>
    <key>description</key>
    <string>When enabled and uv is installed, scripts run via uv.</string>
    <key>config</key>
    <dict>
        <key>default</key>  <true/>
        <key>required</key> <false/>
        <key>text</key>     <string>Use uv instead of python3 when available</string>
    </dict>
</dict>
```

| config key | Type | Description |
|---|---|---|
| `default` | bool | `<true/>` or `<false/>` |
| `required` | bool | (rarely used for checkboxes) |
| `text` | string | Inline label shown next to the checkbox |

In scripts, test with `[ "${use_uv:-0}" = "1" ]` (shell) or `os.environ.get("use_uv") == "1"` (Python).

---

## Types (continued)

[configuration-builder-selection-widgets.md](configuration-builder-selection-widgets.md) covers `popupbutton`, `filepicker`, and `slider`.

## References

- [Alfred docs — Workflow Configuration](https://www.alfredapp.com/help/workflows/advanced/variables/#user-configuration)
