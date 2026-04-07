# CSDb Deployment: Cloudflare Workers & CLI Setup

The following files were used as context for generating this wiki page:

- [server/README.md](server/README.md)
- [server/mcp.json](server/mcp.json)
- [server/setup.sh](server/setup.sh)
- [server/wrangler.jsonc](server/wrangler.jsonc)





The **CSDb (Claude Sleuth Database)** is a persistent investigation database implemented as an MCP (Model Context Protocol) server. It leverages **Cloudflare Workers** and **Cloudflare D1** (a distributed SQLite database) to provide cross-session persistence for entities, relationships, timelines, and investigation notebooks. This allows a Claude-based investigator to maintain a "source of truth" that survives beyond the context window of a single chat session.

### Deployment Options

The CSDb can be deployed using a simplified one-click web interface or via the `wrangler` CLI for more granular control.

#### 1. One-Click Deployment
For rapid setup, the repository provides a pre-configured deployment button that automates the creation of the Worker and the D1 database instance.

*   **Process**:
    1.  Navigate to the `server/` directory in the repository.
    2.  Click the **Deploy to Cloudflare Workers** button [server/README.md:7-7]().
    3.  Authorize the Cloudflare account.
    4.  The tables are initialized automatically upon the first tool execution [server/README.md:14-14]().

#### 2. CLI Setup (`setup.sh`)
The `setup.sh` script provides an automated command-line workflow for users who prefer using the `wrangler` toolchain.

*   **Key Functions of `setup.sh`**:
    *   **Database Creation**: Executes `wrangler d1 create sleuth-db` to initialize the storage layer [server/setup.sh:17-17]().
    *   **ID Extraction**: Automatically parses the UUID of the newly created database from the CLI output [server/setup.sh:29-33]().
    *   **Configuration Patching**: Uses `sed` to inject the real `database_id` into the `wrangler.jsonc` configuration file [server/setup.sh:49-49]().
    *   **Schema Application**: Executes the `schema.sql` file against the D1 instance to create the 9 required tables [server/setup.sh:54-55]().
    *   **Deployment**: Runs `wrangler deploy` to push the `worker.js` logic to the Cloudflare Edge [server/setup.sh:59-59]().

**Sources:** [server/README.md:5-21](), [server/setup.sh:1-70]()

---

### Configuration & Infrastructure

The deployment is governed by `wrangler.jsonc`, which defines the environment bindings and the entry point for the MCP server.

| Component | Identifier | Description |
| :--- | :--- | :--- |
| **Worker Name** | `claude-sleuth-db` | The name of the service in the Cloudflare dashboard [server/wrangler.jsonc:11-11](). |
| **Main Entry** | `worker.js` | The JavaScript file containing the MCP tool logic and D1 interactions [server/wrangler.jsonc:12-12](). |
| **D1 Binding** | `DB` | The variable name used within the code to access the database [server/wrangler.jsonc:19-19](). |
| **Transport** | MCP over HTTP | Uses `POST /mcp` as the primary endpoint for tool calls [server/wrangler.jsonc:3-3](). |

#### Deployment Data Flow
The following diagram illustrates how the CLI setup bridges the local configuration to the Cloudflare Cloud environment.

**CSDb Provisioning Flow**
```mermaid
graph TD
    subgraph "Local Environment"
        A["setup.sh"] --> B["wrangler d1 create"]
        B --> C["wrangler.jsonc (Template)"]
        C -- "sed injection" --> D["wrangler.jsonc (Configured)"]
        D --> E["wrangler d1 execute --file=schema.sql"]
    end

    subgraph "Cloudflare Edge Space"
        E --> F[("D1: sleuth-db")]
        D --> G["wrangler deploy"]
        G --> H["Worker: worker.js"]
        H -- "Binding: DB" --> F
    end

    subgraph "Claude AI Space"
        I["Claude Desktop/Web"] -- "POST /mcp" --> H
    end
```
**Sources:** [server/setup.sh:15-62](), [server/wrangler.jsonc:10-24]()

---

### Connecting to Claude

Once deployed, the Worker provides a URL (typically `https://claude-sleuth-db.<subdomain>.workers.dev/mcp`). This URL must be configured as an MCP connector to allow Claude to access the 26 persistence tools.

#### MCP Configuration (`mcp.json`)
The server is designed to be added to the `mcpServers` configuration block.

```json
{
  "mcpServers": {
    "claude-sleuth-db": {
      "url": "https://claude-sleuth-db.<YOUR_SUBDOMAIN>.workers.dev/mcp"
    }
  }
}
```
**Sources:** [server/mcp.json:9-12](), [server/README.md:12-12]()

---

### MCP Tool Domains

The CSDb exposes 26 tools categorized by their functional domain within the investigation lifecycle. These tools allow the model to interact with the D1 database via the `worker.js` logic.

**Mapping Tool Domains to D1 Persistence**
```mermaid
graph LR
    subgraph "Natural Language Space (Claude)"
        N1["'Add this person to the case'"]
        N2["'What happened on June 12th?'"]
        N3["'Note this in the notebook'"]
    end

    subgraph "Code Entity Space (MCP Server)"
        T1["add_entity"]
        T2["add_timeline_event"]
        T3["save_notebook"]
        
        N1 --> T1
        N2 --> T2
        N3 --> T3
    end

    subgraph "Data Persistence (D1)"
        D1[("Table: entities")]
        D2[("Table: timeline_events")]
        D3[("Table: notebook")]

        T1 --> D1
        T2 --> D2
        T3 --> D3
    end
```

| Domain | Key Tools | Purpose |
| :--- | :--- | :--- |
| **Investigation** | `create_investigation`, `load_investigation` | Manages top-level case metadata and session context [server/README.md:29-29](). |
| **Entities** | `add_entity`, `search_entities` | Stores POLE (Person, Object, Location, Event) data [server/README.md:30-30](). |
| **Relationships** | `add_relationship`, `get_neighbors` | Persists links between entities for graph analysis [server/README.md:31-31](). |
| **Timeline** | `add_timeline_event`, `get_timeline` | Normalizes chronological data for matrix construction [server/README.md:33-33](). |
| **Evidence** | `register_evidence` | Tracks file hashes and source URLs for chain of custody [server/README.md:36-36](). |

**Sources:** [server/README.md:25-38](), [server/wrangler.jsonc:1-3]()

---
