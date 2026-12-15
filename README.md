# zsh-insulter

Randomly insults the user when they type an invalid command.

Heavily based on [hkbakke's bash-insulter](https://github.com/hkbakke/bash-insulter).

Edit the insults list as needed :)

## In action

Mistype a command and the shell answers back:

![zsh-insulter reacting to mistyped sl, docker, git and python3 commands](docs/images/typos.png)

A different insult is picked at random each time, and some address you by name:

![zsh-insulter giving a fresh insult for each of five mistyped commands](docs/images/every-time-different.png)

## Installation

### Via a zsh plugin manager

The repo ships a `zsh-insulter.plugin.zsh` entry point, so it works with any
manager that follows the standard `<repo-name>.plugin.zsh` convention.

**[Antidote](https://getantidote.github.io/)** — add to your `.zsh_plugins.txt`:
```
modem7/zsh-insulter
```

To keep Ubuntu's "install this package" hint after the insult, load Oh My Zsh's
`command-not-found` plugin **before** zsh-insulter (antidote loads plugins in file order):
```
getantidote/use-omz
ohmyzsh/ohmyzsh path:lib
ohmyzsh/ohmyzsh path:plugins/command-not-found
modem7/zsh-insulter
```

**Oh My Zsh** — clone into the custom plugins directory and enable it:
```
git clone https://github.com/modem7/zsh-insulter.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-insulter
```
then add `zsh-insulter` to the `plugins=(...)` array in `~/.zshrc`.

> **Note:** Oh My Zsh's own bundled `command-not-found` plugin (and Ubuntu's
> `/etc/zsh_command_not_found`) hook the same `command_not_found_handler`. In
> zsh, if one of them is loaded **before** zsh-insulter, the insult is printed
> first and the earlier handler (e.g. Ubuntu's "install this package" hint) runs
> afterwards. If it is loaded **after** zsh-insulter, it replaces the insulter,
> so keep zsh-insulter last of the two. The exit status is always 127.

**zinit / zi** — add to your `.zshrc`:
```
zinit light modem7/zsh-insulter
```

### Manual installation

1. Clone the repo:
   ```
   git clone https://github.com/modem7/zsh-insulter.git ~/.zsh-insulter
   ```

2. Add the source block to your shell config.

   For zsh:
   ```
   cat << 'EOF' >> ~/.zshrc

   if [ -f ~/.zsh-insulter/src/zsh.command-not-found ]; then
       . ~/.zsh-insulter/src/zsh.command-not-found
   fi
   EOF
   ```

   For bash (add to `/etc/bash.bashrc` instead, so it applies to all users):
   ```
   sudo tee -a /etc/bash.bashrc << 'EOF'

   if [ -f ~/.zsh-insulter/src/zsh.command-not-found ]; then
       . ~/.zsh-insulter/src/zsh.command-not-found
   fi
   EOF
   ```

3. Start a new shell and type an invalid command to see it in action.
