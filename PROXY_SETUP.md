# Proxy Setup Guide

## Overview

This guide explains how to configure proxy settings for the ArbradarBackend to enable CCXT to fetch data through a proxy server.

## Configuration

### Docker Compose Setup

1. Open `docker-compose.yml`
2. Uncomment the proxy environment variables in the backend service:

```yaml
services:
  backend:
    environment:
      # ... other environment variables ...
      # Proxy configuration for CCXT (uncomment if needed)
      - HTTP_PROXY=http://127.0.0.1:7890
      - HTTPS_PROXY=http://127.0.0.1:7890
      - NO_PROXY=localhost,127.0.0.1
```

### Dockerfile Configuration

The Dockerfile already includes proxy environment variable support. If you need to set proxy at build time, uncomment the lines in the Dockerfile:

```dockerfile
# Proxy configuration for CCXT (optional)
# Set these environment variables if you need to use a proxy
ENV HTTP_PROXY=http://127.0.0.1:7890
ENV HTTPS_PROXY=http://127.0.0.1:7890
ENV NO_PROXY=localhost,127.0.0.1
```

### Local Development

For local development without Docker, set the environment variables in your shell:

```bash
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
export NO_PROXY=localhost,127.0.0.1
```

## Proxy Server Requirements

- The proxy server should support HTTP/HTTPS traffic
- Default configuration assumes proxy is running on `127.0.0.1:7890`
- Adjust the proxy URL according to your setup

## Verification

1. Start your proxy server on the configured port
2. Enable proxy configuration in docker-compose.yml
3. Restart the backend service:
   ```bash
   docker-compose restart backend
   ```
4. Check the logs to ensure CCXT can connect through the proxy:
   ```bash
   docker-compose logs -f backend
   ```

## Troubleshooting

- Ensure your proxy server is running and accessible
- Check firewall settings if connection fails
- Verify proxy URL format is correct
- Check backend logs for proxy-related errors

## Frontend Updates

The frontend has been updated to include Reya exchange in the filter panel:
- Added 'Reya' to the exchanges list in FilterPanel.tsx
- Updated default selected exchanges to include Reya
- No additional configuration needed for frontend proxy support