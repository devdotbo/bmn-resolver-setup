# Contract Integration Guide

This guide covers the integration of SimpleEscrow and OneInchAdapter contracts with the BMN Resolver.

## Contract Overview

### SimpleEscrow Contract

The SimpleEscrow contract handles the secure locking and releasing of tokens during atomic swaps.

```solidity
interface ISimpleEscrow {
    // Events
    event OrderCreated(bytes32 indexed orderId, address indexed creator, address token, uint256 amount);
    event OrderFilled(bytes32 indexed orderId, address indexed filler);
    event OrderCancelled(bytes32 indexed orderId);
    event OrderExpired(bytes32 indexed orderId);

    // Core functions
    function createOrder(
        address token,
        uint256 amount,
        address recipient,
        uint256 expiry
    ) external returns (bytes32 orderId);
    
    function fillOrder(bytes32 orderId) external;
    function cancelOrder(bytes32 orderId) external;
    function expireOrder(bytes32 orderId) external;
}
```

### OneInchAdapter Contract

The OneInchAdapter integrates with 1inch protocol for optimal swap routing.

```solidity
interface IOneInchAdapter {
    function swapWithCall(
        address fromToken,
        address toToken,
        uint256 amount,
        bytes calldata swapData
    ) external returns (uint256 returnAmount);
}
```

## TypeScript Integration

### Contract ABIs

```typescript
// src/contracts/abis/SimpleEscrow.ts
export const SimpleEscrowABI = [
  {
    "inputs": [
      { "name": "token", "type": "address" },
      { "name": "amount", "type": "uint256" },
      { "name": "recipient", "type": "address" },
      { "name": "expiry", "type": "uint256" }
    ],
    "name": "createOrder",
    "outputs": [{ "name": "orderId", "type": "bytes32" }],
    "type": "function"
  },
  {
    "inputs": [{ "name": "orderId", "type": "bytes32" }],
    "name": "fillOrder",
    "outputs": [],
    "type": "function"
  },
  {
    "inputs": [{ "name": "orderId", "type": "bytes32" }],
    "name": "cancelOrder",
    "outputs": [],
    "type": "function"
  },
  {
    "anonymous": false,
    "inputs": [
      { "indexed": true, "name": "orderId", "type": "bytes32" },
      { "indexed": true, "name": "creator", "type": "address" },
      { "indexed": false, "name": "token", "type": "address" },
      { "indexed": false, "name": "amount", "type": "uint256" }
    ],
    "name": "OrderCreated",
    "type": "event"
  },
  {
    "anonymous": false,
    "inputs": [
      { "indexed": true, "name": "orderId", "type": "bytes32" },
      { "indexed": true, "name": "filler", "type": "address" }
    ],
    "name": "OrderFilled",
    "type": "event"
  }
];

// src/contracts/abis/OneInchAdapter.ts
export const OneInchAdapterABI = [
  {
    "inputs": [
      { "name": "fromToken", "type": "address" },
      { "name": "toToken", "type": "address" },
      { "name": "amount", "type": "uint256" },
      { "name": "swapData", "type": "bytes" }
    ],
    "name": "swapWithCall",
    "outputs": [{ "name": "returnAmount", "type": "uint256" }],
    "type": "function"
  }
];
```

### Contract Interfaces

```typescript
// src/contracts/interfaces.ts
import { ethers } from "ethers";

export interface Order {
  orderId: string;
  creator: string;
  token: string;
  amount: bigint;
  recipient: string;
  expiry: bigint;
  chainId: number;
  status: OrderStatus;
}

export enum OrderStatus {
  PENDING = "pending",
  FILLED = "filled",
  CANCELLED = "cancelled",
  EXPIRED = "expired"
}

export interface SwapParams {
  fromToken: string;
  toToken: string;
  amount: bigint;
  fromChain: number;
  toChain: number;
  slippage: number;
}

export interface OneInchSwapData {
  fromToken: string;
  toToken: string;
  amount: string;
  fromAddress: string;
  slippage: number;
  protocols?: string[];
  fee?: number;
  gasPrice?: string;
  complexityLevel?: number;
  parts?: number;
  mainRouteParts?: number;
  gasLimit?: number;
}
```

### Contract Manager

```typescript
// src/contracts/ContractManager.ts
import { ethers, Contract, Wallet } from "ethers";
import { SimpleEscrowABI } from "./abis/SimpleEscrow.ts";
import { OneInchAdapterABI } from "./abis/OneInchAdapter.ts";
import { CHAIN_REGISTRY } from "../config/chains.ts";

export class ContractManager {
  private providers: Map<number, ethers.JsonRpcProvider> = new Map();
  private contracts: Map<string, Contract> = new Map();
  private wallet: Wallet;

  constructor(privateKey: string) {
    this.wallet = new Wallet(privateKey);
  }

  async initialize() {
    // Initialize providers for each chain
    for (const [chainId, config] of Object.entries(CHAIN_REGISTRY)) {
      const provider = new ethers.JsonRpcProvider(config.rpcUrl);
      this.providers.set(Number(chainId), provider);

      // Initialize contracts
      const signer = this.wallet.connect(provider);
      
      // SimpleEscrow
      const escrowKey = `escrow-${chainId}`;
      const escrowContract = new Contract(
        config.contracts.simpleEscrow,
        SimpleEscrowABI,
        signer
      );
      this.contracts.set(escrowKey, escrowContract);

      // OneInchAdapter
      const adapterKey = `adapter-${chainId}`;
      const adapterContract = new Contract(
        config.contracts.oneInchAdapter,
        OneInchAdapterABI,
        signer
      );
      this.contracts.set(adapterKey, adapterContract);
    }
  }

  getEscrowContract(chainId: number): Contract {
    const contract = this.contracts.get(`escrow-${chainId}`);
    if (!contract) {
      throw new Error(`Escrow contract not found for chain ${chainId}`);
    }
    return contract;
  }

  getAdapterContract(chainId: number): Contract {
    const contract = this.contracts.get(`adapter-${chainId}`);
    if (!contract) {
      throw new Error(`Adapter contract not found for chain ${chainId}`);
    }
    return contract;
  }

  getProvider(chainId: number): ethers.JsonRpcProvider {
    const provider = this.providers.get(chainId);
    if (!provider) {
      throw new Error(`Provider not found for chain ${chainId}`);
    }
    return provider;
  }
}
```

## Order Management

### Creating Orders

```typescript
// src/contracts/OrderManager.ts
import { ContractManager } from "./ContractManager.ts";
import { Order, OrderStatus } from "./interfaces.ts";
import { ethers } from "ethers";

export class OrderManager {
  constructor(
    private contractManager: ContractManager,
    private db: Database
  ) {}

  async createOrder(params: {
    chainId: number;
    token: string;
    amount: bigint;
    recipient: string;
    duration: number; // seconds
  }): Promise<Order> {
    const escrow = this.contractManager.getEscrowContract(params.chainId);
    
    // Calculate expiry
    const expiry = Math.floor(Date.now() / 1000) + params.duration;
    
    // Approve token transfer
    await this.approveToken(
      params.chainId,
      params.token,
      escrow.address,
      params.amount
    );
    
    // Create order on-chain
    const tx = await escrow.createOrder(
      params.token,
      params.amount,
      params.recipient,
      expiry
    );
    
    const receipt = await tx.wait();
    
    // Extract orderId from events
    const event = receipt.events?.find(e => e.event === "OrderCreated");
    const orderId = event?.args?.orderId;
    
    // Save to database
    const order: Order = {
      orderId,
      creator: await escrow.signer.getAddress(),
      token: params.token,
      amount: params.amount,
      recipient: params.recipient,
      expiry: BigInt(expiry),
      chainId: params.chainId,
      status: OrderStatus.PENDING
    };
    
    await this.db.saveOrder(order);
    
    return order;
  }

  async fillOrder(orderId: string, chainId: number): Promise<void> {
    const escrow = this.contractManager.getEscrowContract(chainId);
    
    // Fill order on-chain
    const tx = await escrow.fillOrder(orderId);
    await tx.wait();
    
    // Update database
    await this.db.updateOrderStatus(orderId, OrderStatus.FILLED);
  }

  async cancelOrder(orderId: string, chainId: number): Promise<void> {
    const escrow = this.contractManager.getEscrowContract(chainId);
    
    // Cancel order on-chain
    const tx = await escrow.cancelOrder(orderId);
    await tx.wait();
    
    // Update database
    await this.db.updateOrderStatus(orderId, OrderStatus.CANCELLED);
  }

  private async approveToken(
    chainId: number,
    tokenAddress: string,
    spender: string,
    amount: bigint
  ): Promise<void> {
    const provider = this.contractManager.getProvider(chainId);
    const signer = this.contractManager.wallet.connect(provider);
    
    const token = new Contract(
      tokenAddress,
      ["function approve(address spender, uint256 amount) returns (bool)"],
      signer
    );
    
    const tx = await token.approve(spender, amount);
    await tx.wait();
  }
}
```

## 1inch Integration

### Swap Execution

```typescript
// src/contracts/OneInchService.ts
import { ContractManager } from "./ContractManager.ts";
import { OneInchSwapData } from "./interfaces.ts";

export class OneInchService {
  private apiKey: string;
  private baseUrl = "https://api.1inch.dev/swap/v5.2";

  constructor(
    private contractManager: ContractManager,
    apiKey: string
  ) {
    this.apiKey = apiKey;
  }

  async getSwapData(params: OneInchSwapData): Promise<any> {
    const chainId = await this.getChainId(params.fromToken);
    
    const queryParams = new URLSearchParams({
      fromTokenAddress: params.fromToken,
      toTokenAddress: params.toToken,
      amount: params.amount,
      fromAddress: params.fromAddress,
      slippage: params.slippage.toString(),
      disableEstimate: "true",
      allowPartialFill: "false"
    });

    const response = await fetch(
      `${this.baseUrl}/${chainId}/swap?${queryParams}`,
      {
        headers: {
          "Authorization": `Bearer ${this.apiKey}`,
          "Accept": "application/json"
        }
      }
    );

    if (!response.ok) {
      throw new Error(`1inch API error: ${response.statusText}`);
    }

    return await response.json();
  }

  async executeSwap(
    chainId: number,
    params: OneInchSwapData
  ): Promise<bigint> {
    // Get swap data from 1inch API
    const swapData = await this.getSwapData(params);
    
    // Get adapter contract
    const adapter = this.contractManager.getAdapterContract(chainId);
    
    // Execute swap through adapter
    const tx = await adapter.swapWithCall(
      params.fromToken,
      params.toToken,
      params.amount,
      swapData.tx.data
    );
    
    const receipt = await tx.wait();
    
    // Extract return amount from logs
    const returnAmount = this.extractReturnAmount(receipt);
    
    return returnAmount;
  }

  private extractReturnAmount(receipt: any): bigint {
    // Parse logs to find swap result
    // Implementation depends on contract events
    return BigInt(0);
  }

  private async getChainId(tokenAddress: string): Promise<number> {
    // Determine chain ID from token address
    // This is a simplified version
    return 1; // Ethereum mainnet
  }
}
```

## Event Monitoring

### Event Listener

```typescript
// src/contracts/EventListener.ts
import { ContractManager } from "./ContractManager.ts";
import { EventEmitter } from "https://deno.land/std@0.218.0/async/mod.ts";

export class EventListener extends EventEmitter {
  private filters: Map<string, ethers.EventFilter> = new Map();

  constructor(private contractManager: ContractManager) {
    super();
  }

  async startListening() {
    // Listen to all SimpleEscrow contracts
    for (const [chainId, config] of Object.entries(CHAIN_REGISTRY)) {
      const escrow = this.contractManager.getEscrowContract(Number(chainId));
      
      // OrderCreated event
      escrow.on("OrderCreated", (orderId, creator, token, amount, event) => {
        this.emit("orderCreated", {
          orderId,
          creator,
          token,
          amount: amount.toBigInt(),
          chainId: Number(chainId),
          blockNumber: event.blockNumber,
          transactionHash: event.transactionHash
        });
      });

      // OrderFilled event
      escrow.on("OrderFilled", (orderId, filler, event) => {
        this.emit("orderFilled", {
          orderId,
          filler,
          chainId: Number(chainId),
          blockNumber: event.blockNumber,
          transactionHash: event.transactionHash
        });
      });

      // OrderCancelled event
      escrow.on("OrderCancelled", (orderId, event) => {
        this.emit("orderCancelled", {
          orderId,
          chainId: Number(chainId),
          blockNumber: event.blockNumber,
          transactionHash: event.transactionHash
        });
      });
    }
  }

  async stopListening() {
    // Remove all listeners
    for (const [chainId] of Object.entries(CHAIN_REGISTRY)) {
      const escrow = this.contractManager.getEscrowContract(Number(chainId));
      escrow.removeAllListeners();
    }
  }

  // Get historical events
  async getHistoricalEvents(
    chainId: number,
    eventName: string,
    fromBlock: number,
    toBlock: number | "latest" = "latest"
  ) {
    const escrow = this.contractManager.getEscrowContract(chainId);
    const filter = escrow.filters[eventName]();
    
    const events = await escrow.queryFilter(filter, fromBlock, toBlock);
    
    return events.map(event => ({
      ...event.args,
      blockNumber: event.blockNumber,
      transactionHash: event.transactionHash,
      logIndex: event.logIndex
    }));
  }
}
```

## Gas Optimization

### Gas Estimator

```typescript
// src/contracts/GasEstimator.ts
import { ContractManager } from "./ContractManager.ts";
import { ethers } from "ethers";

export class GasEstimator {
  private gasPriceCache: Map<number, bigint> = new Map();
  private cacheTimeout = 30000; // 30 seconds

  constructor(private contractManager: ContractManager) {}

  async estimateCreateOrder(
    chainId: number,
    token: string,
    amount: bigint
  ): Promise<{
    gasLimit: bigint;
    gasPrice: bigint;
    totalCost: bigint;
  }> {
    const escrow = this.contractManager.getEscrowContract(chainId);
    const provider = this.contractManager.getProvider(chainId);
    
    // Estimate gas limit
    const gasLimit = await escrow.estimateGas.createOrder(
      token,
      amount,
      ethers.constants.AddressZero, // dummy recipient
      Math.floor(Date.now() / 1000) + 3600 // 1 hour expiry
    );
    
    // Get current gas price
    const gasPrice = await this.getGasPrice(chainId);
    
    // Calculate total cost
    const totalCost = gasLimit * gasPrice;
    
    return {
      gasLimit,
      gasPrice,
      totalCost
    };
  }

  async estimateSwap(
    chainId: number,
    fromToken: string,
    toToken: string,
    amount: bigint,
    swapData: string
  ): Promise<{
    gasLimit: bigint;
    gasPrice: bigint;
    totalCost: bigint;
  }> {
    const adapter = this.contractManager.getAdapterContract(chainId);
    
    // Estimate gas limit
    const gasLimit = await adapter.estimateGas.swapWithCall(
      fromToken,
      toToken,
      amount,
      swapData
    );
    
    // Get current gas price
    const gasPrice = await this.getGasPrice(chainId);
    
    // Apply multiplier based on chain
    const multiplier = CHAIN_REGISTRY[chainId].gasConfig.gasPriceMultiplier;
    const adjustedGasPrice = gasPrice * BigInt(Math.floor(multiplier * 100)) / 100n;
    
    // Calculate total cost
    const totalCost = gasLimit * adjustedGasPrice;
    
    return {
      gasLimit,
      gasPrice: adjustedGasPrice,
      totalCost
    };
  }

  private async getGasPrice(chainId: number): Promise<bigint> {
    // Check cache
    const cached = this.gasPriceCache.get(chainId);
    if (cached) {
      return cached;
    }
    
    const provider = this.contractManager.getProvider(chainId);
    
    // Get current gas price
    const feeData = await provider.getFeeData();
    const gasPrice = feeData.gasPrice || BigInt(0);
    
    // Cache the result
    this.gasPriceCache.set(chainId, gasPrice);
    setTimeout(() => {
      this.gasPriceCache.delete(chainId);
    }, this.cacheTimeout);
    
    return gasPrice;
  }
}
```

## Error Handling

### Contract Error Handler

```typescript
// src/contracts/ErrorHandler.ts
export class ContractErrorHandler {
  static handle(error: any): never {
    // Parse revert reasons
    if (error.reason) {
      switch (error.reason) {
        case "ESCROW: Order not found":
          throw new OrderNotFoundError(error.data);
        case "ESCROW: Order already filled":
          throw new OrderAlreadyFilledError(error.data);
        case "ESCROW: Order expired":
          throw new OrderExpiredError(error.data);
        case "ESCROW: Insufficient balance":
          throw new InsufficientBalanceError(error.data);
        default:
          throw new ContractError(error.reason, error.data);
      }
    }
    
    // Handle common errors
    if (error.code === "INSUFFICIENT_FUNDS") {
      throw new InsufficientFundsError();
    }
    
    if (error.code === "NETWORK_ERROR") {
      throw new NetworkError(error.message);
    }
    
    // Generic error
    throw new ContractError("Unknown contract error", error);
  }
}

// Custom error classes
export class OrderNotFoundError extends Error {
  constructor(public orderId: string) {
    super(`Order not found: ${orderId}`);
  }
}

export class OrderAlreadyFilledError extends Error {
  constructor(public orderId: string) {
    super(`Order already filled: ${orderId}`);
  }
}

export class OrderExpiredError extends Error {
  constructor(public orderId: string) {
    super(`Order expired: ${orderId}`);
  }
}

export class InsufficientBalanceError extends Error {
  constructor(public details: any) {
    super("Insufficient token balance");
  }
}

export class InsufficientFundsError extends Error {
  constructor() {
    super("Insufficient funds for gas");
  }
}

export class NetworkError extends Error {
  constructor(message: string) {
    super(`Network error: ${message}`);
  }
}

export class ContractError extends Error {
  constructor(message: string, public data: any) {
    super(message);
  }
}
```

## Testing Contracts

### Mock Contracts

```typescript
// tests/mocks/MockEscrow.ts
export class MockEscrow {
  private orders: Map<string, any> = new Map();
  
  async createOrder(token: string, amount: bigint, recipient: string, expiry: number) {
    const orderId = ethers.utils.keccak256(
      ethers.utils.defaultAbiCoder.encode(
        ["address", "uint256", "address", "uint256"],
        [token, amount, recipient, expiry]
      )
    );
    
    this.orders.set(orderId, {
      token,
      amount,
      recipient,
      expiry,
      filled: false
    });
    
    return {
      wait: async () => ({
        events: [{
          event: "OrderCreated",
          args: { orderId, creator: "0x...", token, amount }
        }]
      })
    };
  }
  
  async fillOrder(orderId: string) {
    const order = this.orders.get(orderId);
    if (!order) throw new Error("Order not found");
    if (order.filled) throw new Error("Order already filled");
    
    order.filled = true;
    
    return {
      wait: async () => ({
        events: [{
          event: "OrderFilled",
          args: { orderId, filler: "0x..." }
        }]
      })
    };
  }
}
```

### Integration Tests

```typescript
// tests/contracts/integration.test.ts
import { assertEquals } from "@std/assert/mod.ts";
import { ContractManager } from "../../src/contracts/ContractManager.ts";
import { OrderManager } from "../../src/contracts/OrderManager.ts";

Deno.test("Contract Integration", async (t) => {
  const privateKey = "0x..."; // Test private key
  const contractManager = new ContractManager(privateKey);
  await contractManager.initialize();
  
  const orderManager = new OrderManager(contractManager, mockDb);
  
  await t.step("should create order", async () => {
    const order = await orderManager.createOrder({
      chainId: 1,
      token: "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48", // USDC
      amount: BigInt(1000000), // 1 USDC
      recipient: "0x...",
      duration: 3600 // 1 hour
    });
    
    assertEquals(order.status, "pending");
    assertEquals(order.amount, BigInt(1000000));
  });
  
  await t.step("should fill order", async () => {
    await orderManager.fillOrder(order.orderId, order.chainId);
    
    const updated = await mockDb.getOrder(order.orderId);
    assertEquals(updated.status, "filled");
  });
});
```

## Best Practices

### 1. Transaction Management
- Always wait for confirmations
- Implement retry logic with exponential backoff
- Handle nonce management properly
- Monitor gas prices

### 2. Security
- Validate all inputs
- Check allowances before transfers
- Implement reentrancy guards
- Use multicall for batch operations

### 3. Performance
- Cache contract instances
- Batch RPC calls when possible
- Use event filters efficiently
- Implement proper indexing

### 4. Monitoring
- Log all contract interactions
- Track gas usage
- Monitor failure rates
- Alert on anomalies