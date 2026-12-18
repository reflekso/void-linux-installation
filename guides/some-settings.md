# Дополнительные настройки системы и программ

Здесь собраны разные дополнительные настройки, которые могут пригодиться после установки системы. Они не обязательны для базовой работы, но заметно упрощают жизнь: подключение к GitHub, синхронизация времени и загрузка второй системы.

## 1. Подключение к GitHub

Установите `git` и `openssh`:

```sh
sudo xbps-install -S git openssh
```

Настройте данные пользователя Git:

```sh
git config --global user.name "Ваше Имя"
git config --global user.email "ваш_email@example.com"
```

Создайте SSH-ключ:

```sh
ssh-keygen -t ed25519 -C "ваш_email@example.com"
```

Запустите `ssh-agent` и добавьте ключ (passphrase можно не задавать — просто нажмите Enter):

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Скопируйте публичный ключ и добавьте его в GitHub:

```sh
cat ~/.ssh/id_ed25519.pub
```

Проверьте подключение:

```sh
ssh -T git@github.com
```

## 2. Настройка времени (chrony)

Установите `chrony`:

```sh
sudo xbps-install -S chrony
```

Включите службу `chronyd` (именно `chronyd`, не `chrony`):

```sh
sudo ln -s /etc/sv/chronyd /var/service/
```

Подождите запуск и проверьте статус:

```sh
sleep 3
sv status chronyd
```

Принудительно выставьте время сразу (опционально):

```sh
sudo chronyc makestep
```

Только после того как время верное, запишите его в RTC:

```sh
sudo hwclock -w
```

## 3. Добавление Windows в GRUB

Установите `os-prober`:

```sh
sudo xbps-install -S os-prober
```

В `/etc/default/grub` раскомментируйте или добавьте строку:

```conf
GRUB_DISABLE_OS_PROBER=false
```

Примонтируйте загрузочный раздел Windows и найдите системы:

```sh
sudo os-prober
```

Сгенерируйте новую конфигурацию GRUB:

```sh
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Перезагрузите систему — пункт Windows появится в меню GRUB.