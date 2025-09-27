# MCP Client in Typescript
To realize the MCP client has been used an useful template https://modelcontextprotocol.io/docs/develop/connect-local-servers

The MCP server exend the base resources by adding a prompt, resource and tool based from the article https://medium.com/@aparna_prasad/build-your-first-mcp-server-in-typescript-with-code-02af89ef2a5f

The purpose of this repository is just to get started with knowledge about MCP with a simple client

## Prerequisite
- NodeJS, Typescript installed
- A valid `ANTHROPIC_API_KEY`
- A valid `CLAUDE_VERSION`, check the [documentation](https://docs.claude.com/en/docs/about-claude/model-deprecations) to pick a non-deprecated version

## Build & Run
```cmd
npm run build && node build/index.js <PATH_MCP_SERVER>/dist/index.js
```
