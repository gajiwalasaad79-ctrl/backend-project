# Sarees E-commerce Backend (Django + DRF)

Apps: `category`, `product`, `cart`, `order`, `payment`. Token auth.

## Setup

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py makemigrations category product cart order payment
python manage.py migrate
python manage.py createsuperuser
export PAYMENT_WEBHOOK_SECRET=some-long-random-string
python manage.py runserver
```

## API

| Method | URL | Notes |
|---|---|---|
| POST | `/api/auth/register/` | `username, email, password` → token |
| POST | `/api/auth/login/` | `username, password` → token. Send `Authorization: Token <key>` |
| GET/POST | `/api/categories/` | POST staff only. Detail by slug |
| GET/POST | `/api/products/` | Filters: `category, fabric, color, min_price, max_price, in_stock=1, search, ordering` |
| GET | `/api/cart/` | DELETE empties it |
| POST | `/api/cart/items/` | `product_id, quantity` (stock-checked) |
| PATCH/DELETE | `/api/cart/items/<id>/` | `quantity` |
| POST | `/api/orders/checkout/` | `full_name, phone, address_line, city, state, pincode` — reserves stock, empties cart |
| GET | `/api/orders/`, `/api/orders/<id>/` | Own orders only |
| POST | `/api/orders/<id>/cancel/` | Unpaid orders only; restores stock |
| POST | `/api/payments/initiate/` | `order_id, method` (`cod/upi/card/netbanking`) |
| POST | `/api/payments/webhook/` | Gateway → server, header `X-Webhook-Secret`. `gateway_reference, status, transaction_id` |
| GET | `/api/payments/` | Own payments |

## Flow

category → product → cart → checkout (order `pending`) → initiate payment → webhook `success` → order `confirmed`.
COD confirms the order immediately; staff mark the payment paid in admin on delivery.

## Before production

- Set `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=0`, `DJANGO_ALLOWED_HOSTS`; switch to PostgreSQL.
- Replace the webhook shared-secret check with your gateway's signature verification (e.g. Razorpay).
- Add refunds for cancelling paid orders, and order status transitions for shipping (`shipped`, `delivered`).