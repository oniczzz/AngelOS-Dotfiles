# Форк AngelOS-Dotfiles без ангела и сердечек

Это форк [MixaDoDs/AngelOS-Dotfiles](https://github.com/MixaDoDs/AngelOS-Dotfiles):
та же оболочка для niri на Quickshell, но без персонажа и сердечек по умолчанию.

## Что изменено

Только значения по умолчанию в `.config/quickshell/angelos/config/SettingsSchema.qml`,
код оболочки не тронут:

- `game.enabled` и `y2k.helper` выключены: нет ангела, демона и сюжета;
- рабочие столы на баре показываются иконками, спрайт и эмблема логотипа — звезда;
- на экране блокировки нет летающих сердечек, сердечек при вводе и ангела в «вебке»;
- экран простоя и Always On Display без ангела;
- ангел не звонит и не комментирует батарею, напоминания приходят обычными уведомлениями.

Всё это можно вернуть в Настройках angelOS или командой `angelos game on`.

## Установка

```sh
git clone https://github.com/oniczzz/AngelOS-Dotfiles.git
cd AngelOS-Dotfiles
ANGELOS_GAME=0 ./install.sh
```

Перед запуском прочитай `install.sh`: он включает SDDM и подключает репозиторий `[cachyos]`.
Не запускай его на CachyOS с COSMIC (см. issue #163 в оригинальном репозитории).

## Авторы форка

- [oniczzz](https://github.com/oniczzz)
- [Claude](https://github.com/claude)

Оригинал — [MixaDoDs](https://github.com/MixaDoDs) и контрибьюторы, лицензия MIT.
