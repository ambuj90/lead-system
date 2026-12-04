# Contributing

Thanks for taking the time to help. Bug reports, fixes and small improvements are all welcome.

## Before you start

- **Found a bug?** Open an issue with steps to reproduce it, what you expected, and what happened instead. Screenshots help.
- **Want to add a feature?** Open an issue first to talk it through, so your time isn't wasted on something that won't be merged.
- **Security problem?** Please don't open a public issue. Email [ambujsharma90@gmail.com](mailto:ambujsharma90@gmail.com) instead.

## Making a change

1. Fork the repo and create a branch from `main`:
   `git checkout -b fix/short-description`
2. Follow the setup steps in the [README](README.md).
3. Keep the change focused: one fix or feature per pull request.
4. Match the existing code style, and run the project's checks before pushing (for example `npm test`, `npm run lint` or `npm run build`, whichever the project has).
5. Write a clear commit message, for example `fix: keep the login cookie after a page refresh`.
6. Open a pull request that explains **what** changed and **why**, and link the issue it closes.

## Never commit secrets

Keep API keys, database URLs and passwords in a local `.env` file, which is git-ignored. If a project needs a new variable, add it to `.env.example` with a placeholder value.

## Code of conduct

Be kind and constructive. Harassment or personal attacks of any kind aren't tolerated.

---

Maintained by [Ambuj Sharma](https://ambujsharma.com).
