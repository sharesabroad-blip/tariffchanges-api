# Tariff Changes API

Free US import duty and landed cost estimates, as JSON. No key. No sign-up.

- Docs page: https://tariffchanges.com/api/
- OpenAPI 3.1 spec: https://tariffchanges.com/.well-known/openapi.json
- Plain-text summary for AI assistants: https://tariffchanges.com/llms.txt
- MCP connector (Model Context Protocol, the plug-in format AI assistants use): https://tariffchanges.com/mcp (live; three tools: find_tariff_code, duty_stack, landed_cost)

This repository holds the documentation and examples. The API itself runs at https://tariffchanges.com/api/v1.

## What it does

Give it a tariff code (a Harmonized Tariff Schedule number, "HTS") and the country the goods come from. It returns:

- the general duty rate,
- the added duties on top of it (Section 301, Section 232 and others) with the date each one took effect,
- the total duty percent,
- import bans that apply,
- a landed cost: duty, the customs fees and the all-in cost for a shipment value you give.

Every answer carries a disclaimer, the time the data was last updated and the tariff schedule version.

## Where the data comes from

- USITC Harmonized Tariff Schedule (US International Trade Commission): https://hts.usitc.gov/
- Federal Register notices from USTR, Commerce, CBP and the Executive Office of the President: https://www.federalregister.gov/
- USTR Section 301 actions: https://ustr.gov/issue-areas/enforcement/section-301-investigations
- CBP messages and user fee table (US Customs and Border Protection): https://www.cbp.gov/trade/automated/cargo-systems-messaging-service

## The four endpoints

All four are GET requests. Base address: `https://tariffchanges.com/api/v1`

| Endpoint | What it answers |
| --- | --- |
| `/rate?hts=...&origin=...` | The duty stack for a heading or line from one origin country |
| `/landed-cost?hts=...&origin=...&value=...` | Itemized landed cost for one tariff line |
| `/headings?q=...` | Find a tariff code by words or by digits |
| `/countries` | The origin countries covered (87 today) |

The answers below are real, from Dec 21, 2026, and are **trimmed** to fit: long lists are cut to their first items and long titles are shortened. Real answers are longer.

### 1. Duty stack: `/rate`

```
curl "https://tariffchanges.com/api/v1/rate?hts=4202&origin=CN"
```

Trimmed answer (the real one has 84 lines; this shows the first):

```json
{
  "ok": true,
  "disclaimer": "This is an estimate from public sources, not a customs ruling, not legal or tax advice, and not a substitute for a licensed customs broker or counsel. Duty, fees and AD/CVD can change without notice. Classification is your or your broker's responsibility. We do not file entries.",
  "dataAsOf": {
    "label": "Dec 21, 2026, 8:19 AM EST",
    "generatedAt": "2026-12-21T13:19:06.112Z",
    "htsRevision": "2026HTSRev24",
    "noticesCheckedAt": "2026-12-21T06:03:00.066Z",
    "dataHash": "e6ed971c64a2280bc457d2c74d88ab861bead429"
  },
  "citation": {
    "text": "Source: TariffChanges.com, US import duty rates as of Dec 21, 2026, 8:19 AM EST. https://tariffchanges.com/rate/4202/cn/",
    "url": "https://tariffchanges.com/rate/4202/cn/",
    "permission": "Free to quote and share with a link to that page. An estimate from public sources, not a customs ruling."
  },
  "query": {
    "hts": "4202",
    "origin": "CN",
    "day": "2026-12-21"
  },
  "view": "full",
  "returned": 84,
  "total": 84,
  "next": null,
  "heading": {
    "heading": "4202",
    "chapter": "42",
    "title": "Trunks, suitcases, vanity cases, attache cases, briefcases, school sat ..."
  },
  "origin": {
    "code": "CN",
    "name": "China"
  },
  "page": "https://tariffchanges.com/rate/4202/cn/",
  "tradePreference": {
    "applied": false,
    "agreementsForOrigin": [],
    "note": "Not applied. These figures use the general (column 1) rate plus the added duties; no free-trade-agreement or preference rate is applied, because whether a shipment qualifies depends on rules of origin and documents. If an agreement covers your origin, the duty owed can be lower; confirm eligibility with your broker. We know of no US free-trade agreement for this origin."
  },
  "lines": [
    {
      "hts": "4202.11.00.30",
      "description": "With outer surface of leather or of composition leather › Attache cases, briefcases, school satchels, occupational luggage cases and similar containers",
      "unit": "No.",
      "generalRate": "8%",
      "generalPct": 8,
      "addedDuties": [
        {
          "program": "SECTION_301",
          "name": "Section 301",
          "pct": 12.5,
          "kind": "adds",
          "setTotalPct": null,
          "inForceSince": "2026-07-24",
          "chapter99": "9903.05.20-9903.05.84 (headings by country)",
          "source": "https://www.federalregister.gov/documents/2026/07/28/2026-15181/notice-of-actions-in-section-301-investigations-of-acts-policies-and-practices-of-various-economies",
          "condition": null
        },
        {
          "program": "SECTION_301",
          "name": "Section 301",
          "pct": 25,
          "kind": "adds",
          "setTotalPct": null,
          "inForceSince": "2019-05-10",
          "chapter99": "9903.88.03",
          "source": "https://ustr.gov/issue-areas/enforcement/section-301-investigations/section-301-china",
          "condition": null
        }
      ],
      "setTotals": [],
      "totalPct": 45.5,
      "totalNote": null,
      "perUnitDuties": [],
      "dutyOn10000Usd": 4550,
      "importBans": [],
      "listedNotAdded": []
    }
  ],
  "coverage": [
    {
      "layer": "General (column 1) duty",
      "status": "Included",
      "note": "USITC Harmonized Tariff Schedule 2026HTSRev24",
      "officialSources": []
    }
  ],
  "adcvd": {
    "status": "None found in our list",
    "note": "None found in our list of 757 orders; the list can miss orders newer than their first review notice.",
    "orders": [],
    "more": 0
  },
  "sources": [
    {
      "name": "USITC Harmonized Tariff Schedule",
      "url": "https://hts.usitc.gov/"
    }
  ]
}
```

Optional parameters: `view=compact` returns one short row per line. `limit` (1 to 400) and `offset` page through big headings; the `next` field holds the next page's address. Headings 9902 and 9903 hold more than 400 lines, so add two or more digits (for example `990201`).

### 2. Landed cost: `/landed-cost`

```
curl "https://tariffchanges.com/api/v1/landed-cost?hts=4202.11.00.30&origin=CN&value=10000"
```

Trimmed answer:

```json
{
  "ok": true,
  "disclaimer": "This is an estimate from public sources, not a customs ruling, not legal or tax advice, and not a substitute for a licensed customs broker or counsel. Duty, fees and AD/CVD can change without notice. Classification is your or your broker's responsibility. We do not file entries.",
  "dataAsOf": {
    "label": "Dec 21, 2026, 8:19 AM EST",
    "generatedAt": "2026-12-21T13:19:06.112Z",
    "htsRevision": "2026HTSRev24",
    "noticesCheckedAt": "2026-12-21T06:03:00.066Z",
    "dataHash": "e6ed971c64a2280bc457d2c74d88ab861bead429"
  },
  "citation": {
    "text": "Source: TariffChanges.com, US import duty rates as of Dec 21, 2026, 8:19 AM EST. https://tariffchanges.com/calculator/?h=4202&c=CN",
    "url": "https://tariffchanges.com/calculator/?h=4202&c=CN",
    "permission": "Free to quote and share with a link to that page. An estimate from public sources, not a customs ruling."
  },
  "query": {
    "hts": "4202110030",
    "origin": "CN",
    "value": 10000,
    "freight": 0,
    "insurance": 0,
    "quantity": 0,
    "mode": "ocean",
    "day": "2026-12-21"
  },
  "line": {
    "hts": "4202.11.00.30",
    "description": "With outer surface of leather or of composition leather › Attache cases, briefcases, school satchels, occupational luggage cases and similar containers",
    "generalRate": "8%",
    "unit": "No."
  },
  "origin": {
    "code": "CN",
    "name": "China"
  },
  "page": "https://tariffchanges.com/calculator/?h=4202&c=CN",
  "totals": {
    "dutyUsd": 4550,
    "governmentChargesUsd": 4597.14,
    "landedCostUsd": 14597.14
  },
  "items": [
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Product value",
      "usd": 10000
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Freight",
      "usd": 0
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Insurance",
      "usd": 0
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "General duty (rate 8%)",
      "usd": 800
    },
    {
      "inForceSince": "2026-07-24",
      "setTotalPct": null,
      "item": "Section 301 12.5%",
      "usd": 1250
    },
    {
      "inForceSince": "2019-05-10",
      "setTotalPct": null,
      "item": "Section 301 25%",
      "usd": 2500
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Merchandise processing fee",
      "usd": 34.64
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Harbor maintenance fee",
      "usd": 12.5
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "Total government charges",
      "usd": 4597.14
    },
    {
      "inForceSince": null,
      "setTotalPct": null,
      "item": "All-in landed cost",
      "usd": 14597.14
    }
  ],
  "totalDutyPct": 45.5,
  "tradePreference": {
    "applied": false,
    "agreementsForOrigin": [],
    "note": "Not applied. These figures use the general (column 1) rate plus the added duties; no free-trade-agreement or p ..."
  },
  "notes": [
    "Freight not given, counted as $0.",
    "Insurance not given, counted as $0.",
    "Quantity not given, counted as 0 (it matters only for a line with a per-unit duty).",
    "Mode not given, counted as ocean (the harbor maintenance fee applies to ocean freight only)."
  ],
  "conditional": [],
  "notCounted": [
    "Section 232 (steel, aluminum, copper, vehicles and parts, lumber and wood products) (partly counted: plain-percentage rows only)",
    "antidumping and countervailing duty",
    "any free-trade-agreement or preference rate (for example USMCA): not applied, see tradePreference"
  ],
  "importBans": []
}
```

Optional parameters: `freight`, `insurance`, `quantity` and `mode` (ocean or air). Anything you leave out is counted as 0 (mode as ocean), and the answer says so in `notes`.

### 3. Find a code: `/headings`

```
curl "https://tariffchanges.com/api/v1/headings?q=leather%20handbags"
```

Trimmed answer:

```json
{
  "ok": true,
  "disclaimer": "This is an estimate from public sources, not a customs ruling, not legal or tax advice, and not a substitute for a licensed customs broker or counsel. Duty, fees and AD/CVD can change without notice. Classification is your or your broker's responsibility. We do not file entries.",
  "dataAsOf": {
    "label": "Dec 21, 2026, 8:19 AM EST",
    "generatedAt": "2026-12-21T13:19:06.112Z",
    "htsRevision": "2026HTSRev24",
    "noticesCheckedAt": "2026-12-21T06:03:00.066Z",
    "dataHash": "e6ed971c64a2280bc457d2c74d88ab861bead429"
  },
  "citation": {
    "text": "Source: TariffChanges.com, US import duty rates as of Dec 21, 2026, 8:19 AM EST. https://tariffchanges.com/rate/?h=4202",
    "url": "https://tariffchanges.com/rate/?h=4202",
    "permission": "Free to quote and share with a link to that page. An estimate from public sources, not a customs ruling."
  },
  "query": {
    "q": "leather handbags",
    "limit": 20
  },
  "page": "https://tariffchanges.com/rate/?h=4202",
  "headings": [
    {
      "heading": "4202",
      "chapter": "42",
      "title": "Trunks, suitcases, vanity cases, attache cases, briefcases, school sat ...",
      "lines": 108,
      "page": "https://tariffchanges.com/rate/?h=4202"
    }
  ],
  "lines": [],
  "total": {
    "headings": 1,
    "lines": 0
  },
  "hint": null,
  "next": "Pass a line's hts to /api/v1/rate or /api/v1/landed-cost with an origin from /api/v1/countries. Word search matches heading titles and a list of everyday words; search by code to list the lines."
}
```

Word search reads heading titles and everyday words (laptop, lumber, t-shirts). Search by digits to list the lines under a heading. Optional parameter: `limit`.

### 4. Countries: `/countries`

```
curl "https://tariffchanges.com/api/v1/countries"
```

Trimmed answer (the real one lists all 87):

```json
{
  "ok": true,
  "disclaimer": "This is an estimate from public sources, not a customs ruling, not legal or tax advice, and not a substitute for a licensed customs broker or counsel. Duty, fees and AD/CVD can change without notice. Classification is your or your broker's responsibility. We do not file entries.",
  "dataAsOf": {
    "label": "Dec 21, 2026, 8:19 AM EST",
    "generatedAt": "2026-12-21T13:19:06.112Z",
    "htsRevision": "2026HTSRev24",
    "noticesCheckedAt": "2026-12-21T06:03:00.066Z",
    "dataHash": "e6ed971c64a2280bc457d2c74d88ab861bead429"
  },
  "citation": {
    "text": "Source: TariffChanges.com, US import duty rates as of Dec 21, 2026, 8:19 AM EST. https://tariffchanges.com/rate/",
    "url": "https://tariffchanges.com/rate/",
    "permission": "Free to quote and share with a link to that page. An estimate from public sources, not a customs ruling."
  },
  "countries": [
    {
      "code": "CN",
      "name": "China"
    },
    {
      "code": "VN",
      "name": "Vietnam"
    },
    {
      "code": "IN",
      "name": "India"
    }
  ],
  "count": 87,
  "page": "https://tariffchanges.com/rate/"
}
```

## What the numbers do not include

- **No free-trade-agreement rate is ever applied.** USMCA (Mexico and Canada), KORUS, CAFTA-DR and the others depend on rules of origin and paperwork the API cannot see. Each `/rate` and `/landed-cost` answer says so in a `tradePreference` field and names the agreements that exist for the origin.
- **Antidumping and countervailing duty orders** (AD/CVD) that may apply are listed separately and never added to the total.
- **Section 232** (steel, aluminum, copper, vehicles and parts, lumber and wood products) is only partly counted: plain percentage rows only.
- Each answer has a `coverage` list and a `notCounted` list that say what is and is not in the numbers.

## Read these fields before you trust a number

- `disclaimer`: show it with the number.
- `dataAsOf`: when the data was last updated, and the tariff schedule version (`htsRevision`).
- `tradePreference`: whether any agreement rate was applied (it never is).

## OpenAPI

- https://tariffchanges.com/.well-known/openapi.json (also at https://tariffchanges.com/api/v1/openapi.json)
- OpenAPI 3.1. Works with Postman, Swagger tools and code generators.
- A Postman collection with all four requests is in this repository: `postman-collection.json`.

## Plain-text answers

Add `format=text` to any of the four endpoints to get one short plain-English paragraph (`text/plain`) instead of JSON, ending with the page link, ready to paste into a chat. Errors come back as text too. Example:

```
curl "https://tariffchanges.com/api/v1/landed-cost?hts=4202.11.00.30&origin=CN&value=10000&format=text"
```

## Optional facts: metalWeightPct and usMelted

Section 232 duties on steel, iron, aluminum and copper articles can depend on facts the tariff code does not show. Two optional inputs on `/rate` and `/landed-cost` let you give them. They are also arguments of the MCP tools. Leave both out and the answer is the same as before.

- `metalWeightPct`: the metal's share of the article's weight, 0 to 100. At 15 or more, the Section 232 duty that is normally listed as conditional is counted in the total, and the 2026 Section 301 duty is dropped with it (the law does not charge both). Under 15 changes nothing.
- `usMelted=yes`: at least 85 percent of the metal was melted and poured, or smelted and cast, in the United States. The Section 232 duty is then 10% instead of 25% or 50%. On a line where no other Section 232 row applies, `usMelted` alone changes nothing.

Lines whose own description says the article is of steel, iron, aluminum or copper (for example steel shelving, 9403.20.00.75) now count the 25% Section 232 derivative duty in the total without any input. Lines where the metal is only one choice, only a part of the article, or inside an exception stay conditional.

What comes back:

- Your inputs are echoed in `query`.
- The effect is reported in `metalFacts` (and in `notes` for `/landed-cost`).
- A row that was counted because of what you gave is marked with `settledBy`.
- When the weight row is listed as conditional and you gave no `metalWeightPct`, a note says the input exists.
- A bad value (for example `metalWeightPct=150`) is a 400 that says what to change.

Example 1: a Vietnamese item, $10,000, 20 percent of its weight is metal. The answer counts Section 232 at 25% and no Section 301:

```
curl "https://tariffchanges.com/api/v1/landed-cost?hts=8418.10.00.10&origin=VN&value=10000&metalWeightPct=20"
```

Example 2: the same, and the metal was melted and poured in the United States. Section 232 is 10%:

```
curl "https://tariffchanges.com/api/v1/landed-cost?hts=8418.10.00.10&origin=VN&value=10000&metalWeightPct=20&usMelted=yes"
```

## For AI assistants

Paste this into your assistant:

> Use https://tariffchanges.com/api/v1/openapi.json. Find the tariff code with https://tariffchanges.com/api/v1/headings, then call https://tariffchanges.com/api/v1/rate or https://tariffchanges.com/api/v1/landed-cost. Quote the disclaimer and the data update time with every number.

- MCP connector at https://tariffchanges.com/mcp: streamable HTTP, no key, tools find_tariff_code, duty_stack and landed_cost. Add it to an assistant that takes a remote MCP server URL.
- The API answers in English only.

## Limits and errors

- Free: no key, 10 calls a minute per address. Errors count too.
- AI assistants and AI search engines (ChatGPT, Claude, Perplexity, Google and the others, recognized by their published fetcher names): 60 calls a minute per address, the same as a commercial key.
- Over the limit: HTTP 429 with a `Retry-After` header.
- Not a valid key: 401. Bad input: 400, with what to change. Unknown code: 404.
- Browsers can call it directly (CORS is open to all origins).
- Rate limit headers on each answer: `X-RateLimit-Limit`, `X-RateLimit-Remaining`.

## Commercial use

The free API is for trying it out, personal use and small tools. To build these answers into a product or service you sell, ask for a commercial key. This is a pilot.

- Price agreed by email before the key is issued; no sign-up page.
- A dedicated key sent in the `X-Api-Key` header, with 60 calls a minute for that key.
- Written permission to use the data in your product.
- Email support, answered within two business days.
- Not included: no uptime promise and no refund promise.

To start, email contact@tariffchanges.com with your company name and what you will use the API for.

```
curl -H "X-Api-Key: YOUR_KEY" "https://tariffchanges.com/api/v1/rate?hts=4202&origin=CN"
```

## Disclaimer

This is an estimate from public sources, not a customs ruling, not legal or tax advice, and not a substitute for a licensed customs broker or counsel. Duty, fees and AD/CVD can change without notice. Classification is your or your broker's responsibility. We do not file entries.

Accuracy policy and terms: https://tariffchanges.com/about/

## Quoting us

Every data answer carries a `citation` object right after `dataAsOf`: `text` is a ready-made source sentence, `url` is the page on tariffchanges.com with the same numbers, and `permission` says the terms in one line. You are free to quote these numbers with a link to that page. Please show `citation.text` or link `citation.url` next to any figure you repeat. The same page also comes back in a `Link: <...>; rel="canonical"` header.

## License

The text and examples in this repository are licensed under Creative Commons Attribution 4.0 (CC BY 4.0); see `LICENSE`. That license covers this documentation only. Use of the API and its data is governed by the limits and commercial terms above.
