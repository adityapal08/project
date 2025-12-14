# Authentication Module Usage Guide

This guide explains how to use the authentication module in your MediSync backend.

## Environment Variables

Add the following variables to your `.env` file:

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/medisync

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# Application
PORT=5050
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000
```

## API Endpoints

### 1. Signup

**POST** `/auth/signup`

Create a new user account.

**Request Body:**

```json
{
  "email": "patient@example.com",
  "password": "SecurePass123",
  "firstName": "John",
  "lastName": "Doe",
  "role": "PATIENT"
}
```

**Response:**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "patient@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "PATIENT"
  }
}
```

### 2. Login

**POST** `/auth/login`

Authenticate and receive tokens.

**Request Body:**

```json
{
  "email": "patient@example.com",
  "password": "SecurePass123"
}
```

**Response:** Same as signup response.

### 3. Refresh Token

**POST** `/auth/refresh`

Get a new access token using a refresh token.

**Request Body:**

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:** Same as signup response with new tokens.

### 4. Logout

**POST** `/auth/logout`

Invalidate the refresh token (requires authentication).

**Headers:**

```
Authorization: Bearer <accessToken>
```

**Response:**

```json
{
  "message": "Logged out successfully"
}
```

### 5. Get Current User

**GET** `/auth/me`

Get the current authenticated user's profile (requires authentication).

**Headers:**

```
Authorization: Bearer <accessToken>
```

**Response:**

```json
{
  "id": "uuid",
  "email": "patient@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "PATIENT",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

## Using RBAC (Role-Based Access Control)

### Protecting Routes with Roles

Use the `@Roles()` decorator along with `@UseGuards(RolesGuard)` to restrict access to specific roles:

```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { Roles } from './auth/decorators/roles.decorator';
import { RolesGuard } from './auth/guards/roles.guard';
import { UserRole } from './auth/entities/user.entity';

@Controller('doctors')
@UseGuards(RolesGuard)
export class DoctorsController {
  @Get()
  @Roles(UserRole.DOCTOR)
  getDoctorsOnly() {
    return { message: 'This is only accessible by doctors' };
  }

  @Get('patients')
  @Roles(UserRole.DOCTOR, UserRole.PATIENT)
  getForDoctorsAndPatients() {
    return { message: 'Accessible by both doctors and patients' };
  }
}
```

### Making Routes Public

Use the `@Public()` decorator to make routes accessible without authentication:

```typescript
import { Controller, Get } from '@nestjs/common';
import { Public } from './auth/decorators/public.decorator';

@Controller('public')
export class PublicController {
  @Public()
  @Get()
  getPublicData() {
    return { message: 'This is public' };
  }
}
```

### Getting Current User

Use the `@CurrentUser()` decorator to get the authenticated user:

```typescript
import { Controller, Get } from '@nestjs/common';
import { CurrentUser } from './auth/decorators/current-user.decorator';
import { User } from './auth/entities/user.entity';

@Controller('profile')
export class ProfileController {
  @Get()
  getProfile(@CurrentUser() user: User) {
    return {
      id: user.id,
      email: user.email,
      role: user.role,
    };
  }
}
```

## User Roles

- `PATIENT`: Regular patient users
- `DOCTOR`: Healthcare provider users

## Password Requirements

- Minimum 8 characters
- Maximum 100 characters
- Must contain at least one uppercase letter
- Must contain at least one lowercase letter
- Must contain at least one number

## Security Features

1. **Password Hashing**: Passwords are hashed using bcrypt with 12 salt rounds
2. **JWT Tokens**: Access tokens (15min) and refresh tokens (7 days)
3. **Token Validation**: Refresh tokens are validated and stored securely
4. **Role-Based Access**: Guards ensure only authorized roles can access protected routes
5. **Global Authentication**: All routes are protected by default unless marked as `@Public()`

## Example: Complete Protected Controller

```typescript
import { Controller, Get, Post, UseGuards } from '@nestjs/common';
import { Roles } from '../auth/decorators/roles.decorator';
import { RolesGuard } from '../auth/guards/roles.guard';
import { CurrentUser } from '../auth/decorators/current-user.decorator';
import { User, UserRole } from '../auth/entities/user.entity';

@Controller('appointments')
@UseGuards(RolesGuard)
export class AppointmentsController {
  @Get()
  @Roles(UserRole.DOCTOR, UserRole.PATIENT)
  getAppointments(@CurrentUser() user: User) {
    // Both doctors and patients can access
    return { appointments: [], userId: user.id };
  }

  @Post()
  @Roles(UserRole.DOCTOR)
  createAppointment(@CurrentUser() user: User) {
    // Only doctors can create appointments
    return { message: 'Appointment created', doctorId: user.id };
  }
}
```
