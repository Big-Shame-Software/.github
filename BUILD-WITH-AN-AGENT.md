---
title: Build with a coding agent
status: draft
---

# Build with a coding agent

Big Shame ships source only, so someone has to build the apps. A coding agent can do the typing while you watch.

## Before you start

- A Mac running the macOS version the app's README states.
- Xcode, installed and opened once, with its licence accepted.
- One coding agent, installed and signed in. Each one needs its own account or API key, and depending on the provider, using it may cost money. Check the provider's own pricing page.
- [Homebrew](https://brew.sh), only if the app's README asks for a package (Gullfire asks for `xcodegen`, for example).

The apps here are signed ad hoc, so no Apple developer account is needed.

## Get the source

BestImage is the example. For another app, replace the name.

1. In **Terminal**, run `git clone https://github.com/Big-Shame-Software/BestImage.git`.
2. Run `cd BestImage`.

You should see no errors, and `ls` should list the project files.

No git? On the app's GitHub page, choose **Code > Download ZIP**, unzip it, and open **Terminal** in the unzipped folder.

## Start the agent in that folder

Run the agent from inside the app's folder, so it reads that app's files. Install commands below are the ones each project's official page gives for macOS. Other install methods exist; see each project's page.

| Agent | Install | Start |
| --- | --- | --- |
| Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash` | `claude` |
| Codex CLI | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` | `codex` |
| Qwen Code | `curl -fsSL https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen-standalone.sh \| bash` | `qwen` |

Sign-in happens on first start. Claude Code opens a browser. Codex offers "Sign in with ChatGPT" or an API key. In Qwen Code, run `/auth`. After a script install, open a new Terminal window so the new command is found.

## Paste this prompt

```text
Read README.md, and docs/build.md if it exists. Build this app by following its
Build instructions. Don't change any source files. If a tool is missing, tell me
what to install instead of working around it. When it's done, tell me where the
built .app is.
```

You should see the agent read the README, propose commands, and finish with a path to a `.app`.

## Approving commands

Each agent can be set to ask before it runs a command or changes a file. Keep that setting on for a build, and read each command before you say yes. Defaults differ between agents and versions, so check its permission or approval setting before you start (in Codex, it's `/permissions`).

- Expected: `xcodebuild`, `./Scripts/build-app.sh`, `xcodegen generate`, and, when the README asks for one, `brew install <package>`.
- Not expected: `sudo`, or edits to source files. If the agent asks for either, say no, and check the app's README.

## If this didn't work

- **`xcode-select: error`**: Terminal can't find Xcode. Run `sudo xcode-select -s /Applications/Xcode.app`, then ask the agent to try again.
- **The agent changed source files**: if you cloned with git, run `git restore .` in the app's folder to undo changes to existing files. That leaves any new files the agent made; `git status` lists them so you can delete them.
- **A tool is missing**: install it as the README says, then tell the agent to carry on.
- **The build fails**: open an issue on that app's repo, and paste in the last lines of the output and your macOS and Xcode versions.

## The agent is optional

Building in Xcode by hand still works. Each app's README has the steps.

N©! Big Shame Software. Everything here is public domain.
