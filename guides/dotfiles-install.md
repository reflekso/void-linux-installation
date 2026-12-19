# Гайд по установке dotfiles

В папке `.config/` репозитория лежат мои конфигурации для:

- Hyprland (`hypr`);
- Waybar (`waybar`);
- Rofi (`rofi`);
- уведомлений (`swaync`);
- меню сетей (`networkmanager-dmenu`);
- меню выключения (`wlogout`);
- терминала (`alacritty`);
- файлового менеджера Dolphin (`dolphinrc`, `kdeglobals`, `gtk-3.0` и цветовая схема `CatppuccinMocha.colors`).

## 1. Установка пакетов

Установите программы, которые используются в конфигах:

```sh
sudo xbps-install -S hyprland Waybar rofi SwayNotificationCenter dmenu networkmanager-dmenu alacritty firefox wlogout dolphin swww awww grim slurp wl-clipboard brightnessctl adwaita-icon-theme
```

- Для отображения иконок в Waybar, Rofi и Dolphin нужен шрифт **JetBrainsMono Nerd Font** — установите подходящий пакет шрифта из репозитория (можно найти через `xbps-query -Rs JetBrains`).
- Тема иконок `breeze` для Dolphin входит в его зависимости, отдельно устанавливать её не нужно.
- `swaync` требует `SwayNotificationCenter`, `networkmanager-dmenu` требует `dmenu` и `rofi`.
- `grim`, `slurp` и `wl-clipboard` нужны для бинда скриншотов (`Super + Print`).
- `awww`/`swww` используются для обоев, `brightnessctl` — для яркости.

## 2. Копирование конфигов

Скопируйте содержимое `.config/` из репозитория в `~/.config/` (предварительно можно сделать резервную копию старых конфигов):

```sh
cp -r .config/* ~/.config/
mkdir -p ~/.local/share/color-schemes
cp .local/share/color-schemes/CatppuccinMocha.colors ~/.local/share/color-schemes/
```

Цветовая схема `CatppuccinMocha.colors` нужна для оформления Dolphin (и других KDE-приложений).

Убедитесь, что скрипт PipeWire исполняемый:

```sh
chmod +x ~/.config/hypr/scripts/pipewire.sh
```

Если у вас уже есть свои конфиги и не хочется их затирать, копируйте папки по отдельности, например:

```sh
cp -r .config/hypr ~/.config/
```

## 3. Настройка путей

Пути к иконкам в `~/.config/wlogout/style.css` относительные (`images/...`), поэтому менять имя пользователя вручную не нужно — файлы просто должны лежать рядом со `style.css` в `~/.config/wlogout/`.

В `~/.config/hypr/hyprland.conf` обои берутся из `~/Pictures/default.png`. Положите туда файл обоев или измените путь в строке `exec-once = awww img ...`.

## 4. Имя Wi-Fi интерфейса в Waybar

В `~/.config/waybar/config.jsonc` в модуле `network` указан конкретный интерфейс — `wlp2s0`. На других системах имя может отличаться, и тогда Waybar не покажет Wi-Fi. Узнайте своё имя интерфейса:

```sh
ip link
```

Имя беспроводного интерфейса обычно начинается с `wl` (например, `wlan0` или `wlp3s0`). Замените `wlp2s0` в `~/.config/waybar/config.jsonc` на своё значение, например:

```sh
sed -i "s/wlp2s0/ВАШ_ИНТЕРФЕЙС/" ~/.config/waybar/config.jsonc
```

## 5. Dolphin

Для Dolphin в репозитории лежат:

- `.config/dolphinrc` — настройки файлового менеджера (цветовая схема, меню, вид);
- `.config/kdeglobals` — цвета KDE, шрифт `JetBrainsMono Nerd Font Mono 10`, иконки `breeze`, стиль `Fusion`;
- `.config/gtk-3.0/gtk.css` и `.config/gtk-3.0/settings.ini` — тёмная палитра для GTK/Qt-диалогов (в `hyprland.conf` включён `QT_QPA_PLATFORMTHEME=gtk3`);
- `.local/share/color-schemes/CatppuccinMocha.colors` — цветовая схема Catppuccin Mocha.

Все они копируются командами из раздела 2. После копирования, если Dolphin был открыт, закройте и запустите его заново (`Super + E`).

### Отключение предпросмотра папок

По умолчанию Dolphin показывает на иконках папок миниатюры лежащих внутри картинок. Чтобы все папки были с одинаковыми иконками:

1. Откройте Dolphin (`Super + E`).
2. В верхнем меню выберите `View` и снимите галочку `Show Previews` (в русской локализации — «Вид → Показывать предпросмотр»).

Эта настройка сохраняется в профиле пользователя, а не в конфигах из репозитория, поэтому на новом ПК её нужно один раз переключить вручную. Там же при необходимости можно скрыть скрытые файлы: `View → Show Hidden Files` или `Ctrl + H`.

## 6. Применение

После копирования перезагрузите систему или перезапустите Hyprland. Если сессия уже запущена, можно перезапустить отдельные компоненты, например:

```sh
pkill waybar; waybar &
swaync-client -rs
```
