# taskfiles

Reusable [Task](https://taskfile.dev) tasks for Git and GitHub.

## Usage

Both Taskfiles share one version. Choose a published tag from
[Releases](https://github.com/ohheyrj/taskfiles/releases) and pin both includes
to it. This example assumes the first release, `v1.0.0`, has been published.

```yaml
version: '3'

includes:
  git: https://raw.githubusercontent.com/ohheyrj/taskfiles/v1.0.0/git/Taskfile.yml
  github: https://raw.githubusercontent.com/ohheyrj/taskfiles/v1.0.0/github/Taskfile.yml
```

Run `task --list-all` to check the available tasks. For example,
`task git:files:dry` previews ignored files and `task github:pr` pushes the
current branch and opens a pull request.

Use a [Task v3](https://taskfile.dev/installation/) installation with
[remote Taskfile support](https://taskfile.dev/docs/remote-taskfiles).
Review remote sources before trusting them.

## Releases

Use Conventional Commits on `main`. After the first release, `fix:` bumps
the patch version, `feat:` bumps the minor version and a breaking change
such as `feat!:` bumps the major version.

Release Please opens or updates a release pull request for releasable changes.
Review the proposed version and changelog, then merge that PR to publish the
Git tag and GitHub release. Consumers stay on their pinned version until
they update their includes.
