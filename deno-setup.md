# Deno Setup Guide

This guide covers the installation and configuration of Deno runtime for the BMN Resolver.

## Why Deno?

The BMN Resolver uses Deno for several key advantages:

- **TypeScript First**: Native TypeScript support without compilation
- **Security**: Explicit permissions model for network, file system, and environment access
- **Modern APIs**: Built-in support for Web APIs, fetch, WebSockets, and crypto
- **Dependencies**: URL-based imports with built-in caching
- **Performance**: V8 engine with optimized async operations

## Installation

### macOS

Using Homebrew:
```bash
brew install deno
```

Using Shell:
```bash
curl -fsSL https://deno.land/install.sh | sh
```

### Linux

Using Shell:
```bash
curl -fsSL https://deno.land/install.sh | sh
```

Using Snap:
```bash
sudo snap install deno
```

### Windows

Using PowerShell:
```powershell
irm https://deno.land/install.ps1 | iex
```

Using Scoop:
```powershell
scoop install deno
```

### Docker

```dockerfile
FROM denoland/deno:1.40.0

WORKDIR /app

# Cache dependencies
COPY deps.ts .
RUN deno cache deps.ts

# Copy application
COPY . .

# Compile the main application
RUN deno cache src/main.ts

# Run with permissions
CMD ["run", "--allow-net", "--allow-env", "--allow-read", "src/main.ts"]
```

## Version Management

### Using dvm (Deno Version Manager)

Install dvm:
```bash
curl -fsSL https://dvm.deno.dev | sh
```

Install specific version:
```bash
dvm install 1.40.0
dvm use 1.40.0
```

### Version Requirements

The BMN Resolver requires:
- Minimum: Deno 1.38.0
- Recommended: Deno 1.40.0+
- Features used:
  - npm: specifiers (1.28+)
  - Deno.KV (1.32+)
  - Web Crypto API
  - WebSocket client

## Project Structure

```
bmn-resolver/
├── deno.json           # Deno configuration
├── deps.ts             # Centralized dependencies
├── import_map.json     # Import mappings
├── src/
│   ├── main.ts        # Entry point
│   ├── config.ts      # Configuration
│   ├── resolver/      # Core resolver logic
│   ├── chains/        # Chain-specific code
│   ├── contracts/     # Contract interfaces
│   └── utils/         # Utilities
├── tests/             # Test files
└── scripts/           # Utility scripts
```

## Configuration Files

### deno.json

```json
{
  "tasks": {
    "dev": "deno run --watch --allow-net --allow-env --allow-read src/main.ts",
    "start": "deno run --allow-net --allow-env --allow-read src/main.ts",
    "test": "deno test --allow-net --allow-env --allow-read",
    "lint": "deno lint",
    "fmt": "deno fmt",
    "cache": "deno cache deps.ts",
    "compile": "deno compile --allow-net --allow-env --allow-read --output=bmn-resolver src/main.ts"
  },
  "lint": {
    "include": ["src/", "tests/"],
    "exclude": ["src/contracts/abi/"],
    "rules": {
      "tags": ["recommended"],
      "include": ["ban-untagged-todo"],
      "exclude": ["no-explicit-any"]
    }
  },
  "fmt": {
    "include": ["src/", "tests/"],
    "exclude": ["src/contracts/abi/"],
    "options": {
      "useTabs": false,
      "lineWidth": 100,
      "indentWidth": 2,
      "singleQuote": false,
      "proseWrap": "preserve"
    }
  },
  "compilerOptions": {
    "allowJs": false,
    "strict": true,
    "jsx": "react",
    "jsxFactory": "React.createElement",
    "jsxFragmentFactory": "React.Fragment"
  },
  "importMap": "./import_map.json",
  "unstable": ["kv", "cron"],
  "nodeModulesDir": true
}
```

### import_map.json

```json
{
  "imports": {
    "@/": "./src/",
    "@std/": "https://deno.land/std@0.218.0/",
    "@oak/": "https://deno.land/x/oak@v12.6.2/",
    "ethers": "npm:ethers@6.11.0",
    "zod": "npm:zod@3.22.4",
    "@types/": "./types/"
  }
}
```

### deps.ts

Centralized dependency management:

```typescript
// Standard library
export * as log from "@std/log/mod.ts";
export * as path from "@std/path/mod.ts";
export * as dotenv from "@std/dotenv/mod.ts";
export { delay } from "@std/async/delay.ts";

// Web framework
export { Application, Router, Context } from "@oak/oak/mod.ts";
export type { Middleware } from "@oak/oak/middleware.ts";

// Ethereum
export { 
  ethers,
  Contract,
  JsonRpcProvider,
  WebSocketProvider,
  Wallet,
  formatUnits,
  parseUnits,
  type TransactionRequest,
  type TransactionResponse
} from "ethers";

// Validation
export { z } from "zod";

// WebSocket
export { WebSocket } from "@std/ws/mod.ts";

// Testing
export { 
  assertEquals,
  assertExists,
  assertRejects,
  assertThrows
} from "@std/assert/mod.ts";
```

## Development Environment

### VS Code Configuration

`.vscode/settings.json`:
```json
{
  "deno.enable": true,
  "deno.lint": true,
  "deno.unstable": true,
  "deno.importMap": "./import_map.json",
  "deno.config": "./deno.json",
  "editor.defaultFormatter": "denoland.vscode-deno",
  "[typescript]": {
    "editor.defaultFormatter": "denoland.vscode-deno"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "denoland.vscode-deno"
  }
}
```

### Environment Variables

Create `.env` file:
```bash
# Deno settings
DENO_DIR=./.deno
DENO_INSTALL_ROOT=./bin

# Application settings
LOG_LEVEL=INFO
PORT=8080

# Chain RPC endpoints
ETH_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
ETH_WS_URL=wss://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
POLYGON_RPC_URL=https://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY
POLYGON_WS_URL=wss://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY

# Resolver wallet
RESOLVER_PRIVATE_KEY=0x...

# Contract addresses
SIMPLE_ESCROW_ETH=0x...
SIMPLE_ESCROW_POLYGON=0x...
ONEINCH_ADAPTER_ETH=0x...
ONEINCH_ADAPTER_POLYGON=0x...
```

## Permissions Model

The BMN Resolver requires specific permissions:

```bash
# Development (all permissions)
deno run -A src/main.ts

# Production (restricted permissions)
deno run \
  --allow-net=eth-mainnet.g.alchemy.com,polygon-mainnet.g.alchemy.com,localhost:8080 \
  --allow-env=LOG_LEVEL,PORT,ETH_RPC_URL,POLYGON_RPC_URL,RESOLVER_PRIVATE_KEY \
  --allow-read=.env,./config \
  --allow-write=./logs \
  src/main.ts
```

### Permission Breakdown

- `--allow-net`: Network access for RPC and API server
- `--allow-env`: Environment variable access
- `--allow-read`: Read configuration files
- `--allow-write`: Write log files (optional)
- `--unstable`: For Deno.KV and cron features

## Running the Resolver

### Development Mode

```bash
# With hot reload
deno task dev

# With debugging
deno run --inspect-brk --allow-all src/main.ts
```

### Production Mode

```bash
# Using task
deno task start

# Direct execution
deno run --allow-net --allow-env --allow-read src/main.ts --production

# Compiled binary
deno task compile
./bmn-resolver --production
```

### Testing

```bash
# Run all tests
deno task test

# Run specific test
deno test tests/resolver.test.ts

# With coverage
deno test --coverage=coverage
deno coverage coverage --lcov > coverage.lcov
```

## Performance Optimization

### Memory Management

```typescript
// deno.json
{
  "tasks": {
    "start:optimized": "deno run --v8-flags=--max-old-space-size=4096 --allow-all src/main.ts"
  }
}
```

### Compilation

Create standalone executable:

```bash
deno compile \
  --allow-net \
  --allow-env \
  --allow-read \
  --target x86_64-unknown-linux-gnu \
  --output bmn-resolver-linux \
  src/main.ts
```

### Caching Strategy

```typescript
// Pre-cache all dependencies
await Deno.run({
  cmd: ["deno", "cache", "--reload", "deps.ts"],
}).status();

// Lock dependencies
await Deno.run({
  cmd: ["deno", "cache", "--lock=lock.json", "--lock-write", "deps.ts"],
}).status();
```

## Debugging

### Enable Debug Logging

```typescript
// src/config.ts
import { configure } from "@std/log/mod.ts";

await configure({
  handlers: {
    console: {
      level: "DEBUG",
      formatter: "{datetime} [{level}] {msg}",
    },
  },
  loggers: {
    default: {
      level: "DEBUG",
      handlers: ["console"],
    },
  },
});
```

### Chrome DevTools

```bash
# Start with inspector
deno run --inspect --allow-all src/main.ts

# Open Chrome
chrome://inspect

# Connect to Deno process
```

### Memory Profiling

```bash
# Generate heap snapshot
deno run --inspect --allow-all src/main.ts

# In Chrome DevTools console
> takeHeapSnapshot()
```

## Common Issues

### 1. Permission Denied

```bash
# Error
error: Uncaught PermissionDenied: Requires net access

# Solution
deno run --allow-net src/main.ts
```

### 2. Module Not Found

```bash
# Error
error: Module not found "https://deno.land/x/..."

# Solution
deno cache --reload deps.ts
```

### 3. Type Errors with npm packages

```typescript
// Add type assertions
import { ethers } from "npm:ethers@6.11.0";
const provider = new ethers.JsonRpcProvider(url) as any;
```

### 4. WebSocket Connection Issues

```typescript
// Use proper error handling
const ws = new WebSocket(url);

ws.onerror = (error) => {
  console.error("WebSocket error:", error);
  // Implement reconnection logic
};

ws.onclose = (event) => {
  if (!event.wasClean) {
    // Reconnect after delay
    setTimeout(() => connect(), 5000);
  }
};
```

## Best Practices

### 1. Dependency Management

- Pin exact versions in deps.ts
- Use lock file for consistency
- Regularly update dependencies
- Cache dependencies in Docker

### 2. Error Handling

```typescript
// Global error handler
globalThis.addEventListener("error", (event) => {
  console.error("Uncaught error:", event.error);
  event.preventDefault();
});

globalThis.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled rejection:", event.reason);
  event.preventDefault();
});
```

### 3. Resource Cleanup

```typescript
// Graceful shutdown
const abortController = new AbortController();

Deno.addSignalListener("SIGINT", () => {
  console.log("Shutting down...");
  abortController.abort();
  Deno.exit(0);
});
```

### 4. Type Safety

```typescript
// Enable strict mode in tsconfig
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

## Deployment Checklist

- [ ] Pin Deno version in Dockerfile
- [ ] Lock dependencies with lock.json
- [ ] Set appropriate permissions
- [ ] Configure environment variables
- [ ] Enable structured logging
- [ ] Set up health checks
- [ ] Configure resource limits
- [ ] Enable monitoring
- [ ] Test graceful shutdown
- [ ] Document API endpoints