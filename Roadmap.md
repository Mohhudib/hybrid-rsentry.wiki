# Roadmap

## In Progress
- Fix agent WATCH_PATH env var loading via `sudo -E`
- Verify all Celery tasks work end-to-end with DATABASE_URL fix

## Planned Features

### Graph View (React Flow)
Replace the current `FileSystemTree` component with an interactive graph view:
- Nodes represent files, processes, and alerts
- Edges show relationships (which process touched which file)
- Live nodes light up on detection events
- Canary nodes flash red on hit
- Library: **React Flow** (already on React 18)
- Purpose: better threat visualization and portfolio presentation

### Exception Management UI
A settings page where you can manage the whitelist without editing code:
- Add/remove whitelisted processes
- Add/remove whitelisted paths
- Toggle exceptions on/off per rule

### Alembic Database Migrations
Currently using `create_all` on startup. Proper Alembic migrations for:
- Schema versioning
- Safe production upgrades
- Rollback support

### CI/CD with GitHub Actions
Automated workflows:
- Python tests on push
- React build verification
- Docker image build and push

### Unit Tests
- pytest for entropy, lineage, graph modules
- React Testing Library for frontend components
- Integration tests for the full detection pipeline

### Reports Page
Currently a placeholder. Planned:
- Detection summary over time period
- Alert trends by severity
- Host risk history
- Export as PDF

## Completed
- ✅ Full detection pipeline (canary → entropy → Markov → lineage → containment)
- ✅ Live WebSocket dashboard with 3 Redis channels
- ✅ AI threat analyst with two independent API keys
- ✅ Auto-containment pipeline (SIGSTOP → evidence → iptables → SIGKILL)
- ✅ Auto-acknowledgment (containment complete + AI benign classification)
- ✅ Markov chain adaptive canary repositioning
- ✅ Exception/whitelist system for false positive suppression
- ✅ Professional README
- ✅ GitHub Wiki documentation
- ✅ Merged develop → main
