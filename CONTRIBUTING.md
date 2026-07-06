# Contributing

This framework is open for contributions. Here's how to help:

## Adding Agent Personas
New agents go in `framework/agents/` with the standard frontmatter format. Each agent needs: identity, communication style, structured question trees, output artifacts, and quality gate. If the agent introduces a new phase, add a matching task in `framework/tasks/` and a Claude Code command wrapper in `.claude/commands/` so it stays invocable.

## Adding Case Studies
Applied examples go in `examples/[company-industry]/README.md`. A complete case study should demonstrate all six phases of the framework applied to a real or realistic product ecosystem. If the study analyzes a real company you are not affiliated with, it must open with a disclaimer stating the analysis is illustrative and built from public information only.

## Improving Templates
Templates in `templates/` should be fill-in-the-blank with clear guidance on what goes in each field. When modifying templates, ensure they match the output specifications in the corresponding agent persona.

## Reporting Issues
Use GitHub Issues to report problems, suggest improvements, or request new features.
