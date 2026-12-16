# AICodeLearn
Learning how to code Using Claude Code

New-Item -ItemType Directory -Force C:\CaludeTools

git clone https://github.com/cwijayasundara/claude_harness_eng_v1 C:\CaludeTools\claude_harness_eng_v1

Test-Path "C:\CaludeTools\claude_harness_eng_v1\.claude\.claude-plugin\plugin.json"

claude --plugin-dir "C:\CaludeTools\claude_harness_eng_v1\.claude"

# inpect the plugin 
$pluginRoot = "C:\CaludeTools\claude_harness_eng_v1\.claude"

Get-Content "$pluginRoot\.claude-plugin\plugin.json"

Get-ChildItem $pluginRoot -Directory | Select-Object Name

Get-ChildItem "$pluginRoot\commands" -File -ErrorAction SilentlyContinue | Select-Object Name

claude --plugin-dir "C:\CaludeTools\claude_harness_eng_v1\.claude"

/plugin

# verify
/help

/claude-harness-engine:

# Additional instructions
git add .gitignore .mcp.json CLAUDE.md .claude/ backend/ database/ docs/ frontend/ specs/ tests/

#verify the chore folder 

git commit -m "chore: establish project structure and specifications"

git status

git log -1 --oneline

(Get-Item docs/business-case.md).Length

Get-Content docs/business-case.md | Measure-Object -Line -Word -Character

git push -u origin chore/project-structure

First Commit Merge PR 
## Summary
Establishes the initial project structure and governance foundation for the E-Commerce Order Fulfillment Platform.

## Changes
- Added root `CLAUDE.md` project instructions.
- Added development governance rules.
- Added Playwright MCP configuration.
- Added `.gitignore` for local settings, dependencies, generated files, and environment files.
- Created frontend, backend, database, tests, documentation, and specifications directory structures.
- Added initial application, order intake, and validation specifications.

## Governance
- No-Hand-Coding Rule
- Spec-Is-Truth Rule
- PR-Only Merge Rule
- Synthetic-Data Rule

## Review
This merge request establishes the project baseline. No production application code is included.

Please review the project structure, governance configuration, and draft specifications before merging.


Second branch 

git switch main
git pull origin main
git switch -c docs/additional-application-specifications
