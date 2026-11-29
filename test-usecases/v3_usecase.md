### V3: Blast radius

**Prerequisites:** Run during [V2](v2_usecase.md), while the gateway is slow
and the breaker is open.

**What it tests:** Shows how separate Thread pool prevents refund feature when payment is broken. It shows whether a gateway failure stays contained so unrelated
parts of payment-service keep working. "Blast radius" means how much of the
system one failure affects.

**Action:** During V2, send the refund events. Refund feature should work. Also poll `GET /payments/{id}` at 50 req/s using an existing
payment ID and it should remain responsive.

### Send a refund request

Run these commands from the repository root in a local test environment. The
refund is simulated, but it changes the payment's database status. Sending the
event directly does not cancel the booking.

1. **Before starting V2**, create a booking while the gateway is healthy, or
   use an existing payment. To create a booking:

   ```sh
   curl -fsS -X POST http://localhost:8081/bookings \
     -H 'Content-Type: application/json' \
     -d '{"eventId":"11111111-1111-1111-1111-111111111111","userId":"22222222-2222-2222-2222-222222222222","seats":2,"amount":40.00}'
   ```

   Note the `id` in the response: this is the **booking ID**. Payment
   processing is asynchronous, so the booking response alone does not mean
   the payment has completed.

2. Find a payment for that booking and wait until its status is `COMPLETED`:

   ```sh
   docker compose -f infra/docker-compose.yml exec -T payment-postgres \
     psql -U payment -d payments \
     -c "SELECT id, booking_id, status FROM payments ORDER BY created_at DESC LIMIT 20;"
   ```

   Copy the matching row's `booking_id` and payment `id` into the same
   terminal where you will run the remaining commands:

   ```sh
   BOOKING_ID="paste-booking-id"
   PAYMENT_ID="paste-payment-id"
   ```

   The refund processor only changes `COMPLETED` payments. A missing,
   `PROCESSING`, `FAILED`, or already `REFUNDED` payment will not be refunded.
   Prepare additional completed payments if you want to send multiple refunds.

3. Start V2 and confirm that the gateway is slow and the breaker is `OPEN`.
   While it is open, publish the refund event to Kafka:

   ```sh
   printf '%s|{"bookingId":"%s"}\n' "$BOOKING_ID" "$BOOKING_ID" |
     docker compose -f infra/docker-compose.yml exec -T kafka \
       /opt/kafka/bin/kafka-console-producer.sh \
       --bootstrap-server localhost:9092 \
       --topic payment.refund.requested \
       --property parse.key=true \
       --property 'key.separator=|'
   ```

   The Kafka key and JSON `bookingId` are the **booking ID**, not the payment
   ID. This is a direct test of the refund consumer; normally booking-service
   publishes the event when a completed payment arrives for a cancelled booking.

4. Query the payment using the **payment ID**:

   ```sh
   { 
     for i in {1..500}; do curl -s -w "\nHTTP_STATUS:%{http_code}\n---\n" "http://localhost:8082/payments/$PAYMENT_ID" & sleep 0.02; done; wait; 
     }

   ```
   Check for `"status":"REFUNDED"`. Processing is asynchronous, so repeat the
   query after a short wait if necessary.

**Expected behavior:**

- Payment queries remain responsive: p95 under 200ms with zero errors. Their
  separate Hikari `query-pool` reserves connections independently of charge
  DB activity.
- Refunds continue to be processed by their own `refund-listener`; the
  breaker pauses only `charge-listener`.

**Why it matters:** This measures isolation of query connections and refund
threads, not all shared resources. [V8](v8_usecase.md) compares the outcome
with the gateway protections disabled.
