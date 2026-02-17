# 🍔 Food Delivery App — Frontend

Customer-facing frontend for the Food Delivery application, built with **React** + **Vite**.

## 🚀 Deployment (Vercel)

### Environment Variables

Set this in the **Vercel dashboard** → Settings → Environment Variables:

| Variable | Description |
|---|---|
| `VITE_BACKEND_URL` | Deployed backend URL (e.g. `https://food-del-backend.onrender.com`) |

### Deploy Steps

1. Import this repo on [Vercel](https://vercel.com) → **Add New Project**
2. Framework Preset: **Vite**
3. Add the environment variable listed above
4. Deploy!

> SPA routing is handled via `vercel.json` — all routes redirect to `index.html`.

## 🛠️ Local Development

```bash
npm install
npm run dev
```

Create a `.env` file:
```env
VITE_BACKEND_URL=http://localhost:4000
```

## 🔗 Related Repos

- **Backend:** [food-del-backend](https://github.com/Govind-Soni1/food-del-backend)
- **Admin Panel:** [food-del-admin](https://github.com/Govind-Soni1/food-del-admin)
