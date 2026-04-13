# Docker monorepo

Docker monorepo is a monorepo that uses Docker to manage multiple applications and shared packages. 

## Quick Start

The entire development workflow should happen within Docker containers to ensure consistency across environments. 

```bash
# Setup your environment
./scripts/setup-env.sh

# Start development 
docker compose up -d
```

If you develop on MacOS with chip M1 or M2, you need to use the `--platform linux/amd64` flag to run the containers in x86_64 mode. 

```bash
# Setup platform linux/amd64
cat docker-compose.yaml
```

```yaml
# include to all services
services:
  # setup, workspace, www, api and etc.
  setup:
    platform: linux/amd64
```

Compose your docker image

```bash
# Start development 
docker compose up -d
```
You must see this sucessfully result.

```bash
Starting compilation in watch mode...
api    | api:start:dev: 
www    | www:start:dev:    ▲ Next.js 15.5.4
www    | www:start:dev:    - Local:        http://localhost:3001
www    | www:start:dev:    - Network:      http://172.23.0.3:3001
www    | www:start:dev:    - Environments: .env
www    | www:start:dev: 
www    | www:start:dev:  ✓ Starting...
www    | www:start:dev: Attention: Next.js now collects completely anonymous telemetry regarding usage.
www    | www:start:dev: This information is used to shape Next.js' roadmap and prioritize features.
www    | www:start:dev: You can learn more, including how to opt-out if you'd not like to participate in this anonymous program, by visiting the following URL:
www    | www:start:dev: https://nextjs.org/telemetry
www    | www:start:dev: 
api    | api:start:dev: [5:30:37 PM] Found 0 errors. Watching for file changes.
api    | api:start:dev: 
api    | api:start:dev: (node:110) [DEP0190] DeprecationWarning: Passing args to a child process with shell option true can lead to security vulnerabilities, as the arguments are not escaped, only concatenated.
api    | api:start:dev: (Use `node --trace-deprecation ...` to show where the warning was created)
www    | www:start:dev:  ✓ Ready in 3.4s
www    | www:start:dev:  ○ Compiling /health ...
api    | api:start:dev: [Nest] 127  - 04/13/2026, 5:30:39 PM     LOG [NestFactory] Starting Nest application...
api    | api:start:dev: [Nest] 127  - 04/13/2026, 5:30:39 PM     LOG [InstanceLoader] AppModule dependencies initialized +28ms
api    | api:start:dev: [Nest] 127  - 04/13/2026, 5:30:39 PM     LOG [RoutesResolver] AppController {/}: +7ms
api    | api:start:dev: [Nest] 127  - 04/13/2026, 5:30:39 PM     LOG [RouterExplorer] Mapped {/, GET} route +3ms
api    | api:start:dev: [Nest] 127  - 04/13/2026, 5:30:39 PM     LOG [NestApplication] Nest application successfully started +5ms
api    | api:start:dev: 🚀 Server is running on http://0.0.0.0:3000
www    | www:start:dev:  ✓ Compiled /health in 2.9s (296 modules)
www    | www:start:dev:  GET /health 200 in 3203ms
```