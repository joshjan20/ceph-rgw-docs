# Contributing Documentation to Ceph

Part 7 of a hands-on Ceph learning series. A real documentation pull request to `ceph/ceph`, adding an RGW + AWS CLI quickstart guide based on steps genuinely tested on a personal cluster.

📖 **Read the write-up:** [index.md](index.md)

**Status: 🟢 [PR #71405](https://github.com/ceph/ceph/pull/71405) open**, awaiting `ci-approved` label and maintainer review.

## What's inside

- The documentation gap this fills (no single page connects RGW deployment to a working S3 client)
- The actual contribution workflow: forking, RST formatting, toctree updates, signed-off commits
- Ceph's automated PR checklist validation (and fixing a real mistake when it initially failed)
- What happens after submitting as a first-time external contributor

## Series

- [Part 1: ceph-handson](https://joshjan20.github.io/ceph-handson/), full cluster setup and initial troubleshooting
- [Part 2: ceph-self-healing](https://joshjan20.github.io/ceph-self-healing/), simulating and recovering from a node failure
- [Part 3: ceph-grafana](https://joshjan20.github.io/ceph-grafana/), fixing a real cephadm bug
- [Part 4: ceph-alerting](https://joshjan20.github.io/ceph-alerting/), building and triggering a real automated alert
- [Part 5: ceph-tracker-report](https://joshjan20.github.io/ceph-tracker-report/), reporting a bug upstream
- [Part 6: ceph-maintenance-tool](https://joshjan20.github.io/ceph-maintenance-tool/), a maintenance/debugging tool
- Part 7 (this repo): contributing documentation
