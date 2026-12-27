# Contributing to CDS

Thank you for helping. CDS is in pilot, so problems you hit in real use are the most useful thing you
can send.

## Report a problem or suggest an idea

[Open an issue](https://github.com/ramjawade/cds/issues/new/choose). For a change to the flow itself (the
steps, the approvals or the rules), open an issue before you write anything, so we can agree on it first.

## Change something

The plugin is in `plugins/cds`. Each skill is a folder in `skills/` with a `SKILL.md`. There is no build
step.

1. Fork the repository and make a branch.
2. Change the files. Write short, plain sentences: Claude and people both read them.
3. Check the plugin:

   ```
   claude plugin validate plugins/cds --strict
   ```

4. Try your change in a test project:

   ```
   claude --plugin-dir path/to/cds/plugins/cds
   ```

5. Open a pull request. Say what changes for the user and how you tried it.

If you change the picker or a template page, open it in a browser at 390, 768, 1024 and 1440 px, in light
and dark.

## Test cases

`plugins/cds/evals` holds test cases for the approval rules. `claude plugin eval plugins/cds` runs them.
They call a model, so they use your plan or cost money. You don't need to run them for a pull request.

## For maintainers

- The CDS document on claude.ai is the spec, and it is private. A change to the flow goes into it first,
  then into the skill files.
- Raise `version` in `plugins/cds/.claude-plugin/plugin.json` with every release, or people who already
  have CDS don't get the change. Add it to [CHANGELOG.md](CHANGELOG.md).
- Update this repository's pictures in `docs/images` when the picker or the flow changes.
