```
VERDICT: PASS
SLICE: S4   RANGE: cca258f..f1d12bf (S4 commits: a39a6d4 T-60, 3ea5ead T-61)
SUITE: JAVA_HOME=~/.sdkman/candidates/java/current mvn -q verify -Dmaven.test.failure.ignore=true (in .zenwave/work/review-S4 at f1d12bf)
       → passed. surefire 154 tests 0 fail 0 err 0 skip; failsafe 42 tests 0 fail 0 err 0 skip. No flaky (single run).
       Log noise only: "IllegalStateException: boom" for ORD-027, which the T-64 scheduler test causes on purpose.
BASELINE: untouched (git diff --stat over *.zfl *.zdl *openapi*.yml *asyncapi*.yml src/test/resources/data* is empty)

MODEL AXIS
- SHOULD FIX  T-61 src/test/java/com/arcadiaeditions/PlaceOrderFlowTest.java:894-902  the flow test never checks
  Fulfillment.cancellationReason or FulfillmentCancelled.reason/fulfillmentId/customerId. T-60 says cancellationReason =
  OrderCancelled.reason (zdl:116-119, CancelFulfillmentInput.reason "OrderCancelled.reason"; data.sql assumption
  "Fulfillment.cancellationReason = OrderCancelled.reason | PAYMENT_VOIDED"). The listener mapping
  OrdersCheckoutEventsListenerMapper.asCancelFulfillmentInput (implicit MapStruct same-name) runs only in this test,
  so if the mapping went wrong this test would still pass. Add cancellationReason == "PAYMENT_VOIDED" and
  event reason == "PAYMENT_VOIDED", fulfillmentId == fulfillment.getFulfillmentId(), customerId == "CUS-FLOW-CAPTURE".
- SHOULD FIX  T-60 src/test/java/com/arcadiaeditions/fulfillment/shipping/FulfillmentShippingServiceTest.java:264,293,305,315,330
  reasons used as input ("payment_capture_failed", "customer_request", "payment_declined", "other", "x") are not values
  OrderCancelled.reason can carry. The approved data says it is the StockReleaseReason name (PAYMENT_VOIDED for ORD-013,
  per the data.sql assumption at line 75 and the FUL-010 fixture). "customer_request" also implies a cancel path the
  models don't have. Use PAYMENT_VOIDED (ORD-013, READY_TO_SHIP case) and the real names elsewhere.
- NOTE  T-61 PlaceOrderFlowTest.java:904-906  "cancelled once" is hasSize(1) inside await().untilAsserted: the check
  passes on the first poll that sees one event, so a duplicate OrderCancelled that arrives later goes unseen. It is good
  enough because the check runs after OrderCancelledNotificationSent, which comes after OrderCancelled. A firmer check
  would repeat the count after the await block.
- Confirmed OK: cancelFulfillment (FulfillmentShippingServiceImpl.java:132-150) loads by orderId, moves only
  SCHEDULED|READY_TO_SHIP to CANCELLED, sets cancelledAt (clock) and cancellationReason, saves, emits exactly one
  FulfillmentCancelled (EventsMapper maps reason from cancellationReason), and returns Optional.empty() with no event
  when there is no Fulfillment (ORD-014), it is FAILED (ORD-007) or it is CANCELLED (ORD-024, redelivery). All five
  cases are unit tested, the READY_TO_SHIP one built inline (FUL-001, paymentCapturedAt set). The OrderCancelled ->
  cancelFulfillment listener is wired (OrdersCheckoutEventsListener.java:29-32). The flow test proves end
  orderCancelled with Fulfillment CANCELLED and one FulfillmentCancelled. Nothing out of scope.

STANDARDS AXIS
- SHOULD FIX  PlaceOrderFlowTest.java:93-95  T-61 changed the capture-failure end, but the class javadoc entry for it
  was not updated. It still lists "FulfillmentScheduled, PaymentCaptureFailed, PaymentVoided, StockReleased,
  OrderCancelled", without cancelFulfillment/FulfillmentCancelled, and cites zfl:172-182, which is now
  confirmStockReservation (capturePayment is zfl:190-200, cancelFulfillment zfl:311-320). The class javadoc lists
  each end with its ZFL lines (T-72 asks for the same fix on T-70).
- NOTE  FulfillmentShippingServiceImpl.java:141  FulfillmentTransitions.ensureCanCancelFulfillment(f) runs after a
  filter that already lets only SCHEDULED|READY_TO_SHIP through, so it can never throw. It is harmless and keeps the
  generated guard in use. Either drop the filter and catch the guard, or leave it as is.
PROPOSALS: none (P-03 known, not re-reported)
NOT CHECKED: behavior under concurrent OrderCancelled redelivery (optimistic lock on Fulfillment.version), with no
  test for it; the warehouse consumer of FulfillmentCancelled, which is outside the flow.
```
