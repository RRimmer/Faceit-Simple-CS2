# Faceit-Simple-cs2 0.1.2 — установка

[README](README.md) · [История изменений](CHANGELOG.md) · [Лицензия](LICENSE)

Разминка как на Faceit для CS2 (CounterStrikeSharp). Порт плагина CS:GO «Faceit Warmup» 2.0. Автор: Rimmer.

## Что делает на разминке

- Деньги игрока = `StartMoney` после каждой покупки (`MoneyMode: 0`) или после спавна (`MoneyMode: 1`).
- Каждые `DeleteDroppedInterval` секунд удаляет брошенное оружие и предметы (`weapon_*`, `item_*` без владельца).
- `mp_weapons_allow_typecount`: на разминке `-1` (без ограничений), после разминки `2`.

Дальше — голосование за ножевой раунд, сам ножевой раунд и выбор стороны победителями. Общий голосовой чат (`sm_fw_warmup_alltalk` из оригинала) убран.

## Установка из исходников

1. Установите .NET SDK 10 для сборки и CounterStrikeSharp 1.0.380 или новее на сервере.
2. Из корня репозитория выполните `dotnet build Faceit-Simple-cs2/Faceit-Simple-cs2.csproj -c Release`.
3. Из `Faceit-Simple-cs2/bin/Release/net10.0/` скопируйте `Faceit-Simple-cs2.dll` и папку `lang/` в `game/csgo/addons/counterstrikesharp/plugins/Faceit-Simple-cs2/`.
4. Для новой установки можно скопировать `Faceit-Simple-cs2.example.jsonc` в `game/csgo/addons/counterstrikesharp/configs/plugins/Faceit-Simple-cs2/Faceit-Simple-cs2.jsonc`. Плагин также умеет создать этот файл при первом запуске.
5. Загрузите плагин командой `css_plugins load Faceit-Simple-cs2`. При замене установленной DLL используйте `css_plugins reload Faceit-Simple-cs2` между матчами. Для панорамной плашки см. раздел «Клиентская часть».

При обновлении существующий конфиг сохраняется. Если в нём указано `"MenuType": 1`, это значение продолжает действовать. Для голосования только в чате укажите `"MenuType": 3`. Если на сервере установлен BlockingZones, добавьте `"css_plugins unload BlockingZones"` в `KnifeCvars` и `"css_plugins load BlockingZones"` в `AfterKnifeCvars`. Оба списка также принимают `"css_plugins reload BlockingZones"`. После изменения конфига выполните `css_faceitsimple reload`.

## Конфиг

`addons/counterstrikesharp/configs/plugins/Faceit-Simple-cs2/Faceit-Simple-cs2.jsonc` (комментарии разрешены).
Если файла нет — плагин создаст его со значениями по умолчанию.

| Ключ | По умолчанию | Оригинал | Что делает |
|---|---|---|---|
| `Enabled` | `true` | — | выключатель плагина |
| `StartMoney` | `16000` | `sm_fw_start_money` | деньги на разминке |
| `MoneyMode` | `0` | `sm_fw_got_money` | 0 — после покупки, 1 — после спавна |
| `DeleteDroppedInterval` | `3` | `sm_fw_time_delete` | удалять брошенное оружие каждые N секунд (0 — выкл) |
| `ControlTypeCount` | `true` | — | трогать ли `mp_weapons_allow_typecount` |
| `WarmupTypeCount` | `-1` | зашито `-1` | значение на разминке |
| `MatchTypeCount` | `2` | зашито `2` | значение после разминки |
| `KnifeRoundMode` | `vote` | — | ножевой раунд: `vote` — голосование, `always` — всегда, `off` — выкл |
| `KnifeVoteBeforeEnd` | `30` | — | за сколько секунд до конца разминки показать голосование |
| `KnifeVoteTieResult` | `false` | — | ничья / нет голосов: `true` — ножевой будет |
| `KnifeRoundEndDelay` | `1` | — | пауза после ножевого раунда до выбора стороны, с |
| `SideVoteTime` | `15` | — | сколько секунд победители выбирают сторону |
| `MenuType` | `3` | — | как голосовать: 1 — мышка + чат, 2 — только мышка, 3 — только чат (плашка видна, курсора нет) |
| `VoteJoinUntil` | `5` | — | кто зашёл за команду во время голосования, получает его, пока до конца разминки ≥ N с |
| `KnifeArmor` | `0` | — | броня на ножах: 0 — нет, 1 — бронежилет, 2 — + шлем |
| `KnifeHealth` | `100` | — | HP на ножах |
| `KnifeCvars` | бхоп и выгрузка BlockingZones | — | квары на время ножевого раунда, строки `"имя значение"`; перед ними плагин запоминает старые значения |
| `AfterKnifeCvars` | обычное движение и загрузка BlockingZones | — | квары после ножевого раунда; `[]` — вернуть запомненные значения |
| `KnifeResetDelay` | `5` | — | через N с после начала ножевого раунда один раз полностью сбросить игроков (0 — выкл) |
| `ChatType` | см. конфиг | — | слова в чате для голосов `Yes` / `No` / `T` / `CT`. Регистр и `!` / `/` в начале не важны |
| `LayoutPath` | `panorama/layout/custom_game/faceit_simple_cs2.vxml_c` | — | разметка плашки в клиентском аддоне |
| `Debug` | `false` | — | подробный лог |

## Ножевой раунд и выбор стороны

1. За `KnifeVoteBeforeEnd` секунд до конца разминки справа появляется плашка «Ножевой раунд?». По умолчанию голосуют в чате. В режимах с мышью доступны кнопки (кнопки «Да» / «Нет»), крестик — убрать курсор, `!vote` — вернуть. В чат можно просто написать `1` / `2`, `да` / `нет` и т.п. (слова из `ChatType`, с `!` или без). Режим задаёт `MenuType`.
2. Если большинство «Да» — первый раунд только с ножами: без C4, без покупки, деньги 0, броня и HP по `KnifeArmor` / `KnifeHealth`.
   Через `KnifeResetDelay` секунд после начала раунда игроки один раз сбрасываются полностью. Зачем: VIP-плагины выдают через 1–3 секунды после спавна комплект оружия, медшприц, +HP, бронежилет и шлем, а кто-то успевает поднять оружие или купить что-то в самом начале раунда. Без этого сброса VIP с AK и 150 HP против игрока с ножом — уже не ножевой раунд. Сброс забирает всё, кроме ножа, и выставляет HP и броню по конфигу.
3. Если истекло время, плагин применяет `AfterKnifeCvars` и запускает матч с 0:0 на тех же сторонах без голосования. При победе одной из команд через `KnifeRoundEndDelay` секунд включается разминка на паузе (`mp_warmup_pausetimer 1`). У победителей плашка «За T» / «За CT» (чат `!t` / `!ct`).
4. Через `SideVoteTime` секунд (или когда проголосовали все победители) команды меняются местами, если нужно, и матч начинается с 0:0. Изменённые квары возвращаются.

## Тексты и тег чата

Все сообщения — в `plugins/Faceit-Simple-cs2/lang/ru.json` и `en.json`. Тег перед сообщениями — ключ `chat.tag`:

```json
"chat.tag": "{orange}[Faceit]{default}",
```

Цвета: `{default}`, `{white}`, `{red}`, `{green}`, `{lime}`, `{olive}`, `{orange}`, `{gold}`, `{yellow}`, `{blue}`, `{lightblue}`, `{darkblue}`, `{purple}`, `{magenta}`, `{grey}` и др. Пустая строка `""` — сообщения без тега. После правки — `css_plugins reload Faceit-Simple-cs2`.

## Клиентская часть (панорама)

Плашка — свой `custom_hud_layout`. Содержимое `Content-addonmanager/panorama/` нужно скомпилировать в клиентский аддон (как у PMM_C4Timer, через MultiAddonManager):

```text
panorama/layout/custom_game/faceit_simple_cs2.xml
panorama/styles/custom_game/faceit_simple_cs2.css
```

Без аддона ножевой раунд и выбор стороны всё равно работают через чат. Позиция плашки правится в `.sf-root` файла CSS.

## Команды (консоль сервера)

- `css_faceitsimple` — статус.
- `css_faceitsimple reload` — перечитать конфиг.

## EN

1. Install .NET SDK 10 on the build machine and CounterStrikeSharp 1.0.380 or newer on the server. From the repository root run `dotnet build Faceit-Simple-cs2/Faceit-Simple-cs2.csproj -c Release`.
2. Copy `Faceit-Simple-cs2.dll` and `lang/` from `Faceit-Simple-cs2/bin/Release/net10.0/` into `game/csgo/addons/counterstrikesharp/plugins/Faceit-Simple-cs2/`.
3. On a new server, let the plugin generate its config or copy `Faceit-Simple-cs2.example.jsonc` to `game/csgo/addons/counterstrikesharp/configs/plugins/Faceit-Simple-cs2/Faceit-Simple-cs2.jsonc`. Run `css_plugins load Faceit-Simple-cs2` for a fresh install or `css_plugins reload Faceit-Simple-cs2` between matches after updating the DLL.
4. Keep your existing config when upgrading. An explicit `"MenuType": 1` still enables mouse and chat voting. Set it to `3` for chat-only voting. With BlockingZones installed, append `"css_plugins unload BlockingZones"` to `KnifeCvars` and `"css_plugins load BlockingZones"` to `AfterKnifeCvars`. Apply config edits with `css_faceitsimple reload`.
5. To display the vote card, compile the layout and stylesheet from `Content-addonmanager/panorama/` into your client addon.
