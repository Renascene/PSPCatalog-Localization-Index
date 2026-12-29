# PSPCatalog Localization Sources Index

This repository contains the public, source index used by the "RENASCENE Legacy: PSP" localization settings.

## Files

- `index.json` — the current source list, fetched by the application.
- The application keeps a bundled read-only copy and caches the latest downloaded copy in `%LOCALAPPDATA%\RENASCENE\plugins\loc\sources-cache.json`.

## Schema

```json
{
  "schemaVersion": 1,
  "title": "RENASCENE Translation Patch Pack",
  "updated": "YYYY-MM-DD",
  "sources": [
    {
      "id": "unique-source-id",
      "title": "Source title",
      "url": "https://example.com/patches",
      "counts": [
        { "label": "RUS Patch", "count": 326 },
        { "label": "ENG Patch", "count": 300 }
      ],
    }
  ]
}
```

Each source has exactly one `url`. `sources` and `counts` are arrays; each source can have any number of labeled counters.
The top-level `updated` field is the index date; sources do not have their own date.
