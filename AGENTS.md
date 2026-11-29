<!-- Копия. Источник: agent-rules/tree/minecraft/mods/patchouli-button-rework-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Patchouli Button Rework — инструкции для AI-агентов

Порт Patchouli Button на Minecraft 1.21.1, NeoForge и Fabric. Кнопка инвентаря и экран настроек. Книга Patchouli этому моду не нужна: он сам про чужую кнопку.

## Опыт

Новые уроки — `agent-rules/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

`GuiBookLanding.init` переопределяет `Screen.init`, поэтому в боевом Fabric он называется `method_25426`. Миксины — Kotlin, и Fabric-сборка ставит `loom.mixin.useLegacyMixinAp = false`: процессор аннотаций Java их не видит, а tiny-remapper переименовывает цели прямо в `remapJar`. После правки миксина проверь, что в классе из `fabric/build/libs` цель стала `method_…` или `field_…`. С именем Mojmap Patchouli грузит класс книги на пакете достижений, и клиент Fabric при входе в мир отключается с `Network Protocol Error`. Dev-клиент, главное меню и выделенный сервер этого не показывают.

Словарь животных Alex's Mobs открывает только клиентский прокси мода, `AlexsMobs.PROXY.openBookGUI(ItemStack)`. Серверной процедуры, как у справочника Critters and Crawlers и атласа More Critters, у него нет, поэтому книга сборки открывает его сама, без пакета на сервер. Его книга Citadel на первом кадре и при каждом перелистывании зовёт `clearWidgets()`, поэтому кнопку «Назад» `CompendiumReturn` не добавляет в виджеты экрана, а рисует поверх него и сама ловит клик. Закрытие гайда через Esc ставит экран `null`, а ни Fabric, ни NeoForge не передают это в `onOpening`. Поэтому тик клиента без экрана сбрасывает `pending` и `external`, иначе кнопка «Назад» появилась бы на следующем инвентаре или чате.

Справочник Sengoku сборка выдаёт достижением на первом тике. Книга сборки снимает его, как любую стартовую книгу, и открывает из своего списка: владелец хочет, чтобы на старте у игрока была одна книга.

## Скиллы

Сборка/загрузчик: `agent-rules/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Правила

- Общие правила (поиск, Kotlin, jar, issues, git): `minecraft/mods/AGENTS.md` и `agent-rules/skills/mc-mod-build/SKILL.md`.

CDN: только через `modpacks`; см. `agent-rules/skills/mc-modpack-cdn/SKILL.md`.

## Готово

См. `agent-rules/skills/mc-mod-build/SKILL.md`.

## Локальные инструменты

Kidou/CDN: `agent-rules/skills/mc-modpack-cdn/SKILL.md` и `minecraft/modpacks/AGENTS.md`.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

## Modrinth

На Modrinth у каждой пары версии Minecraft и загрузчика одна версия: самая новая. Релиз снимает прежние версии этого слота и ставит на их место текущий jar.

## Craft Anything

См. `agent-rules/skills/craft-anything/SKILL.md`.

Порт кнопки уже есть на NeoForge и Fabric 1.21.1. Книга Patchouli этому моду не нужна, и jar Patchouli заново не вскрывают. Поиск другого порта идёт раньше. Deep выключен. Кнопка инвентаря и экран настроек остаются в этом исходнике.
