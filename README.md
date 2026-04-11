# paperclip-agents

Reusable Paperclip agent definitions, local specialty skills, and portability artifacts for my multi-agent setup.

## What This Repo Contains

- `agents/`
  - The live Paperclip-facing agent wrappers.
  - These are the `AGENTS.md` files the runtime reads for each role.
  - They are written as reusable company roles, not one-project-only prompts.
- `skills/local/`
  - The local specialty skills each Paperclip agent depends on.
  - These are the role-specific reasoning and workflow files imported into the Paperclip company skill library.
- `AGENT_LIBRARY.md`
  - Human-readable map of the current roster, source skills, and purpose of each role.
- `portable-package/`
  - Export/import artifacts for recreating the roster in another Paperclip company later.
  - `bundle.inline.json` is the exported inline source bundle.
  - `import.preview-template.json` is a ready starting point for import preview/apply.

## What I Intentionally Did Not Commit

- Live Paperclip instance databases
- Project issues or project workspaces
- Generated preview result files
- Bundled upstream Paperclip skills copied from the Paperclip repo

Those can be regenerated or are provided by Paperclip itself.

## How This Repo Relates To Paperclip

This repo is the version-controlled source of truth for:

- the reusable Paperclip wrappers in `agents/`
- the local specialty skills in `skills/local/`
- the portability artifacts used to recreate the roster elsewhere

The current live Paperclip company still exists under the local Paperclip instance, but changes to the wrappers or local skills should be tracked here.

## Typical Workflow

1. Update the role wrapper in `agents/<agent-slug>/AGENTS.md`
2. Update the matching specialty skill in `skills/local/<skill-slug>/SKILL.md` when needed
3. Commit the change here
4. Sync the updated files back into the live Paperclip company if needed

## Importing Into Another Company

Use the files in `portable-package/` as the portability layer.

High-level flow:

1. Start the local Paperclip server
2. Use `portable-package/bundle.inline.json` as the import source
3. Use `portable-package/import.preview-template.json` as the starting payload
4. Run import preview first
5. Apply the import into a new company when the preview looks right

## Notes

- The current agent names still use the `TTM` naming from the live company.
- Their operating behavior is now project-neutral and reusable across projects.
- If I later want a fully neutral company seed, this repo is the right place to evolve it.
