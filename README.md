# Onebox - Email 

## Quick start (local)

1. Start Elasticsearch:
   ```bash
   docker-compose up -d
   ```

2. Backend:
   ```bash
   cd backend
   cp .env.example .env
   # edit backend/.env to fill keys (OPENAI_API_KEY, IMAP accounts, etc.)
   npm install
   npm run dev
   ```

3. Frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   # open http://localhost:3000
   ```
