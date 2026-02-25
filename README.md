# Betates Storage

Storage repository for Betates Lua scripts.

This repository is used to store script files that are served through the Betates platform.

## Migration from D1

Scripts are migrated from Cloudflare D1 database to GitHub Releases to avoid CPU timeout issues with large files.

## Structure

- Each release contains all active scripts
- Scripts are stored as release assets
- Download URLs are stored in D1 database for quick lookup
