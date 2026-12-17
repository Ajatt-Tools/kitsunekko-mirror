# Japanese subtitles

[![Chat](https://img.shields.io/badge/chat-join-green?style=for-the-badge&logo=Telegram&logoColor=green)](https://tatsumoto-ren.github.io/blog/join-our-community.html)
[![Donate](https://img.shields.io/badge/support-developer-orange?style=for-the-badge&logo=monero)](https://tatsumoto-ren.github.io/blog/donating-to-tatsumoto.html)
[![Channel](https://shields.io/badge/channel-subscribe-blue?style=for-the-badge&logo=telegram&color=3faee8)](https://t.me/ajatt_tools)

#### *📣 updates every 3 hours*
#### *👉 Browse catalog: [subtitles.ajatt.top](https://subtitles.ajatt.top/)*

This repository contains `srt` and `ass` subtitle files for Japanese anime and TV shows,
**collected and contributed by volunteers**.
It also includes subtitle files
from the [kitsunekko](https://kitsunekko.net/subtitles/japanese/) website.
The kitsunekko mirror was created using [kitsunekko-tools](https://github.com/Ajatt-Tools/kitsunekko-tools),
a simple program that downloads all files from `kitsunekko`
and saves them in a specified directory on your hard drive.

To keep this repository active and growing, we need your help.
If you have subtitles that aren't yet included, please **[consider contributing](#modifications)** them.

## Download

To download this repository,
use [git](https://wiki.archlinux.org/title/Git).

Run the following command.

```
git clone --depth 1 "https://github.com/Ajatt-Tools/kitsunekko-mirror.git"
```

> [!NOTE]
> We recommend running the GNU operating system when working with this repository.
> For more information, read [this article](https://tatsumoto.neocities.org/blog/our-immersion-learning-toolset#gnu-linux).

## Usage

Once you have the subtitles downloaded,
you can use
[lf](https://wiki.archlinux.org/title/Lf) to browse the catalog,
and [fzf](https://wiki.archlinux.org/title/Fzf) to search it.
[Watch a demonstration on ![YouTube](https://raw.githubusercontent.com/Ajatt-Tools/BrowserPlayButton/05300c61bf4abe6adff9a1fcd3b7056bd82efb90/.github/youtube_logo.webp)](https://redirect.invidious.io/watch?v=WVDRbR7C6js).

## Updates

To pull the latest version and update your local copy, run `ktools git pull`
([kitsunekko-tools](https://github.com/Ajatt-Tools/kitsunekko-tools) must be installed)
or just `cd /path/to/cloned/repo && git pull`.

## Github search

Search files on GitHub without cloning the repo
[like this](https://github.com/search?q=repo%3AAjatt-Tools%2Fkitsunekko-mirror+mushoku+tensei).

## Modifications

If you want to add, edit, or remove subtitle files in this repository,
you can do so by [creating a pull request](https://github.com/Ajatt-Tools/kitsunekko-mirror/pulls).

**Add a new file:**

1) Save the file to the "subtitles" directory in the right subdirectory.
1) Run `ktools ignore add /path/to/file`
1) Run `git add` and `git commit`.
