🍽️ SPICE GARDEN RESTAURANT - ONLINE ORDERING SYSTEM
Project Report
Submitted by: Sabarish M S
Course: Spring Boot Web Application Development
Date: April 20, 2026
📌 PROJECT OVERVIEW
Spice Garden Restaurant is a full-stack web application that allows customers to browse menu items, place orders, leave ratings and feedback, and manage restaurant inventory. The system provides an interactive platform for restaurant management and customer engagement.
🚀 TECHNOLOGY STACK
Layer	Technology
Backend	Spring Boot 3.1.5, Spring MVC, Spring Data JPA, Spring Security
Frontend	Thymeleaf, HTML5, CSS3, JavaScript
Database	MySQL 8.0
Build Tool	Maven
Java Version	Java 17
✨ KEY FEATURES IMPLEMENTED
1. User Management
•	User registration with encrypted password storage (BCrypt)
•	Secure login/logout functionality
•	Session management with Spring Security
2. Product/Menu Management
•	Display all restaurant menu items with images
•	Product categories (North Indian, South Indian, Seafood, Desserts)
•	Vegetarian/Non-vegetarian indicators
•	Dynamic product details page
3. Order Management System ⭐
•	Place orders with quantity selection
•	Real-time stock validation
•	Automatic stock reduction after each order
•	"Out of Stock" message when quantity reaches zero
•	Order confirmation with total price calculation
•	Prevents ordering more than available stock
4. Rating & Feedback System ⭐
•	5-star rating system for products
•	User comments and reviews
•	Average rating calculation
•	Permanent storage of all feedback in database
•	Reviews displayed with user names and dates
5. Database Schema
•	Users - Stores customer information
•	Products - Menu items with stock tracking
•	Feedbacks - Customer ratings and reviews
•	Orders - Order history tracking
📊 DATABASE STRUCTURE
 
Tables Created:
•	users - id, username, email, password, full_name, created_at
•	products - id, name, description, price, image_url, rating, category, preparation_time, is_vegetarian, stock_quantity
•	feedbacks - id, rating, comment, product_id, user_id, created_at
•	orders - id, user_id, product_id, quantity, total_price, order_date, order_status
🎯 WORKING FLOW
 
🔐 SECURITY IMPLEMENTATION
•	Password encryption using BCryptPasswordEncoder
•	Role-based access control (ROLE_USER)
•	Protected endpoints requiring authentication
•	Session-based authentication
•	CSRF protection (disabled for API endpoints)
📈 SAMPLE DATA
Products Available:
1.	Chicken Tikka Masala - $14.99 (Non-Veg)
2.	Fish Curry - $16.99 (Non-Veg)
3.	Dal Makhani - $10.99 (Veg)
4.	Palak Paneer - $11.99 (Veg)
5.	Rogan Josh - $17.99 (Non-Veg)
Stock Management:
•	Each product starts with stock = 10
•	Stock decreases with each order
•	Prevents orders when stock = 0
🛠️ HOW TO RUN THE PROJECT
Prerequisites:
1.	MySQL installed and running
2.	Java 17 installed
3.	Maven installed
Steps:
# 1. Create database
CREATE DATABASE restaurant_db;

# 2. Update application.properties with your MySQL credentials

# 3. Run the application
mvn spring-boot:run

# 4. Access the application
http://localhost:8080
✅ FEATURES COMPLETED
Feature	Status
User Registration & Login	✅ Complete
Product Display	✅ Complete
Product Search/Categories	✅ Complete
Rating System	✅ Complete
Feedback/Comments	✅ Complete
Order Placement	✅ Complete
Stock Management	✅ Complete
Out of Stock Alerts	✅ Complete
Responsive Design	✅ Complete
📝 LEARNING OUTCOMES
Through this project, I have learned:
1.	Spring Boot Framework - Building REST APIs and MVC architecture
2.	Spring Security - Implementing authentication and authorization
3.	JPA/Hibernate - Database operations and entity relationships
4.	Thymeleaf - Server-side template rendering
5.	MySQL - Database design and queries
6.	Maven - Dependency management
7.	Git - Version control
🏆 CONCLUSION
The Spice Garden Restaurant Online Ordering System successfully implements all required features including user authentication, product browsing, stock management, order placement, and customer feedback system. The application is fully functional, responsive, and ready for deployment.
