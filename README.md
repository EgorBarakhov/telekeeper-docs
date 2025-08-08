# Telekeeper Docs

## Overview

This repository contains the documentation and architectural proposals for the Telekeeper project.

---

## Repository Structure

```
telekeeper-docs/              # Root folder
├── .devcontainer/            # Devcontainer configuration files
│   ├── devcontainer.json
|   ├── docker-compose.yml
│   └── Dockerfile
├── architecture/             # Architecture design documents and diagrams
│   └── c4/
│       ├── 1_context.puml
│       ├── 2_container.puml
│       └── 3_component.puml
├── docs/                     # Main documentation content
│   └── ...
├── proposals/                # Additional proposals or ideas
├── use_cases/                # Sequence diagrams
└── README.md                 # ThisREADME file
```

---

## How to Run Devcontainer

### From VSCode Interface

1. Open the **telekeeper-docs** folder as your workspace root in VSCode.
2. Press `F1` or `Ctrl+Shift+P` to open Command Palette.
3. Select **Dev Containers: Reopen in Container**.
4. VSCode will build and start the devcontainer using the `.devcontainer` folder inside **telekeeper-docs/**.

### Using Docker CLI

1. **Build the devcontainer image:**

```bash
docker build -f .devcontainer/Dockerfile -t telekeeper-docs-devcontainer .
```

2. **Run a container based on the devcontainer image:**

```bash
docker run -it --rm \
  -v "$(pwd):/workspace:cached" \
  -w /workspace \
  telekeeper-docs-devcontainer \
  bash
```

- `-v "$(pwd):/workspace:cached"` mounts the current directory inside the container.
- `-w /workspace` sets the working directory inside the container.
- `--rm` removes the container after exit.

3. **If you need access to other Docker Compose services (e.g., plantuml),**

run the container with the shared network:

```bash
docker network create telekeeper-net # if not created yet

docker run -it --rm \
  --network telekeeper-net \
  -v "$(pwd):/workspace:cached" \
  -w /workspace \
  telekeeper-docs-devcontainer \
  bash
```

---

## Documentation & Architecture Proposals

- Place all documentation inside this repository.
- Use the `architecture/` folder for architecture designs, diagrams, and technical proposals.
- Optionally, use `proposals/` or other folders to organize ideas and future plans.
- Keep the root README for overview and instructions.
- Add new markdown files or subfolders as the project grows for better organization.
