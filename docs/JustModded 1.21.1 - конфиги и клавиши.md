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

# Часть 2. Конфликты клавиш

Принцип: при конфликте клавиша остаётся за более важной функцией, второстепенная переносится на свободную клавишу. Ванильные клавиши не трогал. Не трогал и "контекстные" клавиши, которые срабатывают только с определённым предметом в руке или в своём интерфейсе (инструменты Create Gadgets & Gizmos, Power Grid, Simulated, модификаторы Create на Alt/Ctrl/Shift, клавиши JEI в окне рецептов): они друг другу не мешают.

| Действие | Было | Стало | Почему |
|---|---|---|---|
| Curios: открыть слоты аксессуаров | G | **Y** | G - меню групп голосового чата (важнее в игре с друзьями); Curios открывают редко, плюс в инвентаре есть кнопка |
| Supplementaries: выбор стрелы в колчане | V | **B** | V - меню голосового чата (стандарт Simple Voice Chat, его все знают); B рядом с V |
| Create Radars: использовать бинокль | V | **I** | V - меню голосового чата |
| Personality: сесть | Z | **O** | Z - смена ряда хотбара Quark (Hotbar Changer), это полезнее в игре; сидеть - косметика |
| KubeJS: Kubedex | K | **не назначено** | Инструмент для разработчиков сборки, игрокам не нужен; K остаётся за "блокировкой поворота" Quark |

Оставлено как есть (конфликт формальный):
- **C** - "ползти" (Personality) и "сохранить хотбар" (ванильная, работает только в творческом режиме); "режим наклона" Create Big Cannons работает, только когда сидишь за пушкой.
- **H** - "скрыть иконки" голосового чата и клавиша очков Gadgets & Gizmos (работает, только когда очки надеты).
- **R, Tab, Space, D, S, T, X, W** - второе назначение у них контекстное (инструменты Power Grid / Gadgets & Gizmos / Simulated в руке, Ponder - только при наведении на предмет).
- В `options.txt` остались строки клавиш удалённых модов (Iron's Spellbooks, Cataclysm) - игра сама уберёт их при следующем сохранении настроек.
