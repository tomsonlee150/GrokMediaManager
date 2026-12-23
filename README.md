# Grok Media Manager

**A Chrome extension that turns the images and videos you made in Grok Imagine into a library you can tag, rate, categorize and search by prompt.**

Made by Kario Studio. Not affiliated with, endorsed by or sponsored by xAI or Grok.

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/dkfndiamgeiefohlonpjipakclppgeik?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/grok-media-manager/dkfndiamgeiefohlonpjipakclppgeik)

## Links

- **Official website**: [grokmedia.kario-studio.com/manager](https://grokmedia.kario-studio.com/manager/)
- **Chrome Web Store**: [Install Grok Media Manager](https://chromewebstore.google.com/detail/grok-media-manager/dkfndiamgeiefohlonpjipakclppgeik)
- **Video**: [Two-minute walkthrough](https://www.youtube.com/watch?v=MGLyww0HNMI)
- **Guides**: [How to organize your images, find an old prompt, fix folder problems](https://grokmedia.kario-studio.com/manager/guides/)
- **Pricing**: [Free and Pro](https://grokmedia.kario-studio.com/manager/#pricing)
- **FAQ**: [Questions](https://grokmedia.kario-studio.com/manager/#faq)

Only want to get your files out of Grok in bulk? [Grok Media Downloader](https://github.com/tomsonlee150/GrokMediaDownloader), a separate extension by the same developer, is made for that. The two work side by side.

## Features

### Sync your Grok Imagine library
Click **Sync Full Library** and the extension reads your library through your own signed-in grok.com tab. The first sync takes a few minutes; later syncs add only what is new. When the last full check is more than 7 days old, a sync reads the whole library again and hides items you deleted on Grok, keeping the copies you saved. You can also run that check yourself with **Check for deleted items** in the Manager or the side panel. Your uploads are left out by default.

### Find any prompt
Search your prompts, notes and media IDs. Grok's library list comes without most prompts, so after each sync the extension looks up the prompts of new items, in up to 25 conversations. For everything else, including most of a large library after the first sync, click **Recover prompts** in the Manager's sidebar. It reads the prompts from your Grok conversations and links videos to their source images. You can stop it and continue later.
[Guide: find a Grok Imagine prompt you used before →](https://grokmedia.kario-studio.com/manager/guides/find-grok-imagine-prompt/)

### Tags that sync with Grok
Tags are your Grok collections, synced both ways: add or remove a tag in the Manager and Grok changes too, and tags you add or rename on Grok come back on the next sync. Tags you remove on Grok take a later sync, so that nothing is removed by mistake. Tags in Grok's older folders are read too. There is no tag limit.

### Categories, ratings and notes
File items into a nested category tree, give them one to five stars and write notes. These stay on your device, and removing the extension deletes them; Backup & Restore (Pro) keeps a copy. Select many items to tag, rate or categorize them together.
[Guide: organize your Grok Imagine images →](https://grokmedia.kario-studio.com/manager/guides/organize-grok-imagine-images/)

### Four views, with filters and grouping
- **Grid**, **List** (you choose the columns), **Nest** (a source image together with the videos made from it) and **Prompt** (every variation of the same prompt). Nest and Prompt fill in as prompts are recovered.
- Filter by tag, type, video quality (SD, HD, 1080p), minimum rating, and Cloud (still on Grok) or Local (saved with Save to Local).
- In Grid and Nest, group by day, week, month, prompt, rating or Grok conversation. The sort order decides which groupings are offered.
- Chrome's side panel shows your newest items next to grok.com and searches your whole library, 20 results at a time.

### Download
Download one item at a time for free. With Pro, download a whole selection at once, flat or in one folder per category.

### Save to Local (Pro)
Copies images and videos into a folder on your computer, so you keep them even if Grok deletes them. Save a selection, or everything not saved yet. One file is saved at a time to stay within Grok's limits, and you can cancel at any point. Keep the Manager and a grok.com tab open while it runs.

### Backup & Restore (Pro)
Writes your library records, tags, categories, ratings and notes to your media folder after a sync, while the Manager is open or when you next open it (one file per day, kept for 30 days). **Backup Now** writes one whenever you click it, kept until you delete it. Restore from any of them. The image and video files themselves are saved with Save to Local.

## Free vs Pro

| Feature | Free | Pro |
|---------|------|-----|
| Library sync, check for deleted items | ✅ | ✅ |
| Tags, synced with your Grok collections | ✅ No limit | ✅ No limit |
| Ratings, notes, search, filters, four views, grouping | ✅ | ✅ |
| Prompt recovery, conversation titles | ✅ | ✅ |
| Items shown in a gallery view | First 1,000 (search and filters cover the whole library) | ✅ No limit |
| Categories | 3, subcategories included | ✅ No limit |
| Download one item at a time | ✅ | ✅ |
| Download several items at once | ❌ | ✅ |
| Save to Local | ❌ | ✅ |
| Backup & Restore | ❌ | ✅ |

**Pro**: $3 per month (cancel anytime) or $40 once for Lifetime, in USD. One license works with one Grok account, on any number of computers and Chrome profiles. [Get Pro →](https://grokmedia.kario-studio.com/manager/#pricing)

## Getting started

1. Install the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/grok-media-manager/dkfndiamgeiefohlonpjipakclppgeik).
2. Sign in to grok.com in a Chrome tab and keep it open.
3. Click the extension icon, then **Sync Full Library**.
4. Click **Open Manager** to tag, rate, categorize and search.
5. In the Manager's sidebar, click **Recover prompts** once, so that search also finds your older items by prompt. A large library can take a while; it runs in the background.

The interface is available in English, 繁體中文, 简体中文, 日本語, 한국어, Deutsch and Español, and follows the language Chrome itself is shown in.

## Changelog

### v1.0.7 (Latest, 2026-12-18)
- **Downloading two or more items at once is now a Pro feature.** Downloading one item at a time stays free
- New full name in the store: Grok Media Manager: Organizer & Backup for Grok Imagine

### v1.0.6 (2026-12-10)
- A card that asks once for a store review, or a problem report, after three syncs, saves or downloads without problems

### v1.0.5 (2026-12-09)
- When the browser has no folder picker, which is Brave's default, the Manager says so and names the Brave setting that turns it on ([guide](https://grokmedia.kario-studio.com/manager/guides/media-folder-not-opening/))

### v1.0.4 (2026-12-08)
- The free plan's 1,000-item notice now says that all your items are synced and that search and filters still cover them
- After you remove the extension, Chrome opens our report page so you can tell us why. The page address holds only the product, the version and the word "uninstall"

### v1.0.3 (2026-12-06)
- Fixed: Save to Local could say that no folder was chosen without ever showing the folder picker. The picker now opens right after your click, and if it can't open, the message says why

### v1.0.2 (2026-11-26)
- The license key field is easier to find: it stays in view under **License** at the bottom of the Manager's sidebar, and the popup has an **Enter license key** link on the free plan

### v1.0.1 (2026-11-21)
- **Report a problem** link in the popup and in the Manager's sidebar

### v1.0.0 (2026-11-19)
- First release on the Chrome Web Store: library sync, two-way tag sync, categories, ratings, notes, prompt search and recovery, four gallery views, downloads, Save to Local, Backup & Restore, seven languages

## Bug Reports & Feature Requests

Found a bug or have a feature idea? Please [open an issue](https://github.com/tomsonlee150/GrokMediaManager/issues) on this repository.

When reporting a bug, please include:
- Browser and version
- Extension version (shown on the extension's Details page in chrome://extensions)
- Steps to reproduce the issue
- Screenshots if applicable

Issues are public, so please leave out your license key, order number, e-mail address and backup files (a backup holds your prompts and your Grok account ID). For license or payment questions, use the [Report a problem](https://grokmedia.kario-studio.com/support.html?product=gmm) form or write to support@kario-studio.com.

## Privacy

Your library, tags, categories, ratings and notes are stored in your browser, and removing the extension deletes them. Saved files and backups go to a folder you pick and stay there. The extension has no analytics and no ads, and the only thing it writes to Grok is your tag edits.

Your prompts, images, videos, tags and notes are never sent to us. When you activate Pro, the extension sends our license server your license key, a one-way code derived from your library's Grok account ID (never the ID itself, your e-mail or your name), a label with that code's last 4 characters, and the extension version. After that, it checks the key and the code about once a day. Read the full [Privacy Policy](https://grokmedia.kario-studio.com/manager/privacy.html).

## License

Grok Media Manager is proprietary software published by [Kario Studio](https://www.kario-studio.com). This repository is for issue tracking and documentation only. It does not contain the extension source code.

Grok is a trademark of xAI.
