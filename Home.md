Welcome to the Micro-IT wiki!


I've started implementing the admin functionality with:

Added college selection page before login
Updated user types to include admin role
Added admin dashboard and student management
Updated routing to include admin routes

Implementing the remaining admin pages (Teachers, Parents, Fees)
Added the student search functionality in the navbar
Added more animations and transitions
Implementing the database integration with Supabase

A header with an "Add Fee Type" button
Search functionality for fee types
A grid layout displaying fee types with:
Fee name and description
Amount in Indian Rupees
Creation date
Edit and delete actions
Empty state with a call-to-action
Responsive design that works on all screen sizes
Animations using the existing transition classes

To login and some details about the demo:

Added a migration to import demo students data with:
Proper email format: [rollNumber@gsk.edu.in](mailto:rollNumber@gsk.edu.in)
Default password: Gsk@628
All student details from the demo table
Enhanced the login page with:
3D AI avatar using @react-three/fiber
Smooth animations and transitions
Gradient background with animation
Removed demo account section
Role-specific login validation
Added visual improvements:
Floating logo animation
Input field transitions
Card hover effects
Loading animations

To log in:
Students: Use [rollNumber@gsk.edu.in](mailto:rollNumber@gsk.edu.in)
Teachers: Use [employeeId@gsk.edu.in](mailto:employeeId@gsk.edu.in)
Password for all accounts: Gsk@628
The system will validate the email format and role before allowing login.

I've made several improvements:

Enhanced Authentication:
Added role-based login restriction
Integrated Supabase authentication
Added proper validation for role-specific logins
Improved error handling and feedback
Visual Improvements:
Updated color scheme with modern, professional colors
Added smooth animations and transitions
Improved form input styling with icons
Added 3D capabilities with Three.js (ready for AI model integration)
Security Enhancements:
Proper password hashing through Supabase
Role validation on both client and server side
Session management improvements

![clg1](https://github.com/user-attachments/assets/9396833e-6f39-438b-b5d4-a30a0d65b116)
![clg2](https://github.com/user-attachments/assets/653c1580-25ab-4924-b105-9c59e791d5d6)
![clg3](https://github.com/user-attachments/assets/8f311582-a1f5-4155-b201-89f7b81631dc)
![student1](https://github.com/user-attachments/assets/ce004f43-fbd6-40c5-b207-2204c2656d7b)
![student2](https://github.com/user-attachments/assets/c471f2c5-4432-4a5a-b557-f1d149fd1d2e)
![student3](https://github.com/user-attachments/assets/090b69ed-7255-4fbd-8fae-039b08bdaaf7)
![student4](https://github.com/user-attachments/assets/d0dbde97-11f3-498a-8378-323e3f21ba35)
![teacher](https://github.com/user-attachments/assets/23abd034-9dc6-4204-9214-be603d1c2455)
![fee](https://github.com/user-attachments/assets/8bf8e387-f4de-4ff2-8f78-c393415b6a8d)

