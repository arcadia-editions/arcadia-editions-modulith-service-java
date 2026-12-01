# Check: place-order-flow at 2dc4520 (afk/place-order-flow)

Result: 1 candidate task (T-76, a flow test). No code, model, wiring or compile gap.

## Checks run

- Lint `lint-zdl.sh --strict ../arcadia-editions-modulith-api`: 6 ZDL OK, exit 0 (no errors, no `zdl.data-lineage` warnings left).
- Staleness: working-copy ZDL/OpenAPI identical to the packaged `service-all` 0.10.3 (`pom.xml` and `@import` agree).
- ZFL <-> ZDL identities: every `@zdl(...)` path maps through the overlay; all 20 commands of the `systems` block exist in the ZDLs; `@compensates` name commands (authorizePayment, reserveStock, startOrderCheckout, scheduleFulfillment).
- `mvn compile` clean (BUILD ok). `TODO` markers in `src/main`: only `InventoryBackofficeServiceImpl` (createInventoryPosition, receiveStock, adjustStock) and `ProductCatalogServiceImpl`: not in the flow (not in the ZFL `systems` block), not a gap of this flow. No `compile stub` text left.
- MapStruct unmapped targets: none on any listener mapper. The ones left are event mappers whose fields the services set by hand (PaymentRetryExhausted reason/exhaustedAt, PaymentRetried retriedAt, PaymentCaptureFailed/PaymentVoided reason, StockReleased reason/items, StockReservationConfirmed items, StockUnavailable.unavailableItems, OrderConfirmationRejected reason/rejectedAt) and entity-initial `update(new X(), input)` mappers: each verified set in the service code. Product/backoffice event mappers are outside the flow.
- Listener wiring (ZDL `@listener` vs `@ApplicationModuleListener`): all wired. releaseStock x4 (PaymentDeclined, PaymentRetryExhausted, PaymentVoided, PaymentVoidFailed), scheduleFulfillment, recordPaymentCaptured, cancelFulfillment, sendOrderConfirmation, sendStockUnavailableNotification, sendOrderCancelledNotification, authorizePayment, reauthorizePayment (PaymentRetried), retryPayment (PaymentFailed), capturePayment, voidPayment x3 (OrderConfirmationRejected, FulfillmentFailed, PaymentCaptureFailed), confirmOrder, cancelOrder. expireReservation is driven by `ReservationExpiredScheduler` (the `@timer`), `getPaymentStatus` by the direct call allowed in `orders.checkout`/`catalog.inventory` `package-info`.
- Decisions not counted: P-01..P-03, `ReservationExpiredScheduler` findAll scan.

## Evidence per ZFL step and end

Every command of the flow has a non-stub body with its ZDL guard, transition and events (read in `PaymentsProcessingServiceImpl`, `InventoryServiceImpl`, `OrdersCheckoutServiceImpl`, `FulfillmentShippingServiceImpl`, `NotificationsConsumerServiceImpl`): startOrderCheckout (409 path with noRollbackFor), reserveStock, authorizePayment (REQUIRES_NEW, 30 s, processor_error), retryPayment, reauthorizePayment (backoff, stale guard), confirmOrder (+ rejections), confirmStockReservation (NOT_HELD), scheduleFulfillment, capturePayment, recordPaymentCaptured, voidPayment, releaseStock, expireReservation (+ getPaymentStatus), cancelOrder, cancelFulfillment, the three notification commands. Redelivery is a no-op, no event, in each.

Flow tests (PlaceOrderFlowTest, PlaceOrderFlowReservationExpiredTest):

| ZFL end | branch | flow test |
|---|---|---|
| completed | direct | `completed_startCheckoutToOrderConfirmationSent` |
| completed | after retry | `completed_paymentRetriedThenAuthorizedToOrderConfirmationSent` |
| stockGone | | `stockGone_startCheckoutToStockUnavailableNotificationSent` |
| orderCancelled | declined | `orderCancelled_paymentDeclinedToOrderCancelledNotificationSent` |
| orderCancelled | retries exhausted | `orderCancelled_paymentRetryExhaustedToOrderCancelledNotificationSent`, `retryLoop_*` (2) |
| orderCancelled | fulfillment failed | `orderCancelled_fulfillmentFailedToOrderCancelledNotificationSent` |
| orderCancelled | capture failed | `orderCancelled_paymentCaptureFailedToOrderCancelledNotificationSent` |
| orderCancelled | void refused | `orderCancelled_paymentVoidFailedToOrderCancelledNotificationSent` |
| orderCancelled | timer expired | `reservationExpired_noPaymentStarted_*`, `reservationExpired_paymentInFlight_*` |
| orderCancelled | late authorization | `lateAuthorization_*` (3) |
| notificationFailed | ORDER_CONFIRMATION | `notificationFailed_startCheckoutToNotificationDeliveryFailed` |
| notificationFailed | ORDER_CANCELLED | `notificationFailed_orderCancelledToNotificationDeliveryFailed` |
| notificationFailed | STOCK_UNAVAILABLE | none at flow level (unit only, `NotificationsConsumerServiceTest.java:336`) -> T-76 |

## Candidate tasks

- [ ] T-76 mechanical AFK Flow test notification failed, stock-unavailable branch: StartOrderCheckout with SKU-004 (zero available) and a `@fail.invalid` customerEmail > StockUnavailable > sendStockUnavailableNotification[failed] > NotificationDeliveryFailed (type STOCK_UNAVAILABLE) > end notificationFailed. Assert: 409 answered, no Order and no StockReservation created (counters of SKU-004 unchanged), Notification FAILED with the skus and the notificationId of the event, event.recipient, no StockUnavailableNotificationSent for the order, exactly one NotificationDeliveryFailed. Add the branch to the class javadoc of PlaceOrderFlowTest (end notificationFailed lists it next to the two existing ones); mirror `notificationFailed_startCheckoutToNotificationDeliveryFailed` and `stockGone_startCheckoutToStockUnavailableNotificationSent` (same file). Tests only.
      model: ../arcadia-editions-architecture/business-flows/place-order-flow.zfl:223-234, ../arcadia-editions-architecture/business-flows/place-order-flow.zfl:336-345, ../arcadia-editions-modulith-api/notifications-consumer-domain-model.zdl:92-94
      test data: SKU-004 stock (zero available, data.sql header), the `@fail.invalid` e-mail domain of ORD-015; no new fixture (the order is placed through POST start-checkout like the other flow tests). Note for the gate: no ORD-0xx chain has Notification STOCK_UNAVAILABLE:FAILED (ORD-020 is SENT); the service test builds it inline.
      tests: PlaceOrderFlowTest
      blocked by: none

## Notes, not gaps (no task)

- `reauthorizePayment[declined]` (ZFL:138-146 `@outcome(declined)`) is proved at service level (`reauthorizePaymentDeclinedTest`, ORD-008) only; the flow tests cover fail > retry > authorized and fail x3 > exhausted. Its downstream chain is the one the `declined` flow test already proves (PaymentDeclined > releaseStock > cancelOrder). Needs a spy provider (no stand-in trigger fails once then declines); judged not worth a task.
- `capturePayment` on a Payment in a state other than AUTHORIZED/CAPTURED/CAPTURE_FAILED/VOIDED (e.g. VOID_FAILED, AUTHORIZATION_REQUESTED) throws from `PaymentTransitions`; no flow path produces it. Also `orElseThrow()` when no Payment. Unreachable on the flow.
- Open, accepted: P-03 stranded AUTHORIZATION_REQUESTED (B for the next iteration), backoff and processor call hold a listener thread (S1/S2 review notes), no cross-instance lock on the timer (S5 note), T-66 NOT_HELD wording ZFL comment vs ZDL (person's call).
- Not in the flow, left as generated: `InventoryBackofficeService` (receiveStock, adjustStock `TODO: implement`), `ProductCatalogService`.
