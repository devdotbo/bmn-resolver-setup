# Testing Guide

This guide covers testing procedures and debugging techniques for the BMN Resolver.

## Testing Strategy

### Test Pyramid

```
         /\
        /  \    E2E Tests (10%)
       /    \   - Full system integration
      /------\  - Production-like environment
     /        \ 
    /          \  Integration Tests (30%)
   /            \ - Component integration
  /              \- External service mocks
 /----------------\
/                  \ Unit Tests (60%)
                     - Business logic
                     - Pure functions
                     - Fast execution
```

## Unit Testing

### Test Structure

```typescript
// tests/unit/order-matcher.test.ts
import { assertEquals, assertThrows } from "@std/assert/mod.ts";
import { OrderMatcher } from "../../src/matching/OrderMatcher.ts";
import { createMockOrder } from "../fixtures/orders.ts";

Deno.test("OrderMatcher", async (t) => {
  await t.step("should match compatible orders", () => {
    const matcher = new OrderMatcher();
    
    const orderA = createMockOrder({
      fromChain: 1,
      toChain: 137,
      amount: 1000n,
    });
    
    const orderB = createMockOrder({
      fromChain: 137,
      toChain: 1,
      amount: 1000n,
    });
    
    const result = matcher.canMatch(orderA, orderB);
    assertEquals(result, true);
  });

  await t.step("should reject incompatible amounts", () => {
    const matcher = new OrderMatcher();
    
    const orderA = createMockOrder({ amount: 1000n });
    const orderB = createMockOrder({ amount: 500n });
    
    const result = matcher.canMatch(orderA, orderB);
    assertEquals(result, false);
  });

  await t.step("should handle edge cases", () => {
    const matcher = new OrderMatcher();
    
    assertThrows(
      () => matcher.canMatch(null as any, null as any),
      Error,
      "Invalid order"
    );
  });
});
```

### Testing Utilities

```typescript
// tests/utils/test-helpers.ts
export function createTestContext() {
  const config = loadTestConfig();
  const db = new MockDatabase();
  const contracts = new MockContractManager();
  
  return {
    config,
    db,
    contracts,
    cleanup: async () => {
      await db.clear();
      contracts.reset();
    }
  };
}

export function mockTime(timestamp: number) {
  const original = Date.now;
  Date.now = () => timestamp;
  
  return {
    restore: () => {
      Date.now = original;
    },
    advance: (ms: number) => {
      timestamp += ms;
    }
  };
}

export async function waitForEvent<T>(
  emitter: EventEmitter,
  event: string,
  timeout = 5000
): Promise<T> {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      reject(new Error(`Timeout waiting for event: ${event}`));
    }, timeout);
    
    emitter.once(event, (data) => {
      clearTimeout(timer);
      resolve(data);
    });
  });
}
```

### Mock Implementations

```typescript
// tests/mocks/MockWebSocket.ts
export class MockWebSocket implements WebSocket {
  readonly readyState: number = WebSocket.OPEN;
  private handlers: Map<string, Function> = new Map();
  private messages: any[] = [];

  addEventListener(event: string, handler: Function) {
    this.handlers.set(event, handler);
  }

  send(data: string | ArrayBuffer) {
    this.messages.push(data);
    
    // Simulate echo response
    setTimeout(() => {
      const response = this.generateResponse(data);
      this.receiveMessage(response);
    }, 10);
  }

  close() {
    const handler = this.handlers.get("close");
    if (handler) handler({ code: 1000, reason: "Normal closure" });
  }

  receiveMessage(data: any) {
    const handler = this.handlers.get("message");
    if (handler) handler({ data: JSON.stringify(data) });
  }

  simulateError(error: Error) {
    const handler = this.handlers.get("error");
    if (handler) handler(error);
  }

  private generateResponse(data: string | ArrayBuffer): any {
    const request = JSON.parse(data as string);
    
    if (request.method === "eth_subscribe") {
      return {
        jsonrpc: "2.0",
        id: request.id,
        result: "0x" + crypto.randomUUID().replace(/-/g, "")
      };
    }
    
    return {
      jsonrpc: "2.0",
      id: request.id,
      result: null
    };
  }

  getMessages() {
    return this.messages;
  }
}
```

## Integration Testing

### Database Integration

```typescript
// tests/integration/database.test.ts
import { assertEquals } from "@std/assert/mod.ts";
import { DatabaseService } from "../../src/services/Database.ts";
import { testDatabaseUrl } from "../config.ts";

Deno.test("Database Integration", async (t) => {
  const db = new DatabaseService(testDatabaseUrl);
  
  await t.step("setup", async () => {
    await db.connect();
    await db.migrate();
  });

  await t.step("should save and retrieve orders", async () => {
    const order = {
      orderId: "0x123",
      fromChain: 1,
      toChain: 137,
      amount: "1000000",
      status: "pending"
    };
    
    await db.saveOrder(order);
    const retrieved = await db.getOrder("0x123");
    
    assertEquals(retrieved.orderId, order.orderId);
    assertEquals(retrieved.status, order.status);
  });

  await t.step("should update order status", async () => {
    await db.updateOrderStatus("0x123", "filled");
    const order = await db.getOrder("0x123");
    
    assertEquals(order.status, "filled");
  });

  await t.step("should query orders by criteria", async () => {
    // Create test data
    await db.saveOrder({
      orderId: "0x456",
      fromChain: 1,
      toChain: 137,
      status: "pending"
    });
    
    await db.saveOrder({
      orderId: "0x789",
      fromChain: 137,
      toChain: 1,
      status: "pending"
    });
    
    // Query by chain
    const orders = await db.queryOrders({
      fromChain: 1,
      status: "pending"
    });
    
    assertEquals(orders.length, 2);
  });

  await t.step("cleanup", async () => {
    await db.clear();
    await db.disconnect();
  });
});
```

### Chain Integration

```typescript
// tests/integration/chains.test.ts
import { ChainManager } from "../../src/chains/ChainManager.ts";
import { MockProvider } from "../mocks/MockProvider.ts";

Deno.test("Chain Integration", async (t) => {
  const manager = new ChainManager();
  
  // Use mock providers for testing
  manager.addProvider(1, new MockProvider({
    chainId: 1,
    blockNumber: 18900000,
    gasPrice: "50000000000"
  }));

  await t.step("should get current block", async () => {
    const block = await manager.getCurrentBlock(1);
    assertEquals(block.number, 18900000);
  });

  await t.step("should estimate gas", async () => {
    const gasEstimate = await manager.estimateGas(1, {
      to: "0x123",
      data: "0x456",
      value: "0"
    });
    
    assertEquals(gasEstimate > 21000n, true);
  });

  await t.step("should handle provider errors", async () => {
    const provider = manager.getProvider(1) as MockProvider;
    provider.simulateError(new Error("Network error"));
    
    try {
      await manager.getCurrentBlock(1);
      throw new Error("Should have thrown");
    } catch (error) {
      assertEquals(error.message.includes("Network error"), true);
    }
  });
});
```

## End-to-End Testing

### Test Scenarios

```typescript
// tests/e2e/swap-flow.test.ts
import { ResolverClient } from "../utils/client.ts";
import { TestWallet } from "../utils/wallet.ts";

Deno.test("E2E: Complete Swap Flow", async (t) => {
  const client = new ResolverClient("http://localhost:8080");
  const walletA = new TestWallet(privateKeyA);
  const walletB = new TestWallet(privateKeyB);

  await t.step("should complete ETH->Polygon USDC swap", async () => {
    // 1. Create order on Ethereum
    const orderA = await client.createOrder({
      fromChain: 1,
      toChain: 137,
      fromToken: USDC_ETH,
      toToken: USDC_POLYGON,
      amount: "1000000000", // 1000 USDC
      recipient: walletA.address
    });

    assertEquals(orderA.status, "pending");

    // 2. Create matching order on Polygon
    const orderB = await client.createOrder({
      fromChain: 137,
      toChain: 1,
      fromToken: USDC_POLYGON,
      toToken: USDC_ETH,
      amount: "1000000000",
      recipient: walletB.address
    });

    // 3. Wait for matching
    await waitForOrderStatus(client, orderA.orderId, "matched", 30000);
    await waitForOrderStatus(client, orderB.orderId, "matched", 30000);

    // 4. Verify escrow locks
    const balanceA = await getTokenBalance(USDC_ETH, ESCROW_ETH);
    assertEquals(balanceA >= BigInt(orderA.amount), true);

    // 5. Wait for completion
    await waitForOrderStatus(client, orderA.orderId, "completed", 60000);
    await waitForOrderStatus(client, orderB.orderId, "completed", 60000);

    // 6. Verify final balances
    const finalBalanceA = await getTokenBalance(USDC_POLYGON, walletA.address);
    const finalBalanceB = await getTokenBalance(USDC_ETH, walletB.address);

    assertEquals(finalBalanceA >= 995000000n, true); // After fees
    assertEquals(finalBalanceB >= 995000000n, true);
  });
});
```

### Load Testing

```typescript
// tests/load/stress-test.ts
import { Worker } from "https://deno.land/std@0.218.0/worker/mod.ts";

interface LoadTestConfig {
  duration: number;
  rps: number; // requests per second
  concurrent: number;
}

export async function runLoadTest(config: LoadTestConfig) {
  const workers: Worker[] = [];
  const results: TestResult[] = [];
  
  // Create worker pool
  for (let i = 0; i < config.concurrent; i++) {
    const worker = new Worker(
      new URL("./load-worker.ts", import.meta.url).href,
      { type: "module" }
    );
    
    worker.onmessage = (e) => {
      results.push(e.data);
    };
    
    workers.push(worker);
  }

  // Distribute load
  const requestsPerWorker = Math.ceil(config.rps / config.concurrent);
  const startTime = Date.now();

  // Start workers
  workers.forEach((worker, index) => {
    worker.postMessage({
      workerId: index,
      rps: requestsPerWorker,
      duration: config.duration,
      endpoint: "http://localhost:8080/api/v1"
    });
  });

  // Wait for completion
  await new Promise(resolve => setTimeout(resolve, config.duration * 1000));

  // Stop workers
  workers.forEach(w => w.terminate());

  // Analyze results
  return analyzeResults(results, startTime);
}

// Load worker implementation
// tests/load/load-worker.ts
self.onmessage = async (e) => {
  const { workerId, rps, duration, endpoint } = e.data;
  const interval = 1000 / rps;
  const endTime = Date.now() + duration * 1000;
  
  while (Date.now() < endTime) {
    const start = Date.now();
    
    try {
      const response = await fetch(`${endpoint}/orders`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          fromChain: 1,
          toChain: 137,
          fromToken: "0xUSDC",
          toToken: "0xUSDC",
          amount: "1000000000"
        })
      });
      
      const latency = Date.now() - start;
      
      self.postMessage({
        workerId,
        timestamp: Date.now(),
        status: response.status,
        latency,
        success: response.ok
      });
      
    } catch (error) {
      self.postMessage({
        workerId,
        timestamp: Date.now(),
        status: 0,
        latency: Date.now() - start,
        success: false,
        error: error.message
      });
    }
    
    // Wait for next request
    const elapsed = Date.now() - start;
    if (elapsed < interval) {
      await new Promise(resolve => setTimeout(resolve, interval - elapsed));
    }
  }
};
```

## Debugging Techniques

### Debug Configuration

```typescript
// src/debug/config.ts
export const debugConfig = {
  // Enable detailed logging
  logLevel: Deno.env.get("DEBUG") ? "debug" : "info",
  
  // Log all database queries
  logQueries: Deno.env.get("LOG_QUERIES") === "true",
  
  // Log all RPC calls
  logRpcCalls: Deno.env.get("LOG_RPC") === "true",
  
  // Enable performance profiling
  enableProfiling: Deno.env.get("PROFILING") === "true",
  
  // Memory dump on error
  dumpOnError: Deno.env.get("DUMP_ON_ERROR") === "true"
};
```

### Debug Logger

```typescript
// src/debug/logger.ts
export class DebugLogger {
  private contexts: Map<string, any> = new Map();

  constructor(private name: string) {}

  startTimer(label: string): () => void {
    const start = performance.now();
    
    return () => {
      const duration = performance.now() - start;
      this.log(`${label} took ${duration.toFixed(2)}ms`);
      
      if (duration > 1000) {
        this.warn(`Slow operation: ${label} (${duration.toFixed(2)}ms)`);
      }
    };
  }

  trace(message: string, data?: any) {
    if (debugConfig.logLevel === "debug") {
      console.debug(`[${this.name}] ${message}`, data || "");
    }
  }

  checkpoint(label: string, data?: any) {
    this.contexts.set(label, {
      timestamp: Date.now(),
      data,
      memory: Deno.memoryUsage()
    });
  }

  dumpCheckpoints() {
    console.log(`=== Checkpoints for ${this.name} ===`);
    
    for (const [label, context] of this.contexts) {
      console.log(`${label}:`, {
        ...context,
        memoryMB: {
          rss: (context.memory.rss / 1024 / 1024).toFixed(2),
          heapTotal: (context.memory.heapTotal / 1024 / 1024).toFixed(2),
          heapUsed: (context.memory.heapUsed / 1024 / 1024).toFixed(2)
        }
      });
    }
  }
}
```

### Memory Profiling

```typescript
// tests/debug/memory-profiler.ts
export class MemoryProfiler {
  private baseline?: Deno.MemoryUsage;
  private samples: MemorySample[] = [];

  start() {
    this.baseline = Deno.memoryUsage();
    this.samples = [];
    
    // Take samples every second
    const interval = setInterval(() => {
      this.takeSample();
    }, 1000);
    
    return () => clearInterval(interval);
  }

  takeSample() {
    const current = Deno.memoryUsage();
    
    if (this.baseline) {
      this.samples.push({
        timestamp: Date.now(),
        rss: current.rss - this.baseline.rss,
        heapTotal: current.heapTotal - this.baseline.heapTotal,
        heapUsed: current.heapUsed - this.baseline.heapUsed,
        external: current.external - this.baseline.external
      });
    }
  }

  analyze(): MemoryAnalysis {
    if (this.samples.length === 0) {
      throw new Error("No samples collected");
    }

    const heapGrowth = this.samples[this.samples.length - 1].heapUsed;
    const maxHeap = Math.max(...this.samples.map(s => s.heapUsed));
    const avgHeap = this.samples.reduce((sum, s) => sum + s.heapUsed, 0) / this.samples.length;

    // Detect potential leaks
    const isLeaking = this.detectLeak();

    return {
      duration: this.samples.length,
      heapGrowth,
      maxHeap,
      avgHeap,
      isLeaking,
      samples: this.samples
    };
  }

  private detectLeak(): boolean {
    if (this.samples.length < 10) return false;

    // Calculate linear regression
    const n = this.samples.length;
    const sumX = this.samples.reduce((sum, _, i) => sum + i, 0);
    const sumY = this.samples.reduce((sum, s) => sum + s.heapUsed, 0);
    const sumXY = this.samples.reduce((sum, s, i) => sum + i * s.heapUsed, 0);
    const sumX2 = this.samples.reduce((sum, _, i) => sum + i * i, 0);

    const slope = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);

    // If slope is positive and significant, might be a leak
    return slope > 1024 * 1024; // 1MB per second
  }
}

interface MemorySample {
  timestamp: number;
  rss: number;
  heapTotal: number;
  heapUsed: number;
  external: number;
}

interface MemoryAnalysis {
  duration: number;
  heapGrowth: number;
  maxHeap: number;
  avgHeap: number;
  isLeaking: boolean;
  samples: MemorySample[];
}
```

### Network Debugging

```typescript
// src/debug/network-inspector.ts
export class NetworkInspector {
  private requests: NetworkRequest[] = [];

  interceptFetch() {
    const originalFetch = globalThis.fetch;
    
    globalThis.fetch = async (input: RequestInfo | URL, init?: RequestInit) => {
      const request: NetworkRequest = {
        id: crypto.randomUUID(),
        url: input.toString(),
        method: init?.method || "GET",
        headers: init?.headers,
        startTime: Date.now(),
        size: init?.body ? JSON.stringify(init.body).length : 0
      };

      try {
        const response = await originalFetch(input, init);
        
        request.endTime = Date.now();
        request.duration = request.endTime - request.startTime;
        request.status = response.status;
        request.responseSize = parseInt(response.headers.get("content-length") || "0");
        
        this.requests.push(request);
        
        // Log slow requests
        if (request.duration > 1000) {
          console.warn(`Slow request: ${request.method} ${request.url} (${request.duration}ms)`);
        }
        
        return response;
      } catch (error) {
        request.endTime = Date.now();
        request.duration = request.endTime - request.startTime;
        request.error = error.message;
        
        this.requests.push(request);
        throw error;
      }
    };
  }

  getStats(): NetworkStats {
    const totalRequests = this.requests.length;
    const failedRequests = this.requests.filter(r => r.error).length;
    const avgDuration = this.requests.reduce((sum, r) => sum + r.duration, 0) / totalRequests;
    const totalBytes = this.requests.reduce((sum, r) => sum + r.size + (r.responseSize || 0), 0);

    return {
      totalRequests,
      failedRequests,
      avgDuration,
      totalBytes,
      requestsByUrl: this.groupByUrl(),
      slowestRequests: this.getSlowestRequests(10)
    };
  }

  private groupByUrl(): Record<string, number> {
    const groups: Record<string, number> = {};
    
    for (const request of this.requests) {
      const url = new URL(request.url).hostname;
      groups[url] = (groups[url] || 0) + 1;
    }
    
    return groups;
  }

  private getSlowestRequests(count: number): NetworkRequest[] {
    return [...this.requests]
      .sort((a, b) => b.duration - a.duration)
      .slice(0, count);
  }
}

interface NetworkRequest {
  id: string;
  url: string;
  method: string;
  headers?: HeadersInit;
  startTime: number;
  endTime?: number;
  duration: number;
  status?: number;
  size: number;
  responseSize?: number;
  error?: string;
}

interface NetworkStats {
  totalRequests: number;
  failedRequests: number;
  avgDuration: number;
  totalBytes: number;
  requestsByUrl: Record<string, number>;
  slowestRequests: NetworkRequest[];
}
```

## Test Commands

### Running Tests

```bash
# Run all tests
deno test

# Run specific test file
deno test tests/unit/order-matcher.test.ts

# Run tests with coverage
deno test --coverage=coverage
deno coverage coverage --lcov > coverage.lcov

# Run tests in watch mode
deno test --watch

# Run integration tests only
deno test tests/integration/

# Run with specific permissions
deno test --allow-net --allow-env --allow-read

# Run tests in parallel
deno test --parallel

# Run with filter
deno test --filter "should match orders"
```

### Test Configuration

```json
// deno.json
{
  "test": {
    "include": ["tests/"],
    "exclude": ["tests/fixtures/"],
    "files": {
      "include": ["**/*.test.ts"],
      "exclude": ["**/node_modules/**"]
    }
  },
  "coverage": {
    "include": ["src/"],
    "exclude": ["src/debug/", "src/scripts/"]
  }
}
```

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/test.yml
name: Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v3
      
      - uses: denoland/setup-deno@v1
        with:
          deno-version: v1.40.0
      
      - name: Cache dependencies
        uses: actions/cache@v3
        with:
          path: ~/.cache/deno
          key: ${{ runner.os }}-deno-${{ hashFiles('deps.ts') }}
      
      - name: Run linter
        run: deno lint
      
      - name: Run formatter check
        run: deno fmt --check
      
      - name: Run tests
        run: deno test --allow-all --coverage=coverage
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379
      
      - name: Generate coverage report
        run: deno coverage coverage --lcov > coverage.lcov
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.lcov
```

## Best Practices

### 1. Test Organization
- Group related tests
- Use descriptive test names
- Keep tests focused and independent
- Clean up after each test

### 2. Mocking
- Mock external dependencies
- Use dependency injection
- Create reusable mock utilities
- Verify mock interactions

### 3. Assertions
- Use specific assertions
- Include helpful error messages
- Test error cases
- Verify side effects

### 4. Performance
- Set timeouts for async tests
- Run tests in parallel when possible
- Use test fixtures efficiently
- Profile slow tests