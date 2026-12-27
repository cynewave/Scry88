# Scry88

**A Linux dashboard designer for the Lian Li Universal Screen 8.8".**

I really like the LIAN LI products and I heard from others how great their products are, especially the universal screen with all the widgets. I bought one, only to find out there was no version for Linux. So I put some effort into building one. I put effort into making it secure, customizable using standard yaml configuration files, compatible with multiple distros, and use as few resources as possible. You can pick dashboards, backgrounds, even a terminal and send it to your panel. 
If your a linux user like me and want support on linux, take a minute to email them on their support page https://lianli.zendesk.com/hc/en-001/requests/new. 


## [▶ Watch the Scry88 tour (3:21)](https://cynewave.github.io/Scry88/)

[![Watch Scry88 in action — Breakwater dashboard with a sunset, clock and live gauges](https://cynewave.github.io/Scry88/poster.jpg)](https://cynewave.github.io/Scry88/)

See portrait and landscape themes, customize a widget and choose what stays visible when you lock your computer. English captions are available in the player.

## Download Scry88 1.0.1

[Ubuntu and Debian](https://github.com/cynewave/Scry88/releases/download/v1.0.1/scry88_1.0.1-1_all.deb) · [Fedora](https://github.com/cynewave/Scry88/releases/download/v1.0.1/scry88-1.0.1-1.noarch.rpm) · [Arch Linux](https://github.com/cynewave/Scry88/releases/download/v1.0.1/scry88-1.0.1-1-any.pkg.tar.zst) · [Python wheel](https://github.com/cynewave/Scry88/releases/download/v1.0.1/scry88-1.0.1-py3-none-any.whl) · [Themes](https://github.com/cynewave/Scry88/releases/download/v1.0.1/Scry88-1.0.1-themes.zip) · [Checksums](https://github.com/cynewave/Scry88/releases/download/v1.0.1/SHA256SUMS)

[Install and get started](docs/INSTALL.md) · [User guide](docs/guide.md) · [What’s new in 1.0.1](CHANGELOG.md) · [Tested hardware](docs/VALIDATION.md)

![Breakwater in landscape, with a clock and two gauges over a speedboat at sunset](docs/images/breakwater-landscape.jpg)

## A personal note

My wife, Rhia, is fighting stage 4 breast cancer. With the genetic mutations she has she needs some customized treatment which isn't covered by insurance. I wish I could do more for her but one thing I can do is ask for help with the cost of her treatment and the travel it takes to get her there.

If you happen to know someone who works for one of the major pharmaceutical companies doing the pioneering research, or someone doing clinical trials in breast cancer, or you're friends with a mad scientist or wealthy donor with a big heart, I'd appreciate the hookup. If your in a position to share a few dollars, [please consider donating to Rhia’s GoFundMe](https://www.gofundme.com/f/support-rhias-stage-4-cancer-fight). If you can’t donate, sharing her story with someone you know would mean a lot to us. You know - do good things and good things happen to you :)

On that note - Scry88 is free. You don’t owe me anything for using it and I hope you enjoy using it. Please let me know if you find any bugs or have feature requests. Thank you for taking a minute to read about Rhia.


## Pick a look

All 13 themes are included. These three come with their own artwork and layouts for both ways you can mount the screen. The readings below are examples. Yours come from your computer.

| Breakwater | Stillwater | Meridian |
| :---: | :---: | :---: |
| <img src="docs/images/breakwater-portrait.jpg" width="130" alt="Breakwater portrait with palms, pink sky and turquoise water"> | <img src="docs/images/stillwater-portrait.jpg" width="130" alt="Stillwater portrait with misty mountains and a red sun"> | <img src="docs/images/meridian-portrait.jpg" width="130" alt="Meridian portrait with gold gauges on emerald Art Deco panels"> |
| Neon coast and a pair of gauges | Ink, paper and quiet mountains | Emerald, brass and a classic clock |

**Stillwater · Landscape**

![Stillwater with the date, time, processor, memory and storage on a lake scene](docs/images/stillwater-landscape.jpg)

**Meridian · Landscape**

![Meridian with a centered date and time between two gold gauges](docs/images/meridian-landscape.jpg)

Choose a design in **Setup**, or open **Themes** and click **Use this theme**. In **Design**, switch between **Portrait** and **Landscape**. **Try** gives you a quick look on the panel. **Send to panel** saves your choice and puts it on screen.

## Get started

[Ubuntu and Debian](docs/INSTALL.md#ubuntu-and-debian) · [Fedora](docs/INSTALL.md#fedora) · [Arch Linux](docs/INSTALL.md#arch-linux)

Download the installer for your distribution above. Connect the panel with a USB data cable, open **Scry88** and follow **Setup**. You can also try the simulator without a panel.

## Make it yours

- **Show the readings you use.** Add CPU, GPU, memory, drive, temperature, fan and network widgets. Search for a reading in **Data → Shows**.
- **Arrange the screen.** Drag widgets into place, line them up with guides, save a style or choose a font installed on your computer.
- **Add pictures or video.** Use a still or animated panel wallpaper. Give individual widgets still backgrounds, then move and zoom them under the text.
- **Plan your day.** Switch dashboards on a schedule, dim the screen at night or use different layouts on multiple panels.
- **Decide what stays visible.** Preview the locked screen, follow each widget’s settings or show a clock. The terminal stays hidden on lock by default.

Scry88 runs locally. No account or telemetry. Online data sources are optional. For help, see [troubleshooting](docs/INSTALL.md#when-something-goes-wrong) or [create a diagnostic report](docs/guide.md).

## About the project

**1.0.1 is complete.** This is an independent project. Lian Li does not make or endorse Scry88. The tested panel is 480 × 1920 pixels, USB ID `1cbe:a088`.

[Security](SECURITY.md) · [Compatibility](docs/compatibility.md) · [Dependencies](docs/DEPENDENCIES.md)

Code is GPL-3.0-or-later. Examples and themes are CC0-1.0. Documentation is CC-BY-4.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

[Download the complete GPL source for 1.0.1](https://github.com/cynewave/Scry88/releases/download/v1.0.1/Scry88-1.0.1-source.zip), including build scripts. GitHub’s automatic archives of this repository contain the documentation and screenshots only.
