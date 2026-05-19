# Users Team Endpoint

**Base path**: `/api/users`  
**Authorization**: Authenticated users only.

---

## Get Team Members Filtered by Authorized Action

Returns team members who have a specific authorized action (permission). Use this to fetch a filtered subset of team members — for example, to populate an approver picker.

```
GET /api/users/team/{authorizedActionFilter}
```

**Path parameters**

| Parameter               | Values                   | Description                                      |
|-------------------------|--------------------------|--------------------------------------------------|
| `authorizedActionFilter` | `digital-iss-approvers` | Returns only team members with `DigitalIssApprove` permission |

**Query parameters**

| Parameter | Type     | Required | Description                                                       |
|-----------|----------|----------|-------------------------------------------------------------------|
| `teamId`  | `string` | No       | Hash ID of a specific team to filter by. Omit to use the caller's own team. |

**Request body**: None

**Response**: `application/json` — array of `TeamMemberResponse` objects

**Response fields**

| Field             | Type              | Description                                                    |
|-------------------|-------------------|----------------------------------------------------------------|
| `id`              | `number`          | Integer user ID                                                |
| `userHashId`      | `string`          | Encoded hash ID for the user — use this as the stable reference |
| `fName`           | `string`          | First name                                                     |
| `lName`           | `string`          | Last name                                                      |
| `fullName`        | `string`          | First + last name combined                                     |
| `email`           | `string`          | Email address                                                  |
| `role`            | `string`          | User's role on the team                                        |
| `phone`           | `string`          | Phone number                                                   |
| `joinedStatus`    | `string`          | Whether the user has joined (`"active"`, etc.)                 |
| `teamAttributes`  | `array of string` | `["Admin"]` if the user is a team admin; otherwise `[]`        |
| `userCreatedTime` | `string`          | ISO timestamp of account creation                              |
| `userUpdatedTime` | `string`          | ISO timestamp of last account update                           |

**Example request**
```
GET /api/users/team/digital-iss-approvers
```

**Example response**
```json
[
  {
    "id": 42,
    "userHashId": "abc123",
    "fName": "Jane",
    "lName": "Smith",
    "fullName": "Jane Smith",
    "email": "jane.smith@example.com",
    "role": "Portfolio Manager",
    "phone": "555-1234",
    "joinedStatus": "active",
    "teamAttributes": ["Admin"],
    "userCreatedTime": "2023-01-15T10:00:00Z",
    "userUpdatedTime": "2024-06-01T08:30:00Z"
  }
]
```

---

## Supported `authorizedActionFilter` Values

| Path value              | Permission filtered on   | Use case                                     |
|-------------------------|--------------------------|----------------------------------------------|
| `digital-iss-approvers` | `DigitalIssApprove`      | Fetch users who can approve DigitalIss records |

> Additional filter values may be added over time as new authorized action types are exposed.
