# GOENV

Go Version Management [goenv](https://github.com/go-nv/goenv) aims to be as simple as possible and follow the already established successful version management model of [pyenv](https://github.com/yyuu/pyenv) and [rbenv](https://github.com/rbenv/rbenv).

## Highlight topics:

1. [Installation](https://github.com/go-nv/goenv/blob/master/INSTALL.md)

``` bash
git clone https://github.com/go-nv/goenv.git ~/.goenv
echo 'export GOENV_ROOT="$HOME/.goenv"' >> ~/.bashrc
echo 'export PATH="$GOENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(goenv init -)"' >> ~/.bashrc
```

2. [Upgrading goenv](https://github.com/go-nv/goenv/blob/master/INSTALL.md#upgrading)

``` bash
cd ~/.goenv && git fetch --all && git pull
```
3. [Command reference](https://github.com/go-nv/goenv/blob/master/COMMANDS.md)

``` bash
goenv help             # List all available commands
goenv global 1.21.5    # Set global version of go
goenv version          # Show current selected go
goenv versions         # Show all available (local installed) versions go
goenv --version        # Show goenv version
goenv install 1.21.5   # Download & install a concrete go version (1.21.5)
goenv install --list   # List all remote go versions available (also -l)
goenv uninstall 1.6.3  # Remove this version
goenv local 1.20.12    # Set a local (this folder) go version instead the global one
goenv rehash           # Run this after install a new version of Go, or a package that provides binaries.
```

# VSCODE

- [Go Plugin](https://github.com/golang/vscode-go)
- Open any directory or workspace containing Go code to automatically activate the extension. The [Go status bar](https://github.com/golang/vscode-go/wiki/ui) appears in the bottom left corner of the window and displays your Go version.
- Install [gopls](https://pkg.go.dev/golang.org/x/tools/gopls), the Go Language Server: `go install -v golang.org/x/tools/gopls@latest` 
- Install [delve](https://github.com/go-delve/delve/tree/master), a debugger for go: `go install github.com/go-delve/delve/cmd/dlv@latest`