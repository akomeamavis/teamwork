# TeamFlow frontend

The TeamFlow web app is built with React, Vite, and Tailwind CSS.

From this directory, install dependencies and start the development server:

```bash
npm install
npm run dev
```

The frontend uses `http://127.0.0.1:8000` as its API base URL by default. To use another backend, create a `.env.local` file in this directory and set:

```dotenv
VITE_API_BASE_URL=https://your-backend.example.com
```

Other useful commands:

```bash
npm run lint
npm run build
```

For backend setup and full-stack development instructions, see the [project README](../../README.md).
