# Source recovery index

Updated 2026-12-27. This index is documentation only; it does not change production code or deployments.

## Verified historical sources

| Source | Reference | Status |
|---|---|---|
| Princess Glow OS | `main` at `4216e5263a95ed37d64457606b031fa2b19ddf2d` | Source tree inspected; runtime untested |
| Historical Glow OS Sites v25 | `backup/sites-v25` at `998eae9c0452020794d3b011407aae16b2cfc544` | Archive located, not reconstructed |
| Historical archive instructions | `sites-v25-source/README.md` on backup branch | Read and verified |
| Historical internal source | `e1a345c` | Recorded by archive README |

## Reconstruction

Follow the original archive README. Concatenate all archive parts in numeric order, verify SHA-256 `67975efe4fbe44cc4b7df6a2ee45a5be97b6c75bd8c36aef88ed819f515b5597`, then extract into a new isolated directory after inspecting archive paths. Never extract over production. Test dependencies and build in isolation. No checksum verification or extraction has yet been performed.

## Preservation rules

- Keep original branches and commit references intact; do not move or delete historical sources.
- Record each recovered version with source commit, capture date, archive checksum, build/test status and verified deployment mapping.
- Store private application sources, user data, personal assets and database backups only in access-controlled storage, not this public repository.
- Do not commit credentials or production database exports.
- Do not merge or deploy until the target application source and deployment mapping are verified.
- A later application source is still unresolved; do not assume this historical archive is that source.
