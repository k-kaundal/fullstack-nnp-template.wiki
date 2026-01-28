Guidelines for contributing to the Fullstack NestJS + Next.js + PostgreSQL Template.

## 🎯 How to Contribute

We welcome contributions from the community! Whether it's:
- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🧪 Test coverage improvements
- 🎨 UI/UX enhancements
- ⚡ Performance optimizations

## 📋 Before You Start

### Required Reading

Please read and understand:
1. [Getting Started](Getting-Started) - Setup instructions
2. [Architecture](Architecture) - System design
3. [Development Guide](Development-Guide) - Coding standards
4. [Testing Guide](Testing-Guide) - Testing requirements

### Development Environment

Ensure you have:
- Node.js 18+
- PostgreSQL 14+
- Yarn package manager
- Git
- Code editor (VS Code recommended)

## 🔄 Contribution Workflow

### 1. Fork & Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/fullstack-nnp-template.git
cd fullstack-nnp-template

# Add upstream remote
git remote add upstream https://github.com/k-kaundal/fullstack-nnp-template.git
```

### 2. Create Feature Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feat/your-feature-name
# Or for bug fix:
git checkout -b fix/bug-description
```

**Branch Naming Convention:**
- `feat/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test improvements
- `chore/` - Maintenance tasks

### 3. Make Changes

Follow all coding standards from [Development Guide](Development-Guide).

**MANDATORY Checklist for EVERY Change:**

- [ ] **Code follows TypeScript strict mode**
- [ ] **NO `any` types used anywhere**
- [ ] **NO console.log statements**
- [ ] **NO native alert/confirm/prompt dialogs**
- [ ] **All interfaces in `interfaces/` folder**
- [ ] **All types in `types/` folder**
- [ ] **All enums in `enums/` folder**
- [ ] **Every controller has `.controller.spec.ts`**
- [ ] **Every service has `.service.spec.ts`**
- [ ] **All tests pass (`yarn test`)**
- [ ] **ESLint passes with 0 errors (`yarn lint`)**
- [ ] **Test coverage >80% (`yarn test:cov`)**
- [ ] **JSDoc comments on all public code**
- [ ] **Swagger docs updated (if API changed)**
- [ ] **Response meta fields use snake_case**
- [ ] **Barrel exports updated**
- [ ] **README.md updated (if needed)**

### 4. Write Tests

**CRITICAL: Tests are MANDATORY**

```bash
# Run tests frequently while developing
cd server
yarn test:watch

# Check coverage
yarn test:cov

# Run E2E tests
yarn test:e2e
```

**Test Requirements:**
- Every new controller method → test case
- Every new service method → test case
- Every bug fix → regression test
- Every new feature → integration test
- Coverage must not decrease

### 5. Commit Changes

Use [Conventional Commits](https://www.conventionalcommits.org/):

```bash
# Format: <type>(<scope>): <description>

git add .
git commit -m "feat(users): add email verification endpoint"
git commit -m "fix(auth): resolve token expiration bug"
git commit -m "docs(api): update API reference"
git commit -m "test(users): add tests for user service"
git commit -m "refactor(cache): simplify cache invalidation"
```

**Commit Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation only
- `style:` - Code style (formatting, missing semicolons)
- `refactor:` - Code change without fixing bug or adding feature
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks (dependencies, config)
- `perf:` - Performance improvements

**Commit Message Best Practices:**
- Use present tense: "add feature" not "added feature"
- Use imperative mood: "move cursor" not "moves cursor"
- Keep first line under 72 characters
- Reference issue number if applicable: `fix(auth): resolve #123`
- Add breaking change note if needed: `feat!: drop Node 16 support`

### 6. Push to Your Fork

```bash
git push origin feat/your-feature-name
```

### 7. Create Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select base: `main` ← compare: `your-branch`
4. Fill out PR template (see below)

## 📝 Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] 🐛 Bug fix (non-breaking change fixing an issue)
- [ ] ✨ New feature (non-breaking change adding functionality)
- [ ] 💥 Breaking change (fix or feature causing existing functionality to break)
- [ ] 📝 Documentation update
- [ ] 🧪 Test improvement
- [ ] ♻️ Code refactoring

## Related Issues
Closes #(issue number)
Fixes #(issue number)

## Changes Made
- List key changes
- Include file modifications
- Explain architectural decisions

## Testing
- [ ] Unit tests added/updated
- [ ] E2E tests added/updated
- [ ] All tests pass (`yarn test`)
- [ ] Coverage >80% (`yarn test:cov`)
- [ ] Manual testing completed

## Code Quality
- [ ] ESLint passes with 0 errors (`yarn lint`)
- [ ] No unused variables or imports
- [ ] No console.log statements
- [ ] No `any` types
- [ ] JSDoc comments added
- [ ] Code follows style guide

## Documentation
- [ ] API documentation updated (Swagger)
- [ ] README.md updated (if needed)
- [ ] Wiki updated (if needed)
- [ ] Inline comments added for complex logic

## Screenshots (if applicable)
Before / After screenshots or GIFs

## Checklist
- [ ] Code follows project coding standards
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests added for new features
- [ ] All tests pass locally
- [ ] Dependent changes merged
```

## 🔍 Code Review Process

### What Reviewers Look For

**Code Quality:**
- ✅ Follows coding standards
- ✅ No code smells or anti-patterns
- ✅ Proper error handling
- ✅ Security best practices
- ✅ Performance considerations
- ✅ Maintainable and readable

**Testing:**
- ✅ Comprehensive test coverage
- ✅ Tests are meaningful
- ✅ Edge cases covered
- ✅ No flaky tests
- ✅ Tests run quickly

**Documentation:**
- ✅ JSDoc comments present
- ✅ Complex logic explained
- ✅ API docs updated
- ✅ README updated if needed

**Architecture:**
- ✅ Follows project structure
- ✅ Proper separation of concerns
- ✅ Interfaces in correct folders
- ✅ No circular dependencies
- ✅ Scalable solution

### Addressing Review Comments

```bash
# Make requested changes
git add .
git commit -m "refactor: address review comments"
git push origin feat/your-feature-name
```

**Best Practices:**
- Respond to all comments
- Ask questions if unclear
- Be open to feedback
- Update PR description if scope changes
- Mark conversations as resolved after addressing

## 🚫 Common Mistakes to Avoid

### Critical Violations (PR will be rejected)

1. **Using `any` Type**
   ```typescript
   // ❌ NEVER
   function process(data: any) { ... }
   
   // ✅ ALWAYS
   function process(data: User | Post) { ... }
   function process<T>(data: T) { ... }
   ```

2. **Console Statements**
   ```typescript
   // ❌ NEVER
   console.log('Debug:', user);
   
   // ✅ Backend: Use Logger
   this.logger.log('Processing user');
   
   // ✅ Frontend: Use toast
   toast.info('Processing...');
   ```

3. **Missing Tests**
   ```bash
   # ❌ NEVER commit without tests
   git add src/users/users.service.ts
   git commit -m "feat: add user service"
   
   # ✅ ALWAYS include tests
   git add src/users/users.service.ts src/users/users.service.spec.ts
   git commit -m "feat: add user service with tests"
   ```

4. **Inline Interface Definitions**
   ```typescript
   // ❌ NEVER
   // UserCard.tsx
   interface UserCardProps { user: { id: string; email: string } }
   
   // ✅ ALWAYS
   // interfaces/user.interface.ts
   export interface User { id: string; email: string; }
   export interface UserCardProps { user: User; }
   ```

5. **Native Dialogs**
   ```typescript
   // ❌ NEVER
   alert('User created!');
   if (confirm('Delete?')) { ... }
   
   // ✅ ALWAYS
   toast.success('User created!');
   <Confirm onConfirm={handleDelete} />
   ```

### Style Issues

1. **ESLint Errors**
   - Always run `yarn lint` before committing
   - Fix all errors, don't disable rules
   - Use `yarn lint --fix` for auto-fixes

2. **Unused Imports**
   ```typescript
   // ❌ BAD
   import { User, Post, Comment } from '@/interfaces';
   // Only using User
   
   // ✅ GOOD
   import { User } from '@/interfaces';
   ```

3. **Missing JSDoc**
   ```typescript
   // ❌ BAD
   export class UsersService {
     async create(dto: CreateUserDto) { ... }
   }
   
   // ✅ GOOD
   /**
    * Service for managing user operations
    */
   export class UsersService {
     /**
      * Creates a new user
      * @param dto - User data
      * @returns Promise<Response>
      */
     async create(dto: CreateUserDto): Promise<Response> { ... }
   }
   ```

## 📊 Testing Standards

### Unit Test Coverage

**Required Coverage:**
- Overall: 80%+
- Controllers: 90%+
- Services: 85%+
- Utils: 90%+

```bash
# Check coverage
cd server
yarn test:cov

# View HTML report
open coverage/lcov-report/index.html
```

### Writing Good Tests

```typescript
// ✅ GOOD - Descriptive, tests one thing
it('should return 409 if email already exists', async () => {
  jest.spyOn(repository, 'findOne').mockResolvedValue(existingUser);
  
  await service.create(createDto, res);
  
  expect(res.status).toHaveBeenCalledWith(HttpStatus.CONFLICT);
});

// ❌ BAD - Vague, tests multiple things
it('should work', async () => {
  // Tests everything at once
});
```

### Test Organization

```typescript
describe('UsersService', () => {
  describe('create', () => {
    it('should create user successfully', () => { ... });
    it('should return 409 if email exists', () => { ... });
    it('should handle database errors', () => { ... });
  });
  
  describe('findAll', () => {
    it('should return paginated users', () => { ... });
    it('should calculate pagination correctly', () => { ... });
  });
});
```

## 📚 Documentation Standards

### When to Update Documentation

**Always update when:**
- Adding new API endpoints → Update Swagger + API Reference wiki
- Changing response format → Update API Reference wiki
- Adding new features → Update feature documentation
- Changing architecture → Update Architecture wiki
- Adding new components → Update Component Library docs
- Changing configuration → Update Getting Started wiki

### Documentation Locations

```
server/
  src/
    <feature>/
      FEATURE.md              # Feature-specific docs
  docs/
    BACKEND_GUIDE.md          # Global backend docs

client/
  docs/
    TOAST_SYSTEM.md           # Feature docs
    THEME_SYSTEM.md
    COMPONENT_LIBRARY.md

README.md                     # Project overview
wiki/                         # GitHub Wiki pages
  Home.md
  Getting-Started.md
  API-Reference.md
```

## 🎯 Feature Request Guidelines

### Before Requesting a Feature

1. **Search existing issues** - May already exist
2. **Check roadmap** - May be planned
3. **Consider scope** - Should fit project goals
4. **Prepare details** - Clear use case and benefits

### Feature Request Template

```markdown
## Feature Description
Clear description of the feature

## Use Case
Who needs this and why?

## Proposed Solution
How should this work?

## Alternatives Considered
What other solutions did you consider?

## Additional Context
Screenshots, diagrams, examples

## Implementation Complexity
Estimated difficulty (Low/Medium/High)
```

## 🐛 Bug Report Guidelines

### Bug Report Template

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
What should happen?

## Actual Behavior
What actually happens?

## Environment
- OS: [e.g., macOS 13.0]
- Node: [e.g., 18.17.0]
- Browser: [e.g., Chrome 120]
- Version: [e.g., 1.0.0]

## Screenshots
If applicable

## Additional Context
Logs, error messages, etc.
```

## 🏆 Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in commit history
- Acknowledged in documentation

## 📞 Getting Help

### Communication Channels

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: Questions, ideas, help
- **Pull Requests**: Code review, feedback

### Response Times

- Issues: 1-3 business days
- Pull Requests: 2-5 business days
- Security Issues: 24 hours

## 🔒 Security

### Reporting Security Issues

**DO NOT** open public issues for security vulnerabilities.

Instead:
1. Email: security@example.com
2. Include:
   - Description of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)
3. Allow 90 days for fix before public disclosure

### Security Best Practices

When contributing:
- Never commit secrets or credentials
- Validate all user inputs
- Use parameterized queries
- Sanitize data before rendering
- Follow OWASP guidelines
- Update dependencies regularly

## ✅ Pre-Merge Checklist

Before requesting merge, verify:

**Code:**
- [ ] All tests pass locally
- [ ] ESLint has 0 errors
- [ ] No console.log statements
- [ ] No `any` types
- [ ] No unused imports/variables
- [ ] JSDoc comments added
- [ ] Code follows style guide

**Tests:**
- [ ] Unit tests added
- [ ] E2E tests added (if applicable)
- [ ] Coverage >80%
- [ ] Tests are meaningful
- [ ] Edge cases covered

**Documentation:**
- [ ] API docs updated (Swagger)
- [ ] README updated (if needed)
- [ ] Wiki updated (if needed)
- [ ] Inline comments added
- [ ] CHANGELOG updated

**Review:**
- [ ] Self-review completed
- [ ] No breaking changes (or documented)
- [ ] Branch is up to date with main
- [ ] Commit messages follow convention
- [ ] PR description is complete

## 🎓 Learning Resources

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)

### NestJS
- [NestJS Documentation](https://docs.nestjs.com/)
- [NestJS Fundamentals Course](https://courses.nestjs.com/)

### Next.js
- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Learn](https://nextjs.org/learn)

### Testing
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Testing Library](https://testing-library.com/docs/)

### PostgreSQL
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [TypeORM Documentation](https://typeorm.io/)

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup instructions
- [Development Guide](Development-Guide) - Coding standards
- [Testing Guide](Testing-Guide) - Testing requirements
- [API Reference](API-Reference) - API documentation

---

**Thank you for contributing to the Fullstack NestJS + Next.js + PostgreSQL Template!**

Your contributions help make this template better for everyone. We appreciate your time and effort! 🙏

**Last Updated**: January 28, 2026  
**Template Version**: 1.0.0