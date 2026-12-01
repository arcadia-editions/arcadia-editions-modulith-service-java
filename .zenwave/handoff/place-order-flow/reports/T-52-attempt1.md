STATUS: complete
TASK: T-52
FILES: src/main/java/com/arcadiaeditions/payments/processing/application/service/PaymentsProcessingServiceImpl.java; src/test/java/com/arcadiaeditions/payments/processing/application/service/PaymentsProcessingServiceTest.java
RED: retryPaymentTest (attemptCount incremented to 2, expected 1), retryPaymentStaleAttemptTest and retryPaymentStaleAttemptAtLimitTest (stale input not a no-op); no-Payment case threw instead of Optional.empty
GREEN: mvn -q test -Dtest='PaymentsProcessingServiceTest': 37 run, only the 2 known baseline failures (voidPaymentFromFailedTest, voidPaymentFromAuthorizationRequestedTest, T-56), 1 skipped
MODEL: zfl 124-136 done (retried below 3, retry-exhausted at 3); zdl 138-145 done (Optional.empty when no Payment; no-op unless FAILED and input.attemptCount == attemptCount; never increments)
CHOICES: PaymentRetried carries the unchanged attemptCount (the failed attempt). Existing tests authorizePaymentOnPaymentRetriedFailsAgainTest adjusted to attemptCount 1 (old +1 gone); authorizePaymentOnPaymentRetriedTest @Disabled: it relied on retry incrementing so the stand-in passes attempt 2; reauthorizePayment (still a stub, other task) replaces that path and should re-add the test there.
NOT CHECKED: full suite, integration tests, Unmapped warnings (grep of compile output showed none)
