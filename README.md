# Mehub

Mehub is my personal website, portfolio, and blog, powered by a custom static site generator built with Go.

I write blog posts in Markdown, manage structured content in YAML, and use Go templates and Tailwind CSS to bring everything together.

![Go](https://img.shields.io/badge/Go-00ADD8.svg?style=for-the-badge&logo=Go&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4.svg?style=for-the-badge&logo=Tailwind-CSS&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0.svg?style=for-the-badge&logo=podman&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF.svg?style=for-the-badge&logo=GitHub-Actions&logoColor=white)

## Why Mehub?

> **Philosophy**: *Automate repetition. Preserve judgment.*

I designed Mehub around this principle. For example, I decide when a blog post is ready by labeling a GitHub issue. Automation handles content synchronization, Markdown generation, and pull request creation. The final review and merge remain mine.

The same approach applies to maintaining contribution data and other repetitive tasks across the project.

- **Lightweight toolchain** — Go and the standalone Tailwind CSS CLI handle site generation.
- **Fast builds** — The entire site generates in under 10 seconds.
- **Containerized development** — Development dependencies stay isolated inside a Podman container.
- **Live reload** — Save a file and see the changes automatically in the browser.
- **Zero runtime dependencies** — The generated site is ready for static hosting.

## Local Development

The Podman container includes Go, Air, Tailwind CSS, and Python. You'll only need [Git](https://git-scm.com/), [Podman](https://podman.io/), and [Make](https://www.gnu.org/software/make/) installed locally.

```bash
git clone https://github.com/victoriacheng15/mehub.git
cd mehub

# Build the development container
make dev-build

# Start the development server
make dev-run
```

Open [http://localhost:8080](http://localhost:8080) and start editing.

[Air](https://github.com/air-verse/air) watches for file changes and automatically rebuilds the development server. The browser uses Server-Sent Events (SSE) to detect when the server restarts and reloads the page.

```mermaid
flowchart LR
    A["Save changes"] --> B
    subgraph Podman["Podman container"]
        B["Air detects changes"] --> C["Rebuild site"]
    end
    C --> D["Browser reloads"]
```

| Command | Description |
| :--- | :--- |
| `make dev-build` | Build the development container image. |
| `make dev-run` | Start the development environment with live reload. |
| `make dev-clean` | Remove the local development container image. |

## How It Works

Mehub generates a static website from Markdown posts, YAML content, and Go HTML templates.

```mermaid
flowchart TD
    A["Markdown posts"] --> D["Go static site generator"]
    B["YAML content"] --> D
    C["HTML templates"] --> D
    D --> E["HTML pages"]
    D --> F["RSS feeds"]
    D --> G["XML sitemaps"]
    D --> H["JSON APIs"]
    I["Tailwind CSS CLI"] --> J["Compiled CSS"]
    E --> K["dist/"]
    F --> K
    G --> K
    H --> K
    J --> K
```
