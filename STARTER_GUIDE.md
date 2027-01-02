# Neovim from the first keystroke

**[shaikhshp/nvim](https://github.com/shaikhshp/nvim)** · [Interactive guide with search](https://shaikhshp.github.io/nvim/) · [README](./README.md) · [Keymaps](./KEYMAPS.md) · [Lua configuration](./lua/user/)

I use Neovim to write code, typeset LaTeX documents and work in Jupyter notebooks. If you’re new to Vim or just trying my configuration, start here.

Try this in Normal mode. Put the cursor anywhere in a word and type `ciw`. Type its replacement and press `Esc`. Once you know what the `c` and `iw` mean, you can use the same idea to change a quoted string, a function's arguments or a paragraph.

**Ready to type?** Try [your first edit](#01-your-first-edit). If you already have Neovim, you can practice with `nvim --clean`. To try my shortcuts and plugins alongside your own setup, follow the [installation steps](#02-install-and-check-the-setup).

**Need to save and quit?** Press `Esc`, type `:wq` and press Enter. If the file has no name, use `:w notes.txt` first, choosing an unused filename.

### Chapters

- [01 · Your first edit](#01-your-first-edit)
- [02 · Install and check the setup](#02-install-and-check-the-setup)
- [03 · Move to the right place](#03-move-to-the-right-place)
- [04 · Build an edit from a verb and a target](#04-build-an-edit-from-a-verb-and-a-target)
- [05 · Type, select, copy and paste](#05-type-select-copy-and-paste)
- [06 · Search, replace and repeat](#06-search-replace-and-repeat)
- [07 · Navigate files, windows and history](#07-navigate-files-windows-and-history)
- [08 · Find anything in this configuration](#08-find-anything-in-this-configuration)
- [09 · Explore, complete and understand code](#09-explore-complete-and-understand-code)
- [10 · Work in the terminal](#10-work-in-the-terminal)
- [11 · Review changes with Git](#11-review-changes-with-git)
- [12 · Debug a program](#12-debug-a-program)
- [13 · Write LaTeX and Markdown](#13-write-latex-and-markdown)
- [14 · Edit notebooks and run cells](#14-edit-notebooks-and-run-cells)
- [15 · Optional local AI and other integrations](#15-optional-local-ai-and-other-integrations)
- [16 · Diagnose, customize and keep learning](#16-diagnose-customize-and-keep-learning)
- [17 · Practice without a cheat sheet](#17-practice-without-a-cheat-sheet)

## 01. Your first edit

### Open a practice file

Run this in a Linux terminal with Neovim installed. It creates a temporary folder, prints its location and opens a named file. Keep the terminal open. Use a permanent directory for work you want to keep.

```sh
workshop=$(mktemp -d) && cd "$workshop" && pwd && nvim colors.txt
```

If you installed my config under a separate app name in chapter 2, export that name in this shell first. Running `nvim` without a filename opens my dashboard. From there, press `e` to start typing. Press `Esc` and use `:w colors.txt` to name the file, provided that filename is available.

### Read the keys once

- `ciw` means press c, release it, then i, then w. No Enter. Capital letters mean Shift plus that letter. `0` is zero.
- `<Space>sg` means tap the space bar, then s, then g. I use Space for both the leader and the local leader. For `<Space>Ca` press Space, Shift+C, lowercase a.
- `<C-r>` means hold Ctrl and press r. `<M-j>` and `<A-j>` both mean Alt+j. `<S-Tab>` is Shift+Tab. `<CR>` means Enter, `<BS>` Backspace and `<Esc>` Escape.
- Press Enter after a `:` command or a `/` or `?` search even where omitted. Within inserted text, ordinary spaces are real spaces. Braces in `d{motion}` are placeholders. The brace in `di{` is an actual key.
- **Native** means Neovim provides the command. **Config** marks a shortcut or setting I changed or added. **Plugin** marks a default that comes from an extension. Always check which window has focus, especially in a file tree or Git picker.

### Five minutes from blank file to saved edit

1. Press `i`, type `red green blue` and press Escape. You are back in Normal mode, on the last character.
2. Type `0w`. Zero moves to the start, then `w` lands on the **g** in green.
3. Type `ciw`. The word vanishes. Type `teal` and press Escape. You should see `red teal blue`.
4. Press `u`. Green returns. Press `<C-r>` to redo. I also mapped `<Space>u` to **redo**.
5. Type `:w` and press Enter. Press `0w`, then `daw`. You should see `red blue` with a single space.
6. Press `u` to bring teal back. Type `:q` and press Enter. If a change is still pending, use `:wq` to keep it. In the shell run `cat colors.txt` to verify.

> **If keys appear literally**, press Escape to finish typing. Use `u` to undo a mistaken edit in Normal mode. Escape also cancels unfinished commands.

### Where your keys go

| Mode | Enter with | What keys do and how to leave |
|---|---|---|
| Normal (n) | Start in a file or Escape | Move, edit or start another command. Most recipes start here. |
| Insert (i) | `i`, `a`, `o` or a change | Type text. Escape finishes. In my config, a quick `jk` or `kj` also exits. |
| Replace | `R` | Overwrite as you type. Escape finishes. |
| Visual (x) | `v`, `V` or `<C-v>` | Select characters, lines or a rectangle. Apply an action or cancel with Escape. |
| Select (s) | Often a snippet field | Typing replaces a placeholder. `<C-g>` switches between Visual and Select. |
| Operator-pending (o) | An unfinished `d`, `c` or `y` | Supply a target or cancel with Escape. |
| Command line | `:`, `/`, `?` | Enter executes, Escape cancels. The colon prompt takes editor commands. |
| Terminal input (t) | `i` in a terminal buffer | The running program gets your keys. Native escape is `<C-\><C-n>`. |

### Keep or discard work deliberately

| Native keys | What happens |
|---|---|
| `:w`, `:update`, `:wa` | Write this buffer, write only if changed, or write all changed buffers. |
| `:w colors.txt`, `:saveas copy.txt` | Write to a filename, or write and switch the current name to the new one. Check `:file`. |
| `:q`, `:qa` | Quit this window or all windows. A warning can protect unsaved changes. |
| `:wq`, `:x`, `ZZ` | Write and quit this window. The last two write only if changed. `ZZ` is two capital Zs in Normal mode. |
| `:confirm qa` | Ask how to handle unsaved changes on exit. Read each choice. |
| `:q!`, `ZQ`, `:qa!` | Force a window close or quit everything. **Unsaved work can be lost.** Another view of the same buffer can survive a window close. |
| `:e!` | Reload this file from disk, discarding current edits. |
| `:file`, `:pwd`, `:ls` | Check filename, working directory and buffers. Look for `+` for modified text. |

**My save and close shortcuts** are `<Space>w` to write, `<Space>q` to close the window and `<Space>c` to remove a buffer while keeping the layout where possible. None forces a quit. I enable formatting on save and disable swap files, backups and write backups. Save often and keep important work under version control.

## 02. Install and check the setup

### Choose your starting point

If you just want to learn the editing commands, start with `nvim --clean` and run `:Tutor`. When you're ready for my setup, I recommend **Neovim 0.13 or newer** so you can follow every chapter. My config targets 0.12+, the version of VimTeX in my lockfile requires 0.12.4+, and native multicursors and the `il` and `al` text objects require 0.13.

These Debian packages cover common dependencies on Wayland. Check proposed changes first. Keep a suitable existing Neovim install. If needed, check `apt policy neovim` or use an [official Neovim release](https://github.com/neovim/neovim/releases).

```sh
sudo apt install git curl tar unzip build-essential ripgrep wl-clipboard diffutils nodejs npm python3 python3-venv
command -v nvim
nvim --version
git --version
rg --version
```

Select a Nerd Font in Kitty for icons. `guifont` affects compatible GUIs. Clipboard access requires a provider in the graphical session. `fd` is optional. Treesitter needs a compiler and Tree-sitter CLI 0.26.1+. Mason can supply the CLI. Use Git 2.31+ for Diffview.

### Try a separate installation

I recommend trying my config under a separate app name before changing your usual setup. Open a fresh terminal and pick an unused name so Neovim keeps the two sets of plugins, settings and session data separate. The commands below clone the default branch. For the exact version covered here, see [Version and resources](#version-and-resources).

```sh
export NVIM_APPNAME=nvim-starter
config="${XDG_CONFIG_HOME:-$HOME/.config}/$NVIM_APPNAME"
mkdir -p "$(dirname "$config")"
git clone https://github.com/shaikhshp/nvim.git "$config"
```

Stop on a clone error. If the path exists, inspect it or choose another unused name. For a standard install use `nvim` as the app name only with fresh or safely backed-up config and data. Check locations with `:lua print(vim.fn.stdpath("config"), vim.fn.stdpath("data"))`.

**Before launch**, review [my plugin list](./lua/user/plugins.lua) and [the Discord and LeetCode settings](./lua/user/workflow.lua). Bootstrap and installations download executable code. Cord can publish activity to Discord at startup once installed. To avoid publishing, disable its setup in your copy first. For notebooks you can prepare the provider in chapter 14 now.

```sh
baseline=$(mktemp)
cp "$config/lazy-lock.json" "$baseline" && printf 'Lockfile copy in %s\n' "$baseline"
nvim
```

The exported name lasts for this shell. In another shell use `NVIM_APPNAME=nvim-starter nvim` or export it again before following examples. Close this shell to return to your usual environment.

### Four separate stages

1. **Bootstrap.** On first launch, my config clones Lazy itself. I leave plugin installation to you. Missing-plugin messages are expected. Press Enter to dismiss prompts. If `:Lazy` is unknown, check `:messages`, Git and network access.
2. **Plugins.** Run `:lua require("lazy").install({lockfile=true})` or `<Space>pi`. Inspect `:Lazy`. Wait for downloads and builds, then quit and restart in the same shell. Check that `<Space>f` opens a picker. Use `<C-c>` to close it from the prompt.
3. **Language tools.** To install the tools I use, run `:lua require("user.lsp.mason").provision()` and watch `:Mason`. It installs missing tools, including adapters, without upgrading existing ones. Add `{black=true}` inside the parentheses for Black. For a small Python setup use `:MasonInstall pyright ruff debugpy tree-sitter-cli` instead. Wait and restart.
4. **Parsers.** Check `:!tree-sitter --version` inside Neovim so the Mason path is included. Run `:lua require("user.treesitter").install()`. Keep Neovim open until background jobs finish. Open a Python file and try `:InspectTree`. A parser recognizes syntax. A separate language server finds definitions and type errors.

Run `:checkhealth` and `:messages`. You can leave TeX, debugging, notebooks and AI for later. If you skip the Python provider, you may see a Jupytext warning or a failed Molten build. [Chapter 14](#14-edit-notebooks-and-run-cells) walks you through setting up the provider and registering Molten.

> **Keep the original lockfile.** Bare `:Lazy install` can select newer revisions. `:Lazy restore` affects installed plugins. Both install and restore can rewrite the lockfile. See chapter 16 for recovery. Avoid `<Space>ps` during initial setup because it can remove plugins and upgrade others.


## 03. Move to the right place

### Read the screen

Your current line shows its absolute number. Nearby lines show their distance. If a destination below says 7, type `7j`. If a compiler says line 137, type `137G`. Wrapped text still belongs to one file line. The left margin holds Git and diagnostic signs. The view tries to leave eight lines of context.

The top Bufferline lists buffers. A dot marks edits. Left-click selects, right-click or the close icon runs `Bdelete`. The active Lualine status bar shows mode, branch, changes, diagnostics, filename, encoding, line endings, filetype, progress and position. The ordinary mode banner is off. Run `:set showmode` if the bar isn't available.

### Motions you can reuse after an operator

| Native keys | Destination |
|---|---|
| `h` `j` `k` `l` | Left, down, up, right. Arrow keys work too. I let h and l cross line ends. |
| `w` `b` `e` `ge` | Next word start, previous start, end of this or next word, previous word end. |
| `W` `B` `E` `gE` | Same, counting runs of non-whitespace as WORDs. Try them on `config.lua:42`. |
| `0` `^` `$` `g_` | First column, first nonblank, last character, last nonblank. `2$` reaches the end of the next line. |
| `+` `-` `_` | First nonblank on the next, previous or current line. `3_` counts this line as one. |
| `gj` `gk` `g0` `g^` `g$` | Move by displayed rows, then start, first nonblank or end of a wrapped row. |
| `gg` `G` `42G` `:42` `50%` | First line, last line, line 42 by two methods, halfway through the file. |
| `f,` `F,` `t,` `T,` | Find a comma forward or backward on this line, or stop just short of it. Substitute any character. |
| `;` `,` | Repeat the last character find in the same or opposite direction. |
| `(` `)` `{` `}` | Previous or next sentence, previous or next paragraph boundary. |
| `%` | Find the matching delimiter from a bracket or one later on the line. Filetype plugins can extend this. |
| `[(` `])` `[{` `]}` | Enclosing unmatched opening or closing parenthesis or brace. |
| `H` `M` `L` | Stock top, middle and bottom visible lines. **I use H and L to switch buffers in Normal mode.** Use `:normal! H` or `:normal! L` for the stock motion. |

### Move the view

| Keys | Result |
|---|---|
| `<C-d>` `<C-u>` | Down or up half a window. My shortcuts also center the cursor. |
| `<C-f>` `<C-b>` | Forward or back about a screen. |
| `<C-e>` `<C-y>` | Scroll the view down or up one line, leaving the cursor in place where possible. |
| `zt` `zz` `zb` | Position the cursor line near the top, middle or bottom. |
| `:setlocal nowrap`, `zh`, `zl`, `:setlocal wrap` | Turn off soft wrapping, scroll horizontally left or right, then restore wrapping. |

**Practice.** Type `alpha, beta, gamma` on a scratch line. From `0` press `f,` then `;` to reach the second comma. Press `,` to go back to the first. Try `0dt,` and undo. Compare `0df,`. The first leaves the comma and the second removes it.

## 04. Build an edit from a verb and a target

### The pattern behind ciw and daw

In Normal mode, `c` means **change**, `d` means **delete** and `y` means **yank** (copy). They wait for a target. A **motion** travels from your cursor. A **text object** describes something around it. `iw` is the inner word. `aw` is a word with adjacent spacing when available. So `ciw` replaces a word even from the middle, while `daw` usually removes it cleanly from a sentence.

Start each row with `red green blue`. Put the cursor on the **r in green** using `0wl`. Undo between experiments.

| Type | Result | Why |
|---|---|---|
| `ciwteal<Esc>` | `red teal blue` | Change the whole inner word, then leave Insert. |
| `daw` | `red blue` | Delete green and its following space. At a line end it may take preceding whitespace. |
| `diw` | `red  blue` | Only letters disappear. Both spaces remain. |
| `dw` | `red gblue` | Delete from r up to the start of blue. The initial g survives. |
| `cwX<Esc>` | `red gX blue` | On a nonblank, change to word end, like `ce` here. |
| `cawteal<Esc>` | `red tealblue` | The space was part of the change. Use `ciw` to keep it. |
| `yiw` | `red green blue` | Copy green. Inspect it with `:reg 0`. |
| `viw` then `U` | `red GREEN blue` | Preview the target visually, then uppercase it. |

Try `v` plus the target first, such as `vi(`. Press Escape and use `ci(` when the highlight matches your intention. In `ciw` the i belongs to the object. Pressing `i` on its own starts Insert mode.

### Verbs, counts and whole lines

| Native pattern | Examples and behavior |
|---|---|
| `d` `c` `y` | `de` deletes through word end. `ct,` changes up to a comma. `y$` copies through line end. |
| `dd` `cc` `yy` | Doubled operators act on a line. `3dd` cuts three lines. `cc` enters Insert on the changed line. |
| `d2w` `2dw` `2d3w` | Counts before verb and motion multiply. The first two cover two word motions, the last covers six. |
| `dj` `d2j` `ygg` `dG` | Vertical targets include the current line. Cut two or three lines, copy up to the first line, or delete through the end. |
| `>` `<` `=` | Indent, unindent or recompute indentation. Try `>>`, `3<<`, `==`, `=ip` and `gg=G`. |
| `gu` `gU` `g~` | Lowercase, uppercase or invert case. Try `guiw`, `gUiw`, `g~~`. Plain `~` flips one character. |
| `gq` `gw` | Reflow text using formatting settings. `gqip` formats a paragraph. `gwip` keeps your cursor position and uses internal formatting. |
| `!` | Filter text through a shell program, replacing the range. `!ip sort` then Enter sorts a paragraph. Use only commands you trust. |

### Text objects worth learning

Combine either column with `v`, `y`, `c` or `d`. Inside pairs, the inner version leaves delimiters. Whitespace handling depends on the object and cursor. On spaces, `iw` can select whitespace itself.

| Inner | Around | Target and example |
|---|---|---|
| `iw` | `aw` | Word. `yiw` copies an identifier. `daw` removes a word from prose. |
| `iW` | `aW` | Whitespace-delimited WORD. `ciW` replaces a path or URL including punctuation. |
| `is` | `as` | Sentence. `das` removes a sentence with spacing. |
| `ip` | `ap` | Paragraph. `yip` copies a block between blank lines. `dap` also takes adjoining blank lines when available. |
| `i(` `i)` `ib` | `a(` `a)` `ab` | Parentheses. `ci(` replaces arguments. `da(` removes parentheses as well. |
| `i[` `i]` | `a[` `a]` | Square brackets. Use `ci]` on an array index. |
| `i{` `i}` `iB` | `a{` `a}` `aB` | Braces. `=i{` reindents the body. `va{` selects the block with braces. |
| `i<` `i>` | `a<` `a>` | Angle brackets. `yi<` copies what's inside one pair. |
| `it` | `at` | Paired HTML/XML tags. `cit` changes contents, `dat` removes the element. |
| `i"` `i'` `` i` `` | `a"` `a'` `` a` `` | Double quotes, single quotes and backticks on one line. `ci"` keeps the quotes. Around quotes can take adjacent spaces. |
| `il` | `al` | **Neovim 0.13+.** Inner line trims edge whitespace. **`al` selects the entire buffer.** Try `vil` and `val` before using an operator. |

In `value = sum(alpha, beta)`, type `0f(ci(1, 2<Esc>` for `value = sum(1, 2)`. Undo and try `0f(da(` for `value = sum`. In nested pairs try `v2i(` to inspect the next outer pair. TeX adds objects in chapter 13.

**What counts as a word?** I added `-` to `iskeyword`. Try `ciwscan<Esc>` on the first character of `run-01.txt` in a plain text buffer. You'll get `scan.txt` because Neovim treats `run-01` as one word. Undo and try `ciWscan<Esc>` to replace the entire filename. Check `:setlocal iskeyword?` if a filetype changes the result.

## 05. Type, select, copy and paste

### Enter exactly where you need to type

| Native keys | Effect |
|---|---|
| `i` `a` `I` `A` `gI` | Insert before cursor, after it, at first nonblank, at line end or in column one. An attached LSP can take `gI`. Use `0i` instead. |
| `o` `O` | Open an indented line below or above and begin typing. |
| `x` `X` `s` `S` | Delete under cursor, delete before cursor, substitute a character, change the line. `5s` replaces five characters. |
| `rX` `R` `gR` | Replace one character with X, enter Replace mode, or use Virtual Replace to preserve screen columns. |
| `D` `C` `Y` | Delete, change or yank through line end in modern Neovim. `yy` always copies a whole line. |
| `J` `gJ` | Join with spacing or join without adjusting whitespace. My **Visual J** mapping moves lines down. Use `:join` on a selected range to join. |
| `gi` `g;` `g,` | Resume typing at last Insert stop, jump to an older change or a newer one. |
| `<C-a>` `<C-x>` | Increment or decrement a number under or after the cursor. Try `5<C-a>`. |
| `3iha<Esc>` | Insert `hahaha` using a count. |

**While typing** use `<C-w>` for the word before the cursor, `<C-u>` to delete back toward the start of this insertion or line, `<C-t>` or `<C-d>` to change indentation, `<C-o>` then one Normal command and `<C-r>0` to insert the last yank. `<C-v>` quotes the next input key. Type j, pause, then k if you need literal `jk`. The mapping timeout is 300 ms.

### Make the target visible

| Keys | What to try |
|---|---|
| `v` `V` `<C-v>` | Character, line or block selection. `V2j` covers three lines. `vip` selects a paragraph. |
| `o` `O` `gv` | Switch active end, switch horizontal corner of a block, reselect the previous area. |
| `d` `c` `y` `rX` | Cut, replace by typing, copy or fill selection with X. |
| `u` `U` `~` | Lowercase, uppercase or invert the selection. **Visual u lowercases.** Leave Visual mode before undoing. |
| `>` `<` `=` | Shift or reindent. I keep the selection active after shifting so you can repeat `>`. |
| `I` `A` in a block | Insert along the left edge or append after the right edge. Press Escape to apply to other rows. |
| `g<C-a>` or `g<C-x>` on selected lines | Progressively increment or decrement numbers. Try three lines containing 0, then `ggV2jg<C-a>` for 1, 2, 3. |

**Block exercise.** Make three consecutive lines containing `alpha`, `beta` and `gamma`. On the first press `0<C-v>2jI# <Esc>`, including one space after the hash. All three lines now start with `# `. Undo once. With a language-aware file `V2jgc` can choose comment syntax for you.

### Registers are named clipboards

| Keys | What they store or retrieve |
|---|---|
| `p` `P` `gp` `gP` | Put after or before. For linewise text that means below or above. The g versions place the cursor after the result. |
| `yy` `yyp` `ddp` | Copy a line, duplicate it below, or swap it with the following line where one exists. |
| `"ayy` `"ap` `"Ayy` | Copy to register a, put from a, append another line to a. The double quote introduces the register. |
| `"0p` `"1p` `"-p` | Put the latest ordinary yank, most recent large delete, or last small delete. Older large deletions often occupy 2 through 9. |
| `"_daw` `"_dd` | Delete to the black-hole register, preserving previously copied material. |
| `"+y` `"+p` `"*p` | Copy a selection to the system clipboard, paste from it, or use the primary selection where supported. |
| `:reg` `:reg 0 a +` `<Space>sR` | Inspect register contents or use my register picker. Avoid displaying sensitive clipboard contents on screen shares. |
| `<C-r>=6*7<CR>` in Insert | Evaluate a trusted expression and insert `42`. `<C-r>%` inserts the current filename. |

I set `clipboard=unnamedplus` so you can copy between Neovim and other apps. That also means an ordinary delete can replace what you copied. My Visual `p` mapping sends the deleted selection to the black-hole register so you can reuse the same clipboard text. Native Visual `P` also preserves the register on modern Neovim. Watch for the brief highlight when you yank.

**Practice.** On `red green blue` press `0yiw`, then `wviwp`. The line should read `red red blue`. Move onto blue with `w` and use **`viwP`** with a capital P. You should now see `red red red`. If you accidentally used `d`, try `"0p` to recover the yank.

> **End-of-line detail.** I mapped lowercase Visual `p` to `"_dP`. At the end of a line the delete can move the cursor left before the put. The replacement may land one character early. For a selection ending on the last character use native Visual `P` instead.


## 06. Search, replace and repeat

### Choose the smallest useful search

| Native keys | Result |
|---|---|
| `/green` `?green` | Find forward or backward. Enter accepts. Escape cancels. |
| `n` `N` | Repeat in the original or opposite direction. After `?`, n continues backward. My mappings center each match and open folds to reveal it. |
| `*` `#` `g*` `g#` | Search the word under the cursor forward or backward. Versions with g allow partial matches. |
| `/\<id\>`, `/^def `, `/end$` | Whole word, beginning of a line, end of a line. |
| `/\Vfoo.bar`, `/foo\.bar` | Find a literal dot using very-nomagic mode or an escaped dot. Backslashes still have meaning in very-nomagic mode. |
| `/\cName` `/\CName` | Force case-insensitive or case-sensitive matching. I use smart case. A lowercase query usually ignores case, while an uppercase letter makes it case-sensitive. |
| `gn` `gN` | Select the current or next match, or the previous one. Use after an operator, too. |
| `:noh`, `<Space>h` | Hide highlights until the next search. Search history remains. |

**Change only the matches you choose.** Put `red red red` on one line. Search `/red` then press `gg0`. Type `cgnblue<Esc>` and press `.` twice. You get `blue blue blue`. Each dot repeats the last change. To skip a candidate, navigate with `n` and check the cursor before the next dot. This is especially useful when you don't want an automatic replacement everywhere.

### Replace with confirmation

| Command | Scope and effect |
|---|---|
| `:s/old/new/` | First match on this line. |
| `:s/old/new/g` | Every match on this line. The g flag works **within each line**. |
| `:%s/\<old\>/new/gc` | All lines, whole words, confirm each. Answer `y` yes, `n` skip, `a` all remaining, `q` stop, `l` last. |
| `:3,8s/foo/bar/g` | Lines 3 through 8 inclusive. |
| `:'<,'>s/foo/bar/g` | Selected lines. Press `:` in Visual mode to get the range automatically, then type only `s/foo/bar/g`. |
| `:'<,'>s/\%Vfoo/bar/g` | Require the beginning of the match to be inside the Visual area. Useful for column selections. |
| `:%s#src/old#lib/new#gc` | Another separator avoids escaping slashes in paths. |
| `:%s/\s\+$//e` | Remove trailing whitespace. Avoid on Markdown lines that need two spaces for a line break. |
| `:%s/\(item\)-\(\d\+\)/\2_\1/gc` | Capture and reuse groups. `item-42` becomes `42_item`. In replacements `&` means the entire match. |
| `:%s/foo//gn` | Count matches without editing. `:s//bar/` reuses the last search pattern. |

**Colon commands use ranges.** A dot is the current line, `$` the last and `%` the whole file. Try `:.,+2p` to print three lines. `:g/TODO/p` prints matching lines. On a practice copy `:g/^$/d` deletes empty lines and `:v/keep/d` deletes nonmatching lines. `:sort` works on a file or range, `:sort u` also drops duplicates. `:3,5m 9` moves lines 3–5 below line 9, `:3,5t 9` copies them.

On the command line use Tab and Shift+Tab for completion, Up or Down for matching history, `<C-r><C-w>` to insert the word under the cursor and `<C-r>0` for a yank. `q:` or `q/` in Normal mode opens editable command or search history. Press Enter on an entry to run it or `:q` to close. `@:` reruns the last Ex command. Read it first.

### Dot, macros or multicursors?

Use dot for one repeatable edit. Use a macro if finding the next target takes several steps. Use Visual Block for aligned columns. Use 0.13 multicursors for simultaneous edits you can inspect. For a symbol used throughout a program prefer a language-aware rename.

**Macro lab.** Start with three lines containing `alpha`, `beta` and `gamma`. Press `gg0`, then `qa` to record into register a. Type `A,<Esc>j` to append a comma and move down. Press `q` to stop. Type `2@a`. Each line now ends in one comma. The final move can stop at the file boundary. Inspect with `:reg a`. Use `@@` to repeat the last macro, `qA` to append to a recording. Test once before using a large count. Recording over a register replaces its old contents.

For a predictable edit on many lines, select them with `V`, press `:` and enter `normal! I# ` with a trailing space. The completed command is `:'<,'>normal! I# `. The bang bypasses user mappings. Run this only on lines you intend to edit.

### My shortcuts for native multicursors

**0.13+ only.** In a scratch file with `red` on three lines, start on red. Press `<Space>Ca`, inspect the cursors, type `gvcblue<Esc>`, then **`<Space>Cc`**. Each line becomes blue. `gv` selects matched text at each cursor, `c` changes it. Escape stops typing but leaves the cursors active. I use Ctrl+L to focus the window on the right, so use `<Space>Cc` to finish a multicursor edit.

| Keys | Native equivalent | Action |
| ---- | ----------------- | ------ |
| `<Space>Cc` | Clear `nvim.multicursor` namespace | Remove extra cursors in this buffer, keeping edits and search highlighting |
| `<Space>Ca` | `zq*` | Place cursors at matches of the word under the cursor |
| `<Space>Cs` | `zqgn` | Place cursors at matches of the last search, e.g. `/foo<Enter>` |
| `<Space>Cf` | `q=` | Toggle follow. Relative motions run at each cursor when on |
| `<Space>Cr` | `gQ` | Restore previous cursors and primary position after clearing |

| Mode | Keys | Action |
| ---- | ---- | ------ |
| n | `Q`, `1Q`, `2Q` | Toggle, add or remove a cursor here, turns follow off |
| x | `Q` | Add a cursor on each selected line at the cursor column, turns follow on |
| n | `<C-LeftMouse>` | Toggle a cursor at the click if the terminal forwards it |
| n, x | `zq{motion}` | Repeat a motion to place cursors, Visual mode limits the range, e.g. `vipzqgn` for search matches in this paragraph |
| n | `gvc` | After `zq*` or `zqgn`, reselect each match (`gv`) and change it (`c`), type replacement and press Escape |
| n | `1q=`, `2q=` | Force follow on or off |
| n | `]C`, `[C` | Jump to next or previous cursor |
| n | `g<C-a>` | Insert ascending numbers at active cursors |
| n | `u` | Undo one combined edit, not one cursor at a time |

For a limited range, search first, select lines with `V` and use `zqgn`. For one cursor per line, try `V2jQIself.<Esc>`, then clear. Follow mode makes a relative move such as `w` run independently at each cursor. With follow off you can place cursors manually. Check edits that shift columns on the same line. Cursor placement commands cannot run inside macros. See `:help mcursor-limitations`.

## 07. Navigate files, windows and history

### Three things that look like tabs

A **buffer** holds editable text in memory. A **window** shows a buffer, so two windows can show the same file at different lines. A **tab page** contains a layout of windows. I use Bufferline to show buffers along the top of the editor.

| Native keys | Use |
|---|---|
| `:e notes.md` `:enew` `:find util.py` | Edit a path, make an unnamed buffer, search directories in `'path'`. Use Tab to complete filenames. |
| `:ls` `:b 3` `:b notes` `<C-^>` | List buffers, switch by number, by an unambiguous name, or to the alternate buffer. Often Ctrl+6. |
| `:bn` `:bp` `:bfirst` `:blast` `:bd` | Next, previous, first, last, remove current buffer. Native deletion can also close a window. |
| `:sp` `:vs` `:new` `:vnew` | Split above/below or side by side, or make a new buffer in a split. I open new splits below or to the right. `:vs notes.md` opens another file. |
| `<C-w>s` `<C-w>v` `<C-w>w` `<C-w>p` | Split, vertical split, cycle windows or return to the previous window. Release Ctrl after w. |
| `<C-w>h` `<C-w>j` `<C-w>k` `<C-w>l` | Focus left, down, up, right. My Ctrl+direction mappings let you skip the Ctrl+w prefix in ordinary windows. |
| `<C-w>H` `<C-w>J` `<C-w>K` `<C-w>L` | Move the current window itself to the far left, bottom, top or right. |
| `<C-w>=` `<C-w>+` `<C-w>-` `<C-w>>` `<C-w><` | Equalize, increase or decrease height, increase or decrease width. Prefix a count for a larger adjustment. |
| `<C-w>c` `<C-w>o` `<C-w>T` | Close this window, keep only this window, or move it to a new tab page from a split. |
| `:tabnew` `:tabedit notes.md` `gt` `gT` `2gt` | New tab, open in tab, next tab, previous tab, go to tab 2. |
| `:tabs` `:tabclose` `:tabonly` | List layouts, close current tab or keep only this tab. Save edits first. |
| `:args` `:next` `:prev` `:first` `:last` | Inspect or navigate files passed on the command line. This argument list is separate from open buffers. |
| `:r notes.txt` `:r !date` `:!pwd` | Insert another file below the cursor, insert command output, run a shell command. Check external commands before executing. |

**Try two views.** From a saved file run `:vs`. Type `gg` in one view and `G` in the other. Edit a line, then look for that same line in both views. Save with `<Space>w` and close one view with `<Space>q`. `<Space>c` would target the shared buffer.

### More native shortcuts for everyday work

| Keys | What they do |
|---|---|
| `[b` `]b` `[B` `]B` | Previous, next, first or last listed buffer. A useful fallback when H and L are taken by a panel. |
| `[a` `]a` | Previous or next file in the argument list. |
| `[<Space>` `]<Space>` | Add a blank line above or below while staying in Normal mode. You can prefix a count. |
| `<C-g>` `g<C-g>` | Show file status or detailed position and counts. Select text and try `g<C-g>` to count the selection. |
| `ga` `g8` | Inspect the character under the cursor or its UTF-8 bytes. |
| `:put a` `:put! a` | Insert register a as lines below or above. |
| `:cd ..` `:lcd ..` `:tcd ..` | Change directory globally, for this window or for this tab. Project detection may later change it. |
| `:checktime` `:messages` | Check files for external changes or recover recent messages. |
| `:setlocal spell!` `:setlocal wrap!` | Toggle an option in the active window. Append a question mark instead of a bang to inspect its value. |
| `:help :global` `:help :argdo` `:help :cdo` | Learn to run commands on matching lines, argument-list files or quickfix entries. Verify the target list before any bulk edits. |

### Remember locations and hide detail

| Native keys | Result |
|---|---|
| `ma` `'a` `` `a `` | Set local mark a, return to its line at first nonblank, or return to its exact column using backtick then a. |
| `mA` `'A` `:marks` `:delmarks a` | Set a cross-file mark, jump to its line, list marks, remove a local mark. |
| `''` ``` `` ``` | Two apostrophes return to the pre-jump line. Two backticks return to its exact position. |
| `<C-o>` `<C-i>` `:jumps` | Older or newer jump and the jump list. Use after search, `G` or a definition jump. Tab can share Ctrl+I's encoding. |
| `g;` `g,` `:changes` `'.` | Older or newer edit, list of changes, last changed line. |
| `gf` `<C-w>f` `<C-]>` `<C-t>` | Open the filename under the cursor here or in a split, follow a tag or return from a tag. Try the last pair on help links. |
| `zfip` `zo` `zc` `za` | With manual folding, fold a paragraph, open, close or toggle a fold. `:setlocal foldmethod?` shows who controls folds. |
| `zO` `zC` `zA` `zR` `zM` | Recursive open, close or toggle, then open all or close all. |
| `zv` `zj` `zk` `zd` `zE` | Reveal cursor, move to next or previous fold boundary, remove a manual fold or all manual folds. These last two remove fold definitions. |

### Recover an earlier version

`u` and `<C-r>` move through undo and redo. If you undo, then type something else, history branches. `g-` and `g+` move in chronological order across branches. Try `:undolist`, `:earlier 5m`, `:later 5m` or `:earlier 1f` to go back one file write. Inspect before saving. Persistent undo can survive reopening a saved file if its undo file is available.

**Config.** From a visible, named, writable source use `<Space>Ut` to toggle or `<Space>Uf` to focus Undotree. Move with j and k. Enter changes the actual buffer. `D` opens a comparison on the right of the bottom panel and requires the system `diff` program. Avoid `C` unless deliberately clearing history.

| Keys | Action |
| ------------------------- | -------------------------------------------------------------- |
| `<CR>`, double left-click | Restore selected undo state in source |
| `u`, `<C-r>` | Undo / redo source change |
| `J`, `K` | Earlier / later undo state |
| `<`, `>` | Earlier / later saved state |
| `<Tab>` | Focus source editor |
| `D` | Toggle optional diff panel |
| `=`, `M` | Set / clear diff comparison marker |
| `T` | Toggle relative timestamps |
| `?` | Toggle quick help |
| `q` | Close undo panel |
| `C` | **Clear all undo history**, requiring typed `YES` confirmation |

## 08. Find anything in this configuration

### When one key has several meanings

| Keys | In a regular file | Elsewhere |
|---|---|---|
| `q` | Begins macro recording and waits for a register | Closes help, many panels and some previews. In an AI chat it stops the request. |
| `K` | Keyword or LSP hover | Visual K moves selected lines up. In the tree it visits the first sibling. |
| `<C-j>` | Focus the lower window | Move down in Insert, choose the next result in a picker or the next completion in cmp. |
| `<Tab>` | May share Ctrl+i for a newer jump | Completion or snippet navigation, picker selection, tree preview, staging in Git status. |
| `<Space>c` vs `<Space>Cc` | Close buffer vs clear extra cursors | In Insert, Space normally types a space. |
| `gd` vs `<Space>gd` vs `<Space>gD` | Attached definition, Gitsigns comparison, Diffview project review | In review use `gf` to return to a file. |
| `<Space>a` vs `<Space>Ac` | Dashboard vs local AI chat | The dashboard uses plain, unprefixed letters. |
| `<Space>m` vs `<Space>M` | Notebook vs Markdown prefix | Only available in their respective buffers. |

### Global editing overrides

These keys apply to ordinary buffers. The mode column uses chapter 1's abbreviations. If you pause mid-sequence, WhichKey can show continuations. I set `timeoutlen` to 300 ms. If the keys time out while you learn them, try `:set timeoutlen=1000` for this session. Inspect any surprising mapping in the active buffer.

| Mode | Keys | Action |
| ------- | ---------------------------------- | ----------------------------------------------------------- |
| n, x, o | `<Space>` | No standalone action, leader prefix |
| n | `<C-h>`, `<C-j>`, `<C-k>`, `<C-l>` | Focus left/down/up/right window |
| n | `<C-d>`, `<C-u>` | Half-page down/up, center cursor |
| n | `n`, `N` | Next/previous search match, center and open folds |
| n | `<C-Up>`, `<C-Down>` | Decrease/increase height by 2 |
| n | `<C-Left>`, `<C-Right>` | Decrease/increase width by 2 |
| n | `L`, `H` | Next/previous buffer (replace native screen-line motions) |
| n | `<A-j>`, `<A-k>` | Move line down/up and reindent |
| i | `<C-h>`, `<C-j>`, `<C-k>`, `<C-l>` | Move left/down/up/right, completion can override j/k |
| i | `jk`, `kj` | Leave Insert mode |
| x | `<`, `>` | Indent left/right, keep selection |
| x | `p` | Paste without replacing the register with deleted selection |
| x | `J`, `<A-j>` | Move selection down and reindent |
| x | `K`, `<A-k>` | Move selection up and reindent |

### Main Space shortcuts

**Normal mode.** Each entry below includes the leading space bar. A capital changes the action. For example `<Space>f` looks for a filename, `<Space>F` searches the current text, and `<Space>sg` searches project contents. `<Space>T` lists Telescope pickers. `<Space>sC` lists editor commands.

| Keys | Action |
| ---- | ---------------------------------------------------------------------- |
| `<Space>a` | Alpha dashboard |
| `<Space>b` | Telescope buffers |
| `<Space>T` | Open Telescope’s list of pickers |
| `<Space>e` | Toggle NvimTree. In review tabs use `<Space>gT` |
| `<Space>w` | Write current buffer |
| `<Space>q` | Quit window (`:quit`, not force quit) |
| `<Space>c` | Close buffer with `:Bdelete` |
| `<Space>h` | Clear search highlighting |
| `<Space>u` | Redo. Plain `u` undoes and native `<C-r>` redoes. |
| `<Space>f` | Find files |
| `<Space>F` | Fuzzy search current buffer |
| `<Space>P` | Project history picker |
| `<Space>\|` | Glow Markdown terminal preview |
| `<Space>r` | Source `$MYVIMRC`. Cached modules stay loaded |
| `<Space>pc` | `:Lazy check` checks updates with Git fetch |
| `<Space>pi` | Install missing plugins from lockfile (chapter 2) |
| `<Space>ps` | `:Lazy sync` can remove unused plugins, install, update and change the lockfile |
| `<Space>pS` | Open the Lazy plugin manager |
| `<Space>pu` | `:Lazy update` upgrades while respecting pins and changes the lockfile |
| `<Space>sb` | Git branches (same picker as `<Space>gb`) |
| `<Space>sc` | Colorschemes |
| `<Space>sh` | Help tags |
| `<Space>sM` | Manual pages |
| `<Space>sr` | Recent files |
| `<Space>sR` | Registers |
| `<Space>sk` | Keymaps |
| `<Space>sC` | Commands |
| `<Space>sg` | Live grep project text (needs `rg`) |

### Start and resume work

**Alpha dashboard only.** Press `<Space>a` to open it. Use these single keys without Space. Enter activates the selected item. Alt+Enter queues one.

| Keys | Action |
| ---- | ------------------------------------------------------- |
| `f` | Find file |
| `e` | New buffer and Insert mode |
| `p` | Find project |
| `r` | Recent files |
| `s` | Restore current directory's saved session (Persistence) |
| `l` | Restore most recently saved session (Persistence) |
| `t` | Find text |
| `c` | Edit `$MYVIMRC` |
| `q` | Quit Neovim (`:qa`) |

**Restore a session.** Save files, exit normally with `:qa`, launch in the same working directory and press `s` on Alpha. If the project is wrong, check `:pwd`. The dashboard's `l` restores the last saved layout anywhere. A missing session does nothing.

Persistence saves on normal exit with at least one named ordinary buffer, even hidden. It remembers buffers, cwd, folds, tabs, sizes and positions. It omits unsaved contents, terminal commands, kernels, debugging, AI and most temporary UI state. There is no automatic restore. Other branches can have separate sessions when the working directory contains `.git`. Main and master use the branchless name. Simultaneous instances can overwrite the same session.

Use `:lua require("persistence").stop()` to skip exit saving, `:lua require("persistence").start()` to resume, or `:lua require("persistence").save()` to force an immediate layout save. Forced saving bypasses the minimum-buffer check. Sessions under `stdpath("state")/sessions/` contain executable editor commands. Restore only trusted ones.

### Telescope in two minutes

Open `<Space>f`, type a few filename letters, move with `<C-j>` or `<C-k>` and press Enter. For a side-by-side view use `<C-v>`. In the Insert prompt, Escape first switches to Normal. Escape again closes. Use `<C-c>` to cancel directly in Insert. **Git pickers have different actions** in chapter 11.

| Mode | Keys | Action |
| ---- | ------------------------- | ----------------------------------------------------------- |
| i | `<C-n>`, `<C-p>` | Next/previous prompt history |
| i | `<C-j>`, `<C-k>` | Next/previous result |
| i | `<C-c>` | Close picker |
| n | `<Esc>` | Close picker |
| i, n | `<Down>`, `<Up>` | Next/previous result |
| i, n | `<CR>` | Default select (Git picker caveats above) |
| i, n | `<C-x>`, `<C-v>`, `<C-t>` | Horizontal split, vertical split, tab select |
| i, n | `<C-u>`, `<C-d>` | Scroll preview up/down |
| i, n | `<PageUp>`, `<PageDown>` | Scroll results up/down |
| i, n | `<Tab>` | Toggle selection and move to worse result |
| i, n | `<S-Tab>` | Toggle selection and move to better result |
| i, n | `<C-q>` | Send all results to quickfix and open it |
| i, n | `<M-q>` | Send selected results to quickfix and open it |
| i | `<C-l>` | Complete tag (some symbol/diagnostic pickers specialize it) |
| i | `<C-_>` | Picker mapping help (often Ctrl-/) |
| n | `j`, `k` | Next/previous result |
| n | `H`, `M`, `L` | Top/middle/bottom result |
| n | `gg`, `G` | Top/bottom result |
| n | `?` | Picker mapping help |

Project.nvim silently changes the working directory when it detects version control, a Makefile, package.json, Cargo.toml, pyproject.toml, pom.xml or Gradle settings. **Check `:pwd`** when results seem incomplete. Find Files and live grep usually respect ignore rules and skip hidden paths. For an intentional hidden-file search try `:Telescope find_files hidden=true`. The live project search uses ripgrep patterns, whereas `/` uses Neovim patterns.

**Projects picker.** After `<Space>P`, switch to Normal with Escape. Use `f` or Enter to find files, `b` to browse in NvimTree, `s` to search, `r` for recent files, `w` to change directory, `d` to remove a history entry. In Insert use Ctrl plus the same letter. I mapped the browse action to open the selected project in NvimTree.

### Build a list of places to visit

Search for `TODO` with `<Space>sg`. In the picker press Tab on two matches then `<M-q>` to send only those to quickfix. `<C-q>` sends everything. Press Enter on a result, then move through the list. Quickfix is shared across windows. A location list belongs to a particular window, so diagnostics sent with `<Space>lq` have their own list.

| Quickfix | Location list | Purpose |
|---|---|---|
| `:copen` `:cclose` | `:lopen` `:lclose` | Open or close a list. I also mapped `q` to close the list window. |
| `:cnext` `:cprev` | `:lnext` `:lprev` | Visit the next or previous result. Modern shortcuts include `]q` `[q` and `]l` `[l`. |
| `:cfirst` `:clast` | `:lfirst` `:llast` | First or last entry. |
| `:colder` `:cnewer` | `:lolder` `:lnewer` | Recover the preceding or following list of results. |

Native alternative in a small project with Python files at its root and below it is `:vimgrep /TODO/gj **/*.py` followed by `:copen`. The j flag keeps you in place. Use `:make` only when you trust the project's build command. Its parsed errors can populate quickfix.


## 09. Explore, complete and understand code

### File tree and outline

Open NvimTree with `<Space>e`. Press `j` and `k` to move, `l` to expand or edit and `h` to collapse. Try Tab to preview a file without leaving the tree. The tree follows the focused file and can change its root. Git and diagnostic icons apply to entries and directories.

**Inside NvimTree only.** I mapped `l`, Enter and `o` to open a node, `h` to close one and `v` to open a vertical split. The other keys come from the version of NvimTree in my lockfile. **File operations affect disk.** In particular, tree `d` can delete a file. Editor undo won't bring it back.

| Keys | Action |
| ----------------------------------- | -------------------------------------------------------------------- |
| `l`, `<CR>`, `o`, double left-click | Open file/directory |
| `h` | Close node (custom) |
| `v`, `<C-v>` | Open vertical split |
| `<C-x>`, `<C-t>` | Open horizontal split / tab |
| `<C-e>` | Replace tree buffer with file |
| `O` | Open without window picker |
| `<C-]>`, double right-click | Change root to node |
| `<`, `>` | Previous/next sibling |
| `P` | Parent node |
| `<BS>` | Close current or parent directory |
| `<Tab>` | Preview file, keeping tree focus |
| `K`, `J` | First/last sibling |
| `I`, `H`, `U` | Toggle Git-ignored / dotfile / custom-filter visibility |
| `R` | Reload tree |
| `a` | Create file, trailing `/` creates directory |
| `d`, `D` | Delete / trash node (mutating, trash needs configured external tool) |
| `r`, `<C-r>` | Rename / rename with filename omitted from input |
| `x`, `c`, `p` | Cut / copy node / paste |
| `y`, `Y`, `gy` | Copy name / relative path / absolute path |
| `]e`, `[e` | Next/previous diagnostic node |
| `]c`, `[c` | Next/previous Git-changed node |
| `-` | Change root to parent |
| `s` | Open with system application |
| `f`, `F` | Start / clear live filter |
| `q` | Close tree |
| `W`, `E` | Collapse / expand all (large trees can be slow) |
| `S` | Search node by path |
| `.` | Enter command line for node |
| `<C-k>` | File information popup (overrides window focus key) |
| `g?` | Tree help |
| `m`, `bmv` | Toggle bookmark / move bookmarked nodes |

**Aerial** lists symbols such as classes, functions and headings from an available backend. It tracks the last eligible visible source in this tab, ignoring floating, special and diff windows. It shares a left column with the tree above it. Enlarge the terminal if it refuses to open. I keep outline expansion separate from code folding.

| Mode | Keys | Action |
| ---- | ------------------------ | -------------------------------------- |
| n | `<Space>ot` | Toggle outline, returning to source |
| n | `<Space>of` | Open or focus outline |
| n | `<Space>on`, `<Space>op` | Next/previous outline symbol in source |
| n | `<Space>Ut` | Toggle source undo tree |
| n | `<Space>Uf` | Open or focus source undo tree |

**Inside Aerial only.** Press Enter to jump or p to preview. Ctrl+j and Ctrl+k retain window focus behavior. H and L now control expansion.

| Keys | Action |
| ------------------------- | ------------------------------------------------------------------------------------- |
| `<CR>`, double left-click | Jump to selected symbol |
| `<C-v>`, `<C-s>` | Jump in vertical / horizontal split |
| `p` | Scroll source to selected symbol |
| `{`, `}` | Previous / next symbol |
| `[[`, `]]` | Previous / next higher-level symbol |
| `q` | Close outline |
| `?`, `g?` | Show outline help |
| `o`, `za` | Toggle node expansion |
| `O`, `zA` | Toggle node expansion recursively |
| `l`, `zo` | Expand node |
| `L`, `zO` | Expand node recursively |
| `h`, `zc` | Collapse node |
| `H`, `zC` | Collapse node recursively |
| `zr`, `zm` | Increase / decrease outline expansion level |
| `zR`, `zM` | Expand / collapse all nodes |
| `zx`, `zX` | Source-fold synchronization, inactive unless the source uses Aerial's fold expression |

### Finish a line without losing control of the menu

Native Insert completion includes `<C-n>` and `<C-p>` for keywords, `<C-x><C-f>` for paths, `<C-x><C-l>` for lines and `<C-x><C-o>` for an available omnifunc. Try them in `nvim --clean`. I use **nvim-cmp** to combine suggestions from language servers, snippets, Neovim Lua, open text and file paths. LuaSnip expands templates from friendly-snippets. lspkind adds symbols. Ghost text for ordinary completion is disabled.

**Practice.** Type `sample_velocity` on one line, start another and type `sample_`. Request completion, choose an entry with Ctrl+j, then press Enter. Pressing Enter with nothing explicitly selected can simply insert a newline. If a snippet inserts editable fields, use Tab to advance and Shift+Tab to return after the completion menu closes.

| Mode | Keys | Action |
| ---- | ---------------- | ----------------------------------------------------------------------------------- |
| i | `<C-j>`, `<C-k>` | Next/previous completion item (override Insert cursor movement when handled by cmp) |
| i | `<C-b>`, `<C-f>` | Scroll completion docs up/down by 1 |
| i | `<C-Space>` | Request completion |
| i | `<C-e>` | Abort completion |
| i | `<CR>` | Confirm an explicitly selected item (`select = false`) |
| i, s | `<Tab>` | Next completion item, otherwise expand/jump snippet, otherwise fallback |
| i, s | `<S-Tab>` | Previous completion item, otherwise jump snippet backward, otherwise fallback |
| i | `<M-e>` | Autopairs fast wrap, choose displayed target, `$` is end key |

Ctrl+y is disabled as a cmp acceptance key. Insert Ctrl+j and Ctrl+k can be intercepted by cmp. Autopairs closes delimiters as you type. Try inserting an opening parenthesis in front of existing text and pressing `<M-e>` to choose a wrap endpoint. The cmp confirmation hook skips TeX. The tag plugin can close or update matching markup tags.

### Comment and inspect structure

Native Neovim includes `gcc` and `gc` commenting. Comment.nvim adds block and placement actions, using Treesitter context when possible. Try `gcip` for a paragraph or select lines and press `gc`. Block comments depend on filetype support.

| Mode | Keys | Default Action |
| ---- | -------------------------- | ----------------------------------------- |
| n | `gcc`, `gbc` | Toggle line/block comment on current line |
| n | `gc{motion}`, `gb{motion}` | Toggle line/block comments over motion |
| x | `gc`, `gb` | Toggle line/block comments over selection |
| n | `gco`, `gcO`, `gcA` | Add comment below/above/at end of line |

Vim-illuminate highlights related occurrences. Its guarded defaults are Normal `<A-n>` and `<A-p>` for next and previous reference, plus Visual or operator-pending `<A-i>` for the reference object. Availability can depend on other bindings.

The parser list covers Python, LaTeX, Rust, Java, Lua, Bash, Markdown and inline Markdown, JSON, HTML, CSS, JavaScript, TypeScript and TSX. I skip Treesitter highlighting for CSS and keep native indentation for Python and CSS. Other parsers can use indent queries. Try `:Inspect` under a token or `:InspectTree` for syntax. In a supported Neovim 0.12+ Visual selection, `an` selects a parent node and `in` descends. `]n` and `[n` select adjacent nodes where supported. Filetypes such as TeX can override these.

### Ask a language server

A language server runs separately and understands names, types and project structure. **LSP** is how Neovim talks to it. Look at `:set filetype?`, `:LspInfo` and `:Mason` if a feature seems absent. A spelling server alone won't supply a Python definition.

**Attached buffer only, Normal mode.** In plain Neovim `gd` and `gD` perform text-based declaration searches, `K` looks up a keyword and `gI` inserts at column one. When a language server attaches, my mappings give those keys the actions below.

| Mode | Keys | Action |
| ---- | ----- | ------------------------------------------------------------------------------------- |
| n | `gD` | Declaration |
| n | `gd` | Definition |
| n | `K` | Hover (can supersede VimTeX package help) |
| n | `gI` | Implementation |
| n | `grr` | References, matches the native `gr...` family without an ambiguous exact `gr` mapping |
| n | `gl` | Line diagnostic float |

**Config, Normal mode.** The leader actions exist even when the server you need hasn't attached.

| Mode | Keys | Action |
| ---- | ------------------------ | --------------------------------------------------------------- |
| n | `<Space>lf` | Format via `user.formatting` (not Visual range formatting) |
| n | `<Space>lF` | Toggle buffer format-on-save. `:FormatToggle!` toggles globally |
| n | `<Space>la` | Request a code action such as a quick fix or refactor |
| n | `<Space>lr` | LSP rename |
| n | `<Space>lh` | Display parameters for the current function call |
| n | `<Space>ll` | Run a CodeLens action offered by the server, such as a test command |
| n | `<Space>lq` | Put diagnostics in location list |
| n | `<Space>lj`, `<Space>lk` | Next/previous diagnostic with float |
| n | `<Space>ld` | Search diagnostic messages in the current buffer |
| n | `<Space>lw` | Telescope workspace diagnostics |
| n | `<Space>li` | LspInfo |
| n | `<Space>lm` | Mason |
| n | `<Space>ls` | Search symbols such as functions and classes in this file |
| n | `<Space>lS` | Query the server for symbols across the workspace |

Modern native alternatives include `gra` for actions in Normal or Visual mode, `grn` for rename, `grr` for references, `gri` for implementation, `grt` for type definition, `gO` for document symbols, Insert `<C-s>` for signature help and `]d` or `[d` for diagnostic jumps. I leave `gr` available as a prefix for native LSP commands. Be careful with the extra Space in `<Space>gr`. It resets a Git hunk.

### A small Python project

In the practice directory open `:e speed.py`. Enter this example, save, then follow the steps. Pasting as a block from a terminal generally works in Insert mode using your terminal paste shortcut.

```python
def speed(distance: float, seconds: float) -> float:
    return distance / seconds


print(speed(150, 10))
```

1. On the last line move onto `speed`. Read hover with `K` and jump with `gd`. `<C-o>` returns. Use `grr` to check call sites.
2. Press `<Space>lr` and enter `average_speed`. Inspect both the definition and call. For multi-file renames check `:ls` for other changed buffers before writing.
3. Temporarily change `10` to `"ten"`. Leave Insert and check `<Space>ld`. With Pyright attached, inspect the argument type diagnostic with `gl`. `<Space>la` requests available actions. A server may have no fix.
4. Restore the number. Save. Run `:!python3 speed.py` from that directory. Expect `15.0`. Chapter 12 uses the same file in a debugger.

| Language / files | Configured server |
| ----------------------- | --------------------------- |
| Lua | `lua_ls` |
| Python | `pyright`, `ruff` |
| Rust | `rust_analyzer` |
| Java | `jdtls`, started separately |
| JavaScript / TypeScript | `ts_ls`, `eslint` |
| HTML / CSS | `html`, `cssls` |
| JSON | `jsonls` |
| Shell | `bashls` |
| C / C++ | `clangd` |
| Markdown | `marksman` |
| TeX / BibTeX | `texlab` |
| Prose spelling/grammar | `harper_ls` |
| Code / config typos | `typos_lsp` |

Lua knows the `vim` global and runtime/config libraries. Clangd uses UTF-16 offsets. JSON can fetch remote schemas. Pyright provides basic type checks and hover, Ruff supplies lint and actions. Rust Analyzer checks with Clippy and all Cargo features. Java needs a recognized project and its separate filetype startup.

### Formatting and spelling

**Formatting.** `<Space>lf` formats the full eligible buffer. `<Space>lF` or `:FormatToggle` toggles save formatting for this buffer. `:FormatToggle!` toggles it globally. Either disable flag blocks save formatting. Manual formatting still works. Check flags with `:lua print(vim.g.disable_autoformat, vim.b.disable_autoformat)`. Only a true flag disables.

| Filetype | External formatter policy |
| ------------------------------------------- | -------------------------------- |
| Python | Ruff format, then optional Black |
| JavaScript / TypeScript / React variants | prettierd, then Prettier |
| Rust | rustfmt |
| TeX / plain TeX / BibTeX | latexindent |
| Lua | StyLua |
| Shell | shfmt |
| JSON / JSONC / HTML / CSS / Markdown / YAML | Prettier |
| C / C++ | clang-format |

Conform uses the **first available** external tool, with a two-second synchronous timeout. If none is available, one capable LSP handles formatting. Preferred clients are Ruff for Python, rust-analyzer for Rust, jdtls for Java and texlab for tex or bib. Otherwise the lowest client ID wins. `:ConformInfo` shows paths and availability. Large buffers over 1 MiB, special buffers, readonly or unmodifiable text and names ending in lowercase `.ipynb` are excluded. A write can still succeed after a formatting error.

**Three spelling systems.** Native spell checking turns on for Markdown and Git commits. Use `:setlocal spell` anywhere, `]s` or `[s` to visit problems, `z=` for suggestions, `zg` to accept a word, `zw` to mark it wrong, `zug` to undo a good-word entry and `:setlocal nospell` to turn it off. WhichKey can display up to 20 suggestions.

| Server | Configured filetypes |
| ------ | -------------------- |
| Harper (9) | `markdown`, `text`, `tex`, `plaintex`, `html`, `asciidoc`, `typst`, `quarto`, `gitcommit` |
| Typos (24) | `python`, `lua`, `rust`, `java`, `c`, `cpp`, `javascript`, `javascriptreact`, `typescript`, `typescriptreact`, `sh`, `bash`, `zsh`, `go`, `ruby`, `cs`, `php`, `kotlin`, `css`, `bib`, `json`, `jsonc`, `yaml`, `toml` |

Harper checks American English prose. Typos checks known misspellings in tokens, including identifiers. Both produce local underlined hints without signs, virtual text or Insert updates. Ordinary diagnostics retain signs and underlines. Use `gl` and `<Space>la` for explicit fixes. A Typos edit can leave references behind. Use semantic rename for code. On initial attachment both checkers skip unnamed, special, URI, notebook and over-1-MiB buffers.

For shared vocabulary use `.harper-dictionary.txt` at the workspace root or a Harper dictionary action. For code use a project `.typos.toml` with accepted words or identifiers. Restart the server after changing its settings. Turning off native spell leaves server hints in place.

## 10. Work in the terminal

### Run one command or keep a shell

For a quick check run `:!pwd` or `:!git status --short`. To work interactively run `:terminal` in a new split or use the shortcuts below. A terminal buffer contains a running process. **Leaving input mode** lets you scroll and copy. **Hiding the window** keeps a shell available. **Exiting the shell** ends its process.

| Mode | Keys | Action |
| ------- | ---------------------------------- | ----------------------------------------------------------------------------------------- |
| n | `<Space>tf` | Floating terminal |
| n | `<Space>th` | Horizontal terminal, size 10 |
| n | `<Space>tv` | Vertical terminal, size 80 |
| n | `<Space>tn` | Node terminal |
| n | `<Space>tu` | ncdu terminal |
| n | `<Space>tt` | htop terminal |
| n | `<Space>tp` | `python` terminal (PATH executable, not provider) |
| n, i, t | `<C-\>` | ToggleTerm open/close mapping (plugin-installed, terminal mapping enabled by its default) |
| t | `<Esc>`, `jk` | Leave Terminal mode in ToggleTerm buffers |
| t | `<C-h>`, `<C-j>`, `<C-k>`, `<C-l>` | Leave Terminal mode and focus adjacent window in ToggleTerm buffers |

**Native terminal.** Type `<C-\><C-n>` to get Terminal-Normal mode, use familiar motions and yanks, then `i` to send input again. ToggleTerm maps Escape and jk in matching terminal buffers. In some setups the plugin's Ctrl+backslash mapping can intercept the first native chord. Inside ToggleTerm, try Escape first.

**Practice.** Press `<Space>th` and run `pwd`. Compare it with the editor's `:pwd`, especially if you switched projects. Run `python3 speed.py` from the file's folder. Press Escape, move up to the output and press `yy` to copy. Return to the source with `<C-k>`. Switch back and press `i` to type again. End a shell with `exit`. A REPL is an interactive language prompt, so Python uses `exit()`.

Named tools need the corresponding executable on PATH. `<Space>tp` starts literal `python`, which can differ from `python3` or a project's interpreter. For Lazygit use `<Space>gg`. A terminal application, Kitty or Hyprland can intercept Alt, Ctrl or function keys first.

## 11. Review changes with Git

### Inspect before staging

A **hunk** is a nearby group of changed lines. The working tree contains your files. The index holds what the next commit will include. HEAD normally names the checked-out commit. Saving updates disk, staging updates the index, and committing records a snapshot.

1. In a tracked, saved file press `<Space>gj` and `<Space>gp`. Look for the changed lines beside the gutter signs.
2. Open `<Space>gF` to compare this file against HEAD. Use `<Space>gQ` when loaded to return.
3. Only if the hunk belongs in your next commit, press `<Space>gs`. Verify with `:!git diff --cached`. The unstaged comparison is `:!git diff`. Use `<Space>gu` to undo the most recent hunk staging action when available.

> **Destructive actions.** `<Space>gr` discards unstaged hunk edits. `<Space>gR` acts across the buffer. Neither is an unstage shortcut. Protect unrelated changes before any reset. Gitsigns skips notebook buffers, yet global Git mappings remain present.

| Keys | Action |
| ------------------------ | ------------------------------------------------------- |
| `<Space>gg` | Toggle Lazygit terminal (needs `lazygit`) |
| `<Space>go` | Telescope Git status |
| `<Space>gb` | Telescope Git branches |
| `<Space>gc` | Telescope Git commits |
| `<Space>gd` | Gitsigns diff against HEAD |
| `<Space>gj`, `<Space>gk` | Next/previous hunk |
| `<Space>gl` | Blame current line |
| `<Space>gp` | Preview hunk |
| `<Space>gr` | **Reset current hunk**, discarding its unstaged changes |
| `<Space>gR` | **Reset buffer**, discarding unstaged buffer changes |
| `<Space>gs` | Stage current hunk |
| `<Space>gu` | Undo the most recent hunk staging action |

**Gitsigns** uses signs by default, tries untracked files and has a 40,000-line limit. Optional commands include `:Gitsigns toggle_current_line_blame`, `:Gitsigns toggle_word_diff`, `:Gitsigns toggle_linehl`, `:Gitsigns toggle_numhl` and `:Gitsigns toggle_signs`. My hunk shortcuts work in Normal mode only. For ordinary native diff windows, `]c` and `[c` navigate differences. `:diffoff!` stops diff mode in the tab. Don't use it to close a Diffview review.

### Diffview for review and history

| Keys | Action |
| ----------- | -------------------------------------------------------------- |
| `<Space>gD` | Review project against HEAD, including staged/unstaged changes |
| `<Space>gF` | Review current source file against HEAD |
| `<Space>gh` | Review current source file history |
| `<Space>gH` | Review project history |
| `<Space>gQ` | Close Diffview review |

Diffview opens a separate tab with its own panel. Use `<Space>gT` there in place of `<Space>e`. The file command targets the remembered visible source. Project review includes staged and unstaged changes compared with HEAD. If `<Space>gQ` asks you to wait, let the revision finish loading, then retry. Raw tab closing bypasses that check.

**Review-local Normal keys.** I replaced the Diffview defaults with a smaller set for navigation and review. I left staging and merge actions out of this panel. You can still edit working files.

| Context | Keys | Action |
| -------------------- | ------------------------ | ---------------------------------------- |
| View, files, history | `<Tab>`, `<S-Tab>` | Open next/previous diff entry |
| View, files, history | `gf`, `<C-w>gf` | Open file in editor tab / new tab |
| View, files, history | `<Space>gE`, `<Space>gT` | Focus / toggle review file/history panel |
| View, files, history | `g<C-x>` | Cycle diff layout |
| View, files, history | `g?` | Context-specific help |
| Files, history | `j`, `k` | Next/previous entry |
| Files, history | `<CR>`, `o` | Open selected diff |
| Files, history | `za` | Toggle directory / commit fold |
| Files | `R` | Refresh review files |
| History | `y` | Copy commit hash |
| History | `L` | Show commit details |
| History | `g!` | Open history options |
| Options | `<Tab>` | Change history option |
| Options | `q`, `g?` | Close options / show options help |
| Help | `q`, `<Esc>` | Close help |

### Git picker overrides

**Check the picker title before pressing Enter or Ctrl+d.** For history browsing start with `<Space>gh` or `<Space>gH`. Enter in the branches or commits picker can check out a revision. The commit picker can also reset a branch. Ctrl+d in branches can request forced deletion. The following defaults apply in both picker modes.

| Picker | Keys | Action |
| ----------------------------------- | ------------------------- | --------------------------------------------------------------------------------------- |
| `git_status` (`<Space>go`) | `<Tab>` | Toggle file staging, rather than multi-select |
| `git_branches` (`<Space>gb` / `<Space>sb`) | `<CR>` | Checkout selected branch |
| `git_branches` | `<C-t>` | Track selected branch (not open tab) |
| `git_branches` | `<C-r>` | Rebase onto selected branch |
| `git_branches` | `<C-a>` | Create branch |
| `git_branches` | `<C-s>` | Switch branch action |
| `git_branches` | `<C-d>` | Force-delete selected branch (`git branch -D`, confirmation prompt, not preview scroll) |
| `git_branches` | `<C-y>` | Merge selected branch |
| `git_commits` (`<Space>gc`) | `<CR>` | Checkout selected commit, potentially detached HEAD |
| `git_commits` | `<C-r>m` | Reset current branch to commit, **mixed** |
| `git_commits` | `<C-r>s` | Reset current branch to commit, **soft** |
| `git_commits` | `<C-r>h` | Reset current branch to commit, **hard**, potentially losing changes |
| `git_bcommits` (command only) | `<CR>` | Checkout selected commit's current file |
| `git_bcommits` | `<C-x>`, `<C-v>`, `<C-t>` | Open selected revision in horizontal/vertical/tab diff |
| `git_stash` (command only) | `<CR>` | Apply selected stash |

## 12. Debug a program

**DAP** is the interface between Neovim and a debugger. A breakpoint pauses just before a line runs. Step **over** to run a line without following a call, **into** to inspect a called function, and **out** to finish the current function and return.

### First Python breakpoint

Use chapter 9's saved example. Install Mason `debugpy` and make sure your project's Python runs the file outside the editor first.

1. On the return line press `<Space>db`. Press `<Space>dd` and choose a current-file Python launch if prompted.
2. When paused, look in Scopes for `distance = 150` and `seconds = 10`. Stacks shows how execution arrived there. Watches tracks expressions. Use `<Space>de` for the debug REPL and inspect `distance / seconds`. Expressions can have side effects.
3. Step out with `<Space>do` or continue with `<Space>dd`. The UI normally opens at launch or attach and closes at termination. Toggle it with `<Space>du`. Remove the breakpoint with `<Space>db` on the same line.

| Keys | Action |
| ------------------------------------- | --------------------------------- |
| `<Space>dd` | Start/continue debugging |
| `<Space>dc` | Clear breakpoints |
| `<Space>db` | Toggle breakpoint |
| `<Space>dB` | Prompt for conditional breakpoint |
| `<Space>dx` | Disconnect |
| `<Space>dt` | Terminate |
| `<Space>di`, `<Space>do`, `<Space>dp` | Step into / out / over |
| `<Space>dl` | Run last configuration |
| `<Space>dr` | Restart debug session |
| `<Space>de` | Toggle debug REPL |
| `<Space>du` | Toggle debug UI |

### Panels and language-specific actions

Inside DAP UI the left column holds scopes, breakpoints, stacks and watches. The bottom holds REPL and console. The action a variable supports depends on its type and debugger.

| Keys | Action |
| ------------------------- | ---------------------------- |
| `<CR>`, double left-click | Expand |
| `o` | Open |
| `d` | Remove |
| `e` | Edit |
| `r` | REPL action |
| `t` | Toggle |
| `q`, `<Esc>` | Close DAP UI floating window |

| Context | Keys | Action |
| --------------------------- | ----------- | ------------------------------------------------- |
| Rust (`user.dap-rust`) | `<Space>Rb` | Cargo build, select executable, debug binary |
| Rust | `<Space>Rt` | Cargo test --no-run, select artifact, debug tests |
| Attached Java (`user.java`) | `<Space>jo` | Organize imports |
| Attached Java | `<Space>jt` | Debug nearest test method |
| Attached Java | `<Space>jT` | Debug test class |

**Python.** The debug adapter runs in Mason's virtual environment. Pyright and the debug target look for the active virtualenv or Conda environment, project `.venv`, project `venv`, `~/anaconda3`, then `python3` or `python`. Inspect with `:lua print(require("user.python").project_python())`. The notebook provider is separate. I use the general debug shortcuts for Python.

**Rust.** Install Cargo, Clippy, rustfmt and Mason codelldb. From a Rust file use `<Space>Rb` for a Cargo binary or `<Space>Rt` for a test executable built with `--no-run`. The nearest Cargo.toml determines the working directory, falling back to cwd. Pick an artifact if several exist. Fix build errors first.

**Java.** Install a full JDK 21+ compatible with your jdtls, Python 3 for the launcher and Mason jdtls, java-debug-adapter and java-test. Check `java -version`, `javac -version` and `JAVA_HOME` in the launching shell. Open a recognized project with a wrapper, Gradle settings, Git or build file. The ftplugin creates a per-root jdtls workspace. A loose Java file may never attach. Debug and test bundles enable main-class discovery, automatic hot code replacement and test actions.


## 13. Write LaTeX and Markdown

### Build a small LaTeX document

VimTeX controls compilation and PDF viewing. Texlab provides language services and ChkTeX checks on edit, open and save. Conform uses latexindent. Install a TeX distribution with latexmk, Zathura, ChkTeX, latexindent and its Perl dependencies, plus texcount for counts. Mason alone won't provide this complete toolchain.

Use `:e wave.tex` in your practice folder. Enter the text, save, then reopen if the new file wasn't detected as `tex`. Try `:set filetype?`.

```tex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\section{A standing wave}
The amplitude is $A$.
\begin{equation}
  u(x,t) = A \sin(kx) \cos(\omega t).
\end{equation}
\end{document}
```

1. Save with `<Space>w`. Start latexmk with `<Space>xc`. Check `<Space>xt` and view the PDF with `<Space>xv`. I configured latexmk for PDF output, SyncTeX, nonstop processing and file-line error messages.
2. Put the cursor inside the section title and use `ci{Modes<Esc>`. Save to trigger an active continuous build. Texlab itself doesn't build on save.
3. If the PDF is stale, check `<Space>xe` and `<Space>vo`. Fix the first meaningful error and save. I keep the quickfix window closed until you ask for it. Try `<Space>vt` to navigate headings and `<Space>xs` to stop compilation.

**Custom mappings.** These are Normal-mode filetype bindings on tex, plaintex and bib. A key can exist without its command being supported in that buffer. In particular `<Space>xf` calls a range command without an explicit range, normally the current line. For a passage use **Visual `<Space>vL`**. Cleaning can remove build products, especially a full clean.

| Keys | Command / Action |
| ----------- | ------------------------------------------------------------------- |
| `<Space>xc` | Start or toggle continuous compilation (`:VimtexCompile`) |
| `<Space>xf` | VimtexCompileSelected on the current line (Normal only) |
| `<Space>xv` | View the generated PDF (`:VimtexView`) |
| `<Space>xs` | Stop this compiler (`:VimtexStop`) |
| `<Space>xx` | Remove intermediate build files (`:VimtexClean`) |
| `<Space>xe` | Inspect compilation errors (`:VimtexErrors`) |
| `<Space>xz` | Show actions for the current context (`:VimtexContextMenu`) |
| `<Space>xl` | Count characters (`:VimtexCountLetters`) |
| `<Space>xw` | Count words (`:VimtexCountWords`) |
| `<Space>xt` | Check compiler status (`:VimtexStatus`) |
| `<Space>xa` | Stop all VimTeX compilers (`:VimtexStopAll`) |

**VimTeX defaults.** I moved the VimTeX prefix to `<Space>v` so `<Space>l` stays available for language tools. Default mappings can be suppressed by existing bindings. In Normal mode `<Space>vL` takes a motion or object. In Visual it uses the selected lines. `K` can become LSP hover.

| Keys | Default Action |
| ------------------------------------- | ------------------------------------------------- |
| `<Space>vi`, `<Space>vI` | Information / full information |
| `<Space>vt`, `<Space>vT` | Open / toggle table of contents |
| `<Space>vq` | Log |
| `<Space>vv`, `<Space>vr` | View / reverse search |
| `<Space>vl`, `<Space>vL`, `<Space>vS` | Compile / compile selection / single-shot compile |
| `<Space>vk`, `<Space>vK` | Stop / stop all |
| `<Space>ve`, `<Space>vo` | Errors / compiler output |
| `<Space>vg`, `<Space>vG` | Status / all compiler statuses |
| `<Space>vc`, `<Space>vC` | Clean / full clean |
| `<Space>vm` | Insert mapping list |
| `<Space>vx`, `<Space>vX` | Reload VimTeX / reload state |
| `<Space>vs` | Toggle main document |
| `<Space>va` | Context menu |

### Faster mathematical editing

Try `vi$` in inline math to inspect its contents or `ci$` to rewrite inside the delimiters. Try `vie` inside an environment, `cse` to rename its surrounding environment and `tss` to toggle a supported star. Preview the object before deleting it.

| Mode | Keys | Action |
| ------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| n | `ds$`, `cs$`, `ts$` | Delete / change / toggle math environment |
| n | `dse`, `cse`, `tse`, `tss` | Delete / change / toggle environment / toggle star |
| n, x | `<F6>` | Surround with environment |
| n | `dsc`, `csc`, `tsc`, `tsb` | Delete / change command / toggle star / command break |
| n, x | `tsf` | Toggle fraction form |
| i, n, x | `<F7>` | Create command |
| n | `dsd`, `csd`, `<F8>` | Delete/change delimiters / add delimiter modifiers |
| n, x | `tsd`, `tsD` | Cycle delimiter modifiers forward/backward |
| i | `]]` | Close delimiter |
| n, x, o | `%` | Matching TeX pair |
| n, x, o | `]]`, `][`, `[]`, `[[` | Section boundaries |
| n, x, o | `]m`, `]M`, `[m`, `[M` | Environment boundaries |
| n, x, o | `]n`, `]N`, `[n`, `[N` | Math boundaries |
| n, x, o | `]r`, `]R`, `[r`, `[R` | Beamer frame boundaries |
| n, x, o | `]/`, `]*`, `[/`, `[*` | Comment-block boundaries |
| x, o | `id/ad`, `i$/a$`, `iP/aP`, `im/am`, `ie/ae`, `ic/ac` | Delimiter / math / section / item / environment / command objects |
| VimTeX TOC | `q`, `<Esc>`, `<CR>`, Space, double-click | Close / activate-close / activate |
| VimTeX TOC | `gg`, `h`, `f/F`, `s`, `t`, `r`, `-/+`, `C/L/T/I` | First / help / filter-clear / numbers / TODO sorting / refresh / depth / layers |
| VimTeX auxiliary windows | `q`, `<Esc>` | Close (exact auxiliary-window availability varies) |

In math Insert mode, backtick-prefixed shorthands enter Greek letters and symbols. `<Space>vm` in Normal mode lists them. The wrappers `#/`, `#b`, `#f`, `#c`, `#-` and `#B` followed by a character produce slashed, bold, fraktur, calligraphic, overlined and blackboard-bold forms. `##` inserts a literal hash. See `:help vimtex-imaps` and `:help vimtex-default-mappings`.

I leave `-shell-escape` off by default. My config adds it only when you launch Neovim with `NVIM_TEX_SHELL_ESCAPE=1`. That permits external command execution. Leave it off unless a trusted document requires it. Build only projects you trust.

### Preview Markdown

In `:e notes.md` type a heading and a short list. Save and try **Space then the vertical bar** (`:Glow`) for a terminal preview. Install the Glow executable first. Use q or Escape to close it. For a live browser preview use the following Normal mappings in Markdown buffers only.

| Mode | Keys | Command / Action |
| ---- | ----------- | --------------------------------------------------- |
| n | `<Space>Mp` | `MarkdownPreviewToggle` starts or stops browser preview |
| n | `<Space>Ms` | `MarkdownPreviewStop` stops browser preview |

Use `:MarkdownPreview` to start explicitly. The server echoes a local URL in `:messages`. A graphical session, browser and URL opener such as `xdg-open` are needed for automatic launch. Hiding the Markdown buffer can close the preview. If the backend is missing run `:Lazy build markdown-preview.nvim`, wait and restart. The npm fallback runs `npm install` in the plugin's `app` directory only. If a formatter changes intentional Markdown spacing, toggle `<Space>lF` before saving.

## 14. Edit notebooks and run cells

### Keep three Python roles separate

The **provider** hosts the Neovim plugin. The **kernel** runs code and needs your science packages. The **project interpreter** supports Python development and debugging. You can register a separate kernel from a project's virtual environment without changing the provider.

For a standard Unix-style installation with Python 3.10+ and venv support, run these in a shell with the same app name as Neovim. Use an unused kernel name if this one exists.

```sh
app="${NVIM_APPNAME:-nvim}"
provider="${XDG_DATA_HOME:-$HOME/.local/share}/$app/python-provider"
python3 -m venv "$provider"
"$provider/bin/python" -m pip install pynvim jupyter_client jupytext nbformat ipykernel
"$provider/bin/python" -m ipykernel install --user \
  --name nvim-provider --display-name "Python (Neovim provider)"
```

For a custom `NVIM_PYTHON_HOST` use an absolute Python executable with `jupytext` beside it. Check `:lua print(require("user.python").host, require("user.python").jupytext)`. Once Molten and dependencies exist, run `:UpdateRemotePlugins` and restart. Repeat after moving the plugin or provider. Check `:checkhealth provider` and `:checkhealth molten` where supported.

### Execute a safe two-line example

Open `:e cells.py` and enter the two lines below. Run `:NotebookEnable` for this script. In an existing `.ipynb` the mappings attach automatically. Neither step starts a kernel. Execute only trusted code.

```python
energies = [1, 4, 9]
print(sum(energies))
```

1. Press `<Space>mi` and choose your registered kernel. Wait for initialization.
2. Type `ggVj` to select both lines. Press `<Space>mv`. The mapping reselects the lines. Press Escape before starting another Normal command.
3. Look for `14`. On the evaluated region press `<Space>mo` once to show output and again to enter if needed. Close with q or Escape inside output. `<Space>mq` hides it from source.
4. Change 9 to 16, then reevaluate the region with `<Space>mc` if it still exists, or select both lines again and evaluate. Expect `21`. A kernel keeps state, so running only the print line after editing the assignment may still show 14.

| Mode | Keys | Command / Action |
| ---- | ------------------- | ---------------------------------------------------------------------------------- |
| n | `<Space>mi` | Choose and start a kernel with `MoltenInit` |
| n | `<Space>me{motion}` | Use `MoltenEvaluateOperator` on the following motion |
| n | `<Space>ml` | Evaluate the current line (`:MoltenEvaluateLine`) |
| n | `<Space>mc` | `MoltenReevaluateCell` reruns the active evaluated region |
| n | `<Space>mo` | Show or enter output via `noautocmd MoltenEnterOutput` |
| n | `<Space>mq` | Hide output with `MoltenHideOutput` |
| n | `<Space>md` | `MoltenDelete` removes an evaluated cell and keeps the source text |
| n | `<Space>mx` | Interrupt kernel execution (`:MoltenInterrupt`) |
| x | `<Space>mv` | MoltenEvaluateVisual, clears Ex range and reselects with `gv` |

For a motion example use `<Space>meip` on a paragraph of trusted Python. Molten tracks evaluated ranges independently of `# %%` markers. Output is text-only, with virtual text. HTML, images and automatic output windows are off. Hiding output leaves the kernel running. Use `:MoltenDeinit` to end the integration for the current kernel as supported by your installed version.

### Preserve the original notebook

Jupytext displays notebook JSON as Python percent cells. If you see raw JSON, stop before editing and repair the provider. Work on a copy first. Saving synchronously updates notebook text, and existing paired files can sync asynchronously. Wait and check for external changes before writing again. Avoid simultaneous editors.

Retained output and metadata depend on matching cells and may be stale. **Saving does not export live results.** Use `:MoltenImportOutput` or `:MoltenExportOutput` deliberately after checking paths and overwrite behavior. Inspect a notebook-aware diff. I exclude notebooks from automatic formatting, spelling checks, Gitsigns and working-tree reviews because you edit Python while Git sees JSON. Diffview can still show the JSON in a historical comparison. Paired `.py` files are ordinary source and can still format.

## 15. Optional local AI and other integrations

### Start with an explanation

I keep AI features off until you request them. To use them, install curl and run Ollama at `http://127.0.0.1:11434`. Check `ollama list`. To download the default model, use `ollama pull qwen2.5-coder:3b`. The accepted exact tags are `qwen2.5-coder:3b` (default), `qwen2.5-coder:7b`, `qwen2.5-coder:3b-8k` and `qwen2.5-coder:7b-16k`. Only locally installed, approved entries without remote metadata qualify. Switching models cancels prior work and lasts for this session.

In a named, non-sensitive copy of `speed.py` select the function with `Vj` and press `<Space>Ae`. Review the explanation and close its scratch window with `q`. Try `<Space>Ar` for hints. Use `gl` to inspect them. A review is a suggestion, so check the program and tests yourself.

| Mode | Keys | Action |
| ---- | ---------------- | ----------------------------------------------------------------------------- |
| n, x | `<Space>Ac` | Open CodeCompanion with explicit context **unsent**. Submit deliberately. |
| n, x | `<Space>Ae` | Explain code/existing diagnostics in a scratch response |
| n, x | `<Space>Af` | Preview proposed correction in scratch diffs, source unchanged until accept |
| n, x | `<Space>Ar` | Review scope, publish unverified `Ollama Review` HINTs |
| n | `<Space>Ab` | Review eligible whole buffer within context budget |
| n | `<Space>Ad` | Cancel requests and clear current-buffer AI hints, preserving LSP diagnostics |
| n | `<Space>Ax` | Cancel pending AI work without clearing existing hints |
| n | `<Space>Am` | Explicit installed-local-model picker (`:AIModel`) |
| i | `<M-y>` | **Manual** inline request / next suggestion (Alt-y) |
| i | `<M-]>`, `<M-[>` | Next/previous suggestion, request if none is visible |
| i | `<M-CR>` | Accept full visible inline suggestion |
| i | `<M-l>` | Accept a line of the inline suggestion |
| i | `<M-x>` | Dismiss/cancel inline completion |

| Command | Action |
| ---------------------- | --------------------------------------------------------------------------------------- |
| `:AIModel [exact-tag]` | Pick or explicitly choose an installed allowlisted non-cloud-marked tag |
| `:AIContext file` | Snapshot a small project-relative context file at attachment time for later review/chat |
| `:AIContext!` | Clear context attachments |
| `:AIToggle` | Toggle current-buffer `vim.b.disable_local_ai`, cancel requests, clear its hints |

**Scope.** Normal actions use an enclosing Treesitter function or method when available, falling back to the cursor and up to 20 lines on each side. Visual actions send **entire touched lines**, including block selections. The rendered context can include diagnostics, up to 15 preceding header lines within 2,000 bytes and snapshots of attached project files. It refuses requests over 12,000 rendered bytes.

Eligible buffers must be named, ordinary, editable and at most 128 KiB. Up to three regular files under the same project root may be attached, at most 4,000 bytes each. Loaded unsaved text may be included. Clear and reattach to refresh snapshots. Notebook, key, private, generated and dependency paths are filtered by heuristics. **Inspect content for secrets yourself.** A loopback endpoint cannot guarantee the behavior of the server. Minuet can leave local temporary payloads.

### Correction and chat keys

`<Space>Af` opens a scratch comparison. In either pane use these Normal keys.

| Keys | Action |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `gda` | Accept only if the original source snapshot/changedtick still matches, replace full scoped lines, call `user.formatting`, **do not save** |
| `gdr`, `q` | Reject and close the preview without changing source |
| `?` | Open proposal explanation |

Accepting can format the **whole source buffer**, including lines outside the proposal. Review diffs, save deliberately and run tests. Editing, writing or deleting the source clears separate Ollama Review hints. Existing compiler diagnostics remain separate.

**CodeCompanion chat.** Enter with `<Space>Ac`. Inspect the unsent context, type your question, then submit. I kept the following chat bindings from CodeCompanion v19.27.0. Raw plugin request commands are blocked. Sessions, automatic tools, slash commands, background work and autosave are disabled.

| In chat | Keys | Action |
|---|---|---|
| Normal | `<CR>` | Send the current message. |
| Normal or Insert | `<C-s>` `<C-c>` | Send or close chat. |
| Normal | `q` `gr` `gx` | Stop request, regenerate, clear all messages. |
| Normal | `gc` `gy` `gf` | Insert code block, yank last block, fold code blocks. |
| Normal | `}` `{` `]]` `[[` | Next or previous chat, next or previous header. |

Chat returns a full response. Review and Minuet use a 4,096-token context even for the larger-named tags. Chat starts there but exposes editable settings. Minuet uses bounded text around the cursor, independently of attachments. Its Alt shortcuts in the table above are separate from cmp. No inference is triggered just by entering Insert, editing or saving.

### Discord, coding exercises and utility keys

| Mode | Keys | Command / Action |
| ---- | ---------- | -------------------------------------------------------------------------- |
| n | `<Space>D` | `Cord presence toggle` hides Neovim's Discord activity or resumes it |

Cord can reconnect and publish activity. Automatic idle detection is off. `:Cord presence hide` and `:Cord presence show` act on this instance. Hiding is temporary and other instances can still publish. LeetCode uses the global site and Python 3 by default, uses account/network features and logs under the app's data area. Start with `nvim leetcode.nvim` if set up. Never share your session cookie. For local editing games start `:VimBeGood` and use a deletion such as `dd` to select a game.

| Context | Keys | Action |
| ----------------------------- | ------------------ | -------------------------------------------------- |
| LeetCode popup/split | `q` | Hide/toggle |
| LeetCode rendered button/info | `<CR>` | Activate/expand |
| LeetCode console | `r`, `U`, `H`, `L` | Reset / use testcase / testcase pane / result pane |
| LeetCode results | Numbered keys | Select testcase |
| LeetCode main menu | `p`, `s`, `i`, `c` | Problems / statistics / cookie / cache |
| LeetCode problems | `p`, `r`, `d` | List / random / daily |
| LeetCode statistics | `s`, `l`, `u` | Skills / languages / update |
| LeetCode cookie | `u`, `d` | Update / sign out |
| LeetCode cache/sign-in | `u` / `s` | Update cache / sign in |
| LeetCode back/exit | `q` / `qa` | Back / exit Neovim |
| VimBeGood Snake | `h/j/k/l` | Snake direction |

**Other panel defaults.** These actions belong to their respective windows. I also use `q` to close quickfix, help, man and lspinfo windows. I haven’t assigned a key to dismiss Notify messages.

| Context | Keys | Action |
| ---------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------- |
| Alpha | `<CR>`, `<M-CR>` | Activate / queue selected dashboard button |
| Which-key | `<Esc>`, `<BS>` | Close / parent prefix |
| Which-key | `<C-d>`, `<C-u>` | Scroll down/up |
| Mason | `<CR>` | Package details or installation log |
| Mason | `i`, `u`, `c` | Install / update-reinstall / check version |
| Mason | `U`, `C`, `X` | Update all / check outdated / uninstall |
| Mason | `<C-c>`, `<C-f>`, `g?` | Cancel install / filter language / help |
| Mason | `q`, `<Esc>` | Close or clear active filter/search |
| Mason | `1`, `2`, `3`, `4`, `5` | All / LSP / DAP / linter / formatter |
| Lazy | `?` | Show manager help and its key mappings |
| Lazy | `<CR>` | Show plugin details |
| Lazy | `K` | Open link/help/readme/commit/issue under cursor |
| Glow | `q`, `<Esc>` | Close preview |
| DAP variable rows | `w` | Add expression to watches when supported |
| DAP console/REPL | `G` | End and enable autoscroll |
| DAP REPL | `<CR>`, `o` | First action / choose action |
| DAP REPL | `[[`, `]]` | Previous/next prompt |
| DAP REPL Insert | `<Up>`, `<Down>`, `<CR>` | History previous/next / submit |
| DAP widgets | `<CR>`, `a`, `o`, double-click | First action / available actions |
| Projects picker Normal | `f`, `b`, `d`, `s`, `r`, `w`, `<CR>` | Find / browse / delete history / search / recent / cwd / find |
| Projects picker Insert | `<C-f>`, `<C-b>`, `<C-d>`, `<C-s>`, `<C-r>`, `<C-w>`, `<CR>` | Same project actions |
| Live grep / dynamic workspace symbols Insert | `<C-Space>` | Fuzzy-refine current results |
| Cached Telescope pickers | `<C-x>` | Remove cached picker, not split |
| Telescope command/search history and registers | `<C-e>` | Edit selected entry |

## 16. Diagnose, customize and keep learning

### Recover quickly

| Symptom | First useful check |
|---|---|
| Space inserts spaces or nothing happens | Escape to Normal in an ordinary file. Try `:verbose nmap <Space>f`. Check the app name, prefix timing and letter case. |
| One shortcut changed in a particular file | `:verbose nmap gd`, `:verbose imap jk`, `:verbose xmap p`, `:verbose omap iw` or `:verbose tmap <Esc>`. Built-ins need not appear in mapping lists. |
| A shortcut never arrives | Run `:lua print(vim.fn.keytrans(vim.fn.getcharstr()))` and press that key. Check Kitty and Hyprland if intercepted. Ctrl+h and Backspace, Ctrl+i and Tab, Ctrl+m and Enter can coincide. |
| Something changed a setting | Try `:verbose setlocal shiftwidth?` or `:verbose autocmd BufWritePre` to find who set it. |
| Cursor jumps or extra text appears | Leave Insert, clear extra cursors with `<Space>Cc` on 0.13, then inspect. `<Space>h` hides only search marks. |
| Can't type in a window | Inspect `:setlocal buftype? modifiable? readonly?`. A tree, preview or help buffer has its own controls. Return to the source window. |
| Clipboard fails or icons look like boxes | Check `:checkhealth`, `:set clipboard?` and `:echo executable('wl-copy')` in Wayland. Select a Nerd Font in the terminal profile. |
| Picker misses files | Inspect `:pwd`, ignore files and `:echo executable('rg')`. Use `<Space>F` for unsaved current text. |
| Language actions missing | Check `:set ft?`, `:LspInfo`, project root, `:Mason` and the server executable. Reopen after installation. |
| Unexpected write changes | Check `:ConformInfo` and both format flags. Compare a saved copy in Git. `=` only adjusts indentation. |
| Undo tree or outline won't open | Focus a named, editable ordinary file outside review, enlarge the terminal and check plugins. |
| A plugin fails | Read `:messages`, `:Lazy` task logs, `:checkhealth` and `:version`. Compare a disposable example under `nvim --clean`. |
| File won't save | Check `:file` and `:pwd`. Write a rescue copy to a new filename in a writable private folder before closing. Don't force quit. |

### Maintain a reproducible installation

`<Space>pS` opens Lazy. `<Space>pc` fetches update information. `<Space>pi` installs missing plugins using existing lock entries. `<Space>pu` deliberately upgrades. **`<Space>ps` runs sync, including cleanup, installation and updates.** `:Lazy clean` removes unused managed plugins. Do not use either for a routine reload.

If plugins are both missing and at the wrong versions, preserve the original known-good lockfile outside the clone. Install missing plugins with the locked API. After completion, quit, put the saved **known-good** lockfile back, restart to clear cached lock data, then run `:Lazy restore` for installed plugins. Review `git diff -- lazy-lock.json` from the config root. After any failure keep the baseline and check the failure before retrying. New plugins without lock entries follow the spec. There is no Packer compile step.

After Treesitter updates use `:TSUpdate` as needed. Use `:lua require("user.treesitter").install()` to install the parsers on my list. After changes to cached Lua modules restart Neovim. `<Space>r` sources the entrypoint without clearing the module cache. Do not load obsolete Packer files alongside Lazy.

### Find the right configuration file

I keep [init.lua](./init.lua) short and split the configuration into modules under [lua/user/](./lua/user/). The Java entry point lives in [ftplugin/java.lua](./ftplugin/java.lua), and [lazy-lock.json](./lazy-lock.json) records plugin versions. If you fork my setup, start with one change, restart Neovim and try it in the relevant buffer.

| Where | What to change |
|---|---|
| `init.lua`, `options.lua`, `autocommands.lua` | Startup order, four-space soft tabs, wrap, line numbers, mouse, clipboard, yank highlight, resize, Markdown and commit spell settings. |
| `keymaps.lua`, `whichkey.lua` | Global actions and the labels shown while waiting for a prefix. A label alone creates no command. |
| `plugins.lua`, `lazy-lock.json` | Manager bootstrap, dependencies, version pins, build hooks and resolved revisions. Most plugins load eagerly. CodeCompanion and Minuet load through the AI wrapper. |
| `colorscheme.lua`, `bufferline.lua`, `lualine.lua`, `indentline.lua`, `colorizer.lua` | Catppuccin Mocha, buffer tabs, customized Iceberg Dark status bar, indent guides and color-value previews. Try `<Space>sc` for Tokyo Night, Darkplus, Rose Pine or Ayu. |
| `alpha.lua`, `persistence.lua`, `project.lua`, `telescope.lua` | Dashboard, saved layout, project detection, pickers. |
| `nvim-tree.lua`, `sidebar.lua`, `aerial.lua`, `undotree.lua` | Explorer, stacked layout, source tracking, outline and undo browser. |
| `treesitter.lua`, `comment.lua`, `autopairs.lua`, `cmp.lua` | Parsers, tag handling, comments, delimiter pairs, completion and snippets. |
| `lsp/handlers.lua`, `lsp/mason.lua`, `lsp/settings/` | Attached bindings, diagnostics, server and tool lists, per-server overrides. |
| `formatting.lua`, `spelling.lua` | Formatting order, write hook, eligibility, checker roots and hint display. |
| `python.lua`, `notebook.lua`, `ftplugin/java.lua`, `java.lua` | Python host, interpreter resolution, notebook mappings, Java startup and workspace. |
| `dap-python.lua`, `dap-rust.lua`, `dapui.lua` | Debug adapters, Rust artifact selection, panel and global debug bindings. |
| `gitsigns.lua`, `diffview.lua`, `toggleterm.lua` | Gutter signs, review tabs, named tools and terminal input. |
| `vimtex.lua`, `documents.lua`, `markdown-preview.lua` | TeX globals before plugin loading, document shortcuts and browser backend installer. |
| `ai/init.lua`, `ai/context.lua`, `ai/client.lua`, `ai/plugins.lua` | Requests, limits, eligible files, transport, correction handling, chat and inline completion. |
| `workflow.lua` | Discord presence and LeetCode preferences. |

Behind the interface, Plenary supplies Lua utilities, nvim-nio supports asynchronous DAP UI work, NUI supplies interface components, web-devicons supplies glyphs, and nvim-notify is available for notifications. These dependencies don't each need a keyboard shortcut.

**Example customization.** Try `:setlocal nowrap` for this window. To make it the default in your own copy, change `wrap = true` to `wrap = false` in `options.lua`. The Markdown and gitcommit autocommand can turn it on again for those filetypes. Use `:verbose setlocal wrap?` to confirm.

### Learn a command you haven't seen

- Try `:help quickref` for a compact native reference and `:help index` for the full command index in your installed version. Use `:help text-objects`, `:help operator`, `:help registers`, `:help usr_04.txt` or `:help windows` for explanations.
- The help prefix selects a mode. Try `:help i_CTRL-W`, `:help v_o`, `:help :substitute`, `:help 'iskeyword'` and `:helpgrep clipboard`. Follow a help tag with Ctrl+] and return with Ctrl+t.
- For configured shortcuts use `<Space>sk` in the relevant buffer. For help tags use `<Space>sh`. Picker help and `g?` in supporting panels reveal local overrides. A missing custom mapping may point to a missing plugin or filetype.
- For a temporary line-number change try `:setlocal norelativenumber` and restore with `:setlocal relativenumber`. For a quick syntax experiment use `:setlocal list` then `:setlocal nolist` to see hidden whitespace.

## 17. Practice without a cheat sheet

### A seven-session plan

| Session | Goal | Stop when you can do this from memory |
|---|---|---|
| 1 | Write and recover | Create a file, type three lines, undo, redo, save and reopen. |
| 2 | Move | Reach a line by distance, a comma with `f` and a word with `/`. Return to the previous location. |
| 3 | Express edits | Change an argument list, cut a word cleanly, duplicate a line and reindent a paragraph. |
| 4 | Repeat | Apply a column edit, repeat with dot, record a macro, then undo deliberately. |
| 5 | Navigate a project | Find a file, open a split, search contents and send selected results to quickfix. |
| 6 | Program | Run the speed example, jump to a definition, rename it and inspect a breakpoint. |
| 7 | Choose a specialty | Review a file's Git history, build the TeX example, preview Markdown or evaluate a trusted notebook selection. |

### A final drill

Copy this block into a disposable text file. Start each task on the indicated line. Use the smallest edit that communicates your intent.

```text
red green blue
title = "old draft"
value = sum(alpha, beta)
alpha
beta
gamma
```

1. Delete green, leaving exactly one space between red and blue.
2. Change the quoted words to `final` while preserving both quotes.
3. Change the arguments to `x, y` without retyping the function.
4. Prefix the final three lines with `# ` in one edit.
5. Save, open another split of the file and then leave just one view open.

**One solution.** Start at the top. Use `gg0wdaw`, then `2G0f"lci"final<Esc>`, then `3G0f(ci(x, y<Esc>`. Use `4G0<C-v>2jI# <Esc>`. Finish with `:w`, `:vs` and `:q`, pressing Enter after each colon command.

```text
red blue
title = "final"
value = sum(x, y)
# alpha
# beta
# gamma
```

### Version and resources

This guide covers my Neovim configuration at [`c3c3f36`](https://github.com/shaikhshp/nvim/tree/c3c3f3690cec6687ced81af99185486d6315bb84). If you're using a newer checkout, use `:verbose nmap <Space>f` or `:verbose imap jk` to see which mapping is active in the current buffer.

- **Setting up a machine?** My [README](./README.md) covers dependencies, installation and maintenance.
- **Forgot a shortcut?** [KEYMAPS.md](./KEYMAPS.md) lists my mappings by mode and feature, including keys that only work inside plugin windows.
- **Changing a binding?** Start with [keymaps.lua](./lua/user/keymaps.lua) for global shortcuts. I keep most filetype and plugin bindings in their [individual modules](./lua/user/).
- **Checking a plugin default?** Look up the revision in [lazy-lock.json](./lazy-lock.json). For example, my [AI module](./lua/user/ai/plugins.lua) enables a subset of [CodeCompanion’s chat shortcuts](https://github.com/olimorris/codecompanion.nvim/blob/v19.27.0/lua/codecompanion/config.lua).
- **Testing a change?** Read [Verification](./README.md#verification) before running anything in [tests/](./tests/). Some live checks start programs or contact services.

For built-in commands, I usually start with `:help quickref` or `:help index` inside Neovim. That gives you the manual for your installed version. Online, see [motions and text objects](https://neovim.io/doc/user/motion/), [repetition and multicursors](https://neovim.io/doc/user/repeat/), the [Neovim 0.13 quick reference](https://github.com/neovim/neovim/blob/v0.13.0/runtime/doc/quickref.txt) and the [full command index](https://github.com/neovim/neovim/blob/v0.13.0/runtime/doc/index.txt).
