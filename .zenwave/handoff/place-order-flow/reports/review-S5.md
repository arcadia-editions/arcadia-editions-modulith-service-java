```
VERDICT: PASS
SLICE: S5   RANGE: 5d93296..18db72e (S5 commits: 76b3381 T-62, ff8301f T-63, f31e75a T-64, aae630e T-65)
SUITE: JAVA_HOME=~/.sdkman/candidates/java/current mvn -q verify -Dmaven.test.failure.ignore=true
       (in .zenwave/work/review-S5 at 18db72e, 3m51s)
       → passed. surefire 157 tests 0 fail 0 err 0 skip; failsafe 42 tests 0 fail 0 err 0 skip. No flaky (single run).
       PlaceOrderFlowReservationExpiredTest 2/2 (40.6 s), InventoryServiceTest 21/21, PaymentsProcessingServiceTest 55/55,
       ModularityTest 2/2. Log noise only: "expireReservation ORD-027 failed" ERROR, which the T-64 test causes on purpose.
BASELINE: untouched (git diff --stat over *.zfl *.zdl *openapi*.yml *asyncapi*.yml src/test/resources/data* is empty)

MODEL AXIS
- NOTE  T-64 src/main/java/com/arcadiaeditions/catalog/inventory/scheduling/ReservationExpiredScheduler.java:60-77
  The ZFL fires ReservationExpired once ("@time 10 minutes after OrderCreated", zfl:268-278). This scheduler fires it
  again every 30 s for as long as a line stays RESERVED. Each later fire is a no-op with no event, because
  expireReservation is idempotent, so no outcome changes. But an order whose payment "owns the end" stays in the scan
  until payment moves the line. A Payment stuck in AUTHORIZATION_REQUESTED (for example, after a crash during the
  processor call) is polled forever and calls getPaymentStatus each time. The models have no end for that state.
  No proposal written: it only costs a little load, and the orchestrator or a person can decide whether it is a gap.
- NOTE  T-65 src/test/java/com/arcadiaeditions/PlaceOrderFlowReservationExpiredTest.java:207
  scenario.stimulate(...) runs expireDueReservations inside one Scenario transaction. So in this test, ORD-027 and
  ORD-028 share one transaction. In production the scheduler has no outer transaction, so each order gets its own
  (InventoryServiceImpl is @Transactional at class level). The "one failure does not stop the others" behavior is
  proven only by the in-memory unit test (InventoryServiceTest reservationExpiredTimerFailureOfOneOrderDoesNotStopTheOthersTest),
  not against JPA. This is acceptable for the flow outcome, which this test does prove.
- NOTE  docs/tasks.md T-62 `model:` points at payments-processing-domain-model.zdl:163-164, which are the
  @transition/voidPayment lines. getPaymentStatus is at :166-167. This is a stale board pointer, not a code issue.
- Confirmed OK:
  - T-62 getPaymentStatus (PaymentsProcessingServiceImpl.java:367-381) is read-only (readOnly tx, no save). It returns
    NO_PAYMENT with noPayment.orderId when findByOrderId is empty. Otherwise it returns STARTED with
    started{orderId,status} for any status, AUTHORIZATION_REQUESTED included. This matches ZDL GetPaymentStatusResult
    / NoPaymentResult / PaymentStartedResult and "STARTED for any existing Payment". Tested with ORD-027 (none) and
    ORD-002/ORD-028 (AUTHORIZATION_REQUESTED).
  - T-63 expireReservation (InventoryServiceImpl.java:244-266) works as follows:
    - Loads by orderId and keeps only RESERVED lines.
    - Nothing RESERVED: a no-op with no event, before any call to payments (late fire / redelivery, zfl:280-284).
    - Calls getPaymentStatus (ZDL @calls).
    - Releases only on NO_PAYMENT, with ensureCanExpireReservation (from RESERVED), reason RESERVATION_EXPIRED,
      reserved→available counters, and exactly one StockReleased. STARTED leaves everything unchanged with no event.
    - The extracted release() helper keeps releaseStock unchanged, guard included.
    - Tests: ORD-027 release + counters + event payload, ORD-028 untouched, ORD-021 no-op, redelivery no-op.
    - A concurrent authorizePayment that commits right after NO_PAYMENT is the S6 path (late authorization →
      confirmStockReservation NOT_HELD), so the models cover it.
    - Concurrent release/confirm on the same lines is guarded by StockReservation @Version plus FOR UPDATE on positions.
  - T-64: one expireReservation per distinct due orderId (status RESERVED, expiresAt <= clock.instant()), using the
    injected Clock. expiresAt = reservedAt + 10 min, set in reserveStock just before OrderCreated. Each order is caught
    separately, so one failure does not stop the others. The channel name comes from the ZDL @timer. @EnableScheduling
    is present (config/AsyncConfiguration). The timer is off in application-test.yml, as the overlay rule records.
  - T-65: case 1 runs StockReleased RESERVATION_EXPIRED → cancelOrder → OrderCancelled once →
    OrderCancelledNotificationSent (end orderCancelled) for ORD-027. ORD-028 (STARTED) keeps RESERVED/CREATED with no
    event. A second fire releases and cancels nothing more; the check uses await().during, so a late duplicate would
    be caught. Case 2 holds a live order's provider call in flight, moves the @Primary MutableClock past expiresAt and
    fires the timer: nothing is released. Payment then ends the order (CONFIRMED, reservation CONFIRMED, payment
    CAPTURED, OrderConfirmationSent). The assertions in the timer thread surface through timer.join(). The class is
    separate because of the context-bound Scenario listener (board header, Kotlin T-82).
  - Nothing out of scope: no new field, endpoint or event.

STANDARDS AXIS
- SHOULD FIX  src/main/java/com/arcadiaeditions/catalog/inventory/scheduling/ReservationExpiredScheduler.java:62
  stockReservationRepository.findAll() loads every StockReservation, including all RELEASED and CONFIRMED history, every
  30 s, then filters in memory. Load grows with all orders ever placed. The overlay lists every *Repository.java and its
  in-memory twin as protected *for custom finders*, so the supported fix is a finder such as
  `findByStatusAndExpiresAtLessThanEqual(ReservationStatus, Instant)` (+ StockReservationRepositoryInMemory).
  The surrounding code already loads by finder (findByOrderId everywhere).
- NOTE  ReservationExpiredScheduler.java has no cross-instance lock (no ShedLock or similar). From reading the code
  (not run): if two instances fire for the same order, one fails at flush on the StockReservation @Version, rolls back
  (no StockReleased is published) and logs an ERROR, and its next run is a no-op. So there is no duplicate outcome,
  only noise. This is fine for a single instance; it needs a lock if the service is scaled out. UNCONFIRMED: a
  two-context JPA test would settle it.
- NOTE  src/main/java/com/arcadiaeditions/catalog/inventory/service/impl/InventoryServiceImpl.java:42-43,52-53,256-261
  The payments port, DTO and enum use fully qualified names inline. The nearest analogue, OrdersCheckoutServiceImpl,
  imports its cross-module types (InventoryService, dtos, outcome enums), and no name clashes here. It still compiles
  and ModularityTest is green.
- NOTE  The catalog.inventory → payments.processing direct call is a new cross-module dependency. It is declared by
  the ZDL (@calls getPaymentStatus), and catalog.inventory has no allowedDependencies to update. ModularityTest is
  green. The overlay's "new cross-module dependency is a proposal" rule concerns orders/checkout/package-info.java,
  which is untouched. No action.
- Confirmed OK: the tests follow the conventions next to them (Assertions written out in full in InventoryServiceTest,
  AssertJ + Scenario in the flow tests, fixture comments naming data.sql chains). The scheduler sits in its own
  inventory package marked @InterfaceLayer, like the listeners. The properties are under arcadia.timers.<channel>.

PROPOSALS: none written (P-03 known, not re-reported)
NOT CHECKED: multi-instance behavior of the scheduler (needs two contexts against one DB); the real 30 s cadence in a
running app (the timer is off in tests and the flow test fires it by hand).
```
