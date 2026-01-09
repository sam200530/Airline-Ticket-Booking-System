#  Airline Ticket Booking System

A comprehensive full-stack airline ticket booking platform with integrated COWIN certificate verification, built using the MERN stack.

##  Features

- **User Authentication & Authorization**: Secure JWT-based authentication with OTP verification for password resets
- **Flight Search & Booking**: Real-time flight search with dynamic pricing and seat availability
- **Payment Integration**: Seamless payment processing using Stripe payment gateway
- **COWIN Certificate Verification**: Automated Python-based vaccination certificate validation
- **Email Notifications**: Automated booking confirmations and ticket generation via Nodemailer
- **Document Management**: Cloudinary integration for secure upload and storage of passenger documents
- **Passenger Management**: Support for multiple passenger types (Adults/Kids/Elders) with age-based pricing
- **Responsive UI**: Modern, mobile-friendly interface built with React and Redux

##  Tech Stack

### Frontend
- React.js
- Redux (State Management)
- React Router
- Axios
- Bootstrap/CSS

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Bcrypt for password hashing

### Integrations
- **Stripe**: Payment processing
- **Nodemailer**: Email notifications
- **Cloudinary**: Document storage
- **Python**: COWIN certificate verification

##  Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14 or higher)
- npm or yarn
- MongoDB Atlas account
- Python 3.x
- http-server (globally installed)

```bash
npm install -g http-server
```

##  Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/tharunrega/Airline-Ticket-Booking-System.git
cd Airline-Ticket-Booking-System-master
```

### 2. Configure Environment Variables

Create `./server/config.js` in the server directory:

```javascript
export default {
    JWT_SECRET: "your_jwt_secret_key_here",
    ATLAS_URI: "mongodb+srv://username:password@cluster.mongodb.net/dbname",
    SMTP_HOST: "smtp.gmail.com",
    SMTP_PORT: "465",
    SMTP_USERNAME: "your_email@gmail.com",
    SMTP_PASSWORD: "your_app_specific_password",
    STRIPE_PRIVATE_KEY: "sk_test_your_stripe_private_key"
}
```

### 3. Install Dependencies

**Server Dependencies:**
```bash
cd server
npm install
```

**Client Dependencies:**
```bash
cd client
npm install
```

### 4. Setup Cloudinary (Optional)

If you plan to use document uploads, configure Cloudinary credentials in your server configuration.

##  Running the Application

### Step 1: Start the Backend Server

```bash
cd server
npm run start
```
Server will run on `http://localhost:5000` (or configured port)

### Step 2: Start the React Frontend

```bash
cd client
npm start
```
Application will open on `http://localhost:3000`

### Step 3: Start HTTP Server for Booking Requests

```bash
cd src/flight-booking
http-server -p 3055
```
Booking service will run on `http://localhost:3055`

##  Project Structure

```
Airline-Ticket-Booking-System/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── redux/         # Redux store and actions
│   │   └── App.js
│   └── package.json
│
├── server/                # Node.js backend
│   ├── routes/           # API routes
│   ├── models/           # MongoDB models
│   ├── middleware/       # Auth & validation middleware
│   ├── config.js         # Configuration file
│   └── server.js         # Entry point
│
└── src/
    └── flight-booking/   # Additional booking services
```

##  Key Functionalities

### User Features
- User registration and login
- Password reset with OTP verification
- Profile management
- Booking history

### Booking Flow
1. Search flights by source, destination, and date
2. Select flight and passenger details
3. Upload required documents (vaccination certificates)
4. Automated certificate verification
5. Payment processing via Stripe
6. Email confirmation with ticket details

### Admin Features (if applicable)
- Flight management
- Booking management
- User management

##  Security Features

- Password hashing using bcrypt
- JWT token-based authentication
- Protected API routes with middleware
- Input validation and sanitization
- Secure file upload handling

##  Email Configuration

For Gmail SMTP:
1. Enable 2-factor authentication on your Google account
2. Generate an App-Specific Password
3. Use the app password in `SMTP_PASSWORD`

##  Payment Testing

Use Stripe test cards for testing payments:
- **Success**: 4242 4242 4242 4242
- **Decline**: 4000 0000 0000 0002

##  Troubleshooting

### Common Issues:

**MongoDB Connection Error:**
- Verify your ATLAS_URI is correct
- Check MongoDB Atlas network access whitelist

**Email Not Sending:**
- Verify SMTP credentials
- Check if "Less Secure Apps" is enabled (for Gmail)

**Payment Failing:**
- Ensure Stripe keys are correct
- Use test mode keys for development

**Port Already in Use:**
```bash
# Kill process on port 3000
npx kill-port 3000

# Kill process on port 5000
npx kill-port 5000
```

##  API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/forgot-password` - Request password reset

### Flights
- `GET /api/flights/search` - Search flights
- `GET /api/flights/:id` - Get flight details

### Bookings
- `POST /api/bookings` - Create booking
- `GET /api/bookings/:userId` - Get user bookings
- `POST /api/bookings/verify-certificate` - Verify vaccination certificate

##  Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

##  License

This project is licensed under the MIT License.

##  Author

Tharun Rega - [Your GitHub Profile](https://github.com/tharunrega)

---

**Note**: This is a development setup. For production deployment, ensure proper environment variable management, error handling, and security configurations.
