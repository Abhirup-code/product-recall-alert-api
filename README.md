# Product Recall Alert API

A REST API that lets users register products they sell or own and checks them against U.S. Consumer Product Safety Commission (CPSC) recalls.

Built with Python and FastAPI. Recall data comes from the public CPSC Recalls API (https://www.saferproducts.gov/RestWebServices/Recall).

## Team

| Team Member | Part |
|---|---|
| Sneha (Member 1) | Products: product model, storage, CRUD |
| Abhirup (Member 2) | CPSC integration: recall model, CPSC client, caching, recall search |
| Swathi (Member 3) | Matching and alerts: product recalls, alerts |

## How to run

```
git clone https://github.com/Abhirup-code/product-recall-alert-api.git
cd product-recall-alert-api
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Open http://127.0.0.1:8000/docs to try every endpoint.

## Endpoints

| Method | Endpoint | Description | Success | Errors |
|---|---|---|---|---|
| GET | `/` | Welcome message and links to every resource | 200 | |
| POST | `/products` | Register a product | 201 | 400, 409, 415 |
| GET | `/products?category=&brand=&offset=0&limit=20` | List products, filtered and paged | 200 | 400 |
| GET | `/products/{id}` | Get one product | 200 | 404 |
| PUT | `/products/{id}` | Update a product | 200 | 400, 404, 415 |
| DELETE | `/products/{id}` | Delete a product | 200 | 404 |
| GET | `/recalls?query=crib&offset=0&limit=20` | Search CPSC recalls by product name | 200 | 400, 502, 504 |
| GET | `/products/{id}/recalls` | Recalls matching one registered product (name + brand) | 200 | 404, 502, 504 |
| GET | `/alerts` | All registered products that have a matching recall | 200 | 502, 504 |




### Search recalls

`GET /recalls?query=crib&limit=1`

Response `200`:

```json
{
  "query": "crib",
  "total_found": 85,
  "returned": 1,
  "recalls": [
    {
      "recall_id": 10001,
      "recall_number": "25123",
      "title": "Example Crib Recall",
      "date": "2025-06-10",
      "hazard": "Fall hazard",
      "remedy": "Refund",
      "products": ["Baby crib"],
      "manufacturers": ["Example Co."],
      "url": "https://www.cpsc.gov/Recalls/..."
    }
  ]
}
```

(Values above are illustrative; real results come live from CPSC.)

### Recall matching and alerts

Matching searches CPSC by the product's **name**, then keeps only recalls whose manufacturer, product names or title mention the product's **brand**.

`GET /products/1/recalls`

Response `200`:

```json
{
  "product": {"id": 1, "name": "Crib", "brand": "Graco", "category": "Baby", "model_number": "G1"},
  "recalled": true,
  "total_matches": 1,
  "recalls": [ { "recall_number": "25001", "title": "Graco Cribs Recalled Due to Fall Hazard", "...": "..." } ],
  "links": [
    {"rel": "self", "href": "/products/1/recalls"},
    {"rel": "product", "href": "/products/1"},
    {"rel": "alerts", "href": "/alerts"}
  ]
}
```

`GET /alerts`

Response `200`:

```json
{
  "products_checked": 3,
  "products_recalled": 1,
  "alerts": [
    {"product": {"id": 1, "name": "Crib", "brand": "Graco"}, "total_matches": 1, "recalls": ["..."]}
  ]
}
```

(Values above are illustrative; real results come live from CPSC.)

## Errors

All errors return JSON in the form `{"detail": "message"}`.

| Code | When |
|---|---|
| 400 | Wrong format: missing or invalid field, empty name, query shorter than 2 characters, or trying to change a product's ID |
| 404 | Product not found |
| 409 | Product ID already exists |
| 415 | POST or PUT sent without `Content-Type: application/json` |
| 502 | CPSC service is down or returned bad data |
| 504 | CPSC service timed out (15 seconds) |
| 500 | Unexpected server error (returned as JSON, never a crash page) |




## Tests

```
pytest -v
```

The tests fake the CPSC API and keep products in memory, so they run offline and never change `products.json`.

<img width="958" height="521" alt="22 passed" src="https://github.com/user-attachments/assets/2b8b0cc5-00f6-4390-a9a0-f35c8bbc832f" />


## POSTMAN TEST RESULTS

### Search recalls

<img width="1275" height="901" alt="image" src="https://github.com/user-attachments/assets/b1dc3fac-d451-4fcf-a030-e6e5a216b9b4" />


### Next page

<img width="1275" height="901" alt="image" src="https://github.com/user-attachments/assets/9dfc29ce-1fd4-46a6-986a-0610c85b8b9c" />


### Wrong format

<img width="1275" height="901" alt="image" src="https://github.com/user-attachments/assets/040705cf-f445-4b3f-990c-670a5df16287" />


<img width="1275" height="901" alt="image" src="https://github.com/user-attachments/assets/071a236e-617f-4966-a1cd-922912383c28" />


### The PUT fixed

<img width="1275" height="901" alt="image" src="https://github.com/user-attachments/assets/38492068-725d-49f6-a835-34a35afe94b0" />

## MATCHING AND ALERTS TEST RESULTS

### Recalled product: GET /products/10/recalls
<img width="871" height="531" alt="recalled 2" src="https://github.com/user-attachments/assets/727a4c9c-7bad-4642-896d-81ddafd204fa" />

### Product with no recall: GET /products/2/recalls
<img width="845" height="535" alt="get10" src="https://github.com/user-attachments/assets/7c971ba7-9420-4e7c-a058-99fc2b2b2fc9" />
![Uploading recalled 2.png…]()

### Alerts: GET /alerts

<img width="854" height="543" alt="alerts" src="https://github.com/user-attachments/assets/4c3575d0-75a5-49f9-9bb2-0472e012ef1b" />

### Unknown product: GET /products/99/recalls (404)
<img width="835" height="530" alt="404 error" src="https://github.com/user-attachments/assets/31b4a477-60ce-4986-9ff9-3bfafd736c04" />

