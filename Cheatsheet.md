# Tmate

- `tmate` - Start a tmate session, tmate is just running a tmux sesssion so all the tmux commands are the same they just use a different leader key
- `<C-]>` - The leader key for the tmux session started by tmate
- `<C-]> : show-messages` - Find the ssh url for a running session

# Tmuxp

- `tmuxp load dots admin api` - Load sessions admin and api sessions from config files, sessions can also be loaded one at a time

# Tmux
- `<C-b>` - The leader key (its the default)
- `<C-b> [` || `<C-b> PageUp` - Puts you in scroll mode
  * Once in scroll mode scroll with Up and Down arrows, `j` and `k` or arrows
  * Quit scroll mode by pressing `q`
  * Once in scroll mode you can search the pane history with `/` or `?` to reverse search
  * Press `<CR>` (Enter) to escape the search
  * Press `n` to find the next matching result
- [Cheetsheet](https://leanpub.com/the-tao-of-tmux/read#appendix-cheatsheets)

# Nesting Tmux in Tmate for remote pairing
- `TMUX=''` - Must proceed the command to run tmux to avoid tmux nesting hell
- `TMUX='' tmux attach-session -t admin -t api` - Will attach to running `admin` and `api` sessions

# Recommended Aliases
```
t='tmux attach-session -t admin -t api'
tp='tmuxp load admin api'
tt='TMUX='\'\'' t'
```
