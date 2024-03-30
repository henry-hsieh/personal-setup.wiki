# Setting Up the Linux Environment

To utilize the full features of the Linux environment, additional setups are required alongside [installing](https://github.com/henry-hsieh/personal-setup?tab=readme-ov-file#installation) the environment.

## Binaries You May Need to Install

- [Git](https://github.com/git/git): As portable GUI binaries are challenging to build, `git` and `gitk` are not included in this environment by default. Ensure Git is installed on your system or build it manually.
  - It's recommended to install Git documentation alongside the binary. You can use prebuilt [git-htmldoc](https://github.com/gitster/git-htmldocs) and [git-manpage](https://github.com/gitster/git-manpages). Refer to the [Git installation guide](https://github.com/git/git/blob/d6fd04375f9196f8b203d442f235bd96a1a068cc/INSTALL#L202) for more details.
- [xclip](https://github.com/astrand/xclip): If you intend to share the system clipboard with applications like Neovim or TMUX, it's recommended to install xclip to facilitate this.
- [Verilator](https://github.com/verilator/verilator): For Verilog/SystemVerilog coding, the [`svlangserver`](https://github.com/imc-trading/svlangserver) LSP utilizes Verilator as the lint tool.

## Using Windows to Connect the Linux Environment (SSH/WSL)

### Terminal Emulators

When using Windows to connect to the Linux environment, you'll need a terminal emulator that can:

1. Handle the color control sequences of [base16-shell](https://github.com/chriskempson/base16-shell) correctly. This requires the terminal emulator to have [ConPTY](https://devblogs.microsoft.com/commandline/windows-command-line-introducing-the-windows-pseudo-console-conpty/) support, which was released with Windows 10 1809.
2. Display [Nerd Fonts](https://www.nerdfonts.com/#home) correctly, as Neovim and TMUX settings utilize many icons from Nerd Font.

Below are terminal emulators that meet these requirements:
- [Windows Terminal](https://github.com/microsoft/terminal)
- [WezTerm](https://wezfurlong.org/wezterm/index.html)
- [Alacritty](https://github.com/alacritty/alacritty)
- [Tabby](https://github.com/Eugeny/tabby)

### Nerd Fonts

Download a Nerd Font of your choice [here](https://www.nerdfonts.com/font-downloads) and install all four styles of the font on your Windows system:
- `*NerdFont*-Regular.ttf`
- `*NerdFont*-Bold.ttf`
- `*NerdFont*-Italic.ttf`
- `*NerdFont*-BoldItalic.ttf`

Change the font of your terminal emulator to the Nerd Font.

After installing the Linux environment ([installation guide](https://github.com/henry-hsieh/personal-setup?tab=readme-ov-file#installation)), place the `.ttf` fonts into `$HOME/.fonts`. Some GUI applications can utilize the font, such as `xterm`.

### X Servers

To run GUI applications or share the Windows system clipboard with `xclip`, you need to install an X Server to facilitate communication.

Below are Windows X servers:
- [VcXsrv](https://github.com/marchaesen/vcxsrv)
- [Xming](http://www.straightrunning.com/XmingNotes/). A small donation is required to download the latest version of Xming.

After installing the X server, launch `XLaunch` and use the default configurations. Save the configuration file (`*.xlaunch`) anywhere. Double-click the configuration file to start the X server. Alternatively, you can place the configuration file in `shell:startup`. The X server will launch after you log in to Windows.

## Linux Desktop

### Terminal Emulators and Nerd Fonts

Most modern terminal emulators on Linux Desktop can recognize color control sequences and switch fonts. [Refer to](#nerd-fonts) installing all styles of a Nerd Font to `$HOME/.fonts`. Change the font to the one you installed previously.