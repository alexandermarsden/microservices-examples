# Saga Choreography
1. Order placed → emits OrderCreated
2. Payment listens → charges → PaymentDone
3. Inventory listens → reserves → ItemReserved
4. On failure → compensating events
No central coordinator.
