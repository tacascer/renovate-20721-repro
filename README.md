# Renovate 20721 Reproduction

## Current behavior

Renovate doesn't update `maven_install.json` when updating maven artifacts in `MODULE.bazel`

## Expected behavior

Renovate also runs `REPIN=1 bazel run @maven//:pin` to update `maven_install.json`

## Link to the Renovate issue or Discussion

<https://github.com/renovatebot/renovate/discussions/20721>
