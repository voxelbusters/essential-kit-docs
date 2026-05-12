# Easy Save Raw File Sync

## Goal
Push an Easy Save 3 file to Cloud Services as one raw byte payload.

## Requirements
- Scripting define: `ENABLE_VOXELBUSTERS_ESSENTIAL_KIT_EASY_SAVE_SUPPORT`
- Easy Save 3 installed

## Actions Required
| Action | Purpose |
|--------|---------|
| ES3EssentialKitCloudServicesSyncRawBytes | Load ES3 file raw bytes, set cloud key, and call synchronize |

## Variables Needed
- cloudKey (String) - key used in Cloud Services for this file blob
- errorMessage (String, optional)

## Implementation Steps

### 1. State: SaveLocalData
Use your regular ES3 actions to write current game data locally.

### 2. State: SyncRawBytes
**Action:** `ES3EssentialKitCloudServicesSyncRawBytes`
- **Inputs:**
  - cloudKey: `"save_blob"` (example)
  - optional ES3 settings override (if you do not want default ES3 settings)
- **Events:**
  - successEvent -> SyncSuccess
  - failureEvent -> SyncFailed
- **Outputs:**
  - errorMessage (optional)

## Flow
```
SaveLocalData
  -> SyncRawBytes (ES3EssentialKitCloudServicesSyncRawBytes)
      -> successEvent: SyncSuccess
      -> failureEvent: SyncFailed
```

## Notes
- This is best when your save model is file-oriented (single payload).
- The action uploads local file bytes to the specified cloud key, then synchronizes.
- Use key-value sync instead if you need per-key conflict policies.
