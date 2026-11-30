# AWS Emulator with Two Web Consoles (Windows and Linux)

Cross-platform Docker Compose setup for one AWS Emulator container with two web consoles: StackPort and Emulator UI. Both consoles connect to the same emulator and share its resources. The emulator image supports Linux `amd64` and `arm64`; Docker builds the matching official AWS Emulator package for the host architecture.

This is a community setup and is not affiliated with AWS or the maintainers of the UI projects.

| Component | Address |
|---|---|
| AWS Emulator API | `https://127.0.0.1:9297` |
| StackPort | [http://localhost:8080](http://localhost:8080) |
| Emulator UI | [http://localhost:8081](http://localhost:8081) |

## Prerequisites

- Docker installed and running (Docker Desktop on Windows; Docker Engine or Docker Desktop on Linux).
- PowerShell on Windows or a Bash-compatible shell on Linux.
- Internet access for the initial image pulls and AWS Emulator package download.

## Quick start

Clone the repository and build the AWS Emulator image (Docker selects the matching `amd64` or `arm64` package):

```sh
git clone https://github.com/Muhammad-waqar-uit/aws-emulator-windows-setup.git
cd aws-emulator-windows-setup
docker build -t aws-emulator .
```

Create the shared folder and Docker network, then start the stack. On Linux:

```bash
mkdir -p "$HOME/.aws/emulator"
printf 'EMULATOR_CONTAINER_HOME=%s\nEMULATOR_UID=%s\nEMULATOR_GID=%s\n' \
  "$HOME" "$(id -u)" "$(id -g)" > .env
docker network inspect aws-emulator >/dev/null 2>&1 || docker network create aws-emulator
docker compose up -d
```

The `.env` file makes the emulator use the same home-directory path and user ID inside the container as on the Linux host, so generated credentials and configuration work with local AWS tools. It is ignored by Git.

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.aws\emulator" | Out-Null
docker network inspect aws-emulator *> $null
if ($LASTEXITCODE -ne 0) { docker network create aws-emulator }
docker compose up -d
```

Open [StackPort](http://localhost:8080) or [Emulator UI](http://localhost:8081) in your browser. The emulator API is at `https://127.0.0.1:9297`.

## Start the stack next time

From the cloned repository directory, run this on either platform:

```sh
docker compose up -d
```

Containers run in the background. On Windows, Docker Desktop must be running; enable **Start Docker Desktop when you sign in** to have the services return after signing in to Windows. On Linux, configure the Docker service to start at boot if needed.

Compose starts one emulator and both consoles as background containers; you can close the terminal afterward. All published ports are bound to this computer only. The mounted folder stores emulator credentials and certificates used by the UIs.

When migrating an existing Compose setup, connecting its emulator to the shared Docker network may recreate the container. Emulator resources are held in memory, so save or recreate any resources you need before applying the updated Compose setup.

Check that the containers are running:

```powershell
docker compose ps
```

Docker restarts these containers unless you explicitly stop them. To have them come back after signing in to Windows, configure Docker Desktop to start when you sign in.

View logs if either service needs troubleshooting:

```powershell
docker compose logs --tail 100
```

StackPort and Emulator UI run in separate containers; neither is part of the AWS Emulator image. The consoles can initially be empty because the emulator starts without your resources. Use either console, the AWS CLI, or an SDK to create resources.

## Stop, restart, or update

These commands work in PowerShell and Bash. Stop the emulator and both UIs:

```sh
docker compose down
```

Start the full stack again:

```sh
docker compose up -d
```

The emulator keeps resources in memory, so stopping, restarting, or recreating it clears those resources. Its credentials and certificates remain in `.aws/emulator` under your home directory (Windows: `$env:USERPROFILE\.aws\emulator`; Linux: `$HOME/.aws/emulator`).

To rebuild the emulator image after changing the Dockerfile or when you want a newer package:

```sh
docker build -t aws-emulator .
docker compose up -d --force-recreate
```

To update Emulator UI to the latest published image without rebuilding or restarting the emulator:

```sh
docker compose pull emulator-ui
docker compose up -d emulator-ui
```

## Troubleshooting

- **Starting from the old manually run container:** Remove it once before switching to Compose with `docker rm -f aws-emulator`. This stops the old emulator and clears its in-memory resources. Then run `docker compose up -d`.
- **A console can't connect:** Confirm the containers are running, the endpoint is `https://127.0.0.1:9297`, and the shared folder mounts in `docker-compose.yml` are present.
- **Need resource-specific endpoints:** This Compose setup publishes the main API and UI ports. Some resources need additional ports; see [To reach resource endpoints in a container](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html#to-reach-resource-endpoints-in-a-container).

## References

- [AWS Emulator Docker guide](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html)
- [StackPort AWS Emulator setup](https://github.com/DaviReisVieira/stackport#aws-emulator)
- [Emulator UI](https://github.com/D33ptar00p/emulator-ui)
