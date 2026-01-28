# Architecture

Comprehensive overview of the system architecture, design patterns, and technology stack.

## 📐 System Overview

This template implements a modern fullstack application with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Client (Next.js 16)                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Pages (App Router) + React 19 Components            │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐     │  │
│  │  │   Admin    │  │   Public   │  │  Auth      │     │  │
│  │  │   Pages    │  │   Pages    │  │  Pages     │     │  │
│  │  └────────────┘  └────────────┘  └────────────┘     │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  UI Components (Reusable)                            │  │
│  │  Modal, Alert, Confirm, Toast, Sidebar, Table       │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  API Client (Axios) + Services                       │  │
│  │  Type-safe API calls with interceptors               │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                    REST API (HTTP/HTTPS)
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Server (NestJS)                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Controllers (Routing Layer)                         │  │
│  │  Thin routing, validation, Swagger docs              │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Services (Business Logic Layer)                     │  │
│  │  CRUD operations, validation, caching                │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  TypeORM (Data Access Layer)                         │  │
│  │  Entities, Repositories, Migrations                  │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Common Layer (Shared Code)                          │  │
│  │  Filters, Guards, Interceptors, Utils                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
          ┌─────────▼─────┐  ┌─────▼──────┐
          │  PostgreSQL   │  │   Redis    │
          │   Database    │  │   Cache    │
          └───────────────┘  └────────────┘
```

## 🏗️ Architecture Layers

### 1. Frontend Layer (Next.js)

**Technology Stack:**
- **Framework**: Next.js 16 with App Router
- **UI Library**: React 19
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS v4
- **Theme**: next-themes (dark mode)
- **HTTP Client**: Axios
- **Notifications**: Sonner (toast)

**Responsibilities:**
- User interface rendering
- Client-side routing
- State management
- API consumption
- Form validation
- User interactions

**Key Features:**
- Server-side rendering (SSR)
- Static site generation (SSG)
- Client-side rendering (CSR)
- Incremental static regeneration (ISR)
- Professional UI components library
- Type-safe API client
- Dark mode support

### 2. Backend Layer (NestJS)

**Technology Stack:**
- **Framework**: NestJS
- **Language**: TypeScript (strict mode)
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Caching**: Redis (@nestjs/cache-manager)
- **Validation**: class-validator
- **Documentation**: Swagger/OpenAPI

**Responsibilities:**
- RESTful API endpoints
- Business logic processing
- Data validation
- Authentication & authorization
- Database operations
- Caching strategy
- Error handling

**Key Features:**
- Dependency injection
- Modular architecture
- Standardized API responses
- Comprehensive error handling
- Swagger documentation
- Redis caching
- TypeORM migrations

### 3. Data Layer

**PostgreSQL Database:**
- Primary data storage
- ACID compliance
- Relational data
- TypeORM entities

**Redis Cache:**
- Performance optimization
- Session storage (future)
- Real-time data caching
- TTL-based expiration

## 🎨 Design Patterns

### 1. **Module Pattern** (NestJS)

Each feature is organized as a self-contained module:

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService], // Export for other modules
})
export class UsersModule {}
```

**Benefits:**
- Clear separation of concerns
- Easy to test independently
- Reusable across applications
- Better code organization

### 2. **Repository Pattern** (TypeORM)

Data access through TypeORM repositories:

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>,
  ) {}

  async findOne(id: string): Promise<User> {
    return this.usersRepository.findOne({ where: { id } });
  }
}
```

**Benefits:**
- Abstraction over data access
- Easy to mock for testing
- Database-agnostic code
- Query builder support

### 3. **Service Layer Pattern**

Business logic separated from controllers:

```typescript
// Controller (thin routing layer)
@Controller('users')
export class UsersController {
  constructor(private usersService: UsersService) {}

  @Post()
  create(@Body() dto: CreateUserDto, @Res() res: Response) {
    return this.usersService.create(dto, res);
  }
}

// Service (business logic)
@Injectable()
export class UsersService {
  async create(dto: CreateUserDto, res: Response) {
    // Validation, business rules, database operations
  }
}
```

**Benefits:**
- Testable business logic
- Reusable services
- Clean controllers
- Single responsibility

### 4. **DTO Pattern** (Data Transfer Objects)

Type-safe data transfer with validation:

```typescript
export class CreateUserDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @MinLength(2)
  name: string;
}
```

**Benefits:**
- Automatic validation
- Type safety
- API documentation
- Request sanitization

### 5. **Factory Pattern** (API Client)

Centralized API client with interceptors:

```typescript
class ApiClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: process.env.NEXT_PUBLIC_API_URL,
    });
    this.setupInterceptors();
  }

  async get<T>(url: string, params?: unknown) {
    // Centralized error handling, auth, logging
  }
}
```

**Benefits:**
- Consistent error handling
- Request/response transformation
- Authentication injection
- Retry logic

### 6. **Observer Pattern** (React Hooks)

State management with custom hooks:

```typescript
export function useUsers() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);

  const fetchUsers = useCallback(async () => {
    // API call logic
  }, []);

  return { users, loading, fetchUsers };
}
```

**Benefits:**
- Reusable state logic
- Automatic re-rendering
- Clean components
- Easy testing

## 📊 Data Flow

### Request Flow (Create User Example)

```
1. User fills form in UI (Next.js)
   └─> Form validation (client-side)

2. Submit triggers API call
   └─> usersService.create(data)
   └─> axios.post('/users', data)

3. Request interceptor adds headers
   └─> Authorization, Content-Type

4. Backend receives request
   └─> Global validation pipe validates DTO
   └─> UsersController.create()

5. Controller delegates to service
   └─> UsersService.create(dto, res)

6. Service processes business logic
   ├─> Check if user exists (database query)
   ├─> Hash password (if applicable)
   ├─> Save to database
   └─> Clear cache (invalidation)

7. Service returns standardized response
   └─> ApiResponse.success(res, { data, meta })

8. Response interceptor processes response
   └─> Error handling if needed

9. Frontend receives response
   ├─> Update UI with new data
   ├─> Show success toast
   └─> Navigate to users list
```

### Caching Flow

```
1. GET request for user list
   └─> Check cache first (Redis)

2. If cache HIT
   └─> Return cached data immediately

3. If cache MISS
   ├─> Query database
   ├─> Store result in cache (with TTL)
   └─> Return data

4. On CREATE/UPDATE/DELETE
   └─> Invalidate relevant cache keys
```

## 🔒 Security Architecture

### 1. **Input Validation**

- Client-side validation (UX)
- Server-side validation (security)
- DTO validation with class-validator
- SQL injection prevention (parameterized queries)

### 2. **Authentication** (Future)

```
JWT Token Strategy:
1. User login
2. Generate JWT token
3. Store in httpOnly cookie
4. Include in Authorization header
5. Validate on each request
6. Refresh token rotation
```

### 3. **Authorization** (Future)

```
Role-Based Access Control (RBAC):
- User roles (admin, user, guest)
- Permission guards
- Route protection
- Resource-level permissions
```

### 4. **Data Protection**

- Password hashing (bcrypt)
- Sensitive data exclusion from responses
- HTTPS in production
- CORS configuration
- Rate limiting (future)

## 🧪 Testing Architecture

### Unit Tests

- **Services**: Mock repositories, test business logic
- **Controllers**: Mock services, test routing
- **Components**: Mock API calls, test UI behavior

### E2E Tests

- Real database (test_db)
- Full request/response cycle
- Integration between layers
- User flow testing

### Test Coverage Requirements

- Minimum 80% code coverage
- All public methods tested
- Critical paths covered
- Edge cases tested

## 📦 Deployment Architecture

### Development Environment

```
Local machine:
- PostgreSQL on localhost:5432
- Redis on localhost:6379 (optional)
- Backend on localhost:3001
- Frontend on localhost:3000
```

### Production Environment (Future)

```
Cloud Infrastructure:
- Backend: Docker container
- Frontend: Vercel/Netlify
- Database: Managed PostgreSQL (AWS RDS, DigitalOcean)
- Cache: Managed Redis (AWS ElastiCache, DigitalOcean)
- Load Balancer: Nginx/AWS ALB
- CDN: CloudFlare/AWS CloudFront
```

## 🔄 Scalability Considerations

### Horizontal Scaling

- Stateless backend services
- Load balancer distribution
- Session storage in Redis
- Database connection pooling

### Vertical Scaling

- Database optimization (indexes, queries)
- Caching strategy (Redis)
- Asset optimization (CDN)
- Code splitting (Next.js)

### Performance Optimization

- Database indexing on foreign keys
- Query optimization (N+1 prevention)
- Redis caching (1-minute TTL)
- Frontend code splitting
- Image optimization (Next.js)
- API response pagination

## 📝 Architecture Decisions

### Why Next.js App Router?

- Modern React features (Server Components)
- Built-in routing and middleware
- SEO-friendly SSR/SSG
- Developer experience

### Why NestJS?

- TypeScript-first framework
- Built-in dependency injection
- Modular architecture
- Enterprise-grade patterns

### Why PostgreSQL?

- ACID compliance
- Relational data integrity
- JSON support for flexibility
- Mature ecosystem

### Why TypeORM?

- TypeScript support
- Active Record pattern
- Migration system
- Database-agnostic

### Why Redis?

- Fast in-memory caching
- Pub/sub for real-time (future)
- Session management
- Easy integration

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Backend Documentation](Backend-Documentation) - NestJS details
- [Frontend Documentation](Frontend-Documentation) - Next.js details
- [API Reference](API-Reference) - API endpoints
- [Development Guide](Development-Guide) - Coding standards

---

**Last Updated**: January 28, 2026  
**Architecture Version**: 1.0.0