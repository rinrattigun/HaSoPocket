# HaSoPocket 1.0
Установка вручную: распакуйте папку HaSoPocket в SillyTavern/public/scripts/extensions/third-party/HaSoPocket. Перезагрузите страницу, откройте меню расширений (волшебная палочка) → HaSoPocket. Выберите одного персонажа. Смена персонажа через профиль сбрасывает прогресс. Все действия локальные, API не используется. CSS изолирован Shadow DOM. Пример CSS: `.bubble { border-color: #222; }`. Учёт отсутствия ограничен 48 часами; мини-игры не включены. Шрифт системный monospace. Сборка не проверена в запущенной SillyTavern.

## 1.4.0
API uses the active SillyTavern connection through context.generateRaw; no separate credentials. Requires a SillyTavern version exposing the object-form generateRaw API. Browser layout and mocked generation tested at 320×568, 390×844, 430×932, 844×390 and 1280×800. Live provider integration not tested.
