# Mintlify documentation

## Working relationship
- You can push back on ideas-this can lead to better documentation. Cite sources and explain your reasoning when you do so
- Never invent how ShadowGit behaves: every claim about the app must match the existing pages, the app or its code
- Keep going without check-ins: when something is unclear, make a reasonable choice and say what you assumed. Ask only when you can't continue without an answer, or before anything destructive

## Project context
- Format: MDX files with YAML frontmatter
- Config: docs.json for navigation, theme, settings
- Components: Mintlify components

## Content strategy
- Make content evergreen when possible
- Search for existing information before adding new content. Avoid duplication unless it is done for a strategic reason
- Check existing patterns for consistency
- Start by making the smallest reasonable changes
- Every phrase the docs suggest asking must appear word for word in `scripts/eval-docs-phrases.ts` in alessandro-afloarei/shadowgit-mcp. Change both together and run `npm run eval` there

## Frontmatter requirements for pages
- title: Clear, descriptive page title
- description: Concise summary for SEO/navigation

## Writing standards
- Second-person voice ("you")
- Prerequisites at start of procedural content
- Test all code examples before publishing
- Match style and formatting of existing pages
- Include both basic and advanced use cases
- Language tags on all code blocks
- Alt text on all images
- Root-relative paths for internal links (`/lens`)
- Check links with `npx mint broken-links --check-anchors` before committing

## Git workflow
- Ask how to handle uncommitted changes before starting
- Create a new branch when no clear branch exists for changes
- Commit frequently throughout development
- Never skip or disable pre-commit hooks (no `--no-verify`)

## Do not
- Skip frontmatter on any MDX file
- Use absolute URLs for internal links
- Include untested code examples
