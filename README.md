# skill-library

Skills for some projects only. No agent loads them until you copy one into a project.

This repo is at `~/.agents/skill-library`. The `agents` repo setup (`~/.agents/setup.sh`) clones it there.

```bash
skill-ls                 # library skills, and the ones in this project
skill-add <name>         # copy into <project>/.claude/skills and <project>/.agents/skills
skill-rm <name>          # remove both copies
```

`~/.zshrc` loads these commands from `skill-tools.zsh`. Read the comments in that file for the details.
