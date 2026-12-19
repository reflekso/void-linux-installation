# Гайд по установке Void Linux (Hyprland)

Материал ниже описывает установку и настройку Void Linux с Hyprland до первого входа в графическую сессию Hyprland; создание загрузочноного носителя, настройка в void-installer, настройка приложений после первого запуска здесь не рассматривается.

## 1. Подготовка

Устанавливается базовый образ Void Linux на glibc (`base`).

## 2. Загрузка с установочного образа

После загрузки войдите в систему как `root`. Стандартный пароль: `voidlinux`.

### 2.1. Подключение к интернету

Сначала проверьте состояние беспроводного адаптера и доступные интерфейсы. Если адаптер заблокирован, разблокируйте его. Затем поднимите интерфейс, создайте конфигурацию `wpa_supplicant`, запустите её, получите адрес через `dhcpcd` и проверьте соединение.

```sh
rfkill                         # если заблокирован адаптер — rfkill unblock <adapter>
ip a                           # список доступных интерфейсов и их статус
ip link set <device name> up
wpa_passphrase '<ssid>' '<password>' > /etc/wpa_supplicant/wpa_supplicant.conf
wpa_supplicant -B -i <device name> -c /etc/wpa_supplicant/wpa_supplicant.conf
dhcpcd
ping google.com
```

Вместо `<device name>`, `<ssid>` и `<password>` подставьте свои значения.

### 2.2. Установка системы через `void-installer`

Запустите `void-installer` и выполните базовую настройку: время, пользователь и остальные параметры установки.

При создании пользователя добавьте его в группы `wheel floppy audio video cdrom optical network kvm input users xbuilder`. Это можно сделать как в самом установщике, так и позже, например командой:

```sh
usermod -aG wheel,floppy,audio,video,cdrom,optical,network,kvm,input,users,xbuilder <username>
```

После завершения установщик обновит пакеты, установит систему и предложит перезагрузить компьютер.

## 3. Первый вход в установленную систему

После перезагрузки войдите под `root` — так будет удобнее на первом этапе. Интернет может потребоваться подключить заново, как описано в разделе 2.1.

Обновите пакеты (возможно сначала потребуется обновить сам `xbps`, тогда вводим команду `xbps-install -u xbps`):

```sh
xbps-install -Su
```

Подключите дополнительные репозитории Void:

```sh
xbps-install -S void-repo-multilib void-repo-multilib-nonfree void-repo-nonfree
```

Если потребуется сменить зеркало, можно установить `xmirror` и запустить его с `sudo`: интерфейс там интуитивно понятный.

Для удобства поставьте `nano`:

```sh
xbps-install -S nano
```

Чтобы редактор по умолчанию использовал отступ в 4 пробела, добавьте в `~/.nanorc`:

```ini
set tabsize 4
set tabstospaces
```

## 4. Установка Hyprland

### 4.1. Подключение стороннего зеркала

Пакеты Hyprland нет в официальных репозиториях, поэтому добавляется зеркало с GitHub. Используйте его на свой страх и риск: автор гайда не несёт ответственности за последствия применения стороннего репозитория. Перед использованием рекомендуется ознакомиться с [репозиторием](https://github.com/Event-Horizon-VL/blackhole-vl) и самостоятельно оценить доверие к источнику.

Откройте конфигурационный файл `xbps`:

```sh
nano /etc/xbps.d/hyprland-void.conf
```

Добавьте в него только одну строку:

```conf
repository=https://mirror.black-hole.dev/x86_64/
```

После этого синхронизируйте базу пакетов:

```sh
xbps-install -Su
```

### 4.2. Установка пакетов

Установите Hyprland и сопутствующие компоненты. В конце списка указан `alacritty` — при желании его можно заменить на другой терминал:

```sh
xbps-install -S hyprland hyprland-protocols hyprlang hyprcursor hyprutils aquamarine xdg-desktop-portal-hyprland xorg-server-xwayland xorg-minimal wayland wayland-protocols dbus seatd polkit mesa meson mesa-dri noto-fonts-ttf alacritty pipewire elogind
```

Если у вас видеокарта NVIDIA, лучше дополнительно установить пакеты `nvidia` и `nvidia-libs-32bit`:

```sh
xbps-install -S nvidia nvidia-libs-32bit
```

### 4.3. Сервис `seatd`

Добавляем пользователя в группу, а также создаем ссылку на автозапуск сервиса:

```sh
usermod -aG_seatd <имя_пользователя>
ln -s /etc/sv/seatd /var/service/
```

Памятка по работе с сервисами в Void Linux:

- все действия выполняются через `sudo`;
- добавить сервис в автозапуск: `ln -s /etc/sv/название_сервиса /var/service/`;
- удалить сервис из автозапуска: `rm /var/service/название_сервиса`;
- статус сервиса: `sv status имя_сервиса`;
- запуск сервиса: `sv start имя_сервиса`;
- остановка сервиса: `sv stop имя_сервиса`;
- перезапуск сервиса: `sv restart имя_сервиса`;
- перезагрузка конфигурации сервиса: `sv reload имя_сервиса`.

Также добавьте в автозапуск `dbus` и `polkit`:

```sh
ln -s /etc/sv/dbus /var/service/
ln -s /etc/sv/polkitd /var/service/
```

### 4.4. Перезагрузка и переменные окружения

Перезагрузитесь и войдите под созданного пользователя, не под `root`.

После загрузки важно прописать переменную `XDG_RUNTIME_DIR`, иначе будет возникать ошибка. Откройте `~/.bash_profile` и добавьте туда:

```bash
if test -z "$XDG_RUNTIME_DIR"; then
    if test! -d "XDG_RUNTIME_DIR"; then
        mkdir $XDG_RUNTIME_DIR
        chown $USER:$USER $XDG_RUNTIME_DIR
    fi
    export XDG_RUNTIME_DIR="/run/user/$(id -u $USER)"
fi
```

### 4.5. Настройка PipeWire

Без PipeWire Hyprland не будет нормально работать: даже если пакет установится автоматически, запуск всё равно нужно подготовить вручную.

Создайте каталог для конфигурации PipeWire:

```sh
sudo mkdir -p /etc/pipewire/pipewire.conf.d
```

Добавьте в него символические ссылки на примеры конфигураций:

```sh
sudo ln -s /usr/share/examples/wireplumber/10-wireplumber.conf /etc/pipewire/pipewire.conf.d
sudo ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf /etc/pipewire/pipewire.conf.d
```

Создайте отдельный скрипт запуска — например, в каталоге конфигурации Hyprland:

```sh
mkdir -p ~/.config/hypr/scripts
nano ~/.config/hypr/scripts/pipewire.sh
```

Содержимое скрипта:

```bash
#!/bin/bash
check_and_start() {
    if! pgrep -x "" >/dev/null; then
        echo "Starting ..."
        sleep 1 && &
    else
        echo " is already running"
    fi
}
check_and_start "pipewire" "/usr/bin/pipewire"
```

Добавьте скрипт в автозапуск Hyprland. Откройте конфигурацию:

```sh
nano ~/.config/hypr/hyprland.conf
```

И добавьте строку:

```confУстанавливаем минимальный вариант xorg-minimal, который дополняем mesa, mesa-dri, meson, polkit
exec-once = ~/.config/hypr/scripts/pipewire.sh
```

### 4.6. Автозапуск графической сессии и бинд терминала

Для удобства можно настроить автоматический запуск сессии Hyprland сразу после авторизации. Добавьте в `~/.bash_profile`:

```bash
if shopt -q login_shell; then
    [[ -f ~/.bashrc ]] && source ~/.bashrc
    [[ -t 0 && $(tty) == /dev/tty1 &&! $DISPLAY ]] && dbus-run-session start-hyprland
else
    exit 1 # Somehow this is a non-bash or non-login shell
fi
```

Также можно добавить бинд для открытия терминала, чтобы продолжить настройку уже внутри Hyprland. В `~/.config/hypr/hyprland.conf` добавьте переменную и привязку (в примере — Super + Enter, терминал `alacritty`):

```conf
$terminal = alacritty
bind = SUPER, Return, exec, $terminal
```

### 4.7. Перед первым запуском

Перезагрузитесь и войдите под обычным пользователем:

```sh
sudo reboot
```

На этом подготовка закончена: следующий шаг в исходном гайде — первый запуск Hyprland и установка различных пакетов, но он сюда уже не входит.
