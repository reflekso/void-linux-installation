# Установка различных пакетов

Гайд описывает установку и базовую настройку приложений после первого запуска Hyprland.

## 1. Первый запуск Hyprland

После первого запуска откройте терминал прописанным биндом. Возможно, снова потребуется подключиться к интернету через `wpa_supplicant`, как описано в [гайде по установке Void Linux](/guides/void-install.md).

Для удобства можно сразу настроить бинды в `~/.config/hypr/hyprland.conf` — пример конфигурации есть в репозитории.

## 2. NetworkManager

Заменим `wpa_supplicant` на `NetworkManager`. Установите пакет:

```sh
sudo xbps-install -S NetworkManager
```

Удалите `wpa_supplicant` и `dhcpcd` из автозапуска:

```sh
sudo sv down wpa_supplicant
sudo rm /var/service/wpa_supplicant
sudo sv down dhcpcd
sudo rm /var/service/dhcpcd
```

Добавьте пользователя в группу `network` и перезагрузитесь:

```sh
sudo usermod -aG network $USER
sudo reboot
```

После перезапуска проверьте работу:

```sh
sv status NetworkManager
nmcli general status
```

Подключение к Wi-Fi:

```sh
nmcli device wifi rescan
nmcli device wifi list
nmcli device connect Имя_Сети password Пароль
ping google.com
```

## 3. Firefox

Установите браузер:

```sh
sudo xbps-install -S firefox
```

При желании добавьте бинд в `~/.config/hypr/hyprland.conf`:

```conf
$browser = firefox
bind = SUPER, B, exec, $browser
```

## 4. Обои рабочего стола (swww / awww)

Установите менеджер обоев:

```sh
sudo xbps-install -S swww awww
```

Скачайте обои и установите их командой:

```sh
awww img /путь/к/обоям.png
```

Чтобы обои запускались автоматически, добавьте в `~/.config/hypr/hyprland.conf` и отключите стандартные обои Hyprland:

```conf
misc {
    force_default_wallpaper = 0
}

exec-once = awww-daemon
exec-once = awww img /путь/к/обоям.png
```

## 5. Файловый менеджер Dolphin

Установите `dolphin`:

```sh
sudo xbps-install -S dolphin
```

Добавьте бинд в `~/.config/hypr/hyprland.conf`:

```conf
$filemanager = dolphin

bind = SUPER, E, exec, $filemanager
```

## 6. Waybar

Установите `Waybar` (имя пакета в репозитории — с заглавной буквы):

```sh
sudo xbps-install -S Waybar
```

Проверьте работу, запустив `waybar` в терминале. Затем добавьте автозапуск и бинд на перезапуск в `~/.config/hypr/hyprland.conf`:

```conf
exec-once = waybar

bind = SUPER, R, exec, pkill waybar; waybar &
```

При необходимости скопируйте стандартный конфиг и отредактируйте его под себя:

```sh
mkdir -p ~/.config/waybar
cp -r /etc/xdg/waybar/* ~/.config/waybar/
```

## 7. Rofi — лаунчер приложений

Установите `rofi`:

```sh
sudo xbps-install -S rofi
```

Добавьте бинд для запуска в режиме `drun`, чтобы отображались все приложения:

```conf
$launcher = rofi -show drun

bind = SUPER, D, exec, $launcher
```

## 8. networkmanager-dmenu

Установите `dmenu` и `networkmanager-dmenu`:

```sh
sudo xbps-install -S dmenu networkmanager-dmenu
```

Добавьте бинд в `~/.config/hypr/hyprland.conf`:

```conf
bind = SUPER, W, exec, networkmanager_dmenu
```

## 9. Курсор

Установите тему курсора `Adwaita`:

```sh
sudo xbps-install -S adwaita-icon-theme
```

Пропишите переменные в `~/.config/hypr/hyprland.conf`:

```conf
env = XCURSOR_THEME,Adwaita
env = XCURSOR_SIZE,20
env = HYPRCURSOR_THEME,Adwaita
env = HYPRCURSOR_SIZE,20
```

После перезагрузки курсор станет стандартным. Если нужно применить тему в текущей сессии:

```sh
hyprctl setcursor Adwaita 20
```

Но лучше перезагрузиться: возможны проблемы и подтормаживание.

## 10. Mullvad VPN

Установите `.deb` пакет с GitHub Mullvad VPN (если сайт не открывается, пакет можно найти в GitHub-релизах).

Сначала установите необходимые пакеты:

```sh
sudo xbps-install -Sy binutils tar xz zstd curl openresolv
```

Распакуйте пакет во временную папку:

```sh
mkdir -p /tmp/mullvad-unpack
cp ~/Downloads/Пакет_mullvad.deb /tmp/mullvad-unpack/mullvad.deb
cd /tmp/mullvad-unpack

ar x mullvad.deb
sudo tar -xvf data.tar.* -C /
```

После распаковки выдайте права SUID для утилиты раздельного туннелирования и удалите временную папку:

```sh
sudo chmod u+s /usr/bin/mullvad-exclude
cd ~ && rm -rf /tmp/mullvad-unpack
```

Создайте каталоги для службы `mullvad-daemon`:

```sh
sudo mkdir -p /etc/sv/mullvad-daemon/log /var/log/mullvad-daemon
```

Запишите скрипт запуска службы:

```sh
sudo tee /etc/sv/mullvad-daemon/run > /dev/null <<'EOF'
#!/bin/sh
exec 2>&1
sv check dbus >/dev/null || exit 1
exec /usr/bin/mullvad-daemon -v --disable-stdout-timestamps
EOF
sudo chmod +x /etc/sv/mullvad-daemon/run
```

Запишите скрипт логирования:

```sh
sudo tee /etc/sv/mullvad-daemon/log/run > /dev/null <<'EOF'
#!/bin/sh
exec svlogd -tt /var/log/mullvad-daemon
EOF
sudo chmod +x /etc/sv/mullvad-daemon/log/run
```

Активируйте службу:

```sh
sudo ln -s /etc/sv/mullvad-daemon /var/service/
```

Проверьте статус — должен быть `run`:

```sh
sudo sv status mullvad-daemon
```

Теперь Mullvad можно открывать через меню приложений или из терминала:

```sh
"/opt/Mullvad VPN/mullvad-vpn"
```

## 11. SwayNotificationCenter

Установите сервис уведомлений:

```sh
sudo xbps-install -S SwayNotificationCenter
```

Добавьте автозапуск и бинд в `~/.config/hypr/hyprland.conf`:

```conf
exec-once = swaync

bind = SUPER, N, exec, swaync-client -t -sw
```
