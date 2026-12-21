# AGENTS.md

Guia de referência para agentes e contribuidores deste repositório de dotfiles gerenciado com [chezmoi](https://www.chezmoi.io/).

## 1. Visão Geral

- **Sistema alvo:** Fedora Linux (GNOME). A maioria dos scripts em `.chezmoiscripts/` usa a guarda `{{ if eq .chezmoi.osRelease.id "fedora" -}}`.
- **Identidade visual padrão:** tema **Catppuccin Mocha**, fonte **JetBrainsMono Nerd Font** e tema de ícones **Papirus** (cor `adwaita`).
- **Configuração do `chezmoi` (`.chezmoi.toml.tmpl`):**
  - `progress = true`
  - `diff`: `delta`
  - `edit` e `merge`: `nvim`
  - Criptografia: `encryption = "gpg"` com `[gpg] symmetric = true`
- **Convenções de código e Git:**
  - `.editorconfig`: indentação com `2` espaços (`indent_style = space`), quebra de linha `lf`, `utf-8`.
  - `.nvim.lua`: define filetypes customizados no Neovim (`dot_gitconfig` -> `gitconfig`, `dot_zshrc` -> `zsh`, `.*/btop/themes/.*%.theme` -> `conf`, `.*/%.chezmoiscripts/.*%.tmpl` -> `gotmpl`).
  - Mensagens de commit seguem **Conventional Commits** (`feat:`, `chore:`, etc.).

## 2. Estrutura do Projeto

```text
.
├── .chezmoidata/                     # Dados estruturados usados nos templates
│   ├── packages.toml                 # Repositórios COPR, pacotes DNF e Flatpaks
│   ├── services.toml                 # Serviços systemd (sistema e --user)
│   └── user.toml                     # Usuários, shells, grupos e filtro por host
├── .chezmoiscripts/                  # Scripts run_once_* e run_onchange_*
├── .chezmoitemplates/                # Parciais reutilizáveis de template
│   └── gitconfig-common              # Configuração base compartilhada do Git
├── dot_config/                       # Mapeado para ~/.config/
│   ├── alacritty/                    # alacritty.toml, catppuccin-mocha.toml
│   ├── atuin/                        # config.toml, themes/catppuccin-mocha-blue.toml
│   ├── bat/                          # config
│   ├── btop/                         # btop.conf, themes/catppuccin_mocha.theme
│   ├── containers/                   # containers.conf (Podman/Buildah)
│   ├── ghostty/                      # config.ghostty
│   ├── git/                          # config.tmpl (inclui gitconfig-common + delta)
│   ├── helix/                        # config.toml
│   ├── lazygit/                      # config.yml
│   ├── mise/                         # config.toml (ferramentas gerenciadas pelo mise)
│   └── yazi/                         # theme.toml
├── dot_gemini/                       # Mapeado para ~/.gemini/
│   ├── config/symlink_skills         # Symlink para /home/henrick/.gemini/skills
│   └── skills/                       # Skills customizadas (git-commit, multi-stage-dockerfile)
├── dot_zshrc                         # ~/.zshrc (carregador modular de ~/.zshrc.d/)
├── dot_zshrc.d/                      # Módulos do Zsh carregados em ordem lexical
│   ├── 00-env.zsh                    # Variáveis de ambiente, PATH, Bitwarden SSH agent, p10k instant prompt
│   ├── 10-zinit.zsh                  # Bootstrap do Zinit e plugins Zsh
│   ├── 20-completion.zsh             # compinit, fpath e estilos de completion (fzf-tab)
│   ├── 30-tools.zsh                  # Hooks condicionais (mise, zoxide, fzf, atuin)
│   ├── 40-prompt.zsh                 # Carregamento do ~/.p10k.zsh
│   ├── 50-keybindings.zsh            # Keybindings ZLE
│   ├── 60-history.zsh                # Opções e arquivo de histórico (~/.zhistory)
│   ├── 70-aliases.zsh                # Carregador de ~/.zshrc.d/aliases/*.zsh
│   ├── 80-functions.zsh              # Funções auxiliares (ex.: venv)
│   ├── aliases/                      # bw.zsh, cd.zsh, dev.zsh, eza.zsh
│   └── completions/                  # _atuin.zsh, _trivy.zsh, _uv.zsh
├── dot_p10k.zsh                      # Configuração do tema Powerlevel10k
├── dot_tmux.conf                     # Configuração do tmux + TPM + Catppuccin
├── gnome/                            # Arquivos dconf copiados para /etc/dconf/db/ (ignorado em $HOME)
│   ├── 98-custom-extensions.conf
│   └── 99-custom-settings.conf
├── private_dot_ssh/                  # Mapeado para ~/.ssh/ (permissões restritas)
│   └── config                        # Configuração SSH (SetEnv TERM=xterm-256color)
├── .chezmoi.toml.tmpl                # Template de configuração local do chezmoi
├── .chezmoiexternal.toml             # Repositórios Git externos gerenciados pelo chezmoi
├── .chezmoiignore                    # Arquivos/pastas do repo não aplicados em $HOME
├── .chezmoiremove                    # Caminhos legados removidos automaticamente de $HOME
├── .editorconfig
├── .nvim.lua
├── AGENTS.md                         # Este guia (ignorado pelo chezmoi em $HOME)
├── README.txt                        # Documentação resumida (ignorado em $HOME)
└── create_encrypted_private_dot_git-credentials  # Credenciais Git criptografadas com GPG
```

### Ordem e Papel dos Scripts (`.chezmoiscripts/`)

O `chezmoi` executa `run_once_*` apenas uma vez por máquina (ou quando o hash do conteúdo muda) e `run_onchange_*` sempre que o script renderizado sofre alteração:

| Script | Tipo / Momento | Função |
| :--- | :--- | :--- |
| `run_once_before_10-rpmfusion-multimedia.sh.tmpl` | `once` / `before` | Remove repos Nvidia/Steam não usados, habilita RPM Fusion (free/nonfree), instala grupo `multimedia` e faz swap `ffmpeg-free` -> `ffmpeg`. |
| `run_onchange_before_10-setup-folder-icons.sh.tmpl` | `onchange` / `before` | Instala `papirus-folders`, aplica cor `adwaita` no tema Papirus e define ícones em `~/Projetos` e `~/Obsidian`. |
| `run_onchange_after_10-create-users.sh.tmpl` | `onchange` / `after` | Cria/atualiza usuários, shells e grupos declarados em `.chezmoidata/user.toml` (respeitando filtro opcional `host`). |
| `run_onchange_after_20-install-packages.sh.tmpl` | `onchange` / `after` | Gerencia COPRs (`enable`/`remove`), pacotes DNF (`remove`/`install`) e Flatpaks (`remove`/`install`) de `.chezmoidata/packages.toml`. |
| `run_onchange_after_30-configure-services.sh.tmpl` | `onchange` / `after` | Inicia/habilita e para/desabilita unidades `systemd` do sistema e `--user` definidas em `.chezmoidata/services.toml`. |
| `run_onchange_after_40-gnome-settings.sh.tmpl` | `onchange` / `after` | Instala arquivos de `gnome/` em `/etc/dconf/db/{local.d,gdm.d}` e executa `dconf update` (disparado via `sha256sum`). |
| `run_onchange_after_50-install-mise-tools.sh.tmpl` | `onchange` / `after` | Executa `mise install -y` e `mise prune -y` quando `dot_config/mise/config.toml` muda (`sha256sum`). |
| `run_onchange_after_60-install-tmux-dependencies.sh.tmpl` | `onchange` / `after` | Instala TPM, plugins do tmux e o tema `catppuccin/tmux` (`v2.3.2`) quando `dot_tmux.conf` muda (`sha256sum`). |
| `run_once_after_10-alphabetical-grid-extension.sh.tmpl` | `once` / `after` | Instala globalmente a extensão GNOME `AlphabeticalAppGrid@stuarthayhurst` (`v46.0-1`) e compila seus schemas GSettings. |
| `run_once_after_20-configure-libvirt.sh.tmpl` | `once` / `after` | Ativa `firewall_backend = "nftables"` em `/etc/libvirt/network.conf` e reinicia `libvirtd`. |
| `run_once_after_30-configure-bitwarden-biometrics.sh.tmpl` | `once` / `after` | Instala política Polkit do Bitwarden e ajusta contexto SELinux. |
| `run_once_after_31-configure-ente-biometrics.sh.tmpl` | `once` / `after` | Instala política Polkit do Ente Auth com verificação SHA-256, suporte a sistemas imutáveis e `restorecon`. |
| `run_once_after_40-install-antigravity-cli.sh.tmpl` | `once` / `after` | Instala `antigravity-cli` (`agy`) se ainda não estiver presente. |
| `run_once_after_41-install-antigravity.sh.tmpl` | `once` / `after` | Instala Antigravity IDE (`2.42.0-6194469217894400`) em `/opt/Antigravity`, cria `.desktop`, ícone e symlink em `/usr/local/bin/antigravity-app`. |
| `run_once_after_42-remove-herdr-app.tmpl` | `once` / `after` | Remove a instalação do Herdr (`/opt/Herdr`, binários `herdr-app`, `herdr-core` e `hc` em `/usr/local/bin`, ícone SVG e lançador `.desktop`). |
| `run_once_after_50-install-jetbrains-mono-font.sh.tmpl` | `once` / `after` | Instala JetBrains Mono Nerd Font (`v3.5.1`) em `/usr/share/fonts/jetbrains-mono-nerd-font` e atualiza `fc-cache`. |

## 3. Dependências

### Pré-requisitos Base

- **Sistema:** Fedora Linux (GNOME).
- **Ferramentas principais:** `chezmoi`, `git`, `gpg`, `sudo`, `dnf` (com `dnf-plugins-core`), `flatpak`, `curl`/`wget`, `tar`, `unzip`, `sha256sum`.

### Repositórios de Sistema

- **RPM Fusion:** `free` e `nonfree` (configurados em `run_once_before_10-rpmfusion-multimedia.sh.tmpl`).
- **COPR (`.chezmoidata/packages.toml`):**
  - Habilitados: `jdxcode/mise`, `scottames/ghostty`.
  - Removidos: `wezfurlong/wezterm-nightly`, `dejan/lazygit`, `lihaohong/yazi`, `phracek/PyCharm`.
- **Flathub:** adicionado automaticamente pelo script de pacotes caso `flatpak` esteja disponível.

### Pacotes DNF (`.chezmoidata/packages.toml`)

- **Shell, editores e terminais:** `alacritty`, `ghostty`, `helix`, `zsh`.
- **CLI e desenvolvimento:** `ansible`, `btop`, `eza`, `fd-find`, `fzf`, `git`, `git-delta`, `glow`, `golang`, `htop`, `httpie`, `mise`, `nodejs`, `plocate`, `python3-neovim`, `python3-pip`, `ripgrep`, `tree-sitter-cli`, `zoxide`.
- **Containers e virtualização:** `buildah`, `distrobox`, `docker-compose`, `libvirt`, `vagrant`, `vagrant-libvirt`, `virt-manager`.
- **Sistema, desktop, rede e mídia:** `dnf-plugins-core`, `glib2`, `gnome-tweaks`, `google-chrome-stable`, `intel-media-driver`, `papirus-icon-theme`, `rsms-inter-fonts`, `tailscale`, `wireguard-tools`, além do grupo `multimedia` e `ffmpeg` (via RPM Fusion).
- **Remoções declaradas (`dnf.remove`):** `atuin`, `cascadia-code-nf-fonts`, `gnome-boxes`, `gnome-connections`, `gnome-maps`, `gnome-tour`, `lazygit`, `mediawriter`, `ptyxis`, `rhythmbox`, `wezterm`, `yazi`, `yelp`.

### Ferramentas `mise` (`dot_config/mise/config.toml`)

- `atuin`, `lazygit`, `pnpm`, `prek`, `ruff`, `shfmt`, `stylua`, `taplo`, `trivy`, `uv`, `yamllint`, `yamlfmt`, `yazi`, `"npm:neovim"` (todos configurados como `"latest"`).
- `[settings.ruby] compile = false`.

### Aplicativos Flatpak (`.chezmoidata/packages.toml`)

- **Instalados via Flathub:** `com.anydesk.Anydesk`, `com.bilingify.readest`, `com.bitwarden.desktop`, `com.calibre_ebook.calibre`, `com.discordapp.Discord`, `com.github.tchx84.Flatseal`, `com.mattjakeman.ExtensionManager`, `com.ranfdev.DistroShelf`, `com.spotify.Client`, `com.usebruno.Bruno`, `io.dbeaver.DBeaverCommunity`, `io.ente.auth`, `io.gitlab.adhami3310.Impression`, `md.obsidian.Obsidian`, `net.donnybeelo.Convey`, `org.gimp.GIMP`, `org.localsend.localsend_app`, `org.onlyoffice.desktopeditors`, `org.qbittorrent.qBittorrent`, `org.remmina.Remmina`, `org.videolan.VLC`.
- **Removidos (`flatpak.remove`):** `io.anytype.anytype`, `org.mozilla.thunderbird_esr`.

### Plugins, Extensões e Repositórios Externos

- **Zinit (`dot_zshrc.d/10-zinit.zsh`):** `romkatv/powerlevel10k`, `zsh-users/zsh-completions`, `zsh-users/zsh-syntax-highlighting`, `zsh-users/zsh-autosuggestions`, `Aloxaf/fzf-tab`, `atuinsh/atuin`.
- **Tmux (`dot_tmux.conf` + script):** `tmux-plugins/tpm`, `tmux-plugins/tmux-sensible`, `christoomey/vim-tmux-navigator`, `catppuccin/tmux` (`v2.3.2`).
- **Repositórios externos (`.chezmoiexternal.toml`):**
  - `https://github.com/p3aga/nvim-config.git` -> `~/.config/nvim`
  - `https://github.com/p3aga/notes.git` -> `~/Obsidian/notes`
- **Instalados diretamente por scripts:** `AlphabeticalAppGrid@stuarthayhurst` (`v46.0-1`), `papirus-folders`, JetBrains Mono Nerd Font (`v3.5.1`), `antigravity-cli` (`agy`), Antigravity (`2.42.0-6194469217894400`).

### Serviços `systemd` (`.chezmoidata/services.toml`)

- **Iniciados e habilitados:** `tailscaled`, `sshd`, `libvirtd`, `podman.socket` (`user = true`, executado via `systemctl --user`).
- **Parados e desabilitados:** `abrtd`.

## 4. Como Adicionar Novas Funcionalidades

### Pacotes DNF, COPR ou Flatpak

1. Edite `.chezmoidata/packages.toml` mantendo as listas em **ordem alfabética**.
2. Para substituir ou desinstalar um pacote antigo, mova-o para `remove` (em `copr`, `dnf` ou `flatpak`).
3. O script `run_onchange_after_20-install-packages.sh.tmpl` será disparado automaticamente pelo `chezmoi apply` sempre que `packages.toml` mudar o resultado renderizado do script.

### Ferramentas CLI e Runtimes (`mise`)

1. Prefira gerenciar CLIs modernas, formatadores e linters via `mise` em vez de DNF ou COPR.
2. Adicione a ferramenta em `dot_config/mise/config.toml` na seção `[tools]`.
3. O script `run_onchange_after_50-install-mise-tools.sh.tmpl` monitora o `sha256sum` desse arquivo e executa `mise install -y` e `mise prune -y`.

### Configurações de Aplicativos (`~/.config/`)

1. Crie os arquivos em `dot_config/<app>/...` seguindo os prefixos padrão do `chezmoi` (`dot_`, `private_`, `.tmpl` quando precisar de variáveis ou templates).
2. Quando várias configurações compartilharem um bloco comum, extraia para `.chezmoitemplates/` e inclua com `{{ includeTemplate "nome-do-template" }}` (como ocorre com `gitconfig-common`).
3. Ao descontinuar uma ferramenta ou mover sua pasta de configuração, adicione o caminho antigo em `.chezmoiremove` para remoção automática em `$HOME`.

### Módulos, Aliases, Funções e Completions do Zsh

- **Novo módulo:** crie `dot_zshrc.d/<NN>-<nome>.zsh` usando o prefixo numérico adequado à ordem de carga (`00-env.zsh` a `80-functions.zsh`). Proteja inicializações de binários com `if command -v <cmd> >/dev/null 2>&1; then`.
- **Aliases:** adicione um arquivo temático em `dot_zshrc.d/aliases/<tema>.zsh`; ele será carregado automaticamente por `dot_zshrc.d/70-aliases.zsh`.
- **Funções:** adicione em `dot_zshrc.d/80-functions.zsh`.
- **Completions:** salve `_<comando>.zsh` em `dot_zshrc.d/completions/` (já incluído em `fpath` por `dot_zshrc.d/20-completion.zsh`).

### Serviços `systemd` e Usuários

- **Serviços:** edite `.chezmoidata/services.toml` adicionando blocos `[[services.started]]` ou `[[services.stopped]]`. Use `user = true` para unidades de usuário (`systemctl --user`).
- **Usuários:** edite `.chezmoidata/user.toml` adicionando blocos `[[user]]` com `name`, `shell`, `groups` (opcional) e `host` (opcional, para aplicar apenas em um hostname específico).

### Configurações GNOME (`dconf`)

1. Edite `gnome/98-custom-extensions.conf` ou `gnome/99-custom-settings.conf`.
2. Se criar um novo `.conf` em `gnome/`, inclua seu `# arquivo: {{ include "gnome/<arquivo>" | sha256sum }}` e o comando `sudo install` correspondente em `.chezmoiscripts/run_onchange_after_40-gnome-settings.sh.tmpl`.
3. O diretório `gnome` deve permanecer listado em `.chezmoiignore` para não ser copiado para `~/gnome`.

### Novos Scripts em `.chezmoiscripts/`

1. **Nomenclatura:** use `run_once_{before,after}_<NN>-<descricao>.sh.tmpl` para setup único ou `run_onchange_{before,after}_<NN>-<descricao>.sh.tmpl` para tarefas que devem rodar novamente quando houver mudanças.
2. **Disparo por arquivos externos:** quando o script depender de outro arquivo do repositório (como `config.toml` ou arquivos em `gnome/`), adicione um comentário com `{{ include "<caminho>" | sha256sum }}` no topo do script.
3. **Padrão obrigatório:**
   - Cabeçalho `#!/usr/bin/env bash` e guarda `{{ if eq .chezmoi.osRelease.id "fedora" -}}` (quando específico do Fedora).
   - `set -euo pipefail`.
   - Verificação de idempotência antes de baixar ou instalar.
   - Diretórios/arquivos temporários criados com `mktemp` e limpos com `trap cleanup EXIT`.
   - Logs padronizados com `echo "==> ..."`.
   - Quando instalar arquivos em `/opt`, `/usr/local/bin`, `/usr/share/...` ou `/etc`, ajustar permissões, executar `restorecon` (SELinux) se disponível e atualizar caches (`fc-cache`, `gtk-update-icon-cache`, `update-desktop-database`) conforme aplicável.

### Repositórios Externos, Segredos e Arquivos Ignorados

- **Repositórios externos:** declare em `.chezmoiexternal.toml` (`type = "git-repo"`).
- **Segredos e credenciais:** adicione via `chezmoi add --encrypt` (criptografia GPG simétrica configurada em `.chezmoi.toml.tmpl`, gerando arquivos `encrypted_private_...`). Nunca commite segredos em texto plano.
- **Arquivos exclusivos do repositório:** adicione qualquer arquivo de documentação ou apoio que não deva ir para `$HOME` em `.chezmoiignore`.

### Validação Antes de Aplicar

```bash
# Validar sintaxe de um template
chezmoi execute-template < .chezmoiscripts/seu-script.sh.tmpl

# Confirmar arquivos ignorados e gerenciados
chezmoi ignored
chezmoi managed

# Inspecionar diferenças e simular aplicação (dry-run)
chezmoi diff
chezmoi apply -n -v
```