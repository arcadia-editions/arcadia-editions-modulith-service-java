VERDICT: PASS (S1 scope; suite has 1 failure outside S1, caused by T-60 of S4, see OUTSIDE S1)
SLICE: S1   RANGE: f57c213..e749771
SUITE: export JAVA_HOME=~/.sdkman/candidates/java/current; mvn -q verify -Dmaven.test.failure.ignore=true (exit 0)
       surefire 121 tests, 3 errors, 0 skipped; failsafe 40 tests, 0 failures. No reruns, no flaky.
       - PaymentsProcessingServiceTest.voidPaymentFromFailedTest: known at baseline (T-56)
       - PaymentsProcessingServiceTest.voidPaymentFromAuthorizationRequestedTest: known at baseline (T-56)
       - PlaceOrderFlowTest.orderCancelled_paymentCaptureFailedToOrderCancelledNotificationSent: NEW,
         "expected: SCHEDULED but was: CANCELLED within 10 seconds" (PlaceOrderFlowTest.java:841-843)
BASELINE: untouched (no *.zfl, *.zdl, *openapi*.yml, *asyncapi*.yml, src/test/resources/data* in the range;
          sibling model repos: tracked files clean)

MODEL AXIS
- NOTE  T-48 PaymentsProcessingServiceImpl.java:109-137,144-171  REQUIRES_NEW then outcome in caller's tx: sound
  on JPA/PostgreSQL. Inner save of a new Payment persists (version null -> isNew), commits version 0, entity detached;
  outer save sees version set -> em.merge -> fresh SELECT in the outer (empty) persistence context -> UPDATE ...
  WHERE version=0. Retried branch: inner loads/updates managed entity, version bumped on the instance, same merge.
  No stale copy possible: nothing in the outer tx reads Payment before the merge. Proven end to end on PostgreSQL by
  PlaceOrderFlowTest.completed_* (provider spy reads AUTHORIZATION_REQUESTED from another thread/tx, then
  AUTHORIZED->CAPTURED via the merge). ZDL payments:120-123 matched (creation only, commit first, 30 s timeout).
- SHOULD FIX (model gap, not code)  T-48 PaymentsProcessingServiceImpl.java:117-124,96-100  stranded
  AUTHORIZATION_REQUESTED. Once AUTHORIZATION_REQUESTED commits alone, any outer rollback or crash during the call
  (up to 30 s; InterruptedException path at :96-100 throws on shutdown) leaves it committed; with
  spring.modulith.events.republish-outstanding-events-on-restart=true the redelivered OrderCreated hits the
  no-op-in-any-state rule (ZDL payments:120) and returns; getPaymentStatus answers STARTED, expireReservation does
  nothing (ZFL:268-291): order and stock held forever. Code follows the model; ZFL:62-65 promises "payment owns the
  end: at most 3 attempts of at most 30 seconds". Candidate proposal (e.g. redelivery on AUTHORIZATION_REQUESTED older
  than the processor timeout -> FAILED processor_timeout + PaymentFailed). Confirmed by reading, not by running.
- NOTE  T-48 PaymentsProcessingServiceImpl.java:88-91  timeout cancels only our wait; the processor may still place
  the hold, then retry places a second one. Model choice (ZFL header, ZDL:123); demo stand-in has no idempotency key.
- NOTE  T-48 PaymentsProcessingServiceImpl.java:114-116  `retried` branch re-authorizes on PaymentRetried, against
  ZDL:120 "no-op in any state": the bridge until T-54 (board header: PaymentRetried listener left out). S2 scope.
- NOTE  T-48 outer connection held during the provider call: @ApplicationModuleListener tx (JpaTransactionManager,
  Hikari auto-commit false) acquires its connection at begin and keeps it through callProcessor (<=30 s), plus a
  second one briefly for REQUIRES_NEW. With default Hikari 10 and the 8-thread async executor no deadlock (inner
  releases at once), only pool pressure under load. Same nature as Kotlin T-84 (accepted for the demo): acceptable.
- NOTE  T-49 FulfillmentShippingServiceImpl.java:117-130  matches ZDL fulfillment:105-110 (SCHEDULED only, set once,
  no event, empty otherwise); listener PaymentsProcessingEventsListener maps capturedAt. Tests ORD-023/001/004/007.
- NOTE  T-50 FulfillmentShippingServiceImpl.java:101-105  state guard first, then PaymentNotCapturedException;
  @Transactional rollback -> no transition, no event (ZDL fulfillment:112-114). FulfillmentTransitions untouched.
- NOTE  T-51 PlaceOrderFlowTest.java:179-315  proves completed end: AUTHORIZATION_REQUESTED committed before the
  call, paymentCapturedAt == Payment.capturedAt, markReadyToShip refused during capture (own thread/tx) and accepted
  after, ends at OrderConfirmationSent. Spy resets after each test (MockitoSpyBean default).
STANDARDS AXIS
- NOTE  PaymentsProcessingServiceImpl.java:65-70  fields newTransaction/processorCalls declared after the constructor;
  the other fields of the class are at the top (lines 29-43).
- NOTE  PaymentsProcessingServiceTest.java:122-140  helper, field and @AfterEach placed between tests; rest of the
  class keeps helpers apart. Cosmetic.
- NOTE  fulfillment/shipping/PaymentNotCapturedException.java  in the module root (API package, where the service is),
  extends RuntimeException; the only other domain refusal, StockUnavailableException, sits in orders.checkout.core.domain,
  and InvalidStateTransitionException extends IllegalStateException. Acceptable (thrown from the public service,
  referenced by the flow test); no convention forbids it.
- FQN-inline types (org.springframework.transaction..., java.util.concurrent...) follow the existing style of the file.
OUTSIDE S1
- FIX FIRST (S4)  T-60 -> PlaceOrderFlowTest.java:841-843  cancelFulfillment now cancels the Fulfillment on the
  capture-failed path; the old flow test still asserts SCHEDULED. Board task T-61 (S4, blocked by T-56) rewrites this
  assertion to CANCELLED; until then the suite is red beyond the baseline. Not an S1 fix.
PROPOSALS: none written (reviewer writes only this report); candidate: stranded AUTHORIZATION_REQUESTED (above)
NOT CHECKED: behavior under real crash/restart (republish) and pool exhaustion under load not run; timeout/error paths
  tested only in memory (InMemoryTransactionManager), the JPA merge path is the same code as AUTHORIZED.
