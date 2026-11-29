# ${{ values.title }}

${{ values.description }}

Created from the ShopFlow `node-microservice` golden path (runtime: ${{ values.runtime }}).

- Backstage: http://localhost:3000/catalog/default/component/${{ values.name }}
- Owner: ${{ values.team }}

Open the repo in Claude Code: the SessionStart hook loads platform context from Backstage and keeps the
skills/rules in `.claude/` in sync with the catalog. Commits run through the platform policy gate
(`git config core.hooksPath .githooks` to enable it for plain git too).
