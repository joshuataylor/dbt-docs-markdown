# Release tracks in dbt platform

dbt platform

New capabilities in the dbt framework are delivered continuously to dbt platform. Your projects and environments are upgraded automatically on a cadence that you choose, depending on your dbt plan.

## Which release tracks are available?

The release tracks available for your project vary depending on the major version of dbt — The Python-based [dbt v1](./dbt-release-tracks.md?version=1#which-release-tracks-are-available) or the Rust-based [dbt v2](./dbt-release-tracks.md?version=2#which-release-tracks-are-available) (recommended)

(Applies to dbt v2.0 and later)

### dbt v2 release tracks

dbt platform has five v2 release tracks available to give you control over stability vs. velocity.

*`v2 Stable` is the default for all new dbt v2-powered projects.*

| Release track           | Updates                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | [Plan availability](https://www.getdbt.com/pricing)                                                  | API value         |
| ----------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- | ----------------- |
| **v2 Nightly**          | Nightly                   | A new build is created from `main` each night and includes early access to new features. Its version includes the build date (for example, `2.x.0.dev20261022`).                                                                                                                                                                                                                                                                                                                           | All plans. See [dbt releases](../dbt/dbt-releases.md) for current version. | `fusion-nightly`  |
| **v2 Preview**          | Weekly                    | Gives you the latest prerelease (alpha, beta, or release candidate) of the next minor version so you can test changes before they reach Stable. Preview updates weekly (for example, from `2.1.0a1` to `2.1.0a2`). When that version reaches general availability (GA), Preview switches to the first alpha of the following minor version (for example, `2.2.0a1`). Check out what can change at each [prerelease stage](../dbt-versions.md#prerelease-stages). | All plans                                                                                            | `fusion-preview`  |
| **v2 Stable** (default) | Each new minor version GA | The latest generally available minor version, including its patches. Balances stability and feature access.                                                                                                                                                                                                                                                                                                                                                                                | All plans                                                                                            | `fusion-stable`   |
| **v2 Extended**         | Each new minor version GA | Gives you the previous minor version, including patches. For example, when `v2.2` reaches general availability, Extended moves to `v2.1`. Use it if your team needs more time to adopt changes and need to stay on a previous minor version for longer.                                                                                                                                                                                                                                    | Enterprise, Enterprise+                                                                              | `fusion-extended` |
| **v2 Fallback**         | Each new minor version GA | Fallback stays two minor versions behind the current release and includes patches. For example, when v2.2 is released, Fallback starts at v2.0. Account admins can use it for emergency rollbacks, refer to [Using v2 Fallback](#using-the-v2-fallback-release-track) for more info.                                                                                                                                                                                                       | Enterprise+                                                                                          | `fusion-fallback` |

#### Choosing a dbt v2 release track

Choosing a release track can depend on a variety of factors. Keep the following in mind when determining which is right for your projects:

* **v2 Stable** (the default for new projects): Choose for the latest generally available minor version, which balances stability and feature access. This is the recommended starting point for most customers migrating to dbt v2.
* **v2 Nightly**: Choose if you want the latest features and are comfortable with a daily release cadence. This track is ideal for teams that want to detect potential breaking changes early or work at the cutting edge of feature development.
* **v2 Preview**: Choose if you want the most recent features in a release that is mostly - stable. Preview tracks the next minor version before it reaches GA, including behavior change flags, so expect the occasional hiccup of alpha and beta software. It isn't recommended for production.
* **v2 Extended**: Choose if your team adopts behavior changes more slowly and needs to stay on a previous minor version for a longer period. This track lags v2 Stable by one minor version (once dbt reaches v2.1) and is available for Enterprise and Enterprise+ accounts.
* **v2 Fallback**: Choose as an emergency measure only. It runs the minor version two back (N-2, once dbt reaches v2.2), so expect more differences from Stable than with Extended. This is a temporary rollback option for Enterprise+ accounts, not for ongoing use.

Account admins can set the org-wide default release track for new projects via a toggle in **Account Settings**. Individual project owners can then override that default per environment.

### Using the v2 Fallback release track [Enterprise](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")[Enterprise +](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")

The **v2 Fallback** release track provides an emergency rollback option for account admins if you suspect a regression in the "v2 Extended" track.

1. Go to **Account settings**
2. Click the **Revert to Fallback** release track button in the dbt platform interface. This is not accessible through environment settings.
3. Fill in the details in the **Revert to Fallback** pop-up to confirm and share information with dbt Support.

Switching to **v2 Fallback** alerts the dbt Support team, who may reach out to help resolve the issue. This track is meant only as a temporary safety option to unblock you and not for ongoing use. Return to "v2 Extended" or "v2 Stable" (dbt v2) / "v1 Compatible" (dbt v1) once the issue is resolved.

![v2 Fallback release track button in dbt platform](/img/docs/dbt-versions/rollback.png?v=2 "v2 Fallback release track button in dbt platform")v2 Fallback release track button in dbt platform

![v2 Fallback release track popup in dbt platform](/img/docs/dbt-versions/rollback-popup.png?v=2 "v2 Fallback release track popup in dbt platform")v2 Fallback release track popup in dbt platform

### API release tracks

API naming differences

API release track names differ from the names in the UI. They still use legacy names. We plan to add aliases for the new names soon. We'll notify customers when those are available and update this page.

Names prefixed with `fusion` are for v2. Names without that prefix are for v1.

To configure an environment in the [dbt Admin API](../dbt-apis/admin-api.md) or [Terraform](https://registry.terraform.io/providers/dbt-labs/dbtcloud/latest) to use a release track, set `dbt_version` to the release track name:

* `fusion-nightly`
* `fusion-stable` (formerly `latest-fusion`)
* `fusion-extended`
* `fusion-fallback`
* `latest`
* `compatible`
* `extended`

(Applies to dbt v2.0 and later)

### dbt v2 track architectures

**Default** — All plans

* Prioritize the latest generally available minor version, which balances stability and new features
* Leave all environments on the **v2 Stable** release track (default for new projects at GA)

**Pre-GA testing** — All plans

* Prioritize early visibility into upcoming changes, such as behavior change flags, before they reach production
* Configure development or test environments to use **v2 Preview**
* Leave production environments on **v2 Stable**

**Velocity-focused** — All plans

* Prioritize immediate access to the latest v2 features and fixes
* Configure all environments to use the **v2 Nightly** release track

**Cautious** — Enterprise, Enterprise+

* Prioritize staying on a previous minor version while you test new behavior changes
* Configure production environments to use **v2 Extended** (one minor version behind v2 Stable)
* Configure development environments to use **v2 Stable** so developers get access to upcoming changes before they reach production

## Upgrading from older versions

### How to upgrade

If you're running a deprecated version of dbt, we recommend that you upgrade or delete your project. For more information about the right path for you, refer to [Migrate off legacy dbt versions](../../guides/migrate-off-legacy-dbt-versions.md).

We recommend you start upgrading projects that are smaller, newer, or more familiar for your team first. They'll be faster and easier to troubleshoot and enable you to more efficiently migrate complex projects.

### Considerations

To learn more about how dbt Labs deploys stable dbt upgrades in a safe manner to dbt, we recommend that you read our blog post: [How we're making sure you can confidently switch to the "Latest" release track in dbt](https://docs.getdbt.com/blog/latest-dbt-stability).

 I'm using an older version of dbt in the dbt platform. What should I do? What happens if I do nothing?

If you're on version v1.3-v1.7, you need to follow the path for your project(s) as outlined in [Migrate off legacy versions](../../guides/migrate-off-legacy-dbt-versions.md). If you have not migrated by January 31, 2027, you will lose access to these projects. If you have any questions or concerns, please [contact support](../dbt-support.md)

 What are other known issues when upgrading from older v1 versions?

If you are upgrading from a very old unsupported version of dbt v1, you may run into one of these edge cases after the upgrade to a newer version:

* \[v1.3] Customers with non-dbt `.py` files defined within their project directories, such as `models/`. Since v1.3, dbt expects these files be valid [Python models](../build/python-models.md). The customer needs to move these files out of their `models/` directory, or ignore them via `.dbtignore`
* \[v1.5] Customers who have `--m` in their job definitions, instead of `-m` or `--models`. This autocompletion (`--m[odels]` for `--models`) has never been officially documented or supported. It was an implicit behavior of argparse (CLI library used in dbt-core v1.0-1.4) that is not supported by `click` (the CLI library used in dbt-core since v1.5+).
* \[v1.5] Empty invalid `tests` config start raising a validation error]\(/docs/dbt-versions/dbt-upgrade/Older%20versions/upgrading-to-v1.5). Replace empty `tests` config with `tests: []` or remove it altogether.
* \[v1.6] Performance optimization to `load_result` means you cannot call it on the same query result multiple times. Instead, save it to a local variable once, and reuse that variable (context: [dbt-labs/dbt#7371](https://github.com/dbt-labs/dbt/pull/7371)

You should [contact dbt support](../dbt-support.md#dbt-cloud-support) to request an extension, during which you will need to make those updates.

 I see that my account was migrated to v1 Latest. What should I do

For the vast majority of customers, there is no further action needed.

If you see new failures in your scheduled jobs now that they are running on a newer version of dbt, you may need to update your project code to account for one of the edge cases described on this page. You should [contact dbt support](../dbt-support.md#dbt-cloud-support) to request an extension, during which you will need to make those updates.

 What about breaking changes to packages (maintained by dbt Labs or by others)?

When we talk about *latest version*, we’re referring to the underlying runtime for dbt, not the versions of packages you’re installing. Our continuous release for dbt includes testing against several popular dbt packages. This ensures that updates we make to `dbt`, adapters, or anywhere else are compatible with the code in those packages.

If a new version of a dbt package includes a breaking change (for example, a change to one of the macros in `dbt_utils`), you don’t have to immediately use the new version. In your `packages` configuration (in `dependencies.yml` or `packages.yml`), you can still specify which versions or version ranges of packages you want dbt to install. If you're not already doing so, we strongly recommend [checking `package-lock.yml` into version control](../../reference/commands/deps.md#predictable-package-installs) for predictable package installs in deployment environments and a clear change history whenever you install upgrades.

If you upgrade to the **v1 Latest** release track, and immediately see something that breaks, please [contact support](../dbt-support.md#dbt-cloud-support) and, in the meantime, downgrade back to v1.7.

If you’re already on the **v1 Latest** release track, and you observe a breaking change (like something worked yesterday, but today it isn't working, or works in a surprising/different way), please [contact support](../dbt-support.md#dbt-cloud-support) immediately. Depending on your contracted support agreement, the dbt Labs team will respond within our SLA time and we would seek to roll back the change and/or roll out a fix (just as we would for any other part of dbt). This is the same whether or not the root cause of the breaking change is in the project code or in the code of a package.

If the package you’ve installed relies on *undocumented* functionality of dbt, it doesn't have the same guarantees as functionality that we’ve documented and tested. However, we will still do our best to avoid breaking them.
