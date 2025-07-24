# Exchange Integration Guide

## Overview

This document provides a comprehensive guide for understanding the current exchange data fetching architecture and step-by-step instructions for integrating new exchanges into the arbitrage monitoring system.

## Current Architecture

### 1. Data Flow Architecture

```
API Request → DataService → ExchangeService → CCXT → Exchange APIs
     ↓              ↓             ↓
Response ← ArbitrageService ← CacheService ← Raw Data
```

### 2. Core Components

#### ExchangeService (`src/services/ExchangeService.ts`)
- **Purpose**: Manages exchange connections and data fetching
- **Key Responsibilities**:
  - Initialize CCXT exchange instances
  - Fetch ticker data from exchanges
  - Fetch funding rates for perpetual contracts
  - Handle caching and rate limiting
  - Perform data quality filtering

#### DataService (`src/services/DataService.ts`)
- **Purpose**: Orchestrates data collection and processing
- **Key Responsibilities**:
  - Coordinate data fetching from multiple exchanges
  - Manage background updates and caching
  - Provide unified API for data access

#### ArbitrageService (`src/services/ArbitrageService.ts`)
- **Purpose**: Calculate arbitrage opportunities
- **Key Responsibilities**:
  - Process ticker and funding rate data
  - Calculate price spreads between exchanges
  - Apply data quality filters
  - Generate arbitrage routes

### 3. Configuration System

#### Exchange Configuration (`src/config/exchanges.ts`)
- **EXCHANGE_CONFIGS**: Exchange-specific settings (timeouts, rate limits, options)
- **EXCHANGE_MARKET_SUPPORT**: Defines which market types each exchange supports
- **EXCHANGE_PERFORMANCE**: Optimal batch sizes and delays per exchange
- **EXCHANGE_FEATURES**: Feature flags (WebSocket support, bulk APIs, etc.)

## Current Exchange Integration Pattern

### 1. CCXT-Based Exchanges

Most exchanges use the CCXT library pattern:

```typescript
// Exchange initialization in ExchangeService.initializeExchanges()
const exchangeClass = (ccxt as any)[name];
this.exchanges[name] = new exchangeClass(config);
```

### 2. Data Fetching Flow

1. **Ticker Fetching**:
   ```typescript
   // ExchangeService.fetchAllTickers()
   await exchange.loadMarkets();
   const allTickers = await exchange.fetchTickers();
   // Apply filtering based on volume, quote assets, etc.
   ```

2. **Funding Rate Fetching**:
   ```typescript
   // ExchangeService.fetchFundingRates()
   // Try bulk fetch first
   if (exchange.has['fetchFundingRates']) {
     const allRates = await exchange.fetchFundingRates();
   } else {
     // Fallback to individual calls
     const fundingRate = await exchange.fetchFundingRate(symbol);
   }
   ```

3. **Data Quality Filtering**:
   - Volume thresholds (minimum $50K)
   - Quote asset filtering (USDT, USD, USDC)
   - Blacklisted symbols
   - Price validity checks
   - Bid-ask spread validation
   - Data freshness validation

### 3. Caching Strategy

- **Ticker Data**: 10-second TTL (frequent updates needed)
- **Funding Rates**: 10-minute TTL (stable data)
- **Processed Data**: 10-second TTL (matches ticker freshness)

## Step-by-Step Guide: Adding a New Exchange

### Step 1: Assess Exchange Compatibility

1. **Check CCXT Support**:
   - Visit [CCXT Supported Exchanges](https://github.com/ccxt/ccxt#supported-cryptocurrency-exchange-markets)
   - Verify if the exchange is already supported by CCXT
   - Note the exchange ID used by CCXT

2. **Identify Exchange Capabilities**:
   - Does it support spot trading?
   - Does it support perpetual futures?
   - Does it have WebSocket support?
   - Does it support bulk API calls?

3. **Review API Documentation**:
   - Rate limits
   - Authentication requirements
   - Available endpoints
   - Data formats

### Step 2: Add Exchange Configuration

1. **Update `EXCHANGE_MARKET_SUPPORT`** in `src/config/exchanges.ts`:
   ```typescript
   // Add to EXCHANGE_MARKET_SUPPORT
   newexchange: {
     supportsSpot: true,        // or false
     supportsPerp: true,        // or false
     marketTypes: ['spot', 'perp'], // or ['spot'] or ['perp']
   },
   ```

2. **Add Exchange Configuration**:
   ```typescript
   // Add to EXCHANGE_CONFIGS
   newexchange: {
     enableRateLimit: true,
     timeout: 30000,
     rateLimit: 100,  // requests per minute
     options: {
       defaultType: 'swap',  // or 'spot' for spot-only
       // Add exchange-specific options here
     },
     capabilities: EXCHANGE_MARKET_SUPPORT.newexchange,
   },
   ```

3. **Add Performance Settings**:
   ```typescript
   // Update EXCHANGE_PERFORMANCE
   batchSizes: {
     // ... existing exchanges
     newexchange: 20,  // Conservative starting point
   },
   delays: {
     // ... existing exchanges
     newexchange: 300,  // 300ms delay between batches
   },
   ```

4. **Update Feature Flags**:
   ```typescript
   // Update EXCHANGE_FEATURES as needed
   supportsWebSocket: ['binance', 'okx', ..., 'newexchange'],
   supportsBulkFundingRates: ['binance', 'okx', ..., 'newexchange'],
   ```

### Step 3: Handle Special Cases

#### For Non-CCXT Exchanges (like Reya)

1. **Create Custom Service**:
   ```typescript
   // src/services/ReyaExchangeService.ts
   export class ReyaExchangeService {
     private ws: WebSocket;
     private subscriptions: Map<string, any> = new Map();
     
     constructor(private config: ReyaConfig) {
       this.initializeWebSocket();
     }
     
     private initializeWebSocket() {
       this.ws = new WebSocket('wss://websocket.reya.xyz/');
       // Handle connection, subscriptions, etc.
     }
     
     async fetchTickers(): Promise<TickerData> {
       // Custom implementation
     }
     
     async fetchFundingRates(): Promise<FundingRateData> {
       // Custom implementation
     }
   }
   ```

2. **Integrate with ExchangeService**:
   ```typescript
   // In ExchangeService.initializeExchanges()
   if (name === 'reya') {
     this.exchanges[name] = new ReyaExchangeService(config);
     return;
   }
   ```

#### For Exchanges Requiring Authentication

1. **Add Environment Variables**:
   ```bash
   # .env
   NEWEXCHANGE_API_KEY=your_api_key
   NEWEXCHANGE_SECRET=your_secret
   NEWEXCHANGE_PASSPHRASE=your_passphrase  # if required
   ```

2. **Update Configuration**:
   ```typescript
   // In getExchangeConfig()
   if (exchangeName === 'newexchange') {
     return {
       ...baseConfig,
       apiKey: env.NEWEXCHANGE_API_KEY,
       secret: env.NEWEXCHANGE_SECRET,
       password: env.NEWEXCHANGE_PASSPHRASE,
     };
   }
   ```

### Step 4: Test Integration

1. **Unit Tests**:
   ```typescript
   // tests/services/ExchangeService.test.ts
   describe('NewExchange Integration', () => {
     it('should initialize newexchange', () => {
       // Test exchange initialization
     });
     
     it('should fetch tickers from newexchange', async () => {
       // Test ticker fetching
     });
     
     it('should fetch funding rates from newexchange', async () => {
       // Test funding rate fetching
     });
   });
   ```

2. **Integration Tests**:
   ```typescript
   // Test with real API calls (use testnet if available)
   const exchangeService = new ExchangeService(filterCriteria);
   const tickers = await exchangeService.fetchAllTickers('newexchange');
   console.log('Fetched tickers:', Object.keys(tickers).length);
   ```

### Step 5: Optimize Performance

1. **Monitor Rate Limits**:
   - Start with conservative settings
   - Monitor API response times
   - Adjust batch sizes and delays based on performance

2. **Implement Exchange-Specific Optimizations**:
   ```typescript
   // In ExchangeService.fetchAllTickers()
   if (exchangeName === 'newexchange') {
     // Exchange-specific optimizations
     // e.g., use different market loading strategy
   }
   ```

3. **Add Monitoring**:
   ```typescript
   // Add performance logging
   console.log(`✅ ${exchangeName}: ${filteredCount}/${totalCount} tickers in ${elapsed}ms`);
   ```

### Step 6: Update Documentation

1. **Update `docs/exchanges.md`**:
   - Add exchange to supported list
   - Document any special requirements
   - Note market type support

2. **Update API Documentation**:
   - Add exchange to API responses
   - Update example responses

## WebSocket Integration Pattern (for Real-time Data)

### For Exchanges Supporting WebSocket

1. **Create WebSocket Service**:
   ```typescript
   // src/services/WebSocketService.ts
   export class WebSocketService {
     private connections: Map<string, WebSocket> = new Map();
     
     async subscribeToTickers(exchange: string, symbols: string[]) {
       // Implementation for real-time ticker updates
     }
     
     async subscribeToFundingRates(exchange: string, symbols: string[]) {
       // Implementation for real-time funding rate updates
     }
   }
   ```

2. **Integrate with DataService**:
   ```typescript
   // Enable real-time updates
   private webSocketService = new WebSocketService();
   
   async enableRealTimeUpdates() {
     // Subscribe to real-time data streams
   }
   ```

## Best Practices

### 1. Error Handling
- Always wrap API calls in try-catch blocks
- Implement graceful degradation
- Log errors with context
- Return empty data rather than throwing errors

### 2. Rate Limiting
- Respect exchange rate limits
- Implement exponential backoff
- Use batch operations when available
- Monitor API usage

### 3. Data Quality
- Validate data before processing
- Filter out stale or invalid data
- Implement sanity checks
- Monitor data quality metrics

### 4. Caching
- Use appropriate TTL values
- Implement cache warming
- Handle cache misses gracefully
- Monitor cache hit rates

### 5. Monitoring
- Log performance metrics
- Monitor API response times
- Track error rates
- Set up alerts for failures

## Common Issues and Solutions

### 1. Rate Limiting
**Problem**: Exchange returns 429 (Too Many Requests)
**Solution**: 
- Increase delays between requests
- Reduce batch sizes
- Implement exponential backoff

### 2. Authentication Errors
**Problem**: 401/403 errors
**Solution**:
- Verify API credentials
- Check IP whitelist
- Ensure correct permissions

### 3. Data Quality Issues
**Problem**: Invalid or stale data
**Solution**:
- Implement data validation
- Add timestamp checks
- Filter out suspicious data

### 4. WebSocket Connection Issues
**Problem**: Connection drops or fails
**Solution**:
- Implement reconnection logic
- Add heartbeat/ping-pong
- Handle connection state properly

## Testing Checklist

- [ ] Exchange initializes successfully
- [ ] Ticker data fetching works
- [ ] Funding rate fetching works (for perp exchanges)
- [ ] Data filtering applies correctly
- [ ] Caching works as expected
- [ ] Rate limiting is respected
- [ ] Error handling works properly
- [ ] Performance is acceptable
- [ ] Integration tests pass
- [ ] Documentation is updated

## Conclusion

This guide provides a comprehensive framework for integrating new exchanges into the arbitrage monitoring system. The modular architecture allows for both CCXT-based integrations and custom implementations for exchanges with unique requirements.

For questions or issues during integration, refer to the existing exchange implementations as examples and ensure thorough testing before deployment.