# How Backlog.md Works

> A Technical Report on the Architecture and Functionality of Backlog.md

**Version**: 1.20.1
**Date**: 2025-12-05
**Repository**: https://github.com/MrLesk/Backlog.md

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Architecture](#architecture)
4. [Task Management System](#task-management-system)
5. [CLI Tool](#cli-tool)
6. [MCP Integration](#mcp-integration)
7. [Web User Interface](#web-user-interface)
8. [Configuration System](#configuration-system)
9. [File System Operations](#file-system-operations)
10. [Git Integration](#git-integration)
11. [Search and Indexing](#search-and-indexing)
12. [AI Agent Integration](#ai-agent-integration)
13. [Performance Characteristics](#performance-characteristics)
14. [Development and Testing](#development-and-testing)

---

## Executive Summary

Backlog.md is a **markdown-native task management and Kanban visualization system** designed for Git repositories. It transforms any folder with a Git repository into a self-contained project board powered by plain Markdown files and a zero-configuration CLI tool.

### Key Differentiators

- **100% Local & Private**: All data stays in your repository as human-readable markdown
- **Git-Native**: Tasks are version-controlled, diffable, and merge-friendly
- **AI-First Design**: Built-in MCP (Model Context Protocol) integration for AI assistants
- **Multi-Interface**: Terminal UI, Web UI, and CLI access to the same data
- **Zero Dependencies at Runtime**: Single binary distribution

---

## Project Overview

### Problem Statement

Traditional project management tools require:
- External SaaS platforms with ongoing costs
- Network connectivity for basic operations
- Proprietary data formats that are difficult to version control
- Separate workflows from development tools

### Solution

Backlog.md solves these problems by:
- Storing all project data as markdown files in `backlog/` directory
- Using YAML frontmatter for structured metadata
- Providing multiple interfaces (CLI, Web, MCP) to the same underlying data
- Integrating seamlessly with Git workflows

### Technology Stack

| Component | Technology |
|-----------|------------|
| Runtime | Bun |
| Language | TypeScript 5 |
| CLI Framework | Commander.js |
| Web Frontend | React 19 |
| Styling | Tailwind CSS |
| Web Server | Bun.serve() |
| Search | Fuse.js |
| Markdown | gray-matter |
| Formatting | Biome |

---

## Architecture

### Directory Structure

```
project-root/
├── backlog/                    # All project management data
│   ├── tasks/                  # Active task markdown files
│   │   └── task-123 - Title.md
│   ├── drafts/                 # Draft tasks (not yet active)
│   ├── completed/              # Completed task archive
│   ├── archive/                # General archive
│   ├── docs/                   # Project documentation
│   ├── decisions/              # Architectural decision records
│   ├── config.yml              # Project configuration
│   └── readme.md               # Auto-generated status board
└── CLAUDE.md / AGENTS.md       # AI agent instructions (optional)
```

### Source Code Organization

```
src/
├── cli.ts                      # Main CLI entry point
├── core/                       # Business logic layer
│   ├── backlog.ts             # Core class (main API)
│   ├── content-store.ts       # Reactive content caching
│   ├── search-service.ts      # Fuzzy search engine
│   ├── sequences.ts           # Task execution ordering
│   └── cross-branch-tasks.ts  # Git branch task resolution
├── mcp/                        # Model Context Protocol
│   ├── server.ts              # MCP server implementation
│   ├── tools/                 # MCP tool handlers
│   └── resources/             # MCP resource providers
├── server/                     # Web API server
│   └── index.ts               # REST endpoints
├── web/                        # React frontend
│   ├── App.tsx                # Main app component
│   └── components/            # UI components
├── markdown/                   # Markdown processing
│   ├── parser.ts              # Parse markdown to Task
│   └── serializer.ts          # Serialize Task to markdown
├── file-system/               # File I/O operations
├── git/                       # Git operations
└── types/                     # TypeScript definitions
```

### Architectural Principles

1. **Single Source of Truth**: All operations go through the `Core` class
2. **Protocol Wrapper Pattern**: MCP is purely a protocol translation layer
3. **Reactive Content Store**: Event-driven caching with file watchers
4. **CLI Feature Parity**: MCP and Web UI expose subset of CLI capabilities

---

## Task Management System

### Task File Format

Tasks are stored as markdown files with YAML frontmatter:

```markdown
---
id: task-42
title: Implement user authentication
status: In Progress
assignee:
  - '@developer'
created_date: '2025-01-15 09:30'
updated_date: '2025-01-16 14:22'
labels:
  - security
  - backend
dependencies:
  - task-40
  - task-41
priority: high
milestone: v2.0
---

## Description
<!-- SECTION:DESCRIPTION:BEGIN -->
Implement JWT-based authentication for the API endpoints.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 User can register with email and password
- [ ] #2 User can login and receive JWT token
- [ ] #3 Protected routes validate JWT
<!-- AC:END -->

## Implementation Plan
<!-- SECTION:IMPLEMENTATION_PLAN:BEGIN -->
1. Set up JWT library
2. Create auth middleware
3. Implement login/register endpoints
<!-- SECTION:IMPLEMENTATION_PLAN:END -->

## Implementation Notes
<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
Using RS256 algorithm for JWT signing.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->
```

### Task Data Model

```typescript
interface Task {
  id: string;                          // "task-42"
  title: string;                       // Human-readable title
  status: TaskStatus;                  // "To Do" | "In Progress" | "Done"
  assignee: string[];                  // Array of assignees
  reporter?: string;                   // Task creator
  createdDate: string;                 // ISO datetime
  updatedDate?: string;                // Last modification
  labels: string[];                    // Categorization tags
  milestone?: string;                  // Version/sprint target
  dependencies: string[];              // Blocking task IDs
  priority?: "high" | "medium" | "low";

  // Content sections
  description?: string;
  implementationPlan?: string;
  implementationNotes?: string;
  acceptanceCriteriaItems?: AcceptanceCriterion[];

  // Hierarchy
  parentTaskId?: string;
  subtasks?: string[];

  // Metadata
  branch?: string;                     // Associated git branch
  ordinal?: number;                    // Sort order
  filePath?: string;                   // File location
  source?: "local" | "remote" | "completed";
}
```

### Acceptance Criteria

Acceptance criteria are indexed and checkable:

```typescript
interface AcceptanceCriterion {
  index: number;      // 1-based index
  text: string;       // Criterion description
  checked: boolean;   // Completion status
}
```

Operations supported:
- `--check-ac 1` - Mark criterion #1 as complete
- `--uncheck-ac 2` - Uncheck criterion #2
- `--remove-ac 3` - Remove criterion #3
- `--ac "New criterion"` - Add new criterion

### Task Lifecycle

```
Draft → Active → In Progress → Done → Completed/Archived
  │       │           │          │
  └───────┴───────────┴──────────┴── Can move back to previous states
```

1. **Draft**: Created in `backlog/drafts/`, not counted in board
2. **Active**: Promoted to `backlog/tasks/`, appears on board
3. **In Progress**: Status updated, assignee working on task
4. **Done**: Task complete, acceptance criteria checked
5. **Completed/Archived**: Moved to `backlog/completed/` or `backlog/archive/`

---

## CLI Tool

### Installation

```bash
npm i -g backlog.md      # npm
bun add -g backlog.md    # bun
brew install backlog-md  # homebrew
```

### Core Commands

#### Project Initialization

```bash
backlog init [projectName]    # Initialize new project with wizard
```

The wizard configures:
- Project name and description
- AI integration mode (MCP, CLI, or none)
- Status columns (default: To Do, In Progress, Done)
- Editor preference
- Git workflow options

#### Task Operations

```bash
# Create task
backlog task create "Task title" \
  -d "Description" \
  -a @assignee \
  -s "In Progress" \
  -l label1,label2 \
  --priority high \
  --plan "Implementation steps" \
  --ac "Acceptance criterion"

# Edit task
backlog task edit 42 \
  --status "Done" \
  --check-ac 1 \
  --append-notes "Additional notes"

# View tasks
backlog task list                 # List all tasks
backlog task list --status "To Do"  # Filter by status
backlog task 42                   # Interactive task viewer
backlog task 42 --plain           # Plain text output

# Archive/delete
backlog task archive 42           # Move to archive
backlog task delete 42            # Permanent deletion
```

#### Board Operations

```bash
backlog board view                # Terminal Kanban board
backlog board export              # Export to markdown
```

#### Search

```bash
backlog search "query"            # Fuzzy search across all content
backlog search "auth" --type task # Filter by type
```

#### Documentation

```bash
backlog doc create "Title"        # Create documentation
backlog doc list                  # List all docs
backlog decision create "Title"   # Create decision record
```

#### Web Interface

```bash
backlog browser                   # Start web UI (port 6420)
backlog browser --port 8080       # Custom port
```

#### Configuration

```bash
backlog config                    # Interactive configuration wizard
backlog config list               # Show all settings
backlog config set key value      # Set configuration value
```

### Plain Text Mode

All output commands support `--plain` flag for machine-readable output:

```bash
backlog task list --plain
backlog search "query" --plain
```

This is essential for AI agents using CLI mode.

---

## MCP Integration

### Overview

The Model Context Protocol (MCP) integration allows AI assistants to interact with Backlog.md programmatically. It's implemented as a **pure protocol wrapper** with no business logic.

### Architecture

```
┌─────────────────────────────────────────────────────┐
│                    AI Assistant                      │
│              (Claude, Gemini, Codex)                │
└─────────────────────────────────────────────────────┘
                          │
                    MCP Protocol
                    (stdio/JSON-RPC)
                          │
┌─────────────────────────────────────────────────────┐
│                   MCP Server                         │
│                 (src/mcp/server.ts)                 │
│                                                      │
│  ┌───────────────────────────────────────────────┐ │
│  │                 Tools                          │ │
│  │  task_create, task_edit, task_list, etc.      │ │
│  └───────────────────────────────────────────────┘ │
│                          │                          │
│  ┌───────────────────────────────────────────────┐ │
│  │               Resources                        │ │
│  │  backlog://workflow/overview, etc.            │ │
│  └───────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
                          │
                    Core APIs
                          │
┌─────────────────────────────────────────────────────┐
│                 Core Class                           │
│              (src/core/backlog.ts)                  │
│                                                      │
│      FileSystem    │    Git    │    Search          │
└─────────────────────────────────────────────────────┘
```

### Available Tools

| Tool | Description |
|------|-------------|
| `task_create` | Create new task |
| `task_edit` | Edit existing task |
| `task_list` | List tasks with filters |
| `task_get` | Get task details |
| `task_archive` | Archive completed task |
| `task_promote_draft` | Promote draft to active |
| `doc_create` | Create documentation |
| `doc_list` | List documents |
| `doc_get` | Get document content |
| `doc_update` | Update document |

### Available Resources

| Resource URI | Description |
|--------------|-------------|
| `backlog://workflow/overview` | Task management workflow guide |
| `backlog://init-required` | Setup instructions for uninitialized projects |

### Client Setup

**Claude Code:**
```bash
claude mcp add backlog --scope user -- backlog mcp start
```

**Codex:**
```bash
codex mcp add backlog backlog mcp start
```

**Gemini CLI:**
```bash
gemini mcp add backlog -s user backlog mcp start
```

### Design Principles

1. **No Business Logic**: MCP handlers only translate protocol to Core API calls
2. **CLI Feature Parity**: MCP exposes subset of CLI capabilities
3. **Core API Usage**: All operations route through Core class
4. **Shared Utilities**: Uses same task builders as CLI
5. **Local Only**: Stdio transport only (no network exposure)

---

## Web User Interface

### Technology Stack

- **Framework**: React 19.1.1
- **Routing**: React Router 7.9.1
- **Styling**: Tailwind CSS 4.1.13
- **Server**: Bun.serve() with WebSocket
- **Build**: Bun's native TypeScript transpilation

### Features

1. **Kanban Board**: Drag-and-drop task management
2. **Task Editor**: Rich form with all task fields
3. **Search**: Real-time fuzzy search across all content
4. **Documentation Viewer**: Read and edit project docs
5. **Decision Records**: View architectural decisions
6. **Statistics Dashboard**: Project metrics
7. **Settings Panel**: Configuration management
8. **Real-time Updates**: WebSocket-based synchronization

### REST API Endpoints

```
# Tasks
GET    /api/tasks              # List all tasks
POST   /api/tasks              # Create task
GET    /api/tasks/:id          # Get task
PUT    /api/tasks/:id          # Update task
DELETE /api/tasks/:id          # Delete task
POST   /api/tasks/:id/complete # Mark complete
POST   /api/tasks/reorder      # Reorder tasks

# Documents
GET    /api/docs               # List documents
POST   /api/docs               # Create document
GET    /api/docs/:id           # Get document
PUT    /api/docs/:id           # Update document

# Decisions
GET    /api/decisions          # List decisions
POST   /api/decisions          # Create decision
GET    /api/decisions/:id      # Get decision

# Other
GET    /api/config             # Get configuration
PUT    /api/config             # Update configuration
GET    /api/search             # Search content
GET    /api/statistics         # Project stats
GET    /api/drafts             # List drafts
POST   /api/drafts/:id/promote # Promote draft
```

### WebSocket Events

Real-time updates via WebSocket:
- `tasks-updated` - Tasks changed externally
- `config-updated` - Configuration changed

---

## Configuration System

### Configuration Layers

Configuration is resolved in order (highest priority first):

1. **CLI Flags**: Command-line arguments
2. **Project Config**: `backlog/config.yml`
3. **User Config**: `~/backlog/user`
4. **Built-in Defaults**: Hardcoded defaults

### Configuration File

```yaml
# backlog/config.yml
projectName: "My Project"
defaultAssignee: "@developer"
statuses:
  - "To Do"
  - "In Progress"
  - "Review"
  - "Done"
labels:
  - bug
  - feature
  - enhancement
milestones:
  - v1.0
  - v2.0
dateFormat: "yyyy-mm-dd hh:mm"
timezonePreference: "UTC"
defaultEditor: "code"
defaultPort: 6420
autoOpenBrowser: true
remoteOperations: false
autoCommit: true
zeroPaddedIds: 4
checkActiveBranches: true
activeBranchDays: 30
```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `projectName` | Project display name | Directory name |
| `statuses` | Kanban column names | `["To Do", "In Progress", "Done"]` |
| `labels` | Available labels | `[]` |
| `milestones` | Available milestones | `[]` |
| `dateFormat` | Date display format | `"yyyy-mm-dd hh:mm"` |
| `defaultEditor` | Editor for `backlog task edit --editor` | `"vim"` |
| `defaultPort` | Web UI port | `6420` |
| `autoOpenBrowser` | Open browser on `backlog browser` | `true` |
| `remoteOperations` | Enable git fetch for cross-branch | `true` |
| `autoCommit` | Auto-commit task changes | `false` |
| `zeroPaddedIds` | ID padding (e.g., `task-0042`) | `0` |
| `checkActiveBranches` | Check task state across branches | `true` |
| `activeBranchDays` | Days to consider branch active | `30` |

---

## File System Operations

### FileSystem Class

The `FileSystem` class (`src/file-system/operations.ts`) handles all file I/O:

```typescript
class FileSystem {
  // Configuration
  loadConfig(): Promise<BacklogConfig | null>
  saveConfig(config: BacklogConfig): Promise<void>

  // Tasks
  loadTask(id: string): Promise<Task | null>
  saveTask(task: Task): Promise<void>
  deleteTask(id: string): Promise<void>
  loadAllTasks(): Promise<Task[]>
  loadDraftTasks(): Promise<Task[]>
  loadCompletedTasks(): Promise<Task[]>

  // Documents & Decisions
  loadDocument(id: string): Promise<Document | null>
  loadDecision(id: string): Promise<Decision | null>

  // Directory management
  ensureDirectories(): Promise<void>
}
```

### File Naming Convention

Tasks follow the naming pattern:
```
task-{id} - {title}.md
```

Examples:
- `task-1 - Initial setup.md`
- `task-42 - Implement authentication.md`
- `task-0001 - Zero padded ID.md` (with `zeroPaddedIds: 4`)

### Content Caching

The `ContentStore` class provides reactive caching:

```typescript
class ContentStore {
  // Subscribe to content changes
  subscribe(listener: ContentStoreListener): () => void

  // Access cached content
  getTasks(filter?: TaskListFilter): Task[]
  getDocuments(): Document[]
  getDecisions(): Decision[]

  // Initialization
  ensureInitialized(): Promise<ContentSnapshot>
}
```

Features:
- File watchers on `backlog/tasks/`, `backlog/docs/`, `backlog/decisions/`
- Debounced updates to prevent thrashing
- Event-driven notifications to subscribers

---

## Git Integration

### GitOperations Class

```typescript
class GitOperations {
  // File staging
  addFile(filePath: string): Promise<void>
  addFiles(filePaths: string[]): Promise<void>

  // Commits
  commitTaskChange(taskId: string, message: string): Promise<void>
  commitChanges(message: string): Promise<void>

  // Branch operations
  getBranches(): Promise<string[]>
  getCurrentBranch(): Promise<string>

  // Status
  getStatus(): Promise<string>
  getLog(maxCount?: number): Promise<string>
}
```

### Auto-Commit Feature

When `autoCommit: true`:
- Task creation triggers commit: `"Create task-42: Title"`
- Task updates trigger commit: `"Update task-42: Title"`
- Task archival triggers commit: `"Archive task-42: Title"`

### Cross-Branch Task Resolution

The `cross-branch-tasks.ts` module resolves task states across git branches:

1. Identifies active branches (modified within `activeBranchDays`)
2. Loads task files from each branch
3. Resolves conflicts using `taskResolutionStrategy`:
   - `most_recent`: Use most recently modified version
   - `most_progressed`: Use version with most progress (checked ACs)

Can be disabled with `checkActiveBranches: false`.

### Git Hook Bypass

For CI/CD environments:
```bash
backlog task create "Title" --no-verify
```

Or configure globally:
```yaml
bypassGitHooks: true
```

---

## Search and Indexing

### Search Service

The `SearchService` class (`src/core/search-service.ts`) provides fuzzy search:

```typescript
class SearchService {
  search(options: SearchOptions): Promise<SearchResult[]>
}

interface SearchOptions {
  query: string;
  types?: ("task" | "document" | "decision")[];
  limit?: number;
}
```

### Search Implementation

- Uses **Fuse.js** for fuzzy matching
- Indexes task IDs with variants (`task-42`, `42`, `TASK-42`)
- Searches across:
  - Task title, description, notes
  - Document title and content
  - Decision title and content

### Search CLI

```bash
backlog search "authentication"
backlog search "auth" --type task
backlog search "api design" --type decision
```

---

## AI Agent Integration

### Integration Modes

1. **MCP Mode** (Recommended)
   - Programmatic API via Model Context Protocol
   - Rich tool and resource interface
   - Best for Claude Code, Gemini CLI, Codex

2. **CLI Mode** (Legacy)
   - Direct CLI command execution
   - Uses `--plain` flag for machine-readable output
   - Works with any command-line capable agent

3. **Manual Mode**
   - No automatic integration
   - User configures agent manually

### Agent Instruction Files

The `backlog init` wizard can create agent instruction files:

- `CLAUDE.md` - Instructions for Claude Code
- `AGENTS.md` - Generic agent instructions
- `GEMINI.md` - Instructions for Gemini CLI

These files include:
- Workflow guidelines
- Tool usage instructions
- Task creation best practices

### Guidelines Resources

Located in `src/guidelines/`:
- `agent-guidelines.md` - Comprehensive workflow documentation
- `mcp/` - MCP-specific resources

---

## Performance Characteristics

### Optimization Strategies

1. **Content Caching**
   - In-memory cache via ContentStore
   - Lazy initialization on first access
   - Event-driven updates from file watchers

2. **Search Optimization**
   - Pre-indexed content with Fuse.js
   - Task ID variant indexing
   - Incremental search support

3. **File System Watching**
   - Debounced watchers prevent thrashing
   - Graceful error handling
   - Targeted directory watching

4. **Git Operations**
   - Exponential backoff retry (2s, 4s, 8s, 16s)
   - Configurable branch activity window
   - Read-only operations skip hooks

### Performance Testing

```bash
bun run benchmark
```

Generates `test-benchmark-report.json` with:
- Per-test execution times
- Category breakdowns (mcp-, cli-, board-, etc.)
- Top 10 slowest tests

---

## Development and Testing

### Development Setup

```bash
bun install           # Install dependencies
bun run build         # Build CLI binary
bun run build:css     # Build Tailwind CSS
```

### Running Tests

```bash
bun test                              # All tests
CLAUDECODE=1 bun test                 # Failures-only output
bun test src/test/specific.test.ts    # Specific test
bun test --watch                      # Watch mode
```

### Code Quality

```bash
bunx tsc --noEmit     # Type checking
bun run check .       # Biome format + lint
```

### Pre-Commit Hooks

Husky runs Biome checks automatically:
- Format validation
- Lint checks
- Blocks commits with errors

### Test Categories

- `mcp-*.test.ts` - MCP tool functionality
- `cli-*.test.ts` - CLI command tests
- `board-*.test.ts` - Board generation
- `task-*.test.ts` - Task operations
- `dependency.test.ts` - Dependency validation

---

## Conclusion

Backlog.md is a well-architected project management system that successfully bridges developer workflows (Git, markdown, CLI) with modern AI assistants. Its key strengths include:

- **Simplicity**: Plain markdown files as the source of truth
- **Flexibility**: Multiple interfaces (CLI, Web, MCP) to same data
- **Privacy**: 100% local, no external dependencies
- **AI-Native**: Purpose-built MCP integration
- **Developer-Friendly**: Git-native, version-controlled, diffable

The codebase demonstrates clean separation of concerns, comprehensive TypeScript typing, and thoughtful architectural decisions that make it both maintainable and extensible.

---

*Report generated on 2025-12-05*
