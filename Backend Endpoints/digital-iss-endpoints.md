# DigitalIss API Endpoints

**Base path**: `/digital-iss`  
**Authorization**: All endpoints require a non-DirectClient authenticated user, except where noted.

---

## Get DigitalIss Hash IDs

Returns all DigitalIss hash IDs visible to the authenticated user for a given view type. Used to get the full list of IDs before fetching data in batch.

```
GET /digital-iss/{viewType}
```

**Path parameters**

| Parameter  | Values                            |
|------------|-----------------------------------|
| `viewType` | `strategy`, `account`, `prospect` |

**Request body**: None

**Response**: `application/json` — array of hash ID strings

**Example**
```
GET /digital-iss/account
```

---

## Get DigitalIss View Items by DigitalIss Hash IDs

Returns full view item data for a batch of DigitalIss hash IDs.

```
POST /digital-iss/{viewType}/batch
Content-Type: application/json
```

**Path parameters**

| Parameter  | Values                            |
|------------|-----------------------------------|
| `viewType` | `strategy`, `account`, `prospect` |

**Request body**
```json
{
  "ids": ["abc123", "def456"]
}
```

| Field | Type              | Description         |
|-------|-------------------|---------------------|
| `ids` | `array of string` | DigitalIss hash IDs |

**Response**: `application/json` — array of view item objects for the specified type

**Example**
```
POST /digital-iss/account/batch

{ "ids": ["abc123", "def456"] }
```

---

## Get DigitalIss by Account Hash IDs

Returns DigitalIss records for the given account hash IDs. Use this when you have an account ID and need its associated DigitalIss record.

```
POST /digital-iss/account/by-account-id/batch
Content-Type: application/json
```

**Request body**
```json
{
  "ids": ["abc123", "def456"]
}
```

| Field | Type              | Description      |
|-------|-------------------|------------------|
| `ids` | `array of string` | Account hash IDs |

**Response**: `application/json` — array of account DigitalIss view items

---

## Get DigitalIss by Strategy Hash IDs

Returns DigitalIss records for the given investment strategy hash IDs. Use this when you have a strategy ID and need its associated DigitalIss record.

```
POST /digital-iss/strategy/by-strategy-id/batch
Content-Type: application/json
```

**Request body**
```json
{
  "ids": ["abc123", "def456"]
}
```

| Field | Type              | Description                  |
|-------|-------------------|------------------------------|
| `ids` | `array of string` | Investment strategy hash IDs |

**Response**: `application/json` — array of strategy DigitalIss view items

---

## Get DigitalIss by Prospect Hash IDs

Returns DigitalIss records for the given prospect hash IDs. Use this when you have a prospect ID and need its associated DigitalIss record.

```
POST /digital-iss/prospect/by-prospect-id/batch
Content-Type: application/json
```

**Request body**
```json
{
  "ids": ["abc123", "def456"]
}
```

| Field | Type              | Description       |
|-------|-------------------|-------------------|
| `ids` | `array of string` | Prospect hash IDs |

**Response**: `application/json` — array of prospect DigitalIss view items

---

## Get DigitalIss History

Returns the audit history for a specific DigitalIss record. Currently only supported for the `account` view type.

```
GET /digital-iss/account/{digitalIssHashId}/history
```

**Path parameters**

| Parameter          | Description        |
|--------------------|--------------------|
| `digitalIssHashId` | DigitalIss hash ID |

**Request body**: None

**Response**: `application/json` — array of historical change records

**Example**
```
GET /digital-iss/account/abc123/history
```

---

## Update DigitalIss Status

Updates the status of a DigitalIss record. Requires elevated `DigitalIssApprove` permission.

```
PUT /digital-iss/{viewType}/{digitalIssHashId}/status
Content-Type: application/json
```

**Path parameters**

| Parameter          | Values                            |
|--------------------|-----------------------------------|
| `viewType`         | `strategy`, `account`, `prospect` |
| `digitalIssHashId` | DigitalIss hash ID                |

**Request body**: the target status as a JSON string

```json
"APPROVED"
```

**Valid status values**

> **Note**: These values are expected to change in the near future. Confirm with the backend team before use.

| Value      | Description                              |
|------------|------------------------------------------|
| `DRAFT`    | Record is in draft, pending approval     |
| `APPROVED` | Record has been approved                 |
| `ARCHIVED` | Record has been archived                 |

**Response**: `application/json` — empty success response

**Example**
```
PUT /digital-iss/account/abc123/status

"APPROVED"
```

---

## Generate Prospect DigitalIss _(provisional — may be removed)_

Generates a new DigitalIss record for a prospect. This endpoint may be removed — generation is expected to be triggered automatically on the approve-to-trade event.

```
POST /digital-iss/prospect/generate/{prospectHashId}
Content-Type: application/json
```

**Path parameters**

| Parameter        | Description      |
|------------------|------------------|
| `prospectHashId` | Prospect hash ID |

**Request body**: Empty or omitted

**Response**: Empty success response
