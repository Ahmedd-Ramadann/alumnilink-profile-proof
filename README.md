# Ahmed Ramadan | AlumniLink Profile and Privacy

Individual coursework evidence for the Profile and Privacy service. This is a snapshot of my contribution from the team repository. The original commits and merged pull request are the authoring record.

- [Public team repository](https://github.com/ammaryaser12343/alumnilink)
- [Merged Profile pull request #3](https://github.com/ammaryaser12343/alumnilink/pull/3)
- [Profile branch commit history](https://github.com/ammaryaser12343/alumnilink/commits/feature/profile/)

My original commits, now included in the team repository's default branch:

| Commit | Contribution |
|---|---|
| [c9be5c6](https://github.com/ammaryaser12343/alumnilink/commit/c9be5c6) | Local Floci stack |
| [edcc1f2](https://github.com/ammaryaser12343/alumnilink/commit/edcc1f2) | Profile and Privacy backend |
| [2b6b1a6](https://github.com/ammaryaser12343/alumnilink/commit/2b6b1a6) | Profile and Privacy pages in the team frontend |
| [aa5281d](https://github.com/ammaryaser12343/alumnilink/commit/aa5281d) | Shared authentication and internal API contracts |
| [c0160eb](https://github.com/ammaryaser12343/alumnilink/commit/c0160eb) | Database and client organization |
| [f4cbffb](https://github.com/ammaryaser12343/alumnilink/commit/f4cbffb) | Routes, controllers and middleware |
| [be31b5a](https://github.com/ammaryaser12343/alumnilink/commit/be31b5a) | Profile documentation |

## What to review

- [profile-api](profile-api) contains profile creation and editing, skills, privacy, deactivation, and contact email protected by accepted consent.
- [frontend](frontend) contains the Profile and Privacy pages and their scripts. Use the team repository for the complete frontend and deployment.
- [infra/floci](infra/floci) shows the Profile deployment configuration for Floci API Gateway, Lambda, S3, IAM and CloudWatch Logs.
- [docs](docs) contains my threat model, the internal contract, and results from the earlier local Floci deployment with its test substitutes.

The two files under `shared/` are team dependencies included so the Profile tests can run. Search and Identity are owned by Ammar and Daniel.

Run the standalone Profile tests with Node.js 24:

```powershell
npm.cmd --prefix profile-api ci
npm.cmd --prefix profile-api test
```

The tests use disposable data. The complete team project and its current Floci setup are in the public team repository linked above.
