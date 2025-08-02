# Project Context for Claude Code

## 🎯 Project Overview
**Project Name:** {Название проекта}
**Description:** {Краткое описание проекта}
**Repository:** {Ссылка на репозиторий}
**Documentation:** {Ссылки на основную документацию}

## 🏗 Architecture

### Tech Stack
- **Frontend:** {React 18, TypeScript, Next.js 14, etc.}
- **Backend:** {Node.js, Express, FastAPI, etc.}
- **Database:** {PostgreSQL, MongoDB, Redis, etc.}
- **Infrastructure:** {Docker, AWS, Vercel, etc.}
- **Authentication:** {JWT, Auth0, Firebase Auth, etc.}

### Project Structure
```
{project-root}/
├── src/
│   ├── components/    # React компоненты
│   ├── pages/         # Страницы приложения  
│   ├── hooks/         # Custom hooks
│   ├── utils/         # Утилиты
│   └── types/         # TypeScript типы
├── public/            # Статические файлы
├── tests/             # Тесты
└── docs/              # Документация
```

### Key Design Patterns
- **State Management:** {Redux Toolkit, Zustand, Context API}
- **Styling:** {Tailwind CSS, styled-components, CSS modules}
- **Component Architecture:** {Atomic design, Feature-based, etc.}
- **API Integration:** {React Query, SWR, etc.}

## 📋 Development Workflow

### Code Standards
- **Code Style:** {ESLint config, Prettier settings}
- **Naming Conventions:** 
  - Components: PascalCase (UserProfile.tsx)
  - Functions: camelCase (getUserData)
  - Constants: UPPER_SNAKE_CASE
  - Files: kebab-case for utilities, PascalCase for components
- **Commit Messages:** {Conventional commits, own format}
- **Branch Naming:** {feature/*, bugfix/*, hotfix/*}

### Testing Strategy
- **Unit Tests:** {Jest, Vitest, etc.}
- **Integration Tests:** {Testing Library, Cypress, etc.}
- **E2E Tests:** {Playwright, Cypress, etc.}
- **Test Command:** `{npm test, pnpm test, yarn test}`
- **Coverage:** Minimum 80% for critical paths

### Build & Deploy
- **Development:** `{npm run dev, pnpm dev, yarn dev}`
- **Build:** `{npm run build, pnpm build, yarn build}`
- **Lint:** `{npm run lint, pnpm lint, yarn lint}`
- **Type Check:** `{npm run type-check, pnpm type-check}`
- **Deploy:** {Vercel, Netlify, AWS, manual}

## 🔧 Development Setup

### Prerequisites
- **Node.js:** {версия, например v18.0.0+}
- **Package Manager:** {npm, pnpm, yarn}
- **Database:** {PostgreSQL 14+, MongoDB 5+, etc.}
- **Other Tools:** {Docker, Git, etc.}

### Local Development
```bash
# Установка зависимостей
{npm install, pnpm install, yarn}

# Настройка environment
cp .env.example .env.local
# Заполнить необходимые переменные

# База данных
{команды для настройки БД}

# Запуск development сервера
{npm run dev, pnpm dev, yarn dev}
```
## 🔌 External Integrations

### APIs & Services
- **Payment:** {Stripe, PayPal, etc.}
- **Email:** {SendGrid, Mailgun, etc.}
- **Storage:** {AWS S3, Cloudinary, etc.}
- **Analytics:** {Google Analytics, Mixpanel, etc.}
- **Monitoring:** {Sentry, LogRocket, etc.}

### Database Schema
```sql
-- Основные таблицы
users (id, email, name, created_at, updated_at)
products (id, name, price, description, created_at)
orders (id, user_id, total, status, created_at)
-- etc.
```

## 🚀 Current Features

### Implemented
- [ ] User authentication (login/register/logout)
- [ ] User profile management  
- [ ] Product catalog with search/filters
- [ ] Shopping cart functionality
- [ ] Order processing
- [ ] Payment integration
- [ ] Admin dashboard
- [ ] Email notifications

### In Progress
- [ ] {Текущие фичи в разработке}

### Planned
- [ ] {Запланированные фичи}

## 📖 Key Business Logic

### User Flow
1. {Описание основного пользовательского флоу}
2. {Ключевые бизнес-процессы}
3. {Важные ограничения и правила}

### Important Constraints
- {Ограничения производительности}
- {Бизнес-правила}
- {Compliance требования}
- {Rate limits и квоты}

## 🐛 Known Issues & Technical Debt

### Current Issues
- {Известные баги и ограничения}
- {Performance bottlenecks}
- {Security concerns}

### Technical Debt
- {Код, который нужно отрефакторить}
- {Устаревшие зависимости}
- {Missing tests или документация}

## 📚 Resources & Documentation

### Important Files
- `{config/database.js}` — настройки БД
- `{src/types/api.ts}` — API типы
- `{src/utils/auth.ts}` — утилиты авторизации
- `{docs/api.md}` — API документация

### External Documentation
- {Ссылки на важную внешнюю документацию}
- {Design system или UI kit}
- {API документация внешних сервисов}
---

*Этот файл должен обновляться при значительных изменениях в проекте. При работе с Claude Code всегда используй актуальную информацию из этого файла для контекста.*