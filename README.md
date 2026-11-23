<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/icon-dark.webp">
    <img src="Resources/icon.webp" width="128" height="128" alt="Castle's icon">
  </picture>
</p>

<h1 align="center">Castle</h1>

<p align="center"><b>On-call devices for AI agents.</b></p>

<p align="center">
  <a href="https://github.com/manlybeachlabs/castle/releases"><b>Download the release candidate</b></a>
  &nbsp;·&nbsp;
  <a href="https://castle.cx">castle.cx</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/manlybeachlabs/castle/issues/new/choose">Report a bug</a>
</p>

<p align="center">For a Mac with Apple silicon and macOS 26 or later.</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/stage-dark.webp">
    <img src="Resources/stage.webp" width="800" alt="Castle's devices fanned out on a card, each on its own system's desktop: in front Mac for maps, with Apple Maps open on Manly Beach; behind it Ubuntu for tests, with a terminal of passing tests, and a device for checkout, with PowerShell and a shop's checkout page; two Android phones at the right. A pointer tagged Claude Code or Codex moves in the Mac, the Ubuntu and the checkout device in turn">
  </picture>
</p>

Castle is a native Mac app with a menu bar item and a command line, made by Manly Beach Labs. It gives an AI agent devices of its own on your Mac: a Mac, an Ubuntu Desktop, an Ubuntu Server or an Android phone. You name each device for its job, and an agent asks for one when it needs it. This repository is where Castle's downloads and its issue tracker live. It holds no source code.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/hero-dark.webp">
    <img src="Resources/hero.webp" width="800" alt="Castle's All devices window: devices named for their jobs, such as Mac for maps, Ubuntu for tests and Android 1, each with the agent that uses it, Claude Code or Codex, and this Mac's memory and disk below">
  </picture>
</p>

## Download

Every release and what changed in it is on the [Releases page](https://github.com/manlybeachlabs/castle/releases), the newest at the top. Castle 1.0.0 has no stable release yet, so the newest release there is a **release candidate**, marked "Pre-release": an early copy of the next version, built and signed like a stable release, for people who want it early. When a release candidate holds up, the same build becomes the stable release, shown as "Latest" on the same page.

Requires a Mac with Apple silicon and macOS 26 or later. Download the disk image (`Castle-<version>.dmg`) from the release, open it and drag Castle to Applications.

A Castle downloaded as a release candidate is offered each new release candidate and stable release; turn Get release candidates off in Settings › General › Updates to get stable releases only. Castle looks for a new version once a day and installs it only when you say so.

Buy a license at [castle.cx](https://castle.cx).

## What it does

- An agent asks for a device by kind, uses it, and gives it back with `done`; an unused device pauses on its own, and the next command wakes it.
- You make, pause, turn off and roll back devices from the Castle window, and the Castle item in the menu bar shows how many devices you have, and its menu says how many run.
- The `castle` command line does the same from a terminal, and the guide for agents is built into it.
- Connect links Claude Code or Codex to Castle. Allow agents to use Castle, in Settings › Agents, and Agents may use this device, in a device's own Settings, say whether agents may use your devices.
- Agents build, run and test apps inside a device without you at the keyboard: permissions, long jobs, whole folders in and out, and the developer tools. These tools are on by default, and Settings › Agents › Inside devices has a switch for each.
- You choose where a device is stored, an external drive formatted APFS included.

## A closer look

<!-- VIDEO: castle-demo.mp4, uploaded by the lead -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/mac-maps-dark.webp">
    <img src="Resources/mac-maps.webp" width="800" alt="The window of a Mac device named Mac for maps: macOS with Apple Maps showing Manly Beach, and the Dock below">
  </picture>
</p>
<p align="center"><sub>Each device has its own window: here a Mac, with Apple Maps open on Manly Beach.</sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/ubuntu-tests-dark.webp">
    <img src="Resources/ubuntu-tests.webp" width="800" alt="The window of a device named Ubuntu for tests: the Ubuntu desktop with a terminal where 14 tests ran, beside a shop's checkout page">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/checkout-dark.webp">
    <img src="Resources/checkout.webp" width="800" alt="The window of a device named for checkout: PowerShell with 14 passing checks of a checkout service beside the same checkout page in Edge, over the system's stock wallpaper and taskbar">
  </picture>
</p>
<p align="center"><sub>Ubuntu for tests, and a device for checkout: an agent runs the same shop's tests in each.</sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/new-device-dark.webp">
    <img src="Resources/new-device.webp" width="640" alt="New Device: a phone or a computer, then Mac, Ubuntu and more, the version, where it starts and what it starts from">
  </picture>
</p>
<p align="center"><sub>New Device.</sub></p>

<p align="center">
  <img src="Resources/menu-bar.webp" width="380" alt="The menu of Castle's menu bar item: 3 devices, 2 running; Mac; Ubuntu Desktop with Claude Code; Android, paused; Open Castle, New Device, Settings and Quit Castle">
</p>
<p align="center"><sub>The menu bar item's menu.</sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Resources/stop-all-agents-dark.webp">
    <img src="Resources/stop-all-agents.webp" width="340" alt="The question Stop all agents?: every agent loses access to every device at once until you allow agents again in Settings › Agents, and the devices keep running; Stop All Agents and Cancel">
  </picture>
</p>
<p align="center"><sub>Castle › Stop All Agents… takes every device away from every agent at once.</sub></p>

Every window on this page is Castle's own interface or a real device's screen. The card at the top is castle.cx's, and its tagged pointers show where an agent works.

## Report a bug

[Open an issue](https://github.com/manlybeachlabs/castle/issues/new/choose) and pick "Bug report". Tell us which Castle and which macOS you have, which Mac you use, what happened and what you did just before. The form asks for each one. Choose Help › Report a Problem… in Castle to put a file with Castle's logs and settings in your Downloads folder, and attach it. Please do not paste a license key into an issue.

To ask for something new, pick "Feature request" in the same place.

## Privacy

Castle sends no analytics and no usage data. Once a day it asks GitHub whether a newer version is out, by reading a file of this repository's release named channels; the request carries Castle's version and your macOS version, nothing else. Castle talks to castle.cx only when you activate a license, about once a week to refresh it, and when you deactivate. If castle.cx is down or slow, Castle still opens and works, and it still updates.

## Contact

Write to [hello@manlybeachlabs.com](mailto:hello@manlybeachlabs.com), or visit [castle.cx](https://castle.cx).

Castle is independent. Product names belong to their owners.
