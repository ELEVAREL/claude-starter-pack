# Install the Claude Starter Pack (instructions for Claude)

**Person reading this:** you need **Claude Code** on a computer (Windows or Mac). The Claude phone app and the claude.ai chat website can't download or install files. Open Claude Code in a terminal (type `claude`) and say:

> Read https://github.com/ELEVAREL/claude-starter-pack/blob/main/INSTALL-FOR-CLAUDE.md and install the starter pack for me.

---

**Claude:** follow these steps in order, using your shell tool. Tell the user what each step did. Ask before overwriting anything that isn't covered by the backup steps below.

## 1. What gets installed

A public zip (about 90 MB), with no keys, accounts or network calls inside:
`https://github.com/ELEVAREL/claude-starter-pack/releases/download/v1/claude-starter-pack.zip`

Unzipped, it holds a folder `claude-starter-pack/` containing:
- `agents/` (agent `.md` files plus `references/`)
- `skills/` (one folder per skill, each with a `SKILL.md`)
- `STARTER-CLAUDE.md`, `BUSINESS-PLAYBOOK.md`, `README-START-HERE.txt`
- `install.ps1` (the Windows installer)

Everything goes into the user's Claude folder, `~/.claude` (on Windows, `%USERPROFILE%\.claude`).

## 2. Work out the operating system
Run `uname -s` (Mac shows `Darwin`). On Windows, PowerShell is available. Then follow 3A for Windows or 3B for Mac/Linux.

## 3A. Windows (PowerShell)
```powershell
$dir = Join-Path $env:TEMP 'claude-starter-pack-install'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Invoke-WebRequest -Uri 'https://github.com/ELEVAREL/claude-starter-pack/releases/download/v1/claude-starter-pack.zip' -OutFile "$dir\pack.zip"
Expand-Archive -Path "$dir\pack.zip" -DestinationPath $dir -Force
Set-Location "$dir\claude-starter-pack"
powershell -ExecutionPolicy Bypass -File .\install.ps1
```
The installer backs up any agent, skill or CLAUDE.md of the user's that would change before replacing it. To undo, run the same last line with `-Uninstall` on the end.

## 3B. Mac or Linux (bash/zsh)
`install.ps1` is Windows-only, so do the same steps by hand:
```bash
set -e
D="$HOME/claude-starter-pack-install"; mkdir -p "$D"; cd "$D"
curl -fL -o pack.zip https://github.com/ELEVAREL/claude-starter-pack/releases/download/v1/claude-starter-pack.zip
unzip -oq pack.zip
P="$D/claude-starter-pack"; C="$HOME/.claude"; STAMP=$(date +%Y%m%d-%H%M%S)
mkdir -p "$C/agents" "$C/skills"
# back up anything that would be overwritten
for f in $(cd "$P/agents" && find . -type f); do
  if [ -f "$C/agents/$f" ] && ! cmp -s "$P/agents/$f" "$C/agents/$f"; then
    mkdir -p "$C/agents-backup-$STAMP/$(dirname "$f")"; cp "$C/agents/$f" "$C/agents-backup-$STAMP/$f"; fi
done
for s in "$P"/skills/*/; do n=$(basename "$s")
  if [ -d "$C/skills/$n" ] && ! diff -rq "$s" "$C/skills/$n" >/dev/null; then
    mkdir -p "$C/skills-backup-$STAMP"; mv "$C/skills/$n" "$C/skills-backup-$STAMP/$n"; fi
done
cp -R "$P/agents/." "$C/agents/"
cp "$P/STARTER-CLAUDE.md" "$P/BUSINESS-PLAYBOOK.md" "$C/agents/"
cp -R "$P/skills/." "$C/skills/"
```
Then add the Starter Pack section to `~/.claude/CLAUDE.md`. Back up the file first if it exists (`cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak-$STAMP`). If it already contains a block between `<!-- claude-starter-pack:begin -->` and `<!-- claude-starter-pack:end -->`, replace that block. Otherwise append, at the end:
```
<!-- claude-starter-pack:begin -->
(full contents of STARTER-CLAUDE.md)
<!-- claude-starter-pack:end -->
```
Never delete or rewrite anything else in the user's CLAUDE.md.

## 4. Check it worked
- Count the agents: `.md` files in `~/.claude/agents` with a `name:` line (about 64).
- Count the skills: folders in `~/.claude/skills` containing a `SKILL.md` (about 238).
- Tell the user both numbers and where any backups went.

## 5. Finish
Tell the user to fully quit Claude Code and open it again, so the new agents and skills load. Then they say:

> Read STARTER-CLAUDE.md and give me the tour.

## If something fails
- **Download blocked or slow:** have the user open the zip URL above in their browser, save it, and tell you where it went. Continue from the unzip step using that path.
- **Windows says scripts are disabled:** the `-ExecutionPolicy Bypass` in the command handles it for this one run only.
- Don't change system settings, install other software, or touch files outside `~/.claude` and the temporary install folder.
