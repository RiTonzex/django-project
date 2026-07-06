"# Django Project

## Vercel Deployment Guide

### Prerequisites
- Vercel account (https://vercel.com)
- GitHub account with this repository

### Setup Steps

#### 1. Install Dependencies Locally
```bash
pip install -r requirements.txt
```

#### 2. Create Environment Variables
Create a `.env` file in the project root (copy from `.env.example`):
```bash
cp .env.example .env
```

Fill in your values:
- `SECRET_KEY`: A secure random key for Django
- `DEBUG`: Set to `False` for production
- `ALLOWED_HOSTS`: Your Vercel domain (e.g., `yourdomain.vercel.app`)

#### 3. Deploy to Vercel

**Option A: Using Vercel Dashboard**
1. Go to https://vercel.com/new
2. Select "Other" or connect your GitHub repository
3. Configure project settings:
   - Framework: `Other`
   - Build Command: `python manage.py migrate`
   - Output Directory: Leave empty
4. Add Environment Variables:
   - `SECRET_KEY`: Your Django secret key
   - `DEBUG`: `False`
   - `ALLOWED_HOSTS`: Your Vercel domain
5. Click "Deploy"

**Option B: Using Vercel CLI**
```bash
npm install -g vercel
vercel login
vercel
```

Follow the prompts and add environment variables through the Vercel dashboard.

### Environment Variables for Production

Set these in Vercel Project Settings > Environment Variables:

- **SECRET_KEY**: Generate a secure key
- **DEBUG**: `False`
- **ALLOWED_HOSTS**: Your Vercel domain and custom domain if applicable

Generate a secure SECRET_KEY:
```python
from django.core.management.utils import get_random_secret_key
print(get_random_secret_key())
```

### Database Configuration

Currently using SQLite. For production, consider:
- **PostgreSQL** (recommended): Use a managed service like AWS RDS or Heroku Postgres
- **MySQL**: Similar alternatives available

Update `DATABASES` in `settings.py` if using a different database.

### Static Files

Static files are handled by WhiteNoise. Ensure CSS, JS, and images are in:
- `static/` directory (for development)
- Collected automatically during deployment

### Troubleshooting

**Issue: "ModuleNotFoundError"**
- Ensure all packages are in `requirements.txt`
- Reinstall: `pip install -r requirements.txt`

**Issue: "SECRET_KEY not set"**
- Add `SECRET_KEY` environment variable in Vercel dashboard

**Issue: Database migration failures**
- For serverless, you may need to use managed database services
- Update connection string in DATABASES settings

### Development Locally

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Apply migrations
python manage.py migrate

# Run development server
python manage.py runserver
```

### Production Checklist

- [ ] Set `DEBUG = False` (via environment variable)
- [ ] Generate secure `SECRET_KEY`
- [ ] Configure `ALLOWED_HOSTS` with your domain
- [ ] Set up proper database (not SQLite for production)
- [ ] Configure static file serving
- [ ] Enable HTTPS
- [ ] Review security settings: `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`" 
