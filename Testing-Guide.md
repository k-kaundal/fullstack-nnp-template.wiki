# Testing Guide

Complete guide to testing standards, patterns, and requirements for the fullstack template.

## 🎯 Testing Philosophy

**CRITICAL RULES - ZERO TOLERANCE:**
- ✅ **EVERY controller MUST have `.controller.spec.ts`**
- ✅ **EVERY service MUST have `.service.spec.ts`**
- ✅ **Minimum 80% code coverage required**
- ✅ **All tests must pass before committing**
- ✅ **Tests must be updated when code changes**
- ✅ **NO commits without tests**

## 📊 Test Coverage Requirements

### Minimum Coverage Thresholds

```json
{
  "coverageThreshold": {
    "global": {
      "branches": 80,
      "functions": 80,
      "lines": 80,
      "statements": 80
    }
  }
}
```

**Coverage by File Type:**
- Controllers: 90%+ (thin layer, easy to test)
- Services: 85%+ (business logic must be covered)
- Utils: 90%+ (pure functions, highly testable)
- Entities/DTOs: 100% (simple classes)

## 🧪 Test Types

### 1. Unit Tests

**Purpose**: Test individual functions/methods in isolation

**When to Write:**
- Every new service method
- Every new controller endpoint
- Every utility function
- Every custom validator

**Location**: Co-located with source files (`*.spec.ts`)

### 2. E2E Tests

**Purpose**: Test complete user flows and API endpoints

**When to Write:**
- Critical user workflows
- Authentication flows (future)
- Payment processing (future)
- Complex integrations

**Location**: `server/test/` directory

## 🔧 Testing Setup

### Backend Test Environment

**Test Database Setup:**

```bash
# Navigate to server directory
cd server

# Setup test database
./test/setup-test-db.sh

# Or manually:
createdb test_db
psql test_db < test/schema.sql
```

**Test Environment Variables** (`test/setup-e2e.ts`):

```typescript
process.env.NODE_ENV = 'test';
process.env.DATABASE_NAME = 'test_db';
process.env.DATABASE_HOST = 'localhost';
process.env.DATABASE_PORT = '5432';
process.env.DATABASE_USERNAME = 'postgres';
process.env.DATABASE_PASSWORD = 'postgres';
```

### Test Database Configuration

**Features:**
- Separate test database (`test_db`)
- Auto-synchronization enabled for tests
- Cleaned between test suites
- Same schema as production

## 📝 Unit Test Patterns

### Controller Test Pattern

**Template:**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { Response } from 'express';
import { HttpStatus } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';
import { CreateUserDto, UpdateUserDto } from './dto';

describe('UsersController', () => {
  let controller: UsersController;
  let service: UsersService;
  let mockResponse: Partial<Response>;

  beforeEach(async () => {
    // Create mock Response object
    mockResponse = {
      status: jest.fn().mockReturnThis(),
      send: jest.fn().mockReturnThis(),
      req: { url: '/api/v1/users' } as any,
    };

    // Create testing module with mocked service
    const module: TestingModule = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [
        {
          provide: UsersService,
          useValue: {
            create: jest.fn(),
            findAll: jest.fn(),
            findOne: jest.fn(),
            update: jest.fn(),
            remove: jest.fn(),
          },
        },
      ],
    }).compile();

    controller = module.get<UsersController>(UsersController);
    service = module.get<UsersService>(UsersService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('create', () => {
    it('should call service.create with correct parameters', async () => {
      const createDto: CreateUserDto = {
        email: 'test@example.com',
        firstName: 'John',
        lastName: 'Doe',
        password: 'SecurePass123!',
      };

      await controller.create(createDto, mockResponse as Response);

      expect(service.create).toHaveBeenCalledWith(createDto, mockResponse);
      expect(service.create).toHaveBeenCalledTimes(1);
    });
  });

  describe('findAll', () => {
    it('should call service.findAll with pagination parameters', async () => {
      const page = '2';
      const limit = '20';

      await controller.findAll(page, limit, mockResponse as Response);

      expect(service.findAll).toHaveBeenCalledWith(2, 20, mockResponse);
      expect(service.findAll).toHaveBeenCalledTimes(1);
    });
  });

  describe('findOne', () => {
    it('should call service.findOne with user id', async () => {
      const userId = '123e4567-e89b-12d3-a456-426614174000';

      await controller.findOne(userId, mockResponse as Response);

      expect(service.findOne).toHaveBeenCalledWith(userId, mockResponse);
      expect(service.findOne).toHaveBeenCalledTimes(1);
    });
  });

  describe('update', () => {
    it('should call service.update with id and dto', async () => {
      const userId = '123e4567-e89b-12d3-a456-426614174000';
      const updateDto: UpdateUserDto = {
        firstName: 'Jane',
      };

      await controller.update(userId, updateDto, mockResponse as Response);

      expect(service.update).toHaveBeenCalledWith(userId, updateDto, mockResponse);
      expect(service.update).toHaveBeenCalledTimes(1);
    });
  });

  describe('remove', () => {
    it('should call service.remove with user id', async () => {
      const userId = '123e4567-e89b-12d3-a456-426614174000';

      await controller.remove(userId, mockResponse as Response);

      expect(service.remove).toHaveBeenCalledWith(userId, mockResponse);
      expect(service.remove).toHaveBeenCalledTimes(1);
    });
  });
});
```

### Service Test Pattern

**Template:**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Response } from 'express';
import { HttpStatus } from '@nestjs/common';
import { UsersService } from './users.service';
import { User } from './entities/user.entity';
import { CreateUserDto, UpdateUserDto } from './dto';

describe('UsersService', () => {
  let service: UsersService;
  let repository: Repository<User>;
  let mockResponse: Partial<Response>;

  const mockUser: User = {
    id: '123e4567-e89b-12d3-a456-426614174000',
    email: 'test@example.com',
    firstName: 'John',
    lastName: 'Doe',
    password: 'hashedpassword',
    isActive: true,
    createdAt: new Date('2026-01-28T10:00:00.000Z'),
    updatedAt: new Date('2026-01-28T10:00:00.000Z'),
  };

  beforeEach(async () => {
    mockResponse = {
      status: jest.fn().mockReturnThis(),
      send: jest.fn().mockReturnThis(),
      req: { url: '/api/v1/users' } as any,
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: getRepositoryToken(User),
          useValue: {
            create: jest.fn(),
            save: jest.fn(),
            find: jest.fn(),
            findOne: jest.fn(),
            findAndCount: jest.fn(),
            update: jest.fn(),
            delete: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
    repository = module.get<Repository<User>>(getRepositoryToken(User));
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('create', () => {
    const createDto: CreateUserDto = {
      email: 'test@example.com',
      firstName: 'John',
      lastName: 'Doe',
      password: 'SecurePass123!',
    };

    it('should create user successfully', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(null);
      jest.spyOn(repository, 'create').mockReturnValue(mockUser);
      jest.spyOn(repository, 'save').mockResolvedValue(mockUser);

      await service.create(createDto, mockResponse as Response);

      expect(repository.findOne).toHaveBeenCalledWith({
        where: { email: createDto.email },
      });
      expect(repository.create).toHaveBeenCalledWith(createDto);
      expect(repository.save).toHaveBeenCalledWith(mockUser);
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.CREATED);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'success',
          statusCode: HttpStatus.CREATED,
          message: 'User created successfully',
          data: expect.objectContaining({
            id: mockUser.id,
            email: mockUser.email,
          }),
          meta: expect.objectContaining({
            user_id: mockUser.id,
            created_at: mockUser.createdAt,
          }),
        }),
      );
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          data: expect.not.objectContaining({ password: expect.anything() }),
        }),
      );
    });

    it('should return conflict error if email already exists', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(mockUser);

      await service.create(createDto, mockResponse as Response);

      expect(repository.findOne).toHaveBeenCalledWith({
        where: { email: createDto.email },
      });
      expect(repository.create).not.toHaveBeenCalled();
      expect(repository.save).not.toHaveBeenCalled();
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.CONFLICT);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'error',
          statusCode: HttpStatus.CONFLICT,
          message: 'User with this email already exists',
        }),
      );
    });

    it('should handle database errors gracefully', async () => {
      const dbError = new Error('Database connection failed');
      jest.spyOn(repository, 'findOne').mockRejectedValue(dbError);

      await service.create(createDto, mockResponse as Response);

      expect(mockResponse.status).toHaveBeenCalledWith(
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'error',
          statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
          message: 'Failed to create user',
        }),
      );
    });
  });

  describe('findAll', () => {
    const mockUsers: User[] = [mockUser];

    it('should return paginated users successfully', async () => {
      jest.spyOn(repository, 'findAndCount').mockResolvedValue([mockUsers, 1]);

      await service.findAll(1, 10, mockResponse as Response);

      expect(repository.findAndCount).toHaveBeenCalledWith({
        where: { isActive: true },
        order: { createdAt: 'DESC' },
        take: 10,
        skip: 0,
      });
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.OK);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'success',
          data: mockUsers,
          meta: expect.objectContaining({
            total: 1,
            count: 1,
            page: 1,
            limit: 10,
            total_pages: 1,
            has_next: false,
            has_previous: false,
          }),
        }),
      );
    });

    it('should calculate pagination correctly for page 2', async () => {
      jest.spyOn(repository, 'findAndCount').mockResolvedValue([mockUsers, 25]);

      await service.findAll(2, 10, mockResponse as Response);

      expect(repository.findAndCount).toHaveBeenCalledWith({
        where: { isActive: true },
        order: { createdAt: 'DESC' },
        take: 10,
        skip: 10,
      });
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          meta: expect.objectContaining({
            total: 25,
            page: 2,
            limit: 10,
            total_pages: 3,
            has_next: true,
            has_previous: true,
          }),
        }),
      );
    });
  });

  describe('findOne', () => {
    const userId = '123e4567-e89b-12d3-a456-426614174000';

    it('should return user successfully', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(mockUser);

      await service.findOne(userId, mockResponse as Response);

      expect(repository.findOne).toHaveBeenCalledWith({ where: { id: userId } });
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.OK);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'success',
          data: mockUser,
          meta: expect.objectContaining({
            user_id: userId,
          }),
        }),
      );
    });

    it('should return not found error if user does not exist', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(null);

      await service.findOne(userId, mockResponse as Response);

      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.NOT_FOUND);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'error',
          message: `User with ID ${userId} not found`,
        }),
      );
    });
  });

  describe('update', () => {
    const userId = '123e4567-e89b-12d3-a456-426614174000';
    const updateDto: UpdateUserDto = {
      firstName: 'Jane',
      isActive: false,
    };

    it('should update user successfully', async () => {
      const updatedUser = { ...mockUser, ...updateDto };
      jest.spyOn(repository, 'update').mockResolvedValue(undefined);
      jest.spyOn(repository, 'findOne').mockResolvedValue(updatedUser);

      await service.update(userId, updateDto, mockResponse as Response);

      expect(repository.update).toHaveBeenCalledWith(userId, updateDto);
      expect(repository.findOne).toHaveBeenCalledWith({ where: { id: userId } });
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.OK);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'success',
          data: updatedUser,
          meta: expect.objectContaining({
            user_id: userId,
            updated_at: updatedUser.updatedAt,
          }),
        }),
      );
    });

    it('should return not found if user does not exist', async () => {
      jest.spyOn(repository, 'update').mockResolvedValue(undefined);
      jest.spyOn(repository, 'findOne').mockResolvedValue(null);

      await service.update(userId, updateDto, mockResponse as Response);

      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.NOT_FOUND);
    });
  });

  describe('remove', () => {
    const userId = '123e4567-e89b-12d3-a456-426614174000';

    it('should delete user successfully', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(mockUser);
      jest.spyOn(repository, 'delete').mockResolvedValue({ affected: 1, raw: {} });

      await service.remove(userId, mockResponse as Response);

      expect(repository.findOne).toHaveBeenCalledWith({ where: { id: userId } });
      expect(repository.delete).toHaveBeenCalledWith(userId);
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.OK);
      expect(mockResponse.send).toHaveBeenCalledWith(
        expect.objectContaining({
          status: 'success',
          message: 'User deleted successfully',
          meta: expect.objectContaining({
            deleted_user_id: userId,
          }),
        }),
      );
    });

    it('should return not found if user does not exist', async () => {
      jest.spyOn(repository, 'findOne').mockResolvedValue(null);

      await service.remove(userId, mockResponse as Response);

      expect(repository.delete).not.toHaveBeenCalled();
      expect(mockResponse.status).toHaveBeenCalledWith(HttpStatus.NOT_FOUND);
    });
  });
});
```

## 🌐 E2E Test Patterns

### E2E Test Setup

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from './../src/app.module';

describe('Users API (E2E)', () => {
  let app: INestApplication;
  let createdUserId: string;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();

    // Apply same configuration as main.ts
    app.setGlobalPrefix('api/v1', { exclude: ['/'] });
    app.useGlobalPipes(
      new ValidationPipe({
        whitelist: true,
        forbidNonWhitelisted: true,
        transform: true,
      }),
    );

    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('POST /api/v1/users', () => {
    it('should create a new user successfully', () => {
      return request(app.getHttpServer())
        .post('/api/v1/users')
        .send({
          email: 'e2e.test@example.com',
          firstName: 'E2E',
          lastName: 'Test',
          password: 'SecurePass123!',
        })
        .expect(201)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'success');
          expect(res.body).toHaveProperty('statusCode', 201);
          expect(res.body).toHaveProperty('message', 'User created successfully');
          expect(res.body.data).toHaveProperty('id');
          expect(res.body.data).toHaveProperty('email', 'e2e.test@example.com');
          expect(res.body.data).not.toHaveProperty('password');
          expect(res.body.meta).toHaveProperty('user_id');
          expect(res.body.meta).toHaveProperty('created_at');
          createdUserId = res.body.data.id;
        });
    });

    it('should return 409 if email already exists', () => {
      return request(app.getHttpServer())
        .post('/api/v1/users')
        .send({
          email: 'e2e.test@example.com',
          firstName: 'E2E',
          lastName: 'Test',
          password: 'SecurePass123!',
        })
        .expect(409)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'error');
          expect(res.body).toHaveProperty('statusCode', 409);
          expect(res.body.message).toContain('already exists');
        });
    });

    it('should return 400 for invalid email', () => {
      return request(app.getHttpServer())
        .post('/api/v1/users')
        .send({
          email: 'invalid-email',
          firstName: 'E2E',
          lastName: 'Test',
          password: 'SecurePass123!',
        })
        .expect(400);
    });
  });

  describe('GET /api/v1/users', () => {
    it('should return paginated users', () => {
      return request(app.getHttpServer())
        .get('/api/v1/users?page=1&limit=10')
        .expect(200)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'success');
          expect(res.body.data).toBeInstanceOf(Array);
          expect(res.body.meta).toHaveProperty('total');
          expect(res.body.meta).toHaveProperty('page', 1);
          expect(res.body.meta).toHaveProperty('limit', 10);
          expect(res.body.meta).toHaveProperty('total_pages');
          expect(res.body.meta).toHaveProperty('has_next');
          expect(res.body.meta).toHaveProperty('has_previous');
        });
    });
  });

  describe('GET /api/v1/users/:id', () => {
    it('should return user by id', () => {
      return request(app.getHttpServer())
        .get(`/api/v1/users/${createdUserId}`)
        .expect(200)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'success');
          expect(res.body.data).toHaveProperty('id', createdUserId);
          expect(res.body.data).not.toHaveProperty('password');
        });
    });

    it('should return 404 for non-existent user', () => {
      return request(app.getHttpServer())
        .get('/api/v1/users/00000000-0000-0000-0000-000000000000')
        .expect(404)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'error');
          expect(res.body).toHaveProperty('statusCode', 404);
        });
    });
  });

  describe('PATCH /api/v1/users/:id', () => {
    it('should update user', () => {
      return request(app.getHttpServer())
        .patch(`/api/v1/users/${createdUserId}`)
        .send({
          firstName: 'Updated',
          isActive: false,
        })
        .expect(200)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'success');
          expect(res.body.data).toHaveProperty('firstName', 'Updated');
          expect(res.body.data).toHaveProperty('isActive', false);
          expect(res.body.meta).toHaveProperty('updated_at');
        });
    });
  });

  describe('DELETE /api/v1/users/:id', () => {
    it('should delete user', () => {
      return request(app.getHttpServer())
        .delete(`/api/v1/users/${createdUserId}`)
        .expect(200)
        .expect((res) => {
          expect(res.body).toHaveProperty('status', 'success');
          expect(res.body).toHaveProperty('message', 'User deleted successfully');
          expect(res.body.meta).toHaveProperty('deleted_user_id', createdUserId);
        });
    });

    it('should return 404 when deleting non-existent user', () => {
      return request(app.getHttpServer())
        .delete(`/api/v1/users/${createdUserId}`)
        .expect(404);
    });
  });
});
```

## 🏃 Running Tests

### Commands

```bash
# Backend tests
cd server

# Run all unit tests
yarn test

# Run tests in watch mode (for development)
yarn test:watch

# Run tests with coverage report
yarn test:cov

# Run E2E tests
yarn test:e2e

# Setup test database and run E2E tests
yarn test:e2e:setup

# Run specific test file
yarn test users.service.spec.ts

# Run tests matching pattern
yarn test --testNamePattern="should create user"
```

### Test Output

```
PASS  src/users/users.controller.spec.ts
PASS  src/users/users.service.spec.ts
PASS  test/app.e2e-spec.ts

Test Suites: 3 passed, 3 total
Tests:       24 passed, 24 total
Snapshots:   0 total
Time:        5.234 s
```

### Coverage Report

```
File                  | % Stmts | % Branch | % Funcs | % Lines |
----------------------|---------|----------|---------|---------|
All files             |   85.42 |    78.26 |   84.21 |   85.96 |
 src                  |   100   |    100   |   100   |   100   |
  app.controller.ts   |   100   |    100   |   100   |   100   |
  app.service.ts      |   100   |    100   |   100   |   100   |
 src/users            |   88.46 |    80.43 |   87.50 |   89.13 |
  users.controller.ts |   100   |    100   |   100   |   100   |
  users.service.ts    |   85.71 |    77.78 |   85.00 |   86.67 |
```

## ✅ Test Checklist

**Before Every Commit:**

- [ ] All tests pass (`yarn test`)
- [ ] Coverage >80% (`yarn test:cov`)
- [ ] E2E tests pass (`yarn test:e2e`)
- [ ] No skipped tests (`it.skip`, `describe.skip`)
- [ ] No focused tests (`fit`, `fdescribe`)
- [ ] Test names are descriptive
- [ ] Both success and error cases tested
- [ ] Edge cases covered
- [ ] Security checked (no password exposure)
- [ ] Meta fields use snake_case

**When Adding New Features:**

- [ ] Controller tests added
- [ ] Service tests added
- [ ] All new methods tested
- [ ] Mock data matches DTOs
- [ ] Error cases tested
- [ ] Validation tested
- [ ] E2E test added for critical flows

**When Modifying Code:**

- [ ] Updated mock data if DTOs changed
- [ ] Updated assertions if response format changed
- [ ] Added tests for new validations
- [ ] Updated test parameters if method signatures changed
- [ ] Verified all existing tests still pass

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Development Guide](Development-Guide) - Coding standards
- [Backend Documentation](Backend-Documentation) - NestJS implementation
- [API Reference](API-Reference) - API endpoints

---

**Last Updated**: January 28, 2026  
**Testing Framework**: Jest + Supertest  
**Coverage Requirement**: 80%+