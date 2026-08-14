Package ASynX into a native Windows executable (`.exe`) installer using Electron and NSIS:

```bash
# Clone and enter directory
git clone https://github.com/JhayceFrancis/ASynX.git
cd ASynX

# Install dependencies
npm install

# Build frontend, server bundle, and package NSIS installer
npm run build:exe
```
The generated setup file will be created in the `release/` directory (e.g., `release/ASynX Setup 2.4.0-beta.1.exe`).

Execute generated setup file. 
[Next: Run the setup](https://github.com/JhayceFrancis/ASynX/wiki/Windows-App-Release-Installation#2-run-the-setup)

---

# 📜 Available Scripts

- `npm run dev` - Start local development server with Vite middleware.
- `npm run build` - Compile React frontend and bundle Express server into `dist/`.
- `npm start` - Launch bundled production Node server (`dist/server.cjs`).
- `npm run build:exe` - Generate standalone Windows `.exe` installer.
- `npm run lint` - Perform TypeScript type validation.