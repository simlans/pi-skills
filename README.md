# Pi Skills Repository

A collection of reusable skills for Pi agents.

## Installation

### Option 1: Install a Single Skill
Copy the skill directory to one of Pi's skill paths:
```bash
# Example for the "commit" skill
mkdir -p ~/.pi/agent/skills/commit
cp -r skills/commit/* ~/.pi/agent/skills/commit/
```

### Option 2: Clone the Entire Repository
1. Clone the repository into your Pi skills directory:
   ```bash
   git clone https://github.com/your-username/pi-skills.git ~/.pi/agent/skills/pi-skills
   ```
2. Symlink the skills to your Pi configuration directory:
   ```bash
   ln -s ~/.pi/agent/skills/pi-skills/skills/* ~/.pi/agent/skills/
   ```
   
   **Quick setup from this directory** (if you're already in `pi-skills`):
   ```bash
   # Symlink all skills (run from the pi-skills directory)
   for skill in skills/*; do
     skill_name=$(basename "$skill")
     ln -sfn "$(pwd)/$skill" "~/.pi/agent/skills/$skill_name"
   done
   ```

### Option 3: Add as a Submodule (for Projects)
Add the repository as a submodule to your project:
```bash
git submodule add https://github.com/your-username/pi-skills.git .pi/skills
```

## Skills

| Skill Name | When to Use |
|------------|--------------|
| [commit](skills/commit/SKILL.md) | Generate semantic commit messages in Conventional Commits format (no emojis) and execute commits. Use when the user says "/commit" or asks to commit changes. |
