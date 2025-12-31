# Claude Code Windows Fixes

A collection of fixes for running Claude Code and its plugins on Windows.

## Table of Contents

- [Ralph Wiggum Plugin - Unix Commands Not Found](#ralph-wiggum-plugin---unix-commands-not-found)

---

## Ralph Wiggum Plugin - Unix Commands Not Found

### Problem

When using the Ralph Wiggum plugin on Windows, you may encounter errors like:

```
Plugin hook error: .../stop-hook.sh: line 10: cat: command not found
```

This happens because the plugin's hook scripts use Unix commands (`cat`, `sed`, `grep`, `jq`, `awk`, `perl`) that aren't available in the default Windows command environment.

### Prerequisites

You need **one** of the following installed:
- [Git for Windows](https://git-scm.com/download/win) (includes Git Bash) - **Recommended**
- Windows Subsystem for Linux (WSL)

### Solution

Add Git Bash's Unix utilities to your Windows PATH so Claude Code can access them.

#### Option 1: PowerShell Script (Recommended)

Run this in **PowerShell as Administrator**:

```powershell
$gitPath = "C:\Program Files\Git"
if (Test-Path $gitPath) {
    $newPath = "$gitPath\bin;$gitPath\usr\bin"
    $currentPath = [Environment]::GetEnvironmentVariable("Path", "User")
    if ($currentPath -notlike "*Git\bin*") {
        [Environment]::SetEnvironmentVariable("Path", "$currentPath;$newPath", "User")
        Write-Host "SUCCESS: Git Bash added to PATH. Please restart Claude Code."
    } else {
        Write-Host "Git Bash already in PATH"
    }
} else {
    Write-Host "ERROR: Git not found at $gitPath. Please install Git for Windows first."
}
```

#### Option 2: Manual PATH Configuration

1. Open **System Properties** > **Environment Variables**
   - Press `Win + R`, type `sysdm.cpl`, press Enter
   - Click **Advanced** tab > **Environment Variables**

2. Under **User variables**, select `Path` and click **Edit**

3. Add these two entries (adjust if Git is installed elsewhere):
   ```
   C:\Program Files\Git\bin
   C:\Program Files\Git\usr\bin
   ```

4. Click **OK** to save

### After Applying the Fix

**Important:** You must completely close and reopen Claude Code for the changes to take effect.

### Verification

To verify the fix worked, open a new Command Prompt and run:

```cmd
where cat
where grep
where sed
```

Each command should return a path like `C:\Program Files\Git\usr\bin\cat.exe`.

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Git not found at default path | Check your Git installation location and adjust the paths accordingly |
| Still getting errors after fix | Make sure you fully restarted Claude Code (not just the terminal) |
| PATH changes not taking effect | Log out and log back in to Windows, or restart your computer |

---

## Contributing

Feel free to add more Windows-specific fixes for Claude Code plugins by creating a PR.

## License

MIT License - Feel free to use and share.
