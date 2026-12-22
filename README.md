# tmux-vpn-status

Tmux plugin that displays current active VPN connections in the tmux status line.

Tested and working on Linux with nmcli (NetworkManager), but it can be adapted to other programs or OS.

### Installation with [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm) (recommended)

Add plugin to the list of TPM plugins in `.tmux.conf`:

    set -g @plugin 'alexandregv/tmux-vpn-status'

Hit `prefix + I` to fetch the plugin and source it.

### Manual Installation

Clone the repo:

    $ git clone https://github.com/alexandregv/tmux-vpn-status $HOME/.tmux/plugins/tmux-vpn-status/

Add this line to the bottom of `.tmux.conf`:

    run-shell $HOME/.tmux/plugins/tmux-vpn-status/tmux-vpn-status.tmux

Reload TMUX environment:

    $ tmux source-file ~/.tmux.conf

### Installation with Nix / [Home Manager](https://github.com/nix-community/home-manager)

Add the flake to your inputs:

```nix
inputs.tmux-vpn-status.url = "github:alexandregv/tmux-vpn-status";
```

Then add the plugin to `programs.tmux.plugins`, and reference its script in your status line:

```nix
{ pkgs, inputs, ... }:
let
  tmux-vpn-status = inputs.tmux-vpn-status.packages.${pkgs.stdenv.hostPlatform.system}.default;
in
{
  programs.tmux = {
    enable = true;
    plugins = [
      {
        plugin = tmux-vpn-status;
        extraConfig = ''
          set -g @vpn-status-text-color 'yellow'
        '';
      }
    ];
    extraConfig = ''
      set -g status-right "... #(${tmux-vpn-status.rtp}) ..."
    '';
  };
}
```

A development shell is available with `nix develop`.

### Configuration

Add `#(/bin/bash $HOME/.tmux/plugins/tmux-vpn-status/tmux-vpn-status.tmux)` string to your existing status-right or status-left tmux option.

    set-option -g status-right "... #(/bin/bash $HOME/.tmux/plugins/tmux-vpn-status/tmux-vpn-status.tmux) ..."

Optionally configure the plugin with:

    set -g @vpn-status-symbol-enable 'true'
    set -g @vpn-status-symbol-color 'yellow'
    set -g @vpn-status-text-color 'yellow'

### Changing the VPN status command

The plugin runs in a separate Bash process, so a function defined only in
your interactive shell won't be available. Instead, save an executable
script as `~/.local/bin/vpn-status` (create the directory if needed).
It should print the names on one line, or nothing to hide the indicator.
For example, you can adapt the default command:

```bash
#!/usr/bin/env bash
nmcli -t -f NAME,TYPE con show --active |
  awk -F: '($2=="vpn"||$2=="wireguard"){print $1}' |
  tr "\n" , | rev | cut -d, -f2- | rev
```

Run `chmod +x "$HOME/.local/bin/vpn-status"`, then add this line to
`~/.tmux.conf` and reload the configuration:

```tmux
set -g @vpn-status-cmd "$HOME/.local/bin/vpn-status"
```

Use a path without spaces, or use just the script name if it is in the
tmux server's `PATH`.
