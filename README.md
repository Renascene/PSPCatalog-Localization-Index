# PSPCatalog Localization Sources Index

This repository contains the public, English-only source index used by the PSPCatalog Localization settings.

## Files

- `index.json` — the current source list, fetched by the application.
- The application keeps a bundled read-only copy and caches the latest downloaded copy in `%LOCALAPPDATA%\RENASCENE\plugins\loc\sources-cache.json`.

## Schema

```json
{
  "schemaVersion": 1,
  "updated": "YYYY-MM-DD",
  "sources": [
    {
      "id": "unique-source-id",
      "title": "Public source title",
      "description": "Short English description.",
      "links": [
        { "label": "Primary", "url": "https://example.com/patches" },
        { "label": "Mirror", "url": "https://example.org/patches" }
      ],
      "counts": [
        { "label": "RUS Patch", "count": 326 },
        { "label": "ENG Patch", "count": 300 }
      ],
      "updated": "YYYY-MM-DD"
    }
  ]
}
```

`sources`, `links`, and `counts` are arrays. Add as many sources as needed; each source can have multiple links and any number of labeled counters.