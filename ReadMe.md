# 🔐 Glassmorphic Login Page UI

A simple and responsive **Login Page** designed using **HTML**, **CSS**, and **JavaScript**. This project showcases basic front-end form design, styling, and form validation using JavaScript.

---

## ✨ Features

- Clean and modern UI
- Responsive design (works on desktop and mobile)
- JavaScript-based form validation
- Error handling for empty fields
- Password visibility toggle (optional)

---

## 📸 Screenshot



![Login Page Screenshot](login.png)



---

## 🛠️ Tech Stack

- **HTML5** – structure
- **CSS3** – layout & styling
- **JavaScript (Vanilla)** – logic & validation

---

## 🚀 Getting Started

1. **Clone the Repository**
   ```bash
   git clone https://github.com/ayu-yishu13/Styled-Login-page.git
Open index.html in your browser

No additional dependencies are required!

🧠 Folder Structure
pgsql
Copy
Edit
login-page/
├── index.html
├── style.css
├── script.js
└── screenshot.png
💡 Future Enhancements
Add login with Google/Facebook

Backend integration with Node.js or Firebase

Store user credentials securely

Show password strength

🙌 Acknowledgements
Inspired by common UI login forms found on Dribbble and other modern designs.

📬 Contact
Created with ❤️ by [Ayush Kumar Rai]

GitHub: https://github.com/ayu-yishu13

LinkedIn: https://www.linkedin.com/in/ayushrai13/


---

CSS


🎨 Theme & Design:
Glassmorphism Effect: Uses backdrop-filter: blur(25px) and semi-transparent background to create a frosted glass look.

Background: Full-screen, fixed background image with cover scaling and center positioning.

Color Variables: Uses CSS :root variables for consistent theme:

--primary-color: Light gray for UI elements.

--second-color: White for text/background contrast.

--black-color: Used for text on light background.

📦 Structure:
.wrapper: Centers the login box both vertically and horizontally with full viewport height.

.login_box: Main container with padding, rounded corners, and box shadow for depth.

.login-header: Stylish header tab with decorative pseudo-elements using ::before and ::after.

🖊️ Inputs:
.input_box: Holds each input with label and icon.

.input-field: Transparent styled input field with floating label effect when focused or filled.

.label: Floats above the input when active, mimicking material design.

.icon: Positioned on the right inside input field for icons (e.g., Font Awesome or similar).

🔒 Features:
Login & Register Links: Well-positioned and styled with hover effects.

Remember Me & Forgot Password: Flex layout for small device alignment.

Responsive Design: Fully responsive for devices < 564px wide with adjusted padding.

🧪 Extras:
:hover, :focus, :valid states handled to enhance interactivity.

Clean font and spacing with Poppins font used site-wide.
