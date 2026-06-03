## /fix baseline (orders.py)

- Inconsistent method naming (`get_stock` vs `updateStock`) suggests a likely API mismatch that can raise `AttributeError` at runtime.
- Missing validation for `quantity` allows zero or negative values, which can produce invalid totals and incorrectly increase stock.
- Missing bounds validation for `coupon_percent` allows invalid discount inputs (for example, values greater than 100) that can create negative totals.
- Hard-coded unit price (`base = 9.99`) ignores item-specific pricing and can produce incorrect totals for most products.
- Hard-coded tax multiplier (`1.07`) uses a magic number that reduces maintainability and can apply the wrong tax rate across contexts.
- Float-based currency arithmetic can introduce rounding errors in financial calculations.
- Returning `None` for insufficient stock is an ambiguous failure signal that does not communicate a clear reason.
- Reliance on global `inv` state reduces testability and makes behavior harder to control in tests.
