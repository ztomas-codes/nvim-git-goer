# nvim-git-goer

Neovim plugin pro rychlou navigaci mezi soubory změněnými v gitu.

## Funkce

- 🚀 Navigace mezi změněnými soubory pomocí Ctrl+šipky
- 📝 Automatická detekce unstaged i staged změn
- 🔄 Cyklická navigace (po posledním souboru pokračuje od prvního)
- 📋 Interaktivní popup okno s přehledem souborů (jako Harpoon)
- ✏️ Možnost přeřadit pořadí souborů pomocí cut/paste (dd, p)
- ⌨️ Rychlé přepínání mezi soubory v menu pomocí Enter
- 💾 Automatické uložení vlastního pořadí souborů

## Instalace

### Pomocí [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
{
  'tomas/nvim-git-goer',
  config = function()
    require('nvim-git-goer').setup()
  end
}
```

### Pomocí [packer.nvim](https://github.com/wbthomason/packer.nvim)

```lua
use {
  'tomas/nvim-git-goer',
  config = function()
    require('nvim-git-goer').setup()
  end
}
```

### Pomocí [vim-plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'tomas/nvim-git-goer'

" V init.vim nebo init.lua:
lua << EOF
require('nvim-git-goer').setup()
EOF
```

### Ruční instalace

```bash
git clone https://github.com/tomas/nvim-git-goer ~/.config/nvim/pack/plugins/start/nvim-git-goer
```

## Použití

### Výchozí klávesové zkratky

- `<Ctrl-Right>` - Přejít na další změněný soubor
- `<Ctrl-Left>` - Přejít na předchozí změněný soubor

### Příkazy

- `:GitGoerNext` - Přejít na další změněný soubor
- `:GitGoerPrev` - Přejít na předchozí změněný soubor
- `:GitGoerList` / `:GitGoerMenu` - Otevřít interaktivní menu s přehledem souborů

### V interaktivním menu

Když otevřeš menu pomocí `:GitGoerList`:

- `j/k` nebo `↑/↓` - Pohyb mezi soubory
- `<Enter>` - Otevřít vybraný soubor
- `dd` - Smazat řádek (odstranit soubor ze seznamu)
- `p` - Vložit řádek (po cut pomocí dd)
- `q` nebo `<ESC>` - Zavřít menu a uložit pořadí
- Normální Vim editing - Můžeš používat všechny běžné Vim příkazy pro úpravu pořadí

## Konfigurace

```lua
require('nvim-git-goer').setup({
  -- Povolit debug výpisy
  debug = false,

  -- Nastavit výchozí klávesové zkratky (true/false)
  setup_keymaps = true,
})
```

### Vlastní klávesové zkratky

Pokud chceš použít vlastní zkratky:

```lua
require('nvim-git-goer').setup({
  setup_keymaps = false, -- Vypnout výchozí zkratky
})

-- Nastavit vlastní
local git_goer = require('nvim-git-goer')
vim.keymap.set('n', '<leader>gn', git_goer.next_file, { desc = 'Git: Next changed file' })
vim.keymap.set('n', '<leader>gp', git_goer.prev_file, { desc = 'Git: Previous changed file' })
vim.keymap.set('n', '<leader>gl', git_goer.list_files, { desc = 'Git: List changed files' })
```

## Jak to funguje

Plugin používá `git diff --name-only` pro získání seznamu změněných souborů. Pokud nejsou žádné unstaged změny, zkusí najít staged změny pomocí `git diff --name-only --cached`.

### Navigace s Ctrl+šipky

1. Načte aktuální seznam změněných souborů (respektuje vlastní pořadí)
2. Najde pozici aktuálního souboru v seznamu
3. Přejde na další/předchozí soubor
4. Pokud jsi na konci seznamu, začne znovu od začátku (a naopak)

### Interaktivní menu

- Otevře popup okno se všemi změněnými soubory
- Můžeš upravovat pořadí souborů (dd pro cut, p pro paste)
- Pořadí se automaticky uloží při zavření menu
- Ctrl+šipky pak respektují tvoje vlastní pořadí
- Nové soubory z gitu se automaticky přidají na konec seznamu

## Požadavky

- Neovim 0.7+
- Git

## Řešení problémů

**Plugin nedetekuje změněné soubory:**
- Zkontroluj, že jsi v git repozitáři: `git status`
- Ujisti se, že máš nějaké změny: `git diff --name-only`

**Klávesové zkratky nefungují:**
- Zkontroluj, že nemáš konflikt s jinými pluginy
- Zkus použít příkazy `:GitGoerNext` a `:GitGoerPrev`
- Nastav vlastní zkratky (viz Konfigurace)

## Licence

MIT

## Autor

Tomas
