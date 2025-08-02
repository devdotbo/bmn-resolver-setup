# API Endpoints Documentation

This guide provides comprehensive documentation for the BMN Resolver REST API endpoints.

## Base URL

```
Production: https://api.bridgemenot.com/v1
Development: http://localhost:8080/api/v1
```

## Authentication

The API supports multiple authentication methods:

### API Key Authentication

```typescript
// Header-based authentication
headers: {
  "X-API-Key": "your-api-key-here"
}

// Query parameter authentication
GET /api/v1/orders?apiKey=your-api-key-here
```

### JWT Authentication

```typescript
// Bearer token authentication
headers: {
  "Authorization": "Bearer your-jwt-token-here"
}
```

## Rate Limiting

- **Default limit**: 100 requests per minute per IP
- **Authenticated limit**: 1000 requests per minute per API key
- **Headers returned**:
  - `X-RateLimit-Limit`: Maximum requests allowed
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Time when limit resets (Unix timestamp)

## Common Response Formats

### Success Response

```json
{
  "success": true,
  "data": {
    // Response data
  },
  "meta": {
    "timestamp": 1706234567890,
    "version": "1.0.0"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid request parameters",
    "details": {
      "field": "amount",
      "reason": "Must be greater than 0"
    }
  },
  "meta": {
    "timestamp": 1706234567890,
    "requestId": "req_abc123"
  }
}
```

## Core Endpoints

### Orders

#### Create Order

```http
POST /api/v1/orders
```

Creates a new swap order.

**Request Body:**

```json
{
  "fromChain": 1,
  "toChain": 137,
  "fromToken": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
  "toToken": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
  "amount": "1000000000",
  "minReturn": "995000000",
  "recipient": "0x742d35Cc6634C0532925a3b844Bc9e7595f5b123",
  "expiry": 3600,
  "slippage": 0.5
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "orderId": "0x7f3e9a2b5c4d8f6e1a9b8c7d6e5f4a3b2c1d0e9f",
    "status": "pending",
    "fromChain": 1,
    "toChain": 137,
    "fromToken": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
    "toToken": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
    "amount": "1000000000",
    "minReturn": "995000000",
    "recipient": "0x742d35Cc6634C0532925a3b844Bc9e7595f5b123",
    "creator": "0x123...",
    "createdAt": 1706234567890,
    "expiresAt": 1706238167890,
    "estimatedGas": "250000",
    "estimatedFee": "3000000"
  }
}
```

#### Get Order

```http
GET /api/v1/orders/:orderId
```

Retrieves details of a specific order.

**Path Parameters:**
- `orderId` (string): The order identifier

**Response:**

```json
{
  "success": true,
  "data": {
    "orderId": "0x7f3e9a2b5c4d8f6e1a9b8c7d6e5f4a3b2c1d0e9f",
    "status": "filled",
    "fromChain": 1,
    "toChain": 137,
    "fromToken": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
    "toToken": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
    "amount": "1000000000",
    "actualReturn": "997000000",
    "recipient": "0x742d35Cc6634C0532925a3b844Bc9e7595f5b123",
    "filler": "0x456...",
    "createdAt": 1706234567890,
    "filledAt": 1706234627890,
    "txHashes": {
      "lock": "0xabc...",
      "release": "0xdef..."
    }
  }
}
```

#### List Orders

```http
GET /api/v1/orders
```

Lists orders with filtering and pagination.

**Query Parameters:**
- `status` (string): Filter by status (pending, matched, filled, cancelled, expired)
- `fromChain` (number): Filter by source chain
- `toChain` (number): Filter by destination chain
- `token` (string): Filter by token address
- `creator` (string): Filter by creator address
- `page` (number): Page number (default: 1)
- `limit` (number): Items per page (default: 20, max: 100)
- `sort` (string): Sort field (createdAt, amount, expiry)
- `order` (string): Sort order (asc, desc)

**Response:**

```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "orderId": "0x7f3e...",
        "status": "pending",
        "fromChain": 1,
        "toChain": 137,
        "amount": "1000000000",
        "createdAt": 1706234567890
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "pages": 8,
      "hasNext": true,
      "hasPrev": false
    }
  }
}
```

#### Cancel Order

```http
DELETE /api/v1/orders/:orderId
```

Cancels a pending order.

**Response:**

```json
{
  "success": true,
  "data": {
    "orderId": "0x7f3e...",
    "status": "cancelled",
    "cancelledAt": 1706234567890,
    "txHash": "0xabc..."
  }
}
```

### Quotes

#### Get Quote

```http
POST /api/v1/quotes
```

Gets a quote for a potential swap.

**Request Body:**

```json
{
  "fromChain": 1,
  "toChain": 137,
  "fromToken": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
  "toToken": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
  "amount": "1000000000"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "quoteId": "quote_abc123",
    "fromChain": 1,
    "toChain": 137,
    "fromToken": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
    "toToken": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
    "fromAmount": "1000000000",
    "toAmount": "997000000",
    "rate": "0.997",
    "priceImpact": "0.1",
    "estimatedGas": {
      "fromChain": "150000",
      "toChain": "100000"
    },
    "estimatedTime": 180,
    "fees": {
      "resolver": "3000000",
      "gas": "5000000",
      "total": "8000000"
    },
    "route": [
      {
        "type": "swap",
        "chain": 1,
        "protocol": "1inch",
        "fromToken": "0xA0b8...",
        "toToken": "0xC02a...",
        "amount": "1000000000"
      }
    ],
    "validUntil": 1706234627890
  }
}
```

### Chains

#### List Supported Chains

```http
GET /api/v1/chains
```

Returns all supported chains.

**Response:**

```json
{
  "success": true,
  "data": {
    "chains": [
      {
        "chainId": 1,
        "name": "Ethereum",
        "symbol": "ETH",
        "rpcUrl": "https://eth.public-rpc.com",
        "blockTime": 12,
        "confirmations": 12,
        "contracts": {
          "simpleEscrow": "0x123...",
          "oneInchAdapter": "0x456..."
        },
        "status": "active",
        "health": {
          "blockHeight": 18900000,
          "gasPrice": "50000000000",
          "congestion": "low"
        }
      }
    ]
  }
}
```

#### Get Chain Status

```http
GET /api/v1/chains/:chainId
```

Returns detailed status for a specific chain.

**Response:**

```json
{
  "success": true,
  "data": {
    "chainId": 1,
    "name": "Ethereum",
    "status": "active",
    "health": {
      "connected": true,
      "blockHeight": 18900000,
      "blockTime": 12.5,
      "gasPrice": "50000000000",
      "baseFee": "40000000000",
      "congestion": "medium",
      "lastBlock": {
        "number": 18900000,
        "hash": "0xabc...",
        "timestamp": 1706234567
      }
    },
    "metrics": {
      "ordersActive": 45,
      "ordersCompleted24h": 234,
      "volumeTotal24h": "1234567890000",
      "avgSwapTime": 180,
      "successRate": 98.5
    }
  }
}
```

### Tokens

#### List Supported Tokens

```http
GET /api/v1/tokens
```

Returns all supported tokens.

**Query Parameters:**
- `chainId` (number): Filter by chain
- `search` (string): Search by symbol or name

**Response:**

```json
{
  "success": true,
  "data": {
    "tokens": [
      {
        "symbol": "USDC",
        "name": "USD Coin",
        "decimals": 6,
        "addresses": {
          "1": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
          "137": "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174",
          "42161": "0xFF970A61A04b1cA14834A43f5dE4533eBDDB5CC8"
        },
        "logoUri": "https://tokens.1inch.io/0xa0b8...png",
        "price": {
          "usd": 1.0001,
          "change24h": 0.01
        },
        "limits": {
          "min": "10000000",
          "max": "1000000000000"
        }
      }
    ]
  }
}
```

### Statistics

#### Get Global Statistics

```http
GET /api/v1/stats
```

Returns global platform statistics.

**Response:**

```json
{
  "success": true,
  "data": {
    "totalVolume": "123456789000000",
    "totalOrders": 12345,
    "activeOrders": 45,
    "successRate": 98.5,
    "avgSwapTime": 180,
    "volume24h": "1234567890000",
    "orders24h": 234,
    "topPairs": [
      {
        "fromToken": "USDC",
        "toToken": "USDC",
        "fromChain": 1,
        "toChain": 137,
        "volume24h": "500000000000",
        "orders24h": 89
      }
    ],
    "chainStats": {
      "1": {
        "orders24h": 123,
        "volume24h": "600000000000"
      }
    }
  }
}
```

#### Get User Statistics

```http
GET /api/v1/stats/user/:address
```

Returns statistics for a specific user.

**Response:**

```json
{
  "success": true,
  "data": {
    "address": "0x742d35Cc6634C0532925a3b844Bc9e7595f5b123",
    "totalOrders": 45,
    "completedOrders": 43,
    "totalVolume": "12345678900",
    "avgOrderSize": "274348420",
    "favoriteRoutes": [
      {
        "fromChain": 1,
        "toChain": 137,
        "count": 23
      }
    ],
    "recentOrders": [
      {
        "orderId": "0x7f3e...",
        "status": "completed",
        "amount": "1000000000",
        "createdAt": 1706234567890
      }
    ]
  }
}
```

### Health

#### Health Check

```http
GET /api/v1/health
```

Returns service health status.

**Response:**

```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "version": "1.0.0",
    "uptime": 86400,
    "timestamp": 1706234567890
  }
}
```

#### Detailed Health Check

```http
GET /api/v1/health/detailed
```

Returns detailed health information.

**Response:**

```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "services": {
      "api": {
        "status": "up",
        "latency": 5
      },
      "database": {
        "status": "up",
        "latency": 10,
        "connections": 45
      },
      "redis": {
        "status": "up",
        "latency": 2,
        "memory": "256MB"
      },
      "chains": {
        "1": {
          "status": "up",
          "latency": 50,
          "blockLag": 2
        },
        "137": {
          "status": "up",
          "latency": 30,
          "blockLag": 1
        }
      }
    },
    "metrics": {
      "cpu": 45.2,
      "memory": 67.8,
      "goroutines": 234
    }
  }
}
```

## WebSocket API

### Connection

```javascript
const ws = new WebSocket('wss://api.bridgemenot.com/v1/ws');

ws.onopen = () => {
  // Authenticate
  ws.send(JSON.stringify({
    type: 'auth',
    apiKey: 'your-api-key'
  }));
};
```

### Subscriptions

#### Subscribe to Orders

```javascript
// Subscribe to all orders
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'orders',
  filters: {
    status: 'pending',
    chains: [1, 137]
  }
}));

// Order update event
{
  "type": "order_update",
  "data": {
    "orderId": "0x7f3e...",
    "status": "matched",
    "matchedWith": "0x8a4b...",
    "timestamp": 1706234567890
  }
}
```

#### Subscribe to Blocks

```javascript
// Subscribe to new blocks
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'blocks',
  chains: [1, 137]
}));

// New block event
{
  "type": "new_block",
  "data": {
    "chainId": 1,
    "number": 18900001,
    "hash": "0xabc...",
    "timestamp": 1706234567,
    "gasPrice": "50000000000"
  }
}
```

## Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Request validation failed |
| `UNAUTHORIZED` | Missing or invalid authentication |
| `FORBIDDEN` | Insufficient permissions |
| `NOT_FOUND` | Resource not found |
| `RATE_LIMITED` | Rate limit exceeded |
| `INSUFFICIENT_FUNDS` | Insufficient balance for operation |
| `ORDER_EXPIRED` | Order has expired |
| `ORDER_ALREADY_FILLED` | Order already filled |
| `CHAIN_UNAVAILABLE` | Chain temporarily unavailable |
| `INTERNAL_ERROR` | Internal server error |

## SDK Examples

### JavaScript/TypeScript

```typescript
import { BMNResolver } from '@bridgemenot/sdk';

const resolver = new BMNResolver({
  apiKey: 'your-api-key',
  network: 'mainnet'
});

// Create order
const order = await resolver.createOrder({
  fromChain: 1,
  toChain: 137,
  fromToken: '0xUSDC',
  toToken: '0xUSDC',
  amount: '1000000000'
});

// Get quote
const quote = await resolver.getQuote({
  fromChain: 1,
  toChain: 137,
  fromToken: '0xUSDC',
  toToken: '0xUSDC',
  amount: '1000000000'
});

// Subscribe to updates
resolver.on('orderUpdate', (update) => {
  console.log('Order updated:', update);
});
```

### Python

```python
from bmn_resolver import BMNResolver

resolver = BMNResolver(
    api_key='your-api-key',
    network='mainnet'
)

# Create order
order = resolver.create_order(
    from_chain=1,
    to_chain=137,
    from_token='0xUSDC',
    to_token='0xUSDC',
    amount='1000000000'
)

# Get statistics
stats = resolver.get_stats()
print(f"Total volume: {stats['totalVolume']}")
```

## Postman Collection

Download our Postman collection for easy API testing:
[BMN Resolver API Collection](https://www.postman.com/bridgemenot/bmn-resolver-api)

## Rate Limits by Tier

| Tier | Requests/Min | Requests/Day | WebSocket Connections |
|------|--------------|--------------|----------------------|
| Free | 100 | 10,000 | 1 |
| Basic | 500 | 100,000 | 5 |
| Pro | 2,000 | 1,000,000 | 20 |
| Enterprise | Custom | Custom | Custom |

## Changelog

### v1.0.0 (2024-01-29)
- Initial API release
- Core order management endpoints
- Chain and token support
- WebSocket subscriptions

### v1.1.0 (Planned)
- Lightning Network endpoints
- Advanced order types
- Batch operations
- GraphQL support