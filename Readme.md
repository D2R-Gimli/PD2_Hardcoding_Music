# Patching D2Client.dll Sound Index Limit (by Borq, 01.04.2026)

## Overview
This guide explains how to raise the hardcoded sound index limit inside `D2Client.dll` so the game can load custom sound entries beyond the original cap.

## Why This Patch Is Needed
The file `Sounds.txt` can reference sound indexes higher than the original Diablo II limit. However, `D2Client.dll` still enforces an old internal cap: `5A 12` (hex), which equals `4698`. If you add a sound entry with a higher index—such as `4730`—the DLL must be patched to raise the limit to `7A 12`.

## Step 1 — Open the DLL
Open `D2Client.dll` using any hex editor (HxD, Hex Workshop, 010 Editor, etc.).

## Step 2 — Search for the Old Limit
Search for the following as a hex/binary pattern:

```
5A 12
```

This is the hardcoded sound index limit.

## Step 3 — Patch Only Verified Patterns
Only modify `5A 12` when it appears inside one of the confirmed compare/check sequences below.

### Replace:
```
5A 12    →    7A 12
```

### Valid Patterns to Patch
`68 5A 12 00 00 BB 01 00` -> change the `5A 12` to `7A 12`   
`5A 12 00 00 7E 30 83 F9` -> change the `5A 12` to `7A 12`   
`7C 26 81 F9 5A 12 00 00` -> change the `5A 12` to `7A 12`   
`07 3D 5A 12 00 00 7E 0A` -> change the `5A 12` to `7A 12`

Change only the `5A 12` portion.

## Completion
Once patched, `D2Client.dll` will support sound indexes up to `4730`.

## Example Image
![Hex Editor - ImHex](images/hexeditor.png)
