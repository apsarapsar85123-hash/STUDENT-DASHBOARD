# 🎓 StudentHub — Academic Performance & Student Dashboard UI

[![React](https://img.shields.io/badge/React-18%2B-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-Modular-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

StudentHub is an intuitive, modular academic dashboard application engineered with React for students and academic mentors to track course progression, daily attendance rates, assignment schedules, and cumulative academic metrics.

---

## 🌟 Features & Highlights

- **📊 Dynamic Metric StatCards**: Reusable KPI summary components calculating enrolled credit hours, overall attendance percentages, and pending submissions.
- **📚 Real-Time Course Progress**: Interactive course completion tracking across enrolled technical modules (e.g., React JS, Python, JavaScript) with color-coded progress bars.
- **🧭 Responsive Navigation Drawer**: Deep-navy sidebar interface providing rapid navigation between Dashboard, Courses, Attendance Logs, and User Profiles.
- **🔍 Quick Search Bar**: Instant header filtering for finding lecture notes, course materials, and institutional announcements.
- **🎨 Component-Driven Design**: Clean modular folder architecture separating reusable UI widgets (\StatCard\, \Navbar\, \Sidebar\) from page views.

---

## 📂 Component Architecture

\\\	ext
STUDENT-DASHBOARD/
├── App.css               # Dashboard layout styles and responsive breakpoints
├── App.jsx               # Primary application view & state manager
├── index.css             # Global reset and typography tokens
├── main.jsx              # React DOM mounting entry point
└── components/
    ├── Navbar.jsx        # Top application header with profile avatar & search
    ├── Sidebar.jsx       # Left navigation menu with route shortcuts
    └── StatCard.jsx      # Reusable metric card with icons & value badges
\\\

---

## 🚀 Local Setup & Installation

### Prerequisites
- **Node.js** (v18.0.0 or higher recommended)
- **npm** (v9.0.0 or higher)

### Steps

1. **Clone the repository:**
   \\\ash
   git clone https://github.com/yvb-t/STUDENT-DASHBOARD.git
   cd STUDENT-DASHBOARD
   \\\

2. **Install dependencies:**
   \\\ash
   npm install
   \\\

3. **Start the development server:**
   \\\ash
   npm run dev
   \\\
   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**D Yuva Raja**
- GitHub: [@yvb-t](https://github.com/yvb-t)