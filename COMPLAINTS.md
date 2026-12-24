# iCloud Passwords in Chromium: what gets in the way?

[English README](README.md) · [简体中文 README](README.zh-CN.md)

Sometimes the save prompt [never shows up][tidbits]. Sometimes it [shows up after every sign-in][repeat-save]. Either way, the user should be able to decide when to save.

These **24 comparisons** cover user reports, published reviews and platform limits. They are not 24 confirmed bugs in today’s extension. The reports link to the versions and setups people described. FAPassword runs only on macOS; Windows examples are labeled.

## Saving and creating passwords

| # | What happened | What FAPassword does |
|---|---|---|
| 1 | **No prompt after a manual login.** [TidBITS][tidbits] saw this with the Mac extension. By the time you notice, the form may be gone. | Click **Save password**. The popup supplies the site and uses any unambiguous details still on the page. You can enter or replace the rest, then confirm on your Mac. It cannot recover a password it never captured. |
| 2 | **A save prompt after every sign-in.** [Arc users on macOS 26.4][repeat-save] reported this; some later said it stopped after an update. | Automatic requests are off by default. If enabled, a login matching a recent fill in the same document can be skipped. This is not a comparison against every password in the vault. |
| 3 | **Registration sends you to another app.** A [Chrome user on Mac][generate] got “Open iCloud Passwords App” instead of a strong password. [TidBITS][tidbits] also noted the generation gap. | Generate a password in the toolbar or pick one in a recognized new-password field. The extension can fill the matching confirmation field without changing the current password. Generation alone does not save it. |
| 4 | **How do I undo “Never Save”?** On Mac, [Apple documents an exclusion list][excluded] under Passwords → Settings → Save Passwords → Show Excluded Websites. | FAPassword has no separate blacklist. Remove the site in Apple Passwords; the extension cannot override that choice. |
| 5 | **I want to fill a password without also starting a save.** This is a preference, not evidence that Apple writes credentials without consent. | Leave automatic requests off. To opt in, use **Settings → Automatically request password saving**. Apple still handles the final decision. |
| 6 | **“Open Passwords app” just closes the prompt.** The [Chrome user who reported it][open-app] said restarting Passwords helped. | Manual entry works in the popup. The optional launcher can request the app or open settings. It cannot guarantee the app appeared. |

**How to check a save:** A sent request is not a receipt. After confirming on the Mac, dismiss the request and click **Refresh accounts**. A new username in the refreshed list verifies the entry exists, not the value of an updated password. Check Apple Passwords before resending an uncertain request.

## Filling the right field

| # | What happened | What FAPassword does |
|---|---|---|
| 7 | **A username in Google Search?** A [Chrome user][search] saw exactly that. A [developer’s post][field-report] also describes prompts on one-time-code fields. | Skips recognized search, one-time-code and other non-login fields. Unusual markup can still fool the classifier. Unlike [Apple’s extension][store], FAPassword does not generate website verification codes. |
| 8 | **The popup covers the password boxes and won’t go away.** A [Mac user in Chrome][overlay] tried Escape, Tab and clicking elsewhere. | The inline list opens above or below the field as space permits. Escape dismisses it, Tab moves on, and typing or clicking outside closes it. |
| 9 | **The list disappears before you can click.** One [Chrome discussion][flash] describes a brief flicker. [Another user][no-dropdown] stopped seeing the list entirely. | Use the arrow keys and Enter, or pick an account in the toolbar. Apple’s toolbar also worked for that user. Neither route guarantees that a changing form can be filled. |
| 10 | **Email first, password on the next screen.** [TidBITS][tidbits] found that a second selection could be necessary. | You still select again. The username-only step does not retrieve a password; the password step checks the new field before filling. |
| 11 | **It looks filled, but the site only accepts it after an edit.** A [developer of an alternative extension][field-report] reports this symptom. | Sends `input` and `change` events after setting a value. A site can still reject synthetic events. |
| 12 | **Different subdomains, the same confusing list of accounts.** This [Keychain report][domains] concerns the vault, not necessarily the Chrome extension. | Sends the actual login frame’s host, including a non-default port, to Apple. Apple decides which logins match. |

## Browser settings, speed and security

| # | What happened | What FAPassword does |
|---|---|---|
| 13 | **Chrome and iCloud both offer to fill.** See the [Chrome community report][double]. | Offers separate controls for Chrome’s save prompts and address autofill. Suppressing a save prompt does not disable every browser suggestion. |
| 14 | **[Chrome stopped offering saved cards][cards] after the extension was enabled.** [TidBITS][tidbits] describes a workaround in Apple’s extension: uncheck “Turn Off Chrome AutoFill.” | Leaves payment autofill settings alone. The browser still handles cards. |
| 15 | **Slow pages and typing lag.** A [Chrome on Windows report][slow] describes YouTube slowdowns; later comments report improvement. The [upstream project][upstream] lists typing lag. | FAPassword does not scan page images for QR codes. That is a design difference, not a benchmark or proof of what caused the slowdown. |
| 16 | **It’s hard to tell if the extension is ready.** A toolbar design concern, especially at 16 px in dark mode. | A red background means not ready. The normal icon returns after unlock. Hover for the connection state or a pending-save notice. |
| 17 | **Can a page disguise a password suggestion?** [Macworld’s 2025 coverage][security] discusses Marek Tóth’s research on browser extensions, including iCloud Passwords. This is not a finding about the current release. | Checks visibility and user interaction, then rechecks the document and fields before filling. These precautions do not prove immunity. |

## Unlocking and platform limits

| # | What happened | What FAPassword does |
|---|---|---|
| 18 | **Another six-digit code?** [Mac users][pairing] report repeated prompts. [TidBITS][tidbits] describes verification on browser launch. | Reuses the live connection and accepts all six digits in one paste. Quitting the browser or losing the helper connection still requires a new code. |
| 19 | **The code never appears.** A [Windows report][missing-code] describes a loop back to iCloud for Windows. | On Mac, **Request a new code** starts a new attempt. The extension cannot make an unavailable Apple helper display a code. |
| 20 | **The code appears, but where do I type it?** A [Windows Chrome user][where-code] couldn’t find the input. | On Mac, enter the pairing code in the FAPassword toolbar popup, never in a website’s verification field. |
| 21 | **Identity verification fails.** A failed unlock alone does not identify the cause. | Reports connection and verification errors separately. A rejected code needs a fresh attempt. Apple decides whether to accept the session. |
| 22 | **Why does macOS ask for Touch ID when the extension is already unlocked?** A [Chrome user][touch-id] reported a prompt on every fill. Pairing and authorizing a password read are different operations. | Listing accounts does not read their passwords. Apple may require authentication when you select one to fill. |
| 23 | **Linux support.** [Apple’s listing][store] describes Mac and Windows, not Linux. | No Linux support. FAPassword needs the native helper supplied with macOS. |
| 24 | **Windows needs more than a browser extension.** [Apple’s setup guide][windows] requires iCloud for Windows with Passwords enabled. | FAPassword has no Windows client. Use Apple’s extension on Windows. |

## Check the implementation

- [Field selection](src/field-policy.js) · [Inline suggestions and generation](src/content.js) · [Form tests](test/submit.test.js)
- [Session and save handling](src/background.js) · [Manual save and recovery tests](test/save-commit.test.js) · [Two-step fill tests](test/worker.test.js)
- [Toolbar and browser controls](src/popup.js) · [Connection indicator](src/toolbar-status.js) · [Native requests](src/protocol.js)

[tidbits]: https://tidbits.com/2024/04/01/using-apples-icloud-passwords-outside-safari/
[repeat-save]: https://www.reddit.com/r/ArcBrowser/comments/1s30t3p/macos_264_icloud_passwords_extension_asks_to_save/
[generate]: https://www.reddit.com/r/iCloud/comments/1hc5klx/
[excluded]: https://support.apple.com/en-ca/guide/passwords/mchlb01129d9/mac
[open-app]: https://www.reddit.com/r/ApplePasswordApp/comments/1qc0g4i/chrome_extension_broken_v320/
[search]: https://www.reddit.com/r/chrome/comments/1ofm0ws/
[upstream]: https://github.com/ManiForoughi2/open-passwords
[store]: https://chromewebstore.google.com/detail/icloud-passwords/pejdijmoenmkgeppbflobdenhhabjlaj
[overlay]: https://www.reddit.com/r/MacOS/comments/1uc9kfj/how_to_dismiss_the_icloud_passwords_autofill/
[flash]: https://www.reddit.com/r/iCloud/comments/1j9ttmi/
[no-dropdown]: https://www.reddit.com/r/applehelp/comments/1h1tv3k/
[touch-id]: https://www.reddit.com/r/chrome/comments/17gmggk/
[field-report]: https://www.reddit.com/r/SideProject/comments/1ujgkm9/
[domains]: https://www.reddit.com/r/MacOS/comments/16xtbqg/keychain_passwords_on_subdomains/
[double]: https://support.google.com/chrome/thread/383480749/chrome-autofill-keeps-popping-up-while-having-the-icloud-keychain-active?hl=en
[cards]: https://www.reddit.com/r/chrome/comments/1gqbx5j/
[slow]: https://www.reddit.com/r/applehelp/comments/15dqbkf/
[security]: https://www.macworld.com/article/2889403/if-you-use-icloud-passwords-on-chrome-or-firefox-your-data-may-be-at-risk.html
[pairing]: https://www.reddit.com/r/MacOS/comments/1iromm8/how_to_get_rid_of_the_enable_password_autofill/
[missing-code]: https://www.reddit.com/r/iCloud/comments/1qmi91w/does_the_icloud_passwords_browser_extension_work/
[where-code]: https://apple.stackexchange.com/questions/440077/icloud-extension-in-chrome-asks-for-a-code-to-be-entered-where
[windows]: https://support.apple.com/en-euro/guide/icloud-windows/icw2babf5e03/icloud
