# Essential Kit Docs

## Branches

- `master`: Source for API docs (`api/`), tutorials (`tutorials/`), and shared resources (`resources/`).
- `api-github-pages`: Published API documentation served via GitHub Pages.

## Updating API Docs + Tutorials

Run: `bash push-api-docs.sh`

### What `push-api-docs.sh` does

1. **Safety checks**
   - Requires the `Docs` repo to be on `master`.
2. **Sync PlayMaker docs into tutorials**
   - Source: `../UnityProject/Assets/Plugins/VoxelBusters/EssentialKit/ThirdPartySupport/PlayMaker/Scripts/Actions/<Feature>/Docs/`
   - Destination: `tutorials/v3/features/<feature>/playmaker/`
3. **Regenerate API docs**
   - Deletes/recreates `api/docs`
   - Runs `doxygen` using `api/Doxyfile` (output under `api/docs`)
4. **Commit to `master` (only if changed)**
   - `api/docs`
   - `tutorials/v3`
5. **Commit to `api-github-pages` (only if changed)**
   - Copies `api/docs/*` into the root of that branch
   - Uses a temporary worktree, so your checkout stays on `master`
6. **Push**
   - Shows the commits that are not pushed yet and asks before it pushes
   - Pushes both branches together, or none

It stops at the first error. Nothing is pushed before you answer `y`.
