---
name: google-search-console
description: Use Google Search Console MCP tools for first-party GSC properties, performance, indexing, URL inspection, and sitemap workflows.
---

# Google Search Console

Use this skill when the user asks Codex to work with Google Search Console, GSC properties, search performance from GSC, indexing status, URL inspection, or sitemaps.

This plugin is for first-party Search Console data. Do not treat it as a general marketing-data, backlink, keyword-volume, or SERP database.

## Operating Rules

1. Start by calling `get_capabilities` when the tool surface, authentication state, or enabled write mode is unclear.
2. Call `list_properties` before property-specific work unless the user supplied an exact `site_url`.
3. Preserve the exact `site_url` returned by Search Console, including `sc-domain:` domain properties and trailing slashes on URL-prefix properties.
4. Default to read-only reporting and inspection tools.
5. Do not call `submit_sitemap`, `add_site`, `delete_site`, or `delete_sitemap` unless the user explicitly asks for that action and the server reports the required write or destructive mode is enabled.
6. If authentication is missing, explain the required credential environment variable instead of attempting unrelated fallbacks.

## Common Workflows

- Property discovery: `get_capabilities`, then `list_properties`.
- Performance summary: `list_properties`, then `get_performance_overview`, `compare_search_periods`, or `get_search_analytics`.
- Indexing review: use `get_search_analytics` for important pages, then `batch_url_inspection` or `check_indexing_issues`.
- Sitemap review: use `get_sitemaps`, `list_sitemaps_enhanced`, or `get_sitemap_details`.

## Safety Boundary

The bundled server defaults to read-only Search Console OAuth scope. `GSC_ALLOW_WRITE=true` is required for sitemap submission. `GSC_ALLOW_DESTRUCTIVE=true` is required for property add/delete and sitemap deletion.
