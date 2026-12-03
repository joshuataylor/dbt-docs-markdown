# Manage AI features in dbt platform

dbt platform

Manage AI features in dbt platform by turning AI features on or off, choosing which AI providers to use, and controlling spend.

The details on this page are generally for admin tasks. If you're looking for what dbt Wizard does and where you can use it, start with [About dbt Wizard in dbt platform](./wizard-platform.md).

Wizard usage and billing

From September 1st, 2026, dbt Wizard usage is metered per token against your account's usage credits. All credit amounts are per account, not per user. Enterprise and Enterprise+ accounts get monthly credits. Developer and Starter plans start with a 30-day trial and $100 in credits, as do CLI users via a free dbt account.

Refer to [Trial and billing](../dbt-ai/pricing-billing/trial-and-billing.md) for what each plan gets, spend limits, and paid access.

## Prerequisites

* A [dbt platform account](https://www.getdbt.com/pricing) on Developer, Starter, Enterprise, or Enterprise+ plans
  * [Legacy team plans](./billing/plans-and-billing.md#legacy-plans) don't have access to dbt Wizard and we recommend moving to a [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing) to use it and other features.
* A development environment on a supported [release track](../dbt-versions/dbt-release-tracks.md) to receive ongoing updates.

## Manage access to AI features

Eligible accounts, including new ones, have AI features on by default, so most users can open dbt Wizard without an admin changing anything first. Admins with governance or compliance requirements can turn AI off or back on anytime by following these steps:

1. Navigate to **Account settings** in the navigation menu.
2. Under **Settings**, confirm the account you want to change.
3. Click **Edit** in the top right corner.
4. Turn **Enable account access to AI features** off to disable access or on to enable it.
5. Click **Save**.

Turning AI features off applies to the whole account, including dbt Wizard. The [dbt Support Assistant](../dbt-support.md?version=2#ask-dbt-support-assistant) is managed separately by dbt Labs (contact the [dbt Support team](mailto:support@dbtlabs.com) for more info).

## Supported AI providers

dbt Wizard supports [managed models](../dbt-ai/pricing-billing/overview.md#dbt-managed-providers) (billed by dbt Labs, no key to manage) and [bring-your-own-key (BYOK)](../dbt-ai/wizard-byok.md) models (billed directly by your provider).

Here are the following AI providers supported depending on where you work. Refer to [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the full list of available models.

### dbt platform

| Provider                                                                     | Access              |
| ---------------------------------------------------------------------------- | ------------------- |
| [OpenAI](https://openai.com/policies/row-terms-of-use/) (default)            | dbt managed or BYOK |
| [Anthropic](https://www.anthropic.com/legal/consumer-terms)†                 | dbt managed or BYOK |
| Open weight models (like DeepSeek, Kimi, and so on).                         | dbt managed         |
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms) / Azure OpenAI | BYOK                |

### Locally (Desktop and CLI)

Wizard Desktop and the Wizard CLI share the same providers and config.

| Provider                                                                     | Access              |
| ---------------------------------------------------------------------------- | ------------------- |
| [OpenAI](https://openai.com/policies/row-terms-of-use/)                      | dbt managed or BYOK |
| [Anthropic](https://www.anthropic.com/legal/consumer-terms)†                 | dbt managed or BYOK |
| Open weight models (like DeepSeek, Kimi, and so on).                         | dbt managed         |
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms) / Azure OpenAI | BYOK                |
| [AWS Bedrock](https://aws.amazon.com/service-terms/)                         | BYOK                |
| [Google Gemini](https://ai.google.dev/gemini-api/terms)                      | BYOK                |
| [Snowflake Cortex](https://www.snowflake.com/en/legal/terms-of-service/)     | BYOK                |
| [Databricks Unity AI Gateway](https://www.databricks.com/legal/mcsa)         | BYOK                |

You can also connect a personal OpenAI ChatGPT subscription instead of a key.

†Anthropic enterprise and subscription licenses (such as Claude Enterprise) aren't supported per Anthropic's [terms of service](https://www.anthropic.com/legal/consumer-terms).

## Manage AI providers and access

Choose which AI providers and model families your account can use on the **AI providers** page in **Account settings**. Account admins on Enterprise and Enterprise+ plans, and Owners and Members on Starter, can change these settings. Users with an IT license can view the page but can't change it.

The **AI model families** section has three settings:

* **Key management**: Choose **Managed by dbt Labs** (no setup required) or **Your own keys** (requires your own OpenAI or Anthropic API key).
* **New model family availability**: Choose what happens when dbt Labs adds a new model family: **Enable new model families automatically** or **Enable new model families manually**.
* **Enabled model families**: Choose which models users can see and use in dbt Wizard. You turn models on or off by model family. Your choices also apply in dbt Wizard Desktop when users sign in with their dbt platform account. This setting is available only with dbt-managed keys.

![The AI model families section on the AI providers page](/img/docs/dbt-ai/wizard-ai-model-families.png?v=2 "The AI model families section on the AI providers page")The AI model families section on the AI providers page

### Turn model families on or off

1. Click your account name and select **Account settings** in the side menu.

2. Click **AI providers** and under **Key management**, choose how keys are managed:

   * **Managed by dbt Labs**: No setup required. Usage draws from your [usage credits](../dbt-ai/pricing-billing/trial-and-billing.md#what-you-get-by-plan). Any keys you saved earlier are kept but not used while dbt Labs manages keys.
   * **Your own keys**: Use bring-your-own-key (BYOK), and your provider bills you directly. To add your keys, refer to [Configure BYOK for dbt Wizard in dbt platform](./wizard-byok-platform.md).

   ![The Key management dropdown with Managed by dbt Labs and Your own keys](/img/docs/dbt-ai/wizard-ai-key-management.png?v=2 "The Key management dropdown with Managed by dbt Labs and Your own keys")The Key management dropdown with Managed by dbt Labs and Your own keys

3. Under **New model family availability**, choose what happens when dbt Labs adds a new model family:

   * **Enable new model families automatically**: New model families are available to users as soon as dbt Labs adds them.
   * **Enable new model families manually**: New model families remain unavailable until an admin enables them.

   ![The New model family availability dropdown](/img/docs/dbt-ai/wizard-ai-new-model-families.png?v=2 "The New model family availability dropdown")The New model family availability dropdown

4. Under **Enabled model families**, turn **OpenAI**, **Anthropic**, and **Open weight models** on or off based on your organization's requirements. These toggles apply only with dbt-managed keys, and you must turn on at least one model family.

5. Click **Save**. To discard your changes, click **Cancel**.

A few things to know:

* Your changes apply to the whole account. Users only see models from the model families you turned on in the [model picker](../dbt-ai/pricing-billing/overview.md#choose-a-model).
* If you switch to **Your own keys**, dbt Wizard uses your keys and the **Enabled model families** toggles are hidden because they only apply to **Managed by dbt Labs**. dbt platform keeps your toggle settings if you switch back. To switch back, keep at least one model family on.
* These settings apply to dbt Wizard and dbt Copilot.
* For the current list of providers and models, refer to the [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model).

#### dbt Wizard Desktop inherits settings

If a user signs in to [dbt Wizard Desktop](../dbt-ai/wizard-desktop.md) with their dbt platform account, dbt Wizard Desktop uses the model families you set here for dbt Labs managed models. For example, if you turn on OpenAI and turn off open weight models, users can select OpenAI models in dbt Wizard Desktop but no open weight models. Refer to [dbt Wizard Desktop settings](../dbt-ai/wizard-desktop-settings.md#ai-providers).

These settings apply only to dbt Labs managed models. Users can still bring their own key and add their own providers in dbt Wizard Desktop.

## Manage spend

dbt Wizard is available to dbt platform Developer, Starter, Enterprise, and Enterprise+ plans. Legacy team plans don't have access to dbt Wizard but can [upgrade](https://www.getdbt.com/pricing) to Starter or Enterprise-tiered plans to access.

Enterprise and Enterprise+ accounts get monthly usage credits, and all other plans start with a 30-day trial with $100 in usage credits. When your credits or trial run out (whichever comes first), set a spend limit so your team can keep working with minimal interruption:

* [Manage your spend limit](../dbt-ai/pricing-billing/trial-and-billing.md#manage-your-spend-limit) to cap what the account can spend on AI usage.
* [Models and pricing](../dbt-ai/pricing-billing/overview.md) explains what each model costs.
* With [BYOK](./wizard-byok-platform.md), your AI provider bills you directly and the usage doesn't draw from your consumption pool.

## Related docs

* [About dbt Wizard in dbt platform](./wizard-platform.md)
* [Configure BYOK in dbt platform](./wizard-byok-platform.md)
* [Trial and billing](../dbt-ai/pricing-billing/trial-and-billing.md)
* [Data & Privacy in dbt platform](../dbt-ai/dbt-ai-faqs.md#privacy-and-data)
