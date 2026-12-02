# Agent Workflow Kit

Agent Workflow Kit gives your AI coding assistant a checklist for working on your project. It helps the assistant understand what you want, make the change, check that it works, and tell you what it did.

Say you ask, “Add a search box to my recipe app.” The kit gives your assistant instructions to read the project first, make the change, try a few searches, and tell you what passed.

## Try it

1. Open a terminal in your copy of `agent-workflow-kit`. You'll need Python 3.9 or newer on macOS or Linux.
2. Run this command. Replace `/path/to/my-project` with the folder where your code lives or where you want to start a project.

   ```sh
   python3 scripts/install.py /path/to/my-project
   ```

3. If the folder already has files, read the preview in `INSTALL-FOLLOWUP.md`. When you're ready, run the same command with `--apply` at the end to add the missing setup files.
4. Open your project in Codex or Cline and try this prompt.

   > Read AGENTS.md first. Help me make one small change to this project. Check that it works and tell me what you checked.

`AGENTS.md` is the checklist your assistant reads. `config/workspace-config.yml` holds your project settings. `INSTALL-FOLLOWUP.md` explains any setup that still needs your attention.

For upgrades, removal, optional skills, and team code reviews, see the [setup and reference guide](docs/setup-and-reference.md).
