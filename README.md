# Anti-Cookie Session Flush

A free Windows app against login theft. No ads, no account, no paid version.

### [⬇ Download the installer](https://github.com/Cyro-c2/Anti-Cookie-Session-Flush/releases/latest/download/AntiCookieSessionFlush-Setup.exe)

**Not sure yet?** Read the [questions & answers](#questions--answers).

For 64-bit Windows 10 and 11. Tested on Windows 11. It needs no administrator rights.

## What it does

- **Flush:** clears the Discord login saved in your browsers with one click, so there is less for malware to steal. Other websites stay signed in.
- **Checkup:** looks for signs of login-stealing malware in Windows protection, the Discord app, startup programs and browser extensions.
- **Been hacked?** Seven steps to get your account back.

## What it can't do

It isn't an antivirus, so keep yours on. A flush doesn't stop a thief who already copied your login. Only a new password does.

## Good to know

- **Windows warning:** the app isn't code-signed yet, so Windows may say "Windows protected your PC". Only continue if you downloaded the installer from this page. Some PCs block unsigned apps completely.
- **Privacy:** the app never shows, saves or sends your passwords, cookies or login tokens. It goes online only to look for updates on this page.
- **Updates:** the app installs new versions by itself, and only if they carry the developer's signature.
- **Remove it:** Windows Settings > Apps > Installed apps.

This page offers the installer only. The app isn't open source. It isn't made or endorsed by Discord or Roblox.

Found a bug or have a question? Tell me under [Issues](https://github.com/Cyro-c2/Anti-Cookie-Session-Flush/issues). Never post passwords or login tokens there.

---

# Questions & answers

| Colour | Topic |
|:--|:--|
| 🟢 **Green** | [Why use it?](#-why-use-it) |
| 🟣 **Purple** | [Can I trust it?](#-can-i-trust-it) |
| 🔵 **Blue** | [How does it work?](#-how-does-it-work) |
| 🟡 **Yellow** | [What can't it do?](#-what-cant-it-do) |
| 🔴 **Red** | [I was hacked. What now?](#-i-was-hacked-what-now) |

# 🟢 Why use it?

## Why not just delete my browsing data?

> [!TIP]
> **You can, and it works.** This app is for doing it faster, more often, and without signing out everywhere.
>
> | | Delete all cookies and site data | This app |
> |:--|:--|:--|
> | **Other websites** | Signs you out of nearly all of them | Stay signed in |
> | **Several browsers** | One at a time | All found browsers at once |
> | **Discord app** | Not included | Included if you turn it on |
> | **Automatic** | Depends on the browser | Every 4 or 12 hours, daily, weekly, or when Windows starts |
> | **Looks for signs of malware** | No | Yes, with the checkup |
>
> Most browsers can also clear a single website in their settings. If you only use one browser and remember to do it, you may not need this app.

## Why not just click "Log out" on Discord?

> [!TIP]
> Logging out is fine too. The app does it for all your browsers at once, can do it on a schedule, and also removes leftover Discord cookies.

## Isn't 2FA enough?

> [!TIP]
> Keep it on, because it protects you when someone has your password. But malware can steal the login your browser already saved, and that can work **without your password or 2FA code**. The app removes that saved login, so there is less to steal.

## Is it really free?

> [!TIP]
> Yes. No ads, no account, no paid version.

# 🟣 Can I trust it?

## An app that touches my logins? Isn't that what a stealer does?

> [!IMPORTANT]
> It's a fair question. A stealer **copies and sends** your login. This app only **deletes** it. It never shows, saves or sends your passwords, cookies or login tokens.

## Then why isn't it open source?

> [!IMPORTANT]
> The code is private for now, so you can't check it yourself. That is a real downside. You can scan the installer, compare its SHA-256 with the one on the [release page](https://github.com/Cyro-c2/Anti-Cookie-Session-Flush/releases/latest), and watch its internet traffic. If you still aren't comfortable, clear your browser by hand instead.

## Is it a virus?

> [!IMPORTANT]
> No. On December 26, 2026, **0 of 65** scanners on VirusTotal flagged version 2.0.1: [see the scan](https://www.virustotal.com/gui/file/1779c96e989edb02bc7d099f7b85dc285d183217075e59dbd8b4b32ed3debd69).
>
> The older 2.0.0 was flagged by 2 of 69. The app was then packaged in a simpler way, and its features stayed the same. A clean scan is a good sign, not a guarantee.

## Why does Windows say "Unknown publisher"?

> [!IMPORTANT]
> The app isn't code-signed yet, so Windows can't confirm who made it. Only download it from this page, and **never turn off your antivirus** to install it.

## Does it send anything about me?

> [!IMPORTANT]
> No. It goes online only to look for updates here on GitHub. Your settings stay on your PC.

# 🔵 How does it work?

## Will it sign me out?

> [!NOTE]
> Yes, out of Discord in your browsers. **That's the point:** when the saved login is gone, it can't be stolen from there. Signing in again saves a new one, so know your password and keep your 2FA ready.

## Will I lose my passwords, history or tabs?

> [!NOTE]
> No. Saved passwords, history, bookmarks and other websites stay. An open browser is closed and opens again with your tabs. Finish anything you are typing first.

## Which browsers and apps does it support?

> [!NOTE]
> Chrome, Edge, Brave, Firefox, Opera, Opera GX, Vivaldi and most others built on Chromium or Firefox. It was tested with the real Brave and Firefox. The others were tested only with simulated data.
>
> Roblox in your browser and the Discord app are optional. Turn them on in Settings.

## Does it slow down my PC?

> [!NOTE]
> You shouldn't notice it. On the developer's PC, the icon next to the clock used 3 to 4 MB of memory. You can turn off "Start with Windows" in Settings.

## Is there a Mac, Linux or phone version?

> [!NOTE]
> No, only 64-bit Windows 10 and 11. It has been tested on Windows 11 only.

# 🟡 What can't it do?

## Does it stop every hack?

> [!WARNING]
> No, and no app can. Malware can still steal your login while you are signed in. The app only makes the time shorter in which there is something to steal.

## Does it replace my antivirus?

> [!WARNING]
> No. The checkup looks for warning signs, but it can miss malware or point at something harmless. It doesn't block or remove malware. Keep your antivirus on.

## Does it protect my Roblox app?

> [!WARNING]
> No. It can clear the Roblox login in your **browsers**, but it doesn't touch the Roblox app.

# 🔴 I was hacked. What now?

## Will a flush kick the hacker out?

> [!CAUTION]
> **No.** A flush only cleans your own PC. If someone already copied your login, do this:
>
> 1. **Use a clean device**, such as your phone.
> 2. **Change your password.** On Discord, this also signs out your other devices.
> 3. **Turn on 2FA**, or set it up again.
> 4. **Scan your PC** with your antivirus before you sign in on it again.
>
> The page "Been hacked?" in the app shows all seven steps.
