# Phisheck

**Phishing or malicious websites warnings for your browser, computed entirely on your computer.**

Phisheck is currently available on: 

- **Chrome Web Store:** https://chromewebstore.google.com/detail/phisheck/idhkdfbjdpbfaagkdenpaobmhcjiekjp
- **Firefox Store:** to be released

Phisheck analysis every page you open with a machine-learning model that runs inside the
extension. If a page looks like phishing, a red bar appears at the top of the page and the
toolbar button shows a red badge. If the model does not detect as malicious nothing is shown. Phisheck makes no network
requests: **no page address or content ever leaves your machine**.

![Warning banner on a phishing page](assets/screenshot-banner.png)

| On 1,974 live pages from sites not used in training | Value at the default threshold (80%) |
|---|---|
| Phishing pages detected | **88.6%** (405 / 457) |
| Legitimate pages flagged | **2.0%** (30 / 1,517) |
| Feature extraction / inference per page (p95) | **7.8 ms / 0.11 ms** |

## Features

- **Banner and badge** on flagged pages, with the model's confidence level. The banner is a
  non-blocking bar in a Shadow DOM: page styles can't change or hide it, and it doesn't move the
  page.
- **Dismiss** a warning for this visit, or **Trust this URL** so it is never flagged again.
- **Settings:** an on/off switch, the warning threshold (50–99%), trusted pages, and trusted
  domains with or without their subdomains.
- **Single-page apps:** URL changes to a new path are checked again.
- **Incognito:** disabled by default, works only if you turn on *Allow in Incognito*.

![Toolbar popup on a flagged page](assets/screenshot-popup.png)
![Extension settings menu](assets/screenshot-settings.png)

## Privacy

- **No network connection:** the extension runs locally only. All analysis done to the websites visited is done on your machine using the machine learning model. No data is uploaded.
- **Everything is bundled:** the extension pages use the default Manifest V3 content security
  policy, so no remote code can run. The model ships inside the package as
  `models/model.json`.
- **Local storage only:** settings and trusted pages stay on your computer and are never
  synced. Per-tab results are kept in memory until the tab closes.
- **Few permissions:** `webNavigation` and `scripting`, `storage`, and access to http(s) sites
  only:

  | Permission | Used for |
  |---|---|
  | `webNavigation` | Noticing when a tab opens a new page, including single-page-app URL changes |
  | `scripting` + http(s) sites | Running the check inside the pages you open, without a click |
  | `storage` | Your settings, and each tab's current result |

- Full policy: [PRIVACY.md](PRIVACY.md).

## How it works

1. You seamlessly navigate the web, opening new webpages.
2. The extension waits for the page to settle (load, then up to 3 s for the network to go
   quiet). Then is extracts and analysis multiple features from the webpage.
3. The machine learning model provides a rating score on it's confidence that the page is malicious.
4. If the probability reaches your threshold, the tab gets the banner, the badge and the popup.


## Licence

[MIT](LICENSE)
