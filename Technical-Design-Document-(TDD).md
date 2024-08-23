# Project Title: On-Demand Home Services Mobile Application
# Version: 1.0
# Date: 08/22/2024

## 1. Introduction

### 1.1. Purpose
The purpose of this document is to provide detailed technical specifications and design for the development of the On-Demand Home Services Mobile Application. This document includes the architecture, database schema, API design, security considerations, and other technical details required to guide the development process.

### 1.2. Scope
This TDD covers the technical design aspects of the mobile application, including frontend, backend, third-party integrations, and deployment strategy.

### 1.3. Audience
Development Team
System Architects
Project Managers
Quality Assurance Team

## 2. System Architecture

### 2.1. Overview
The system architecture consists of a mobile frontend application, a backend server, a database, and various third-party service integrations. The application is designed to be scalable, secure, and performant.

### 2.2. Architecture Diagram
![image.png](images/mrfixo_arcitecture.png)

### 2.3. Components
- Frontend: React Native application running on iOS and Android devices.
- Backend: Node.js server with Express.js framework handling API requests.
- Database: MongoDB for storing user profiles, service listings, bookings, etc.
- Payment Gateway: Integrated with Stripe for secure payment processing.
- Push Notifications: Firebase Cloud Messaging (FCM) for sending notifications.
- Location Services: Google Maps API for geolocation and map services.
- Logging Service: Winston for server-side logging, integrated with services like Sentry for error tracking.
- Translation Service: Middleware for language translation, supporting English and Spanish.
## 3. Detailed Design
### 3.1. Database Design
The database is designed using MongoDB, with the following collections:

#### 3.1.1. User Collection
_id: ObjectId (Primary Key)
name: String
email: String (Unique)
password: String (Hashed)
role: String (Customer, Service Provider, Admin)
profilePic: String (URL to the profile picture)
location: GeoJSON (For location-based services)
walletBalance: Number
createdAt: Date
updatedAt: Date

#### 3.1.2. Service Collection
- _id: ObjectId (Primary Key)
- providerId: ObjectId (Reference to User Collection)
- category: String (e.g., Plumbing, Cleaning)
- description: String
- price: Number
- availability: [Date]
- location: GeoJSON
- ratings: Number
- reviews: [String]
- createdAt: Date
- updatedAt: Date

#### 3.1.3. Booking Collection
- _id: ObjectId (Primary Key)
- customerId: ObjectId (Reference to User Collection)
- serviceId: ObjectId (Reference to Service Collection)
- dateTime: Date
- status: String (Pending, Confirmed, Completed, Canceled)
- paymentStatus: String (Pending, Paid, Failed)
- createdAt: Date
- updatedAt: Date

#### 3.1.4. Review Collection
- _id: ObjectId (Primary Key)
- bookingId: ObjectId (Reference to Booking Collection)
- rating: Number (1 to 5)
- comment: String
- createdAt: Date

### 3.2. API Design
The backend API is RESTful and handles requests related to users, services, bookings, payments, and notifications.

#### 3.2.1. User APIs
- POST /api/users/register: Register a new user.
- POST /api/users/login: Authenticate a user and return a JWT token.
- GET /api/users/profile: Get the logged-in user's profile.
- PUT /api/users/profile: Update the logged-in user's profile.

#### 3.2.2. Service APIs
- GET /api/services: Retrieve a list of services based on filters.
- POST /api/services: Create a new service (service provider only).
- PUT /api/services/
: Update service details (service provider only).
- DELETE /api/services/
: Delete a service (service provider only).

#### 3.2.3. Booking APIs
- POST /api/bookings: Create a new booking.
- GET /api/bookings: Retrieve bookings for the logged-in user.
- PUT /api/bookings/
: Update booking status (admin only).
- DELETE /api/bookings/
: Cancel a booking.

#### 3.2.4. Payment APIs
- POST /api/payments/charge: Process a payment using the Stripe API.
- POST /api/payments/refund: Process a refund for a booking.
#### 3.2.5. Notification APIs
- POST /api/notifications/send: Send a push notification to a user.
- GET /api/notifications: Retrieve notifications for the logged-in user.

### 3.3. Error Handling & Logging
- Global Error Handler: Middleware that captures and handles all exceptions and errors, returning user-friendly messages.
- Logging: Winston is used for logging all API requests, responses, and errors. Logs are stored in a centralized log management system like Sentry.

### 3.4. Security Considerations
- Authentication: OAuth 2.0 with JWT tokens for secure authentication.
- Data Encryption: All sensitive data, including passwords and payment information, are encrypted using industry-standard algorithms.
- Input Validation: All inputs are validated at the server-side to prevent SQL injection, XSS, and other security vulnerabilities.
- Rate Limiting: Implement rate limiting to prevent abuse of APIs.

## 4. Frontend Design
### 4.1. Component Structure
- /components
- - UserProfile.js: Handles user profile viewing and editing.
- - ServiceList.js: Displays a list of available services.
- - BookingScreen.js: Manages the booking process.
- - Chat.js: In-app messaging interface.
- /screens
- - HomeScreen.js: Landing page with service categories and search.
- - LoginScreen.js: User authentication interface.
- - RegisterScreen.js: User registration form.
- /navigation
- - AppNavigator.js: Manages navigation between screens.
- /services
- - api.js: Manages all API calls to the backend.
- /utils
- - errorHandler.js: Centralized error handling for the frontend.
### 4.2. State Management
- Redux: Used for managing application state across components.
- Context API: Used for passing down theme and localization settings.
### 4.3. Error Handling
- Error Boundaries: React Error Boundaries are used to catch JavaScript errors in components and display fallback UI.
- Notification System: Display error messages and success alerts using Toast notifications.
## 5. Integration Points
### 5.1. Payment Gateway
- Stripe: Integrated using Stripe's official SDK for processing payments securely.
- API Key Management: API keys are stored securely in environment variables.
### 5.2. Push Notifications
- Firebase Cloud Messaging (FCM): Used to send notifications to users about bookings, payments, and promotions.
- Integration: FCM is integrated into the backend for sending notifications and into the frontend for receiving them.
### 5.3. Location Services
- Google Maps API: Integrated for providing map services and geolocation functionalities.
- Geocoding: Convert addresses into geographic coordinates for location-based services.
## 6. Deployment Strategy
### 6.1. Backend Deployment
- Platform: Deployed on AWS EC2 instances with auto-scaling groups.
- Database: MongoDB Atlas for a managed, scalable database solution.
- CI/CD Pipeline: Jenkins is used for continuous integration and deployment, ensuring code quality and reducing manual deployment efforts.
### 6.2. Frontend Deployment
- Build Tools: Metro Bundler for React Native, deployed to Google Play Store and Apple App Store.
- OTA Updates: Implemented using CodePush for over-the-air updates without requiring app store approval.
## 7. Monitoring & Maintenance
### 7.1. Monitoring
- New Relic: Used for monitoring application performance and server health.
- Sentry: Used for error tracking and reporting in both frontend and backend.
### 7.2. Maintenance
- Routine Backups: Automated backups of the database every 24 hours.
- Security Audits: Regular security audits to identify and fix vulnerabilities.
## 8. Diagrams
### 8.1. Sequence Diagram
![image.png](images/mrfixo_Seq.png)

### 8.2. Data Flow Diagram
![image.png](images/mrfixo_data_flow.png)