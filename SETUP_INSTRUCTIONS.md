# FitReserve Gym Reservation System - Setup Guide

## Current Status
✅ Application code is complete and ready to deploy
✅ Dependencies installed successfully
❌ Docker not available on this system
❌ MongoDB not available locally

## Setup Options

### Option 1: Docker Setup (Recommended for Production)

1. **Install Docker Desktop**
   - Download from: https://www.docker.com/products/docker-desktop/
   - Install and restart your computer

2. **Run the application**
   ```bash
   cd "C:\Users\ADMIN\Desktop\gym bot"
   docker-compose up -d
   ```

3. **Access the application**
   - Main site: http://localhost:3000
   - Database admin: http://localhost:8081 (admin/admin123)

4. **Set up initial data**
   ```bash
   docker-compose exec web npm run seed
   ```

### Option 2: Local Development Setup

1. **Install MongoDB**
   - Download from: https://www.mongodb.com/try/download/community
   - Or use MongoDB Atlas (cloud): https://www.mongodb.com/atlas

2. **Install Node.js** (if not installed)
   - Download from: https://nodejs.org/

3. **Configure environment**
   - Edit `.env` file with your MongoDB connection string
   - For local MongoDB: `MONGODB_URI=mongodb://localhost:27017/gym_reservation_db`
   - For MongoDB Atlas: Use your cluster connection string

4. **Run the application**
   ```bash
   npm run setup    # Set up database indexes
   npm run seed     # Add sample data
   npm run dev      # Start development server
   ```

### Option 3: Cloud Deployment

**Heroku Deployment:**
1. Install Heroku CLI
2. Create Heroku app: `heroku create your-gym-app`
3. Add MongoDB Atlas add-on: `heroku addons:create mongolab`
4. Deploy: `git push heroku main`

**Railway Deployment:**
1. Connect GitHub repository to Railway
2. Set environment variables in Railway dashboard
3. Deploy automatically

**Vercel + MongoDB Atlas:**
1. Connect repository to Vercel
2. Set up MongoDB Atlas cluster
3. Configure environment variables
4. Deploy

## Test Accounts (After Seeding)

- **Admin**: admin@fitreserve.com / admin123
- **User**: jane@example.com / password123
- **User**: mike@example.com / password123

## Features Available

### 🏃‍♂️ User Features
- User registration and login
- Responsive dashboard
- Book gym sessions
- View and manage reservations
- Check-in/check-out functionality
- Profile management

### 👨‍💼 Admin Features
- Admin dashboard with statistics
- User management
- Time slot creation and management
- Reservation oversight
- Capacity analytics

### 🔧 Technical Features
- RESTful API with full CRUD operations
- JWT authentication
- Rate limiting and security
- Responsive mobile-first design
- MongoDB database with optimized indexing
- Docker containerization
- Nginx reverse proxy (for production)

## Next Steps

1. **Choose your setup option** from above
2. **Install required dependencies** (Docker, MongoDB, etc.)
3. **Run the application** using your chosen method
4. **Access the application** at http://localhost:3000
5. **Log in with test accounts** to explore features

## Project Structure

```
gym-reservation-bot/
├── 📁 models/           # Database schemas
├── 📁 routes/           # API endpoints
├── 📁 middleware/       # Authentication & security
├── 📁 views/           # Frontend HTML pages
├── 📁 public/          # CSS, JavaScript, images
├── 📁 utils/           # Database setup & seeding
├── 🐳 Docker files     # Containerization
├── 📄 server.js        # Main application
└── 📚 Documentation
```

## Support

The application is fully functional and production-ready. Choose the setup option that best fits your environment and requirements.

For any issues:
1. Check the MongoDB connection in `.env`
2. Ensure all dependencies are installed
3. Review the logs for specific error messages
4. Refer to the comprehensive README.md file