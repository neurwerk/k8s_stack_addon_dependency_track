# Dependency-Track add-on

The add-on runs the Dependency-Track API and web interface. Its optional collector builds software bills of materials (SBOMs) and uploads them to the corresponding Dependency-Track projects.

- [Release manifest](../release/manifest.yaml): required Base and Tooling versions, inputs, package order and retention.
- [Application settings](../charts/dependency-track/values.yaml): API, frontend, persistence and collection defaults.
- [Routing settings](../charts/dependency-track/routing/values.yaml): how the application is exposed.
- [Collector](../charts/dependency-track/templates/collection.yaml): scheduled scans and upload steps.

## Configuration

The chart defaults both `dependencyTrack.enabled` and `dependencyTrack.collection.enabled` to `false`. To collect SBOMs, select repositories or digest-pinned images under `dependencyTrack.collection`. Running-image discovery is a separate choice and needs the Kubernetes API endpoint ranges.

Follow the [release packages](../releases/dependency-track) from secret delivery and database provisioning to the application and routing. When checking collection, verify that the expected project received a new BOM as well as checking the scan Job.

## Local checks

From the repository root, run `make check BASE_REPO=/path/to/base` with the Base checkout selected by [CI](../.github/workflows/ci.yml). The [Makefile](../Makefile) checks the tooling, add-on definition, chart renders and deployment packages.
