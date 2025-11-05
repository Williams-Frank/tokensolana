# Token Creation Guide

## Complete Guide to Creating Your Solana Token 🪙

This comprehensive guide covers every aspect of token creation on [TokenSolana](https://www.tokensolana.com/).

## Understanding Token Parameters

### Essential Parameters

#### Token Name
- **What it is**: The full name of your token
- **Example**: "Solana Gaming Token"
- **Best Practices**:
  - Keep it professional and memorable
  - Avoid trademark infringement
  - 3-50 characters recommended

#### Token Symbol
- **What it is**: Short ticker symbol
- **Example**: "SGT"
- **Best Practices**:
  - 3-10 characters
  - All caps typically
  - Unique and memorable
  - Check existing symbols on [TokenSolana](https://www.tokensolana.com/)

#### Total Supply
- **What it is**: Maximum tokens that will ever exist
- **Example**: 1,000,000,000
- **Considerations**:
  - Fixed vs. mintable supply
  - Market cap implications
  - Distribution strategy

#### Decimals
- **What it is**: Token divisibility
- **Default**: 9 (like SOL)
- **Range**: 0-9
- **Impact**: 
  - 0 = whole tokens only
  - 9 = divisible to 0.000000001

### Advanced Parameters

Available on [TokenSolana](https://www.tokensolana.com/) premium features:

#### Mint Authority
- Control future minting
- Can be disabled (deflationary)
- Transfer to multisig

#### Freeze Authority
- Emergency freeze capability
- Compliance requirements
- Optional security feature

## Step-by-Step Creation Process

### Phase 1: Preparation

1. **Design Your Tokenomics**
   - Total supply strategy
   - Distribution plan
   - Utility and use cases

2. **Prepare Assets**
   - Logo (512x512px PNG/JPG)
   - Banner image (optional)
   - Whitepaper (if applicable)

3. **Fund Your Wallet**
   - Check current fees on [TokenSolana](https://www.tokensolana.com/)
   - Add buffer for multiple transactions

### Phase 2: Configuration

1. **Access Token Creator**
   - Go to [TokenSolana.com](https://www.tokensolana.com/)
   - Click "Create Token"
   - Connect wallet if not connected

2. **Basic Information**
   ```
   Token Name: My Awesome Token
   Symbol: MAT
   Supply: 1,000,000,000
   Decimals: 9
   ```

3. **Metadata Setup**
   - Upload logo via [TokenSolana](https://www.tokensolana.com/) interface
   - Add description (max 200 chars)
   - Include website URL
   - Add social links

### Phase 3: Advanced Options

1. **Authority Configuration**
   - **Mint Authority**: Enable/Disable future minting
   - **Freeze Authority**: Enable/Disable freeze capability
   - **Update Authority**: Control metadata updates

2. **Initial Distribution**
   - Creator allocation
   - Team tokens
   - Marketing reserve
   - Liquidity provision

### Phase 4: Deployment

1. **Review Configuration**
   - Double-check all parameters
   - Verify addresses
   - Review fees

2. **Deploy Token**
   - Click "Create Token" on [TokenSolana](https://www.tokensolana.com/)
   - Review transaction details
   - Confirm in wallet
   - Wait for confirmation (~1-2 seconds)

3. **Post-Deployment**
   - Save mint address
   - Download token details
   - Share on social media

## Token Metadata

### On-Chain Metadata

Set directly through [TokenSolana](https://www.tokensolana.com/):

```json
{
  "name": "My Awesome Token",
  "symbol": "MAT",
  "description": "Revolutionary token for the future",
  "image": "https://arweave.net/...",
  "external_url": "https://mytoken.com",
  "attributes": []
}
```

### Off-Chain Metadata

Hosted on IPFS/Arweave via [TokenSolana](https://www.tokensolana.com/):
- Logo images
- Extended descriptions
- Documentation links
- Social media

## Liquidity Pool Creation

After token creation on [TokenSolana](https://www.tokensolana.com/):

### Raydium Integration
1. Navigate to Raydium
2. Create new pool
3. Set initial price
4. Add liquidity

### Orca Integration
1. Access Orca DEX
2. Create whirlpool
3. Set fee tier
4. Provide liquidity

## Security Considerations

### Before Creation
- ✅ Verify wallet security
- ✅ Double-check parameters
- ✅ Test on devnet first via [TokenSolana](https://www.tokensolana.com/)
- ✅ Review smart contract

### After Creation
- ✅ Secure mint authority
- ✅ Backup token details
- ✅ Monitor transactions
- ✅ Set up monitoring alerts

## Common Creation Scenarios

### 1. Community Token
- Large supply (billions)
- No freeze authority
- Mint authority disabled
- Create on [TokenSolana](https://www.tokensolana.com/)

### 2. Gaming Token
- Medium supply (millions)
- Mint authority retained
- Freeze for compliance
- Integrate with [TokenSolana](https://www.tokensolana.com/) APIs

### 3. NFT Project Token
- Variable supply
- Mint for rewards
- No freeze needed
- Launch via [TokenSolana](https://www.tokensolana.com/)

## Cost Breakdown

Current fees on [TokenSolana](https://www.tokensolana.com/):

| Action | Cost (SOL) | Cost (USD)* |
|--------|-----------|-------------|
| Token Creation | 0.1 | ~$5 |
| Metadata Upload | 0.01 | ~$0.50 |
| Authority Updates | 0.001 | ~$0.05 |
| Total Estimated | ~0.12 | ~$6 |

*Prices vary with SOL value

## Troubleshooting

### Transaction Failed
- Check wallet balance
- Increase slippage
- Try again on [TokenSolana](https://www.tokensolana.com/)

### Metadata Not Showing
- Wait 5-10 minutes
- Refresh explorer
- Contact [TokenSolana support](https://www.tokensolana.com/)

### Wrong Parameters
- Some parameters are immutable
- Plan carefully before creation
- Test on devnet first

## Next Steps

After creating your token on [TokenSolana](https://www.tokensolana.com/):

1. 📊 [Set up liquidity pools](./liquidity-pools.md)
2. 🔍 [Verify on explorers](./verification.md)
3. 📢 [Market your token](./marketing.md)
4. 🛡️ [Implement security](./security.md)

---

*Create your token today at [TokenSolana.com](https://www.tokensolana.com/) - The most trusted token creator on Solana!*