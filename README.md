# SecureAuth - Authentication System

Authentication system styled using Bootstrap 5 and custom CSS for the Fullstack Java Development course.

**Assignment 2** | Mentor: Jacob Dennis | CampusPe

---

## What's in here

- 5 HTML pages (login, register, forgot password, reset password, dashboard)
- Custom CSS with a teal/coral color scheme and gradient backgrounds
- Bootstrap 5 for layout and components
- Google Fonts (Inter)
- Dark mode support
- Form validation, password strength meter, show/hide toggles, loading spinners

---

## Files

```
├── index.html              # Login
├── register.html           # Registration
├── forgot-password.html    # Forgot password
├── reset-password.html     # Reset password
├── dashboard.html          # Dashboard
├── styles.css              # All custom styles
├── README.md
└── screenshots/
```

---

## How to run

Just open `index.html` in a browser. No build step needed.

Or use Live Server in VS Code — right-click `index.html` > Open with Live Server.

---

## Page flow

- Login → Dashboard (on success)
- Login → Register (create account link)
- Login → Forgot Password
- Register → Dashboard
- Forgot Password → redirects back to Login after 3s
- Reset Password → redirects back to Login after 3s
- Dashboard → Login (logout)

---

## Colors and styling

- Primary color: `#0d9488` (teal)
- Accent: `#f59e0b` (amber)
- Background: gradient going from peach to lavender to mint
- Cards have white background with a teal left border
- Font: Inter (Google Fonts)
- Rounded corners on cards (16px) and inputs (10px)

---

## Bootstrap stuff I used

Navbar, cards, form controls, input groups, validation feedback classes, spinners, grid system (`container`, `row`, `col-*`), and a bunch of utility classes like `d-flex`, `mb-3`, etc.

---

## Bonus features

| Feature | Points |
|---------|--------|
| Password strength indicator | +5 |
| Show/hide password | +3 |
| Form validation with error messages | +5 |
| Loading spinner on submit | +3 |
| Dark mode toggle | +7 |
| Animated transitions | +5 |
| **Total** | **+28** |

---

## Screenshots

### Login
![Login](screenshots/login.png)

### Register
![Register](screenshots/register.png)

### Forgot Password
![Forgot Password](screenshots/forgot-password.png)

### Reset Password
![Reset Password](screenshots/reset-password.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

---

## Author

**Shivakumar Tambadi** (Intern @CampusPe)

HTML5 · Bootstrap 5 · CSS · JavaScript
