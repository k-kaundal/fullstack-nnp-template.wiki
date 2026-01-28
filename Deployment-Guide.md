Complete guide for deploying the fullstack NestJS + Next.js + PostgreSQL application to production.

## 🎯 Pre-Deployment Checklist

### Critical Requirements - MUST Complete Before Deployment

- [ ] **All tests passing** (`yarn test` in both server and client)
- [ ] **ESLint passing with 0 errors** (`yarn lint` in both folders)
- [ ] **Test coverage >80%** (`yarn test:cov` in server)
- [ ] **NO console.log statements in code**
- [ ] **NO debugger statements in code**
- [ ] **NO unused variables or imports**
- [ ] **NO `any` types in TypeScript**
- [ ] **All environment variables documented**
- [ ] **Database migrations ready**
- [ ] **API documentation updated (Swagger)**
- [ ] **Security review completed**
- [ ] **Sensitive data removed from repository**

### Security Checklist

- [ ] Environment variables not committed
- [ ] Strong JWT secret configured
- [ ] Database credentials secured
- [ ] CORS configured properly
- [ ] Rate limiting enabled (if applicable)
- [ ] HTTPS configured
- [ ] Security headers set
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention verified
- [ ] XSS protection enabled
- [ ] CSRF tokens implemented (if using sessions)

## 🏗️ Architecture Overview

### Production Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    Users/Clients                            │
└───────────────────┬─────────────────────────────────────────┘
                    │
                    │ HTTPS
                    ▼
┌─────────────────────────────────────────────────────────────┐
│                  CDN (CloudFlare)                           │
│            Static Assets + Caching                          │
└───────────────────┬─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌───────────────┐       ┌───────────────┐
│   Frontend    │       │   Backend     │
│   (Vercel)    │◄──────│   (Railway)   │
│   Next.js 16  │ API   │   NestJS      │
└───────────────┘       └───────┬───────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
                    ▼                       ▼
            ┌───────────────┐       ┌───────────────┐
            │  PostgreSQL   │       │     Redis     │
            │  (Railway)    │       │   (Upstash)   │
            └───────────────┘       └───────────────┘
```

## 🚀 Backend Deployment (Railway)

### Why Railway?

- Simple PostgreSQL setup
- Built-in environment variables
- Automatic deployments from GitHub
- Affordable pricing
- Built-in monitoring

### Step 1: Prepare Backend for Production

**1. Update `package.json`:**

```json
{
  "scripts": {
    "build": "nest build",
    "start": "node dist/main",
    "start:prod": "node dist/main"
  },
  "engines": {
    "node": ">=18.0.0",
    "yarn": ">=1.22.0"
  }
}
```

**2. Create Production Configuration:**

```typescript
// server/src/config/database.config.ts
export const databaseConfig = {
  type: 'postgres',
  host: process.env.DATABASE_HOST,
  port: parseInt(process.env.DATABASE_PORT, 10) || 5432,
  username: process.env.DATABASE_USERNAME,
  password: process.env.DATABASE_PASSWORD,
  database: process.env.DATABASE_NAME,
  entities: ['dist/**/*.entity{.ts,.js}'],
  synchronize: false, // ALWAYS false in production
  logging: false, // Disable query logging in production
  ssl: process.env.NODE_ENV === 'production' ? {
    rejectUnauthorized: false
  } : false,
};
```

**3. Update CORS Configuration:**

```typescript
// server/src/main.ts
app.enableCors({
  origin: [
    process.env.FRONTEND_URL, // Your Vercel URL
    'https://yourdomain.com',
  ],
  credentials: true,
  methods: ['GET', 'POST', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

### Step 2: Deploy to Railway

**1. Create Railway Account:**
- Visit [railway.app](https://railway.app)
- Sign up with GitHub

**2. Create New Project:**
- Click "New Project"
- Select "Deploy from GitHub repo"
- Choose your repository
- Select `server` folder as root directory

**3. Add PostgreSQL Database:**
- Click "New" → "Database" → "Add PostgreSQL"
- Railway automatically creates database and provides connection URL

**4. Configure Environment Variables:**

```bash
# Click on your service → Variables → Add variables

NODE_ENV=production
PORT=3001

# Database (automatically provided by Railway)
DATABASE_HOST=<provided-by-railway>
DATABASE_PORT=5432
DATABASE_USERNAME=<provided-by-railway>
DATABASE_PASSWORD=<provided-by-railway>
DATABASE_NAME=<provided-by-railway>
DATABASE_URL=<provided-by-railway>

# JWT Configuration
JWT_SECRET=<generate-strong-secret-key>
JWT_EXPIRES_IN=7d

# Frontend URL (will be Vercel URL)
FRONTEND_URL=https://yourapp.vercel.app

# Cache Configuration
CACHE_TTL=60000
CACHE_MAX_ITEMS=100

# Redis (if using Upstash)
REDIS_URL=<upstash-redis-url>
```

**5. Configure Build Settings:**

```bash
# Railway automatically detects these from package.json
Build Command: yarn install && yarn build
Start Command: yarn start:prod
```

**6. Run Database Migrations:**

```bash
# In Railway service terminal
yarn migration:run
```

**7. Deploy:**
- Push to GitHub `main` branch
- Railway automatically deploys
- Monitor logs in Railway dashboard

### Step 3: Get Backend URL

```bash
# Railway provides a URL like:
https://your-app.up.railway.app

# Or configure custom domain:
Settings → Networking → Custom Domain
```

## 🌐 Frontend Deployment (Vercel)

### Why Vercel?

- Built for Next.js
- Automatic deployments
- Free SSL
- Global CDN
- Excellent performance
- Built-in analytics

### Step 1: Prepare Frontend for Production

**1. Update Environment Variables:**

```env
# client/.env.production
NEXT_PUBLIC_API_URL=https://your-backend.up.railway.app/api/v1
```

**2. Update `next.config.mjs`:**

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  images: {
    domains: ['your-backend.up.railway.app'],
  },
  // Add security headers
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on'
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload'
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN'
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block'
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin'
          }
        ]
      }
    ];
  }
};

export default nextConfig;
```

**3. Optimize Production Build:**

```json
// client/package.json
{
  "scripts": {
    "build": "next build",
    "start": "next start",
    "analyze": "ANALYZE=true next build"
  }
}
```

### Step 2: Deploy to Vercel

**1. Install Vercel CLI (optional):**

```bash
npm i -g vercel
```

**2. Deploy via GitHub (Recommended):**

- Visit [vercel.com](https://vercel.com)
- Sign up with GitHub
- Click "New Project"
- Import your repository
- Configure:
  - Framework Preset: Next.js
  - Root Directory: `client`
  - Build Command: `yarn build`
  - Output Directory: `.next`

**3. Configure Environment Variables:**

```bash
# In Vercel Dashboard → Settings → Environment Variables

NEXT_PUBLIC_API_URL=https://your-backend.up.railway.app/api/v1
```

**4. Deploy:**
- Push to GitHub `main` branch
- Vercel automatically deploys
- Get deployment URL: `https://yourapp.vercel.app`

**5. Custom Domain (Optional):**
- Settings → Domains
- Add your domain
- Configure DNS records as instructed

## 🗄️ Database Setup

### Production Database Best Practices

**1. Use Managed PostgreSQL:**
- Railway PostgreSQL (recommended)
- AWS RDS
- DigitalOcean Managed Databases
- Heroku Postgres

**2. Database Configuration:**

```bash
# Enable SSL
DATABASE_URL=postgresql://user:pass@host:5432/db?sslmode=require

# Connection pooling (recommended)
DATABASE_MAX_CONNECTIONS=20
DATABASE_IDLE_TIMEOUT=30000
```

**3. Run Migrations:**

```bash
# SSH into Railway or use Railway CLI
yarn migration:run

# Verify migrations
yarn migration:show
```

**4. Database Backups:**

Railway provides automatic backups:
- Daily automated backups (retained for 7 days)
- Manual backup option
- Point-in-time recovery

**Configure backup settings:**
- Railway Dashboard → Database → Backups
- Enable automatic backups
- Schedule: Daily at 2 AM UTC

## 📦 Redis Setup (Optional but Recommended)

### Using Upstash Redis

**1. Create Upstash Account:**
- Visit [upstash.com](https://upstash.com)
- Create free account
- Create new Redis database

**2. Get Redis URL:**

```bash
REDIS_URL=redis://default:password@endpoint.upstash.io:port
```

**3. Add to Backend Environment:**

```bash
# Railway → Variables
REDIS_URL=<your-upstash-redis-url>
```

**4. Update Cache Configuration:**

```typescript
// server/src/config/cache.config.ts
import * as redisStore from 'cache-manager-redis-store';

export const cacheConfig = {
  store: redisStore,
  url: process.env.REDIS_URL,
  ttl: 60,
  max: 100,
};
```

## 🔐 Security Configuration

### Environment Variables

**NEVER commit these to repository:**

```bash
# Use .gitignore to exclude:
.env
.env.local
.env.production
.env*.local
```

**Backend Environment Variables (.env):**

```bash
NODE_ENV=production
PORT=3001
DATABASE_URL=postgresql://...
JWT_SECRET=<64-character-random-string>
JWT_EXPIRES_IN=7d
FRONTEND_URL=https://yourapp.vercel.app
REDIS_URL=redis://...
```

**Frontend Environment Variables (.env.production):**

```bash
NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api/v1
```

### Generate Strong Secrets

```bash
# Generate 64-character random string for JWT_SECRET
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Or use online tool: https://www.grc.com/passwords.htm
```

### SSL/HTTPS Configuration

**Railway:**
- Automatic HTTPS
- Free SSL certificate
- Force HTTPS redirect

**Vercel:**
- Automatic HTTPS
- Free SSL certificate
- Custom domains with SSL

### Security Headers

Already configured in `next.config.mjs` (see above).

## 🔍 Monitoring & Logging

### Backend Monitoring (Railway)

**1. Built-in Metrics:**
- CPU usage
- Memory usage
- Request count
- Response times

**2. View Logs:**
```bash
# Railway Dashboard → Service → Logs
# Or use Railway CLI:
railway logs
```

**3. Set Up Alerts:**
- Railway Dashboard → Service → Settings → Alerts
- Configure email alerts for:
  - High CPU usage (>80%)
  - High memory usage (>80%)
  - Service crashes
  - Failed deployments

### Frontend Monitoring (Vercel)

**1. Vercel Analytics:**
- Automatically enabled
- View in Dashboard → Analytics
- Tracks:
  - Page views
  - User locations
  - Device types
  - Performance metrics

**2. Error Tracking:**

Consider integrating Sentry:

```typescript
// client/app/layout.tsx
import * as Sentry from '@sentry/nextjs';

if (process.env.NODE_ENV === 'production') {
  Sentry.init({
    dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
    environment: process.env.NODE_ENV,
  });
}
```

### Application Logging

**Backend Logger:**

```typescript
// Already configured in services
import { Logger } from '@nestjs/common';

export class MyService {
  private readonly logger = new Logger(MyService.name);

  async someMethod() {
    this.logger.log('Operation started');
    this.logger.error('Operation failed', error.stack);
    this.logger.warn('Warning message');
  }
}
```

**Production Logging:**
- Logs visible in Railway dashboard
- Consider external logging service:
  - Logtail
  - Papertrail
  - DataDog

## 📊 Performance Optimization

### Backend Optimization

**1. Enable Production Mode:**
```bash
NODE_ENV=production
```

**2. Database Query Optimization:**
- Add indexes on frequently queried fields
- Use pagination for large datasets
- Implement caching with Redis
- Use database connection pooling

**3. Enable Compression:**

```typescript
// server/src/main.ts
import * as compression from 'compression';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.use(compression());
  // ... rest of configuration
}
```

### Frontend Optimization

**1. Next.js Image Optimization:**

```tsx
import Image from 'next/image';

<Image
  src="/logo.png"
  alt="Logo"
  width={200}
  height={50}
  priority
/>
```

**2. Code Splitting:**
- Automatic with Next.js App Router
- Use dynamic imports for heavy components:

```typescript
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <LoadingSpinner />,
  ssr: false,
});
```

**3. Enable SWC Minification:**
Already configured in `next.config.mjs`.

### CDN Configuration

**CloudFlare (Recommended):**

1. Add site to CloudFlare
2. Point DNS to CloudFlare nameservers
3. Enable:
   - Auto minify (HTML, CSS, JS)
   - Brotli compression
   - HTTP/2
   - Browser cache TTL: 4 hours

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: cd server && yarn install
      - name: Run linter
        run: cd server && yarn lint
      - name: Run tests
        run: cd server && yarn test
      - name: Check coverage
        run: cd server && yarn test:cov

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: cd client && yarn install
      - name: Run linter
        run: cd client && yarn lint
      - name: Build
        run: cd client && yarn build

  deploy:
    needs: [test-backend, test-frontend]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Railway
        run: echo "Railway auto-deploys from GitHub"
      - name: Deploy to Vercel
        run: echo "Vercel auto-deploys from GitHub"
```

## 🧪 Production Testing

### Smoke Tests After Deployment

**1. Backend Health Check:**
```bash
curl https://your-backend.up.railway.app/
# Should return: {"status":"success","message":"API is running!"}
```

**2. Test API Endpoints:**
```bash
# Get users
curl https://your-backend.up.railway.app/api/v1/users

# Swagger docs
open https://your-backend.up.railway.app/api/docs
```

**3. Frontend Checks:**
- Open `https://yourapp.vercel.app`
- Check all pages load
- Test dark mode toggle
- Verify API calls work
- Check mobile responsiveness

### Load Testing (Optional)

Use tools like Apache Bench or k6:

```bash
# Install k6
brew install k6

# Run load test
k6 run loadtest.js
```

## 📝 Post-Deployment Tasks

### Immediate Tasks

- [ ] Verify all environment variables set correctly
- [ ] Test all critical user flows
- [ ] Check error tracking is working
- [ ] Verify database migrations applied
- [ ] Test API endpoints with real data
- [ ] Check SSL certificates are valid
- [ ] Verify CORS configuration
- [ ] Test authentication flows (when implemented)

### Ongoing Maintenance

- [ ] Monitor error rates daily
- [ ] Review logs weekly
- [ ] Check database performance
- [ ] Update dependencies monthly
- [ ] Review security alerts
- [ ] Backup database regularly
- [ ] Test disaster recovery plan

## 🚨 Troubleshooting

### Common Deployment Issues

**1. Backend won't start:**
```bash
# Check logs in Railway dashboard
railway logs

# Common fixes:
- Verify all environment variables set
- Check DATABASE_URL is correct
- Ensure migrations ran successfully
- Verify Node version (>= 18)
```

**2. Frontend API calls fail:**
```bash
# Check CORS configuration in backend
# Verify NEXT_PUBLIC_API_URL is correct
# Check network tab in browser DevTools
```

**3. Database connection fails:**
```bash
# Verify DATABASE_URL format
# Check SSL mode: ?sslmode=require
# Ensure Railway database is running
```

**4. Build fails:**
```bash
# Check build logs
# Verify all dependencies installed
# Check TypeScript errors
# Run `yarn lint` locally first
```

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Initial setup
- [Architecture](Architecture) - System design
- [Backend Documentation](Backend-Documentation) - NestJS details
- [API Reference](API-Reference) - API endpoints
- [Testing Guide](Testing-Guide) - Testing standards

## 📚 Additional Resources

- [Railway Documentation](https://docs.railway.app)
- [Vercel Documentation](https://vercel.com/docs)
- [Next.js Deployment](https://nextjs.org/docs/deployment)
- [NestJS Production](https://docs.nestjs.com/techniques/production)

---

**Last Updated**: January 28, 2026  
**Deployment Stack**: Railway + Vercel + PostgreSQL + Redis