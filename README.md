# PizzaHub – Online Pizza Ordering System

PizzaHub is a full-stack MERN application that provides an online pizza ordering experience. Users can explore pizzas, customize their orders using different ingredients, place orders, and view their order history. Administrators can manage pizzas, orders, and ingredient inventory through an admin dashboard.

The application includes JWT-based authentication, role-based access, Razorpay payment integration, email notifications, and inventory management.

## Live Demo

**Frontend:** [PizzaHub – Live Application](https://pizzahub-online.vercel.app/)

**GitHub Repository:** [PizzaHub](https://github.com/Harshada-Patil-05/PizzaHub)

## Key Features

### User Features
- User registration, login, and authentication.
- Email verification and password reset functionality.
- Browse available pizzas.
- Customize pizzas using available bases, sauces, cheeses, and vegetables.
- Add items to the cart and manage quantities.
- Place orders through the checkout process.
- Razorpay payment integration.
- View order history and order status.

### Admin Features
- Admin authentication and role-based access.
- Add, update, and manage pizza information.
- View and manage customer orders.
- Update order statuses.
- Manage ingredient inventory.
- Monitor ingredient quantities and inventory thresholds.

### Additional Features
- Redux Toolkit for centralized state management.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Email notifications using Nodemailer.
- Automatic ingredient inventory deduction during order processing.
- Responsive user interface.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Routing | React Router |
| State Management | Redux Toolkit, React Redux |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Payments | Razorpay API |
| Email | Nodemailer |
| API Communication | Axios |
| Version Control | Git, GitHub |
| Deployment | Vercel, Render |

## Application Architecture

PizzaHub follows a client-server architecture.

### Frontend
- Built using React.js and Vite.
- React Router handles application navigation.
- Redux Toolkit manages application state, including users, cart, pizzas, orders, and inventory.
- Axios is used to communicate with backend APIs.
- Tailwind CSS provides responsive styling.

### Backend
- Built using Node.js and Express.js.
- REST APIs handle authentication, pizza management, orders, and inventory.
- Middleware handles authentication, authorization, and error handling.
- Mongoose models manage communication with MongoDB.

### Database
MongoDB stores application data through Mongoose models, including:
- Users
- Admins
- Pizzas
- Orders
- Ingredient inventory (bases, sauces, cheeses, and vegetables)

### Order and Payment Flow
1. A user selects pizzas and adds them to the cart.
2. The user proceeds to checkout.
3. The frontend initiates the Razorpay checkout process.
4. Order information is sent to the backend.
5. The backend processes the order and updates the relevant inventory records.
6. The user can view the order in their order history.

## Getting Started

### Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- MongoDB Atlas account or a local MongoDB installation
- Razorpay account for payment integration

### 1. Clone the Repository

```bash
git clone https://github.com/Harshada-Patil-05/PizzaHub.git
cd PizzaHub
```

### 2. Install Dependencies

Install backend dependencies:

```bash
npm install
```

Install frontend dependencies:

```bash
cd client
npm install
cd ..
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add the required backend configuration:

```env
NODE_ENV=development
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret
SALT=10

SENDER_EMAIL=your_email
SENDER_PASSWORD=your_email_app_password
SUPERADMIN_EMAIL=your_admin_email

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Create a `.env` file inside the `client` directory:

```env
VITE_SERVER_URL=http://localhost:5000
VITE_CLIENT_URL=http://localhost:3000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

**Note:** Use your own credentials and keep all secret keys private. Never upload `.env` files to GitHub.

### 4. Run the Application

Use the available npm scripts from the project root:

```bash
npm run dev
```

To run the backend and frontend separately, use the scripts configured in the root `package.json`:

```bash
npm run server
npm run client
```

### 5. Access the Application

- Frontend: Use the local URL displayed by Vite in your terminal.
- Backend: `http://localhost:5000`

Make sure MongoDB is connected and the required environment variables are configured.

## Testing

The application should be checked for the following major workflows:

- User registration and login.
- Email verification and password reset.
- Pizza browsing and customization.
- Cart operations and quantity updates.
- Checkout and payment flow.
- Order creation and order history.
- Admin order management.
- Inventory updates.

## AI-Assisted Development Using Code0

Code0 was used as part of the development and code-understanding workflow for the Frigga Labs assessment.

### Code0 Activities

**1. Project Architecture Analysis**
- Used Code0 to understand the existing PizzaHub project structure.
- Reviewed frontend and backend entry points, major components, routes, controllers, and database models.
- Analyzed how the frontend communicates with backend APIs.

**Additional activities:** Add the other Code0 tasks here after completing and verifying them. For each task, mention the prompt or activity, what Code0 helped with, and what you checked or changed.

## Future Improvements

- Add automated backend API tests.
- Improve payment verification and order consistency.
- Strengthen validation and error handling.
- Improve inventory transaction handling.
- Add more detailed order tracking.

## Developer

**Harshada Gulabrao Patil**

Full-Stack Web Developer

- [LinkedIn](https://www.linkedin.com/in/harshada-g-patil/)
- Email: harshupatil0405@gmail.com
