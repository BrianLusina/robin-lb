# Architecture diagrams

`robin-lb.c4` is a [LikeC4](https://likec4.dev) model of robin-lb. Its views are exported to PNGs in `docs/diagrams/`, which the project page on folio.brianlusina.com shows through `.portfolio.md`:

| View | File | Shows |
| --- | --- | --- |
| `index` | `docs/diagrams/index.png` | The components: handler, server pool, reverse proxies and health check. Also the page's cover. |
| `failover` | `docs/diagrams/failover.png` | A request when its backend fails: retries, marking the backend down, and the next attempt |

## Changing a diagram

1. Edit `robin-lb.c4`. `npx likec4@1.62.0 start docs/architecture` previews it in the browser.
2. Run `make diagrams`. It validates the model, re-exports the PNGs and records a hash of the sources in `docs/diagrams/SOURCES.sha256`. Exporting needs Chromium; if Playwright can't find it, run `npx playwright install chromium` first.
3. Look at the PNGs. A view wider than about 3,000 px is unreadable on the project page, which is 1,200 px wide: use `autoLayout TopBottom`, leave cyclic edges to a dynamic view, or split the view.
4. Commit `robin-lb.c4` and everything in `docs/diagrams/`.

The Diagrams workflow runs `make diagrams-check` on pull requests and fails when the model is invalid or changed since the PNGs were exported.

## Updating the project page

`.portfolio.md` at the repository root is the project's page on folio.brianlusina.com. Update it in the same pull request as a change that makes it untrue, such as tests being added, another balancing algorithm, HTTP health checks or a published Docker image, and set `lastReviewed` to the day you checked the whole page. The Portfolio workflow fails once `lastReviewed` is more than 6 months old. The site reads the file from `main`, and a push to `main` that changes it refreshes the page.
