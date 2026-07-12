# FullerQC

A full-stack application with Python (FastAPI) backend and React frontend, deployed on Vercel.

## Project Structure

```
FullerQC/
├── api/                    # Python backend (Vercel)
│   ├── index.py           # Main entry point
│   ├── requirements.txt   # Python dependencies
│   ├── models/            # Data models
│   ├── routes/            # API routes
│   └── utils/             # Utility functions
├── frontend/              # React frontend (Vite)
│   ├── src/
│   ├── public/
│   └── package.json
├── vercel.json            # Vercel configuration
└── README.md
```

## Development

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd api
pip install -r requirements.txt
uvicorn index:app --reload
```

## Deployment

This project is configured for Vercel deployment. Connect your repository to Vercel for automatic deployments.
