# Admin Dashboard — Angular

A feature-rich admin dashboard built with Angular 16, Angular Material, and REST API integration. Includes role-based access control, data visualization, and 80%+ Jasmine unit test coverage.

![Angular](https://img.shields.io/badge/Angular-16-red?style=for-the-badge&logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![Angular Material](https://img.shields.io/badge/Angular_Material-UI-orange?style=for-the-badge)
![Jasmine](https://img.shields.io/badge/Jasmine-Unit_Tests-green?style=for-the-badge)

---

## 🚀 Features

- 📊 Data visualization widgets and sortable tables
- 👥 Role-Based Access Control (Admin / Manager / Viewer)
- 🔄 REST API integration with RxJS error handling
- ⏳ Loading state management with skeleton screens
- ✅ 80%+ unit test coverage using Jasmine
- 🌐 Cross-browser compatible (Chrome, Firefox, Safari, Edge)
- 📱 Fully responsive with Angular Material components

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Angular 16 | Frontend Framework |
| TypeScript | Programming Language |
| Angular Material | UI Component Library |
| RxJS | Async & Error Handling |
| REST APIs | Data Integration |
| Jasmine | Unit Testing |
| Git | Version Control |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── core/
│   │   ├── guards/           # RBAC Route Guards
│   │   ├── interceptors/     # HTTP Interceptors
│   │   └── services/         # Shared Services
│   ├── modules/
│   │   ├── dashboard/        # Main Dashboard
│   │   ├── users/            # User Management
│   │   ├── reports/          # Reports & Analytics
│   │   └── settings/         # App Settings
│   └── shared/
│       ├── components/       # Reusable UI Components
│       │   ├── data-table/
│       │   ├── chart-widget/
│       │   └── stat-card/
│       └── directives/       # Custom Directives
└── assets/
```

---

## 👥 Role-Based Access Control

| Feature | Admin | Manager | Viewer |
|---|---|---|---|
| View Dashboard | ✅ | ✅ | ✅ |
| Manage Users | ✅ | ❌ | ❌ |
| Export Reports | ✅ | ✅ | ❌ |
| Edit Settings | ✅ | ❌ | ❌ |

---

## 🧪 Test Coverage

```
Statements   : 82.4%
Branches     : 78.1%
Functions    : 85.6%
Lines        : 83.2%
```

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/vikashini-v/admin-dashboard-angular.git

# Navigate to project directory
cd admin-dashboard-angular

# Install dependencies
npm install

# Run the application
ng serve

# Navigate to
http://localhost:4200
```

---

## 🧪 Running Tests

```bash
# Unit tests
ng test

# Code coverage
ng test --code-coverage
```

---

## 🌐 Browser Compatibility

| Browser | Status |
|---|---|
| Chrome | ✅ |
| Firefox | ✅ |
| Safari | ✅ |
| Edge | ✅ |

---

## 👩‍💻 Developer

**Vikashini V**
- 📧 vikhashinivenkat@gmail.com
- 🔗 [LinkedIn](https://linkedin.com/in/vikashini-v-297405236)
- 📍 Chennai, Tamil Nadu
