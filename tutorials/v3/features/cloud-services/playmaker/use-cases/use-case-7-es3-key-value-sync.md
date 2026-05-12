# Easy Save Key-Value Sync

## Goal
Sync all ES3 keys through Cloud Services with automatic per-type conflict handling.

## Requirements
- Scripting define: `ENABLE_VOXELBUSTERS_ESSENTIAL_KIT_EASY_SAVE_SUPPORT`
- Easy Save 3 installed

## Actions Required
| Action | Purpose |
|--------|---------|
| ES3EssentialKitCloudServicesSyncKeyValues | Push local ES3 keys, synchronize, resolve changed-key conflicts, and re-synchronize |

## Variables Needed
- Optional key arrays for overrides:
  - intKeys, floatKeys, boolKeys, stringKeys
- Optional policy arrays:
  - intPolicies, floatPolicies, boolPolicies, stringPolicies
- Default policies:
  - `defaultIntPolicy`, `defaultFloatPolicy`, `defaultBoolPolicy`, `defaultStringPolicy`
  - `defaultSerializedPolicy` (for unsupported ES3 types serialized to string payload)
  - `missingKeyPolicy` (when key exists only on one side)
- errorMessage (String, optional)

## Implementation Steps

### 1. State: SaveLocalData
Use your ES3 save actions normally.

### 2. State: SyncKeyValues
**Action:** `ES3EssentialKitCloudServicesSyncKeyValues`
- **Inputs:**
  - optional ES3 settings override
  - optional per-key policy arrays
  - default policies for each type
- **Events:**
  - successEvent -> SyncSuccess
  - failureEvent -> SyncFailed
- **Outputs:**
  - errorMessage (optional)

## Conflict Handling Behavior
- Supported primitives use native Cloud Services types:
  - `int`, `float`, `bool`, `string`
- Unsupported ES3 types:
  - serialized to a string payload and synced via `CloudServices.SetString`
  - restored back to typed ES3 value when cloud/local resolution requires overwrite
- On changed keys:
  - missing keys are handled via `missingKeyPolicy`
  - value conflicts are resolved by type policies
  - resolved values are written to both ES3 and Cloud Services, then synchronized again

## Flow
```
SaveLocalData
  -> SyncKeyValues (ES3EssentialKitCloudServicesSyncKeyValues)
      -> synchronize
      -> resolve changed keys
      -> final synchronize (if writes happened)
      -> successEvent or failureEvent
```
