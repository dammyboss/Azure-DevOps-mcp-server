# Azure DevOps MCP Server

> **Built by Damilola Onadeinde**
> *DevOps Engineer & Cloud Infrastructure Specialist*

An MCP (Model Context Protocol) server for querying Azure DevOps, with a frontend UI for chat completion. This project enables natural language interaction with Azure DevOps through a ChatGPT-style interface, powered by Azure OpenAI function calling.

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)

## 🎥 Quick Demo

Watch a quick demo of the Azure DevOps MCP server in action, creating and updating work items using natural language.

[![Watch Demo](https://img.shields.io/badge/🎥_Watch_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/OjWEfAAoo_8)

## ✨ Features

- **MCP Server**: Implements the Model Context Protocol, exposing 51 Azure DevOps tools as MCP tools.
- **Frontend UI**: A Next.js-based chat interface for interacting with the MCP server via natural language.
- **Azure DevOps Integration**: Query work items, projects, builds, releases, repositories, pipelines, boards, and more using Azure DevOps REST API.
- **Environment Configuration**: Store secrets and configuration in `.env` files.
- **OpenAI Function Calling**: Uses Azure OpenAI to parse natural language queries and call the appropriate tools.
- **Real-time Data**: All tools fetch live data from your Azure DevOps organization.
- **Modern UI**: Responsive, ChatGPT‑style interface with sidebar tool listing, conversation history, and markdown rendering.

## 🏗️ Architecture Overview

```
Azure DevOps MCP Server
├── Server (Node.js + TypeScript)
│   ├── MCP Server (Model Context Protocol)
│   ├── HTTP API (Express)
│   ├── Azure DevOps Client (Axios)
│   └── OpenAI Integration (function calling)
├── Frontend (Next.js 14 + React + Tailwind CSS)
│   ├── Chat interface with message bubbles
│   ├── Sidebar with tool listing
│   ├── Real‑time tool execution
│   └── Responsive design
└── Configuration
    ├── .env (secrets)
    ├── Azure DevOps PAT
    └── Azure OpenAI credentials
```

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Azure DevOps organization with a Personal Access Token (PAT) with read/write permissions
- (Optional) Azure OpenAI service for natural language processing

### Installation

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd azure-devops-mcp
   ```

2. Install root dependencies (concurrently):
   ```bash
   npm install
   ```

3. Install server dependencies:
   ```bash
   cd server && npm install
   ```

4. Install frontend dependencies:
   ```bash
   cd ../frontend && npm install
   ```

5. Configure environment variables:
   - Copy `.env.example` to `.env` in the root directory.
   - Edit `.env` with your Azure DevOps credentials:
     ```
     AZURE_DEVOPS_ORG_URL=https://dev.azure.com/your-organization
     AZURE_DEVOPS_PAT=your-personal-access-token
     AZURE_DEVOPS_PROJECT=Your-Project-Name
     PORT=3001
     NEXT_PUBLIC_API_URL=http://localhost:3001
     AZURE_OPENAI_API_KEY=your-openai-key
     AZURE_OPENAI_ENDPOINT=https://your-openai-endpoint.cognitiveservices.azure.com
     AZURE_OPENAI_API_VERSION=2025-01-01-preview
     AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4
     ```

### Running the System

#### Option 1: Run both server and frontend concurrently (recommended)

From the root directory:
```bash
npm run dev
```

This will start:
- MCP server on `http://localhost:3001`
- Frontend on `http://localhost:3000`

#### Option 2: Run separately

**Start the MCP server:**
```bash
cd server
npm run dev
```

**Start the frontend:**
```bash
cd frontend
npm run dev
```

## 🛠️ Using the MCP Server

### As an MCP Server (stdio)

The server can be used as a standard MCP server with clients like Claude Desktop, Cursor, etc.

1. Build the server:
   ```bash
   cd server
   npm run build
   ```

2. Configure your MCP client to use the server executable:
   ```json
   {
     "mcpServers": {
       "azure-devops": {
         "command": "node",
         "args": ["/path/to/azure-devops-mcp/server/dist/index.js", "--stdio"]
       }
     }
   }
   ```

### HTTP API Endpoints

The server also exposes an HTTP API for the frontend:

- `GET /health` - Health check
- `GET /api/tools` - List available tools
- `POST /api/tools/:name` - Execute a tool with JSON arguments
- `POST /api/chat` - Chat completion with OpenAI function calling

### Using the Frontend UI

1. Open `http://localhost:3000` in your browser.
2. The sidebar shows all 51 available Azure DevOps tools.
3. Type a natural language query (e.g., "list all projects", "create a bug titled 'Login issue'", "show me recent builds").
4. The AI will parse your query, call the appropriate tool, and display the results in the chat window.
5. You can also manually select a tool from the sidebar and fill in parameters.

## 📋 Available Tools (51 Total)

| Tool Name | Description | Required Parameters | Optional Parameters |
|-----------|-------------|---------------------|---------------------|
| `list_projects` | List all projects in the Azure DevOps organization | None | None |
| `list_project_teams` | Retrieve a list of teams for the specified Azure DevOps project. | project | None |
| `get_identity_ids` | Retrieve Azure DevOps identity IDs for a provided search filter. | searchFilter | None |
| `query_work_items` | Query work items using WIQL (Azure DevOps Query Language) | wiql | None |
| `get_work_items_by_ids` | Get work items by their IDs | ids | items |
| `get_builds` | Get recent builds for the project | None | definitionId |
| `get_releases` | Get recent releases for the project | None | top |
| `create_work_item` | Create a new work item in Azure DevOps (uses the default project configured in the environment). Provide work item type and title. The project is already set, so you do not need to specify it. | workItemType, title | None |
| `update_work_item` | Update fields of an existing work item in Azure DevOps. Provide the work item ID and a fields object with field names (e.g., System.Description) and new values. You can also add an optional comment. Common field mappings: "description" -> System.Description, "title" -> System.Title, "state" -> System.State, "assigned to" -> System.AssignedTo. | id, fields | None |
| `assign_work_item` | Assign a work item to a user. Provide the work item ID and the assignee (user display name or email). Optionally add a comment. | id, assignee | None |
| `list_repositories` | List repositories in a project (default project used if not specified) | None | project |
| `list_branches` | List branches in a repository | repositoryId | None |
| `list_pull_requests` | List pull requests in a repository or project | None | repositoryId |
| `get_pull_request` | Get details of a specific pull request | repositoryId, pullRequestId | None |
| `search_code` | Search for code across repositories | searchText | None |
| `search_work_items` | Search for work items using text search | searchText | None |
| `list_wikis` | List wikis in a project | None | project |
| `get_wiki_page` | Get content of a wiki page | wikiIdentifier | None |
| `list_team_iterations` | List iterations for a team | project, team | None |
| `list_test_plans` | List test plans in a project | project | None |
| `get_current_user` | Get the currently authenticated user details | None | None |
| `list_work_item_types` | List work item types available in a project | None | project |
| `list_iterations` | List iterations (sprints) for a project | None | project |
| `list_build_definitions` | List build definitions (pipelines) for a project | None | project |
| `list_release_definitions` | List release definitions for a project | None | project |
| `list_queries` | List saved work item queries in a project | None | project |
| `get_work_item_revisions` | Get revision history of a work item | id | None |
| `get_work_item_links` | Get links (relations) of a work item | id | None |
| `create_pull_request` | Create a new pull request | repositoryId, sourceBranch, targetBranch, title | None |
| `list_commits` | List commits in a repository | repositoryId | None |
| `get_file_content` | Get content of a file in a repository | repositoryId, path | None |
| `list_areas` | List areas (classification nodes) in a project | None | project |
| `list_iteration_capacities` | Get capacity for a team iteration | project, team, iterationId | None |
| `list_work_item_categories` | List work item categories in a project | None | project |
| `list_dashboards` | List dashboards in a project | None | project |
| `list_pipelines` | List pipelines (YAML pipelines) in a project | None | project |
| `list_test_suites` | List test suites in a test plan | project, planId | None |
| `list_variable_groups` | List variable groups for pipelines | None | project |
| `list_service_endpoints` | List service endpoints (service connections) | None | project |
| `list_tags` | List tags in a project | None | project |
| `list_team_members` | List members of a team | project, team | None |
| `list_boards` | List boards (work item boards) for a team | project, team | None |
| `list_board_columns` | List columns of a board | project, team, board | None |
| `list_board_rows` | List rows of a board | project, team, board | None |
| `list_work_item_states` | List states for a work item type | project, workItemType | None |
| `list_work_item_fields` | List work item fields (metadata) | None | project |
| `list_work_item_updates` | List updates (history) for a work item | id | None |
| `list_work_item_attachments` | List attachments for a work item | id | None |
| `list_work_item_comments` | List comments for a work item | id | None |
| `list_work_item_relations` | List relations (links) for a work item | id | None |
| `list_work_item_query_results` | Run a saved query and get results | project, queryId | None |

## 💬 Example Queries

### Work Items
- "List all active bugs in the terraform-modules project"
- "Create a new task titled 'Update documentation'"
- "Assign work item 123 to John Doe"
- "Update the description of work item 456 to 'Fixed login bug'"

### Projects & Teams
- "Show me all projects"
- "List teams in the terraform-modules project"
- "Who are the members of the terraform-modules team?"

### Builds & Releases
- "Show recent builds"
- "List release definitions"
- "What's the status of the latest release?"

### Repositories & Code
- "List repositories"
- "Search for 'TODO' in the code"
- "Show me the content of README.md in the main branch"

### Boards & Sprints
- "List boards for the terraform-modules team"
- "What are the columns on the Sprint board?"
- "Show iterations for the team"

## 🔧 Development

### Server Development

- The server is written in TypeScript and uses the `@modelcontextprotocol/sdk` package.
- To modify tools, edit `server/src/index.ts`.
- To change Azure DevOps API interactions, edit `server/src/azure-devops-client.ts`.
- Rebuild with `cd server && npm run build`.

### Frontend Development

- The frontend uses Next.js 14 with App Router and Tailwind CSS.
- Components are located in `frontend/components/`.
- The main chat interface is in `frontend/app/page.tsx`.
- Run frontend development server with `cd frontend && npm run dev`.

### Adding New Tools

1. Add a new tool definition to the `tools` array in `server/src/index.ts`.
2. Implement the corresponding method in `server/src/azure-devops-client.ts`.
3. Add a case in the MCP CallTool handler switch.
4. Add a case in the HTTP API endpoint switch.
5. Add a case in the chat completion endpoint switch.
6. Test the tool via HTTP POST or the frontend.

## 🚢 Deployment

### Server Deployment

Build the server for production:
```bash
cd server
npm run build
```

The output will be in `server/dist/`. You can run it with:
```bash
node dist/index.js
```

Set environment variables on your production server.

### Frontend Deployment

Build the frontend:
```bash
cd frontend
npm run build
```

You can deploy the `frontend/.next` directory to Vercel, Netlify, or any static hosting.

### Docker Deployment

A `Dockerfile` can be created to containerize both server and frontend.

## 🔒 Environment Variables

See `.env.example` for all available variables.

| Variable | Description | Required |
|----------|-------------|----------|
| `AZURE_DEVOPS_ORG_URL` | Your Azure DevOps organization URL (e.g., `https://dev.azure.com/your-org`) | Yes |
| `AZURE_DEVOPS_PAT` | Personal Access Token with appropriate permissions | Yes |
| `AZURE_DEVOPS_PROJECT` | Default project name | Yes |
| `PORT` | HTTP server port (default `3001`) | No |
| `NEXT_PUBLIC_API_URL` | Frontend API URL (default `http://localhost:3001`) | No |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key | No (required for chat) |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint | No |
| `AZURE_OPENAI_API_VERSION` | API version | No |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | Deployment name (e.g., `gpt-4`) | No |

## 🛠️ Troubleshooting

- **Server fails to start**: Check that `.env` file exists in the root directory with correct Azure DevOps credentials.
- **Frontend cannot connect to server**: Ensure `NEXT_PUBLIC_API_URL` matches the server's port (default `http://localhost:3001`).
- **Azure DevOps API errors**: Verify your PAT has sufficient permissions (read access to projects, work items, builds, releases, etc.).
- **OpenAI function calling not working**: Ensure Azure OpenAI credentials are set and the deployment is active.
- **Tool returns empty results**: The Azure DevOps API may have no data; check your project/team names.

## ☕ Support the Developer

If you find this project helpful and would like to support my work, consider buying me a coffee!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support%20My%20Work-orange?style=for-the-badge&logo=buymeacoffee)](https://buymeacoffee.com/devopswithdami)

Your support helps me continue creating open-source tools and improving this project!

## 👨‍💻 About the Developer

**Damilola Onadeinde**
*DevOps/AI Engineer | Cloud Infrastructure Specialist | Open Source Contributor*

Connect with me:
- GitHub: [@damsconas](https://github.com/damsconas)
- LinkedIn: [Damilola Onadeinde](https://linkedin.com/in/damilola-onadeinde)
- Portfolio: [devopswithdami.com](https://devopswithdami.com)
- YouTube: [devopswithdami](https://youtube.com/devopswithdami)

## 📝 License

MIT License - feel free to use for personal or commercial projects.

## 🆘 Support

For issues or questions:
1. Check the troubleshooting section above.
2. Review Azure DevOps REST API documentation.
3. Verify Azure OpenAI service status.
4. Check server logs for detailed error messages.

## 🎉 What's Next?

- Add support for Azure DevOps Analytics queries.
- Implement real-time notifications (webhooks).
- Add more tools (test runs, approvals, permissions).
- Enhanced UI with charts and dashboards.
- Multi‑organization support.
- Export functionality for query results.

---

*Built with ❤️ by Damilola Onadeinde | [Support my work](https://buymeacoffee.com/devopswithdami)*