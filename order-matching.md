# Order Matching Guide

This guide covers the order discovery and matching logic for the BMN Resolver's atomic swap system.

## Overview

The order matching engine is responsible for:
- Discovering compatible swap orders across chains
- Calculating optimal matching pairs
- Considering gas costs, slippage, and fees
- Executing matched orders atomically

## Order Book Architecture

### In-Memory Order Book

```typescript
// src/matching/OrderBook.ts
import { Order, OrderStatus } from "../contracts/interfaces.ts";
import { BTree } from "https://deno.land/x/btree@v0.1.0/mod.ts";

export class OrderBook {
  // Indexed by token pair
  private ordersByPair: Map<string, Set<Order>> = new Map();
  
  // Price-sorted orders
  private priceIndex: Map<string, BTree<number, Order>> = new Map();
  
  // Quick lookup by orderId
  private ordersById: Map<string, Order> = new Map();
  
  // Chain-specific orders
  private ordersByChain: Map<number, Set<string>> = new Map();

  addOrder(order: Order): void {
    // Add to main index
    this.ordersById.set(order.orderId, order);
    
    // Add to pair index
    const pairKey = this.getPairKey(order);
    if (!this.ordersByPair.has(pairKey)) {
      this.ordersByPair.set(pairKey, new Set());
      this.priceIndex.set(pairKey, new BTree());
    }
    this.ordersByPair.get(pairKey)!.add(order);
    
    // Add to price index
    const price = this.calculatePrice(order);
    this.priceIndex.get(pairKey)!.insert(price, order);
    
    // Add to chain index
    if (!this.ordersByChain.has(order.chainId)) {
      this.ordersByChain.set(order.chainId, new Set());
    }
    this.ordersByChain.get(order.chainId)!.add(order.orderId);
  }

  removeOrder(orderId: string): void {
    const order = this.ordersById.get(orderId);
    if (!order) return;
    
    // Remove from all indexes
    this.ordersById.delete(orderId);
    
    const pairKey = this.getPairKey(order);
    this.ordersByPair.get(pairKey)?.delete(order);
    
    const price = this.calculatePrice(order);
    this.priceIndex.get(pairKey)?.delete(price);
    
    this.ordersByChain.get(order.chainId)?.delete(orderId);
  }

  findMatches(order: Order): Order[] {
    // Find opposite pair
    const oppositePair = this.getOppositePairKey(order);
    const priceTree = this.priceIndex.get(oppositePair);
    
    if (!priceTree) return [];
    
    // Calculate acceptable price range
    const targetPrice = this.calculatePrice(order);
    const minPrice = targetPrice * 0.95; // 5% slippage
    const maxPrice = targetPrice * 1.05;
    
    // Get orders within price range
    const matches: Order[] = [];
    priceTree.forEach((price, matchOrder) => {
      if (price >= minPrice && price <= maxPrice) {
        if (this.isCompatible(order, matchOrder)) {
          matches.push(matchOrder);
        }
      }
    });
    
    // Sort by best price
    return matches.sort((a, b) => {
      const priceA = this.calculatePrice(a);
      const priceB = this.calculatePrice(b);
      return priceB - priceA; // Descending order
    });
  }

  private getPairKey(order: Order): string {
    return `${order.chainId}:${order.token}>${order.recipient}`;
  }

  private getOppositePairKey(order: Order): string {
    // This assumes recipient chain can be derived from order
    const recipientChain = this.getRecipientChain(order);
    return `${recipientChain}:${order.token}>${order.chainId}`;
  }

  private calculatePrice(order: Order): number {
    // Simplified price calculation
    // In reality, this would consider token decimals and exchange rates
    return Number(order.amount) / 1e6; // Assuming 6 decimals
  }

  private isCompatible(orderA: Order, orderB: Order): boolean {
    // Check if orders can be matched
    return (
      orderA.status === OrderStatus.PENDING &&
      orderB.status === OrderStatus.PENDING &&
      orderA.expiry > BigInt(Date.now() / 1000) &&
      orderB.expiry > BigInt(Date.now() / 1000) &&
      orderA.amount >= orderB.amount * 95n / 100n // Within 5% amount
    );
  }

  private getRecipientChain(order: Order): number {
    // Extract chain from recipient address format
    // This is a simplified example
    return 137; // Polygon
  }
}
```

## Matching Engine

### Core Matching Logic

```typescript
// src/matching/MatchingEngine.ts
import { OrderBook } from "./OrderBook.ts";
import { Order } from "../contracts/interfaces.ts";
import { GasEstimator } from "../contracts/GasEstimator.ts";
import { PriceOracle } from "./PriceOracle.ts";

export interface MatchResult {
  orderA: Order;
  orderB: Order;
  score: number;
  estimatedGasCost: bigint;
  estimatedProfit: bigint;
  executionPath: ExecutionPath;
}

export interface ExecutionPath {
  steps: ExecutionStep[];
  totalGas: bigint;
  totalTime: number;
}

export interface ExecutionStep {
  chainId: number;
  action: "lock" | "unlock" | "swap";
  contract: string;
  gasEstimate: bigint;
}

export class MatchingEngine {
  constructor(
    private orderBook: OrderBook,
    private gasEstimator: GasEstimator,
    private priceOracle: PriceOracle
  ) {}

  async findBestMatch(order: Order): Promise<MatchResult | null> {
    const candidates = this.orderBook.findMatches(order);
    
    if (candidates.length === 0) {
      return null;
    }
    
    // Score each match
    const scoredMatches = await Promise.all(
      candidates.map(candidate => this.scoreMatch(order, candidate))
    );
    
    // Filter profitable matches
    const profitableMatches = scoredMatches.filter(
      match => match.estimatedProfit > 0n
    );
    
    if (profitableMatches.length === 0) {
      return null;
    }
    
    // Return best match
    return profitableMatches.reduce((best, current) => 
      current.score > best.score ? current : best
    );
  }

  private async scoreMatch(orderA: Order, orderB: Order): Promise<MatchResult> {
    // Calculate execution path
    const executionPath = await this.calculateExecutionPath(orderA, orderB);
    
    // Estimate total gas cost
    const gasCost = await this.estimateGasCost(executionPath);
    
    // Calculate potential profit
    const profit = await this.calculateProfit(orderA, orderB, gasCost);
    
    // Calculate match score (0-100)
    const score = this.calculateScore({
      priceDifference: this.getPriceDifference(orderA, orderB),
      volumeMatch: this.getVolumeMatch(orderA, orderB),
      timeRemaining: this.getTimeRemaining(orderA, orderB),
      gasCostRatio: Number(gasCost) / Number(orderA.amount),
      profitRatio: Number(profit) / Number(orderA.amount)
    });
    
    return {
      orderA,
      orderB,
      score,
      estimatedGasCost: gasCost,
      estimatedProfit: profit,
      executionPath
    };
  }

  private async calculateExecutionPath(
    orderA: Order,
    orderB: Order
  ): Promise<ExecutionPath> {
    const steps: ExecutionStep[] = [];
    
    // Step 1: Lock funds on chain A
    steps.push({
      chainId: orderA.chainId,
      action: "lock",
      contract: await this.getEscrowAddress(orderA.chainId),
      gasEstimate: 150000n
    });
    
    // Step 2: Lock funds on chain B
    steps.push({
      chainId: orderB.chainId,
      action: "lock",
      contract: await this.getEscrowAddress(orderB.chainId),
      gasEstimate: 150000n
    });
    
    // Step 3: Execute swap on chain A (if needed)
    if (this.needsSwap(orderA, orderB)) {
      steps.push({
        chainId: orderA.chainId,
        action: "swap",
        contract: await this.getAdapterAddress(orderA.chainId),
        gasEstimate: 250000n
      });
    }
    
    // Step 4: Release funds on chain A
    steps.push({
      chainId: orderA.chainId,
      action: "unlock",
      contract: await this.getEscrowAddress(orderA.chainId),
      gasEstimate: 100000n
    });
    
    // Step 5: Release funds on chain B
    steps.push({
      chainId: orderB.chainId,
      action: "unlock",
      contract: await this.getEscrowAddress(orderB.chainId),
      gasEstimate: 100000n
    });
    
    const totalGas = steps.reduce((sum, step) => sum + step.gasEstimate, 0n);
    const totalTime = steps.length * 15; // 15 seconds per step estimate
    
    return { steps, totalGas, totalTime };
  }

  private async estimateGasCost(path: ExecutionPath): Promise<bigint> {
    let totalCost = 0n;
    
    for (const step of path.steps) {
      const gasPrice = await this.gasEstimator.getGasPrice(step.chainId);
      const stepCost = step.gasEstimate * gasPrice;
      totalCost += stepCost;
    }
    
    return totalCost;
  }

  private async calculateProfit(
    orderA: Order,
    orderB: Order,
    gasCost: bigint
  ): Promise<bigint> {
    // Get current token prices
    const priceA = await this.priceOracle.getTokenPrice(
      orderA.token,
      orderA.chainId
    );
    const priceB = await this.priceOracle.getTokenPrice(
      orderB.token,
      orderB.chainId
    );
    
    // Calculate value difference
    const valueA = orderA.amount * priceA / 10n ** 18n;
    const valueB = orderB.amount * priceB / 10n ** 18n;
    const spread = valueA > valueB ? valueA - valueB : valueB - valueA;
    
    // Calculate fee (0.3%)
    const fee = (valueA + valueB) * 3n / 1000n;
    
    // Profit = spread + fee - gas cost
    return spread + fee - gasCost;
  }

  private calculateScore(factors: {
    priceDifference: number;
    volumeMatch: number;
    timeRemaining: number;
    gasCostRatio: number;
    profitRatio: number;
  }): number {
    // Weighted scoring algorithm
    const weights = {
      price: 0.3,
      volume: 0.25,
      time: 0.15,
      gas: 0.15,
      profit: 0.15
    };
    
    // Normalize factors to 0-100 scale
    const normalized = {
      price: Math.max(0, 100 - factors.priceDifference * 100),
      volume: factors.volumeMatch * 100,
      time: Math.min(100, factors.timeRemaining / 36), // 1 hour = 100
      gas: Math.max(0, 100 - factors.gasCostRatio * 1000),
      profit: Math.min(100, factors.profitRatio * 1000)
    };
    
    // Calculate weighted score
    return (
      normalized.price * weights.price +
      normalized.volume * weights.volume +
      normalized.time * weights.time +
      normalized.gas * weights.gas +
      normalized.profit * weights.profit
    );
  }

  private getPriceDifference(orderA: Order, orderB: Order): number {
    const priceA = Number(orderA.amount) / 1e6;
    const priceB = Number(orderB.amount) / 1e6;
    return Math.abs(priceA - priceB) / Math.max(priceA, priceB);
  }

  private getVolumeMatch(orderA: Order, orderB: Order): number {
    const minAmount = orderA.amount < orderB.amount ? orderA.amount : orderB.amount;
    const maxAmount = orderA.amount > orderB.amount ? orderA.amount : orderB.amount;
    return Number(minAmount) / Number(maxAmount);
  }

  private getTimeRemaining(orderA: Order, orderB: Order): number {
    const now = BigInt(Date.now() / 1000);
    const expiryA = orderA.expiry - now;
    const expiryB = orderB.expiry - now;
    return Number(expiryA < expiryB ? expiryA : expiryB);
  }

  private needsSwap(orderA: Order, orderB: Order): boolean {
    return orderA.token !== orderB.token;
  }

  private async getEscrowAddress(chainId: number): Promise<string> {
    // Get escrow address for chain
    return "0x...";
  }

  private async getAdapterAddress(chainId: number): Promise<string> {
    // Get 1inch adapter address for chain
    return "0x...";
  }
}
```

## Order Discovery

### Cross-Chain Order Discovery

```typescript
// src/matching/OrderDiscovery.ts
import { EventListener } from "../contracts/EventListener.ts";
import { OrderBook } from "./OrderBook.ts";
import { Order } from "../contracts/interfaces.ts";

export class OrderDiscovery {
  private pendingOrders: Map<string, Partial<Order>> = new Map();
  
  constructor(
    private eventListener: EventListener,
    private orderBook: OrderBook,
    private chains: number[]
  ) {
    this.setupEventHandlers();
  }

  private setupEventHandlers() {
    // Handle OrderCreated events
    this.eventListener.on("orderCreated", async (event) => {
      const order = await this.enrichOrder(event);
      this.orderBook.addOrder(order);
      
      // Emit for matching engine
      this.eventListener.emit("newOrder", order);
    });

    // Handle OrderFilled events
    this.eventListener.on("orderFilled", (event) => {
      this.orderBook.removeOrder(event.orderId);
    });

    // Handle OrderCancelled events
    this.eventListener.on("orderCancelled", (event) => {
      this.orderBook.removeOrder(event.orderId);
    });
  }

  async syncHistoricalOrders(fromBlock: number) {
    console.log(`Syncing historical orders from block ${fromBlock}`);
    
    for (const chainId of this.chains) {
      try {
        // Get OrderCreated events
        const createEvents = await this.eventListener.getHistoricalEvents(
          chainId,
          "OrderCreated",
          fromBlock
        );
        
        // Get OrderFilled events
        const fillEvents = await this.eventListener.getHistoricalEvents(
          chainId,
          "OrderFilled",
          fromBlock
        );
        
        // Get OrderCancelled events
        const cancelEvents = await this.eventListener.getHistoricalEvents(
          chainId,
          "OrderCancelled",
          fromBlock
        );
        
        // Build order state
        const filledOrders = new Set(fillEvents.map(e => e.orderId));
        const cancelledOrders = new Set(cancelEvents.map(e => e.orderId));
        
        // Add active orders to book
        for (const event of createEvents) {
          if (!filledOrders.has(event.orderId) && !cancelledOrders.has(event.orderId)) {
            const order = await this.enrichOrder({ ...event, chainId });
            this.orderBook.addOrder(order);
          }
        }
        
        console.log(`Synced ${createEvents.length} orders from chain ${chainId}`);
      } catch (error) {
        console.error(`Error syncing chain ${chainId}:`, error);
      }
    }
  }

  private async enrichOrder(event: any): Promise<Order> {
    // Enrich order with additional data
    return {
      orderId: event.orderId,
      creator: event.creator,
      token: event.token,
      amount: event.amount,
      recipient: event.recipient || "0x...", // Need to fetch from contract
      expiry: event.expiry || BigInt(Date.now() / 1000 + 3600),
      chainId: event.chainId,
      status: OrderStatus.PENDING,
      metadata: {
        blockNumber: event.blockNumber,
        transactionHash: event.transactionHash,
        timestamp: Date.now()
      }
    };
  }
}
```

## Matching Strategies

### Market Making Strategy

```typescript
// src/matching/strategies/MarketMaker.ts
export class MarketMakerStrategy {
  private inventory: Map<string, bigint> = new Map();
  private targetSpread = 0.003; // 0.3%
  
  async shouldTakeOrder(order: Order, market: MarketData): Promise<boolean> {
    // Check if we have inventory
    const inventoryKey = `${order.chainId}:${order.token}`;
    const available = this.inventory.get(inventoryKey) || 0n;
    
    if (available < order.amount) {
      return false;
    }
    
    // Check spread
    const midPrice = (market.bid + market.ask) / 2;
    const orderPrice = this.calculateOrderPrice(order);
    const spread = Math.abs(orderPrice - midPrice) / midPrice;
    
    return spread >= this.targetSpread;
  }

  async createCounterOrder(order: Order): Promise<Order> {
    // Create opposite order with spread
    const counterOrder: Order = {
      ...order,
      orderId: this.generateOrderId(),
      creator: this.getResolverAddress(),
      chainId: this.getCounterChain(order.chainId),
      amount: this.calculateCounterAmount(order),
      recipient: order.creator,
      expiry: order.expiry
    };
    
    // Update inventory
    const inventoryKey = `${order.chainId}:${order.token}`;
    const current = this.inventory.get(inventoryKey) || 0n;
    this.inventory.set(inventoryKey, current - order.amount);
    
    return counterOrder;
  }

  private calculateCounterAmount(order: Order): bigint {
    // Apply spread
    const spread = BigInt(Math.floor(this.targetSpread * 1000));
    return order.amount * (1000n - spread) / 1000n;
  }

  private getCounterChain(chainId: number): number {
    // Map chains for market making
    const chainPairs: Record<number, number> = {
      1: 137,    // Ethereum -> Polygon
      137: 1,    // Polygon -> Ethereum
      42161: 10, // Arbitrum -> Optimism
      10: 42161, // Optimism -> Arbitrum
    };
    return chainPairs[chainId] || chainId;
  }
}
```

### Arbitrage Strategy

```typescript
// src/matching/strategies/Arbitrage.ts
export class ArbitrageStrategy {
  private minProfitThreshold = 10; // $10 minimum profit
  
  async findArbitrageOpportunity(
    orderBook: OrderBook,
    priceOracle: PriceOracle
  ): Promise<ArbitrageOpportunity | null> {
    // Get all active orders
    const orders = orderBook.getAllOrders();
    
    // Group by token
    const ordersByToken = this.groupByToken(orders);
    
    for (const [token, tokenOrders] of ordersByToken) {
      // Find price discrepancies across chains
      const opportunity = await this.analyzePriceDiscrepancy(
        token,
        tokenOrders,
        priceOracle
      );
      
      if (opportunity && opportunity.profit > this.minProfitThreshold) {
        return opportunity;
      }
    }
    
    return null;
  }

  private async analyzePriceDiscrepancy(
    token: string,
    orders: Order[],
    priceOracle: PriceOracle
  ): Promise<ArbitrageOpportunity | null> {
    // Group orders by chain
    const ordersByChain = this.groupByChain(orders);
    
    // Calculate average price per chain
    const chainPrices: Map<number, number> = new Map();
    
    for (const [chainId, chainOrders] of ordersByChain) {
      const avgPrice = this.calculateAveragePrice(chainOrders);
      chainPrices.set(chainId, avgPrice);
    }
    
    // Find best arbitrage path
    let bestOpportunity: ArbitrageOpportunity | null = null;
    let maxProfit = 0;
    
    for (const [buyChain, buyPrice] of chainPrices) {
      for (const [sellChain, sellPrice] of chainPrices) {
        if (buyChain === sellChain) continue;
        
        const priceDiff = sellPrice - buyPrice;
        if (priceDiff > 0) {
          // Calculate profit considering gas costs
          const gaseCost = await this.estimateArbitrageGas(
            buyChain,
            sellChain,
            token
          );
          
          const volume = this.getMaxVolume(
            ordersByChain.get(buyChain)!,
            ordersByChain.get(sellChain)!
          );
          
          const grossProfit = priceDiff * volume;
          const netProfit = grossProfit - gaseCost;
          
          if (netProfit > maxProfit) {
            maxProfit = netProfit;
            bestOpportunity = {
              token,
              buyChain,
              sellChain,
              buyPrice,
              sellPrice,
              volume,
              profit: netProfit,
              orders: this.selectOrders(
                ordersByChain.get(buyChain)!,
                ordersByChain.get(sellChain)!,
                volume
              )
            };
          }
        }
      }
    }
    
    return bestOpportunity;
  }

  private groupByToken(orders: Order[]): Map<string, Order[]> {
    const grouped = new Map<string, Order[]>();
    
    for (const order of orders) {
      const token = order.token.toLowerCase();
      if (!grouped.has(token)) {
        grouped.set(token, []);
      }
      grouped.get(token)!.push(order);
    }
    
    return grouped;
  }

  private groupByChain(orders: Order[]): Map<number, Order[]> {
    const grouped = new Map<number, Order[]>();
    
    for (const order of orders) {
      if (!grouped.has(order.chainId)) {
        grouped.set(order.chainId, []);
      }
      grouped.get(order.chainId)!.push(order);
    }
    
    return grouped;
  }

  private calculateAveragePrice(orders: Order[]): number {
    if (orders.length === 0) return 0;
    
    const totalValue = orders.reduce((sum, order) => {
      return sum + Number(order.amount);
    }, 0);
    
    return totalValue / orders.length;
  }

  private getMaxVolume(buyOrders: Order[], sellOrders: Order[]): number {
    const buyVolume = buyOrders.reduce((sum, order) => {
      return sum + Number(order.amount);
    }, 0);
    
    const sellVolume = sellOrders.reduce((sum, order) => {
      return sum + Number(order.amount);
    }, 0);
    
    return Math.min(buyVolume, sellVolume);
  }

  private selectOrders(
    buyOrders: Order[],
    sellOrders: Order[],
    targetVolume: number
  ): { buy: Order[], sell: Order[] } {
    // Sort by best price
    const sortedBuy = [...buyOrders].sort((a, b) => 
      Number(a.amount) - Number(b.amount)
    );
    const sortedSell = [...sellOrders].sort((a, b) => 
      Number(b.amount) - Number(a.amount)
    );
    
    // Select orders up to target volume
    const selectedBuy: Order[] = [];
    const selectedSell: Order[] = [];
    let buyVolume = 0;
    let sellVolume = 0;
    
    for (const order of sortedBuy) {
      if (buyVolume >= targetVolume) break;
      selectedBuy.push(order);
      buyVolume += Number(order.amount);
    }
    
    for (const order of sortedSell) {
      if (sellVolume >= targetVolume) break;
      selectedSell.push(order);
      sellVolume += Number(order.amount);
    }
    
    return { buy: selectedBuy, sell: selectedSell };
  }

  private async estimateArbitrageGas(
    buyChain: number,
    sellChain: number,
    token: string
  ): Promise<number> {
    // Simplified gas estimation
    const gasPerTx = 200000;
    const avgGasPrice = 50; // gwei
    const ethPrice = 2000; // USD
    
    // Buy + sell + 2 transfers
    const totalGas = gasPerTx * 4;
    const gasCostEth = totalGas * avgGasPrice / 1e9;
    const gasCostUsd = gasCostEth * ethPrice;
    
    return gasCostUsd;
  }
}

interface ArbitrageOpportunity {
  token: string;
  buyChain: number;
  sellChain: number;
  buyPrice: number;
  sellPrice: number;
  volume: number;
  profit: number;
  orders: {
    buy: Order[];
    sell: Order[];
  };
}
```

## Performance Optimization

### Parallel Matching

```typescript
// src/matching/ParallelMatcher.ts
export class ParallelMatcher {
  private workers: Worker[] = [];
  private taskQueue: MatchingTask[] = [];
  
  constructor(private workerCount: number = 4) {
    this.initializeWorkers();
  }

  private initializeWorkers() {
    for (let i = 0; i < this.workerCount; i++) {
      const worker = new Worker(
        new URL("./matching-worker.ts", import.meta.url).href,
        { type: "module" }
      );
      
      worker.onmessage = (e) => {
        this.handleWorkerResult(e.data);
      };
      
      this.workers.push(worker);
    }
  }

  async matchBatch(orders: Order[]): Promise<MatchResult[]> {
    // Distribute orders to workers
    const chunks = this.chunkOrders(orders, this.workerCount);
    const promises: Promise<MatchResult[]>[] = [];
    
    for (let i = 0; i < chunks.length; i++) {
      const promise = new Promise<MatchResult[]>((resolve) => {
        const taskId = crypto.randomUUID();
        this.taskQueue.push({ taskId, resolve });
        
        this.workers[i].postMessage({
          taskId,
          orders: chunks[i],
          orderBook: this.serializeOrderBook()
        });
      });
      
      promises.push(promise);
    }
    
    const results = await Promise.all(promises);
    return results.flat();
  }

  private chunkOrders(orders: Order[], chunks: number): Order[][] {
    const chunkSize = Math.ceil(orders.length / chunks);
    const result: Order[][] = [];
    
    for (let i = 0; i < orders.length; i += chunkSize) {
      result.push(orders.slice(i, i + chunkSize));
    }
    
    return result;
  }

  private handleWorkerResult(data: any) {
    const task = this.taskQueue.find(t => t.taskId === data.taskId);
    if (task) {
      task.resolve(data.results);
      this.taskQueue = this.taskQueue.filter(t => t.taskId !== data.taskId);
    }
  }

  private serializeOrderBook(): any {
    // Serialize order book for worker
    return {};
  }

  terminate() {
    this.workers.forEach(worker => worker.terminate());
  }
}

interface MatchingTask {
  taskId: string;
  resolve: (results: MatchResult[]) => void;
}
```

### Caching Layer

```typescript
// src/matching/MatchingCache.ts
export class MatchingCache {
  private cache: Map<string, CachedMatch> = new Map();
  private ttl = 30000; // 30 seconds
  
  set(orderA: string, orderB: string, result: MatchResult): void {
    const key = this.getCacheKey(orderA, orderB);
    this.cache.set(key, {
      result,
      timestamp: Date.now()
    });
  }

  get(orderA: string, orderB: string): MatchResult | null {
    const key = this.getCacheKey(orderA, orderB);
    const cached = this.cache.get(key);
    
    if (!cached) return null;
    
    // Check if expired
    if (Date.now() - cached.timestamp > this.ttl) {
      this.cache.delete(key);
      return null;
    }
    
    return cached.result;
  }

  private getCacheKey(orderA: string, orderB: string): string {
    return [orderA, orderB].sort().join(":");
  }

  cleanup() {
    const now = Date.now();
    for (const [key, value] of this.cache) {
      if (now - value.timestamp > this.ttl) {
        this.cache.delete(key);
      }
    }
  }
}

interface CachedMatch {
  result: MatchResult;
  timestamp: number;
}
```

## Testing

### Matching Engine Tests

```typescript
// tests/matching/engine.test.ts
import { assertEquals } from "@std/assert/mod.ts";
import { MatchingEngine } from "../../src/matching/MatchingEngine.ts";
import { OrderBook } from "../../src/matching/OrderBook.ts";

Deno.test("Matching Engine", async (t) => {
  const orderBook = new OrderBook();
  const engine = new MatchingEngine(orderBook, mockGasEstimator, mockPriceOracle);
  
  await t.step("should match compatible orders", async () => {
    const orderA = createTestOrder({
      chainId: 1,
      token: "0xUSDC",
      amount: 1000n * 10n ** 6n,
      recipient: "polygon:0x123"
    });
    
    const orderB = createTestOrder({
      chainId: 137,
      token: "0xUSDC",
      amount: 1000n * 10n ** 6n,
      recipient: "ethereum:0x456"
    });
    
    orderBook.addOrder(orderA);
    orderBook.addOrder(orderB);
    
    const match = await engine.findBestMatch(orderA);
    
    assertEquals(match?.orderB.orderId, orderB.orderId);
    assertEquals(match?.score > 80, true);
  });
  
  await t.step("should consider gas costs", async () => {
    const match = await engine.findBestMatch(orderA);
    
    assertEquals(match?.estimatedGasCost > 0n, true);
    assertEquals(match?.executionPath.steps.length, 5);
  });
});
```

## Best Practices

### 1. Order Validation
- Verify token addresses
- Check minimum/maximum amounts
- Validate expiry times
- Ensure sufficient balances

### 2. Matching Optimization
- Use efficient data structures
- Implement caching
- Batch similar orders
- Prioritize high-value matches

### 3. Risk Management
- Set maximum exposure limits
- Monitor gas price spikes
- Implement circuit breakers
- Track failed matches

### 4. Monitoring
- Log all matching attempts
- Track success rates
- Monitor matching latency
- Alert on anomalies