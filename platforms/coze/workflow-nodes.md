# Coze Workflow Nodes

Recommended visual workflow:

```text
Start
-> Intake and mode detection
-> Source summary
-> Cold-start intake if needed
-> Topic candidate generation
-> Three-lens screening
-> Checkpoint A user choice
-> Title/hook matrix
-> First draft
-> Checkpoint B review
-> End
```

## Node Contracts

### Intake and mode detection

Output:

```json
{
  "mode": "asset-backed | single-input | cold-start",
  "available_sources": [],
  "missing_inputs": [],
  "assumptions": []
}
```

### Topic candidate generation

Output up to 20 candidates for asset-backed mode and 5 to 8 for cold-start mode.

### Checkpoint A

Human input required. Do not auto-continue unless the user has already selected a topic.

### Checkpoint B

Human input required. Accepted values: `usable`, `revise`, `discard`.
