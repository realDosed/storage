# JustModded 1.21.1 - изменения конфигов и клавиш

Дата: 07.12.2026. Резервная копия всего, что было до изменений:
`D:\MultiMC\instances\JustModded 1.21.1\backup_before_tuning_2026-12-07\` (папки `config`, `kubejs`, `defaultconfigs` и `options.txt`).
Откат: закрыть игру и скопировать файлы из резервной копии обратно в `.minecraft`.

## Важно

- **Друзьям и на сервер** нужно скопировать папки `config` и `kubejs` целиком: у всех должны быть одинаковые настройки, иначе будут рассинхроны (например, Quark и Naturalist).
- `options.txt` (клавиши) - личный файл, его друзьям копировать не обязательно.
- **Существующий мир "New World":** изменения генерации (камни Quark, серебряная руда C&C) действуют только в **новых** чанках. Уже заспавнившиеся мобы-дубли не исчезнут сами.
- Правки делались при закрытой игре. Если игра была открыта и потом закрыта, она могла перезаписать `options.txt`.

---

# Часть 1. Конфиги модов

## Совместимость: убраны дубли контента

Главная проблема сборки: несколько модов добавляют одно и то же (крабов, оленей, уток, медного голема, колонны, известняк…). В JEI это выглядит как два одинаковых предмета, а в мире спавнятся два вида одного и того же моба. Для каждого дубля оставлен **один** вариант, который лучше вписывается в сборку (обычно из Team Abnormals или Create).

Quark **сам** отключает часть своих дублей при наличии других модов (это уже работало до правок): варианты сундуков, книжных полок и лестниц (их даёт Woodworks), верёвку (Supplementaries), азалиевое дерево (Caverns & Chasms), солому (Environmental), ковры из листьев (Woodworks).

### Какой мод отвечает за моба

| Моб | Остался у мода | Отключён у |
|---|---|---|
| Краб | Friends & Foes | Quark, Naturalist |
| Олень, утка, зебра | Environmental | Naturalist |
| Улитка | Autumnity, Critters and Companions (это разные улитки) | Naturalist |
| Индейка | Autumnity | Naturalist |
| Крыса | Caverns & Chasms | Naturalist |
| Стрекоза, моллюск | Critters and Companions | Naturalist |
| Медуза | Upgrade Aquatic | Naturalist |
| Медный голем, глэр, окисляемые громоотводы | Caverns & Chasms | Friends & Foes |
| Мублум | Buzzier Bees | Friends & Foes |

## Все изменения по файлам

### `config/quark-common.toml`

| Параметр | Было | Стало | Зачем |
|---|---|---|---|
| `[automation] Chute` | `true` | `false` | Дублирует жёлоб (chute) из Create |
| `[building] Framed Glass` | `true` | `false` | Дублирует каркасное стекло из Create |
| `[building] Gold Bars` | `true` | `false` | Золотые решётки уже есть в Supplementaries (и Abyssal Decor) |
| `[building.compressed_blocks] Enable Potato Crate` | `true` | `false` | Ящики с овощами уже есть в Farmer's Delight |
| `[building.compressed_blocks] Enable Carrot Crate` | `true` | `false` | Ящики с овощами уже есть в Farmer's Delight |
| `[building.compressed_blocks] Enable Beetroot Crate` | `true` | `false` | Ящики с овощами уже есть в Farmer's Delight |
| `[building.more_brick_types] Enable Dirt Bricks` | `true` | `false` | Земляные кирпичи уже есть в Environmental |
| `[building.more_stone_variants] Enable Bricks` | `true` | `false` | Кирпичи из андезита/диорита/гранита/кальцита/туфа/натёков уже есть в Caverns & Chasms и Architect's Palette |
| `[building.more_stone_variants] Enable Pillar` | `true` | `false` | Колонны из камня уже есть в Create, Caverns & Chasms и Architect's Palette (тройной дубль) |
| `[world.new_stone_types] Enable Limestone` | `true` | `false` | Известняк уже есть в Create (и генерируется им) |
| `[world.new_stone_types] Enable Shale` | `true` | `false` | Сланец уже есть в Windswept (и генерируется им) |
| `[mobs] Crabs` | `true` | `false` | Крабы уже есть в Friends & Foes (оставлены там) |
| `[oddities] Pipes` | `true` | `false` | Трубы дублируют логистику Create |
| `[client.improved_tooltips] Food Tooltips` | `true` | `false` | Сытость в подсказке уже показывает AppleSkin (было бы два раза) |

### `config/naturalist-server.toml`

| Параметр | Было | Стало | Зачем |
|---|---|---|---|
| `[disable_mobs.land_mobs] crab_removed` | `false` | `true` | Дубль: краб есть в Friends & Foes |
| `[disable_mobs.land_mobs] deer_removed` | `false` | `true` | Дубль: олень есть в Environmental |
| `[disable_mobs.land_mobs] duck_removed` | `false` | `true` | Дубль: утка есть в Environmental |
| `[disable_mobs.land_mobs] zebra_removed` | `false` | `true` | Дубль: зебра есть в Environmental |
| `[disable_mobs.land_mobs] rat_removed` | `false` | `true` | Дубль: крыса есть в Caverns & Chasms |
| `[disable_mobs.land_mobs] turkey_removed` | `false` | `true` | Дубль: индейка есть в Autumnity |
| `[disable_mobs.bugs] dragonfly_removed` | `false` | `true` | Дубль: стрекоза есть в Critters and Companions |
| `[disable_mobs.bugs] snail_removed` | `false` | `true` | Дубль: улитки есть в Autumnity и Critters and Companions |
| `[disable_mobs.aquatic_mobs] jellyfish_removed` | `false` | `true` | Дубль: медузы есть в Upgrade Aquatic |
| `[disable_mobs.aquatic_mobs] clam_removed` | `false` | `true` | Дубль: моллюски есть в Critters and Companions |

### `config/friendsandfoes.json`

| Параметр | Было | Стало | Зачем |
|---|---|---|---|
| `enableCopperGolem` | `true` | `false` | Медный голем уже есть в Caverns & Chasms; два мода реагируют на одну и ту же постройку |
| `generateCopperGolemWorkstationStructureInVillages` | `true` | `false` | Следует за отключением медного голема F&F |
| `generateCopperGolemInAncientCity` | `true` | `false` | Следует за отключением медного голема F&F |
| `enableCopperGolemsInTrialChambers` | `true` | `false` | Следует за отключением медного голема F&F |
| `enableLightningRodOxidation` | `true` | `false` | Окисляемые громоотводы уже есть в Caverns & Chasms (дубль блоков) |
| `enableGlare` | `true` | `false` | Глэр уже есть в Caverns & Chasms |
| `enableGlareSpawn` | `true` | `false` | Глэр уже есть в Caverns & Chasms |
| `enableMoobloom` | `true` | `false` | Мублум уже есть в Buzzier Bees |
| `enableMoobloomSpawn` | `true` | `false` | Мублум уже есть в Buzzier Bees |
| `enableAcaciaBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableBambooBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableBirchBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableCherryBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableCrimsonBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableDarkOakBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableJungleBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableMangroveBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableSpruceBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |
| `enableWarpedBeehive` | `true` | `false` | Ульи из разных пород дерева уже есть в Woodworks |

### `config/entityculling.json`

| Параметр | Было | Стало | Зачем |
|---|---|---|---|
| `tickCullingWhitelist` | `-` | `+ aeronautics:propeller_bearing_contraption, offroad:bore…` | Не "замораживать" вне поля зрения подвижные конструкции Aeronautics/Offroad/Bits n Bobs, ракеты, дроны и снаряды - иначе они дёргаются и телепортируются при повороте камеры |
| `entityWhitelist` | `-` | `+ powergrid:hanging_wire, powergrid:cord, powergrid:strin…` | Провода Power Grid длинные - по хитбоксу их ошибочно скрывает куллинг, провода "пропадают" |

### `config/particlerain/config.json`

| Параметр | Было | Стало | Зачем |
|---|---|---|---|
| `perf.particleAmount` | `1500` | `800` | Видеокарта NVIDIA GeForce MX130 (начальный уровень, 2 ГБ): меньше частиц дождя/снега - меньше просадок FPS в грозу |
| `perf.particleDistance` | `16` | `12` | Видеокарта NVIDIA GeForce MX130 (начальный уровень, 2 ГБ): меньше частиц дождя/снега - меньше просадок FPS в грозу |

Полный список добавленного в `entityculling.json`:
- в `tickCullingWhitelist`: aeronautics:propeller_bearing_contraption, offroad:borehead_contraption_entity, bits_n_bobs:cogwheel_chain_carriage_contraption, bits_n_bobs:inert_stationary_contraption, createmissiles:missile_entity, createmissiles:basic_drone, createmissiles:reinforced_drone, снаряды Create Big Cannons (he_shell, ap_shell, ap_shot, shot, shrapnel_shell, smoke_shell, fluid_shell, drop_mortar_shell, mortar_stone), scguns:rocket, scguns:sky_carrier;
- в `entityWhitelist`: powergrid:hanging_wire, powergrid:cord, powergrid:string_light_cord, powergrid:block_wire.

### `config/entityculling.json` (09.12.2026)

Снаряды Create Missiles и волшебная стрела Iron's Spells добавлены в `tickCullingWhitelist`, записи удалённого Scorched Guns убраны: снаряд за краем экрана не замирает.

### `config/lithium.properties` (09.12.2026)

`mixin.world.temperature_cache=false`: ModernFix уже убирает этот кэш (`remove_biome_temperature_cache`), два мода правили одну функцию, в логе был конфликт.

### `config/servercore/config.yml` (09.12.2026)

Категория `CREATURE` (животные): `mobcap: 15`, `spawn-interval: 1`. ServerCore сам задаёт лимит и частоту появления животных и перекрывает ванильные 10 штук раз в 400 тиков, поэтому значение должно совпадать с правилом `animalMobCap` у Respawning Animals. Животные появляются каждый тик, как монстры, лимит как у мода по умолчанию.

### `config/spawngroups-common.toml` - свой мод Spawn Groups (10.12.2026)

Животные из модов (Naturalist, Environmental, Critters and Companions и другие, сейчас 41 вид) переносятся из общей категории животных `CREATURE` в отдельную `spawngroups:wildlife`. У ванильных животных свой лимит 15, у животных из модов свой - 10, и они больше не вытесняют друг друга.

- `cap = 10` - лимит животных из модов вокруг игрока;
- `persistent = false` - как с Respawning Animals: спавн каждый тик, дикие исчезают вдали от игрока; выведенные, прирученные, названные, на поводке и осёдланные остаются;
- `moveAllModded = true`, `include`, `exclude` - кого переносить: `"мод:моб"`, `"мод:*"`, `"#мод:тег"`;
- `exclude = ["quark:stoneling"]` - каменный голем Quark спавнится в основном как монстр в пещерах, его не трогаем.

Те же лимит и интервал вписаны в `config/servercore/config.yml` (категория `SPAWNGROUPS_WILDLIFE`): ServerCore задаёт их своим списком. Исходники и сборка - `tools/spawngroups` (`sh tools/spawngroups/build.sh`).

### Правила мира для Respawning Animals (09.12.2026)

В мире, созданном до установки мода, Respawning Animals сам ставит `persistentAnimals true` и ничего не меняет. Один раз ввести на сервере (лимит `animalMobCap` оставлен по умолчанию, 15):

```
/gamerule persistentAnimals false
```

### `instance.cfg` (09.12.2026)

Память от 256 МБ до 6 ГБ: игра берёт её по мере надобности. Сборщик мусора G1 настроен на короткие паузы (до 50 мс) и ранний запуск, чтобы не было периодических подлагиваний. Работает в MultiMC и Prism при импорте полной сборки.

### `config/locatorbar-server.json` (08.12.2026)

`style`: `REWORKED` -> `CLASSIC`. Полоса направлений к игрокам на полоске опыта, а не вверху экрана, где подсказка Jade. Сервер навязывает стиль игрокам.

## Что я сознательно НЕ менял

- **Matrix Enchanting (Quark)** - оставлен включённым по твоему решению: стол зачарования работает по-квартовски (выбор и комбинирование зачарований).

- **Ванильные настройки графики** (дальность прорисовки и т. п.) - это личный выбор. Совет для GeForce MX130: дальность прорисовки 8-10 чанков, "Облака" - быстрые, частицы - "Уменьшено". Сейчас стоит 8 чанков, это хорошо.
- **Sodium, Lithium, ModernFix, FerriteCore, ImmediatelyFast, BBE, Flywheel** - их настройки по умолчанию уже оптимальны. "Опасные" оптимизации (например, `dynamic_resources` в ModernFix) я не включал: они ломают модели у модов на Create.
- **Две "электрические" системы** (Create Crafts & Additions и Create: Power Grid) - у них похожие предметы (провода, моторы, конденсаторы), но это разные системы, которые не заменяют друг друга. Оставлены обе, общий только цинковый лист (см. KubeJS).
- **Сосна Environmental и сосна Windswept** - две разные породы деревьев с одинаковым названием. Конфигом это не отключить; рецепты не конфликтуют.
- **Строительные блоки-дубли** (плитка из андезита в Bits 'n' Bobs и Caverns & Chasms и т. п.) - не мешают, при одинаковом рецепте Polymorph даёт выбрать результат.

## Ошибки в логе, которые остаются (не опасны)

- `CBCGoingBallistic: Could not parse ... autocannon_cartridge` - внутренняя ошибка мода Going Ballistic с текущей версией Create Big Cannons: для патронов автопушки используется обычная (не "реалистичная") баллистика. Исправит только обновление мода.
- `Sable: Unknown block: copycats:copycat_catwalk` - Sable ищет блок, который Copycats+ отдаёт Create: Connected. Ни на что не влияет.
- `PowerGrid: Native backend failed to load` - Power Grid работает на запасном (чуть более медленном) расчёте сети. Ни на что не влияет.
- Ошибки текстур `amendments:block/signs/farmersdelight/*_canvas_sign` - Amendments не нашёл исходные текстуры цветных холщовых табличек Farmer's Delight, поэтому не смог сгенерировать для них свои варианты: у этих табличек в модифицированном виде (Amendments) может не быть текстуры. На игру не влияет, исправит обновление модов.

---

# Часть 2. Клавиши (09.12.2026)

Все клавиши модов сняты (not set), кроме нужных в игре и контекстных. R и V свободны: каждый ставит туда что удобно (например, вид от третьего лица и выбор блока). Вид от третьего лица - на ванильной F5.

| Клавиша | Действие |
|---|---|
| Z | зум (Just Zoom) |
| Левый Alt | говорить (голосовой чат, режим "нажми и говори") |
| Правый Alt | настройки голосового чата |
| C | ползти (Personality) |
| X | сесть (Personality) |
| M | карта мира (FTB Chunks) |
| ] | приваты и прогрузка чанков (FTB Chunks) |
| B | новая метка на карте (FTB Chunks) |
| N | список меток (FTB Chunks) |
| = / - | масштаб миникарты (FTB Chunks) |
| \ | настройки зума (Just Zoom) |
| G | меню инструментов и пояс Create, Alt-модификатор Create, заполнение copycat-блоков, меню тележек Railways, прокрутка панели заклинаний, планшет и голограмма Create Thrusters (раньше всё это было на Alt) |
| H / J | каст из книги заклинаний / колесо заклинаний (Iron's Spells) |
| K | режим наклона пушки (Create Big Cannons) |
| Y / U | отцепить катапульту / мощность катапульты (Create Thrusters) |
| O / P | поворот детали / смена слоя (Power Grid) |
| I | бинокль Create Radars |

Оставлены как были: клавиши JEI в окне рецептов (U - применения, R - рецепт работает только в окне JEI), Shift у Jade, Shift и Ctrl у Create, W для Ponder, выстрел из пушки, камера Gadgets & Gizmos, катапульта, посох и контроллер Create Thrusters.

Сняты: ванильные "сохранить/загрузить хотбар" и "социальные взаимодействия", меню и конфиги модов, эмоции и прочие клавиши Quark, Curios, клавиши Jade на нумпаде, остальные клавиши голосового чата, Dynamic FPS, Entity Culling, KubeJS, очки Create Thrusters, колчан Supplementaries.

Отключение миникарты (FTB Chunks) не назначено. У тех, кто ставил патч 11, а не полную сборку, не назначены и клавиши ], B и N.

Приваты и прогрузка чанков настраиваются в `config/ftbchunks-world.snbt` на сервере: лимитов нет (1000000), `force_load_mode: "always"` - прогрузка работает и без игроков в сети.

`options.txt` приходит только с полной сборкой: патч его не трогает, чтобы не сбить личные настройки.
