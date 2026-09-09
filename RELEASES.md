# Pixault.Mcp — Release Notes

## 1.4.1 — 2026-09-09
- Consumes Pixault.Client 1.6.1. That release fixes a NullReferenceException thrown out of
  PixaultUrlBuilder.Build() when an image id is null. A record with no image is an ordinary
  state rather than a bug. Until 1.6.1 any such row crashed URL construction -- one of them
  took all 309 barber.shop profile pages down on 2026-08-09. No API change in Pixault.Mcp itself.

## 1.4.0 — 2026-08-06
- New organizational tools: `MoveImage` (re-file into a folder, metadata-only), `RenameImage` (display-name only), `TagImage` (append/replace keyword tags), `ListTags` (distinct project tag vocabulary with counts).
- New `GenerateArchive` tool: download a zip of images' originals to a local path (write-scoped, confined to the working directory).
- Upgraded to ModelContextProtocol 2.0. Consumes Pixault.Client 1.6.0.

## 1.3.1
- Current published release. (Add new versions above this line when releasing.)
