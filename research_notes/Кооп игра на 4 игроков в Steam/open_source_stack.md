# Open-source стек для кооп-игры на 4 игроков в Steam с proximity voice (состояние на 2026-11-27)

> Методика проверки репозиториев. Прямой доступ к GitHub API в сессии был закрыт, поэтому звёзды / лицензия / дата последнего коммита сняты 2026-11-27 через бейджи shields.io (`img.shields.io/github/{stars|license|last-commit}/owner/repo.json`), а для Codeberg — через его публичный API. Существование каждого перечисленного репозитория подтверждено этим запросом (несуществующие возвращают `repo not found` и в каталог не включены). Дата коммита у shields относительная: «ноябрь 2026» без числа означает «в ноябре 2026», «~25.11.2026» — «на этой неделе». Лицензия «GitHub не распознал» означает, что в репозитории нестандартный файл лицензии — её текст в сессии не читался.

## 1. Какой движок и какой сетевой/голосовой/Steam-стек у референсных игр

### Takeaway
Четыре из пяти главных референсов сделаны на Unity; три из них (R.E.P.O., Content Warning, PEAK) плюс Phasmophobia используют облачный Photon PUN, а не Steam-relay, и только Lethal Company — Unity Netcode for GameObjects + Dissonance. Lockdown Protocol и Murky Divers — Unreal Engine с Epic Online Services SDK. Игр этого жанра на Godot среди хитов не найдено.

### Cited Findings
- **R.E.P.O.** — Unity + Photon PUN (классический SDK) для мультиплеера и Photon Voice для голоса. Photon выбран по рекомендации Landfall (авторы Content Warning); на момент контакта с Photon до релиза оставались недели, менять SDK было поздно; Semiwork говорит, что в следующий раз рекомендовала бы Fusion. У команды не было опыта мультиплеера, настройка была «a breeze», но PUN почти не даёт поддержки сетевой физики «из коробки» — сглаживание физики для клиентов было долгой борьбой. Доступ к данным голоса позволил анимировать персонажей под звук. Статья от 15.04.2025 — [Photon blog](https://blog.photonengine.com/r-e-p-o-multiplayer-success-powered-by-photon/)
- R.E.P.O.: моды работают через BepInEx/HarmonyX; существуют моды, подменяющие Photon App ID (PUN и Voice — отдельные App ID) и мод, заменяющий облако Photon на P2P через Steam с «виртуальным Photon-сервером» на хосте — [Thunderstore CustomPhotonServer](https://thunderstore.io/c/repo/p/Hiradpi/CustomPhotonServer), [Thunderstore REPO Steam P2P](https://thunderstore.io/c/repo/p/Makfly/REPO_Steam_P2P/)
- **Content Warning** — SteamDB: Unity Engine; обнаруженные SDK: Photon SDK, SteamworksNET SDK, Discord SDK, Mono, UnityBurst, UnityURP, cURL — [SteamDB app 2881650](https://steamdb.info/app/2881650/)
- Content Warning: сеть и голос идут через Photon PUN/Voice-инстансы Landfall с лимитом 4 игрока в матче; существует мод SelfSufficient для подключения собственного Photon-сервера — [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3228576015), [github.com/C0mputery/SelfSufficient](https://github.com/C0mputery/SelfSufficient) (19★, GPL-3.0, последний коммит апрель 2024)
- **PEAK** — SteamDB: Unity Engine, Photon SDK, SteamworksNET SDK — [SteamDB app 3527290](https://steamdb.info/app/3527290); FAQ Landfall: Photon используется для server relays, IP игрока не виден другим — [landfall.se/peak-faq](https://landfall.se/peak-faq)
- PEAK, голос: неофициальные гайды расходятся — один утверждает, что голос идёт через «встроенную голосовую систему Steam» — [minitool](https://www.minitool.com/news/peak-voice-chat-not-working.html); другой — что через голосовые серверы Photon с 3D-звуком — [gearupbooster](https://www.gearupbooster.com/blog/fix-voice-chat-not-working-in-peak.html). Первичного источника нет.
- **Lethal Company** — Unity Netcode for GameObjects (форумное утверждение, не заявление автора); голос — Dissonance — [Steam discussion](https://steamcommunity.com/app/1966720/discussions/0/4364627964252165209)
- Lethal Company: NetcodePatcher изначально написан для моддинга LC; игра использует Unity Transport v1, версия Netcode по умолчанию в патчере — 1.5.2 «как у Lethal Company» — [github.com/EvaisaDev/UnityNetcodePatcher](https://github.com/EvaisaDev/UnityNetcodeWeaver) (54★, MIT, последний коммит май 2026)
- Lethal Company: шаблон Unity-проекта для моддинга требует скопировать DLL из установленной игры, в том числе `DissonanceVoip.dll` — [github.com/EvaisaDev/LethalCompanyUnityTemplate](https://github.com/EvaisaDev/LethalCompanyUnityTemplate) (71★, MIT, последний коммит январь 2024 — заброшен)
- Lethal Company: лобби — «Steam-networked lobbies»; LAN-мод их обходит — [github.com/TIRTAGT/LCDirectLAN](https://github.com/TIRTAGT/LCDirectLAN) (13★, MIT, апрель 2024)
- Моддинг-вики Lethal Company существует, есть раздел про сеть — [lethal.wiki](https://lethal.wiki/), [lethal.wiki/dev/advanced/networking](https://lethal.wiki/dev/advanced/networking) (страницы отвечают 200; содержимое в сессии не читалось)
- **Phasmophobia** — в патче v0.10.1.0 голосовой чат переведён с Photon Voice на Vivox; распознавание речи не затронуто — [Gameranx](https://gameranx.com/updates/id/505838/article/phasmophobia-patch-adds-big-voice-chat-improvements/)
- **LOCKDOWN Protocol** — SteamDB: Unreal Engine, EpicOnlineServices SDK — [SteamDB app 2780980](https://steamdb.info/app/2780980)
- **Murky Divers** — SteamDB: Unreal Engine, EpicOnlineServices SDK, CEF, Ogg/Vorbis, XAudio2 (не Unity) — [SteamDB app 2963880](https://steamdb.info/app/2963880)

### Сводная таблица

| Игра | Движок | Сеть | Голос | Steam-слой | Надёжность данных |
|---|---|---|---|---|---|
| Lethal Company | Unity | Netcode for GameObjects 1.5.2, Unity Transport v1 | Dissonance | Steam-лобби (конкретная обёртка не подтверждена) | моддинг-инструменты + форум |
| R.E.P.O. | Unity | Photon PUN (облако) | Photon Voice | — | первичный (блог Photon) |
| Content Warning | Unity | Photon PUN | Photon Voice | Steamworks.NET | SteamDB + моды |
| PEAK | Unity | Photon (relay) | спорно: Photon Voice или Steam Voice | Steamworks.NET | SteamDB + FAQ Landfall |
| Phasmophobia | (не проверено в сессии) | Photon (подразумевается из «Photon Voice → Vivox») | Vivox (ранее Photon Voice) | — | новостная заметка |
| LOCKDOWN Protocol | Unreal Engine | не установлено (есть EOS SDK) | не установлено | — | SteamDB |
| Murky Divers | Unreal Engine | не установлено (есть EOS SDK) | не установлено | — | SteamDB |

### Inferences
- Доминирующий «рецепт хита» в жанре — Unity + Photon PUN + Photon Voice (R.E.P.O., Content Warning, вероятно PEAK). Он платный по CCU и зависит от облака Photon; PUN 2 при этом в режиме сопровождения. Для бюджета «без серверов» ближе стек Lethal Company: NGO + Steam + Dissonance (разовая покупка, трафик через Steam).
- Наличие EOS SDK в обеих Unreal-играх говорит о том, что Unreal-инди чаще берут EOS (лобби/P2P/voice от Epic бесплатно), а не чистый Steam Sockets — но это вывод из списка SDK, не подтверждённый разработчиками.
- Существование мода «REPO Steam P2P» показывает, что игра такого типа технически работает на P2P через Steam без облака Photon.

### Gaps
- Не найдено заявление Zeekerss о стеке Lethal Company; использование Facepunch.Steamworks + Facepunch Transport в LC широко упоминается в моддинг-сообществе, но в этой сессии первичным источником не подтверждено.
- Движок Phasmophobia (общеизвестно Unity) и её сетевой SDK не подтверждены источником в этой сессии; страницу SteamDB app 739630 проверить не удалось.
- Сеть и голос LOCKDOWN Protocol и Murky Divers (EOS P2P? EOS Voice? Steam Sockets?) не установлены.
- Источник голоса PEAK не установлен (неофициальные гайды противоречат друг другу).
- Данные SteamDB взяты из поисковых сниппетов (снимки ~конец 2025 г.), сами страницы не открывались.

## 2. Сетевые библиотеки: лицензия, цена, зрелость, P2P-хост через Steam relay

### Takeaway
Все ключевые библиотеки живы на ноябрь 2026: в Unity — NGO, Mirror, FishNet, PurrNet (все бесплатны и умеют ходить через Steam-транспорт), в Godot — встроенный high-level multiplayer + netfox, в Unreal — встроенная репликация + AdvancedSessions. Photon PUN 2 — в режиме сопровождения и платный по CCU.

### Cited Findings

**Unity**

| Библиотека | URL | ★ | Лицензия | Последний коммит | Примечание |
|---|---|---|---|---|---|
| Netcode for GameObjects | [github](https://github.com/Unity-Technologies/com.unity.netcode.gameobjects) | 2.3k | GitHub не распознал (нестандартная лицензия Unity) | ~25.11.2026 | официальный пакет Unity; [документация 2.5](https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.5/manual/index.html) |
| Mirror | [github](https://github.com/MirrorNetworking/Mirror) | 6.4k | MIT | ноябрь 2026 | самый «звёздный»; транспорт FizzySteamworks |
| FishNet | [github](https://github.com/FirstGearGames/FishNet) | 2.1k | GitHub не распознал (своя лицензия) | октябрь 2026 | [документация](https://fish-networking.gitbook.io/docs) |
| PurrNet | [github](https://github.com/PurrNet/PurrNet) | 713 | MIT | 26.11.2026 | самый молодой и самый активно коммитимый; [purrnet.dev](https://purrnet.dev/) |
| LiteNetLib (низкий уровень) | [github](https://github.com/RevenantX/LiteNetLib) | 3.6k | MIT | 26.11.2026 | UDP-библиотека, не фреймворк репликации |

- Photon PUN 2: бесплатный dev-тариф 20 CCU; план на 100 CCU — $95 разово на 12 месяцев без автопродления; покупка PUN 2+ в Asset Store ($95) работает как ваучер на этот план — [photonengine.com/pun/pricing](https://www.photonengine.com/pun/pricing), [Asset Store PUN 2+](https://assetstore.unity.com/packages/tools/network/photon-pun-2-120838)
- PUN 2 находится в maintenance/LTS-режиме, новых функций не будет — [Photon docs](https://doc.photonengine.com/pun/current/connection-and-authentication/authentication/steam-auth)
- PUN 2 умеет проверять Steam session tickets (Steam-аутентификация) — [Photon docs](https://doc.photonengine.com/pun/current/connection-and-authentication/authentication/steam-auth)
- Semiwork (R.E.P.O.) для нового проекта рекомендовала бы Photon Fusion вместо PUN — [Photon blog](https://blog.photonengine.com/r-e-p-o-multiplayer-success-powered-by-photon/)

**Godot**

| Библиотека | URL | ★ | Лицензия | Последний коммит | Примечание |
|---|---|---|---|---|---|
| Godot Engine (встроенный high-level multiplayer, ENet) | [github](https://github.com/godotengine/godot) | 121k | MIT | 26.11.2026 | [документация](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html) |
| netfox (тик-цикл, rollback, интерполяция) | [github](https://github.com/foxssake/netfox) | 1.1k | MIT | ~23.11.2026 | [документация](https://foxssake.github.io/netfox/) |
| godot-demo-projects (официальные демо, в т.ч. сетевые) | [github](https://github.com/godotengine/godot-demo-projects) | 9.8k | MIT | ~25.11.2026 | |
| webrtc-native | [github](https://github.com/godotengine/webrtc-native) | 287 | MIT | октябрь 2026 | альтернативный транспорт, для Steam не нужен |
| epic-online-services-godot | [github](https://github.com/3ddelano/epic-online-services-godot) | 328 | MIT | октябрь 2026 | EOS как альтернатива Steam-сети |

**Unreal**

| Библиотека | URL | ★ | Лицензия | Последний коммит | Примечание |
|---|---|---|---|---|---|
| AdvancedSessionsPlugin | [github](https://github.com/mordentral/AdvancedSessionsPlugin) | 781 | MIT | сентябрь 2026 | сессии/лобби Steam из Blueprints |
| Online Subsystem Steam (встроен в движок) | [документация Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/online-subsystem-steam-interface-in-unreal-engine) | — | лицензия UE | — | страница существует, содержимое не читалось |

**Низкий уровень (Valve)**
- GameNetworkingSockets — открытая версия сетевого слоя Steam: 10k★, BSD-3-Clause, последний коммит ~25.11.2026 — [github](https://github.com/ValveSoftware/GameNetworkingSockets)
- Steam Datagram Relay описан в документации Steamworks — [partner.steamgames.com](https://partner.steamgames.com/doc/features/multiplayer/steamdatagramrelay) (страница существует, содержимое не читалось)

### Inferences
- Для 4 игроков с хостом-игроком любая из Unity-библиотек избыточна по возможностям; выбор определяется качеством Steam-транспорта, объёмом обучающих данных у ИИ-агента и лицензией. Mirror (MIT, 6.4k★, много лет примеров) и NGO (официальный, стек Lethal Company) — наименее рискованные; PurrNet — самый активный, но с наименьшим корпусом примеров.
- Photon как платное облако противоречит ограничению «нет бюджета на серверы», хотя $95/год за 100 CCU невелики; риск — рост CCU при успехе и привязка к SDK в режиме сопровождения.
- В Godot «сетевой фреймворк» — это сам движок; netfox нужен только если понадобится предсказание/rollback, для кооп-хоррора на 4 человек с авторитетным хостом это скорее опционально.

### Gaps
- Точные тексты лицензий NGO и FishNet не читались (GitHub их не распознаёт). По моим сведениям до сессии: NGO — Unity Companion License, FishNet — бесплатная собственная лицензия с платной Pro-версией; в этой сессии не проверено.
- Актуальные цены Photon Fusion и условия его бесплатного тарифа не получены из первичного источника.
- Unreal: не исследованы плагины Steam Sockets, SteamCore, а также состояние EOS-плагинов; раздел Unreal в целом покрыт слабее остальных.
- Какая версия NGO актуальна (2.x) и поддерживает ли её Facepunch Transport без правок — не проверено.

## 3. Интеграция со Steam: лобби, инвайты, Steam Datagram Relay

### Takeaway
Обе C#-обёртки Steamworks (Steamworks.NET и Facepunch.Steamworks) живы и под MIT, и для каждой Unity-сетевой библиотеки есть готовый Steam-транспорт. GodotSteam переехал с GitHub на Codeberg и там активно выпускается (v4.24 от 08.11.2026, Steamworks SDK 1.65), а его MultiplayerPeer влит в основную ветку; сторонний steam-multiplayer-peer от expressobits приостановлен.

### Cited Findings

**Обёртки Steamworks для Unity/C#**

| Репозиторий | URL | ★ | Лицензия | Последний коммит |
|---|---|---|---|---|
| Steamworks.NET | [github](https://github.com/rlabrecque/Steamworks.NET) | 3.7k | MIT | октябрь 2026 |
| Facepunch.Steamworks | [github](https://github.com/Facepunch/Facepunch.Steamworks) | 3.8k | MIT | ~25.11.2026 |
| Heathen Toolkit for Steamworks (Foundation) | [github](https://github.com/heathen-engineering/Toolkit-for-Steamworks-Foundation) | 155 | не указана | апрель 2026 |
| EOS Plugin for Unity (альтернатива Steam-сети) | [github](https://github.com/EOS-Contrib/eos_plugin_for_unity) | 429 | не указана | ноябрь 2026 |

- Документация: [steamworks.github.io](https://steamworks.github.io/) (Steamworks.NET), [wiki.facepunch.com/steamworks](https://wiki.facepunch.com/steamworks/) (Facepunch) — обе страницы доступны.
- SteamDB определяет в Content Warning и PEAK именно Steamworks.NET — [SteamDB CW](https://steamdb.info/app/2881650/), [SteamDB PEAK](https://steamdb.info/app/3527290)

**Steam-транспорты под сетевые библиотеки Unity**

| Транспорт | Для чего | URL | ★ | Лицензия | Последний коммит | Статус |
|---|---|---|---|---|---|---|
| multiplayer-community-contributions (в т.ч. Facepunch Transport, SteamNetworkingSockets) | NGO | [github](https://github.com/Unity-Technologies/multiplayer-community-contributions) | 563 | MIT | сентябрь 2026 | жив; транспорт ставится git-URL в Package Manager |
| FizzySteamworks | Mirror | [github](https://github.com/Chykary/FizzySteamworks) | 424 | не указана | ноябрь 2026 | жив; [док Mirror](https://mirror-networking.gitbook.io/docs/manual/transports/fizzysteamworks-transport) |
| FizzyFacepunch | Mirror | [github](https://github.com/Chykary/FizzyFacepunch) | 109 | MIT | ноябрь 2026 | жив |
| FishySteamworks | FishNet | [github](https://github.com/FirstGearGames/FishySteamworks) | 161 | GitHub не распознал | август 2024 | **более 2 лет без коммитов — проверить совместимость** |
| FishyFacepunch | FishNet | [github](https://github.com/FirstGearGames/FishyFacepunch) | 40 | MIT | ноябрь 2026 | жив |

**Godot**

| Репозиторий | URL | ★ | Лицензия | Последняя активность | Статус |
|---|---|---|---|---|---|
| GodotSteam (канонический, Codeberg) | [codeberg](https://codeberg.org/godotsteam/godotsteam) | 171 (Codeberg) | в сессии не прочитана | обновлён 10.11.2026; релизы v4.24 (модуль, 08.11.2026) и v4.24-gde (GDExtension для Godot 4.4+, 07.11.2026), оба под Steamworks 1.65 | активен |
| GodotSteam (зеркало на GitHub) | [github](https://github.com/GodotSteam/GodotSteam) | 3.8k | не указана | сентябрь 2025 | **устарело — разработка ушла на Codeberg** |
| GodotSteam MultiplayerPeer (отдельный репо) | [codeberg](https://codeberg.org/godotsteam/multiplayerpeer/releases) | 14 | — | последний отдельный релиз v4.16.2 от 13.11.2025 | **retired: код влит в основную ветку GodotSteam 4.x** |
| expressobits/steam-multiplayer-peer | [github](https://github.com/expressobits/steam-multiplayer-peer) | 516 | MIT | декабрь 2025 | **разработка приостановлена, автор отправляет в GodotSteam** |
| GodotSteam/Skillet | [github](https://github.com/GodotSteam/Skillet) | 88 | не указана | сентябрь 2025 | на GitHub не обновляется |

- В README MultiplayerPeer на Codeberg: «This MultiplayerPeer repository is now retired. This functionality and code has been merged into the main GodotSteam 4.x branch» — [codeberg](https://codeberg.org/godotsteam/multiplayerpeer/releases)
- Исторически SteamMultiplayerPeer от GodotSteam был C++-модулем, требующим готовой сборки Godot от GodotSteam или самостоятельной компиляции, в отличие от GDExtension expressobits — [github expressobits](https://github.com/expressobits/steam-multiplayer-peer)
- В документации GodotSteam есть туториалы: Lobbies, Friends' Lobbies, MultiplayerPeer, Networking Messages, Networking Sockets, Voice, Exporting and Shipping, C#, а также раздел GodotSteamKit (Chat, Lobbies, Voice и др.) — [godotsteam.com/tutorials/lobbies](https://godotsteam.com/tutorials/lobbies/), [godotsteam.com/tutorials/multiplayer_peer](https://godotsteam.com/tutorials/multiplayer_peer/), [godotsteam.com/tutorials/voice](https://godotsteam.com/tutorials/voice/)

### Inferences
- Схема «без выделенных серверов» во всех трёх экосистемах одна: Steam Lobby (создание, список друзей, инвайты через оверлей) → обмен SteamID → соединение через Steam Networking Sockets/Messages, трафик идёт через Steam Datagram Relay, IP хоста скрыт. Плата за трафик разработчику не выставляется — это часть Steamworks.
- Для Godot в 2026 г. правильный путь — GodotSteam с Codeberg (GDExtension-вариант для Godot 4.4+), а не GitHub-зеркало и не expressobits. Все туториалы и шаблоны, написанные под expressobits/steam-multiplayer-peer, потребуют адаптации.
- Для FishNet надёжнее FishyFacepunch, чем FishySteamworks (последний не обновлялся с августа 2024).

### Gaps
- Входит ли SteamMultiplayerPeer в GDExtension-сборку v4.24-gde (а не только в модульную сборку движка) — по release notes не проверено; это критично для headless-рабочего процесса без пересборки движка.
- Лицензия GodotSteam в сессии не прочитана (по моим сведениям до сессии — MIT).
- Точные условия и лимиты Steam Datagram Relay (страница Steamworks существует, но не читалась).
- Не проверено, какие транспорты поддерживают именно новый Steam Networking Sockets API, а какие — устаревший P2P API.

## 4. Proximity voice и чтение громкости микрофона

### Takeaway
Для Unity стандарт жанра — Dissonance (разовая покупка, ~$60–120, даёт готовое свойство амплитуды речи игрока) либо бесплатные Vivox (до 5000 PCU) и UniVoice (MIT). Для Godot готового «Dissonance» нет: голос собирается из Steam Voice API в GodotSteam или Opus-аддона two-voip + `AudioStreamPlayer3D`, а громкость считается самостоятельно из PCM-сэмплов.

### Cited Findings

**Unity**
- Dissonance Voice Chat: в Asset Store найдена цена $60 со скидкой 50% от $120; последняя версия 9.0.9, дата релиза 27.04.2026; агрегаторы показывают также $100 и $110 (вероятно, старые снимки) — [Asset Store](https://assetstore.unity.com/packages/tools/audio/dissonance-voice-chat-70078), [gameassetdeals](https://www.gameassetdeals.com/asset/70078/dissonance-voice-chat)
- Ядро Dissonance не содержит сети — оно использует интеграции с сетевыми системами; есть отдельные пакеты-интеграции для Netcode for GameObjects и Mirror — [Dissonance docs](https://dissonance.readthedocs.io/en/latest/Basics/Choosing-A-Network.html), [Dissonance for NGO](https://assetstore.unity.com/packages/tools/integration/dissonance-for-netcode-for-gameobjects-206514), [Dissonance for Mirror](https://assetstore.unity.com/packages/tools/integration/dissonance-for-mirror-networking-143290)
- Публичный репозиторий Placeholder-Software/Dissonance существует (86★, лицензия не указана, последний коммит октябрь 2026) — это не исходники ассета — [github](https://github.com/Placeholder-Software/Dissonance)
- **Громкость в Dissonance**: у `VoicePlayerState` есть свойства `IsSpeaking : bool`, `Amplitude : float`, `Volume : float`, `PacketLoss`, `Playback`, `Tracker` — [Dissonance reference](https://dissonance.readthedocs.io/en/latest/Reference/Other/VoicePlayerState.html); позиционный звук настраивается по туториалу Position Tracking — [Dissonance docs](https://dissonance.readthedocs.io/en/latest/Tutorials/Position-Tracking.html)
- Vivox: бесплатно до 5000 PCU (пиковых одновременных пользователей) в месяц; далее ступенями — $2000 за каждые 5000 PCU в диапазоне 5001–50000 — [Unity support](https://support.unity.com/hc/en-us/articles/31045802890260), [Unity pricing (JP)](https://unity.com/ja/products/gaming-services/pricing)
- Vivox: сторонние источники предупреждают, что один всплеск выше 5000 PCU тарифицируется как $2000 за месяц и встроенного жёсткого лимита нет — [fiveminutes.io](https://fiveminutes.io/articles/fiveminute-chat-vs-vivox) (вторичный источник)
- Phasmophobia перешла с Photon Voice на Vivox — [Gameranx](https://gameranx.com/updates/id/505838/article/phasmophobia-patch-adds-big-voice-chat-improvements/)
- Photon Voice 2 — Unity SDK с модулями интеграции для PUN2 и Fusion; требует отдельный App ID — [Photon Voice docs](https://doc.photonengine.com/voice/current/getting-started/voice-intro), [Asset Store Photon Voice 2](https://marketplace.unity.com/packages/tools/audio/photon-voice-2-130518)
- UniVoice — open-source VoIP для Unity: 464★, MIT, последний коммит март 2026 — [github](https://github.com/adrenak/univoice); сопутствующий UniMic (захват микрофона): 136★, MIT, октябрь 2025 — [github](https://github.com/adrenak/unimic)
- Steam Audio (пространственный звук, окклюзия): 3k★, Apache-2.0, последний коммит ноябрь 2026 — [github](https://github.com/ValveSoftware/steam-audio)

**Godot**
- В GodotSteam есть официальный туториал Voice (разделы: Recording Voice, Getting Voice Data, Processing Voice Data, Troubleshooting Choppy Voice) — [godotsteam.com/tutorials/voice](https://godotsteam.com/tutorials/voice/)
- Практика на форуме (Godot 4.5.1): `Steam.getVoice()` → `Steam.decompressVoice()` с частотой из `Steam.getVoiceOptimalSampleRate()`, воспроизведение через аудиогенератор — [Godot forum](https://forum.godotengine.org/t/help-with-proximity-chat/138972)
- two-voip-godot-4 (Opus-кодек как GDExtension): 190★, MIT, последний коммит ~25.11.2026 — [github](https://github.com/goatchurchprime/two-voip-godot-4); на форуме описана схема: у каждого игрока микрофон и `AudioStreamPlayer3D`, Opus-пакеты рассылаются остальным; после перехода 4.4 → 4.5 игрок начал слышать сам себя — [Godot forum](https://forum.godotengine.org/t/player-can-hear-themselves-in-online-proximity-chat-game-after-4-4-to-4-5-move/129933)
- На форуме есть нерешённый тред (Godot 4.7.1 + GodotSteam): записанный голос проигрывается локально, но данные, пересланные через RPC, не доходят корректно — [Godot forum](https://forum.godotengine.org/t/how-can-i-create-live-voice-chat-for-my-multiplayer-game/144810)
- godot-steam-audio (GDExtension Steam Audio: окклюзия, реверберация): 687★, MIT, последний коммит март 2026 — [github](https://github.com/stechyo/godot-steam-audio)
- godot-voip (ikbencasdoei): 211★, MIT, последний коммит август 2024 — **заброшен** — [github](https://github.com/ikbencasdoei/godot-voip)
- Встроенные классы Godot для захвата и анализа: `AudioStreamMicrophone`, `AudioEffectCapture`, `AudioServer` — [AudioStreamMicrophone](https://docs.godotengine.org/en/stable/classes/class_audiostreammicrophone.html), [AudioEffectCapture](https://docs.godotengine.org/en/stable/classes/class_audioeffectcapture.html), [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html)

**Steam Voice API**
- Steam Voice описан в документации Steamworks (ISteamUser: запись, получение и декомпрессия голоса) — [Steam Voice](https://partner.steamgames.com/doc/features/voice), [ISteamUser](https://partner.steamgames.com/doc/api/ISteamUser) (страницы существуют, содержимое не читалось)

**Как «враг слышит игрока»**
- В R.E.P.O. доступ к голосовым данным Photon Voice использовался, чтобы анимировать персонажей под звук — [Photon blog](https://blog.photonengine.com/r-e-p-o-multiplayer-success-powered-by-photon/)
- В R.E.P.O. враг Huntsman реагирует на proximity voice, text-to-speech, шаги, прыжки, падения и хватание предметов (фанатский гайд) — [repo-game.org](https://www.repo-game.org/en/repogame-huntsman)

### Inferences
- Общий алгоритм «враг слышит голос» одинаков для любого стека: (1) на клиенте говорящего взять декодированные PCM-сэмплы кадра микрофона; (2) посчитать RMS или пик, перевести в дБ, сгладить; (3) при превышении порога отправить хосту событие «шум» с позицией игрока и громкостью (либо хост сам считает амплитуду по принятому голосу); (4) ИИ врага на хосте обрабатывает его так же, как шаги и удары предметов. В Dissonance шаги 1–2 заменяет готовое `VoicePlayerState.Amplitude`; в Godot — ручной расчёт по буферу `AudioEffectCapture` или по PCM после `Steam.decompressVoice()`.
- Голос в сессии на 4 человек можно гнать по тому же Steam-соединению, что и игровую сеть (ненадёжный канал), без голосовых серверов: ~3 входящих Opus-потока на клиента. Так работают Dissonance поверх сетевой библиотеки и Steam Voice. Vivox и Photon Voice — облачные, но в пределах бесплатных лимитов для маленькой игры.
- Форумные треды 2025–2026 гг. показывают, что голос в Godot — самый рискованный компонент Godot-стека: готового проверенного решения нет, типичные проблемы — эхо собственного голоса, рваный звук, недоставка через RPC.
- Steam Voice проще всего подключить (кодек и шумоподавление от Valve, нулевая цена), но качество и гибкость ниже Opus-решений — оценка, а не измерение.

### Gaps
- Цена Photon Voice (CCU-тарифы) не получена: страница [photonengine.com/voice/pricing](https://www.photonengine.com/voice/pricing) существует, но не прочитана.
- Не найден источник о том, как именно Lethal Company определяет громкость голоса для врагов (предположительно через амплитуду Dissonance — не подтверждено).
- Точное имя метода пикового уровня шины в Godot (`AudioServer.get_bus_peak_volume_left_db`) в сессии по документации не сверялось — известен по памяти.
- Unreal VOIP (встроенный VOIPTalker, EOS Voice, Vivox-плагин) не исследован.
- Встроенная поддержка Opus в ядре Godot 4.5+/4.6 не подтверждена (проверочный URL класса вернул 404).
- Актуальная цена Dissonance колеблется между источниками ($60 по акции / $100–120) — перед покупкой сверить на странице ассета.

## 5. Готовые open-source стартовые проекты, шаблоны и клоны

### Takeaway
Готового открытого «клона Lethal Company со Steam-лобби и proximity voice» не существует — ни на Unity, ни на Godot. Есть крупный официальный образец Unity (Boss Room, 2k★) без Steam и голоса, набор мелких устаревших примеров «NGO + Facepunch + Steam lobby» и несколько маленьких Godot-шаблонов, из которых ближе всего по функциям — очень новые репозитории с 0–8 звёздами.

### Cited Findings

**Unity**

| Проект | URL | ★ | Лицензия | Последний коммит | Что внутри |
|---|---|---|---|---|---|
| Boss Room (com.unity.multiplayer.samples.coop) | [github](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop) | 2k | GitHub не распознал (лицензия Unity) | октябрь 2025 | официальный кооп-образец на NGO; **больше года без коммитов** |
| Bitesize Samples | [github](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.bitesize) | 460 | GitHub не распознал | октябрь 2025 | малые образцы NGO; больше года без коммитов |
| Guide-UnitySteamNetcodeGameObjects | [github](https://github.com/MrRobinOfficial/Guide-UnitySteamNetcodeGameObjects) | 94 | MIT | апрель 2024 | учебный репо: Facepunch Transport + NGO, `GameNetworkManager.cs` с созданием лобби, входом и инвайтами; **устарел** |
| Steam-Multiplayer-Networking-for-Unity | [github](https://github.com/ErencanPelin/Steam-Multiplayer-Networking-for-Unity) | 14 | MIT | август 2023 | drag-and-drop решение NGO + Facepunch; **заброшен** |
| Steam_NGO_Example | [github](https://github.com/SurajSSingh/Steam_NGO_Example) | 3 | MIT | декабрь 2022 | сцена Facepunch Transport + сцена лобби на Steam matchmaking; **заброшен** |
| Szaary/Netcode | [github](https://github.com/Szaary/Netcode) | 3 | не указана | июль 2022 | минимальный пример Steam + NGO через Facepunch; **заброшен** |
| UnityMultiplayerPlayground (dilmerv) | [github](https://github.com/dilmerv/UnityMultiplayerPlayground) | 133 | MIT | апрель 2023 | учебные сцены NGO; **заброшен** |
| FirstGearGames/Bayou | [github](https://github.com/FirstGearGames/Bayou) | 32 | MIT | сентябрь 2025 | WebGL-транспорт FishNet (не Steam) |

**Материалы моддинга Lethal Company (не клоны, но показывают структуру игры)**

| Проект | URL | ★ | Лицензия | Последний коммит | Что внутри |
|---|---|---|---|---|---|
| LethalCompanyUnityTemplate | [github](https://github.com/EvaisaDev/LethalCompanyUnityTemplate) | 71 | MIT | январь 2024 | шаблон Unity-проекта для кастомных ассетов; без ассетов игры, скрипты — заглушки |
| LethalCompanyTemplate | [github](https://github.com/LethalCompanyCommunity/LethalCompanyTemplate) | 77 | MIT | ноябрь 2024 | шаблон мода |
| lc-project-patcher | [github](https://github.com/nomnomab/lc-project-patcher) | 35 | GPL-3.0 | июль 2024 | генерирует Unity-проект из установленной игры; README: только для личного использования |
| UnityNetcodePatcher | [github](https://github.com/EvaisaDev/UnityNetcodeWeaver) | 54 | MIT | май 2026 | патчер NGO-RPC для модов |
| Организация LCOS (Lethal Company Open Source) | [github](https://github.com/LCOS-Lethal-Company-Open-Source) | — | — | — | найдена поиском; содержимое не проверено, репозиторий `LCOS/LCOS` не существует |

**Godot**

| Проект | URL | ★ | Лицензия | Последний коммит | Что внутри |
|---|---|---|---|---|---|
| thegatesbrowser/godot-multiplayer | [github](https://github.com/thegatesbrowser/godot-multiplayer) | 255 | MIT | сентябрь 2025 | шаблон Godot 4 с VoIP и 3D-позиционированием голоса; клиент-сервер, **без Steam-лобби** |
| Yalton/Godot_3D_Multiplayer_Template | [github](https://github.com/Yalton/Godot_3D_Multiplayer_Template) | 0 | не указана | ~24.11.2026 | Godot 4.6, C#, Steam-лобби, позиционный push-to-talk голос с mute, серверная авторитетность; **0 звёзд, лицензии нет — использовать код юридически нельзя без разрешения автора** |
| kirbycope/GodotSteam-SteamMultiplayerPeer-Example-3D | [github](https://github.com/kirbycope/GodotSteam-SteamMultiplayerPeer-Example-3D) | 8 | MIT | октябрь 2025 | 3D-пример GodotSteam GDExtension + Steam Multiplayer Peer (expressobits) с proximity voice через GodotSteam API; **зависит от приостановленного плагина** |
| jacksontriffon/fps-multiplayer | [github](https://github.com/jacksontriffon/fps-multiplayer) | 0 | не указана | сентябрь 2026 | Godot 4.5, GDScript, Steam-лобби (GodotSteam) или локальный ENet, FPS-движение; голоса нет; лицензии нет |
| DevinHMurphy/steam-multiplayer-kit | [github](https://github.com/DevinHMurphy/steam-multiplayer-kit) | 0 | MIT | ~25.11.2026 | документированная Steam-основа; голос и текстовый чат явно исключены |
| vyntrix/godot-multiplayer-template | [github](https://github.com/vyntrix/godot-multiplayer-template) | 18 | MIT | декабрь 2025 | шаблон с голосовым чатом; **архивирован, README: «won't work anymore»**; требует кастомную сборку Godot со Steam Multiplayer Peer |
| Viitox «Steam or Local Multiplayer Lobby Template» | [Godot Asset Store](https://store.godotengine.org/asset/viitox/steam-or-local-multiplayer-lobby-template/) | — | MIT | — | лобби Steam или по IP; без голоса |

- YouTube-видео «We have Lethal Company at home» описывает клон Lethal Company на Godot как пет-проект со ссылкой на GitHub; сетевые и голосовые функции не проверены — [YouTube](https://www.youtube.com/watch?v=8JCKxoSXC6U)
- Платный (не open-source) «Multiplayer Horror Kit» продаётся на Gumroad — [kenishura.gumroad.com](https://kenishura.gumroad.com/l/multiplayerhorrorkit) (цена и содержимое не проверены)

### Inferences
- Стартовый проект придётся собирать самому из частей: (а) пример Steam-лобби, (б) пример голоса, (в) собственный геймплей. Ценность найденных репозиториев — в образцах кода для ИИ-агента, а не в готовой базе.
- Все Unity-примеры «NGO + Facepunch + Steam lobby» датированы 2022–2024 гг. и написаны под NGO 1.x; их можно использовать как справочник по API лобби и инвайтов, но не как основу.
- Большинство Godot-шаблонов завязано на expressobits/steam-multiplayer-peer, который приостановлен; при старте в ноябре 2026 г. их сетевую часть нужно переносить на MultiplayerPeer из основного GodotSteam.
- Количество звёзд у подходящих Godot-шаблонов (0–18) означает отсутствие внешней проверки качества — код надо ревьюить как непроверенный.

### Gaps
- Ни один шаблон не клонировался и не запускался — описания взяты из README/поисковых сниппетов.
- Не найдены открытые примеры Mirror/FishNet/PurrNet именно со Steam-лобби + голосом (предположенные репозитории примеров не существуют).
- Не проверены официальные примеры Vivox для Unity и пример проекта GodotSteam на Codeberg (в документации GodotSteam есть раздел «Example Project»).
- Содержимое организации LCOS на GitHub не проверено.
- Unreal-шаблоны (в т.ч. на Fab) не исследованы.

## 6. Какой движок практичнее для ИИ-агента в терминале; стоимость лицензий

### Takeaway
Godot объективно удобнее для headless-работы агента: сцены и ресурсы текстовые, проверка скриптов и запуск идут из командной строки без редактора. Unity в 2026 г. сократил разрыв официальным MCP-сервером (open beta с мая 2026) и популярными community-MCP, но остаётся зависимым от запущенного редактора; Unreal с бинарными Blueprints — наименее пригоден. По деньгам все три движка для маленького релиза фактически бесплатны.

### Cited Findings

**Рабочий процесс агента**
- Сцены Godot — текстовые файлы, удобные для Git и правок агентом; рекомендуется headless-проверка после каждого изменения (`godot --headless --check-only --script …`) — [gameschart.com](https://gameschart.com/guides/ai-assisted-game-coding-setups/), [документация Godot по CLI](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
- У Godot нет официальной ИИ-поддержки; основной community-MCP — Coding-Solo/godot-mcp (запуск редактора, запуск проекта, чтение отладочного вывода): 6.8k★, MIT, последний коммит апрель 2026 — [github](https://github.com/Coding-Solo/godot-mcp)
- Другие Godot-MCP: ee0pdt/Godot-MCP — 624★, MIT, март 2025 (**заброшен**); bradypp/godot-mcp — 90★, MIT, май 2025 (**заброшен**) — [github](https://github.com/ee0pdt/Godot-MCP), [github](https://github.com/bradypp/godot-mcp)
- Сообщается о разработчике, перешедшем с Unity на Godot из-за зависимости от редактора и трения domain reload в ИИ-процессе; оговорки: навыки Claude Code сильнее в GDScript, чем в C# для Godot, а различия API Godot 3 и 4 вызывают галлюцинации — [claudegamestudio.com](https://claudegamestudio.com/guides/godot-vs-unity/) (вторичный источник)
- Unity: официальный MCP-сервер в open beta с мая 2026, работает с Claude Code; есть официальный плагин Unity для Claude Code с навыками (UI, tilemaps, multiplayer, Shader Graph); тесты запускаются из CLI (`-runTests -batchmode`) — [gameschart.com](https://gameschart.com/guides/ai-assisted-game-coding-setups/), [hokai.io](https://hokai.io/guides/best-ai-for-coding-unity-games-2026) (вторичные источники; документация Unity не сверялась)
- Unity поддерживает текстовый (YAML) формат сцен — [Unity Manual](https://docs.unity3d.com/Manual/TextSceneFormat.html)
- Community-MCP для Unity: CoplayDev/unity-mcp — 16k★, MIT, последний коммит ноябрь 2026 (адрес justinpbarnett/unity-mcp отдаёт те же цифры — это тот же репозиторий после переноса) — [github](https://github.com/CoplayDev/unity-mcp); IvanMurzak/Unity-MCP — 4.7k★, Apache-2.0, ~24.11.2026 — [github](https://github.com/IvanMurzak/Unity-MCP)
- Community-MCP для Unreal: chongdashu/unreal-mcp — 2.1k★, лицензия не указана, апрель 2025 (**заброшен**); flopperam/unreal-engine-mcp — 1.1k★, лицензия не указана, июнь 2026; runreal/unreal-mcp — 121★, MIT, июнь 2025 — [github](https://github.com/chongdashu/unreal-mcp), [github](https://github.com/flopperam/unreal-engine-mcp), [github](https://github.com/runreal/unreal-mcp)
- Тестовые фреймворки Godot для headless-прогонов: GUT — 2.8k★, август 2026 — [github](https://github.com/bitwes/Gut); gdUnit4 — 1.3k★, MIT, ~22.11.2026 — [github](https://github.com/MikeSchulze/gdUnit4)

**Стоимость**
- Unity Personal бесплатен при выручке/финансировании до $200 000 в год (порог поднят с выходом Unity 6 17.10.2024) — [unity.com/products/pricing-updates](https://unity.com/products/pricing-updates)
- Unity Pro ≈ $2310 за место в год, цены Pro/Enterprise выросли на 5% 12.01.2026; Enterprise обязателен выше $25M — [aplusgamesstudio.com](https://aplusgamesstudio.com/blog/unity-pricing-2026), [enginesdatabase.com](https://enginesdatabase.com/blog/state-of-unity-licensing-in-2026/) (вторичные источники)
- Unreal Engine: роялти 5% с валовой выручки свыше $1M на продукт — [theslidefactory.com](https://www.theslidefactory.com/post/unity-vs-unreal-cost-analysis), [ai-game.dev](https://ai-game.dev/blog/unity-pricing-unreal-royalties-2026) (вторичные; источники расходятся в формулировке порога — «на продукт за всё время» или «за календарный квартал»)
- Godot — лицензия MIT, без отчислений — [github.com/godotengine/godot](https://github.com/godotengine/godot)
- Сбор Steam Direct за размещение приложения описан на странице Steamworks — [partner.steamgames.com](https://partner.steamgames.com/doc/gettingstarted/appfee) (страница существует; сумма в сессии не прочитана, по памяти — $100 за приложение)

### Inferences
- Для агента без GUI решающих факторов три: (1) можно ли создать и изменить сцену правкой текста; (2) можно ли из терминала проверить, что проект компилируется и тесты проходят; (3) можно ли запустить два экземпляра игры для сетевого теста. Godot закрывает все три штатно (`.tscn`/`.tres`, `--headless`, несколько процессов с ENet на localhost). Unity закрывает (2) через batchmode и частично (1) через YAML — но ручная правка YAML-сцен с GUID-ссылками и `.meta`-файлами хрупка, поэтому на практике нужен MCP с открытым редактором. Unreal: логика в `.uasset` (Blueprints) агенту недоступна; реально только C++ с долгой компиляцией.
- Обратная сторона: на Unity + NGO/Mirror/Photon сделаны все хиты жанра и существует огромный корпус кода и примеров, на которых обучены модели, плюс готовый платный голос (Dissonance). На Godot агент надёжнее управляет проектом, но сеть + голос + Steam придётся собирать из менее обкатанных частей.
- Важное ограничение для любого движка: Steam-лобби, оверлей, инвайты и Steam Voice нельзя полноценно протестировать headless — нужны запущенный Steam-клиент и минимум два Steam-аккаунта на двух машинах. Игровую логику стоит проектировать так, чтобы она тестировалась на локальном транспорте (ENet / Unity Transport на localhost), а Steam-транспорт подключался как сменный слой.
- При выручке до $200k Unity бесплатен, до $1M Unreal бесплатен, Godot бесплатен всегда; для соло-разработчика различие в стоимости движков несущественно, существенны только платные SDK (Dissonance разово, Photon по CCU).

### Gaps
- Утверждения об официальном MCP-сервере Unity и плагине для Claude Code взяты из вторичных гайдов; по документации Unity не подтверждены.
- Нет измеримых сравнений продуктивности ИИ-агента на Godot и Unity — только мнения авторов блогов.
- Текущие условия EULA Unreal Engine из первичного источника не получены (страница лицензии вернула 403).
- Не проверено, умеет ли официальный Unity MCP работать с редактором в batchmode (без GUI) на Linux-сервере.

## 7. Рекомендуемые стеки (2–3 варианта с компромиссами)

### Takeaway
Для соло-разработчика с ИИ-агентом в терминале основная рекомендация — Godot 4 + GodotSteam (Codeberg) + встроенный multiplayer + голос через Steam Voice или two-voip; альтернатива с минимальным техническим риском по голосу и максимальным числом примеров — Unity 6 + NGO (или Mirror) + Facepunch/Fizzy-транспорт + Dissonance. Photon-стек «как у R.E.P.O.» — третий вариант, быстрый, но платный и на SDK в режиме сопровождения.

### Cited Findings
Раздел является синтезом; ниже — только опорные факты, все со ссылками из предыдущих разделов.
- Godot: MIT, 121k★, коммиты ежедневно — [github](https://github.com/godotengine/godot); GodotSteam v4.24 от 08.11.2026 под Steamworks 1.65, MultiplayerPeer влит в основную ветку — [codeberg](https://codeberg.org/godotsteam/godotsteam), [codeberg multiplayerpeer](https://codeberg.org/godotsteam/multiplayerpeer/releases)
- Голос в Godot: туториал GodotSteam Voice — [godotsteam.com](https://godotsteam.com/tutorials/voice/); two-voip-godot-4 активен — [github](https://github.com/goatchurchprime/two-voip-godot-4); известные проблемы на форуме — [тред 1](https://forum.godotengine.org/t/player-can-hear-themselves-in-online-proximity-chat-game-after-4-4-to-4-5-move/129933), [тред 2](https://forum.godotengine.org/t/how-can-i-create-live-voice-chat-for-my-multiplayer-game/144810)
- Unity-стек Lethal Company: NGO + Dissonance — [Steam discussion](https://steamcommunity.com/app/1966720/discussions/0/4364627964252165209); Dissonance $60–120 разово, есть `Amplitude` — [Asset Store](https://assetstore.unity.com/packages/tools/audio/dissonance-voice-chat-70078), [Dissonance reference](https://dissonance.readthedocs.io/en/latest/Reference/Other/VoicePlayerState.html); Facepunch Transport для NGO — [github](https://github.com/Unity-Technologies/multiplayer-community-contributions)
- Photon-стек R.E.P.O.: PUN + Voice, настройка «a breeze» без опыта мультиплеера, но слабая поддержка сетевой физики; PUN в maintenance; 100 CCU = $95/год — [Photon blog](https://blog.photonengine.com/r-e-p-o-multiplayer-success-powered-by-photon/), [PUN pricing](https://www.photonengine.com/pun/pricing)

### Inferences

**Стек A — «Godot, максимум автономии агента» (основная рекомендация)**
- Состав: Godot 4.x (GDScript) + GodotSteam GDExtension с Codeberg (лобби, инвайты, Steam Networking Sockets/SDR) + встроенный high-level multiplayer (`MultiplayerSpawner`/`MultiplayerSynchronizer`/RPC, авторитетный хост) + голос: Steam Voice через GodotSteam (проще) или two-voip-godot-4 с Opus (качественнее) + `AudioStreamPlayer3D` для затухания по расстоянию + опционально godot-steam-audio для окклюзии + GUT/gdUnit4 для headless-тестов + netfox только при необходимости предсказания.
- Плюсы: всё бесплатно и под MIT; сцены, ресурсы и настройки — текст, агент работает без редактора; быстрый цикл «правка → headless-проверка → запуск двух процессов»; нет отчислений.
- Минусы и риски: нет ни одного хита жанра на этом стеке — нет проверенного эталона; голос — самый сырой компонент (эхо, рваный звук, проблемы доставки по форумам); громкость микрофона для ИИ врагов считать вручную; шаблоны сообщества мелкие и частично завязаны на приостановленный плагин expressobits; нужно проверить, что SteamMultiplayerPeer доступен в GDExtension-сборке; 3D-рендер и физика Godot слабее Unity для «физичного» геймплея в духе R.E.P.O.
- Первый шаг для снижения риска: вертикальный прототип «лобби → 2 игрока в сцене → слышат друг друга с затуханием» на двух Steam-аккаунтах до начала работы над геймплеем.

**Стек B — «Unity, проверенный рецепт Lethal Company»**
- Состав: Unity 6 (Personal, бесплатно до $200k) + Netcode for GameObjects (либо Mirror) + Facepunch.Steamworks + Facepunch Transport (для Mirror — FizzySteamworks/FizzyFacepunch) + Dissonance Voice Chat с интеграцией под выбранную сеть + Unity MCP (официальный или CoplayDev/unity-mcp) для управления редактором.
- Плюсы: именно так собран Lethal Company; голос решён покупкой за $60–120 с готовой позиционностью и амплитудой; огромный корпус кода, туториалов и модов, знакомый ИИ-модели; C# со строгой типизацией ловит ошибки компилятором; трафик через Steam relay без серверов.
- Минусы и риски: агенту нужен запущенный редактор Unity и MCP — не чисто терминальный процесс; сцены и префабы в YAML с GUID править вручную хрупко; domain reload замедляет цикл; все открытые примеры «NGO + Steam» устарели (2022–2024); нестандартная лицензия NGO; зависимость от политики цен Unity; Dissonance — закрытый платный ассет (нельзя класть в публичный репозиторий).
- Бесплатная замена голоса: Vivox (до 5000 PCU) или UniVoice (MIT) — ценой облачной зависимости или большего объёма собственной работы.

**Стек C — «Unity + Photon, рецепт R.E.P.O. / Content Warning / PEAK»**
- Состав: Unity 6 + Photon (Fusion для нового проекта, PUN 2 только ради обилия примеров) + Photon Voice + Steamworks.NET для лобби, инвайтов и аутентификации.
- Плюсы: самый массовый рецепт жанра, подтверждённо простой старт без опыта мультиплеера; голос и сеть от одного вендора; релей и регионы «из коробки»; доступ к голосовым данным для анимации и логики.
- Минусы и риски: платно по CCU (от $95/год за 100 CCU, при успехе — существенно больше) — противоречит требованию «без бюджета на серверы»; PUN 2 в режиме сопровождения; зависимость от облака Photon (включая лимиты на размер комнаты); сетевую физику всё равно придётся писать самому; те же проблемы Unity-редактора для агента, что и в стеке B.

**Что не рекомендуется**
- Unreal Engine для данного профиля (соло + ИИ-агент в терминале): Blueprints бинарны, C++-итерации медленные, MCP-серверы сообщества слабее и частично заброшены, тяжёлые требования к железу; при этом Unreal-игры жанра (Lockdown Protocol, Murky Divers) существуют, то есть путь рабочий для человека-разработчика.

**Критерий выбора между A и B**
- Если приоритет — чтобы агент делал максимум сам из терминала, а разработчик не хочет вручную работать в редакторе → стек A, с обязательным ранним прототипом голоса.
- Если приоритет — минимальный технический риск по сети и голосу и готовность держать открытый редактор Unity с MCP, иногда кликая руками → стек B.

### Gaps
- Рекомендация не подкреплена собственным прототипированием: ни один стек в сессии не собирался и не запускался.
- Не оценена пригодность физики и рендера Godot для конкретного геймплея (тип игры в задаче не уточнён).
- Не проверена совместимость конкретных версий: NGO 2.x ↔ Facepunch Transport ↔ интеграция Dissonance; Godot 4.5/4.6 ↔ GodotSteam 4.24 GDExtension ↔ two-voip.
- Не исследован вариант Unity + PurrNet/FishNet со Steam-транспортом и голосом в деталях (есть ли у PurrNet собственный голосовой модуль — не установлено).
