# MCP Setup Guide for Rooftop Relief SEO

## Step 1: Get Google OAuth Credentials

1. Go to https://console.cloud.google.com/
2. Create a new project: "Rooftop Relief SEO"
3. Enable these APIs:
   - Google Search Console API
   - Google Analytics Data API
   - Google Drive API
4. Go to Credentials > Create OAuth 2.0 Client ID (Desktop app)
5. Download the client secret JSON

## Step 2: Get Refresh Token

Run this to authorize and get your refresh token:

```bash
npx @modelcontextprotocol/create-google-token \
  --client-id YOUR_CLIENT_ID \
  --client-secret YOUR_CLIENT_SECRET \
  --scopes "https://www.googleapis.com/auth/webmasters.readonly,https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/drive.readonly"
```

## Step 3: Configure Claude Desktop

Copy the contents of `claude_desktop_config.json` into:
`~/Library/Application Support/Claude/claude_desktop_config.json`

Replace all YOUR_* placeholders with real values.

## Step 4: Verify

Restart Claude Desktop. You should see MCP tools available for:
- search_console_query
- analytics_report
- drive_list_files

## Step 5: Get GA4 Property ID

Google Analytics > Admin > Property Settings > Property ID (format: 123456789)
