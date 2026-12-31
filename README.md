<p align="center">
  <img src="assets/app-icon.png" width="128" height="128" alt="Mac Stats icon">
</p>

<h1 align="center">Mac Stats</h1>

<p align="center">
  <strong>Everything your Mac is doing, at a glance in the menu bar.</strong><br>
  CPU, GPU, memory, disk, network, battery, temperatures and power — with a history you can review
  moment by moment.
</p>

<p align="center">
  <a href="https://github.com/hertlyhq/mac-stats/releases/latest/download/MacStats.zip"><img alt="Download for Mac" src="https://img.shields.io/badge/Download_for_Mac-macOS_14+-0A7AFF?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/hertlyhq/mac-stats/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/hertlyhq/mac-stats?label=latest&color=0A7AFF"></a>
  <a href="https://github.com/hertlyhq/mac-stats/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/hertlyhq/mac-stats/total?color=0A7AFF"></a>
  <img alt="Native Swift app" src="https://img.shields.io/badge/Swift-native-111">
</p>

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Mac Stats in the menu bar, with its CPU panel and the History window">
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#make-it-yours">Make it yours</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#faq">FAQ</a>
</p>

## What it does

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>📊 In the menu bar</h3>
      Values, bars and graphs that move smoothly, as compact as you want. Show each thing always, or only
      when it matters.
    </td>
    <td width="33%" valign="top">
      <h3>🔎 One click away</h3>
      Click an item for its panel: graphs, details and the apps using the most CPU, memory, disk or
      network.
    </td>
    <td width="33%" valign="top">
      <h3>🕘 A history to go back to</h3>
      Point at any moment to see every value at that time and which apps were busy. Up to two years.
    </td>
  </tr>
</table>

### Highlights

- **⚡️ Light.** One timer reads everything, and nothing is redrawn unless it changed.
- **🧩 Your own layout.** Combine titles, icons, values, bars and graphs, and drag them into order.
- **👀 Only when it matters.** Hide an item until, for example, the network goes above the speed you choose.
- **🔔 Alerts.** Know when the CPU runs hot, the disk fills up or anything else passes a limit.
- **🛠️ Custom sensors.** Turn the number any command returns into one more metric.
- **🔄 Up to date by itself.** Updates install when you aren't using a panel or window.

## Get started

1. [Download `MacStats.zip`](https://github.com/hertlyhq/mac-stats/releases/latest/download/MacStats.zip),
   unzip it and move **Mac Stats** to **Applications**.
2. Open it. It lives in the menu bar, and Settings opens the first time.
3. Turn on what you want to see in the list on the left. To have it always there, turn on **Open at
   Login** in **Settings › General**.

> [!NOTE]
> Mac Stats is a personal project and isn't notarized by Apple. If macOS won't open it the first time, go
> to **System Settings › Privacy & Security** and click **Open Anyway**.

## Make it yours

| To | Do this |
|---|---|
| See the details of an item | Click it |
| Customize an item | Right-click it and choose **Customize This Item…** |
| Change the order | Drag the items in the strip at the top of Settings |
| Show several things in one item | **Combine Several…** in the list |
| Hide an item until it matters | **When to Show**, inside the item |
| Open the history | **⌘Y**, or the clock in any panel |

## Privacy

- **What it measures stays on your Mac**, in `~/Library/Application Support/Mac Stats`. There are no
  accounts and no analytics.
- **It only connects to GitHub**, to look for updates. You can turn that off in **Settings › General**.

## Requirements

macOS 14 Sonoma or later. It is built for Apple silicon and Intel, but has only been tested on Apple
silicon. Temperatures and fans depend on the sensors each Mac has.

## Updates

Automatic: it checks every hour. You can also use **Check for Updates…** in the menu you get by
right-clicking an item.

## FAQ

<details>
<summary><b>I hid every item. How do I get back to Settings?</b></summary>

Open Mac Stats again from Applications.
</details>

<details>
<summary><b>How long is the history kept?</b></summary>

Every reading for 3 days, a summary per minute for 60 days and a summary per hour for 2 years. You can
change it in **Settings › History**.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

Quit it and move **Mac Stats** from Applications to the Trash. To delete the history too, remove
`~/Library/Application Support/Mac Stats`.
</details>

<details>
<summary><b>Where is the source code?</b></summary>

The source is private for now. This repository builds it and publishes the releases.
</details>

---

<p align="center"><sub>Made by <a href="https://github.com/hertlyhq">Hertly</a>. Not affiliated with Apple.</sub></p>
