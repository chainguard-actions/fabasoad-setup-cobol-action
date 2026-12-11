<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-cobol-action/v1.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-cobol-action/v1.8.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install COBOL' step puts a GitHub Actions expression straight into a run: command: `run: ./install-cobc.sh "${INPUT_VERSION}" "${{ steps.info.outputs.bin-path }}"`. The steps.info.outputs.bin-path value is substituted into the script text before the shell runs. Move it into an env: variable (e.g. BIN_PATH: ${{ steps.info.outputs.bin-path }}) and reference it as "${BIN_PATH}".

Locations:

- `action.yml:55`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Moved steps.info.outputs.bin-path into the BIN_PATH env var in the 'Install COBOL' step and referenced it as "${BIN_PATH}" in the sh run command.

