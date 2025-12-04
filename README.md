# Hostel Management System (VJ HOSTELS)

A comprehensive full-stack web application designed to streamline hostel management operations including student registration, room allocation, complaints tracking, payments, mess management, attendance, and real-time location tracking.

##  Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Key Modules](#key-modules)
- [Contributing](#contributing)
- [Author](#author)

##  Features

###  Core Features

- **User Authentication & Authorization**
  - Secure login system with email-based authentication
  - Role-based access control (Admin/Student)
  - JWT token-based session management

- **Dashboard & Analytics**
  - Interactive charts and data visualization using Recharts
  - Real-time hostel occupancy statistics
  - Block-wise room allocation overview

- **Room Allocation System**
  - Drag-and-drop room assignment interface
  - Multi-block and multi-floor management
  - Vacancy tracking and reporting
  - Student-room mapping with capacity management

- **Complaints Management**
  - File upload support for complaint evidence (AWS S3)
  - Status tracking (pending/approved/resolved)
  - Category and urgency-based prioritization
  - Admin approval workflow

- **Payment Management**
  - Semester-wise payment tracking
  - Bulk payment data upload
  - Email notification system for payment reminders
  - Payment status verification

- **Mess Management**
  - Weekly menu display and management
  - Student feedback collection system
  - Admin menu editing interface
  - Meal-wise breakdown (Breakfast, Lunch, Snacks, Dinner)

- **Attendance & Outing Management**
  - Outing request submission
  - Admin approval workflow
  - Roll number-based tracking
  - Status management

- **Face Recognition System**
  - Real-time face detection using Face-API.js
  - Student verification through facial recognition
  - Webcam integration for live capture
  - Age and gender detection capabilities

- **Live Location Tracking**
  - Real-time WebSocket-based location updates
  - Nearby users detection using geospatial queries
  - Campus map visualization with Google Maps API
  - MongoDB 2dsphere indexing for efficient location queries

- **Campus Facilities Management**
  - Interactive campus map
  - Facility booking system
  - Location-based services

##  Tech Stack

### Frontend

- **Framework**: React 19.0.0 with TypeScript
- **Build Tool**: Vite 6.2.0
- **Routing**: React Router DOM 7.5.0
- **UI Framework**: Tailwind CSS 4.1.1
- **Component Library**: 
  - Radix UI (Accessible component primitives)
  - shadcn/ui components
  - Lucide React (Icons)
  - Tabler Icons
- **State Management**: React Hooks & Context API
- **Form Handling**: React Hook Form 7.55.0 with Zod validation
- **Data Visualization**: Recharts 2.15.2
- **Drag & Drop**: @dnd-kit library
- **Maps**: @react-google-maps/api 2.20.6
- **Face Recognition**: face-api.js 0.22.2
- **Webcam**: react-webcam 7.2.0
- **HTTP Client**: Axios 1.8.4
- **PDF Generation**: jsPDF 3.0.1
- **Excel Export**: XLSX 0.18.5
- **Notifications**: Sonner 2.0.3
- **Date Handling**: date-fns 4.1.0
- **Theming**: next-themes 0.4.6

### Backend

- **Runtime**: Node.js
- **Framework**: Express 5.1.0
- **Database**: MongoDB 6.15.0
- **Authentication**: 
  - bcryptjs 3.0.2 (Password hashing)
  - jsonwebtoken 9.0.2 (JWT tokens)
- **File Upload**: Multer 1.4.5-lts.2
- **Cloud Storage**: 
  - AWS SDK 2.1692.0
  - @aws-sdk/client-s3 3.782.0
  - @aws-sdk/s3-request-presigner 3.782.0
- **Real-time Communication**: ws (WebSocket) 8.18.1
- **Task Scheduling**: 
  - cron 4.1.3
  - node-cron 3.0.3
- **Email Service**: nodemailer 6.10.0
- **Middleware**: 
  - cors 2.8.5
  - express-async-handler 1.2.0
- **Environment Variables**: dotenv 16.4.7
- **HTTP Client**: Axios 1.8.4

### DevOps & Tools

- **Containerization**: Docker
- **Linting**: ESLint 9.21.0
- **Type Checking**: TypeScript 5.7.2
- **Code Formatting**: Prettier (via ESLint plugins)

##  Project Structure

```
Hostel-Management-System/

 client/                          # Frontend React Application
    public/
       models/                  # Face-API.js ML models
           age_gender_model-*
           face_expression_model-*
           face_landmark_68_model-*
           face_recognition_model-*
           mtcnn_model-*
           ssd_mobilenetv1_model-*
           tiny_face_detector_model-*
   
    src/
       app/
          dashboard/           # Dashboard data and configuration
      
       components/              # Reusable UI Components
          ui/                  # shadcn/ui components
          app-sidebar.tsx
          chart-area-interactive.tsx
          data-table.tsx
          mode-toggle.tsx      # Dark/Light mode toggle
          nav-*.tsx            # Navigation components
          section-cards.tsx
          site-header.tsx
          theme-provider.tsx
      
       contexts/                # React Context providers
          userContext.ts
      
       hooks/                   # Custom React hooks
          use-mobile.ts
      
       lib/                     # Utility functions
          utils.ts
      
       pages/                   # Page components
          Attendance/          # Outing requests & approvals
             CheckOutings.tsx
             RequestOuting.tsx
         
          Authentication/      # Login & Registration
             Login.tsx
             Register.tsx
         
          CheckUser/           # Face recognition system
             CheckUser.tsx
         
          Complaints/          # Complaint management
             AdminComplaints.tsx
             UploadComplaint.tsx
         
          Mess/                # Mess & food management
             AdminFeedbackView.tsx
             AdminMenuEdit.tsx
             FeedbackForm.tsx
             Menudisplay.tsx
         
          Payment/             # Payment tracking
             AdminPaymentDetails.tsx
             SendEmails.tsx
             UserPayment.tsx
         
          Playground/          # Campus facilities
             CampusMap.tsx
             location-detail.tsx
             slot-booking.tsx
         
          RoomAllocation/      # Room management
             RoomAllocation.tsx
         
          Dashboard.tsx        # Main dashboard
          LocationProvider.tsx # Location context provider
          NearByUsers.tsx      # Nearby users tracking
      
       App.tsx                  # Main app component & routing
       RootLayout.tsx           # Layout wrapper with sidebar
       main.tsx                 # Application entry point
       index.css                # Global styles
   
    components.json              # shadcn/ui configuration
    package.json
    tsconfig.json                # TypeScript configuration
    vite.config.ts               # Vite configuration
    eslint.config.js             # ESLint configuration

 server/                          # Backend Node.js Application
    APIs/                        # API route handlers
       user-api.js              # User authentication & management
       complaints-api.js        # Complaints CRUD with S3 upload
       payments-api.js          # Payment tracking & verification
       outings-api.js           # Outing requests management
       menu-api.js              # Mess menu CRUD operations
       feedback-api.js          # Feedback collection
       locations-api.js         # Location tracking & nearby users
   
    server.js                    # Express server setup & WebSocket
    package.json
    Dockerfile                   # Docker configuration

 README.md                        # Project documentation
```

##  Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.x or higher)
- **npm** or **yarn** package manager
- **MongoDB** (v6.x or higher)
- **Docker** (optional, for containerization)
- **AWS Account** (for S3 file storage)
- **Google Maps API Key** (for maps functionality)

##  Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Hostel-Management-System-main
```

### 2. Install Client Dependencies

```bash
cd client
npm install
```

### 3. Install Server Dependencies

```bash
cd ../server
npm install
```

##  Configuration

### Server Environment Variables

Create a `.env` file in the `server` directory with the following variables:

```env
# Database Configuration
DB_URL=mongodb://localhost:27017/webathon3

# Server Configuration
PORT=4000

# JWT Secret
JWT_SECRET=your_jwt_secret_key_here

# AWS S3 Configuration
BUCKET_NAME=your-s3-bucket-name
BUCKET_REGION=your-aws-region
AWS_ACCESS_KEY=your-aws-access-key
AWS_SECRET_ACCESS=your-aws-secret-key

# Email Configuration (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-email-password
```

### Client Environment Variables

Create a `.env` file in the `client` directory:

```env
# API Base URL
VITE_API_URL=http://localhost:4000

# Google Maps API Key
VITE_GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

##  Running the Application

### Development Mode

#### Start the Server

```bash
cd server
node server.js
```

The server will start on `http://localhost:4000`

#### Start the Client

```bash
cd client
npm run dev
```

The client will start on `http://localhost:5173` (default Vite port)

### Production Mode

#### Build the Client

```bash
cd client
npm run build
```

#### Using Docker (Server)

```bash
cd server
docker build -t hostel-management-server .
docker run -p 4000:4000 hostel-management-server
```

##  API Endpoints

### User API (`/user-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register multiple users |
| GET | `/get-users` | Fetch all users |
| POST | `/login` | User authentication |

### Complaints API (`/complaints-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/upload` | Upload complaint with file (multipart) |
| GET | `/get-complaints` | Fetch all complaints |
| PUT | `/update/:id` | Update complaint status |

### Payments API (`/payments-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/add-payment` | Add payment records |
| POST | `/get-payments` | Get payment status by email & year |

### Outings API (`/outings-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/add-outing` | Create outing request |
| GET | `/get-outings` | Get all outings |
| PUT | `/update-outing/:id` | Approve outing request |
| GET | `/get-outings/:rollno` | Get outings by roll number |

### Menu API (`/menu-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Get all menu items |
| PUT | `/:day` | Update menu for specific day |

### Feedback API (`/feedback-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/upload` | Submit feedback |
| GET | `/retrieve` | Get all feedbacks |

### Locations API (`/locations-api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/location` | Save user location |
| GET | `/nearby-users` | Get nearby users (geospatial query) |

### WebSocket Events

- **Connection**: Real-time location updates
- **Message Format**: `{ username, email, latitude, longitude }`
- **Auto-save**: Location data stored in MongoDB with 2dsphere indexing

##  Key Modules

### Face Recognition System

- Uses `face-api.js` for real-time facial detection and recognition
- Pre-loaded ML models for face detection, landmarks, and age/gender detection
- Webcam integration for live capture
- Student verification through face matching

### Real-time Location Tracking

- WebSocket-based live location updates
- MongoDB geospatial queries for nearby users detection
- 2dsphere indexing for efficient location queries
- Integration with Google Maps for visualization

### File Upload System

- AWS S3 integration for complaint evidence storage
- Multer middleware for file handling
- Presigned URL generation for secure file access
- Support for multiple file types

### Payment Management

- Semester-wise payment tracking (Sem 1 & Sem 2)
- Bulk payment upload support
- Email notifications via Nodemailer
- Payment verification and status tracking

### Room Allocation

- Drag-and-drop interface using @dnd-kit
- Multi-block and multi-floor management
- Real-time vacancy tracking
- Student-room assignment with capacity constraints

##  UI/UX Features

- **Responsive Design**: Mobile-first approach using Tailwind CSS
- **Dark/Light Mode**: Theme switching with next-themes
- **Accessibility**: Built on Radix UI primitives (WCAG compliant)
- **Interactive Charts**: Data visualization with Recharts
- **Toast Notifications**: User feedback with Sonner
- **Form Validation**: Zod schema validation with React Hook Form
- **Loading States**: Skeleton loaders and progress indicators
- **Modal Dialogs**: Accessible dialog components
- **Data Tables**: Sortable and filterable tables with @tanstack/react-table

##  Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- CORS protection
- Environment variable management
- Input validation and sanitization
- Secure file uploads to AWS S3
- Protected API routes

##  MongoDB Collections

- `usersCollection` - User profiles and authentication
- `paymentsCollection` - Payment records
- `complaintsCollection` - Complaints with S3 image references
- `outingsCollection` - Outing requests and approvals
- `menu` - Weekly mess menu
- `feedbacks` - Student feedback
- `locationsCollection` - Real-time user locations (2dsphere indexed)

##  Testing

```bash
# Run linting
cd client
npm run lint
```

##  Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

##  Author

**SriMaikanta Koushik Karthik**

##  License

This project is licensed under the ISC License.

##  Acknowledgments

- shadcn/ui for the beautiful component library
- Radix UI for accessible component primitives
- Face-API.js for facial recognition capabilities
- MongoDB for geospatial query support
- AWS S3 for reliable file storage

##  Support

For issues, questions, or contributions, please open an issue in the repository.

---

**Made with  for efficient hostel management**
