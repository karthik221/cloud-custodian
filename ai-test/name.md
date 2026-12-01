You can implement this in Port.io using a Self-Service Workflow with a validation step before the agent is created.

I recommend checking the `_ai_agent` blueprint for an existing agent with the same identifier before allowing the onboarding workflow to continue.

The important distinction is that the validation must happen in the workflow backend, not just in the onboarding form. This ensures that users and AI agents cannot bypass the check by invoking the workflow through another entry point.

Port supports entity searches and conditional checks for this type of governance.

Port

+1

## 1. Recommended workflow design

mermaid

```mermaid

flowchart TD
    A["Start: Agent Onboarding"] --> B["Collect Agent Name"]
    B --> C["Normalize Agent Identifier"]
    C --> D["Search _ai_agent Blueprint"]
    D --> E{"Does identifier already exist?"}
    E -->|Yes| F["Reject onboarding: Name already exists"]
    E -->|No| G["Create / Register Agent"]
    G --> H["Verify registration"]
    H --> I["Onboarding successful"]
```

## 2. Configure the onboarding input

In your Self-Service Trigger, collect:

| Field | Example |
| --- | --- |
| Agent name | DevOps Assistant |
| Agent identifier | devops-assistant |
| Description | Helps with DevOps tasks |
| Owner | Platform Engineering |

I recommend using the identifier as the uniqueness key, rather than the display name.

Normalize it to lowercase and replace spaces with hyphens. For example:

- `DevOps Assistant` → `devops-assistant`
- `DEVOPS ASSISTANT` → `devops-assistant`

This prevents case and formatting variations from creating duplicate identifiers.

## 3. Add the duplicate-check step

There are two ways to do this.

### Option A — Port-native catalog validation

If you're using Port's legacy Self-Service Actions, Port supports a dynamic permission policy that searches the catalog before allowing execution.

Configure a query with two rules:

| Property | Operator | Value |
| --- | --- | --- |
| `$blueprint` | `=` | `_ai_agent` |
| `$identifier` | `=` | `{{ .inputs.agent_identifier }}` |

Then use this JQ condition:

jq

```jq
.results.search_entity.entities | length == 0
```

Meaning:

- Zero matches: allow onboarding.
- One or more matches: reject onboarding.

This is an officially documented Port pattern for preventing duplicate entity creation. Replace the blueprint and input identifiers with the actual identifiers in your environment.

Port

+1

Note: This example uses Port's legacy Self-Service Actions permission configuration, not the newer Workflow condition node.

### Option B — Recommended for new Port Workflows

For a new workflow, put a validation webhook before the agent-registration step.

1. Configure a Self-Service Trigger.
2. Add an HTTP/webhook action that calls your validation service.
3. Have the service query Port's catalog for the `_ai_agent` blueprint.
4. Compare the requested identifier with existing identifiers.
5. Return a duplicate or available result.
6. Add a Condition node to branch accordingly.
7. Only the available branch proceeds to agent registration.

Port's newer workflows support self-service triggers, action nodes, and condition nodes.

Port

+2

## 4. Port API query for duplicate detection

Your validation service can call Port's Search Entities API.

Endpoint:

http

```http
POST https://api.port.io/v1/blueprints/_ai_agent/entities/search
Authorization: Bearer YOUR_PORT_TOKEN
Content-Type: application/json
```

Request body:

json

```json
{
  "combinator": "and",
  "rules": [
    {
      "property": "$identifier",
      "operator": "=",
      "value": "devops-assistant"
    }
  ]
}
```

This searches the `_ai_agent` blueprint for the requested identifier. Port documents this blueprint-specific search endpoint.

Port

Your validation service should return a result such as:

json

```json
{
  "exists": true,
  "agent_identifier": "devops-assistant",
  "message": "Agent identifier already exists"
}
```

Or, if available:

json

```json
{
  "exists": false,
  "agent_identifier": "devops-assistant",
  "message": "Agent identifier is available"
}
```

## 5. Configure the Condition node

Use the validation result to create two branches:

| Condition | Workflow action |
| --- | --- |
| `exists == true` | Stop onboarding and show duplicate error |
| `exists == false` | Continue agent registration |

The exact JQ expression depends on the output structure of your webhook node.

Port's Condition nodes support JQ expressions and separate workflow outlets.

Port

## 6. Important: Prevent race conditions

There is one additional consideration.

Imagine two developers onboard an agent named `devops-assistant` at almost exactly the same time.

Both workflows could:

1. Search Port.
2. Find no existing agent.
3. Pass validation.
4. Attempt registration.

To prevent this, implement an atomic uniqueness constraint in your registration service or database. Do not rely solely on the initial search.

## My recommended final architecture

## Agent onboarding governance

1. Self-Service Trigger
   User submits agent name and description.
2. Normalize Identifier
   Generate a standardized, lowercase identifier.
3. Port Catalog Search
   Search `_ai_agent` for an existing identifier.
4. Uniqueness Validation
   Reject duplicates and return a meaningful error.
5. Atomic Registration
   Reserve the identifier and create the agent.
6. Update Port Catalog
   Register the successfully created agent in Port.

## One architectural question

How are you currently registering agents in Port?

Agent registration method

Port built-in AI agent onboarding Port built-in AI agent onboarding

Port Self-Service Workflow

Custom API integration

Terraform or GitOps

Other

Agent blueprint identifier

\_ai\_agent

 Continue

With this information, I can give you the actual Port workflow configuration, API request, and validation logic rather than just the conceptual design.
