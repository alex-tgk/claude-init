# Create New MCP Server

Scaffold a production-ready MCP server with FastMCP, Python + UV, Docker, and testing infrastructure.

## Task

Create a new MCP (Model Context Protocol) server following the proven architecture from your image-gen-mcp project:

1. **Initialize UV Python Project**
   - Use Python 3.10+
   - Configure pyproject.toml with FastMCP
   - Add pydantic, pydantic-settings for configuration

2. **Project Structure**
   ```
   {project-name}/
   ├── src/
   │   └── {project_name}/
   │       ├── server.py
   │       ├── config/
   │       ├── tools/
   │       ├── resources/
   │       ├── prompts/
   │       └── utils/
   ├── tests/
   │   ├── unit/
   │   └── integration/
   ├── scripts/
   │   └── dev.py
   ├── pyproject.toml
   ├── .env.example
   ├── run.sh
   ├── docker-compose.dev.yml
   ├── docker-compose.prod.yml
   ├── Dockerfile
   └── README.md
   ```

3. **Core Files**

   **server.py:**
   - FastMCP instance
   - Multi-transport support (STDIO, HTTP, SSE)
   - Command-line argument parsing
   - Logging configuration

   **config/:**
   - Pydantic Settings for environment variables
   - Separate configs for server, cache, storage, providers

   **tools/:**
   - At least one example MCP tool
   - Async implementation
   - Clear docstrings

   **resources/:**
   - At least one example MCP resource
   - URI-based resource access

4. **run.sh Script**
   ```bash
   # dev - HTTP transport with hot reload
   # stdio - STDIO transport for Claude Desktop
   # prod - Docker Compose production deployment
   # test - Run test suite
   # lint - Code quality checks
   ```

5. **Docker Setup**
   - Development docker-compose with hot reload
   - Production docker-compose with monitoring
   - Multi-stage Dockerfile for small images

6. **Testing**
   - pytest setup
   - Unit tests for tools/resources
   - Integration tests for server
   - Coverage target: 80%+

7. **Documentation**
   - Comprehensive README with:
     - Quick start
     - Configuration guide
     - MCP client integration (Claude Desktop, Claude Code)
     - API documentation
     - Deployment instructions

8. **.env.example**
   - All configuration options documented
   - Sensible defaults
   - API key placeholders

## Expected Deliverables

- [ ] Working MCP server with STDIO transport
- [ ] At least one functional tool
- [ ] At least one functional resource
- [ ] Test suite with 80%+ coverage
- [ ] Docker deployment working
- [ ] README with integration examples
- [ ] run.sh script functional

## After Creation

1. Test STDIO transport: `./run.sh stdio`
2. Test HTTP transport: `./run.sh dev`
3. Run tests: `./run.sh test`
4. Integrate with Claude Desktop
5. Verify all transports work

Use the mcp-server-builder agent for implementation guidance.
