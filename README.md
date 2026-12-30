# Mafia Game

A monorepo with two apps:

| App | Location | Stack | Local URL |
| --- | --- | --- | --- |
| Web | `apps/web` | Next.js 16, React 19, Tailwind CSS 4 | http://localhost:3000 |
| API | `apps/api` | Spring Boot 4, Java 21, MySQL | http://localhost:8081 |

> **Current state:** this is the project skeleton. The web app shows the default
> Next.js page, the API has no endpoints yet, and the two are not connected.

## Prerequisites

- **Node.js** 20.9 or newer, and **pnpm** (tested with Node 26 and pnpm 12)
- **Java 21** or newer (tested with 21)
- **MySQL**, either run with Docker or installed locally (tested with 8.4)

You don't need to install Maven; the API includes the Maven wrapper.
To work on the web app only, you just need Node.js and pnpm.

Skip anything you already have.

**macOS** (with [Homebrew](https://brew.sh)):

```bash
brew install node pnpm
brew install --cask temurin@21
brew install --cask docker-desktop
```

**Windows** (PowerShell):

```powershell
winget install OpenJS.NodeJS.LTS
winget install EclipseAdoptium.Temurin.21.JDK
winget install Docker.DockerDesktop
```

Open a new PowerShell window so it finds Node.js, then run `npm.cmd install -g pnpm`.

On either system, open Docker Desktop once and wait until it says it's running.

### Is Docker required?

No. The project has no Dockerfile or Compose file, and both apps run directly on
your machine. This guide uses Docker only as an easy way to get a MySQL database.

## Run the web app

From the repository root:

```bash
pnpm install
pnpm --filter web dev
```

Open http://localhost:3000.

## Run the API

### 1. Start MySQL

With Docker (same command on macOS and Windows):

```bash
docker run -d --name mafia-mysql -e MYSQL_ROOT_PASSWORD=rootpass -e MYSQL_DATABASE=mafia -e MYSQL_USER=mafia -e MYSQL_PASSWORD=mafia -p 3307:3306 mysql:8.4
```

This uses port 3307 so it doesn't clash with a MySQL server already on 3306.
The first start takes a little while. MySQL is ready when `docker logs mafia-mysql`
shows `ready for connections` with `port: 3306` (the port inside the container).

After the first time, use `docker stop mafia-mysql` and `docker start mafia-mysql`.

To use your own MySQL server instead, create an empty database and a user with
full access to it, then use those details in the next step.

### 2. Create `apps/.env`

The file goes in `apps/`, **not** in `apps/api/` or the repository root. These
commands create it from the repository root, replacing any existing `apps/.env`.

macOS:

```bash
cat > apps/.env <<'END'
DB_URL=jdbc:mysql://localhost:3307/mafia
DB_USERNAME=mafia
DB_PASSWORD=mafia
END
```

Windows (PowerShell):

```powershell
"DB_URL=jdbc:mysql://localhost:3307/mafia", "DB_USERNAME=mafia", "DB_PASSWORD=mafia" | Set-Content -Encoding ascii apps\.env
```

Change the values if you use your own MySQL server (its port is usually 3306).
Git ignores this file, so don't expect it after a fresh clone, and never commit it.

### 3. Start the server

Run this from `apps/api`, because the path to `.env` is relative to that folder.

macOS:

```bash
cd apps/api
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
sh mvnw spring-boot:run
```

Windows (PowerShell):

```powershell
cd apps\api
.\mvnw.cmd spring-boot:run
```

The API is running when you see `Tomcat started on port 8081`. Opening
http://localhost:8081 returns a **404, which is expected** until endpoints are added.

Hibernate creates and updates database tables from the entity classes on startup
(`spring.jpa.hibernate.ddl-auto=update`).

## Checks

| What | Run from | Command |
| --- | --- | --- |
| Lint the web app | repository root | `pnpm --filter web lint` |
| Build the web app | repository root | `pnpm --filter web build` |
| Test the API (macOS) | `apps/api` | `sh mvnw test` |
| Test the API (Windows) | `apps/api` | `.\mvnw.cmd test` |

The API test starts the whole application, so it needs MySQL running and `apps/.env` in place.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `release version 21 not supported` | Maven is using an older Java. See [Select Java 21](#select-java-21). |
| `'url' must start with "jdbc"` | `DB_URL` wasn't loaded. Check that `apps/.env` exists and that you started the API from `apps/api`. |
| `Communications link failure` | MySQL isn't running or isn't ready yet, or the port in `DB_URL` is wrong. |
| macOS: `permission denied: ./mvnw` | Use `sh mvnw` as shown above; the script isn't marked executable. |
| Port 8081 is already in use | Stop the other process, or use another port. macOS: `SERVER_PORT=8082 sh mvnw spring-boot:run`. PowerShell: `$env:SERVER_PORT=8082; .\mvnw.cmd spring-boot:run`. |
| Windows: `running scripts is disabled on this system` | Use `pnpm.cmd` instead of `pnpm`. |
| Docker: `Cannot connect to the Docker daemon`, or a similar connection error | Open Docker Desktop and wait until it's running. |

### Select Java 21

These apply to the current terminal only.

macOS:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

Windows (PowerShell), if you installed Temurin 21 as above:

```powershell
$env:JAVA_HOME = (Get-ChildItem "C:\Program Files\Eclipse Adoptium" -Filter "jdk-21*" | Select-Object -First 1).FullName
```

## Project layout

```text
apps/
  .env                  Database settings (you create this)
  api/                  Spring Boot API
    src/main/java/      Application code
    src/main/resources/ application.properties
    src/test/java/      Tests
  web/                  Next.js app
    src/app/            Pages, layout and global styles
pnpm-workspace.yaml     pnpm workspace (web only; the API uses Maven)
```
