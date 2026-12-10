# Short name Specification
- **ID**: {spec-slug-id}
- **Type**: {feat/fix/chore}
- **Status**: Draft

Allowed status flow: Draft -> Approved -> Planned -> Coded -> Verified -> Released. A requested
revision of the same work reopens this file at Draft. While at Draft, each pending decision is
written where it applies as `[Pending P1] <the decision pending>`, `[Pending P2]`, and so on;
none may remain when the user authorizes the specification.

## Problem Description

{Short paragraph clearly outlining the problem that we aim to solve.}

### User Stories

{At most 3 user stories, from the user's perspective, in this form:}

- As {...}, I want to **{...}** so that {...}

## Solution Overview

### User/App interface

{API, pages, CLI commands, etc.}

### Model and logic

{Data models, business logic, rules, etc.}

### Persistence

{Database, file storage, remote service, etc.}

## Acceptance Criteria

{At most 9 criteria, in EARS format, that define when the specification is complete, each with
a stable ID, `AC1`, `AC2`, and so on:}

- **AC1**: EARS format
