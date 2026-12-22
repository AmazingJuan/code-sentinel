# Contributing

Thanks for helping improve Code Sentinel.

1. **Open an issue first** (bug report or feature request) so the change can be discussed.
2. Branch from an up-to-date `main`: `feat/<topic>`, `fix/<topic>`, `docs/<topic>` or `chore/<topic>`.
3. Follow the coding rules in [`docs/coding/`](docs/coding) and keep functions fully typed.
4. Write commits as [Conventional Commits](https://www.conventionalcommits.org/), for example
   `feat(cli): add Gitleaks adapter`.
5. Run `pnpm format`, `pnpm lint` and the tests of every app you touched
   (`apps/backend`, `apps/cli`, `apps/frontend`). Setup is in the
   [README](README.md#local-development).
6. Open a pull request against `main` using the template, and add `Closes #<issue>`.

Never commit real secrets, scan results from private repositories, or customer data.
Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
