# ClockIn App

The web client for a **GPS and selfie-verified staff attendance system**. Staff clock in and out from their phone browser: the app captures their location and a live selfie, and an admin dashboard shows who clocked in, where and when.

Backend: [clockin-api](https://github.com/ighoiggueiruesiri/clockin-api) (Laravel).

## Features

- **Staff ID login** with token auth
- **Clock page**: live clock, current on-shift status, and clock in/out buttons that enable only when the action is allowed
- **Selfie capture** in the browser with the device camera (react-webcam)
- **Location capture** with the browser's geolocation
- **Admin dashboard**: paginated attendance records, filter by staff ID and date, and view each clock-in selfie
- Mobile-first layout with Tailwind CSS

## Stack

React · React Router · Axios · react-webcam · Tailwind CSS v4 · Vite · Cloudflare (Wrangler)

## Run it locally

```bash
npm install
echo "VITE_API_BASE_URL=http://localhost:8000/api" > .env
npm run dev
```

Camera and location need HTTPS in production (localhost is fine for development).

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
