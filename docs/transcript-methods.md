# Transcript extraction methods

This server supports **two methods** for extracting transcripts, with automatic fallback:

## Method 1: yt-dlp (Default, tries first)
- ✅ Works perfectly on local machines
- ✅ High-quality VTT subtitle extraction
- ❌ May fail on cloud servers due to YouTube bot detection
- ⚙️ Requires Python 3

## Method 2: youtubei.js (Fallback)
- ✅ Reliable on cloud servers (uses YouTube's InnerTube API)
- ✅ Pure JavaScript - no Python needed
- ✅ Better for remote deployments
- ⚙️ Slightly different transcript format

## Controlling Which Method to Use

Set the `TRANSCRIPT_METHOD` environment variable:

```bash
# Auto mode (default) - tries yt-dlp, falls back to youtubei.js
TRANSCRIPT_METHOD=auto

# Force yt-dlp only
TRANSCRIPT_METHOD=ytdlp

# Force youtubei.js only (recommended for cloud deployment)
TRANSCRIPT_METHOD=youtubei
```

**For Render deployment**, add this to your environment variables:
```
TRANSCRIPT_METHOD=youtubei
```

This forces the use of youtubei.js, which is more reliable from cloud server IPs.
