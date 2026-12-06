# Free WHOIS Timeline API

Track WHOIS changes for any domain name over time with the WhoisDataCenter WHOIS Timeline API.

See when a domain changed its registrar, registrant, company, country, email, nameservers, expiry date, domain status, and other WHOIS information.

Unlike a normal Historical WHOIS API that returns past snapshots, the WHOIS Timeline API also shows exactly what changed between each snapshot.

## Endpoint

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/timeline
```

## Parameters

| Parameter | Required | Description |
|---|---|---|
| domain | Yes | Domain name to look up, such as `marketxy.com` |
| apiKey | Yes | Your WhoisDataCenter API key |

## Example Request

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/timeline?apiKey=YOUR_API_KEY&domain=marketxy.com" \
  -H "Accept: application/json"
```

## Get Your Free API Key

Create your free WhoisDataCenter account and get your API key:

https://app.whoisdatacenter.com/sign-up

## Authentication

Add your API key using the `apiKey` parameter:

```text
apiKey=YOUR_API_KEY
```

Example:

```text
https://api.whoisdatacenter.com/v4/domain/whois/timeline?apiKey=YOUR_API_KEY&domain=marketxy.com
```

Never publish your real API key on GitHub or in public code.

## Example API URL

```text
https://api.whoisdatacenter.com/v4/domain/whois/timeline?apiKey=YOUR_API_KEY&domain=marketxy.com
```

## Example JSON Response

```json
{
  "execution_time_ms": 2136,
  "status": true,
  "domain_name": "marketxy.com",
  "total_snapshots": 9,
  "timeline_events": 9,
  "data": [
    {
      "query_time": "",
      "event": "first_seen",
      "snapshot": {
        "domain_name": "marketxy.com",
        "query_time": "",
        "create_date": "2017-04-07",
        "update_date": null,
        "expiry_date": "2018-04-07",
        "domain_registrar_name": "HiChina Zhicheng Technology Limited",
        "registrant_name": "Nexperian Holding Limited",
        "registrant_company": "Nexperian Holding Limited",
        "registrant_country": "CHINA",
        "name_server_1": "",
        "name_server_2": "",
        "domain_status_1": "",
        "domain_status_2": ""
      },
      "changes": null
    },
    {
      "query_time": "2014-02-17 08:00:00 UTC",
      "event": "changed",
      "snapshot": {
        "domain_name": "marketxy.com",
        "query_time": "2014-02-17 08:00:00 UTC",
        "create_date": "2008-08-16",
        "update_date": "2013-10-14",
        "expiry_date": "2015-08-16",
        "domain_registrar_name": "GODADDY.COM; LLC",
        "registrant_name": "Ralf Nielsen",
        "registrant_company": "",
        "registrant_country": "DENMARK",
        "name_server_1": "NS63.DOMAINCONTROL.COM",
        "name_server_2": "NS64.DOMAINCONTROL.COM",
        "domain_status_1": "clientDeleteProhibited",
        "domain_status_2": "clientRenewProhibited"
      },
      "changes": {
        "registrant_name": {
          "from": "Nexperian Holding Limited",
          "to": "Ralf Nielsen"
        },
        "registrant_company": {
          "from": "Nexperian Holding Limited",
          "to": ""
        },
        "registrant_country": {
          "from": "CHINA",
          "to": "DENMARK"
        },
        "name_server_1": {
          "from": "",
          "to": "NS63.DOMAINCONTROL.COM"
        },
        "name_server_2": {
          "from": "",
          "to": "NS64.DOMAINCONTROL.COM"
        },
        "domain_registrar_name": {
          "from": "HiChina Zhicheng Technology Limited",
          "to": "GODADDY.COM; LLC"
        },
        "expiry_date": {
          "from": "2018-04-07",
          "to": "2015-08-16"
        }
      }
    }
  ]
}
```

The example above shows only two timeline events to keep the README easy to read. The real API response can contain more timeline events and snapshots.

## How the Timeline Works

Each timeline event contains three main parts:

| Field | Description |
|---|---|
| query_time | Date and time when the WHOIS snapshot was recorded |
| event | Type of event, such as `first_seen` or `changed` |
| snapshot | WHOIS information available at that time |
| changes | Exact fields that changed from the previous snapshot |

## Change Format

Each changed field shows the old value and new value:

```json
{
  "domain_registrar_name": {
    "from": "GoDaddy.com LLC",
    "to": "WorthyDomains LLC"
  }
}
```

This makes it easy to see exactly when and how domain information changed.

## Changes the API Can Detect

The WHOIS Timeline API can show changes in:

- Registrant name
- Registrant company
- Registrant country
- Registrant email
- Domain registrar
- Nameservers
- Domain status
- Creation date
- Update date
- Expiry date

## Example: Registrar Change

```json
{
  "domain_registrar_name": {
    "from": "GoDaddy.com LLC",
    "to": "WorthyDomains LLC"
  }
}
```

## Example: Nameserver Change

```json
{
  "name_server_1": {
    "from": "V1.XZ-JUMING.COM",
    "to": "CASS.NS.CLOUDFLARE.COM"
  },
  "name_server_2": {
    "from": "V1.JUMING-XZ.COM",
    "to": "GERALD.NS.CLOUDFLARE.COM"
  }
}
```

## Example: Domain Status Change

```json
{
  "domain_status_1": {
    "from": "redemptionPeriod",
    "to": "clientTransferProhibited"
  }
}
```

## Use Cases

The WHOIS Timeline API can be used for:

- Cybersecurity investigations
- Threat intelligence
- OSINT research
- Domain ownership tracking
- Registrar change tracking
- Nameserver monitoring
- Fraud investigations
- Brand protection
- Due diligence
- Domain history research
- Tracking expired and re-registered domains
- Finding important WHOIS changes

## Difference Between Historical WHOIS and WHOIS Timeline

| Historical WHOIS | WHOIS Timeline |
|---|---|
| Returns past WHOIS snapshots | Returns past snapshots and exact changes |
| Shows old WHOIS records | Shows what changed between records |
| Good for historical research | Good for tracking changes over time |
| Full historical records | Timeline with `from` and `to` values |

## For Support

https://whoisdatacenter.com/contact-us/

## About WhoisDataCenter

WhoisDataCenter provides Live WHOIS Lookup, Historical WHOIS, WHOIS Timeline, Reverse WHOIS, newly registered domain feeds, updated domain feeds, expired domains, expiring domains, dropped domains, and other domain intelligence APIs.

Website: https://whoisdatacenter.com
