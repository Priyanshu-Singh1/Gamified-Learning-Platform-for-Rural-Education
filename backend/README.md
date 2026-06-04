# Backend Deployment

This backend is an Express/Node.js API designed for deployment on Railway or any Node-compatible host.

## Railway deployment steps

1. Create a Railway project and connect your GitHub repository.
2. Add a new service using the `backend/` folder as the deployment root.
3. Railway should detect Node.js automatically.
4. Configure environment variables:
   - `MONGO_URI`
   - `JWT_SECRET`
   - `ACCESS_TOKEN_EXPIRES=15m`
   - `REFRESH_TOKEN_EXPIRES=30d`
   - `BCRYPT_ROUNDS=10`
   - `NODE_ENV=production`
   - `CORS_ORIGINS` (optional)
5. Use the default start command: `npm start`.

## CORS configuration

The backend reads `CORS_ORIGINS` from the environment. Use a comma-separated list of allowed frontend origins.

Example:

`http://localhost:5173,https://your-frontend.vercel.app`

## Notes

- Railway provides `PORT` automatically.
- The backend exposes its API under `/api`.
- The frontend must use `VITE_API_BASE_URL=https://<your-backend-url>/api`.
