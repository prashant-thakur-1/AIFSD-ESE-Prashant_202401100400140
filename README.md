# AI-Based Smart Complaint Management System

A complete MERN Stack project for registering, tracking, updating, deleting, filtering, and AI-analyzing civic complaints.

## Tech Stack

- Frontend: React.js, Tailwind CSS, Axios, React Router DOM, React Context API
- Backend: Node.js, Express.js, MongoDB, Mongoose
- Authentication: JWT, bcrypt
- AI: OpenAI-compatible API support, including OpenRouter
- Deployment: Render-ready backend web service and frontend static site

## Project Structure

```txt
AI-Based Smart Complaint Management System
├── backend
│   ├── config
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend
│   ├── public
│   ├── src
│   │   ├── components
│   │   ├── context
│   │   ├── pages
│   │   ├── services
│   │   └── utils
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── render.yaml
└── README.md
```

## Features

- User signup and login
- JWT token generation and protected routes
- bcrypt password hashing
- Complaint registration
- View all complaints
- Filter complaints by category
- Search complaints by location
- Update complaint status
- Delete complaints
- AI urgency detection
- AI responsible department recommendation
- AI complaint summary
- AI automatic response message
- Required field and email validation
- Centralized API error handling
- Responsive Tailwind dashboard with sidebar navigation
- Loading states and toast notifications

## Backend Environment Variables

Create `backend/.env` from `backend/.env.example`.

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/smart-complaints?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
AI_API_KEY=replace_with_your_ai_key
AI_BASE_URL=https://openrouter.ai/api/v1
AI_MODEL=openai/gpt-4o-mini
AI_SITE_URL=http://localhost:5173
AI_APP_NAME=AI Smart Complaint Management System
```

## Frontend Environment Variables

Create `frontend/.env` from `frontend/.env.example`.

```env
VITE_API_URL=http://localhost:5000/api
```

## Local Setup

Install dependencies:

```bash
npm run install:all
```

Start backend:

```bash
npm run dev:backend
```

Start frontend in another terminal:

```bash
npm run dev:frontend
```

Open:

```txt
http://localhost:5173
```

## API Endpoints

### Auth APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/signup` | Register user |
| POST | `/api/auth/login` | Login user |

### Complaint APIs

All complaint APIs require:

```txt
Authorization: Bearer <token>
```

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/complaints` | Add complaint |
| GET | `/api/complaints` | View complaints |
| GET | `/api/complaints?category=Water` | Filter by category |
| GET | `/api/complaints/search?location=Ghaziabad` | Search by location |
| PUT | `/api/complaints/:id` | Update complaint or status |
| DELETE | `/api/complaints/:id` | Delete complaint |

### AI API

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/ai/analyze` | Analyze urgency, department, summary, and response |

Sample AI request:

```json
{
  "title": "Water leakage near main road",
  "description": "Continuous water leakage is causing traffic issues and water wastage.",
  "category": "Water",
  "location": "Ghaziabad"
}
```

Sample AI response:

```json
{
  "success": true,
  "message": "Complaint analyzed successfully",
  "data": {
    "urgency": "Medium",
    "department": "Water Department",
    "summary": "Water leakage complaint near Ghaziabad main road causing traffic issues.",
    "responseMessage": "Your complaint has been reviewed and routed to the Water Department."
  }
}
```

## Complaint Schema

```js
{
  name: String,
  email: String,
  title: String,
  description: String,
  category: String,
  location: String,
  status: "Pending",
  user: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```

## Test Cases

1. Add valid complaint:
   - Login, go to Register, submit all required fields.
   - Expected: `Complaint registered successfully`.

2. Missing title validation:
   - Submit complaint without title.
   - Expected: browser required-field validation or API message `Missing required fields: title`.

3. Invalid email handling:
   - Submit signup or complaint with invalid email.
   - Expected: `Please enter a valid email address`.

4. Filter by location:
   - Open Complaint List, enter `Ghaziabad`, click Search.
   - Expected: only matching complaint locations appear.

5. Login authentication:
   - Login with correct credentials.
   - Expected: token stored in localStorage and dashboard opens.

6. Protected route access:
   - Clear localStorage and open `/complaints`.
   - Expected: app redirects to `/login`.

## Render Deployment

### Backend Web Service

1. Create a new Render Web Service.
2. Set root directory to `backend`.
3. Build command:

```bash
npm install
```

4. Start command:

```bash
npm start
```

5. Add environment variables from `backend/.env.example`.
6. Set `CLIENT_URL` to your deployed frontend URL.

### Frontend Static Site

1. Create a new Render Static Site.
2. Set root directory to `frontend`.
3. Build command:

```bash
npm install && npm run build
```

4. Publish directory:

```txt
dist
```

5. Add:

```env
VITE_API_URL=https://your-backend-service.onrender.com/api
```

6. Add rewrite rule:

```txt
/* -> /index.html
```

## Screenshots

Add screenshots after running the project:

- Login Page
- Signup Page
- Dashboard Page
- Complaint Registration Form
- Complaint List Page
- Status Update Page
- AI Analysis Result Page

## Security Notes

- Do not commit `.env` files.
- Use a long random `JWT_SECRET`.
- Rotate any API keys or database credentials that were shared publicly.
- Restrict MongoDB Atlas network access and database user permissions for production.
