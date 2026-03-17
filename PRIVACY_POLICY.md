# Privacy Policy — Tabs at a Glance

**Last updated:** March 17, 2026

## Overview

Tabs at a Glance is a browser extension that visually identifies your tabs by environment, project, or any custom context. This policy explains what data the extension accesses and how it handles that information.

## Data Collection

**Tabs at a Glance does not collect, transmit, or store any personal data on external servers.**

All data stays on your device and within your browser profile.

## Data the Extension Accesses

| Data | Purpose | Storage |
|------|---------|---------|
| **Tab URLs and titles** | Match against your rules to apply visual indicators | In-memory only (not persisted) |
| **Tab favicons** | Display favicons in the side panel and apply favicon overlays | In-memory only |
| **Bookmarks** | Search your bookmarks via the command palette's unified search | Read-only, not persisted |
| **Browsing history** | Search and browse history via the command palette and side panel | Read-only, not persisted |
| **User-created rules** | Your custom URL matching rules and indicator preferences | Chrome local storage (device only) |
| **Workspace snapshots** | Tab URLs and titles when you explicitly save a workspace | Chrome local storage (device only) |
| **Extension preferences** | Theme, indicator style, and UI preferences | Chrome sync storage (synced across your signed-in devices via your Google account) |

## What the Extension Does NOT Do

- ❌ Does not collect analytics or telemetry
- ❌ Does not track browsing history
- ❌ Does not send any data to external servers
- ❌ Does not use cookies
- ❌ Does not display ads
- ❌ Does not sell or share data with third parties
- ❌ Does not access page content, form data, or passwords

## Permissions Explained

| Permission | Why it's needed |
|-----------|----------------|
| `activeTab` | Read the current tab's URL to apply matching rules |
| `tabs` | List all open tabs for the side panel, command palette, and tab management |
| `scripting` | Inject content scripts for favicon overlays and page indicators |
| `storage` | Save your rules, preferences, and workspace snapshots locally |
| `favicon` | Access tab favicon URLs for display in the side panel |
| `sidePanel` | Register the side panel UI for the hierarchical tab tree view |
| `sessions` | Restore recently closed tabs via the "Undo close" feature |
| `bookmarks` | Search bookmarks in the command palette's unified search |
| `history` | Search and browse browsing history in the command palette and side panel |
| `tabGroups` | Group, ungroup, rename, and recolor tab groups via the command palette |
| `system.display` | Display-aware window positioning for the split-view command |
| `host_permissions: <all_urls>` | Apply visual indicators to tabs on any website |

## Chrome Sync

When Chrome Sync is enabled, your extension **preferences only** (not rules or workspaces) are synced across devices using Chrome's built-in sync infrastructure. This data is encrypted in transit and at rest by Google.

## Data Deletion

All extension data can be deleted by:
1. Uninstalling the extension (removes all local and synced data)
2. Clearing extension storage via `chrome://settings/content/all` → Tabs at a Glance → Clear data

## Open Source

This extension is open source under the MIT license. You can inspect the full source code at [github.com/kunokdev/tabs-at-a-glance](https://github.com/kunokdev/tabs-at-a-glance).

## Contact

For privacy questions or concerns, contact: **hi@kunok.dev**

## Changes

Any changes to this privacy policy will be reflected in the extension's GitHub repository and the "Last updated" date above.
