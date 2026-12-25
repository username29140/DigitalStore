# DigitalStore

Student ID 73703  
Partner ID 73703

[Live application](https://digitalstore-production-99b4c0f3.up.railway.app) · [Partner application](https://techstore-production-0f8b59f7.up.railway.app) · [Partner repository](https://github.com/vistula-team-project-73703/TechStore)

DigitalStore lets users add, view, edit and delete electronics in its own SQLite database. The Flask backend requests products from TechStore through its REST API and displays them in a separate table. If the partner API is offline, local products are still available.

## REST API

`GET /api/products` returns only local products. Prices are in PLN.

```bash
curl https://digitalstore-production-99b4c0f3.up.railway.app/api/products
```

Example response after adding a product

```json
[{"id": 1, "name": "Headphones", "price": 199.0}]
```

## Architecture

```mermaid
flowchart LR
    TDB[(tech.db)] <--> T[TechStore]
    T -->|GET /api/products| D[DigitalStore]
    D -->|GET /api/products| T
    D <--> DDB[(digital.db)]
```

## Local setup

Use Python 3.10 or later. Download both repositories. Open a separate terminal in each project folder and run the following commands in both terminals.

```bash
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5002/ and add a product in each store. Refresh the pages to see both lists.

## Screenshot

![Local and external products](screenshot.png)
