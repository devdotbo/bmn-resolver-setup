# Configuration Guide

This guide covers all configuration aspects of the BMN Resolver, including environment variables, chain configurations, and secrets management.

## Environment Variables

### Core Configuration

```bash
# Application Settings
NODE_ENV=production                  # Environment: development, staging, production
LOG_LEVEL=info                      # Logging level: debug, info, warn, error
PORT=8080                          # API server port
METRICS_PORT=9090                  # Prometheus metrics port

# Resolver Identity
RESOLVER_NAME=bmn-resolver-01       # Unique resolver identifier
RESOLVER_REGION=us-east-1          # Deployment region

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/bmn_resolver
REDIS_URL=redis://localhost:6379

# Message Queue
AMQP_URL=amqp://user:pass@localhost:5672
QUEUE_PREFETCH=10                  # Number of messages to prefetch

# API Configuration
API_RATE_LIMIT=100                 # Requests per minute per IP
API_TIMEOUT=30000                  # Request timeout in ms
CORS_ORIGINS=https://app.bridgemenot.com,http://localhost:3000
```

### Chain Configuration

```bash
# Ethereum Mainnet
ETH_CHAIN_ID=1
ETH_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
ETH_WS_URL=wss://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
ETH_EXPLORER_URL=https://etherscan.io
ETH_EXPLORER_API_KEY=YOUR_ETHERSCAN_KEY
ETH_GAS_LIMIT=500000
ETH_GAS_PRICE_MULTIPLIER=1.2

# Polygon
POLYGON_CHAIN_ID=137
POLYGON_RPC_URL=https://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY
POLYGON_WS_URL=wss://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY
POLYGON_EXPLORER_URL=https://polygonscan.com
POLYGON_EXPLORER_API_KEY=YOUR_POLYGONSCAN_KEY
POLYGON_GAS_LIMIT=500000
POLYGON_GAS_PRICE_MULTIPLIER=1.5

# Arbitrum
ARBITRUM_CHAIN_ID=42161
ARBITRUM_RPC_URL=https://arb-mainnet.g.alchemy.com/v2/YOUR_KEY
ARBITRUM_WS_URL=wss://arb-mainnet.g.alchemy.com/v2/YOUR_KEY
ARBITRUM_EXPLORER_URL=https://arbiscan.io
ARBITRUM_EXPLORER_API_KEY=YOUR_ARBISCAN_KEY
ARBITRUM_GAS_LIMIT=1000000
ARBITRUM_GAS_PRICE_MULTIPLIER=1.1

# Optimism
OPTIMISM_CHAIN_ID=10
OPTIMISM_RPC_URL=https://opt-mainnet.g.alchemy.com/v2/YOUR_KEY
OPTIMISM_WS_URL=wss://opt-mainnet.g.alchemy.com/v2/YOUR_KEY
OPTIMISM_EXPLORER_URL=https://optimistic.etherscan.io
OPTIMISM_EXPLORER_API_KEY=YOUR_OPTIMISM_KEY
OPTIMISM_GAS_LIMIT=500000
OPTIMISM_GAS_PRICE_MULTIPLIER=1.1

# Base
BASE_CHAIN_ID=8453
BASE_RPC_URL=https://base-mainnet.g.alchemy.com/v2/YOUR_KEY
BASE_WS_URL=wss://base-mainnet.g.alchemy.com/v2/YOUR_KEY
BASE_EXPLORER_URL=https://basescan.org
BASE_EXPLORER_API_KEY=YOUR_BASESCAN_KEY
BASE_GAS_LIMIT=500000
BASE_GAS_PRICE_MULTIPLIER=1.2
```

### Contract Addresses

```bash
# SimpleEscrow Contracts
SIMPLE_ESCROW_ETH=0x1234567890123456789012345678901234567890
SIMPLE_ESCROW_POLYGON=0x0987654321098765432109876543210987654321
SIMPLE_ESCROW_ARBITRUM=0xabcdef1234567890abcdef1234567890abcdef12
SIMPLE_ESCROW_OPTIMISM=0xfedcba0987654321fedcba0987654321fedcba09
SIMPLE_ESCROW_BASE=0x1111222233334444555566667777888899990000

# OneInchAdapter Contracts
ONEINCH_ADAPTER_ETH=0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
ONEINCH_ADAPTER_POLYGON=0xbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
ONEINCH_ADAPTER_ARBITRUM=0xcccccccccccccccccccccccccccccccccccccccc
ONEINCH_ADAPTER_OPTIMISM=0xdddddddddddddddddddddddddddddddddddddddd
ONEINCH_ADAPTER_BASE=0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee

# 1inch Protocol Addresses
ONEINCH_ROUTER_ETH=0x1111111254EEB25477B68fb85Ed929f73A960582
ONEINCH_ROUTER_POLYGON=0x1111111254EEB25477B68fb85Ed929f73A960582
ONEINCH_ROUTER_ARBITRUM=0x1111111254EEB25477B68fb85Ed929f73A960582
ONEINCH_ROUTER_OPTIMISM=0x1111111254EEB25477B68fb85Ed929f73A960582
ONEINCH_ROUTER_BASE=0x1111111254EEB25477B68fb85Ed929f73A960582
```

### Security & Secrets

```bash
# Resolver Wallet
RESOLVER_PRIVATE_KEY=0x... # Never commit this!
RESOLVER_ADDRESS=0x...     # Public address

# API Keys
ONEINCH_API_KEY=your_1inch_api_key
COINGECKO_API_KEY=your_coingecko_api_key
CHAINLINK_API_KEY=your_chainlink_api_key

# Authentication
JWT_SECRET=your_jwt_secret_key_here
API_KEY_HASH=bcrypt_hashed_api_key

# Encryption
ENCRYPTION_KEY=32_byte_hex_string
ENCRYPTION_IV=16_byte_hex_string

# Admin
ADMIN_ADDRESSES=0xaddr1,0xaddr2,0xaddr3
```

## Configuration Files

### config/default.json

Base configuration for all environments:

```json
{
  "app": {
    "name": "bmn-resolver",
    "version": "1.0.0",
    "environment": "development"
  },
  "server": {
    "port": 8080,
    "host": "0.0.0.0",
    "cors": {
      "enabled": true,
      "origins": ["*"],
      "methods": ["GET", "POST", "PUT", "DELETE"],
      "headers": ["Content-Type", "Authorization"]
    }
  },
  "chains": {
    "ethereum": {
      "chainId": 1,
      "name": "Ethereum Mainnet",
      "symbol": "ETH",
      "decimals": 18,
      "blockTime": 12,
      "confirmations": 12
    },
    "polygon": {
      "chainId": 137,
      "name": "Polygon",
      "symbol": "MATIC",
      "decimals": 18,
      "blockTime": 2,
      "confirmations": 128
    },
    "arbitrum": {
      "chainId": 42161,
      "name": "Arbitrum One",
      "symbol": "ETH",
      "decimals": 18,
      "blockTime": 0.25,
      "confirmations": 1
    }
  },
  "resolver": {
    "orderTTL": 3600,
    "minOrderValue": "10",
    "maxOrderValue": "1000000",
    "feePercentage": "0.3",
    "slippageTolerance": "0.5"
  },
  "monitoring": {
    "healthCheckInterval": 60,
    "metricsInterval": 30,
    "logRetention": 7
  }
}
```

### config/production.json

Production-specific overrides:

```json
{
  "app": {
    "environment": "production"
  },
  "server": {
    "cors": {
      "origins": ["https://app.bridgemenot.com"]
    }
  },
  "resolver": {
    "feePercentage": "0.25",
    "slippageTolerance": "0.3"
  },
  "monitoring": {
    "logRetention": 30
  },
  "security": {
    "enableRateLimit": true,
    "enableDDoSProtection": true,
    "enableApiKeyAuth": true
  }
}
```

### config/tokens.json

Supported token configurations:

```json
{
  "tokens": {
    "USDC": {
      "symbol": "USDC",
      "name": "USD Coin",
      "decimals": 6,
      "addresses": {
        "1": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
        "137": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
        "42161": "0xFF970A61A04b1cA14834A43f5dE4533eBDDB5CC8",
        "10": "0x7F5c764cBc14f9669B88837ca1490cCa17c31607",
        "8453": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
      },
      "coingeckoId": "usd-coin",
      "minSwapAmount": "10",
      "maxSwapAmount": "1000000"
    },
    "USDT": {
      "symbol": "USDT",
      "name": "Tether USD",
      "decimals": 6,
      "addresses": {
        "1": "0xdAC17F958D2ee523a2206206994597C13D831ec7",
        "137": "0xc2132D05D31c914a87C6611C10748AEb04B58e8F",
        "42161": "0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9",
        "10": "0x94b008aA00579c1307B0EF2c499aD98a8ce58e58",
        "8453": "0xfde4C96c8593536E31F229EA8f37b2ADa2699bb2"
      },
      "coingeckoId": "tether",
      "minSwapAmount": "10",
      "maxSwapAmount": "1000000"
    },
    "WETH": {
      "symbol": "WETH",
      "name": "Wrapped Ether",
      "decimals": 18,
      "addresses": {
        "1": "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2",
        "137": "0x7ceB23fD6bC0adD59E62ac25578270cFf1b9f619",
        "42161": "0x82aF49447D8a07e3bd95BD0d56f35241523fBab1",
        "10": "0x4200000000000000000000000000000000000006",
        "8453": "0x4200000000000000000000000000000000000006"
      },
      "coingeckoId": "weth",
      "minSwapAmount": "0.01",
      "maxSwapAmount": "1000"
    }
  }
}
```

## Secrets Management

### Using Environment Files

Development `.env`:
```bash
# Development secrets
RESOLVER_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
DATABASE_URL=postgresql://dev:dev@localhost:5432/bmn_dev
REDIS_URL=redis://localhost:6379
```

Production `.env.production`:
```bash
# Production secrets (encrypted)
RESOLVER_PRIVATE_KEY=${VAULT_RESOLVER_KEY}
DATABASE_URL=${VAULT_DATABASE_URL}
REDIS_URL=${VAULT_REDIS_URL}
```

### Using HashiCorp Vault

```typescript
// src/config/vault.ts
import { VaultClient } from "./vault-client.ts";

export async function loadSecretsFromVault() {
  const vault = new VaultClient({
    endpoint: Deno.env.get("VAULT_ADDR")!,
    token: Deno.env.get("VAULT_TOKEN")!,
  });

  const secrets = await vault.read("secret/data/bmn-resolver");
  
  // Set environment variables
  for (const [key, value] of Object.entries(secrets.data)) {
    Deno.env.set(key, value as string);
  }
}
```

### Using AWS Secrets Manager

```typescript
// src/config/aws-secrets.ts
import { SecretsManagerClient, GetSecretValueCommand } from "npm:@aws-sdk/client-secrets-manager";

export async function loadSecretsFromAWS() {
  const client = new SecretsManagerClient({ region: "us-east-1" });
  
  const command = new GetSecretValueCommand({
    SecretId: "bmn-resolver-secrets",
  });
  
  const response = await client.send(command);
  const secrets = JSON.parse(response.SecretString!);
  
  // Set environment variables
  for (const [key, value] of Object.entries(secrets)) {
    Deno.env.set(key, value as string);
  }
}
```

## Configuration Loading

### Configuration Manager

```typescript
// src/config/manager.ts
import { z } from "zod";
import { loadSecretsFromVault } from "./vault.ts";

// Configuration schema
const ConfigSchema = z.object({
  app: z.object({
    name: z.string(),
    version: z.string(),
    environment: z.enum(["development", "staging", "production"]),
  }),
  server: z.object({
    port: z.number(),
    host: z.string(),
  }),
  chains: z.record(z.object({
    chainId: z.number(),
    rpcUrl: z.string(),
    wsUrl: z.string().optional(),
    explorer: z.string(),
  })),
  resolver: z.object({
    privateKey: z.string(),
    orderTTL: z.number(),
    feePercentage: z.string(),
  }),
  contracts: z.object({
    simpleEscrow: z.record(z.string()),
    oneInchAdapter: z.record(z.string()),
  }),
});

export class ConfigManager {
  private config: z.infer<typeof ConfigSchema>;

  async load() {
    // Load secrets first
    if (Deno.env.get("USE_VAULT") === "true") {
      await loadSecretsFromVault();
    }

    // Load base configuration
    const baseConfig = await this.loadJsonConfig("default.json");
    
    // Load environment-specific config
    const env = Deno.env.get("NODE_ENV") || "development";
    const envConfig = await this.loadJsonConfig(`${env}.json`);
    
    // Merge configurations
    const merged = this.deepMerge(baseConfig, envConfig);
    
    // Add environment variables
    const final = this.applyEnvironmentVariables(merged);
    
    // Validate configuration
    this.config = ConfigSchema.parse(final);
  }

  private async loadJsonConfig(filename: string) {
    const path = `./config/${filename}`;
    const text = await Deno.readTextFile(path);
    return JSON.parse(text);
  }

  private deepMerge(target: any, source: any): any {
    // Implementation of deep merge
    return { ...target, ...source };
  }

  private applyEnvironmentVariables(config: any): any {
    // Override with environment variables
    config.server.port = parseInt(Deno.env.get("PORT") || config.server.port);
    config.resolver.privateKey = Deno.env.get("RESOLVER_PRIVATE_KEY") || config.resolver.privateKey;
    
    // Add chain configurations from env
    for (const chain of ["ethereum", "polygon", "arbitrum", "optimism", "base"]) {
      const chainUpper = chain.toUpperCase();
      config.chains[chain] = {
        ...config.chains[chain],
        rpcUrl: Deno.env.get(`${chainUpper}_RPC_URL`) || config.chains[chain]?.rpcUrl,
        wsUrl: Deno.env.get(`${chainUpper}_WS_URL`) || config.chains[chain]?.wsUrl,
      };
    }
    
    return config;
  }

  get<T = any>(path: string): T {
    // Get configuration value by path
    return path.split('.').reduce((obj, key) => obj?.[key], this.config);
  }
}
```

## Chain-Specific Configuration

### Chain Registry

```typescript
// src/config/chains.ts
export interface ChainConfig {
  chainId: number;
  name: string;
  symbol: string;
  rpcUrl: string;
  wsUrl?: string;
  explorer: string;
  explorerApiKey?: string;
  contracts: {
    simpleEscrow: string;
    oneInchAdapter: string;
    oneInchRouter: string;
  };
  gasConfig: {
    gasLimit: bigint;
    gasPriceMultiplier: number;
    maxFeePerGas?: bigint;
    maxPriorityFeePerGas?: bigint;
  };
  confirmations: number;
  blockTime: number;
}

export const CHAIN_REGISTRY: Record<number, ChainConfig> = {
  1: {
    chainId: 1,
    name: "Ethereum Mainnet",
    symbol: "ETH",
    rpcUrl: Deno.env.get("ETH_RPC_URL")!,
    wsUrl: Deno.env.get("ETH_WS_URL"),
    explorer: "https://etherscan.io",
    explorerApiKey: Deno.env.get("ETH_EXPLORER_API_KEY"),
    contracts: {
      simpleEscrow: Deno.env.get("SIMPLE_ESCROW_ETH")!,
      oneInchAdapter: Deno.env.get("ONEINCH_ADAPTER_ETH")!,
      oneInchRouter: "0x1111111254EEB25477B68fb85Ed929f73A960582",
    },
    gasConfig: {
      gasLimit: 500000n,
      gasPriceMultiplier: 1.2,
    },
    confirmations: 12,
    blockTime: 12,
  },
  137: {
    chainId: 137,
    name: "Polygon",
    symbol: "MATIC",
    rpcUrl: Deno.env.get("POLYGON_RPC_URL")!,
    wsUrl: Deno.env.get("POLYGON_WS_URL"),
    explorer: "https://polygonscan.com",
    explorerApiKey: Deno.env.get("POLYGON_EXPLORER_API_KEY"),
    contracts: {
      simpleEscrow: Deno.env.get("SIMPLE_ESCROW_POLYGON")!,
      oneInchAdapter: Deno.env.get("ONEINCH_ADAPTER_POLYGON")!,
      oneInchRouter: "0x1111111254EEB25477B68fb85Ed929f73A960582",
    },
    gasConfig: {
      gasLimit: 500000n,
      gasPriceMultiplier: 1.5,
    },
    confirmations: 128,
    blockTime: 2,
  },
  // ... other chains
};
```

## Validation & Type Safety

### Runtime Validation

```typescript
// src/config/validator.ts
import { z } from "zod";

export const validateConfig = (config: any) => {
  // Validate resolver private key
  if (!config.resolver.privateKey.startsWith("0x")) {
    throw new Error("Invalid resolver private key format");
  }

  // Validate RPC URLs
  for (const chain of Object.values(config.chains)) {
    try {
      new URL(chain.rpcUrl);
    } catch {
      throw new Error(`Invalid RPC URL for chain ${chain.name}`);
    }
  }

  // Validate contract addresses
  const addressRegex = /^0x[a-fA-F0-9]{40}$/;
  for (const address of Object.values(config.contracts.simpleEscrow)) {
    if (!addressRegex.test(address as string)) {
      throw new Error(`Invalid contract address: ${address}`);
    }
  }
};
```

## Dynamic Configuration

### Hot Reload Support

```typescript
// src/config/watcher.ts
export class ConfigWatcher {
  private watcher?: Deno.FsWatcher;

  async watch(path: string, callback: () => void) {
    this.watcher = Deno.watchFs(path);
    
    for await (const event of this.watcher) {
      if (event.kind === "modify") {
        console.log("Configuration changed, reloading...");
        callback();
      }
    }
  }

  stop() {
    this.watcher?.close();
  }
}
```

### Feature Flags

```typescript
// src/config/features.ts
export interface FeatureFlags {
  enableLightningIntegration: boolean;
  enableBatchProcessing: boolean;
  enableMevProtection: boolean;
  enableAdvancedOrders: boolean;
  maxConcurrentSwaps: number;
}

export const getFeatureFlags = (): FeatureFlags => ({
  enableLightningIntegration: Deno.env.get("ENABLE_LIGHTNING") === "true",
  enableBatchProcessing: Deno.env.get("ENABLE_BATCH") === "true",
  enableMevProtection: Deno.env.get("ENABLE_MEV_PROTECTION") === "true",
  enableAdvancedOrders: Deno.env.get("ENABLE_ADVANCED_ORDERS") === "true",
  maxConcurrentSwaps: parseInt(Deno.env.get("MAX_CONCURRENT_SWAPS") || "10"),
});
```

## Best Practices

### 1. Security
- Never commit secrets to version control
- Use environment-specific configurations
- Rotate keys regularly
- Implement key encryption at rest

### 2. Organization
- Group related configurations
- Use meaningful variable names
- Document all configuration options
- Provide sensible defaults

### 3. Validation
- Validate all configuration at startup
- Use TypeScript for type safety
- Implement schema validation
- Fail fast on invalid configuration

### 4. Monitoring
- Log configuration changes
- Monitor configuration drift
- Alert on configuration errors
- Track configuration versions