# Agent Guide: mockwire

## Summary
Single-file HTTP mock server from a YAML spec — instant startup for deterministic agent testing and frontend dev.

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
A single Node.js or Python CLI script that reads a YAML/JSON spec defining endpoints, methods, and canned responses. Listens on a configurable port, matches incoming requests (with wildcard path support), and returns configured responses with proper headers. Features: configurable response delays (simulate latency), response templating ($isoTimestamp, $randomInt), and optional request logging. Key libs: Python (http.server + PyYAML) or Node.js (express + js-yaml). Accept spec path as first arg and optional --port flag. Acceptance: 'mockwire spec.yml' starts server, curl returns configured responses, latency flag works, wildcard paths match correctly.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
