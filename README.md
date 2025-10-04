# IDE-Like Vim Configuration

A batteries-included `.vimrc` that makes classic Vim feel like a lightweight IDE—smart buffer/quit workflow, tidy sidebars, a per-project TaskPaper TODO popup, and smooth visuals—without heavyweight frameworks.

---

## ✨ Highlights

- **Smart buffer workflow**
  - `:bd` → *switches to the next real buffer, then deletes the previous* (no getting stuck in Tagbar/NERDTree).
  - `:q` / `:wq` → context-aware:
    - If **> 1** real file buffers exist:  
      `:q` behaves like smart `:bd`; `:wq` does `:w` then smart `:bd`.
    - If **≤ 1** real file buffer: clean **quit-all**.
- **Sidebars that behave**
  - NERDTree/Tagbar open **idempotently** (only if not already present).
  - Guarded autocmds avoid the dreaded **E1312** (“can’t change layout in autocmd”).
- **Per-project TaskPaper popup**
  - When you open a file, a **popup** lists tasks from `tasks.taskpaper` that reference that file (using `@file(/abs/path)` tags).
  - Toggle with `<leader>tt`. Add tasks with `:TPAdd`, `:TPAddDone`, `:TPAddPrompt`.
- **Editing ergonomics**
  - Truecolor, dark background, and BCE fix (`set t_ut=`) for clean rendering.
  - Sensible splits, window hopping, and optional Ctrl-arrow/window tweaks.
- **Optional Python lint/format**
  - ALE + Ruff/Black/isort on save (if installed).

---

## 🧩 Requirements

- **Vim 8.2+** (for timers and modern autocmd behavior).
- **Popup support** (`+popupwin`) for the TaskPaper overlay:  
  check with `:echo has('popupwin')` → `1`.
- Recommended/optional plugins (if enabled in your `.vimrc`):
  - NERDTree — https://github.com/preservim/nerdtree  
  - Tagbar — https://github.com/preservim/tagbar  
  - vim-airline — https://github.com/vim-airline/vim-airline  
  - ALE — https://github.com/dense-analysis/ale (plus `ruff`, `black`, `isort`)

---

## 🚀 Install

```bash
# Back up your current vimrc
cp ~/.vimrc ~/.vimrc.backup.$(date +%F)

# Clone this repo and point Vim at it
git clone https://github.com/<you>/ide-like-vim-config.git
ln -sf ~/ide-like-vim-config/.vimrc ~/.vimrc
```

Open Vim and go. If you use a plugin manager, run its install/update step.

---

## ⚙️ Quickstart

### TaskPaper per-file popup

1. At your **project root** (or another ancestor dir), create `tasks.taskpaper`.
2. Add tasks that reference files via absolute paths:
   ```text
   Project:
     - Implement SmartCWQ @file(/absolute/path/to/app.py)
     - Add tests @file(/absolute/path/to/cli.py)
   ```
3. Open `app.py` → a popup lists only the tasks tagged for that file.  
   - Toggle: `<leader>tt`  
   - Add tasks for the **current file**:
     - `:TPAdd Write unit tests`
     - `:TPAddDone Refactor bd`
     - `:TPAddPrompt` (prompts; Ctrl-C or blank to cancel)

### Smarter quit & write

- `:q`
  - If multiple real buffers: behaves like smart `:bd` (switch-then-delete).
  - Otherwise: **quit-all** cleanly.
- `:wq`
  - If multiple: `:w` then smart `:bd`.
  - Otherwise: **write-all & quit-all**.

---

## 🔧 Config knobs

In your `.vimrc` (set before colorscheme for best effect):

```vim
" Visuals
set background=dark
if has('termguicolors') | set termguicolors | endif
set t_ut=          " disable BCE (Vim only); prevents initial white gaps

" TaskPaper (searched upward from the current file's directory)
let g:tp_project_file = 'tasks.taskpaper'
" Tasks are matched by absolute @file(/abs/path) tags for reliability.
```

**Optional ALE / Python:**
```vim
let g:ale_linters = {'python': ['ruff']}
let g:ale_fixers  = {'python': ['isort', 'black']}
let g:ale_fix_on_save = 1
```

---

## 🛠️ Mappings (examples)

```vim
" Task popup
nnoremap <leader>tt :call <SID>TP_Toggle()<CR>
" Add tasks (examples if you included TPAdd helpers)
nnoremap <silent> <leader>ta :TPAddPrompt<CR>
nnoremap <silent> <leader>td :call <SID>TP_AddTask(input('Done task: '), 1)<CR>
```

---

## 🩺 Troubleshooting

- **Popup shows but looks empty**
  - Confirm popup support: `:echo has('popupwin')` → `1`.
  - Ensure the tag matches the buffer path exactly:  
    `:echo expand('%:p')` and tag with `@file(<that exact path>)`.
- **Unexpected layout errors on `:q`**
  - Ensure your quit guard / idempotent sidebar logic is enabled (prevents `WinEnter` churn).
- **`:bd` leaves you in a sidebar**
  - Verify your smart `:bd` (`BDSwitch`) is active: `:verbose cabbrev bd`.

---

## 📂 Repo layout

```
ide-like-vim-config/
├─ .vimrc
└─ README.md
```

---

## 📄 License

MIT — see `LICENSE` (or treat as MIT if not included). Adapt freely.

---

## 🙌 Credits

Huge thanks to the Vim community. If you want this TaskPaper popup as a **standalone plugin**, open an issue and I’ll extract it with docs and a help file (`:help ide-like`).
