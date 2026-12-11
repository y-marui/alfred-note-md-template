---
description: "Alfred workflow の info.plist における Input 系オブジェクト（Script Filter、Keyword、File Filter、List Filter など）の config キー、Script Filter の注意点、実際の export から得た dict の例をまとめた参考資料。Script Filter や Keyword を info.plist で編集・確認するときに読む。"
---
# Alfred Workflow Object Schema: Inputs

Part of the reverse-engineered object schema reference. Start from [workflow-object-schema.md](workflow-object-schema.md) for the method, general structure, and the index of all parts.

## Inputs

### `alfred.workflow.input.dictionaryfilter`

[Dictionary Lookup](https://www.alfredapp.com/help/workflows/inputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>keyword</key><string></string>
        <key>language</key><string></string>
        <key>showallwords</key><false/>
        <key>subtext</key><string></string>
        <key>title</key><string></string>
    </dict>
    <key>type</key><string>alfred.workflow.input.dictionaryfilter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.input.filefilter`

[File Filter](https://www.alfredapp.com/help/workflows/inputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>anchorfields</key><true/>
        <key>argumenttrimmode</key><integer>0</integer>
        <key>argumenttype</key><integer>0</integer>
        <key>daterange</key><integer>0</integer>
        <key>fields</key>
        <array>
            <dict>
                <key>field</key><string>kMDItemDisplayName</string>
                <key>not</key><false/>
                <key>split</key><true/>
                <key>value</key><string>{query}</string>
                <key>words</key><true/>
            </dict>
            <dict>
                <key>field</key><string>kMDItemAlternateNames</string>
                <key>not</key><false/>
                <key>split</key><true/>
                <key>value</key><string>{query}</string>
                <key>words</key><true/>
            </dict>
            <dict>
                <key>field</key><string>kMDItemFinderComment</string>
                <key>not</key><false/>
                <key>split</key><true/>
                <key>value</key><string>{query}</string>
                <key>words</key><true/>
            </dict>
        </array>
        <key>includesystem</key><false/>
        <key>limit</key><integer>0</integer>
        <key>runningsubtext</key><string></string>
        <key>scopes</key><array/>
        <key>sortmode</key><integer>0</integer>
        <key>subtext</key><string></string>
        <key>title</key><string></string>
        <key>types</key><array/>
        <key>withspace</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.input.filefilter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>2</integer>
</dict>
```

### `alfred.workflow.input.keyword`

[Keyword](https://www.alfredapp.com/help/workflows/inputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argumenttype</key><integer>0</integer>
        <key>subtext</key><string></string>
        <key>text</key><string></string>
        <key>withspace</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.input.keyword</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.input.listfilter`

[List Filter](https://www.alfredapp.com/help/workflows/inputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argumenttrimmode</key><integer>0</integer>
        <key>argumenttype</key><integer>0</integer>
        <key>fixedorder</key><false/>
        <key>items</key><string></string>
        <key>matchmode</key><integer>0</integer>
        <key>runningsubtext</key><string></string>
        <key>subtext</key><string></string>
        <key>title</key><string></string>
        <key>withspace</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.input.listfilter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.input.runningappsfilter`

[Running Apps Filter](https://www.alfredapp.com/help/workflows/inputs/)

```xml
<dict>
    <key>config</key>
    <dict>
        <key>argumenttype</key><integer>0</integer>
        <key>keyword</key><string></string>
        <key>outputprefix</key><string></string>
        <key>outputtype</key><integer>0</integer>
        <key>subtext</key><string></string>
        <key>title</key><string></string>
        <key>withspace</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.input.runningappsfilter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>1</integer>
</dict>
```

### `alfred.workflow.input.scriptfilter`

[Script Filter](https://www.alfredapp.com/help/workflows/inputs/)

`keyword` is only present once a keyword is actually typed into the node's UI — a keyword-less node driven only by an incoming connection (e.g. from a Universal Action Trigger) omits the key entirely rather than storing it as `""`. `alfredfiltersresults` fuzzy-filters returned items' `title`/`match` against the incoming query before displaying them — set it `false` on a keyword-less node whose incoming query is arbitrary input rather than something meant to fuzzy-match static item titles, or every item gets silently filtered away when the query never matches a title. `alfredfiltersresultsmatchmode`, `queuemode`, `queuedelaymode`, `queuedelaycustom`, and `queuedelayimmediatelyinitially` control Alfred 5.5+'s keystroke-queueing behavior for slow scripts. `title`/`subtext` are the static label/placeholder shown before the script runs, distinct from any individual result item's own `title`/`subtitle`; `runningsubtext` is shown while the script executes (e.g. "Reading the clipboard…"). `script`/`scriptargtype` are the command line run and whether `$1`/`argv` or `{query}` substitution is used.

**Gotcha**: a chain of two keyword-less Script Filter nodes — a chooser that lists options and an executor that runs the chosen one — can look identical on the canvas; both display as unlabelled-looking boxes with the same workflow title. Wiring a trigger directly to the *executor* instead of the *chooser* skips the selection step entirely: the raw upstream argument arrives at the executor, matches none of its recognized options, and every input falls through to an unhandled/fallback branch. Identify the correct target by `subtext` (each node's placeholder text differs even when `title` doesn't), not by title alone.

```xml
<dict>
    <key>config</key>
    <dict>
        <key>alfredfiltersresults</key><false/>
        <key>alfredfiltersresultsmatchmode</key><integer>0</integer>
        <key>argumenttreatemptyqueryasnil</key><true/>
        <key>argumenttrimmode</key><integer>0</integer>
        <key>argumenttype</key><integer>0</integer>
        <key>escaping</key><integer>127</integer>
        <key>queuedelaycustom</key><integer>3</integer>
        <key>queuedelayimmediatelyinitially</key><true/>
        <key>queuedelaymode</key><integer>0</integer>
        <key>queuemode</key><integer>1</integer>
        <key>runningsubtext</key><string></string>
        <key>script</key><string></string>
        <key>scriptargtype</key><integer>1</integer>
        <key>scriptfile</key><string></string>
        <key>subtext</key><string></string>
        <key>title</key><string></string>
        <key>type</key><integer>11</integer>
        <key>withspace</key><true/>
    </dict>
    <key>type</key><string>alfred.workflow.input.scriptfilter</string>
    <key>uid</key><string>…</string>
    <key>version</key><integer>3</integer>
</dict>
```
