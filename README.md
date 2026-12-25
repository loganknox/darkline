<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="branding/hero.png">
  <img src="branding/hero.webp" alt="Darkline. Your PDFs stay on your machine." width="100%">
</picture></p>

### Read, edit, sign and redact PDFs on your own computer. No account needed.

[**Try it in your browser**](https://anoma.ly/darkline/app/)

<br>

## What it does to a PDF

| Task | What you can do |
|---|---|
| **Edit** | Change the text that is already in the file, move images, add notes and stamps |
| **Redact** | Remove the text, shapes and pixels under the black bar |
| **Sign** | Fill in forms, sign with a certificate and verify signatures |
| **Read scans** | Recognize text on your device |
| **Export** | Markdown, plain text, Word, Excel and JSON |

<br>

## The same tools for scripts and agents

The `darkline` command does the work without a window. Add `--json` and a script can read the answer.

```sh
darkline info file.pdf --json
darkline sign file.pdf --cert signer.p12 --password-stdin -o signed.pdf
darkline verify signed.pdf --json
```

`darkline mcp` starts a local MCP server for coding agents. It is off by default and stays inside the folders you allow.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/flow-still.svg"><img src="branding/flow.svg" alt="One Rust core powers the desktop app, the browser app, the command line and the MCP server." width="100%"></picture>

<br>

## Install

On a Mac, with Homebrew:

```sh
brew install --cask darkline
brew install darkline-cli
```

Windows and Linux installers are on the [releases page](https://github.com/anomalyco/darkline/releases).

<br>

## Good to know

- The desktop app looks for updates every hour, and Anomaly counts those checks. You can turn automatic downloads off in the settings.
- Google Drive is optional in the browser app and needs a sign-in.
- If you connect an AI agent, that agent and its provider can read the documents it opens.

<br>

## Licence and credits

[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), copyright 2026 Anomaly.

Logan Knox edition, 25 December 2026: new covers, graphics and README, without the original automation files. Based on [anomalyco/darkline](https://github.com/anomalyco/darkline) by Anomaly, who wrote the software.

<br>

<a href="https://github.com/loganknox"><picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/sign-still.svg"><img src="branding/sign.svg" alt="Logan Knox" width="100%"></picture></a>
