E-Commerce Marketing Funnel & Conversion Analysis - Synthetic Practice Dataset

Files:
- customers.csv: 10,000 customers
- sessions.csv: 20,000 website sessions
- events.csv: 100,000+ clickstream events
- orders.csv: successful purchases only; payment_status is Success
- products.csv: 100 products

Important:
1. This is synthetic practice data, not real company data.
2. Join keys:
   customers.customer_id -> sessions.customer_id
   sessions.session_id -> events.session_id
   sessions.session_id -> orders.session_id
   products.product_id -> events.product_id / orders.product_id
3. Event names include page_view, category_view, product_view, search, add_to_cart, begin_checkout, payment, purchase.
4. Funnel counts should use DISTINCT session_id, not raw event row counts.
5. The data includes a designed pattern where mobile checkout sessions with baskets below ₹499 have lower purchase completion. Test this with SQL; do not assume the exact percentage before calculating it.
6. Orders table contains successful purchases only. Payment attempts and failures are represented in events; a payment event without a following purchase can be treated as an unsuccessful payment attempt for this exercise.
7. Shipping is ₹49 when basket subtotal is below ₹499, otherwise free. Discounts may apply.
