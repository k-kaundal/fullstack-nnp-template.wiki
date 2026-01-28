Comprehensive guide for coding standards, best practices, and development workflows.

## 📋 Code Standards

### TypeScript Standards

#### NEVER Use `any` Type - MANDATORY RULE

**This is a CRITICAL rule with zero tolerance:**

```typescript
// ❌ ABSOLUTELY FORBIDDEN - NO EXCEPTIONS
function fetchData(): Promise<any> { ... }
const [data, setData] = useState<any>();
const handler = (value: any) => { ... };
interface MyInterface { data: any; }

// ✅ ALWAYS DO THIS - USE PROPER TYPES
function fetchData<T>(): Promise<ApiSuccessResponse<T> | ApiErrorResponse> { ... }
const [data, setData] = useState<User[]>([]);
const handler = (value: string | number | Date) => { ... };
interface MyInterface { data: User | Post | Comment; }

// ✅ For truly unknown types, use `unknown` with type guards
function process(value: unknown) {
  if (typeof value === 'string') {
    // TypeScript knows value is string here
    return value.toUpperCase();
  }
}
```

**Why NO `any`?**
- Defeats the purpose of TypeScript
- Loses type safety and autocompletion
- Makes code harder to maintain
- Can hide bugs until runtime
- Professional code requires proper types

**Alternatives to `any`:**
1. **Union types**: `string | number | boolean`
2. **Generic types**: `<T>` for flexible but type-safe code
3. **unknown**: For truly unknown types + type guards
4. **Specific interfaces**: Define proper shape of data
5. **Type assertions**: When you know the type `as User`

### File Organization - STRICT REQUIREMENTS

#### Backend Structure

```typescript
// ❌ WRONG - Inline interface in controller
// users.controller.ts
interface UserResponse {
  id: string;
  email: string;
}

// ✅ CORRECT - Interface in dedicated folder
// interfaces/user-response.interface.ts
export interface UserResponse {
  id: string;
  email: string;
}

// users.controller.ts
import { UserResponse } from '../common/interfaces';
```

**Folder Structure Rules:**
- `interfaces/`: ALL interfaces with `.interface.ts` suffix
- `types/`: ALL type definitions with `.types.ts` suffix
- `enums/`: ALL enums with `.enum.ts` suffix
- `utils/`: Utility functions with `.util.ts` suffix
- `dto/`: Data Transfer Objects
- `entities/`: TypeORM entities

#### Frontend Structure

```typescript
// ❌ WRONG - Inline definitions
// components/UserCard.tsx
interface UserCardProps {
  user: {
    id: string;
    email: string;
  };
}

// ✅ CORRECT - Import from interfaces folder
// interfaces/user.interface.ts
export interface User {
  id: string;
  email: string;
}

export interface UserCardProps {
  user: User;
}

// components/UserCard.tsx
import { UserCardProps } from '@/interfaces';
```

**Frontend Folder Rules:**
- `interfaces/`: ALL interfaces
- `types/`: ALL types
- `enums/`: ALL enums
- `lib/api/`: ALL API services
- `hooks/`: Custom React hooks
- `components/ui/`: Generic reusable components
- `components/<feature>/`: Feature-specific components

### Barrel Exports - MANDATORY

**Every folder MUST have an `index.ts` file:**

```typescript
// interfaces/index.ts
export * from './user.interface';
export * from './post.interface';
export * from './comment.interface';
export * from './api-response.interface';

// Now import from barrel:
import { User, Post, Comment, ApiResponse } from '@/interfaces';
// Instead of:
import { User } from '@/interfaces/user.interface';
import { Post } from '@/interfaces/post.interface';
```

## 🎯 Backend Development Standards

### Controller Standards

**Controllers MUST:**
- Be thin (no business logic)
- Only handle routing and delegation
- Always pass `@Res()` to services
- Use DTOs for validation
- Have comprehensive Swagger docs
- Have NO try-catch blocks

```typescript
import { Controller, Post, Body, Res, HttpStatus } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse as ApiResponseDecorator } from '@nestjs/swagger';
import { Response } from 'express';
import { UsersService } from './users.service';
import { CreateUserDto } from './dto';

@ApiTags('users')
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  @ApiOperation({ summary: 'Create a new user' })
  @ApiResponseDecorator({
    status: HttpStatus.CREATED,
    description: 'User created successfully',
    schema: {
      example: {
        status: 'success',
        statusCode: 201,
        data: { /* user data */ },
        meta: { user_id: 'uuid', created_at: '2026-01-28' }
      }
    }
  })
  @ApiResponseDecorator({
    status: HttpStatus.CONFLICT,
    description: 'Email already exists'
  })
  async create(
    @Body() createUserDto: CreateUserDto,
    @Res() res: Response,
  ): Promise<Response> {
    // No try-catch - delegate everything to service
    return this.usersService.create(createUserDto, res);
  }
}
```

### Service Standards

**Services MUST:**
- Implement ALL business logic
- Accept Response parameter
- Wrap operations in try-catch
- Use Logger for debugging
- Use ApiResponse.error() (NOT throw)
- Include meaningful metadata
- Handle all error cases

```typescript
import { Injectable, Logger, HttpStatus } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Response } from 'express';
import { User } from './entities/user.entity';
import { CreateUserDto } from './dto';
import { ApiResponse } from '../common/utils';

@Injectable()
export class UsersService {
  private readonly logger = new Logger(UsersService.name);

  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>,
  ) {}

  /**
   * Creates a new user in the database
   * 
   * @param createUserDto - User data
   * @param res - Express response object
   * @returns Promise<Response> - HTTP response
   */
  async create(createUserDto: CreateUserDto, res: Response): Promise<Response> {
    try {
      // Log operation start
      this.logger.log(`Creating user: ${createUserDto.email}`);

      // Business logic: Check if exists
      const existingUser = await this.usersRepository.findOne({
        where: { email: createUserDto.email },
      });

      if (existingUser) {
        // Use ApiResponse.error() - DO NOT THROW
        return ApiResponse.error(res, {
          statusCode: HttpStatus.CONFLICT,
          message: 'User with this email already exists',
        });
      }

      // Create and save
      const user = this.usersRepository.create(createUserDto);
      const savedUser = await this.usersRepository.save(user);

      // Remove sensitive data
      delete savedUser.password;

      this.logger.log(`User created: ${savedUser.id}`);

      // Return success with metadata (snake_case)
      return ApiResponse.success(res, {
        statusCode: HttpStatus.CREATED,
        data: savedUser,
        message: 'User created successfully',
        meta: {
          user_id: savedUser.id,
          created_at: savedUser.createdAt,
        },
      });
    } catch (error) {
      // Log error details
      this.logger.error(`Failed to create user: ${error.message}`, error.stack);

      // Return error response - DO NOT THROW
      return ApiResponse.error(res, {
        statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
        message: 'Failed to create user',
      });
    }
  }
}
```

### API Response Standards

**ALL meta fields MUST use snake_case:**

```typescript
// ✅ CORRECT - snake_case for ALL meta fields
return ApiResponse.success(res, {
  statusCode: HttpStatus.OK,
  data: users,
  message: 'Users fetched successfully',
  meta: {
    total: 100,
    count: 10,
    page: 2,
    limit: 10,
    total_pages: 10,
    has_next: true,
    has_previous: true,
    user_id: 'uuid',
    created_at: '2026-01-28',
    updated_at: '2026-01-28',
  },
});

// ❌ WRONG - camelCase is NOT allowed in meta
meta: {
  totalPages: 10,     // WRONG
  hasNext: true,      // WRONG
  userId: 'uuid',     // WRONG
  createdAt: '...',   // WRONG
}
```

**Response Format Rules:**
1. Always use `HttpStatus` enum
2. Always use snake_case in meta
3. Include meaningful metadata
4. Never expose passwords
5. Include timestamps
6. Add pagination info for lists

## 🎨 Frontend Development Standards

### NO Console Statements - MANDATORY

**CRITICAL: NEVER use console in production code:**

```typescript
// ❌ ABSOLUTELY FORBIDDEN
console.log('User data:', user);
console.error('Error:', error);
console.warn('Warning:', warning);
console.debug('Debug:', data);

// ✅ CORRECT - Use toast for user feedback
import { toast } from '@/lib/utils';
toast.success('User created successfully!');
toast.error('Failed to create user');
toast.warning('This action cannot be undone');
toast.info('Processing your request...');

// ✅ For debugging during development:
// 1. Use React DevTools
// 2. Use browser debugger (breakpoints)
// 3. Remove debug code before committing
```

### Toast System - Primary Feedback Method

**ALWAYS use toast for user feedback:**

```typescript
import { toast, showApiError, showValidationErrors } from '@/lib/utils';

// ✅ Success feedback
const handleCreate = async (data: CreateUserDto) => {
  try {
    const response = await usersService.create(data);
    if (isSuccessResponse(response)) {
      toast.success('User created successfully!');
      router.push('/users');
    } else {
      toast.error(response.message);
    }
  } catch (error) {
    showApiError(error); // Auto-parses and shows error
  }
};

// ✅ Loading toast with updates
const handleSubmit = async (data: FormData) => {
  const toastId = toast.loading('Creating user...');
  
  try {
    await createUser(data);
    toast.success('User created!', { id: toastId });
  } catch (error) {
    toast.error('Failed to create user', { id: toastId });
  }
};

// ✅ Promise toast (auto-handles states)
await toast.promise(
  deleteUser(userId),
  {
    loading: 'Deleting user...',
    success: 'User deleted successfully!',
    error: 'Failed to delete user'
  }
);

// ✅ Form validation
if (!formData.email) {
  toast.error('Email is required');
  return;
}
showValidationErrors({
  email: 'Email is required',
  password: 'Password too short'
});
```

**When to use Toast vs Alert:**
- ✅ **Toast**: Success, errors, validation, notifications (99% of cases)
- ✅ **Alert**: Critical info requiring acknowledgment (1% of cases)
- ✅ **Confirm**: Destructive actions requiring confirmation

### NO Native Dialogs - MANDATORY

**NEVER use native JavaScript dialogs:**

```typescript
// ❌ ABSOLUTELY FORBIDDEN
alert('User created!');
confirm('Delete user?');
prompt('Enter name:');
window.alert('Error occurred');

// ✅ CORRECT - Use custom components
import { Modal, Alert, Confirm } from '@/components/ui';
import { toast } from '@/lib/utils';

// For quick feedback - use toast
toast.success('User created!');

// For confirmation - use Confirm component
<Confirm
  isOpen={confirmOpen}
  onClose={() => setConfirmOpen(false)}
  title="Delete User"
  message="Are you sure? This cannot be undone."
  type="danger"
  onConfirm={handleDelete}
/>

// For critical info - use Alert component
<Alert
  isOpen={alertOpen}
  onClose={() => setAlertOpen(false)}
  title="Important"
  message="Your session will expire soon"
  type="warning"
/>
```

### Server vs Client Components

**Use Server Components by default:**

```typescript
// ✅ Server Component (default) - NO 'use client'
// For: Data fetching, static content, no interactivity
import { usersService } from '@/lib/api';

export default async function UsersPage() {
  const response = await usersService.getAll(1, 10);
  
  return (
    <div>
      {/* Render data */}
    </div>
  );
}

// ✅ Client Component - ONLY when needed
// For: State, effects, event handlers, browser APIs
'use client';

import { useState } from 'react';

export function UserForm() {
  const [email, setEmail] = useState('');
  
  return (
    <form>
      <input 
        value={email} 
        onChange={(e) => setEmail(e.target.value)}
      />
    </form>
  );
}
```

**When to use 'use client':**
- ✅ useState, useEffect, useReducer, useContext
- ✅ Event handlers (onClick, onChange, onSubmit)
- ✅ Browser APIs (localStorage, window, document)
- ✅ Custom hooks that use client features
- ✅ Third-party libraries requiring browser

**When to use Server Components:**
- ✅ Data fetching from APIs
- ✅ Static content rendering
- ✅ No state or interactivity
- ✅ Access to backend resources

### Type Safety with API Responses

**ALWAYS use type guards for API responses:**

```typescript
import { isSuccessResponse, isErrorResponse } from '@/lib/utils';
import { User } from '@/interfaces';
import { ApiSuccessResponse, ApiErrorResponse } from '@/types';

// ✅ CORRECT - Type-safe API handling
const fetchUsers = async () => {
  const response = await usersService.getAll(1, 10);
  
  if (isSuccessResponse<User[]>(response)) {
    // TypeScript knows response.data is User[]
    setUsers(response.data);
    if (response.meta?.total_pages) {
      setTotalPages(response.meta.total_pages);
    }
  } else {
    // TypeScript knows response is ApiErrorResponse
    toast.error(response.message);
    setError(response.message);
  }
};

// ❌ WRONG - No type checking
const response = await usersService.getAll(1, 10);
setUsers(response.data); // Could be undefined!
```

### Custom Hooks for Complex Logic

**Extract complex logic into custom hooks:**

```typescript
// hooks/useUsers.ts
import { useState, useCallback } from 'react';
import { User, CreateUserDto } from '@/interfaces';
import { usersService } from '@/lib/api';
import { isSuccessResponse } from '@/lib/utils';
import { toast } from '@/lib/utils';

interface UseUsersReturn {
  users: User[];
  isLoading: boolean;
  error: string | null;
  totalPages: number;
  fetchUsers: (page: number, limit: number) => Promise<void>;
  createUser: (data: CreateUserDto) => Promise<boolean>;
  deleteUser: (id: string) => Promise<boolean>;
}

export function useUsers(): UseUsersReturn {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [totalPages, setTotalPages] = useState(0);

  const fetchUsers = useCallback(async (page: number, limit: number) => {
    setIsLoading(true);
    setError(null);

    const response = await usersService.getAll(page, limit);

    if (isSuccessResponse<User[]>(response)) {
      setUsers(response.data);
      if (response.meta?.total_pages) {
        setTotalPages(response.meta.total_pages);
      }
    } else {
      setError(response.message);
      toast.error(response.message);
    }

    setIsLoading(false);
  }, []);

  const createUser = useCallback(async (data: CreateUserDto): Promise<boolean> => {
    const response = await usersService.create(data);

    if (isSuccessResponse<User>(response)) {
      toast.success('User created successfully!');
      return true;
    } else {
      toast.error(response.message);
      return false;
    }
  }, []);

  const deleteUser = useCallback(async (id: string): Promise<boolean> => {
    const response = await usersService.delete(id);

    if (isSuccessResponse<void>(response)) {
      toast.success('User deleted successfully!');
      return true;
    } else {
      toast.error(response.message);
      return false;
    }
  }, []);

  return {
    users,
    isLoading,
    error,
    totalPages,
    fetchUsers,
    createUser,
    deleteUser,
  };
}

// Usage in component
'use client';

import { useEffect, useState } from 'react';
import { useUsers } from '@/hooks';

export function UsersPage() {
  const { users, isLoading, fetchUsers, deleteUser } = useUsers();
  const [page, setPage] = useState(1);

  useEffect(() => {
    fetchUsers(page, 10);
  }, [page, fetchUsers]);

  return (
    <div>
      {/* Render users */}
    </div>
  );
}
```

## 🧪 Testing Standards - MANDATORY

### Test Coverage Requirements

**CRITICAL: Every file MUST have tests:**
- ✅ Every `.controller.ts` → `.controller.spec.ts`
- ✅ Every `.service.ts` → `.service.spec.ts`
- ✅ Minimum 80% code coverage
- ✅ Test success AND error cases
- ✅ Test edge cases and boundaries

### When to Update Tests

**ALWAYS update tests when:**
1. Adding new methods
2. Changing DTOs/entities
3. Modifying response format
4. Adding/removing validations
5. Changing method signatures
6. Adding new meta fields (use snake_case)

```typescript
// ❌ WRONG - Test not updated after DTO change
// Old DTO: { email, name }
// New DTO: { email, firstName, lastName }

// Old test still uses `name` - WILL FAIL
const createDto = { email: 'test@example.com', name: 'John Doe' };

// ✅ CORRECT - Test updated to match new DTO
const createDto = { 
  email: 'test@example.com', 
  firstName: 'John', 
  lastName: 'Doe' 
};
```

### Test Workflow

```bash
# Before making changes
yarn test              # Ensure all tests pass

# Make your code changes
# ...

# Update test files immediately
# Add new tests for new methods
# Update existing tests for changes

# Run tests again
yarn test              # Verify tests still pass

# Check coverage
yarn test:cov          # Ensure >80% coverage
```

## 📝 Documentation Standards

### JSDoc Comments - MANDATORY

**ALL exported code MUST have JSDoc:**

```typescript
/**
 * Service for managing user operations
 * Handles CRUD operations with validation and caching
 */
@Injectable()
export class UsersService {
  /**
   * Creates a new user in the database
   * 
   * Validates email uniqueness before creation
   * Removes password from response for security
   *
   * @param createUserDto - User data to create
   * @param res - Express response object
   * @returns Promise<Response> - HTTP response with user data
   * 
   * @example
   * ```typescript
   * const response = await usersService.create({
   *   email: 'user@example.com',
   *   firstName: 'John',
   *   lastName: 'Doe',
   *   password: 'SecurePass123!'
   * }, res);
   * ```
   */
  async create(createUserDto: CreateUserDto, res: Response): Promise<Response> {
    // Implementation
  }
}
```

### Inline Comments

**Use comments to explain WHY, not WHAT:**

```typescript
// ❌ BAD - Explains what (obvious from code)
// Create a new user
const user = this.repository.create(dto);

// ✅ GOOD - Explains why (business logic)
// Create user with default 'active' status
// New users are automatically activated for better UX
const user = this.repository.create({
  ...dto,
  isActive: true
});

// ✅ GOOD - Explains complex logic
// Hash password with bcrypt (cost factor 10)
// Higher cost = more secure but slower
// 10 is recommended for production balance
const hashedPassword = await bcrypt.hash(dto.password, 10);
```

## 🔍 ESLint Standards - ZERO TOLERANCE

### Running ESLint

```bash
# Check for errors
yarn lint

# Auto-fix formatting issues
yarn lint --fix
```

### Common ESLint Fixes

**1. Unused Variables:**
```typescript
// ❌ ERROR: 'Post' is defined but never used
import { User, Post } from '@/interfaces';

// ✅ FIX: Remove unused import
import { User } from '@/interfaces';
```

**2. Unused Parameters:**
```typescript
// ❌ ERROR: 'event' is defined but never used
function handleClick(event: React.MouseEvent) {
  doSomething();
}

// ✅ FIX: Prefix with underscore
function handleClick(_event: React.MouseEvent) {
  doSomething();
}
```

**3. No Any Type:**
```typescript
// ❌ ERROR: Unexpected any
const items: any[] = [];

// ✅ FIX: Use proper type
const items: User[] = [];
```

**4. No Console:**
```typescript
// ❌ ERROR: Unexpected console statement
console.log('Debug:', data);

// ✅ FIX: Use toast or remove
toast.info('Processing data...');
// Or use Logger in backend
this.logger.log('Processing data');
```

### ESLint Rules (All set to ERROR)

- `@typescript-eslint/no-unused-vars` - Error
- `@typescript-eslint/no-explicit-any` - Error
- `no-console` - Error
- `no-debugger` - Error
- `react-hooks/rules-of-hooks` - Error
- `react-hooks/exhaustive-deps` - Error

## 📦 Git Workflow

### Commit Message Format

Use conventional commits:

```bash
# Feature
git commit -m "feat(users): add email verification"

# Bug fix
git commit -m "fix(auth): resolve token expiration issue"

# Documentation
git commit -m "docs(api): update API reference"

# Style/formatting
git commit -m "style: fix code formatting"

# Refactor
git commit -m "refactor(users): simplify user creation logic"

# Tests
git commit -m "test(users): add tests for user service"

# Chore/maintenance
git commit -m "chore: update dependencies"
```

### Pre-Commit Checklist

**MANDATORY before every commit:**

- [ ] All tests pass (`yarn test`)
- [ ] ESLint passes with NO errors (`yarn lint`)
- [ ] No unused variables or imports
- [ ] No console.log or debugger statements
- [ ] No inline interface/type/enum definitions
- [ ] All interfaces in `/interfaces` folder
- [ ] All types in `/types` folder
- [ ] All enums in `/enums` folder
- [ ] Test coverage >80% for new code
- [ ] Every new controller has `.controller.spec.ts`
- [ ] Every new service has `.service.spec.ts`
- [ ] Tests updated if methods changed
- [ ] JSDoc comments added to new code
- [ ] Swagger docs updated for API changes
- [ ] No passwords or sensitive data exposed
- [ ] Response meta fields use snake_case

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Architecture](Architecture) - System design
- [Backend Documentation](Backend-Documentation) - NestJS details
- [Frontend Documentation](Frontend-Documentation) - Next.js details
- [API Reference](API-Reference) - API endpoints
- [Testing Guide](Testing-Guide) - Testing standards

---

**Last Updated**: January 28, 2026  
**Standards Version**: 1.0.0