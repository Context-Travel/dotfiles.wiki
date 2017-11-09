###  A. Working by yourself
1. Load tmux for the first time
`tmuxp load api`
2. Work, work, work

### B. Your pair joins you
1. Deattach from tmux
`<C-b> d`
2. Start tmate
`tmate`
3. Copy and paste the ssh url and give it to your pair
4. Reattach to tmux
`TMUX='' tmux attach-session -t api`
5. Work together

### C. Your pair leaves you
1. Deattach from tmux
`<C-b> d`
2. Kill tmate
`<C-]> x`
3. Reattach to tmux
`tmux attach-session -t api`
4. Work alone




