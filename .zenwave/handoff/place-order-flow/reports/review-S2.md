VERDICT: PASS (S2 scope; suite has 1 failure outside S2, the known T-60 vs old assertion, fixed by T-61 of S4)
SLICE: S2   RANGE: cca258f..124bcb6 (S2 commits: eacff9d T-52, 9b54405 T-53, 4d50e27 T-54, 2a65ded T-55)
SUITE: export JAVA_HOME=~/.sdkman/candidates/java/current; mvn -q verify -Dmaven.test.failure.ignore=true (exit 0, 3 min 44 s)
       surefire 145 tests, 1 error, 0 skipped; failsafe 42 tests, 0 failures. One run, no reruns, no flaky.
       - PlaceOrderFlowTest.orderCancelled_paymentCaptureFailedToOrderCancelledNotificationSent: known (T-60 vs old
         assertion, T-61 S4). Error: "ConditionTimeoutException ... expected: SCHEDULED but was: CANCELLED within 10 seconds"
       - all S2 tests green: PaymentsProcessingServiceTest (incl. the baseline voidPaymentFrom* now fixed by T-56),
         SharedConfigTest, PlaceOrderFlowTest retryLoop_* (2.4 s, 1.3 s), completed_paymentRetriedThenAuthorized (1.0 s),
         orderCancelled_paymentRetryExhausted (1.5 s)
BASELINE: untouched (no *.zfl, *.zdl, *openapi*.yml, *asyncapi*.yml, src/test/resources/data* in the range;
          arcadia-editions-modulith-api clean; arcadia-editions-architecture tracked files clean, only untracked
          place-order-flow.zfl.positions.json, docs/, flow.zfl, target/)

MODEL AXIS
- NOTE  T-52 PaymentsProcessingServiceImpl.java:175-214  matches ZDL payments:138-145: no Payment -> Optional.empty(), no
  event (P-12 A); not FAILED or input.attemptCount != attemptCount -> no-op, no event; never increments; RETRY_EXHAUSTED +
  PaymentRetryExhausted at max-attempts 3, else stays FAILED + PaymentRetried carrying the failed attempt. Tests cover
  ORD-008, ORD-009 (a3 exhausts, stale a2 at limit does not), ORD-011, ORD-003, ORD-905. Flow tests updated to
  PaymentRetried 1 / 1,2 (PlaceOrderFlowTest.java:569-573, 647-651).
- NOTE  T-53 PaymentsProcessingServiceImpl.java:291-327  stale-merge safe on JPA/PostgreSQL. First read in REQUIRES_NEW
  (:297), guard and AUTHORIZATION_REQUESTED attemptCount+1 on the managed instance in a second REQUIRES_NEW (:313-322,
  guard re-checked after the backoff); Hibernate bumps @Version (Payment.java:29) on that instance at flush; outer
  save in authorizeRequested (:152/160/168) merges into an empty outer persistence context -> UPDATE ... WHERE version
  matches. Nothing in the caller tx reads Payment before the merge. Proven on PostgreSQL: retryLoop_attempts* drives
  attempts 2 and 3 through the merge with no optimistic-lock error, and its provider spy reads AUTHORIZATION_REQUESTED
  at attempt n from another tx at each call (PlaceOrderFlowTest.java:1053-1058). In memory,
  VersionedPaymentRepository (PaymentsProcessingServiceTest.java:1134-1179) fails on a pre-block save
  (versionedRepositoryRejectsStaleSaveTest) and passes attempts 2 and 3 (:1083-1116).
- NOTE  T-53 PaymentsProcessingServiceImpl.java:308,350-365, FlowProperties.java:29  backoff: waitBackoffBefore(input+1)
  takes element 0 before attempt 2 and element 1 before attempt 3; defaults 5 s / 15 s = ZFL:62-65 header. A stale or
  redelivered PaymentRetried is rejected before the sleep (no wait, reauthorizePaymentStaleAttemptTest). Outcomes
  AUTHORIZED / DECLINED / FAILED (timeout, processor_error P-10 A) each with exactly one event, tested. Guard in the
  service, not PaymentTransitions.ensureCanReauthorizePayment, as the board asks.
- NOTE  T-53/T-54 PaymentsProcessingServiceImpl.java:23,308,360  the backoff Thread.sleep runs inside the caller tx (class
  @Transactional REQUIRED joins the @ApplicationModuleListener tx). That tx took its connection at begin (Hikari
  auto-commit false, application.yml:41-43), so each retry holds one connection idle in transaction for backoff + call
  (<= 15 s + 30 s), no row locks (the outer tx writes only at the merge). With the 8-thread async executor
  (AsyncConfiguration.java:41-44, Boot default core 8, unbounded queue) and Hikari 10, 2 connections stay free for the
  REQUIRES_NEW blocks: no deadlock, but up to 8 sleeping retries stall every other module listener of the app. Same
  nature as Kotlin T-84 (accepted) and the S1 note on T-48; S2 lengthens the hold by the backoff. Confirmed by reading.
- NOTE  T-53 PaymentsProcessingServiceImpl.java:297-322  the same PaymentRetried delivered twice at once (or a duplicate
  PaymentFailed a1 while still FAILED a1, which the ZDL guard legitimately answers with a second PaymentRetried): both
  pass the first read and sleep; the second REQUIRES_NEW of one of them either sees AUTHORIZATION_REQUESTED (no-op) or,
  if both load FAILED before either commits, fails on @Version -> listener exception, publication left incomplete,
  republished on restart, then a no-op. One attempt either way, as the model wants, but through an error. Serial
  redelivery tested (reauthorizePaymentTwiceTest). UNCONFIRMED: settled by a concurrent test of two calls.
- NOTE  T-54 PaymentsProcessingServiceEventsListener.java:26-29, ...ListenerMapper.java:16  PaymentRetried ->
  reauthorizePayment(asReauthorizePaymentInput), orderId and attemptCount mapped by name (ZDL:130-136, 200-205);
  authorizePayment creation only (Impl :103-132, ZDL:119-128), T-52's interim retried branch gone; retry-delay gone from
  code and config (grep: only the archived board docs/tasks/place-order-flow-baseline-2.md).
- NOTE  T-55 PlaceOrderFlowTest.java:985-1194  proves the board line: processor calls attempts 1,2,3, each after
  AUTHORIZATION_REQUESTED at that attempt was committed; PaymentFailed 1,2,3, PaymentRetried 1,2, one PaymentRetryExhausted
  3; gaps >= 300 ms then >= 700 ms (distinct values show the right element); RETRY_EXHAUSTED a3, order CANCELLED;
  redelivery of the loop's own 4 events and of stale events on ORD-008/009/015 changes nothing (Payment snapshot incl.
  version, Order status, no processor call, no new payment event), waited through the Spring Modulith publication
  registry rather than a sleep. The gap checks are lower bounds only: a slow machine could pass them without a
  backoff; the service tests pin the waits (:1011-1049).
- NOTE  S2 end orderCancelled: orderCancelled_paymentRetryExhaustedToOrderCancelledNotificationSent (PlaceOrderFlowTest.java
  597-700) passes: StockReleased PAYMENT_RETRY_EXHAUSTED, inventory restored, Order CANCELLED, ORDER_CANCELLED
  notification SENT (ZFL:124-146, 254-266). Nothing out of scope found: no field, endpoint or event the models do not
  declare.

STANDARDS AXIS
- NOTE  PaymentsProcessingServiceTest.java:387,408,430,441,450,461,470,484 (T-52), :862, FlowProperties.java:7 (T-53),
  ...ListenerMapper.java:16 (T-54), PlaceOrderFlowTest.java:108 (T-55)  lines over 120 columns, not palantir-formatted,
  though pom.xml:300-312 configures spotless + palantir. Not enforced in verify and PlaceOrderFlowTest has older long
  lines too, so only a note: mvn spotless:apply on the touched files.
- NOTE  PaymentsProcessingServiceImpl.java:210  retried branch saves an unchanged Payment. Before T-52 the save carried the
  attemptCount increment; now it writes nothing (harmless on JPA) and reads as if something changed.
- Otherwise reads like the code around it: inline FQNs, the noOp boolean[] and the no-op debug logs follow T-48's
  authorizePayment; the generated-once listener and mapper are edited as the 0.10.1 generator writes them
  (regen-reference-0.10.1.patch); no protected file touched by S2 commits; commits on afk/ with AI-Agent, AI-Model,
  AI-Orchestrator trailers.

OUTSIDE S2
- PlaceOrderFlowTest.orderCancelled_paymentCaptureFailedToOrderCancelledNotificationSent fails as known (T-61, S4).
- OrdersCheckoutApiController (protected, P-02) changed in the range by 2385738 T-71: not S2, not reviewed here.

PROPOSALS: none written. P-03 (stranded AUTHORIZATION_REQUESTED) known, not re-reported; reauthorizePayment widens it
the same way authorizePayment does.
NOT CHECKED: GLOSSARY.md and docs/adr/ do not exist in the repo (AGENTS.md and the overlay point to them): term
check not possible. Concurrent redelivery of PaymentRetried not run. The production 5 s / 15 s waits are checked only
through the FlowProperties defaults (SharedConfigTest, flowPropertiesDefaultBackoffTest), not run end to end.
spotless:check not run.
