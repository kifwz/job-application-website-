# Job Board Platform

A modern full-stack job application platform for connecting employers with job seekers.

## Features

### For Job Seekers
- Browse and search job listings
- Filter jobs by category, type, and location
- View detailed job descriptions
- Submit applications with resume upload
- Track application status
- User authentication and profile management

### For Employers
- Post and manage job listings
- Review and manage applications
- Update application status
- Admin dashboard with analytics
- Bulk application management

## Tech Stack

### Frontend
- **Framework**: Next.js 16 with React 19
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **State Management**: SWR for data fetching
- **Language**: TypeScript

### Backend
- **Framework**: Django 5.0
- **API**: Django REST Framework
- **Authentication**: Token-based authentication
- **Database**: SQLite (upgradeable to PostgreSQL/MySQL)
- **File Storage**: Local storage (upgradeable to S3)

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+
- pip

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create superuser:
```bash
python manage.py createsuperuser
```

6. Start Django server:
```bash
python manage.py runserver
```

Backend runs at `http://localhost:8000`

### Frontend Setup

1. Install dependencies:
```bash
npm install
```

2. Configure environment:
Create `.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

3. Start development server:
```bash
npm run dev
```

Frontend runs at `http://localhost:3000`

## Project Structure

```
/
├── backend/
│   ├── jobsite/              # Django settings
│   ├── jobs/                 # Jobs application
│   │   ├── models.py         # Data models
│   │   ├── serializers.py    # API serializers
│   │   ├── views.py          # API views
│   │   └── urls.py           # API routes
│   └── manage.py
├── app/                      # Next.js pages
│   ├── page.tsx              # Homepage
│   ├── jobs/                 # Job listings
│   ├── auth/                 # Authentication
│   ├── admin/                # Admin dashboard
│   └── applications/         # Application tracking
├── components/               # React components
│   ├── ui/                   # UI components
│   ├── admin/                # Admin components
│   └── auth-guard.tsx        # Route protection
└── lib/                      # Utilities
    ├── api.ts                # API client
    └── auth.ts               # Auth helpers
```

## API Endpoints

### Authentication
- `POST /api/auth/register/` - Register
- `POST /api/auth/login/` - Login
- `POST /api/auth/logout/` - Logout
- `GET /api/auth/user/` - Get current user

### Jobs
- `GET /api/jobs/` - List jobs
- `POST /api/jobs/` - Create job
- `GET /api/jobs/{id}/` - Job details
- `PUT /api/jobs/{id}/` - Update job
- `DELETE /api/jobs/{id}/` - Delete job

### Applications
- `GET /api/applications/` - List applications
- `POST /api/applications/` - Submit application
- `PATCH /api/applications/{id}/update_status/` - Update status

### Categories
- `GET /api/categories/` - List categories

## Database Schema

### Job Model
- Title, company, location
- Job type, experience level
- Salary range
- Description, requirements, responsibilities
- Benefits, application deadline

### Application Model
- Job reference
- Applicant information
- Resume upload
- Cover letter
- Status tracking

### Profile Model
- User type (job seeker/employer)
- Company information
- Contact details

## Admin Panel

Django admin available at `http://localhost:8000/admin`

Features:
- User management
- Job category management
- Job and application review
- Content moderation

## Deployment

### Backend
- Deploy to Railway, Heroku, or AWS
- Switch to PostgreSQL for production
- Configure CORS for frontend domain
- Set up static file serving

### Frontend
- Deploy to any platform supporting Next.js
- Update `NEXT_PUBLIC_API_URL` environment variable
- Configure authentication flow

## License

MIT

## Author

Job Board Platform - Professional recruitment solution
