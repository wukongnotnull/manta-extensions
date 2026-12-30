# Manta Extensions

Official extension catalog for [Manta](https://github.com/wukongnotnull/manta).

## Structure

- `manta-catalog.json`: Root catalog manifest (format v2) listing installable extensions and pinned releases.
- `extensions/<extension-id>/`: Individual extension directories, each containing a `manta-extension.json` manifest.

## Adding or updating an extension

1. Place the extension under `extensions/<extension-id>/` with a valid `manta-extension.json`.
2. Commit the extension changes to `main`.
3. Generate the pinned release entry (with `commit` and `contentHash`) using `pnpm validate:plugin <path>` in the `manta` repo (or `orca plugin release-entry ./extensions/<extension-id>`).
4. Add or prepend the release entry in `manta-catalog.json`, validate `manta-catalog.json`, commit, and push to `main`.
