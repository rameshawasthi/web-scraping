# Web Data Extraction — Learning Examples

Two historical references for studying web data extraction, commonly called web scraping.

## Contents

| File | Purpose |
| --- | --- |
| [Worldometers notebook](web_scrapping_https_www_worldometers_info_coronavirus_.ipynb) | Historical coronavirus-related web extraction notebook |
| [Weather extraction reference](web_scrapping_www.mfd.gov.np_weather.pdf) | Existing weather-related web scraping reference document |

## Learning workflow

```mermaid
flowchart LR
    A[Permitted source] --> B[Retrieve data]
    B --> C[Parse and validate]
    C --> D[Structured output]
```

The diagram describes a typical workflow, not a verified live integration.

## Responsible use

Check the source website's terms, access policy, permissions and request limits before making automated requests. Avoid bypassing access controls or collecting sensitive personal data. Prefer an official API where appropriate. Historical website structures and notebook outputs may be outdated; do not use them as current health or weather information.

**Status:** Historical study examples. Live data retrieval, dependency compatibility and document attribution have not been verified.
