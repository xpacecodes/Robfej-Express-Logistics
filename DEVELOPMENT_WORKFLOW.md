# Development Workflow Guide

## Quick Reference

### Start Development Environment

#### Option 1: Local Development (Recommended for New Features)

```bash
# Terminal 1 - Start MongoDB
docker run -d -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=robfej123 \
  mongo:6

# Terminal 2 - Start Backend
cd backend
npm install  # First time only
npm start    # Runs: node server.js

# Terminal 3 - Start Frontend
cd admin-dashboard
npm install  # First time only
npm run dev  # Runs: vite

# Access:
# Frontend: http://localhost:5173
# Backend: http://localhost:5000
# Login: admin@robfej.com / admin123
```

#### Option 2: Docker Compose (Recommended for Full Stack Testing)

```bash
# One-command startup (includes MongoDB, backend, frontend)
docker-compose up

# Access:
# Frontend: http://localhost:5173
# Backend: http://localhost:5000
# MongoDB: localhost:27017

# Teardown
docker-compose down

# Full reset (includes database)
docker-compose down -v
```

#### Option 3: Flutter Mobile App

```bash
cd mobile-app

# List available emulators
flutter emulators

# Start emulator
flutter emulators --launch <emulator_id>

# Run app
flutter run

# Or run on specific device
flutter run -d all
```

---

## Common Development Tasks

### 1. Add a New Backend Endpoint

**Steps:**

1. **Create route file** (if new feature area):
   ```bash
   touch backend/src/routes/new-feature.js
   ```

2. **Write route handler:**
   ```javascript
   // backend/src/routes/new-feature.js
   const express = require('express');
   const router = express.Router();

   router.get('/new-feature', (req, res) => {
     res.json({ message: 'New feature endpoint' });
   });

   module.exports = router;
   ```

3. **Mount in server.js:**
   ```javascript
   const newFeatureRouter = require('./src/routes/new-feature');
   app.use('/api', newFeatureRouter);
   ```

4. **Test endpoint:**
   ```bash
   curl http://localhost:5000/api/new-feature
   ```

### 2. Add a New Frontend Page

**Steps:**

1. **Create page component:**
   ```bash
   touch admin-dashboard/src/pages/NewPage.jsx
   ```

2. **Write component:**
   ```javascript
   // admin-dashboard/src/pages/NewPage.jsx
   export default function NewPage() {
     const [data, setData] = useState([]);
     
     useEffect(() => {
       fetchData();
     }, []);

     const fetchData = async () => {
       try {
         const res = await fetch('/api/new-feature', {
           headers: { 'Authorization': `Bearer ${localStorage.getItem('token')}` }
         });
         setData(await res.json());
       } catch (err) {
         console.error('Failed to fetch data:', err);
       }
     };

     return (
       <div style={{ padding: '20px' }}>
         <h1>New Page</h1>
         {/* Add page content */}
       </div>
     );
   }
   ```

3. **Add route in App.jsx:**
   ```javascript
   import NewPage from './pages/NewPage';
   
   // In the routing section:
   case '#/new-page':
     return <NewPage />;
   ```

4. **Add navigation link:**
   ```javascript
   // In Dashboard.jsx or navigation component
   <a href="#/new-page">New Page</a>
   ```

### 3. Connect to MongoDB

**Steps:**

1. **Ensure database connection in server.js:**
   ```javascript
   const { connectDB } = require('./src/config/database');
   
   // In startup
   connectDB().then(() => {
     app.listen(PORT, () => console.log(`Server on port ${PORT}`));
   });
   ```

2. **Use Mongoose models:**
   ```javascript
   const Shipment = require('./src/config/schemas').Shipment;
   
   // Query
   const shipments = await Shipment.find({ status: 'pending' });
   
   // Create
   const shipment = new Shipment({ trackingNumber: 'TRACK123' });
   await shipment.save();
   ```

### 4. Add Payment Feature

**Steps:**

1. **Install Stripe:**
   ```bash
   cd backend
   npm install stripe
   ```

2. **Use in controller:**
   ```javascript
   const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);
   
   const paymentIntent = await stripe.paymentIntents.create({
     amount: 1000,
     currency: 'usd'
   });
   ```

3. **Routes already integrated** (see server.js for `/api/payments/*` endpoints)

### 5. Add SMS Notification

**Steps:**

1. **Install Twilio:**
   ```bash
   cd backend
   npm install twilio
   ```

2. **Use in controller:**
   ```javascript
   const twilio = require('twilio')(
     process.env.TWILIO_ACCOUNT_SID,
     process.env.TWILIO_AUTH_TOKEN
   );
   
   const message = await twilio.messages.create({
     body: 'Hello from Robfej',
     from: process.env.TWILIO_PHONE_NUMBER,
     to: '+1234567890'
   });
   ```

3. **Routes already integrated** (see server.js for `/api/notifications/sms/*` endpoints)

### 6. Add Email Notification

**Steps:**

1. **Install SendGrid:**
   ```bash
   cd backend
   npm install @sendgrid/mail
   ```

2. **Use in controller:**
   ```javascript
   const sgMail = require('@sendgrid/mail');
   sgMail.setApiKey(process.env.SENDGRID_API_KEY);
   
   await sgMail.send({
     to: 'customer@example.com',
     from: process.env.FROM_EMAIL,
     subject: 'Invoice',
     html: '<p>Your invoice is attached</p>'
   });
   ```

3. **Routes already integrated** (see server.js for `/api/email/*` endpoints)

---

## Testing

### Manual Testing Checklist

```bash
# 1. Backend Endpoints
curl http://localhost:5000/health
curl http://localhost:5000/api/health

# 2. Authentication
curl -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@robfej.com","password":"admin123"}'

# 3. Protected Endpoints
curl -H "Authorization: Bearer TOKEN" \
  http://localhost:5000/api/me

# 4. Shipments
curl -H "Authorization: Bearer TOKEN" \
  http://localhost:5000/api/shipments

# 5. Frontend Load
curl http://localhost:5173
```

### Browser Developer Tools

1. **Inspect Network Requests:**
   - Open DevTools (F12)
   - Go to Network tab
   - Perform action
   - Review request/response

2. **Check Console for Errors:**
   - Look for red errors
   - Check for 401/404 responses
   - Verify API URLs are correct

3. **Test LocalStorage:**
   - Open DevTools Console
   - Check: `localStorage.getItem('token')`
   - Check: `localStorage.getItem('user')`

### Endpoint Checker Script

```bash
cd backend
npm run check:endpoints
```

This verifies all services are running.

---

## Debugging

### Backend Debugging

```bash
# Start with inspect flag
cd backend
node --inspect server.js

# Open DevTools in Chrome
# Visit: chrome://inspect

# Or use VS Code debugger with launch.json:
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/backend/server.js",
      "restart": true,
      "console": "integratedTerminal"
    }
  ]
}
```

### Frontend Debugging

```bash
# VS Code debugging (already configured for Vite)
# Press F5 to start debugging

# Or use browser DevTools
# Press F12 in Chrome/Firefox
```

### Check Logs

```bash
# Backend logs (running terminal)
# Look for error messages

# Docker logs
docker logs robfej-backend
docker logs robfej-admin
docker logs robfej-mongodb
```

### Database Debugging

```bash
# Connect to MongoDB directly
mongosh "mongodb://admin:robfej123@localhost:27017"

# Switch to database
use robfej_logistics

# View collections
show collections

# Query data
db.shipments.find()
db.drivers.find()
```

---

## Performance Optimization

### Frontend

1. **Enable Compression:**
   ```javascript
   // vite.config.js
   import compression from 'vite-plugin-compression';
   
   export default {
     plugins: [compression()]
   }
   ```

2. **Lazy Load Pages:**
   ```javascript
   const Dashboard = lazy(() => import('./pages/Dashboard'));
   ```

3. **Optimize Images:**
   - Use WebP format
   - Compress before uploading
   - Use CDN for hosting

### Backend

1. **Add Caching:**
   ```javascript
   const cache = new Map();
   
   app.get('/api/shipments', (req, res) => {
     if (cache.has('shipments')) {
       return res.json(cache.get('shipments'));
     }
     // Fetch and cache
   });
   ```

2. **Database Indexing:**
   ```javascript
   db.shipments.createIndex({ status: 1 });
   db.shipments.createIndex({ customerId: 1 });
   ```

3. **Use Pagination:**
   ```javascript
   app.get('/api/shipments', (req, res) => {
     const page = req.query.page || 1;
     const limit = req.query.limit || 10;
     const skip = (page - 1) * limit;
   });
   ```

---

## Git Workflow

### Feature Development

```bash
# Create feature branch
git checkout -b feature/new-feature-name

# Make changes
git add .
git commit -m "feat: add new feature description"

# Push to remote
git push origin feature/new-feature-name

# Create Pull Request (GitHub)
# Request review
# Address feedback
# Merge when approved
```

### Commit Message Format

```
feat: add new feature
fix: fix specific bug
docs: update documentation
style: formatting changes
refactor: restructure code
perf: performance improvement
test: add/update tests
```

### Branch Naming Convention

```
feature/user-authentication
bugfix/payment-calculation
docs/deployment-guide
```

---

## Environment Variables Management

### Adding New Environment Variable

1. **Add to `.env.example`:**
   ```env
   NEW_VAR=default_value
   FEATURE_FLAG=true
   ```

2. **Add to actual `.env`:**
   ```env
   NEW_VAR=actual_value
   ```

3. **Use in code:**
   ```javascript
   require('dotenv').config();
   const value = process.env.NEW_VAR;
   ```

4. **Document in `ENVIRONMENT_SETUP.md`**

---

## Deployment

### Staging Deployment

```bash
git push origin develop
# GitHub Actions automatically deploys to staging

# Verify at: staging.robfej.com
```

### Production Deployment

```bash
git push origin main
# GitHub Actions automatically deploys to production

# Verify at: api.robfej.com, admin.robfej.com
```

### Manual Deployment (if needed)

```bash
# Build Docker images
docker build -t robfej-backend:latest ./backend
docker build -t robfej-admin:latest ./admin-dashboard

# Push to registry
docker push your-registry/robfej-backend:latest
docker push your-registry/robfej-admin:latest

# Deploy via docker-compose
docker-compose -f docker-compose.yml pull
docker-compose -f docker-compose.yml up -d
```

---

## Troubleshooting Common Issues

| Issue | Solution |
|-------|----------|
| "Cannot find module" | Run `npm install` in the directory |
| Port 5000 already in use | `lsof -i :5000` then `kill -9 <PID>` |
| CORS errors | Check `ALLOWED_ORIGINS` in .env |
| 401 Unauthorized | Verify token is in localStorage, check expiry |
| Blank dashboard | Check browser console for errors, verify API connection |
| MongoDB connection failed | Verify MONGODB_URI, ensure MongoDB is running |
| Stripe not working | Verify STRIPE_SECRET_KEY starts with `sk_` |
| SMS not sending | Check TWILIO credentials, verify phone number format |

---

## Resources

- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Stripe API Reference](https://stripe.com/docs/api)
- [Twilio SMS API](https://www.twilio.com/docs/sms)
- [SendGrid Email API](https://docs.sendgrid.com/)
- [Flutter Documentation](https://flutter.dev/docs)

---

**Last Updated:** December 2024
**Questions?** Check README.md or existing GitHub issues
