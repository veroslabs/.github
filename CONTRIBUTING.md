# How we open pull requests

One convention for every Very repo. If a repo has its own template or guide, follow that too.

## Title

```text
type(scope): short summary (VER-n)
```

For example, `fix(login): keep the session after a refresh (VER-n)`.

- **type** is one of `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`, `perf`, `ci` or `build`. Add `!` for a breaking change: `feat(api)!: drop the v1 routes (VER-n)`.
- **scope** is the part you touched. Leave it out if nothing fits.
- **summary** is imperative and lowercase, with no full stop. Keep the title under about 72 characters.
- **VER-n** is the Linear issue. Leave it out if there is none.

Commits use the same format. We merge by rebase, so each commit lands on `main` the way you wrote it.

## Branch

Any prefix works, as long as the issue id is in the name: `yourname/ver-n-short-name`.

## Linking the Linear issue

The id in the title or the branch links the pull request to its issue **and closes the issue on merge**. If there is more to do after the merge, such as a release or another pull request, say `Part of` in the description.

| In the pull request | When it merges |
| --- | --- |
| Id in the title or branch | The issue closes |
| `Fixes VER-n` in the description | The issue closes |
| `Part of VER-n` in the description | The issue stays open, even with its id in the title |

Linear does not read pull request comments, so put these in the title or the description.

## Description

The [template](PULL_REQUEST_TEMPLATE.md) asks for three things:

1. **What and why.** What changes, and why it is needed.
2. **Linear.** The `Fixes` or `Part of` line.
3. **Proof.** What you ran and what came back: test output, a screenshot or video, a request, a log query.

## Review

- GitHub asks the code owners for you, from the repo's `CODEOWNERS` file.
- Fix or answer everything the review bot raises.
- Where the bot can't approve, ask someone who works on that repo.

## Outside Very?

You won't have a Linear issue, so skip the `VER-n` parts. The rest is the same.
