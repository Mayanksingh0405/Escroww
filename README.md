# Escrow

A secure escrow platform that holds funds in escrow until delivery is approved—protecting both buyers and sellers for remote and freelance work.

## Quick Start

1. Clone the repo:
   git clone <repository_url>
   cd Escrow

2. Install dependencies:
   npm install

3. Configure environment:
   - Create a `.env` at the project root. Example:
     PORT=3000
     JWT_SECRET=your_jwt_secret
     DATABASE_URL=postgres://user:pass@localhost:5432/escrow

4. Setup database (if provided scripts exist):
   node setup-auth-database.js || echo "Run your DB setup as needed"
   node setup-database.js || echo "Run your DB setup as needed"

5. Run the app:
   # Backend
   npm run start
   # Frontend (in a separate terminal)
   npm run dev

## Useful Scripts

- `npm install` — install dependencies
- `npm run start` — start backend server
- `npm run dev` — start frontend dev server
- `npm run revert-mock-orders` — populate or reset mock orders for testing

## Tech Stack

- Frontend: React, Vite, TailwindCSS
- Backend: Node.js, Express
- Database: PostgreSQL (Sequelize)
- Auth: JWT, bcrypt

## Contributing

Contributions welcome. Open issues or PRs with clear descriptions and tests where applicable.

## License

Specify your license here (e.g., MIT).
