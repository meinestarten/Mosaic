# Mosaic

Регионизированная многопоточность в стиле Folia для серверов **Fabric**, Minecraft **26.3**.

> Статус: **0.6.1-alpha**. Ядро регионизации покрыто стресс-тестами. Fabric-слой написан под 26.3
> и сверен с исходниками Fabric API 26.3, Moonrise 26.3 и патчами Folia 26.3, но ещё ни разу не
> собирался против самого Minecraft — см. «Что проверить при первой сборке».

## Две сборки

| Файл | Для чего | Как запускать |
|---|---|---|
| `mosaic-server-26.3-<версия>.jar` | **Ядро** — для сервера и хостинга. Только консоль. | `java -Xmx8G -jar mosaic-server-26.3-<версия>.jar nogui` |
| `mosaic-launcher-<версия>.jar` | **Лаунчер** с окном — для своего компьютера. Ядро вшито внутрь. | двойной клик |

Лаунчер кладёт ядро в выбранную папку сервера как `mosaic-server.jar` и запускает его — в папке
лежит то же ядро, что и на хостинге, поэтому сервер можно перенести, просто скопировав папку.

## Окно лаунчера

**Двойной клик по `mosaic-launcher-*.jar`** открывает окно управления сервером:

- **папка сервера**: список недавних папок и «Обзор…» — можно держать несколько серверов и
  переключаться между ними (только при остановленном сервере). Выбор запоминается в
  `~/.mosaic/launcher.properties`; если ничего не выбрано — папка, где лежит jar;
- «Запустить», «Остановить» (через `stop`, с сохранением мира), «Перезапустить»; статус сервера;
- консоль с цветами (предупреждения, ошибки, сообщения Mosaic) и вводом команд, история стрелками ↑↓;
- память сервера (ползунок, ГБ), доп. аргументы Java, автоперезапуск после падения;
- быстрые команды: TPS (`mosaic tps`), регионы, сохранение, список онлайна;
- игроки онлайн, время работы; кнопки «Открыть папку сервера» и «Настройки Mosaic»;
- при первом запуске спрашивает согласие с EULA Minecraft и сам пишет `eula.txt`.

Настройки сервера (память, автоперезапуск, аргументы Java) хранятся в `mosaic-launcher.properties`
в папке сервера — у каждой папки свои. В новой папке лаунчер сам скачает сервер Minecraft и
библиотеки (у каждой папки своя копия в `mosaic-core/`). Закрытие окна при
работающем сервере сначала корректно останавливает сервер.

В поле «Доп. аргументы Java» значения с пробелами берите в кавычки: `-Dpath="C:\Program Files\x"`.

## Запуск — как ядро сервера

```bash
java -Xmx8G -jar mosaic-server-26.3-0.5.0-alpha.jar nogui
```

Как Paper или Folia: один файл (окно — в лаунчере, см. выше). При первом запуске он сам:

1. скачивает сервер Minecraft 26.3 с серверов Mojang и проверяет SHA-1;
2. скачивает библиотеки Fabric Loader (тот же список и те же SHA-1, что у официального установщика);
3. распаковывает встроенные Mosaic, Fabric API и Moonrise;
4. запускает сервер с твоими параметрами JVM (`-Xmx` и прочие передаются дальше).

Последующие запуски работают без сети. После обновления ядра встроенные моды заменяются сами.

```
папка-сервера/
  mosaic-server-26.3-*.jar   ← запускаешь его
  mods/                      ← твои Fabric-моды, как обычно
  mosaic-core/               ← служебное: сервер Mojang, библиотеки, встроенные моды
  world/, server.properties, eula.txt ...  — как у обычного сервера
```

Нужна Java 25. При первом запуске сервер создаст `eula.txt` и остановится: поставь `eula=true`.
Если хостинг останавливает процесс (SIGTERM), лаунчер корректно останавливает сервер с сохранением мира.

## Большой сервер (0.6)

- Ядро само добавляет флаги G1 (набор Aikar), если в аргументах Java не задан свой сборщик (`-Dmosaic.noTuning=true` — без них).
- Динамическая дальность: при перегрузке сначала уменьшается симуляция, потом прорисовка; возвращаются, когда сервер свободен.
- `/mosaic upgrade start` — готовые карты (Земля и т. п.) часто записаны старой версией данных, без карт высот и света:
  каждая загрузка такого чанка — DataFixer + пересчёт света. Upgrader в фоне грузит такие чанки обычным путём сервера и
  пересохраняет; без игроков быстро, с игроками понемногу, при нагрузке — пауза; после перезапуска продолжает сам.
- `/mosaic optimize` — рекомендуемые значения для 90+ игроков (view 8 / simulation 5, io-threads, лимиты генерации и отправки чанков Moonrise).

## Структура

```
core/      чистая Java без Minecraft — регионизатор, планировщик, параллельная фаза (тесты: :core:selfTest)
fabric/    мод: Mixin'ы в MinecraftServer / ServerLevel / Level / ServerChunkCache, совместимость модов
server/    ядро: mosaic-server-26.3-*.jar — скачивает Minecraft и библиотеки, запускает сервер (консоль)
launcher/  лаунчер: mosaic-launcher-*.jar — окно (Swing), ядро вшито внутрь
           server и launcher без зависимостей, собираются под Java 17+ (чтобы внятно сказать «нужна 25»)
docs/ARCHITECTURE.md   как всё устроено и план этапов
```

## Зависимости

- **Java 25**, Gradle 9.6, Fabric Loom 1.17, Fabric Loader ≥ 0.20.1, Fabric API `0.165.0+26.3`
- **[Moonrise](https://modrinth.com/mod/moonrise-opt)** — обязательно. Это порт многопоточной
  чанковой системы Paper/Folia: индексы чанков и сущностей у неё потокобезопасны, на этом
  держится тик по регионам. Несовместим с C2ME и ScalableLux (так объявляет сам Moonrise).

## Сборка

```bash
cd mosaic                               # из корня проекта (где лежит gradlew)
# в gradle.properties: moonrise_version = номер версии Moonrise для 26.3 с Modrinth
./gradlew :core:selfTest                # тесты ядра
./gradlew dist                          # обе сборки → build/dist/
./gradlew :server:jar                   # только ядро → server/build/libs/mosaic-server-26.3-*.jar
./gradlew :launcher:jar                 # только лаунчер → launcher/build/libs/mosaic-launcher-*.jar
./gradlew :fabric:build                 # только мод → fabric/build/libs/mosaic-fabric-*.jar
./gradlew :fabric:runServer             # dev-сервер с thread-checks=THROW
```

## Что работает

| Этап | Что делает | Состояние |
|---|---|---|
| Ядро | Регионы из секций чанков; слияние/разделение; отложенное слияние; задачи по чанкам | ✅ стресс-тест |
| Ядро | `RegionPhase` — параллельная фаза по регионам с барьером, подгрузка чанков посреди фазы безопасна | ✅ стресс-тест |
| Лаунчер | Один jar: скачивание с проверкой SHA-1, распаковка модов, запуск, корректная остановка | ✅ проверен на тестовых Mojang/Maven |
| Лаунчер (окно) | Отдельная сборка с вшитым ядром: папки серверов, запуск/остановка, консоль, память, игроки, EULA | ✅ цепочка окно → ядро → сервер проверена на тестовом сервере, вид — отрисовкой |
| 1 | Измерения тикают параллельно, барьер в конце тика | ✍️ |
| **2b** | **Сущности тикают параллельно по регионам внутри измерения** | ✍️ |
| 2b | Общие структуры (setBlock, соседи, тики блоков, block events, спавн/удаление сущностей, синхронная загрузка чанка, смерть) — под `MosaicLock` | ✍️ |
| 2b | Свой `Level.random` у каждого потока | ✍️ |
| 2b | Телепорт за пределы своего региона откладывается до барьера | ✍️ |
| 2b | Сущности модов без `mosaic:regionized` тикают после барьера, по-старому | ✍️ |
| **2c** | **Блок-сущности (печи, хопперы, спавнеры, машины модов) по регионам** | ✍️ |
| **2c** | **Случайные тики чанков (рост растений, лёд, снег, молнии) по регионам** | ✍️ |
| **2d** | **Запланированные тики блоков и жидкостей (редстоун, поршни, течение) по регионам** | ✍️ |
| **2d** | **События блоков (поршни, нотные блоки, сундуки) по регионам** | ✍️ |
| 3a | Свой темп у перегруженного региона (изоляция лагов), остальные его не ждут | ✅ проверено на тестовом сервере |
| 3 | Независимые часы регионов (как Folia) | 📋 |

✅ — проверено тестами здесь; ✍️ — написано и сверено с исходниками, ждёт сборки и запуска.

## Для авторов модов

Мод, который сам следит за потокобезопасностью, объявляет это в `fabric.mod.json`:

```json
"custom": { "mosaic:regionized": true }
```

Без флага: сущности мода тикают последовательно после параллельной фазы, а его слушатели
событий Fabric API — под общей блокировкой. Mixin'ы мода прямо в ванильный код
(например, в тик зомби) это **не** покрывает — такие места ловит `thread-checks` и закрывает
опция `sequential-entities`.

## Конфиг `config/mosaic.properties`

Создаётся при первом запуске.

| Ключ | По умолчанию | Смысл |
|---|---|---|
| `mode` | `PARALLEL_LEVELS` | `OFF` — измерения по очереди |
| `level-threads` | 3 | потоки для измерений |
| `region-entities` | `true` | тик сущностей по регионам |
| `region-threads` | `auto` (ядра − 2) | общий пул потоков регионов |
| `region-min-entities` | 128 | меньше элементов в фазе — выполняем в одном потоке |
| `sequential-entities` | пусто | `minecraft:villager,create:*` — всегда последовательно |
| `region-block-entities` | `true` | блок-сущности по регионам |
| `region-random-ticks` | `true` | случайные тики чанков по регионам |
| `sequential-block-entities` | пусто | `minecraft:hopper,ae2:*` — всегда последовательно |
| `region-scheduled-ticks` | `true` | тики блоков и жидкостей по регионам |
| `region-block-events` | `true` | события блоков по регионам |
| `section-chunk-shift` / `merge-radius` | 4 / 2 | секция 16×16 чанков, буфер 2 секции (512 блоков) |
| `thread-checks` | `LOG` | `OFF` / `LOG` / `THROW` |
| `legacy-mod-lock` | `true` | блокировка для слушателей модов без флага |
| `dynamic-distance` | `true` | дальность прорисовки/симуляции сама снижается при нагрузке (до `view-distance-min`/`simulation-distance-min`) и возвращается до server.properties |
| `dynamic-distance-mspt-high` / `-low` | 42 / 28 | выше — уменьшать, ниже минуту — возвращать |
| `upgrade-chunks-idle` / `-online` | 128 / 12 | `/mosaic upgrade`: чанков одновременно без игроков / с игроками |
| `upgrade-pause-mspt` | 40 | выше — обновление мира на паузе |
| `isolate-tick-errors` | `true` | ошибка в тике одной сущности/блока/чанка пишется в лог, остальные тикают дальше (при >1000 ошибок за 10 с отключается) |
| `stall-warn-seconds` | 10 | барьер ждёт дольше — в лог дамп потоков Mosaic и владелец `MosaicLock` (0 — выключено) |
| `region-lag-isolation` | `true` | регион дороже бюджета тикает сущности и блок-сущности реже (равномерно), остальной сервер его не ждёт; рядом с игроками всё тикает всегда |
| `region-tick-budget-ms` / `region-max-slowdown` / `region-always-tick-radius` | 25 / 4 / 32 | бюджет региона за тик (мс), предел замедления, радиус вокруг игрока без замедления |
| `incremental-autosave` | `true` | автосохранение раз в 5 минут без полного прохода по чанкам (Moonrise сохраняет их каждый тик) — без фриза |
| `lag-tolerant-mining` | `true` | время копания считается и по реальным часам (по приходу пакетов) — при лагах вскопанные блоки не возвращаются и выпадают |
| `portal-preload` | `true` | пока игрок стоит в портале Незера, место выхода грузится и генерируется в фоне — переход без фриза всего сервера |
| `cpu-cores` | `auto` | ядер у сервера; auto — по квоте хостинга (cgroup), даже если JVM видит все ядра машины |
| `spike-warn-ms` | 250 | тик дольше — в лог разбор: измерения, главный поток, сеть, автосохранение, ожидание `MosaicLock`, сборка мусора, моды в тиковых событиях (0 — выключено) |
| `trusted-mods` | `minecraft,…,moonrise,fabric-*` | моды, которым доверяем без флага |

## Команды

`/mosaic optimize` — настройки server.properties и moonrise.yml для большого сервера (старые — в `*.before-mosaic`, действует после перезапуска) ·
`/mosaic upgrade start|stop|status` — фоновое обновление старых чанков готовой карты до текущей версии (после него прогрузка в разы дешевле) ·
`/mosaic distance` — текущая динамическая дальность · `/mosaic tps` — мс/тик по измерениям и по каждой фазе (тики блоков, тики жидкостей, события блоков,
сущности, блок-сущности, случайные тики:
сколько регионов, сколько элементов параллельно/последовательно) · `/mosaic regions` — регионы по измерениям · `/mosaic locks` — `MosaicLock`.

## Что проверить при первой сборке

**Сверено по исходникам 26.3** (Fabric API ветка `26.3`, Moonrise `mc/26.3`, Folia `mcVersion=26.3`):
`tickChildren(BooleanSupplier)` → `ServerLevel.tick`; в `ServerLevel.tick` — `entityTickList.forEach`;
`Entity/ServerPlayer.teleport(TeleportTransition)`, `TeleportTransition.newLevel()/position()`;
`Level.setBlock(BlockPos, BlockState, int, int)`; `Level.random`; `CollectingNeighborUpdater.addAndRun`
и `$NeighborUpdates`; `LevelTicks.schedule(ScheduledTick)`; `ServerLevel.blockEvent(BlockPos, Block, int, int)`;
`ServerChunkCache.getChunk/getChunkNow/level`, `$MainThreadExecutor`; `ServerLevel$EntityCallbacks`;
`ResourceKey.identifier()`; `ChunkPos.x()/z()`; `ServerChunkEvents.CHUNK_LOAD (level, chunk, generated)`;
`ArrayBackedEvent.register(Identifier, T)`; `Commands.hasPermission(Commands.LEVEL_ADMINS)`; формат `.classtweaker`.

**Подтверждено запуском 0.2.0** (сервер стартовал, все Mixin'ы 0.2 нашли цели): `scheduleExecutables`,
методы `ServerLevel$EntityCallbacks`, `LivingEntity/ServerPlayer.die`, Moonrise `1.2.1+e53de7f`,
Fabric Loader 0.20.1, реальные манифест Mojang и Fabric Maven.

**Новое в 0.3.0, сверено по исходникам** (Moonrise `mc/26.3`, Lithium, Folia 26.3):
`Level.tickBlockEntities()`, `Level.addBlockEntityTicker(TickingBlockEntity)`,
`LevelChunk$BoundTickingBlockEntity` / `$RebindableTickingBlockEntityWrapper`, `TickingBlockEntity.getType()`,
`ServerChunkCache.tickChunks(ProfilerFiller)`, `ServerLevel.tickChunk(LevelChunk, int)`,
`BlockStateBase.randomTick(ServerLevel, BlockPos, RandomSource)`.

**Новое в 0.4.0, сверено по патчам Folia 26.3:** поля `LevelTicks` (`toRunThisTick`, `toRunThisTickSet`,
`alreadyRunThisTick`), `LevelTicks.runCollectedTicks(BiConsumer)`, `ServerLevel.blockEvents` и тело
`runBlockEvents` (`isEmpty/removeFirst/addAll` у набора, `clear/add` у списка отложенных).
По памяти (не удалось сверить): `LevelTicks.willTickThisTick(BlockPos, T)`, `ScheduledTick.probe`,
`BlockStateBase.tick(ServerLevel, BlockPos, RandomSource)` — при расхождении сервер упадёт на старте с ошибкой Mixin.

## Лицензия

**GPL-3.0-only** (см. `LICENSE.md`) — как у Moonrise и Folia. Код Folia не копировался, но
Mosaic наследуется от классов Moonrise, поэтому лицензия совпадает.
