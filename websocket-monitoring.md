# WebSocket Monitoring Guide

This guide covers real-time blockchain event monitoring using WebSocket connections for the BMN Resolver.

## Overview

WebSocket monitoring enables the resolver to:
- Receive blockchain events in real-time
- Maintain persistent connections to multiple chains
- Handle reconnection and error recovery
- Process events with minimal latency

## WebSocket Architecture

### Connection Manager

```typescript
// src/websocket/ConnectionManager.ts
import { WebSocket } from "https://deno.land/std@0.218.0/ws/mod.ts";
import { EventEmitter } from "https://deno.land/std@0.218.0/async/mod.ts";
import { CHAIN_REGISTRY } from "../config/chains.ts";

export interface WSConfig {
  chainId: number;
  url: string;
  reconnectDelay: number;
  maxReconnectAttempts: number;
  pingInterval: number;
  requestTimeout: number;
}

export class ConnectionManager extends EventEmitter {
  private connections: Map<number, ChainConnection> = new Map();
  private config: Map<number, WSConfig> = new Map();
  
  constructor() {
    super();
    this.initializeConfigs();
  }

  private initializeConfigs() {
    for (const [chainId, chain] of Object.entries(CHAIN_REGISTRY)) {
      if (chain.wsUrl) {
        this.config.set(Number(chainId), {
          chainId: Number(chainId),
          url: chain.wsUrl,
          reconnectDelay: 1000,
          maxReconnectAttempts: 10,
          pingInterval: 30000,
          requestTimeout: 10000
        });
      }
    }
  }

  async connect(chainId: number): Promise<void> {
    const config = this.config.get(chainId);
    if (!config) {
      throw new Error(`No WebSocket configuration for chain ${chainId}`);
    }

    const connection = new ChainConnection(config, this);
    this.connections.set(chainId, connection);
    
    await connection.connect();
  }

  async connectAll(): Promise<void> {
    const promises = [];
    for (const chainId of this.config.keys()) {
      promises.push(this.connect(chainId));
    }
    await Promise.all(promises);
  }

  getConnection(chainId: number): ChainConnection | undefined {
    return this.connections.get(chainId);
  }

  async disconnect(chainId: number): Promise<void> {
    const connection = this.connections.get(chainId);
    if (connection) {
      await connection.disconnect();
      this.connections.delete(chainId);
    }
  }

  async disconnectAll(): Promise<void> {
    const promises = [];
    for (const connection of this.connections.values()) {
      promises.push(connection.disconnect());
    }
    await Promise.all(promises);
    this.connections.clear();
  }
}

export class ChainConnection extends EventEmitter {
  private ws?: WebSocket;
  private reconnectAttempts = 0;
  private pingTimer?: number;
  private subscriptions: Map<string, Subscription> = new Map();
  private pendingRequests: Map<number, PendingRequest> = new Map();
  private nextRequestId = 1;
  private isConnected = false;

  constructor(
    private config: WSConfig,
    private manager: ConnectionManager
  ) {
    super();
  }

  async connect(): Promise<void> {
    try {
      console.log(`Connecting to chain ${this.config.chainId} at ${this.config.url}`);
      
      this.ws = new WebSocket(this.config.url);
      
      this.ws.onopen = () => {
        console.log(`Connected to chain ${this.config.chainId}`);
        this.isConnected = true;
        this.reconnectAttempts = 0;
        this.startPingTimer();
        this.resubscribe();
        this.emit("connected", this.config.chainId);
      };

      this.ws.onmessage = (event) => {
        this.handleMessage(event.data);
      };

      this.ws.onerror = (error) => {
        console.error(`WebSocket error on chain ${this.config.chainId}:`, error);
        this.emit("error", { chainId: this.config.chainId, error });
      };

      this.ws.onclose = () => {
        console.log(`Disconnected from chain ${this.config.chainId}`);
        this.isConnected = false;
        this.stopPingTimer();
        this.handleDisconnect();
      };

    } catch (error) {
      console.error(`Failed to connect to chain ${this.config.chainId}:`, error);
      this.handleDisconnect();
    }
  }

  async disconnect(): Promise<void> {
    this.stopPingTimer();
    if (this.ws) {
      this.ws.close();
      this.ws = undefined;
    }
    this.isConnected = false;
  }

  async subscribe(subscription: Subscription): Promise<string> {
    const id = crypto.randomUUID();
    this.subscriptions.set(id, subscription);

    if (this.isConnected) {
      await this.sendSubscription(id, subscription);
    }

    return id;
  }

  async unsubscribe(id: string): Promise<void> {
    const subscription = this.subscriptions.get(id);
    if (!subscription) return;

    if (this.isConnected) {
      await this.sendUnsubscription(id);
    }

    this.subscriptions.delete(id);
  }

  async request(method: string, params: any[]): Promise<any> {
    if (!this.isConnected) {
      throw new Error(`Not connected to chain ${this.config.chainId}`);
    }

    const id = this.nextRequestId++;
    const request = {
      jsonrpc: "2.0",
      id,
      method,
      params
    };

    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        this.pendingRequests.delete(id);
        reject(new Error(`Request timeout: ${method}`));
      }, this.config.requestTimeout);

      this.pendingRequests.set(id, { resolve, reject, timeout });
      
      this.ws!.send(JSON.stringify(request));
    });
  }

  private handleMessage(data: string) {
    try {
      const message = JSON.parse(data);

      // Handle RPC response
      if (message.id !== undefined) {
        const pending = this.pendingRequests.get(message.id);
        if (pending) {
          clearTimeout(pending.timeout);
          this.pendingRequests.delete(message.id);

          if (message.error) {
            pending.reject(new Error(message.error.message));
          } else {
            pending.resolve(message.result);
          }
        }
      }
      
      // Handle subscription notification
      else if (message.method === "eth_subscription") {
        const subscriptionId = message.params.subscription;
        const subscription = Array.from(this.subscriptions.entries())
          .find(([_, sub]) => sub.id === subscriptionId);

        if (subscription) {
          this.emit("event", {
            chainId: this.config.chainId,
            subscription: subscription[0],
            data: message.params.result
          });
        }
      }

    } catch (error) {
      console.error(`Failed to parse message from chain ${this.config.chainId}:`, error);
    }
  }

  private async sendSubscription(id: string, subscription: Subscription) {
    const result = await this.request("eth_subscribe", subscription.params);
    subscription.id = result;
  }

  private async sendUnsubscription(id: string) {
    const subscription = this.subscriptions.get(id);
    if (subscription?.id) {
      await this.request("eth_unsubscribe", [subscription.id]);
    }
  }

  private async resubscribe() {
    for (const [id, subscription] of this.subscriptions) {
      try {
        await this.sendSubscription(id, subscription);
      } catch (error) {
        console.error(`Failed to resubscribe ${id}:`, error);
      }
    }
  }

  private startPingTimer() {
    this.pingTimer = setInterval(() => {
      if (this.isConnected && this.ws) {
        this.ws.ping();
      }
    }, this.config.pingInterval);
  }

  private stopPingTimer() {
    if (this.pingTimer) {
      clearInterval(this.pingTimer);
      this.pingTimer = undefined;
    }
  }

  private handleDisconnect() {
    this.emit("disconnected", this.config.chainId);

    if (this.reconnectAttempts < this.config.maxReconnectAttempts) {
      this.reconnectAttempts++;
      const delay = this.config.reconnectDelay * Math.pow(2, this.reconnectAttempts - 1);
      
      console.log(`Reconnecting to chain ${this.config.chainId} in ${delay}ms (attempt ${this.reconnectAttempts})`);
      
      setTimeout(() => {
        this.connect();
      }, delay);
    } else {
      console.error(`Max reconnection attempts reached for chain ${this.config.chainId}`);
      this.emit("reconnectFailed", this.config.chainId);
    }
  }
}

interface Subscription {
  params: any[];
  id?: string;
}

interface PendingRequest {
  resolve: (value: any) => void;
  reject: (error: Error) => void;
  timeout: number;
}
```

## Event Subscription

### Contract Event Monitor

```typescript
// src/websocket/EventMonitor.ts
import { ConnectionManager } from "./ConnectionManager.ts";
import { ethers } from "ethers";
import { CHAIN_REGISTRY } from "../config/chains.ts";

export class EventMonitor {
  private subscriptions: Map<string, EventSubscription> = new Map();

  constructor(private connectionManager: ConnectionManager) {
    this.setupEventHandlers();
  }

  private setupEventHandlers() {
    this.connectionManager.on("event", (data) => {
      this.handleEvent(data);
    });

    this.connectionManager.on("connected", (chainId) => {
      console.log(`Resubscribing to events on chain ${chainId}`);
      this.resubscribeChain(chainId);
    });
  }

  async subscribeToContract(
    chainId: number,
    contractAddress: string,
    eventSignature: string,
    handler: (event: any) => void
  ): Promise<string> {
    const connection = this.connectionManager.getConnection(chainId);
    if (!connection) {
      throw new Error(`No connection for chain ${chainId}`);
    }

    // Create event filter
    const filter = {
      address: contractAddress,
      topics: [ethers.id(eventSignature)]
    };

    // Subscribe via WebSocket
    const subscriptionId = await connection.subscribe({
      params: ["logs", filter]
    });

    // Store subscription details
    const subscription: EventSubscription = {
      id: subscriptionId,
      chainId,
      contractAddress,
      eventSignature,
      filter,
      handler
    };

    this.subscriptions.set(subscriptionId, subscription);

    return subscriptionId;
  }

  async subscribeToEscrowEvents(chainId: number): Promise<void> {
    const escrowAddress = CHAIN_REGISTRY[chainId].contracts.simpleEscrow;

    // Subscribe to OrderCreated
    await this.subscribeToContract(
      chainId,
      escrowAddress,
      "OrderCreated(bytes32,address,address,uint256)",
      (event) => {
        const decoded = this.decodeOrderCreatedEvent(event);
        this.connectionManager.emit("orderCreated", {
          chainId,
          ...decoded
        });
      }
    );

    // Subscribe to OrderFilled
    await this.subscribeToContract(
      chainId,
      escrowAddress,
      "OrderFilled(bytes32,address)",
      (event) => {
        const decoded = this.decodeOrderFilledEvent(event);
        this.connectionManager.emit("orderFilled", {
          chainId,
          ...decoded
        });
      }
    );

    // Subscribe to OrderCancelled
    await this.subscribeToContract(
      chainId,
      escrowAddress,
      "OrderCancelled(bytes32)",
      (event) => {
        const decoded = this.decodeOrderCancelledEvent(event);
        this.connectionManager.emit("orderCancelled", {
          chainId,
          ...decoded
        });
      }
    );
  }

  async subscribeToAllChains(): Promise<void> {
    const promises = [];
    for (const chainId of Object.keys(CHAIN_REGISTRY)) {
      promises.push(this.subscribeToEscrowEvents(Number(chainId)));
    }
    await Promise.all(promises);
  }

  private handleEvent(data: any) {
    const subscription = this.subscriptions.get(data.subscription);
    if (!subscription) return;

    try {
      subscription.handler(data.data);
    } catch (error) {
      console.error(`Error handling event for ${subscription.eventSignature}:`, error);
    }
  }

  private async resubscribeChain(chainId: number) {
    const chainSubs = Array.from(this.subscriptions.values())
      .filter(sub => sub.chainId === chainId);

    for (const sub of chainSubs) {
      try {
        await this.subscribeToContract(
          sub.chainId,
          sub.contractAddress,
          sub.eventSignature,
          sub.handler
        );
      } catch (error) {
        console.error(`Failed to resubscribe to ${sub.eventSignature}:`, error);
      }
    }
  }

  private decodeOrderCreatedEvent(log: any): any {
    const iface = new ethers.Interface([
      "event OrderCreated(bytes32 indexed orderId, address indexed creator, address token, uint256 amount)"
    ]);

    const decoded = iface.parseLog(log);
    return {
      orderId: decoded.args[0],
      creator: decoded.args[1],
      token: decoded.args[2],
      amount: decoded.args[3],
      blockNumber: log.blockNumber,
      transactionHash: log.transactionHash
    };
  }

  private decodeOrderFilledEvent(log: any): any {
    const iface = new ethers.Interface([
      "event OrderFilled(bytes32 indexed orderId, address indexed filler)"
    ]);

    const decoded = iface.parseLog(log);
    return {
      orderId: decoded.args[0],
      filler: decoded.args[1],
      blockNumber: log.blockNumber,
      transactionHash: log.transactionHash
    };
  }

  private decodeOrderCancelledEvent(log: any): any {
    const iface = new ethers.Interface([
      "event OrderCancelled(bytes32 indexed orderId)"
    ]);

    const decoded = iface.parseLog(log);
    return {
      orderId: decoded.args[0],
      blockNumber: log.blockNumber,
      transactionHash: log.transactionHash
    };
  }
}

interface EventSubscription {
  id: string;
  chainId: number;
  contractAddress: string;
  eventSignature: string;
  filter: any;
  handler: (event: any) => void;
}
```

## Block Monitoring

### Block Header Monitor

```typescript
// src/websocket/BlockMonitor.ts
import { ConnectionManager } from "./ConnectionManager.ts";

export class BlockMonitor {
  private blockSubscriptions: Map<number, string> = new Map();
  private lastBlocks: Map<number, BlockInfo> = new Map();

  constructor(private connectionManager: ConnectionManager) {
    this.setupHandlers();
  }

  private setupHandlers() {
    this.connectionManager.on("connected", async (chainId) => {
      await this.subscribeToBlocks(chainId);
    });
  }

  async subscribeToBlocks(chainId: number): Promise<void> {
    const connection = this.connectionManager.getConnection(chainId);
    if (!connection) return;

    const subscriptionId = await connection.subscribe({
      params: ["newHeads"]
    });

    this.blockSubscriptions.set(chainId, subscriptionId);

    // Handle new blocks
    connection.on("event", (data) => {
      if (data.subscription === subscriptionId) {
        this.handleNewBlock(chainId, data.data);
      }
    });
  }

  private handleNewBlock(chainId: number, blockData: any) {
    const blockInfo: BlockInfo = {
      chainId,
      number: parseInt(blockData.number, 16),
      hash: blockData.hash,
      parentHash: blockData.parentHash,
      timestamp: parseInt(blockData.timestamp, 16),
      gasLimit: BigInt(blockData.gasLimit),
      gasUsed: BigInt(blockData.gasUsed),
      baseFeePerGas: blockData.baseFeePerGas ? BigInt(blockData.baseFeePerGas) : undefined
    };

    // Check for reorgs
    const lastBlock = this.lastBlocks.get(chainId);
    if (lastBlock && blockInfo.parentHash !== lastBlock.hash) {
      console.warn(`Potential reorg detected on chain ${chainId}`);
      this.connectionManager.emit("reorg", {
        chainId,
        oldBlock: lastBlock,
        newBlock: blockInfo
      });
    }

    this.lastBlocks.set(chainId, blockInfo);

    // Emit block event
    this.connectionManager.emit("newBlock", blockInfo);

    // Calculate metrics
    this.updateMetrics(blockInfo);
  }

  private updateMetrics(block: BlockInfo) {
    // Gas utilization
    const gasUtilization = Number(block.gasUsed) / Number(block.gasLimit);

    // Block time (if we have previous block)
    const prevBlock = this.lastBlocks.get(block.chainId);
    const blockTime = prevBlock 
      ? block.timestamp - prevBlock.timestamp 
      : undefined;

    this.connectionManager.emit("metrics", {
      chainId: block.chainId,
      blockNumber: block.number,
      gasUtilization,
      blockTime,
      baseFeePerGas: block.baseFeePerGas
    });
  }

  getLatestBlock(chainId: number): BlockInfo | undefined {
    return this.lastBlocks.get(chainId);
  }

  getBlockLag(chainId: number): number {
    const block = this.lastBlocks.get(chainId);
    if (!block) return Infinity;

    const now = Math.floor(Date.now() / 1000);
    return now - block.timestamp;
  }
}

interface BlockInfo {
  chainId: number;
  number: number;
  hash: string;
  parentHash: string;
  timestamp: number;
  gasLimit: bigint;
  gasUsed: bigint;
  baseFeePerGas?: bigint;
}
```

## Health Monitoring

### Connection Health Monitor

```typescript
// src/websocket/HealthMonitor.ts
import { ConnectionManager } from "./ConnectionManager.ts";

export class HealthMonitor {
  private healthStatus: Map<number, ChainHealth> = new Map();
  private checkInterval = 10000; // 10 seconds
  private healthTimer?: number;

  constructor(private connectionManager: ConnectionManager) {
    this.setupMonitoring();
  }

  private setupMonitoring() {
    // Monitor connection events
    this.connectionManager.on("connected", (chainId) => {
      this.updateHealth(chainId, { connected: true, lastConnected: Date.now() });
    });

    this.connectionManager.on("disconnected", (chainId) => {
      this.updateHealth(chainId, { connected: false, lastDisconnected: Date.now() });
    });

    this.connectionManager.on("error", ({ chainId, error }) => {
      this.updateHealth(chainId, { 
        lastError: error.message, 
        errorCount: (this.healthStatus.get(chainId)?.errorCount || 0) + 1 
      });
    });

    // Start periodic health checks
    this.startHealthChecks();
  }

  private startHealthChecks() {
    this.healthTimer = setInterval(() => {
      this.performHealthChecks();
    }, this.checkInterval);
  }

  private async performHealthChecks() {
    for (const [chainId, health] of this.healthStatus) {
      const connection = this.connectionManager.getConnection(chainId);
      
      if (!connection) {
        this.updateHealth(chainId, { connected: false });
        continue;
      }

      try {
        // Perform a simple RPC call to check connection
        const start = Date.now();
        const blockNumber = await connection.request("eth_blockNumber", []);
        const latency = Date.now() - start;

        this.updateHealth(chainId, {
          connected: true,
          latency,
          lastBlockNumber: parseInt(blockNumber, 16),
          lastHealthCheck: Date.now()
        });

      } catch (error) {
        this.updateHealth(chainId, {
          connected: false,
          lastError: error.message,
          errorCount: health.errorCount + 1
        });
      }
    }
  }

  private updateHealth(chainId: number, update: Partial<ChainHealth>) {
    const current = this.healthStatus.get(chainId) || this.createDefaultHealth();
    const updated = { ...current, ...update };
    this.healthStatus.set(chainId, updated);

    // Check for issues
    if (updated.errorCount > 10 || !updated.connected) {
      this.connectionManager.emit("unhealthy", { chainId, health: updated });
    }
  }

  private createDefaultHealth(): ChainHealth {
    return {
      connected: false,
      latency: 0,
      errorCount: 0,
      lastHealthCheck: 0,
      lastConnected: 0,
      lastDisconnected: 0,
      lastBlockNumber: 0
    };
  }

  getHealth(chainId: number): ChainHealth | undefined {
    return this.healthStatus.get(chainId);
  }

  getAllHealth(): Map<number, ChainHealth> {
    return new Map(this.healthStatus);
  }

  isHealthy(chainId: number): boolean {
    const health = this.healthStatus.get(chainId);
    return health?.connected === true && health.errorCount < 5;
  }

  stop() {
    if (this.healthTimer) {
      clearInterval(this.healthTimer);
    }
  }
}

interface ChainHealth {
  connected: boolean;
  latency: number;
  errorCount: number;
  lastError?: string;
  lastHealthCheck: number;
  lastConnected: number;
  lastDisconnected: number;
  lastBlockNumber: number;
}
```

## Rate Limiting

### WebSocket Rate Limiter

```typescript
// src/websocket/RateLimiter.ts
export class RateLimiter {
  private requests: Map<string, RequestInfo[]> = new Map();
  
  constructor(
    private maxRequests: number = 100,
    private windowMs: number = 60000 // 1 minute
  ) {}

  async checkLimit(chainId: number, method: string): Promise<boolean> {
    const key = `${chainId}:${method}`;
    const now = Date.now();
    
    // Get existing requests
    const requests = this.requests.get(key) || [];
    
    // Remove old requests outside window
    const validRequests = requests.filter(r => now - r.timestamp < this.windowMs);
    
    // Check if limit exceeded
    if (validRequests.length >= this.maxRequests) {
      return false;
    }
    
    // Add new request
    validRequests.push({ timestamp: now });
    this.requests.set(key, validRequests);
    
    return true;
  }

  getRemainingRequests(chainId: number, method: string): number {
    const key = `${chainId}:${method}`;
    const now = Date.now();
    const requests = this.requests.get(key) || [];
    const validRequests = requests.filter(r => now - r.timestamp < this.windowMs);
    
    return Math.max(0, this.maxRequests - validRequests.length);
  }

  reset(chainId?: number, method?: string) {
    if (chainId && method) {
      this.requests.delete(`${chainId}:${method}`);
    } else if (chainId) {
      // Reset all methods for chain
      for (const key of this.requests.keys()) {
        if (key.startsWith(`${chainId}:`)) {
          this.requests.delete(key);
        }
      }
    } else {
      // Reset all
      this.requests.clear();
    }
  }
}

interface RequestInfo {
  timestamp: number;
}
```

## Error Recovery

### Automatic Recovery System

```typescript
// src/websocket/RecoverySystem.ts
export class RecoverySystem {
  private recoveryStrategies: Map<string, RecoveryStrategy> = new Map();
  private failureHistory: Map<number, FailureRecord[]> = new Map();

  constructor(private connectionManager: ConnectionManager) {
    this.registerStrategies();
    this.setupHandlers();
  }

  private registerStrategies() {
    // Connection timeout strategy
    this.recoveryStrategies.set("timeout", {
      canRecover: (error) => error.message.includes("timeout"),
      recover: async (chainId) => {
        console.log(`Recovering from timeout on chain ${chainId}`);
        await this.connectionManager.disconnect(chainId);
        await this.connectionManager.connect(chainId);
      }
    });

    // Invalid response strategy
    this.recoveryStrategies.set("invalid_response", {
      canRecover: (error) => error.message.includes("invalid response"),
      recover: async (chainId) => {
        console.log(`Clearing cache and reconnecting chain ${chainId}`);
        // Clear any cached data
        await this.connectionManager.disconnect(chainId);
        await new Promise(resolve => setTimeout(resolve, 5000));
        await this.connectionManager.connect(chainId);
      }
    });

    // Rate limit strategy
    this.recoveryStrategies.set("rate_limit", {
      canRecover: (error) => error.message.includes("rate limit"),
      recover: async (chainId) => {
        console.log(`Rate limited on chain ${chainId}, backing off`);
        await new Promise(resolve => setTimeout(resolve, 60000)); // 1 minute
      }
    });
  }

  private setupHandlers() {
    this.connectionManager.on("error", async ({ chainId, error }) => {
      await this.handleError(chainId, error);
    });

    this.connectionManager.on("reconnectFailed", async (chainId) => {
      await this.handleReconnectFailure(chainId);
    });
  }

  private async handleError(chainId: number, error: Error) {
    // Record failure
    this.recordFailure(chainId, error);

    // Try recovery strategies
    for (const [name, strategy] of this.recoveryStrategies) {
      if (strategy.canRecover(error)) {
        console.log(`Applying recovery strategy: ${name}`);
        try {
          await strategy.recover(chainId);
          return;
        } catch (recoveryError) {
          console.error(`Recovery strategy ${name} failed:`, recoveryError);
        }
      }
    }
  }

  private async handleReconnectFailure(chainId: number) {
    const failures = this.failureHistory.get(chainId) || [];
    
    // If too many failures, try alternative endpoints
    if (failures.length > 10) {
      console.log(`Switching to alternative endpoint for chain ${chainId}`);
      // Implement endpoint rotation logic
    }
  }

  private recordFailure(chainId: number, error: Error) {
    const failures = this.failureHistory.get(chainId) || [];
    failures.push({
      timestamp: Date.now(),
      error: error.message,
      stack: error.stack
    });

    // Keep only recent failures
    const recentFailures = failures.filter(
      f => Date.now() - f.timestamp < 3600000 // 1 hour
    );

    this.failureHistory.set(chainId, recentFailures);
  }

  getFailureStats(chainId: number): FailureStats {
    const failures = this.failureHistory.get(chainId) || [];
    const hourAgo = Date.now() - 3600000;
    const recentFailures = failures.filter(f => f.timestamp > hourAgo);

    return {
      totalFailures: failures.length,
      recentFailures: recentFailures.length,
      lastFailure: failures[failures.length - 1],
      errorTypes: this.groupErrorTypes(failures)
    };
  }

  private groupErrorTypes(failures: FailureRecord[]): Record<string, number> {
    const types: Record<string, number> = {};
    
    for (const failure of failures) {
      const type = this.categorizeError(failure.error);
      types[type] = (types[type] || 0) + 1;
    }

    return types;
  }

  private categorizeError(error: string): string {
    if (error.includes("timeout")) return "timeout";
    if (error.includes("rate limit")) return "rate_limit";
    if (error.includes("invalid")) return "invalid_response";
    if (error.includes("connection")) return "connection";
    return "unknown";
  }
}

interface RecoveryStrategy {
  canRecover: (error: Error) => boolean;
  recover: (chainId: number) => Promise<void>;
}

interface FailureRecord {
  timestamp: number;
  error: string;
  stack?: string;
}

interface FailureStats {
  totalFailures: number;
  recentFailures: number;
  lastFailure?: FailureRecord;
  errorTypes: Record<string, number>;
}
```

## Testing

### WebSocket Testing

```typescript
// tests/websocket/connection.test.ts
import { assertEquals } from "@std/assert/mod.ts";
import { ConnectionManager } from "../../src/websocket/ConnectionManager.ts";
import { MockWebSocket } from "../mocks/MockWebSocket.ts";

Deno.test("WebSocket Connection", async (t) => {
  const manager = new ConnectionManager();
  
  await t.step("should connect to chain", async () => {
    await manager.connect(1);
    const connection = manager.getConnection(1);
    assertEquals(connection !== undefined, true);
  });

  await t.step("should handle reconnection", async () => {
    const connection = manager.getConnection(1);
    let reconnectCount = 0;
    
    connection.on("connected", () => {
      reconnectCount++;
    });

    // Simulate disconnect
    connection.ws.close();
    
    // Wait for reconnection
    await new Promise(resolve => setTimeout(resolve, 2000));
    
    assertEquals(reconnectCount > 1, true);
  });

  await t.step("should subscribe to events", async () => {
    const connection = manager.getConnection(1);
    const events: any[] = [];
    
    connection.on("event", (data) => {
      events.push(data);
    });

    await connection.subscribe({
      params: ["logs", { address: "0x123" }]
    });

    // Simulate event
    connection.ws.send(JSON.stringify({
      jsonrpc: "2.0",
      method: "eth_subscription",
      params: {
        subscription: "0x1",
        result: { test: "data" }
      }
    }));

    assertEquals(events.length, 1);
  });
});
```

## Best Practices

### 1. Connection Management
- Use connection pooling
- Implement exponential backoff
- Monitor connection health
- Handle graceful shutdowns

### 2. Event Processing
- Process events asynchronously
- Implement event deduplication
- Handle out-of-order events
- Store events for recovery

### 3. Error Handling
- Log all errors with context
- Implement circuit breakers
- Use fallback endpoints
- Monitor error rates

### 4. Performance
- Batch subscriptions
- Use efficient data structures
- Implement caching
- Monitor memory usage