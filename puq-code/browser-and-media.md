---
title: Browser & Media
description: Let puq code use a browser, control desktop apps, and create images, speech, music, and video.
parent: puq code
nav_order: 6.7
last_modified_date: 2026-12-29
---

# Browser & Media

## Built-in browser

puq code has its own browser. The agent uses it for pages that need a login, JavaScript, or clicks. It can fill in forms, take screenshots, read the console and network requests, and save pages as PDF. Simple pages are read directly, without a browser.

You don't need to turn anything on. Describe what you want:

> Open http://localhost:3000, sign in with the test user, and find out why the chart is empty.

The browser is Chromium and runs without a window:

| Command | Effect |
|---------|--------|
| `/browser visible` | Show the browser window |
| `/browser headless` | Run without a window again |
| `/browser` | Switch between the two |

The choice is saved. It affects only puq's own browser, not your Chrome.

### Which browser is used

- **macOS:** puq downloads its own Chromium on first use (about 180 MB) and leaves your Chrome alone.
- **Linux x64:** puq uses an installed Chrome or Chromium. If there is none, it downloads one.
- **Linux arm64:** there is nothing to download. Install Chromium first, for example with `apt-get install chromium`.

To use a specific browser, set `PUPPETEER_EXECUTABLE_PATH` to its path.

### Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `browser.enabled` | `true` | Turn the browser off, for example to use a browser MCP server instead |
| `browser.headless` | `true` | Run without a window |
| `browser.screenshotDir` | not set | Keep full-size screenshots in this folder. Otherwise they go to a temporary folder |
| `browser.idleCloseSec` | `1800` | Close idle tabs of puq's own browser after this many seconds. `0` keeps them open |
| `browser.relay` | `false` | [Use your own Chrome](#use-your-own-chrome) |
| `browser.cdpUrl` | not set | [Connect to a browser you started](#connect-to-a-browser-you-started) |

Downloads go to a temporary folder unless the agent chooses another one.

---

## Use your own Chrome

The browser relay lets the agent work in your Chrome, where you are already logged in.

1. Write the extension to your disk:

   ```sh
   puq browser-relay install
   ```

2. Open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked**, and select `~/.puq/browser-relay/extension`.
3. Turn on the setting:

   ```sh
   puq config set browser.relay true
   ```

The extension's badge shows `on` when it is connected. puq starts the relay by itself.

{: .warning }
The agent can use every site you are logged in to, and sites see its actions as yours. In the default `yolo` mode it does this without asking. Consider a separate Chrome profile, or [approval rules]({% link puq-code/configuration.md %}#tool-approval).

What to expect:

- The agent opens its own background tabs and collects them in a `puq` tab group. It does not touch the tab you are using, unless you ask it to work there.
- Tabs that puq opened are closed when it is done with them.
- Chrome shows a debugging notice while the agent uses a tab.
- Subagents use puq's own browser by default, not your Chrome.

{: .important }
If you installed the extension before puq 1.8, run `puq browser-relay install` again and reload the extension in `chrome://extensions`. It needs new permissions.

### Another port

The relay listens on `http://127.0.0.1:9224`. To use another port, start the relay yourself and tell puq where it is:

```sh
puq browser-relay --port 9333
puq config set browser.relayUrl http://127.0.0.1:9333
```

Set the same port in the extension's options. With `--token <text>`, the relay accepts only an extension that has the same token in its options. `--no-group` turns the tab group off.

### Connect to a browser you started

If a Chrome or Chromium is already running with remote debugging, give puq its address:

```yaml
browser:
  cdpUrl: http://127.0.0.1:9222
```

Add `connectedOnly: true` to refuse every other browser.

---

## Computer use

With computer use, the agent can see your screen and control desktop apps with the mouse and keyboard. It is off by default.

| How | Effect |
|-----|--------|
| `/computer on`, `/computer off` | Turn it on or off for this session |
| `puq config set computer.enabled true` | Turn it on for new sessions |

- **macOS:** give your terminal app the **Screen Recording** and **Accessibility** permissions in System Settings, then restart it.
- **Linux:** screenshots work on X11, but not on Wayland.

{: .warning }
In the default `yolo` mode the agent clicks and types without asking. Before you turn computer use on, switch to `write` mode or set `tools.approval.computer` to `prompt`. For web pages, use the built-in browser instead.

---

## Images, speech, music, and video

With a puq API key, the agent can create media. Ask for what you need:

> Create a 16:9 hero image of a lighthouse at night and save it in `assets/`.

| Media | Command to choose the model |
|-------|-----------------------------|
| Images | `/image` |
| Speech | `/voice` |
| Music | `/music` |
| Video | `/video` |
| Transcription of audio files | `/transcribe` |

- Run a command alone to pick a model from a list. Add a model and a prompt to use it right away: `/image <model> <prompt>`. This model is then also used for later requests.
- Images, music, and video are saved in `<project>/.puq/media/`. Speech goes to the file that the agent chooses.
- Images are created from text only. Editing an existing image is not supported, and neither are the 3:2 and 2:3 formats.
- A video can take up to 10 minutes.
- Every request is charged to your puq balance.

{: .note }
Speech uses the model `puqai/openai/tts-1` until you choose another one. OpenAI shuts this model down on January 6, 2027. Choose a different model with `/voice` before then.

To turn image creation off, set `generate_image.enabled` to `false`. For speech, use `speechgen.enabled`. `puq.tools.enabled` turns off music, video, transcription, and the [puq apps and workflows]({% link puq-code/built-in-tools.md %}#puq-apps-and-workflows) tools.

---

## Images in the conversation

| Setting | Default | Description |
|---------|---------|-------------|
| `images.autoResize` | `true` | Shrink attached images to 1568 px on the longest side |
| `images.blockImages` | `false` | Never send images to the model |
| `images.describeForTextModels` | `true` | Let a vision model describe images when your model can't see them |

Models accept a limited number of images per request. In long sessions, older images are left out and shown to the model as `[image omitted: provider image limit]`. Attach an image again if the agent needs it. `/shake images` removes all images from the context.
