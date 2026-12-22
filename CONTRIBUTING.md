# Contributing to Coreify

Bug reports, ideas, documentation fixes and code are all welcome. Small changes are the easiest to review and the quickest to merge.

## Before you start

- **Found a bug?** Search the issues of that package first, then open a bug report.
- **Have an idea?** Open an issue before writing code, so nobody spends time on something that does not fit. Each package does one job, and some good ideas belong in a package of their own.
- **Fixing a typo or a small bug?** Go straight to a pull request.
- **Found a security problem?** Do not open an issue. Follow the [security policy](https://github.com/coreify/.github/blob/main/SECURITY.md).

## Set up

You need [Node.js](https://nodejs.org) 22 or higher. `unit` and `pfpx` also need [Bun](https://bun.sh). `quitx` works on macOS only.

Fork the repository, clone your fork, then install:

| The repository has | Run |
| --- | --- |
| `bun.lock` | `bun install` |
| `package-lock.json`, or no lock file | `npm install` |

## Check your change

| Command | What it does |
| --- | --- |
| `npm test` | Run the tests |
| `npm run build` | Build the package |
| `npm run lint` | Check the code style |
| `npm run typecheck` | Check the types |
| `npm run format` | Format the files |

`graph` has no lint or type check command yet.

## Open a pull request

- Keep it to one change.
- Add a test that fails without your change, when you fix a bug or add behavior.
- Update the README when something people use changes.
- Say what changed and why. If it changes how existing code behaves, say that first.

By contributing, you agree that your work is shared under the MIT license of the repository.
