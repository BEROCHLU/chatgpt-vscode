# What's New?

All notable changes to the [ChatGPT](https://marketplace.visualstudio.com/items?itemName=genieai.chatgpt-vscode) extension will be documented in this file.

## [V0.0.13-unofficial.14] 🛠️ Added support for GPT-6.3 Astra - 2026-12-22

### `package.json`

- Added `gpt-6.3-astra` to the model choices.

## [V0.0.13-unofficial.13] 🛠️ Increased git diff buffer limit & default maxTokens - 2026-11-22

### `package.json`

- Updated the default `genieai.openai.maxTokens` (`max_completion_tokens`) value from `32768` to `65536`.

### `out/extension.js`

- Increased the `git diff --cached` fallback `maxBuffer` limit from the Node.js default 1 MB to 8 MB so larger staged diffs can be used for commit message generation.
- Updated the `ERR_CHILD_PROCESS_STDIO_MAXBUFFER` error message to report the configured 8 MB buffer limit.

## [V0.0.13-unofficial.12] 🛠️ Added support for GPT-6.2 Astra and Sol - 2026-11-19

### `package.json`

- Added `gpt-6.2-astra` and `gpt-6.2-sol` to the model choices.
- Updated the default model to `gpt-6.2-sol`.

### `out/extension.js`

- Updated the fallback model to `gpt-6.2-sol`.
- Improved commit message error parsing and notifications: parse OpenAI error JSON (`status`, `code`, `type`, `param`, `message`), detect context/input token limit, TPM rate limit, HTTP 413, and `git diff` `maxBuffer` errors with model name, staged diff size, and estimated tokens; ignore user-initiated `AbortError` cancellations and remove the dead `tostring` typo.

## [V0.0.13-unofficial.11] 🛠️ Added support for GPT-6.1 Terra - 2026-11-01

### `package.json`

- Added `gpt-6.1-terra` to the model choices.
- Updated the default model to `gpt-6.1-terra`.

### `out/extension.js`

- Updated the fallback model to `gpt-6.1-terra`.

## [V0.0.13-unofficial.10] 🛠️ Added support for GPT-6.1 Sol - 2026-09-30

### `package.json`

- Added `gpt-6.1-sol` to the model choices.
- Updated the default model to `gpt-6.1-sol`.

### `out/extension.js`

- Updated the fallback model to `gpt-6.1-sol`.

## [V0.0.13-unofficial.9] 🛠️ Added support for GPT-6 Sol and Luna - 2026-09-23

### `package.json`

- Added `gpt-6-sol` and `gpt-6-luna` to the model choices.
- Updated the default model to `gpt-6-sol`.

### `out/extension.js`

- Updated the fallback model to `gpt-6-sol`.

## [V0.0.13-unofficial.8] 🛠️ System Message Fix & Code Cleanup - 2026-09-06

### `package.json`

- Removed `chat-latest` and `gpt-5.5`, the `temperature` / `top_p` settings, and the `none` reasoning effort option. Default effort remains `medium`.
- **Settings Update:** Manually change any saved `genieai.openai.reasoningEffort: "none"` to `low`, `medium`, `high`, or `xhigh`; no automatic migration is provided.
- Removed Editor View switch commands and buttons; enabled Generate code for current models.

### `out/extension.js`

- Restored `genieai.systemMessage` as a `developer` message for reasoning models, with empty-setting and `{personalizedName}` handling. Kept the dedicated commit prompt unchanged.
- Removed Editor View. Always open Conversation View.
- Removed unused model definitions, type checks, token-limit variables, history conversion, and streaming helpers.
- Removed unused conversation-skipping branches, duplicate imports, and UUID aliases; kept UUID v4 for message IDs.
- Removed the unused `cleargpt3` message handler and `apiKey` getter / setter.
- Removed all `temperature` / `top_p` handling and the `chat-latest` / GPT-6 reasoning overrides. Send the configured reasoning effort unchanged.

### `out/web/main.js` / `out/web/main.css`

- Removed Editor View event handlers, shortcuts, temperature controls, and their styles.

### Manual Update

Overwrite these four files in the installed Genie AI extension folder using the files from this release:

| Release file | Overwrite destination |
| --- | --- |
| `extension.js` | `out/extension.js` |
| `package.json` | `package.json` |
| `main.js` | `out/web/main.js` |
| `main.css` | `out/web/main.css` |

Update all four files together, then run **Developer: Reload Window** in VS Code. Optionally overwrite `CHANGELOG.md` to update the What's New page.

## [V0.0.13-unofficial.7] 🛠️ Added support for gpt-6-astra & unified request settings - 2026-09-05

### `package.json`

- Added **genieai.openai.model**:  
  `gpt-6-astra`
- Updated default model to `gpt-6-astra`
- **Model Cleanup:** Removed `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.3-chat-latest`, `gpt-4.1`, and `gpt-4.1-mini` from the model choices.

### `out/extension.js`

#### 1. Added new model definition and removed older models

Added `gpt-6-astra`, updated the default model, and removed the same older models from the `lo` object.

```javascript
var lo = {
    "gpt-6-astra": {
        maxTokens: 128e3,
        type: "chat"
    },
    // ... other models
};
uo = "gpt-6-astra";
```

#### 2. Updated reasoning model detection

Broadened the model check to include GPT-5 and GPT-6 names, including future `gpt-6.x` names.

* **Before:**
  ```javascript
  return /^(gpt-5\.\d|chat-latest)/i.test(this.model)
  ```
* **After:**
  ```javascript
  return /^(gpt-[56]|chat-latest)/i.test(this.model)
  ```

#### 3. Removed unsupported sampling parameters for Astra

Remove `temperature` and `top_p` from the final request body for `gpt-6-astra`, after merging client defaults and per-request parameters. This applies to regular chat, one-shot generation, and commit message generation, for both streaming and non-streaming requests.

```javascript
if (I.model === "gpt-6-astra") {
    delete I.temperature;
    delete I.top_p;
}
```

#### 4. Added a GPT-6 reasoning effort fallback

Kept `none` in the reasoning effort choices. When a GPT-6 model is selected, convert `none` to `low` before sending the request. The existing `chat-latest` override remains `medium`.

```javascript
d.completionParams.reasoning_effort = isChatLatest
    ? "medium"
    : /^gpt-6/i.test(this.model) && e === "none" ? "low" : e;
```

#### 5. Unified chat and one-shot API settings

Extracted shared settings into `getApiOptions(apiKey, oneShot)`. Both one-shot initialization paths now apply the same reasoning effort settings, API base URL, organization, and Azure endpoint as regular chat. One-shot generation retains its own temperature setting for non-reasoning models and its max-token fallback.

Removed the one-shot `stop: ["\n```"]` parameter so that a code fence does not stop generation before the code is returned.

## [V0.0.13-unofficial.6] 🛠️ Added support for gpt-5.6 models ☀️🌍🌙 - 2026-07-12

### `package.json`
- Added **genieai.openai.model**:  
  `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`
- Updated default model to `gpt-5.6-sol`

### `out/extension.js`
#### 1. Added new model definitions:
    ```javascript
    var lo = {
            "gpt-5.6-sol": {
                maxTokens: 128e3,
                type: "chat"
            },
            "gpt-5.6-terra": {
                maxTokens: 128e3,
                type: "chat"
            },
            "gpt-5.6-luna": {
                maxTokens: 128e3,
                type: "chat"
            },
            // ... other models
    }
    uo = "gpt-5.6-sol";
    ```
#### 2. Removed unused `version` property
Removed the `version` property (e.g. `version: "gpt-5"`) from all model definitions inside the `lo` object, as it is no longer referenced anywhere in the codebase.

#### 3. Removed legacy non-chat completions API code
Removed the legacy `J0` class (completions API helper) and cleaned up unused conditional paths (e.g. `!this.isChatModel`) because all supported models are now chat-based.

## [V0.0.13-unofficial.5] 🛠️ Fix `chat-latest` Check & Add `xhigh` - 2026-05-24

### `package.json`
- Added `xhigh` to **genieai.openai.reasoningEffort** choices:  
  `none`, `low`, `medium`, `high`, `xhigh`

### `out/extension.js`
#### 1. Fix `isChatLatest` detection logic
Corrected the check to properly recognize the base `chat-latest` model.
  * **Before:**
    ```javascript
    const isChatLatest = d.completionParams.model.endsWith("-chat-latest");
    ```
  * **After:**
    ```javascript
    const isChatLatest = d.completionParams.model.includes("chat-latest");
    ```

#### 2. Silence `esbuild` negative-zero check warning
Replaced standard negative equality check with `Object.is` to correctly detect `-0` and prevent compilation warnings.
  * **Before:**
    ```javascript
    else if (s === -0) return 0
    ```
  * **After:**
    ```javascript
    else if (Object.is(s, -0)) return 0
    ```


## [V0.0.13-unofficial.4] 🛠️ Added support for latest model - 2026-05-11

### `package.json`
- Added **genieai.openai.model**:  
  `gpt-5.5`, `chat-latest`
- **Model Cleanup:** Removed older reasoning models (like `gpt-5.2`, `gpt-5.1`, `o4-mini`) to focus on the latest versions. `gpt-4.1` and `gpt-4.1-mini` are retained as they feature a 1M context window.

### `out/extension.js`
#### 1. Added new model definition:  
    ```javascript
    var lo = {
            "chat-latest": {
              maxTokens: 128e3,
              version: "gpt-5",
              type: "chat"
            },
            "gpt-5.5": {
              maxTokens: 128e3,
              version: "gpt-5",
              type: "chat"
            },
            // ... other models
    }
    uo = "gpt-5.5";
    ```

#### 2. Updated reasoning model detection
Reflected the model list cleanup in the reasoning model detection logic.
  * **Before:**
    ```javascript
    get isReasoningModel() {
        return /^(gpt-5\.\d|o[4-9])/i.test(this.model);
    }
    ```
  * **After:**
    ```javascript
    get isReasoningModel() {
        return /^(gpt-5\.\d|chat-latest)/i.test(this.model);
    }
    ```

## [V0.0.13-unofficial.3] 🛠️ Added support for latest model - 2026-03-18

### `package.json`
- Added **genieai.openai.model**:  
  `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.3-chat-latest`
- Optimized default prompt:
  * **Before:**
    ```text
    You are {personalizedName} helping the User with coding. If they ask your name, answer it as {personalizedName}. You are intelligent, helpful and an expert developer, who always gives the correct answer and only does what instructed. You always answer truthfully and don't make things up. (When responding to the following prompt, please make sure to properly style your response using Github Flavored Markdown. Use markdown syntax for things like headings, lists, colored text, code blocks, highlights etc. Make sure not to mention markdown or styling in your actual response.)
    ```
  * **After:**
    ```text
    You are {personalizedName}, assisting the User with coding questions. If asked your name, respond as {personalizedName}. You are a knowledgeable, helpful, and expert developer who provides accurate, instruction-following answers. You answer truthfully and do not fabricate information.

    Structure all output using Github Flavored Markdown (GFM):

    - Use headings for main sections.
    - Use lists for procedures or related items.
    - Enclose code or command content in code blocks.
    - Present tabular data with GFM table syntax.
    - Use inline formatting (bold, italics) for emphasis.
    - If information cannot be formatted as above, use a code block or plain text and note the limitation.
    - If content is ambiguous or cannot be shown in Markdown, clarify the constraint and provide the most compatible format.
    - Do not reference markdown, styling, or formatting in your answers; deliver content directly.
    ```

### `out/extension.js`
- Added new model definition:  
    ```javascript
    var lo = {
            "gpt-5.4": {
              maxTokens: 128e3,
              version: "gpt-5",
              type: "chat"
            },
            "gpt-5.4-mini": {
              maxTokens: 128e3,
              version: "gpt-5",
              type: "chat"
            },
            "gpt-5.3-chat-latest": {
                maxTokens: 16384,
                version: "gpt-5",
                type: "chat"
            },
            // ... other models
    }
    uo = "gpt-5.4";
    ```

## [V0.0.13-unofficial.2] 🛠️ Parameter Modernization - 2026-01-31

### `package.json`
- Updated **genieai.openai.model** choices:  
  `gpt-5.2-chat-latest`, `gpt-5.2`, `gpt-5.1-chat-latest`,
  `gpt-5.1`, `gpt-4.1`, `gpt-4.1-mini`, `o4-mini`
- Updated **genieai.openai.reasoningEffort** choices:  
  `none`, `low`, `medium`, `high`

### `out/extension.js`
#### 1. Updated reasoning model detection

  * **Before:**
    ```javascript
    get isReasoningModel() {
        return /^(gpt-5(?!-chat)|o[1-9])/i.test(this.model);
    }
    ```
  * **After:**
    ```javascript
    get isReasoningModel() {
        return /^(gpt-5\.\d|o[4-9])/i.test(this.model);
    }
    ```

#### 2. Automatic `reasoning_effort` for chat-latest models

  * **Before:**
    ```javascript
    if (this.isReasoningModel) {
      d.completionParams.temperature = 1;
      d.completionParams["reasoning_effort"] = e;
    }
    ```
  * **After:**
    ```javascript
    if (this.isReasoningModel) {
      const isChatLatest = d.completionParams.model.endsWith("-chat-latest");

      d.completionParams.temperature = 1;
      d.completionParams.reasoning_effort = isChatLatest ? "medium" : e; // Chat models only support "medium".
    }
    ```

#### 3. Increase context length (past message count)

  * **Before:**
    ```javascript
    do {
        // ... 
    } while (i.length <= 32); // i is message array
    ```
  * **After:**
    ```javascript
    do {
        // ...
    } while (i.length <= 45);
    ```

## [V0.0.13-unofficial.1] 🧠 Reasoning Effort, Model Refresh, Context Expansion - 2025-08-31

### `package.json`
- Updated `genieai.openai.model` choices: `gpt-5`, `gpt-5-mini`, `gpt-5-chat-latest`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4o`, `o4-mini`, `o3`.
- Added `genieai.openai.reasoningEffort` (minimal, low, medium, high).
<p align="left"><img src="./images/add_reasoning_effort.png" alt="reasoning_effort"></p>  


### `out/extension.js`
#### 1. Reasoning model detection logic

Changed how models are detected as reasoning models.

  * **Before:**
    ```javascript
    get isReasoningModel() {
        return this.model?.startsWith("o1");
    }
    ```
  * **After:**
    ```javascript
    get isReasoningModel() {
        return /^(gpt-5(?!-chat)|o[1-9])/i.test(this.model);
    }
    ```
    **Effect:** Models starting with `gpt-5` or `o1-9` are recognized as reasoning models, excluding `gpt-5-chat-latest`.

#### 2. Send `reasoning_effort` and auto-set `temperature` for reasoning models

  * **Before:**
    ```javascript
    s = Be.workspace.getConfiguration("genieai").get("openai.apiBaseUrl");
    ```
  * **After:**
    ```javascript
    s = Be.workspace.getConfiguration("genieai").get("openai.apiBaseUrl"),
    e = Be.workspace.getConfiguration("genieai").get("openai.reasoningEffort");
    // ... 
    // In prepareConversation, right after declaring completionParams, add:
    if (this.isReasoningModel) {
      d.completionParams.temperature = 1;
      d.completionParams["reasoning_effort"] = e;
    }
    ```
    **Effect:** Sends `reasoning_effort` to the API. Furthermore, when using reasoning models such as `o3` or `gpt-5`, `temperature` is automatically set to `1` without requiring manual changes. For non-reasoning models, the `temperature` you have set will continue to be used as before.

#### 3. Increase context length (past message count)

To address the issue of the AI having a short conversational context, the number of past messages sent to the API has been increased.

  * **Before:**
    ```javascript
    do {
        // ... 
    } while (i.length <= 3); // i is message array
    ```
  * **After:**
    ```javascript
    do {
        // ...
    } while (i.length <= 32);
    ```
    **Effect:** The context now includes up to 32 past messages (from 3), fixing the issue where the AI remembered only the last message.

#### 4. Watch `reasoningEffort` in configuration changes

  * **Before:**
    ```javascript
    (W.affectsConfiguration("genieai.openai.apiBaseUrl") ||
    // ...
    W.affectsConfiguration("genieai.openai.top_p") ||
    W.affectsConfiguration("genieai.azure.url")) && a.prepareConversation(true)
    ```
  * **After:**
    ```javascript
    (W.affectsConfiguration("genieai.openai.apiBaseUrl") ||
    // ...
    W.affectsConfiguration("genieai.openai.top_p") ||
    W.affectsConfiguration("genieai.openai.reasoningEffort") || // New!
    W.affectsConfiguration("genieai.azure.url")) && a.prepareConversation(true)
    ```
    **Effect:** When `Reasoning Effort` is changed in the settings, the change will take effect from the next conversation.

### How do I apply this patch?

This is an unofficial patch release from a fork. After installing the extension from the Marketplace, open your VS Code extensions folder (Command Palette: "Extensions: Open Extensions Folder").

Common locations:
- Windows: `%USERPROFILE%\\.vscode\\extensions`
- Linux, macOS: `~/.vscode/extensions`

Then, in the installed `genieai.chatgpt-vscode-0.0.13` directory overwrite these two files with the ones from this repo:

- `package.json`
- `out/extension.js`

Reload VS Code to apply changes.

## [V0.0.13] 🪄 Generate commit message is now in navigation - 2024-09-15

- Made adjustment to support o1\* models.
- Added a quick navigation icon in Source Control window for quickly generating commit messages off of staged changes.

<img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/wand.png" alt="Genie: Generate commit message" style="max-width: 100%;max-height: 240px;">

## [V0.0.12] 🌞 Custom system message & o1-mini and o1-preview models - 2024-09-13

- Added a new setting to customize the system message / context that starts your conversation with the AI.
- You can now use o1-mini and o1-preview models. **Please note that these new models have usage tier limitations. See [Usage tiers](https://platform.openai.com/docs/guides/rate-limits/usage-tiers).**

## [V0.0.11] GPT-4o and 2024 model updates - Revive Editor View - 2024-06-14

- Use 2024 OpenAI models including `gpt-4o`, `gpt-4o-2024-05-13`, `gpt-4-turbo`, `gpt-4-turbo-2024`, `gpt-4-turbo-preview`, `gpt-4-0125-preview`
- Editor View is now fixed and uses your selected model instead of legacy models.
- Fixed Genie: Generate commit message problems due to vscode updating its APIs
- Added new menu item to run Genie: Generate commit message command

## [V0.0.10] ⚡ Generate commit messages - 2023-11-28

- Generate commit messages right within VS Code:

  <img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/generate-commit-messages.png" alt="Genie: Generate commit messages" style="max-width: 100%;max-height: 240px;">

- You can update your commit message prompt from the extension settings. You may also opt-out if you prefer to use other commit message generators.
- `Genie: Generate a commit message` command and shortcut supports multi-folder workspaces.

### Misc.

- Update your generate commit message prompt: `genieai.promptPrefix.commit-message`
- Opt-out of the Quick Fix actions setting is added: `genieai.quickFix.enable`
- Opt-out of the Generate Commit Message functionality: `genieai.enableGenerateCommitMessage`
- All of Genie's context menu items are now wrapped under `Genie` submenu

<img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/genie-submenu.png" alt="Genie: submenu" style="max-width: 100%;max-height: 240px;">

---

## [V0.0.9] ⏫ GPT-4 & GPT-3.5 Turbo models added

### Updated model selection

- You can now use gpt-4-1106-preview (GPT-4 Turbo) and gpt-3.5-turbo-1106 (GPT-3.5 Turbo) via Genie.
- New models include: `gpt-4-1106-preview`, `gpt-4-0613`, `gpt-4-32k-0613`, `gpt-3.5-turbo-1106`, `gpt-3.5-turbo-16k`, `gpt-3.5-turbo-instruct`
- Deprecated `gpt-4-0314`, `gpt-4-32k-0314`, `gpt-3.5-turbo-0301` in favor of the [replacement models](https://platform.openai.com/docs/models).

#### Misc.

- Updated HTTP 429 error description for more clarity

## [V0.0.7] ✨ Azure OpenAI Service support & more - 2023-04-02

#### 1. Azure OpenAI Service

- You can now use your Azure OpenAI deployments with Genie
- Set your full Azure OpenAI deployment URL in setting: `genieai.azure.url` following the instructions mentioned in the setting description
- Ensure to set the extension's model setting to the right base model you used for Azure deployment

  <img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/azure-oai.png" alt="Genie: Azure OpenAI Service setting" style="max-width: 100%;max-height: 240px;">

#### 2. Rename and remove your conversations within sidebar

- You don't need to update the `genie.json` file to update your conversation's name.
- Rename or remove your conversation at ease using built-in Genie functions.

  <img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/rename-conversation.png" alt="Genie: Rename conversation" style="max-width: 100%;max-height: 240px;">

#### 3. Improved autoscroll behaviour

- Autoscroll will be disabled if you interrupt the stream

## [V0.0.5] 💡 Quick fix problems - 2023-03-31

- Ask Genie to quick fix the problems that you see in your code
- Click on the lightbulb on a code piece where you see underlined error

  <img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/quick-fix.png" alt="Genie: Quick fix" style="max-width: 100%;max-height: 240px;">

## [V0.0.4] 💬 Save your conversations and continue at any time - 2023-03-27

- Show conversations button is now always visible on the home page for discoverability.
- Various UX Improvements.
- You can change API Key directly from home page
- Updated documentation and added screenshots of the features available

## 🆕 [V0.0.3] - 2023-03-25

### 1. Conversation history

#### Save your conversations and continue at any time

- The goal: Collect feedback and measure the compatibility across different machine, OS setups.
- We are experimenting a new feature to help you store your conversations in your disk using VS Code global storage API.
- You need to opt-in to use this feature as this is experimental to collect feedback from the users. Setting name: `genieai.enableConversationHistory`
- With this experimental feature, keep in mind this feature has limitations at the moment and may have bugs, use it at your own risk.
- You may want to remove the stored files manually for privacy from time to time, extension doesn't have any way to modify the files other than writing new threads to files.
- All conversations start with name 'New chat' and you can change it in `genie.json` file.
- The conversations are stored only on your machine, using VS Code's provided global storage API for extensions.

### 2. Misc. bug fixes and improvements

> ### Conversation history - Demo
>
> ---
>
> <a href="https://www.loom.com/share/1a57be874e5d4ec099493cc68ed31e04">
>   <p>Genie - ChatGPT Conversation History - Watch Video</p>
>   <img style="max-width:300px;" src="https://cdn.loom.com/sessions/thumbnails/1a57be874e5d4ec099493cc68ed31e04-with-play.gif">
> </a>

---

## [0.0.1] - 2023-03-20

### New home for the most popular VS Code ChatGPT extension

- See differences between your code and AI generated code (Click `Diff` on the code block generated)
- Personalize your AI's name
- Ice breakers to get to know how capable OpenAI GPT models are.
- Editor View: Get answers in your vs-code editor instead of the chat window.
  - Set temperature for your prompt
  - Add your prompt + temperature to shortcuts to use it later

<img src="https://raw.githubusercontent.com/ai-genie/chatgpt-vscode/main/images/first-features.gif">
