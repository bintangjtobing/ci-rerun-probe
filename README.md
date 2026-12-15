# ci-rerun-probe

Synthetic sandbox. It checks how GitHub Actions re-runs treat repository
variables (`vars.*`) and `runs-on` values that come from them.

The single workflow, `.github/workflows/probe.yml`, is started by hand
(`workflow_dispatch`). Each job prints one `PROBE ...` line with the values it
saw. No secrets, no checkout, GitHub-hosted runners only.

Repository variables used: `PROBE_VALUE`, `PROBE_RUNS_ON` (JSON label list),
`PROBE_FAIL` (`true`/`false`), `PROBE_SLEEP` (seconds).

Safe to delete.
