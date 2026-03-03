# CLAUDE.md — tripit-mcp

## Project Overview

**tripit-mcp** is a Go-based Model Context Protocol (MCP) server that integrates with the [TripIt API](https://tripit.github.io/api/) to expose travel itinerary data and trip management capabilities to LLM-powered applications (Claude Desktop, Claude Code, etc.).

The server allows AI assistants to read, search, and manage TripIt travel data through MCP tools, resources, and prompts.

## Tech Stack

- **Language**: Go (1.22+)
- **MCP SDK**: `github.com/modelcontextprotocol/go-sdk` (official Go SDK, v1.4+)
- **TripIt API**: v1, OAuth 1.0 authentication
- **Transport**: stdio (primary), streamable HTTP (optional)
- **Schema validation**: JSON Schema via `jsonschema` struct tags

## Project Structure

```
tripit-mcp/
├── CLAUDE.md              # This file — AI assistant guide
├── go.mod                 # Go module definition
├── go.sum                 # Dependency checksums
├── main.go                # Entry point: server setup, transport, run
├── cmd/                   # CLI entry points (if multiple binaries)
├── internal/
│   ├── server/            # MCP server setup and tool/resource registration
│   ├── tripit/            # TripIt API client (OAuth, HTTP, endpoints)
│   ├── tools/             # MCP tool handlers (list trips, get trip, create trip, etc.)
│   ├── resources/         # MCP resource providers (trip data, profile)
│   └── auth/              # OAuth 1.0 token management and storage
├── pkg/                   # Shared types and utilities (if needed)
├── testdata/              # Test fixtures (sample API responses)
├── Makefile               # Build, test, lint commands
├── .goreleaser.yml        # Release configuration (if applicable)
└── .github/               # CI/CD workflows
```

## Development Commands

```bash
# Build
go build -o tripit-mcp .

# Run
go run .

# Test
go test ./...

# Test with verbose output
go test -v ./...

# Test with race detection
go test -race ./...

# Lint (if golangci-lint is configured)
golangci-lint run

# Format
gofmt -w .
go vet ./...

# Tidy dependencies
go mod tidy
```

## TripIt API Reference

### Authentication

TripIt uses **OAuth 1.0** three-legged flow:

1. **Request Token**: `POST https://api.tripit.com/oauth/request_token`
2. **User Authorization**: Redirect to `https://www.tripit.com/oauth/authorize?oauth_token=<token>`
3. **Access Token**: `POST https://api.tripit.com/oauth/access_token`
4. **API Calls**: `https://api.tripit.com/v1/...` with OAuth signature

### Key API Endpoints

| Operation | Endpoint |
|-----------|----------|
| List trips | `GET /v1/list/trip` |
| Get trip | `GET /v1/get/trip/id/<id>` |
| Create trip | `POST /v1/create/trip` |
| Delete trip | `GET /v1/delete/trip/id/<id>` |
| List objects (air, hotel, etc.) | `GET /v1/list/object` |
| Get profile | `GET /v1/get/profile` |

### Key Data Objects

- **Trip** — primary container for travel plans
- **AirObject** — flight segments
- **HotelObject** — hotel reservations
- **CarObject** — car rentals
- **RailObject** — train bookings
- **ActivityObject** — activities and tours
- **NoteObject** — trip notes

## MCP Server Architecture

### Tools (LLM-callable actions)

Tools follow the official Go SDK pattern with typed input/output structs:

```go
type ListTripsInput struct {
    Past     bool   `json:"past" jsonschema:"include past trips"`
    PageSize int    `json:"page_size,omitempty" jsonschema:"number of trips per page"`
}

func ListTrips(ctx context.Context, req *mcp.CallToolRequest, input ListTripsInput) (
    *mcp.CallToolResult, ListTripsOutput, error,
) {
    // Implementation
}

// Registration:
mcp.AddTool(server, &mcp.Tool{
    Name:        "list_trips",
    Description: "List trips from the user's TripIt account",
}, ListTrips)
```

### Resources (read-only data)

Expose trip data as browsable resources with URIs like `tripit://trip/<id>`.

### Prompts (reusable templates)

Provide prompt templates for common travel queries (e.g., trip summary, packing list).

## Coding Conventions

### Go Style

- Follow standard Go conventions: [Effective Go](https://go.dev/doc/effective_go), [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- Use `gofmt` formatting (enforced)
- Exported names get doc comments; unexported names use comments only where the logic is non-obvious
- Error handling: return errors, don't panic; wrap errors with `fmt.Errorf("context: %w", err)`
- Use `context.Context` for cancellation and timeouts on all I/O operations

### Naming

- Package names: short, lowercase, no underscores (e.g., `tripit`, `tools`, `auth`)
- Files: lowercase with underscores (e.g., `list_trips.go`, `oauth_client.go`)
- Interfaces: verb-noun or `-er` suffix (e.g., `TripLister`, `TokenStore`)
- Test files: `*_test.go` in the same package

### Project Patterns

- **internal/** for non-public packages — keeps API surface minimal
- **Table-driven tests** preferred for tool handlers
- **Dependency injection** via interfaces for the TripIt API client (enables testing with mocks)
- **No global state** — pass dependencies explicitly through constructors or context
- **Struct tags** for JSON serialization and JSON Schema generation (`json`, `jsonschema`)

### Error Handling

- Return `*mcp.CallToolResult` with `IsError: true` for tool-level failures the LLM should see
- Return Go `error` for infrastructure failures (network, auth)
- Use sentinel errors or custom error types for distinct failure modes

### Testing

- Unit tests for tool handlers with mock TripIt client
- Integration tests (gated behind build tags or env vars) for real API calls
- Test fixtures in `testdata/` as JSON files matching TripIt API responses
- Use `httptest.NewServer` for HTTP-level mocking when testing the TripIt client

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `TRIPIT_API_KEY` | OAuth consumer key from TripIt developer portal | Yes |
| `TRIPIT_API_SECRET` | OAuth consumer secret | Yes |
| `TRIPIT_ACCESS_TOKEN` | User's OAuth access token | Yes |
| `TRIPIT_ACCESS_TOKEN_SECRET` | User's OAuth access token secret | Yes |

**Security**: Never commit credentials. Use environment variables or a secure credential store. The `.gitignore` must exclude any local config files containing secrets.

## MCP Client Configuration

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "tripit": {
      "command": "/path/to/tripit-mcp",
      "env": {
        "TRIPIT_API_KEY": "your-key",
        "TRIPIT_API_SECRET": "your-secret",
        "TRIPIT_ACCESS_TOKEN": "your-token",
        "TRIPIT_ACCESS_TOKEN_SECRET": "your-token-secret"
      }
    }
  }
}
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `github.com/modelcontextprotocol/go-sdk` | Official MCP SDK — server, tools, resources, transports |
| OAuth 1.0 library (e.g., `github.com/dghubble/oauth1`) | TripIt OAuth authentication |
| Standard library (`net/http`, `encoding/json`, `context`) | HTTP client, JSON, context propagation |

## Git Workflow

- **Main branch**: `main`
- **Feature branches**: `feature/<description>` or `claude/<description>`
- Commit messages: imperative mood, concise summary line, optional body for context
- Run `go test ./...` and `go vet ./...` before committing
- Keep commits focused — one logical change per commit

## Key Design Decisions

1. **Official Go SDK over community alternatives** — `modelcontextprotocol/go-sdk` is co-maintained by Google and Anthropic, ensuring spec compliance and long-term support
2. **OAuth 1.0 (not 2.0)** — TripIt API exclusively uses OAuth 1.0
3. **stdio transport as default** — simplest integration path for Claude Desktop; streamable HTTP can be added for remote deployments
4. **internal/ packages** — prevents external consumers from depending on implementation details
5. **Interface-based TripIt client** — enables unit testing without real API calls
