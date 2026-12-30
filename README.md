# Event Pro — Inter-College Hackathon & Symposium Portal

A responsive, full-stack web platform for managing inter-college hackathons and symposiums with live seat tracking, login-protected per-event schedules, QR entry passes, certificates, and a multi-tab Staff Command Center.

🌐 **Live Site:** [https://vibecodegit-dot.github.io/event-pro/](https://vibecodegit-dot.github.io/event-pro/)  
*(If your project files are inside the nested `event-pro/` folder, use `/event-pro/event-pro/`.)*

---

## Features

### Public Portal (`index.html`)
- Live listing of active inter-college hackathons with **host college**, **individual prize pool**, **date**, **venue**, and **real-time seat availability**
- Live kickoff countdown clock and site-wide announcement banner
- Responsive desktop & mobile navigation with slide-out drawer

### Student Portal (`student.html`)
- Access restricted to **Staff-whitelisted Student Register Numbers**
- First-time account activation, login, and password reset
- **Login-protected schedules** for each individual hackathon
- Track application status (`pending`, `approved`, `rejected`), withdraw pending requests, and unlock QR passes and certificates

### Digital QR Pass & Certificates (`pass.html`, `certificate.html`)
- Generates scannable QR entry passes for approved registrations
- Printable/PDF-ready participation certificates unlocked after verified venue check-in

### Staff Command Center (`admin.html`)
- **Approvals & Check-In:** KPI cards, live per-event seat occupancy bars, search/filter toolbar, bulk approve pending requests, and built-in **HTML5 QR code scanner**
- **Hackathon & Schedule Builder:** Create, edit, clone, toggle live/hidden, and delete events with custom private schedule slots
- **Analytics & Countdown:** College participation leaderboard, per-hackathon CSV exports, and live countdown timer control
- **Student Register Whitelist:** Single and bulk import of authorized Student Register Numbers
- **Staff & Broadcasts:** Issue coordinator `STF-XXXX` accounts and manage the live announcement banner

---

## Tech Stack
- **Frontend:** HTML5, CSS3 (Responsive Glass UI), Vanilla JavaScript
- **Backend & Realtime:** [Supabase](https://supabase.com/) (PostgreSQL + Realtime subscriptions)
- **QR Tools:** `html5-qrcode` (scanner) & `qrcode.js` (pass generator)
- **Hosting:** GitHub Pages

---

## Project Structure

```text
event-pro/
├── css/
│   └── variables.css      # Shared color palette, layout variables & toast styles
├── js/
│   ├── supabase.js        # Supabase client configuration
│   ├── toast.js           # Toast notification helper
│   └── app.js             # Public landing page logic & registration modal
├── index.html             # Public inter-college hackathon portal
├── student.html           # Student login, portal & per-event schedules
├── admin.html             # Multi-tab Staff Command Center
├── pass.html              # Printable QR entry pass
├── certificate.html       # Printable participation certificate
└── README.md
