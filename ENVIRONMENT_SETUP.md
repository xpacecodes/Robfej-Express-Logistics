# Environment Setup Guide

This guide walks through setting up all required environment variables and services for Robfej Logistics.

## Backend Environment (.env)

### 1. Create the `.env` file

In the `backend/` directory, create a `.env` file:

```bash
# Navigation
cd backend

# Copy template (if exists)
cp .env.example .env
```

### 2. Required Variables

#### Server Configuration

```env
NODE_ENV=development
PORT=5000
```

**Details:**
- `NODE_ENV`: Set to `development` for dev, `production` for prod
- `PORT`: Server port (default: 5000)

#### Database Configuration

**Option A: Local MongoDB (Docker)**

```env
MONGODB_URI=mongodb://admin:robfej123@localhost:27017/robfej_logistics?authSource=admin
```

**Option B: MongoDB Atlas (Cloud)**

1. Go to [MongoDB Atlas](https://cloud.mongodb.com)
2. Create free account and cluster
3. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/robfej_logistics?retryWrites=true&w=majority`

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/robfej_logistics?retryWrites=true&w=majority
```

#### Stripe Configuration (Payments)

1. Go to [Stripe Dashboard](https://dashboard.stripe.com)
2. Navigate to Developers → API Keys
3. Copy Secret Key

```env
STRIPE_SECRET_KEY=sk_live_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
```

**Test Keys (Development):**
- Public Key: `pk_test_xxxxx`
- Secret Key: `sk_test_xxxxx`

**Test Card Numbers:**
- Visa: `4242 4242 4242 4242`
- Mastercard: `5555 5555 5555 4444`
- Amex: `3782 822463 10005`

#### Twilio Configuration (SMS)

1. Go to [Twilio Console](https://www.twilio.com/console)
2. Find Account SID and Auth Token
3. Get or purchase a phone number

```env
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890
```

**Cost:** $0.0075 per SMS (approximate)

#### SendGrid Configuration (Email)

1. Go to [SendGrid Dashboard](https://app.sendgrid.com)
2. Create API Key: Settings → API Keys → Create Key
3. Verify Sender Email

```env
SENDGRID_API_KEY=SG.xxxxx
FROM_EMAIL=noreply@robfej.com
```

**Note:** Free tier allows 100 emails/day

#### JWT Configuration

```env
JWT_SECRET=your-super-secret-key-change-in-production
```

**Generate secure secret:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

#### CORS Configuration

```env
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000,https://admin.robfej.com
```

### 3. Complete `.env` Template

```env
# ============ SERVER ============
NODE_ENV=development
PORT=5000

# ============ DATABASE ============
MONGODB_URI=mongodb://admin:robfej123@localhost:27017/robfej_logistics?authSource=admin

# ============ STRIPE (Payments) ============
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_test_xxxxx

# ============ TWILIO (SMS) ============
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

# ============ SENDGRID (Email) ============
SENDGRID_API_KEY=SG.xxxxx
FROM_EMAIL=noreply@robfej.com

# ============ SECURITY ============
JWT_SECRET=change-this-to-a-secure-random-value

# ============ CORS ============
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
```

## Frontend Environment (admin-dashboard)

### Create `.env.local`

In the `admin-dashboard/` directory:

```env
VITE_API_BASE=http://localhost:5000
VITE_GOOGLE_MAPS_KEY=AIzaSyxxxxxx
```

**VITE_API_BASE:** Backend API URL
- Development: `http://localhost:5000`
- Production: `https://api.robfej.com`

**VITE_GOOGLE_MAPS_KEY:**
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create project
3. Enable Maps JavaScript API
4. Create API Key (Credentials)
5. Restrict to websites (add your domain)

## Service Setup

### MongoDB

#### Local with Docker

```bash
# Start MongoDB container
docker run -d \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=robfej123 \
  mongo:6

# Connect via MongoDB Compass
# Connection String: mongodb://admin:robfej123@localhost:27017
```

#### MongoDB Atlas (Recommended for Production)

1. Create free account at [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
2. Create cluster (free tier available)
3. Create database user
4. Add your IP to whitelist
5. Copy connection string

### Stripe Setup

1. Create account at [stripe.com](https://stripe.com)
2. Complete identity verification
3. Enable test mode (toggle in top-right)
4. Copy test keys

**Integration Checklist:**
- [ ] Backend has STRIPE_SECRET_KEY in .env
- [ ] Frontend has payment form component
- [ ] Webhook endpoint configured (/api/webhooks/stripe)
- [ ] Test payment with test card

### Twilio Setup

1. Create account at [twilio.com](https://www.twilio.com)
2. Verify phone number
3. Buy a Twilio phone number (optional, starts $1/month)
4. Get Account SID and Auth Token from Console

**Integration Checklist:**
- [ ] Backend has TWILIO credentials in .env
- [ ] TWILIO_PHONE_NUMBER set
- [ ] Test SMS delivery to your phone
- [ ] Monitor message delivery in Twilio Console

### SendGrid Setup

1. Create account at [sendgrid.com](https://sendgrid.com)
2. Verify sender email
3. Create API Key
4. Add to .env

**Integration Checklist:**
- [ ] Backend has SENDGRID_API_KEY in .env
- [ ] FROM_EMAIL verified in SendGrid
- [ ] Test email delivery
- [ ] Monitor delivery logs in SendGrid Dashboard

## Docker Environment

### Create `.env` for docker-compose

At project root:

```env
# MongoDB
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=robfej123
MONGODB_URI=mongodb://admin:robfej123@mongodb:27017/robfej_logistics?authSource=admin

# Stripe
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_test_xxxxx

# Twilio
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

# SendGrid
SENDGRID_API_KEY=SG.xxxxx
FROM_EMAIL=noreply@robfej.com

# JWT
JWT_SECRET=your-secret-key

# CORS
ALLOWED_ORIGINS=http://localhost:5173,http://admin.local
```

## Verification Checklist

### Backend

```bash
# Install dependencies
cd backend
npm install

# Check .env is present
ls -la .env

# Verify environment variables are loaded
node -e "require('dotenv').config(); console.log('PORT:', process.env.PORT)"

# Start server
npm start

# Test health endpoint
curl http://localhost:5000/health
```

### Frontend

```bash
# Install dependencies
cd admin-dashboard
npm install

# Check .env.local is present
ls -la .env.local

# Start dev server
npm run dev

# Access http://localhost:5173
```

### Services

```bash
# Test MongoDB connection
mongosh "mongodb://admin:robfej123@localhost:27017" -u admin

# Test Stripe API
curl https://api.stripe.com/v1/account \
  -u "sk_test_xxxxx:"

# Test Twilio API
curl "https://api.twilio.com/2010-04-01/Accounts/ACxxxxx/SMS/Messages" \
  -u "ACxxxxx:auth_token"

# Test SendGrid API
curl --request GET \
  --url https://api.sendgrid.com/v3/mail/validate \
  --header 'Authorization: Bearer SG.xxxxx'
```

## Production Environment Setup

### Required Changes

```env
# Server
NODE_ENV=production
PORT=5000

# Database - Use MongoDB Atlas or self-hosted
MONGODB_URI=mongodb+srv://prod_user:secure_password@cluster.mongodb.net/robfej_prod

# Use LIVE Stripe keys
STRIPE_SECRET_KEY=sk_live_xxxxx  # NOT sk_test_

# Update phone numbers
TWILIO_PHONE_NUMBER=+1234567890
FROM_EMAIL=noreply@robfej.com

# Secure JWT secret
JWT_SECRET=use-cryptographically-secure-random-value

# Update CORS origins
ALLOWED_ORIGINS=https://admin.robfej.com,https://app.robfej.com

# Disable console logs
LOG_LEVEL=error
```

### Security Checklist

- [ ] All .env files listed in .gitignore
- [ ] No secrets in code or Git history
- [ ] HTTPS enabled (SSL/TLS)
- [ ] Firewall rules configured
- [ ] Rate limiting enabled
- [ ] Input validation implemented
- [ ] CORS properly restricted
- [ ] Database credentials rotated monthly
- [ ] API keys rotated quarterly
- [ ] Monitoring/logging configured

## Troubleshooting

### MongoDB Connection Failed

```bash
# Check connection string format
# mongodb://user:pass@host:27017/dbname

# Test connection
mongosh "mongodb://admin:robfej123@localhost:27017"

# Verify credentials in .env
grep MONGODB_URI backend/.env
```

### Stripe Keys Not Working

```bash
# Verify format
# sk_test_xxxxx (test) or sk_live_xxxxx (production)

# Test key validity
curl https://api.stripe.com/v1/charges -u "sk_test_xxxxx:"
```

### Twilio SMS Not Sending

```bash
# Verify phone number format: +14155552671
# Verify number is verified in Twilio console
# Check balance/credits
# Monitor logs in Twilio Console
```

### SendGrid Emails Not Delivering

```bash
# Verify sender email is verified
# Check API key is valid
# Monitor delivery logs in SendGrid dashboard
# Check spam folder
```

---

**Last Updated:** December 2024
**Questions?** See DEPLOYMENT.md or README.md files
