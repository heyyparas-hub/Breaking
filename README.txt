Ultra-simple Poster API (for n8n)

Endpoints
1) POST /generate
   JSON: { "headline": "...", "sub": "...", "body": "...", "bg": "(optional URL or file)", "fontUrl": "(optional TTF URL)" }
   Response: { "url": "https://.../public/<file>.png", "filename": "..." }

2) GET /health -> "ok"

Quick Local Run
1) Put your template image as o.png in this folder.
2) npm i
3) npm start
4) curl -X POST http://localhost:3000/generate -H "Content-Type: application/json" -d '{"headline":"...","sub":"...","body":"..."}'

n8n Usage
Use HTTP Request node (POST JSON) to /generate and take the "url" to send image to Telegram/WhatsApp etc.

Deploy (Render/Railway - shortest path)
- Push these three files to a Git repo (server.mjs, package.json, README).
- Create a new Web Service, build with "npm i", start with "npm start".
- Set env PUBLIC_BASE_URL to your service URL (e.g., https://yourapp.onrender.com).
- Upload o.png into the repo.
