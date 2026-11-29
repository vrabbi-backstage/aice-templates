# aice-templates: golden paths

`templates/node-microservice` creates a TypeScript microservice on **AWS Lambda + API Gateway** or
**Amazon EKS** with:

- source, tests and an OpenAPI contract (`info.x-backstage-api`, `info.x-base-url-env`)
- Terraform with platform tags (`owner`, `system`, `dependencyOf`), which is how Backstage's AWS ingestion links its resources
- GitHub Actions: test → Terraform → deploy, using GitHub OIDC (no AWS keys)
- `catalog-info.yaml` (Component + API), registered on creation
- the Claude Code harness: `.claude/settings.json`, `.mcp.json`, git pre-commit, plus **skills, rules and hooks
  matched from the catalog** by `aice:ai-resources:install`

Agents run it through MCP (`execute-template`, see the `new-service-golden-path` skill). Humans use
Create… in Backstage.

The skeleton is generated from the same sources as the demo services
(`aice-setup` keeps the generator), so a freshly scaffolded service looks exactly like the existing ones.
