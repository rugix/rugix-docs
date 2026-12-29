---
title: Shell Completion
order: 7
---

The Rugix Ctrl Debian packages install completion scripts for Bash, Fish and Zsh. Bash loads its script when the `bash-completion` package is installed and enabled. If you installed the binary separately, you can generate the script on your device.

Run `rugix-ctrl completions --help` to check that your version supports completion.
You can also download the script for your shell from the [matching release](https://github.com/rugix/rugix/releases).
Save it at the destination shown below instead of generating it. For example, rename `rugix-ctrl.zsh` to `_rugix-ctrl` in `~/.zfunc/`.

Choose the commands for your shell. For Bash, enable `bash-completion` first.

```bash
mkdir -p ~/.local/share/bash-completion/completions
rugix-ctrl completions bash > ~/.local/share/bash-completion/completions/rugix-ctrl
```

For Fish, save the script in the user completions directory.

```fish
mkdir -p ~/.config/fish/completions
rugix-ctrl completions fish > ~/.config/fish/completions/rugix-ctrl.fish
```

For Zsh, save the script in a directory on `fpath`.

```zsh
mkdir -p ~/.zfunc
rugix-ctrl completions zsh > ~/.zfunc/_rugix-ctrl
```

In `~/.zshrc`, add `fpath=(~/.zfunc $fpath)` before calling `compinit`. If you haven't enabled completion yet, follow that line with `autoload -Uz compinit && compinit`.

Open a new shell. For example, type `rugix-ctrl update install --reboot de` and press Tab. Regenerate manually installed scripts when you upgrade Rugix Ctrl.
