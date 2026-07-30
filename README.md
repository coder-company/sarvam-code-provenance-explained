# Is Sarvam Code based on OpenAI Codex?

## Short answer

Yes, with very high confidence.

We found more than 1,000 matching messages inside Sarvam Code. Many are long,
unusual messages from Codex. In dozens of them, only the product name changed
from “Codex” to “Sarvam Code.”

This proves a strong connection to the Codex codebase. It does **not**
automatically prove theft or a license violation.

## Start here

- [See the clearest examples](#the-clearest-examples)
- [Understand what this proves](#what-this-proves)
- [Understand what remains unknown](#what-remains-unknown)
- [Read the independent technical proof](https://github.com/coder-company/sarvam-code-codex-analysis)

## The clearest examples

### The same internal messages

The Sarvam Code program contains 996 messages that exactly match messages in
the public Codex source code.

It also contains 48 messages where the wording matches after changing the
brand name.

For example:

```text
Codex:
Failed to save the conversation transcript; Codex will continue retrying.

Sarvam Code:
Failed to save the conversation transcript; Sarvam Code will continue retrying.
```

The matches include messages about:

- saving conversations;
- safety checks;
- permission requests;
- configuration errors;
- login credentials;
- terminal shortcuts.

These are not vague similarities. They are exact or nearly exact sentences
found inside the programs.

[View every matched message](https://github.com/coder-company/sarvam-code-codex-analysis/blob/main/evidence/source-literal-matches.tsv)

### The same commands

Both programs offer the same core commands for:

- running an agent;
- reviewing code;
- logging in and out;
- connecting external tools;
- resuming and copying sessions;
- running commands safely;
- managing experimental features.

Sarvam also changed some things. It added organization and goal commands,
removed or hid several Codex commands, and changed the update process.

That is what we would expect from a modified version of Codex—not an untouched
copy of the official program.

[View the command comparison](https://github.com/coder-company/sarvam-code-codex-analysis/blob/main/evidence/cli-help-normalized.diff)

### OpenAI links remain inside Sarvam Code

The Sarvam program still contains these references:

```text
https://github.com/openai/codex/discussions/7782
.codex-plugin/plugin.json
https://developers.openai.com/codex/config-basic#feature-flags
```

These leftover references support the larger body of evidence.

### The likely starting point

We compared Sarvam Code with 37 public Codex releases.

The closest matches cluster around Codex versions released in May 2026.
Sarvam also contains at least one later Codex change. This suggests that its
developers started from Codex and continued bringing in selected updates.

We cannot identify the exact starting commit.

[View the release comparison](https://github.com/coder-company/sarvam-code-codex-analysis/blob/main/evidence/version-fingerprint-scores.tsv)

## What this proves

The evidence strongly supports this statement:

> Sarvam Code v0.38.0 is based on OpenAI Codex.

The conclusion comes from many different parts of the product, not from one
name, screen, or shared software library.

## What remains unknown

The investigation does not answer:

- how much new code Sarvam added;
- exactly when Sarvam copied or forked Codex;
- whether all required credits were shown somewhere we could not access;
- whether Sarvam broke a contract or law;
- whether Sarvam ever claimed this software was built entirely from scratch.

## Is using Codex code allowed?

Usually, yes.

OpenAI released Codex under a license that allows other companies to use,
change, and sell it. The license also requires certain credits and legal
notices to be passed along.

The installer we tested added only the program. We did not find a nearby
license or OpenAI credit. We also did not find a credits screen in the
command-line version.

That raises a fair question: **Where are the required notices?**

It is not proof of a violation. The credits might appear in a desktop screen,
an account-only page, or another place we could not inspect.

[Read the detailed license findings](https://github.com/coder-company/sarvam-code-codex-analysis/blob/main/REPORT.md#distribution-and-licensing-observations)

## Check the proof yourself

The technical repository contains the full report, every match, the comparison
program, command outputs, release scores, and saved copies of the public legal
pages used in the investigation.

Large programs and analysis databases are not uploaded. The report records
their unique file fingerprints so another researcher can identify the same
files.

[Open the technical evidence](https://github.com/coder-company/sarvam-code-codex-analysis)

## Bottom line

Say this:

> The technical evidence shows that Sarvam Code v0.38.0 is based on OpenAI
> Codex.

Do not claim that the evidence proves theft. Codex can legally be reused.
The open questions concern credit, license notices, and Sarvam’s public claims.
