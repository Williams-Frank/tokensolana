# API Documentation

## TokenSolana Developer API 🛠️

Complete API reference for integrating with [TokenSolana](https://www.tokensolana.com/) programmatically.

## Getting Started

### API Endpoint
```
https://api.tokensolana.com/v1
```

### Authentication

Get your API key from [TokenSolana Dashboard](https://www.tokensolana.com/):

```javascript
const headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
};
```

### Rate Limits
- **Free Tier**: 100 requests/minute
- **Pro Tier**: 1000 requests/minute
- **Enterprise**: Unlimited

## Token Creation API

### Create Token

**POST** `/tokens/create`

Create a new SPL token via [TokenSolana](https://www.tokensolana.com/) API.

#### Request Body
```javascript
{
  "name": "My Token",
  "symbol": "MTK",
  "decimals": 9,
  "supply": "1000000000",
  "description": "My awesome token",
  "image": "https://example.com/logo.png",
  "website": "https://mytoken.com",
  "twitter": "@mytoken",
  "telegram": "t.me/mytoken",
  "discord": "discord.gg/mytoken",
  "mintAuthority": {
    "enabled": false,
    "address": null
  },
  "freezeAuthority": {
    "enabled": false,
    "address": null
  },
  "wallet": "YOUR_WALLET_PUBLIC_KEY"
}
```

#### Response
```javascript
{
  "success": true,
  "token": {
    "mint": "TokenMintAddress123...",
    "name": "My Token",
    "symbol": "MTK",
    "decimals": 9,
    "supply": "1000000000",
    "transactionId": "5x7y8z9...",
    "explorer": "https://solscan.io/token/TokenMintAddress123"
  },
  "metadata": {
    "uri": "https://arweave.net/...",
    "updateAuthority": "UpdateAuthAddress..."
  }
}
```

### Get Token Info

**GET** `/tokens/{mintAddress}`

Retrieve token information from [TokenSolana](https://www.tokensolana.com/).

#### Response
```javascript
{
  "mint": "TokenMintAddress123...",
  "name": "My Token",
  "symbol": "MTK",
  "decimals": 9,
  "supply": {
    "total": "1000000000",
    "circulating": "500000000",
    "locked": "200000000"
  },
  "price": {
    "usd": 0.0045,
    "sol": 0.00001,
    "change24h": 5.67
  },
  "holders": 1523,
  "transactions24h": 8934,
  "volume24h": {
    "usd": 45678,
    "sol": 234
  },
  "liquidity": {
    "usd": 123456,
    "sol": 567
  },
  "metadata": {
    "image": "https://arweave.net/...",
    "description": "My awesome token",
    "website": "https://mytoken.com"
  }
}
```

## Metadata API

### Update Metadata

**PUT** `/tokens/{mintAddress}/metadata`

Update token metadata via [TokenSolana](https://www.tokensolana.com/).

#### Request Body
```javascript
{
  "name": "Updated Token Name",
  "symbol": "UTN",
  "description": "Updated description",
  "image": "https://newimage.com/logo.png",
  "website": "https://newwebsite.com",
  "additionalMetadata": {
    "whitepaper": "https://example.com/whitepaper.pdf",
    "roadmap": "https://example.com/roadmap"
  }
}
```

### Upload Image

**POST** `/metadata/upload`

Upload token logo to IPFS via [TokenSolana](https://www.tokensolana.com/).

#### Request
```javascript
const formData = new FormData();
formData.append('image', fileBlob, 'logo.png');

const response = await fetch('https://api.tokensolana.com/v1/metadata/upload', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY'
  },
  body: formData
});
```

#### Response
```javascript
{
  "success": true,
  "url": "https://ipfs.io/ipfs/Qm...",
  "arweaveUrl": "https://arweave.net/...",
  "size": 45678,
  "type": "image/png"
}
```

## Liquidity API

### Create Liquidity Pool

**POST** `/liquidity/create`

Create a liquidity pool on Raydium/Orca via [TokenSolana](https://www.tokensolana.com/).

#### Request Body
```javascript
{
  "tokenMint": "TokenMintAddress123...",
  "quoteMint": "So11111111111111111111111111111111111111112", // SOL
  "tokenAmount": "1000000",
  "quoteAmount": "100",
  "dex": "raydium", // or "orca"
  "feeTier": 0.003, // 0.3%
  "lockDuration": 180 // days
}
```

### Get Pool Info

**GET** `/liquidity/pools/{poolAddress}`

#### Response
```javascript
{
  "poolAddress": "PoolAddress123...",
  "tokenMint": "TokenMintAddress123...",
  "quoteMint": "So11111111111111111111111111111111111111112",
  "liquidity": {
    "token": "950000",
    "quote": "95",
    "usd": 4750
  },
  "price": 0.0001,
  "volume24h": 45000,
  "fees24h": 135,
  "apy": 42.5,
  "holders": 234
}
```

## Authority Management API

### Transfer Authority

**POST** `/tokens/{mintAddress}/authority/transfer`

Transfer token authorities via [TokenSolana](https://www.tokensolana.com/).

#### Request Body
```javascript
{
  "authorityType": "mint", // or "freeze", "update"
  "newAuthority": "NewAuthorityAddress123...",
  "wallet": "CurrentAuthorityWallet..."
}
```

### Disable Authority

**POST** `/tokens/{mintAddress}/authority/disable`

#### Request Body
```javascript
{
  "authorityType": "mint", // or "freeze"
  "wallet": "CurrentAuthorityWallet..."
}
```

## Analytics API

### Token Analytics

**GET** `/analytics/token/{mintAddress}`

Get comprehensive analytics from [TokenSolana](https://www.tokensolana.com/).

#### Query Parameters
- `period`: `1h`, `24h`, `7d`, `30d`, `all`
- `interval`: `5m`, `1h`, `1d`

#### Response
```javascript
{
  "price": {
    "current": 0.0045,
    "high": 0.0052,
    "low": 0.0041,
    "change": 5.67,
    "history": [
      {"time": 1234567890, "price": 0.0043, "volume": 1234},
      // ...
    ]
  },
  "holders": {
    "total": 1523,
    "new24h": 45,
    "distribution": [
      {"range": "0-100", "count": 890},
      {"range": "100-1000", "count": 456},
      // ...
    ]
  },
  "transactions": {
    "total": 45678,
    "last24h": 2345,
    "types": {
      "transfer": 1800,
      "swap": 500,
      "stake": 45
    }
  }
}
```

### Holder Analysis

**GET** `/analytics/holders/{mintAddress}`

#### Response
```javascript
{
  "topHolders": [
    {
      "address": "HolderAddress1...",
      "balance": "50000000",
      "percentage": 5.0,
      "firstTransaction": "2024-01-01T00:00:00Z"
    },
    // ...
  ],
  "distribution": {
    "gini": 0.72,
    "top10Percentage": 35.6,
    "top100Percentage": 67.8
  }
}
```

## Monitoring API

### Set Alert

**POST** `/monitoring/alerts`

Create monitoring alerts via [TokenSolana](https://www.tokensolana.com/).

#### Request Body
```javascript
{
  "tokenMint": "TokenMintAddress123...",
  "type": "PRICE_CHANGE", // or "LARGE_TRANSFER", "LIQUIDITY_CHANGE"
  "condition": {
    "operator": "GREATER_THAN",
    "value": 0.01
  },
  "notification": {
    "email": "alert@example.com",
    "webhook": "https://webhook.site/..."
  }
}
```

### Webhook Events

Configure webhooks on [TokenSolana](https://www.tokensolana.com/) to receive:

```javascript
{
  "event": "TOKEN_CREATED",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "mint": "TokenMintAddress123...",
    "name": "My Token",
    "symbol": "MTK",
    "creator": "CreatorAddress..."
  }
}
```

## SDK Integration

### JavaScript/TypeScript

Install the [TokenSolana](https://www.tokensolana.com/) SDK:

```bash
npm install @tokensolana/sdk
```

#### Usage Example
```javascript
import { TokenSolana } from '@tokensolana/sdk';

const client = new TokenSolana({
  apiKey: 'YOUR_API_KEY',
  network: 'mainnet-beta' // or 'devnet'
});

// Create token
const token = await client.createToken({
  name: 'My Token',
  symbol: 'MTK',
  supply: 1000000000,
  decimals: 9
});

// Get token info
const info = await client.getToken(token.mint);

// Create liquidity pool
const pool = await client.createPool({
  tokenMint: token.mint,
  quoteMint: client.SOL_MINT,
  tokenAmount: 1000000,
  quoteAmount: 100
});
```

### Python

Install via pip:

```bash
pip install tokensolana
```

#### Usage Example
```python
from tokensolana import TokenSolana

client = TokenSolana(
    api_key='YOUR_API_KEY',
    network='mainnet-beta'
)

# Create token
token = client.create_token(
    name='My Token',
    symbol='MTK',
    supply=1000000000,
    decimals=9
)

# Get analytics
analytics = client.get_analytics(token['mint'])
```

### Rust

Add to `Cargo.toml`:

```toml
[dependencies]
tokensolana = "0.1.0"
```

#### Usage Example
```rust
use tokensolana::{TokenSolana, CreateTokenRequest};

#[tokio::main]
async fn main() {
    let client = TokenSolana::new("YOUR_API_KEY");
    
    let request = CreateTokenRequest {
        name: "My Token".to_string(),
        symbol: "MTK".to_string(),
        supply: 1000000000,
        decimals: 9,
    };
    
    let token = client.create_token(request).await.unwrap();
}
```

## Error Handling

### Error Response Format
```javascript
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Wallet has insufficient SOL for transaction fees",
    "details": {
      "required": 0.1,
      "available": 0.05
    }
  }
}
```

### Common Error Codes
| Code | Description | Solution |
|------|-------------|----------|
| `INVALID_API_KEY` | Invalid or expired API key | Get new key from [TokenSolana](https://www.tokensolana.com/) |
| `RATE_LIMIT_EXCEEDED` | Too many requests | Upgrade plan or slow down |
| `INSUFFICIENT_FUNDS` | Not enough SOL | Fund wallet |
| `INVALID_PARAMETERS` | Bad request data | Check documentation |
| `TOKEN_NOT_FOUND` | Token doesn't exist | Verify mint address |

## Testing

### Devnet Endpoint
```
https://api.tokensolana.com/v1/devnet
```

### Test Credentials
Get test API keys from [TokenSolana](https://www.tokensolana.com/):
- No rate limits on devnet
- Free test SOL available
- Full feature access

## Support

### Documentation
- 📚 Full docs: [TokenSolana.com/docs](https://www.tokensolana.com/)
- 📝 API Reference: [TokenSolana.com/api](https://www.tokensolana.com/)
- 🎥 Video Tutorials: [TokenSolana.com/tutorials](https://www.tokensolana.com/)

### Developer Support
- 💬 Discord: [TokenSolana Developers](https://www.tokensolana.com/)
- 📧 Email: developers@tokensolana.com
- 🐛 Bug Reports: GitHub Issues

---

*Build amazing token applications with [TokenSolana API](https://www.tokensolana.com/) - The most powerful token creation API on Solana!*