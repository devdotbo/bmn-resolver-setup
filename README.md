# BMN Resolver Setup

A comprehensive guide for setting up and running the Bridge Me Not (BMN) resolver for simplified atomic swaps across EVM chains with 1inch integration.

## Overview

The BMN Resolver is a Deno-based service that facilitates trustless atomic swaps between different blockchain networks. It monitors blockchain events, matches orders, and coordinates the execution of swaps using SimpleEscrow contracts.

### Key Features

- **Simplified Atomic Swaps**: Direct token swaps without complex HTLC mechanisms
- **1inch Integration**: Built-in support for 1inch swap routing
- **Multi-Chain Support**: Works across Ethereum, Polygon, Arbitrum, and other EVM chains
- **Real-Time Monitoring**: WebSocket-based blockchain event monitoring
- **Lightning Network Ready**: Hooks for future Lightning Network integration
- **RESTful API**: Easy integration with external services

## Quick Start

### Prerequisites

- Deno runtime (v1.40+)
- Node.js 18+ (for contract deployment)
- Docker (optional, for containerized deployment)
- Access to RPC endpoints for supported chains

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-org/bmn-resolver.git
cd bmn-resolver
```

2. Install Deno (if not already installed):
```bash
curl -fsSL https://deno.land/install.sh | sh
```

3. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Install dependencies:
```bash
deno cache src/main.ts
```

### Running the Resolver

```bash
# Development mode
deno run --allow-net --allow-env --allow-read src/main.ts

# Production mode
deno run --allow-net --allow-env --allow-read --unstable src/main.ts --production
```

## Documentation

- [Architecture Overview](./architecture.md) - System design and components
- [Deno Setup Guide](./deno-setup.md) - Detailed Deno installation and configuration
- [Configuration Guide](./configuration.md) - Environment variables and chain configs
- [Contract Integration](./contract-integration.md) - SimpleEscrow and OneInchAdapter details
- [Order Matching](./order-matching.md) - Order discovery and matching algorithms
- [WebSocket Monitoring](./websocket-monitoring.md) - Real-time event monitoring setup
- [Lightning Hooks](./lightning-hooks.md) - Lightning Network integration points
- [API Endpoints](./api-endpoints.md) - REST API reference
- [Deployment Guide](./deployment.md) - Production deployment options
- [Testing Guide](./testing-guide.md) - Testing procedures and debugging

## Supported Chains

| Chain | Chain ID | Status |
|-------|----------|---------|
| Ethereum | 1 | ✅ Active |
| Polygon | 137 | ✅ Active |
| Arbitrum | 42161 | ✅ Active |
| Optimism | 10 | ✅ Active |
| Base | 8453 | ✅ Active |

## Contract Addresses

### SimpleEscrow Contracts
- **Ethereum**: `0x...`
- **Polygon**: `0x...`
- **Arbitrum**: `0x...`

### OneInchAdapter Contracts
- **Ethereum**: `0x...`
- **Polygon**: `0x...`
- **Arbitrum**: `0x...`

## Basic Usage Example

```typescript
import { Resolver } from "./src/resolver.ts";
import { config } from "./src/config.ts";

// Initialize resolver
const resolver = new Resolver(config);

// Start monitoring
await resolver.start();

// Create a swap order
const order = await resolver.createOrder({
  fromChain: "ethereum",
  toChain: "polygon",
  fromToken: "0x...", // USDC on Ethereum
  toToken: "0x...",   // USDC on Polygon
  amount: "1000000000", // 1000 USDC
  recipient: "0x...",
});

console.log("Order created:", order.id);
```

## Security Considerations

- Always use secure RPC endpoints
- Store private keys in secure key management systems
- Enable rate limiting on API endpoints
- Monitor resolver wallet balances
- Implement proper error handling and recovery

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for development guidelines.

## License

MIT License - see [LICENSE](./LICENSE) for details.