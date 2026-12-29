# Переезд с Arch на Debian 13: сначала XFCE, затем niri и Dux Shell

План для **Debian 13 Trixie, amd64** и твоего ноутбука с Intel Meteor Lake. Сначала установи Debian с XFCE, затем подготовь niri из работающего XFCE. Сохрани XFCE в качестве запасной сессии, пока не проверишь niri. Версии ниже сверены 29 декабря 2026 года; по ссылкам на релизы бери свежую стабильную сборку.

Перед запуском установщика прочитай [разметку диска и установку GRUB](#7-замена-ubuntu-разметка-диска-и-grub).

## 1. До переустановки: что сохранить с Arch

- [ ] `~/.dotfiles` или доступ к [репозиторию dotfiles](https://github.com/Zizu-oswald/my-dotfiles). Сохрани отдельно `~/.zshrc.local`, если он есть.
- [ ] **`~/.config/dms/` и `~/.config/niri/dms/` целиком.** В dotfiles есть основной `config.kdl`, но пяти подключаемых файлов Dux в репозитории нет. Среди них настройки монитора и бинды для панели, настроек и дока.
- [ ] `~/.config/mimeapps.list`, настройки `~/.config/wiremix/`, `~/.config/opencode/`, темы, обои и шрифты. Dux использует `~/.config/dms/themes/flexoki/theme.json`; если имя пользователя изменится, проверь абсолютные пути в `settings.json`.
- [ ] Профили Zen и Helium, базы KeePassXC, настройки VPN, документы и проекты. Для PostgreSQL сделай дамп; для Docker сохрани Compose-файлы и данные нужных volumes. Если нужен прежний ZRAM, сохрани `/etc/systemd/zram-generator.conf`.

## 2. Установить Debian с XFCE

- [ ] В установщике Debian выбери **Xfce** и **стандартные системные утилиты**. Войди в XFCE и проверь интернет, звук, тачпад и яркость.
- [ ] Убедись, что `sudo` доступен твоему пользователю. Далее выполняй команды из терминала XFCE.
- [ ] Проверь, что у источников Debian есть `non-free-firmware`. Для этого ноутбука пригодятся `intel-microcode`, `firmware-iwlwifi`, `firmware-intel-graphics`, `firmware-sof-signed`, `mesa-vulkan-drivers` и `intel-media-va-driver`. Часть уже может быть установлена. Для более свежего ядра, Mesa и прошивки графики используй [trixie-backports](https://backports.debian.org/Instructions/).

```bash
sudo apt update
sudo apt upgrade
sudo apt install git stow zsh curl wget ca-certificates gnupg \
  build-essential unzip zip xdg-utils xdg-user-dirs dbus-user-session
```

Для niri установи компоненты ниже. APT сам пропустит уже установленные с XFCE пакеты. Если XFCE использует PulseAudio, установка `pipewire-audio` может заменить его на `pipewire-pulse`. После этого перелогинься и проверь звук ещё в XFCE.

```bash
sudo apt install network-manager bluez wireplumber pipewire-audio \
  brightnessctl playerctl wl-clipboard xclip \
  xdg-desktop-portal-gnome xdg-desktop-portal-gtk gnome-keyring nautilus \
  papirus-icon-theme fonts-noto-color-emoji

sudo apt install fd-find ripgrep file ffmpeg 7zip jq poppler-utils \
  resvg imagemagick python3 python3-venv
```

- `network-manager` даёт `nmtui` для **Mod+Shift+N**, `wireplumber` — `wpctl` для громкости, `playerctl` — команды для медиаклавиш. Если сеть уже работает в XFCE, менять её настройки ради niri не нужно.
- `wl-clipboard` нужен истории буфера по **Super+P**; `xclip` вызывает бинд `Y` в режиме копирования tmux.
- Порталы нужны для демонстрации экрана и файловых диалогов. XFCE использует Thunar; в штатной конфигурации niri диалог файлов GNOME Portal использует Nautilus. Если хочешь обойтись без Nautilus, [выбери GTK для `FileChooser`](https://niri-wm.github.io/niri/Important-Software.html#portals).
- `ffmpeg`, `7zip`, `jq`, `poppler-utils`, `resvg` и `imagemagick` нужны для превью и архивов в Yazi. `orca` поставь, если пользуешься экранным диктором по **Super+Alt+S**.

## 3. Из XFCE установить niri и Dux Shell

Подключи **оба стабильных репозитория для Debian 13** (`dux-repo` и `dms`) по [официальной инструкции Dux Labs](https://duxlabs.dev/docs/dms/installation). Затем:

```bash
sudo apt update
apt-cache policy niri dms xwayland-satellite
sudo apt install niri dms
```

В этих репозиториях проверены **niri 26.04, DMS 2.2.1 и Xwayland Satellite 0.8.3** — те же версии, что были у тебя на Arch. `niri` подтянет Xwayland Satellite; `dms` — свой Qt runtime, Cava, Matugen и Dux Search. Отдельный Quickshell для DMS 2.2.1 не нужен.

XFCE и niri используют **отдельные сессии**. Устанавливать niri можно из XFCE, а для первого полноценного запуска выйди из XFCE и выбери **Niri** в меню сеансов LightDM. Если пункта нет или вход возвращает на экран логина, переключись на свободную консоль (**Ctrl+Alt+F3**), войди и запусти:

```bash
niri-session
```

Не запускай для этой проверки просто `niri` из окна терминала XFCE: так не проверишь обычную сессию и запуск её порталов. Для первого входа оставь LightDM; если позже захочешь тот же экран входа, что на Arch, отдельно поставь [Ly](https://codeberg.org/fairyglade/ly).

## 4. Программы, для которых важны свежие версии

Сначала поставь хотя бы **Kitty и Fuzzel**, чтобы в первой сессии niri были рабочие терминал и лаунчер. Бери релизы `amd64` / `x86_64`. Для программ, которые вызываются хоткеями, проверь их наличие в `PATH` уже **в сессии niri**. Например, на системном уровне можно использовать `/usr/local/bin`; одного изменения `PATH` в `.zshrc` для графической сессии недостаточно.

| Программа | Откуда устанавливать |
|---|---|
| **Kitty** | [Официальная бинарная сборка](https://sw.kovidgoyal.net/kitty/binary/). На Arch **0.51.1**, в Trixie **0.41.1**. Нужен для **Mod+Enter** и хоткеев, запускающих программы в терминале. |
| **Fuzzel** | [Стабильный релиз Codeberg](https://codeberg.org/dnkl/fuzzel/releases). На Arch **1.15.1**, в Trixie **1.12.0**: `--match-mode=fzf` есть, но у Debian-версии, например, не документирован `selection-radius` из твоей темы. Нужен для **Mod+D** и **Super+P**. |
| **Neovim** | [Официальный `nvim-linux-x86_64.tar.gz`](https://github.com/neovim/neovim/releases/latest), при проверке **0.13.0**. В Trixie **0.10.4**, а [LazyVim требует ≥ 0.11.2](https://github.com/LazyVim/LazyVim). При установке из архива оставь каталог Neovim целиком и добавь его `bin` в `PATH` либо сделай ссылку на `bin/nvim`. |
| **Tree-sitter CLI** | [Официальный `tree-sitter-linux-x64.gz`](https://github.com/tree-sitter/tree-sitter/releases/latest). Поставь распакованный бинарник под именем `tree-sitter`. В Trixie **0.22.6**, для ветки `main` твоего `nvim-treesitter` нужен **≥ 0.26.1**. Компилятор C идёт в `build-essential`. |
| **Yazi** | [Стабильный APT-репозиторий проекта](https://yazi-rs.github.io/docs/installation/#apt), на момент проверки **26.9.1**. Нужен для **Super+Y** и функции `y` в Zsh. |
| **ClipHist** | [Официальный Linux amd64 бинарник](https://github.com/sentriz/cliphist/releases/latest). На Arch **0.7.0**, в Trixie **0.5.0**. Команда должна называться `cliphist`. |
| **Bluetui и Wiremix** | [Bluetui](https://github.com/pythops/bluetui/releases/latest) — готовый Linux x86_64 бинарник для **Mod+N**. [Wiremix](https://github.com/tsowell/wiremix#manual-installation) для **Mod+M** — `cargo install --locked wiremix` со свежим Rust через rustup и пакетами `libpipewire-0.3-dev pkg-config clang`. |
| **keyd** | [Релиз проекта](https://github.com/rvaiya/keyd/releases/latest). У тебя вручную установлен **2.6.0**, в Trixie **2.5.0**. Конфиг переназначает Caps/Alt/Meta и добавляет Vim-слой на пробеле. |
| **fzf** | [Официальный `.deb` amd64](https://github.com/junegunn/fzf/releases/latest), при проверке **0.77.0**. Debian-версия **0.60.3** уже совместима с `fzf --zsh`, если важна совместимость, а не самый свежий релиз. |
| **tmux** | [Стабильный релиз 3.8a](https://github.com/tmux/tmux/releases/latest) — версия как на Arch. В `trixie-backports` есть **3.7c**, если предпочтительнее обновляться через APT. |
| **bat, eza, zoxide, fastfetch, lazygit** | [bat](https://github.com/sharkdp/bat/releases/latest), [eza](https://github.com/eza-community/eza/releases/latest), [zoxide](https://github.com/ajeetdsouza/zoxide/releases/latest), [fastfetch](https://github.com/fastfetch-cli/fastfetch/releases/latest), [lazygit](https://github.com/jesseduffield/lazygit/releases/latest). Все пять есть в Debian, но версии из релизов новее. |

У локальных `.deb` можно разрешить зависимости через `sudo apt install ./имя-файла.deb`. Ручные бинарники без собственного репозитория надо обновлять отдельно.

**Проверь имена команд в конфигах:**

- `exa`: алиасы `ls`, `la`, `l` используют это имя. Если установлен только `eza`, замени `exa` на `eza` в `.zshrc` или сделай ссылку `~/.local/bin/exa` на `eza`.
- `fd`: пакет `fd-find` обычно предоставляет `fdfind`. `.zshrc` это уже учитывает; для остальных утилит можно сделать ссылку `~/.local/bin/fd` на `/usr/bin/fdfind`.
- `bat`: если Debian-пакет предоставляет только `batcat`, сделай ссылку `~/.local/bin/bat` на `batcat`. `install.sh` проверяет имя `bat`.

## 5. Восстановить конфиги и проверить niri

1. Установи [JetBrainsMono Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/latest) для Kitty и Powerlevel10k. Для остального оформления пригодятся CommitMono Nerd Font, Terminus (`fonts-terminus`) и Microsoft Core Fonts (`ttf-mscorefonts-installer` из `contrib`), если ими пользуешься. В Dux выбран Google Sans Flex; установи его отдельно, если хочешь именно этот шрифт. Пользовательские шрифты можно положить в `~/.local/share/fonts/` и обновить кеш через `fc-cache -f`.
2. Клонируй dotfiles в `~/.dotfiles`. Перед `./install.sh` проверь конфликты с файлами, уже созданными Debian/XFCE, например `~/.bashrc`, `~/.bash_profile` и `~/.zshrc`. Конфликтующие файлы перенеси в резервную копию. Скрипт установит Oh My Zsh, Powerlevel10k и плагины Zsh/tmux; затем можно выбрать Zsh через `chsh -s "$(command -v zsh)"`.
3. Восстанови `~/.config/dms/` и `~/.config/niri/dms/`. Подключи `~/.dotfiles/other/niri/config.kdl` как `~/.config/niri/config.kdl`, как описано в `README.md`. Сохрани стартовый конфиг, если он уже создан. Если монитор изменился, проверь режим в `~/.config/niri/dms/outputs.kdl` — сейчас там ноутбучный `eDP-1`, `2880x1620@120.002`, масштаб `1.75`.
4. Настрой автозапуск Dux командой `dms systemd enable --compositor niri`, если установщик его ещё не настроил. Это привяжет запуск к сессии niri. С готовыми конфигами из Arch повторно генерировать конфиг через `dms setup` не требуется.
5. Подключи `~/.dotfiles/other/keyd/default.conf` как `/etc/keyd/default.conf` по `README.md`. Включи `sudo systemctl enable --now keyd`, когда готов к переназначению клавиш: оно действует системно, в том числе в XFCE и TTY.
6. Выполни `niri validate`, затем выйди из XFCE и запусти сессию niri. Проверь `dms doctor`, `niri msg outputs`, `wpctl status` и `:checkhealth` в Neovim. Из хоткеев проверь **Mod+Enter**, **Mod+D**, **Mod+N**, **Mod+Shift+N**, **Mod+M**, **Super+P**, **Super+Y**, блокировку и медиаклавиши. Если пользуешься видеосвязью, проверь демонстрацию экрана. Пока всё это не работает, оставь XFCE доступным через меню сеансов.

## 6. Остальные программы с Arch

Их можно ставить и настраивать в XFCE: потом они будут доступны в niri под тем же пользователем.

| Категория | Что ставить и откуда |
|---|---|
| **Браузеры** | [Zen](https://docs.zen-browser.app/guides/install-linux) — официальный tarball, если хочешь сохранить привычные профили и открытие файлов из Yazi. [Helium](https://helium.computer/download) — официальный APT-репозиторий, пакет `helium-bin`. Проверь наличие команд `zen-browser` и `helium-browser`, которые прописаны в Yazi. |
| **Графика, документы и видео** | Из [Flathub](https://flathub.org/): **Blender, GIMP, Inkscape, Gwenview, Okular, Loupe, VLC, ONLYOFFICE**. **Pinta** там же: она указана в `yazi.toml`, хотя на Arch пакет не установлен. Для Flathub сначала установи `flatpak` через APT и [добавь Flathub](https://flathub.org/setup/Debian). |
| **Связь, файлы и пароли** | Из Flathub: **Telegram Desktop, LocalSend, KeePassXC, Zoom**. |
| **VPN, флешки и сети** | [AmneziaVPN](https://docs.amnezia.org/documentation/installing-app-on-linux/) — Linux-установщик; [Happ](https://github.com/Happ-proxy/happ-desktop/releases) — Linux x64 `.deb`; [balenaEtcher](https://etcher.balena.io/) — официальный Linux-релиз; **Cisco Packet Tracer** — Linux `.deb` из [Cisco Skills for All](https://skillsforall.com/). |
| **Серверы и базы** | [Docker CE](https://docs.docker.com/engine/install/debian/) с `docker-buildx-plugin` и `docker-compose-plugin`; [PGDG](https://www.postgresql.org/download/linux/debian/) с `postgresql-18` для текущей ветки; **DBeaver** — [официальный `.deb`](https://dbeaver.io/download/) или Flathub; **Apache** — `apache2` из Debian. |
| **Разработка** | **OpenCode V2** — [официальный установщик](https://opencode.ai/docs/) или `npm install -g @opencode/cli`. **Node.js/npm** — поддерживаемая ветка с [nodejs.org](https://nodejs.org/en/download); **Go** — [go.dev](https://go.dev/dl/); **.NET SDK 11** — по [инструкции Microsoft для Debian 13](https://learn.microsoft.com/dotnet/core/install/linux-debian). .NET 8 ставь отдельно, если нужен старым проектам. Go, .NET и компилятор C также нужны твоим дополнениям LazyVim. |
| **Питание, печать и сканирование** | Из `trixie-backports`: `tlp tlp-pd tlp-rdw` (**1.10.2** на момент проверки); для **1.11.0** см. [пакеты разработчика](https://download.linrunner.de/packages/). Установка TLP заменяет `power-profiles-daemon`, если он установлен в XFCE. **TLPUI** — Flathub. Печать: `cups cups-filters system-config-printer hplip`; для HP при необходимости `hp-plugin`, для **Pantum M6500W** — Linux-драйвер Pantum. Сканирование: `simple-scan sane-airscan`. |
| **Утилиты и совместимость** | Из APT: `btop htop pulsemixer grim slurp swayimg cmatrix vim-gtk3 nano tree wget traceroute lsscsi smartmontools at povray pipx`. Свежий **Wine** — [WineHQ](https://www.winehq.org/), пакет `winehq-stable`. ZRAM, если используешь: `systemd-zram-generator` и сохранённый `/etc/systemd/zram-generator.conf`. |

**После установки GUI-программ:** Flatpak-приложения обычно запускаются через `flatpak run <ID>`. Если поставишь так GIMP, Inkscape, Gwenview, Okular или Pinta, обнови команды открытия в `~/.config/yazi/yazi.toml`. Восстанови приложения по умолчанию для HTML, PDF и картинок с учётом новых имён `.desktop`-файлов.

Waybar, Dunst, Wofi, Swaylock, Swayidle и Hyprland Portal не нужны для этой сессии: панель, уведомления и блокировку даёт Dux; лаунчер и история буфера в твоих биндах используют Fuzzel. Компоненты XFCE можно оставить для самой сессии XFCE.

## 7. Замена Ubuntu: разметка диска и GRUB

**Да, установщик Debian сам поставит новый GRUB в режиме UEFI.** Сейчас ноутбук загружается через запись `Ubuntu`, а её EFI-конфиг ищет `/boot/grub/grub.cfg` на разделе Ubuntu. После удаления этого раздела старая запись в UEFI и файлы `EFI/ubuntu` могут остаться, но рассчитывать на старое меню GRUB уже нельзя. Debian создаст свою запись в UEFI на том же EFI-разделе.

### Какие разделы использовать

Проверено из работающего Arch: диск **`/dev/nvme0n1`**, а UUID в конфиге Ubuntu GRUB совпадает с UUID `nvme0n1p6`.

| Сейчас | Что делать в установщике |
|---|---|
| **`nvme0n1p1`**, FAT32, 260 MiB, метка `SYSTEM` | Использовать как существующий **EFI System Partition** (`/boot/efi`), **без форматирования**. На нём уже есть загрузчик Windows, и сюда же установится Debian GRUB. |
| **`nvme0n1p2`–`p5`** | Оставить как есть: это разделы Windows и восстановления. `p5` тоже FAT, но EFI-раздел для этой установки — **`p1`**. |
| **`nvme0n1p6`**, ext4, **481,2 GB / 448,2 GiB** | Это раздел, на который ссылается Ubuntu GRUB. После резервной копии удали **только его** и создай в освободившемся месте разделы Debian и общих данных. У него сейчас GPT-тип «EFI System», хотя внутри ext4; ориентируйся на номер, размер и файловую систему. |
| **`nvme0n1p7`**, ext4, **210,8 GiB** | Это корень Arch (`/`). Оставить как есть. |

1. Загрузи установочную флешку Debian **в режиме UEFI**. В разделе разметки выбери **«Вручную»**. Перед удалением сверь номер и размер старого раздела Ubuntu; перед записью изменений проверь, что установщик не собирается форматировать EFI, Arch, Windows или разделы восстановления.
2. В месте, освободившемся после удаления Ubuntu, создай **`150 GB` ext4** с точкой монтирования **`/`** — под Debian, программы и его собственный `/home`.
3. Там же создай **`300 GB` ext4**, метка `SHARED`, точка монтирования **`/data`** (в установщике можно ввести свою точку монтирования). Если установщик не предлагает её задать, подключи этот раздел после установки по инструкции ниже. **300 GB — размер раздела; доступное место после форматирования будет немного меньше.**
4. При вводе **`150 GB` и `300 GB`** в десятичных единицах от старого раздела останется около **31 GB** свободного места. Если хочешь именно **150 GiB** под Debian, из того же места на общий раздел хватит примерно **298 GiB**, а не 300 GiB. [Установщик Debian принимает и `GB`, и `GiB`](https://www.debian.org/releases/trixie/amd64/ch06s03.en.html#di-partition).
5. На этапе [установки загрузчика](https://www.debian.org/releases/trixie/amd64/ch06s03.en.html#di-make-bootable) согласись на **установку GRUB**. После перезагрузки при необходимости выбери **`debian`** в меню UEFI. Старую запись `Ubuntu` можно оставить до проверки загрузки Debian, Arch и Windows.

Если Arch не появится в меню GRUB, в **Debian** установи `os-prober`, выставь `GRUB_DISABLE_OS_PROBER=false` в `/etc/default/grub` и пересобери меню:

```bash
sudo apt install os-prober
sudoedit /etc/default/grub
sudo os-prober
sudo update-grub
```

Автообнаружение не гарантировано. Если Debian не найдёт Arch, раздел Arch всё равно останется на диске: с установочной флешки Arch можно восстановить для него отдельную запись UEFI. Windows уже имеет собственную запись `Windows Boot Manager` на `p1`.

### Как подключить `/data` и в Debian, и в Arch

В Debian выполни `lsblk -f` и найди **UUID файловой системы** нового ext4-раздела по метке `SHARED`. Если установщик уже добавил его в `/etc/fstab` с точкой монтирования `/data`, второй записи в Debian не создавай. В Arch сделай такую же точку монтирования и пропиши тот же UUID; в Debian выполни это тоже, если установщик не подключил раздел:

```bash
sudo mkdir -p /data
sudoedit /etc/fstab
```

Строка для `/etc/fstab` (замени `UUID_РАЗДЕЛА` фактическим UUID):

```fstab
UUID=UUID_РАЗДЕЛА  /data  ext4  defaults  0  2
```

В каждой системе проверь монтирование:

```bash
sudo systemctl daemon-reload
mountpoint -q /data || sudo mount /data
findmnt --mountpoint /data
```

На Arch у пользователя `ivan` сейчас **UID 1000 и GID 1000**. Проверь `id` в Debian. Если числа совпадают, после успешного монтирования выполни **один раз** в любой из систем от своего обычного пользователя:

```bash
sudo chown "$(id -u):$(id -g)" /data
```

Тогда сможешь создавать и менять файлы в `/data` из обеих систем. Если UID/GID отличаются, настрой права через общую группу с одинаковым числовым GID. Держи в `/data` документы, проекты и медиа; настройки приложений оставь в отдельных домашних каталогах Debian и Arch.
