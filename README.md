![cypherGUI](./public/logo.svg)

# Introduction

User friendly GUI administration tool for graph databases with bolt protocol support. Usable without knowledge of cypher query language.

> [!TIP]
> **Freelancing in PHP?** I also build [Helmly.eu](https://helmly.eu/?utm_source=github&utm_medium=readme&utm_campaign=php-bolt-driver) - a lightweight all-in-one CRM, time tracker, task board, and PDF invoicing workspace for solo freelancers (2.90 €/mo, 14-day free trial).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z5ABMLW)

[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/stefanak-michal/cyphergui/auto-deploy.yml)](https://github.com/stefanak-michal/cyphergui/actions/workflows/auto-deploy.yml)
[![GitHub package.json version](https://img.shields.io/github/package-json/v/stefanak-michal/cyphergui?cacheSeconds=0)](https://github.com/stefanak-michal/cyphergui/releases)
[![GitHub commits since latest release](https://img.shields.io/github/commits-since/stefanak-michal/cyphergui/latest?cacheSeconds=0)](https://github.com/stefanak-michal/cyphergui/releases/latest)

### :camera: Screenshosts

Available in [wiki](https://github.com/stefanak-michal/cyphergui/wiki/Screenshots).

## Pro version

I'm thinking about what more capable version of cypherGUI could look like. Not sure yet what that means exactly. If you use cypherGUI in professional environment and have a minute to spend, please fill out this [form](https://forms.gle/E4A58tLv6jNGh6gD8).

## :heavy_check_mark: Supported databases

- [Neo4j](https://neo4j.com/)
- [Memgraph](https://memgraph.com/)
- [Amazon Neptune](https://aws.amazon.com/neptune/) - Not tested. :raising_hand: Looking for somebody who can offer access to it.
- [DozerDB](https://dozerdb.org/)

## :heavy_multiplication_x: Not supported

- [ONgDB](https://graphfoundation.org/projects/ongdb/) - Latest version v1.0.5 not supported because is based on old version which requires Bolt v2. This library use official javascript driver which dropped support for an old version already.
- [FalkorDB](https://www.falkordb.com/) - For more info check [issue#118](https://github.com/stefanak-michal/cyphergui/issues/118)

## :label: Features

- View Nodes by Label and Relationships by Type as sortable table
- Search across all properties in Label or Type table view
- Create, edit or delete Nodes and Relationships and their properties
- Check before closing Node or Relationship tab with unsaved changes
- Write cypher queries and view the result as table, json or graph
- Multi database support ([Neo4j](https://neo4j.com/docs/cypher-manual/current/databases/), [Memgraph](https://memgraph.com/docs/configuration/multi-tenancy))
- Stash to keep Nodes, Relationships and queries for fast access
- Can be run locally (file:///)

# :computer: Usage

## GitHub pages

You can access this project on GitHub pages at url [https://stefanak-michal.github.io/cyphergui/](https://stefanak-michal.github.io/cyphergui/). With this deployment you are limited only to database with enabled encryption (protocols bolt+s and neo4j+s).

## Local instance

You can either install node.js, clone the repository, run `npm install` and `npm run start`.

Or you can download branch [gh-pages](https://github.com/stefanak-michal/cyphergui/tree/gh-pages), unpack it and open `index.html` in your favorite browser.
