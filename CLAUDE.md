# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This repository is a **documentation-only agent skill** that provides comprehensive reference material for building Zalo Mini Apps — lightweight web applications running inside the Zalo super-app (a popular Vietnamese messaging platform). It contains no executable source code, no build system, and no tests. The entire value is in the structured Markdown documentation under `skills/`.

## Repository Structure

```
zalo-mini-app-skills/
├── CLAUDE.md                       # This file — AI assistant guidance
├── README.md                       # Installation & usage for end users
├── THIRD_PARTY_NOTICES.md          # License notices (MIT)
├── .gitignore                      # Ignores .DS_Store, __pycache__, .idea/, .vscode/
└── skills/
    └── zalo-mini-app/
        ├── SKILL.md                # Skill metadata, quick reference, entry point
        └── references/             # 15 detailed reference documents (~2,700 lines)
            ├── getting-started.md          # Setup, CLI, app-config.json, deploy
            ├── api-overview.md             # API import patterns, error handling, events
            ├── api-user.md                 # authorize, getUserInfo, getPhoneNumber
            ├── api-storage.md              # setItem, getItem, removeItem, clear
            ├── api-ui.md                   # showToast, navigation bar, routing
            ├── api-device.md               # Location, camera, QR, NFC, media
            ├── api-zalo.md                 # OA, chat, share, checkout SDK
            ├── zaui-overview.md            # 50+ components list, design tokens
            ├── zaui-layout.md              # App, Page, Header, BottomNavigation, Tabs
            ├── zaui-form.md                # Button, Input, Select, DatePicker, Switch
            ├── zaui-display.md             # Avatar, Calendar, Icon, List, Swiper
            ├── zaui-overlay.md             # Modal, Sheet, ActionSheet, Snackbar
            ├── design-guidelines.md        # Zalo colors, typography, spacing, UX
            ├── web-design-guidelines.md    # Accessibility, forms, animations, touch, i18n
            └── react-best-practices.md     # Waterfalls, bundle size, re-renders
```

## Key Concepts

### What This Skill Covers

The skill documents the full Zalo Mini App development stack:

- **ZaUI Components** (`zmp-ui`): 50+ React UI components — layout, form, display, and overlay categories
- **Zalo SDK APIs** (`zmp-sdk`): User authorization, storage, UI control, device access, Zalo platform integrations
- **Checkout SDK**: Payment integration for the Vietnamese market
- **Design System**: Zalo's color palette (#006AF5 primary), 4px spacing grid, typography scale, corner radii
- **CLI Tooling**: `zmp-cli` for project creation, dev server, and deployment
- **React Performance**: Waterfall elimination, bundle optimization (<10MB), re-render avoidance

### Tech Stack for Generated Projects

Projects built using this skill use:
- **React** as the framework
- **`zmp-ui`** for UI components (import from `"zmp-ui"`, CSS from `"zmp-ui/zaui.css"`)
- **`zmp-sdk`** for Zalo APIs (import from `"zmp-sdk/apis"`)
- **Vite** as the build tool (default)
- **`zmp-cli`** for project scaffolding and deployment

## Working with This Repository

### No Build, No Tests

There is no `package.json`, no build step, no linter, and no test suite. The repository contains only Markdown files. Validation is limited to ensuring documentation accuracy and correct Markdown formatting.

### File Naming Conventions

- Reference docs follow the pattern: `{category}-{subcategory}.md` (e.g., `api-user.md`, `zaui-form.md`)
- API docs are prefixed with `api-`
- Component docs are prefixed with `zaui-`
- Guidelines and best practices use descriptive names (`design-guidelines.md`, `react-best-practices.md`)

### SKILL.md is the Entry Point

`skills/zalo-mini-app/SKILL.md` is the main skill file that AI agents load. It contains:
- YAML frontmatter with `name` and `description` (used for skill activation triggers)
- Quick start commands
- Index of all reference documents
- Common code patterns

Changes to the skill's activation behavior or summary should go in SKILL.md. Detailed API/component documentation goes in the corresponding `references/` file.

### Content Conventions

When editing or adding documentation:

1. **Code examples use JSX/JavaScript** — all component examples are React-based
2. **Imports follow Zalo SDK patterns**: `import { apiName } from "zmp-sdk/apis"` and `import { Component } from "zmp-ui"`
3. **Error handling uses `AppError`**: `import { AppError } from "zmp-sdk"`
4. **Design tokens are specific**: primary blue `#006AF5`, spacing in 4px units, radius 8px for buttons / 12px for cards / 16px for modals
5. **Performance budgets**: bundle <10MB, first load <3 seconds
6. **Vietnamese market context**: payment APIs, Zalo-specific social features (OA follow, chat, share)

### Adding New Documentation

1. Create a new `.md` file in `skills/zalo-mini-app/references/`
2. Follow the existing naming convention (`{category}-{topic}.md`)
3. Add a reference link in `SKILL.md` under the appropriate section
4. Update `README.md` skill structure diagram if adding a new category

## Common Tasks

### Updating API Documentation
Edit the relevant `api-*.md` file in `references/`. Ensure code examples include proper imports and error handling patterns with `AppError`.

### Adding ZaUI Components
Add component documentation to the appropriate `zaui-*.md` file (layout, form, display, or overlay). Include: component name, import statement, key props, and a JSX usage example.

### Updating Design Tokens
Edit `references/design-guidelines.md` for Zalo-specific tokens or `references/zaui-overview.md` for the component-level design token reference.

### Modifying Skill Activation
Edit the YAML frontmatter `description` field in `skills/zalo-mini-app/SKILL.md`. The description determines when AI agents automatically activate this skill.

## External References

- Zalo Mini App Docs: https://miniapp.zaloplatforms.com/documents/
- Mini App Center: https://miniapp.zaloplatforms.com/
- Zalo for Developers: https://developers.zalo.me/
- Agent Skills Specification: https://agentskills.io/specification
