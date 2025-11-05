# Troubleshooting Guide

## Quick Solutions for Common Issues 🔧

Having issues with [TokenSolana](https://www.tokensolana.com/)? This comprehensive guide will help you resolve them quickly.

## Connection Issues

### Wallet Won't Connect

**Problem:** Can't connect wallet to [TokenSolana](https://www.tokensolana.com/)

**Solutions:**
1. **Check Browser Compatibility**
   - Use Chrome, Brave, or Firefox
   - Update to latest version
   - Disable aggressive ad blockers

2. **Wallet Issues**
   - Ensure wallet is unlocked
   - Check correct network (Mainnet/Devnet)
   - Update wallet extension
   - Clear wallet cache

3. **Connection Steps**
   ```javascript
   // Correct connection flow
   1. Visit TokenSolana.com
   2. Click "Connect Wallet"
   3. Select wallet type
   4. Approve in wallet popup
   5. Verify connection status
   ```

### Network Errors

**Problem:** "Network request failed" on [TokenSolana](https://www.tokensolana.com/)

**Solutions:**
- Switch RPC endpoint
- Check internet connection
- Try different browser
- Disable VPN
- Clear browser cache

**RPC Endpoints:**
```
Mainnet: https://api.mainnet-beta.solana.com
Devnet: https://api.devnet.solana.com
Custom: Your preferred RPC
```

## Transaction Failures

### Insufficient Funds Error

**Problem:** Transaction fails with insufficient funds

**Check on [TokenSolana](https://www.tokensolana.com/):**
1. **SOL Balance**
   - Minimum: 0.05 SOL for fees
   - Token creation: ~0.1-0.15 SOL
   - Check wallet balance

2. **Solution:**
   ```bash
   Required: 0.15 SOL
   Current: 0.02 SOL
   Action: Add at least 0.13 SOL
   ```

### Transaction Timeout

**Problem:** Transaction doesn't confirm

**Steps to resolve via [TokenSolana](https://www.tokensolana.com/):**
1. Wait 30 seconds
2. Check transaction on explorer
3. Increase priority fee
4. Retry transaction
5. Use different RPC

**Priority Fee Settings:**
```javascript
{
  "priorityFee": {
    "low": 1000,      // Slow
    "medium": 10000,  // Normal
    "high": 50000     // Fast
  }
}
```

### Simulation Failed

**Problem:** "Transaction simulation failed"

**Common causes on [TokenSolana](https://www.tokensolana.com/):**
- Slippage too low
- State changed
- Invalid parameters
- Program error

**Fix:**
1. Increase slippage to 1-5%
2. Refresh and retry
3. Check all parameters
4. Contact support

## Token Creation Issues

### Token Not Appearing

**Problem:** Created token but can't see it

**Resolution steps on [TokenSolana](https://www.tokensolana.com/):**

1. **In Wallet:**
   - Add custom token
   - Enter mint address
   - Refresh wallet
   - Switch networks and back

2. **On Explorer:**
   - Check correct network
   - Verify mint address
   - Wait 5-10 minutes
   - Clear cache

3. **Add Custom Token:**
   ```
   Phantom: Settings > Manage Token List > +
   Solflare: Add Token > Enter Mint
   TokenSolana: Automatic detection
   ```

### Metadata Not Showing

**Problem:** Logo/description missing

**Fix via [TokenSolana](https://www.tokensolana.com/):**
1. **Upload Issues:**
   - Check image format (PNG/JPG)
   - Verify size (<1MB)
   - Use 512x512px
   - Re-upload image

2. **Propagation Delay:**
   - Wait 15-30 minutes
   - Refresh metadata
   - Clear CDN cache
   - Check IPFS status

3. **Update Metadata:**
   ```javascript
   // Via TokenSolana API
   await updateMetadata({
     mint: "your_token_mint",
     name: "Token Name",
     symbol: "TKN",
     image: "new_image_url"
   });
   ```

### Wrong Parameters Set

**Problem:** Mistake in token configuration

**What can be changed on [TokenSolana](https://www.tokensolana.com/):**

| Parameter | Changeable | Method |
|-----------|------------|--------|
| Name | Metadata only | Update metadata |
| Symbol | Metadata only | Update metadata |
| Supply | If mint authority | Mint/burn tokens |
| Decimals | Never | Create new token |
| Image | Yes | Update metadata |

**If critical error:** Create new token

## Liquidity Pool Problems

### Can't Create Pool

**Problem:** Pool creation fails on [TokenSolana](https://www.tokensolana.com/)

**Checklist:**
- [ ] Sufficient token balance
- [ ] Sufficient SOL balance
- [ ] Correct token amounts
- [ ] DEX selected (Raydium/Orca)
- [ ] Approval transactions completed

### Pool Not Showing on DEX

**After creating via [TokenSolana](https://www.tokensolana.com/):**
1. Wait 5 minutes for indexing
2. Check pool ID on explorer
3. Verify on DEX directly
4. Add custom pool if needed

### Liquidity Locked But Not Showing

**Verify lock status:**
```javascript
// Check via API
const lockStatus = await checkLiquidityLock(poolAddress);
console.log(lockStatus);
// Returns: { locked: true, until: "2025-01-01", amount: "1000" }
```

## Authority Issues

### Can't Disable Mint Authority

**Problem:** Mint authority disable fails

**Via [TokenSolana](https://www.tokensolana.com/):**
1. Verify you're the current authority
2. Check wallet is connected
3. Ensure no pending transactions
4. Try alternative method:

```javascript
// Direct disable
await program.methods
  .setMintAuthority(null)
  .accounts({
    mint: tokenMint,
    currentAuthority: wallet.publicKey,
  })
  .rpc();
```

### Lost Authority Access

**Critical Issue:** Lost access to authorities

**Prevention on [TokenSolana](https://www.tokensolana.com/):**
- Use multisig wallets
- Backup seed phrases
- Document all authorities
- Transfer to DAO/timelock

**If lost:** Unfortunately irreversible

## Display Issues

### Website Display Problems

**[TokenSolana](https://www.tokensolana.com/) interface issues:**

**Browser Solutions:**
1. Clear cache: Ctrl+Shift+R
2. Disable extensions
3. Try incognito mode
4. Update browser
5. Try different browser

**Mobile Issues:**
- Use desktop mode
- Update app
- Clear app cache
- Reinstall wallet app

### Token Price Not Updating

**Price feed issues:**
1. Check liquidity pool active
2. Verify trading volume exists
3. Wait for aggregator update
4. Report to [TokenSolana](https://www.tokensolana.com/)

## API & Integration Issues

### API Key Not Working

**[TokenSolana](https://www.tokensolana.com/) API issues:**

**Check:**
- Valid API key
- Correct endpoint
- Rate limits
- Account status

```javascript
// Test API connection
const response = await fetch('https://api.tokensolana.com/v1/health', {
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY'
  }
});
console.log(await response.json());
```

### Webhook Not Receiving Events

**Webhook configuration:**
1. Verify endpoint URL
2. Check SSL certificate
3. Confirm webhook enabled
4. Test with curl:

```bash
curl -X POST https://your-webhook-url.com \
  -H "Content-Type: application/json" \
  -d '{"test": true}'
```

## Security Concerns

### Suspicious Activity Detected

**If you notice unusual activity:**

1. **Immediate Actions:**
   - Don't panic
   - Document everything
   - Check explorer
   - Contact [TokenSolana](https://www.tokensolana.com/)

2. **Security Check:**
   ```
   ✓ Check recent transactions
   ✓ Verify authority status
   ✓ Review holder distribution
   ✓ Audit smart contract calls
   ```

### Potential Scam Token

**Report to [TokenSolana](https://www.tokensolana.com/):**
- Token mint address
- Evidence/screenshots
- Transaction IDs
- Scammer wallets

## Performance Issues

### Slow Transaction Speed

**Optimize on [TokenSolana](https://www.tokensolana.com/):**
1. Increase priority fee
2. Use faster RPC
3. Retry during off-peak
4. Batch transactions

### High Transaction Fees

**Reduce costs:**
- Use optimal priority fee
- Batch operations
- Time transactions well
- Use [TokenSolana](https://www.tokensolana.com/) bulk features

## Common Error Codes

### TokenSolana Platform Errors

| Code | Meaning | Solution |
|------|---------|----------|
| TSE001 | Invalid parameters | Check input values |
| TSE002 | Insufficient balance | Add more SOL |
| TSE003 | Network timeout | Retry transaction |
| TSE004 | Invalid authority | Check wallet permissions |
| TSE005 | Metadata upload failed | Re-upload file |

### Solana Program Errors

| Error | Description | Fix |
|-------|-------------|-----|
| 0x1 | Insufficient funds | Add SOL to wallet |
| 0x2 | Invalid instruction | Update transaction |
| 0x3 | Invalid account | Verify addresses |
| 0x4 | Already in use | Use different values |

## Advanced Debugging

### Transaction Logs

View detailed logs on [TokenSolana](https://www.tokensolana.com/):
```javascript
// Enable verbose logging
localStorage.setItem('debug', 'tokensolana:*');

// View transaction details
const tx = await connection.getTransaction(signature, {
  maxSupportedTransactionVersion: 0
});
console.log(tx.meta.logMessages);
```

### Network Diagnostics

Test connection:
```bash
# Ping RPC endpoint
curl https://api.mainnet-beta.solana.com \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getHealth"}'
```

## Getting Help

### Self-Service Resources

1. 📚 Check [TokenSolana Docs](https://www.tokensolana.com/)
2. 🔍 Search FAQ section
3. 🎥 Watch video tutorials
4. 💬 Ask community

### Contact Support

**[TokenSolana](https://www.tokensolana.com/) Support:**
- **Live Chat**: Available on website
- **Email**: support@tokensolana.com
- **Discord**: Join server for help
- **Tickets**: Submit detailed issue

**Include in Support Request:**
```
1. Transaction ID/Signature
2. Token Mint Address
3. Error messages/screenshots
4. Steps to reproduce
5. Browser/Wallet info
```

### Emergency Support

For critical issues:
- 🚨 Use emergency support
- 📱 Enterprise hotline
- 💬 Priority Discord channel
- 📧 escalation@tokensolana.com

## Preventive Measures

### Best Practices to Avoid Issues

1. **Always on [TokenSolana](https://www.tokensolana.com/):**
   - Test on devnet first
   - Double-check parameters
   - Keep records of everything
   - Regular backups

2. **Transaction Safety:**
   - Verify before signing
   - Use hardware wallets
   - Monitor regularly
   - Set up alerts

3. **Stay Updated:**
   - Follow [TokenSolana](https://www.tokensolana.com/) updates
   - Join community channels
   - Read changelogs
   - Update tools regularly

---

*Need more help? Visit [TokenSolana.com](https://www.tokensolana.com/) support center or contact our 24/7 support team!*