# 🏗️ Rachnova Projects — Full-Stack MERN Website

A complete, production-ready MERN stack website for **Rachnova Projects** — a professional portfolio and business showcase platform for engineering and construction.

---

## 📁 Project Structure

```
rachnova-projects/
├── backend/                # Node.js + Express API
│   ├── config/             # DB + Cloudinary config
│   ├── middleware/         # JWT auth middleware
│   ├── models/             # MongoDB models
│   ├── routes/             # REST API routes
│   ├── utils/              # Seed script
│   ├── uploads/            # Local file uploads (auto-created)
│   ├── server.js           # Main server entry
│   ├── .env.example        # Environment variables template
│   └── package.json
│
└── frontend/               # React + Vite + Tailwind CSS
    ├── src/
    │   ├── components/
    │   │   ├── admin/      # Admin UI components
    │   │   └── public/     # Public UI components
    │   ├── context/        # Auth + Site context providers
    │   ├── pages/
    │   │   ├── admin/      # All admin pages
    │   │   └── public/     # All public pages
    │   ├── utils/          # API utility (axios)
    │   ├── App.jsx         # Routes
    │   ├── main.jsx        # Entry point
    │   └── index.css       # Global styles + Tailwind
    └── package.json
```

---

## 🚀 Quick Setup

### Prerequisites
- Node.js v18+
- MongoDB (local or MongoDB Atlas)
- Git

---

### Step 1 — Clone & Install

```bash
# Backend
cd rachnova-projects/backend
npm install

# Frontend
cd ../frontend
npm install
```

---

### Step 2 — Configure Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env` with your values:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/rachnova_projects

# Generate a strong random string for JWT:
JWT_SECRET=your_super_secret_key_here_min_32_chars

# Cloudinary (get free account at cloudinary.com)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Admin credentials
ADMIN_EMAIL=admin@rachnovaprojects.com
ADMIN_PASSWORD=Admin@2024Rachnova

CLIENT_URL=http://localhost:5173
```

> **Note:** If you don't set up Cloudinary, images will be stored locally in the `uploads/` folder. Cloudinary is recommended for production.

---

### Step 3 — Seed Database

```bash
cd backend
npm run seed
```

This creates:
- Admin account
- Default home/about content
- Site settings
- Sample services, education, achievements

---

### Step 4 — Run Development Servers

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# Runs on http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
# Runs on http://localhost:5173
```

---

## 🌐 URLs

| URL | Description |
|-----|-------------|
| `http://localhost:5173` | Public website |
| `http://localhost:5173/admin/login` | Admin login |
| `http://localhost:5173/admin/dashboard` | Admin dashboard |
| `http://localhost:5000/api/health` | API health check |

---

## 🔐 Admin Login

```
Email:    admin@rachnovaprojects.com
Password: Admin@2024Rachnova
```

> **Change these** after first login in Site Settings → Admin Profile

---

## 📋 Admin Panel Sections

| Section | URL |
|---------|-----|
| Dashboard | `/admin/dashboard` |
| Home Content | `/admin/home` |
| About Content | `/admin/about` |
| Portfolio | `/admin/portfolio` |
| Completed Projects | `/admin/completed-projects` |
| Ongoing Projects | `/admin/ongoing-projects` |
| Upcoming Projects | `/admin/upcoming-projects` |
| Services | `/admin/services` |
| Education | `/admin/education` |
| Achievements | `/admin/achievements` |
| Gallery | `/admin/gallery` |
| Testimonials | `/admin/testimonials` |
| Messages | `/admin/messages` |
| Site Settings | `/admin/settings` |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS |
| Routing | React Router v6 |
| State | Context API |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JWT + bcrypt |
| Images | Cloudinary / Multer |
| Fonts | Bebas Neue, DM Sans, Playfair Display |
| Icons | Lucide React |
| Toasts | React Hot Toast |

---

## 🏭 Production Deployment

### Backend (e.g., Railway, Render, VPS)

```bash
cd backend
npm start
```

Set all environment variables on your hosting platform.

### Frontend (e.g., Vercel, Netlify)

```bash
cd frontend
npm run build
# Upload dist/ folder
```

Update `vite.config.js` proxy to point to your live API URL, or set `VITE_API_URL` environment variable and update `src/utils/api.js`.

### MongoDB Atlas (Production DB)
Replace `MONGODB_URI` in `.env` with your Atlas connection string.

---

## 📦 API Endpoints Reference

### Auth
- `POST /api/auth/login` — Admin login
- `GET /api/auth/me` — Get current admin
- `PUT /api/auth/change-password` — Change password

### Content (Public)
- `GET /api/content/home` — Home content
- `GET /api/content/about` — About content
- `GET /api/content/settings` — Site settings

### Projects (Public GET, Admin POST/PUT/DELETE)
- `/api/portfolio` — Portfolio items
- `/api/projects/completed` — Completed projects
- `/api/projects/ongoing` — Ongoing projects
- `/api/projects/upcoming` — Upcoming projects

### Other Sections
- `/api/services` — Services
- `/api/education` — Education records
- `/api/achievements` — Achievements
- `/api/gallery` — Gallery images
- `/api/testimonials` — Testimonials
- `POST /api/contact` — Submit contact form (public)
- `GET /api/contact/messages` — View messages (admin only)

### Dashboard
- `GET /api/content/stats` — Dashboard statistics (admin only)

---

## 🎨 Design System

- **Primary Color:** Orange (`#f97316`)
- **Background:** Near-black (`#0c0c0c`)
- **Display Font:** Bebas Neue (headings)
- **Body Font:** DM Sans
- **Accent Font:** Playfair Display (italic)
- **Theme:** Industrial / Engineering / Premium Dark

---

## 📝 Notes

1. **No public registration** — Only one admin account exists
2. **Images** — Upload via admin panel; stored in Cloudinary or local `uploads/`
3. **Contact form** — Messages stored in MongoDB, viewable in admin dashboard
4. **All content is dynamic** — Nothing is hardcoded; everything comes from the database
5. **JWT tokens** expire in 7 days by default (configurable in `.env`)

---

## 🆘 Troubleshooting

**MongoDB connection fails:**
- Ensure MongoDB is running: `mongod` or check Atlas connection string

**Image uploads fail:**
- Check Cloudinary credentials in `.env`
- Or ensure `uploads/` directory has write permissions

**Admin login fails:**
- Run `npm run seed` to create admin account
- Check ADMIN_EMAIL and ADMIN_PASSWORD in `.env`

**Port already in use:**
- Change PORT in `.env` (backend) or port in `vite.config.js` (frontend)

---

Built with ♦ precision for Rachnova Projects
