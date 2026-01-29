# Eve Project Bootstrap Guide

A step-by-step guide to bootstrap a new Eve Horizon project, create a plan, and have Eve implement it.

## Prerequisites

- Node.js 18+
- Docker running locally
- GitHub account with SSH key configured
- API key for at least one harness (Anthropic, OpenAI, Z.ai, or Google)

## Step 1: Install Eve CLI

```bash
npm install -g @eve-horizon/cli
eve --version
```

## Step 2: Initialize Project

**Option A: Using eve init (recommended)**
```bash
eve init my-project
cd my-project
```

**Option B: Clone starter directly**
```bash
git clone https://github.com/Incept5/eve-horizon-starter my-project
cd my-project
rm -rf .git
git init
git add -A
git commit -m "Initial commit"
eve skills install
```

## Step 3: Profile Setup

Create a profile pointing to your Eve environment:

```bash
# For staging environment
eve profile create staging --api-url https://api.eve-staging.incept5.dev

# For local development
eve profile create local --api-url http://api.eve.lvh.me

# Set as active profile
eve profile use <profile-name>
```

Verify profile:
```bash
eve profile show
```

## Step 4: Authentication

```bash
# Check current auth status
eve auth status

# Login if needed
eve auth login

# Verify system health
eve system health
```

## Step 5: Organization Setup

List existing orgs or create a new one:

```bash
# List orgs
eve org list

# Create/ensure org exists
eve org ensure "My Company"
```

Note the org ID (e.g., `org_abc123`) for the next steps.

## Step 6: Project Setup

Create a project linked to your Git repository:

```bash
eve project ensure \
  --org <org_id> \
  --name "My Project" \
  --slug myproject \
  --repo-url "https://github.com/username/repo-name" \
  --branch main
```

Set as default in profile:
```bash
eve profile set --org <org_id> --project <proj_id>
```

## Step 7: Secrets Configuration

Eve jobs need API keys to run. Configure secrets at project scope:

**Option A: Import from file**
```bash
# Copy example and fill in your keys
cp secrets.env.example secrets.env

# Edit secrets.env with your API keys:
# - ANTHROPIC_API_KEY (for Claude)
# - OPENAI_API_KEY (for Codex)
# - Z_AI_API_KEY (for Z.ai)
# - GEMINI_API_KEY (for Gemini)
# - GITHUB_TOKEN (for repo access)
# - GHCR_USERNAME / GHCR_TOKEN (for container registry)

# Import to project scope
eve secrets import --project <proj_id> --file ./secrets.env
```

**Option B: Set individually**
```bash
eve secrets set ANTHROPIC_API_KEY "sk-ant-..." --project <proj_id>
eve secrets set GITHUB_TOKEN "ghp_..." --project <proj_id>
```

**Verify secrets:**
```bash
eve secrets list --project <proj_id>
```

## Step 8: Git Remote Setup

Create the GitHub repo and push:

```bash
# Using GitHub CLI (recommended)
gh repo create username/repo-name --public --source=. --push

# Or manually:
# 1. Create repo on github.com
# 2. Add remote and push:
git remote add origin git@github.com:username/repo-name.git
git push -u origin main
```

## Step 9: Container Registry Setup

Verify you can push to the container registry:

```bash
# Login to ghcr.io
echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USERNAME" --password-stdin

# Build and push test image
docker build -t ghcr.io/<namespace>/<project>-api:test ./apps/api
docker push ghcr.io/<namespace>/<project>-api:test
```

## Step 10: Update Manifest

Edit `.eve/manifest.yaml` to match your project:

```yaml
schema: eve/compose/v2
project: myproject  # Match your project slug

x-eve:
  defaults:
    env: test
  requires:
    secrets:
      - GHCR_USERNAME
      - GITHUB_TOKEN

registry:
  host: ghcr.io
  namespace: <your-github-username>

services:
  api:
    build:
      context: apps/api
    image: ghcr.io/<namespace>/<project>-api:latest
    ports: [3000]
```

Sync manifest to Eve:
```bash
eve project sync
```

## Step 11: Create Your Plan

Create a plan document describing what you want to build:

```bash
mkdir -p docs/plans
```

Create `docs/plans/my-feature.md`:

```markdown
# My Feature Plan

> Status: Ready
> Purpose: Describe what you're building

## Vision
Brief description of the end goal.

## Scope
- What's included
- What's not included

## Data Model
Describe your data structures.

## API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | /items | List items |
| POST | /items | Create item |

## Implementation Plan

### Phase 1 - Foundation
**Tasks:**
1. Task one
2. Task two

**Deliverable:** Working API

### Phase 2 - UI
**Tasks:**
1. Build frontend
2. Add styling

**Deliverable:** Complete UI

## Acceptance Criteria
- [ ] Criterion one
- [ ] Criterion two
```

Commit and push your plan:
```bash
git add docs/plans/my-feature.md
git commit -m "Add feature plan"
git push
```

## Step 12: Create Implementation Job

Create a job that tells Eve to implement your plan:

```bash
eve job create \
  --description "Use the eve-plan-implementation skill to implement the plan at docs/plans/my-feature.md" \
  --phase ready
```

## Step 13: Monitor Progress

Watch the job progress:

```bash
# Show job details
eve job show <job-id>

# Follow job in real-time
eve job follow <job-id>

# List all jobs
eve job list

# List child jobs (phases/tasks)
eve job list --parent <job-id>
```

## Troubleshooting

### "No harness with valid credentials"

Secrets aren't being found. Verify:
```bash
# Check secrets exist
eve secrets list --project <proj_id>

# Check harness status
eve harness list
```

### "Repository not found"

Git remote isn't set up correctly:
```bash
git remote -v
# Should show your repo URL
```

### "Manifest not found"

Sync your manifest:
```bash
eve project sync
```

### Job stuck in "ready" phase

Check if workers are running and can access your secrets. May need platform admin help.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `eve profile show` | Show current profile |
| `eve auth status` | Check authentication |
| `eve system health` | Verify API is healthy |
| `eve org list` | List organizations |
| `eve project list` | List projects |
| `eve secrets list` | List secrets |
| `eve job list` | List jobs |
| `eve job show <id>` | Show job details |
| `eve job follow <id>` | Follow job progress |
| `eve project sync` | Sync manifest to Eve |

## Example: Street Book Library

See `docs/plans/street-book-library.md` for a complete example plan that implements a neighborhood book-sharing application with:
- Book CRUD operations
- Checkout/return flow
- House number + phone identification
- One-book-per-user limit
