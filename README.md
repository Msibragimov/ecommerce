# Django E-Commerce Store

> 📦 **Archived early project (2022)** — preserved as part of my learning timeline.

A multi-app **Django + PostgreSQL** online store featuring hierarchical product categories, authenticated & guest cart checkout, physical vs. digital shipping rules, and a contact inquiry form.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-3.2-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)

## Features

- **`store` app**:
  - Recursive self-referencing `Category` hierarchy (`parent -> children`) rendered with full breadcrumb paths.
  - `Product` catalog supporting both physical and `digital` goods (`Order.shipping` checks automatically whether shipping address capture is needed).
  - AJAX cart updates (`updateItem` JSON endpoint) backed by `Order` & `OrderItem` models, plus guest & logged-in checkout (`processOrder` + `ShippingAddress`).
- **`account` app**: User registration, login, and logout flows with custom `RegistrationForm` / `UserForm` and Django messages.
- **`contact` app**: Customer contact form persisted to the database.

## Getting Started

```bash
pip install -r requirements.txt

# Configure environment variables (SECRET_KEY, DEBUG, PostgreSQL credentials)
cp .env.example .env

python manage.py migrate
python manage.py runserver
```

---

Part of [Muhammadsaid Ibragimov's portfolio](https://msibragimov.github.io)
