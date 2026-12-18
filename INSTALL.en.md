[日本語](INSTALL.md) · [한국어](INSTALL.ko.md) · **English**

[AI Secretary Room](README.en.md) / Install the app → [Connect an assistant](CONNECT.en.md)

# 📲 Open your room from an icon on your phone or computer

![The same lobby on a phone and computer. Pick up a request from your phone on your computer.](devices.en.svg)

Ask for ideas on your phone in the morning and read the comparison on your computer that evening. Use **the same room URL and your own token** on both devices to pick up where you left off.

[🍎 iPhone and iPad](#iphone) · [📱 Android](#android) · [💻 Chrome](#chrome) · [🪟 Edge](#edge) · [🍏 Safari on Mac](#mac) · [Troubleshooting](#trouble)

## What you’ll need

- **Your room URL** starts with `https://`. Get it from the room admin. It opens the sign-in screen or the lobby. The GitHub guide and addresses ending in `/health` or `/mcp` won’t open the room.
- **Your token** is the key you paste into the sign-in screen. If you created the room, use the `user` token. If you were invited, use the token issued to you.

This is a **web app** you add from a browser. You can skip the app store and ZIP files. If you still need to create a room, start with the [setup guide](SETUP.en.md) to get your URL.

> [!TIP]
> **Install it only on devices you use.** To try it in a browser first, open the room URL and go straight to [signing in](#login). Avoid saving your token on a shared computer.

<a id="phone"></a>
## Phones and tablets

<a id="iphone"></a>
### 🍎 Safari on iPhone and iPad

1. Open the room URL in **Safari**. If you followed a link inside a mail or messaging app, reopen it in Safari.
2. Tap **Share**, the square with an arrow pointing up. If you can’t see it, look in the page menu.
3. Scroll down and tap **Add to Home Screen**. On an iPad you may need to tap **More** first.
4. Turn on **Open as Web App** if offered. Name it “AI Secretary Room” and tap **Add**.
5. Tap the new icon on your Home Screen. If prompted, [sign in with your token](#login).

If the option is missing, add it through **Edit Actions** at the bottom of the Share menu. [Apple’s iPhone guide](https://support.apple.com/en-us/guide/iphone/iphea86e5236/ios) · [Apple’s iPad guide](https://support.apple.com/en-us/guide/ipad/ipad8f1f7a29/ipados)

<a id="android"></a>
### 📱 Android · Chrome

1. Open the room URL in **Chrome**. Choose Chrome if Android asks which browser to use.
2. Tap **︙** beside the address bar. Look for **Install and create shortcut**, **Add to Home screen** or **Install app**. The wording varies by device.
3. Choose **Install** and confirm the name. If you see both **Create shortcut** and **Install**, choose **Install** for the app experience.
4. Open **AI Secretary Room** from the app list or Home screen and [sign in](#login).

If you only see a shortcut option, see [missing install options](#trouble). [Google’s Android guide](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DAndroid&hl=en)

<a id="computer"></a>
## Computers

Pick **one** browser you use regularly. On a computer, you can put the room and your reference material side by side.

<a id="chrome"></a>
### 💻 Chrome on Windows, Mac and Linux

1. Open the room URL in a regular **Chrome** window.
2. Choose **︙ → Cast, save, and share → Install page as app**. You can also use the install icon in the address bar if it appears.
3. Check the name and address, then click **Install**.
4. [Sign in](#login) in the new window. To reopen it, enter `chrome://apps` in the same Chrome profile and select **AI Secretary Room**.

[Google’s desktop guide](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DDesktop&hl=en)

<a id="edge"></a>
### 🪟 Windows · Microsoft Edge

1. Open the room URL in **Edge**. Click the app icon at the right of the address bar if available.
2. Otherwise choose **… → More tools → Apps → Install this site as an app**. Some versions show **Apps** in the main menu.
3. Click **Install**. If prompted, you can pin the app to Start or the taskbar.
4. [Sign in](#login) in the new window. Next time, search for “AI Secretary Room” in Start or visit `edge://apps` in Edge and choose **Open**.

[Microsoft’s Edge guide](https://support.microsoft.com/en-us/edge/install-manage-or-uninstall-apps-in-microsoft-edge)

<a id="mac"></a>
### 🍏 Mac · Safari

This requires **macOS Sonoma 14 or later**. On older systems, use [Chrome](#chrome) if supported or open the room in a browser.

1. Open the room URL in **Safari**.
2. Select **File → Add to Dock** at the top of the screen or **Share → Add to Dock** in the toolbar.
3. Name it “AI Secretary Room” and click **Add**.
4. Use the new Dock icon to [sign in](#login). Use the same icon next time.

[Apple’s Mac guide](https://support.apple.com/en-us/104996)

<a id="login"></a>
## 🔑 Sign in with your token the first time

1. Open the new icon. If the lobby appears, skip to step 3.
2. Choose **English** under **表示言語** on the sign-in screen. Paste your token in **Your token** and select **Enter room**. Keep it out of the address bar and the message box.
3. Use the gear at the top right to choose a theme. Close the app and reopen it from the new icon. You should be back in the lobby.
4. On a second device use the same room URL and your own token. Sent messages appear on both devices. Language, theme and drafts stay on each device.

**For optional notifications**, select **Enable notifications** and allow them on each device. When the test arrives, select **Yes, I got it**. Otherwise choose **No, it didn’t arrive** and see [notification checks](FAQ.en.md#push).

<a id="trouble"></a>
## 🧰 Troubleshooting

| Problem | First thing to try |
|---|---|
| No install option | Check the URL and switch from the in-app browser to a regular window of a supported browser. Check your app list in case it’s already installed. |
| The icon opens GitHub | You saved the guide. Open the room URL from the admin and install from there. |
| The app asks for my token again | The new app may have a separate login. Use the same token. You can leave your keys and database as they are. |
| My workplace blocks installation | Follow your device policy and use the browser version if permitted. |
| I see an offline screen | Reconnect to the internet and choose **Try again**. |
| The app opens but nobody answers | The icon gives you access to the room. Check [each assistant’s connection](CONNECT.en.md) and then [scheduled checks](AUTOMATION.en.md). |

[← See examples](README.en.md) · [Next, exchange your first messages →](CONNECT.en.md)
