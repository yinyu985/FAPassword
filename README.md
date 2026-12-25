<p align="center"><img src="icons/icon128.png" width="80" alt=""></p>

<h1 align="center">FAPassword</h1>

<p align="center">
  <strong>在 iPhone 上存的密码，回到 Mac 上也能直接填。</strong><br>
  在 Chrome、Edge、Brave 或 Helium 里，用 FAPassword 从 Apple 密码填入账号和密码。<br>
  不用导出，也不用维护第二份密码库。
</p>

<p align="center">
  <strong><a href="#install">安装</a></strong> · <a href="https://fapassword.pages.dev">官网</a> ·
  <a href="https://github.com/yinyu985/FAPassword/issues">反馈问题</a> · <a href="#支持项目">支持项目</a><br>
  <a href="README.md">简体中文</a> / <a href="README.en.md">English</a>
</p>

<table align="center">
  <tr>
    <td><a href="docs/images/inline-login.png"><img src="docs/images/inline-login.png" width="300" alt="网页登录框下方列出两个示例账号，已选中第一个"></a></td>
    <td><a href="site/assets/popup.png"><img src="site/assets/popup.png" width="300" alt="工具栏弹窗显示当前网站的账号列表和保存密码选项"></a></td>
  </tr>
</table>

<p align="center"><em>在登录框里直接选账号，也可以从工具栏填充或保存密码。图中均为示例账号。</em></p>

<a id="features"></a>

## 功能特色

- **在登录框里选账号。** 点击输入框，用 ↑ / ↓ 选择、Enter 填充、Esc 收起。也可以从工具栏选账号。分步登录时，填用户名不读取密码。
- **登录完也能补存密码。** 表单消失了，照样可以点工具栏里的「保存密码」。插件自动填好网站，能读到的账号和密码可以改，缺的直接补，最后在 Mac 上确认。
- **注册、改密时生成强密码。** 在新密码框里选一个建议，插件会把「确认密码」一起填好，不动当前密码。工具栏生成器支持 8—64 位，特殊字符可选。
- **六位配对码可以整段粘贴。** 自动处理空格、换行和全角数字。通常一次浏览器会话只需验证一次；完全退出或断连后需要重新验证。
- **换了密码，刷新后再填。** 比如在 iPhone 上改了密码，等 iCloud 同步到 Mac 后，点「刷新账号列表」清除旧缓存，再选账号填充。刷新本身不会改动网页。
- **保存提示由你决定。** 默认只在你主动保存时发起请求。想在提交表单时收到提示，可开启「设置 → 自动发起密码保存请求」。待处理请求可在工具栏查看、重试或取消。
- **保留信用卡自动填充。** 浏览器的保存密码提示和地址自动填充可以分别关闭，不影响付款信息设置。
- **中英文随时切换。** 默认跟随浏览器语言，也可以在「设置 → 语言」里选择简体中文或 English。

## 系统要求

- macOS 14 Sonoma 或更高版本，已登录 iCloud 并开启「密码与钥匙串」。
- Chrome、Edge、Chromium、Brave 或 Helium。能否连接取决于当前 macOS 自带的原生助手。

<a id="install"></a>

## 安装

克隆仓库，然后把仓库根目录作为扩展加载：

```bash
git clone https://github.com/yinyu985/FAPassword.git
```

1. 在同一浏览器配置中停用苹果官方的 iCloud Passwords 扩展。两个扩展使用同一 ID，不能同时启用。
2. 打开 `chrome://extensions`，开启右上角「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择 `FAPassword` 仓库根目录（其中直接包含 `manifest.json`）。
4. 确认扩展 ID 为 `pejdijmoenmkgeppbflobdenhhabjlaj`。
5. 点击工具栏图标，在扩展弹窗中输入 Mac 上显示的六位验证码。
6. 打开一个有已保存登录信息的网站，选择账号并填充。

需要更新时，在仓库目录执行 `git pull`，再到 `chrome://extensions` 点击 FAPassword 卡片上的重新加载按钮，刷新浏览器中的扩展。

<a id="comparison"></a>

## 与苹果官方扩展对比

**一个密码管理器，起码得分清 Google 搜索框和登录框吧？** [有位 Chrome 用户][search]打开 Google 搜索，苹果的扩展问他要不要填用户名。

再说「要保存密码吗？」这句话。[TidBITS 的作者][tidbits]手动输完账号密码，有时根本等不到这句提示。[用 macOS 26.4 的 Arc 用户][repeat-save]碰到的却正好相反：**每次登录都问一遍。**

| 用苹果官方扩展时，有人遇到这些事 | FAPassword 怎么处理 |
|---|---|
| 登录完没问要不要保存，表单也没了。[TidBITS 评测][tidbits] | 点工具栏里的「保存密码」。网站自动填好，能读到的账号和密码可以改，没读到的直接补，不用去「密码」App 里重建条目。 |
| 同一个账号，每次登录都问要不要保存。[Arc 原帖][repeat-save] | 自动保存请求**默认关闭**。开启后，插件也会跳过刚在本页填好、没改过的登录信息。 |
| 搜索框、一次性验证码框也弹出填充提示。[搜索框原帖][search] · [验证码框原帖][field-report] | 跳过能识别的搜索框和验证码框，不代填网站验证码。 |
| 弹窗挡住密码框和确认密码框，怎么都关不掉。[原帖](https://www.reddit.com/r/MacOS/comments/1uc9kfj/how_to_dismiss_the_icloud_passwords_autofill/) | 按 **Esc**、点外面，或者直接打字，建议列表就会收起。 |
| 账号列表还没来得及点就消失了，有时干脆不出现。[一闪而过的讨论](https://www.reddit.com/r/iCloud/comments/1j9ttmi/) · [列表消失的原帖](https://www.reddit.com/r/applehelp/comments/1h1tv3k/) | 用 **↑ / ↓** 选账号，按 **Enter** 填充，也可以从工具栏选。「刷新账号列表」只刷新，不会往网页里填东西。 |
| 注册时想生成强密码，点完却只打开了另一个 App。[原帖](https://www.reddit.com/r/iCloud/comments/1hc5klx/) | 在新密码框里就能生成，连确认密码一起填。工具栏还可以选 8—64 位、是否包含特殊字符。 |
| 装了密码扩展，Chrome 连信用卡都不帮填了。[原帖](https://www.reddit.com/r/chrome/comments/1gqbx5j/) | 保存密码提示和地址自动填充分开控制，不改 Chrome 的付款信息自动填充设置。 |
| 怎么又要输六位配对码？[原帖](https://www.reddit.com/r/MacOS/comments/1iromm8/how_to_get_rid_of_the_enable_password_autofill/) | 六位码可以整段粘贴，带空格、短横线或全角数字也行。通常只要没退出浏览器、没断开连接，就不用重输。 |

这些反馈来自不同版本和使用环境，不代表最新版一定能复现。[全部 24 项对比与出处](COMPLAINTS.md)

<details>
<summary>展开另 16 项：哪些能改善，哪些换了扩展也一样？</summary>

| 问题 | 换成 FAPassword 之后 |
|---|---|
| 点过「永不保存」，怎么反悔？ | 打开 Mac 的「密码」App →「设置」→「[查看排除的网站](https://support.apple.com/zh-cn/guide/passwords/mchlb01129d9/mac)」，从列表里移除该网站。 |
| 只想填密码，不想触发保存。 | 填充和保存是两个操作。在「设置」里单独控制「自动发起密码保存请求」。 |
| 点「打开密码」没反应。[原帖](https://www.reddit.com/r/ApplePasswordApp/comments/1qc0g4i/chrome_extension_broken_v320/) | 新增账号不必打开 App。要管理旧条目，装了可选助手可以直接启动 App，否则可从系统设置进入。 |
| 先输邮箱，下一页才输密码。[TidBITS 评测][tidbits] | 仍要选两次账号。第一步只填邮箱，不读取密码。 |
| 密码明明填上了，网站却要我再改一个字才认。[开发者原帖][field-report] | 填完会通知网页内容有变。有些网站仍可能不接受程序触发的输入事件。 |
| 不同子域名下的账号混在一起。[钥匙串用户原帖](https://www.reddit.com/r/MacOS/comments/16xtbqg/keychain_passwords_on_subdomains/) | 插件把登录框所在网站的域名和非默认端口交给 Apple。返回哪些账号仍由 Apple 决定。 |
| Chrome 和苹果各弹一个建议框。[Chrome 社区原帖](https://support.google.com/chrome/thread/383480749/chrome-autofill-keeps-popping-up-while-having-the-icloud-keychain-active?hl=en) | 可以关掉浏览器的保存提示，但不保证所有填充建议都消失。 |
| 装了扩展，网页变慢，打字卡顿。[网页变慢：Windows 原帖](https://www.reddit.com/r/applehelp/comments/15dqbkf/) · [打字卡顿：上游项目](https://github.com/ManiForoughi2/open-passwords) | 插件不扫描网页图片找二维码。没有同条件测速，不能说一定更快。 |
| 深色工具栏里看不出是否解锁。 | 红底表示尚未就绪，解锁后恢复白底。悬停可查看状态。 |
| 网页能不能伪装成密码建议框？[Macworld 报道（2025）](https://www.macworld.com/article/2889403/if-you-use-icloud-passwords-on-chrome-or-firefox-your-data-may-be-at-risk.html) | 填充前会复查网页、目标字段和遮挡情况，不能保证拦下所有伪装。 |
| 等不到六位配对码。[Windows 原帖](https://www.reddit.com/r/iCloud/comments/1qmi91w/does_the_icloud_passwords_browser_extension_work/) | 可点「获取新验证码」。Apple 原生助手不可用时，插件发不了码。 |
| 配对码有了，往哪儿填？[Windows 原帖](https://apple.stackexchange.com/questions/440077/icloud-extension-in-chrome-asks-for-a-code-to-be-entered-where) | 在工具栏打开 FAPassword，整段粘贴进去。不要填在网站的验证码框里。 |
| 身份验证失败。 | 插件区分连接失败和验证失败。验证码失效后要重新获取。 |
| 刚解锁，怎么还要按 Touch ID？[Chrome 原帖](https://www.reddit.com/r/chrome/comments/17gmggk/) | 解锁扩展和授权读取某条密码是两件事。只列账号不读取密码。 |
| Linux 能用吗？ | 不能，FAPassword 依赖 macOS 原生助手。 |
| Windows 能用吗？ | FAPassword 不支持 Windows。苹果官方扩展需要配合 [iCloud Windows 版](https://support.apple.com/zh-cn/guide/icloud-windows/icw2babf5e03/icloud)。 |

</details>

如果你需要在浏览器里生成网站的动态验证码，[苹果官方扩展](https://chromewebstore.google.com/detail/icloud-passwords/pejdijmoenmkgeppbflobdenhhabjlaj)更合适。FAPassword 只处理登录账号和密码。

[search]: https://www.reddit.com/r/chrome/comments/1ofm0ws/
[tidbits]: https://tidbits.com/2024/04/01/using-apples-icloud-passwords-outside-safari/
[repeat-save]: https://www.reddit.com/r/ArcBrowser/comments/1s30t3p/macos_264_icloud_passwords_extension_asks_to_save/
[field-report]: https://www.reddit.com/r/SideProject/comments/1ujgkm9/

## 需要注意的限制

- **无法上架 Chrome Web Store**：macOS 原生助手只接受 Apple 写死的两个扩展 ID。FAPassword 使用 Apple 的公开 key 获得同一 ID，因此只能由用户手动加载。
- **完整重启浏览器后需要重新验证**：会话密钥有意只保存在内存中。
- **读取密码时 macOS 可能要求 Touch ID 或登录密码**：这是 Apple 原生助手的授权行为。
- **不支持 passkey、TOTP 管理或二维码扫描**：只处理登录账号和密码。
- **依赖 Apple 的私有助手**：macOS 或浏览器更新可能导致失效；不支持 Linux。

## 隐私与安全

- 验证码、会话密钥和密码只存在于当前操作所需的内存中，不写入日志或持久化存储。
- 密码查询使用与 Apple 助手之间的 SRP-6a 握手和 AES-GCM 加密会话。
- 只有你明确选择账号后，对应密码才会交给网页。
- 账号建议位于 closed Shadow DOM；填充绑定精确文档、请求和字段，写入前重新核对。
- 凭据功能只在 HTTPS 页面和明确的本机回环地址启用。

## 可选：关闭浏览器保存密码提示

弹窗可以分别隐藏浏览器的保存密码提示和关闭地址自动填充。若要通过 macOS 配置描述文件阻止当前浏览器保存新密码，安装可选助手后完全退出并重开浏览器：

```bash
./native/install.sh
```

随后打开弹窗中的「关闭浏览器密码保存」开关，按提示批准配置描述文件。策略只阻止保存新密码，已有密码仍可使用。运行 `./native/uninstall.sh` 只移除助手；已安装的描述文件需在系统设置中手动移除。

## 故障排查

- **提示验证码不正确**：一个验证码只属于一次握手，失败一次或超时后即作废。点击「获取新验证码」并输入屏幕上刚出现的六位码。
- **Touch ID 后一直没有填充**：读取密码最长等待两分钟，超时后会断开无法确认归属的请求。再次选择账号即可重连；若反复出现，完全退出浏览器后重开。
- **启用官方扩展后行为异常**：不要同时启用两个扩展，它们不能共用 Apple 接受的扩展身份。

## 开发与验证

产品行为、界面规则和安全边界见 [SPEC.md](SPEC.md)。

```bash
npm test          # 凭据处理、填充和保存策略测试
npm run check     # 语法、本地化、manifest 和生成文件检查
npm run build     # 重新生成 bundle 并更新版本化 dist 目录
```

根目录扩展加载已提交的 `src/background.bundle.js` 和 `src/language.bundle.js`。修改后台源码或语言目录后，运行 `npm run bundle:background` 或 `npm run build`。

## 致谢与许可证

感谢以下两个项目的作者和贡献者：

- **[ManiForoughi2/open-passwords](https://github.com/ManiForoughi2/open-passwords)** 是 FAPassword 的直接上游。我们在这个 Chromium 扩展的基础上重新设计了密码保存流程，增加了表单消失后的手动补存、保存失败重试和中英文界面切换，并加强了填充前的字段检查。
- **[au2001/icloud-passwords-firefox](https://github.com/au2001/icloud-passwords-firefox)** 提供了更早的协议实现。根据 [Open Passwords 的署名说明](https://github.com/ManiForoughi2/open-passwords/blob/main/NOTICE)，我们沿用的原生通信、SRP-6a 握手和 AES-GCM 加密会话代码源自这个 Firefox 项目。

FAPassword 和两个上游项目均采用 Apache-2.0 许可证。版权归属和许可条款见 [`NOTICE`](./NOTICE) 和 [`LICENSE`](./LICENSE)。

与 Apple Inc. 无关联，亦未获得其背书。

## 支持项目

如果 FAPassword 让你登录网站更省心，欢迎用微信或支付宝请我喝杯咖啡。

<p align="center">
  <img src="docs/images/support.png" width="440" alt="微信支付与支付宝收款码">
</p>
