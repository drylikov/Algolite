# Algolite


[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/docker/v/drylikov/algolite?sort=semver&label=docker)](https://hub.docker.com/r/drylikov/algolite)
[![npm version](https://img.shields.io/npm/v/algolite.svg)](https://www.npmjs.com/package/algolite)


An Implementation of [Algolia](https://www.algolia.com/) to emulate its REST API on your local machine or CI environments in order to speed up your development and testing cycles.

> Lightweight local Algolia REST API emulator for fast development, offline work, and CI testing.

[algolite.png]

## Installation

```bash
npm install -g @drylikov/algolite
```

## CLI Usage

```bash
algolite [--port <port>] [--path <path>]
```


| Option | Description |
| --- | --- |
| `--help` | Display help message and exit |
| `--port <port>` | Port to listen on (default: `9200`) |
| `--path <path>` | Directory for the LevelDB store (default: current working directory) |

## Programmatic Usage

Use any `algoliasearch`-compatible client pointed at your local Algolite instance:

```js
const algoliasearch = require('algoliasearch');

const client = algoliasearch('APP_ID', 'API_KEY', {
  hosts: [{ protocol: 'http', url: 'localhost:9200' }]
});

const index = client.initIndex('my_index');
await index.saveObject({ objectID: '1', name: 'Sample item' });
const result = await index.search('Sample');
```

## Supported Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/1/indexes/:indexName/query` | Search an index with `query`, `filters`, or `facetFilters` |
| `POST` | `/1/indexes/:indexName` | Add a new object with generated `objectID` |
| `PUT` | `/1/indexes/:indexName/:objectID` | Create or replace an object by `objectID` |
| `GET` | `/1/indexes/:indexName/:objectID` | Retrieve an object by `objectID` |
| `DELETE` | `/1/indexes/:indexName/:objectID` | Delete an object by `objectID` |
| `POST` | `/1/indexes/:indexName/batch` | Batch `updateObject` / `deleteObject` operations |
| `POST` | `/1/indexes/:indexName/deleteByQuery` | Delete matching objects by `facetFilters` |
| `POST` | `/1/indexes/:indexName/clear` | Clear an entire index |
| `POST` | `/1/indexes/:indexName/browse` | Paginate through all objects in an index |

## Docker

```bash
docker run --rm -p 9200:9200 -v $(pwd):/algolite/.algolite drylikov/algolite
```

## Development

```bash
npm run check   # Syntax check index.js and cli.js
npm test        # Run Jest test suite
```


## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
