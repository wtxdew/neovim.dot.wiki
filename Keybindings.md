## The default `<leader>` key is `<Space>`

### Normal mode
Command | sub | Action | Description
:---:   |--- |:---: | ---
`<leader>/`| | Comment
`<leader>c`| | Close Buffer
`<leader>e`| | Open file explorer
`<leader>h`| | Turn off highlight
`<leader>b`| | +Buffers Commands | 
||`b` | Preview buffer
||`e` | Pick buffer to close |
||`j` | Jump to |
||`f` | Find buffer by Telescope |
||`h` | Close all to the left |
||`l` | Close all to the right |
||`D` | Sort by directory |
||`L` | Sort by language |
`<leader>g`| | +Git |
||`j` | Next Hunk
||`k` | Prev Hunk
||`l` | Blame
||`p` | Preview Hunk
||`r` | Reset Hunk
||`R` | Reset Buffer
||`s` | Stage Hunk
||`u` | Undo Stage Hunk
||`o` | Open changed file
||`b` | Checkout branch
||`c` | Checkout commit
||`C` | Checkout commit(for current file)
||`d` | Git Diff
`<leader>p`| | +Packer Commands |
||`c` | Compile
||`i` | Install
||`s` | Sync
||`S` | Status
||`u` | Update
`<leader>s`| | +Telescope Search |
||`c` | Colorscheme
||`b` | Checkout branch
||`f` | Find File
||`h` | Find Help
||`M` | Man Pages
||`r` | Open Recent File
||`R` | Registers
||`t` | Text
||`k` | Keymaps
||`C` | Commands
||`p` | Colorscheme with Preview

Command | Action | Description
:---|:---:|---
_**Window navigate**_
`<C-h>` | go to left pane | same as `<C-w>h`
`<C-l>` | go to right pane | same as `<C-w>l`
`<C-j>` | go to below pane | same as `<C-w>j`
`<C-k>` | go to above pane | same as `<C-w>k`
||
_**Window resize**_
`<C-S-Up>` | | `:resize -2<CR>`
`<C-S-Down>` | | `:resize +2<CR>`
`<C-S-Left>` | | `:vertical resize -2<CR>`
`<C-S-Right>`| | `:vertical resize +2<CR>`
||
_**Tab switch buffer**_
`<S-h>` | go to left buffer
`<S-l>` | go to right buffer
||
`<C-t>` | open floating terminal
`<C-\>` | toggle Integrated terminal
`<C-s>` | save file

### Insert mode
Command | Action
:---: |:---:
`jk` | `<ESC>` 
`kj` | `<ESC>` 
