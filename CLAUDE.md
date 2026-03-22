# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal professional website (stepanvalchyshyn.com) built with Astro. Four pages: landing, CV, consultancy, and contact. Supports light/dark theme toggle. Deployed as static files to S3.

## Architecture

- **Framework**: Astro (static site generator), outputs pure HTML/CSS/JS
- **Styling**: CSS custom properties for theming, scoped styles per component, no CSS preprocessor
- **Font**: Space Mono (Google Fonts)
- **Icons**: Inline Lucide SVGs
- **Form**: Formspree for contact form backend

### Directory Structure

- `src/pages/` — Astro pages (index, cv, consultancy, contact). File-based routing.
- `src/layouts/BaseLayout.astro` — Shared HTML shell with head, navbar, footer
- `src/components/` — Reusable components (Navbar, Footer, buttons, cards, etc.)
- `src/styles/theme.css` — Light/dark theme CSS custom properties
- `src/styles/global.css` — CSS reset, typography, base styles
- `public/` — Static assets (favicons, manifest, Google verification) copied as-is to dist/
- `.circleci/config.yml` — CI/CD: build with Astro, deploy dist/ to S3

## Build Commands

- `npm run dev` — Start dev server
- `npm run build` — Build static site to `dist/`
- `npm run preview` — Preview built site locally

## Deployment

Automatic via CircleCI on push to `master`. Build step runs `npm ci && npm run build`, then syncs `dist/` to `s3://stepanvalchyshyn.com/`.

## Theme System

Light mode is default. Dark mode activated via `data-theme="dark"` on `<html>`. Theme preference persisted in localStorage. Inline script in `<head>` prevents flash of wrong theme.

## Design Reference

The `design.pen` file contains the full design specification with all pages in both light and dark variants, plus reusable components.
