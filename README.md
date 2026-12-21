# HD-Encode Search+ 🔎🟥

[![HDEncode-Search-Plus.png](https://i.postimg.cc/gJqfXwQR/HDEncode-Search-Plus.png)](https://postimg.cc/Kkj9CYZv)

A userscript that upgrades HDEncode with instant filtering, fast parallel page scanning, smart search, sorting, filter presets, quick release tools and a modern light / dark interface.

Built for people who want to find releases faster without fighting the default layout.

[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://buymeacoffee.com/SinZZzz)

[![Release](https://img.shields.io/github/v/release/xXSalamanderXx/HDEncode-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/HDEncode-Search-Plus/releases) [![Top language](https://img.shields.io/github/languages/top/xXSalamanderXx/HDEncode-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/HDEncode-Search-Plus) [![License](https://img.shields.io/github/license/xXSalamanderXx/HDEncode-Search-Plus?style=for-the-badge)](./LICENSE)

---

## Highlights ✨

- ⚡ **Fast parallel scanning**: **Search** loads the pages of a listing several at a time, in order, with duplicates removed
- 🔎 **Instant live filtering**: type and the loaded releases filter immediately, even with hundreds of results
- 🎛️ **Filters**: Dolby Vision, HDR, resolution, minimum IMDb rating, size range (GB and MB) and release group
- ↕️ **Advanced sorting**: name A–Z / Z–A, highest rated, most downloaded, newest year, largest or smallest
- 🔖 **Filter presets**: save your favourite filter combinations and apply them in one click
- 🧰 **Release tools** on every release: **IMDb**, **Trailer**, **Links** and **NFO**, without leaving the listing
- 🔓 **Unlock links in place**: pass the site's link check right inside the **Links** panel, no new tab, and the links are remembered
- 📥 **Download link pills** in HDEncode's host colours (Rapidgator, Nitroflare, Uploady, Mega, 1Fichier, Uploadgig, Katfile, FileFox, DDL…) with a **one-click copy** circle at the end
- 🎨 **Light / dark / auto themes** with 8 accent colours (HDEncode red by default), or any colour you pick
- 📌 **Sticky bar** that stays on screen while you scroll, and **minimises to a floating, draggable logo**
- 🔔 **Notifications** when a search finishes, stops or fails, with handy actions like **Undo** and **Try again**
- ⌨️ **Keyboard shortcuts**, and **settings shared** across all HDEncode domains and open tabs

---

## Features 🧩

### 🔎 Search & Scanning
- **Live filtering:** typing in the search box filters the releases already on the page straight away.
- **Search button / Enter:** scans the pages of the current listing. Pages load in parallel (3 at a time by default, adjustable from 1 to 6) and are added in page order. Duplicates are skipped, and the scan stops by itself at the last page.
- **Safety cap:** HDEncode's home, tag and quality pages don't say how many pages they have (the home page alone goes back more than 10,000), so a scan of those stops after 100 pages. Change it in **Settings → Page scanning**.
- **Back to Top:** reach the end (the bottom of the page) and a **Back to Top** toast appears at the bottom of the screen. Click it to jump to the top. It stays until you close it with ✕ or scroll back up a bit.
- **Progress bar and status** show how many pages and releases have been scanned. **Stop** ends a scan at any time.
- **Custom pagination:** the site's page numbers are replaced with cleaner buttons that match the bar, and when the sticky bar has shrunk while scrolling it grows back to full size in the last 5% of the scroll, so the page buttons are there without scrolling up. Permanent **First** and **Last** buttons jump to either end of the listing (HDEncode never says how many pages there are, so the first click on Last finds it with a quick lookup).

### 🔤 Smart Search
Click **Search tips** under the search box for a quick reminder of everything below.

| You type | It finds |
| --- | --- |
| `cat in the hat 2160p` | Words in that order, ignoring dots, dashes and spaces (finds `The.Cat.In.The.Hat.2003.2160p`) |
| `"web-dl"` | An exact phrase that must also appear |
| `-remux` | Hides releases containing that whole word |

Matching ignores case and accents.

### 🎛️ Filters
- **Dolby Vision** and **HDR** toggle chips, read from HDEncode's own DV and HDR badges
- **Resolution:** 2160p, 1440p, 1080p, 720p, 576p, 480p
- **Minimum IMDb rating**, read from the ★ rating on each release (unrated releases can be hidden or kept)
- **Min / max size** in GB, with sizes in MB understood too
- **Release group**, with a count beside each group that updates with your other filters
- **Sort:** site order, name A–Z, name Z–A, highest rated, most downloaded, newest year, largest first, smallest first
- A **live count** in the header ("12 of 240") and a friendly **empty state** with a one-click **Clear filters**

### 🔖 Filter Presets
Open **Presets** at the end of the filter row, give your current filters a name and press **Save**. Each preset shows a short summary (for example `HDR · 2160p · ★ 7+`). Click one to apply it, or delete it with **Undo** if you change your mind. Presets are shared between all HDEncode domains.

### 🧰 Release Tools
Every release gets a small row of buttons:
- **IMDb** opens the release's IMDb page (or an IMDb search if it has none).
- **Trailer** searches YouTube for the trailer.
- **Links** shows the release's download links, grouped by host in HDEncode's host colours, with **Copy all**.
- **NFO** shows the release's media info, with **Copy** and **Open release**.

### 🔓 Unlocking Links
HDEncode protects download links with a check on each release page. HD-Encode Search+ does **not** bypass it: you always pass the site's own check yourself. It just makes that quicker:
- A locked release's **Links** panel shows which hosts it offers, with an **Unlock here** button.
- **Unlock here** brings the site's check into the panel, trimmed down to just the check and styled to match. Complete it and press the site's button.
- The links appear right there, in the same open panel, and the card stays where it was on screen. No new tab, no losing your place.
- Unlocked links are **remembered** (a green dot marks those releases), so next time the panel is instant. With **Remember unlocked links** off, they're shown once but not saved.
- Prefer the old way? **Open release page** unlocks in a new tab, and any open panel fills in by itself when you do.

### 📥 Download Links
On a release page, the real download links in the post become accent pills, with a download symbol at the end ringed in the host's colour.
The same pills are used in the **Links** panel on the listings.
- **Click the symbol** to copy the download link to your clipboard. It turns into a green check and a notification confirms the copy. Keyboard users can press <kbd>Enter</kbd> on it.
- **Click the name** to open the link as normal.
- Only real download links inside the release post are highlighted. Provider names in plain text or sentences, titles, tags, comments, sidebars and site links are ignored, and so are labels with extra words like `Rapidgator Search`. Labels such as `NiTROFLARE Backup`, `Mirror` or `UPLOADY Part 2` still count.
- Change the provider list in **Settings → Highlighting**.

### 🧭 Go To Menu
A quick-jump menu in the top right takes you to **Home**, **Movies**, **TV Shows**, **TV Packs**, **4K UHD** or **Top Downloads**, with the page you're on marked *You're here*. The entries are real links, so middle-click opens them in a new tab.

### 📌 Sticky Bar
As you scroll, the bar stays pinned to the top of the screen and trims itself down to the filters and search box. Turn it off in **Settings → Behaviour**.

The page itself scrolls like a normal page: the site's right-hand sidebar (Quality, Release Year, Categories, Recommended) stays in place in the page instead of pinning itself to the screen, which used to make the page judder, flicker or jump back to the top.

### 🪄 Minimise to a Floating Logo
The ⌃ button (or clicking the bar's logo) hides the bar and leaves a small floating square in the top right: the logo with a little expand arrow. **Drag it anywhere** on the screen (arrow keys work too) and it remembers the spot. The site's own pagination comes back while minimised, and a dot on the logo shows when filters are hiding releases. Click the logo to bring the bar back.

### 🔔 Notifications
Toasts at the top of the page keep you posted:
- **Search complete**: pages scanned, releases found and matches (with **Try again** if any pages failed)
- **Search stopped**: how far it got, with **Search again**
- **Search failed**: with **Try again**
- **Filters cleared**: with **Undo**
- **Link copied**: which host's link went to your clipboard
- **Links unlocked**: how many links were found and saved
- **Preset applied / deleted**: with **Undo**
- **Tip hidden**: with a shortcut to **Settings** and **Undo**

### ⚙️ Settings
Open settings with the ⚙️ cog in the top right, from your userscript manager's menu (Tampermonkey / Violentmonkey), or with <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd>. Changes apply instantly and save automatically. The installed version is shown as a pill in the main bar and in the settings header.

| Section | Options |
| --- | --- |
| **Appearance** | Theme (Auto / Dark / Light) · Accent colour (8 presets or custom) · Animations · Glow effects · Compact layout |
| **Behaviour** | Remember filters (and choose which ones) · Sticky bar · Release tools · Open releases in a new tab · Show the tip banner · Hide unrated releases · Hide releases with no size |
| **Page scanning** | Pages to scan (0 = every page) · Safety cap (default 100) · Parallel requests (1–6) |
| **Highlighting** | Highlight download links on / off · Edit the list of providers · Remember unlocked links · Clear saved links |
| **Reset** | Restore all defaults |

Settings are shared between all HDEncode domains and stay in step across open tabs. Your system's reduced-motion setting is respected.

### ❤️ Support Panel
The heart next to the cog opens the support panel, with Buy Me a Coffee, Star on GitHub and Report an Issue buttons.

### 💡 Tip Banner
A short tip explains the recommended workflow. Close it with the × and a notice tells you it can be turned back on in **Settings → Behaviour** (with an **Undo** button).

### ⌨️ Keyboard Shortcuts
| Key | Action |
| --- | --- |
| <kbd>/</kbd> | Jump to the search box |
| <kbd>Enter</kbd> | Scan the pages of the listing |
| <kbd>Esc</kbd> | Clear the search box, or close a panel / menu |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> | Open or close settings |
| Arrow keys | Move the floating logo (hold <kbd>Shift</kbd> for bigger steps) |

### 🚀 Performance
- Each release is read once and cached, so filtering and sorting never make the browser re-lay-out the page.
- Search, filters and saving are debounced, and the list is only reordered when the sort actually changes it.
- Cover images on scanned pages load lazily, so dozens of pages don't download every image at once.
- Saved links make the **Links** panel instant, with no extra requests.

---

## Supported Domains 🌍

Works on:

- `hdencode.org` / `www.hdencode.org`
- `hdencode.com` / `www.hdencode.com`
- `hdencode.ro` / `www.hdencode.ro`

Supports the home page, tag pages (Movies, TV Shows, TV Packs), quality pages (4K UHD), search results and release pages.

## Browser Support 🧭

Works in current versions of Chrome, Edge, Brave, Opera, Firefox (121+) and LibreWolf with **Tampermonkey** or **Violentmonkey**.

---

## Fast Install ⚡

1. Install a userscript extension first:
   - [Tampermonkey](https://www.tampermonkey.net/)
   - [Violentmonkey](https://violentmonkey.github.io/get-it/)

2. After the extension is installed, click the userscript link:
   - [Install HD-Encode Search+](https://github.com/xXSalamanderXx/HDEncode-Search-Plus/raw/refs/heads/main/HDEncode-Search-Plus.user.js)

3. Your extension should open an install prompt automatically.

4. Confirm the install, then open any supported HDEncode domain and start using it.

### Permissions
| Permission | Why |
| --- | --- |
| `GM_getValue` / `GM_setValue` | Save your settings, filters, presets and unlocked links (shared between all HDEncode domains) |
| `GM_registerMenuCommand` | Adds **Settings** and **Support** to your userscript manager's menu |
| `GM_addValueChangeListener` | Keeps settings, presets and links in step across open tabs |

Everything is stored locally by your userscript manager. Nothing is uploaded or shared.

Upgrading from v1? Your saved filters, remembered-filter choices and presets carry over automatically.

## Usage 📌

1. Search on the main site first, or open a section with **Go to**.
2. Type in the search box to filter the loaded releases instantly.
3. Narrow down with DV / HDR, resolution, rating, size or group, and pick a sort order. Save combinations you use often as a **preset**.
4. Press **Search** (or <kbd>Enter</kbd>) to scan the pages of the listing. Press **Stop** to end early.
5. Use **IMDb**, **Trailer**, **Links** and **NFO** on any release. On a locked release, press **Unlock here** in the Links panel.
6. Press **Clear** to reset all filters.
7. Click ⚙️ for settings, ❤️ to support development, or ⌃ to minimise the bar to a floating logo you can drag anywhere.

---

<p align="center">
  <b>⭐ Star the repo • ☕ Support development • 🚀 Explore more projects</b>
</p>

## ⭐ Show Your Support

If this repo has helped you, please consider giving it a **star** on GitHub!  
It really helps show support, motivates future updates, and encourages continued development. 🚀

Every ⭐ makes a difference and means a lot. Thanks for helping this project grow! 🙌

## ☕ Support Development

If you'd like to support my work even more, you can **buy me a coffee** here:  
[☕ buymeacoffee.com/SinZZzz](https://buymeacoffee.com/SinZZzz)

Your support helps keep development active and appreciated. 💙

## 🔍 Check Out My Other Repos

You might also like these projects:

- [🦁 SlimBrave](https://github.com/xXSalamanderXx/SlimBrave)
- [🦎 salamander-trackers](https://github.com/xXSalamanderXx/salamander-trackers)
- [📜 Salamander-Userscripts](https://github.com/xXSalamanderXx/Salamander-Userscripts)
- [🔎 RLSBB-Search-Plus](https://github.com/xXSalamanderXx/RLSBB-Search-Plus)
- [📷️ Caesium Image Compressor - Linux](https://github.com/xXSalamanderXx/caesium-image-compressor-linux)
- [📚 Arvio-Catalogs](https://github.com/xXSalamanderXx/Arvio-Catalogs)
- [🐺 librewolf-one](https://github.com/xXSalamanderXx/librewolf-one)

---

## Credit

This project was originally based on the idea and codebase from:

[mikeymuis/hdencode-filter-suite](https://github.com/mikeymuis/hdencode-filter-suite)

This fork has since been rewritten and expanded with substantial UI, search, navigation, performance and stability changes.

---

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/xXSalamanderXx/HDEncode-Search-Plus/issues).

Helpful info to include:
- browser and userscript manager
- the installed version (shown in the bar and in Settings)
- page URL
- what you clicked
- whether a Search was running

---

## Disclaimer

This repository is provided for general educational and informational use only.

By accessing, using, modifying, or distributing this repository, you agree that:

- **Use at Your Own Risk:** You are solely responsible for how you use anything provided in this repository.
- **No Guarantees:** The software, documentation, and related materials are provided **"as is"**, without warranty of any kind, express or implied.
- **No Liability:** The authors, maintainers, and contributors are not liable for any claims, damages, losses, or other liabilities arising from the use of this project.
- **Legal Compliance:** You are responsible for making sure your use of this project complies with any laws, rules, or policies that apply to you.
- **Not Legal Advice:** Nothing in this repository or its documentation should be considered legal advice.

---

## License 📄

Licensed under the [MIT License](LICENSE)
