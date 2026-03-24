# SecureAuth — Authentication System Styled

A professional, responsive authentication system built with **Bootstrap 5** and **custom CSS**, featuring a warm "Emerald Breeze" design theme.

> **Fullstack Java Development — Assignment 2**
> Mentor: Jacob Dennis | Institution: CampusPe

---

## 🚀 Features

- ✅ **Bootstrap 5** — full CDN integration (grid, utilities, components, navbar)
- ✅ **Bootstrap Icons** — icon set used throughout all pages
- ✅ **Google Fonts (Inter)** — clean, modern typography
- ✅ **Emerald Breeze Theme** — warm teal/coral palette with soft gradient backgrounds
- ✅ **Custom CSS** — color scheme, shadows, hover effects, transitions
- ✅ **Password Strength Meter** — real-time scoring with color feedback
- ✅ **Password Requirements Checklist** — live checked items on Registration
- ✅ **Show/Hide Password Toggle** — on all password fields
- ✅ **Form Validation** — client-side with visual feedback (is-valid / is-invalid)
- ✅ **Loading Spinner** — on all form submit buttons
- ✅ **Dark Mode Toggle** — persistent across pages (localStorage)
- ✅ **Smooth Animations** — slide-up card entrance, floating background shapes
- ✅ **Fully Responsive** — desktop, laptop, tablet, and mobile
- ✅ **Bootstrap Navbar** — with brand, navigation links, and logout
- ✅ **Dashboard UI** — stat cards, activity feed, account info panel

---

## 📁 Folder Structure

```
authentication-system-styled/
├── index.html              # Login page
├── register.html           # Registration page
├── forgot-password.html    # Forgot password page
├── reset-password.html     # Reset password page
├── dashboard.html          # User dashboard
├── styles.css              # Custom CSS (theme, animations)
├── README.md               # Project documentation
└── screenshots/
    ├── login.png
    ├── register.png
    ├── forgot-password.png
    ├── reset-password.png
    └── dashboard.png
```

---

## 🔗 Page Navigation Flow

```
index.html (Login)
├── → register.html     (Create Account link)
├── → forgot-password.html (Forgot Password link)
└── → dashboard.html    (on successful login)

register.html
└── → dashboard.html    (on successful registration)

forgot-password.html
└── → index.html        (auto-redirect after 3s)

reset-password.html
└── → index.html        (auto-redirect after 3s)

dashboard.html
└── → index.html        (Logout button)
```

---

## ▶️ How to Run

No build tools or server required — pure HTML/CSS/JS project.

### Option 1: Open directly in browser
```
Double-click index.html → Opens in your default browser
```

### Option 2: Use VS Code Live Server
1. Install "Live Server" extension in VS Code
2. Right-click `index.html` → "Open with Live Server"

### Option 3: Python HTTP Server
```bash
cd authentication-system-styled
python -m http.server 8000
# Visit http://localhost:8000
```

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary | `#0d9488` (Teal) |
| Accent | `#f59e0b` (Amber) |
| Background | Gradient: peach → lavender → mint |
| Card | White with teal left-border accent |
| Text | `#1e293b` (dark) / `#64748b` (secondary) |
| Font | Inter, 400–800 weight |
| Border Radius | 16px cards / 10px inputs |

---

## 📋 Bootstrap Components Used

- `navbar`, `navbar-brand`, `navbar-toggler`, `collapse`
- `card` pattern (custom `.auth-card`)
- `form-control`, `form-label`, `form-check`, `form-check-input`
- `input-group`, `input-group-text`
- `invalid-feedback`, `valid-feedback`
- `spinner-border`, `spinner-border-sm`
- `container`, `row`, `col-*`, `g-*`
- Utility classes: `d-flex`, `mb-3`, `mt-*`, `gap-*`, `w-100`

---

## 📱 Responsive Breakpoints

| Device | Width | Tested |
|--------|-------|--------|
| Mobile | 320px – 767px | ✅ |
| Tablet | 768px – 1024px | ✅ |
| Laptop | 1366px – 1920px | ✅ |
| Desktop | 1920px+ | ✅ |

---

## 🏆 Bonus Features Implemented

| Feature | Points |
|---------|--------|
| Password strength indicator | +5 |
| Show/Hide password toggle | +3 |
| Form validation with custom error messages | +5 |
| Loading spinner on button click | +3 |
| Dark mode toggle | +7 |
| Animated transitions | +5 |
| **Total Bonus** | **+28** |

---

## 📸 Screenshots

### Login Page
![Login Page](screenshots/login.png)

### Registration Page
![Registration Page](screenshots/register.png)

### Forgot Password Page
![Forgot Password Page](screenshots/forgot-password.png)

### Reset Password Page
![Reset Password Page](screenshots/reset-password.png)

### Dashboard Page
![Dashboard Page](screenshots/dashboard.png)

---

## 👨‍💻 Author

Built as part of the **Authentication System Styling** assignment.
**Stack:** HTML5 · Bootstrap 5 · Custom CSS · Vanilla JS
