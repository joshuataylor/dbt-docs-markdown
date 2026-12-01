# Product lifecycles

dbt Labs manages lifecycles for two things: features of the dbt platform, and releases of the dbt engine (v1 and v2). Each is assigned a lifecycle status that describes its stability, support level, and availability. Use the tabs below to find the stages that apply to the one you're using.

Service level objective (SLO) support varies between lifecycles.

## dbt platform features

Features of the cloud-hosted dbt platform move through the following lifecycle:

**Private preview**

Invite-only experimental stage. Free to use, with minimal documentation, no SLA, and limited support. Not for production workflows.

**Public preview**

Open broad selection of dbt customers. Free to use, with public documentation, limited support, and no SLA. Expected pricing may be shared. Not for production workflows.

**Beta**

Ready to prove in production. Billing may begin. Complete documentation and support apply, but uptime and delivery SLAs do not. Minor bugs may occur.

**Generally available (GA)**

Validated and fully supported for all qualified dbt accounts. Full SLAs, documentation, and technical support apply. Use a supported [release track](./dbt-release-tracks.md) to receive the latest GA features.

**No longer sold**

These features are no longer available to new or existing customers or accounts that don't already have them enabled. Existing customers already using them can continue to do so until the retirement date.

**Deprecated**

No longer being actively developed or enhanced. Features continue to function as-is until the retirement date. Technical support no longer applies.

**Retired**

No longer available on the platform in any capacity.

## dbt engine (v1 and v2)

dbt engine releases follow semantic versioning and use their own lifecycle stages, which differ from the platform feature stages. Read more in [About dbt versions](../dbt-versions.md). Both v1 and v2 releases adhere to the following lifecycle path:

**Alpha**

No commitments on behavior or implementation and not intended for any production work. Use at your own discretion. Maintainers reserve the right to change or remove it entirely.

**Beta**

First glimpse of net-new features in an upcoming release. Code should work without regressions, but new features may be incomplete or have known edge cases. Changes are not locked and maintainers may still alter or remove them.

**Release Candidate**

A 2-week window for production-level testing before final release. Features are expected to ship as-is, though maintainers may still address significant bugs before the final release.

**Generally Available**

Ready for use in production.

**Deprecated**

No longer actively developed or enhanced. Continues to function as-is until its removal date.
