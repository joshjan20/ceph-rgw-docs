# Contributing Documentation to Ceph: An RGW + AWS CLI Quickstart

**Status: 🟢 [PR #71405](https://github.com/ceph/ceph/pull/71405) open, awaiting `ci-approved` label and maintainer review**

## Context

This is Part 7 of a hands-on Ceph learning series:

- **[Part 1: ceph-handson](https://joshjan20.github.io/ceph-handson/)**, building a 3-node Ceph cluster from scratch
- **[Part 2: ceph-self-healing](https://joshjan20.github.io/ceph-self-healing/)**, simulating and recovering from a node failure
- **[Part 3: ceph-grafana](https://joshjan20.github.io/ceph-grafana/)**, diagnosing and fixing a real cephadm bug
- **[Part 4: ceph-alerting](https://joshjan20.github.io/ceph-alerting/)**, building and triggering a real automated alert
- **[Part 5: ceph-tracker-report](https://joshjan20.github.io/ceph-tracker-report/)**, reporting the Part 3 bug to Ceph's official issue tracker
- **[Part 6: ceph-maintenance-tool](https://joshjan20.github.io/ceph-maintenance-tool/)**, building a real health-check tool

Part 5 covers reporting a *bug*. This part is different: contributing an *improvement*, specifically, documentation, based on a real gap I hit while working through Part 1.

---

## The Gap

Ceph's documentation covers deploying RGW (RADOS Gateway) via cephadm, and separately covers the S3 API protocol reference. Neither page connects the two into one path: "you've deployed RGW, here's exactly how to create a user, configure an S3 client, and verify it actually works."

I had to work this out myself in Part 1: creating an RGW user with `radosgw-admin`, installing and configuring the AWS CLI, hitting a `pip`/PATH issue along the way, and finally running a full upload/download round trip to confirm everything worked. None of that connective path existed as a single page in the official docs.

---

## The Contribution

**[PR #71405: doc: add RGW AWS CLI quickstart guide](https://github.com/ceph/ceph/pull/71405)**

A new page, `doc/radosgw/aws-cli-quickstart.rst`, covering:
- Creating an RGW user with `radosgw-admin`
- Installing and configuring the AWS CLI against an RGW endpoint
- A full verification round trip (create bucket, upload, list, download, confirm content)
- A "Common issues" section covering connection refused, signature mismatch, and self-signed certificate errors, all things worth documenting because they're the kind of friction a first-time RGW user actually hits

Linked into the existing documentation structure by adding an entry to `doc/radosgw/index.rst`, right after the existing S3 API reference page.

---

## Going Through Ceph's Actual Contribution Workflow

This wasn't just writing a file and opening a PR, it involved learning and following Ceph's real process end to end:

1. **Forked** `ceph/ceph` on GitHub and cloned the fork (a shallow clone, since the full repo history is large)
2. **Wrote the doc in RST** (reStructuredText), Ceph's documentation format, including the specific title-underline length convention RST requires (mismatched underline length breaks the build)
3. **Added the new page to the existing toctree** in `doc/radosgw/index.rst`, in the right place alongside related pages
4. **Signed off commits** using `git commit -s`, required by Ceph's contribution guidelines (adds a `Signed-off-by` line, part of their Developer Certificate of Origin process)
5. **Filled out Ceph's automated PR checklist** (Tracker type, Component impact, Documentation, Tests), an automated GitHub Action actually validates this, and it initially failed because the checkboxes weren't marked, a real, fixable mistake, corrected by editing the PR description directly

---

## What Happened After Submitting

As a first-time external contributor, Ceph's CI intentionally does not run automatically, a security measure so untrusted code can't trigger builds on their infrastructure without review:

> "Since you are not yet a member of the Ceph organization with write permissions on ceph/ceph.git, our CI will not automatically run. Any member of the Ceph organization may label this PR `ci-approved` to allow Jenkins CI jobs to run."

The PR currently shows:
- ✅ All required checklist/formatting checks passing
- 🟡 6 CI jobs pending, waiting on a maintainer to add the `ci-approved` label
- 🟡 Awaiting at least one approving review from a maintainer with write access

This is the normal, expected state for a first-time contribution, not a problem to fix, just the queue everyone goes through.

---

## Why This, Specifically

It would have been easier to pick an arbitrary existing issue off the tracker and comment on it. I chose to write documentation instead, based on something I'd genuinely done and verified myself, because:

- It's **directly useful** to the next person in my exact position (new to Ceph, has AWS S3 experience, trying to get RGW working)
- It's **honest**, every step in the doc reflects something I actually ran and tested, including the failure modes in the "Common issues" section
- It's a **real, mergeable contribution**, not a token gesture, if accepted, it becomes part of Ceph's official documentation that other people will actually use

---

*Series: [Part 1](https://joshjan20.github.io/ceph-handson/) | [Part 2](https://joshjan20.github.io/ceph-self-healing/) | [Part 3](https://joshjan20.github.io/ceph-grafana/) | [Part 4](https://joshjan20.github.io/ceph-alerting/) | [Part 5](https://joshjan20.github.io/ceph-tracker-report/) | [Part 6](https://joshjan20.github.io/ceph-maintenance-tool/)*
