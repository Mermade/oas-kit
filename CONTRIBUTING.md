# Contributing

First of all, many thanks for considering making a contribution to this project.

## Submitting PRs

Please **do not** include any changes to `package-lock.json` in your PRs, even if you are updating `package.json`. These changes are difficult to review for security implications. If necessary, `package-lock.json` will be regenerated and committed by a maintainer after your PR is merged.

Please run the tests before submitting your pull request.

* `npm run lint`
* `npm test`

## Commit guidelines

* Keep commits focused on logical areas of the code, and preferably to individual packages where possible (this is a monorepo managed with `lerna`).
* Use the [Conventional Commits](https://www.conventionalcommits.org/) standard going forward for commit messages (for example: `fix: ...`, `feat: ...`, `docs: ...`, with an optional package/scope such as `fix(oas-linter): ...`).

## Adding a new linter rule-action

`oas-linter` rules are documented in [`docs/linter-rules.md`](docs/linter-rules.md) and evaluated in [`packages/oas-linter/index.js`](packages/oas-linter/index.js).

If you need a new rule-action (because no existing action can perform the check, or be extended cleanly):

1. Pick a clear property name for the action and document it in `docs/linter-rules.md` (type, required fields, and an example).
2. Implement the action in `packages/oas-linter/index.js` inside `lint()`, following the existing pattern: set `matched = true`, read the rule property from the rule object, and report failures via `ensure(...)`.
3. Prefer extending an existing action when that keeps rule definitions simple and backwards-compatible.
4. Add or update tests/fixtures as appropriate, then run `npm run lint` and `npm test`.
5. Keep the change focused to the new action, its documentation, and related tests.

## Known issues

[GitHub search](https://github.com/Mermade/oas-kit/search?utf8=%E2%9C%93&q=fixme+language%3Ajavascript&type=)
