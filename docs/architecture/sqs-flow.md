# SQS Flow — Asynchronous Notification Processing

## Overview

ShopNova uses **Amazon SQS (Simple Queue Service)** for asynchronous communication between the `order-service` and the `notification-service`. This decouples the two services — order creation is never blocked by email delivery.

```
order-service ──► SQS Queue ──► notification-service ──► Gmail SMTP ──► User Email
  (Producer)      (Buffer)         (Consumer)
```

---

## Why SQS?

### Problem with Synchronous HTTP Calls

The original architecture had `order-service` call `notification-service` directly over HTTP:

```
POST /api/orders
  ├── 1. Save order to MongoDB
  ├── 2. HTTP POST notification-service/notify  ← blocking, failure propagates
  └── 3. Return 201 to browser
```

**Issues:**
- If `notification-service` is down → order creation fails or is slow
- Network partition → order creation returns error even though order was saved
- Tight coupling → both services must be running simultaneously

### Solution with SQS

```
POST /api/orders
  ├── 1. Save order to MongoDB
  ├── 2. Return 201 to browser  ← immediate response
  └── 3. sendSqsNotification() ← fire-and-forget, async
         └── SQS.SendMessage (non-blocking)
```

**Benefits:**
- Order creation is fast and reliable regardless of email delivery
- `notification-service` can be down temporarily — messages accumulate in the queue
- Services can scale independently
- Built-in retry mechanism

---

## Producer: order-service

**File:** `services/order-service/src/controllers/orderController.js`

### Flow
1. `createOrder()` receives POST request
2. Validates request body (items, totalAmount, etc.)
3. Creates order document in MongoDB
4. **Immediately** sends HTTP 201 response to the browser
5. **Asynchronously** calls `sendSqsNotification(userEmail, orderId)`

### Message Format

The SQS message body is a JSON string:

```json
{
  "orderId": "664f2a3b1e8f4a001c2d3e4f",
  "userEmail": "customer@example.com",
  "message": "Order placed successfully"
}
```

### SQS Client Configuration

```javascript
const sqsClient = new SQSClient({ region: process.env.AWS_REGION || "us-east-1" });

const command = new SendMessageCommand({
  QueueUrl: process.env.SQS_QUEUE_URL,
  MessageBody: JSON.stringify({ orderId, userEmail, message: "Order placed successfully" })
});

await sqsClient.send(command);
```

### Error Handling

- If `SendMessage` fails, the error is **caught and logged** — it never propagates back to the HTTP response
- The order is already saved in MongoDB; the customer sees a successful response
- Operators can detect failures from CloudWatch Logs or the SQS `NumberOfMessagesSent` metric

---

## Consumer: notification-service

**File:** `services/notification-service/src/sqsConsumer.js`

### Polling Architecture

The consumer uses a **long-polling loop** (not a push/webhook):

```
notification-service starts
      │
      ▼
startSqsConsumer()
      │
      ▼
┌─── pollQueue() ──────────────────────────────────────┐
│    ReceiveMessage (WaitTimeSeconds=5, MaxMessages=5)  │
│         │                                            │
│    Messages returned?                                │
│         │                                            │
│    YES ─┼──► process each message                    │
│         │       │                                    │
│         │       ├── parse JSON body                  │
│         │       ├── send email via Nodemailer         │
│         │       └── DeleteMessage from queue          │
│         │                                            │
│    NO ──┘                                            │
│         │                                            │
│    setTimeout(pollQueue, 5000ms)  ──────────────────►│
└──────────────────────────────────────────────────────┘
```

### Configuration Constants

| Constant | Value | Purpose |
|---|---|---|
| `MAX_MESSAGES` | 5 | Max messages per poll (SQS max = 10) |
| `WAIT_TIME_SEC` | 5 | SQS long-poll wait (reduces empty responses) |
| `POLL_INTERVAL_MS` | 5000 | Delay between poll cycles |

### Message Processing Steps

1. `ReceiveMessageCommand` — retrieve up to 5 messages
2. For each message:
   - Parse `MessageBody` as JSON
   - Extract `userEmail` and `orderId`
   - Call Nodemailer to send HTML confirmation email
   - `DeleteMessageCommand` — remove from queue (prevents redelivery)
3. If email fails — message is **still deleted** (avoids infinite retry of undeliverable emails)
4. `setTimeout(pollQueue, 5000)` — wait 5 seconds, poll again

---

## SQS Queue Configuration

### Queue Type: Standard Queue

| Feature | Value |
|---|---|
| Queue Type | Standard (not FIFO) |
| Visibility Timeout | 30 seconds |
| Message Retention | 4 days |
| Maximum Message Size | 256 KB |
| Delivery | At-least-once |
| Long Polling | Enabled (WaitTimeSeconds = 5) |

### Visibility Timeout

When `notification-service` receives a message, it becomes **invisible** to other consumers for 30 seconds (the visibility timeout). If the message is processed and deleted within 30 seconds, it is gone. If not (e.g., the consumer crashes), the message reappears in the queue after 30 seconds and can be processed again.

This provides **automatic retry** without any additional code.

### Dead-Letter Queue (Recommended Enhancement)

Currently, if a message fails repeatedly, it stays in the main queue. A **Dead-Letter Queue (DLQ)** should be configured:

```
Main Queue ──[after 3 failed deliveries]──► DLQ
                                              │
                                          Operator
                                          inspects
                                          failed messages
```

---

## End-to-End SQS Timeline

```
T+0ms    Browser sends POST /api/orders
T+10ms   order-service validates request
T+50ms   Order saved to MongoDB
T+55ms   HTTP 201 sent to browser ← USER SEES SUCCESS
T+60ms   sendSqsNotification() called (async)
T+100ms  SQS.SendMessage completes (message in queue)

--- (5 second polling interval) ---

T+5000ms notification-service polls SQS (ReceiveMessage)
T+5100ms Message received, email composed
T+5500ms Gmail SMTP delivers email
T+5510ms SQS.DeleteMessage (message removed from queue)

--- User receives email confirmation within ~5-6 seconds ---
```

---

## Monitoring

| CloudWatch Metric | What it Tells You |
|---|---|
| `NumberOfMessagesSent` | Orders creating SQS events (should match order count) |
| `NumberOfMessagesReceived` | Messages processed by notification-service |
| `NumberOfMessagesDeleted` | Successfully processed messages |
| `ApproximateNumberOfMessagesNotVisible` | Messages being processed right now |
| `ApproximateAgeOfOldestMessage` | If this grows, notification-service may be down |
