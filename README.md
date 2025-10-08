# 📸 Winline Bot Images Repository

Репозиторий для хранения изображений для Telegram бота поддержки Winline.

## 📂 Структура

```
winline-bot-images/
├── priority/              # Winline Priority (программа лояльности)
│   ├── categories.jpg     # ⏳ Экран выбора 4 из 7 категорий
│   ├── cashback_claim.jpg # ⏳ Где забрать кешбэк
│   └── calendar.jpg       # ⏳ Календарь напоминание (1-3 число)
│
├── daily_freebet/         # Ежедневный фрибет
│   ├── wheel.jpg          # ⏳ Колесо фрибетов
│   ├── progress_7days.jpg # ⏳ Прогресс сбора 7 символов
│   └── conditions.jpg     # ⏳ Условия (10,000₽ оборот)
│
├── general/               # Общие разделы
│   ├── my_bonuses_menu.jpg # ⏳ Меню "Мои бонусы"
│   ├── verification.jpg    # ⏳ Верификация
│   ├── deposit_sbp.jpg     # ⏳ Пополнение через СБП
│   └── withdrawal.jpg      # ⏳ Вывод средств
│
├── welcome/               # Приветственный бонус
│   └── bonus_3000.jpg     # ⏳ Баннер бонуса 3000
│
└── responsible_gaming/    # Ответственная игра
    └── limits.jpg         # ⏳ Настройки лимитов
```

**Легенда:**
- ✅ Загружено
- ⏳ Ожидает загрузки
- ❌ Требуется переснять

---

## 📋 Требования к изображениям

### Формат
- **Типы файлов:** JPG или PNG
- **Максимальный размер:** 5 MB
- **Рекомендуемое разрешение:**
  - Вертикальные (скриншоты телефона): 1080x1920
  - Горизонтальные: 1920x1080

### Качество
✅ Четкий текст
✅ Хорошее освещение
✅ Без размытия
✅ Актуальный интерфейс

---

## 🚀 Как загрузить изображения

### Вариант 1: Через веб-интерфейс GitHub (проще)

1. Откройте нужную папку на GitHub
2. Нажмите **"Add file"** → **"Upload files"**
3. Перетащите изображения
4. Нажмите **"Commit changes"**

### Вариант 2: Через командную строку

```bash
# Клонируйте репозиторий (один раз)
git clone https://github.com/Cooldom66671/winline-bot-images.git
cd winline-bot-images

# Скопируйте ваши скриншоты в соответствующие папки
cp ~/Desktop/priority_categories.jpg priority/categories.jpg
cp ~/Desktop/wheel.jpg daily_freebet/wheel.jpg
# ... и так далее

# Загрузите на GitHub
git add .
git commit -m "Add screenshots"
git push origin main
```

---

## 🔗 Как получить URL изображения

После загрузки файла:

1. Откройте файл на GitHub
2. Нажмите кнопку **"Raw"**
3. Скопируйте URL из адресной строки

**Формат URL:**
```
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/папка/файл.jpg
```

**Пример:**
```
https://raw.githubusercontent.com/Cooldom66671/winline-bot-images/main/priority/categories.jpg
```

---

## 📸 Что снимать для каждого файла

### priority/categories.jpg
**Что показать:** Экран выбора категорий Winline Priority
**Как найти:** Приложение → Программа лояльности → Winline Priority → Выбрать категории
**Важно:** Должно быть видно 7 категорий с чекбоксами и подпись "Выберите 4 из 7"

### priority/cashback_claim.jpg
**Что показать:** Начисленный кешбэк в разделе "Мои бонусы"
**Как найти:** Приложение → Мои бонусы → найдите кешбэк Priority
**Важно:** Кнопка "Забрать" или "Активировать"

### daily_freebet/wheel.jpg
**Что показать:** Колесо фрибетов
**Как найти:** После выполнения условия (10,000₽ ставок за день)
**Важно:** Колесо с секторами (200, 400, 1000, 5000, спец-символ)

### daily_freebet/progress_7days.jpg
**Что показать:** Прогресс сбора 7 спец-символов
**Как найти:** В разделе ежедневного фрибета
**Важно:** Полоска прогресса с символами

### general/my_bonuses_menu.jpg
**Что показать:** Главное меню "Мои бонусы"
**Как найти:** Главный экран → иконка подарка 🎁
**Важно:** Список всех доступных бонусов

### general/verification.jpg
**Что показать:** Экран верификации
**Как найти:** Настройки → Верификация → Ввод паспортных данных
**Важно:** Форма ввода данных паспорта

### general/deposit_sbp.jpg
**Что показать:** Процесс пополнения через СБП
**Как найти:** Пополнить → СБП
**Важно:** Пошаговая инструкция

### general/withdrawal.jpg
**Что показать:** Форма вывода средств
**Как найти:** Вывести → Выбор способа
**Важно:** Форма с полями суммы и реквизитов

### welcome/bonus_3000.jpg
**Что показать:** Баннер приветственного бонуса
**Как найти:** Главный экран для нового пользователя или раздел "Промо"
**Важно:** Яркий баннер с суммой 3000₽

### responsible_gaming/limits.jpg
**Что показать:** Настройки лимитов
**Как найти:** Настройки → Ответственная игра → Лимиты
**Важно:** Формы для установки лимитов на депозиты/ставки

---

## ✅ Статус загрузки

| Файл | Путь | Статус | Комментарий |
|------|------|--------|-------------|
| Priority Categories | priority/categories.jpg | ⏳ | Ожидает |
| Priority Cashback | priority/cashback_claim.jpg | ⏳ | Ожидает |
| Priority Calendar | priority/calendar.jpg | ⏳ | Опционально |
| Daily Wheel | daily_freebet/wheel.jpg | ⏳ | Ожидает |
| Daily Progress | daily_freebet/progress_7days.jpg | ⏳ | Ожидает |
| Daily Conditions | daily_freebet/conditions.jpg | ⏳ | Опционально |
| My Bonuses Menu | general/my_bonuses_menu.jpg | ⏳ | Ожидает |
| Verification | general/verification.jpg | ⏳ | Ожидает |
| Deposit SBP | general/deposit_sbp.jpg | ⏳ | Ожидает |
| Withdrawal | general/withdrawal.jpg | ⏳ | Ожидает |
| Welcome Bonus | welcome/bonus_3000.jpg | ⏳ | Ожидает |
| Limits Settings | responsible_gaming/limits.jpg | ⏳ | Опционально |

---

## 🆘 Если нет доступа к приложению

Можно использовать:
1. **AI-генерацию** (DALL-E, Midjourney)
2. **Mockup сервисы** (Figma, Sketch)
3. **Placeholder изображения** (временно работают уже сейчас!)

---

## 🔄 После загрузки

1. Обновите `IMAGE_LIBRARY.md` в основном репозитории
2. Замените placeholder URL на реальные GitHub URL
3. Перезагрузите базу знаний: `python3 upload_kb.py`

---

**Последнее обновление:** 2025-10-08
**Автор:** Winline Bot Team
