Common issues and solutions for the Fullstack NestJS + Next.js + PostgreSQL Template.

## 🔍 Quick Diagnosis

### System Health Check

```bash
# Check Node.js version (must be 18+)
node --version

# Check Yarn version
yarn --version

# Check PostgreSQL status
psql --version
pg_isready

# Check if ports are available
lsof -i :3000  # Frontend
lsof -i :3001  # Backend
lsof -i :5432  # PostgreSQL
```

## 🗄️ Database Issues

### Issue: Cannot connect to PostgreSQL

**Symptoms:**
```
Error: Connection terminated unexpectedly
FATAL: database "your_db" does not exist
```

**Solutions:**

1. **Check if PostgreSQL is running:**
   ```bash
   # macOS (Homebrew)
   brew services list
   brew services start postgresql@14
   
   # Linux
   sudo systemctl status postgresql
   sudo systemctl start postgresql
   
   # Windows
   # Check Services app for PostgreSQL service
   ```

2. **Verify database exists:**
   ```bash
   psql -U postgres -l
   
   # If database doesn't exist, create it:
   createdb your_db_name
   ```

3. **Check connection credentials:**
   ```bash
   # server/.env
   DATABASE_HOST=localhost
   DATABASE_PORT=5432
   DATABASE_USERNAME=postgres
   DATABASE_PASSWORD=your_password
   DATABASE_NAME=your_db_name
   ```

4. **Test connection manually:**
   ```bash
   psql -h localhost -p 5432 -U postgres -d your_db_name
   ```

### Issue: Migrations fail to run

**Symptoms:**
```
Error: Migration failed
QueryFailedError: relation "users" already exists
```

**Solutions:**

1. **Check migration status:**
   ```bash
   cd server
   yarn migration:show
   ```

2. **Revert last migration:**
   ```bash
   yarn migration:revert
   ```

3. **Drop and recreate database (DEVELOPMENT ONLY):**
   ```bash
   dropdb your_db_name
   createdb your_db_name
   yarn migration:run
   ```

4. **Generate new migration:**
   ```bash
   yarn migration:generate -- -n DescriptiveName
   yarn migration:run
   ```

### Issue: Database synchronization warning

**Symptoms:**
```
Warning: synchronize should not be enabled in production
```

**Solution:**

```typescript
// server/src/config/database.config.ts
export const databaseConfig = {
  // ... other config
  synchronize: process.env.NODE_ENV === 'development', // ✅ Correct
  // synchronize: true, // ❌ Never in production
};
```

## 🔌 Backend (NestJS) Issues

### Issue: Port 3001 already in use

**Symptoms:**
```
Error: listen EADDRINUSE: address already in use :::3001
```

**Solutions:**

1. **Find and kill process:**
   ```bash
   # macOS/Linux
   lsof -ti :3001 | xargs kill -9
   
   # Or find PID and kill
   lsof -i :3001
   kill -9 <PID>
   ```

2. **Change port in .env:**
   ```bash
   # server/.env
   PORT=3002  # Use different port
   ```

### Issue: Module not found errors

**Symptoms:**
```
Error: Cannot find module '@nestjs/typeorm'
Module not found: Can't resolve '../common/utils'
```

**Solutions:**

1. **Reinstall dependencies:**
   ```bash
   cd server
   rm -rf node_modules
   rm yarn.lock
   yarn install
   ```

2. **Check import paths:**
   ```typescript
   // ❌ Wrong
   import { ApiResponse } from '../../../common/utils/api-response.util';
   
   // ✅ Correct (use barrel export)
   import { ApiResponse } from '../common/utils';
   ```

3. **Verify tsconfig paths:**
   ```json
   // server/tsconfig.json
   {
     "compilerOptions": {
       "paths": {
         "@/*": ["src/*"]
       }
     }
   }
   ```

### Issue: Tests failing

**Symptoms:**
```
FAIL src/users/users.service.spec.ts
● UsersService › create › should create user successfully
  Cannot read property 'status' of undefined
```

**Solutions:**

1. **Check mock Response object:**
   ```typescript
   beforeEach(() => {
     mockResponse = {
       status: jest.fn().mockReturnThis(),  // ✅ Returns this
       send: jest.fn().mockReturnThis(),    // ✅ Returns this
       req: { url: '/users' } as any,       // ✅ Required
     };
   });
   ```

2. **Update test after code changes:**
   ```typescript
   // If you added `firstName` and `lastName` to DTO:
   const createDto = {
     email: 'test@example.com',
     firstName: 'John',   // ✅ Add new required fields
     lastName: 'Doe',     // ✅ Add new required fields
   };
   ```

3. **Run tests with verbose output:**
   ```bash
   yarn test --verbose
   ```

4. **Check test database:**
   ```bash
   # Ensure test_db exists
   createdb test_db
   
   # Run E2E tests
   yarn test:e2e:setup
   ```

### Issue: ESLint errors

**Symptoms:**
```
error  'User' is defined but never used  @typescript-eslint/no-unused-vars
error  Unexpected any. Specify a different type  @typescript-eslint/no-explicit-any
```

**Solutions:**

1. **Remove unused imports:**
   ```typescript
   // ❌ Bad
   import { User, Post, Comment } from '@/interfaces';
   // Only using User
   
   // ✅ Good
   import { User } from '@/interfaces';
   ```

2. **Fix `any` types:**
   ```typescript
   // ❌ Bad
   function process(data: any) { ... }
   
   // ✅ Good
   function process<T>(data: T) { ... }
   function process(data: User | Post) { ... }
   ```

3. **Prefix unused but required parameters:**
   ```typescript
   // ❌ Bad - unused param
   function handler(event: Event) { doSomething(); }
   
   // ✅ Good - prefix with underscore
   function handler(_event: Event) { doSomething(); }
   ```

4. **Auto-fix formatting:**
   ```bash
   yarn lint --fix
   ```

### Issue: Swagger not loading

**Symptoms:**
```
Cannot GET /api/docs
404 Not Found
```

**Solutions:**

1. **Check Swagger setup in main.ts:**
   ```typescript
   // server/src/main.ts
   const config = new DocumentBuilder()
     .setTitle('API Documentation')
     .setVersion('1.0')
     .build();
   const document = SwaggerModule.createDocument(app, config);
   SwaggerModule.setup('api/docs', app, document);  // ✅ Correct path
   ```

2. **Verify URL:**
   ```
   http://localhost:3001/api/docs  ✅ Correct
   http://localhost:3001/docs      ❌ Wrong (missing /api)
   ```

3. **Check if server is running:**
   ```bash
   curl http://localhost:3001/
   # Should return: {"status":"success",...}
   ```

## 🌐 Frontend (Next.js) Issues

### Issue: Port 3000 already in use

**Symptoms:**
```
Error: Port 3000 is already in use
```

**Solutions:**

1. **Kill process on port 3000:**
   ```bash
   # macOS/Linux
   lsof -ti :3000 | xargs kill -9
   ```

2. **Use different port:**
   ```bash
   # In package.json
   "dev": "next dev -p 3002"
   
   # Or run directly
   yarn dev -p 3002
   ```

### Issue: API calls failing with CORS error

**Symptoms:**
```
Access to fetch at 'http://localhost:3001/api/v1/users' from origin 'http://localhost:3000' 
has been blocked by CORS policy
```

**Solutions:**

1. **Check backend CORS configuration:**
   ```typescript
   // server/src/main.ts
   app.enableCors({
     origin: ['http://localhost:3000'],  // ✅ Add frontend URL
     credentials: true,
   });
   ```

2. **Verify API URL in frontend:**
   ```bash
   # client/.env.local
   NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1  # ✅ Correct
   ```

3. **Check network tab in browser:**
   - Open DevTools → Network tab
   - Check request URL
   - Check response headers

### Issue: Environment variables not working

**Symptoms:**
```
process.env.NEXT_PUBLIC_API_URL is undefined
API calls going to wrong URL
```

**Solutions:**

1. **Restart dev server after changing .env:**
   ```bash
   # Stop server (Ctrl+C)
   yarn dev  # Start again
   ```

2. **Check variable naming (MUST start with NEXT_PUBLIC_):**
   ```bash
   # ❌ Wrong - not accessible in client
   API_URL=http://localhost:3001
   
   # ✅ Correct - accessible in client
   NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1
   ```

3. **Verify .env.local exists:**
   ```bash
   ls -la client/.env.local
   # Should exist, not .env or .env.production
   ```

### Issue: "use client" not working

**Symptoms:**
```
Error: useState only works in Client Components
Error: useEffect only works in Client Components
```

**Solutions:**

1. **Add "use client" directive:**
   ```typescript
   'use client';  // ✅ Must be at the very top
   
   import { useState } from 'react';
   
   export function MyComponent() {
     const [state, setState] = useState();
     // ...
   }
   ```

2. **Check if you actually need client component:**
   ```typescript
   // ❌ Don't need 'use client' for this
   export async function UsersPage() {
     const response = await fetch('/api/users');
     return <div>...</div>;
   }
   
   // ✅ Need 'use client' for this
   'use client';
   export function UserForm() {
     const [email, setEmail] = useState('');
     return <form>...</form>;
   }
   ```

### Issue: Hydration errors

**Symptoms:**
```
Error: Hydration failed because the initial UI does not match what was rendered on the server
```

**Solutions:**

1. **Check for browser-only APIs in server components:**
   ```typescript
   // ❌ Bad - localStorage not available on server
   const token = localStorage.getItem('token');
   
   // ✅ Good - check if browser
   const token = typeof window !== 'undefined' 
     ? localStorage.getItem('token') 
     : null;
   
   // ✅ Better - use client component
   'use client';
   const [token, setToken] = useState('');
   useEffect(() => {
     setToken(localStorage.getItem('token') || '');
   }, []);
   ```

2. **Use suppressHydrationWarning for time-sensitive content:**
   ```typescript
   <time suppressHydrationWarning>
     {new Date().toLocaleString()}
   </time>
   ```

### Issue: Theme not persisting

**Symptoms:**
```
Theme resets to light on page refresh
Flash of wrong theme on load
```

**Solutions:**

1. **Check ThemeProvider setup:**
   ```typescript
   // app/layout.tsx
   <html lang="en" suppressHydrationWarning>  {/* ✅ Required */}
     <body>
       <ThemeProvider
         attribute="class"
         defaultTheme="system"
         enableSystem
         disableTransitionOnChange
       >
         {children}
       </ThemeProvider>
     </body>
   </html>
   ```

2. **Clear browser storage:**
   ```javascript
   // In browser console
   localStorage.clear();
   // Refresh page
   ```

## 🧪 Test Issues

### Issue: Test database not found

**Symptoms:**
```
FATAL: database "test_db" does not exist
```

**Solutions:**

1. **Create test database:**
   ```bash
   cd server
   ./test/setup-test-db.sh
   
   # Or manually:
   createdb test_db
   ```

2. **Run E2E setup script:**
   ```bash
   yarn test:e2e:setup
   ```

### Issue: Tests pass locally but fail in CI

**Symptoms:**
```
Tests pass on my machine
CI shows: FAIL src/users/users.service.spec.ts
```

**Solutions:**

1. **Check Node version match:**
   ```bash
   # Local
   node --version
   
   # CI (check .github/workflows or CI config)
   # Should match
   ```

2. **Clean install dependencies:**
   ```bash
   rm -rf node_modules
   rm yarn.lock
   yarn install
   yarn test
   ```

3. **Check for timing issues:**
   ```typescript
   // Add timeout for slow tests
   it('should complete operation', async () => {
     // ...
   }, 10000);  // 10 second timeout
   ```

## 🚀 Deployment Issues

### Issue: Backend deployment fails

**Symptoms:**
```
Build failed
Application crashed
```

**Solutions:**

1. **Check build command:**
   ```json
   // package.json
   {
     "scripts": {
       "build": "nest build",
       "start:prod": "node dist/main"
     }
   }
   ```

2. **Verify environment variables set:**
   ```bash
   # Railway/Render dashboard
   # Ensure all required variables are set:
   NODE_ENV=production
   DATABASE_URL=postgresql://...
   JWT_SECRET=...
   ```

3. **Check logs:**
   ```bash
   # Railway
   railway logs
   
   # Render
   # View logs in dashboard
   ```

4. **Test build locally:**
   ```bash
   cd server
   NODE_ENV=production yarn build
   NODE_ENV=production yarn start:prod
   ```

### Issue: Frontend deployment fails

**Symptoms:**
```
Build failed on Vercel
Type errors in build
```

**Solutions:**

1. **Fix TypeScript errors:**
   ```bash
   cd client
   yarn build  # Should complete successfully
   ```

2. **Check environment variables in Vercel:**
   ```
   Settings → Environment Variables
   NEXT_PUBLIC_API_URL=https://your-backend.railway.app/api/v1
   ```

3. **Verify vercel.json (if exists):**
   ```json
   {
     "buildCommand": "yarn build",
     "framework": "nextjs",
     "installCommand": "yarn install"
   }
   ```

## 🔧 Development Tools Issues

### Issue: VS Code not recognizing paths

**Symptoms:**
```
Cannot find module '@/interfaces'
Import path suggestions not working
```

**Solutions:**

1. **Reload VS Code window:**
   - CMD+Shift+P (Mac) or Ctrl+Shift+P (Windows)
   - Type: "Reload Window"

2. **Check tsconfig.json:**
   ```json
   {
     "compilerOptions": {
       "baseUrl": ".",
       "paths": {
         "@/*": ["./src/*"]
       }
     }
   }
   ```

3. **Install VS Code extensions:**
   - ESLint
   - Prettier
   - TypeScript and JavaScript Language Features

### Issue: Git conflicts

**Symptoms:**
```
CONFLICT (content): Merge conflict in src/users/users.service.ts
```

**Solutions:**

1. **Resolve conflicts manually:**
   ```bash
   # Open conflicted file
   # Look for conflict markers:
   <<<<<<< HEAD
   # Your changes
   =======
   # Their changes
   >>>>>>> branch-name
   
   # Keep desired changes, remove markers
   git add .
   git commit -m "fix: resolve merge conflicts"
   ```

2. **Use merge tool:**
   ```bash
   git mergetool
   ```

3. **Abort merge if needed:**
   ```bash
   git merge --abort
   git rebase --abort
   ```

## 📝 Common Error Messages

### "Cannot read property 'password' of null"

**Cause:** User not found in database

**Solution:**
```typescript
const user = await this.repository.findOne({ where: { id } });
if (!user) {
  return ApiResponse.error(res, {
    statusCode: HttpStatus.NOT_FOUND,
    message: 'User not found',
  });
}
```

### "ValidationError: email must be an email"

**Cause:** Invalid email format

**Solution:**
```typescript
// Ensure DTO has proper validation
export class CreateUserDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;
}
```

### "Error: connect ECONNREFUSED 127.0.0.1:5432"

**Cause:** PostgreSQL not running

**Solution:**
```bash
# Start PostgreSQL
brew services start postgresql@14  # macOS
sudo systemctl start postgresql    # Linux
```

## 🆘 Still Having Issues?

### Debug Checklist

- [ ] All services running (Backend, Frontend, Database)
- [ ] All dependencies installed (`yarn install`)
- [ ] Environment variables configured
- [ ] Tests passing (`yarn test`)
- [ ] ESLint passing (`yarn lint`)
- [ ] Database migrations applied
- [ ] Correct Node.js version (18+)
- [ ] Ports not in use (3000, 3001, 5432)

### Get Help

1. **Check existing issues:** [GitHub Issues](https://github.com/k-kaundal/fullstack-nnp-template/issues)
2. **Search documentation:** Use wiki search
3. **Create new issue:** Provide detailed information
4. **Include:**
   - Error message (full stack trace)
   - Steps to reproduce
   - Environment details
   - What you've tried
   - Screenshots/logs

### Provide Debug Information

```bash
# Collect system info
node --version
yarn --version
psql --version
git --version

# Check service status
brew services list  # macOS

# Check logs
tail -f server/logs/error.log  # If logging configured
```

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Initial setup
- [Development Guide](Development-Guide) - Coding standards
- [Deployment Guide](Deployment-Guide) - Production deployment
- [Testing Guide](Testing-Guide) - Testing help

---

**Last Updated**: January 28, 2026  
**Need more help?** Open an issue on GitHub with the `help wanted` label.