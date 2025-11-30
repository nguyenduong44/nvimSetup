# 💤 LazyVim

A starter template for [LazyVim](https://github.com/LazyVim/LazyVim).
Refer to the [documentation](https://lazyvim.github.io/installation) to get started.
''''''''''''''''''''''''''''''''''''


# Neovim Cheatsheet - Web Development (TypeScript/React/Next.js)

## 🎯 Essential (Phải biết)

### Basic Navigation
| Phím | Chức năng |
|------|-----------|
| `h j k l` | ← ↓ ↑ → |
| `w` | Nhảy đến đầu từ tiếp |
| `b` | Nhảy về đầu từ trước |
| `0` | Đầu dòng |
| `$` | Cuối dòng |
| `gg` | Đầu file |
| `G` | Cuối file |
| `{number}G` | Nhảy đến dòng {number} |
| `Ctrl+d` | Scroll xuống nửa màn hình |
| `Ctrl+u` | Scroll lên nửa màn hình |

### Editing
| Phím | Chức năng |
|------|-----------|
| `i` | Insert mode (trước cursor) |
| `a` | Insert mode (sau cursor) |
| `o` | Insert dòng mới bên dưới |
| `O` | Insert dòng mới bên trên |
| `Esc` hoặc `jk` | Exit Insert mode |
| `dd` | Delete dòng |
| `dw` | Delete word backward (custom) |
| `yy` | Copy dòng |
| `p` | Paste |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `+` | Increment number (custom) |
| `-` | Decrement number (custom) |

### Save & Quit
| Phím | Chức năng |
|------|-----------|
| `<Space>w` | Save (`:w`) |
| `<Space>q` | Quit (`:q`) |
| `:wq` | Save & quit |
| `:q!` | Quit without saving |

---

## 🔍 Telescope (Fuzzy Finder)

### File Operations
| Phím | Chức năng |
|------|-----------|
| `;f` | **Find files** (tìm file) |
| `;r` | **Live grep** (search text trong files) |
| `<Space>ff` | Find files (LazyVim default) |
| `<Space>fg` | Live grep (LazyVim default) |
| `sf` | **File browser** |

### Code Navigation
| Phím | Chức năng |
|------|-----------|
| `\\` | **List buffers** (files đang mở) |
| `;e` | **Diagnostics** (xem errors/warnings) |
| `;s` | **Treesitter symbols** (functions, variables...) |
| `;c` | **LSP incoming calls** |
| `;;` | **Resume** previous search |
| `;t` | Help tags |

### In Telescope window:
| Phím | Chức năng |
|------|-----------|
| `Ctrl+n` / `j` | Next item |
| `Ctrl+p` / `k` | Previous item |
| `Ctrl+x` | Open in horizontal split |
| `Ctrl+v` | Open in vertical split |
| `Ctrl+t` | Open in new tab |
| `Esc` | Close |

---

## 💡 LSP (Code Intelligence)

### Code Actions & Fixes
| Phím | Chức năng |
|------|-----------|
| `<Space>ca` | **Code Action** (sửa lỗi, import...) |
| `<Space>cr` | **Rename** symbol |
| `<Space>cf` | **Format** code |
| `<Space>co` | **Organize imports** |

### Navigation
| Phím | Chức năng |
|------|-----------|
| `gd` | **Go to definition** |
| `gr` | **Go to references** |
| `gi` | Go to implementation |
| `gt` | Go to type definition |
| `K` | **Hover** (xem documentation) |
| `Ctrl+o` | Jump back |
| `Ctrl+i` | Jump forward |

### Diagnostics (Errors/Warnings)
| Phím | Chức năng |
|------|-----------|
| `]d` | Next diagnostic |
| `[d` | Previous diagnostic |
| `<Space>cd` | **Line diagnostics** |
| `<Space>xx` | **Trouble** - list all diagnostics |

---

## 🪟 Window Management

### Splits
| Phím | Chức năng |
|------|-----------|
| `sv` | **Vertical split** |
| `:split` | Horizontal split (or `ss`) |
| `sh` | Move to left split |
| `sl` | Move to right split |
| `sk` | Move to top split |
| `sj` | Move to bottom split |
| `Ctrl+w =` | Equal size all splits |
| `Ctrl+w + arrow` | Resize window |

### Tabs
| Phím | Chức năng |
|------|-----------|
| `te` | **New tab** |
| `Tab` | Next tab |
| `Shift+Tab` | Previous tab |
| `:tabclose` | Close tab |

### Buffers
| Phím | Chức năng |
|------|-----------|
| `Tab` | Next buffer (BufferLine) |
| `Shift+Tab` | Previous buffer (BufferLine) |
| `\\` | List all buffers (Telescope) |
| `<Space>bd` | Delete buffer |

---

## 🤖 Copilot (AI Assistant)

| Phím | Chức năng |
|------|-----------|
| `Ctrl+l` | **Accept suggestion** |
| `Alt+]` | Next suggestion |
| `Alt+[` | Previous suggestion |
| `Ctrl+]` | Dismiss suggestion |

---

## 🎨 Visual Mode

| Phím | Chức năng |
|------|-----------|
| `v` | Visual mode (character) |
| `V` | Visual Line mode |
| `Ctrl+v` | Visual Block mode |
| `>` | Indent right |
| `<` | Indent left |
| `=` | Auto indent |
| `y` | Copy selection |
| `d` | Delete selection |
| `p` | Paste |

---

## 🔧 Useful Commands

### Search & Replace
```vim
/pattern          # Search forward
?pattern          # Search backward
n                 # Next match
N                 # Previous match
:%s/old/new/g     # Replace all in file
:%s/old/new/gc    # Replace with confirmation
```

### Multiple Cursors (Visual Block)
```vim
1. Ctrl+v         # Visual block mode
2. j/k            # Select lines
3. I              # Insert at start
4. Type text
5. Esc            # Apply to all
```

---

## 🚀 React/TypeScript Workflow

### Creating Component
```vim
1. ;f             # Find or create new file
2. Type filename  # MyComponent.tsx
3. Enter
4. Start coding with Copilot suggestions
```

### Import Management
```vim
1. Type component name (e.g., useState)
2. <Space>ca      # Code action
3. Select "Add import from 'react'"
```

### Refactoring
```vim
1. Visual mode select code
2. <Space>ca      # Code action
3. Choose refactor option
```

### Finding Usage
```vim
1. Cursor on function/variable
2. gr             # Go to references
3. Navigate with j/k, Enter to jump
```

### Quick Navigation
```vim
# In a component file:
;s                # List all functions/variables
# Select to jump
```

---

## 🎯 Daily Workflow

### Morning Routine
```vim
1. nvim .                    # Open project
2. ;f                        # Find file
3. <Space>sg                 # Search in project (if needed)
4. Start coding with Copilot
```

### While Coding
```vim
# Navigate:
gd                           # Go to definition
gr                           # Find references
K                            # Check docs

# Fix errors:
]d                           # Jump to error
<Space>ca                    # Code action to fix

# Format:
<Space>cf                    # Format file
```

### End of Day
```vim
1. <Space>xx                 # Check all errors
2. Fix remaining issues
3. :wqa                      # Save all & quit
```

---

## 💡 Pro Tips

### Speed up typing
- Use `jk` instead of `Esc` (LazyVim default)
- Use relative line numbers: `10j` to jump 10 lines
- Use `*` on a word to search all occurrences

### File navigation
- `;f` + type few letters = instant file opening
- `;r` + search term = find in all files
- `\\` = quickly switch between open files

### Code quality
- Always check `<Space>xx` for errors before committing
- Use `<Space>cf` to format before saving
- Let Copilot suggest, but review code carefully

### Window management
- `sv` to compare 2 files side-by-side
- `te` for multiple files in tabs
- Use `sh/sl` instead of `Ctrl+w h/l` (faster)

---

## 🆘 Emergency

| Situation | Solution |
|-----------|----------|
| Can't exit | `Esc` then `:q!` |
| Messed up file | `u` (undo) multiple times |
| Lost changes | Check `:earlier 1m` (go back 1 minute) |
| LSP not working | `:LspRestart` |
| Plugin error | `:Lazy sync` then restart |
| Everything broken | `:checkhealth` to diagnose |

---

## 📚 Learning Path

1. **Week 1:** Basic navigation (h/j/k/l, w/b, gg/G)
2. **Week 2:** Editing (i/a/o, dd/yy/p, u)
3. **Week 3:** Telescope (;f, ;r, \\)
4. **Week 4:** LSP (gd, gr, <Space>ca)
5. **Week 5:** Advanced (splits, visual mode, macros)

---

## 🎓 Practice Exercises

### Exercise 1: Navigation
```
Open any .tsx file
- Jump to line 50: 50G
- Jump to function definition: gd
- Go back: Ctrl+o
- Find all usages: gr
```

### Exercise 2: Editing
```
- Add console.log: o then type
- Delete it: dd
- Increment number: + (on number)
- Undo: u
```

### Exercise 3: Search
```
- Find file: ;f
- Search "useState": ;r
- Jump to error: ]d
- Fix it: <Space>ca
```

---

## 🔗 Quick Reference Card

```
ESSENTIAL:           LSP:                TELESCOPE:
i/a/o   insert       gd  definition      ;f  files
Esc/jk  normal      gr  references       ;r  grep
dd/yy/p del/copy    K   docs            \\  buffers
u       undo        ca  code action      ;e  errors
                    cr  rename
                    
SAVE/QUIT:          WINDOW:             COPILOT:
<Spc>w  save        sv  vsplit          C-l  accept
<Spc>q  quit        sh/sl left/right    M-]  next
:wq     save&quit   Tab  next tab       M-[  prev
```

---

**Chúc bạn code hiệu quả với Neovim! 🚀**

*Tip: Print this cheatsheet và dán lên tường khi học Neovim*
