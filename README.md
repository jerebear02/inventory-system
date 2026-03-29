# StockOS — Inventory Management System

A Django inventory management system demonstrating advanced SQL, complex ORM queries, multi-stage migrations, and a custom management command for seeding data.

## Advanced Django/SQL Concepts Demonstrated

| Concept | Where |
|---|---|
| Self-referential ForeignKey | `Category` model — subcategories |
| Custom QuerySet managers | `ProductQuerySet`, `StockMovementQuerySet` |
| `select_related` / `prefetch_related` | Dashboard and product detail views |
| Complex annotations with `F()`, `ExpressionWrapper` | Inventory value calculation |
| Multi-filter aggregations with `Case/When` | Stock movement summary |
| Raw SQL window functions | 30-day stock trend with running total |
| 3 staged migrations | Initial schema → barcode field → data migration |
| `RunPython` data migration | Auto-seeds categories on deploy |
| Custom management command | `python manage.py seed_demo_data` |
| 15+ database indexes | On all FK columns and frequently queried fields |

## Setup

```bash
git clone <your-repo-url>
cd inventory-system
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo_data
python manage.py createsuperuser
python manage.py runserver
```

Open `http://localhost:8000`

## Project Structure

```
inventory-system/
├── manage.py
├── requirements.txt
├── inventoryapp/
│   ├── settings.py
│   └── urls.py
└── inventory/
    ├── models.py          # 6 models, custom QuerySets, 15+ indexes
    ├── views.py           # Advanced ORM, raw SQL window functions
    ├── forms.py
    ├── urls.py
    ├── admin.py           # Inline admin, custom display columns
    ├── migrations/
    │   ├── 0001_initial.py
    │   ├── 0002_add_barcode.py   ← schema evolution
    │   └── 0003_seed_categories.py  ← RunPython data migration
    ├── management/
    │   └── commands/
    │       └── seed_demo_data.py
    └── templates/inventory/
        ├── base.html
        ├── dashboard.html
        ├── product_list.html
        ├── product_detail.html
        ├── movements.html
        ├── suppliers.html
        └── purchase_orders.html
```

## Tech Stack

Python · Django · SQLite · Vanilla HTML/CSS
