# Credit that tops itself up

How I built prepaid credit for video calls and AI scribe sessions. When the balance runs low, the system charges the saved card by itself. It adds the money only after Stripe confirms it, and it never charges twice for the same thing.

![Balance over a working day: each session takes a little off. When the balance drops below the £10 minimum, a top-up is requested at once, but the £20 only lands when Stripe's webhook says the payment worked.](images/balance-day.png)

*The balance only goes up when Stripe says the money is really ours, not when we ask for it.*

## Overview

In this series I first built [the meter for video calls](https://abdul-rehman-amer-baig.github.io/#use-case/telehealth) on a UK healthcare platform, which works out how many minutes both people were really on a call. Then I built [an AI scribe](https://abdul-rehman-amer-baig.github.io/#use-case/ai-scribe) that is charged by the minute of audio it records. This post is the last step: turning those minutes into money.

Practitioners and clinics pay from a prepaid balance, called credit. Every finished call or AI scribe session takes a little off. When the balance drops below a limit they chose, the system charges their saved card and adds more. Nobody has to remember to top up.

I built the whole billing backend on Stripe, using two of its building blocks: a **SetupIntent** to save a card, and a **PaymentIntent** to take a payment.

> **The highlight:** the easy way to build auto top-up is to call Stripe, wait for the answer and add the money. That breaks in three ways. The request can time out after Stripe has already charged the card. The same top-up can run twice. And the bank can ask for extra approval while nobody is watching. So the balance only changes when Stripe's webhook says the payment worked, and the database itself refuses to record the same payment twice.

## Requirements

### What it had to do

A user saves a card once and picks two numbers: the **minimum balance**, which decides when to top up, and the **top-up amount**, which decides how much to add. Both must be at least £10. A call can't start if the balance is empty.

After every billed session, the system checks the balance. If it is below the minimum and auto top-up is on, it charges the card. The user can also press "Top up now" at any time. If a charge fails, the user gets an email that explains why in plain words. If the card is removed, auto top-up switches itself off. Refunds and chargebacks, when a customer disputes a payment with their bank, take the money back off the balance. Every change is kept in a list the user can read and export as a PDF.

### How well it had to work

**Never lose or make up money.** Every amount is a whole number of pence, never a decimal, because computers can't store a number like 0.1 exactly. Rates are stored in tenths of a penny, so even a rate with a fraction of a penny is saved as a whole number.

**Handle messy messages.** Stripe reports results by **webhook**, a short message sent to our server. Those messages can arrive late, twice, or in the wrong order. The code expects all three.

**Charge once, always.** One cause can create one charge, and one payment can add credit once. Not twice, even when two things happen at the same moment.

**Easy to change.** Everything that knows about Stripe lives in one file. The billing rules don't know which payment company is on the other side.

## How a top-up works

![Architecture: a session ends, usage is written to the ledger under a row lock, maybe_trigger_topup checks the rules, the Stripe adapter creates a PaymentIntent with an idempotency key, Stripe sends a signed webhook, the inbox saves it once, a handler adds credit to the ledger with the PaymentIntent ID as a unique key.](images/topup-flow.png)

It starts when the user saves a card. Our API creates a Stripe customer and a SetupIntent, and sends the browser a `client_secret`. The browser shows Stripe's own card form with it, so card numbers never touch our server. The bank can ask for extra approval here (**3D Secure**, the pop-up where you confirm in your banking app), which is fine because the user is right there. When Stripe sends `setup_intent.succeeded`, we save the card and take the first top-up.

From then on, every finished session is billed. The meter gives us seconds, which we round up to whole minutes and multiply by the account's rate. If that leaves a fraction of a penny, it rounds up to the next penny, and that is taken off the balance.

If the balance is now below the minimum, we ask Stripe for a payment using the saved card. Nobody is at the screen, so this is an **off-session** charge. Stripe replies straight away, but that reply only means "I got your request." The balance doesn't move yet. A few seconds later Stripe sends `payment_intent.succeeded`, and only then do we add the credit.

## How I built it

The backend is Python and FastAPI on PostgreSQL, with APScheduler for background jobs. Six ideas shaped it.

### 1. Abstraction and the Adapter pattern

Before writing any Stripe code, I wrote down what the app needs from any payment provider, as a Python `Protocol`. This is the **abstraction**: it says *what* a provider must do, not *how*.

```python
class CreditsPaymentProvider(Protocol):
    async def create_customer(self, email: str, name: str) -> str: ...
    async def create_setup_intent(self, customer_id: str) -> SetupIntentHandle: ...
    async def charge_topup(self, *, customer_id, payment_method_id, amount,
                           currency, idempotency_key, off_session) -> str: ...
    def verify_webhook_signature(self, payload: bytes, signature_header: str) -> bool: ...
    def parse_webhook_event(self, event: dict) -> NormalizedPaymentEvent: ...
    # plus delete_customer, get_first_payment_method_id, create_portal_session
```

`CreditsStripeProvider` is the **adapter**: it makes Stripe fit that shape. The Stripe key, Stripe's class names and Stripe's quirks all stay inside it. It is the same idea I used for the video call provider in my last post.

The adapter's most useful job is cleaning up webhooks. Stripe's events don't agree with each other. For a payment the ID sits in one place, for a refund it sits in another, and for a removed card the customer ID is tucked away in `previous_attributes`. So the adapter turns every event into one shape of our own, a `NormalizedPaymentEvent`, and a small table renames Stripe's events into ours: `payment_intent.succeeded` becomes `topup_succeeded`. This wall is called an **anti-corruption layer**: it keeps another system's messy model out of our code. The event is a Pydantic model, so a badly shaped event fails at the door, not three functions later.

### 2. The balance is a ledger, not a number

The account has a `balance` column, but nothing edits it directly. One function changes it, and it always writes a row to a ledger at the same time:

```python
async def record_transaction(*, account, amount, type, db, commit=True, **fields):
    account.balance += amount
    db.add(account)
    db.add(CreditTransaction(account_id=account.id, amount=amount,
                             balance_after=account.balance, type=type, **fields))
```

Each row stores the amount, the balance it left behind, a type (`usage`, `topup`, `refund`, `chargeback`, `admin_grant`) and what caused it. Rows are never changed or deleted. A mistake is fixed with a new row going the other way. This is an **append-only ledger**, the core idea of bookkeeping: the balance is the total, and the ledger is the proof. If someone asks "why is my balance £7.40?", we can add up the rows and show them.

Two requests must never change the same balance at the same moment, or one could overwrite the other. So before any change we lock the account's row with `SELECT ... FOR UPDATE`. This is **pessimistic locking**: the second request waits until the first one has saved.

The database guards the rules too. A `CHECK` constraint says an account belongs to a practitioner or a clinic, never both and never neither. Partial unique indexes allow only one account per owner. Code can have bugs, so the database is the last line of defence.

### 3. Idempotent: safe to run twice, at three levels

"Charge the card once" sounds simple, but there are three different ways to break it, so there are three guards.

![Three guards against double charging: an idempotency key stops a repeated request to Stripe, a unique Stripe event ID stops a repeated webhook, and a unique PaymentIntent ID on the ledger stops credit being added twice.](images/three-guards.png)

**Our request to Stripe.** If our server times out and tries again, Stripe could charge twice. So every charge carries an **idempotency key**, an ID that tells Stripe "if you have seen this before, don't do it again." The key is built from the cause: `topup:<account>:<session id>` after a session, `topup:<account>:cron-2026-12-15` for the daily check, and the event ID for the first charge after saving a card. The same session can never cause a second charge. The "Top up now" button uses a random key on purpose, because pressing it twice is two real requests.

**Stripe's message to us.** Stripe can send the same webhook twice. We save every event with a unique index on Stripe's event ID, using `ON CONFLICT DO NOTHING`. A repeat saves nothing, and we reply "duplicate."

**Adding the credit.** This is the guard that protects the money. The top-up row stores the PaymentIntent ID in a `UNIQUE` column.

```python
try:
    await record_transaction(account=account, amount=event.amount, type="topup",
                             db=db, stripe_payment_intent_id=event.payment_intent_id)
except IntegrityError:
    await db.rollback()
    return  # already credited
```

The code doesn't check "have I seen this?" first. It simply tries, and lets the database say no. That is safer, because two copies arriving together could both pass a check in code, but only one can pass a unique constraint. Usage works the same way: each call and scribe session can appear in the ledger only once, so a session is never billed twice.

### 4. Webhook signature verification and the inbox pattern

Anyone on the internet can send a request to our webhook address. So the first thing the endpoint does is check Stripe's signature with a secret only Stripe and we know. A fake message gets a `400` and goes no further.

Then I used the same **inbox pattern** as in the call post: save first, work later. The endpoint saves the event, hands it to a background task and replies `200` straight away. Stripe gets a fast answer, and the real work happens safely afterwards.

Each event type has one handler, found in a table:

```python
EVENT_HANDLERS = {
    PaymentEventType.topup_succeeded: _handle_topup_succeeded,
    PaymentEventType.topup_failed: _handle_topup_failed,
    PaymentEventType.setup_succeeded: _handle_setup_succeeded,
    PaymentEventType.topup_refunded: _handle_topup_refunded,
    PaymentEventType.chargeback_created: _handle_chargeback_created,
    ...
}
```

A new event type is one new function and one new line, and no existing code changes. That is the **open/closed principle**: open to new behaviour, closed to edits.

If a handler fails, its changes are rolled back, the error is saved on the event, and a retry job picks it up every 10 seconds, up to five times. The job removes itself when there is nothing left to do. This also handles events that arrive in the wrong order. A refund can turn up before the payment it refunds. The refund handler can't find the original top-up yet, so it fails on purpose, and ten seconds later the retry finds it and takes the money back. Nothing is dropped.

### 5. 3D Secure without anyone at the screen

An automatic top-up happens while nobody is watching, so it is created as one call that charges at once:

```python
await stripe.PaymentIntent.create_async(
    customer=customer_id, payment_method=payment_method_id,
    amount=amount, currency=currency,
    off_session=off_session, confirm=True, idempotency_key=idempotency_key,
    automatic_payment_methods={"enabled": True, "allow_redirects": "never"},
)
```

`confirm=True` creates and charges in one step. `off_session` tells the bank the customer agreed to this earlier. `allow_redirects: "never"` keeps it to cards, because bank-redirect payments need a page to come back to, and an automatic charge has none.

Even a saved card can be asked for extra approval. When the user presses "Top up now", they are on the page, so the adapter turns Stripe's `requires_action` into our own `PaymentRequiresAction` error that carries the `client_secret`. The browser uses it to show the bank's approval screen. When nobody is there, the charge fails with `authentication_required`, and the user gets an email with a link that opens settings and starts the approval for them.

### 6. When a charge fails, stop and tell the user

Cards expire, run out of money or get blocked. A failed charge is normal, so it is a state with its own fields and rules, not a crash.

When a charge fails, we save Stripe's error code on the account, and while that code is set, no more automatic charges are made. This works like a **circuit breaker** in your home's wiring: after a fault, the power stays off until someone fixes the cause. Without it, we would retry a dead card after every call, and banks treat that as suspicious. The code clears itself when a payment works or the user saves a new card. The email turns Stripe's codes into plain sentences, so `insufficient_funds` becomes "Your card has insufficient funds."

Other events follow the same thinking. If the user removes their card and there is no other, auto top-up switches off, a zero-amount ledger row records why, and the user is emailed. A chargeback takes the money back, blocks auto top-up and emails the user. If the customer is deleted in Stripe, billing pauses and the user is asked to add a new card.

## Small details that matter in production

**Two triggers, one set of rules.** A top-up check runs after every billed session, and a daily sweep checks every account with auto top-up on, which catches anything the first path missed. Both call the same function, `maybe_trigger_topup`. Only one sweep can run at a time, and one account failing doesn't stop the rest.

**Undo what a rollback can't.** Opening an account creates a Stripe customer first, then saves our row. If two requests do this at once, the second save fails on the unique index. A database rollback can't delete something that lives in Stripe, so the code deletes the extra Stripe customer itself and uses the account that already exists. This is a **compensating action**.

**Self-service billing.** Users manage their cards through Stripe's billing portal, so we never build card screens or store card details ourselves.

## What I learned

1. **Stripe's reply is not the money.** "Request received" only means Stripe got the request. Credit goes in when the signed webhook says the payment succeeded, so the balance never shows money we don't have.
2. **Make every charge safe to repeat.** Each charge carries an idempotency key, and the database refuses to credit the same payment twice. A retry, a second sweep on the same day or a repeated webhook never charges or credits twice.
3. **Treat a failed charge as normal.** Cards expire and run out of money. Saving the reason and pausing auto top-up stops us retrying a dead card, and a plain email tells the user what to fix.
