# Frontend Documentation

Complete guide to the Next.js 16 frontend architecture, components, and implementation patterns.

## 📦 Technology Stack

- **Framework**: Next.js 16 (App Router)
- **UI Library**: React 19
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS v4
- **Theme**: next-themes (dark mode support)
- **HTTP Client**: Axios (custom wrapper)
- **Notifications**: Sonner (toast library)
- **Icons**: Inline SVG components

## 🏗️ Project Structure

```
client/
├── app/                          # Next.js App Router
│   ├── admin/                    # Admin section (protected routes)
│   │   ├── layout.tsx            # Admin layout with Sidebar + Header
│   │   ├── page.tsx              # Admin dashboard
│   │   └── users/                # Users management
│   │       ├── page.tsx          # Users list
│   │       └── [id]/
│   │           └── page.tsx      # User details
│   │
│   ├── (public)/                 # Public section (route group)
│   │   ├── about/
│   │   │   └── page.tsx
│   │   └── contact/
│   │       └── page.tsx
│   │
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Home page
│   └── globals.css               # Global styles + theme variables
│
├── components/                   # React components
│   ├── ui/                       # Generic UI components
│   │   ├── Modal.tsx             # Modal dialog
│   │   ├── Alert.tsx             # Alert dialog
│   │   ├── Confirm.tsx           # Confirmation dialog
│   │   ├── Sidebar.tsx           # Navigation sidebar
│   │   ├── Header.tsx            # Page header
│   │   ├── Table.tsx             # Data table
│   │   ├── ViewDialog.tsx        # View data dialog
│   │   ├── EditDialog.tsx        # Edit form dialog
│   │   ├── ThemeSwitcher.tsx     # Theme toggle
│   │   ├── LoadingSpinner.tsx    # Loading indicator
│   │   ├── ErrorMessage.tsx      # Error display
│   │   ├── Pagination.tsx        # Pagination controls
│   │   └── index.ts              # Barrel export
│   │
│   └── user/                     # Feature-specific components
│       ├── UserCard.tsx
│       ├── UserForm.tsx
│       └── index.ts
│
├── lib/                          # Core library code
│   ├── api/                      # API client and services
│   │   ├── client.ts             # Axios wrapper with interceptors
│   │   ├── users.service.ts      # Users API service
│   │   └── index.ts              # Barrel export
│   │
│   ├── providers/                # React Context providers
│   │   ├── theme-provider.tsx    # Theme provider (next-themes)
│   │   └── index.ts
│   │
│   └── utils/                    # Utility functions
│       ├── api-response.ts       # API response helpers
│       ├── toast.ts              # Toast notification helpers
│       ├── validation.ts         # Form validation
│       └── index.ts              # Barrel export
│
├── hooks/                        # Custom React hooks
│   ├── useUsers.ts               # Users data hook
│   ├── useAuth.ts                # Authentication hook
│   └── index.ts                  # Barrel export
│
├── interfaces/                   # TypeScript interfaces
│   ├── user.interface.ts         # User related interfaces
│   ├── api.interface.ts          # API response interfaces
│   ├── sidebar.interface.ts      # Sidebar config interfaces
│   └── index.ts                  # Barrel export
│
├── types/                        # TypeScript types
│   ├── api.types.ts              # API types
│   └── index.ts                  # Barrel export
│
├── enums/                        # TypeScript enums
│   ├── common.enum.ts            # Common enums
│   └── index.ts                  # Barrel export
│
├── constants/                    # Application constants
│   ├── admin-sidebar.tsx         # Admin sidebar config (JSX)
│   ├── admin-header.tsx          # Admin header config (JSX)
│   └── index.ts                  # Barrel export
│
├── public/                       # Static assets
│   ├── images/
│   ├── icons/
│   └── fonts/
│
└── docs/                         # Frontend documentation
    ├── TOAST_SYSTEM.md
    ├── THEME_SYSTEM.md
    └── COMPONENT_LIBRARY.md
```

## 🎨 Theme System

### Using next-themes

The template uses `next-themes` for professional dark mode support.

**Theme Provider Setup** (`app/layout.tsx`):
```tsx
import { ThemeProvider } from '@/lib/providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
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
  );
}
```

**Theme Switcher Component**:
```tsx
import { ThemeSwitcher } from '@/components/ui';

// Full version with icon and label
<ThemeSwitcher />

// Compact version (icon only)
<CompactThemeSwitcher />
```

**Accessing Current Theme**:
```tsx
'use client';

import { useTheme } from 'next-themes';

export function MyComponent() {
  const { theme, setTheme } = useTheme();

  return (
    <div>
      <p>Current theme: {theme}</p>
      <button onClick={() => setTheme('dark')}>Dark</button>
      <button onClick={() => setTheme('light')}>Light</button>
      <button onClick={() => setTheme('system')}>System</button>
    </div>
  );
}
```

### Theme Colors (CSS Variables)

All theme colors are defined in `app/globals.css`:

```css
:root {
  /* Light mode colors */
  --color-background: #ffffff;
  --color-foreground: #000000;
  --color-primary: #3b82f6;
  --color-secondary: #64748b;
  --color-accent: #8b5cf6;
  --color-muted: #f1f5f9;
  --color-border: #e2e8f0;
  /* ... more colors */
}

.dark {
  /* Dark mode colors */
  --color-background: #0a0a0a;
  --color-foreground: #ffffff;
  --color-primary: #60a5fa;
  --color-secondary: #94a3b8;
  --color-accent: #a78bfa;
  --color-muted: #1e293b;
  --color-border: #334155;
  /* ... more colors */
}
```

**Using Theme Colors in Tailwind**:
```tsx
<div className="bg-background text-foreground">
  <button className="bg-primary text-white hover:bg-primary/90">
    Primary Button
  </button>
  <div className="border border-border bg-muted">
    Muted background with border
  </div>
</div>
```

## 🧩 Component Library

### 1. Toast Notifications (Primary Feedback)

**When to Use**:
- ✅ Success/error messages after operations
- ✅ Form validation feedback
- ✅ API response notifications
- ✅ Quick informational messages
- ✅ Loading states for async operations

**Usage**:
```tsx
import { toast } from '@/lib/utils';

// Success
toast.success('User created successfully!');

// Error
toast.error('Failed to delete user');

// Warning
toast.warning('This action cannot be undone');

// Info
toast.info('New update available');

// Loading with update
const toastId = toast.loading('Creating user...');
// Later:
toast.success('User created!', { id: toastId });

// Promise toast (auto-handles states)
await toast.promise(
  createUser(data),
  {
    loading: 'Creating user...',
    success: 'User created successfully!',
    error: 'Failed to create user'
  }
);
```

**Helper Functions**:
```tsx
import { showApiError, showValidationErrors } from '@/lib/utils';

// Auto-parse and show API errors
try {
  await apiCall();
} catch (error) {
  showApiError(error);
}

// Show validation errors
showValidationErrors({
  email: 'Email is required',
  password: 'Password too short'
});
```

### 2. Modal Dialog

**Purpose**: General purpose dialog for any content.

**Usage**:
```tsx
import { Modal } from '@/components/ui';

function MyComponent() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Open Modal</button>

      <Modal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="My Modal"
        size="md" // sm, md, lg, xl, full
        footer={
          <>
            <button onClick={() => setIsOpen(false)}>Cancel</button>
            <button onClick={handleSave}>Save</button>
          </>
        }
      >
        <p>Modal content here</p>
      </Modal>
    </>
  );
}
```

### 3. Alert Dialog

**Purpose**: Show information that requires user acknowledgment.

**Usage**:
```tsx
import { Alert } from '@/components/ui';

<Alert
  isOpen={alertOpen}
  onClose={() => setAlertOpen(false)}
  title="Success"
  message="Operation completed successfully"
  type="success" // info, success, warning, error
/>
```

**Note**: Prefer toast for most notifications. Use Alert only for critical information.

### 4. Confirm Dialog

**Purpose**: Confirm destructive or important actions.

**Usage**:
```tsx
import { Confirm } from '@/components/ui';

<Confirm
  isOpen={confirmOpen}
  onClose={() => setConfirmOpen(false)}
  title="Delete User"
  message="Are you sure you want to delete this user? This action cannot be undone."
  type="danger" // info, warning, danger
  confirmText="Delete"
  cancelText="Cancel"
  onConfirm={async () => {
    await deleteUser(userId);
    toast.success('User deleted');
  }}
  loading={isDeleting}
/>
```

### 5. Sidebar Component

**Purpose**: Reusable navigation sidebar with multi-level menus.

**Features**:
- Multi-level nested menus
- Active route detection
- Collapsible sections
- Icons and badges support
- Dark mode support
- Mobile responsive

**Configuration** (`constants/admin-sidebar.tsx`):
```tsx
import { SidebarConfig } from '@/interfaces';
import { DashboardIcon, UsersIcon, SettingsIcon } from '@/components/icons';

export const adminSidebarConfig: SidebarConfig = {
  header: {
    title: 'Admin Panel',
    logo: <img src="/logo.svg" alt="Logo" className="w-8 h-8" />,
    href: '/admin',
  },
  items: [
    {
      id: 'dashboard',
      label: 'Dashboard',
      href: '/admin',
      icon: <DashboardIcon />,
    },
    {
      id: 'users',
      label: 'Users',
      href: '/admin/users',
      icon: <UsersIcon />,
      badge: '12', // Optional badge
      children: [
        {
          id: 'all-users',
          label: 'All Users',
          href: '/admin/users',
        },
        {
          id: 'create-user',
          label: 'Create User',
          href: '/admin/users/create',
        },
      ],
    },
    {
      id: 'settings',
      label: 'Settings',
      href: '/admin/settings',
      icon: <SettingsIcon />,
    },
  ],
  footer: {
    content: <p className="text-xs text-gray-500">© 2026 My App</p>,
  },
};
```

**Usage in Layout**:
```tsx
import { Sidebar } from '@/components/ui';
import { adminSidebarConfig } from '@/constants/admin-sidebar';

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen">
      <Sidebar config={adminSidebarConfig} />
      <main className="flex-1 overflow-auto">
        {children}
      </main>
    </div>
  );
}
```

### 6. Header Component

**Usage**:
```tsx
import { Header } from '@/components/ui';
import { adminHeaderConfig } from '@/constants/admin-header';

<Header config={adminHeaderConfig} />
```

### 7. Table Component

**Purpose**: Professional data table with sorting, pagination, selection, and actions.

**Usage**:
```tsx
import { Table } from '@/components/ui';
import { TableConfig } from '@/interfaces';
import { User } from '@/interfaces';

function UsersTable() {
  const [users, setUsers] = useState<User[]>([]);
  const [page, setPage] = useState(1);
  const [sortField, setSortField] = useState<keyof User>('email');
  const [sortOrder, setSortOrder] = useState<'asc' | 'desc'>('asc');

  const tableConfig: TableConfig<User> = {
    columns: [
      {
        id: 'email',
        label: 'Email',
        sortable: true,
        render: (user) => (
          <a href={`mailto:${user.email}`} className="text-primary hover:underline">
            {user.email}
          </a>
        ),
      },
      {
        id: 'firstName',
        label: 'First Name',
        sortable: true,
      },
      {
        id: 'lastName',
        label: 'Last Name',
        sortable: true,
      },
      {
        id: 'isActive',
        label: 'Status',
        render: (user) => (
          <span className={user.isActive ? 'text-green-600' : 'text-red-600'}>
            {user.isActive ? 'Active' : 'Inactive'}
          </span>
        ),
      },
    ],
    data: users,
    loading: isLoading,
    emptyMessage: 'No users found',
    pagination: {
      page,
      limit: 10,
      total: totalUsers,
      totalPages: Math.ceil(totalUsers / 10),
    },
    sorting: {
      field: sortField,
      order: sortOrder,
    },
    selection: {
      enabled: true,
      onSelectionChange: (selected) => setSelectedUsers(selected),
    },
    actions: {
      view: (user) => router.push(`/admin/users/${user.id}`),
      edit: (user) => handleEdit(user),
      delete: async (user) => {
        const confirmed = await confirmDelete();
        if (confirmed) {
          await deleteUser(user.id);
          toast.success('User deleted');
        }
      },
    },
    onSort: (field, order) => {
      setSortField(field);
      setSortOrder(order);
    },
    onPagination: (newPage) => {
      setPage(newPage);
    },
  };

  return <Table config={tableConfig} />;
}
```

### 8. ViewDialog Component

**Purpose**: Display data in a formatted, read-only dialog.

**Usage**:
```tsx
import { ViewDialog } from '@/components/ui';
import { ViewDialogConfig } from '@/interfaces';

const viewConfig: ViewDialogConfig = {
  isOpen: true,
  onClose: () => setIsOpen(false),
  title: 'User Details',
  size: 'lg',
  sections: [
    {
      id: 'basic',
      title: 'Basic Information',
      fields: [
        { id: 'email', label: 'Email', value: user.email, type: 'email' },
        { id: 'name', label: 'Full Name', value: `${user.firstName} ${user.lastName}` },
        { id: 'status', label: 'Status', value: user.isActive ? 'Active' : 'Inactive', type: 'badge' },
      ],
    },
    {
      id: 'dates',
      title: 'Timestamps',
      fields: [
        { id: 'created', label: 'Created', value: user.createdAt, type: 'date' },
        { id: 'updated', label: 'Updated', value: user.updatedAt, type: 'date' },
      ],
    },
  ],
};

<ViewDialog config={viewConfig} />
```

### 9. EditDialog Component

**Purpose**: Form dialog for creating or updating data.

**Usage**:
```tsx
import { EditDialog } from '@/components/ui';
import { EditDialogConfig } from '@/interfaces';

const editConfig: EditDialogConfig = {
  isOpen: true,
  onClose: () => setIsOpen(false),
  title: 'Edit User',
  size: 'lg',
  sections: [
    {
      id: 'basic',
      title: 'Basic Information',
      fields: [
        {
          id: 'email',
          label: 'Email',
          type: 'email',
          placeholder: 'user@example.com',
          validation: {
            required: true,
            pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
          },
          defaultValue: user?.email,
        },
        {
          id: 'firstName',
          label: 'First Name',
          type: 'text',
          validation: {
            required: true,
            minLength: 2,
            maxLength: 50,
          },
          defaultValue: user?.firstName,
        },
        {
          id: 'lastName',
          label: 'Last Name',
          type: 'text',
          validation: {
            required: true,
            minLength: 2,
            maxLength: 50,
          },
          defaultValue: user?.lastName,
        },
        {
          id: 'isActive',
          label: 'Active',
          type: 'checkbox',
          defaultValue: user?.isActive,
        },
      ],
    },
  ],
  onSubmit: async (data) => {
    try {
      const response = await usersService.update(user.id, data);
      if (isSuccessResponse(response)) {
        toast.success('User updated successfully!');
        setIsOpen(false);
      } else {
        toast.error(response.message);
      }
    } catch (error) {
      showApiError(error);
    }
  },
  submitText: 'Save Changes',
  cancelText: 'Cancel',
};

<EditDialog config={editConfig} />
```

## 🔌 API Client

### API Client Setup

**Client Configuration** (`lib/api/client.ts`):
```typescript
import axios, { AxiosInstance, AxiosResponse, AxiosError } from 'axios';
import { ApiSuccessResponse, ApiErrorResponse } from '@/types';
import { toast } from '@/lib/utils';

class ApiClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: process.env.NEXT_PUBLIC_API_URL,
      timeout: 30000,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    this.setupInterceptors();
  }

  private setupInterceptors() {
    // Request interceptor
    this.client.interceptors.request.use(
      (config) => {
        // Add auth token if available
        const token = localStorage.getItem('token');
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => Promise.reject(error)
    );

    // Response interceptor
    this.client.interceptors.response.use(
      (response) => response,
      (error: AxiosError<ApiErrorResponse>) => {
        if (error.response?.status === 401) {
          // Handle unauthorized
          localStorage.removeItem('token');
          window.location.href = '/login';
        }
        return Promise.reject(error);
      }
    );
  }

  async get<T>(url: string, params?: unknown): Promise<ApiSuccessResponse<T> | ApiErrorResponse> {
    try {
      const response: AxiosResponse<ApiSuccessResponse<T>> = await this.client.get(url, { params });
      return response.data;
    } catch (error) {
      return this.handleError(error as AxiosError<ApiErrorResponse>);
    }
  }

  async post<T>(url: string, data?: unknown): Promise<ApiSuccessResponse<T> | ApiErrorResponse> {
    try {
      const response: AxiosResponse<ApiSuccessResponse<T>> = await this.client.post(url, data);
      return response.data;
    } catch (error) {
      return this.handleError(error as AxiosError<ApiErrorResponse>);
    }
  }

  private handleError(error: AxiosError<ApiErrorResponse>): ApiErrorResponse {
    if (error.response?.data) {
      return error.response.data;
    }
    return {
      status: 'error',
      statusCode: 500,
      message: 'An unexpected error occurred',
      timestamp: new Date().toISOString(),
      path: error.config?.url || '',
    };
  }
}

export const apiClient = new ApiClient();
```

### Service Layer

**Users Service** (`lib/api/users.service.ts`):
```typescript
import { apiClient } from './client';
import { User, CreateUserDto, UpdateUserDto } from '@/interfaces';
import { ApiSuccessResponse, ApiErrorResponse } from '@/types';

export class UsersService {
  private readonly baseUrl = '/users';

  async getAll(
    page: number = 1,
    limit: number = 10
  ): Promise<ApiSuccessResponse<User[]> | ApiErrorResponse> {
    return apiClient.get<User[]>(this.baseUrl, { page, limit });
  }

  async getById(id: string): Promise<ApiSuccessResponse<User> | ApiErrorResponse> {
    return apiClient.get<User>(`${this.baseUrl}/${id}`);
  }

  async create(data: CreateUserDto): Promise<ApiSuccessResponse<User> | ApiErrorResponse> {
    return apiClient.post<User>(this.baseUrl, data);
  }

  async update(
    id: string,
    data: UpdateUserDto
  ): Promise<ApiSuccessResponse<User> | ApiErrorResponse> {
    return apiClient.patch<User>(`${this.baseUrl}/${id}`, data);
  }

  async delete(id: string): Promise<ApiSuccessResponse<void> | ApiErrorResponse> {
    return apiClient.delete<void>(`${this.baseUrl}/${id}`);
  }
}

export const usersService = new UsersService();
```

### Type Guards

**API Response Type Guards** (`lib/utils/api-response.ts`):
```typescript
import { ApiSuccessResponse, ApiErrorResponse } from '@/types';

export function isSuccessResponse<T>(
  response: ApiSuccessResponse<T> | ApiErrorResponse
): response is ApiSuccessResponse<T> {
  return response.status === 'success';
}

export function isErrorResponse(
  response: ApiSuccessResponse<unknown> | ApiErrorResponse
): response is ApiErrorResponse {
  return response.status === 'error';
}
```

**Usage**:
```typescript
const response = await usersService.getAll(1, 10);

if (isSuccessResponse<User[]>(response)) {
  // TypeScript knows response.data is User[]
  setUsers(response.data);
  if (response.meta) {
    setTotalPages(response.meta.total_pages);
  }
} else {
  // TypeScript knows response is ApiErrorResponse
  toast.error(response.message);
}
```

## 🪝 Custom Hooks

### useUsers Hook

```typescript
import { useState, useCallback } from 'react';
import { User } from '@/interfaces';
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
  updateUser: (id: string, data: UpdateUserDto) => Promise<boolean>;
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

  const updateUser = useCallback(async (id: string, data: UpdateUserDto): Promise<boolean> => {
    const response = await usersService.update(id, data);

    if (isSuccessResponse<User>(response)) {
      toast.success('User updated successfully!');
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
    updateUser,
    deleteUser,
  };
}
```

### Usage in Component

```tsx
'use client';

import { useEffect, useState } from 'react';
import { useUsers } from '@/hooks';
import { Table, LoadingSpinner, ErrorMessage } from '@/components/ui';

export default function UsersPage() {
  const { users, isLoading, error, totalPages, fetchUsers, deleteUser } = useUsers();
  const [page, setPage] = useState(1);

  useEffect(() => {
    fetchUsers(page, 10);
  }, [page, fetchUsers]);

  if (error) return <ErrorMessage message={error} />;
  if (isLoading) return <LoadingSpinner />;

  return (
    <div>
      <h1>Users</h1>
      <Table
        config={{
          columns: [
            { id: 'email', label: 'Email', sortable: true },
            { id: 'firstName', label: 'First Name', sortable: true },
          ],
          data: users,
          pagination: { page, limit: 10, total: users.length, totalPages },
          onPagination: setPage,
          actions: {
            delete: deleteUser,
          },
        }}
      />
    </div>
  );
}
```

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Architecture](Architecture) - System design
- [Backend Documentation](Backend-Documentation) - NestJS backend
- [API Reference](API-Reference) - API endpoints
- [Development Guide](Development-Guide) - Coding standards

---

**Last Updated**: January 28, 2026  
**Frontend Stack**: Next.js 16 + React 19 + TypeScript + Tailwind CSS v4