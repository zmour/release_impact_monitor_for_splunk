# Release Impact Monitor for Splunk

**Download:** [release_impact_monitor_for_splunk-1.0.0.tgz](https://github.com/zmour/release_impact_monitor_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Links each release to what follows: errors before and after, incidents opened, and the services that get worse the most often. Reads the tools that you already have.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: release events of GitLab, GitHub, CircleCI, Argo CD, Octopus, or your own
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on a search head. Nothing to set when one of these tools already sends its events to Splunk. For another tool, send one JSON event with the source type `release:event`.

## What it writes

Releases, errors for 3 days, verdicts and history, in the KV store of the app.

## Limits

- An error after a release is not always caused by it.
- The names of the services must match between releases and errors.
- A subsearch reads at most 50 000 rows.

## Event format

    {"service": "checkout", "version": "2.14.0", "env": "production", "author": "ana"}

## Third-party content

three.js (MIT), see LICENSES/three.txt

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- ri_deploys: index IN (main, cicd, gitlab, github)
- ri_errors: index IN (main, app)
- ri_incidents: index IN (main, servicenow)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Detail](.github/screenshots/2_detail.png)

![Quality](.github/screenshots/3_quality.png)

![Guide](.github/screenshots/4_guide.png)
