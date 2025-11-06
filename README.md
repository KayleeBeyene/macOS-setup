## macOS-setup

This repo contains info on all the apps/tools/settings I use for my macOS setup

<!-- Navigation -->

<!-- End of Navigation -->

## What Mac do I have?

I am using a 2020 MacBook Air for on-the-go and a 2024 M4 Mac Mini for at home.

The specs for both machines:

- 2020
  - Apple M1
- 2024
  - Apple M4
- 16GB RAM
- 500GB SSD

Read more about these Mac machines here:

- [2020](https://everymac.com/systems/apple/macbook-air/specs/macbook-air-m1-8-core-7-core-gpu-13-retina-display-2020-specs.html)
- [2024](https://everymac.com/systems/apple/mac_mini/specs/mac-mini-m4-10-core-cpu-10-core-gpu-2024-specs.html)

## OS Settings

These are my preferred settings for `Desktop`, `Finder` and the `Dock`.

### Desktop

I disable the Stage Manager and Widget features

- System Preferences
  - Desktop & Dock
    - Desktop & Stage Manager
      - Show Items
        - On Desktop -> uncheck
        - In Stage Manager -> uncheck
      - Click wallpaper to reveal desktop -> Only in Stage Manager
      - Stage Manager -> uncheck
      - Widgets
        - On Desktop -> uncheck
        - In Stage Manager -> uncheck

### Finder

- Finder -> Preferences
  - General -> Show these on the desktop -> Select None
    - I try to keep my desktop completely clean.
  - General -> New Finder windows show -> Home Folder
    - I prefer to see my home folder in each new finder window instead of recent documents
  - Advanced -> Show all filename extensions -> Yes
  - Advanced -> Show warning before changing an extension -> Yes
  - Advanced -> When performing a search -> Search the current folder
- View
  - Show Status Bar
  - Show Path Bar

### Dock

I don't use the Dock at all. It takes up screen space, and I can use Alfred to launch apps and AltTab to switch between apps. I make the dock as small as possible and auto hide it.

- System Preferences
  - Desktop & Dock
    - Size -> Small as possible
    - Position on screen -> Right
    - Automatically hide and show the Dock -> Yes
    - Animate opening applications -> No
    - Show suggested and recent apps in the Dock -> No

## Quick Launching

The built in spotlight search is a bit slow for me and usually has web search results as the default instead of apps or folders on my machine.

```sh
brew install --cask raycast
```

## Homebrew

### Homebrew

[Homebrew](https://brew.sh/) allows us to install tools and apps from the command line.

To install it, open up the built in `Terminal` app and run this command:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

This will also install the xcode build tools which is needed by many other developer tools.

After Homebrew is done installing, we will use it to install everything else we need.

## Window Management

I use [aerospace](https://github.com/nikitabobko/AeroSpace) to move and resize windows using keyboard shortcuts.

Fluid and seamless window management is key to being productive while coding.

```sh
brew install --cask nikitabobko/tap/aerospace
```

## App Switching

The built in App switcher only shows application icons, and only shows 1 icon per app regardless of how many windows you have open in that app.

I use an app switcher called [AltTab](https://alt-tab-macos.netlify.app/). It shows full window previews, and has an option to show a preview for every open window in all applications (even minimized ones).

I replace the built-in `CMD+TAB` shortcut with AltTab.

```sh
brew install alt-tab
```

## Menu Bar Utilities

### System Stats Widgets

I use [stats](https://github.com/exelban/stats) to see my network traffic, CPU temp / usage and RAM usage at a glance.

In each widget, a key setting to look for is under "widget settings", choose "merge widgets into one".

```sh
brew install stats
```

### Menu Bar Calendar

I like to have a calendar in the menu bar that I can quickly look at. stats does not include one, so I found [itsycal](https://www.mowglii.com/itsycal/).

```sh
brew install itsycal
```

itsycal shows the date, so I hide the date in the system menu bar widget:

- System Preferences
  - Dock & Menu Bar
    - Clock
      - Show Date -> Never
      - Show Day of Week -> No

## Other Apps I Use Daily

- [Musescore](https://musescore.com/) - Open-source sheet music app
- [discord](https://discord.com/) - Messaging / Community
- [vlc](https://www.videolan.org/) - I use VLC to watch videos instead of the built in QuickTime.
- [figma](https://www.figma.com/) - Image editor
- [visual-studio-code](https://code.visualstudio.com/) - Code Editor
- [sublime-text](https://www.sublimetext.com/) - Note taking (I know there are better apps...)

You can install them in one go by placing them all into a text file and then running brew install:

```
musescore
discord
vlc
figma
visual-studio-code
sublime-text
```

```sh
xargs brew install < apps.txt
```

## Terminal

I prefer [ghostty](https://ghostty.org/) because:

- Lots of customization options
- Fast
- Shaders and background options

Checkout their documentation for more info on what Ghostty can do: [Ghostty Docs](https://ghostty.org/docs)

```
brew install Ghostty
```

Once installed, launch it and customize the settings to your liking. My preferred settings can be found in my [dotfiles](https://github.com/KayleeBeyene/dotfiles/tree/master/.config/ghostty)

### Shell

Mac comes with `zsh` as the default [shell](https://en.wikipedia.org/wiki/Comparison_of_command_shells).

As 'zsh' is [POSIX](https://en.wikipedia.org/wiki/POSIX) compatible, and supports plugins. I find it familiar and convenient to use.

To see what shell is currently your default, run:

```sh
echo $SHELL
```

#### Customizing zsh with `.zshrc`

I have a custom `.zshrc` with all of my custom settings and plugins including a customized prompt (using [starship](https://starship.rs/)), aliases, colors and more.

I store my `.zshrc` file on [github here](https://github.com/KayleeBeyene/dotfiles/blob/master/.zshrc) so I can copy it over to any machine I'm setting up.

#### Commands used by my `.zshrc` file

- [fortune](<https://en.wikipedia.org/wiki/Fortune_(Unix)>) - print a random quote / story / joke / poem.
- [cowsay](https://en.wikipedia.org/wiki/Cowsay) - use a cowfile to say a random fortune
- [cmatrix](https://github.com/abishekvashok/cmatrix) - CMatrix is based on the screensaver from The Matrix website. It shows text flying in and out in a terminal like as seen in "The Matrix" movie.

```sh
brew install cmatrix
brew install fortune
brew install cowsay
```

#### Install the latest version of git

We can use brew to install the latest version of `git`:

```sh
git --version
brew install git
```

Open a new tab / window to start using the latest version:

```sh
git --version
```

Configure git with your name / email and preferred editor:

```sh
git config --global user.name kayleebeyene

git config --global user.email kaylee@null.computer

git config --global core.editor nvim
```

#### Other command line tools I use

- [ffmpeg](https://en.wikipedia.org/wiki/FFmpeg) - edit videos from the command line
- [imagemagick](https://en.wikipedia.org/wiki/ImageMagick) - edit images from the command line

```sh
brew install ffmpeg
brew install imagemagick
```

## NeoVim

NeoVim is my preferred code editor.

You can view all of my NeoVim settings / plugins [here](#)

```sh
brew install neovim
```
