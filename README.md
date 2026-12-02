# repo-template

The starting point for every new ShipLean repository. Create one with:

```sh
gh repo create ShipLean/<name> --template ShipLean/repo-template --public   # or --private
```

`main` already holds `.github/workflows/publish.yml`, which runs on a push to any branch and on
`workflow_dispatch`. A feature branch therefore publishes on its first push, and nothing has to be
committed to `main` before the first wave of work.

The workflow runs `tests/run.sh` when the repository has one; until then it prints that there is no
build yet. Replace the job's steps with the repository's real build and publish.
