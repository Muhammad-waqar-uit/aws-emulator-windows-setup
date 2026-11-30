# AWS Emulator on Windows: Docker Compose and Two UIs

Windows-friendly Docker Compose setup for one AWS Emulator container with two web consoles: StackPort and Emulator UI. Both consoles connect to the same emulator and share its resources.

This is a community setup and is not affiliated with AWS or the maintainers of the UI projects.

| Component | Address |
|---|---|
| AWS Emulator API | `https://127.0.0.1:9297` |
| StackPort | [http://localhost:8080](http://localhost:8080) |
| Emulator UI | [http://localhost:8081](http://localhost:8081) |

## Prerequisites

- Docker Desktop installed and running.
- PowerShell.
- Internet access for the initial image pulls and AWS Emulator package download.

## Quick start

Clone this repository and build the AWS Emulator image:

```powershell
git clone https://github.com/Muhammad-waqar-uit/aws-emulator-windows-setup.git
Set-Location .\aws-emulator-windows-setup
docker build -t aws-emulator .
```

Create the shared folder and Docker network, then start the stack:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.aws\emulator" | Out-Null
docker network inspect aws-emulator *> $null
if ($LASTEXITCODE -ne 0) { docker network create aws-emulator }
docker compose up -d
```

Open the two consoles:

```powershell
Start-Process "http://localhost:8080"
Start-Process "http://localhost:8081"
```

## Start it next time

After initial setup, open PowerShell in the cloned repository folder and run:

```powershell
docker compose up -d
Start-Process "http://localhost:8080"
Start-Process "http://localhost:8081"
```

The containers run in the background, so you can close PowerShell. Docker Desktop must be running; enable its **Start Docker Desktop when you sign in** setting to have the services return after signing in to Windows.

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

Stop the emulator and both UIs:

```powershell
docker compose down
```

Start the full stack again:

```powershell
docker compose up -d
```

The emulator keeps resources in memory, so stopping, restarting, or recreating it clears those resources. Its credentials and certificates in `$env:USERPROFILE\.aws\emulator` remain available.

To rebuild the emulator image after changing the Dockerfile or when you want a newer package:

```powershell
docker build -t aws-emulator .
docker compose up -d --force-recreate
```

To update Emulator UI to the latest published image without rebuilding or restarting the emulator:

```powershell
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
