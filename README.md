[Company Enrichment](https://apify.com/vivid_astronaut/company-enrichment?fpr=data)

# Company Enrichment API

Enrich company data from domain or company name. Get firmographics, technologies, social profiles, and more.

## Features

- **Fast Processing**: Lightning-fast company enrichment api powered by Azure
- **Reliable**: 99.9% uptime with automatic failover
- **Scalable**: Handle single requests or bulk operations
- **Secure**: Enterprise-grade security with API key authentication
- **Well Documented**: Comprehensive API documentation and examples

## Use Cases

- **Development**: Integrate into your development workflow
- **Automation**: Build automated pipelines
- **Integration**: Connect with other services

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | No | Company website domain (e.g., apple.com, google.com) |
| `domains` | array | No | List of domains for bulk enrichment |
| `query` | string | No | Search for company by name |
| `includeTechnologies` | boolean | No | Get technology stack information |
| `includeSocials` | boolean | No | Get social media profiles |
| `includeFinancials` | boolean | No | Get financial information (if available) |

## Output Format

```
{
  "success": true,
  "result": { ... },
  "timestamp": "2026-01-07T00:00:00Z"
}
```

## Code Examples

### JavaScript (Node.js)

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });

const input = {
  "domain": "apple.com",
  "domains": [
    "apple.com",
    "google.com",
    "microsoft.com"
  ],
  "query": "Apple Inc",
  "includeTechnologies": true,
  "includeSocials": true,
  "includeFinancials": false
};

const run = await client.actor("vivid_astronaut/company-enrichment").call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

run_input = {
  "domain": "apple.com",
  "domains": [
    "apple.com",
    "google.com",
    "microsoft.com"
  ],
  "query": "Apple Inc",
  "includeTechnologies": true,
  "includeSocials": true,
  "includeFinancials": false
}

run = client.actor("vivid_astronaut/company-enrichment").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### cURL

```
curl -X POST "https://api.apify.com/v2/acts/vivid_astronaut~company-enrichment/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domain": "apple.com",
  "domains": [
    "apple.com",
    "google.com",
    "microsoft.com"
  ],
  "query": "Apple Inc",
  "includeTechnologies": true,
  "includeSocials": true,
  "includeFinancials": false
}'
```

## Pricing

**Model**: Pay per result
**Price**: $0.010 per result

You only pay for successful results. Platform usage costs are included.

## API Documentation

Full API documentation is available at:

- [Apify API Reference](https://docs.apify.com/api/v2)
- [Actor API Endpoints](https://docs.apify.com/api/v2#/reference/actors)

## Support

- **Issues**: Report bugs via Apify Console
- **Documentation**: [Apify Docs](https://docs.apify.com)
- **Community**: [Apify Discord](https://discord.gg/apify)

## Version History

See ./CHANGELOG.md for version history.

---

*Powered by Azure Cloud Infrastructure*