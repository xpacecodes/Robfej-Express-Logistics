# Quick Reference Guide

## 30-Second Start

```bash
# One-line startup (requires Docker)
docker-compose up

# Access:
# Admin: http://localhost:5173
# API: http://localhost:5000
# Login: admin@robfej.com / admin123
```

## Essential Commands

### Backend

```bash
cd backend

# Install dependencies
npm install

# Start development server
npm start

# Check endpoints
npm run check:endpoints

# View logs
npm start

# Test specific endpoint
curl -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@robfej.com","password":"admin123"}'
```

### Frontend

```bash
cd admin-dashboard

# Install dependencies
npm install

# Start dev server (http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Mobile App

```bash
cd mobile-app

# Install Flutter dependencies
flutter pub get

# Run on emulator
flutter run

# Build APK
flutter build apk

# Build iOS
flutter build ios
```

### Docker

```bash
# Full stack (backend + admin + MongoDB)
docker-compose up

# Stop services
docker-compose down

# Reset database
docker-compose down -v

# View logs
docker logs robfej-backend
docker logs robfej-admin
docker logs robfej-mongodb

# Build images
docker build -t robfej-backend ./backend
docker build -t robfej-admin ./admin-dashboard
```

---

## File Locations

| Component | Main File | Config |
|-----------|-----------|--------|
| Backend | `backend/server.js` | `backend/.env` |
| Frontend | `admin-dashboard/src/App.jsx` | `admin-dashboard/.env.local` |
| Mobile | `mobile-app/lib/main.dart` | `mobile-app/pubspec.yaml` |
| Database | `backend/src/config/schemas.js` | `MONGODB_URI` in `.env` |
| API Client | `admin-dashboard/src/services/api.js` | `VITE_API_BASE` |

---

## API Endpoints Quick List

### Authentication
- `POST /api/login` — Get token
- `POST /api/logout` — Logout
- `GET /api/me` — Current user

### Shipments
- `GET /api/shipments` — List all
- `GET /api/shipments/:id` — Get one
- `POST /api/shipments` — Create
- `PUT /api/shipments/:id` — Update

### Drivers
- `GET /api/drivers` — List all
- `GET /api/drivers/:id` — Get one
- `POST /api/drivers/hire` — Assign to shipment

### GPS Tracking
- `POST /api/tracking/update-location` — Update location
- `GET /api/tracking/location/:driverId` — Current location
- `GET /api/tracking/history/:driverId` — Location history

### Vehicles
- `GET /api/fleet/vehicles` — List vehicles
- `PUT /api/fleet/vehicles/:id/maintenance` — Update maintenance

### Billing
- `GET /api/billing/invoices` — List invoices
- `GET /api/billing/invoices/:id` — Get one

### Payments
- `POST /api/payments/create-intent` — Create payment
- `POST /api/payments/confirm` — Confirm payment
- `GET /api/payments/history` — Payment history

### Notifications
- `POST /api/notifications/sms` — Send SMS
- `POST /api/email/invoice` — Send invoice
- `POST /api/email/shipment-update` — Send status update

### Analytics
- `GET /api/analytics/dashboard` — KPI metrics
- `GET /api/analytics/revenue` — Revenue data
- `GET /api/analytics/performance` — Performance metrics

---

## Environment Variables

### Backend (backend/.env)

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://admin:robfej123@localhost:27017/robfej_logistics?authSource=admin
STRIPE_SECRET_KEY=sk_test_xxxxx
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890
SENDGRID_API_KEY=SG.xxxxx
FROM_EMAIL=noreply@robfej.com
JWT_SECRET=change-this-value
ALLOWED_ORIGINS=http://localhost:5173
```

### Frontend (admin-dashboard/.env.local)

```env
VITE_API_BASE=http://localhost:5000
VITE_GOOGLE_MAPS_KEY=AIzaSyxxxxx
```

---

## Authentication Flow

1. **Login**
   ```javascript
   POST /api/login
   { "email": "admin@robfej.com", "password": "admin123" }
   → Returns: { token, user }
   ```

2. **Store Token**
   ```javascript
   localStorage.setItem('token', response.token)
   localStorage.setItem('user', JSON.stringify(response.user))
   ```

3. **Use Token**
   ```javascript
   fetch('/api/shipments', {
     headers: { 'Authorization': `Bearer ${token}` }
   })
   ```

4. **Logout**
   ```javascript
   POST /api/logout
   localStorage.removeItem('token')
   localStorage.removeItem('user')
   ```

---

## Common Tasks

### Add New API Endpoint

```javascript
// 1. Create route file (or add to existing)
// backend/src/routes/new-feature.js
router.get('/endpoint', (req, res) => {
  res.json({ data: 'response' });
});

// 2. Mount in server.js
const router = require('./src/routes/new-feature');
app.use('/api', router);

// 3. Test
curl http://localhost:5000/api/endpoint
```

### Add New Frontend Page

```javascript
// 1. Create component
// admin-dashboard/src/pages/NewPage.jsx
export default function NewPage() {
  return <h1>New Page</h1>;
}

// 2. Add to routing (App.jsx)
case '#/new-page':
  return <NewPage />;

// 3. Add navigation link
<a href="#/new-page">New Page</a>
```

### Make Database Query

```javascript
// Use Mongoose models from src/config/schemas.js
const { Shipment } = require('./src/config/schemas');

// Find all
const shipments = await Shipment.find();

// Find one
const shipment = await Shipment.findById(id);

// Create
const shipment = new Shipment({ tracking: 'xxx' });
await shipment.save();

// Update
await Shipment.findByIdAndUpdate(id, { status: 'delivered' });

// Delete
await Shipment.findByIdAndDelete(id);
```

### Send Payment Request

```javascript
// Use Stripe controller
const { createPaymentIntent } = require('./src/controllers/payments');

// In route
app.post('/api/payments/create-intent', async (req, res) => {
  const intent = await createPaymentIntent(req.body);
  res.json(intent);
});
```

### Send SMS

```javascript
// Use Twilio controller
const { sendSMS } = require('./src/controllers/twilio');

// In route
app.post('/api/notifications/sms', async (req, res) => {
  const result = await sendSMS(req.body);
  res.json(result);
});
```

### Send Email

```javascript
// Use SendGrid controller
const { sendEmail } = require('./src/controllers/sendgrid');

// In route
app.post('/api/email/send', async (req, res) => {
  const result = await sendEmail(req.body);
  res.json(result);
});
```

---

## Debugging

### Backend
```bash
# Enable debug logging
NODE_DEBUG=express npm start

# Or with debugger
node --inspect server.js
# Then open: chrome://inspect
```

### Frontend
```bash
# Open DevTools (F12)
# → Network tab to see API calls
# → Console tab for errors
# → Application tab for localStorage

# Check token
localStorage.getItem('token')
localStorage.getItem('user')
```

### MongoDB
```bash
# Connect
mongosh "mongodb://admin:robfej123@localhost:27017"

# Switch database
use robfej_logistics

# View collections
show collections

# Query
db.shipments.find()
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Cannot find module" | `npm install` in the directory |
| Port 5000 in use | `lsof -i :5000` then `kill -9 <PID>` |
| CORS error | Check `ALLOWED_ORIGINS` in `.env` |
| 401 Unauthorized | Verify token in localStorage |
| Blank page | Check browser console (F12) |
| API not responding | Check if backend is running |
| MongoDB error | Ensure MongoDB is running (Docker or local) |
| Stripe error | Verify `STRIPE_SECRET_KEY` format |

---

## Database Models

```
User
├── email
├── password
├── name
└── role

Shipment
├── trackingNumber
├── origin
├── destination
├── status (pending/in-transit/delivered)
├── weight
├── estimatedDelivery
└── driverId

Driver
├── name
├── email
├── phone
├── status (active/inactive)
├── vehicle
├── licenseNumber
└── ratings

Vehicle
├── licensePlate
├── make
├── model
├── capacity
├── currentMileage
└── maintenanceStatus

Invoice
├── invoiceNumber
├── customerId
├── amount
├── total
├── status (draft/pending/paid)
├── issueDate
└── dueDate

Client
├── companyName
├── email
├── phone
├── address
└── paymentTerms

Notification
├── type (sms/email)
├── recipient
├── message
├── status (sent/failed)
└── timestamp

Maintenance
├── vehicleId
├── type
├── description
├── cost
└── date
```

---

## Deployment

### Docker Compose (Local)
```bash
docker-compose up        # Start all services
docker-compose down      # Stop all services
docker-compose down -v   # Stop + remove volumes
```

### Production
```bash
# 1. Push to main branch
git push origin main

# 2. GitHub Actions automatically:
# - Runs tests
# - Builds Docker images
# - Deploys to production

# 3. Verify
curl https://api.robfej.com/health
```

---

## Resources

- 📚 [Backend README](backend/README.md)
- 📚 [Frontend README](admin-dashboard/README.md)
- 📚 [Mobile README](mobile-app/README.md)
- 📖 [API Documentation](API_DOCUMENTATION.md)
- 🚀 [Deployment Guide](DEPLOYMENT.md)
- 🔧 [Development Workflow](DEVELOPMENT_WORKFLOW.md)
- ⚙️ [Environment Setup](ENVIRONMENT_SETUP.md)
- 📋 [Features](FEATURES.md)
- 📊 [Project Status](PROJECT_STATUS.md)

---

## Support

**Found an issue?**
1. Check relevant README file
2. Check troubleshooting section above
3. Review GitHub Issues
4. Contact development team

**Need to add a feature?**
1. See DEVELOPMENT_WORKFLOW.md
2. Create feature branch: `git checkout -b feature/name`
3. Follow code patterns in existing files
4. Submit pull request

---

**Last Updated:** December 2024  
**Keep this file handy for quick reference!**
