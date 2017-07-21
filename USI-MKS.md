# FAQ
### Я слышал, что MKS очень сложный - это правда?
_MKS имеет значительную глубину и широту, но при условии, что вы не пытаетесь делать все сразу, вы найдете, что кривая обучения может быть довольно разумной. Начните с жизнеобеспечения и не пытайтесь строить все сразу. Образцы, полученные с небольшой базой, быстро масштабируются для более крупных._


### Кажется, я не могу подойти со 100-процентной самодостаточной базой за один запуск - что я делаю не так?
_Строить самодостаточную колонию тяжело. Как ... ДЕЙСТВИТЕЛЬНО тяжело. Это требует много запусков и большой работы. Идея MKS состоит в том, что речь идет не о том, чтобы свалить базу в кучу и собрать. Скорее, это путешествие, чтобы добраться до этой точки, что это было круто. Так что ... тебе понадобятся еще несколько ракет._


# Habitation
Жилище измеряется в «Kerbal/Месяц» (30 шестичасовых Kerbin-Дней). Все части, которые имеют вместимость экипажа, обеспечивают 1/4 от Кербел-Месяца проживания на одно место (Например, Командный блок Mk1 обеспечивает 7,5 шестичасовых дней проживания). Время пребывания делится поровну между всеми Кебабами на борту. Например, у Mk1-2 Command Pod есть 21,5 kerbal дней времени проживания для одного kerbal (7.5 дней x 3 места / 1 kerbal). Когда этот бочонок переполнен, у каждого кебала только 7,5 дней владения кибер-днями (7,5 дней x 3 места / 3 кебала). Более специализированные части могут предоставить дополнительное жилье.

Кербалы могут оставаться в ограниченном пространстве вдали от дома так долго, до того, как случаются плохие вещи. Каждый кербал имеет два работающих такта, которые определяют этот предел времени. Эти значения отображаются для каждого активного керала в окне USI-LS.


**Hab time** - как долго kerbal будет счастлив на своем текущем корабле.

**Home time** - как долго kerbal будет счастлив, прежде чем начать тосковать по Kerbin


# Блок-схемы преобразования ресурсов
![Блок-схемы преобразования ресурсов](https://camo.githubusercontent.com/77466cb6a5523d8394ce7e9cb94d05a4842c3658/687474703a2f2f692e696d6775722e636f6d2f595944586574582e706e67)

# Важная ссылка с примерами всех конвертаций:
[link](https://docs.google.com/presentation/d/1MF9iXJfcId5jF0TCA_gln0vcCXHmlHQK_Y83DvOLBvE/pub?start=false&loop=true&delayms=3000#slide=id.g197d20f108_0_47)

## Resources DescriptionНебольшая серия Ranger предназначена как самый простой способ развертывания базовых модулей. Они жертвуют небольшими размерами с необходимостью развертывания больших материальных наборов. Части также имеют более низкий коэффициент эффективности, чем другие два класса.
Средняя серия Duna обеспечивает лучшую производительность, основанную на стандартизированных конфигурациях посадочного модуля. Они могут использовать модули Ranger либо как прямую поддержку, либо как энхансеры.
Серия Tundra, самая крупная из трех, имеет форм-фактор 2,5 и 3,75, который хорошо служит либо как приземленная, либо как орбитальная база.

| Resource          | Mass     | Value  | Description
|-------------------|----------|-------:|:-----------------
| `Chemicals`         | 0.002500 | 16.00  | Produced from `Minerals`. A component of `MaterialKits` and `RefinedExotics`.
| `ColonySupplies`    | 0.001556 | 15.00  | Represents medical supplies, recreational materials, and luxury goods. Produced from `MaterialKits`, `SpecializedParts`, and `Organics`. Expended to lengthen or reset the habitation timers of kerbals.
| `DepletedFuel`      | 0.010970 | 0.00   | Nuclear fuel that has been used up. Produced as a waste product by reactors. Can be bred back to `EnrichedUranium` at a loss.
| `Dirt`              | 0.001600 | 0.30   | Miscellaneous junk mined from the ground. Used to grow `Supplies` or `Organics`; or sifted to extract low quantities of all other mineable resources, based on planetary average availability.
| `EnrichedUranium`   | 0.010970 | 865.00 | Nuclear fuel ready for use. Consumed by reactors to produce `ElectricCharge` and `DepletedFuel` (and very small quantities of `XenonGas`). Centrifuged from raw `Uraninite`, or bred from `DepletedFuel` at a loss.
| `ExoticMinerals`    | 0.002500 | 160.00 | A raw material that can be mined. A component of `RefinedExotics`.
| `Fertilizer`        | 0.001000 | 2.00   | Food for plants. Produced from `Gypsum` or `Minerals`. A component of `Supplies` and `Organics`.Небольшая серия Ranger предназначена как самый простой способ развертывания базовых модулей. Они жертвуют небольшими размерами с необходимостью развертывания больших материальных наборов. Части также имеют более низкий коэффициент эффективности, чем другие два класса.
Средняя серия Duna обеспечивает лучшую производительность, основанную на стандартизированных конфигурациях посадочного модуля. Они могут использовать модули Ranger либо как прямую поддержку, либо как энхансеры.
Серия Tundra, самая крупная из трех, имеет форм-фактор 2,5 и 3,75, который хорошо служит либо как приземленная, либо как орбитальная база.
| `Gypsum`            | 0.005500 | 0.01   | A raw material that can be mined. Crushed to produce `Fertilizer`.
| `Hydrates`          | 0.001500 | 0.50   | A raw material that can be mined. Processed into `Water`.
| `Karbonite`         | 0.002500 | 0.32   | A raw material that can be mined. Primarily used in the Karbonite mod to produce fuel. Can also be processed into `Water`.
| `LqdHydrogen`       | 0.000071 | 0.04   | A type of fuel used by the mods [CryoEngines](http://forum.kerbalspaceprogram.com/index.php?/topic/106089-121-cryogenic-engines-high-isp-chemical-rockets-nov-18-various-fixes/) and [KerbalAtomics](http://forum.kerbalspaceprogram.com/index.php?/topic/130503-121-kerbal-atomics-fancy-nuclear-engines-nov-18-various-fixes/). See those mods for details on cryogenic storage. MKS includes several [Kontainers | Parts: Kontainers] that can be used as cryogenic storage if CryoTanks is installed; it also adds an option to the ISRU converter to split `Water` into `LqdHydrogen` and `Oxidizer`.
| `Machinery`         | 0.003780 | 15.80  | Most modules must be filled with `Machinery` to operate at full efficiency; filling them partially with `Machinery` will result in partial efficiency. Those modules slowly consume their `Machinery`, producing `Recyclables` as a waste product. Produced from `MaterialKits` and `SpecializedParts`.
| `Material Kits`     | 0.001000 | 2.00   | Produced from `Chemicals`, `Metals`, and `Polymers`. A component of `ColonySupplies` and `Machinery`. If ExtraplanetaryLaunchpads is installed with MKS, `MaterialKits` are the primary component of vessels constructed off-world.
| `Metallic Ore`      | 0.005500 | 1.76   | A raw material mined from the ground. Used to produce `Metals`.
| `Metals`            | 0.007800 | 14.24  | Produced from `MetallicOre`. A component of `MaterialKits`.
| `Minerals`          | 0.002700 | 0.80   | A raw material mined from the ground. Used to produce `Chemicals`.
| `Mulch`             | 0.001000 | 0.00   | Produced by Kerbals as waste when they consume `Supplies`. Combined with `Fertilizer` to grow more `Supplies`.
| `Organics`          | 0.001000 | 0.50   | Advanced crops. Produced from `Fertilizer`, `Water`, and either `Substrate` or `Dirt`; note that a small amount of `Organics` is required as a "seed crop." A component of `ColonySupplies`.
| `Polymers`          | 0.001040 | 8.00   | Produced from Substrate. Used to produce `MaterialKits`.
| `RareMetals`        | 0.007800 | 140.00 | A raw material that can be mined. A component of `RefinedExotics`.
| `Recyclables`       | 0.003780 | 7.00   | Produced by converters as waste when they consume `Machinery`. Can be recycled into `Chemicals`, `Metals`, and `Polymers`.
| `RefinedExotics`    | 0.005200 | 250.00 | Produced from `Chemicals`, `ExoticMinerals`, and `RareMetals`. A component of `SpecializedParts`.
| `Silicates`         | 0.000250 | 0.01   | A raw material that can be mined. Used to produce `Silicon`.
| `Silicon`           | 0.000233 | 0.02   | Produced from Silicates. A component of `SpecializedParts`.
| `SpecializedParts` | 0.003780 | 32.00  | Advanced electronics. Produced from `RefinedExotics` and `Silicon`. A component of `ColonySupplies` and `Machinery`. If Extraplanetary Launchpads is installed with MKS, `SpecializedParts` are a secondary component of vessels constructed off-world.
| `Substrate`         | 0.001600 | 0.30   | A raw material that can be mined. Used to produce `Polymers`, or as a component of `Supplies` and `Organics`.
| `Supplies`          | 0.001556 | 15.00  | Represents the food, water, and oxygen that Kerbals require. If USI Life Support is installed, Kerbals will consume `Supplies` and produce `Mulch` as waste. Produced from `Mulch` and `Fertilizer`; or from `Fertilizer`, `Water`, and either `Dirt` or `Substrate`.
| `Uraninite`         | 0.007500 | 0.70   | A raw material that can be mined. Centrifuged into `EnrichedUranium`.
| `Water`             | 0.001000 | 0.00   | A raw material that can be mined, or produced from `Hydrates`. Used to grow `Supplies` and `Organics`. Can also be used in high-efficiency recyclers to greatly reduce the `Supplies` that Kerbals consume. Can be split in the ISRU into `LqdHydrogen` and `Oxidizer`.



Life Support

Использование модуля поддержки жизнеобеспечения USI-LS с помощью MKS может поможет игрокам, если игроки хотят оценивать затраты, риски и бонусы, связанные миссией исключительно с использованием расходных материалов для обеспечения жизнеобеспечения или вложением инвестиций в постоянную колонию. Но, как говорится, это не просто одна парниковая часть (хотя производство продуктов питания является частью мода). Скорее, это придется делать целую колонизационную игру KSP веселым и сложным способом. После полного развития планетарная колония MKS может обеспечить самоподдерживающийся обмен веществ. Из-за того, как разработан MKS, орбитальные колонии всегда будут иметь некоторую степень потери и нуждаться в периодических поставках из Кербина или близлежащей наземной базы.

Модификатор USI_LS также включает в себя конструкцию Habitation, где у Kerbals будет пространство для перемещения если они раздражены. Они также любят Кербина, и если не будут предприняты серьезные усилия для создания комфортных условий для дома, известных как ColonySupplies, им, в конечном счете, нужно будет вернуться на Кербин.

#Part Series
Есть три класса частей колонизации. Каждая из них имеет свою цель в строительстве своей колонии.

* Небольшая серия Ranger предназначена как самый простой способ развертывания базовых модулей. Они жертвуют небольшими размерами с необходимостью развертывания больших материальных наборов. Части также имеют более низкий коэффициент эффективности, чем другие два класса.
* Средняя серия Duna обеспечивает лучшую производительность, основанную на стандартизированных конфигурациях посадочного модуля. Они могут использовать модули Ranger либо как прямую поддержку, либо как энхансеры.
* Серия Tundra, самая крупная из трех, имеет форм-фактор 2,5 и 3,75, который хорошо служит либо как приземленная, либо как орбитальная база.


