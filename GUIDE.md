# TaCZ GunPaint 0.19.0

[English](#english) · [Русский](#русский) · [Versions / Версии](#versions)

## English

### Installation

1. Choose the [GunPaint file](https://modrinth.com/mod/tacz-gunpaint/versions) for your exact Minecraft version and loader. Check the tested combinations below.
2. Add TaCZ on Forge and NeoForge, or TaCZ Refabricated with Fabric API and Forge Config API Port on Fabric. Copy the JARs into the instance’s `mods` folder.
3. On multiplayer, match the GunPaint and TaCZ builds on the client and dedicated server. Install JEI on the client if you want to look up crafting recipes and table operations in game.

### Paint and save a skin

1. Place a TaCZ gun or individual attachment in the Gun Paint Table and select **Paint**.
2. Paint on the flat texture or switch to **3D**. Right-drag to rotate, middle-drag to pan, and scroll to zoom. The attachment toggle shows or hides installed parts in the 3D preview. To paint an attachment separately, put that attachment in the table.
3. Save the sketch to your library to keep its layers. When you are ready to apply a changed skin, put a paint jar in the material slot and select **Apply**. A full jar covers eight applications.

### Crafting and upkeep

- **Paint Mixing Table.** Make pigment from one each of red, orange, yellow, green, blue, purple, white, and black dye. Make binder from a water bottle and a slimeball. Make an empty jar from a glass bottle and an iron nugget. Combine one pigment, one binder, and one empty jar to make paint.
- **Varnishing Workbench.** Combine a binder and a honeycomb to make varnish. Apply it to a painted item to permanently seal the skin.
- **Gun Labeling Table.** Place a TaCZ gun and a name tag in the table. Choose a label, font, and color, then take the renamed gun from the same slot.
- **Gun Smithing Bench.** Repair a gun using spare parts or a compatible donor gun. Use attachment spare parts for an attachment with durability.

### Move a sketch between instances

1. Open the sketch library from a paint table. Select the sketch and choose **Export**. GunPaint writes a `.nbt` file to `gunpaint_exports` in the local game instance.
2. Copy the `.nbt` file to the computer where you will import it. Open a paint table and its library in the target world or server, select **Import**, and choose the file. Open the sketch with the matching item model.
3. Keep a backup of the exported file. For a whole-instance backup, include `gunpaint_library` from the instance or server folder.

## Русский

### Установка

1. Выберите [файл GunPaint](https://modrinth.com/mod/tacz-gunpaint/versions) для вашей версии Minecraft и загрузчика. Проверенные сочетания указаны в таблице ниже.
2. Для Forge и NeoForge добавьте TaCZ. Для Fabric добавьте TaCZ Refabricated, Fabric API и Forge Config API Port. Положите JAR-файлы в папку `mods` сборки.
3. Для игры по сети используйте одинаковые сборки GunPaint и TaCZ на клиенте и сервере. JEI можно поставить на клиент для просмотра рецептов и операций на столах.

### Как нарисовать и сохранить скин

1. Положите оружие или отдельную деталь TaCZ на стол покраски и нажмите **«Рисовать»**.
2. Работайте по развёртке или переключитесь в **3D**. Правой кнопкой мыши вращайте модель, средней кнопкой двигайте её, колёсиком приближайте. Переключатель обвеса показывает установленные детали в 3D. Чтобы покрасить саму деталь, положите её в стол отдельно.
3. Сохраните эскиз в библиотеку, чтобы сохранить слои. Для нанесения изменённого скина положите банку краски в слот материала и нажмите **«Нанести»**. Полной банки хватает на восемь нанесений.

### Рецепты и обслуживание

- **Стол смешивания.** Для пигмента нужны красный, оранжевый, жёлтый, зелёный, синий, фиолетовый, белый и чёрный красители. Для связующей основы нужны бутылочка воды и сгусток слизи. Для пустой банки нужны пузырёк и железный самородок. Смешайте по одной единице пигмента, основы и пустой банки, чтобы получить краску.
- **Стол лакировки.** Сделайте лак из связующей основы и пчелиных сот. Нанесите лак на окрашенный предмет, чтобы закрепить рисунок навсегда.
- **Стол маркировки.** Положите оружие TaCZ и бирку, выберите название, шрифт и цвет. Заберите переименованное оружие из того же слота.
- **Оружейный кузнечный стол.** Восстановите оружие запчастями или подходящим оружием-донором. Для обвеса с ресурсом нужны запчасти для обвеса.

### Как перенести эскиз между сборками

1. Откройте библиотеку на столе покраски, выберите эскиз и нажмите **«Выгрузить»**. Файл `.nbt` появится в папке `gunpaint_exports` вашей сборки.
2. Скопируйте файл на компьютер, где будете импортировать эскиз. Откройте библиотеку в нужном мире или на сервере, нажмите **«Импорт»** и выберите файл. Для открытия эскиза используйте предмет подходящей модели.
3. Сохраните резервную копию экспорта. Для резервной копии всей библиотеки скопируйте `gunpaint_library` из папки сборки или сервера.

## Versions

| Minecraft | Tested loader / Загрузчик | Java | Tested TaCZ / Версия TaCZ |
| --- | --- | --- | --- |
| 1.18.2 | Forge 40.3.0 | 17 | 1.1.4-hotfix2 |
| 1.19.2 | Forge 43.5.0 | 17 | 1.1.4-hotfix2 |
| 1.20 | Forge 46.0.14 | 17 | 1.1.7-hotfix |
| 1.20 | Fabric Loader 0.17.2 | 17 | Refabricated 0.1.2-forge1.1.6-hotfix |
| 1.20.1 | Forge 47.4.28 | 17 | 1.1.8-hotfix2 |
| 1.20.1 | NeoForge 47.1.106 | 17 | 1.1.8-hotfix2 |
| 1.20.1 | Fabric Loader 0.17.2 | 17 | Refabricated 0.7.1-forge1.1.8-hotfix2 |
| 1.21.1 | NeoForge 21.1.251 | 21 | 1.2.0-hotfix or 1.1.8-hotfix-r7 |
| 1.21.1 | Fabric Loader 0.17.2 | 21 | Refabricated 0.7.0-forge1.1.8-hotfix |

| Minecraft on Fabric / Minecraft на Fabric | Fabric API | Forge Config API Port |
| --- | --- | --- |
| 1.20 | 0.83.0+1.20 | 7.0.0 |
| 1.20.1 | 0.92.6+1.20.1 | 8.0.3 |
| 1.21.1 | 0.116.5+1.21.1 | 21.1.6 |
