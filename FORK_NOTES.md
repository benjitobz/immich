# Fork notes

Fork of [immich-app/immich](https://github.com/immich-app/immich) with one feature change vs
upstream, carried on the `v3.1.0-family-sharing` branch (based on the `v3.1.0` tag).

## Per-album "Save to own albums" toggle

Album owners get a toggle in the album Options modal (next to "Comments & likes"):
**Save to own albums** — "Let members add this album's photos to their own albums."

When enabled on an album, its members (any role) may add that album's photos to their own
albums, even though they don't own the photos. Default is **off**; stock behavior applies
until the owner enables it per album.

Example: Ryan enables the toggle on the shared "Caroline" album; Cathy and Annette (members)
can then add its photos to "Cathy's Frame" / "Annette's Frame".

### Scope guarantees

- The grant applies per enabled album only. Membership in a non-enabled album gives nothing.
- Only the album **add** paths consult it (`AlbumService.addAssets`, `addAssetsToAlbums`,
  `create`). `Permission.AssetShare` itself is unchanged — shared links, memories, tags, and
  album *removal* rights all behave stock.
- Skipped for shared-link sessions (`auth.sharedLink`).
- Members never gain access to the owners' other photos or albums.

### Files changed vs upstream (v3.1.0)

Server:
- `server/src/schema/tables/album.table.ts` — `isAssetReuseEnabled` boolean column (default false).
- `server/src/schema/migrations/1784836013771-AddAlbumAssetReuse.ts` — fork-only migration
  (ALTER TABLE album ADD COLUMN; instant, additive; stock images ignore the extra column, so
  rolling back to an official image is safe without reverting the DB).
- `server/src/dtos/album.dto.ts` — field in `UpdateAlbumDto`, `AlbumResponseDto`, `mapAlbum`.
- `server/src/repositories/access.repository.ts` — additive `checkAlbumAssetReuseAccess`
  (copy of `checkAlbumAccess` + `album.isAssetReuseEnabled = true` filter).
- `server/src/services/album.service.ts` — persists the flag on update; `getAddableAssetIds`
  helper (create/addAssetsToAlbums) uses the filtered check.
- `server/src/utils/asset.util.ts` — `addAssets` opt-in `allowSharedAlbumAssets` flag uses the
  filtered check.
- Tests: `album.service.spec.ts` (4 fork tests), `test/factories/album.factory.ts`,
  `test/repositories/access.repository.mock.ts`.

Web / shared:
- `web/src/lib/modals/AlbumOptionsModal.svelte` — the toggle (respects existing owner-only
  `readOnly` behavior).
- `web/src/test-data/factories/album-factory.ts` — factory field.
- `packages/sdk/src/fetch-client.ts` — hand-added field to `AlbumResponseDto` and
  `UpdateAlbumDto` (generated file; regenerate via open-api tooling if ever convenient).
- `i18n/*.json` — `save_to_own_albums`, `let_members_save_to_own_albums` in the 57 locales
  that have the adjacent "comments_and_likes" string translated; the rest fall back to English
  like the rest of their untranslated UI.

Not updated (CI-only artifacts, harmless): `open-api/immich-openapi-specs.json`,
`server/src/queries/access.repository.sql`. Mobile app untouched (it hides the add action for
non-owned assets; use the web UI).

### Migration ordering

Production refuses out-of-order migrations (`allowUnorderedMigrations` is dev-only, see
`database.repository.ts`). The fork migration is therefore timestamped `1784836013771` —
immediately after v3.1.0's last released migration — so every migration upstream ships later
sorts after it and ordering stays clean. Keep this timestamp on rebases. In the unlikely event
a future release carries a migration with an older timestamp than ours (a long-open upstream
PR) and the server refuses to start with a migration-order error, boot the server once with
`IMMICH_ENV=development` to apply it unordered, then remove the env var.

### Rebasing on upstream

Rebase the branch's commits onto the new release tag. Conflicts confined to the hunks above —
search for `isAssetReuseEnabled` / `allowSharedAlbumAssets` / `checkAlbumAssetReuseAccess`.
i18n conflicts, if any, are two-line and mechanical. Verify after rebasing:

```
pnpm --filter "@immich/sdk" run build
pnpm --filter "@immich/plugin-sdk" run build
cd server && pnpm exec vitest run --config test/vitest.config.mjs src/services/album.service.spec.ts
```
