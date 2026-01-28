# Getting Started

Complete guide to set up and run the fullstack NestJS + Next.js + PostgreSQL template.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: v18.x or higher ([Download](https://nodejs.org/))
- **Yarn**: v1.22.x or higher (`npm install -g yarn`)
- **PostgreSQL**: v14.x or higher ([Download](https://www.postgresql.org/download/))
- **Redis** (Optional): v6.x or higher for caching ([Download](https://redis.io/download))
- **Git**: Latest version ([Download](https://git-scm.com/downloads))
- **Code Editor**: VS Code recommended ([Download](https://code.visualstudio.com/))

### Verify Installation

```bash
node --version    # Should show v18.x or higher
yarn --version    # Should show v1.22.x or higher
psql --version    # Should show PostgreSQL 14.x or higher
redis-cli --version  # Optional
```

## 🚀 Quick Start (5 Minutes)

### 1. Clone the Repository

```bash
git clone https://github.com/k-kaundal/fullstack-nnp-template.git
cd fullstack-nnp-template
```

### 2. Setup Backend (NestJS)

```bash
# Navigate to server directory
cd server

# Install dependencies
yarn install

# Copy environment file
cp .env.example .env

# Edit .env with your database credentials
nano .env  # or use your preferred editor
```

**Required environment variables:**
```env
NODE_ENV=development
PORT=3001

# Database Configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=your_postgres_username
DATABASE_PASSWORD=your_postgres_password
DATABASE_NAME=fullstack_template_dev

# JWT Configuration (optional for now)
JWT_SECRET=your-super-secret-key-change-this-in-production

# Cache Configuration (optional)
CACHE_TTL=60000
CACHE_MAX_ITEMS=100
```

### 3. Setup Database

```bash
# Create PostgreSQL database
createdb fullstack_template_dev

# Or using psql
psql -U postgres
CREATE DATABASE fullstack_template_dev;
\q
```

### 4. Run Database Migrations

```bash
# Still in server directory
yarn migration:run

# Database tables will be created automatically via synchronize in dev mode
```

### 5. Setup Frontend (Next.js)

```bash
# Open new terminal, navigate to client directory
cd ../client

# Install dependencies
yarn install

# Copy environment file
cp .env.local.example .env.local

# Edit .env.local
nano .env.local
```

**Required environment variables:**
```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1
```

### 6. Start Development Servers

**Terminal 1 - Backend:**
```bash
cd server
yarn start:dev
```

**Terminal 2 - Frontend:**
```bash
cd client
yarn dev
```

### 7. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **Swagger Docs**: http://localhost:3001/api/docs

## 🧪 Verify Installation

### Test Backend

1. Open http://localhost:3001/api/docs
2. You should see Swagger UI with API documentation
3. Try the `/api/v1/health` endpoint

### Test Frontend

1. Open http://localhost:3000
2. You should see the home page
3. Dark mode toggle should work
4. Navigation should be functional

### Run Tests

```bash
# Backend tests
cd server
yarn test
yarn test:e2e

# Frontend tests (if configured)
cd client
yarn test
```

## 📁 Project Structure Overview

```
fullstack-nnp-template/
├── client/                 # Next.js frontend
│   ├── app/               # App Router pages
│   ├── components/        # React components
│   ├── lib/               # API client, utilities
│   ├── interfaces/        # TypeScript interfaces
│   ├── types/             # TypeScript types
│   └── public/            # Static assets
│
├── server/                # NestJS backend
│   ├── src/
│   │   ├── users/         # Users feature module
│   │   ├── common/        # Shared code
│   │   └── config/        # Configuration
│   ├── test/              # E2E tests
│   └── dist/              # Compiled code
│
└── docs/                  # Documentation
```

## 🔧 Configuration

### Database Configuration

Edit `server/src/config/database.config.ts`:

```typescript
export const databaseConfig = {
  type: 'postgres',
  host: process.env.DATABASE_HOST,
  port: parseInt(process.env.DATABASE_PORT, 10),
  username: process.env.DATABASE_USERNAME,
  password: process.env.DATABASE_PASSWORD,
  database: process.env.DATABASE_NAME,
  entities: ['dist/**/*.entity{.ts,.js}'],
  synchronize: process.env.NODE_ENV === 'development', // Never true in production
  logging: process.env.NODE_ENV === 'development',
};
```

### Cache Configuration (Optional)

If using Redis, update `server/.env`:

```env
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=  # Leave empty if no password
```

### CORS Configuration

Update `server/src/main.ts` if needed:

```typescript
app.enableCors({
  origin: ['http://localhost:3000'], // Add your frontend URL
  credentials: true,
});
```

## 🎨 Frontend Features

### Theme System

The template uses `next-themes` for dark mode:

```typescript
import { ThemeSwitcher } from '@/components/ui';

// Add to any component
<ThemeSwitcher />
```

### Available UI Components

- **Modal**: General purpose dialog
- **Alert**: Information/notification dialog
- **Confirm**: Confirmation dialog for destructive actions
- **Toast**: Quick notifications (via Sonner)
- **Sidebar**: Navigation sidebar
- **Table**: Data table with sorting, pagination
- **LoadingSpinner**: Loading indicators
- **ErrorMessage**: Error display

Import from:
```typescript
import { Modal, Alert, Confirm, Table } from '@/components/ui';
import { toast } from '@/lib/utils';
```

## 🔐 Common Issues & Solutions

### Issue: Database Connection Failed

**Solution:**
1. Verify PostgreSQL is running: `pg_isready`
2. Check credentials in `.env`
3. Ensure database exists: `psql -l`
4. Check PostgreSQL logs: `tail -f /usr/local/var/log/postgresql@14.log`

### Issue: Port Already in Use

**Solution:**
```bash
# Kill process on port 3001 (backend)
lsof -ti:3001 | xargs kill -9

# Kill process on port 3000 (frontend)
lsof -ti:3000 | xargs kill -9
```

### Issue: ESLint Errors

**Solution:**
```bash
# Fix automatically
yarn lint --fix

# Check for errors
yarn lint
```

### Issue: TypeScript Errors

**Solution:**
```bash
# Rebuild TypeScript
cd server
yarn build

cd ../client
yarn build
```

### Issue: Module Not Found

**Solution:**
```bash
# Clear node_modules and reinstall
rm -rf node_modules yarn.lock
yarn install
```

## 📚 Next Steps

1. **Read the [Architecture](Architecture) guide** to understand the system design
2. **Explore [API Reference](API-Reference)** for available endpoints
3. **Check [Development Guide](Development-Guide)** for coding standards
4. **Review [Testing Guide](Testing-Guide)** for testing practices
5. **Set up [Authentication](Authentication-Guide)** if needed

## 🆘 Getting Help

- **Issues**: [GitHub Issues](https://github.com/k-kaundal/fullstack-nnp-template/issues)
- **Discussions**: [GitHub Discussions](https://github.com/k-kaundal/fullstack-nnp-template/discussions)
- **Email**: kk@kaundal.vip
- **Documentation**: [Wiki Home](Home)

## ✅ Installation Checklist

- [ ] Node.js v18+ installed
- [ ] Yarn installed
- [ ] PostgreSQL installed and running
- [ ] Database created
- [ ] Backend dependencies installed
- [ ] Frontend dependencies installed
- [ ] Environment files configured
- [ ] Backend server running on port 3001
- [ ] Frontend server running on port 3000
- [ ] Swagger docs accessible
- [ ] Tests passing

---

**Last Updated**: January 28, 2026  
**Difficulty**: Beginner  
**Time Required**: 5-10 minutes