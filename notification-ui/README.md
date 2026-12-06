# Notification UI Components

Free, open-source notification UI components. Every component is **one self-contained HTML file**. There is nothing to install and no build step.

**Live demo:** after you turn on GitHub Pages (see "Publish a live demo" below), your demo link will be `https://YOUR-USERNAME.github.io/notification-ui-components/`.

## Components

| Component | File | Features |
|---|---|---|
| Notification Component | `components/notification-component.html` | Bell with unread badge, glass panel, All/Unread tabs, mark all read, dismiss each item, restore, message popup with feedback box, owner broadcast updates |
| Notification Inbox | `components/notification-inbox.html` | Bell + inbox panel, tabs, mark all read, clear all, light/dark mode |
| Notification Popup | `components/notification-popup.html` | Centered popup card with fade/scale animation (Tailwind via CDN) |
| Dynamic Island Notification | `components/dynamic-island-notification.html` | iPhone-style island: pill, compact, full card, reply confirmation |

## Setup

### Option 1: Just open it
1. Click the green **Code** button → **Download ZIP**, then unzip.
2. Double-click any file inside `components/`. It opens in your browser.

### Option 2: Clone with Git
```bash
git clone https://github.com/YOUR-USERNAME/notification-ui-components.git
cd notification-ui-components
```
Then open `index.html` in your browser.

### Option 3: Local server (optional)
```bash
python -m http.server 8000
```
Open http://localhost:8000

## Use in your own project

Each file has three clearly marked parts: CSS, HTML and JS.

1. Copy the CSS into your stylesheet.
2. Copy the HTML into your page.
3. Copy the JS into your script file.

In `notification-component.html`, delete the block marked `DEMO BACKDROP ONLY`. It only styles the demo background.

## Connect your own data

Notification Component ships with sample data. Replace the `items` array at the top of its script with data from your API.

| What | Where to change it |
|---|---|
| Notification list | The `items` array: `{ id, a, t, r, b, m, u }` (initials, name, role, body, time, unread) |
| Feedback box | Find the `TODO` comment in the send handler and send the text to your backend |
| Owner updates | Call `setBroadcasts([{ id, title, body, at }])` when updates change, and `enableOwner(send, retract)` for the owner only |

Note: the "ADAPTER" block at the bottom of `notification-component.html` only runs inside the claude.ai artifact runtime. On your own site it does nothing, so the owner "Post update" button stays hidden until you call `enableOwner(...)` with your own backend functions. Read and dismissed state is saved in the browser with `localStorage` and synced across tabs with `BroadcastChannel`.

## Publish a live demo (GitHub Pages)

1. Open your repo on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. Wait about a minute. Your demo is live at `https://YOUR-USERNAME.github.io/notification-ui-components/`.

## Contributing

Everyone is welcome to improve these components or add new ones. Read [CONTRIBUTING.md](CONTRIBUTING.md). The short version: fork, change, open a pull request.

## License

MIT. Free to use, copy and modify, including commercially. See [LICENSE](LICENSE).
