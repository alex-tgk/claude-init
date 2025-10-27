---
description: Download a specific folder from a GitHub repository to a local path
args:
  - name: github_url
    description: The GitHub URL to the folder (e.g., https://github.com/user/repo/tree/main/path/to/folder)
  - name: local_path
    description: The local path where the folder should be downloaded
---

You are tasked with downloading a specific folder from a GitHub repository to a local path.

## Input Parameters

You will receive two parameters:
1. **github_url**: {{github_url}} - The full GitHub URL to the folder (e.g., https://github.com/anthropics/skills/tree/main/artifacts-builder)
2. **local_path**: {{local_path}} - The local destination path where the folder should be downloaded (e.g., ./.claude/skills/artifacts-builder)

## Instructions

Follow these steps to download the GitHub folder:

### 1. Parse the GitHub URL

Extract the following components from the GitHub URL:
- Repository owner
- Repository name
- Branch name (usually 'main' or 'master')
- Folder path within the repository

Expected URL format: `https://github.com/{owner}/{repo}/tree/{branch}/{folder-path}`

### 2. Create a Temporary Directory

Create a temporary directory to perform the sparse checkout operation.

### 3. Use Git Sparse Checkout

Execute the following git commands to download only the specific folder:

```bash
# Create temp directory
TEMP_DIR=$(mktemp -d)
cd "$TEMP_DIR"

# Initialize git and set up sparse checkout
git init
git remote add origin https://github.com/{owner}/{repo}.git
git config core.sparseCheckout true

# Specify the folder to download
echo "{folder-path}/" >> .git/info/sparse-checkout

# Pull only the specified folder
git pull --depth=1 origin {branch}

# Move the folder to the destination
mkdir -p {local_path_parent}
mv {folder-path} {absolute_local_path}

# Clean up temp directory
cd -
rm -rf "$TEMP_DIR"
```

### 4. Alternative Method (if sparse checkout fails)

If git sparse checkout doesn't work, use a web-based approach:

1. Navigate to the GitHub folder URL using a browser automation tool
2. Identify all files and subdirectories in the folder
3. For each file:
   - Fetch the raw content from `https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{file-path}`
   - Write it to the corresponding local path
4. Recursively process subdirectories

### 5. Verify the Download

After downloading:
- List the contents of the local path to confirm files were downloaded
- Report the number of files and directories downloaded
- Show a summary of what was downloaded

## Error Handling

Handle these potential errors:
- Invalid GitHub URL format
- Repository doesn't exist or is private
- Folder path doesn't exist in the repository
- Permission issues with local path
- Network connectivity issues

## Output

Provide a clear summary including:
- What was downloaded (repository, branch, folder)
- Where it was saved locally
- Number of files/folders downloaded
- Any errors or warnings encountered

Now proceed to download the folder from the GitHub URL to the local path.
