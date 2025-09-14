# release-tag

This is a fork of [actions/create-release](https://github.com/actions/create-release) with a single change: automatically determine whether a tag is a pre-release by checking for presence of `-` followed by a letter in the tag name.

## Usage

### Pre-requisites

Create a workflow `.yml` file in your `.github/workflows` directory. An [example workflow](#example-workflow---create-a-release) is available below.
For more information, reference the GitHub Help Documentation for [Creating a workflow file](https://help.github.com/en/articles/configuring-a-workflow#creating-a-workflow-file).

### Inputs

- `token`: The token with access to your repository scoped in as a secret
- `tag-name`: The name of the tag for this release
- `release-name`: The name of the release (default: `tag-name`)
- `body`: Text describing the contents of the tag (default: `''`).
- `draft`: `true` to create a draft (unpublished) release, `false` to create a published one. Default: `false`
- `prerelease`: Automatically sets to `true` when `-` is present in tag. For example, `v0.1.0-alpha.1`

### Example workflow - create a release

On every `push` to a tag matching the pattern `v*`, [create a release](https://docs.github.com/en/rest/releases/releases?apiVersion=2022-11-28#create-a-release):

```yaml
# https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax

name: Create Release

on:
  push:
    tags:
      - 'v*' # Push events to matching v*, i.e. v1.0, v20.15.10

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Create release for Tag
        uses: lightzane/release-tag@v1
        with:
          token: ${{ secrets.GH_TOKEN }}
          tag-name: ${{ github.ref }} # github.ref -- (docs) https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context
```
