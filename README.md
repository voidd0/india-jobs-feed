# India Jobs Feed: export to CSV or JSON with Python, Node.js or curl

India jobs feed: one scraper run over Instahyre, Apna.co, Hirist, IIMJobs and Internshala. Search by keyword and city and get each job once, with title, company, city, salary range, experience, skills, remote flag, date, board and link. Only new jobs mode for daily runs.

This repository has ready scripts for the [India Jobs Feed: Instahyre, Apna, Hirist, IIMJobs](https://apify.com/v0iddo/india-jobs-feed) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/india-jobs-feed), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "python"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | Job titles, skills or words such as python, data analyst, telecaller or delivery boy, one per line. |
| `location` | string | Optional city such as Bengaluru, Mumbai, Delhi, Gurugram, Hyderabad, Pune or Chennai (Bangalore, Bombay and the other old names work too), or remote for work... |
| `sources` | array | The boards to search, one per line: instahyre, apna, hirist, iimjobs and internshala, all five by default. |
| `salaryOnly` | boolean | Only jobs that show a salary range. |
| `includeDetails` | boolean | Instahyre jobs get their posting date and experience range from the job's own page: one more request per Instahyre job, so slower. |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input, or with the same State key, already returned, so a scheduled run gives each new row once, with isNew true... |
| `stateKey` | string | Optional, with Only new results: a name for the list of rows already returned. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "feedId": "e134d3f34de57ed1",
  "source": "instahyre.com",
  "sourceId": "520152",
  "title": "Python Engineer",
  "company": "MindInventory",
  "city": "Ahmedabad",
  "locations": [
    "Ahmedabad"
  ],
  "remote": false,
  "internship": false,
  "experienceMin": null,
  "experienceMax": null,
  "salaryMin": null,
  "salaryMax": null,
  "salaryCurrency": null,
  "salaryPeriod": null,
  "salaryText": null,
  "skills": [
    "Backend",
    "Django",
    "FastAPI",
    "Python"
  ],
  "category": null,
  "postedAt": null,
  "url": "https://www.instahyre.com/job-520152-python-engineer-at-mindinventory-ahmedabad/",
  "isNew": null,
  "firstSeenAt": null,
  "scrapedAt": "2026-12-06T02:43:08Z"
}
```

Fields: `feedId`, `source`, `sourceId`, `title`, `company`, `city`, `locations`, `remote`, `internship`, `experienceMin`, `experienceMax`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText`, `skills`, `category`, `postedAt`, `url`, `isNew`, `firstSeenAt`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/india-jobs-feed').call({"keywords": ["python"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~india-jobs-feed/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["python"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$1.50 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
