# Initialize Git Repository and Commit

Initialize a new git repository and create an initial commit with all files.

## Task

Set up version control for the project with a comprehensive initial commit:

1. **Check Current Git Status**
   - Verify if git is already initialized
   - Check for existing .git directory
   - Warn if repo already exists

2. **Initialize Git Repository**
   ```bash
   git init
   ```

3. **Create .gitignore (if not exists)**

   **For Node.js/TypeScript projects:**
   ```gitignore
   # Dependencies
   node_modules/
   .pnp
   .pnp.js

   # Testing
   coverage/
   .nyc_output/

   # Build outputs
   dist/
   build/
   .next/
   out/

   # Environment
   .env
   .env.local
   .env.*.local

   # IDE
   .vscode/
   .idea/
   *.swp
   *.swo
   *~

   # OS
   .DS_Store
   Thumbs.db

   # Logs
   *.log
   npm-debug.log*
   yarn-debug.log*
   yarn-error.log*

   # Misc
   .cache/
   .temp/
   .tmp/
   ```

   **For Python projects:**
   ```gitignore
   # Python
   __pycache__/
   *.py[cod]
   *$py.class
   *.so
   .Python

   # Virtual environments
   venv/
   env/
   ENV/
   .venv/

   # Distribution
   dist/
   build/
   *.egg-info/

   # Testing
   .pytest_cache/
   .coverage
   htmlcov/

   # Environment
   .env
   .env.local

   # IDE
   .vscode/
   .idea/
   *.swp

   # OS
   .DS_Store
   ```

   **Universal additions:**
   ```gitignore
   # Secrets and credentials
   *.pem
   *.key
   *.cert
   credentials.json
   secrets.json

   # Backup files
   *.bak
   *.backup
   *.old
   ```

4. **Stage All Files**
   ```bash
   git add .
   ```

5. **Review What Will Be Committed**
   ```bash
   git status
   git diff --cached --stat
   ```

6. **Create Initial Commit**
   ```bash
   git commit -m "Initial commit

   - Initialize project structure
   - Add core configuration files
   - Set up development environment
   - Include documentation

   🤖 Generated with Claude Code (https://claude.com/claude-code)

   Co-Authored-By: Claude <noreply@anthropic.com>"
   ```

7. **Set Default Branch to main**
   ```bash
   git branch -M main
   ```

8. **Display Repository Status**
   ```bash
   git log --oneline
   git status
   echo "Repository initialized with $(git rev-list --count HEAD) commit(s)"
   ```

## Safety Checks

Before committing:
- [ ] No sensitive files (.env, *.key, credentials.json)
- [ ] .gitignore is comprehensive
- [ ] Large files reviewed (>1MB)
- [ ] Build artifacts excluded (node_modules, dist, etc.)
- [ ] OS-specific files excluded (.DS_Store, Thumbs.db)

## Warning Signs

Abort if:
- .git directory already exists (already initialized)
- .env or credentials files not in .gitignore
- node_modules or venv not in .gitignore
- File count > 10,000 (likely includes build artifacts)

## Post-Commit Actions

After successful commit:
1. Verify commit: `git log -1 --stat`
2. Check status: `git status`
3. Set up remote (if needed):
   ```bash
   git remote add origin <repository-url>
   git push -u origin main
   ```

## Expected Deliverables

- [ ] Git repository initialized
- [ ] Comprehensive .gitignore created
- [ ] All relevant files staged
- [ ] Initial commit created with descriptive message
- [ ] Default branch set to 'main'
- [ ] No sensitive files committed
- [ ] Repository ready for remote push

## Recommended Next Steps

1. **Set up remote repository:**
   ```bash
   # GitHub
   gh repo create <name> --private
   git remote add origin <url>
   git push -u origin main

   # Or manually
   git remote add origin https://github.com/username/repo.git
   git push -u origin main
   ```

2. **Configure git user (if not set globally):**
   ```bash
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

3. **Set up branch protection (on remote):**
   - Require pull request reviews
   - Require status checks to pass
   - Prevent force pushes

4. **Set up git hooks:**
   - Pre-commit: linting, formatting
   - Pre-push: tests
   - Commit-msg: conventional commits validation

## Quick Reference

```bash
# Initialize and commit
git init
git add .
git commit -m "Initial commit"
git branch -M main

# Set up remote and push
git remote add origin <url>
git push -u origin main

# Verify
git log --oneline
git remote -v
```
