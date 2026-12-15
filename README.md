# zsh-insulter

Answers back with a random insult whenever you type a command that does not exist. Works in zsh and bash.

Heavily based on [hkbakke's bash-insulter](https://github.com/hkbakke/bash-insulter).

## In action

Mistype a command and the shell answers back:

![zsh-insulter reacting to mistyped sl, docker, git and python3 commands](docs/images/typos.png)

A different insult is picked at random each time, and some address you by name:

![zsh-insulter giving a fresh insult for each of five mistyped commands](docs/images/every-time-different.png)

## Requirements

- zsh or bash
- `shuf` (GNU coreutils) and `tput` (ncurses), both present on most Linux systems

## Installation

Pick one method, then open a new shell and type a command that does not exist to check it works.

### Plugin manager

The repo ships a `zsh-insulter.plugin.zsh` entry point, so it works with any manager that follows the standard `<repo-name>.plugin.zsh` convention.

**[Antidote](https://getantidote.github.io/)** — add to `~/.zsh_plugins.txt`:

```
modem7/zsh-insulter
```

**Oh My Zsh** — clone into the custom plugins directory:

```
git clone https://github.com/modem7/zsh-insulter.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-insulter
```

Then add `zsh-insulter` to the `plugins=(...)` array in `~/.zshrc`.

**zinit / zi** — add to `~/.zshrc`:

```
zinit light modem7/zsh-insulter
```

### Manual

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

   For bash, append the same block to `~/.bashrc`. To apply it to all users, append it to `/etc/bash.bashrc` instead and clone the repo to a path every user can read, because `~` expands to each user's own home directory:

   ```
   sudo tee -a /etc/bash.bashrc << 'EOF'

   if [ -f /opt/zsh-insulter/src/zsh.command-not-found ]; then
       . /opt/zsh-insulter/src/zsh.command-not-found
   fi
   EOF
   ```

## Keeping Ubuntu's "install this package" hint

Oh My Zsh's bundled `command-not-found` plugin and Ubuntu's own `/etc/zsh_command_not_found` hook the same `command_not_found_handler` that zsh-insulter uses. In zsh, load order decides what happens:

| Load order | Result |
|---|---|
| Other handler **before** zsh-insulter | The insult is printed first, then the other handler runs (for example, Ubuntu's "install this package" hint). |
| Other handler **after** zsh-insulter | The other handler replaces zsh-insulter, so you get no insults. |

Either way the exit status is always 127. Keep zsh-insulter last of the two.

With antidote, plugins load in file order, so list the Oh My Zsh plugin first (it needs `use-omz` and `path:lib`):

```
getantidote/use-omz
ohmyzsh/ohmyzsh path:lib
ohmyzsh/ohmyzsh path:plugins/command-not-found
modem7/zsh-insulter
```

With Oh My Zsh, put `command-not-found` before `zsh-insulter` in the `plugins=(...)` array.

The hint comes from a lookup that adds roughly 100–300 ms to each mistyped command. It does not affect shell startup.

## Customising the insults

The insults live in the `INSULTS=(...)` array in [`src/zsh.command-not-found`](src/zsh.command-not-found). Add, edit or remove entries there; one is picked at random on each miss, and `${USER}` expands to your username. If you installed with a plugin manager, your edits are overwritten when the plugin updates, so keep your own fork or install manually.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
