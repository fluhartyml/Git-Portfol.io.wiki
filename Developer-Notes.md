# Developer Notes — Git Portfol.io

> Synced from GitPortfolioDeveloperNotes.swift — this page mirrors the in-project developer notes.

---

## What This App Is

A CMS (Content Management System) for GitHub Pages portfolios. No Claude, no terminal, no HTML knowledge needed. The user opens the app, fills in forms, manages projects and blog posts, and the app generates and pushes the HTML.

Two user types:
1. **Power user** — existing portfolio, edit pages, manage blog, push updates
2. **New user** — starts from template, fills in info, app generates everything

Template: fluhartyml/fluhartyml.github.io (Michael's portfolio) stripped of personal info, offered as a starter.

---

## Versioned Roadmap

### v1.0 — CMS MVP

**Onboarding:** Welcome → Choose existing repo or clone template → GitHub sign-in (PAT or skip) → Confirm connection

**Profile Editor:** Name, bio, tagline, email, background image, favicon, social links, Tawk.to ID, CNAME

**Project Manager:** List/add/edit/remove projects, screenshots, App Store/GitHub links, generates HTML

**Blog Manager:** 4 categories, add/edit/remove posts, rich text or markdown editor, auto-updates listings

**File Browser:** Sidebar, code editor with syntax highlighting

**Live Preview:** WebView, auto-refresh on save

**Git Operations:** Status, diff, commit, push, pull

**Credentials Editor:** Education, work, certifications with image picker

### v1.1 — Polish

Undo/redo, search, git log viewer, diff viewer, multiple repos, theme customization

### v1.2 — Advanced

Custom templates, demo page builder, SEO editor, analytics, bulk image optimization, ZIP export

---

## Project Info

| | |
|---|---|
| **Developer** | Michael Lee Fluharty |
| **Engineered with** | Claude by Anthropic |
| **Platform** | macOS 14+ |
| **Distribution** | Self-distribution |
| **License** | GPL v3 |
| **Bundle ID** | com.nightgard.Git-Portfol-io |
