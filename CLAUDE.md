# Notes for agents

- Versions: a user-facing change bumps `version` in `package.json`, semver-style (new features or behavior: minor; fixes: patch). Each such change also gets an item under its version in `CHANGELOG.md` (`**Enhancements:**` / `**Fixed:**`), written for people who use Aberdeen. The release commit's subject is `vX.Y.Z: <what changed>`. A version not yet on npm (`npm view aberdeen version`) is still pending: fold further changes into it, and set the date in its changelog heading to today's with every change, so that deploying is all a release takes.
- Deploying (TPS's rocket) pushes the commit to `origin`'s `main` on GitHub, where `.github/workflows/publish.yml` tests, builds and publishes it to npm (trusted publishing), unless npm has that version already.
- Tests: `bun test` (the `tps.test` label) runs `tests/` against the fake DOM in `tests/fakedom.ts`.
