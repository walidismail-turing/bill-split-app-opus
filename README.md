# SplitWise - Bill Splitting App

A beautiful and intuitive bill splitting application built with Svelte 5 and Django REST Framework.

![SplitWise](https://img.shields.io/badge/SplitWise-Bill%20Splitting-667eea)

## Features

- ✨ **Add Bill Items** - Enter items with name, price, and quantity
- 👥 **Multiple Participants** - Add as many people as needed with colored avatars
- 💰 **Flexible Tip Options** - Support for percentage or fixed amount tips
- 📊 **Smart Splitting** - Assign items to specific people or split equally
- 📱 **Responsive Design** - Works beautifully on desktop and mobile
- 🔗 **Shareable Bills** - Share bill links with friends
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations

## Tech Stack

### Frontend
- **Svelte 5** with runes for reactive state management
- **SvelteKit** for routing and SSR
- **TypeScript** for type safety
- **CSS** with modern features (gradients, animations)

### Backend
- **Django 5** with Django REST Framework
- **PostgreSQL** for data persistence
- **Gunicorn** for production server
- **WhiteNoise** for static file serving

## Project Structure

```
├── frontend/                 # Svelte 5 frontend
│   ├── src/
│   │   ├── lib/
│   │   │   ├── api/         # API client
│   │   │   ├── components/  # UI components
│   │   │   ├── stores/      # State management
│   │   │   └── types/       # TypeScript types
│   │   └── routes/          # SvelteKit pages
│   ├── Dockerfile
│   └── package.json
│
├── backend/                  # Django DRF backend
│   ├── billsplit/           # Main app
│   │   ├── models.py        # Data models
│   │   ├── serializers.py   # DRF serializers
│   │   ├── views.py         # API views
│   │   └── urls.py          # URL routing
│   ├── config/              # Django settings
│   ├── Dockerfile
│   └── requirements.txt
│
└── docker-compose.yml       # Local development setup
```

## Getting Started

### Prerequisites

- Node.js 20+
- Python 3.12+
- PostgreSQL 16+ (or Docker)

### Local Development

#### Using Docker Compose (Recommended)

```bash
# Start all services
docker-compose up --build

# Frontend: http://localhost:3000
# Backend API: http://localhost:8000/api
```

#### Manual Setup

**Backend:**

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start development server
python manage.py runserver
```

**Frontend:**

```bash
cd frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:8000/api" > .env

# Start development server
npm run dev
```

## API Endpoints

### Bills
- `GET /api/bills/` - List all bills
- `POST /api/bills/` - Create a new bill
- `GET /api/bills/{id}/` - Get bill details
- `PATCH /api/bills/{id}/` - Update bill
- `DELETE /api/bills/{id}/` - Delete bill
- `GET /api/bills/{id}/summary/` - Get split summary

### Participants
- `GET /api/bills/{id}/participants/` - List participants
- `POST /api/bills/{id}/participants/` - Add participant
- `DELETE /api/bills/{id}/participants/{id}/` - Remove participant

### Items
- `GET /api/bills/{id}/items/` - List bill items
- `POST /api/bills/{id}/items/` - Add item
- `PATCH /api/bills/{id}/items/{id}/` - Update item
- `DELETE /api/bills/{id}/items/{id}/` - Delete item
- `POST /api/bills/{id}/items/{id}/split_equally/` - Split item equally
- `POST /api/bills/{id}/items/{id}/update_splits/` - Update item splits

## Deployment to GCP Cloud Run

### Backend

```bash
cd backend

# Build and push to GCR
gcloud builds submit --tag gcr.io/YOUR_PROJECT/billsplit-api

# Deploy to Cloud Run
gcloud run deploy billsplit-api \
  --image gcr.io/YOUR_PROJECT/billsplit-api \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars "DEBUG=False,SECRET_KEY=your-secret-key,DATABASE_URL=your-postgres-url,ALLOWED_HOSTS=your-domain.run.app,CORS_ALLOWED_ORIGINS=https://your-frontend.run.app"
```

### Frontend

```bash
cd frontend

# Build and push to GCR
gcloud builds submit --tag gcr.io/YOUR_PROJECT/billsplit-frontend \
  --build-arg VITE_API_URL=https://your-api.run.app/api

# Deploy to Cloud Run
gcloud run deploy billsplit-frontend \
  --image gcr.io/YOUR_PROJECT/billsplit-frontend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars "ORIGIN=https://your-frontend.run.app"
```

### Cloud SQL Setup (PostgreSQL)

```bash
# Create Cloud SQL instance
gcloud sql instances create billsplit-db \
  --database-version=POSTGRES_16 \
  --tier=db-f1-micro \
  --region=us-central1

# Create database
gcloud sql databases create billsplit --instance=billsplit-db

# Create user
gcloud sql users create billsplit-user \
  --instance=billsplit-db \
  --password=your-secure-password
```

## Environment Variables

### Backend
| Variable | Description | Default |
|----------|-------------|---------|
| `SECRET_KEY` | Django secret key | Required |
| `DEBUG` | Enable debug mode | `False` |
| `ALLOWED_HOSTS` | Comma-separated hosts | `localhost` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated origins | `http://localhost:5173` |
| `DATABASE_URL` | PostgreSQL connection URL | - |
| `DB_NAME` | Database name | `billsplit` |
| `DB_USER` | Database user | `postgres` |
| `DB_PASSWORD` | Database password | `postgres` |
| `DB_HOST` | Database host | `localhost` |
| `DB_PORT` | Database port | `5432` |

### Frontend
| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API URL | `http://localhost:8000/api` |
| `ORIGIN` | App origin for CSRF | Required in production |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

MIT License - feel free to use this for your own projects!
