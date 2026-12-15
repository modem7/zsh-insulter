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

**Oh My Zsh** — clone into the custom plugins directory and enable it:
```
git clone https://github.com/modem7/zsh-insulter.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-insulter
```
then add `zsh-insulter` to the `plugins=(...)` array in `~/.zshrc`.

> **Note:** Oh My Zsh's own bundled `command-not-found` plugin hooks the same
> `command_not_found_handler`. If you have both enabled, whichever loads last
> wins — don't load both.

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
