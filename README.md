
# 🔗 Salesforce Lead Sync API — MuleSoft 4

A MuleSoft 4 integration API that syncs lead data from any external source (web forms, CRMs, etc.) into Salesforce. Handles duplicate detection, lead creation, and lead retrieval with full error handling.

---

## 📐 Architecture

```
Client (Web Form / Postman)
        │
        ▼
  HTTP Listener (Port 8081)
        │
        ▼
  DataWeave Transform (Validate & Map)
        │
        ▼
  Salesforce Query (Duplicate Check)
        │
      ┌─┴─────────────────┐
  Duplicate?            New Lead?
      │                     │
  SF Update            SF Create
      │                     │
      └─────────┬───────────┘
                ▼
        JSON Response
```

---

## 🚀 Endpoints

### POST `/api/leads` — Create or Update Lead

**Request Body:**
```json
{
  "firstName": "Firoz",
  "lastName": "Khan",
  "email": "firoz@example.com",
  "company": "Tech Corp",
  "phone": "9876543210",
  "leadSource": "Web"
}
```

**Response (New Lead):**
```json
{
  "status": "created",
  "message": "Lead created successfully in Salesforce.",
  "leadId": "00Q5g00000XXXXXX"
}
```

**Response (Duplicate):**
```json
{
  "status": "updated",
  "message": "Lead already exists. Record updated.",
  "leadId": "00Q5g00000XXXXXX"
}
```

---

### GET `/api/leads/{email}` — Fetch Lead by Email

**Request:** `GET /api/leads/firoz@example.com`

**Response:**
```json
{
  "leadId": "00Q5g00000XXXXXX",
  "firstName": "Firoz",
  "lastName": "Khan",
  "email": "firoz@example.com",
  "company": "Tech Corp",
  "phone": "9876543210",
  "status": "Open - Not Contacted",
  "leadSource": "Web",
  "createdDate": "2025-09-01T10:00:00.000Z"
}
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Anypoint Studio 7.x
- Mule Runtime 4.4.x
- Salesforce Developer Account ([sign up free](https://developer.salesforce.com/))

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/salesforce-lead-sync.git
   ```

2. **Import into Anypoint Studio**
   - File → Import → Anypoint Studio → Mule Project from File System
   - Select the cloned folder

3. **Configure Salesforce credentials**
   - Open `src/main/resources/config.properties`
   - Fill in your Salesforce username, password, and security token
   ```properties
   salesforce.username=your_username@example.com
   salesforce.password=your_password
   salesforce.token=your_security_token
   ```

4. **Run the project**
   - Right-click project → Run As → Mule Application

5. **Test with Postman**
   - Import the sample requests above
   - Hit `http://localhost:8081/api/leads`

---

## 🛠️ Key MuleSoft Concepts Demonstrated

| Concept | Where Used |
|---|---|
| HTTP Listener | Expose REST endpoints |
| Salesforce Connector | Create, Update, Query operations |
| DataWeave 2.0 | Request/Response transformation |
| Choice Router | Duplicate detection logic |
| Error Handling | on-error-propagate for 400/500 errors |
| Properties Files | Externalized configuration |

---

## 📁 Project Structure

```
salesforce-lead-sync/
├── src/
│   └── main/
│       ├── mule/
│       │   └── lead-sync.xml          ← Main flow
│       └── resources/
│           └── config.properties      ← Salesforce credentials
├── pom.xml                            ← Maven dependencies
└── README.md
```

---

## 👨‍💻 Author
---
> 🛠️ *Built as part of my MuleSoft learning journey in 2025*

**Firoz** — MuleSoft Certified Developer  
[LinkedIn](#) | [GitHub](#)
