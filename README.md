
# Backend (Render Blueprint)
1) Kör Blueprint på Render (denna repo med `render.yaml`).
2) Kör `db/schema.sql` mot databasen (via Render psql eller Supabase SQL editor).
3) Testa: `/health`

Admin-endpoints kräver header `x-admin-key` (env `ADMIN_API_KEY`).
