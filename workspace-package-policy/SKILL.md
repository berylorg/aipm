---
name: workspace-package-policy
description: Apply generic workspace/package boundaries, manifests, filesystem and ignore policies, local environment facts, package design/rigor, API/test conventions, and source organization.
---

# Workspace Package Policy

## Core Rule

Use this vocabulary unless a project explicitly declares another one:

- Workspace project: an independently packageable, publishable, deployable, or reusable local artifact.
- Subproject: a non-root workspace project.
- Aggregating directory: a directory that is not itself a workspace project but contains workspace projects.
- Module: a language-level implementation module or source file.

Treat each workspace project as an owned boundary. Enduring shared constraints that implementation cannot convey between sibling projects belong in the owning system doc, not in one sibling's package docs. User-visible shared behavior belongs in the owning feature doc. Use parent or root design docs only when the project explicitly declares them as authority.

## Discover The Boundary

Before changing a package or workspace:

1. Read project instructions and root manifests.
2. Identify workspace projects, subprojects, aggregating directories, generated directories, vendored dependencies, and ignored paths.
3. Find applicable package-level `doc/design.md` or API docs.
4. Determine whether the change affects one project, sibling projects, shared infrastructure, or root orchestration.
5. Consult relevant system docs when a technical decision crosses package boundaries, relevant feature docs when user-visible behavior is affected, and parent/root docs only when the project declares them.

## Filesystem Policy

Honor `.gitignore` files and rules when doing anything with the project's filesystem.

Environment-specific facts that are only true for one local agent or machine go in `ENV.md`. `ENV.md` must not be committed to version control. If `ENV.md` is discovered to be part of VCS, stop and treat it as a fatal error.

Respect generated code, vendored code, lockfiles, and ignored paths according to project policy.

For temporary execution files, follow `agent-workspace`'s task artifact layout and
lifecycle: default to `.aipm/tasks/<name>/` unless the project declares another location. Ensure
`.aipm/tasks/` is ignored by version control and excluded from project documentation indexing when
creating or integrating this storage. Do not ignore the whole `.aipm/` root if it contains durable
project material, or relocate existing artifacts merely to adopt the default.

## Package-Level Design

Package design docs are optional. Preserve only lasting local obligations and consequential
rationale that code, tests and other authorities cannot reliably convey. A compatibility promise
may qualify where a list of exported types would duplicate code. Omit empty templates.
Use `engineering-rigor` to resolve coverage and declare only distinct local requirements.
Required API documentation and executable checks remain applicable.

Do not define internal policy for dependencies or behavior policy for consumers unless the package boundary owns that contract.

When normative package authority is split across `doc/design.md` and supplemental files, apply the
`project-doc-authority` skill's authority-decomposition workflow before redistributing contracts.
Keep `doc/design.md` as the routing and shared-rule entry point, link each normative supplement with
its bounded role, and validate that package work can selectively read a complete applicable
contract. Adding a purely illustrative file without redistributing authority does not require that
workflow.

## API And Tests

Keep public surfaces discoverable according to project convention:

- Update package entry-point docs, examples, generated docs, README sections, or API references when the public boundary changes.
- Place tests where the project expects them for unit, integration, end-to-end, or package-boundary coverage.
- Use the project's required test runner and verification commands.
- Match test breadth to risk, shared behavior, and user-facing impact.

Use ecosystem-specific skills for language-specific dependency centralization, manifest conventions, or test runner choices.

## Source Organization

Source files that exceed roughly 500 lines should be split into focused internal modules when reasonably possible, while preserving public API shape and behavior.

Split only when it reduces real maintenance risk and fits the current task. Prefer existing module, package, system, or feature boundaries. Keep private helpers near their owning behavior and avoid unrelated refactors.
