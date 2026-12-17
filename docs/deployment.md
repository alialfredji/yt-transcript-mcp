# Remote deployment

Deploy this MCP server to the cloud for remote access (e.g., from Claude mobile app).

## Deploy to Render (Free Tier)

1. Fork this repository on GitHub
2. Sign up for [Render](https://render.com)
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Render will automatically detect the `render.yaml` configuration
6. **IMPORTANT**: Add environment variable:
   - Key: `TRANSCRIPT_METHOD`
   - Value: `youtubei`
   - _(This forces the use of youtubei.js which works better from cloud IPs)_
7. Click "Create Web Service"
8. Wait for deployment to complete
9. Copy your service URL (e.g., `https://yt-transcript-mcp.onrender.com`)

**Configure in Claude Desktop for remote access:**

```json
{
  "mcpServers": {
    "yt-transcript": {
      "url": "https://your-service.onrender.com/mcp",
      "transport": "sse"
    }
  }
}
```

**Note**: Render free tier has 750 hours/month limit and services may spin down after inactivity (cold starts).

## Deploy to Hetzner (or any Docker host)

1. SSH into your server
2. Clone the repository:
   ```bash
   git clone https://github.com/alialfredji/yt-transcript-mcp.git
   cd yt-transcript-mcp
   ```
3. Deploy with Docker Compose:
   ```bash
   docker-compose up -d
   ```
4. The server will be available at `http://your-server-ip:3000/mcp`
5. Set up a reverse proxy (nginx/caddy) with HTTPS for production use

**Configure in Claude Desktop:**

```json
{
  "mcpServers": {
    "yt-transcript": {
      "url": "https://your-domain.com/mcp",
      "transport": "sse"
    }
  }
}
```

## Manual Docker Deployment

```bash
# Build the image
docker build -t yt-transcript-mcp .

# Run the container
docker run -d \
  --name yt-transcript-mcp \
  -p 3000:3000 \
  -e NODE_ENV=production \
  --restart unless-stopped \
  yt-transcript-mcp

# Check health
curl http://localhost:3000/health
```
