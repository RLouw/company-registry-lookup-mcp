# UK & France company registry lookup

<img src="logo.png" width="64" height="64" alt="Company registry lookup icon">

Remote MCP metadata for looking up a company-level legal profile from the official UK Companies House Public Data API or the French API Recherche d'entreprises. You can pass a company name, official number (UK company number, SIREN, or SIRET), or domain.

This covers the United Kingdom and France only. It returns company-level fields such as legal name, official number, status, type, dates, registered office, industry codes, previous names, source URL, and attribution. It does not return officers, PSCs, dirigeants, personal addresses, dates of birth, contacts, or filed documents. It is not a bulk dump of either register.

Ambiguous matches return candidates and are not charged. Failed and invalid lookups are also free. A matched company-level profile is $0.0025.

## Links

- [Apify Store listing](https://apify.com/attentive_sunshine_2r9/company-registry-lookup) — the Actor is live now
- Remote MCP endpoint: `https://mcp.apify.com/?tools=attentive_sunshine_2r9/company-registry-lookup`
- Sibling Actor for open jobs: [Company job lookup](https://apify.com/attentive_sunshine_2r9/company-jobs-lookup)
- [Landing page for both MCP servers](https://company-data-mcp.vercel.app/)
- [Glama listing](https://glama.ai/mcp/connectors/io.github.RLouw/company-registry-lookup)

## Authentication

The hosted Apify MCP server requires an Apify API token. Do not commit tokens or other secrets to this repository.

1. Create a token in the [Apify Console](https://console.apify.com/settings/integrations) under Settings → API & Integrations.
2. Send it as a Bearer token in the `Authorization` header when you connect to the remote endpoint.
3. The hosted MCP server also supports OAuth.

## Data sources and attribution

UK records come from the [Companies House Public Data API](https://developer.company-information.service.gov.uk/get-started/). Companies House does not endorse this product. Crown insignia are not used.

French records come from the [API Recherche d'entreprises](https://recherche-entreprises.api.gouv.fr/docs/) and are reused under [Licence Ouverte 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0). Profiles include the source and the dates of last update and retrieval. This product is not endorsed by the French administration.

Register data is not legal advice, and it is not identity or credit advice. The registers publish what they are sent.

## Official MCP Registry

This repository holds the `server.json` metadata for `io.github.RLouw/company-registry-lookup` (version 0.1.2) and a GitHub Actions workflow that publishes it to the [official MCP Registry](https://registry.modelcontextprotocol.io) with GitHub OIDC. No registry secrets are stored here.
