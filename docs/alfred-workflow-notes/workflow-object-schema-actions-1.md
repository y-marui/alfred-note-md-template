---
description: "Alfred workflow の info.plist における Write File と、Action 系オブジェクト前半（Action in Alfred、Run NSAppleScript、Browse、File Buffer、Music Command、Launch Apps / Files）の config キー、未検証の制約、実際の export から得た dict の例をまとめた参考資料。ファイル書き出しや AppleScript を native ノードで置き換えられるか検討するときに読む。"
---
# Alfred Workflow Object Schema: Outputs (Write File) and Actions, Part 1

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Outputs (continued)

### `alfred.workflow.output.writefile`

[Write File](https://www.alfredapp.com/help/workflows/outputs/)

**Unverified constraint**, recorded from one project's own investigation
rather than independently re-confirmed here: Alfred's documentation for this
node does not confirm whether `filename` can point to an arbitrary absolute
path outside the three workflow-scoped folders (data/cache/workflow) shown
in its UI picker. A project needing to write to a user-configured directory
anywhere on disk (e.g. a Config Builder `filepicker` variable, not
necessarily under one of those three folders) chose to write the file from
Go instead of trusting this node, without first building a throwaway "Write
File → point `filename` at e.g. `~/Desktop/test.txt`" test to check. If you
run that test, replace this paragraph with the actual result.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>adduuid</key><false/>
        <key>allowemptyfiles</key><true/>
        <key>createintermediatefolders</key><false/>
        <key>filename</key><string></string>
        <key>filetext</key><string>{query}</string>
        <key>ignoredynamicplaceholders</key><false/>
        <key>relativepathmode</key><integer>0</integer>
        <key>type</key><integer>1</integer>
    </dict>
    <key>type</key><string>alfred.workflow.output.writefile</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

## Actions

### `alfred.workflow.action.actioninalfred`

[Action in Alfred](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>path</key><string></string>
        <key>type</key><integer>100</integer>
    </dict>
    <key>type</key><string>alfred.workflow.action.actioninalfred</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.applescript`

[Run NSAppleScript](https://www.alfredapp.com/help/workflows/actions/)

**Not used by any project in this ecosystem as of this writing.** Every
AppleScript need seen so far — posting notifications, coercing a file to an
image class for the clipboard, simulating keystrokes — instead shells out to
`osascript` *from inside* the Go/Python binary via `exec.Command`/`subprocess`,
rather than using this node. The reasons observed:

1. The script body or its target is often computed at runtime from data the
   calling program already holds in memory (a resolved file path, a message
   string assembled from an error) — not just from `{query}`/set variables.
2. Whether to run the script at all is a decision the calling program's own
   control flow makes; like Run Script, this node can't be reached
   conditionally except via a variable-driven Conditional node (see Run
   Script in [workflow-object-schema-actions-2.md](workflow-object-schema-actions-2.md)).

If a use case needs neither of those — a fixed script body, always run — this
node is untested territory here: whether `cachescript` measurably matters,
and whether it blocks Alfred's UI while running, have not been checked
against a real export/run.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>applescript</key><string>on alfred_script(q)
  -- your script here
end alfred_script</string>
        <key>cachescript</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.action.applescript</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.browseinalfred`

[Browse in Alfred](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>path</key><string></string>
        <key>sortBy</key><integer>0</integer>
        <key>sortDirection</key><integer>0</integer>
        <key>sortFoldersAtTop</key><false/>
        <key>sortOverride</key><false/>
        <key>stackBrowserView</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.action.browseinalfred</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.browseinterminal`

[Browse in Terminal](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>path</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.action.browseinterminal</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.buffer`

[File Buffer](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>addfilestobuffer</key><false/>
        <key>clearbuffer</key><false/>
        <key>outputtype</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.action.buffer</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.itunescommand`

[Music Command](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>command</key><integer>0</integer>
    </dict>
    <key>type</key><string>alfred.workflow.action.itunescommand</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.action.launchfiles`

[Launch Apps / Files](https://www.alfredapp.com/help/workflows/actions/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>paths</key><array/>
        <key>toggle</key><false/>
    </dict>
    <key>type</key><string>alfred.workflow.action.launchfiles</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```
