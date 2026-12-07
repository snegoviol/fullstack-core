<!--    
    ================================================================================================
    
    Copyright (c) 2026 Ilya Snegov
    
    Dedicated to the public domain under the Creative Commons
    CC0 1.0 Universal Public Domain Dedication (the "Dedication").
    You may obtain a copy of the Dedication at
    
    https://creativecommons.org/publicdomain/zero/1.0/legalcode.en

    ================================================================================================
    README.md
    ================================================================================================
-->

# Full-Stack Core

> *An educational project demonstrating how to build a full-stack web application with Python. While designed for learning, its architecture — SSR, HTMX partial updates, background tasks, and consistent error handling — provides a solid foundation for real-world projects.*

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](#license)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-blue.svg)](#license)

> [!IMPORTANT]  
> **Archive Notice**
>
> This repository is no longer actively maintained and is preserved in its current state for archival, educational, and reference purposes.
>
> Originally started as a university assignment, this project gradually evolved beyond its initial academic scope. Rather than simply completing the assignment and leaving the resulting code behind, I decided to develop it further into a structured, production-oriented full-stack application, incorporating architectural patterns, infrastructure integrations, and engineering practices that make it a solid foundation for real-world projects.
>
> The repository is now being archived to preserve the completed work in its current form. Rather than continuing to maintain and periodically revise an already completed project, I have decided to direct my development efforts towards other projects.
>
> The repository will remain publicly available for anyone interested in exploring its implementation, architectural decisions, and engineering practices. In particular, it may serve as a practical reference for building Python-based full-stack applications, developing server-rendered interfaces with HTMX, implementing session-based authentication and role-based access control, orchestrating background tasks concurrently with Celery, and building reproducible development environments.

<!--    
    ================================================================================================
-->

## Project Structure at a Glance

```sh
fullstack-core/
├── packages/               # Monorepo root containing all independently deployable
│   │                       # Python modules and shared libraries. Each package
│   │                       # strictly follows the standard `src/` layout (e.g.
│   │                       # `packages/server/src/server/`) for clean imports and
│   │                       # packaging.
│   │
│   ├── server/             # FastHTML app: HTTP routing, server-rendered
│   │                       # pages, HTMX partial updates, database
│   │                       # interactions, and task delegation to the
│   │                       # workers.
│   │
│   ├── shared/             # Cross-process shared infrastructure. Contains base
│   │                       # configurations and unified client abstractions for
│   │                       # external services.
│   │
│   ├── services/           # Cross-process business logic built on top of shared
│   │                       # infrastructure. Contains self-contained service
│   │                       # modules that implement domain-specific behaviour.
│   │
│   ├── worker-inference/   # Dedicated GPU worker running text generation
│   │                       # inference via the Qwen model and Hugging Face
│   │                       # Transformers.
│   │
│   ├── worker-maintenance/ # Maintenance process package: general-purpose
│   │                       # CPU worker and Celery beat scheduler entry
│   │                       # point, running scheduled tasks (currently:
│   │                       # resetting per-user inference run quotas).
│   │
│   └── scripts/            # Standalone automation scripts for environment
│                           # bootstrapping, infrastructure initialization, and
│                           # auxiliary utility tasks.
│
├── migrations/             # Alembic migration environment and database schema
│                           # change scripts.
│
├── docs/                   # Technical documentation covering project dependencies,
│                           # codebase layout, and sequence diagrams for key user
│                           # flows.
│
├── LICENSES/               # Full texts of all licenses used in the project.
│
├── LICENSE.txt             # Licensing overview: which license applies to which files.
│
├── docker-compose.yml      # Docker Compose stack for running infrastructure
│                           # services (PostgreSQL, Redis) locally.
│
├── .env.example            # Environment variable template. Copied to .env during
│                           # bootstrapping with auto-generated credentials for
│                           # credential fields.
│
├── pixi.toml               # Pixi configuration defining feature-based
│                           # dependency groups for server, workers, and
│                           # ML inference.
│
├── pixi.lock               # Fully resolved and reproducible dependency
│                           # lockfile.
│
├── package.json            # Bun manifest declaring frontend asset dependencies.
│
├── bun.lock                # Fully resolved and reproducible JavaScript dependency
│                           # lockfile.
│
└── justfile                # Task runner: bootstrap commands, database
                            # migration targets, runtime process launchers,
                            # and Docker Compose shortcuts. Automatically
                            # manages the pixi environment per recipe.
```

<!--    
    ================================================================================================
-->

## Quick Start

### I. Prerequisites

| **Category** | **Component**               | **Requirement**                        |
| :----------- | :-------------------------- | :------------------------------------- |
| **Hardware** | **CPU**                     | Supports `x86_64` architecture         |
|              | **GPU**                     | Supports `NVIDIA CUDA`                 |
| **Software** | **Operating System**        | `GNU/Linux`-based                      |
|              | **NVIDIA Driver**           | Supports `NVIDIA CUDA Toolkit >= 12.8` |
|              | **Package Management Tool** | [`Pixi`](https://pixi.prefix.dev/latest/#installation) |
|              | **Container Tool**          | [`Docker`](https://docs.docker.com/engine/install/) |

> **Note: on these prerequisites**  
> These are not strict requirements, but rather the baseline environment where the code is 
guaranteed to run out of the box. Alternative setups are possible but may require manual 
configuration.

> **Note: on CUDA versions**  
> The `>= 12.8` constraint is enforced via Pixi's `system-requirements`, reflecting the default 
PyTorch CUDA build at the time of development. Newer driver versions are fully supported.

<!--    
    ================================================================================================
-->

### II. Setup

1. **Clone the repository**

    ```sh
    git clone https://github.com/snegoviol/fullstack-core.git
    cd fullstack-core
    ```

2. **Install dependencies**

    ```sh
    pixi run setup
    ```

3. **Activate environment**

    ```sh
    pixi shell
    ```

<!--    
    ================================================================================================
-->

### III. Launch

Once the environment is activated, the service can be launched with a single command:

```sh
just quick-start
```

The launch script will automatically execute all necessary setup steps, start the server, and open the landing page in your default web browser once the application is ready.

> **Want to see what happens under the hood?**  
> The launch script is fully documented with step-by-step comments explaining each action. You can find it here:
> - [Quick start script](./packages/scripts/src/scripts/quick_start.py)

<!--    
    ================================================================================================
-->

### IV. Cleanup

When you are done, stop the server, workers, and scheduler by terminating their terminal processes, then bring down the infrastructure containers:

```sh
just docker-down
```

<!--    
    ================================================================================================
-->

## License

Each file in this repository is licensed under one of the following licenses:

- [Apache License, Version 2.0](LICENSES/Apache-2.0.txt),
- [Creative Commons CC0 1.0 Universal Public Domain Dedication](LICENSES/CC0-1.0.txt).

The applicable license is stated in the header comment of each file. 
See [LICENSE.txt](LICENSE.txt) for details.

<!--    
    ================================================================================================
-->
