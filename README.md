# React Components Demo

## Опис проєкту

Цей проєкт демонструє різницю між **Stateful** та **Stateless** компонентами в React. Додаток завантажує список користувачів з API та відображає їх у вигляді карток.

## Технології

| Технологія          | Версія | Призначення                  |
| ------------------- | ------ | ---------------------------- |
| **React**           | 19.2.0 | Бібліотека для створення UI  |
| **TypeScript**      | 5.9.3  | Типізація JavaScript         |
| **Vite (Rolldown)** | 7.2.5  | Збірщик та dev-сервер        |
| **Bootstrap**       | 5.3.8  | CSS фреймворк для стилізації |
| **ESLint**          | 9.39.1 | Лінтер для перевірки коду    |

## Структура проєкту

```
my-react-app/
├── src/
│   ├── components/
│   │   ├── StatefulComponent.tsx
│   │   ├── StatelessComponent.tsx
│   │
│   ├── types/
│   │   └── User.interface.ts
│   │
│   ├── App.сss
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── public/
├── package.json
├── README.md
└── ...
```

## Компоненти

### StatefulComponent (Stateful)

- Використовує хуки `useState` та `useEffect`
- Зберігає стан списку користувачів
- Виконує HTTP запит до JSONPlaceholder API
- Передає дані до дочірнього компонента через props

### StatelessComponent (Stateless)

- Не має власного стану
- Приймає масив користувачів через `props`
- Відповідає лише за відображення даних
- Використовує Bootstrap для стилізації карток

## API

Проєкт використовує безкоштовний API:

- **URL:** `https://jsonplaceholder.typicode.com/users`
- **Метод:** GET
- **Дані:** Список користувачів (id, name, email)
