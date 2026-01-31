# Alert docs

**Base URL:** `http://localhost:3000`  
**Base Path:** `/alerts`

## 🏷️ Alert Types & Severity

### Alert Types

| Type                   | Description                            |
| ---------------------- | -------------------------------------- |
| `ML_FAILURE_PREDICTED` | Prediksi machine akan failure          |
| `ML_TOOL_WEAR_WARNING` | Tool wear mencapai threshold           |
| `ML_POWER_ANOMALY`     | Anomali pada power consumption         |
| `ML_THERMAL_WARNING`   | Anomali suhu (air/process temperature) |
| `ML_SENSOR_ANOMALY`    | Anomali pada sensor readings           |

### Severity Levels

| Level      | Description               | Action Required           |
| ---------- | ------------------------- | ------------------------- |
| `critical` | Immediate action required | Stop operation            |
| `high`     | Urgent, fix soon          | Schedule maintenance ASAP |
| `medium`   | Moderate priority         | Plan maintenance          |
| `low`      | Monitor only              | No immediate action       |

---

## 📡 API Endpoints

### 1. Get All Unresolved Alerts

Get list of all unresolved alerts (summary only).

**Endpoint:** `GET /alerts`

**Request:**

```http
GET /alerts
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "status": "success",
  "message": "Alerts summary retrieved successfully",
  "data": [
    {
      "id": 125,
      "machine_id": "M_H_09",
      "type": "ML_FAILURE_PREDICTED",
      "severity": "high",
      "message_preview": "Machine failure predicted with 89% confidence. Immediate maintenance required...",
      "created_at": "2025-12-12T09:00:00.000Z"
    },
    {
      "id": 126,
      "machine_id": "M_H_12",
      "type": "ML_TOOL_WEAR_WARNING",
      "severity": "medium",
      "message_preview": "Tool wear level at 85%. Consider scheduling maintenance...",
      "created_at": "2025-12-12T09:15:00.000Z"
    }
  ]
}
```

**Notes:**

- Hanya return alerts dengan `resolved = false`
- Message dipotong ke 150 karakter (dengan `...`)
- Sorted by `created_at DESC` (terbaru dulu)

---

### 2. Get Alert by ID

Get full details of specific alert including ML diagnostics.

**Endpoint:** `GET /alerts/:id`

**Request:**

```http
GET /alerts/125
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "status": "success",
  "message": "Alert retrieved successfully",
  "data": {
    "id": 125,
    "machine_id": "M_H_09",
    "type": "ML_FAILURE_PREDICTED",
    "severity": "high",
    "message": "Machine failure predicted with 89% confidence. Immediate maintenance required based on multiple anomaly indicators.",
    "data": {
      "prediction": "FAILURE",
      "confidence": 0.89,
      "overall_health": 0.45,
      "diagnostics": {
        "severity": "HIGH",
        "condition": "Critical maintenance required",
        "anomalies": [
          {
            "type": "tool_wear",
            "severity": "HIGH",
            "value": 200,
            "threshold": 180,
            "description": "Tool wear exceeds safe operating limits"
          },
          {
            "type": "temperature",
            "severity": "MEDIUM",
            "value": 312,
            "normal_range": "295-310",
            "description": "Process temperature elevated"
          }
        ],
        "recommendations": [
          "Immediate tool inspection and replacement recommended",
          "Check cooling system efficiency",
          "Schedule comprehensive maintenance within 24 hours"
        ]
      },
      "raw_data": {
        "air_temperature": 301.5,
        "process_temperature": 312.4,
        "rotational_speed": 1420,
        "torque": 45.2,
        "tool_wear": 200
      }
    },
    "resolved": false,
    "resolved_at": null,
    "resolved_by": null,
    "created_at": "2025-12-12T09:00:00.000Z",
    "updated_at": "2025-12-12T09:00:00.000Z"
  }
}
```

**Response 404:**

```json
{
  "status": "error",
  "message": "Alert not found"
}
```

**Response 400:**

```json
{
  "status": "error",
  "message": "Valid alert ID is required"
}
```

---

### 3. Get Alerts by Severity

Filter alerts by severity level.

**Endpoint:** `GET /alerts/severity/:severity`

**Valid severity values:** `low`, `medium`, `high`, `critical`

**Request:**

```http
GET /alerts/severity/critical
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "status": "success",
  "message": "critical severity alerts retrieved successfully",
  "data": [
    {
      "id": 127,
      "machine_id": "M_L_05",
      "type": "ML_FAILURE_PREDICTED",
      "severity": "critical",
      "message": "Imminent machine failure detected...",
      "data": {
        /* full ML data */
      },
      "resolved": false,
      "created_at": "2025-12-12T10:00:00.000Z"
    }
  ]
}
```

**Response 400:**

```json
{
  "status": "error",
  "message": "Valid severity level is required (low, medium, high, critical)"
}
```

---

### 4. Get Alert Statistics

Get comprehensive statistics about alerts.

**Endpoint:** `GET /alerts/stats`

**Request:**

```http
GET /alerts/stats
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "status": "success",
  "message": "Alert statistics retrieved successfully",
  "data": {
    "total": 150,
    "unresolved": 25,
    "resolved": 125,
    "bySeverity": {
      "low": 30,
      "medium": 60,
      "high": 45,
      "critical": 15
    },
    "unresolvedBySeverity": {
      "low": 5,
      "medium": 8,
      "high": 10,
      "critical": 2
    }
  }
}
```

**Description:**

- `total` - Total alerts (resolved + unresolved)
- `unresolved` - Alerts yang belum di-handle
- `resolved` - Alerts yang sudah di-handle
- `bySeverity` - Breakdown semua alerts by severity
- `unresolvedBySeverity` - Breakdown unresolved alerts by severity

---

### 5. generate alert

alert di generate ketika call api machine/condition
dibatasi duplikasi jika alert serupa sudah ada dalam 1 jam terakhir

### 6. Resolve Alert

Mark alert as resolved (handled by engineer).

**Endpoint:** `PATCH /alerts/:id/resolve`

**Request:**

```http
PATCH /alerts/125/resolve
Authorization: Bearer <token>
Content-Type: application/json

{
  "resolved_by": "engineer.john@company.com"
}
```

**Body Parameters:**

- `resolved_by` (string, optional) - User email/ID yang resolve
  - Jika tidak disediakan, akan gunakan `req.user.email` atau `req.user.id`
  - Jika auth data tidak ada, default: `"unknown"`

**Response 200:**

```json
{
  "status": "success",
  "message": "Alert resolved successfully",
  "data": {
    "id": 125,
    "machine_id": "M_H_09",
    "type": "ML_FAILURE_PREDICTED",
    "severity": "high",
    "message": "Machine failure predicted...",
    "data": {
      /* ... */
    },
    "resolved": true,
    "resolved_at": "2025-12-12T12:00:00.000Z",
    "resolved_by": "engineer.john@company.com",
    "created_at": "2025-12-12T09:00:00.000Z",
    "updated_at": "2025-12-12T12:00:00.000Z"
  }
}
```

**Response 400 - Already Resolved:**

```json
{
  "status": "error",
  "message": "Alert is already resolved",
  "data": {
    "resolved_at": "2025-12-12T12:00:00.000Z",
    "resolved_by": "engineer.john@company.com"
  }
}
```

**Response 404:**

```json
{
  "status": "error",
  "message": "Alert not found"
}
```

**Notes:**

- Alert yang resolved tidak akan muncul di `GET /alerts` (list)
- Alert masih bisa diakses via `GET /alerts/:id` untuk audit trail
- Action ini **tidak menghapus** alert, hanya update status

---

## 📊 Alert Schema

### Database Structure

```sql
CREATE TABLE alert (
  id SERIAL PRIMARY KEY,
  machine_id VARCHAR(100) NOT NULL,
  type VARCHAR(100) NOT NULL,
  severity VARCHAR(20) NOT NULL CHECK (severity IN ('low', 'medium', 'high', 'critical')),
  message TEXT NOT NULL,
  data JSONB,
  resolved BOOLEAN DEFAULT false NOT NULL,
  resolved_at TIMESTAMP,
  resolved_by VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_alert_resolved ON alert (resolved);
CREATE INDEX idx_alert_machine_resolved ON alert (machine_id, resolved);
```

### Field Descriptions

| Field         | Type         | Description                                |
| ------------- | ------------ | ------------------------------------------ |
| `id`          | INTEGER      | Primary key, auto-increment                |
| `machine_id`  | VARCHAR(100) | Machine product ID (e.g., "M_H_09")        |
| `type`        | VARCHAR(100) | Alert type (see Alert Types section)       |
| `severity`    | VARCHAR(20)  | Alert severity level                       |
| `message`     | TEXT         | Human-readable alert message               |
| `data`        | JSONB        | ML diagnostics, anomalies, recommendations |
| `resolved`    | BOOLEAN      | Alert sudah di-handle atau belum           |
| `resolved_at` | TIMESTAMP    | Waktu alert di-resolve                     |
| `resolved_by` | VARCHAR(100) | User yang resolve (email/ID)               |
| `created_at`  | TIMESTAMP    | Waktu alert dibuat                         |
| `updated_at`  | TIMESTAMP    | Waktu terakhir di-update                   |

### Data Field Structure (JSONB)

```json
{
  "prediction": "FAILURE",
  "confidence": 0.89,
  "overall_health": 0.45,
  "diagnostics": {
    "severity": "HIGH",
    "condition": "Critical maintenance required",
    "anomalies": [
      {
        "type": "tool_wear",
        "severity": "HIGH",
        "value": 200,
        "threshold": 180,
        "description": "Tool wear exceeds safe operating limits"
      }
    ],
    "recommendations": [
      "Immediate tool inspection required",
      "Schedule maintenance within 24 hours"
    ]
  },
  "raw_data": {
    "air_temperature": 301.5,
    "process_temperature": 312.4,
    "rotational_speed": 1420,
    "torque": 45.2,
    "tool_wear": 200
  }
}
```

## 🔄 Alert Lifecycle

````
┌──────────────────────────────────────────────────────────────┐
│ 1. CREATED (resolved = false)                                │
│    - Alert auto-generated oleh ML service                    │
│    - Muncul di GET /alerts                                   │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│ 2. ACTIVE                                                    │
│    - Engineer review alert details                           │
│    - Inspect machine                                         │
│    - Perform maintenance                                     │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│ 3. RESOLVED (resolved = true)                                │
│    - PATCH /alerts/:id/resolve                               │
│    - Tidak muncul di GET /alerts                             │
│    - Masih ada di database (audit trail)                     │
└──────────────────────────────────────────────────────────────┘

---

## 📝 Usage Examples

### Example 1: Dashboard - Get Unresolved Alerts

```bash
curl -X GET http://localhost:3000/alerts \
  -H "Authorization: Bearer eyJhbGc..."
````

### Example 2: Alert Details

```bash
curl -X GET http://localhost:3000/alerts/125 \
  -H "Authorization: Bearer eyJhbGc..."
```

### Example 3: Filter Critical Alerts

```bash
curl -X GET http://localhost:3000/alerts/severity/critical \
  -H "Authorization: Bearer eyJhbGc..."
```

### Example 4: Get Statistics

```bash
curl -X GET http://localhost:3000/alerts/stats \
  -H "Authorization: Bearer eyJhbGc..."
```

### Example 5: Resolve Alert

```bash
curl -X PATCH http://localhost:3000/alerts/125/resolve \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json" \
  -d '{
    "resolved_by": "engineer@company.com"
  }'
```

## 🚀 Integration with ML Service

Alerts di-generate otomatis oleh ML Service endpoint:

**Endpoint:** `GET /ml/machines/condition`

**Flow:**

1. ML Service predict semua machines
2. Jika detect anomaly → Generate alert di **background**
3. Alert tersimpan di database
4. Alert muncul di `GET /alerts`

**Karakteristik:**

- 🔒 Deduplication otomatis (prevent spam)
- 📊 Alert hanya dibuat jika severity HIGH/CRITICAL atau prediction FAILURE
