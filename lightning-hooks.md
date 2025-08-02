# Lightning Network Integration Hooks

This guide covers the Lightning Network integration points for the BMN Resolver, enabling future BTC ↔ EVM atomic swaps.

## Overview

The Lightning Network integration enables:
- BTC to EVM token swaps via submarine swaps
- EVM token to BTC swaps via reverse submarine swaps
- Payment channel management
- Invoice generation and validation
- HTLC coordination between Lightning and EVM

## Architecture

### Lightning Service Interface

```typescript
// src/lightning/LightningService.ts
export interface LightningService {
  // Node management
  getInfo(): Promise<NodeInfo>;
  getBalance(): Promise<Balance>;
  
  // Invoice operations
  createInvoice(params: InvoiceParams): Promise<Invoice>;
  decodeInvoice(invoice: string): Promise<DecodedInvoice>;
  payInvoice(invoice: string, amount?: number): Promise<Payment>;
  
  // Payment monitoring
  subscribeToInvoices(): AsyncIterable<InvoiceUpdate>;
  subscribeToPayments(): AsyncIterable<PaymentUpdate>;
  
  // Channel management
  listChannels(): Promise<Channel[]>;
  openChannel(params: OpenChannelParams): Promise<Channel>;
  closeChannel(channelId: string): Promise<void>;
  
  // HTLC operations
  createHoldInvoice(params: HoldInvoiceParams): Promise<HoldInvoice>;
  settleHoldInvoice(preimage: string): Promise<void>;
  cancelHoldInvoice(paymentHash: string): Promise<void>;
}

export interface NodeInfo {
  publicKey: string;
  alias: string;
  version: string;
  blockHeight: number;
  synced: boolean;
  chains: string[];
}

export interface Balance {
  confirmed: number;
  unconfirmed: number;
  locked: number;
  total: number;
}

export interface Invoice {
  paymentRequest: string;
  paymentHash: string;
  preimage?: string;
  amount: number;
  description: string;
  expiresAt: number;
  createdAt: number;
}

export interface Payment {
  paymentHash: string;
  preimage: string;
  amount: number;
  fee: number;
  status: PaymentStatus;
  route: Route[];
}

export enum PaymentStatus {
  PENDING = "pending",
  SUCCEEDED = "succeeded",
  FAILED = "failed"
}
```

### LND Implementation

```typescript
// src/lightning/LNDService.ts
import { Lightning } from "npm:@lightninglabs/lnc-web";

export class LNDService implements LightningService {
  private lnd: Lightning;
  private config: LNDConfig;

  constructor(config: LNDConfig) {
    this.config = config;
    this.lnd = new Lightning({
      serverHost: config.host,
      cert: config.cert,
      macaroon: config.macaroon,
      socket: config.socket
    });
  }

  async connect(): Promise<void> {
    await this.lnd.connect();
    console.log("Connected to LND node");
  }

  async getInfo(): Promise<NodeInfo> {
    const info = await this.lnd.getInfo({});
    
    return {
      publicKey: info.identityPubkey,
      alias: info.alias,
      version: info.version,
      blockHeight: info.blockHeight,
      synced: info.syncedToChain,
      chains: info.chains.map(c => c.chain)
    };
  }

  async getBalance(): Promise<Balance> {
    const walletBalance = await this.lnd.walletBalance({});
    const channelBalance = await this.lnd.channelBalance({});
    
    return {
      confirmed: parseInt(walletBalance.confirmedBalance),
      unconfirmed: parseInt(walletBalance.unconfirmedBalance),
      locked: parseInt(channelBalance.pendingOpenBalance),
      total: parseInt(walletBalance.totalBalance)
    };
  }

  async createInvoice(params: InvoiceParams): Promise<Invoice> {
    const response = await this.lnd.addInvoice({
      value: params.amount.toString(),
      memo: params.description,
      expiry: params.expiry?.toString() || "3600",
      cltvExpiry: params.cltvExpiry?.toString()
    });

    const invoice = await this.lnd.lookupInvoice({
      rHashStr: response.rHash.toString("hex")
    });

    return {
      paymentRequest: response.paymentRequest,
      paymentHash: response.rHash.toString("hex"),
      amount: params.amount,
      description: params.description,
      expiresAt: Date.now() + (params.expiry || 3600) * 1000,
      createdAt: Date.now()
    };
  }

  async decodeInvoice(paymentRequest: string): Promise<DecodedInvoice> {
    const decoded = await this.lnd.decodePayReq({ payReq: paymentRequest });
    
    return {
      paymentHash: decoded.paymentHash,
      amount: parseInt(decoded.numSatoshis),
      description: decoded.description,
      destination: decoded.destination,
      expiresAt: Date.now() + parseInt(decoded.expiry) * 1000,
      routes: decoded.routeHints
    };
  }

  async payInvoice(invoice: string, amount?: number): Promise<Payment> {
    const stream = this.lnd.sendPayment({
      paymentRequest: invoice,
      amt: amount?.toString()
    });

    return new Promise((resolve, reject) => {
      stream.on("data", (payment) => {
        if (payment.paymentError) {
          reject(new Error(payment.paymentError));
        } else {
          resolve({
            paymentHash: payment.paymentHash.toString("hex"),
            preimage: payment.paymentPreimage.toString("hex"),
            amount: parseInt(payment.valueSat),
            fee: parseInt(payment.feeSat),
            status: PaymentStatus.SUCCEEDED,
            route: payment.htlcs[0]?.route.hops || []
          });
        }
      });

      stream.on("error", reject);
    });
  }

  async *subscribeToInvoices(): AsyncIterable<InvoiceUpdate> {
    const stream = this.lnd.subscribeInvoices({});
    
    for await (const invoice of stream) {
      yield {
        paymentHash: invoice.rHash.toString("hex"),
        preimage: invoice.rPreimage.toString("hex"),
        amount: parseInt(invoice.value),
        settled: invoice.settled,
        state: this.mapInvoiceState(invoice.state),
        settledAt: invoice.settleDate ? parseInt(invoice.settleDate) * 1000 : undefined
      };
    }
  }

  async createHoldInvoice(params: HoldInvoiceParams): Promise<HoldInvoice> {
    const preimage = params.preimage || crypto.getRandomValues(new Uint8Array(32));
    const paymentHash = await this.sha256(preimage);

    const response = await this.lnd.addHoldInvoice({
      hash: paymentHash,
      value: params.amount.toString(),
      memo: params.description,
      expiry: params.expiry?.toString() || "3600",
      cltvExpiry: params.cltvExpiry?.toString()
    });

    return {
      paymentRequest: response.paymentRequest,
      paymentHash: paymentHash.toString("hex"),
      preimage: preimage.toString("hex"),
      amount: params.amount,
      state: HoldInvoiceState.OPEN
    };
  }

  async settleHoldInvoice(preimage: string): Promise<void> {
    await this.lnd.settleInvoice({
      preimage: Buffer.from(preimage, "hex")
    });
  }

  async cancelHoldInvoice(paymentHash: string): Promise<void> {
    await this.lnd.cancelInvoice({
      paymentHash: Buffer.from(paymentHash, "hex")
    });
  }

  private mapInvoiceState(state: string): InvoiceState {
    switch (state) {
      case "OPEN": return InvoiceState.OPEN;
      case "SETTLED": return InvoiceState.SETTLED;
      case "CANCELED": return InvoiceState.CANCELED;
      case "ACCEPTED": return InvoiceState.ACCEPTED;
      default: return InvoiceState.OPEN;
    }
  }

  private async sha256(data: Uint8Array): Promise<Buffer> {
    const hash = await crypto.subtle.digest("SHA-256", data);
    return Buffer.from(hash);
  }
}

export interface LNDConfig {
  host: string;
  cert: string;
  macaroon: string;
  socket?: string;
}

export interface InvoiceParams {
  amount: number;
  description: string;
  expiry?: number;
  cltvExpiry?: number;
}

export interface HoldInvoiceParams extends InvoiceParams {
  preimage?: Uint8Array;
}

export interface DecodedInvoice {
  paymentHash: string;
  amount: number;
  description: string;
  destination: string;
  expiresAt: number;
  routes: any[];
}

export interface InvoiceUpdate {
  paymentHash: string;
  preimage?: string;
  amount: number;
  settled: boolean;
  state: InvoiceState;
  settledAt?: number;
}

export enum InvoiceState {
  OPEN = "open",
  SETTLED = "settled",
  CANCELED = "canceled",
  ACCEPTED = "accepted"
}

export enum HoldInvoiceState {
  OPEN = "open",
  ACCEPTED = "accepted",
  SETTLED = "settled",
  CANCELED = "canceled"
}

export interface HoldInvoice {
  paymentRequest: string;
  paymentHash: string;
  preimage: string;
  amount: number;
  state: HoldInvoiceState;
}
```

## Submarine Swap Implementation

### BTC to EVM Swap

```typescript
// src/lightning/SubmarineSwap.ts
import { LightningService } from "./LightningService.ts";
import { ContractManager } from "../contracts/ContractManager.ts";
import { ethers } from "ethers";

export class SubmarineSwapService {
  constructor(
    private lightning: LightningService,
    private contracts: ContractManager
  ) {}

  async createBTCToEVMSwap(params: {
    fromAmount: number; // satoshis
    toToken: string;
    toChain: number;
    recipient: string;
    refundAddress?: string;
  }): Promise<SubmarineSwap> {
    // Generate preimage and hash
    const preimage = crypto.getRandomValues(new Uint8Array(32));
    const paymentHash = await this.sha256(preimage);

    // Calculate EVM token amount (with exchange rate)
    const tokenAmount = await this.calculateTokenAmount(
      params.fromAmount,
      params.toToken,
      params.toChain
    );

    // Create hold invoice
    const invoice = await this.lightning.createHoldInvoice({
      amount: params.fromAmount,
      description: `Swap to ${params.toToken} on chain ${params.toChain}`,
      preimage
    });

    // Create on-chain HTLC
    const escrow = this.contracts.getEscrowContract(params.toChain);
    const htlcTx = await escrow.createHTLC(
      params.toToken,
      tokenAmount,
      params.recipient,
      paymentHash,
      Math.floor(Date.now() / 1000) + 3600 // 1 hour timeout
    );

    await htlcTx.wait();

    // Store swap details
    const swap: SubmarineSwap = {
      id: crypto.randomUUID(),
      type: SwapType.BTC_TO_EVM,
      paymentHash: paymentHash.toString("hex"),
      preimage: preimage.toString("hex"),
      invoice: invoice.paymentRequest,
      fromAmount: params.fromAmount,
      toAmount: tokenAmount,
      toToken: params.toToken,
      toChain: params.toChain,
      recipient: params.recipient,
      refundAddress: params.refundAddress,
      status: SwapStatus.WAITING_FOR_PAYMENT,
      createdAt: Date.now()
    };

    // Monitor invoice payment
    this.monitorInvoicePayment(swap);

    return swap;
  }

  async createEVMToBTCSwap(params: {
    fromToken: string;
    fromChain: number;
    fromAmount: bigint;
    toBTCAddress: string;
    lightningInvoice?: string;
  }): Promise<ReverseSwap> {
    // Decode invoice if provided
    let paymentHash: string;
    let btcAmount: number;

    if (params.lightningInvoice) {
      const decoded = await this.lightning.decodeInvoice(params.lightningInvoice);
      paymentHash = decoded.paymentHash;
      btcAmount = decoded.amount;
    } else {
      // Generate new payment hash
      const preimage = crypto.getRandomValues(new Uint8Array(32));
      paymentHash = (await this.sha256(preimage)).toString("hex");
      btcAmount = await this.calculateBTCAmount(
        params.fromToken,
        params.fromChain,
        params.fromAmount
      );
    }

    // Lock tokens in escrow
    const escrow = this.contracts.getEscrowContract(params.fromChain);
    const lockTx = await escrow.createOrder(
      params.fromToken,
      params.fromAmount,
      this.getResolverAddress(),
      Math.floor(Date.now() / 1000) + 3600
    );

    const receipt = await lockTx.wait();
    const orderId = this.extractOrderId(receipt);

    // Create swap record
    const swap: ReverseSwap = {
      id: crypto.randomUUID(),
      type: SwapType.EVM_TO_BTC,
      orderId,
      paymentHash,
      invoice: params.lightningInvoice,
      fromToken: params.fromToken,
      fromChain: params.fromChain,
      fromAmount: params.fromAmount,
      toBTCAmount: btcAmount,
      toBTCAddress: params.toBTCAddress,
      status: SwapStatus.TOKENS_LOCKED,
      createdAt: Date.now()
    };

    // Execute Lightning payment
    if (params.lightningInvoice) {
      this.executeLightningPayment(swap);
    } else {
      // Wait for user to provide invoice
      this.waitForInvoice(swap);
    }

    return swap;
  }

  private async monitorInvoicePayment(swap: SubmarineSwap) {
    const invoiceUpdates = this.lightning.subscribeToInvoices();
    
    for await (const update of invoiceUpdates) {
      if (update.paymentHash === swap.paymentHash) {
        if (update.settled) {
          // Invoice paid, release tokens
          await this.releaseTokens(swap);
          swap.status = SwapStatus.COMPLETED;
          break;
        } else if (update.state === InvoiceState.CANCELED) {
          // Invoice canceled, refund HTLC
          await this.refundHTLC(swap);
          swap.status = SwapStatus.REFUNDED;
          break;
        }
      }
    }
  }

  private async releaseTokens(swap: SubmarineSwap) {
    const escrow = this.contracts.getEscrowContract(swap.toChain);
    
    // Settle Lightning invoice
    await this.lightning.settleHoldInvoice(swap.preimage);
    
    // Release tokens from HTLC
    const tx = await escrow.claimHTLC(
      swap.paymentHash,
      swap.preimage
    );
    
    await tx.wait();
    console.log(`Released tokens for swap ${swap.id}`);
  }

  private async executeLightningPayment(swap: ReverseSwap) {
    try {
      // Pay Lightning invoice
      const payment = await this.lightning.payInvoice(swap.invoice!, swap.toBTCAmount);
      
      if (payment.status === PaymentStatus.SUCCEEDED) {
        // Payment successful, release tokens to resolver
        const escrow = this.contracts.getEscrowContract(swap.fromChain);
        const tx = await escrow.fillOrder(swap.orderId);
        await tx.wait();
        
        swap.status = SwapStatus.COMPLETED;
        swap.preimage = payment.preimage;
      } else {
        // Payment failed, cancel order
        await this.cancelOrder(swap);
        swap.status = SwapStatus.FAILED;
      }
    } catch (error) {
      console.error(`Lightning payment failed for swap ${swap.id}:`, error);
      await this.cancelOrder(swap);
      swap.status = SwapStatus.FAILED;
    }
  }

  private async calculateTokenAmount(
    btcAmount: number,
    token: string,
    chainId: number
  ): Promise<bigint> {
    // Get BTC/USD price
    const btcPrice = await this.getBTCPrice();
    const usdValue = (btcAmount / 100000000) * btcPrice;
    
    // Get token price
    const tokenPrice = await this.getTokenPrice(token, chainId);
    const tokenAmount = usdValue / tokenPrice;
    
    // Convert to token decimals (assuming 6 for USDC)
    return BigInt(Math.floor(tokenAmount * 1000000));
  }

  private async calculateBTCAmount(
    token: string,
    chainId: number,
    tokenAmount: bigint
  ): Promise<number> {
    // Get token price
    const tokenPrice = await this.getTokenPrice(token, chainId);
    const usdValue = Number(tokenAmount) / 1000000 * tokenPrice;
    
    // Get BTC price
    const btcPrice = await this.getBTCPrice();
    const btcAmount = usdValue / btcPrice;
    
    // Convert to satoshis
    return Math.floor(btcAmount * 100000000);
  }

  private async sha256(data: Uint8Array): Promise<Buffer> {
    const hash = await crypto.subtle.digest("SHA-256", data);
    return Buffer.from(hash);
  }

  private getResolverAddress(): string {
    // Return resolver's address
    return "0x...";
  }

  private extractOrderId(receipt: any): string {
    // Extract orderId from transaction receipt
    return "0x...";
  }

  private async getBTCPrice(): Promise<number> {
    // Fetch BTC price from oracle
    return 50000; // Placeholder
  }

  private async getTokenPrice(token: string, chainId: number): Promise<number> {
    // Fetch token price from oracle
    return 1; // Placeholder for USDC
  }
}

export interface SubmarineSwap {
  id: string;
  type: SwapType.BTC_TO_EVM;
  paymentHash: string;
  preimage: string;
  invoice: string;
  fromAmount: number; // satoshis
  toAmount: bigint; // token amount
  toToken: string;
  toChain: number;
  recipient: string;
  refundAddress?: string;
  status: SwapStatus;
  createdAt: number;
}

export interface ReverseSwap {
  id: string;
  type: SwapType.EVM_TO_BTC;
  orderId: string;
  paymentHash: string;
  preimage?: string;
  invoice?: string;
  fromToken: string;
  fromChain: number;
  fromAmount: bigint;
  toBTCAmount: number;
  toBTCAddress: string;
  status: SwapStatus;
  createdAt: number;
}

export enum SwapType {
  BTC_TO_EVM = "btc_to_evm",
  EVM_TO_BTC = "evm_to_btc"
}

export enum SwapStatus {
  WAITING_FOR_PAYMENT = "waiting_for_payment",
  TOKENS_LOCKED = "tokens_locked",
  PAYMENT_RECEIVED = "payment_received",
  COMPLETED = "completed",
  FAILED = "failed",
  REFUNDED = "refunded"
}
```

## Channel Management

### Lightning Channel Manager

```typescript
// src/lightning/ChannelManager.ts
export class ChannelManager {
  private minChannelSize = 1000000; // 0.01 BTC
  private targetChannels = 5;
  
  constructor(private lightning: LightningService) {}

  async maintainChannels() {
    const channels = await this.lightning.listChannels();
    const activeChannels = channels.filter(c => c.active);
    
    console.log(`Active channels: ${activeChannels.length}/${this.targetChannels}`);
    
    // Open new channels if needed
    if (activeChannels.length < this.targetChannels) {
      await this.openNewChannels(this.targetChannels - activeChannels.length);
    }
    
    // Rebalance channels
    await this.rebalanceChannels(activeChannels);
  }

  private async openNewChannels(count: number) {
    const candidates = await this.findChannelCandidates();
    
    for (let i = 0; i < Math.min(count, candidates.length); i++) {
      try {
        await this.lightning.openChannel({
          nodePubkey: candidates[i].pubkey,
          localFundingAmount: this.minChannelSize,
          pushSat: 0,
          private: false
        });
        
        console.log(`Opened channel with ${candidates[i].alias}`);
      } catch (error) {
        console.error(`Failed to open channel with ${candidates[i].alias}:`, error);
      }
    }
  }

  private async findChannelCandidates(): Promise<NodeCandidate[]> {
    // Find well-connected nodes with good uptime
    // This would connect to a Lightning graph API
    return [
      { pubkey: "02...", alias: "ACINQ", score: 95 },
      { pubkey: "03...", alias: "OpenNode", score: 92 }
    ];
  }

  private async rebalanceChannels(channels: Channel[]) {
    for (const channel of channels) {
      const localRatio = channel.localBalance / channel.capacity;
      
      if (localRatio < 0.2) {
        // Channel depleted on our side, need inbound liquidity
        await this.requestInboundLiquidity(channel);
      } else if (localRatio > 0.8) {
        // Too much outbound, rebalance
        await this.rebalanceOutbound(channel);
      }
    }
  }

  private async requestInboundLiquidity(channel: Channel) {
    // Implement loop-in or channel lease
    console.log(`Requesting inbound liquidity for channel ${channel.channelId}`);
  }

  private async rebalanceOutbound(channel: Channel) {
    // Implement circular rebalancing
    console.log(`Rebalancing outbound liquidity for channel ${channel.channelId}`);
  }
}

interface NodeCandidate {
  pubkey: string;
  alias: string;
  score: number;
}

interface Channel {
  channelId: string;
  remotePubkey: string;
  capacity: number;
  localBalance: number;
  remoteBalance: number;
  active: boolean;
}

interface OpenChannelParams {
  nodePubkey: string;
  localFundingAmount: number;
  pushSat?: number;
  private?: boolean;
}
```

## Price Oracle Integration

### Lightning Price Feed

```typescript
// src/lightning/PriceOracle.ts
export class LightningPriceOracle {
  private priceCache: Map<string, PriceData> = new Map();
  private cacheDuration = 60000; // 1 minute
  
  constructor(private lightning: LightningService) {}

  async getBTCPrice(currency: string = "USD"): Promise<number> {
    const cacheKey = `BTC-${currency}`;
    const cached = this.priceCache.get(cacheKey);
    
    if (cached && Date.now() - cached.timestamp < this.cacheDuration) {
      return cached.price;
    }
    
    // Try multiple price sources via Lightning
    const prices = await Promise.all([
      this.getPriceFromSuredbits(),
      this.getPriceFromKraken(),
      this.getPriceFromOrakl()
    ]);
    
    // Use median price
    const validPrices = prices.filter(p => p > 0);
    const medianPrice = this.calculateMedian(validPrices);
    
    this.priceCache.set(cacheKey, {
      price: medianPrice,
      timestamp: Date.now()
    });
    
    return medianPrice;
  }

  private async getPriceFromSuredbits(): Promise<number> {
    try {
      // Suredbits Lightning price feed
      const invoice = await this.createPriceInvoice(
        "025f...@suredbits.com:10001",
        "BTC-USD",
        1 // 1 satoshi
      );
      
      const payment = await this.lightning.payInvoice(invoice);
      
      // Extract price from payment preimage
      return this.decodePriceFromPreimage(payment.preimage);
    } catch (error) {
      console.error("Suredbits price feed error:", error);
      return 0;
    }
  }

  private async getPriceFromKraken(): Promise<number> {
    // Implement Kraken Lightning API
    return 0;
  }

  private async getPriceFromOrakl(): Promise<number> {
    // Implement Orakl Lightning oracle
    return 0;
  }

  private createPriceInvoice(
    node: string,
    pair: string,
    amount: number
  ): Promise<string> {
    // Create invoice request for price data
    return Promise.resolve("");
  }

  private decodePriceFromPreimage(preimage: string): number {
    // Decode price data from payment preimage
    const buffer = Buffer.from(preimage, "hex");
    return buffer.readFloatBE(0);
  }

  private calculateMedian(prices: number[]): number {
    const sorted = prices.sort((a, b) => a - b);
    const mid = Math.floor(sorted.length / 2);
    
    if (sorted.length % 2 === 0) {
      return (sorted[mid - 1] + sorted[mid]) / 2;
    }
    
    return sorted[mid];
  }
}

interface PriceData {
  price: number;
  timestamp: number;
}
```

## Security Considerations

### HTLC Security

```typescript
// src/lightning/HTLCSecurity.ts
export class HTLCSecurity {
  private minTimeout = 144; // blocks (~24 hours)
  private maxTimeout = 2016; // blocks (~2 weeks)
  
  validateHTLCParams(params: {
    amount: number;
    timeout: number;
    paymentHash: string;
  }): void {
    // Validate timeout
    if (params.timeout < this.minTimeout) {
      throw new Error("HTLC timeout too short");
    }
    
    if (params.timeout > this.maxTimeout) {
      throw new Error("HTLC timeout too long");
    }
    
    // Validate payment hash
    if (!/^[0-9a-f]{64}$/i.test(params.paymentHash)) {
      throw new Error("Invalid payment hash format");
    }
    
    // Validate amount
    if (params.amount <= 0) {
      throw new Error("Invalid HTLC amount");
    }
  }

  calculateSafeTimeout(
    chainA: { blockTime: number; confirmations: number },
    chainB: { blockTime: number; confirmations: number }
  ): {
    lightningTimeout: number;
    evmTimeout: number;
  } {
    // Calculate safe timeouts considering block times
    const lightningBlocks = 144; // ~24 hours
    const evmBlocks = Math.ceil(
      (lightningBlocks * 600) / chainB.blockTime
    );
    
    // Add safety margin
    const safetyMargin = 1.5;
    
    return {
      lightningTimeout: Math.floor(lightningBlocks * safetyMargin),
      evmTimeout: Math.floor(evmBlocks * safetyMargin)
    };
  }

  generateSecurePreimage(): Uint8Array {
    // Use cryptographically secure random
    const preimage = new Uint8Array(32);
    crypto.getRandomValues(preimage);
    
    // Additional entropy from timestamp
    const timestamp = new Uint8Array(8);
    const now = Date.now();
    for (let i = 0; i < 8; i++) {
      timestamp[i] = (now >> (i * 8)) & 0xff;
    }
    
    // XOR with timestamp for additional entropy
    for (let i = 0; i < 8; i++) {
      preimage[i] ^= timestamp[i];
    }
    
    return preimage;
  }
}
```

## Testing

### Lightning Service Tests

```typescript
// tests/lightning/service.test.ts
import { assertEquals } from "@std/assert/mod.ts";
import { MockLightningService } from "../mocks/MockLightning.ts";
import { SubmarineSwapService } from "../../src/lightning/SubmarineSwap.ts";

Deno.test("Lightning Integration", async (t) => {
  const lightning = new MockLightningService();
  const swapService = new SubmarineSwapService(lightning, mockContracts);
  
  await t.step("should create BTC to EVM swap", async () => {
    const swap = await swapService.createBTCToEVMSwap({
      fromAmount: 100000, // 0.001 BTC
      toToken: "0xUSDC",
      toChain: 137,
      recipient: "0x123"
    });
    
    assertEquals(swap.type, SwapType.BTC_TO_EVM);
    assertEquals(swap.fromAmount, 100000);
    assertEquals(swap.invoice.startsWith("lnbc"), true);
  });
  
  await t.step("should handle invoice payment", async () => {
    // Simulate invoice payment
    await lightning.simulateInvoicePayment(swap.paymentHash);
    
    // Wait for swap completion
    await new Promise(resolve => setTimeout(resolve, 1000));
    
    assertEquals(swap.status, SwapStatus.COMPLETED);
  });
});
```

## Best Practices

### 1. Node Management
- Monitor channel health
- Maintain adequate liquidity
- Implement watchtowers
- Regular backups

### 2. Security
- Validate all HTLCs
- Use secure preimage generation
- Monitor for griefing attacks
- Implement fee limits

### 3. Reliability
- Multiple Lightning nodes
- Fallback payment routes
- Automatic rebalancing
- Error recovery

### 4. Performance
- Cache price feeds
- Optimize routing
- Batch operations
- Monitor latency