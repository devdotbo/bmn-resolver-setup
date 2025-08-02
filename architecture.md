# BMN Resolver Architecture

## Overview

The BMN Resolver implements a simplified atomic swap protocol that eliminates the complexity of Hash Time-Locked Contracts (HTLCs) while maintaining trustless operation. The system uses a combination of on-chain escrow contracts and off-chain order matching to facilitate cross-chain token swaps.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          BMN Resolver                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │   WebSocket  │    │    Order     │    │     API      │     │
│  │   Monitor    │    │   Matcher    │    │   Server     │     │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘     │
│         │                    │                    │              │
│  ┌──────┴────────────────────┴────────────────────┴──────┐     │
│  │                    Core Engine                         │     │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐ │     │
│  │  │ Order   │  │ Swap    │  │ Chain   │  │ Event   │ │     │
│  │  │ Book    │  │ Executor│  │ Manager │  │ Handler │ │     │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘ │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                  │
└─────────────────────┬──────────────────┬────────────────────────┘
                      │                  │
        ┌─────────────┴──────┐  ┌───────┴─────────────┐
        │   SimpleEscrow     │  │  OneInchAdapter     │
        │   (Chain A)        │  │  (Chain A)          │
        └────────────────────┘  └─────────────────────┘
```

## Core Components

### 1. WebSocket Monitor

Monitors blockchain events in real-time across multiple chains.

```typescript
interface WebSocketMonitor {
  // Connect to chain RPC WebSocket
  connect(chainId: number, wsUrl: string): Promise<void>;
  
  // Subscribe to contract events
  subscribe(contractAddress: string, eventName: string): void;
  
  // Handle incoming events
  onEvent(callback: (event: Event) => void): void;
}
```

Key responsibilities:
- Maintain persistent WebSocket connections to multiple chains
- Filter and process relevant contract events
- Handle reconnection logic and error recovery
- Emit normalized events to the core engine

### 2. Order Matcher

Matches compatible swap orders across chains.

```typescript
interface OrderMatcher {
  // Add new order to the book
  addOrder(order: SwapOrder): void;
  
  // Find matching orders
  findMatches(order: SwapOrder): SwapOrder[];
  
  // Execute matched orders
  executeMatch(orderA: SwapOrder, orderB: SwapOrder): Promise<void>;
}
```

Matching algorithm:
1. Check token pair compatibility
2. Verify amount thresholds
3. Calculate optimal execution path
4. Consider gas costs and slippage
5. Execute through SimpleEscrow contracts

### 3. API Server

RESTful API for external integrations.

```typescript
interface APIServer {
  // Create new swap order
  POST /api/v1/orders
  
  // Get order status
  GET /api/v1/orders/:orderId
  
  // List active orders
  GET /api/v1/orders
  
  // Cancel order
  DELETE /api/v1/orders/:orderId
  
  // Get supported tokens
  GET /api/v1/tokens
  
  // Get chain status
  GET /api/v1/chains
}
```

### 4. Core Engine

Central coordination layer that orchestrates all components.

```typescript
class CoreEngine {
  constructor(
    private orderBook: OrderBook,
    private swapExecutor: SwapExecutor,
    private chainManager: ChainManager,
    private eventHandler: EventHandler
  ) {}
  
  async processOrder(order: SwapOrder): Promise<void> {
    // Validate order
    await this.validateOrder(order);
    
    // Add to order book
    this.orderBook.add(order);
    
    // Find matches
    const matches = this.orderBook.findMatches(order);
    
    // Execute best match
    if (matches.length > 0) {
      await this.swapExecutor.execute(order, matches[0]);
    }
  }
}
```

## Simplified Atomic Swap Flow

### 1. Order Creation
```
User A (Ethereum) → Resolver → Create Order {
  fromChain: "ethereum",
  toChain: "polygon",
  fromToken: "USDC",
  toToken: "USDC",
  amount: "1000",
  minReturn: "995"
}
```

### 2. Order Matching
```
Resolver Order Book:
┌─────────────┐     ┌─────────────┐
│   Order A   │ <=> │   Order B   │
│ ETH → POL   │     │ POL → ETH   │
│ 1000 USDC   │     │ 1000 USDC   │
└─────────────┘     └─────────────┘
```

### 3. Escrow Initialization
```
Resolver → SimpleEscrow (Ethereum) → Lock 1000 USDC from User A
Resolver → SimpleEscrow (Polygon) → Lock 1000 USDC from User B
```

### 4. Swap Execution
```
Resolver → SimpleEscrow (Ethereum) → Release to User B
Resolver → SimpleEscrow (Polygon) → Release to User A
```

## State Management

The resolver maintains order state across the swap lifecycle:

```typescript
enum OrderState {
  PENDING = "pending",           // Order created, awaiting match
  MATCHED = "matched",           // Match found, preparing execution
  ESCROW_LOCKED = "escrow_locked", // Funds locked in escrow
  EXECUTING = "executing",       // Swap in progress
  COMPLETED = "completed",       // Swap successful
  FAILED = "failed",            // Swap failed
  CANCELLED = "cancelled"       // Order cancelled
}
```

## Security Model

### 1. Escrow Security
- Funds are locked in audited SimpleEscrow contracts
- Only the resolver can trigger releases
- Time-based expiration for abandoned swaps
- Emergency withdrawal after timeout

### 2. Resolver Security
- Multi-signature wallet for resolver operations
- Rate limiting on all endpoints
- Order validation and sanitization
- Gas price monitoring to prevent attacks

### 3. Cross-Chain Security
- Independent verification on each chain
- No reliance on external bridges
- Atomic execution or full reversal

## Performance Optimization

### 1. Order Book Optimization
```typescript
class OptimizedOrderBook {
  private orders: Map<string, Set<SwapOrder>>;
  private priceIndex: BTree<number, SwapOrder>;
  
  // O(log n) insertion
  add(order: SwapOrder): void {
    const key = this.getOrderKey(order);
    this.orders.get(key).add(order);
    this.priceIndex.insert(order.price, order);
  }
  
  // O(log n) matching
  findMatches(order: SwapOrder): SwapOrder[] {
    const oppositeKey = this.getOppositeKey(order);
    return this.priceIndex.range(
      order.minPrice,
      order.maxPrice
    );
  }
}
```

### 2. Batch Processing
- Group multiple swaps in single transaction
- Optimize gas usage through batching
- Parallel execution across chains

### 3. Caching Strategy
- Cache token metadata
- Store recent gas prices
- Maintain chain state locally

## Monitoring and Observability

### 1. Metrics Collection
```typescript
interface Metrics {
  // Order metrics
  ordersCreated: Counter;
  ordersMatched: Counter;
  ordersExecuted: Counter;
  ordersFailed: Counter;
  
  // Performance metrics
  matchingLatency: Histogram;
  executionLatency: Histogram;
  
  // Chain metrics
  blockHeight: Gauge;
  gasPrice: Gauge;
  
  // System metrics
  memoryUsage: Gauge;
  cpuUsage: Gauge;
}
```

### 2. Logging Strategy
- Structured JSON logging
- Correlation IDs for tracing
- Log levels: ERROR, WARN, INFO, DEBUG
- External log aggregation support

### 3. Health Checks
```typescript
interface HealthCheck {
  // Overall system health
  GET /health
  
  // Detailed component status
  GET /health/detailed
  
  // Chain connectivity
  GET /health/chains/:chainId
  
  // Order book status
  GET /health/orderbook
}
```

## Scalability Considerations

### 1. Horizontal Scaling
- Stateless resolver instances
- Shared order book (Redis/PostgreSQL)
- Load balancing with sticky sessions
- Chain-specific worker pools

### 2. Database Design
```sql
-- Orders table
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  from_chain_id INTEGER NOT NULL,
  to_chain_id INTEGER NOT NULL,
  from_token VARCHAR(42) NOT NULL,
  to_token VARCHAR(42) NOT NULL,
  amount NUMERIC NOT NULL,
  min_return NUMERIC NOT NULL,
  creator VARCHAR(42) NOT NULL,
  state VARCHAR(20) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  INDEX idx_state_created (state, created_at),
  INDEX idx_token_pair (from_token, to_token)
);

-- Matches table
CREATE TABLE matches (
  id UUID PRIMARY KEY,
  order_a_id UUID REFERENCES orders(id),
  order_b_id UUID REFERENCES orders(id),
  execution_price NUMERIC NOT NULL,
  gas_estimate NUMERIC NOT NULL,
  created_at TIMESTAMP NOT NULL,
  executed_at TIMESTAMP,
  INDEX idx_orders (order_a_id, order_b_id)
);
```

### 3. Message Queue Integration
- Order processing queue
- Event notification queue
- Dead letter queue for failures
- Priority queues for time-sensitive orders

## Future Enhancements

### 1. Lightning Network Integration
- Direct BTC ↔ EVM swaps
- Payment channel management
- Submarine swap support

### 2. Advanced Order Types
- Limit orders with expiration
- Stop-loss orders
- Recurring swaps
- Basket swaps

### 3. MEV Protection
- Private mempools
- Flashbots integration
- Order encryption

### 4. Cross-Chain Messaging
- LayerZero integration
- Chainlink CCIP support
- Native bridge utilization