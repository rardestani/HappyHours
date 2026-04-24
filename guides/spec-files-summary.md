# Spec Files Summary

This summary explains how to write feature spec files for Spec-Driven Development.

## What a spec file is

A spec file is written for one feature before implementation starts.

Its purpose is to:
- turn a roadmap item into a clear feature contract
- give the agent focused context
- make implementation easier to review and validate

## What a feature spec should contain

A good feature spec usually has three parts.

### 1. Plan
Include:
- Feature scope
- Approach
- Sequence of work

Example:
- "Implement a homepage that confirms the app is running."
- "Create the route, render the page, and verify the app starts successfully."

### 2. Requirements
Include:
- Expected behavior
- Important technical constraints
- Rules the agent must follow

Example:
- "Homepage must show the product name and a short description."
- "Use strict TypeScript."
- "Do not add authentication in this feature."

### 3. Validation
Include:
- How success will be checked
- Manual checks or tests
- Conditions for accepting the feature

Example:
- "Run the app locally and open the homepage."
- "Confirm the page loads without errors."
- "Confirm the title and description are visible."

## Storage options

A team can store feature specs in either format.

### Option A: one file per feature

Example:
- `specs/features/homepage.md`

Suggested structure:

```md
# Homepage Feature

## Plan
...

## Requirements
...

## Validation
...
```

### Option B: multiple files per feature

Example:
- `specs/features/homepage/plan.md`
- `specs/features/homepage/requirements.md`
- `specs/features/homepage/validation.md`

Both approaches are valid. One file is simpler for small projects.

## Writing tips

- Write the spec before coding
- Keep it feature-specific, not project-wide
- Include constraints that matter, not tiny implementation details
- Review and fix the spec before implementation starts
- If implementation reveals a missing requirement, update the spec too
- Store spec files in Git so you can see which spec version produced which code

## Relationship to constitution files

- Constitution files describe the project-wide rules and direction
- Spec files describe one feature at a time
- The constitution gives the big picture
- The feature spec gives the immediate contract for implementation
