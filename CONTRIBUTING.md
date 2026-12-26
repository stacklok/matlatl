# Contributing to matlatl

Thanks for contributing! Start with the **[developer guide](docs/dev-guide.md)** —
it covers the repo layout, the DDD layering rules, and the testing strategy. The
**[ADRs](docs/adr/README.md)** record the decisions you must not silently
override; read the relevant one before changing load-bearing behavior.

## Verification gate

Every change must pass the full local suite before review (this is what CI runs):

```console
go build ./... && go vet ./... && \
go test -race -count=1 ./... && \
go test -tags=integration -race -count=1 ./... && \
gofmt -l . && golangci-lint run
```

Plus the **domain-purity** guard (ADR 0004) — it must print **nothing**:

```console
go list -deps ./internal/domain/... | \
  grep -E 'dominikbraun|goldmark|spf13|sabhiram|mark3labs|net/http|internal/(application|infrastructure)'
```

`task check` runs fmt + vet + lint + unit tests; `task test-integration` runs the
integration/golden suite. If you touch markdown with links, keep the doc gate
green: `task dogfood` regenerates `llms.txt` and runs `matlatl check . --strict`.

## Conventions

- Keep the **domain** pure and **determinism** intact (sorted iteration; artifacts
  are byte-stable and golden-tested).
- If you change a machine artifact's shape, update its schema under
  `docs/schemas/` and bump the schema version.
- Keep human-curated docs short and self-contained; supersede ADRs rather than
  editing accepted ones.

## Developer Certificate of Origin (DCO)

All commits must include a `Signed-off-by` trailer certifying that you agree to
the [Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/)
and have the right to submit the code under this project's open source license.

### Signing off commits

Add the `-s` (or `--signoff`) flag when committing:

```sh
git commit -s -m "feat: add example"
```

Git appends a trailer using your configured `user.name` and `user.email`:

```text
Signed-off-by: Jane Doe <jane@example.org>
```

GitHub private `users.noreply.github.com` addresses are accepted as long as the
name and email in `Signed-off-by` match the commit author or committer. Commits
made through the GitHub web UI are signed off automatically.

### Fixing commits that failed the DCO check

If you forgot `-s` on your most recent commit:

```sh
git commit --amend --no-edit --signoff
git push --force-with-lease
```

If multiple commits on your branch are missing a sign-off (replace `N` with the
number of commits on your branch):

```sh
git rebase --signoff HEAD~N
git push --force-with-lease
```
