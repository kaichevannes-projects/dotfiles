# Dotfiles

```
git clone git@github.com:kaichevannes/dotfiles.git .dotfiles 
cd .dotfiles
brew bundle
stow */
```

## Go development

`brew bundle` installs Go, `gopls`, Pulumi, and AWS CLI v2. Neovim
uses `gopls` for Go diagnostics, navigation, and completion, Tree-sitter
for syntax highlighting, and `gofmt` on save. Open a Go file inside a
module (a directory containing `go.mod`) to attach the language server.
Use `gd` for definition, `K` for hover, and `<C-x><C-o>` in insert mode
for completion. Tree-sitter parsers are installed automatically; the first
installation requires internet access and a C compiler.

AWS SSO authentication and the Pulumi state backend are configured separately;
credentials do not belong in this repository.
