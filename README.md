# Math Formula Paste

Paste math formulas into SiYuan and they become native formulas; copy them out and you get Markdown with `$` delimiters.

## Pasting in

| Copied as                                 | What you get in SiYuan                  |
| ----------------------------------------- | --------------------------------------- |
| `\(x=1\)`, `$x=1$`                        | inline formula `$x=1$`                  |
| `\[ x=1 \]`, `$$ x=1 $$`                  | display block `$$`, wherever it appears |
| `\begin{align} … \end{align}` and friends | display block, environment name kept    |

**If you're on SiYuan 3.8.9 or newer**, it can already recognise `\(...\)` and `\[...\]` itself. That switch lives at Settings → Editor → "Recognize LaTeX math delimiters when pasting and importing" and is on by default. While it's on, this plugin steps aside for those two delimiters and only handles what SiYuan still can't: LaTeX environments such as `align` and `equation`, plus formulas that a web page has already rendered as KaTeX / MathJax (where the plain text no longer carries the source). That way you keep the original rich formatting, and a formula in the middle of a sentence no longer gets split into its own block.

Turn that switch off — or run SiYuan 3.8.8 or older, which has no such feature — and the plugin converts everything itself.

## Copying out

`Ctrl+C` and the "Copy rich text" menu item won't give you Markdown formulas — use one of these three entries:

**Entry points** (any one):

- Select content → right-click → the "Plugins" submenu at the end of the menu → "Copy as Markdown (with formulas)"
- Click the block icon → "Copy as Markdown (with formulas)" (only shown when the block has one)
- Search the command palette for "Copy as Markdown (with formulas)"; or bind a shortcut under Settings → Keymap

**Result**

| In SiYuan                                    | Copied out                       |
| -------------------------------------------- | -------------------------------- |
| inline formula                               | `$…$`                            |
| display block                                | `$$` block                       |
| bolded formula                               | `**$…$**`                        |
| lists, headings, quotes, tables, code blocks | standard Markdown syntax         |
| no formula in the selection                  | left alone, SiYuan's native copy |

## Development

```bash
npm run dev        # watch build, output goes straight into the workspace (SIYUAN_WORKSPACE in .env)
npm run build      # one-off build into dist/
npm test           # 118 test cases
npm run typecheck  # type check
```

## Authors

clock-05, DeepSeek

## License

MIT
