<p align="center"><img src="icons/icon128.png" width="80" alt=""></p>

<h1 align="center">FAPassword</h1>

<p align="center">
  <strong>Save a password on your iPhone. Fill it on your Mac.</strong><br>
  FAPassword fills logins from Apple Passwords in Chrome, Edge, Brave, and Helium.<br>
  No exports or second vault to maintain.
</p>

<p align="center">
  <strong><a href="#install">Install</a></strong> · <a href="https://fapassword.pages.dev">Website</a> ·
  <a href="https://github.com/yinyu985/FAPassword/issues">Report an issue</a> · <a href="#support">Support</a><br>
  <a href="README.md">简体中文</a> / <a href="README.en.md">English</a>
</p>

<table align="center">
  <tr>
    <td><a href="docs/images/inline-login-en.png"><img src="docs/images/inline-login-en.png" width="300" alt="Two sample accounts below the email field, with the first selected"></a></td>
    <td><a href="docs/images/popup-en.png"><img src="docs/images/popup-en.png" width="300" alt="Toolbar popup showing accounts for the current site and options for saving a password"></a></td>
  </tr>
</table>

<p align="center"><em>Pick an account in the login field, or fill and save passwords from the toolbar. Sample accounts.</em></p>

<a id="features"></a>

## Features

- **Pick an account right in the login field.** Use ↑ / ↓ to choose, Enter to fill and Esc to dismiss, or pick from the toolbar. On a two-step login, filling the username doesn’t read the password.
- **Save after signing in.** Even if the form is gone, click **Save password** in the toolbar. The site is filled in for you. Keep any login details still available on the page, edit or enter the rest, then confirm on your Mac.
- **Generate a strong password where you need it.** Pick a suggestion in a new-password field to fill it and its confirmation without touching the current password. The toolbar generator supports 8–64 characters and optional symbols.
- **Paste the six-digit pairing code in one go.** Spaces, line breaks and full-width digits are handled automatically. You usually pair once per browser session, then again after a full restart or a lost connection.
- **Refresh without overwriting the form.** Changed a password on your iPhone? Once iCloud syncs it to your Mac, click **Refresh accounts** to clear the old cache. Pick the account again when you’re ready to fill.
- **Choose when to save.** Saving is manual by default. Enable **Settings → Automatically request password saving** for prompts on submission. Review, retry or cancel pending requests in the toolbar.
- **Keep card autofill.** Control browser password prompts and address autofill separately without changing payment autofill settings.
- **Switch languages.** Follow your browser’s language or choose English or Simplified Chinese in **Settings → Language**.

## Requirements

- macOS 14 Sonoma or later, signed in to iCloud with Passwords & Keychain enabled.
- Chrome, Edge, Chromium, Brave or Helium. Support depends on the native helper installed with your macOS version.

<a id="install"></a>

## Install

Clone the repository and load its root directory as an unpacked extension:

```bash
git clone https://github.com/yinyu985/FAPassword.git
```

1. Disable Apple’s official iCloud Passwords extension in the same browser profile. The two extensions share an ID and cannot run together.
2. Open `chrome://extensions` and enable Developer mode.
3. Choose **Load unpacked** and select the `FAPassword` repository root, which directly contains `manifest.json`.
4. Confirm the extension ID is `pejdijmoenmkgeppbflobdenhhabjlaj`.
5. Click the toolbar icon. Enter the six-digit code from your Mac in the extension popup.
6. Open a site with a saved login and pick an account to fill.

To update, run `git pull` in the repository, then click the reload button on the FAPassword card at `chrome://extensions` to refresh the extension in your browser.

<a id="comparison"></a>

## Comparison with Apple’s extension

**A password manager should know the difference between Google Search and a login form.** [One Chrome user][search] got a username suggestion in the Google search box.

And then there’s “Save password?” [TidBITS][tidbits] sometimes got no prompt after typing a login. [Arc users on macOS 26.4][repeat-save] reported the opposite: a prompt after **every sign-in**.

| Reported with Apple’s extension | How FAPassword handles it |
|---|---|
| No save prompt, and the login form is gone. [TidBITS review][tidbits] | Click **Save password** in the toolbar. The site is filled in. Edit the account and enter or replace the password, then confirm on your Mac. A password that was never captured must be re-entered. |
| Another save prompt for the same login. [Arc post][repeat-save] | Automatic requests are **off by default**. If you opt in, FAPassword can skip an unchanged login it just filled. |
| Autofill prompts in search or one-time-code fields. [Search report][search] · [OTP report][field-report] | Skips recognized search and verification fields. It does not fill website verification codes. |
| The popup covers the password fields and won’t go away. [Original post](https://www.reddit.com/r/MacOS/comments/1uc9kfj/how_to_dismiss_the_icloud_passwords_autofill/) | Press **Esc**, click outside, or start typing to dismiss it. |
| The list disappears before you can click or never appears at all. [Flicker thread](https://www.reddit.com/r/iCloud/comments/1j9ttmi/) · [Missing dropdown report](https://www.reddit.com/r/applehelp/comments/1h1tv3k/) | Select with **↑ / ↓** and **Enter**, or use the toolbar. **Refresh accounts** reloads the list without filling anything. |
| Signing up opens another app instead of suggesting a strong password. [Original post](https://www.reddit.com/r/iCloud/comments/1hc5klx/) | Generate a password right in a new-password field and fill its confirmation too. The toolbar generator lets you choose 8–64 characters and optional symbols. |
| Chrome stops filling credit cards. [Original post](https://www.reddit.com/r/chrome/comments/1gqbx5j/) | Password prompts and address autofill have separate switches. FAPassword never changes Chrome’s payment autofill setting. |
| Another six-digit pairing code? [Original post](https://www.reddit.com/r/MacOS/comments/1iromm8/how_to_get_rid_of_the_enable_password_autofill/) | Paste the whole code, even with spaces, dashes or full-width digits. The session usually lasts until the browser quits or the helper disconnects. |

These reports describe specific versions and setups. Your experience may differ. [All 24 comparisons and sources](COMPLAINTS.md)

<details>
<summary>16 more questions: what changes and what stays the same?</summary>

| Question | What to expect from FAPassword |
|---|---|
| How do I undo “Never Save”? | On your Mac, open Passwords → Settings → [Show Excluded Websites](https://support.apple.com/en-ca/guide/passwords/mchlb01129d9/mac) and remove the site from the list. |
| Can I fill without starting a save? | Yes. **Automatically request password saving** is a separate switch in Settings. |
| What if “Open Passwords app” does nothing? [Original post](https://www.reddit.com/r/ApplePasswordApp/comments/1qc0g4i/chrome_extension_broken_v320/) | You can add a login in the popup. To manage existing entries, use the optional launcher or the settings shortcut. |
| Email on one page, password on the next? [TidBITS review][tidbits] | You still pick twice. The first step fills the email without reading the password. |
| Why does the site ignore a filled field until I edit it? [Developer’s post][field-report] | FAPassword sends `input` and `change` events. Some sites still reject synthetic input. |
| Will it separate logins for different subdomains? [Keychain user’s post](https://www.reddit.com/r/MacOS/comments/16xtbqg/keychain_passwords_on_subdomains/) | The extension sends the login frame’s host and non-default port to Apple. Apple decides which accounts match. |
| What if Chrome and Apple both show suggestions? [Chrome Community post](https://support.google.com/chrome/thread/383480749/chrome-autofill-keeps-popping-up-while-having-the-icloud-keychain-active?hl=en) | You can turn off browser save prompts. That won’t necessarily hide every autofill suggestion. |
| Will pages load and typing feel faster? [Slow pages on Windows](https://www.reddit.com/r/applehelp/comments/15dqbkf/) · [Typing lag in the upstream comparison](https://github.com/ManiForoughi2/open-passwords) | FAPassword doesn’t scan images for QR codes. We haven’t benchmarked the two extensions side by side. |
| How do I tell if it’s unlocked on a dark toolbar? | Red means not ready. The icon returns to white after unlock. Hover for status. |
| Can a page disguise a password suggestion? [Macworld, 2025](https://www.macworld.com/article/2889403/if-you-use-icloud-passwords-on-chrome-or-firefox-your-data-may-be-at-risk.html) | The extension rechecks the document, fields and visibility before filling. That doesn’t rule out every deceptive page. |
| What if the pairing code never appears? [Windows post](https://www.reddit.com/r/iCloud/comments/1qmi91w/does_the_icloud_passwords_browser_extension_work/) | Click **Request a new code**. The Apple helper must be available to issue it. |
| Where do I enter the six digits? [Windows post](https://apple.stackexchange.com/questions/440077/icloud-extension-in-chrome-asks-for-a-code-to-be-entered-where) | Paste them into the FAPassword toolbar popup, never into a website’s verification field. |
| What if verification fails? | Connection errors and verification failures are reported separately. Request a fresh code if yours has expired. |
| Why ask for Touch ID after unlock? [Chrome post](https://www.reddit.com/r/chrome/comments/17gmggk/) | Pairing the extension and authorizing a password read are different steps. Listing accounts doesn’t read their passwords. |
| Does it work on Linux? | No. FAPassword requires the macOS helper. |
| Does it work on Windows? | No. Apple’s extension works with [iCloud for Windows](https://support.apple.com/en-euro/guide/icloud-windows/icw2babf5e03/icloud). |

</details>

If you want your browser extension to generate verification codes for websites, [Apple’s extension](https://chromewebstore.google.com/detail/icloud-passwords/pejdijmoenmkgeppbflobdenhhabjlaj) is the better fit. FAPassword handles logins and passwords only.

[search]: https://www.reddit.com/r/chrome/comments/1ofm0ws/
[tidbits]: https://tidbits.com/2024/04/01/using-apples-icloud-passwords-outside-safari/
[repeat-save]: https://www.reddit.com/r/ArcBrowser/comments/1s30t3p/macos_264_icloud_passwords_extension_asks_to_save/
[field-report]: https://www.reddit.com/r/SideProject/comments/1ujgkm9/

## Important limitations

- **Not available on the Chrome Web Store.** macOS only accepts Apple's two hard-coded extension IDs for the native helper. FAPassword uses Apple's public key to obtain that ID, so it has to be loaded unpacked by the user.
- **A full browser restart requires a new verification code.** Session keys intentionally exist only in memory.
- **macOS may ask for Touch ID or your login password** whenever a password is read. That prompt belongs to Apple's helper.
- **No passkeys, TOTP management or QR scanning.** FAPassword only handles logins and passwords.
- **It depends on Apple's private helper.** macOS or browser changes can break it. Linux is not supported.

## Privacy and security

- Verification codes, session keys and passwords stay in memory only; nothing is written to logs or persistent storage.
- Password queries use the native SRP-6a handshake and AES-GCM session encryption.
- Passwords are returned to a page only after you explicitly choose an account.
- Suggestions live in a closed shadow root; fills are bound to the exact document, request and field and rechecked before writing.
- Credential features are enabled on HTTPS pages and explicit loopback addresses only.

## Optional: browser password prompts

The popup can hide the browser's save-password prompt and disable address autofill separately. To also block the current browser from saving new passwords through a macOS policy, install the optional helper and restart that browser completely:

```bash
./native/install.sh
```

The **Disable browser password saving** switch then opens the macOS profile prompt for the browser that launched the helper. Existing saved passwords remain usable. Run `./native/uninstall.sh` to remove the helper; remove any installed profile manually in System Settings.

## Troubleshooting

- **The extension says the code is wrong.** Each code belongs to one handshake and is invalidated after one attempt. Click **Request a new code** and enter the newly displayed code.
- **Fill hangs after Touch ID.** Password reads time out after two minutes so late replies cannot apply to another request. Pick the account again; if it keeps happening, quit the browser completely and reopen it.
- **Strange behavior with both extensions enabled.** Disable Apple's official iCloud Passwords extension. Both cannot own the same extension identity.

## Development

Product behavior, UI rules and security boundaries are defined in [SPEC.md](SPEC.md) (Chinese).

```bash
npm test          # credential, fill and save-policy tests
npm run check     # syntax, locale, manifest and generated-bundle checks
npm run build     # rebuild bundles and update the versioned dist directory
```

The root extension loads the checked-in `src/background.bundle.js` and `src/language.bundle.js`. After editing worker sources or locale catalogs, run `npm run bundle:background` or `npm run build`.

## Credits and license

Thanks to the authors and contributors of both upstream projects:

- **[ManiForoughi2/open-passwords](https://github.com/ManiForoughi2/open-passwords)** is the Chromium extension we forked. We redesigned the save flow to support manual entry after a form disappears and retries after a failed request. We also added a language switch and tightened field checks before filling.
- **[au2001/icloud-passwords-firefox](https://github.com/au2001/icloud-passwords-firefox)** is the source of the protocol implementation we inherited through Open Passwords. [Open Passwords’ NOTICE](https://github.com/ManiForoughi2/open-passwords/blob/main/NOTICE) credits this Firefox project for the native messaging, SRP-6a handshake and AES-GCM session code.

FAPassword and both upstream projects are licensed under Apache-2.0. See [`NOTICE`](./NOTICE) for attribution and [`LICENSE`](./LICENSE) for the terms.

Not affiliated with or endorsed by Apple Inc.

## Support

If FAPassword makes signing in easier, you can [buy me a coffee on Ko-fi](https://ko-fi.com/yinyu985).
