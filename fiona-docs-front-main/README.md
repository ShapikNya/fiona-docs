# Fiona Docs Front (Preact + Tailwind CSS + DaisyUI)

Современная стартовая страница и шаблон приложения на стеке:
- **[Preact 10](https://preactjs.com/)** — ультра-легковесная (~3.5 КБ) альтернатива React на чистом JavaScript (JSX).
- **[Vite 6](https://vitejs.dev/)** — мгновенный сервер разработки и оптимизированная сборка.
- **[Tailwind CSS 3](https://tailwindcss.com/)** — утилитарная CSS-стилизация.
- **[DaisyUI 4](https://daisyui.com/)** — библиотека семантических UI-компонентов и тем.

---

## 🚀 Быстрый старт

### Запуск сервера разработки
```bash
npm run dev
```
После запуска откройте в браузере адрес (обычно `http://localhost:5173`).

### Сборка проекта (production)
```bash
npm run build
```

### Предпросмотр собранной версии
```bash
npm run preview
```

---

## 📁 Структура проекта

```text
├── index.html                   # Корневой HTML-файл с темой DaisyUI (data-theme)
├── vite.config.js               # Конфигурация Vite с @preact/preset-vite
├── tailwind.config.js           # Конфигурация Tailwind CSS и плагина DaisyUI
├── postcss.config.js            # Конфигурация PostCSS
├── .npmrc                       # Настройки реестра npm
└── src/
    ├── main.jsx                 # Точка входа Preact (render)
    ├── app.jsx                  # Главный компонент приложения (управление темами)
    ├── index.css                # Директивы Tailwind CSS (@tailwind)
    └── components/
        ├── Navbar.jsx           # Навигация, логотип и селектор тем
        ├── Hero.jsx             # Главный баннер (Hero section)
        ├── Stats.jsx            # Блок статистики DaisyUI
        ├── Features.jsx         # Карточки возможностей стека
        ├── InteractiveShowcase.jsx # Интерактивные демо: счетчик (useState), слайдер, модалка, табы
        ├── ComponentsPreview.jsx   # Галерея кнопок, бейджей, прогресс-баров, форм
        └── Footer.jsx           # Подвал страницы
```

---

## 🎨 Переключение тем DaisyUI

В проект подключены темы:
`nord`, `light`, `dark`, `cupcake`, `cyberpunk`, `synthwave`, `retro`, `dracula`, `night`.

Переключение темы осуществляется динамически через хук `useState` и атрибут `data-theme` на теге `<html>`, с автоматическим сохранением выбранной темы в `localStorage`.