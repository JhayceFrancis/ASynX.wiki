# Run ASynX on your local system with hot-reload development tools:

```bash
## Clone the repository
git clone https://github.com/JhayceFrancis/ASynX.git
cd ASynX

## Install dependencies
npm install

## Start development server (React + Express)
npm run dev
```
Open `http://localhost:3000` in your browser.

---

# 📜 Available Scripts

- `npm run dev` - Start local development server with Vite middleware.
- `npm run build` - Compile React frontend and bundle Express server into `dist/`.
- `npm start` - Launch bundled production Node server (`dist/server.cjs`).
- `npm run build:exe` - Generate standalone Windows `.exe` installer.
- `npm run lint` - Perform TypeScript type validation.