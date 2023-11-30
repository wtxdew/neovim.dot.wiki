# `Client 1 quit with exit code 1 and signal 0`
- The LSP client `clangd` is down, but the command `clangd --check=file.cc` works properly. 
- I checked the log file `$HOME/.local/state/nvim/lsp.log` and found an error `LLVM ERROR: IO failure on output stream: Disk quota exceeded`.
- Is because the `/tmp` gets full of `preamble*.pch` files. 
- Remove all the `/tmp/preamble*.pch*` files, the problem is fixed.