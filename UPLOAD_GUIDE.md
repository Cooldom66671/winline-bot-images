# 📤 Быстрая инструкция по загрузке изображений

## 🎯 Самый простой способ (через браузер)

### Шаг 1: Откройте GitHub
Перейдите: https://github.com/Cooldom66671/winline-bot-images

### Шаг 2: Выберите папку
Например: `priority/`

### Шаг 3: Загрузите файл
1. Нажмите **"Add file"** → **"Upload files"**
2. Перетащите ваш скриншот
3. Переименуйте если нужно (например в `categories.jpg`)
4. Нажмите **"Commit changes"**

### Шаг 4: Получите URL
1. Откройте загруженный файл
2. Нажмите кнопку **"Raw"**
3. Скопируйте URL из адресной строки

**Готово!** Этот URL можно использовать в боте.

---

## 📋 Список файлов для загрузки (минимум)

### Обязательные (6 файлов):

1. **priority/categories.jpg** - Выбор категорий Priority
2. **daily_freebet/wheel.jpg** - Колесо фрибетов
3. **general/my_bonuses_menu.jpg** - Меню "Мои бонусы"
4. **general/verification.jpg** - Верификация
5. **general/deposit_sbp.jpg** - Пополнение СБП
6. **welcome/bonus_3000.jpg** - Приветственный бонус

### Опциональные (6 файлов):

7. priority/cashback_claim.jpg
8. priority/calendar.jpg
9. daily_freebet/progress_7days.jpg
10. daily_freebet/conditions.jpg
11. general/withdrawal.jpg
12. responsible_gaming/limits.jpg

---

## 🔗 Формат URL после загрузки

```
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/папка/файл.jpg
```

**Примеры:**
```
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/priority/categories.jpg
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/daily_freebet/wheel.jpg
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/general/my_bonuses_menu.jpg
```

---

## ✅ После загрузки всех изображений

Сообщите мне, и я:
1. Обновлю `IMAGE_LIBRARY.md` с вашими URL
2. Заменю placeholder в `WINLINE_KB_MASTER.md`
3. Загружу обновленную базу в OpenAI

**Или сделайте сами:**
1. Откройте `knowledge_base_export/updated/IMAGE_LIBRARY.md`
2. Замените `via.placeholder.com` URL на ваши GitHub URL
3. Откройте `knowledge_base_export/updated/WINLINE_KB_MASTER.md`
4. Замените все placeholder URL (Ctrl+H)
5. Запустите: `python3 knowledge_base_export/updated/upload_kb.py`

---

## 💡 Если нет скриншотов

**Вариант 1:** Используйте AI (DALL-E, Midjourney)
```
Промпт для AI:
"Create a mobile app screenshot showing Winline betting app interface with Priority categories selection screen, 7 sport categories with checkboxes, 4 selected, Russian interface, modern design, realistic phone mockup"
```

**Вариант 2:** Placeholder работают уже сейчас!
- Бот уже настроен с временными изображениями
- Реальные можно добавить потом без остановки бота

---

**Вопросы?** Спросите меня!
