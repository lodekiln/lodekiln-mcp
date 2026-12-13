# Lodekiln B2B Lead & Public Records MCP

Remote Model Context Protocol (MCP) server powered by [Lodekiln](https://apify.com/lodekiln)'s pure-HTTP Apify Actors. Connect Claude, Cursor, ChatGPT, VS Code, or custom AI agents over Streamable HTTP with zero local installation or proxy setup.

## Quick Setup (Hosted Streamable HTTP)

Add this configuration to your MCP client and authenticate via Apify OAuth (or pass an `Authorization: Bearer <APIFY_TOKEN>` header for headless agents):

```json
{
  "mcpServers": {
    "lodekiln": {
      "url": "[https://mcp.apify.com?tools=lodekiln/domain-lead-tech-enricher,lodekiln/us-new-business-filings,lodekiln/us-building-permits-monitor](https://mcp.apify.com?tools=lodekiln/domain-lead-tech-enricher,lodekiln/us-new-business-filings,lodekiln/us-building-permits-monitor)"
    }
  }
}
```

For local stdio clients (optional):

```bash
npx @apify/actors-mcp-server --tools lodekiln/domain-lead-tech-enricher,lodekiln/us-new-business-filings,lodekiln/us-building-permits-monitor
```

## Available Tools

Apify's MCP server exposes each Actor as a dedicated tool named `{username}--{actor-name}`:

### `lodekiln--domain-lead-tech-enricher`

**Actor:** [`lodekiln/domain-lead-tech-enricher`](https://apify.com/lodekiln/domain-lead-tech-enricher)  
**Description:** Call this tool when you need to enrich one or more company domains with public contact emails, phone numbers, social links, DNS mail providers (Google Workspace, Microsoft 365, SPF/DMARC), 51 tech stack signals, or live Shopify store pricing.  
**Pricing:** $5.00 / 1,000 enriched domains on Free ($3.50 on Business) + $0.00005 per start (compute included; errors and filtered rows are not charged).

#### Input Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `domains` | `array` | Yes | List of company domains or URLs to enrich (e.g., allbirds.com, https://stripe.com/pricing). Schemes, paths, and duplicates are normalized automatically. |
| `crawlContactPages` | `boolean` | No | Also fetch up to 3 discovered internal links matching contact, about, careers, pricing, imprint, or legal-notice to uncover additional emails, phones, and tech tags. |
| `checkShopifyCatalog` | `boolean` | No | When Shopify is detected, fetch /products.json?limit=50 to compute product count, currency, min/median/max price, latest publish timestamp, and top product types. |
| `checkDns` | `boolean` | No | Perform DNS lookups to classify email provider from MX records and detect SPF and DMARC TXT records. |
| `maxConcurrency` | `integer` | No | Maximum number of domains enriched concurrently. |
| `requestTimeoutSecs` | `integer` | No | Per-request HTTP timeout in seconds. |

#### Input Schema

```json
{
  "type": "object",
  "properties": {
    "domains": {
      "type": "array",
      "description": "List of company domains or URLs to enrich (e.g., allbirds.com, https://stripe.com/pricing). Schemes, paths, and duplicates are normalized automatically."
    },
    "crawlContactPages": {
      "type": "boolean",
      "description": "Also fetch up to 3 discovered internal links matching contact, about, careers, pricing, imprint, or legal-notice to uncover additional emails, phones, and tech tags.",
      "default": true
    },
    "checkShopifyCatalog": {
      "type": "boolean",
      "description": "When Shopify is detected, fetch /products.json?limit=50 to compute product count, currency, min/median/max price, latest publish timestamp, and top product types.",
      "default": true
    },
    "checkDns": {
      "type": "boolean",
      "description": "Perform DNS lookups to classify email provider from MX records and detect SPF and DMARC TXT records.",
      "default": true
    },
    "maxConcurrency": {
      "type": "integer",
      "description": "Maximum number of domains enriched concurrently.",
      "default": 10
    },
    "requestTimeoutSecs": {
      "type": "integer",
      "description": "Per-request HTTP timeout in seconds.",
      "default": 15
    }
  },
  "required": [
    "domains"
  ]
}
```

### `lodekiln--us-new-business-filings`

**Actor:** [`lodekiln/us-new-business-filings`](https://apify.com/lodekiln/us-new-business-filings)  
**Description:** Call this tool when you need newly registered US LLCs or corporations from official CO, NY, CT, OR, or TX registries, with commercial registered-agent flagging, industry tags, and optional delta monitoring since the last run.  
**Pricing:** $2.50 / 1,000 filings returned on Free ($1.75 on Business) + $0.00005 per start (compute included; errors and filtered rows are not charged).

#### Input Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `states` | `array` | No | US states to query from official Socrata Open Data portals (CO, NY, CT, OR, TX). |
| `filedAfter` | `string` | No | Inclusive start filing date in YYYY-MM-DD format. If omitted, defaults to lookbackDays ago. |
| `filedBefore` | `string` | No | Optional inclusive end filing date in YYYY-MM-DD format. |
| `lookbackDays` | `integer` | No | Number of days to look back when filedAfter is omitted. |
| `nameKeywords` | `array` | No | Optional case-insensitive substring filters on business name (e.g., roofing, solar, consulting). |
| `entityTypes` | `array` | No | Optional normalized entity types to include. |
| `activeOnly` | `boolean` | No | Exclude dissolved, withdrawn, revoked, delinquent, or inactive registrations. |
| `excludeCommercialAgents` | `boolean` | No | When enabled, skip filings whose registered agent or process recipient matches known mass-filing commercial agents. |
| `onlyNewSinceLastRun` | `boolean` | No | Persist seen state:entityId keys in a Named Key-Value Store keyed by monitorKey and emit only unseen filings on subsequent runs. |
| `monitorKey` | `string` | No | Named Key-Value Store record key used to store seen filings when onlyNewSinceLastRun is enabled. |
| `maxResultsPerState` | `integer` | No | Maximum number of filtered filings emitted per state. |
| `socrataAppToken` | `string` | No | Optional Socrata X-App-Token for higher rate limits. Official portals also work unauthenticated. |

#### Input Schema

```json
{
  "type": "object",
  "properties": {
    "states": {
      "type": "array",
      "description": "US states to query from official Socrata Open Data portals (CO, NY, CT, OR, TX).",
      "default": [
        "CO",
        "NY",
        "CT",
        "OR",
        "TX"
      ],
      "items": {
        "type": "string",
        "enum": [
          "CO",
          "NY",
          "CT",
          "OR",
          "TX"
        ]
      }
    },
    "filedAfter": {
      "type": "string",
      "description": "Inclusive start filing date in YYYY-MM-DD format. If omitted, defaults to lookbackDays ago."
    },
    "filedBefore": {
      "type": "string",
      "description": "Optional inclusive end filing date in YYYY-MM-DD format."
    },
    "lookbackDays": {
      "type": "integer",
      "description": "Number of days to look back when filedAfter is omitted.",
      "default": 14
    },
    "nameKeywords": {
      "type": "array",
      "description": "Optional case-insensitive substring filters on business name (e.g., roofing, solar, consulting)."
    },
    "entityTypes": {
      "type": "array",
      "description": "Optional normalized entity types to include.",
      "items": {
        "type": "string",
        "enum": [
          "LLC",
          "Corporation",
          "LP_LLP",
          "Nonprofit",
          "Other"
        ]
      }
    },
    "activeOnly": {
      "type": "boolean",
      "description": "Exclude dissolved, withdrawn, revoked, delinquent, or inactive registrations.",
      "default": true
    },
    "excludeCommercialAgents": {
      "type": "boolean",
      "description": "When enabled, skip filings whose registered agent or process recipient matches known mass-filing commercial agents.",
      "default": false
    },
    "onlyNewSinceLastRun": {
      "type": "boolean",
      "description": "Persist seen state:entityId keys in a Named Key-Value Store keyed by monitorKey and emit only unseen filings on subsequent runs.",
      "default": false
    },
    "monitorKey": {
      "type": "string",
      "description": "Named Key-Value Store record key used to store seen filings when onlyNewSinceLastRun is enabled.",
      "default": "default-filings-monitor"
    },
    "maxResultsPerState": {
      "type": "integer",
      "description": "Maximum number of filtered filings emitted per state.",
      "default": 50
    },
    "socrataAppToken": {
      "type": "string",
      "description": "Optional Socrata X-App-Token for higher rate limits. Official portals also work unauthenticated."
    }
  },
  "required": []
}
```

### `lodekiln--us-building-permits-monitor`

**Actor:** [`lodekiln/us-building-permits-monitor`](https://apify.com/lodekiln/us-building-permits-monitor)  
**Description:** Call this tool when you need newly issued commercial or residential US building permits across NYC, Chicago, Austin, Seattle, or San Francisco, filtered by project valuation, trade tags, keywords, contractor details, or delta runs.  
**Pricing:** $3.00 / 1,000 permits returned on Free ($2.10 on Business) + $0.00005 per start (compute included; errors and filtered rows are not charged).

#### Input Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `cities` | `array` | No | US cities to query from official Socrata Open Data portals (NYC, CHICAGO, AUSTIN, SEATTLE, SF). |
| `issuedAfter` | `string` | No | Inclusive start issue date in YYYY-MM-DD format. If omitted, defaults to lookbackDays ago. |
| `issuedBefore` | `string` | No | Optional inclusive end issue date in YYYY-MM-DD format. Defaults to today's UTC date to filter out post-dated records. |
| `lookbackDays` | `integer` | No | Number of days to look back when issuedAfter is omitted. |
| `minEstimatedCost` | `number` | No | Optional minimum project valuation/cost in USD (e.g., 50000). Excludes permits with missing cost or cost below this threshold. |
| `keywords` | `array` | No | Optional case-insensitive substring filters matched across workDescription, permitType, and contractor name. |
| `propertyCategories` | `array` | No | Optional property category filter. |
| `tradeTags` | `array` | No | Optional filter matching any selected inferred construction trade tag. |
| `onlyWithContractor` | `boolean` | No | When enabled, skip permits missing a contractor or applicant business name. |
| `onlyNewSinceLastRun` | `boolean` | No | Persist seen city:permitNumber keys in Named Key-Value Store us-permits-monitor-state keyed by monitorKey and emit only unseen permits. |
| `monitorKey` | `string` | No | Record key inside Named Key-Value Store us-permits-monitor-state used when onlyNewSinceLastRun is enabled. |
| `maxResultsPerCity` | `integer` | No | Maximum number of filtered permits emitted per city. |
| `socrataAppToken` | `string` | No | Optional Socrata X-App-Token for higher rate limits. Official portals also work unauthenticated. |

#### Input Schema

```json
{
  "type": "object",
  "properties": {
    "cities": {
      "type": "array",
      "description": "US cities to query from official Socrata Open Data portals (NYC, CHICAGO, AUSTIN, SEATTLE, SF).",
      "default": [
        "NYC",
        "CHICAGO",
        "AUSTIN",
        "SEATTLE",
        "SF"
      ],
      "items": {
        "type": "string",
        "enum": [
          "NYC",
          "CHICAGO",
          "AUSTIN",
          "SEATTLE",
          "SF"
        ]
      }
    },
    "issuedAfter": {
      "type": "string",
      "description": "Inclusive start issue date in YYYY-MM-DD format. If omitted, defaults to lookbackDays ago."
    },
    "issuedBefore": {
      "type": "string",
      "description": "Optional inclusive end issue date in YYYY-MM-DD format. Defaults to today's UTC date to filter out post-dated records."
    },
    "lookbackDays": {
      "type": "integer",
      "description": "Number of days to look back when issuedAfter is omitted.",
      "default": 14
    },
    "minEstimatedCost": {
      "type": "number",
      "description": "Optional minimum project valuation/cost in USD (e.g., 50000). Excludes permits with missing cost or cost below this threshold."
    },
    "keywords": {
      "type": "array",
      "description": "Optional case-insensitive substring filters matched across workDescription, permitType, and contractor name."
    },
    "propertyCategories": {
      "type": "array",
      "description": "Optional property category filter.",
      "items": {
        "type": "string",
        "enum": [
          "Commercial",
          "Residential",
          "Mixed_Other"
        ]
      }
    },
    "tradeTags": {
      "type": "array",
      "description": "Optional filter matching any selected inferred construction trade tag.",
      "items": {
        "type": "string",
        "enum": [
          "New Construction",
          "Commercial Build-Out",
          "Remodel & Renovation",
          "Roofing",
          "Solar & EV",
          "HVAC & Mechanical",
          "Plumbing",
          "Electrical",
          "Demolition",
          "Signage",
          "ADU & Addition"
        ]
      }
    },
    "onlyWithContractor": {
      "type": "boolean",
      "description": "When enabled, skip permits missing a contractor or applicant business name.",
      "default": false
    },
    "onlyNewSinceLastRun": {
      "type": "boolean",
      "description": "Persist seen city:permitNumber keys in Named Key-Value Store us-permits-monitor-state keyed by monitorKey and emit only unseen permits.",
      "default": false
    },
    "monitorKey": {
      "type": "string",
      "description": "Record key inside Named Key-Value Store us-permits-monitor-state used when onlyNewSinceLastRun is enabled.",
      "default": "default-permits-monitor"
    },
    "maxResultsPerCity": {
      "type": "integer",
      "description": "Maximum number of filtered permits emitted per city.",
      "default": 50
    },
    "socrataAppToken": {
      "type": "string",
      "description": "Optional Socrata X-App-Token for higher rate limits. Official portals also work unauthenticated."
    }
  },
  "required": []
}
```

## Authentication, Rate Limits & License

- **Transport & Auth:** Streamable HTTP via `https://mcp.apify.com` using Apify OAuth 2.0 or `Authorization: Bearer <APIFY_TOKEN>`.
- **Permissions & Limits:** Read-only public web and Socrata Open Data retrieval running under Apify Limited Permissions (up to 20 requests/second per user on Apify MCP).
- **License:** This documentation and MCP configuration repository is MIT-licensed. The underlying Apify Actors are hosted and billed via [Apify Store](https://apify.com/lodekiln).

<!-- Paste Launch MCP badge below -->
