# Poimandres Theme for Oh My Pi

Poimandres-inspired dark and light themes for Oh My Pi (omp), adapted from the opencode poimandres theme.

## Theme Preview

The Poimandres theme features:

- **Background**: Deep blue-gray (`#1b1e28` for dark, `#e4f0fb` for light)
- **Primary accent**: Bright mint (`#5DE4c7`)
- **Secondary accent**: Strong turquoise (`#00CED1`)
- **Highlights**: Pink (`#f087bd`) and bright yellow (`#fffac2`)
- **Muted tones**: Bluish gray and darker gray for subtle elements

## Installation

1. Copy the theme files to your omp custom themes directory:

```bash
# Default themes directory
mkdir -p ~/.omp/agent/themes
cp poimandres-*.json ~/.omp/agent/themes/

# Or if using custom PI_CODING_AGENT_DIR
cp poimandres-*.json $PI_CODING_AGENT_DIR/themes/
```

2. Select the theme in omp Settings:

- Press `Ctrl+S` to open Settings
- Navigate to `Display -> Dark theme` and select `poimandres-dark`
- Navigate to `Display -> Light theme` and select `poimandres-light`

## Color Mapping

The themes preserve the original Poimandres palette while adapting to omp's color token system:

| OMP Token | Poimandres Color | Hex |
|-----------|------------------|-----|
| `accent` | Strong Turquoise | `#00CED1` |
| `success` | Strong Turquoise | `#00CED1` |
| `error` | Hot Red | `#d0679d` |
| `warning` | Bright Yellow | `#fffac2` |
| `text` (dark) | Gray | `#a6accd` |
| `text` (light) | Bluish Gray | `#506477` |
| `mdHeading` | Bright Mint | `#5DE4c7` |
| `syntaxKeyword` | Desaturated Green | `#7AC6B6` |
| `syntaxFunction` | Bright Mint | `#5DE4c7` |
| `syntaxVariable` | Strong Turquoise | `#00CED1` |
| `syntaxString` | Strong Turquoise | `#00CED1` |
| `syntaxNumber` | Pink | `#f087bd` |

## File Structure

- `poimandres-dark.json` - Dark theme variant
- `poimandres-light.json` - Light theme variant

Both files include:

- `name` - Theme identifier
- `vars` - Reusable color definitions (Poimandres palette)
- `colors` - Required omp color tokens with variable references
- `export` - HTML export colors
- `symbols` - Unicode symbol preset

## Compatibility

Built against the omp theme specification: https://github.com/can1357/oh-my-pi/blob/main/docs/theme.md

## Credits

Original Poimandres color palette adapted from the opencode theme at:
`~/ai/projects/opencode-ai-poimandres-theme/.opencode/themes/poimandres.json`
