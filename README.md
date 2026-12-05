# ai-api-testing
Investigation how AI can handle API tests.

## Petstore CRUD regression

Postman collection for [Swagger Petstore](https://petstore3.swagger.io/):
Create → Get → Update → Get → Delete → Verify deletion.

| File | Purpose |
|---|---|
| `postman/petstore-crud.postman_collection.json` | CRUD scenario with assertions (status, body, JSON schema, response time) |
| `postman/petstore.postman_environment.json` | `baseUrl` for the public Petstore |

Run locally:

```bash
npx newman run postman/petstore-crud.postman_collection.json -e postman/petstore.postman_environment.json
```

Each run creates a pet with a unique id, so runs don't collide on the shared Petstore.

## CI: GitHub Actions + Newman

Workflow: `.github/workflows/api-regression.yml`

| Trigger | Behaviour |
|---|---|
| push to `main` / pull request (changes in `postman/**`) | runs the regression |
| manual (`workflow_dispatch`) | runs the regression; tick `check_jira` to go through the Jira gate |
| schedule, Mondays 07:00 UTC | asks Jira for `labels = "api-testing" AND status = "Ready for QA"` (override with the repository variable `JIRA_JQL`); runs only if at least one ticket is found |

Assertion counts (total / passed / failed) are in each run's summary.

### HTML report on GitHub Pages

Each run pushes its htmlextra report to the `gh-pages` branch:

- latest run: `https://myaqa.github.io/ai-api-testing/`
- a given run: `https://myaqa.github.io/ai-api-testing/runs/<run number>/`

One-time setup: **Settings → Pages → Build and deployment → Deploy from a branch → `gh-pages` / `(root)`**.

### Secrets for the Jira gate

**Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Example |
|---|---|
| `JIRA_BASE_URL` | `https://your-site.atlassian.net` |
| `JIRA_EMAIL` | the Atlassian account email |
| `JIRA_API_TOKEN` | token from https://id.atlassian.com/manage-profile/security/api-tokens |
