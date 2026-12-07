#  SliceCraft | Full-Stack Pizza Delivery Web Application

SliceCraft is a feature-rich and modern full-stack pizza delivery web application. Through this platform, users can browse pizzas, build custom pizzas with various bases, sauces, cheeses, and vegetables, make secure online payments via Razorpay, and track their order status in real-time. It also includes a powerful Admin Management Portal.

---

##  Live Demo Links
- **User Login / Home Page:** [SliceCraft User Login](https://slicecraft-backend-9tgt.onrender.com/)
- **Admin Portal Login:** [SliceCraft Admin Login](https://slicecraft-backend-9tgt.onrender.com/admin-login)

---

##  Project Screenshots

### 1. User Login & Authentication
> *Secure user login and registration portal with clean UI.*
<img width="1914" height="1074" alt="image" src="https://github.com/user-attachments/assets/d41914de-712e-465d-91dd-a131f13e44fa" />


### 2. User Dashboard & Custom Pizza Builder
> *Interactive home catalog and 4-step custom pizza builder wizard.*
<img width="1914" height="1074" alt="image" src="https://github.com/user-attachments/assets/cbf38b41-f584-4f75-8d89-10eac9497d14" />


### 3. My Orders & Live Tracking
> *Real-time order status tracking progression from kitchen to delivery.*
<img width="1914" height="1074" alt="image" src="https://github.com/user-attachments/assets/c571d39b-b482-4861-a87c-22dbbd7faff3" />


### 4. Admin Management Portal
> *Admin dashboard to manage analytics, pizza pricing, stock, and customer orders.*
> ![Admin Panel]<img width="1914" height="1074" alt="image" src="https://github.com/user-attachments/assets/91f5c65b-3a1c-47d0-99cd-92a6fd5943cb" />




---

##  Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Responsive UI Design
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas (Mongoose ODM)
- **Authentication:** JSON Web Tokens (JWT) for secure session management
- **Payments:** Razorpay Test Payment Gateway Integration
- **Notifications:** Nodemailer & node-cron for automated low-inventory stock alerts (< 20 units)
- **Deployment:** Render.com

---

##  Key Features
1. **Multi-Page Single-Link Architecture:** All frontend pages (`login.html`, `index.html`, `admin.html`, `admin-login.html`) are seamlessly served via the Express backend on a single Render URL.
2. **Silent Auth Guards:** Unauthorized users are silently redirected directly to their respective login pages without any popup alerts.
3. **Custom Pizza Builder:** Users can select their preferred base, sauce, cheese, and veggies while calculating the live price in real-time.
4. **Real-Time Order Tracking:** Visual status progress tracker (`Order Received` ➔ `In Kitchen` ➔ `Out for Delivery` ➔ `Delivered`).
5. **Admin Control Panel:** Live revenue analytics, total orders, customer list, and inventory stock management.
6. **Automated Low-Stock Email Alerts:** An hourly cron job checks inventory levels and sends an email alert to the admin via Nodemailer if any ingredient stock falls below 20 units.

---

## ⚙️ Local Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/sayyedmusaib91-code/WebDev-Level3-PizzaDelivery.git](https://github.com/sayyedmusaib91-code/WebDev-Level3-PizzaDelivery.git)
