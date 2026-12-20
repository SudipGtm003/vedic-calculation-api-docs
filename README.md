# Vedic Calculation API — Developer Documentation

REST API for Nepali Panchanga, Vedic Kundali, Ashtakoota matching, planetary transits, dasha timelines, dosha/yoga analysis, divisional charts, Muhurta and BS–AD date conversion.

A standalone calculation service deployed on Vercel, designed for integration with web applications, mobile applications and other authenticated backends.

**नेपाली:** यो API बाट पञ्चाङ्ग, जन्म कुण्डली, गुण मिलान, दशा, गोचर, दोष-योग, मुहूर्त र वि.सं.–ई.सं. मिति परिवर्तनको JSON data प्राप्त गर्न सकिन्छ।

## Contents

- [Service information](#service-information)
- [Authentication](#authentication)
- [Quick start](#quick-start)
- [Input conventions](#input-conventions)
- [Endpoint reference](#endpoint-reference)
- [Shared response types](#shared-response-types)
- [Secure JavaScript and React integration](#secure-javascript-and-react-integration)
- [Errors and rate limits](#errors-and-rate-limits)
- [Scope and limitations](#scope-and-limitations)

## Service information

| Property | Value |
| --- | --- |
| Production base URL / Start point | `https://vedic-calculation-api.vercel.app` |
| API version | 1.0.0 |
| Calculation endpoints | 14 |
| Calculation HTTP method | POST |
| Request content type | `application/json` |
| Response format | JSON |
| Authentication | Bearer token or `x-api-key` |
| Deployment | Vercel |
| Default rate limit | 60 authenticated requests per minute per server instance |

### Public endpoints / सेवा स्थिति

| Method | Full URL | Authentication | Purpose |
| --- | --- | --- | --- |
| GET | `https://vedic-calculation-api.vercel.app/` | Not required | API metadata |
| GET | `https://vedic-calculation-api.vercel.app/health` | Not required | Health and configuration status |

Public service information:

- `GET /` returns the service name, version and endpoint list.
- `GET /health` returns a health/configuration indicator, e.g. `{"status":"ok","configured":true}`. This does not verify that a caller's API key is correct.

**Calculation URL format:** `https://vedic-calculation-api.vercel.app/api/{endpoint}`.

All calculation routes begin with `/api/`. Successful calculation responses are returned directly as JSON, without a generic `data` wrapper.

## Authentication

API key सधैँ backend मा मात्र सुरक्षित राख्नुहोस्। Frontend वा GitHub मा वास्तविक key नराख्नुहोस्।

All 14 calculation endpoints require a private API key. Supply **one** of these HTTP headers:

```http
Authorization: Bearer YOUR_PRIVATE_API_KEY
```

or:

```http
x-api-key: YOUR_PRIVATE_API_KEY
```

The key is a server-side secret, not a public application identifier. The service accepts a configured secret of at least 32 characters.

Store the key only in your private server environment:

```env
CALCULATION_API_URL=https://vedic-calculation-api.vercel.app
CALCULATION_API_KEY=YOUR_PRIVATE_API_KEY
```

Add to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Never commit the real key to GitHub, include it in browser-side JavaScript, put it in a URL, prefix it with `VITE_`, `REACT_APP_` or `NEXT_PUBLIC_`, or include it in logs or screenshots. Rotate any key that has been exposed. Documentation examples intentionally contain no real credential.

## Quick start

### Check the service

Open [health endpoint](https://vedic-calculation-api.vercel.app/health), or run:

```bash
curl https://vedic-calculation-api.vercel.app/health
```

### Make an authenticated request (PowerShell)

Run this on your own computer in a trusted terminal. Set `$env:CALCULATION_API_KEY` securely before making the request.

```powershell
$body = @{
    date = "2083/09/05"
    latitude = 27.7172
    longitude = 85.324
    timezoneOffset = 5.75
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "https://vedic-calculation-api.vercel.app/api/panchanga" `
    -Method Post `
    -Headers @{Authorization = "Bearer $env:CALCULATION_API_KEY"} `
    -ContentType "application/json" `
    -Body $body | ConvertTo-Json -Depth 10
```

### Make an authenticated request (cURL)

With `CALCULATION_API_KEY` available in your private shell environment:

```bash
curl --request POST \
  --url 'https://vedic-calculation-api.vercel.app/api/panchanga' \
  --header "Authorization: Bearer ${CALCULATION_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{"date":"2083/09/05","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}'
```

For Postman, use POST, paste the same JSON under Body → raw → JSON, and set Authorization to Bearer Token using your private environment variable. Do not publish an exported environment containing the key.

## Input conventions

मिति, जन्म समय, स्थान र timezone तलको format अनुसार पठाउनुहोस्।

All request bodies are JSON objects. Numbers must be JSON numbers (not quoted strings).

| Field | Type | Meaning / validation |
| --- | --- | --- |
| `date` | string | BS `YYYY/MM/DD` or AD `YYYY-MM-DD`. Panchanga and Muhurta Check additionally accept AD local `YYYY-MM-DDTHH:mm[:ss]`. |
| `birthDate` | string | BS or AD date, without time |
| `birthTime` | string | Local 24-hour `HH:mm` |
| `latitude` | number | -90 to 90 degrees |
| `longitude` | number | -180 to 180 degrees |
| `timezoneOffset` | number | UTC offset in hours, -12 to 14. Nepal uses 5.75. |
| `boyMoonLong`, `girlMoonLong` | number | Sidereal Moon longitude: 0 inclusive to 360 exclusive |
| `boy`, `girl` | object | Individual birth input objects |
| `lagnaRashi`, `moonRashi` | integer | Zero-based rashi index: 0–11 |
| `bsYear` | integer | BS year 1900–2200 for monthly Panchanga; 2083 only for annual Muhurta |
| `bsMonth` | integer | Month number 1–12 |
| `asOf` | string (optional) | ISO 8601 timestamp with Z or explicit numeric offset; defaults to current server time on applicable routes |
| `type` | string | Ceremony type: marriage, bratabandha, grihapravesh, naming |

Date validation allows BS 1900–2200 and AD 1843–2144. Calendar conversion outside BS 2001–2088 is approximate; the converter can also fall back if its calendar library throws. Gregorian dates are checked for validity. BS month lengths follow the API’s calendar logic.

When a date-only value is sent to Panchanga or Muhurta Check, the reference instant is local noon. To request a specific local time, use an AD datetime such as `2026-12-20T06:30:00` with the separate UTC offset. Do not append a timezone suffix to that `date` field. Use a timestamp with an explicit timezone for `asOf` instead.

### Shared birth input

```json
{
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
}
```

### Rashi indices

| Index | Rashi | English |
| ---: | --- | --- |
| 0 | मेष | Aries |
| 1 | वृष | Taurus |
| 2 | मिथुन | Gemini |
| 3 | कर्कट | Cancer |
| 4 | सिंह | Leo |
| 5 | कन्या | Virgo |
| 6 | तुला | Libra |
| 7 | वृश्चिक | Scorpio |
| 8 | धनु | Sagittarius |
| 9 | मकर | Capricorn |
| 10 | कुम्भ | Aquarius |
| 11 | मीन | Pisces |

House indices are 1–12. Panchanga vara starts at 0 (Sunday); tithi, nakshatra and yoga indices returned by the Panchanga-elements calculations are one-based. Kundali planet pada is 1–4.

## Endpoint reference

All entries in this table are authenticated POST endpoints. The suggested JavaScript function names are developer convenience wrappers, not additional API routes.

| Endpoint | Description | Suggested function | Required body |
| --- | --- | --- | --- |
| [`/api/panchanga`](#1-panchanga) | Daily Panchanga | `getPanchanga()` | date + location |
| [`/api/kundali`](#2-kundali) | Natal chart and planetary positions | `getKundali()` | birth input |
| [`/api/matching`](#3-matching) | Ashtakoota score | `getMatching()` | boyMoonLong, girlMoonLong |
| [`/api/matching-full`](#4-full-matching) | Detailed compatibility report | `getFullMatching()` | boy, girl |
| [`/api/dasha`](#5-dasha) | Vimshottari, Trivagi, Yogini | `getDasha()` | birth input |
| [`/api/gochar`](#6-gochar) | Planetary transits | `getGochar()` | lagnaRashi, moonRashi |
| [`/api/profile`](#7-profile) | Combined natal and transit profile | `getProfile()` | birth input |
| [`/api/dosha-yoga`](#8-dosha-and-yoga) | 29 doshas and 20 yogas | `getDoshaYoga()` | birth input |
| [`/api/divisional-charts`](#9-divisional-charts) | Navamsa (D9), Dashamsa (D10) | `getDivisionalCharts()` | birth input |
| [`/api/birth-details`](#10-birth-details) | 18 Jatak Bibaran fields | `getBirthDetails()` | birth input |
| [`/api/monthly-panchanga`](#11-monthly-panchanga) | Daily rows for one BS month | `getMonthlyPanchanga()` | bsYear, bsMonth + location |
| [`/api/annual-muhurta`](#12-annual-muhurta) | Fixed BS 2083 reference schedule | `getAnnualMuhurta()` | type |
| [`/api/muhurta-check`](#13-muhurta-check) | Instant-specific rule checks | `checkMuhurta()` | date + location |
| [`/api/date-convert`](#14-date-convert) | BS ↔ AD conversion | `convertDate()` | date |

In the response field references below, `data` denotes the parsed JSON result. Array item fields are shown by their item shape. TypeScript snippets describe response shapes; they are not required additional packages.


### 1. Panchanga

Calculate the five limbs of Panchanga at the requested local instant.

**नेपाली:** तिथि, नक्षत्र, योग, करण, बार, सूर्योदय र सूर्यास्त निकाल्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/panchanga` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/panchanga` |
| Suggested wrapper | `getPanchanga(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `date` | `string` | Yes | मिति — BS YYYY/MM/DD or AD YYYY-MM-DD; also accepts AD local datetime YYYY-MM-DDTHH:mm[:ss]. Date only = local noon. |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"date":"2083/09/05","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

**Example response (HTTP 200):**

```json
{
  "date": "2026-12-20T00:00:00.000Z",
  "dateBS": "2083/09/05",
  "dateAD": "2026/12/20",
  "location": {
    "latitude": 27.7172,
    "longitude": 85.324,
    "timezoneOffset": 5.75
  },
  "jd": 2461394.7604166665,
  "ayanamsa": {
    "deg": 24.2335668487202,
    "formatted": "24°14'0\""
  },
  "lst": 267.9250598000139,
  "sunrise": "06:49",
  "sunset": "17:12",
  "panchanga": {
    "vara": {
      "index": 0,
      "name": "आइतवार"
    },
    "tithi": {
      "index": 11,
      "name": "एकादशी",
      "paksha": "Shukla",
      "endTime": "19:34:51"
    },
    "nakshatra": {
      "index": 1,
      "name": "अश्विनी",
      "endTime": "14:55:56"
    },
    "yoga": {
      "index": 20,
      "name": "शिव",
      "endTime": "08:45:15"
    },
    "karana": {
      "index": 21,
      "name": "विष्टि"
    }
  },
  "sunLong": 243.75393755421715,
  "moonLong": 11.612871158302063
}
```

Read values using:

```js
data.panchanga.tithi.name;
data.panchanga.tithi.paksha;
data.panchanga.tithi.endTime;
data.panchanga.nakshatra.name;
data.panchanga.yoga.name;
data.panchanga.karana.name;
data.panchanga.vara.name;
data.sunrise;
data.sunset;
```

The full response above includes every field for this endpoint. Sunrise and sunset are local `HH:mm` strings, or `"--:--"` if unavailable. Transition times can include `"Next Day"`; a clock value alone is not an unambiguous transition date. Daily Panchanga refers to the requested instant, not necessarily sunrise.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `date` | `string` |
| `dateBS` | `string` |
| `dateAD` | `string` |
| `location` | `object` |
| `jd` | `number` |
| `ayanamsa` | `object` |
| `lst` | `number` |
| `sunrise` | `string` |
| `sunset` | `string` |
| `panchanga` | `object` |
| `sunLong` | `number` |
| `moonLong` | `number` |

**Backend call:**

```js
const data = await getPanchanga({
  "date": "2083/09/05",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 2. Kundali

Natal chart, Lagna, planetary positions, Vimshottari timeline and Manglik status.

**नेपाली:** जन्म मिति, समय र स्थान दिएर लग्न तथा नौ ग्रहको स्थिति हेर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/kundali` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/kundali` |
| Suggested wrapper | `getKundali(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

Response schema: [KundaliResponse](#kundaliresponse).

Common field access:

```js
data.birthDateBS;
data.birthDateAD;
data.lagna.rashiName;
data.lagna.longitude;
data.lagna.degStr;
data.planets;
data.dashas;
data.manglik.isManglik;
data.manglik.score;
data.manglik.description;

const moon = data.planets.find(p => p.name === "Moon");
console.log(moon?.rashiName, moon?.nakshatra, moon?.pada);
```

The planets array includes Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn, Rahu and Ketu. Each planet has its sign, house, sidereal longitude, speed, retrograde status, nakshatra and pada. Chart drawing is the caller's responsibility.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `birthDate` | `string` |
| `birthDateBS` | `string` |
| `birthDateAD` | `string` |
| `jd` | `number` |
| `ayanamsa` | `number` |
| `lagna` | `object` |
| `planets` | `array` |
| `dashas` | `array` |
| `manglik` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "birthDate": "2000-01-01T06:30:00.000Z",
  "birthDateBS": "2056/09/17",
  "birthDateAD": "2000/01/01",
  "jd": 2451544.53125,
  "ayanamsa": 23.857062084060626,
  "lagna": {
    "longitude": 249.29032566985066,
    "rashi": 8,
    "rashiName": "धनु",
    "rashiEnglish": "धनु",
    "degStr": "9°17'"
  },
  "planets": [
    {
      "name": "Sun",
      "shortName": "Su",
      "longitude": 256.0453622943627,
      "rashi": 8,
      "rashiName": "धनु",
      "rashiEnglish": "धनु",
      "house": 1,
      "speed": 1.0191812557845878,
      "isRetrograde": false,
      "degStr": "16°2'",
      "nakshatra": "पूर्वाषाढा",
      "pada": 1
    }
  ],
  "dashas": [
    {
      "planet": "Rahu",
      "startDate": "2000-01-01T06:30:00.000Z",
      "endDate": "2008-04-19T04:40:20.346Z",
      "sub": [
        {
          "planet": "Rahu",
          "startDate": "2000-01-01T06:30:00.000Z",
          "endDate": "2001-03-30T21:49:33.052Z",
          "sub": [
            {
              "planet": "Rahu",
              "startDate": "2000-01-01T06:30:00.000Z",
              "endDate": "2000-03-09T11:11:55.957Z"
            }
          ]
        }
      ]
    }
  ],
  "manglik": {
    "isManglik": false,
    "score": 0,
    "description": "मङ्गल दोष छैन। मङ्गल भाव 3 मा शुभ स्थानमा अवस्थित छ।"
  }
}
```

</details>

**Backend call:**

```js
const data = await getKundali({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 3. Matching

Eight categories of compatibility and a total out of 36.

**नेपाली:** वर र कन्याको चन्द्र देशान्तरबाट ३६ गुणको मिलान गर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/matching` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/matching` |
| Suggested wrapper | `getMatching(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `boyMoonLong` | `number` | Yes | वरको sidereal Moon longitude, 0 ≤ value < 360 |
| `girlMoonLong` | `number` | Yes | कन्याको sidereal Moon longitude, 0 ≤ value < 360 |

**Request body — JSON:**

```json
{"boyMoonLong":123.45,"girlMoonLong":240.50}
```

Response schema:

```ts
type MatchingResponse = {
  score: number;
  maxScore: number;
  categories: Array<{
    name: string;
    maxPoints: number;
    obtainedPoints: number;
    description: string;
  }>;
  recommendation: string;
};
```

The maximum score is 36. The eight categories are Varna, Vashya, Tara, Yoni, Maitri, Gana, Bhakoot and Nadi, returned with Nepali descriptions.

Use `data.score`, `data.maxScore`, `data.categories` and `data.recommendation`.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `score` | `number` |
| `maxScore` | `number` |
| `categories` | `array` |
| `recommendation` | `string` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "score": 24,
  "maxScore": 36,
  "categories": [
    {
      "name": "वर्ण (वर्ग/कर्तव्य)",
      "maxPoints": 1,
      "obtainedPoints": 1,
      "description": "उत्कृष्ट मानसिक अनुकूलता र काम र कर्तव्य प्रति साझा दृष्टिकोण।"
    }
  ],
  "recommendation": "औसत, अनुकूल मिलान। सामान्य जीवनशैली र ज्योतिषीय उपचारको साथ अत्यधिक उपयुक्त।"
}
```

</details>

**Backend call:**

```js
const data = await getMatching({
  "boyMoonLong": 123.45,
  "girlMoonLong": 240.5
});
```

---

### 4. Full matching

Two natal charts, eight Kootas, Nadi, Bhakoot, Manglik and the detailed compatibility report.

**नेपाली:** दुवैको जन्म विवरणबाट नाडी, भकूट, मङ्गल दोष र विस्तृत मिलान।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/matching-full` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/matching-full` |
| Suggested wrapper | `getFullMatching(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `boy` | `object` | Yes | वरको पूरा जन्म विवरण |
| `boy.birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `boy.birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `boy.latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `boy.longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `boy.timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |
| `girl` | `object` | Yes | कन्याको पूरा जन्म विवरण |
| `girl.birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `girl.birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `girl.latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `girl.longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `girl.timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |
| `asOf` | `string` | No | Reference instant; ISO 8601 with Z or explicit offset. Defaults to current server time |

**Request body — JSON:**

```json
{
  "boy":{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75},
  "girl":{"birthDate":"2001-06-15","birthTime":"18:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75},
  "asOf":"2026-12-20T00:00:00Z"
}
```

`asOf` is optional. Returns the MatchingResponse fields plus both KundaliResponse objects and a detailed report.

```ts
type FullMatchingResponse = MatchingResponse & {
  boyChart: KundaliResponse;
  girlChart: KundaliResponse;
  report: {
    nadi: {
      boyNadi: string;
      girlNadi: string;
      boyGana: string;
      girlGana: string;
      nadiStatus: string;
      nadiDoshaFormed: boolean;
      nadiCancellationReason: string | null;
      nadiMessage: string;
    };
    bhakoot: {
      bhakootStatus: string;
      bhakootDoshaFormed: boolean;
      bhakootDoshaType: string;
      bhakootDiff: number;
      bhakootCancellationReason: string | null;
      bhakootMessage: string;
    };
    manglik: {
      boyManglikScore: number;
      girlManglikScore: number;
      boyManglikLvl: { label: string; text: string };
      girlManglikLvl: { label: string; text: string };
      isBoyLagnaManglik: boolean;
      isGirlLagnaManglik: boolean;
      isBoyMoonManglik: boolean;
      isGirlMoonManglik: boolean;
      isBoyVenusManglik: boolean;
      isGirlVenusManglik: boolean;
      boyHasCancelled: boolean;
      girlHasCancelled: boolean;
      marsStatus: string;
      marsCancellationReason: string | null;
      marsMessage: string;
    };
    seventhHouse: { boy: SeventhHouse; girl: SeventhHouse };
    factors: { boyVenusDesc: string; girlJupiterDesc: string };
    navamsa: { boy: NavamsaReport; girl: NavamsaReport };
    dasha: {
      boy: { mahadasha: string; antardasha: string };
      girl: { mahadasha: string; antardasha: string };
      compatibility: { rating: string; desc: string };
    };
    overall: {
      totalScore: number;
      scoreLvl: string;
      matchConditionsMet: number;
      finalStatus: string;
      finalConclusion: string;
    };
  };
};

type SeventhHouse = {
  rashiName: string;
  lordName: string;
  lordHouse?: number;
  planetsIn7: string[];
  aspects: string[];
  rating: string;
  desc: string;
};

type NavamsaReport = {
  lagnaRashi: string;
  sevenRashi: string;
  sevenLord: string;
  planetsIn7: string[];
  rating: string;
  desc: string;
};
```

Examples: `data.report.nadi.nadiDoshaFormed`, `data.report.overall.finalConclusion`, `data.boyChart.lagna.rashiName`.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `score` | `number` |
| `maxScore` | `number` |
| `categories` | `array` |
| `recommendation` | `string` |
| `boyChart` | `object` |
| `girlChart` | `object` |
| `report` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "score": 19,
  "maxScore": 36,
  "categories": [
    {
      "name": "वर्ण (वर्ग/कर्तव्य)",
      "maxPoints": 1,
      "obtainedPoints": 0,
      "description": "काम र जीवनशैलीको अभिमुखीकरणमा सामान्य भिन्नता।"
    }
  ],
  "recommendation": "औसत, अनुकूल मिलान। सामान्य जीवनशैली र ज्योतिषीय उपचारको साथ अत्यधिक उपयुक्त।",
  "boyChart": {
    "birthDate": "2000-01-01T06:30:00.000Z",
    "birthDateBS": "2056/09/17",
    "birthDateAD": "2000/01/01",
    "jd": 2451544.53125,
    "ayanamsa": 23.857062084060626,
    "lagna": {
      "longitude": 249.29032566985066,
      "rashi": 8,
      "rashiName": "धनु",
      "rashiEnglish": "धनु",
      "degStr": "9°17'"
    },
    "planets": [
      {
        "name": "Sun",
        "shortName": "Su",
        "longitude": 256.0453622943627,
        "rashi": 8,
        "rashiName": "धनु",
        "rashiEnglish": "धनु",
        "house": 1,
        "speed": 1.0191812557845878,
        "isRetrograde": false,
        "degStr": "16°2'",
        "nakshatra": "पूर्वाषाढा",
        "pada": 1
      }
    ],
    "dashas": [
      {
        "planet": "Rahu",
        "startDate": "2000-01-01T06:30:00.000Z",
        "endDate": "2008-04-19T04:40:20.346Z",
        "sub": [
          {
            "planet": "Rahu",
            "startDate": "2000-01-01T06:30:00.000Z",
            "endDate": "2001-03-30T21:49:33.052Z",
            "sub": [
              {
                "planet": "Rahu",
                "startDate": "2000-01-01T06:30:00.000Z",
                "endDate": "2000-03-09T11:11:55.957Z"
              }
            ]
          }
        ]
      }
    ],
    "manglik": {
      "isManglik": false,
      "score": 0,
      "description": "मङ्गल दोष छैन। मङ्गल भाव 3 मा शुभ स्थानमा अवस्थित छ।"
    }
  },
  "girlChart": {
    "birthDate": "2001-06-15T18:30:00.000Z",
    "birthDateBS": "2058/03/01",
    "birthDateAD": "2001/06/15",
    "jd": 2452076.03125,
    "ayanamsa": 23.87737643568107,
    "lagna": {
      "longitude": 234.7090449973531,
      "rashi": 7,
      "rashiName": "वृश्चिक",
      "rashiEnglish": "वृश्चिक",
      "degStr": "24°42'"
    },
    "planets": [
      {
        "name": "Sun",
        "shortName": "Su",
        "longitude": 60.59051507036,
        "rashi": 2,
        "rashiName": "मिथुन",
        "rashiEnglish": "मिथुन",
        "house": 8,
        "speed": 0.9548916932772471,
        "isRetrograde": false,
        "degStr": "0°35'",
        "nakshatra": "मृगशिरा",
        "pada": 3
      }
    ],
    "dashas": [
      {
        "planet": "Saturn",
        "startDate": "2001-06-15T18:30:00.000Z",
        "endDate": "2002-03-18T03:19:29.393Z",
        "sub": [
          {
            "planet": "Saturn",
            "startDate": "2001-06-15T18:30:00.000Z",
            "endDate": "2001-07-29T08:53:50.153Z",
            "sub": [
              {
                "planet": "Saturn",
                "startDate": "2001-06-15T18:30:00.000Z",
                "endDate": "2001-06-22T16:10:46.441Z"
              }
            ]
          }
        ]
      }
    ],
    "manglik": {
      "isManglik": true,
      "score": 1,
      "description": "मङ्गल भाव 1 मा भएको हुनाले सामान्य (आंशिक) मङ्गल दोष देखिन्छ। परम्परागत विधिद्वारा यसको सजिलै समाधान गर्न सकिन्छ।"
    }
  },
  "report": {
    "nadi": {
      "boyNadi": "Antya",
      "girlNadi": "Antya",
      "boyGana": "Deva",
      "girlGana": "Rakshasa",
      "nadiStatus": "dosha_active",
      "nadiDoshaFormed": true,
      "nadiCancellationReason": null,
      "nadiMessage": "वर र कन्या दुवैको नाडी अन्त्य भएकाले नाडी दोष सक्रिय छ। यसले स्वास्थ्य कष्ट र सन्तान सुखमा बाधा पुर्याउन सक्छ। महामृत्युञ्जय साधना तथा नाडी दोष निवारण पूजा उपयुक्त हुन्छ।"
    },
    "bhakoot": {
      "bhakootStatus": "dosha_active",
      "bhakootDoshaFormed": true,
      "bhakootDoshaType": "षडष्टक (६-८) भकूट दोष",
      "bhakootDiff": 5,
      "bhakootCancellationReason": null,
      "bhakootMessage": "चन्द्र राशिको षडष्टक (६-८) भकूट दोष सम्बन्धले भकूट दोष बनेको छ। यसले स्वास्थ्य कष्ट वा गृहकलह निम्त्याउन सक्छ।"
    },
    "manglik": {
      "boyManglikScore": 1,
      "girlManglikScore": 2,
      "boyManglikLvl": {
        "label": "दोष छैन",
        "text": "लग्न कुण्डलीबाट मङ्गल दोष देखिँदैन।"
      },
      "girlManglikLvl": {
        "label": "मध्यम",
        "text": "मध्यम स्तरको लग्न मङ्गल दोष।"
      },
      "isBoyLagnaManglik": false,
      "isGirlLagnaManglik": true,
      "isBoyMoonManglik": false,
      "isGirlMoonManglik": false,
      "isBoyVenusManglik": true,
      "isGirlVenusManglik": true,
      "boyHasCancelled": false,
      "girlHasCancelled": true,
      "marsStatus": "cancelled",
      "marsCancellationReason": "कन्याको कुण्डलीमा मङ्गल दोष देखिए पनि मङ्गल आफ्नै राशि (वृश्चिक) वा उच्च राशि (मकर) मा रहेको र मङ्गलमा देवगुरु बृहस्पतिको बलियो शुभ दृष्टि वा युति प्रभाव रहेको हुनाले परम्परागत प्रमाणित शास्त्रीय नियमअनुसार दोषभंग/परिहार लागू भएको छ र वर दोषमुक्त छ।",
      "marsMessage": "एकतर्फी मङ्गल दोष देखिए पनि कन्यामा दोषभंग नियम पूर्ण रूपमा लागू भएकाले र वर पूर्ण रूपमा दोषमुक्त रहेकाले वैवाहिक सुखमा मङ्गलको कुनै नकारात्मक प्रभाव रहने छैन।"
    },
    "seventhHouse": {
      "boy": {
        "rashiName": "मिथुन",
        "lordName": "बुध",
        "lordHouse": 1,
        "planetsIn7": [],
        "aspects": [
          "सूर्य"
        ],
        "rating": "मध्यम",
        "desc": "विवाह भाव सामान्य र मध्यम छ, जीवनसाथीसँगको सम्बन्ध कर्तव्यनिष्ठ र सुखद रहनेछ।"
      },
      "girl": {
        "rashiName": "वृष",
        "lordName": "शुक्र",
        "lordHouse": 6,
        "planetsIn7": [
          "गुरु"
        ],
        "aspects": [
          "मङ्गल"
        ],
        "rating": "चुनौतीपूर्ण",
        "desc": "सप्तम भावमा क्रूर ग्रहहरूको प्रभाव भएकाले आपसी समझदारीमा बढी मिहिनेत र संवेदनशीलता आवश्यक पर्दछ।"
      }
    },
    "factors": {
      "boyVenusDesc": "वरको कुण्डलीमा शुक्र मध्यम वा कमजोर भावमा छन्, जसले गर्दा आपसी सम्बन्धमा बढी समझदारी र धैर्य राख्नु राम्रो हुन्छ।",
      "girlJupiterDesc": "कन्याको कुण्डलीमा वैवाहिक सौभाग्यका कारक गुरु ग्रह बलियो स्थानमा छन्, जसले जीवनमा स्थिरता र मर्यादा प्रदान गर्छ।"
    },
    "navamsa": {
      "boy": {
        "lagnaRashi": "मिथुन",
        "sevenRashi": "धनु",
        "sevenLord": "गुरु",
        "planetsIn7": [],
        "rating": "मध्यम",
        "desc": "नवमांश कुण्डली मध्यम छ, कर्तव्य र स्नेहको राम्रो सन्तुलन रहने सङ्केत गर्दछ।"
      },
      "girl": {
        "lagnaRashi": "कुम्भ",
        "sevenRashi": "सिंह",
        "sevenLord": "सूर्य",
        "planetsIn7": [
          "शुक्र"
        ],
        "rating": "अनुकूल",
        "desc": "नवमांश (D9) कुण्डली अत्यन्त बलियो र शुभ छ, जसले दाम्पत्य जीवनमा दिगो स्थायित्व र सुखमय सुख दिनेछ।"
      }
    },
    "dasha": {
      "boy": {
        "mahadasha": "Saturn",
        "antardasha": "Saturn"
      },
      "girl": {
        "mahadasha": "Venus",
        "antardasha": "Venus"
      },
      "compatibility": {
        "rating": "मध्यम",
        "desc": "एक पक्षको अनुकूल र अर्को पक्षको मध्यम समय चलिरहेकाले जीवन मध्यम र मिश्रित रहनेछ, समयको गतिसँगै जीवन सहज बन्दै जानेछ।"
      }
    },
    "overall": {
      "totalScore": 19,
      "scoreLvl": "राम्रो",
      "matchConditionsMet": 2,
      "finalStatus": "care",
      "finalConclusion": "थप सावधानी र सुयोग्य ज्योतिषीय परामर्श आवश्यक! अष्टकूट गुण सङ्ख्या न्यून छ वा केही गम्भीर दोषहरू सक्रिय छन्। विवाह अगाडि योग्य ज्योतिषीसँग प्रत्यक्ष परामर्श लिई ग्रह दशाको प्रत्यक्ष निदान गराउनु उपयुक्त हुन्छ।"
    }
  }
}
```

</details>

**Backend call:**

```js
const data = await getFullMatching({
  "boy": {
    "birthDate": "2000-01-01",
    "birthTime": "06:30",
    "latitude": 27.7172,
    "longitude": 85.324,
    "timezoneOffset": 5.75
  },
  "girl": {
    "birthDate": "2001-06-15",
    "birthTime": "18:30",
    "latitude": 27.7172,
    "longitude": 85.324,
    "timezoneOffset": 5.75
  },
  "asOf": "2026-12-20T00:00:00Z"
});
```

---

### 5. Dasha

Full dasha timelines and active period summaries.

**नेपाली:** विंशोत्तरी, त्रिभागी र योगिनी दशाको समयावधि र हालको दशा हेर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/dasha` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/dasha` |
| Suggested wrapper | `getDasha(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |
| `asOf` | `string` | No | Reference instant; ISO 8601 with Z or explicit offset. Defaults to current server time |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75,"asOf":"2026-12-20T00:00:00Z"}
```

`asOf` is optional. Response:

```ts
type DashaResponse = {
  vimshottari: DashaPeriod[];
  trivagi: DashaPeriod[];
  yogini: YoginiPeriod[];
  asOf: string;
  active: {
    vimshottari: ActiveVimshottari;
    trivagi: ActiveTrivagi;
    yogini: ActiveYogini;
  };
};
```

See [shared dasha types](#dasha-types) for all nested fields. Timeline `sub` arrays represent successive nested periods (Vimshottari includes Mahadasha → Antardasha → Pratyantardasha; the other timelines include Mahadasha and Antardasha).

```js
data.vimshottari[0].planet;
data.vimshottari[0].sub?.[0].planet;
data.active.vimshottari.mahadasha?.nepaliName;
data.active.vimshottari.antardasha?.endDateBS;
data.active.trivagi.summaryText;
data.active.yogini.currentYogini;
```

Active period objects can be null outside the represented timeline. The active Yogini summary has a known naming inconsistency; use the timeline's `planet` and `nepName` fields for display when needed.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `vimshottari` | `array` |
| `trivagi` | `array` |
| `yogini` | `array` |
| `asOf` | `string` |
| `active` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "vimshottari": [
    {
      "planet": "Rahu",
      "startDate": "2000-01-01T06:30:00.000Z",
      "endDate": "2008-04-19T04:40:20.346Z",
      "sub": [
        {
          "planet": "Rahu",
          "startDate": "2000-01-01T06:30:00.000Z",
          "endDate": "2001-03-30T21:49:33.052Z",
          "sub": [
            {
              "planet": "Rahu",
              "startDate": "2000-01-01T06:30:00.000Z",
              "endDate": "2000-03-09T11:11:55.957Z"
            }
          ]
        }
      ]
    }
  ],
  "trivagi": [
    {
      "planet": "Rahu",
      "startDate": "2000-01-01T06:30:00.000Z",
      "endDate": "2002-10-07T13:53:26.782Z",
      "sub": [
        {
          "planet": "Rahu",
          "startDate": "2000-01-01T06:30:00.000Z",
          "endDate": "2000-05-31T19:36:31.017Z"
        }
      ]
    }
  ],
  "yogini": [
    {
      "planet": "Pingala",
      "nepName": "पिङ्गला",
      "planetRuler": "Sun",
      "startDate": "2000-01-01T06:30:00.000Z",
      "endDate": "2000-12-03T00:57:48.927Z",
      "sub": [
        {
          "planet": "Pingala",
          "nepName": "पिङ्गला",
          "planetRuler": "Sun",
          "startDate": "2000-01-01T06:30:00.000Z",
          "endDate": "2000-01-19T23:31:32.718Z"
        }
      ]
    }
  ],
  "asOf": "2026-12-20T00:00:00.000Z",
  "active": {
    "vimshottari": {
      "mahadasha": {
        "planet": "Saturn",
        "nepaliName": "शनि",
        "startDate": "2024-04-19",
        "endDate": "2043-04-19",
        "startDateBS": "2081/01/07",
        "endDateBS": "2100/01/06"
      },
      "antardasha": {
        "planet": "Saturn",
        "nepaliName": "शनि",
        "startDate": "2024-04-19",
        "endDate": "2027-04-22",
        "startDateBS": "2081/01/07",
        "endDateBS": "2084/01/09"
      },
      "pratyantardasha": {
        "planet": "Jupiter",
        "nepaliName": "गुरु",
        "startDate": "2026-11-27",
        "endDate": "2027-04-22"
      },
      "nextAntardasha": {
        "planet": "Mercury",
        "nepaliName": "बुध",
        "startDate": "2027-04-22",
        "startDateBS": "2084/01/09"
      },
      "summaryText": "हाल चलिरहेको विंशोत्तरी दशा: शनि महादशा अन्तर्गत शनि अन्तर्दशा (गुरु प्रत्यन्तर्दशा)। समाप्ति: 2084/01/09 (ई.सं. 2027-04-22)"
    },
    "trivagi": {
      "mahadasha": {
        "planet": "Venus",
        "nepaliName": "शुक्र",
        "startDateBS": "2079/02/24",
        "endDateBS": "2085/10/23"
      },
      "antardasha": {
        "planet": "Saturn",
        "nepaliName": "शनि",
        "startDateBS": "2083/06/01",
        "endDateBS": "2084/06/21"
      },
      "summaryText": "हाल चलिरहेको त्रिभागी दशा: शुक्र त्रिभागी महादशा अन्तर्गत शनि अन्तर्दशा (2083/06/01 देखि 2084/06/21)"
    },
    "yogini": {
      "currentYogini": "undefined (राहु)",
      "currentAntar": "undefined (राहु)",
      "summaryText": "हाल चलिरहेको योगिनी दशा: undefined महादशा अन्तर्गत undefined अन्तर्दशा (2082/08/18 देखि 2084/05/28)"
    }
  }
}
```

</details>

**Backend call:**

```js
const data = await getDasha({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75,
  "asOf": "2026-12-20T00:00:00Z"
});
```

---

### 6. Gochar

Current transits relative to the natal ascendant and Moon sign.

**नेपाली:** लग्न र चन्द्र राशिको index बाट हालको गोचर, साढेसाती र गुरु गोचर निकाल्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/gochar` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/gochar` |
| Suggested wrapper | `getGochar(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `lagnaRashi` | `integer` | Yes | लग्न राशि index 0–11 (Aries = 0) |
| `moonRashi` | `integer` | Yes | चन्द्र राशि index 0–11 (Aries = 0) |
| `asOf` | `string` | No | Reference instant; ISO 8601 with Z or explicit offset. Defaults to current server time |

**Request body — JSON:**

```json
{"lagnaRashi":2,"moonRashi":4,"asOf":"2026-12-20T00:00:00Z"}
```

`asOf` is optional. Response schema: [GocharResponse](#gocharresponse).

To calculate transits using a Kundali instead of hardcoded indices:

```js
const chart = await getKundali(birthInput);
const moon = chart.planets.find(p => p.name === "Moon");

const gochar = await getGochar({
  lagnaRashi: chart.lagna.rashi,
  moonRashi: moon.rashi
});
```

Key fields: `data.planets`, `data.sadeSati`, `data.guruGochar`, `data.rahuKetuGochar`.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `asOfDate` | `string` |
| `asOfDateBS` | `string` |
| `planets` | `array` |
| `sadeSati` | `object` |
| `guruGochar` | `object` |
| `rahuKetuGochar` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "asOfDate": "2026-12-20",
  "asOfDateBS": "2083/09/05",
  "planets": [
    {
      "name": "Sun",
      "nepaliName": "सूर्य",
      "longitude": 243.48882644238424,
      "rashi": 8,
      "rashiName": "धनु",
      "rashiEnglish": "धनु",
      "degStr": "3°29'",
      "nakshatra": "मूल",
      "pada": 2,
      "speed": 1.0180831189549622,
      "isRetrograde": false,
      "houseFromLagna": 7,
      "houseFromMoon": 5,
      "transitSignificance": "सूर्य गोचर भाव 5 (सामान्य प्रभाव)"
    }
  ],
  "sadeSati": {
    "isActive": true,
    "phase": "अष्टम शनि (अष्टम भाव ढैया)",
    "description": "शनिको अष्टम भावको अढैया चलिरहेको छ। अचानक आउने बाधा, विवाद, वाहन चलाउँदा र स्वास्थ्यमा विशेष सतर्कता अपनाउनु आवश्यक छ।"
  },
  "guruGochar": {
    "houseFromMoon": 1,
    "isAuspicious": false,
    "description": "बृहस्पति (गुरु) जन्म राशिबाट 1औं भावमा गोचर गर्दै हुनुहुन्छ। नियमित अध्ययन, धर्म र गुरुको आशीर्वादले अनुकूलता दिलाउँछ।"
  },
  "rahuKetuGochar": {
    "rahuHouseFromMoon": 6,
    "ketuHouseFromMoon": 12,
    "description": "राहु जन्म राशिबाट 6औं भावमा र केतु 12औं भावमा गोचर गर्दै हुनुहुन्छ।"
  }
}
```

</details>

**Backend call:**

```js
const data = await getGochar({
  "lagnaRashi": 2,
  "moonRashi": 4,
  "asOf": "2026-12-20T00:00:00Z"
});
```

---

### 7. Profile

Combined natal chart, transit details and active dasha summaries.

**नेपाली:** जन्म कुण्डली, हालको दशा र गोचर एउटै response मा प्राप्त गर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/profile` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/profile` |
| Suggested wrapper | `getProfile(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |
| `asOf` | `string` | No | Reference instant; ISO 8601 with Z or explicit offset. Defaults to current server time |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75,"asOf":"2026-12-20T00:00:00Z"}
```

Optional `asOf`. Response:

```ts
type ProfileResponse = {
  natalChart: KundaliResponse;
  gochar: GocharResponse;
  activeVimshottari: ActiveVimshottari;
  activeTrivagi: ActiveTrivagi;
  activeYogini: ActiveYogini;
};
```

This combines a natal chart, transits and active dasha summaries. It does not replace the full `/api/dasha` timeline endpoint or the separate dosha/yoga and divisional-chart endpoints.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `natalChart` | `object` |
| `gochar` | `object` |
| `activeVimshottari` | `object` |
| `activeTrivagi` | `object` |
| `activeYogini` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "natalChart": {
    "birthDate": "2000-01-01T06:30:00.000Z",
    "birthDateBS": "2056/09/17",
    "birthDateAD": "2000/01/01",
    "jd": 2451544.53125,
    "ayanamsa": 23.857062084060626,
    "lagna": {
      "longitude": 249.29032566985066,
      "rashi": 8,
      "rashiName": "धनु",
      "rashiEnglish": "धनु",
      "degStr": "9°17'"
    },
    "planets": [
      {
        "name": "Sun",
        "shortName": "Su",
        "longitude": 256.0453622943627,
        "rashi": 8,
        "rashiName": "धनु",
        "rashiEnglish": "धनु",
        "house": 1,
        "speed": 1.0191812557845878,
        "isRetrograde": false,
        "degStr": "16°2'",
        "nakshatra": "पूर्वाषाढा",
        "pada": 1
      }
    ],
    "dashas": [
      {
        "planet": "Rahu",
        "startDate": "2000-01-01T06:30:00.000Z",
        "endDate": "2008-04-19T04:40:20.346Z",
        "sub": [
          {
            "planet": "Rahu",
            "startDate": "2000-01-01T06:30:00.000Z",
            "endDate": "2001-03-30T21:49:33.052Z",
            "sub": [
              {
                "planet": "Rahu",
                "startDate": "2000-01-01T06:30:00.000Z",
                "endDate": "2000-03-09T11:11:55.957Z"
              }
            ]
          }
        ]
      }
    ],
    "manglik": {
      "isManglik": false,
      "score": 0,
      "description": "मङ्गल दोष छैन। मङ्गल भाव 3 मा शुभ स्थानमा अवस्थित छ।"
    }
  },
  "gochar": {
    "asOfDate": "2026-12-20",
    "asOfDateBS": "2083/09/05",
    "planets": [
      {
        "name": "Sun",
        "nepaliName": "सूर्य",
        "longitude": 243.48882644238424,
        "rashi": 8,
        "rashiName": "धनु",
        "rashiEnglish": "धनु",
        "degStr": "3°29'",
        "nakshatra": "मूल",
        "pada": 2,
        "speed": 1.0180831189549622,
        "isRetrograde": false,
        "houseFromLagna": 1,
        "houseFromMoon": 3,
        "transitSignificance": "सूर्यको शुभ गोचर (भाव 3: मान-प्रतिष्ठा, सरकारी कार्यमा सफलता)"
      }
    ],
    "sadeSati": {
      "isActive": false,
      "phase": "छैन (निष्क्रिय)",
      "description": "हाल शनिको साढेसाती वा अढैया चलिरहेको छैन।"
    },
    "guruGochar": {
      "houseFromMoon": 11,
      "isAuspicious": true,
      "description": "बृहस्पति (गुरु) जन्म राशिबाट 11औं भावमा अत्यन्त शुभ स्थानमा गोचर गर्दै हुनुहुन्छ। यसले भाग्योदय, ज्ञान, प्रतिष्ठा, विवाह/सन्तान सुख र कार्य सिद्धि गराउँछ।"
    },
    "rahuKetuGochar": {
      "rahuHouseFromMoon": 4,
      "ketuHouseFromMoon": 10,
      "description": "राहु जन्म राशिबाट 4औं भावमा र केतु 10औं भावमा गोचर गर्दै हुनुहुन्छ।"
    }
  },
  "activeVimshottari": {
    "mahadasha": {
      "planet": "Saturn",
      "nepaliName": "शनि",
      "startDate": "2024-04-19",
      "endDate": "2043-04-19",
      "startDateBS": "2081/01/07",
      "endDateBS": "2100/01/06"
    },
    "antardasha": {
      "planet": "Saturn",
      "nepaliName": "शनि",
      "startDate": "2024-04-19",
      "endDate": "2027-04-22",
      "startDateBS": "2081/01/07",
      "endDateBS": "2084/01/09"
    },
    "pratyantardasha": {
      "planet": "Jupiter",
      "nepaliName": "गुरु",
      "startDate": "2026-11-27",
      "endDate": "2027-04-22"
    },
    "nextAntardasha": {
      "planet": "Mercury",
      "nepaliName": "बुध",
      "startDate": "2027-04-22",
      "startDateBS": "2084/01/09"
    },
    "summaryText": "हाल चलिरहेको विंशोत्तरी दशा: शनि महादशा अन्तर्गत शनि अन्तर्दशा (गुरु प्रत्यन्तर्दशा)। समाप्ति: 2084/01/09 (ई.सं. 2027-04-22)"
  },
  "activeTrivagi": {
    "mahadasha": {
      "planet": "Venus",
      "nepaliName": "शुक्र",
      "startDateBS": "2079/02/24",
      "endDateBS": "2085/10/23"
    },
    "antardasha": {
      "planet": "Saturn",
      "nepaliName": "शनि",
      "startDateBS": "2083/06/01",
      "endDateBS": "2084/06/21"
    },
    "summaryText": "हाल चलिरहेको त्रिभागी दशा: शुक्र त्रिभागी महादशा अन्तर्गत शनि अन्तर्दशा (2083/06/01 देखि 2084/06/21)"
  },
  "activeYogini": {
    "currentYogini": "undefined (राहु)",
    "currentAntar": "undefined (राहु)",
    "summaryText": "हाल चलिरहेको योगिनी दशा: undefined महादशा अन्तर्गत undefined अन्तर्दशा (2082/08/18 देखि 2084/05/28)"
  }
}
```

</details>

**Backend call:**

```js
const data = await getProfile({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75,
  "asOf": "2026-12-20T00:00:00Z"
});
```

---

### 8. Dosha and yoga

Check all 29 doshas and 20 yogas, including causes and status.

**नेपाली:** २९ दोष र २० योगमध्ये कुन बनेको छ, नियम र विवरण हेर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/dosha-yoga` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/dosha-yoga` |
| Suggested wrapper | `getDoshaYoga(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

Response:

```ts
type DoshaYogaResponse = {
  doshas: Array<{
    name: string;
    isFormed: boolean;
    statusText: string;
    severity: string;
    causes: string[];
    rule: string;
    effects: string;
    cancellation: string | null;
    remedies: string[];
  }>;
  yogas: Array<{
    name: string;
    isFormed: boolean;
    statusText: string;
    type: string;
    causes: string[];
    rule: string;
    effects: string;
    remedies: string[];
  }>;
};
```

The array includes all 29 dosha records and all 20 yoga records, including records that are not formed. Filter with:

```js
const formedDoshas = data.doshas.filter(d => d.isFormed);
const formedYogas = data.yogas.filter(y => y.isFormed);
```

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `doshas` | `array` |
| `yogas` | `array` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "doshas": [
    {
      "name": "१. मङ्गल दोष (Kuja Dosha)",
      "isFormed": true,
      "statusText": "आंशिक मङ्गल दोष",
      "severity": "medium",
      "causes": [
        "शुक्र कुण्डलीबाट ४ औं भावमा मङ्गल अवस्थित छ।"
      ],
      "rule": "जन्म लग्न, चन्द्र लग्न, वा शुक्रबाट मङ्गल ग्रह १, ४, ७, ८, वा १२ औं भावमा अवस्थित हुँदा मङ्गल दोष वा कुज दोष सिर्जना हुन्छ।",
      "effects": "विवाहमा ढिलाइ, वैवाहिक जीवनमा कलह, असमझदारी र जीवनसाथीको स्वास्थ्यमा प्रतिकूल असर पर्न सक्छ।",
      "cancellation": null,
      "remedies": [
        "मङ्गलवारको व्रत बस्ने र हनुमान चालिसाको नियमित पाठ गर्ने।"
      ]
    }
  ],
  "yogas": [
    {
      "name": "१. गजकेसरी योग (Gajakesari)",
      "isFormed": true,
      "statusText": "बनेको छ",
      "type": "major",
      "causes": [
        "चन्द्रमा कुण्डलीको ११ औं भावमा छ र देवगुरु बृहस्पति ५ औं भावमा छ (चन्द्रमाबाट ७ औं भाव, जुन केन्द्र हो)।"
      ],
      "rule": "चन्द्रमाबाट देवगुरु बृहस्पति केन्द्र भाव (१, ४, ७, १० औं) मा हुँदा गजकेसरी योग बन्छ।",
      "effects": "व्यक्ति बौद्धिक, प्रतिष्ठित, धन-धान्यले युक्त, परोपकारी, शत्रुमाथि विजयी र समाजमा सम्मानित हुन्छ।",
      "remedies": [
        "देवगुरु बृहस्पतिको आराधना वा जप गर्ने।"
      ]
    }
  ]
}
```

</details>

**Backend call:**

```js
const data = await getDoshaYoga({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 9. Divisional charts

Navamsa (D9) and Dashamsa (D10) sign and house placements.

**नेपाली:** D9 र D10 का ग्रह, राशि र भाव निकाल्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/divisional-charts` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/divisional-charts` |
| Suggested wrapper | `getDivisionalCharts(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

Response:

```ts
type DivisionalChart = {
  lagnaRashi: number;
  planets: Array<{
    name: string;
    rashi: number;
    house: number;
    rashiName: string;
  }>;
};

type DivisionalChartsResponse = {
  d9: DivisionalChart;
  d10: DivisionalChart;
};
```

D9 is Navamsa; D10 is Dashamsa. Rashi indices are zero-based; houses start at 1.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `d9` | `object` |
| `d10` | `object` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "d9": {
    "lagnaRashi": 2,
    "planets": [
      {
        "name": "Sun",
        "rashi": 4,
        "house": 3,
        "rashiName": "सिंह"
      }
    ]
  },
  "d10": {
    "lagnaRashi": 11,
    "planets": [
      {
        "name": "Sun",
        "rashi": 1,
        "house": 3,
        "rashiName": "वृष"
      }
    ]
  }
}
```

</details>

**Backend call:**

```js
const data = await getDivisionalCharts({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 10. Birth details

Jatak Bibaran, birth Panchanga, naming syllable and related values.

**नेपाली:** नामकरण अक्षर, जन्म नक्षत्र, राशि र १८ जातक विवरण।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/birth-details` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/birth-details` |
| Suggested wrapper | `getBirthDetails(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `birthDate` | `string` | Yes | जन्म मिति — BS or AD date only |
| `birthTime` | `string` | Yes | जन्म समय — local 24-hour HH:mm |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"birthDate":"2000-01-01","birthTime":"06:30","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

Response:

```ts
type BirthDetailsResponse = {
  jatak: Array<{ label: string; value: string }>;
  panchanga: PanchangaElements;
  moonRashi: number;
  moonRashiName: string;
  nakshatra: string;
  pada: number;
  namingLetter: string;
  yoni: string;
  asana: string;
};
```

The 18 Jatak labels are सूर्योदय, सूर्यास्त, जन्म दिन, जन्म तिथि, जन्म योग, जन्म करण, जन्म राशि, जन्म नक्षत्र, लग्न, लग्न नक्षत्र, नामकरण अक्षर, वर्ण, जन्म वैश्य, योनी, गण, नाडी, आसन and इष्ट देव.

```js
for (const item of data.jatak) {
  console.log(item.label, item.value);
}
```

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `jatak` | `array` |
| `panchanga` | `object` |
| `moonRashi` | `number` |
| `moonRashiName` | `string` |
| `nakshatra` | `string` |
| `pada` | `number` |
| `namingLetter` | `string` |
| `yoni` | `string` |
| `asana` | `string` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "jatak": [
    {
      "label": "सूर्योदय",
      "value": "६:५४ AM"
    }
  ],
  "panchanga": {
    "tithi": 25,
    "nakshatra": 15,
    "yoga": 7,
    "karana": 49,
    "sunLong": 256.0453622943627,
    "moonLong": 193.8531723669686
  },
  "moonRashi": 6,
  "moonRashiName": "तुला",
  "nakshatra": "स्वाती",
  "pada": 3,
  "namingLetter": "रो",
  "yoni": "व्याघ्र (बाघ)",
  "asana": "काठ"
}
```

</details>

**Backend call:**

```js
const data = await getBirthDetails({
  "birthDate": "2000-01-01",
  "birthTime": "06:30",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 11. Monthly Panchanga

Sunrise-based daily Panchanga rows for a selected BS month.

**नेपाली:** विक्रम संवत्को महिना छानेर प्रत्येक दिनको पञ्चाङ्ग हेर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/monthly-panchanga` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/monthly-panchanga` |
| Suggested wrapper | `getMonthlyPanchanga(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `bsYear` | `integer` | Yes | विक्रम संवत् वर्ष; 1900–2200 |
| `bsMonth` | `integer` | Yes | BS month number (1–12) |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |

**Request body — JSON:**

```json
{"bsYear":2083,"bsMonth":9,"latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75}
```

Response:

```ts
type MonthlyPanchangaResponse = {
  bsYear: number;
  bsMonth: number;
  location: Location;
  expectedDays: number;
  approximateCalendar: boolean;
  rows: Array<{
    day: number;
    weekday: number;
    weekdayNameAbbr: string;
    tithiNum: string;
    tithiPaksha: string;
    tithiNameAbbr: string;
    isShukla: boolean;
    tithiGhatiPala: string;
    tithiEndTime: string;
    nakshatraAbbr: string;
    nakGhatiPala: string;
    nakEndTime: string;
    yogaAbbr: string;
    yogaGhatiPala: string;
    yogaEndTime: string;
    karanaAbbr: string;
    karanaGhatiPala: string;
    karanaEndTime: string;
    specialYoga: string;
    moonRashiName: string;
    dinamanStr: string;
    sunriseStr: string;
    sunsetStr: string;
    tarikDay: string;
  }>;
};
```

Each row represents one day in the BS month based on the sunrise-based daily calculation. Formatted time, ghati-pala fields and special yoga labels are display strings.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `bsYear` | `number` |
| `bsMonth` | `number` |
| `location` | `object` |
| `rows` | `array` |
| `expectedDays` | `number` |
| `approximateCalendar` | `boolean` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "bsYear": 2083,
  "bsMonth": 9,
  "location": {
    "latitude": 27.7172,
    "longitude": 85.324,
    "timezoneOffset": 5.75
  },
  "rows": [
    {
      "day": 1,
      "weekday": 3,
      "weekdayNameAbbr": "बु.",
      "tithiNum": "शु.स.",
      "tithiPaksha": "शु.",
      "tithiNameAbbr": "स.",
      "isShukla": true,
      "tithiGhatiPala": "३८/३",
      "tithiEndTime": "२२:००",
      "nakshatraAbbr": "श.",
      "nakGhatiPala": "१८/२३",
      "nakEndTime": "१४:०८",
      "yogaAbbr": "व.",
      "yogaGhatiPala": "१९/२४",
      "yogaEndTime": "१४:३२",
      "karanaAbbr": "ग.",
      "karanaGhatiPala": "३१/३९",
      "karanaEndTime": "१९:२६",
      "specialYoga": "सौम्य",
      "moonRashiName": "कुम्भ",
      "dinamanStr": "२५/५९",
      "sunriseStr": "६:४७",
      "sunsetStr": "१७:१०",
      "tarikDay": "१६"
    }
  ],
  "expectedDays": 29,
  "approximateCalendar": false
}
```

</details>

**Backend call:**

```js
const data = await getMonthlyPanchanga({
  "bsYear": 2083,
  "bsMonth": 9,
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75
});
```

---

### 12. Annual Muhurta

Fixed BS 2083 ceremony reference dates; not a computed future calendar.

**नेपाली:** २०८३ सालको निश्चित मुहूर्त सूची; अन्य वर्ष उपलब्ध छैन।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/annual-muhurta` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/annual-muhurta` |
| Suggested wrapper | `getAnnualMuhurta(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `type` | `string` | Yes | संस्कारको प्रकार; marriage, bratabandha, grihapravesh, naming |
| `bsYear` | `integer` | No | विक्रम संवत् वर्ष; fixed 2083 only (default 2083) |

**Request body — JSON:**

```json
{"type":"marriage","bsYear":2083}
```

Supported types: marriage, bratabandha, grihapravesh, naming. The optional `bsYear` must be 2083 if provided.

Response:

```ts
type AnnualMuhurtaResponse = {
  year: number;
  type: CeremonyType;
  source: string;
  months: Array<{
    monthIndex: number;
    monthName: string;
    days: Array<{
      day: number;
      weekdayName: string;
      adStr: string;
    }>;
  }>;
  total: number;
};
```

**Important:** The endpoint returns a fixed BS 2083 reference schedule. It does not compute new annual calendars or return exact auspicious time windows. Other years are rejected.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `year` | `number` |
| `type` | `string` |
| `source` | `string` |
| `months` | `array` |
| `total` | `number` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "year": 2083,
  "type": "marriage",
  "source": "repository-fixed-2083-schedule",
  "months": [
    {
      "monthIndex": 1,
      "monthName": "वैशाख",
      "days": [
        {
          "day": 7,
          "weekdayName": "सोमवार",
          "adStr": "Apr 20, 2026"
        }
      ]
    }
  ],
  "total": 41
}
```

</details>

**Backend call:**

```js
const data = await getAnnualMuhurta({
  "type": "marriage",
  "bsYear": 2083
});
```

---

### 13. Muhurta Check

Evaluate ceremony and daily rules at a specified instant.

**नेपाली:** दिएको मिति र समयमा संस्कारका परम्परागत नियम परीक्षण गर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/muhurta-check` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/muhurta-check` |
| Suggested wrapper | `checkMuhurta(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `date` | `string` | Yes | मिति — BS YYYY/MM/DD or AD YYYY-MM-DD; also accepts AD local datetime YYYY-MM-DDTHH:mm[:ss]. Date only = local noon. |
| `latitude` | `number` | Yes | अक्षांश — degrees, −90 to 90 |
| `longitude` | `number` | Yes | देशान्तर — degrees, −180 to 180 |
| `timezoneOffset` | `number` | Yes | UTC offset in hours, −12 to 14; Nepal = 5.75 |
| `type` | `string` | No | संस्कारको प्रकार; marriage, bratabandha, grihapravesh, naming. Omit to check all four |

**Request body — JSON:**

```json
{"date":"2083/09/05","latitude":27.7172,"longitude":85.324,"timezoneOffset":5.75,"type":"marriage"}
```

`type` is optional; omission returns all four ceremony results. The route checks the specified reference instant using the API’s traditional Muhurta rules.

```ts
type CeremonyResult = { isValid: boolean; reason: string };

type MuhurtaCheckResponse = {
  date: string;
  dateBS: string;
  jd: number;
  weekday: number;
  elements: PanchangaElements;
  vedicRules: {
    isValid: boolean;
    reason: string;
    isGuruAsta: boolean;
    isShukraAsta: boolean;
    isMalamas: boolean;
    isKshayaMaas: boolean;
    isGrahan: boolean;
    isBhadra: boolean;
    isSankranti: boolean;
    isRikta: boolean;
    isAmavasya: boolean;
    isVyatipata: boolean;
    isVaidhriti: boolean;
  };
  ceremonies: Partial<Record<CeremonyType, CeremonyResult>>;
  basis: string;
};
```

Example access: `data.ceremonies.marriage?.isValid` and `data.ceremonies.marriage?.reason`.

These flags are traditional rule checks, not independently verified eclipse data or certified ceremony times.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `date` | `string` |
| `dateBS` | `string` |
| `jd` | `number` |
| `weekday` | `number` |
| `elements` | `object` |
| `vedicRules` | `object` |
| `ceremonies` | `object` |
| `basis` | `string` |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "date": "2026-12-20T00:00:00.000Z",
  "dateBS": "2083/09/05",
  "jd": 2461394.7604166665,
  "weekday": 0,
  "elements": {
    "tithi": 11,
    "nakshatra": 1,
    "yoga": 20,
    "karana": 21,
    "sunLong": 243.75393755421715,
    "moonLong": 11.612871158302063
  },
  "vedicRules": {
    "isValid": false,
    "reason": "भद्रा करण परेकाले",
    "isGuruAsta": false,
    "isShukraAsta": false,
    "isMalamas": false,
    "isKshayaMaas": false,
    "isGrahan": false,
    "isBhadra": true,
    "isSankranti": false,
    "isRikta": false,
    "isAmavasya": false,
    "isVyatipata": false,
    "isVaidhriti": false
  },
  "ceremonies": {
    "marriage": {
      "isValid": false,
      "reason": "भद्रा करण परेकाले"
    }
  },
  "basis": "instant-specific repository rules; not certified event times"
}
```

</details>

**Backend call:**

```js
const data = await checkMuhurta({
  "date": "2083/09/05",
  "latitude": 27.7172,
  "longitude": 85.324,
  "timezoneOffset": 5.75,
  "type": "marriage"
});
```

---

### 14. Date convert

Convert BS to AD or AD to BS. Outside BS 2001–2088 conversion may be approximate.

**नेपाली:** विक्रम संवत् र इस्वी संवत्बीच मिति रूपान्तरण गर्नुहोस्।

| Property | Value |
| --- | --- |
| Method | `POST` |
| Endpoint | `/api/date-convert` |
| Full URL | `https://vedic-calculation-api.vercel.app/api/date-convert` |
| Suggested wrapper | `convertDate(input)` |
| Content-Type | `application/json` |
| Authentication | Bearer token or `x-api-key` |

**Request variables — पठाउनुपर्ने data**

| Variable | Type | Required? | Description |
| --- | --- | --- | --- |
| `date` | `string` | Yes | मिति — BS YYYY/MM/DD or AD YYYY-MM-DD |

BS → AD request:

```json
{"date":"2083/09/05"}
```

Example response:

```json
{"dateBS":"2083/09/05","dateAD":"2026-12-20","approximateCalendar":false}
```

AD → BS request:

```json
{"date":"2026-12-20"}
```

Common fields: `dateBS`, `dateAD`, `approximateCalendar`. For AD → BS, the result additionally contains `bsYear` (number), `bsMonth` (number), `bsDay` (number), and `monthName` (string).

The flag marks the documented out-of-range calendar fallback. It is not a guarantee of independent calendar accuracy. The converter can use approximate fallback on library errors.

**Response variables — प्राप्त हुने data**

The successful response is a JSON object. Its top-level fields are listed below; nested structures are documented in the response schema.

| Field | Type in example |
| --- | --- |
| `dateBS` | `string` |
| `dateAD` | `string` |
| `approximateCalendar` | `boolean` |
| `bsYear` | `number` (AD → BS only) |
| `bsMonth` | `number` (AD → BS only) |
| `bsDay` | `number` (AD → BS only) |
| `monthName` | `string` (AD → BS only) |

<details>
<summary>Example JSON response — नमुना नतिजा</summary>

Illustrative response from the existing documentation; long arrays are shortened. Actual values and array lengths depend on your inputs.

```json
{
  "dateBS": "2083/09/05",
  "dateAD": "2026-12-20",
  "approximateCalendar": false
}
```

</details>

**Backend call:**

```js
const data = await convertDate({
  "date": "2083/09/05"
});
```

---
## Shared response types

### Common types

```ts
type Location = {
  latitude: number;
  longitude: number;
  timezoneOffset: number;
};

type CeremonyType = "marriage" | "bratabandha" | "grihapravesh" | "naming";

type PanchangaElements = {
  tithi: number;
  nakshatra: number;
  yoga: number;
  karana: number;
  sunLong: number;
  moonLong: number;
};
```

### KundaliResponse

```ts
type KundaliResponse = {
  birthDate: string;
  birthDateBS: string;
  birthDateAD: string;
  jd: number;
  ayanamsa: number;
  lagna: {
    longitude: number;
    rashi: number;
    rashiName: string;
    rashiEnglish: string;
    degStr: string;
  };
  planets: Array<{
    name: string;
    shortName: string;
    longitude: number;
    rashi: number;
    rashiName: string;
    rashiEnglish: string;
    house: number;
    speed: number;
    isRetrograde: boolean;
    degStr: string;
    nakshatra: string;
    pada: number;
  }>;
  dashas: DashaPeriod[];
  manglik: {
    isManglik: boolean;
    score: number;
    description: string;
  };
};
```

`birthDateAD` and Panchanga's `dateAD` are formatted with slashes. The `birthDate` and `date` ISO-shaped values represent calendar/local-clock values; do not treat them as true timezone-converted UTC event timestamps. Use the input offset and `jd` where an instant is required.

### Dasha types

```ts
type DashaPeriod = {
  planet: string;
  startDate: string;
  endDate: string;
  sub?: DashaPeriod[];
};

type YoginiPeriod = {
  planet: string;
  nepName: string;
  planetRuler: string;
  startDate: string;
  endDate: string;
  sub?: YoginiPeriod[];
};

type ActivePeriod = {
  planet: string;
  nepaliName: string;
  startDate: string;
  endDate: string;
};

type ActiveBSPeriod = ActivePeriod & {
  startDateBS: string;
  endDateBS: string;
};

type ActiveVimshottari = {
  mahadasha: ActiveBSPeriod | null;
  antardasha: ActiveBSPeriod | null;
  pratyantardasha: ActivePeriod | null;
  nextAntardasha: {
    planet: string;
    nepaliName: string;
    startDate: string;
    startDateBS: string;
  } | null;
  summaryText: string;
};

type TrivagiActivePeriod = {
  planet: string;
  nepaliName: string;
  startDateBS: string;
  endDateBS: string;
};

type ActiveTrivagi = {
  mahadasha: TrivagiActivePeriod | null;
  antardasha: TrivagiActivePeriod | null;
  summaryText: string;
};

type ActiveYogini = {
  currentYogini: string;
  currentAntar: string;
  summaryText: string;
};
```

### GocharResponse

```ts
type GocharResponse = {
  asOfDate: string;
  asOfDateBS: string;
  planets: Array<{
    name: string;
    nepaliName: string;
    longitude: number;
    rashi: number;
    rashiName: string;
    rashiEnglish: string;
    degStr: string;
    nakshatra: string;
    pada: number;
    speed: number;
    isRetrograde: boolean;
    houseFromLagna: number;
    houseFromMoon: number;
    transitSignificance: string;
  }>;
  sadeSati: {
    isActive: boolean;
    phase: string;
    description: string;
  };
  guruGochar: {
    houseFromMoon: number;
    isAuspicious: boolean;
    description: string;
  };
  rahuKetuGochar: {
    rahuHouseFromMoon: number;
    ketuHouseFromMoon: number;
    description: string;
  };
};
```

## Secure JavaScript and React integration

React बाट सीधै private API key पठाउनु हुँदैन। आफ्नै authenticated backend मार्फत request पठाउनुहोस्।

Recommended architecture:

```mermaid
flowchart LR
    A["React / HTML frontend"] -->|"Same-origin request + user session"| B["Your authenticated backend"]
    B -->|"HTTPS + private server-side key"| C["Vedic Calculation API"]
    C -->|"JSON result"| B
    B -->|"JSON result"| A
```

The browser calls only your own backend. The backend verifies the end user's authentication and authorization, validates the input, applies quotas, and forwards an authenticated request to the calculation service.

### Server-side API client (Node.js)

This is a reusable example file for the **backend only**, not a complete publicly deployable proxy. Keep it out of the React client bundle. Use Node.js 24, or a compatible Node.js environment with native fetch.

```js
// calculation-client.mjs — backend only
const API_URL =
  process.env.CALCULATION_API_URL ||
  "https://vedic-calculation-api.vercel.app";

const API_KEY = process.env.CALCULATION_API_KEY;

const endpoints = new Set([
  "panchanga", "kundali", "matching", "matching-full",
  "dasha", "gochar", "profile", "dosha-yoga",
  "divisional-charts", "birth-details", "monthly-panchanga",
  "annual-muhurta", "muhurta-check", "date-convert"
]);

export async function callAPI(endpoint, input) {
  if (!endpoints.has(endpoint)) {
    throw new Error("Unsupported endpoint");
  }
  if (!input || typeof input !== "object" || Array.isArray(input)) {
    throw new Error("Input must be a JSON object");
  }
  if (!API_KEY || API_KEY.length < 32) {
    throw new Error("Server API key is not configured");
  }

  const response = await fetch(
    `${API_URL}/api/${endpoint}`,
    {
      method: "POST",
      redirect: "error",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${API_KEY}`
      },
      body: JSON.stringify(input),
      signal: AbortSignal.timeout(20000)
    }
  );

  if (!response.ok) {
    const error = new Error(`Calculation request failed (${response.status})`);
    error.status = response.status;
    throw error;
  }

  return response.json();
}

export const getPanchanga = input => callAPI("panchanga", input);
export const getKundali = input => callAPI("kundali", input);
export const getMatching = input => callAPI("matching", input);
export const getFullMatching = input => callAPI("matching-full", input);
export const getDasha = input => callAPI("dasha", input);
export const getGochar = input => callAPI("gochar", input);
export const getProfile = input => callAPI("profile", input);
export const getDoshaYoga = input => callAPI("dosha-yoga", input);
export const getDivisionalCharts = input => callAPI("divisional-charts", input);
export const getBirthDetails = input => callAPI("birth-details", input);
export const getMonthlyPanchanga = input => callAPI("monthly-panchanga", input);
export const getAnnualMuhurta = input => callAPI("annual-muhurta", input);
export const checkMuhurta = input => callAPI("muhurta-check", input);
export const convertDate = input => callAPI("date-convert", input);
```

Use it from trusted backend code:

```js
import { getPanchanga } from "./calculation-client.mjs";

const data = await getPanchanga({
  date: "2083/09/05",
  latitude: 27.7172,
  longitude: 85.324,
  timezoneOffset: 5.75
});

console.log(data.panchanga.tithi.name);
```

A production backend route (for example, `POST /api/calculate`) can accept `{endpoint, input}` after checking a real user session or server-verified Firebase ID token. Call `callAPI(endpoint, input)` only after successful authorization. Enforce request limits, user-specific rate limits, CSRF protection for cookie-based sessions, and sanitized error responses. Do not expose an unauthenticated public forwarding proxy.

### React or plain HTML frontend

Once your own backend implements this same-origin route, the following browser-safe function works in either React or plain JavaScript.

```js
export async function calculate(endpoint, input) {
  const response = await fetch("/api/calculate", {
    method: "POST",
    credentials: "same-origin",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ endpoint, input })
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.error || "Calculation failed");
  }
  return data;
}
```

If your chosen backend uses Firebase bearer authentication or a CSRF token rather than a compatible session, supply the corresponding user's token as required by that backend. Never supply the private calculation API key from React.

Example React component, assuming the same-origin authenticated backend is already configured:

```jsx
import { useState } from "react";
import { calculate } from "./calculate.js";

export default function PanchangaExample() {
  const [date, setDate] = useState("2083/09/05");
  const [result, setResult] = useState(null);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function run(event) {
    event.preventDefault();
    setLoading(true);
    setError("");
    setResult(null);

    try {
      const data = await calculate("panchanga", {
        date,
        latitude: 27.7172,
        longitude: 85.324,
        timezoneOffset: 5.75
      });
      setResult(data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={run}>
      <label>
        Date (BS or AD)
        <input value={date} onChange={e => setDate(e.target.value)} required />
      </label>
      <button disabled={loading}>
        {loading ? "Calculating..." : "Get Panchanga"}
      </button>
      {error && <p role="alert">{error}</p>}
      {result && (
        <section>
          <p>BS: {result.dateBS}</p>
          <p>Tithi: {result.panchanga.tithi.name}</p>
          <p>Nakshatra: {result.panchanga.nakshatra.name}</p>
          <p>Sunrise: {result.sunrise}</p>
          <p>Sunset: {result.sunset}</p>
        </section>
      )}
    </form>
  );
}
```

## Errors and rate limits

Request असफल भएमा HTTP status र error message हेर्नुहोस्।

Errors from the calculation API generally use:

```json
{"error":"Unauthorized"}
```

| HTTP | Meaning |
| --- | --- |
| 200 | Successful JSON response |
| 400 | Invalid JSON or input validation failure |
| 401 | Missing or invalid API key |
| 404 | Unknown endpoint |
| 405 | Wrong HTTP method (on a known route) |
| 413 | Request body exceeds 32 KB |
| 415 | Unsupported content type |
| 429 | Rate limit exceeded; inspect Retry-After |
| 500 | Internal calculation/server error |
| 503 | API key is not configured or is shorter than 32 characters |

Authentication and rate limiting run before the calculation handler. Consequently, an unauthenticated request to an unsupported /api route may return 401 before 404 or 405. Hosting-level failures can have different responses.

The default API rate limit is 60 authenticated requests per minute, configurable via the API server's `RATE_LIMIT_PER_MINUTE` environment variable. The in-memory counter is per server instance, not a globally coordinated production quota. Respect `Retry-After` on HTTP 429. All API responses use `Cache-Control: no-store`.

## Scope and limitations

- The API has 12 local integration tests covering all 14 routes, authentication, validation, calculation consistency and rate limiting. Production endpoints were also checked during the initial deployment.
- These tests establish software/API behavior and calculation consistency, not independent astronomical, calendrical or traditional astrological correctness. Astrological interpretations are traditional, not scientifically established predictions.
- BS dates outside 2001–2088 are approximate, and fallback may also occur if the calendar library throws.
- The fixed annual Muhurta endpoint supports BS 2083 only. Muhurta Check evaluates one reference instant; it does not generate certified auspicious time windows.
- The active Yogini summary contains a field-name mismatch and may display "undefined" in the summary; the corresponding timeline fields are available. This documentation does not change the deployed algorithm.
- To keep calculation formulas server-side, build client applications around these API endpoints instead of bundling the calculation engine into frontend JavaScript.
- No AI consultation, PDF generation, Firebase account management, payment or user database endpoint is included.
- Treat users' birth data as private. Authenticate and authorize users before proxying, avoid collecting unnecessary personal information, and avoid logging birth details or tokens.
- This documentation describes the standalone API. It contains no private credential.

