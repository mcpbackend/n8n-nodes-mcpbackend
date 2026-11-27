# MCPBackend for n8n

Build workflows with the [MCPBackend](https://mcpbackend.com) REST API. This community node sends ordinary HTTP resource requests and returns JSON responses. It does not connect to an MCP server or use JSON-RPC.

## Installation

Install `n8n-nodes-mcpbackend` from **Settings → Community nodes** in your n8n instance. You can also install the npm package in a self-hosted n8n installation.

## Authentication

Create the **MCPBackend OAuth2 API** credential, select **Connect my account**, sign in to MCPBackend, and approve the listed permissions. Credentials use dynamic registration, OAuth authorization code flow, PKCE, expiring access tokens, and refresh tokens. The API resource is `https://mcpbackend.com/v1`; REST tokens are separate from MCP tokens.

**Upgrading from 1.x or 2.x:** create a new MCPBackend OAuth2 API credential and reconnect it before running workflows. Version 3 uses the product REST resource at `https://mcpbackend.com/v1` with its own OAuth audience. Tokens issued for the earlier resource cannot be reused. Inputs retain their names; review the resource JSON and write confirmations before enabling workflows.

## Resources and operations

Choose a **Resource**, then an **Operation**. Only operations and input fields for that resource are shown. Resources: API Key, Project, Schema, Team Member, Webhook.

### Requests

| Operation          | HTTP request                                         |
| ------------------ | ---------------------------------------------------- |
| add_column         | `POST /v1/projects/:projectId/tables/:table/columns` |
| add_team_member    | `POST /v1/team`                                      |
| create_api_key     | `POST /v1/projects/:projectId/keys`                  |
| create_project     | `POST /v1/projects`                                  |
| create_table       | `POST /v1/projects/:projectId/tables`                |
| create_webhook     | `POST /v1/projects/:projectId/webhooks`              |
| get_project        | `GET /v1/projects/:projectId`                        |
| get_project_api    | `GET /v1/projects/:projectId/openapi.json`           |
| get_schema         | `GET /v1/projects/:projectId/schema`                 |
| get_usage          | `GET /v1/projects/:projectId/usage`                  |
| list_projects      | `GET /v1/projects`                                   |
| list_team_members  | `GET /v1/team`                                       |
| remove_team_member | `DELETE /v1/team/:memberId`                          |
| set_auth_enabled   | `PUT /v1/projects/:projectId/auth`                   |
| set_table_rls      | `PUT /v1/projects/:projectId/tables/:table/rls`      |
| update_team_member | `PATCH /v1/team/:memberId`                           |

## Example

List your projects, then check the first project's usage against its plan limits.

1. Add the **MCPBackend** node, select your credential, and choose **Resource: Project → Operation: List Projects**. The node sends `GET /v1/projects` and returns each project with its data API URLs:

```json
{
	"projects": [
		{
			"id": "prj_8d1c4b7a",
			"name": "Orders app",
			"slug": "orders-app",
			"plan": "free",
			"status": "active",
			"createdAt": "2026-11-03T12:05:00.000Z",
			"api": {
				"baseUrl": "https://data.mcpbackend.com/v1/prj_8d1c4b7a/db",
				"tableUrlTemplate": "https://data.mcpbackend.com/v1/prj_8d1c4b7a/db/{table}",
				"authBaseUrl": "https://data.mcpbackend.com/v1/prj_8d1c4b7a/auth"
			}
		}
	]
}
```

2. Add a second **MCPBackend** node with **Resource: Project → Operation: Get Usage** and set **Project ID** to the expression `{{ $json.projects[0].id }}`. It sends `GET /v1/projects/prj_8d1c4b7a/usage` and returns this month's usage next to the plan limits:

```json
{
	"period": "2026-11",
	"usage": { "rowsRead": 12840, "rowsWritten": 2310, "apiRequests": 4102, "storageBytes": 5242880 },
	"limits": {
		"rowsRead": 1000000,
		"rowsWritten": 10000,
		"apiRequests": 25000,
		"storageBytes": 52428800
	}
}
```

Both operations only read data, so no confirmation switch is shown. Add an **IF** node on the usage values to send an alert before a project reaches its limits.

The package includes this workflow as [`examples/account-check.json`](examples/account-check.json). In n8n, open a new workflow, choose **Import from File** (or paste the JSON onto the canvas), then select your MCPBackend credential on both nodes.

## Signed webhook trigger

The **MCPBackend Trigger** registers an event subscription when a workflow activates, checks the stored subscription on subsequent activations, and removes only that subscription when the workflow deactivates. It verifies the provider's HMAC signature against the original request body, checks event freshness and resource ownership, and rejects unsigned or altered payloads. Signing secrets stay in the node's workflow state and are never emitted as event data.

Use a public HTTPS n8n webhook URL. Select an owned project and its event types. Product plan and role requirements still apply. Testing a trigger temporarily registers its test URL; cleanup removes that subscription when n8n stops listening.

## Workflow behavior

Each input item makes one API request and produces one linked output item. List operations return the complete list in one response. Write operations require the node's explicit confirmation switch. Failed requests stop the workflow unless **Continue On Fail** is enabled. HTTP errors are summarized without including credentials or raw request headers.

Requests use the fixed product API origin, encode resource identifiers, and do not follow redirects. Use a dedicated account for automation when you want separate access and data. Account ownership, workspace permissions, billing limits, and entitlement checks are enforced by the product API.

## Development and support

Run `npm ci`, `npm run lint`, and `npm test` to build and validate the package with the n8n node CLI. Source and release automation: [mcpbackend/n8n-nodes-mcpbackend](https://github.com/mcpbackend/n8n-nodes-mcpbackend). Report node issues in [GitHub Issues](https://github.com/mcpbackend/n8n-nodes-mcpbackend/issues).

Product: [MCPBackend](https://mcpbackend.com) · [Privacy](https://mcpbackend.com/privacy/) · [Agent skill](https://github.com/mcpbackend/agent-skill)

MIT license.

## REST API contract

The request origin and OAuth resource are the product API shown above. GET reads a resource, POST creates or requests an explicitly confirmed action, PATCH updates, and DELETE removes the selected owned resource. The node does not forward requests to a protocol server. Authentication, permissions and ownership are enforced before the API executes an operation.

## Release checks (3.1.2)

Resource and Operation definitions are explicit in the TypeScript node source. This minor update preserves API endpoints, credential types and operation identifiers. Every publication must pass Prettier, the official n8n node CLI linter with zero warnings, the runtime tests, and the n8n community package scanner against both TypeScript source and compiled JavaScript. GitHub Actions runs these checks before publishing with npm provenance.

Run `npm ci --ignore-scripts`, `npm test`, and `npm run review` before proposing a release.
