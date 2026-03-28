# API Documentation

## Base URL

- **Development:** `http://localhost:5000`
- **Production:** `https://api.robfej.com`

## Authentication

All endpoints (except `/api/login` and health checks) require a Bearer token in the Authorization header:

```
Authorization: Bearer YOUR_TOKEN_HERE
```

### Obtain Token

**Endpoint:** `POST /api/login`

**Request:**
```json
{
  "email": "admin@robfej.com",
  "password": "admin123"
}
```

**Response:**
```json
{
  "token": "token_1702000000000_0.5234",
  "user": {
    "id": 1,
    "email": "admin@robfej.com",
    "name": "Admin User"
  }
}
```

### Logout

**Endpoint:** `POST /api/logout`

**Headers:**
```
Authorization: Bearer YOUR_TOKEN_HERE
```

**Response:**
```json
{
  "ok": true
}
```

---

## Shipments API

### List All Shipments

**Endpoint:** `GET /api/shipments`

**Headers:**
```
Authorization: Bearer YOUR_TOKEN_HERE
```

**Query Parameters:**
- `status` (optional): `pending`, `in-transit`, `delivered`, `cancelled`
- `page` (optional): Page number (default: 1)
- `limit` (optional): Results per page (default: 10)

**Response:**
```json
{
  "shipments": [
    {
      "id": "ship_001",
      "trackingNumber": "TRACK123456",
      "origin": "New York, NY",
      "destination": "Los Angeles, CA",
      "status": "in-transit",
      "weight": 250,
      "estimatedDelivery": "2024-01-15",
      "driverId": "drv_001",
      "createdAt": "2024-01-10T08:00:00Z"
    }
  ],
  "total": 248,
  "page": 1
}
```

### Get Shipment Details

**Endpoint:** `GET /api/shipments/:id`

**Response:**
```json
{
  "id": "ship_001",
  "trackingNumber": "TRACK123456",
  "origin": "New York, NY",
  "destination": "Los Angeles, CA",
  "status": "in-transit",
  "weight": 250,
  "estimatedDelivery": "2024-01-15",
  "driverId": "drv_001",
  "proofOfDelivery": null,
  "gpsLocation": {
    "latitude": 40.7128,
    "longitude": -74.0060,
    "timestamp": "2024-01-10T10:30:00Z"
  },
  "createdAt": "2024-01-10T08:00:00Z"
}
```

### Create Shipment

**Endpoint:** `POST /api/shipments`

**Request:**
```json
{
  "trackingNumber": "TRACK123457",
  "origin": "Chicago, IL",
  "destination": "Houston, TX",
  "weight": 180,
  "customerId": "cust_001",
  "estimatedDelivery": "2024-01-20"
}
```

**Response:**
```json
{
  "id": "ship_002",
  "trackingNumber": "TRACK123457",
  "origin": "Chicago, IL",
  "destination": "Houston, TX",
  "status": "pending",
  "weight": 180,
  "estimatedDelivery": "2024-01-20",
  "createdAt": "2024-01-10T11:00:00Z"
}
```

### Update Shipment Status

**Endpoint:** `PUT /api/shipments/:id`

**Request:**
```json
{
  "status": "delivered",
  "proofOfDelivery": "base64_image_or_url"
}
```

**Response:**
```json
{
  "id": "ship_001",
  "status": "delivered",
  "proofOfDelivery": "base64_image_or_url",
  "updatedAt": "2024-01-15T14:30:00Z"
}
```

---

## Drivers API

### List All Drivers

**Endpoint:** `GET /api/drivers`

**Response:**
```json
{
  "drivers": [
    {
      "id": "drv_001",
      "name": "John Smith",
      "email": "john@robfej.com",
      "phone": "+1234567890",
      "status": "active",
      "vehicle": "veh_001",
      "licenseNumber": "DL123456",
      "ratings": 4.8,
      "completedDeliveries": 156
    }
  ],
  "total": 42
}
```

### Get Driver Details

**Endpoint:** `GET /api/drivers/:id`

**Response:**
```json
{
  "id": "drv_001",
  "name": "John Smith",
  "email": "john@robfej.com",
  "phone": "+1234567890",
  "status": "active",
  "vehicle": "veh_001",
  "currentLocation": {
    "latitude": 40.7128,
    "longitude": -74.0060,
    "timestamp": "2024-01-10T11:15:00Z"
  },
  "licenseNumber": "DL123456",
  "ratings": 4.8,
  "completedDeliveries": 156,
  "joinDate": "2023-03-15"
}
```

### Hire Driver

**Endpoint:** `POST /api/drivers/hire`

**Request:**
```json
{
  "shipmentId": "ship_001",
  "driverId": "drv_001"
}
```

**Response:**
```json
{
  "success": true,
  "assignment": {
    "shipmentId": "ship_001",
    "driverId": "drv_001",
    "assignedAt": "2024-01-10T11:20:00Z"
  }
}
```

---

## GPS Tracking API

### Update GPS Location

**Endpoint:** `POST /api/tracking/update-location`

**Request:**
```json
{
  "driverId": "drv_001",
  "latitude": 40.7589,
  "longitude": -73.9851,
  "accuracy": 10
}
```

**Response:**
```json
{
  "success": true,
  "location": {
    "driverId": "drv_001",
    "latitude": 40.7589,
    "longitude": -73.9851,
    "timestamp": "2024-01-10T11:30:00Z"
  }
}
```

### Get Real-Time Location

**Endpoint:** `GET /api/tracking/location/:driverId`

**Response:**
```json
{
  "driverId": "drv_001",
  "latitude": 40.7589,
  "longitude": -73.9851,
  "accuracy": 10,
  "speed": 35.2,
  "heading": 125,
  "timestamp": "2024-01-10T11:30:00Z"
}
```

### Get Location History

**Endpoint:** `GET /api/tracking/history/:driverId`

**Query Parameters:**
- `startDate`: ISO 8601 format (e.g., 2024-01-10T00:00:00Z)
- `endDate`: ISO 8601 format

**Response:**
```json
{
  "driverId": "drv_001",
  "locations": [
    {
      "latitude": 40.7128,
      "longitude": -74.0060,
      "timestamp": "2024-01-10T08:00:00Z"
    }
  ],
  "total": 48
}
```

---

## Fleet Management API

### List All Vehicles

**Endpoint:** `GET /api/fleet/vehicles`

**Response:**
```json
{
  "vehicles": [
    {
      "id": "veh_001",
      "licensePlate": "ABC123",
      "make": "Ford",
      "model": "Transit",
      "year": 2022,
      "capacity": 2500,
      "currentMileage": 45230,
      "maintenanceStatus": "good",
      "lastMaintenance": "2024-01-05",
      "nextMaintenance": "2024-02-05"
    }
  ],
  "total": 25
}
```

### Update Vehicle Maintenance

**Endpoint:** `PUT /api/fleet/vehicles/:id/maintenance`

**Request:**
```json
{
  "type": "oil-change",
  "description": "Oil and filter replacement",
  "cost": 75.00,
  "nextMaintenance": "2024-03-05"
}
```

**Response:**
```json
{
  "id": "veh_001",
  "maintenanceStatus": "scheduled",
  "nextMaintenance": "2024-03-05",
  "lastMaintenance": "2024-01-10",
  "updatedAt": "2024-01-10T12:00:00Z"
}
```

---

## Billing & Invoicing API

### List Invoices

**Endpoint:** `GET /api/billing/invoices`

**Query Parameters:**
- `status` (optional): `draft`, `pending`, `paid`, `overdue`
- `customerId` (optional): Filter by customer

**Response:**
```json
{
  "invoices": [
    {
      "id": "inv_001",
      "invoiceNumber": "INV-2024-001",
      "customerId": "cust_001",
      "amount": 1250.00,
      "tax": 100.00,
      "total": 1350.00,
      "status": "paid",
      "issueDate": "2024-01-01",
      "dueDate": "2024-01-15",
      "paidDate": "2024-01-12"
    }
  ],
  "total": 87,
  "totalRevenue": 125450.00
}
```

### Get Invoice Details

**Endpoint:** `GET /api/billing/invoices/:id`

**Response:**
```json
{
  "id": "inv_001",
  "invoiceNumber": "INV-2024-001",
  "customerId": "cust_001",
  "shipments": ["ship_001", "ship_002"],
  "items": [
    {
      "description": "Ground Shipping - NYC to LA",
      "quantity": 1,
      "unitPrice": 500.00,
      "subtotal": 500.00
    }
  ],
  "subtotal": 1250.00,
  "tax": 100.00,
  "total": 1350.00,
  "status": "paid",
  "issueDate": "2024-01-01",
  "dueDate": "2024-01-15",
  "paidDate": "2024-01-12"
}
```

---

## Payments API

### Create Payment Intent

**Endpoint:** `POST /api/payments/create-intent`

**Request:**
```json
{
  "invoiceId": "inv_001",
  "amount": 1350.00,
  "customerId": "cust_001"
}
```

**Response:**
```json
{
  "clientSecret": "pi_xxxxx_secret_xxxxx",
  "paymentIntentId": "pi_xxxxx",
  "amount": 1350.00,
  "currency": "usd"
}
```

### Confirm Payment

**Endpoint:** `POST /api/payments/confirm`

**Request:**
```json
{
  "paymentIntentId": "pi_xxxxx",
  "invoiceId": "inv_001"
}
```

**Response:**
```json
{
  "success": true,
  "invoiceId": "inv_001",
  "status": "paid",
  "confirmedAt": "2024-01-12T10:30:00Z"
}
```

### Get Payment History

**Endpoint:** `GET /api/payments/history`

**Query Parameters:**
- `customerId` (optional): Filter by customer
- `startDate` (optional): ISO 8601 format
- `endDate` (optional): ISO 8601 format

**Response:**
```json
{
  "payments": [
    {
      "id": "pay_001",
      "invoiceId": "inv_001",
      "customerId": "cust_001",
      "amount": 1350.00,
      "status": "succeeded",
      "method": "card",
      "createdAt": "2024-01-12T10:30:00Z"
    }
  ],
  "total": 24
}
```

---

## Notifications API

### Send SMS

**Endpoint:** `POST /api/notifications/sms`

**Request:**
```json
{
  "recipientPhone": "+1234567890",
  "message": "Your shipment has been delivered"
}
```

**Response:**
```json
{
  "success": true,
  "sid": "SM1234567890",
  "status": "sent",
  "sentAt": "2024-01-10T12:00:00Z"
}
```

### Send Delivery Notification

**Endpoint:** `POST /api/notifications/sms/delivery`

**Request:**
```json
{
  "shipmentId": "ship_001",
  "driverId": "drv_001",
  "recipientPhone": "+1234567890"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Delivery notification sent",
  "sid": "SM1234567890"
}
```

### Send Invoice Email

**Endpoint:** `POST /api/email/invoice`

**Request:**
```json
{
  "invoiceId": "inv_001",
  "recipientEmail": "customer@example.com",
  "customMessage": "Please find your invoice attached"
}
```

**Response:**
```json
{
  "success": true,
  "messageId": "msg_001",
  "sentAt": "2024-01-10T12:00:00Z"
}
```

### Send Shipment Update Email

**Endpoint:** `POST /api/email/shipment-update`

**Request:**
```json
{
  "shipmentId": "ship_001",
  "recipientEmail": "customer@example.com",
  "status": "in-transit"
}
```

**Response:**
```json
{
  "success": true,
  "messageId": "msg_002",
  "sentAt": "2024-01-10T12:05:00Z"
}
```

---

## Analytics API

### Get Dashboard Metrics

**Endpoint:** `GET /api/analytics/dashboard`

**Response:**
```json
{
  "totalShipments": 248,
  "activeDrivers": 42,
  "totalDeliveries": 1250,
  "onTimePercentage": 99.2,
  "revenueThisMonth": 45230.00,
  "averageDeliveryTime": "2.3 days"
}
```

### Get Revenue Analytics

**Endpoint:** `GET /api/analytics/revenue`

**Query Parameters:**
- `period`: `daily`, `weekly`, `monthly` (default: monthly)
- `startDate`: ISO 8601 format
- `endDate`: ISO 8601 format

**Response:**
```json
{
  "period": "monthly",
  "data": [
    {
      "date": "2024-01-01",
      "revenue": 15230.00,
      "transactions": 12,
      "averageTransaction": 1269.17
    }
  ],
  "total": 125450.00
}
```

### Get Performance Metrics

**Endpoint:** `GET /api/analytics/performance`

**Response:**
```json
{
  "fleetUtilization": 87.5,
  "driverPerformance": {
    "averageRating": 4.7,
    "averageDeliveryTime": "2.3 days",
    "completionRate": 99.1
  },
  "customerSatisfaction": 4.8,
  "onTimeDeliveryRate": 99.2
}
```

---

## Error Handling

All endpoints return error responses with appropriate HTTP status codes:

### Common Error Responses

**401 Unauthorized:**
```json
{
  "error": "unauthorized"
}
```

**400 Bad Request:**
```json
{
  "error": "email and password required"
}
```

**404 Not Found:**
```json
{
  "error": "shipment not found"
}
```

**500 Server Error:**
```json
{
  "error": "internal server error"
}
```

---

## Rate Limiting

- General endpoints: 100 requests per minute
- Payment endpoints: 10 requests per minute
- SMS endpoints: 100 requests per minute
- Email endpoints: 50 requests per minute

---

## Webhooks

### Stripe Payment Webhook

**URL:** `POST /webhooks/stripe`

**Headers:**
```
Stripe-Signature: xxxxx
```

**Events:**
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `charge.refunded`

---

**Last Updated:** December 2024
