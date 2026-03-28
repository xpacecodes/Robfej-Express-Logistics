# Deployment Guide for Robfej Logistics

## Overview

This guide covers deploying Robfej Logistics to production environments including local development with Docker Compose, cloud deployment options, and environment configuration.

## Quick Start with Docker Compose

### Prerequisites

- Docker Desktop (or Docker Engine + Docker Compose)
- Git
- Terminal/PowerShell access

### Local Development

1. **Clone and navigate to project:**
   ```bash
   cd Robfej_Logistics_Full_Project
   ```

2. **Create `.env` file with required variables:**
   ```bash
   cp backend/.env.example backend/.env
   ```

3. **Start all services:**
   ```bash
   docker-compose up
   ```

4. **Access services:**
   - Backend API: `http://localhost:5000`
   - Admin Dashboard: `http://localhost:5173`
   - MongoDB: `mongodb://admin:robfej123@localhost:27017`

5. **Stop services:**
   ```bash
   docker-compose down
   ```

6. **Persistent data:**
   - MongoDB data persists in `mongodb_data` volume
   - To reset: `docker-compose down -v`

## Environment Configuration

### Backend `.env` (backend/.env)

```env
# Server
NODE_ENV=production
PORT=5000

# Database
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/robfej_logistics

# Stripe Payments
STRIPE_SECRET_KEY=sk_live_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx

# Twilio SMS
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

# SendGrid Email
SENDGRID_API_KEY=SG.xxxxx
FROM_EMAIL=noreply@robfej.com

# JWT
JWT_SECRET=your-secret-key-change-this

# CORS
ALLOWED_ORIGINS=https://admin.robfej.com,https://app.robfej.com
```

### Frontend `.env` (admin-dashboard/.env)

```env
VITE_API_BASE=https://api.robfej.com
VITE_GOOGLE_MAPS_KEY=AIzaSyxxxxxx
```

## Cloud Deployment Options

### Option 1: Heroku Deployment

1. **Install Heroku CLI:**
   ```bash
   npm install -g heroku
   ```

2. **Create Heroku app:**
   ```bash
   heroku create robfej-logistics
   heroku create robfej-admin
   ```

3. **Configure add-ons:**
   ```bash
   heroku addons:create mongolab:sandbox --app robfej-logistics
   heroku addons:create sendgrid:starter --app robfej-logistics
   ```

4. **Set environment variables:**
   ```bash
   heroku config:set STRIPE_SECRET_KEY=sk_live_xxxxx --app robfej-logistics
   heroku config:set TWILIO_ACCOUNT_SID=ACxxxxx --app robfej-logistics
   ```

5. **Deploy:**
   ```bash
   git push heroku main
   ```

### Option 2: AWS ECS (Elastic Container Service)

1. **Prerequisites:**
   - AWS account with ECR (Elastic Container Registry)
   - AWS CLI configured

2. **Build and push Docker images:**
   ```bash
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
   
   docker build -t robfej-backend:latest backend/
   docker tag robfej-backend:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/robfej-backend:latest
   docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/robfej-backend:latest
   ```

3. **Create ECS task definitions:**
   - Reference Docker images from ECR
   - Configure environment variables
   - Set resource limits (CPU/memory)

4. **Create ECS service:**
   - Define load balancer configuration
   - Set auto-scaling policies
   - Configure health checks

### Option 3: DigitalOcean App Platform

1. **Connect GitHub repository:**
   - Log in to DigitalOcean
   - Create App
   - Select GitHub repo

2. **Configure services:**
   - Backend (Dockerfile detected automatically)
   - Admin Dashboard (Dockerfile detected automatically)
   - MongoDB (add database component)

3. **Set environment variables:**
   - Configure all secrets from dashboard

4. **Deploy:**
   - DigitalOcean automatically builds and deploys on push

### Option 4: Docker Swarm

1. **Initialize swarm:**
   ```bash
   docker swarm init
   ```

2. **Deploy stack:**
   ```bash
   docker stack deploy -c docker-compose.yml robfej
   ```

3. **Monitor services:**
   ```bash
   docker service ls
   docker service logs robfej_backend
   ```

## Production Checklist

### Security
- [ ] Change all default credentials
- [ ] Enable HTTPS (SSL/TLS)
- [ ] Configure firewall rules
- [ ] Enable CORS restrictions
- [ ] Implement rate limiting
- [ ] Add request validation middleware
- [ ] Enable security headers (HSTS, CSP, X-Frame-Options)
- [ ] Rotate JWT secret regularly
- [ ] Enable MongoDB authentication
- [ ] Use environment variables for all secrets (never hardcode)

### Database
- [ ] Create automated backups
- [ ] Configure replica sets for high availability
- [ ] Enable MongoDB encryption at rest
- [ ] Create database indexes
- [ ] Test backup restoration process
- [ ] Monitor database performance

### Monitoring & Logging
- [ ] Set up centralized logging (e.g., CloudWatch, Datadog, LogRocket)
- [ ] Configure uptime monitoring
- [ ] Set up error tracking (e.g., Sentry)
- [ ] Configure performance monitoring (APM)
- [ ] Create alerts for critical errors
- [ ] Monitor API response times

### CI/CD
- [ ] Configure GitHub Actions (see `.github/workflows/deploy.yml`)
- [ ] Set up branch protection rules
- [ ] Require code review before merge
- [ ] Run tests on every PR
- [ ] Automated dependency scanning
- [ ] Container image scanning for vulnerabilities

### Performance
- [ ] Enable CDN for static assets
- [ ] Implement caching strategies
- [ ] Compress API responses (gzip)
- [ ] Configure database query optimization
- [ ] Set up horizontal scaling
- [ ] Monitor and optimize slow endpoints

### Backup & Disaster Recovery
- [ ] Daily database backups
- [ ] Test restore procedures
- [ ] Document recovery procedures
- [ ] Maintain offsite backups
- [ ] Document RTO/RPO requirements

## DNS Configuration

### For custom domain (example: robfej.com)

1. **Point domain to load balancer:**
   - Create A records for api.robfej.com → load balancer IP
   - Create A records for admin.robfej.com → load balancer IP
   - Create CNAME records for www → main domain

2. **SSL/TLS Certificate:**
   - Use Let's Encrypt for free certificates
   - Configure auto-renewal
   - Point domain to certificate provider

## Monitoring & Observability

### Application Health Checks

```bash
# Check backend health
curl https://api.robfej.com/health

# Check authentication
curl -H "Authorization: Bearer TOKEN" https://api.robfej.com/api/shipments
```

### Key Metrics to Monitor

- API response time (p50, p95, p99)
- Error rate by endpoint
- Database query performance
- Deployment frequency
- Lead time for changes
- Service availability (uptime)
- Payment success rate
- SMS/Email delivery rates

## Rollback Procedures

### Git-based Rollback

```bash
# Identify previous working commit
git log --oneline

# Revert to previous version
git revert COMMIT_HASH

# Push to trigger redeploy
git push origin main
```

### Docker-based Rollback

```bash
# Pull previous image version
docker pull robfej-backend:v1.2.3

# Run previous version
docker stop robfej-backend
docker run -d --name robfej-backend robfej-backend:v1.2.3
```

## Scaling Strategies

### Horizontal Scaling

1. **Load Balancer Configuration:**
   - Set up Nginx or AWS ALB
   - Configure health check endpoints
   - Enable session stickiness if needed

2. **Container Orchestration:**
   ```bash
   # Auto-scale backend to 3 replicas
   docker service update --mode replicated-job --replicas 3 robfej_backend
   ```

### Database Scaling

1. **Read Replicas:**
   - Configure MongoDB replica sets
   - Read from secondary nodes for read-heavy operations
   - Primary for writes

2. **Sharding (Advanced):**
   - Partition data by shipment ID or customer ID
   - Distribute across multiple MongoDB instances

## Troubleshooting

### Backend Not Connecting to MongoDB

```bash
# Test connection
docker exec robfej-backend npm run test:connection

# Check MongoDB logs
docker logs robfej-mongodb
```

### Admin Dashboard Not Loading

```bash
# Check Vite build
docker logs robfej-admin

# Verify API connection
curl http://localhost:5000/health
```

### Memory Issues

```bash
# Check resource usage
docker stats robfej-backend

# Increase memory in docker-compose.yml
mem_limit: 2g
```

## Support & Resources

- **Documentation:** See README files in each app folder
- **Issue Tracking:** GitHub Issues
- **Email:** support@robfej.com
- **Status Page:** status.robfej.com

---

**Last Updated:** December 2024
**Maintainer:** DevOps Team
