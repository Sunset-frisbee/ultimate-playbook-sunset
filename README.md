# ultimate-playbook-sunset
Sunset's drills for Ultimate Playbook, one file per drill

## The index

Readers without a token would otherwise ask the GitHub API for the list of files, which allows only 60 requests an hour per address (a whole team on one Wi-Fi shares them). To avoid that, the repo keeps an index, `git-store-index.json`: every drill and plan file with its version. The app reads it, and the files themselves, from raw.githubusercontent.com, which makes no API requests.

A GitHub Actions workflow (`.github/workflows/update-index.yml`) rebuilds the index on every push, so publishing from the app keeps it up to date. Nobody needs to edit it by hand. The workflow and `.github/build-index.mjs` are copies of the ones in [web-kit's git-store-kit](https://github.com/bremondr/web-kit/tree/main/git-store-kit) (version 1.2.0); update them from there.
