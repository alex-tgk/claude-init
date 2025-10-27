# Add New Nx Service

Add a new NestJS microservice to an Nx monorepo following ORION project patterns.

## Task

Create a new microservice in the Nx workspace with complete testing, documentation, and infrastructure:

1. **Generate Service**
   ```bash
   nx g @nx/nest:app {service-name}
   ```

2. **Service Structure**
   ```
   packages/{service-name}/
   ├── src/
   │   ├── app/
   │   │   ├── app.module.ts
   │   │   ├── app.controller.ts
   │   │   ├── app.service.ts
   │   │   └── app.controller.spec.ts
   │   ├── health/
   │   │   ├── health.module.ts
   │   │   └── health.controller.ts
   │   ├── config/
   │   │   └── configuration.ts
   │   └── main.ts
   ├── test/
   │   └── app.e2e-spec.ts
   ├── project.json
   ├── tsconfig.json
   ├── tsconfig.app.json
   ├── tsconfig.spec.json
   ├── Dockerfile
   └── README.md
   ```

3. **Core Implementation**

   **app.module.ts:**
   - ConfigModule for environment variables
   - HealthModule for health checks
   - Service-specific modules
   - Database connections (if needed)

   **main.ts:**
   - NestFactory.create()
   - Global prefix (/api)
   - CORS enabled
   - Validation pipe
   - OpenAPI/Swagger setup

   **health.controller.ts:**
   - `/health` endpoint
   - `/health/ready` endpoint
   - `/health/live` endpoint

   **configuration.ts:**
   - Typed configuration
   - Environment validation
   - Defaults for dev/prod

4. **Testing**

   **Unit Tests:**
   - Controller tests
   - Service tests
   - 80%+ coverage

   **E2E Tests:**
   - Health endpoint tests
   - Main API endpoint tests
   - Integration with other services

5. **Docker**
   ```dockerfile
   FROM node:18-alpine AS builder
   WORKDIR /app
   COPY package*.json pnpm-lock.yaml ./
   RUN npm install -g pnpm && pnpm install
   COPY . .
   RUN pnpm nx build {service-name} --prod

   FROM node:18-alpine
   WORKDIR /app
   COPY --from=builder /app/dist/packages/{service-name} ./
   EXPOSE 3000
   CMD ["node", "main.js"]
   ```

6. **Documentation**

   **README.md:**
   - Service purpose and responsibilities
   - API endpoints
   - Configuration options
   - Development setup
   - Testing instructions
   - Deployment notes

7. **Update Workspace**
   - Add service to root package.json scripts
   - Update workspace README
   - Add to docker-compose.dev.yml
   - Add to docker-compose.prod.yml

8. **Service Communication**

   **Internal (MessagePattern):**
   ```typescript
   @MessagePattern('{service}.{action}')
   async handleAction(data: ActionDto) {
     return this.service.process(data);
   }
   ```

   **External (REST):**
   ```typescript
   @Controller('{resource}')
   export class ResourceController {
     @Get(':id')
     async get(@Param('id') id: string) {
       return this.service.findOne(id);
     }
   }
   ```

## Expected Deliverables

- [ ] Service generated with Nx
- [ ] Health check endpoints working
- [ ] Configuration setup complete
- [ ] Unit tests written (80%+ coverage)
- [ ] E2E tests written
- [ ] Dockerfile created
- [ ] README documentation complete
- [ ] Service integrated into workspace
- [ ] Can start with `nx serve {service-name}`
- [ ] Can test with `nx test {service-name}`
- [ ] Can build with `nx build {service-name}`

## After Creation

1. Verify health: `curl http://localhost:3000/health`
2. Run tests: `nx test {service-name}`
3. Run e2e: `nx e2e {service-name}`
4. Check coverage: `nx test {service-name} --coverage`
5. Build: `nx build {service-name}`
6. Build Docker: `docker build -t {service-name} .`

Use the nx-monorepo-architect agent for architecture guidance.
