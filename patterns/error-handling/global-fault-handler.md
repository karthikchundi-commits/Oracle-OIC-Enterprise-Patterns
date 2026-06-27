# Pattern: Global Fault Handler

## Category
Error Handling

## Problem
In enterprise OIC deployments with dozens of integration flows, each flow independently handles errors — leading to inconsistent error logging, missed alerts, and no centralized visibility into integration failures across the estate.

## Solution
Implement a reusable Global Fault Handler sub-integration that all flows invoke on failure. This centralizes error capture, notification, and logging into a single pattern.

## Architecture

```
Integration Flow (any)
        |
        | on fault
        v
Global Fault Handler Sub-Integration
        |
        |-- Log to OIC Monitoring
        |-- Write to Error Table (DB Adapter)
        |-- Send Email/SMS Alert
        |-- Publish to Error Queue (optional)
        |-- Return structured error response
```

## Implementation

### Step 1 — Create the Global Fault Handler Integration

Create a new OIC integration of type **Orchestration (App Driven)**:
- Name: `GLOBAL_FAULT_HANDLER_01`
- Version: 1.0
- Description: Centralized error handling for all enterprise integrations

### Step 2 — Define the Input Payload

```json
{
  "errorContext": {
    "integrationName": "string",
    "integrationVersion": "string",
    "instanceId": "string",
    "errorCode": "string",
    "errorMessage": "string",
    "errorDetail": "string",
    "sourceSystem": "string",
    "targetSystem": "string",
    "businessKey": "string",
    "timestamp": "datetime",
    "environment": "string"
  }
}
```

### Step 3 — Invoke from Any Integration's Global Fault Handler

In each integration, configure the Global Fault Handler scope:

```
Fault Handler Scope
└── Assign — populate errorContext payload
└── Invoke — GLOBAL_FAULT_HANDLER_01
└── Return fault response
```

### Step 4 — Error Notification (Email Adapter)

Configure the notification action within the handler:
- **To:** integration-ops@yourcompany.com
- **Subject:** `[OIC ERROR] {integrationName} | {errorCode} | {timestamp}`
- **Body:** Include full errorContext payload + OIC instance URL for direct navigation

### Step 5 — Error Persistence (DB Adapter or ATP)

Write error details to a central error log table:

```sql
CREATE TABLE OIC_ERROR_LOG (
    ERROR_ID        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    INTEGRATION_NAME VARCHAR2(200),
    INSTANCE_ID     VARCHAR2(100),
    ERROR_CODE      VARCHAR2(100),
    ERROR_MESSAGE   VARCHAR2(4000),
    SOURCE_SYSTEM   VARCHAR2(100),
    TARGET_SYSTEM   VARCHAR2(100),
    BUSINESS_KEY    VARCHAR2(500),
    ERROR_TIMESTAMP TIMESTAMP,
    ENVIRONMENT     VARCHAR2(50),
    RESOLVED_FLAG   VARCHAR2(1) DEFAULT 'N',
    CREATED_DATE    TIMESTAMP DEFAULT SYSTIMESTAMP
);
```

## Configuration Considerations

| Consideration | Recommendation |
|---|---|
| Recursion risk | Add a flag to prevent the fault handler itself from recursively calling itself on error |
| Asynchronous flows | For async integrations, use a message queue rather than synchronous fault handler invocation |
| Sensitive data | Mask PII and financial data in error payloads before logging |
| Alert fatigue | Implement throttling — send max 1 alert per integration per 15-minute window |
| OIC version | Pattern applies to OIC Gen 2 and OIC 3; adapter configuration steps differ slightly |

## Real-World Context

This pattern was refined across enterprise deployments handling 500K+ monthly integration transactions in financial and energy operations environments. The centralized error log enabled:
- 60% reduction in mean-time-to-detect (MTTD) for integration failures
- Single-pane visibility across 40+ concurrent OIC integration flows
- Automated escalation for SLA-breaching errors within 5-minute windows

## Related Patterns
- [Dead Letter Queue](dead-letter-queue.md)
- [Alert Framework](../monitoring/alert-framework.md)
- [Instance Tracking](../monitoring/instance-tracking.md)
