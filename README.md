# FitReserve - Gym Reservation System

A comprehensive web application for automated gym reservation management with responsive UI, real-time updates, and admin controls.

## Features

### 🏃‍♂️ User Features
- **Easy Registration & Login** - Secure user authentication with JWT tokens
- **Responsive Dashboard** - Book sessions, view reservations, and manage profile
- **Real-time Booking** - Instant reservation updates with capacity tracking
- **Automated Scheduling** - Set up recurring bookings for consistent routines
- **Check-in/Check-out** - Digital gym entry tracking
- **Multi-tier Membership** - Basic, Premium, and VIP membership levels

### 👨‍💼 Admin Features
- **Comprehensive Dashboard** - Real-time statistics and analytics
- **User Management** - View, activate, and manage member accounts
- **Time Slot Management** - Create, edit, and manage gym sessions
- **Reservation Oversight** - Monitor and modify all bookings
- **Capacity Analytics** - Track gym utilization and optimize scheduling

### 🔧 Technical Features
- **RESTful API** - Clean, documented API endpoints
- **MongoDB Integration** - Scalable NoSQL database with indexing
- **Responsive Design** - Mobile-first, cross-device compatibility
- **Security First** - Rate limiting, input validation, and secure headers
- **Docker Support** - Easy deployment with containerization
- **Development Tools** - Hot reload, database seeding, and setup scripts

## Quick Start

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (v6.0 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd gym-reservation-bot
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your configuration:
   ```env
   PORT=3000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/gym_reservation_db
   JWT_SECRET=your-super-secret-jwt-key-here
   JWT_EXPIRES_IN=7d
   ```

4. **Set up database**
   ```bash
   npm run setup
   ```

5. **Seed sample data**
   ```bash
   npm run seed
   ```

6. **Start the application**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   Navigate to `http://localhost:3000`

### Test Accounts
After seeding, use these accounts:
- **Admin**: `admin@fitreserve.com` / `admin123`
- **User**: `jane@example.com` / `password123`

## Docker Deployment

### Development with Docker
```bash
docker-compose -f docker-compose.dev.yml up -d
```

### Production with Docker
```bash
docker-compose up -d
```

### With SSL and Nginx (Production)
```bash
docker-compose --profile production up -d
```

## API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `PUT /api/auth/change-password` - Change password

### Gym & Time Slots
- `GET /api/gym/timeslots` - Get available time slots
- `GET /api/gym/timeslots/:id` - Get specific time slot
- `GET /api/gym/schedule` - Get schedule for date range
- `GET /api/gym/stats` - Get gym statistics

### Reservations
- `GET /api/reservations` - Get user reservations
- `POST /api/reservations` - Create new reservation
- `PUT /api/reservations/:id/cancel` - Cancel reservation
- `PUT /api/reservations/:id/checkin` - Check in to session
- `PUT /api/reservations/:id/checkout` - Check out from session

### Admin Endpoints (Admin authentication required)
- `GET /api/admin/dashboard` - Admin dashboard stats
- `GET /api/admin/users` - Manage users
- `POST /api/admin/timeslots` - Create time slots
- `GET /api/admin/reservations` - Manage all reservations

## Database Scripts

```bash
# Set up database and create indexes
npm run setup

# Seed database with sample data
npm run seed

# Clear all database data
npm run db:clear

# Reset database (clear + seed)
npm run db:reset
```

## Project Structure

```
gym-reservation-bot/
├── models/                 # Database models
│   ├── User.js
│   ├── TimeSlot.js
│   └── Reservation.js
├── routes/                 # API routes
│   ├── auth.js
│   ├── reservations.js
│   ├── gym.js
│   └── admin.js
├── middleware/             # Express middleware
│   └── auth.js
├── utils/                  # Utility scripts
│   ├── dbSetup.js
│   └── dbSeeder.js
├── views/                  # HTML templates
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── admin.html
├── public/                 # Static assets
│   ├── css/
│   ├── js/
│   └── images/
├── server.js              # Main application file
├── docker-compose.yml     # Production Docker setup
├── docker-compose.dev.yml # Development Docker setup
├── Dockerfile             # Production Docker image
├── Dockerfile.dev         # Development Docker image
└── nginx.conf            # Nginx configuration
```

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `NODE_ENV` | Environment | `development` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/gym_reservation_db` |
| `JWT_SECRET` | JWT signing secret | Required |
| `JWT_EXPIRES_IN` | JWT expiration time | `7d` |
| `MAX_RESERVATIONS_PER_USER` | Max active reservations per user | `2` |
| `RESERVATION_ADVANCE_DAYS` | Days ahead users can book | `7` |

### Membership Levels

| Level | Features |
|-------|----------|
| **Basic** | 2 reservations/week, basic equipment |
| **Premium** | Unlimited reservations, all equipment, priority booking |
| **VIP** | Everything + personal training, 30-day advance booking, automation |

## Security Features

- **JWT Authentication** - Secure token-based authentication
- **Rate Limiting** - Prevents API abuse and brute force attacks
- **Input Validation** - Server-side validation for all inputs
- **Password Hashing** - bcrypt with salt for password security
- **CORS Protection** - Configurable cross-origin resource sharing
- **Security Headers** - Helmet.js for security headers
- **SQL Injection Prevention** - NoSQL injection protection
- **Session Management** - Secure session handling

## Performance Optimizations

- **Database Indexing** - Optimized MongoDB indexes
- **Connection Pooling** - Efficient database connections
- **Gzip Compression** - Compressed responses
- **Static File Caching** - Browser caching for assets
- **Query Optimization** - Efficient database queries
- **Pagination** - Large dataset handling

## Monitoring & Logging

- **Health Checks** - Docker health check endpoints
- **Error Logging** - Comprehensive error tracking
- **Access Logs** - Request logging and analytics
- **Performance Metrics** - Response time monitoring

## Deployment Options

### 1. Local Development
```bash
npm run dev
```

### 2. Docker Development
```bash
docker-compose -f docker-compose.dev.yml up
```

### 3. Production Docker
```bash
docker-compose up -d
```

### 4. Cloud Deployment
- **Heroku**: Use `Dockerfile` and set environment variables
- **AWS ECS**: Use provided Docker configurations
- **Google Cloud Run**: Deploy with `gcloud run deploy`
- **DigitalOcean**: Use Docker droplet with docker-compose

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Support

For support, email support@fitreserve.com or create an issue in this repository.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Built with ❤️ for fitness enthusiasts**