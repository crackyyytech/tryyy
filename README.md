# FoodKart

FoodKart is a full-stack food ordering application with a React/Vite customer experience, an Express API, Prisma data access, PostgreSQL storage, JWT authentication, admin management, and Vercel deployment support.

> Repository note: this project is currently hosted as `tryyy`. For a more professional GitHub profile, rename the repository to `foodkart` or `food-ordering-app` in GitHub settings.

## Highlights

- Customer menu browsing with category, food type, search, sort, and detail views
- Persistent cart with quantity controls and checkout flow
- User authentication with JWT and password hashing
- Order history and order-status tracking
- Admin dashboard for foods, orders, users, revenue, and status updates
- Image upload support through Vercel Blob or external URLs
- Prisma migrations and seed data for repeatable setup

## Tech Stack

| Area | Tools |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express, Vercel Functions |
| Database | PostgreSQL, Prisma ORM |
| Auth | JWT, bcryptjs |
| Storage | Vercel Blob |
| Deployment | Vercel |

## Architecture

```text
React/Vite client
  -> Axios API service
  -> Express API on Vercel Functions
  -> Prisma ORM
  -> PostgreSQL database

Admin routes
  -> Protected dashboard
  -> Food, order, and user management
```

## Local Setup

```bash
git clone https://github.com/crackyyytech/tryyy.git
cd tryyy
npm install
cp .env.example .env
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
```

Run the API and frontend in separate terminals:

```bash
npm run server
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

```env
DATABASE_URL=postgresql://...
JWT_SECRET=replace-with-a-long-random-secret
BLOB_READ_WRITE_TOKEN=vercel_blob_rw_...
VITE_API_BASE_URL=/api
```

## Demo Accounts

These accounts are seeded for local demo use only.

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@foodkart.com | Admin@123 |
| User | user@foodkart.com | User@123 |

## Quality Notes

- Keep secrets in `.env` and Vercel environment variables only.
- Run Prisma migrations before deploying production changes.
- Use pull requests for feature work so screenshots, test notes, and review context are visible.

## Roadmap

- Add payment provider integration
- Add automated API tests for auth, cart, order, and admin flows
- Add screenshots or a short demo GIF
- Rename the repository from `tryyy` to a product-focused name

## License

MIT
