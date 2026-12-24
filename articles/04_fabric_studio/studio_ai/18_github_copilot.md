# Using GitHub Copilot with Studio AI

If you have a GitHub Copilot subscription, Studio AI agents such as @k2-assistant can use the models it includes. This article describes how to set it up.

Copilot support is experimental and is off by default. The setup has four steps:

1. [Install the GitHub Copilot CLI](#step-1-install-the-github-copilot-cli).
2. [Enable the Copilot provider](#step-2-enable-the-copilot-provider).
3. [Sign in to GitHub Copilot](#step-3-sign-in-to-github-copilot).
4. [Choose Copilot models for the agents](#step-4-choose-copilot-models-for-the-agents).

## Before You Start

- AI features are enabled in the Studio. See [Getting Started with Studio AI](01_getting_started_with_studio_ai.md#setup-and-onboarding).
- You have a GitHub account with an active Copilot subscription. If your company provides the subscription, its GitHub administrator may need to allow use of the Copilot CLI. To check your access, see [Check Your Copilot Access](#check-your-copilot-access).
- The Studio server can reach GitHub and the npm registry.

> **Shared Studio servers:** Do not sign in to Copilot on a Studio server that several people use. The integration is not designed for multi-user servers, and other users could end up working with your Copilot account.

## Step 1: Install the GitHub Copilot CLI

The Studio sends Copilot requests through the official GitHub Copilot CLI, which is not included in the Studio. Install it on the machine where the **Studio server** runs. If you open the Studio in a browser, this is usually the Fabric server or container, not your own computer.

The simplest way is to open a terminal in the Studio, which already runs on the correct machine, and run the command for your Studio version.

**V8.5.6 and later:**

~~~bash
npm install -g @github/copilot
~~~

**V8.5.2 to V8.5.5:**

~~~bash
npm install -g @github/copilot@1.0.84
~~~

V8.5.2 to V8.5.5 cannot load Copilot CLI 1.0.85 or later, so make sure to include the version number.

To check the installation, run:

~~~bash
copilot --version
~~~

If the Studio container is re-created, you may need to install the CLI again.

## Step 2: Enable the Copilot Provider

1. Open [AI Configuration](06_ai_configuration_and_settings.md#opening-ai-configuration).
2. Select **Providers & Models > GitHub Copilot**.
3. Turn on **Enabled**.

![](images/18_copilot_enable.png)

Leave the other fields empty, unless one of the cases in [Optional Settings](#optional-settings) applies to you.

## Step 3: Sign In to GitHub Copilot

1. Click **Sign in to GitHub Copilot** in the status bar, at the bottom right of the Studio.

   ![](images/18_copilot_status_bar.png)

2. In the dialog, click **Copy** to copy the code, and then click **Open GitHub**.

   ![](images/18_copilot_sign_in.png)

3. On the GitHub page, sign in if needed, paste the code and approve the request.
4. Return to the Studio and click **I have authorized**.

The status bar item now shows your GitHub account. Clicking it again signs you out.

You need to sign in from the Studio even if you already use GitHub or Copilot on the same machine. The Studio does not use an existing GitHub CLI sign-in or a token from an environment variable.

## Step 4: Choose Copilot Models for the Agents

Signing in makes the Copilot models available, but the agents do not start using them automatically. Agents get their model from a [model alias](06_ai_configuration_and_settings.md#model-aliases), and the default aliases do not include Copilot models.

1. In AI Configuration, open **Model Aliases** and select `default/tier-high`.
2. Under **Selected Model**, choose a model that starts with `copilot/`.
3. Do the same for `default/tier-standard`.

@k2-assistant uses `default/tier-high`. Its worker sub-agent, k2-worker, and the read-only Fabric agents use `default/tier-standard`.

To check the setup, open the AI Chat and ask a question about your project. To return to the default models, set **Selected Model** back to **[Default list]**.

## Optional Settings

Most users should leave these fields empty.

<table>
  <thead>
    <tr>
      <th>Setting</th>
      <th>When to use it</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>Model Overrides</strong><br><code>ai-features.copilot.modelOverrides</code></td><td>To offer a fixed list of models instead of the list read from your subscription. Add one model ID per entry, without the <code>copilot/</code> prefix.</td></tr>
    <tr><td><strong>Enterprise Url</strong><br><code>ai-features.copilot.enterpriseUrl</code></td><td>If your company uses its own GitHub Enterprise domain, for example <code>github.mycompany.com</code>. Sign in again after changing it. A Copilot Business or Enterprise subscription on GitHub.com does not need it.</td></tr>
    <tr><td><strong>Executable Path</strong><br><code>ai-features.copilot.executablePath</code></td><td>If the Studio does not find the CLI. Enter the full path of the <code>copilot</code> executable, or of its folder, on the Studio server. An administrator can set the <code>COPILOT_CLI_PATH</code> environment variable of the Studio server instead.</td></tr>
  </tbody>
</table>

## Troubleshooting

If no Copilot models appear, open **AI Configuration > Providers & Models > GitHub Copilot** and scroll down to **Model Discovery**. It shows the status and any error. After fixing a problem, click **Retry**.

<table>
  <thead>
    <tr>
      <th>Problem</th>
      <th>What to do</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>The status bar does not show <strong>Sign in to GitHub Copilot</strong></td><td>Check that AI features and the Copilot provider are both enabled.</td></tr>
    <tr><td>"Could not find the GitHub Copilot CLI"</td><td>Install the CLI on the Studio server (step 1). If it is already installed, set <strong>Executable Path</strong>.</td></tr>
    <tr><td>"The configured GitHub Copilot CLI does not exist or is not executable"</td><td>Correct <strong>Executable Path</strong>, or clear it so that the Studio searches for the CLI.</td></tr>
    <tr><td>The CLI "does not provide the interface this integration needs"</td><td>In V8.5.2 to V8.5.5, install CLI version 1.0.84, as described in step 1, and click <strong>Retry</strong>. Do not follow the advice in the message to run <code>npm install -g @github/copilot</code>: it installs the latest CLI, which these versions cannot load.</td></tr>
    <tr><td>"Authorization expired or was denied"</td><td>Click <strong>Try Again</strong> to get a new code.</td></tr>
    <tr><td>"GitHub Copilot rejected the request as not authorized for this account"</td><td>The sign-in worked, but the GitHub account has no access to Copilot. See <a href="#check-your-copilot-access">Check Your Copilot Access</a>.</td></tr>
    <tr><td>You are signed in, but no Copilot models are listed</td><td>Check <strong>Model Discovery</strong> for an error. Also check that <strong>Model Overrides</strong> is empty.</td></tr>
    <tr><td>The agents still use another model</td><td>Select a Copilot model for the aliases (step 4). Also check the model selected in the chat input.</td></tr>
  </tbody>
</table>

### Check Your Copilot Access

Signing in from the Studio can succeed even if your GitHub account has no access to Copilot. In that case, **Model Discovery** shows a "not authorized" error and no Copilot models are listed.

1. Check which GitHub account is shown in the Studio status bar.
2. In a browser, sign in to GitHub with the same account and open [github.com/settings/copilot](https://github.com/settings/copilot).
3. Check what the page shows:
   - **You have a Copilot plan** - if the plan comes from your company, ask its GitHub administrator to check that the organization's policies allow the **Copilot CLI**.
   - **"Admins have enabled Copilot for this organization, but you don't have access"** - your company uses Copilot, but you have not been assigned a seat. Click **Ask admin for access**. If several organizations are listed, you need access from only one of them.
   - **No plan and no organization that offers Copilot** - get a Copilot subscription, or sign in from the Studio with an account that has one.
4. When you have access, click your account name in the Studio status bar to sign out, and then sign in again.
5. Under **Model Discovery**, click **Retry**. The Copilot models should now be listed.

## See Also

- [AI Configuration: Managing Agents and Settings](06_ai_configuration_and_settings.md)
- [AI Features Settings](15_ai_features_settings.md#ai-enablement-and-llm-providers)
- [Custom LLM Providers](16_custom_llm_providers.md)
- [Security and Privacy](13_security_and_privacy.md)
