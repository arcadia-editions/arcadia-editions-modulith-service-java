Fix round 1 of T-52 (same clone, same branch, tree as you left it; previous report: .zenwave/handoff/place-order-flow/reports/T-52-attempt1.md).

Problem found by the orchestrator: with retryPayment no longer incrementing attemptCount, the interim PaymentRetried
branch of authorizePayment (the FAILED -> AUTHORIZATION_REQUESTED path that T-54 removes later) re-authorizes with the
same attemptCount. PaymentFailed then carries the same attemptCount, retryPayment matches it again, and the retry loop
never ends (pm_fail_once fails forever; retry-exhausted is never reached). Until T-53/T-54 land, afk/place-order-flow
must stay correct.

Fix: in that interim PaymentRetried branch of authorizePayment, increment attemptCount before committing
AUTHORIZATION_REQUESTED (what reauthorizePayment will do, ZDL 130-136). Re-enable authorizePaymentOnPaymentRetriedTest
(and restore the attempt 2 assertions of authorizePaymentOnPaymentRetriedFailsAgainTest if they belong to that path).
Mark the branch with a comment "interim until T-54". Then run, besides PaymentsProcessingServiceTest, the two retry
flow tests: mvn -q test -Dtest='PlaceOrderFlowTest#completed_paymentRetried*+orderCancelled*xhaust*' (Docker is
available; adjust the method patterns to the real names) and report them. Do not commit.
Overwrite the report .zenwave/handoff/place-order-flow/reports/T-52.md and end your final message with it.
