# Python Variables, Data Types & the Type System
## A Senior Developer's Refresher — with Fintech War Stories

---

## 1. Everything Is an Object

This is the single most important thing to internalize about Python. Every value — `42`, `"hello"`, `None`, even functions and classes — is a **PyObject** on the heap. Variables are just **name bindings** (references/pointers) to these objects. They don't "contain" values.

```python
amount = 100
```

What actually happens:
1. Python creates an `int` object (`100`) on the heap
2. The name `amount` is added to the current namespace (a dict) pointing to that object
3. `amount` doesn't "hold" 100 — it references the object

```python
# Proof: names are entries in a dict
x = 42
print(locals())  # {..., 'x': 42}

# Multiple names can bind to the same object
a = [1, 2, 3]
b = a
print(id(a) == id(b))  # True — same object, two names
```

### The Three Properties of Every Object

Every Python object has exactly three things:

| Property | Access | Meaning |
|----------|--------|---------|
| **Identity** | `id(x)` | Memory address (CPython). Never changes. |
| **Type** | `type(x)` | Determines what operations are allowed. Never changes.* |
| **Value** | The object itself | May change (mutable) or not (immutable). |

*Once created, an object's type is fixed. You can't turn a list into a dict.

```python
# Fintech example: A transaction object
txn_id = "TXN-20240115-001"
print(id(txn_id))      # e.g., 140234567890 — unique memory address
print(type(txn_id))    # <class 'str'>
print(txn_id)          # TXN-20240115-001

# Reassignment creates a NEW binding, doesn't mutate
old_id = id(txn_id)
txn_id = "TXN-20240115-002"
print(id(txn_id) == old_id)  # False — entirely new str object
```

---

## 2. Primitive Types (The Core Six)

Python doesn't have "primitives" in the Java/C sense — everything is an object. But these are the foundational built-in types:

### `int` — Arbitrary Precision Integers

```python
# Python ints have UNLIMITED precision — no overflow
account_balance_cents = 99999999999999999999  # perfectly fine
print(type(account_balance_cents))  # <class 'int'>

# This is why some payment systems store amounts as integer cents
# £1,234.56 → 123456 (avoids float entirely)
amount_in_pence = 123456
display = f"£{amount_in_pence // 100}.{amount_in_pence % 100:02d}"
print(display)  # £1234.56

# Bitwise operations — used in permission systems and flags
READ  = 0b001  # 1
WRITE = 0b010  # 2
ADMIN = 0b100  # 4

user_perms = READ | WRITE  # 3 — combine with OR
print(user_perms & ADMIN)  # 0 — check with AND (not admin)
```

### `float` — IEEE 754 Double Precision (64-bit)

```python
# THE cardinal sin of fintech: using float for money
balance = 0.1 + 0.2
print(balance)          # 0.30000000000000004
print(balance == 0.3)   # False

# WHY: 0.1 in binary is 0.000110011001100110011... (repeating)
# Just like 1/3 = 0.333... in decimal — it CANNOT be exact in binary
# IEEE 754 truncates after 53 bits of mantissa

# The damage compounds over millions of transactions:
running_total = 0.0
for _ in range(1_000_000):
    running_total += 0.01
print(running_total)  # 9999.999999999831  ← lost £0.0000000002 per txn

# When float IS fine: analytics, percentages, risk scores, ML features
# When float is NEVER fine: monetary amounts, ledger entries, tax calculations

# Special float values
print(float('inf'))       # inf
print(float('-inf'))      # -inf
print(float('nan'))       # nan
print(float('nan') == float('nan'))  # False (!) — NaN is not equal to anything, including itself
import math
print(math.isnan(float('nan')))  # True — use this instead
```

### `str` — Immutable Unicode Sequences

```python
# Strings are immutable sequences of Unicode code points
txn_ref = "PAY-2024-GBP-001"
# txn_ref[0] = "X"  # TypeError: 'str' object does not support item assignment

# Every "modification" creates a NEW string object
masked = txn_ref[:4] + "****" + txn_ref[-3:]
print(masked)  # PAY-****001

# String interning — Python reuses identical short strings
a = "hello"
b = "hello"
print(a is b)  # True — interned (same object)

a = "hello world!"
b = "hello world!"
print(a is b)  # Could be True OR False — implementation-dependent
# NEVER rely on string interning. Always use == for comparison.

# f-strings: the modern way (3.6+)
currency = "GBP"
amount = 1234.5
print(f"Transfer: {amount:,.2f} {currency}")  # Transfer: 1,234.50 GBP

# Common fintech string operations
iban = "  GB29 NWBK 6016 1331 9268 19  "
clean = iban.replace(" ", "").strip().upper()  # GB29NWBK60161331926819
print(len(clean))  # 22 — valid UK IBAN length
```

### `bool` — True/False (Subclass of int!)

```python
# bool is literally a subclass of int
print(isinstance(True, int))   # True
print(True + True)             # 2 (!)
print(True * 10)               # 10
print(False == 0)              # True

# This matters in financial calculations if you're not careful:
is_premium = True
fee = 100 + is_premium  # 101 — probably not what you wanted
fee = 100 + (50 if is_premium else 0)  # explicit is better

# Truthiness — what evaluates to False:
# False, None, 0, 0.0, 0j, "", [], {}, set(), Decimal("0"), range(0)
# EVERYTHING else is truthy

# Dangerous in fintech:
balance = 0  # zero balance, account exists
if balance:  # evaluates to False!
    print("Active")
else:
    print("Inactive")  # ← WRONG — account with zero balance is still active

# Fix: be explicit
if balance is not None:
    print("Account exists")
```

### `NoneType` — The Singleton Sentinel

```python
# None is a singleton — there is exactly ONE None object in memory
a = None
b = None
print(a is b)        # True — always the same object
print(id(a) == id(b))  # True

# Use as sentinel for "no value" / "not set"
def get_exchange_rate(pair: str) -> float | None:
    rates = {"GBP/USD": 1.27, "EUR/USD": 1.08}
    return rates.get(pair)  # returns None if not found

rate = get_exchange_rate("JPY/USD")
if rate is None:  # ALWAYS use 'is None', never '== None'
    print("Rate not available")

# Why 'is' not '=='?
# Because a class could override __eq__ to return True when compared to None:
class DodgyAmount:
    def __eq__(self, other):
        return True  # compares equal to everything

x = DodgyAmount()
print(x == None)    # True (!) — __eq__ override
print(x is None)    # False — identity check can't be fooled
```

### `Decimal` — The Money Type

```python
from decimal import Decimal, ROUND_HALF_UP, ROUND_HALF_EVEN, getcontext

# ALWAYS construct from strings, NEVER from floats
good = Decimal("0.1") + Decimal("0.2")  # Decimal('0.3') — exact
bad = Decimal(0.1) + Decimal(0.2)       # Decimal('0.3000000000000000166533...') — contaminated

# Setting precision globally
getcontext().prec = 28  # default, usually sufficient

# Rounding for financial display
price = Decimal("19.995")
# ROUND_HALF_UP: standard commercial rounding (0.5 rounds up)
print(price.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))  # 20.00

# ROUND_HALF_EVEN: "banker's rounding" (0.5 rounds to nearest even)
# Used in many financial regulations to prevent systematic bias
print(Decimal("2.445").quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN))  # 2.44
print(Decimal("2.455").quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN))  # 2.46
print(Decimal("2.465").quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN))  # 2.46

# Real-world pattern: processing a batch of transactions
transactions = ["100.50", "200.75", "50.25", "-10.00"]
total = sum(Decimal(t) for t in transactions)
print(f"Batch total: {total}")  # 341.50 — exact
```

---

## 3. Mutability vs Immutability

This is the #1 source of subtle bugs in production Python code.

| Immutable | Mutable |
|-----------|---------|
| `int`, `float`, `str`, `tuple`, `frozenset`, `bool`, `NoneType`, `Decimal` | `list`, `dict`, `set`, `bytearray` |

### Why It Matters: The Shared Reference Trap

```python
# Scenario: Two portfolio managers share a watchlist
watchlist = ["AAPL", "MSFT", "GOOGL"]
alice_list = watchlist
bob_list = watchlist

# Alice adds a stock — Bob's list changes too!
alice_list.append("TSLA")
print(bob_list)  # ["AAPL", "MSFT", "GOOGL", "TSLA"] ← Bob didn't want this

# All three names point to the SAME list object
print(id(watchlist) == id(alice_list) == id(bob_list))  # True
```

### The Four Levels of Copying

```python
import copy

original = {
    "portfolio": ["AAPL", "MSFT"],
    "metadata": {"risk_level": "high", "nested": [1, 2, 3]}
}

# Level 1: Assignment (no copy at all)
ref = original  # same object

# Level 2: Shallow copy — new outer container, shared inner objects
shallow = original.copy()  # or dict(original) or {**original}
shallow["portfolio"].append("TSLA")
print(original["portfolio"])  # ["AAPL", "MSFT", "TSLA"] ← MUTATED original!

# Level 3: Deep copy — recursively copies everything
deep = copy.deepcopy(original)
deep["metadata"]["nested"].append(999)
print(original["metadata"]["nested"])  # [1, 2, 3] ← safe, original untouched

# Level 4: Frozen/immutable alternatives
from types import MappingProxyType
frozen_config = MappingProxyType(original)
# frozen_config["new_key"] = "value"  # TypeError: does not support item assignment
```

### The Mutable Default Argument Trap

```python
# THE classic Python gotcha — every interviewer's favourite
def add_transaction(txn, ledger=[]):  # DEFAULT LIST is created ONCE
    ledger.append(txn)
    return ledger

print(add_transaction("TXN-001"))  # ["TXN-001"]
print(add_transaction("TXN-002"))  # ["TXN-001", "TXN-002"] ← shared state!

# Fix: use None as sentinel
def add_transaction_safe(txn, ledger=None):
    if ledger is None:
        ledger = []
    ledger.append(txn)
    return ledger

print(add_transaction_safe("TXN-001"))  # ["TXN-001"]
print(add_transaction_safe("TXN-002"))  # ["TXN-002"] ← fresh list each time
```

### Tuple Immutability Is Shallow

```python
# The tuple itself is immutable, but its contents might not be
positions = (["AAPL", 100], ["MSFT", 50])
# positions[0] = ["GOOGL", 75]  # TypeError — can't reassign slots
positions[0].append("extra")     # Works! The list inside is still mutable
print(positions)  # (["AAPL", 100, "extra"], ["MSFT", 50])

# For truly immutable records, use NamedTuple or frozen dataclass
from dataclasses import dataclass

@dataclass(frozen=True)
class TradeOrder:
    symbol: str
    quantity: int
    price: Decimal

order = TradeOrder("AAPL", 100, Decimal("150.00"))
# order.price = Decimal("200.00")  # FrozenInstanceError
```

---

## 4. Dynamic Typing: Power and Pitfalls

### How Dynamic Typing Works

```python
# The variable has no type — the OBJECT has a type
x = 100        # x references an int object
x = "hello"    # x now references a str object — no error, no cast
x = [1, 2, 3]  # x now references a list — Python doesn't care

# This flexibility enables rapid development but creates risk:
def calculate_fee(amount, rate):
    return amount * rate

# All of these "work" but produce wildly different results
print(calculate_fee(100, 0.05))          # 5.0 (correct)
print(calculate_fee("100", 3))           # "100100100" (string repetition!)
print(calculate_fee([1, 2], 3))          # [1, 2, 1, 2, 1, 2] (list repetition!)
```

### Type Hints: The Modern Safety Net (3.5+)

```python
from decimal import Decimal
from typing import Optional

# Type hints don't enforce anything at runtime — they're for tooling
def calculate_fee(amount: Decimal, rate: Decimal) -> Decimal:
    """Calculate transaction fee with proper types."""
    return (amount * rate).quantize(Decimal("0.01"))

# mypy / pyright will catch this at development time:
# calculate_fee("100", 0.05)  # mypy error: Argument 1 has incompatible type "str"

# Optional = Union[X, None]
def find_account(account_id: str) -> Optional[dict]:
    accounts = {"ACC-001": {"name": "Isaac", "balance": Decimal("1000.00")}}
    return accounts.get(account_id)

# Modern syntax (3.10+)
def find_account(account_id: str) -> dict | None:
    ...

# Use in production: run mypy in CI/CD
# mypy --strict your_module.py
```

### Duck Typing: "If It Quacks..."

```python
# Python doesn't check types — it checks capabilities
class BankTransfer:
    def execute(self):
        return "Bank transfer executed"

class CryptoTransfer:
    def execute(self):
        return "Crypto transfer executed"

def process_payment(payment):
    # Works with ANY object that has an execute() method
    return payment.execute()

print(process_payment(BankTransfer()))    # Works
print(process_payment(CryptoTransfer()))  # Works

# Formalize with Protocol (3.8+) — structural subtyping
from typing import Protocol

class Executable(Protocol):
    def execute(self) -> str: ...

def process_payment(payment: Executable) -> str:
    return payment.execute()
# Now mypy enforces that the argument has execute() → str
```

---

## 5. Type Coercion: Implicit vs Explicit

### Python's Implicit Coercions (There Are Few)

```python
# Python is MUCH stricter than JavaScript about implicit coercion
# Only numeric widening is automatic:
print(1 + 2.0)      # 3.0 — int promoted to float
print(True + 1)      # 2 — bool (subclass of int) + int
print(1 + 2j)        # (1+2j) — int promoted to complex

# Everything else is explicit or an error:
# print("Balance: " + 100)  # TypeError: can only concatenate str to str
print("Balance: " + str(100))  # explicit conversion — fine
print(f"Balance: {100}")       # f-string handles it — preferred

# The numeric tower: bool → int → float → complex
# Each step widens, never narrows implicitly
```

### Explicit Casting and Its Gotchas

```python
# int() truncates toward zero — does NOT round
print(int(9.99))    # 9 — lost £0.99 in financial terms!
print(int(-9.99))   # -9 — truncates toward zero, not toward negative infinity

# int() from string requires exact integer format
print(int("100"))     # 100
# print(int("100.5"))  # ValueError — won't parse decimal strings
print(int(float("100.5")))  # 100 — two-step, still truncates

# float() from string
print(float("1e6"))    # 1000000.0 — scientific notation works
print(float("inf"))    # inf — this is valid!
# print(float("£100"))  # ValueError

# bool() — truthiness conversion
print(bool(0))       # False
print(bool(""))      # False
print(bool("False")) # True (!) — non-empty string is truthy
print(bool([]))      # False
print(bool([0]))     # True — list with one element (even falsy element)
```

---

## 6. `id()`, `is` vs `==`, and Object Interning

### `id()` — Object Identity

```python
# In CPython, id() returns the memory address
a = [1, 2, 3]
b = [1, 2, 3]
print(id(a))  # e.g., 140589823905792
print(id(b))  # e.g., 140589823905856 — different object, same value

# For immutable objects, Python MAY reuse objects (interning)
a = 42
b = 42
print(id(a) == id(b))  # True — Python cached this small int
```

### Integer Interning (-5 to 256)

```python
# CPython pre-allocates int objects for -5 through 256
a = 256
b = 256
print(a is b)  # True — same cached object

a = 257
b = 257
print(a is b)  # False in interactive mode, may be True in scripts
# (CPython may intern constants within the same compilation unit)

# WHY this matters: NEVER use 'is' for value comparison
status_code = get_response_code()  # returns 200
if status_code is 200:      # works by accident (interned)
    process()
if status_code is 404:      # might fail! (above 256)
    handle_error()

# SyntaxWarning in Python 3.8+:
# "is" with a literal. Did you mean "=="?
```

### The `is` vs `==` Decision Tree

```python
# == calls __eq__ — compares VALUES
# is checks IDENTITY — same object in memory (compares id())

# Rule: use 'is' ONLY for:
# 1. None checks
if result is None: ...
if result is not None: ...

# 2. Sentinel patterns
_MISSING = object()  # unique sentinel
def get(key, default=_MISSING):
    value = lookup(key)
    if value is _MISSING:
        raise KeyError(key)
    return value

# Use == for EVERYTHING else:
if account.status == "active": ...
if balance == Decimal("0"): ...
if error_code == 404: ...
```

---

## 7. Under the Hood: Python's Object Model

### Reference Counting + Garbage Collection

```python
import sys

a = "hello"
print(sys.getrefcount(a))  # 2 (the variable + the getrefcount argument)

b = a
print(sys.getrefcount(a))  # 3

del b
print(sys.getrefcount(a))  # 2

# When refcount hits 0, memory is freed immediately (CPython)
# Cyclic references are handled by the cycle collector (gc module)

import gc
# gc.collect()  # force garbage collection — rarely needed
# gc.get_referrers(obj)  # debug memory leaks
```

### Variable Scoping: LEGB Rule

```python
# L(ocal) → E(nclosing) → G(lobal) → B(uilt-in)

exchange_rate = 1.27  # Global

def convert_currency():
    # exchange_rate here refers to the global
    return 100 * exchange_rate

def convert_currency_v2():
    exchange_rate = 1.30  # Local — shadows the global
    return 100 * exchange_rate

def make_converter(rate):
    # rate is in the enclosing scope (closure)
    def convert(amount):
        return amount * rate  # captured from enclosing scope
    return convert

gbp_to_usd = make_converter(1.27)
print(gbp_to_usd(100))  # 127.0

# The UnboundLocalError trap:
total = 0
def add_to_total(n):
    # total = total + n  # UnboundLocalError! Python sees assignment → treats as local
    pass

def add_to_total_fixed(n):
    global total  # explicit declaration required
    total = total + n
```

### `__slots__` — Memory Optimization

```python
# Normal classes store attributes in a __dict__ (expensive for millions of objects)
class Transaction:
    def __init__(self, id, amount, currency):
        self.id = id
        self.amount = amount
        self.currency = currency

# With __slots__ — no __dict__, fixed attributes, ~40% less memory
class TransactionOptimized:
    __slots__ = ('id', 'amount', 'currency')

    def __init__(self, id, amount, currency):
        self.id = id
        self.amount = amount
        self.currency = currency

# When processing millions of transaction records, this matters
import sys
t1 = Transaction("TXN-001", 100, "GBP")
t2 = TransactionOptimized("TXN-001", 100, "GBP")
print(sys.getsizeof(t1.__dict__))  # ~104 bytes for the dict alone
# t2 has no __dict__ — significant savings at scale
```

---

## 8. Common Interview Questions

### Q1: "What happens when you do `a = b = []`?"

```python
a = b = []
a.append(1)
print(b)  # [1] — same object, both names bound to it

# Different from:
a = []
b = []  # two separate empty lists
a.append(1)
print(b)  # [] — independent objects
```

### Q2: "Explain the output"

```python
def f(x, cache={}):
    if x not in cache:
        cache[x] = x ** 2
    return cache[x]

print(f(4))  # 16
print(f(4))  # 16 (from cache — same dict object persists)
print(f.__defaults__)  # ({4: 16},) — the cache survives between calls
```

### Q3: "What's wrong with this payment processor?"

```python
# Bug: floating point accumulation in a daily settlement batch
def settle_batch(transactions):
    total = 0  # should be Decimal("0")
    for txn in transactions:
        total += txn['amount']  # if amount is float → accumulating error
    return total

# After 1M transactions of £0.01 each:
# Expected: £10,000.00
# Got:      £9,999.999999999831  ← real money lost/gained

# Fix:
from decimal import Decimal
def settle_batch_safe(transactions):
    total = Decimal("0")
    for txn in transactions:
        total += Decimal(str(txn['amount']))
    return total
```

### Q4: "Why does this function behave unexpectedly?"

```python
def create_accounts(names, accounts=[]):
    for name in names:
        accounts.append({"name": name, "balance": 0})
    return accounts

batch1 = create_accounts(["Alice", "Bob"])
batch2 = create_accounts(["Charlie"])  # Has Alice and Bob too!
print(len(batch2))  # 3, not 1

# Answer: mutable default argument. The list persists across calls.
```

### Q5: "When would `is` give you a wrong result with `==`?"

```python
a = 1000
b = 1000
print(a == b)  # True — same value
print(a is b)  # False — different objects (outside interning range)

# In a real system:
response_code = int(api_response.status)  # 404
if response_code is 404:    # UNRELIABLE — may fail
    handle_not_found()
if response_code == 404:    # CORRECT — always works
    handle_not_found()
```

### Q6: "How would you make an immutable configuration object?"

```python
# Option 1: NamedTuple
from typing import NamedTuple
from decimal import Decimal

class PaymentConfig(NamedTuple):
    gateway: str
    max_amount: Decimal
    currency: str
    retry_limit: int

config = PaymentConfig("stripe", Decimal("10000.00"), "GBP", 3)
# config.gateway = "paypal"  # AttributeError — immutable

# Option 2: Frozen dataclass (more flexible)
from dataclasses import dataclass

@dataclass(frozen=True)
class PaymentConfig:
    gateway: str
    max_amount: Decimal
    currency: str
    retry_limit: int = 3

# Option 3: MappingProxyType for dict-like configs
from types import MappingProxyType
_config = {"gateway": "stripe", "max_amount": Decimal("10000")}
config = MappingProxyType(_config)
# config["gateway"] = "paypal"  # TypeError
```

---

## Key Takeaways

1. **Variables are names, not boxes.** They reference objects on the heap. Reassignment rebinds the name; it doesn't mutate the object.

2. **Never use `float` for money.** Use `Decimal` constructed from strings. This isn't optional in fintech — it's a compliance issue.

3. **Mutable defaults are shared.** Always use `None` as a sentinel for mutable default arguments.

4. **`is` is for identity, `==` is for equality.** Only use `is` for `None` checks and sentinel comparisons.

5. **Shallow copy ≠ deep copy.** When you have nested mutable structures (common in trade/order objects), only `deepcopy` gives you full isolation.

6. **Type hints don't enforce — they document.** Combine them with `mypy` in CI to catch type bugs before production.

7. **Python interns small integers and some strings.** Never rely on this — it's a CPython implementation detail, not a language guarantee.
