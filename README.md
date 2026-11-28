# My part in AlumniLink

I’m Ahmed Ramadan. I worked on the part of AlumniLink where graduates manage their profiles and decide what other people can see.

An alumnus can add their company, location and skills, then choose which details appear in the directory. If they deactivate their profile, it disappears from Search. A Student can see the alumnus’s contact email once the alumnus accepts that Student’s request.

The updated work also includes profile photos with audience choices and a private Connections list based on accepted contact requests. The Profile service checks consent before returning contact details for a Student or an alumnus.

## How my part fits with the team

Daniel’s service signs users in and tells Profile whether their account is active. I use Ammar’s location resolver when an alumnus changes their city. When Search asks for a contact email, it sends the Student’s token and request ID so Profile can check who made the request and whether it was accepted.

- [Profile backend](profile-api) has the routes, validation, access checks and database queries.
- [Profile page](frontend/profile.html) and [Privacy page](frontend/privacy.html) show the part of the website I worked on.
- [Floci setup](infra/floci) shows how my service used API Gateway, Lambda, S3, IAM and CloudWatch Logs. Neon stores the profile data.
- [Threat model](docs/ahmed-threat-model.json) links risks such as sharing an email too early to the checks that prevent it.

## What I checked

The Profile test suite covers saving profiles, keeping changes tied to the signed-in owner, saving privacy choices and blocking contact access until consent is recorded. The joint API check used the team’s real route code with disposable data, a simulated Turnstile response and a cached Cairo location. [Earlier Floci test results](docs/ahmed-deployed-evidence.json)

If you want to run the Profile tests, use Node.js 24 from this folder.

```powershell
npm.cmd --prefix profile-api ci
npm.cmd --prefix profile-api test
```

## My commits

My seven original commits are in the team repo’s `main` branch. [Merged pull request #3](https://github.com/ammaryaser12343/alumnilink/pull/3)

1. [Add the Floci setup](https://github.com/ammaryaser12343/alumnilink/commit/c9be5c6)
2. [Build the Profile API](https://github.com/ammaryaser12343/alumnilink/commit/edcc1f2)
3. [Connect the Profile and Privacy pages](https://github.com/ammaryaser12343/alumnilink/commit/2b6b1a6)
4. [Match the team’s API contracts](https://github.com/ammaryaser12343/alumnilink/commit/aa5281d)
5. [Organize the Profile services](https://github.com/ammaryaser12343/alumnilink/commit/c0160eb)
6. [Split the routes and controllers](https://github.com/ammaryaser12343/alumnilink/commit/f4cbffb)
7. [Update the Profile documentation](https://github.com/ammaryaser12343/alumnilink/commit/be31b5a)

This repo is a snapshot for my individual discussion, updated from team main commit `6bdfdfa`. The two files under `shared/` are team dependencies used by the tests. For the full website and Floci deployment, use the [team repository](https://github.com/ammaryaser12343/alumnilink).
