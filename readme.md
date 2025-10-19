# Feathers Chat

> A real-time chat application foundation built with Feathers.js v5, TypeScript, and PostgreSQL

## About

This project uses [Feathers.js v5](http://feathersjs.com) - an open source framework for building APIs and real-time applications. It provides a solid foundation for a chat application with user authentication, real-time communication, and a scalable architecture.

## 🚀 Features

### ✅ Implemented
- **User Authentication** - JWT and Local strategies
- **User Management** - Complete CRUD operations
- **Real-time Communication** - WebSocket support via Socket.io
- **Database Integration** - PostgreSQL with Knex.js ORM
- **Type Safety** - Full TypeScript implementation
- **API Validation** - JSON schema validation
- **Security** - Password hashing, CORS, error handling
- **Testing** - Mocha test suite

### 🔄 Architecture
- **Framework**: Feathers.js v5 with Express
- **Database**: PostgreSQL with Knex.js
- **Real-time**: Socket.io WebSockets
- **Authentication**: JWT + Local strategies
- **Language**: TypeScript
- **Package Manager**: pnpm

## 📋 Prerequisites

- **Node.js** >= 22.15.0
- **PostgreSQL** database
- **pnpm** (recommended) or npm

## 🛠️ Getting Started

### 1. Installation

```bash
# Clone the repository
git clone <repository-url>
cd feathers-chat

# Install dependencies
pnpm install
# or
npm install
```

### 2. Database Setup

1. **Create PostgreSQL database**:
   ```sql
   CREATE DATABASE coblack_dev;
   ```

2. **Update database configuration** in `config/default.json`:
   ```json
   {
     "postgresql": {
       "client": "pg",
       "connection": "postgresql://username:password@localhost:5432/coblack_dev"
     }
   }
   ```

3. **Run database migrations**:
   ```bash
   pnpm run migrate
   ```

### 3. Start the Application

#### Development Mode
```bash
pnpm run dev
```

#### Production Mode
```bash
pnpm run compile
pnpm start
```

The server will start on `http://localhost:3030`

## 📚 API Documentation

### Base URL
```
http://localhost:3030
```

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/users` | Register new user | ❌ |
| POST | `/authentication` | Login user | ❌ |
| GET | `/authentication` | Verify token | ✅ |

### User Management Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/users` | Get all users (own data only) | ✅ |
| GET | `/users/:id` | Get user by ID (own data only) | ✅ |
| PATCH | `/users/:id` | Update user | ✅ |
| DELETE | `/users/:id` | Delete user | ✅ |

### Request/Response Examples

#### Register User
```bash
POST /users
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Login
```bash
POST /authentication
Content-Type: application/json

{
  "strategy": "local",
  "email": "user@example.com",
  "password": "password123"
}
```

#### Authenticated Request
```bash
GET /users
Authorization: Bearer <jwt-token>
```

## 🧪 Testing with Postman

### Import Collection

1. **Download** the `postman.json` file from the project root
2. **Open Postman** and click "Import"
3. **Select** the `postman.json` file
4. **Import** the "Feathers Chat API" collection

### Using the Collection

#### 1. Environment Setup
- The collection uses `{{baseUrl}}` variable set to `http://localhost:3030`
- Authentication token is automatically managed via `{{authToken}}` variable

#### 2. Authentication Flow
1. **Register User** - Create a new account (optional if user exists)
2. **Login** - Authenticate and receive JWT token
   - Token is automatically saved to collection variables
   - Subsequent requests will include the token automatically

#### 3. Testing User Operations
- **Get All Users** - Retrieve user data (requires auth)
- **Get User by ID** - Get specific user (requires auth)
- **Update User** - Modify user information (requires auth)
- **Change Password** - Update password (requires auth)
- **Delete User** - Remove user account (requires auth)

#### 4. Collection Features
- **Auto-authentication** - Login request automatically saves JWT token
- **Bearer token** - Authenticated requests automatically include Authorization header
- **Example responses** - Each request includes sample response data
- **Error handling** - Proper HTTP status codes and error messages

### Manual Testing

#### Quick Test Script
```bash
# 1. Register a user
curl -X POST http://localhost:3030/users \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# 2. Login
curl -X POST http://localhost:3030/authentication \
  -H "Content-Type: application/json" \
  -d '{"strategy":"local","email":"test@example.com","password":"password123"}'

# 3. Use the returned token for authenticated requests
curl -X GET http://localhost:3030/users \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE"
```

## 🧪 Testing

Run the test suite:
```bash
pnpm test
```

This will:
1. Run database migrations
2. Execute all tests in the `test/` directory
3. Clean up test data

## 🔧 Development

### Available Scripts

| Script | Description |
|--------|-------------|
| `pnpm run dev` | Start development server with hot reload |
| `pnpm run compile` | Compile TypeScript to JavaScript |
| `pnpm start` | Start production server |
| `pnpm test` | Run test suite |
| `pnpm run migrate` | Run database migrations |
| `pnpm run migrate:make` | Create new migration file |
| `pnpm run prettier` | Format code with Prettier |

### Project Structure

```
feathers-chat/
├── src/                    # TypeScript source code
│   ├── app.ts             # Main application setup
│   ├── authentication.ts  # Auth configuration
│   ├── channels.ts        # Real-time channels
│   ├── services/          # API services
│   │   └── users/         # User service
│   └── ...
├── lib/                   # Compiled JavaScript
├── test/                  # Test files
├── migrations/            # Database migrations
├── config/                # Configuration files
├── public/                # Static files
└── postman.json          # Postman collection
```

### Adding New Services

Use the Feathers CLI to generate new services:
```bash
npx feathers generate service
```

## 🔒 Security Features

- **Password Hashing** - Automatic bcrypt hashing
- **JWT Tokens** - Stateless authentication
- **CORS Protection** - Configurable cross-origin policies
- **Input Validation** - JSON schema validation
- **User Isolation** - Users can only access their own data
- **Error Handling** - Secure error responses

## 🌐 Real-time Features

- **WebSocket Support** - Socket.io integration
- **Channel Management** - Anonymous and authenticated channels
- **Event Broadcasting** - Real-time updates to connected clients
- **Connection Handling** - Automatic channel assignment on login

## 📖 Additional Resources

- [Feathers.js Documentation](https://docs.feathersjs.com)
- [Feathers.js Guides](https://dove.feathersjs.com/guides/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Socket.io Documentation](https://socket.io/docs/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request

## 📄 License

This project is licensed under the MIT License.
