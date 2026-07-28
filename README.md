# Epic Delivery Dashboard

A static, single-file dashboard tracking completed epics by release, cycle time, labels, partner impact, and commitment status. Built with Chart.js — no backend, no build step.

## Live site
Once GitHub Pages is enabled (see below), this will be live at:

`https://<your-username>.github.io/<repo-name>/`

## Updating the data
The dataset is embedded directly in `index.html` as a JS array (`const ALL = [...]`). To refresh it with new data, regenerate that array and swap it in, then commit and push — GitHub Pages redeploys automatically within a minute or two.
