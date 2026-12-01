VERDICT: PASS (S8 scope; suite not fully green, 3 failures all known and outside S8, see SUITE)
SLICE: S8   RANGE: d89566d..22e0ae2 (T-71 = 2385738, merge 22e0ae2; T-51/T-52 in range belong to S1)
SUITE: export JAVA_HOME=~/.sdkman/candidates/java/current; mvn -q verify -Dmaven.test.failure.ignore=true (in .zenwave/work/review-S8, Docker)
  -> surefire 124 run, 0 failures, 3 errors, 0 skipped; failsafe 42 run, 0 failures, 0 errors. Not rerun, no flaky seen.
  - PaymentsProcessingServiceTest.voidPaymentFromFailedTest, .voidPaymentFromAuthorizationRequestedTest:
    InvalidStateTransitionException "voidPayment not allowed from FAILED / AUTHORIZATION_REQUESTED, allowed [AUTHORIZED, CAPTURE_FAILED]".
    Known at baseline (overlay), owned by T-56 (S3).
  - PlaceOrderFlowTest.orderCancelled_paymentCaptureFailedToOrderCancelledNotificationSent:
    ConditionTimeoutException "expected: SCHEDULED but was: CANCELLED within 10 seconds". Known outside S8 (T-60 vs old assertion, T-61).
  - No new break. T-71 tests all pass: OrdersCheckoutApiIntegrationTest testStartOrderCheckout_409_StockUnavailable,
    _400_QuantityZero, _400_UnitPriceNegative (+ the 4 existing); OrdersCheckoutApiControllerTest green.
BASELINE: untouched (git diff --stat d89566d..22e0ae2 -- *.zfl *.zdl *openapi*.yml *asyncapi*.yml src/test/resources/data* -> empty)

MODEL AXIS
- NOTE  T-71 OrdersCheckoutApiController.java:80  409 body now carries orderId + unavailableItems[sku, requestedQuantity,
  availableQuantity] = StockUnavailable schema (orders-checkout-openapi.yml:290-317, overlay.yml:10-20). orderId is the
  correlation id of the published StockUnavailable (OrdersCheckoutServiceImpl.java:64,72,83 -> StockUnavailableException.getOrderId),
  so body and event agree. Confirmed by reading + passing 409 test.
- NOTE  T-71 OrdersCheckoutApiIntegrationTest.java:132  `$.orderId` asserted isNotEmpty only. Would not catch a wrong id
  (e.g. not the event's). Stronger: startsWith("ORD-") and equal to the orderId in the StockUnavailable event_publication
  (serialized_event) the test already queries. Optional.
- NOTE  T-71 OrdersCheckoutApiIntegrationTest.java:159-200  bounds 400s (ZDL orders-checkout-domain-model.zdl:68-69
  quantity min(1), unitPrice min(0)) enforced by generated DTO bean validation (OrderItemInputDTO @Min(1), @DecimalMin("0"),
  StartOrderCheckoutInputDTO @Valid items); no hand code needed. Tests discriminate: quantity 0 on SKU-001 would otherwise
  reach reserveStock and add a stock_reservation row; unitPrice -0.01 would otherwise persist an Order. Both counts asserted
  unchanged, one case per test, as the task asks.
- NOTE  T-71 OrdersCheckoutApiIntegrationTest.java:184  ProblemDetail key asserted is `startOrderCheckoutInputDTO.items[0].quantity`
  / `.unitPrice`, task text says `items[0].quantity`. Contract declares the 400 without body (orders-checkout-openapi.yml:54-55),
  so the key is not model-specified; it comes from WebExceptionsTranslator.java:33 (objectName + "." + field), shared by every
  endpoint. Keeping the translator's convention is right; dropping the prefix would be a translator-wide change, not T-71's.
  Board wording imprecise, not a code finding.
- NOTE  T-71  nothing out of scope: no new field, endpoint or event; only the schema-declared orderId added.

STANDARDS AXIS
- NOTE  OrdersCheckoutApiController.java:74-80  protected file (overlay "Protected files": 409 handler, P-02) edited; allowed by
  P-02 update 2026-11-17 (docs/proposals/P-02.md:33-37, "T-71 aligns it with the schema") and the orchestrator. One-line
  change in the existing handler's style (fully qualified ProblemDetail, setProperty).
- NOTE  OrdersCheckoutApiIntegrationTest.java:159  helper + fully qualified Assertions match the existing 409 test next to it.
- NOTE  commit 2385738: unsigned, AI-Agent / AI-Model / AI-Orchestrator trailers present (AGENTS.md).
- NOTE  task `tests:` names OrdersCheckoutApiControllerTest; it is unchanged and the 409 body is covered only by the integration
  test. Enough; no gap.

PROPOSALS: none
NOT CHECKED: branch afk/place-order-flow itself (reviewed detached checkout at 22e0ae2); 409 Content-Type negotiation
  (application/problem+json vs contract application/json) with a strict generated client: pre-existing P-02 behavior,
  not T-71; a person can settle it with a client generated from orders-checkout-openapi.yml.
