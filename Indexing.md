See this doc for more details: https://developers.google.com/search/apis/indexing-api/v3/using-api

## Update a new URL

To notify Google of a new URL to crawl or that content at a previously-submitted URL has been updated. See api doc here: https://developers.google.com/search/apis/indexing-api/v3/using-api#url

**Command**: `gsc indexing update <url>`

**Options**:
```
Options:
  --version         Show version number                                                                    [boolean]
  --disableSpinner  Disable spinner                                                       [boolean] [default: false]
  --credentials     Use different credentials file                                                          [string]
  --help            Show help                                                                              [boolean]
```

**Samples**:
- `gsc indexing update example.com`
- `gsc indexing update example.com --credentials=/path/to/custom/key.json`

---

## Check status of indexing request

You can use the Indexing API to check the last time Google received each kind of notification for a given URL. See api doc here: https://developers.google.com/search/apis/indexing-api/v3/using-api#gettinginfo

**Command**: `gsc indexing check <url>`

**Options**:
```
Options:
  --version         Show version number                                                                    [boolean]
  --disableSpinner  Disable spinner                                                       [boolean] [default: false]
  --credentials     Use different credentials file                                                          [string]
  --help            Show help                                                                              [boolean]
```

**Samples**:
- `gsc indexing check example.com`
- `gsc indexing check example.com --credentials=/path/to/custom/key.json`