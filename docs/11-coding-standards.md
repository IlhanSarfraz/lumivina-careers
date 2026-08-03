# Coding Standards

## Goals

Write code that is clean, readable, maintainable, and easy for others to understand.

## General Rules

- Write self-explanatory code.
- Keep methods small and focused.
- Avoid duplicate code.
- Follow SOLID principles.
- Prefer composition over inheritance.

## Naming Conventions

### Classes

PascalCase

Example:

UserService

### Methods

PascalCase

Example:

GenerateResume()

### Variables

camelCase

Example:

resumeId

### Constants

UPPER_CASE

Example:

MAX_FILE_SIZE

## API

- Use RESTful naming.
- Return proper HTTP status codes.
- Validate all input.
- Never expose internal exceptions.

## Database

- Singular entity names
- Primary Key: Id
- Foreign Key: EntityId

## Git

Branch format:

feature/authentication

feature/resume-builder

bugfix/login

hotfix/api

## Commit Messages

Examples:

feat: add resume upload

fix: resolve login issue

refactor: simplify AI service

docs: update roadmap

test: add authentication tests

## Pull Requests

Every PR should:

- Build successfully
- Include a clear description
- Be reviewed before merging