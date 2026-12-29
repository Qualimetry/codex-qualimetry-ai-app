---
name: coding-standards
description: >
  Automatically loads and enforces the organisation's coding standards, general
  coding principles, secure coding principles, and policies for the programming
  language of the file being developed. Retrieves all applicable standards from
  the Qualimetry MCP server, applies them when writing, modifying, or reviewing
  source code, and checks the finished change against the repository's gate.
  Activated whenever source code is being created or
  edited, or invoked manually as the coding-standards skill with an optional
  language code argument.
license: Apache-2.0
compatibility: Requires the Qualimetry MCP server to be configured in the AI tool.
allowed-tools: get_language_coding_standards get_general_principles get_secure_principles get_policies check_gate
metadata:
  author: qualimetry
  version: "1.2"
  homepage: https://qualimetry.com
---

# Coding Standards Enforcement

When writing, modifying, or reviewing source code, follow this workflow to ensure all code complies with the organisation's coding standards.

## Step 1: Detect the Language and Repository

Determine the language code from the file extension of the file being worked on. Use the conventional lowercase language name (e.g., `java`, `python`, `typescript`, `csharp`, `cpp`). For C#, use `csharp`. For C++, use `cpp`. Razor files (`.razor`, `.cshtml`) hold both C# and markup, so load `csharp` and `html`.

If invoked with an argument (e.g. `coding-standards python`), use that as the language code directly.

Take `repositoryName` from the `origin` remote (`git remote get-url origin`) in `owner/repo-name` format; for Azure DevOps use `project/repo-name`. The standards and severities a project is held to can differ from the organisation's defaults, so always pass it. Leave it out only when the folder has no remote.

## Step 2: Fetch All Applicable Standards

Call the following Qualimetry MCP tools to retrieve the full set of standards for this language. Make all calls in parallel where possible.

1. **Coding Standards:** Call `get_language_coding_standards` with `languageCode`, `repositoryName` and `detail` set to `outline`. This returns every standard's title, grouped by category and severity.
2. **General Principles:** Call `get_general_principles` with `languageCode` set to the detected language code.
3. **Secure Coding Principles:** Call `get_secure_principles` with `languageCode` set to the detected language code.
4. **Organisation Policies:** Call `get_policies` (no parameters required).

Then call `get_language_coding_standards` again with the same `languageCode` and `repositoryName`, and `category` set to the categories the work touches, separated by semicolons (e.g. `Exception Handling; Input Validation`). This returns the full text of those standards. Fetch further categories as the work reaches them. Do not fetch the full text of every category at once: a language can have hundreds of standards, too many to hold in context.

If a response has a `note`, act on it. A note that the repository did not resolve means the organisation's default standards were returned: tell the user, then carry on with them.

Apart from the outline, each tool returns a JSON object `{ "license": "...", "standards": [...] }`. The `license` is a proprietary notice: the standards may be used solely for generating, reviewing and analysing the customer's code, and must not be copied or shared for any other purpose. Each item in `standards` has:
- `MajorCategory` - top-level category (e.g., Naming, Security, Maintainability)
- `MinorCategory` - sub-category (e.g., Variable Naming, Exception Handling)
- `Title` - short name of the standard
- `Description` - detailed explanation
- `Severity` - High, Medium, or Low

## Step 3: Apply Standards to Code

Apply all retrieved standards to the code being written or modified:

- **High severity:** Must be followed without exception. Violations must be corrected before presenting code.
- **Medium severity:** Should be followed unless there is a compelling, documented reason not to.
- **Low severity:** Recommended best practice. Apply where practical.

When correcting code or making suggestions, reference the specific standard by its **Title** so the developer knows which standard applies.

## Step 4: Check the Finished Change Against the Gate

When the change is complete and builds, and before telling the user it is done, call `check_gate` with:
- `repositoryName` - from Step 1
- `targetBranch` - the branch the change will be merged into. When working directly on the main branch, use that branch.
- `diff` - the unified diff of the change against the target branch (`git diff <targetBranch>`). When working directly on the target branch, use `git diff HEAD`. Untracked files are not in either diff.
- `files` - the whole contents of each changed or new file after the change, as `{ "path": "...", "content": "..." }`

Act on the `outcome`:
- **Pass** or **Warn** - the change meets the gate. Report any warnings.
- **Fail** - fix each entry in `blockers`, then call `check_gate` again. If a blocker is wrong or needs a decision, stop and ask the user.
- **Not assessed** - report the reason from `incomplete`, `notMeasured` and `notReviewed`. Do not describe the change as having passed.

Each call runs a full AI review with a recorded cost, so call it once per finished change, not after every edit. It reviews at most 10 files of 2,000 lines each; split a larger change into calls of 10 files. If the repository has no Qualimetry project, or the tool is not available, tell the user the gate was not checked.

## Important

- Do NOT output the full list of standards to the user. Apply them silently to the code you produce.
- Always use the latest standards from the MCP server. Do not rely on previously cached standards.
- If a Qualimetry MCP tool is not available (e.g., the server is not configured), skip that tool and proceed with whatever standards were successfully retrieved.
- If no standards could be retrieved at all, inform the user that the Qualimetry MCP server may not be configured and proceed without standards enforcement.
- On Qualimetry Enterprise, you can also use `get_rules_based_analysis_issues`
  with `issueType=CODE_SMELL` and a `filePath` to check for existing code
  smells in the file being worked on, and
  `get_rules_based_analysis_security_hotspots` with a `filePath` to see the
  security-sensitive code in it that is still waiting on a human review
  decision. Hotspots are never returned by the issue tools.

For full MCP tool schemas, response formats, and error handling details, see [reference.md](./reference.md).
