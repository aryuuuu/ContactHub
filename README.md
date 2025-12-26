# REST API - Node.js & Express.js Project

A RESTful API built with Node.js, Express.js, and PostgreSQL for managing user contact information.

## 🚀 Features

- RESTful API endpoints
- PostgreSQL database integration
- CORS enabled for cross-origin requests
- Error handling and validation
- Async/await for database operations
- **React.js Frontend UI** - Simple, interactive user interface

## 📋 Prerequisites

Before running this project, make sure you have:

- **Node.js** (v14 or higher)
- **PostgreSQL** (v12 or higher)
- **npm** (Node Package Manager)

## 🛠️ Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd rest-api-backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up PostgreSQL database:**
   - Create a database named `workshop`
   - Create a table named `contact` with appropriate schema
   - Example schema:
     ```sql
     CREATE TABLE contact (
       id SERIAL PRIMARY KEY,
       name VARCHAR(100),
       email VARCHAR(100),
       phone VARCHAR(20)
     );
     ```

4. **Configure database connection:**
   - Update `pg.js` with your PostgreSQL credentials:
     - User: `postgres`
     - Host: `localhost`
     - Database: `workshop`
     - Password: `your_password`
     - Port: `5432`

## 🏃 Running the Application

### Backend (REST API)

Start the server:
```bash
node index.js
```

Or using npm:
```bash
npm start
```

The API will be available at: `http://localhost:3000`

### Frontend (React UI - Create React App)

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend-new
   ```
   > Note: If you prefer, you can rename `frontend-new` to `frontend` manually

2. **Install dependencies (if not already done):**
   ```bash
   npm install
   ```

3. **Start the React development server:**
   ```bash
   npm start
   ```

4. **Open your browser:**
   - The React app will automatically open at: `http://localhost:3000`
   - If it doesn't open automatically, navigate to `http://localhost:3000` manually
   - Make sure the backend server is running on port 3000 (you may need to change backend port if there's a conflict)

### Running Both Servers

You need to run both servers simultaneously:

**Terminal 1 (Backend):**
```bash
npm start
```

**Terminal 2 (Frontend):**
```bash
cd frontend-new
npm start
```

The React app will automatically open in your browser at `http://localhost:3000`!
> Note: If there's a port conflict with the backend, the React app will ask to use a different port (like 3001)

## 📡 API Endpoints

### Base URL
```
http://localhost:3000
```

### Endpoints

#### 1. Root Endpoint
- **URL:** `GET /`
- **Description:** Returns API welcome message
- **Response:**
  ```json
  "REST API Server - Node.js & Express.js"
  ```

#### 2. About Endpoint
- **URL:** `GET /about`
- **Description:** Returns about page message
- **Response:**
  ```json
  "REST API built with Node.js, Express.js, and PostgreSQL"
  ```

#### 3. Get All Users
- **URL:** `GET /user`
- **Description:** Retrieves all users from the contact table
- **Response:**
  ```json
  [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "1234567890"
    }
  ]
  ```

#### 4. Get User by ID
- **URL:** `GET /userById?id={id}`
- **Description:** Retrieves a specific user by ID
- **Query Parameters:**
  - `id` (required): User ID
- **Example:** `GET /userById?id=1`
- **Response:**
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890"
  }
  ```

## 🔧 Technology Stack

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js v5.1.0
- **Database:** PostgreSQL
- **Database Client:** pg (node-postgres) v8.16.3
- **Body Parser:** body-parser v2.2.0

### Frontend
- **Framework:** React.js v19.2.3
- **Build Tool:** Create React App (react-scripts v5.0.1)
- **Styling:** CSS3 with modern design

## 📁 Project Structure

```
rest-api-backend/
├── index.js          # Main Express server file
├── pg.js            # PostgreSQL connection pool
├── package.json     # Backend dependencies
├── package-lock.json # Locked dependency versions
├── README.md        # Project documentation
├── frontend-new/    # React.js frontend application (Create React App)
│   ├── src/
│   │   ├── App.js   # Main React component
│   │   ├── App.css  # Component styles
│   │   └── index.js # React entry point
│   ├── public/      # Public assets
│   └── package.json # Frontend dependencies
└── docs/            # Additional documentation
```

## 🔐 Security Notes

- CORS is currently enabled for all origins (`*`). For production, restrict this to specific domains.
- Database credentials are hardcoded. Consider using environment variables for production.
- Add authentication/authorization for production use.

## 🧪 Testing

### Using the React UI (Recommended)
1. Start both backend and frontend servers
2. Open `http://localhost:5173` in your browser
3. Use the interactive UI to:
   - Fetch all users
   - Search for users by ID

### Using API Directly
You can also test the API using:

1. **Browser:** Navigate to `http://localhost:3000/user`
2. **cURL:**
   ```bash
   curl http://localhost:3000/user
   ```
3. **Postman:** Import the endpoints and test
4. **Thunder Client:** VS Code extension for API testing

## 📝 Example Usage

### Get all users:
```bash
curl http://localhost:3000/user
```

### Get user by ID:
```bash
curl http://localhost:3000/userById?id=1
```

## 🐛 Error Handling

The API includes error handling:
- Database connection errors
- Query execution errors
- Invalid requests
- Missing parameters

All errors return appropriate HTTP status codes:
- `400` - Bad Request (missing parameters)
- `404` - Not Found (user not found)
- `500` - Server Error (database errors)

## 🔄 Future Enhancements

- [ ] Add POST endpoint for creating users
- [ ] Add PUT endpoint for updating users
- [ ] Add DELETE endpoint for removing users
- [ ] Add input validation
- [ ] Add authentication middleware
- [ ] Use environment variables for configuration
- [ ] Add API documentation with Swagger
- [ ] Add unit tests
- [ ] Add logging system

## 👤 Author

Arya Pednekar - Full Stack Developer

## 📄 License

This project is open source and available for educational purposes.

---

**Built with ❤️ using Node.js and Express.js**

