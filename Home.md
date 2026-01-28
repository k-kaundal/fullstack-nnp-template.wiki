# Fullstack NestJS + Next.js + PostgreSQL Template

Welcome to the comprehensive documentation for the fullstack template project.

## 📚 Quick Navigation

- [Getting Started](Getting-Started)
- [Architecture Overview](Architecture)
- [Backend Documentation](Backend-Documentation)
- [Frontend Documentation](Frontend-Documentation)
- [API Reference](API-Reference)
- [Development Guide](Development-Guide)
- [Testing Guide](Testing-Guide)
- [Deployment Guide](Deployment-Guide)
- [Contributing](Contributing)
- [Troubleshooting](Troubleshooting)

## 🚀 Technology Stack

### Backend
- **Framework**: NestJS (Node.js)
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Caching**: Redis (via @nestjs/cache-manager)
- **Validation**: class-validator
- **API Documentation**: Swagger/OpenAPI

### Frontend
- **Framework**: Next.js 16
- **UI Library**: React 19
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Theme**: next-themes (Dark mode)
- **HTTP Client**: Axios
- **Notifications**: Sonner (toast)

### Development Tools
- **Language**: TypeScript
- **Testing**: Jest + Supertest
- **Linting**: ESLint
- **Formatting**: Prettier
- **Git Hooks**: Husky (optional)

## 🎯 Key Features

- ✅ **Production-ready** fullstack template
- ✅ **Type-safe** API with TypeScript throughout
- ✅ **Comprehensive testing** (unit + E2E)
- ✅ **Professional UI components** (Modal, Alert, Confirm, Toast, Sidebar, Table)
- ✅ **Dark mode** support with next-themes
- ✅ **RESTful API** with standardized responses
- ✅ **Caching** with Redis
- ✅ **Authentication ready** structure
- ✅ **Swagger documentation** for all APIs
- ✅ **ESLint + TypeScript strict** mode
- ✅ **Zero tolerance** for code quality issues

## 📖 Documentation Structure

Our documentation is organized across multiple locations:

### 1. **GitHub Wiki** (You are here)
Comprehensive guides, tutorials, and reference documentation

### 2. **In-Code Documentation**
- JSDoc comments on all classes and methods
- Inline comments explaining complex logic

### 3. **Feature Documentation**
- Located in respective feature folders (e.g., `server/src/cache/CACHE.md`)

### 4. **API Documentation**
- Auto-generated Swagger UI at `/api/docs` when server is running
- Interactive API testing

## 🏃 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/k-kaundal/fullstack-nnp-template.git
   cd fullstack-nnp-template
   ```

2. **Install dependencies**
   ```bash
   # Backend
   cd server
   yarn install

   # Frontend
   cd ../client
   yarn install
   ```

3. **Setup environment variables**
   ```bash
   # Copy example files
   cp server/.env.example server/.env
   cp client/.env.local.example client/.env.local
   ```

4. **Start development servers**
   ```bash
   # Terminal 1 - Backend
   cd server
   yarn start:dev

   # Terminal 2 - Frontend
   cd client
   yarn dev
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:3001
   - Swagger Docs: http://localhost:3001/api/docs

For detailed setup instructions, see [Getting Started](Getting-Started).

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](Contributing) before submitting pull requests.

## 📝 Code Quality Standards

This project enforces strict code quality:

- ✅ **NO `any` types** - Use proper TypeScript types
- ✅ **NO console statements** - Use proper logging/toast
- ✅ **NO unused variables/imports** - ESLint will error
- ✅ **Test coverage >80%** - Required for all new code
- ✅ **All tests must pass** - Before committing
- ✅ **ESLint must pass** - Zero errors allowed

See [Development Guide](Development-Guide) for complete standards.

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/k-kaundal/fullstack-nnp-template/issues)
- **Discussions**: [GitHub Discussions](https://github.com/k-kaundal/fullstack-nnp-template/discussions)
- **Email**: support@example.com

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Last Updated**: January 28, 2026  
**Version**: 1.0.0
