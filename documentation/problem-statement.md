# QuickBite – Food Delivery Application

## 1. Project Name
**QuickBite – Online Food Delivery Application**

## 2. Problem Statement
Customers often need a convenient way to discover restaurants, order food, pay, and track deliveries. Restaurants need an organised system to manage menus and incoming orders, while delivery personnel need clear assignments and delivery updates.

QuickBite brings these activities together in one application. Its connected pages allow customers, restaurants, delivery personnel, and administrators to share up-to-date order information and work through one seamless delivery process.

## 3. Target Users

- **Customers:** Browse restaurants and menus, place and pay for orders, track deliveries, and review orders.
- **Restaurants:** Manage restaurant details and menus, receive orders, and update preparation status.
- **Delivery Personnel:** View assigned deliveries, collect orders, and update delivery status.
- **Administrators:** Manage users and restaurants, monitor orders and deliveries, and handle platform issues.

## 4. Eight Application Features

1. **Registration and Login:** Secure authentication with role-based access.
2. **Restaurant Search:** Browse and search restaurants and food categories.
3. **Menu Management:** Restaurants manage food items, prices, and availability.
4. **Cart and Checkout:** Customers manage cart items and place orders.
5. **Payments and Order History:** Record payment status and display previous orders.
6. **Restaurant Order Management:** Restaurants accept or reject orders and update preparation status.
7. **Delivery and Order Tracking:** Assign deliveries and show order progress to customers.
8. **Admin Dashboard:** Manage accounts, restaurants, orders, and delivery activity.

## 5. Frontend, Backend, and Database

- **Frontend – React.js, TypeScript, and Tailwind CSS:** Builds responsive, role-specific pages and navigation for customers, restaurants, delivery personnel, and administrators.
- **Backend – Node.js and Express.js:** Provides REST APIs, authentication, role-based authorisation, order processing, payment-status handling, and delivery coordination.
- **Database – PostgreSQL:** Stores users, restaurants, menu items, orders, order items, payments, deliveries, and reviews in related tables.

## 6. Application Flow

1. Customer selects a restaurant, adds food to the cart, and places an order.
2. The restaurant receives the order, accepts it, prepares it, and marks it ready.
3. A delivery person is assigned, collects the order, and updates delivery progress.
4. The customer tracks the order and receives the completed-delivery status.
5. The administrator monitors users, restaurants, orders, payments, and deliveries.

All pages use the same backend and database, so updates made by one role are reflected in the relevant pages used by the other roles.