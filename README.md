<!-- TEXT_SECTION:header:START -->
<p align="center">
  <a href="https://linear.app" target="_blank" rel="noopener noreferrer">
    <img width="64" src="https://raw.githubusercontent.com/linear/linear/master/docs/logo.svg" alt="Linear logo">
  </a>
</p>
<h1 align="center">
  Linear API
</h1>
<h3 align="center">
  The purpose-built tool for planning and building products
</h3>
<p align="center">
  Streamline issues, projects, and product roadmaps<br/>
  with the system for modern software development.
</p>
<p align="center">
  <a href="https://github.com/linear/linear/blob/master/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Linear is released under the MIT license." />
  </a>
  <a href="https://github.com/linear/linear/actions/workflows/build.yaml">
    <img src="https://github.com/linear/linear/actions/workflows/build.yaml/badge.svg" alt="Build github action status." />
  </a>
  <a href="https://github.com/linear/linear/actions/workflows/release.yaml">
    <img src="https://github.com/linear/linear/actions/workflows/release.yaml/badge.svg" alt="Release github action status." />
  </a>
  <a href="https://github.com/linear/linear/actions/workflows/schema.yaml">
    <img src="https://github.com/linear/linear/actions/workflows/schema.yaml/badge.svg" alt="Schema github action status." />
  </a>
  <a href="https://github.com/linear/linear/actions/workflows/dependencies.yaml">
    <img src="https://github.com/linear/linear/actions/workflows/dependencies.yaml/badge.svg" alt="Dependencies github action status." />
  </a>
</p>
<!-- TEXT_SECTION:header:END -->

<br/>

## 🧭 MAOS v1 Governance (Activ8-AI Fork)

This fork operates under MAOS v1 (Modular Automation Operating System) governance framework, which establishes:

- **Tier 3 Repository Classification**: Full governance controls with automated agent workflows
- **Charter Compliance**: All changes must align with Charter Standards for security, modularity, and provider-agnostic design
- **Fail-Closed Enforcement**: Required governance checks must pass before merge
- **Human Authority**: All merges require explicit human approval
- **Audit Trail**: Comprehensive logging and compliance tracking

### Fork-Specific Governance

This is an Activ8-AI maintained fork of [Linear API](https://github.com/linear/linear).

**Upstream Synchronization**:

- Regular syncs with upstream Linear repository
- Activ8-AI specific modifications tracked separately
- Governance requirements apply to Activ8-AI changes only

**Contribution Guidelines**:

- Upstream contributions should be made to the original Linear repository
- Activ8-AI specific features require governance approval
- See main repository [Activ8-AI/mcp](https://github.com/Activ8-AI/mcp) for governance details

For complete governance documentation, see:

- **Main Repository**: [Activ8-AI/mcp](https://github.com/Activ8-AI/mcp) - Primary governance standards
- **Upstream**: [linear/linear](https://github.com/linear/linear) - Original project
- **Documentation**: [developers.linear.app/docs](https://developers.linear.app/docs) - API documentation
- **Linear**: [linear.app](https://linear.app) - Project management platform

### High-Risk Powers

This Linear API SDK has specific governance requirements:

- **Linear GraphQL API**:
  - Full access to Linear workspaces
  - Issue and project management operations
  - Team and user management
  - Workflow state modifications
  - Roadmap and project updates

- **SDK Capabilities**:
  - TypeScript SDK generation
  - GraphQL Code Generator plugins
  - Typed operations and models
  - Query and mutation execution
  - Subscription handling

- **Data Operations**:
  - Issue creation, update, and deletion
  - Project management
  - Comment and attachment handling
  - Label and relationship management
  - Notification operations

- **Authentication & Access**:
  - API token management
  - OAuth integration
  - Workspace-level permissions
  - Team-level access control

- **Monorepo Structure**:
  - Multiple package management (lerna, yarn workspaces)
  - Code generation pipeline
  - Test framework infrastructure
  - Build and release automation

All high-risk operations are:

- Gated behind required human approval
- Logged for audit compliance
- Subject to automated security scanning
- Governed by principle of least privilege
- Require secure credential management

### Security Notes

- **API Tokens**: Never commit Linear API tokens to version control
- **OAuth Credentials**: Protect OAuth client secrets and access tokens
- **Workspace Access**: Use least-privilege API tokens with minimal scopes
- **GraphQL Security**: Validate and sanitize GraphQL queries
- **Rate Limiting**: Respect Linear API rate limits
- **Environment Variables**: Use `.env` files for all credentials (exclude from git)
- **Token Rotation**: Regularly rotate Linear API tokens
- **Audit Logging**: Enable Linear audit logs for workspace operations
- **Permission Review**: Regularly review API token permissions
- **Production Separation**: Use separate tokens for dev/staging/production
- **Data Privacy**: Be cautious with sensitive project data in API calls
- **SDK Updates**: Keep SDK dependencies updated for security patches
- **Error Handling**: Implement proper error handling for API failures
- **Team Access**: Restrict Linear team access to required personnel only

## ⚠️ Monorepo Readme

If you are looking for documentation on the Linear SDK or Linear API visit [**developers.linear.app**](https://developers.linear.app/docs) instead.

<!-- TEXT_SECTION:contribute:START -->

The Linear Client uses custom [GraphQL Code Generator](https://graphql-code-generator.com/) plugins to produce a typed SDK for all operations and models exposed by the Linear production API.

### Structure

This monorepo uses `yarn workspaces` and `lerna` to publish packages.

Generated code uses file prefix `_generated` and should never be manually updated.

Open source packages:

- [sdk](https://github.com/linear/linear/tree/master/packages/sdk/README.md) - The Linear Client SDK for interacting with the Linear GraphQL API
- [import](https://github.com/linear/linear/tree/master/packages/import/README.md) - Import tooling for uploading from other systems
- [codegen-doc](https://github.com/linear/linear/tree/master/packages/codegen-doc/README.md) - GraphQL codegen plugin to generate GraphQL fragments and documents
- [codegen-sdk](https://github.com/linear/linear/tree/master/packages/codegen-sdk/README.md) - GraphQL codegen plugin to generate Typescript SDK from fragments and documents
- [codegen-test](https://github.com/linear/linear/tree/master/packages/codegen-test/README.md) - GraphQL codegen plugin to generate a jest test for the Typescript SDK

### Get Started

```shell
# install dependencies
yarn

# build all packages
yarn build

# test all packages
yarn test

# update the schema from the production API
yarn schema

# create changeset for generating CHANGELOG.md
yarn changeset
```

### Plugin Flow

1. The [@linear/codegen-doc](https://github.com/linear/linear/tree/master/packages/codegen-doc/README.md) plugin is used by [codegen.doc.yml](https://github.com/linear/linear/tree/master/packages/sdk/codegen.doc.yml) to generate [fragments and documents](https://github.com/linear/linear/tree/master/packages/sdk/src/_generated_documents.graphql)
2. The [@linear/codegen-sdk](https://github.com/linear/linear/tree/master/packages/codegen-sdk/README.md) plugin is used by [codegen.sdk.yml](https://github.com/linear/linear/tree/master/packages/sdk/codegen.sdk.yml) to generate the typed [Linear SDK](https://github.com/linear/linear/tree/master/packages/sdk/src/_generated_sdk.ts)
3. The [@linear/codegen-test](https://github.com/linear/linear/tree/master/packages/codegen-test/README.md) plugin is used by [codegen.test.yml](https://github.com/linear/linear/tree/master/packages/sdk/codegen.test.yml) to generate a typed [jest test](https://github.com/linear/linear/tree/master/packages/sdk/src/_tests/_generated.test.ts)

<br/>
<!-- TEXT_SECTION:contribute:END -->

<!-- TEXT_SECTION:license:START -->

## License

<br/>

Licensed under the [MIT License](./LICENSE).

<!-- TEXT_SECTION:license:END -->
