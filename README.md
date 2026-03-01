# Violet Void Theme for fzf

Syntax highlighting theme for [fzf](https://github.com/junegunn/fzf) preview window using `bat`.

## Requirements

- [fzf](https://github.com/junegunn/fzf)
- [bat](https://github.com/sharkdp/bat) (for syntax highlighting)

## Installation

### Step 1: Install the bat theme

Copy the theme to bat's syntax themes directory:

```bash
mkdir -p "$(bat --config-dir)/themes"
cp violet-void.tmTheme "$(bat --config-dir)/themes/"
bat cache --build
```

### Step 2: Configure bat

Set Violet Void as your bat theme:

```bash
echo "--theme=violet-void" >> "$(bat --config-dir)/config"
```

Or set it in your shell config:

```bash
export BAT_THEME="violet-void"
```

### Step 3: fzf will now use bat's theme

fzf automatically uses bat for preview syntax highlighting when `bat` is installed.

## Custom fzf Colors (Optional)

For a fully cohesive look, add these fzf color overrides to your shell config:

```bash
export FZF_DEFAULT_OPTS="
  --color=bg+:#1b1b1b,bg:#0f0f0f,spinner:#29adff,hl:#bb7cff
  --color=fg:#f0f0f5,header:#bb7cff,info:#00fff9,pointer:#ff1a67
  --color=marker:#ff1a67,fg+:#f0f0f5,prompt:#fd7cff,hl+:#fd7cff
"
```

## Preview

![Violet Void fzf preview](preview.png)

## License

MIT
