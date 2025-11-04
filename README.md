# OriginHash

## 🛠️ Tech Stack

### Frontend
- React 18+ with Vite
- React Router DOM
- Shadcn UI Components
- Tailwind CSS
- React Toastify
- Axios
- Lucide React Icons

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Bcrypt for password hashing
- Multer for file uploads

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v18 or higher)
- [MongoDB](https://www.mongodb.com/) (v6 or higher)
- [Git](https://git-scm.com/)
- A code editor like [VS Code](https://code.visualstudio.com/)

## 🔧 Installation & Setup

### 1. Clone the Repository



### 2. Backend Setup

cd backend

Create .env file

Start the backend server
npm start

The backend will run on `http://localhost:4001`

### 3. Frontend Setup

Open a new terminal window:

Navigate to frontend directory
cd frontend

Install dependencies
npm install

Create .env file

Start the development server
npm run dev

The frontend will run on `http://localhost:5173`

## 📁 Project Structure

originhash/
├── backend/
│ ├── controller/
│ ├── models/
│ ├── routes/
│ ├── middlewares/
│ ├── uploads/
│ └── index.js
├── frontend/
│ ├── src/
│ │ ├── components/
│ │ ├── pages/
│ │ ├── assets/
│ │ └── App.jsx
│ └── package.json
└── README.md


## 🎯 Usage

1. **Register a new account** - Navigate to `/register`
2. **Login** - Use your credentials to login
3. **Admin Features** - Access admin dashboard at `/admin/dashboard`
4. **User Management** - Add/Delete users from admin panel
5. **Profile** - Update your profile information

## 🔑 Default Admin Credentials

After setting up, create an admin user via the registration form with role "admin".

## 🐛 Troubleshooting

### Backend won't start
- Ensure MongoDB is running
- Check if port 4001 is available
- Verify `.env` variables are correct

### Frontend won't connect
- Verify backend is running
- Check `VITE_BACKEND_URL` in frontend `.env`
- Clear browser cache

### CORS Issues
- Ensure backend CORS configuration includes frontend URL

## 📝 API Endpoints

### Authentication
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `POST /api/users/forgot-password` - Send password reset link

### Users
- `GET /api/users` - Get all users (Admin)
- `POST /api/users/add` - Add new user (Admin)
- `DELETE /api/users/delete` - Delete user (Admin)

### Profile
- `GET /api/profile` - Get user profile
- `PUT /api/profile/update` - Update profile

### Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics

## 🤝 Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📄 License

This project is licensed under the MIT License.


## 🙏 Acknowledgments

- Shadcn UI for beautiful components
- React team for an amazing framework
- MongoDB team for the database

---

**Note:** Replace placeholder URLs, usernames, and credentials with your actual information before sharing.
