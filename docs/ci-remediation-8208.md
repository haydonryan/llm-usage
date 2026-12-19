# CI remediation: dep-bump-llm-usage build 195

## Failure

Pipeline `dep-bump-llm-usage`, job `cargo-upgrade`, build 195
(id 9725095, commit `aeca4a109aec4f1a5e20cab51a7cb3ab5934ee71`) errored on
2026-12-19 (00:11:04–00:17:52 CST, 6m48s) with:

```
find or create container on worker 2488e54a-d7d0-4e1b-8aa7-332bedd2e07b: failed to create volume
```

The failure occurred at container creation for the privileged task
`cargo-upgrade-test-clippy-fmt-push`; no task ran and baseline test/clippy
never started.

## Root cause

All dep-bump pipelines share one time-trigger window (00:10–00:15 CST). On
2026-12-19 that window started 19 `cargo-upgrade` builds concurrently on the
single Concourse worker. Concurrent container and volume creation exhausted
`/var/vcap/data` (`ENOSPC`), so build 195 could not create its task/container
volumes. This is infrastructure saturation, not an llm-usage source defect.

## Remediation

- Story #8191 added `serial_groups: [dep-bump]` to every dep-bump pipeline's
  `cargo-upgrade` job. Concourse serial groups serialize builds across
  pipelines, so only one dep-bump build runs at a time instead of 19 concurrent
  builds creating volumes simultaneously.
- Confirmed the dep-bump-llm-usage pipeline config reports
  `serial_groups: [dep-bump]` for `cargo-upgrade`.
- Reran build 195 as build 195.1 to verify the pipeline on the same commit.

## Verification

- `dep-bump-llm-usage/cargo-upgrade` build 195.1 (id 9741308) succeeded on
  2026-12-19 (08:01:34–08:05:24 CST, 3m50s). Baseline test and clippy passed
  (40s and 9s), and the bulk dependency upgrade was pushed to `main` as
  `ae0d873` (`aeca4a1..ae0d873 HEAD -> main`).
- `fly -t ci-apps-skynet jobs -p dep-bump-llm-usage` reports
  `cargo-upgrade succeeded`.
- Repository gates: `just test` and `just check` exit 0.
