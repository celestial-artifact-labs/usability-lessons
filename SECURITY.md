# Security policy

This repository publishes usability lessons as data, and a small Claude Code plugin that reads that data. The plugin is one skill plus static data files. It reads only its own shipped files, writes nothing, has no hooks, runs no server and makes no network calls.

## How to report a problem

Report it privately, through this repository's Security tab ("Report a vulnerability"), or go straight to the [private report form](https://github.com/celestial-artifact-labs/usability-lessons/security/advisories/new).

Never report a security problem in a public issue, a pull request or a discussion. Anyone can read those.

## What counts

Anything in a release that could harm a person who installs the plugin or uses the data. For example:

- An instruction hidden in a data file, aimed at the AI assistant that reads it.
- A file that should not have been published.
- A secret or a personal detail in the repository or in its history.
- A plugin file that does more than the README says it does.

## What to include

- The release tag or the commit.
- The file.
- What you saw.
- How to see it again.

## What happens next

The maintainers read every report and answer in the private report thread. A confirmed problem is fixed in a new release and noted in the changelog.

## Which versions

Only the latest release is maintained. The fix for any problem ships as a new release.

## Not a security problem

An error in a lesson or a case, or a question about the data or the plugin, goes to the [issue tracker](https://github.com/celestial-artifact-labs/usability-lessons/issues).
