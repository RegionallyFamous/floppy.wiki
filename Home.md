# Floppy Wiki

This wiki is the technical home for Floppy.

The root project README is intentionally marketing-only. Use this wiki for architecture, security, sync behavior, WordPress plugin internals, macOS app details, development checks, and release work.

## Pages

- [Technical Architecture](Technical-Architecture)
- [WordPress Plugin](WordPress-Plugin)
- [macOS App](macOS-App)
- [Security and Sync](Security-and-Sync)
- [Development and Release](Development-and-Release)

## Product Goal

Floppy turns a WordPress site into a private, owner-controlled file home with a macOS companion app. The v1 target is personal and small-team private files, with production readiness tested toward 100k files per site.

## Current Distribution Strategy

Floppy starts with GitHub-hosted releases:

- The Mac app can guide a user through installing or activating the WordPress plugin from GitHub.
- WordPress.org readiness remains a future packaging lane.
- The software should never require a third-party file storage service.

## Current Production Readiness Themes

- private-by-default file serving
- scoped device tokens
- sanitized sync payloads
- custom indexed metadata tables
- cursor-based sync and listing
- quota and limit enforcement
- diagnostics and repair tooling
- Finder-native macOS behavior
- clear export and restore paths
