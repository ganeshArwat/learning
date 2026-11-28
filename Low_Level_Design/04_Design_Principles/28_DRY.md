# PHASE 4 — DESIGN PRINCIPLES

# Topic 1: DRY — Don't Repeat Yourself

You are at the point where the roadmap changes character.

In Phase 2, you learned how to **build objects**.

In Phase 3, you learned how objects **relate to each other**.

Now we start asking a harder question:

> **"How do I prevent a growing system from becoming expensive to change?"**

That is where DRY becomes important.

And I want to make one distinction immediately:

> **DRY is not "never write the same code twice."**

That interpretation creates bad abstractions.

The real engineering principle is:

> **DRY means that every piece of important knowledge or business rule should have a single authoritative representation in the system.**

Code duplication is only one symptom of violating that principle.

---

# 1. Why DRY Exists — In Depth

## 1.1 The original problem isn't duplicated code

Imagine a payment system.

You have this rule:

> A payment can be considered successful only when the payment provider returns status `SUCCESS` and the transaction amount matches the expected amount.

Six months later, this rule exists in:

```text
PaymentController
PaymentService
RefundService
WebhookHandler
AdminPaymentService
PaymentReportService
```

Suppose each implementation looks slightly different.

```php
if ($response['status'] === 'SUCCESS') {
    // ...
}
```

Elsewhere:

```php
if ($response['status'] == 'success') {
    // ...
}
```

Elsewhere:

```php
if ($response['code'] === 200) {
    // ...
}
```

Now the problem isn't merely duplicated code.

The problem is:

> **The business knowledge "what constitutes a successful payment" has multiple sources of truth.**

That is much more dangerous.

---

# 1.2 Duplication creates change amplification

This is one of the most important concepts you should remember as a future Principal Engineer.

Suppose you have:

```text
Rule A
 ↓
5 implementations
```

A requirement changes.

Instead of changing one place:

```text
Rule A → Rule B
```

you have to change:

```text
Implementation 1
Implementation 2
Implementation 3
Implementation 4
Implementation 5
```

And humans are bad at remembering every location.

You eventually get:

```text
Implementation 1 → Rule B
Implementation 2 → Rule B
Implementation 3 → Rule B
Implementation 4 → Rule A  ❌
Implementation 5 → Rule B
```

Now the system behaves differently depending on which code path executes.

This is called **change amplification**.

---

# 1.3 Duplication increases defect probability

Consider:

```text
10 duplicated locations
```

A developer changes 9.

One remains unchanged.

You now have a production bug.

This is why duplicated business logic becomes increasingly dangerous as a system grows.

A rough mental model:

```text
Cost of change
     ↑
     │                  /
     │                /
     │             /
     │          /
     │       /
     │______/____________
             duplication
```

Duplication isn't merely a readability problem.

It affects:

* maintenance
* testing
* debugging
* consistency
* deployment risk
* onboarding
* incident response
* architectural evolution

---

# 1.4 Large systems suffer from "semantic duplication"

This is more subtle.

Consider:

```php
if ($order->total > 1000) {
    // free shipping
}
```

and somewhere else:

```php
if ($cartAmount >= 1000) {
    // free shipping
}
```

The code isn't textually identical.

But it might represent the same business rule.

This is **semantic duplication**.

You need to recognize both:

### Syntactic duplication

Same code:

```php
$a + $b;
```

repeated.

### Semantic duplication

Different code representing the same knowledge:

```php
if ($amount > 1000)
```

and

```php
if ($orderTotal >= 1000)
```

The second is usually much more important.

---

# 1.5 Why teams don't notice duplication

In real companies, duplication usually appears gradually.

Developer A writes:

```text
ShippingCalculator
```

Developer B doesn't know it exists.

They write another:

```text
OrderShippingCalculator
```

Developer C creates:

```text
CheckoutShippingService
```

Developer D copies some logic from B.

Nobody intentionally designed a duplicated architecture.

It emerges because of:

* poor discoverability
* weak module boundaries
* deadlines
* copy-paste development
* unclear ownership
* lack of shared domain abstractions
* organizational team boundaries

This is why Principal Engineers care about **architecture and discoverability**, not merely syntax.

---

# 2. Core Concept — In Depth

# 2.1 The actual definition

A useful engineering definition is:

> **Every piece of knowledge should have one authoritative representation.**

Not:

> "Every line of code must appear once."

That's a huge difference.

---

# 2.2 The most important mental model

Think:

```text
           BUSINESS KNOWLEDGE
                  │
                  ▼
          ┌──────────────┐
          │ Single Source│
          │   of Truth   │
          └──────────────┘
                  │
          ┌───────┼────────┐
          ▼       ▼        ▼
       API      Worker    CLI
```

Instead of:

```text
Business Rule
   ├── API version
   ├── Worker version
   ├── CLI version
   ├── Report version
   └── Admin version
```

The second architecture creates divergence.

---

# 2.3 DRY is about knowledge, not code

Consider validation.

Bad:

```php
// Controller
if (strlen($awb) !== 10) {
    throw new Exception("Invalid AWB");
}
```

Later:

```php
// Report
if (strlen($awb) != 10) {
    // skip
}
```

Later:

```php
// API
if (strlen($awb) < 8 || strlen($awb) > 10) {
    // error
}
```

You don't have one AWB validation rule anymore.

You have three.

A better design:

```text
AWB validation rule
       │
       ▼
AwbValidator
       │
 ┌─────┼──────┐
 ▼     ▼      ▼
API  Report  Import
```

---

# 2.4 But DRY does NOT mean abstraction immediately

This is where inexperienced developers often damage code.

Suppose you see:

```php
sendWelcomeEmail();
```

and:

```php
sendPasswordResetEmail();
```

Both contain:

```php
$mailer->send(...);
```

A developer says:

> "DRY! Let's create EmailManagerFactoryStrategyProvider."

That's overengineering.

The duplication might be accidental and harmless.

The important question is:

> **Are these two pieces of code expressing the same knowledge and expected to evolve together?**

If yes → abstraction may be appropriate.

If no → duplication may be acceptable.

---

# 2.5 Duplication can be cheaper than abstraction

This is a very Principal Engineer-level tradeoff.

Suppose:

```php
class UserReport
{
    public function formatDate($date)
    {
        return date('Y-m-d', strtotime($date));
    }
}
```

And:

```php
class InvoiceReport
{
    public function formatDate($date)
    {
        return date('Y-m-d', strtotime($date));
    }
}
```

You might create:

```php
DateFormatter
```

But if the behavior is trivial and the two contexts have different future requirements, abstraction may create unnecessary coupling.

You could legitimately keep the duplication.

Remember:

> **DRY reduces duplicated knowledge, not necessarily duplicated characters.**

---

# 2.6 Three levels of duplication

As a system designer, classify duplication.

### Level 1 — Text duplication

```php
$x + $y;
```

repeated.

Usually easy to fix.

---

### Level 2 — Algorithm duplication

Example:

```text
calculate tax
calculate tax
calculate tax
```

Same algorithm implemented multiple times.

More dangerous.

---

### Level 3 — Business-rule duplication

Example:

```text
What qualifies as an eligible customer?
```

implemented differently across:

```text
Checkout
Marketing
Billing
Customer Support
Reports
```

This is extremely dangerous.

The highest-value DRY work usually addresses Level 3.

---

# 3. Real-World Engineering Examples

## 3.1 E-commerce

Imagine:

```text
Product
Cart
Order
Invoice
Payment
Refund
```

Business rule:

```text
Final price =
base price
- discount
+ tax
+ shipping
```

Bad system:

```text
Cart calculates it one way
Order calculates it another way
Invoice calculates it another way
Refund uses another calculation
```

Example:

```text
Cart:
1000 - 100 discount + 18% tax

Invoice:
1000 - 100 + 18% tax + shipping

Refund:
1000 + tax
```

Now financial inconsistencies appear.

A better architecture establishes authoritative concepts:

```text
Pricing Engine
     │
     ├── Cart
     ├── Order
     ├── Invoice
     └── Refund
```

But notice something important:

The refund may intentionally have different semantics.

So don't blindly reuse the entire pricing engine.

Instead identify the actual shared knowledge.

---

# 3.2 Payment systems

Imagine payment providers:

```text
Razorpay
Stripe
PayPal
Adyen
```

Each provider has different APIs.

But your domain may have:

```text
Payment
PaymentStatus
PaymentAmount
TransactionId
Refund
```

Bad architecture:

```text
StripeController
RazorpayController
PayPalController
```

Each implements:

```text
validate amount
create transaction
save payment
update status
send notification
```

Now the same business workflow is repeated.

A better design:

```text
PaymentService
      │
      ├── StripeAdapter
      ├── RazorpayAdapter
      └── PayPalAdapter
```

The provider-specific implementation remains separate.

The common domain knowledge stays centralized.

This is an important distinction:

> **DRY does not mean forcing different providers into identical implementations.**

---

# 3.3 Distributed systems

Suppose three services need retry logic:

```text
Order Service
Payment Service
Notification Service
```

All independently implement:

```text
retry 3 times
wait 1 second
wait 2 seconds
wait 4 seconds
```

This looks like DRY territory.

But now ask:

> Is retry behavior domain-specific or infrastructure behavior?

Usually:

```text
Infrastructure
   ↓
RetryPolicy
```

could be shared.

However, blindly sharing it across services may be inappropriate if each service has different failure semantics.

For example:

```text
Payment retry
```

may require idempotency.

While:

```text
Email retry
```

may have different semantics.

So DRY must be applied with domain boundaries.

---

# 3.4 Framework design

Frameworks heavily depend on avoiding duplicated infrastructure knowledge.

Consider a web framework.

Every controller shouldn't independently implement:

```text
authentication
authorization
logging
request parsing
serialization
exception handling
```

Instead:

```text
Request
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Repository
```

Common infrastructure behavior is centralized.

This reduces duplicated infrastructure knowledge.

---

# 4. Code Examples

We'll use one simple domain:

> Calculate shipping cost.

---

# 4.1 PHP — Bad implementation

```php
class CheckoutController
{
    public function calculateShipping($weight, $distance)
    {
        $base = 50;

        if ($weight > 5) {
            $base += ($weight - 5) * 10;
        }

        if ($distance > 100) {
            $base += ($distance - 100) * 2;
        }

        return $base;
    }
}
```

Later:

```php
class OrderService
{
    public function calculateShipping($weight, $distance)
    {
        $base = 50;

        if ($weight > 5) {
            $base += ($weight - 5) * 10;
        }

        if ($distance > 100) {
            $base += ($distance - 100) * 2;
        }

        return $base;
    }
}
```

We have duplicated business knowledge.

---

# 4.2 PHP — Refactored

```php
class ShippingCalculator
{
    public function calculate(float $weight, float $distance): float
    {
        $cost = 50;

        if ($weight > 5) {
            $cost += ($weight - 5) * 10;
        }

        if ($distance > 100) {
            $cost += ($distance - 100) * 2;
        }

        return $cost;
    }
}
```

Now:

```php
class CheckoutController
{
    public function __construct(
        private ShippingCalculator $shippingCalculator
    ) {}

    public function calculateShipping(float $weight, float $distance): float
    {
        return $this->shippingCalculator
            ->calculate($weight, $distance);
    }
}
```

And:

```php
class OrderService
{
    public function __construct(
        private ShippingCalculator $shippingCalculator
    ) {}

    public function calculateShipping(float $weight, float $distance): float
    {
        return $this->shippingCalculator
            ->calculate($weight, $distance);
    }
}
```

The important part isn't the class.

The important part is:

```text
Shipping pricing knowledge
          ↓
ShippingCalculator
```

There is now one authoritative representation.

---

# 4.3 C++

Bad:

```cpp
class Checkout {
public:
    double shipping(double weight, double distance) {
        double cost = 50;

        if (weight > 5)
            cost += (weight - 5) * 10;

        if (distance > 100)
            cost += (distance - 100) * 2;

        return cost;
    }
};
```

Another class duplicates it.

Better:

```cpp
class ShippingCalculator {
public:
    double calculate(double weight, double distance) const {
        double cost = 50;

        if (weight > 5)
            cost += (weight - 5) * 10;

        if (distance > 100)
            cost += (distance - 100) * 2;

        return cost;
    }
};
```

Usage:

```cpp
class Checkout {
private:
    ShippingCalculator calculator;

public:
    double shipping(double weight, double distance) {
        return calculator.calculate(weight, distance);
    }
};
```

This creates a clear dependency:

```text
Checkout
   |
   v
ShippingCalculator
```

rather than:

```text
Checkout ----> shipping algorithm

Order -------> shipping algorithm

Invoice -----> shipping algorithm
```

---

# 4.4 JavaScript ES6

Bad:

```javascript
class Checkout {
    calculateShipping(weight, distance) {
        let cost = 50;

        if (weight > 5) {
            cost += (weight - 5) * 10;
        }

        if (distance > 100) {
            cost += (distance - 100) * 2;
        }

        return cost;
    }
}
```

Refactored:

```javascript
class ShippingCalculator {
    calculate(weight, distance) {
        let cost = 50;

        if (weight > 5) {
            cost += (weight - 5) * 10;
        }

        if (distance > 100) {
            cost += (distance - 100) * 2;
        }

        return cost;
    }
}
```

Then:

```javascript
class Checkout {
    constructor(shippingCalculator) {
        this.shippingCalculator = shippingCalculator;
    }

    calculateShipping(weight, distance) {
        return this.shippingCalculator.calculate(
            weight,
            distance
        );
    }
}
```

Composition is doing the important work here.

---

# 5. Bad Design vs Good Design

Consider this production scenario.

You have:

```text
CustomerController
OrderController
InvoiceController
RefundController
```

All need customer eligibility.

---

## Bad

```php
class CustomerController
{
    public function isEligible($customer)
    {
        return $customer->status === 'active'
            && $customer->balance < 1000;
    }
}
```

Then:

```php
class OrderController
{
    public function isEligible($customer)
    {
        return $customer->status === 'active'
            && $customer->balance <= 1000;
    }
}
```

Notice:

```text
< 1000
<= 1000
```

A one-character difference.

That's how production bugs happen.

---

# 5.1 Refactored

```php
class CustomerEligibilityService
{
    public function isEligible(Customer $customer): bool
    {
        return $customer->status === 'active'
            && $customer->balance < 1000;
    }
}
```

Then:

```php
class OrderService
{
    public function __construct(
        private CustomerEligibilityService $eligibility
    ) {}

    public function canPlaceOrder(Customer $customer): bool
    {
        return $this->eligibility->isEligible($customer);
    }
}
```

Now:

```text
CustomerEligibilityService
           ↑
     ┌─────┼─────┐
     │     │     │
 Order Invoice Refund
```

---

# 5.2 But there is another problem

Suppose invoice eligibility isn't actually the same rule.

If invoice requires:

```text
active customer
AND
balance < 5000
```

then forcing:

```php
$eligibility->isEligible()
```

into invoice code is wrong.

You would be creating **false DRYness**.

This is extremely important.

> **Two rules that look similar are not necessarily the same rule.**

---

# 6. DRY and OOP

DRY works extremely well with OOP, but it isn't an OOP principle itself.

---

## Encapsulation

DRY encourages putting knowledge inside the object that owns it.

Instead of:

```php
if ($order->status === 'paid') {
```

everywhere, perhaps:

```php
$order->isPaid();
```

Now payment-state knowledge belongs to `Order`.

---

## Abstraction

Abstraction allows shared concepts to have one representation.

Example:

```php
interface PaymentGateway
{
    public function charge(Money $amount): PaymentResult;
}
```

The domain doesn't need to duplicate provider-specific concepts.

---

## Composition

Composition is often one of the best tools for DRY.

```text
OrderService
    |
    +--> PricingService
    |
    +--> TaxCalculator
    |
    +--> ShippingCalculator
```

Instead of duplicating these algorithms inside `OrderService`.

---

# 7. DRY and SOLID

DRY has strong relationships with SOLID.

## SRP

If the same business rule is duplicated across many classes, responsibilities are probably scattered.

DRY can help identify misplaced responsibility.

---

## OCP

Suppose:

```php
if ($provider === 'stripe') {
    ...
}

if ($provider === 'paypal') {
    ...
}

if ($provider === 'razorpay') {
    ...
}
```

repeated everywhere.

A proper abstraction can eliminate repeated provider-selection knowledge.

---

## DIP

Instead of every class constructing:

```php
new StripeClient();
```

you can depend on:

```php
PaymentGateway
```

This centralizes provider abstraction.

---

# 8. DRY and Design Patterns

DRY frequently leads you toward patterns.

For example:

### Strategy

Different algorithms share a common abstraction.

```text
ShippingStrategy
 ├── AirShipping
 ├── GroundShipping
 └── ExpressShipping
```

### Factory

Centralizes object creation knowledge.

### Adapter

Prevents provider-specific translation logic from being duplicated throughout the application.

### Template Method

Centralizes common workflow while allowing controlled variation.

### Decorator

Avoids duplicating combinations of behavior.

But remember:

> **Don't introduce a design pattern merely because you found duplication.**

First understand the actual variation.

---

# 9. Common DRY Mistakes

## Mistake 1 — "Never repeat code"

This creates terrible abstractions.

Example:

```php
class Utils
{
    public function doEverything(...)
    {
    }
}
```

You have technically reduced duplication.

But coupling exploded.

---

# Mistake 2 — Premature abstraction

You see:

```php
sendEmail()
```

twice.

Immediately create:

```text
EmailManagerFactoryProviderStrategy
```

That's unnecessary.

---

# Mistake 3 — Generic utility classes

The infamous:

```text
Utils.php
Helper.php
Common.php
Functions.php
Manager.php
```

These become dumping grounds.

Example:

```php
class Utils
{
    public static function formatDate() {}

    public static function calculateTax() {}

    public static function sendEmail() {}

    public static function validateUser() {}

    public static function generateInvoice() {}
}
```

This is not good DRY.

It's poor cohesion.

---

# Mistake 4 — Sharing everything

Imagine:

```text
CustomerService
OrderService
InvoiceService
PaymentService
```

You create one giant:

```text
BusinessService
```

because everything shares something.

Now every module depends on it.

You've reduced duplication while increasing coupling.

---

# Mistake 5 — Copy-paste inheritance

A developer sees:

```php
class DHLService
```

and creates:

```php
class FedExService extends DHLService
```

just to reuse code.

That's dangerous.

DHL and FedEx may have different domain semantics.

Reuse should not determine inheritance.

---

# Mistake 6 — DRYing unrelated domains

This is particularly dangerous in large organizations.

Suppose:

```text
Customer billing address
Warehouse address
Shipping address
```

All contain:

```text
street
city
state
country
pincode
```

You might create:

```php
class Address
```

But are they actually the same domain concept?

Maybe not.

Their validation and lifecycle may diverge.

Structural similarity ≠ domain identity.

---

# 10. Real System Case Study — Payment Gateway

Let's design a simplified payment architecture.

Requirements:

```text
Create payment
Check payment status
Refund payment
Receive webhook
Support multiple providers
```

Providers:

```text
Razorpay
Stripe
PayPal
```

---

## Bad architecture

```text
PaymentController
    |
    +-- Razorpay code
    +-- Stripe code
    +-- PayPal code
```

Then:

```text
WebhookController
    |
    +-- Razorpay code
    +-- Stripe code
    +-- PayPal code
```

And:

```text
RefundController
    |
    +-- Razorpay code
    +-- Stripe code
    +-- PayPal code
```

Now provider knowledge is duplicated everywhere.

---

# 10.1 Better architecture

```text
                  PaymentService
                       |
              PaymentGateway
          _________/    |    \_________
         /              |              \
    Razorpay          Stripe          PayPal
     Adapter           Adapter         Adapter
```

The application knows:

```php
interface PaymentGateway
{
    public function charge(Money $amount): PaymentResult;

    public function refund(string $transactionId): RefundResult;

    public function getStatus(string $transactionId): PaymentStatus;
}
```

Provider-specific knowledge stays inside adapters.

---

# 10.2 Webhook handling

Instead of:

```php
if ($provider === 'razorpay') {
    // parse
}

if ($provider === 'stripe') {
    // parse
}
```

everywhere:

```text
WebhookController
       ↓
WebhookRouter
       ↓
ProviderAdapter
       ↓
Normalized PaymentEvent
       ↓
PaymentService
```

Now the rest of the application operates on:

```php
PaymentEvent
```

rather than provider-specific payloads.

That's a much more powerful form of DRY:

> **The domain has one representation of the knowledge it owns.**

---

# 10.3 Important Principal Engineer observation

Notice what we did **not** centralize.

We did not create:

```text
UniversalPaymentProvider
```

containing:

```php
if Stripe...
if Razorpay...
if PayPal...
```

That would simply move duplication into another giant abstraction.

Instead:

```text
Common domain contract
+
provider-specific implementation
```

This is the balance you want.

---

# 11. Practical Refactoring Exercise

Let's take realistic messy PHP.

```php
class OrderController
{
    public function createOrder($customer, $items)
    {
        $total = 0;

        foreach ($items as $item) {
            $price = $item['price'] * $item['qty'];

            if ($item['discount'] > 0) {
                $price -= $item['discount'];
            }

            $total += $price;
        }

        $tax = $total * 0.18;

        $shipping = 0;

        if ($total < 1000) {
            $shipping = 100;
        }

        return $total + $tax + $shipping;
    }
}
```

Now another class:

```php
class InvoiceService
{
    public function generateInvoice($items)
    {
        $total = 0;

        foreach ($items as $item) {
            $price = $item['price'] * $item['qty'];

            if ($item['discount'] > 0) {
                $price -= $item['discount'];
            }

            $total += $price;
        }

        $tax = $total * 0.18;

        $shipping = 0;

        if ($total < 1000) {
            $shipping = 100;
        }

        return $total + $tax + $shipping;
    }
}
```

There are at least three duplicated business rules:

```text
1. Item pricing
2. Tax calculation
3. Shipping calculation
```

---

# 11.1 Refactoring step 1 — identify knowledge

Don't immediately extract methods.

First classify:

```text
Item price
    ↓
Pricing knowledge

Tax
    ↓
Tax knowledge

Shipping
    ↓
Shipping knowledge
```

This is a Principal Engineer habit.

Before writing classes:

> **Identify the knowledge boundaries.**

---

# 11.2 Refactoring step 2 — create focused abstractions

```php
class PricingCalculator
{
    public function calculateItemPrice(array $item): float
    {
        $price = $item['price'] * $item['qty'];

        if ($item['discount'] > 0) {
            $price -= $item['discount'];
        }

        return $price;
    }

    public function calculateSubtotal(array $items): float
    {
        $total = 0;

        foreach ($items as $item) {
            $total += $this->calculateItemPrice($item);
        }

        return $total;
    }
}
```

Tax:

```php
class TaxCalculator
{
    public function calculate(float $amount): float
    {
        return $amount * 0.18;
    }
}
```

Shipping:

```php
class ShippingCalculator
{
    public function calculate(float $amount): float
    {
        return $amount < 1000 ? 100 : 0;
    }
}
```

Now:

```php
class OrderService
{
    public function __construct(
        private PricingCalculator $pricing,
        private TaxCalculator $tax,
        private ShippingCalculator $shipping
    ) {}

    public function calculateTotal(array $items): float
    {
        $subtotal = $this->pricing->calculateSubtotal($items);

        return $subtotal
            + $this->tax->calculate($subtotal)
            + $this->shipping->calculate($subtotal);
    }
}
```

This is significantly better.

But now comes the harder question.

---

# 11.3 What if tax rules differ by country?

Suppose India:

```text
18%
```

US:

```text
state-specific
```

EU:

```text
VAT rules
```

You should **not** necessarily have:

```php
TaxCalculator::calculate()
```

with:

```php
if ($country === 'IN') ...
if ($country === 'US') ...
if ($country === 'DE') ...
```

Now we have another design problem.

Later, when we study **Strategy**, this becomes a natural candidate.

This is why LLD concepts build on each other.

---

# 12. DRY and the Database

DRY isn't limited to classes.

Consider database schema.

You store:

```text
customer_email
```

in:

```text
customers
orders
invoices
payments
```

Is that automatically bad DRY?

No.

Because each table may intentionally contain a historical snapshot.

For example:

```text
Order.email
```

may represent:

> email address at the time the order was created.

While:

```text
Customer.email
```

represents:

> customer's current email.

Those are different pieces of knowledge.

This is a beautiful example of why:

> **Don't blindly normalize everything.**

DRY must respect semantics.

---

# 13. DRY and APIs

Suppose API response formatting is repeated:

```json
{
    "success": true,
    "message": "...",
    "data": {}
}
```

You might centralize the response structure.

But beware.

Sometimes APIs intentionally have different contracts.

Don't create a universal response format simply because it looks repetitive.

API contracts are external boundaries.

Changing them can break clients.

Therefore:

```text
DRY benefit
    vs
boundary stability
```

must be considered.

This is architecture-level thinking.

---

# 14. DRY in Interviews

An interviewer gives you:

> Design a notification system.

You see:

```text
Email
SMS
Push
WhatsApp
```

A junior candidate may write four independent classes with duplicated workflow.

A stronger candidate identifies:

```text
Notification
NotificationChannel
NotificationService
```

But a Principal-level candidate asks:

> Which knowledge is actually common?

Maybe:

```text
Recipient
Message
Template
Delivery status
Retry policy
```

are common.

But:

```text
Email rendering
SMS formatting
Push payload
WhatsApp template rules
```

are provider/channel-specific.

That distinction demonstrates maturity.

---

# 15. The DRY Decision Framework

Whenever you see duplication, ask these questions.

### Question 1

**Is this actually the same knowledge?**

If no:

```text
Leave duplicated.
```

---

### Question 2

**Will these pieces change together?**

If yes:

```text
Strong candidate for abstraction.
```

---

### Question 3

**Do they have the same business owner?**

If yes, abstraction becomes more reasonable.

---

### Question 4

**Do they have the same lifecycle?**

If not, be careful.

---

### Question 5

**Would abstraction introduce coupling?**

If yes, calculate the tradeoff.

---

### Question 6

**Is the abstraction stable?**

If you don't know yet:

> duplication may temporarily be safer.

This is sometimes called:

> **Rule of Three**

Roughly:

```text
First occurrence → write it
Second occurrence → notice it
Third occurrence → consider abstraction
```

It's not a law.

It's a useful heuristic.

---

# 16. The Most Important DRY Principle for You

As you move toward Principal Engineer level, replace this thinking:

> "I don't want duplicate code."

with:

> **"I don't want multiple sources of truth for the same knowledge."**

That's a much stronger mental model.

---

# 17. DRY vs Abstraction — The Critical Tradeoff

You will encounter two opposite problems.

### Problem A

```text
Too much duplication
```

Result:

```text
change one rule
→ modify 8 places
```

### Problem B

```text
Too much abstraction
```

Result:

```text
simple change
→ modify giant shared abstraction
→ breaks 5 modules
```

Therefore:

```text
DRY
  ≠
Maximum reuse
```

Instead:

```text
DRY
  =
Reduce duplicated knowledge
while preserving appropriate boundaries
```

That's the level of thinking I want you to develop.

---

# 18. Principal Engineer Mental Model

When reviewing a large codebase, don't immediately search for:

```text
duplicate lines
```

Search for:

```text
duplicate decisions
duplicate business rules
duplicate policies
duplicate algorithms
duplicate transformations
duplicate validation
duplicate configuration
duplicate domain knowledge
```

For example:

```text
"Can this customer receive credit?"
```

may be decided in:

```text
Checkout
Loan Service
Customer Portal
Admin Portal
```

Even if the code is completely different, you may have a DRY violation.

That's architectural duplication.

---

# 19. Your First Design Review Checklist

When reviewing a class, ask:

```text
1. Does this class contain a rule that exists elsewhere?

2. Is this calculation repeated?

3. Is validation repeated?

4. Is the same configuration repeated?

5. Is the same API transformation repeated?

6. Is the same business decision implemented elsewhere?

7. If I change this requirement tomorrow,
   how many files must I modify?

8. If I create an abstraction,
   what coupling will I introduce?

9. Are these concepts actually the same domain concept?

10. Who owns this knowledge?
```

That last question is particularly important.

---

# 20. Problem to Solve — Your Turn

Now I'm going to deliberately **not give you the solution**.

I want you to think like a system designer.

## Problem: E-commerce Pricing System

You inherit this PHP code:

```php
class CartService
{
    public function getTotal($items, $customer)
    {
        $subtotal = 0;

        foreach ($items as $item) {
            $price = $item['price'] * $item['quantity'];

            if ($customer['type'] === 'premium') {
                $price = $price * 0.90;
            }

            $subtotal += $price;
        }

        $tax = $subtotal * 0.18;

        if ($subtotal >= 2000) {
            $shipping = 0;
        } else {
            $shipping = 100;
        }

        return $subtotal + $tax + $shipping;
    }
}
```

And:

```php
class InvoiceService
{
    public function getTotal($items, $customer)
    {
        $subtotal = 0;

        foreach ($items as $item) {
            $price = $item['price'] * $item['quantity'];

            if ($customer['type'] === 'premium') {
                $price = $price * 0.90;
            }

            $subtotal += $price;
        }

        $tax = $subtotal * 0.18;

        if ($subtotal >= 2000) {
            $shipping = 0;
        } else {
            $shipping = 100;
        }

        return $subtotal + $tax + $shipping;
    }
}
```

Now the business gives you these new requirements:

```text
1. Premium customers get 10% discount.

2. Gold customers get 15% discount.

3. Tax rules will change in the future.

4. Shipping rules will change in the future.

5. Cart and Invoice must calculate totals consistently.

6. Later, the company may support multiple countries.
```

### Your task

Do **not** just say:

> "Create a common function."

Design the solution.

Answer these:

### A. Identify the duplication

What knowledge is duplicated?

### B. Identify ownership

Which class/component should own each piece of knowledge?

Think about:

```text
discount
pricing
tax
shipping
total calculation
```

### C. Propose classes

Give me the class design.

For example:

```text
CartService
     |
     +--- ?
     +--- ?
```

### D. Explain relationships

For every relationship, tell me:

```text
Association?
Composition?
Dependency?
```

And **why**.

### E. Write PHP code

Implement your proposed design.

Don't worry about making it production-perfect yet.

I care more about your reasoning.

### F. Principal-level question

Suppose I tell you:

> "Don't create five classes just to remove 20 lines of duplicated code."

How would you defend your design?

And suppose I then tell you:

> "Tomorrow India tax rules and UAE tax rules will be different."

What would you change in your design?

---

## One final challenge

Tell me whether this statement is **true or false, and defend your answer**:

> **"If two classes contain the same code, they should always share an abstraction."**

Don't give me a textbook answer.

Give me the answer you would give during a **Principal Engineer design review**, including the trade-offs.

**Stop here and solve it yourself.** I will review your answer like a Principal Engineer: I'll challenge your class boundaries, relationships, abstraction choices, coupling, and whether your DRY application is actually justified.

**DRY is not finished yet — prompt me to continue** after we review your solution.
