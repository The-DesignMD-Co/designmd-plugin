# DesignMD

Build pages from the real sections of sites you admire. Tell your agent which sites you like. DesignMD gives it their real sections, with colors and fonts, to build your page from.

## What you get

- **The DesignMD MCP server**, connected with your license key. It is hosted at `https://www.designmd.co/api/mcp`.
- **One skill, `designmd`**. It makes your agent reach for DesignMD when you ask for design work, also when you do not name it.

## Install in Claude Code

```bash
claude plugin marketplace add The-DesignMD-Co/designmd-plugin
claude plugin install designmd@designmd
```

Then start Claude Code and add your license key. It stays in the credential store of Claude Code. The same command changes it later:

```text
/plugin configure designmd@designmd
```

## Install in Codex

```bash
codex plugin marketplace add The-DesignMD-Co/designmd-plugin
codex plugin add designmd@designmd
```

Codex reads your license key from the variable `DESIGNMD_TOKEN`. Set it before you start Codex, in a way that keeps the key out of your command history. On macOS and Linux, run this, paste the key and press Enter:

```bash
read -rs DESIGNMD_TOKEN && export DESIGNMD_TOKEN
```

That lasts until you close the window. To keep it, open your shell profile in a text editor and add `export DESIGNMD_TOKEN="YOUR_LICENSE_KEY"`.

On Windows, run this in PowerShell, paste the key, then open a new window:

```powershell
[Environment]::SetEnvironmentVariable("DESIGNMD_TOKEN", (Read-Host "License key"), "User")
```

A shell profile and the Windows user settings hold the key as plain text on your computer.

## Your license key

You get a key with a trial, a plan or a credit pack from the [pricing page](https://www.designmd.co/pricing). It is then on [your DesignMD page](https://www.designmd.co/pro) and in your welcome email. If a plan or a limit stops a request, the answer says why and gives the link.

## Try it

- Use DesignMD. Build a landing page for my product like Linear.
- Use DesignMD. Show me three pricing sections from real websites, with pictures. I pick one, then you build it.
- Use DesignMD. Check my home page against Linear's design and fix what is off.

## What it sends

The plugin runs no program on your computer and has no hooks. Your agent calls the DesignMD server over HTTPS with your license key and what each call needs: your request or brief, the names of sites and sections, design decisions it records, and, when it checks a page, the HTML, CSS, address or a picture of that page. The skill checks a page after a build, also when you did not ask for it. We save a record of builds and may save the words of your requests and your design decisions, as our [privacy policy](https://www.designmd.co/privacy) describes.

Section pictures and design files describe public websites. They are not made or approved by those brands. Use your own name, logo and words.

## Help

See the [setup page](https://www.designmd.co/mcp) or write to hello@designmd.co. The code of this plugin is under the MIT license. The library it connects to is a paid service with its own [terms](https://www.designmd.co/terms).
