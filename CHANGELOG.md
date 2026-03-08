# Changelog

## [Unreleased]

### Added

- **Bug browser sidebar** — New collapsible "Bugs" panel in the left sidebar
  with a Product > Bug tree hierarchy. Only bugs that have attachments are
  shown. Clicking a bug loads its attachments in the right panel.
- **Linked test entities panel** — When viewing bug artifacts, a panel displays
  linked Test Plans, Test Runs, and Test Cases with clickable links.
- **Bug attachments API** — New endpoint
  `GET /tcms_artifact_browser/api/bug/<id>/attachments/` returns attachments
  for a given bug, with the same filtering support as the run attachments
  endpoint (file type, filename search).
- **Merged product filter** — The product dropdown now includes products from
  both the test run tree and the bug tree, and filters both panels
  simultaneously.
- Bug status badges (open/closed) on bug tree nodes.
- Bug attachment source shown in statistics "By Source" chart.

### Changed

- Product filter dropdown now uses a merged product list (`filter_products`)
  instead of only products from the test run tree.
- Statistics dashboard "By Source" donut chart now includes "Bug" as a source
  category.
