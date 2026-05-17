# When to Mock

Mock at **system boundaries** only:

- External APIs (payment, email, etc.)
- Databases (sometimes - prefer test DB)
- Time/randomness
- File system (sometimes)

Don't mock:

- Your own classes/modules
- Internal collaborators
- Anything you control

## Designing for Mockability

At system boundaries, design interfaces that are easy to mock:

**1. Use dependency injection**

Pass external dependencies in rather than creating them internally:

```kotlin
// Easy to mock
fun processPayment(order: Order, paymentClient: PaymentClient): PaymentResult {
  return paymentClient.charge(order.total)
}

// Hard to mock
fun processPayment(order: Order): PaymentResult {
  val client = StripeClient(System.getenv("STRIPE_KEY"))
  return client.charge(order.total)
}
```

**2. Prefer SDK-style interfaces over generic fetchers**

Create specific functions for each external operation instead of one generic function with conditional logic:

```kotlin
// GOOD: Each function is independently mockable
interface Api {
  fun getUser(id: String): Response
  fun getOrders(userId: String): Response
  fun createOrder(data: OrderData): Response
}

// BAD: Mocking requires conditional logic inside the mock
interface Api {
  fun fetch(endpoint: String, options: RequestOptions): Response
}
```

The SDK approach means:
- Each mock returns one specific shape
- No conditional logic in test setup
- Easier to see which endpoints a test exercises
- Type safety per endpoint
