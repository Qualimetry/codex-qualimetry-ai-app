# Coding Standards Reference

## MCP Tools

### get_language_coding_standards

Retrieves language-specific coding standards. A language can have hundreds, so call first with `detail` set to `outline`, then with `category` for the full text of the categories the work touches.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `languageCode` | string | Yes | Conventional lowercase language name derived from the file extension (e.g., `java`, `csharp`, `typescript`, `python`, `cpp`). Use `csharp` for C# and `cpp` for C++. An unsupported code is refused with the list of supported ones. |
| `repositoryName` | string | No | The repository name, e.g. `owner/repo-name`. Returns the standards and severities its project is held to; without it, the organisation's default set. |
| `analysisName` | string | No | The analysis project name for mono-repo disambiguation. **Qualimetry Enterprise only.** |
| `staging` | boolean | No | Set to `true` to use the repository's Staging analysis project. **Qualimetry Enterprise only.** |
| `category` | string | No | Major or minor category names from the outline, separated by semicolons. Leave empty for every category. |
| `severities` | string | No | Comma-separated: `High`, `Medium`, `Low`. Leave empty for all. |
| `detail` | string | No | `full` (default) or `outline`. |

**Returns:** JSON object `{ "license": "...", "note": "...", "standards": [CodingStandard] }`. `note` is present only when there is something to act on: the repository did not resolve, or the language has no standards.

With `detail` set to `outline`: `{ "license": "...", "note": "...", "standardsCount": 636, "outline": [{ "MajorCategory": "...", "MinorCategory": "...", "High": ["title"], "Medium": ["title"], "Low": ["title"] }] }`.

### get_general_principles

Retrieves general coding principles for a language.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `languageCode` | string | Yes | Same convention as above |

**Returns:** JSON object `{ "license": "...", "standards": [CodingStandard] }`.

### get_secure_principles

Retrieves secure coding principles for a language.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `languageCode` | string | Yes | Same convention as above |

**Returns:** JSON object `{ "license": "...", "standards": [CodingStandard] }`.

### get_policies

Retrieves all organisation-wide coding policies.

**Parameters:** None.

**Returns:** JSON object `{ "license": "...", "standards": [CodingStandard] }`.

### check_gate

Reviews working changes against the repository's gate, as the pull request will be reviewed. Each call runs a full AI review and its cost is recorded.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `repositoryName` | string | Yes | The repository name, e.g. `owner/repo-name` |
| `targetBranch` | string | Yes | The branch the change will be merged into |
| `diff` | string | No | Unified diff against the target branch. Gives the changed lines. |
| `files` | array | No | `{ "path", "content" }` for each changed file, with its whole contents after the change. Without a diff, every line counts as changed. |
| `analysisName` | string | No | The analysis project name for mono-repo disambiguation. **Qualimetry Enterprise only.** |
| `staging` | boolean | No | Set to `true` to use the repository's Staging analysis project. **Qualimetry Enterprise only.** |

**Limits:** 10 files of 2,000 lines each. Files over the limit make the outcome `Not assessed`.

**Returns:** JSON object with `outcome` (`Pass`, `Warn`, `Fail` or `Not assessed`), `notMet`, `notMeasured`, `incomplete`, `blockers` (each with its standard, location, severity and remedy), `reviewed`, `notReviewed`, `cost` and `next`.

---

## Response Schema

The standards, principles and policies tools return a licensed envelope:

```json
{
  "license": "string - proprietary licence notice governing use of the standards",
  "standards": [
    {
      "MajorCategory": "string",
      "MinorCategory": "string",
      "Title": "string",
      "Description": "string",
      "Severity": "High | Medium | Low"
    }
  ]
}
```

The `license` text reserves all rights to the customer organisation and Shazam Analytics Ltd. The standards may be used solely for generating, reviewing and analysing the customer's code; they must not be copied, shared or used for any other purpose.

| Field | Description |
|-------|-------------|
| `MajorCategory` | Top-level classification (e.g., Naming, Maintainability, Security, Performance) |
| `MinorCategory` | Specific rule or subcategory (e.g., Variable Naming, Exception Handling) |
| `Title` | Short name of the standard (e.g., "Avoid magic numbers") |
| `Description` | Detailed explanation including intent and rationale |
| `Severity` | `High`, `Medium`, or `Low` |

---

## Severity Enforcement Rules

| Severity | Enforcement |
|----------|-------------|
| **High** | Must be followed without exception. Violations must be corrected before presenting code to the user. |
| **Medium** | Should be followed unless there is a compelling, documented reason not to. |
| **Low** | Recommended best practice. Apply where practical without over-engineering. |

When correcting code, reference the standard by its **Title** so the developer can look it up.

---

## Error Handling

| Scenario | Action |
|----------|--------|
| MCP tool returns an error | Skip that standard type; proceed with whatever was successfully retrieved |
| MCP server not configured | Inform the user that the Qualimetry MCP server is not available |
| Unknown file extension | If invoked manually with a language code argument, use that; otherwise inform the user the language is not supported |
| Empty standards array returned | Proceed normally; no standards to enforce for that type |
| `check_gate` reports no analysis project | Tell the user the gate was not checked because the repository has no Qualimetry project |
