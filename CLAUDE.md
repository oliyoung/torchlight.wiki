# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Type
This is a documentation/wiki repository for the congenial-carnival coaching platform. It contains markdown files with project context, product narratives, and planning documents rather than source code.

## Key Context Files
- **Project-Context.md**: Comprehensive technical overview of the actual codebase architecture, data models, and implementation details
- **Prompt.md**: Product assistant role definition for understanding platform entities and workflows  
- **FAQ.md**: User-facing questions about platform capabilities and use cases
- **Internal-Product-Narrative-(Working-Backwards-Style).md**: Product vision and customer benefits

## Working with this Repository
- All files are markdown documentation
- No build, test, or development commands are needed
- Changes should maintain consistency with the established product vision
- When referencing the actual codebase architecture, always refer to Project-Context.md as the authoritative source

## Project Overview
congenial-carnival is a coaching support platform that:
- Tracks athlete progress through Goals, Session Logs, and Training Plans
- Uses GraphQL backend with sophisticated repository patterns
- Integrates AI features for session summarization and plan generation
- Built with Next.js, Supabase Auth, and Shadcn UI components
- Actual codebase uses `/app` and `/components` directories (not `/src`)