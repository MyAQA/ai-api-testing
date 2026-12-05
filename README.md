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
