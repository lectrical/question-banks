# Question banks for Lectrical Learn

Multiple-choice question banks used by the Lectrical Learn app. The Windows app
edits and publishes them; phones download them from here with **Update banks**.

- Each bank lives in `banks/<bank-id>/`. The format is described in
  [AGENTS.md](AGENTS.md), which is also the instruction file for Claude, Gemini
  and other AI assistants.
- Every push is checked by the validator (`.github/workflows/validate.yml`). The
  check uses the `bank_format` package from
  [lectrical/learn](https://github.com/lectrical/learn), so it turns green once
  that repo's `main` branch includes the package.

## Licence

Questions are licensed per bank; see each `bank.yaml`. The sample bank is
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
