## Branches

- `master` It builds images every month.
- `develop` Builds images frequently than a month. (Daily)

## Pull Requests

- Send pull request to `develop` branch. When it is merged, it will trigger build for 5 images.
- Every once in a while (or before monthly release) develop will be merged into master.

## Documentation

- Appropriate README.md(s) placed in relevant directories.

## Reason for branches

- Unnecessary builds are inefficient and speed up global warming.
- Faster merges, lower wait time for accepting new pull requests.
- All new merged code is tested by community with daily builds.
