# Backend Documentation

Comprehensive guide to the NestJS backend architecture, features, and implementation patterns.

## 📦 Technology Stack

- **Framework**: NestJS (Progressive Node.js framework)
- **Language**: TypeScript (strict mode)
- **Database**: PostgreSQL (relational database)
- **ORM**: TypeORM (TypeScript ORM)
- **Caching**: Redis via @nestjs/cache-manager
- **Validation**: class-validator + class-transformer
- **Documentation**: Swagger/OpenAPI
- **Testing**: Jest + Supertest

## 🏗️ Project Structure

```
server/
├── src/
│   ├── users/                    # Users feature module
│   │   ├── dto/                  # Data Transfer Objects
│   │   │   ├── create-user.dto.ts
│   │   │   └── update-user.dto.ts
│   │   ├── entities/             # TypeORM entities
│   │   │   └── user.entity.ts
│   │   ├── users.controller.ts   # HTTP endpoints
│   │   ├── users.service.ts      # Business logic
│   │   ├── users.module.ts       # Feature module
│   │   ├── users.controller.spec.ts  # Controller tests
│   │   └── users.service.spec.ts     # Service tests
│   │
│   ├── common/                   # Shared code
│   │   ├── decorators/           # Custom decorators
│   │   ├── filters/              # Exception filters
│   │   │   └── http-exception.filter.ts
│   │   ├── guards/               # Auth guards (future)
│   │   ├── interceptors/         # Response interceptors
│   │   ├── pipes/                # Validation pipes
│   │   ├── interfaces/           # Shared interfaces
│   │   │   ├── api-response.interface.ts
│   │   │   └── index.ts
│   │   ├── types/                # Shared types
│   │   │   └── index.ts
│   │   ├── enums/                # Shared enums
│   │   │   └── index.ts
│   │   ├── exceptions/           # Custom exceptions
│   │   │   ├── not-found.exception.ts
│   │   │   ├── conflict.exception.ts
│   │   │   └── index.ts
│   │   └── utils/                # Utility functions
│   │       ├── api-response.util.ts
│   │       └── index.ts
│   │
│   ├── config/                   # Configuration files
│   │   ├── database.config.ts    # Database config
│   │   └── cache.config.ts       # Cache config
│   │
│   ├── cache/                    # Caching module
│   │   ├── cache.module.ts
│   │   └── CACHE.md              # Cache documentation
│   │
│   ├── app.controller.ts         # Root controller
│   ├── app.service.ts            # Root service
│   ├── app.module.ts             # Root module
│   └── main.ts                   # Application entry point
│
├── test/                         # E2E tests
│   ├── app.e2e-spec.ts
│   ├── setup-e2e.ts
│   └── setup-test-db.sh
│
├── dist/                         # Compiled output
├── node_modules/                 # Dependencies
├── .env                          # Environment variables
├── .env.example                  # Example env file
├── package.json
├── tsconfig.json
└── nest-cli.json
```

## 🎯 Core Concepts

### 1. Controllers (Routing Layer)

**Purpose**: Handle HTTP requests and route to appropriate services.

**Responsibilities**:
- Define API endpoints
- Validate request data with DTOs
- Delegate business logic to services
- Return responses (always pass `@Res()`)

**Best Practices**:
- Keep controllers thin (no business logic)
- No try-catch blocks (handled by exception filter)
- Always use DTOs for request validation
- Always pass Response object to services
- Use Swagger decorators for documentation
- Use HttpStatus enum for status codes

**Example**:
```typescript
import { Controller, Get, Post, Body, Param, Res, HttpStatus } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse } from '@nestjs/swagger';
import { Response } from 'express';
import { UsersService } from './users.service';
import { CreateUserDto, UpdateUserDto } from './dto';

@ApiTags('users')
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  @ApiOperation({ summary: 'Create a new user' })
  @ApiResponse({ status: HttpStatus.CREATED, description: 'User created successfully' })
  @ApiResponse({ status: HttpStatus.CONFLICT, description: 'Email already exists' })
  async create(
    @Body() createUserDto: CreateUserDto,
    @Res() res: Response,
  ): Promise<Response> {
    return this.usersService.create(createUserDto, res);
  }

  @Get(':id')
  @ApiOperation({ summary: 'Get user by ID' })
  async findOne(
    @Param('id') id: string,
    @Res() res: Response,
  ): Promise<Response> {
    return this.usersService.findOne(id, res);
  }
}
```

### 2. Services (Business Logic Layer)

**Purpose**: Implement business logic and data operations.

**Responsibilities**:
- Business logic execution
- Database operations via repositories
- Cache management
- Data validation
- Error handling with try-catch
- Response formatting

**Best Practices**:
- Accept Response parameter from controllers
- Wrap all operations in try-catch blocks
- Use ApiResponse.error() for errors (don't throw)
- Use Logger for debugging
- Include meaningful metadata in responses
- Clear cache after mutations (create/update/delete)
- Add JSDoc comments

**Example**:
```typescript
import { Injectable, Logger, HttpStatus } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Response } from 'express';
import { User } from './entities/user.entity';
import { CreateUserDto, UpdateUserDto } from './dto';
import { ApiResponse } from '../common/utils';

@Injectable()
export class UsersService {
  private readonly logger = new Logger(UsersService.name);

  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>,
  ) {}

  /**
   * Creates a new user
   * @param createUserDto - User data
   * @param res - Express response object
   * @returns Promise<Response>
   */
  async create(createUserDto: CreateUserDto, res: Response): Promise<Response> {
    try {
      this.logger.log(`Creating user: ${createUserDto.email}`);

      // Check if user exists
      const existingUser = await this.usersRepository.findOne({
        where: { email: createUserDto.email },
      });

      if (existingUser) {
        return ApiResponse.error(res, {
          statusCode: HttpStatus.CONFLICT,
          message: 'User with this email already exists',
        });
      }

      // Create user
      const user = this.usersRepository.create(createUserDto);
      const savedUser = await this.usersRepository.save(user);

      // Remove password from response
      delete savedUser.password;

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
      this.logger.error(`Failed to create user: ${error.message}`, error.stack);
      return ApiResponse.error(res, {
        statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
        message: 'Failed to create user',
      });
    }
  }
}
```

### 3. Data Transfer Objects (DTOs)

**Purpose**: Define and validate request data structure.

**Responsibilities**:
- Define request/response shape
- Validate incoming data
- Transform data types
- Generate Swagger documentation

**Validation Decorators**:
- `@IsString()` - Must be string
- `@IsEmail()` - Must be valid email
- `@IsNotEmpty()` - Cannot be empty
- `@MinLength(n)` - Minimum length
- `@MaxLength(n)` - Maximum length
- `@IsOptional()` - Field is optional
- `@IsBoolean()` - Must be boolean
- `@IsNumber()` - Must be number
- `@IsUUID()` - Must be UUID

**Example**:
```typescript
import { ApiProperty } from '@nestjs/swagger';
import {
  IsEmail,
  IsString,
  IsNotEmpty,
  MinLength,
  MaxLength,
  IsOptional,
} from 'class-validator';

export class CreateUserDto {
  @ApiProperty({
    description: 'User email address',
    example: 'john.doe@example.com',
  })
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @ApiProperty({
    description: 'User first name',
    example: 'John',
    minLength: 2,
    maxLength: 50,
  })
  @IsString()
  @IsNotEmpty()
  @MinLength(2)
  @MaxLength(50)
  firstName: string;

  @ApiProperty({
    description: 'User last name',
    example: 'Doe',
    minLength: 2,
    maxLength: 50,
  })
  @IsString()
  @IsNotEmpty()
  @MinLength(2)
  @MaxLength(50)
  lastName: string;

  @ApiProperty({
    description: 'User password',
    example: 'SecurePass123!',
    minLength: 8,
  })
  @IsString()
  @IsNotEmpty()
  @MinLength(8)
  password: string;
}

export class UpdateUserDto {
  @ApiProperty({ required: false })
  @IsString()
  @IsOptional()
  @MinLength(2)
  @MaxLength(50)
  firstName?: string;

  @ApiProperty({ required: false })
  @IsString()
  @IsOptional()
  @MinLength(2)
  @MaxLength(50)
  lastName?: string;

  @ApiProperty({ required: false })
  @IsBoolean()
  @IsOptional()
  isActive?: boolean;
}
```

### 4. Entities (Database Models)

**Purpose**: Define database table structure using TypeORM.

**Common Decorators**:
- `@Entity('table_name')` - Define table
- `@PrimaryGeneratedColumn('uuid')` - UUID primary key
- `@Column()` - Regular column
- `@Column({ unique: true })` - Unique column
- `@Column({ default: true })` - Default value
- `@CreateDateColumn()` - Auto-set on create
- `@UpdateDateColumn()` - Auto-update on change
- `@DeleteDateColumn()` - Soft delete support
- `@OneToMany()` / `@ManyToOne()` - Relationships

**Example**:
```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ unique: true })
  email: string;

  @Column()
  firstName: string;

  @Column()
  lastName: string;

  @Column()
  password: string;

  @Column({ default: true })
  isActive: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### 5. Modules (Feature Organization)

**Purpose**: Organize related components into cohesive units.

**Example**:
```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';
import { User } from './entities/user.entity';

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService], // Export for use in other modules
})
export class UsersModule {}
```

## 🔧 Configuration

### Database Configuration

Located in `src/config/database.config.ts`:

```typescript
import { TypeOrmModuleOptions } from '@nestjs/typeorm';

export const databaseConfig: TypeOrmModuleOptions = {
  type: 'postgres',
  host: process.env.DATABASE_HOST || 'localhost',
  port: parseInt(process.env.DATABASE_PORT, 10) || 5432,
  username: process.env.DATABASE_USERNAME,
  password: process.env.DATABASE_PASSWORD,
  database: process.env.DATABASE_NAME,
  entities: ['dist/**/*.entity{.ts,.js}'],
  synchronize: process.env.NODE_ENV === 'development', // NEVER true in production
  logging: process.env.NODE_ENV === 'development',
};
```

### Cache Configuration

Located in `src/config/cache.config.ts`:

```typescript
import { CacheModuleOptions } from '@nestjs/cache-manager';

export const cacheConfig: CacheModuleOptions = {
  ttl: parseInt(process.env.CACHE_TTL, 10) || 60000, // 1 minute
  max: parseInt(process.env.CACHE_MAX_ITEMS, 10) || 100,
};
```

## 📝 API Response Standards

### Success Response Format

```json
{
  "status": "success",
  "statusCode": 200,
  "message": "Operation successful",
  "data": { ... },
  "meta": {
    "user_id": "uuid",
    "created_at": "2026-01-28T10:00:00.000Z",
    "total": 100,
    "page": 1,
    "limit": 10,
    "total_pages": 10,
    "has_next": true,
    "has_previous": false
  },
  "timestamp": "2026-01-28T10:00:00.000Z",
  "path": "/api/v1/users"
}
```

### Error Response Format

```json
{
  "status": "error",
  "statusCode": 400,
  "message": "Validation failed",
  "errors": ["Email is required", "Password must be at least 8 characters"],
  "timestamp": "2026-01-28T10:00:00.000Z",
  "path": "/api/v1/users"
}
```

### ApiResponse Utility

```typescript
import { Response } from 'express';
import { ApiResponse } from '../common/utils';
import { HttpStatus } from '@nestjs/common';

// Success response
return ApiResponse.success(res, {
  statusCode: HttpStatus.OK,
  data: result,
  message: 'Users fetched successfully',
  meta: {
    total: 100,
    page: 1,
    limit: 10,
    has_next: true,
    has_previous: false,
  },
});

// Error response
return ApiResponse.error(res, {
  statusCode: HttpStatus.BAD_REQUEST,
  message: 'Validation failed',
  errors: ['Email is required'],
});
```

**Key Rules**:
1. Always use `HttpStatus` enum for status codes
2. Use snake_case for ALL meta field names
3. Include meaningful metadata (timestamps, counts, pagination)
4. Never expose sensitive data (passwords, tokens)
5. Provide clear, user-friendly error messages

## 🗄️ Database Operations

### Basic CRUD Operations

```typescript
// CREATE
const user = this.repository.create(createDto);
const saved = await this.repository.save(user);

// READ (single)
const user = await this.repository.findOne({ where: { id } });

// READ (multiple)
const users = await this.repository.find();

// READ (with conditions)
const users = await this.repository.find({
  where: { isActive: true },
  order: { createdAt: 'DESC' },
  take: 10,
  skip: 0,
});

// UPDATE
await this.repository.update(id, updateDto);

// DELETE
await this.repository.delete(id);

// SOFT DELETE (requires @DeleteDateColumn)
await this.repository.softDelete(id);
```

### Pagination with findAndCount

```typescript
const [users, total] = await this.usersRepository.findAndCount({
  where: { isActive: true },
  order: { createdAt: 'DESC' },
  take: limit,
  skip: (page - 1) * limit,
});

const totalPages = Math.ceil(total / limit);

return ApiResponse.success(res, {
  statusCode: HttpStatus.OK,
  data: users,
  message: 'Users fetched successfully',
  meta: {
    total,
    count: users.length,
    page,
    limit,
    total_pages: totalPages,
    has_next: page < totalPages,
    has_previous: page > 1,
  },
});
```

## 💾 Caching Strategy

### Using Cache Manager

```typescript
import { Injectable, Inject } from '@nestjs/common';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import { Cache } from 'cache-manager';

@Injectable()
export class UsersService {
  private readonly CACHE_PREFIX = 'user';
  private readonly CACHE_TTL = 60000; // 1 minute

  constructor(
    @Inject(CACHE_MANAGER)
    private cacheManager: Cache,
  ) {}

  async findOne(id: string, res: Response): Promise<Response> {
    try {
      // Check cache first
      const cacheKey = `${this.CACHE_PREFIX}_${id}`;
      const cached = await this.cacheManager.get<User>(cacheKey);

      if (cached) {
        this.logger.log(`Cache HIT for user: ${id}`);
        return ApiResponse.success(res, {
          statusCode: HttpStatus.OK,
          data: cached,
          message: 'User fetched successfully (cached)',
        });
      }

      // Cache MISS - fetch from database
      this.logger.log(`Cache MISS for user: ${id}`);
      const user = await this.repository.findOne({ where: { id } });

      if (!user) {
        return ApiResponse.error(res, {
          statusCode: HttpStatus.NOT_FOUND,
          message: 'User not found',
        });
      }

      // Store in cache
      await this.cacheManager.set(cacheKey, user, this.CACHE_TTL);

      return ApiResponse.success(res, {
        statusCode: HttpStatus.OK,
        data: user,
        message: 'User fetched successfully',
      });
    } catch (error) {
      this.logger.error(`Failed to fetch user: ${error.message}`);
      return ApiResponse.error(res, {
        statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
        message: 'Failed to fetch user',
      });
    }
  }

  async update(id: string, updateDto: UpdateUserDto, res: Response): Promise<Response> {
    try {
      // Update in database
      await this.repository.update(id, updateDto);

      // Invalidate cache
      await this.cacheManager.del(`${this.CACHE_PREFIX}_${id}`);
      await this.cacheManager.del(`${this.CACHE_PREFIX}_list`);

      const updated = await this.repository.findOne({ where: { id } });

      return ApiResponse.success(res, {
        statusCode: HttpStatus.OK,
        data: updated,
        message: 'User updated successfully',
      });
    } catch (error) {
      this.logger.error(`Failed to update user: ${error.message}`);
      return ApiResponse.error(res, {
        statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
        message: 'Failed to update user',
      });
    }
  }
}
```

**Cache Invalidation Rules**:
- Always invalidate after CREATE/UPDATE/DELETE
- Invalidate both individual and list caches
- Use descriptive cache key prefixes
- Log cache operations for debugging

See [Cache Documentation](../server/src/cache/CACHE.md) for more details.

## 📚 Swagger Documentation

### Accessing Swagger UI

- URL: `http://localhost:3001/api/docs`
- Auto-generated from decorators
- Interactive API testing
- Complete API reference

### Swagger Decorators

```typescript
import {
  ApiTags,
  ApiOperation,
  ApiResponse,
  ApiParam,
  ApiQuery,
  ApiBody,
} from '@nestjs/swagger';

@ApiTags('users')
@Controller('users')
export class UsersController {
  @Post()
  @ApiOperation({
    summary: 'Create a new user',
    description: 'Creates a new user with email, name, and password',
  })
  @ApiBody({ type: CreateUserDto })
  @ApiResponse({
    status: HttpStatus.CREATED,
    description: 'User created successfully',
    schema: {
      example: {
        status: 'success',
        statusCode: 201,
        message: 'User created successfully',
        data: { id: 'uuid', email: 'john@example.com', ... },
        meta: { user_id: 'uuid', created_at: '2026-01-28T10:00:00.000Z' },
      },
    },
  })
  @ApiResponse({
    status: HttpStatus.CONFLICT,
    description: 'Email already exists',
  })
  async create(@Body() dto: CreateUserDto, @Res() res: Response) {
    return this.usersService.create(dto, res);
  }

  @Get(':id')
  @ApiOperation({ summary: 'Get user by ID' })
  @ApiParam({ name: 'id', description: 'User UUID', example: 'uuid-here' })
  async findOne(@Param('id') id: string, @Res() res: Response) {
    return this.usersService.findOne(id, res);
  }

  @Get()
  @ApiOperation({ summary: 'Get all users with pagination' })
  @ApiQuery({ name: 'page', required: false, type: Number, example: 1 })
  @ApiQuery({ name: 'limit', required: false, type: Number, example: 10 })
  async findAll(
    @Query('page') page: string,
    @Query('limit') limit: string,
    @Res() res: Response,
  ) {
    return this.usersService.findAll(+page, +limit, res);
  }
}
```

## 🧪 Testing Backend Services

### Unit Test Example

See `users.service.spec.ts` for complete example:

```typescript
describe('UsersService', () => {
  let service: UsersService;
  let repository: Repository<User>;
  let mockResponse: Partial<Response>;

  beforeEach(async () => {
    mockResponse = {
      status: jest.fn().mockReturnThis(),
      send: jest.fn().mockReturnThis(),
      req: { url: '/users' } as any,
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: getRepositoryToken(User),
          useValue: {
            create: jest.fn(),
            save: jest.fn(),
            findOne: jest.fn(),
            findAndCount: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
    repository = module.get(getRepositoryToken(User));
  });

  it('should create user successfully', async () => {
    const dto = { email: 'test@example.com', firstName: 'John', lastName: 'Doe' };
    const mockUser = { id: '123', ...dto, createdAt: new Date() };

    jest.spyOn(repository, 'findOne').mockResolvedValue(null);
    jest.spyOn(repository, 'create').mockReturnValue(mockUser as any);
    jest.spyOn(repository, 'save').mockResolvedValue(mockUser as any);

    await service.create(dto, mockResponse as Response);

    expect(mockResponse.status).toHaveBeenCalledWith(201);
    expect(mockResponse.send).toHaveBeenCalledWith(
      expect.objectContaining({
        status: 'success',
        data: expect.not.objectContaining({ password: expect.anything() }),
      }),
    );
  });
});
```

### E2E Test Example

```typescript
describe('Users E2E', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = module.createNestApplication();
    app.setGlobalPrefix('api/v1');
    await app.init();
  });

  it('/api/v1/users (POST)', () => {
    return request(app.getHttpServer())
      .post('/api/v1/users')
      .send({ email: 'test@example.com', firstName: 'John', lastName: 'Doe', password: 'SecurePass123!' })
      .expect(201)
      .expect((res) => {
        expect(res.body.status).toBe('success');
        expect(res.body.data).toHaveProperty('id');
      });
  });
});
```

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Architecture](Architecture) - System design
- [API Reference](API-Reference) - API endpoints
- [Testing Guide](Testing-Guide) - Testing standards
- [Development Guide](Development-Guide) - Coding standards

---

**Last Updated**: January 28, 2026  
**Backend Stack**: NestJS + PostgreSQL + TypeORM + Redis