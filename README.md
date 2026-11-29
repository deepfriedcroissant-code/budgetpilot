# BudgetPilot — PayPal AI Hackathon

AI-assisted budget shopping demo. **Current state:** mock request parser and mock checkout; no API keys or real payments required.

## Quick start

```bash
pip install -r requirements.txt
streamlit run app.py
```

Or run `python main.py` for a command-line demonstration.

## Team and contributions

BudgetPilot was built collaboratively. The responsibilities below reflect the original team workstreams and the contributions visible in the GitHub branches, pull requests, and integration notes. Later integration and release work should not be mistaken for sole authorship of the underlying team components.

| Team member | GitHub | Responsibilities and contributions |
| --- | --- | --- |
| **Michael Salim** — project integration lead | [@deepfriedcroissant-code](https://github.com/deepfriedcroissant-code) | Project setup and coordination; integration of team modules into `app.py`; shared application state, end-to-end orchestration, checkout-return verification, pending-payment reconciliation, final UI improvements, tests, documentation and release preparation. |
| **Brigitte Au** — AI/request input | [@brigitteau](https://github.com/brigitteau) | Google Gemini natural-language request parsing (`parser.py`) and Streamlit request-input component (`ui/request_input.py`), including example requests and parser integration. |
| **Chenfei** — validation and request feedback | [@iamcfz](https://github.com/iamcfz) | User-request validation (`validator.py`), parser/validation testing, and request-feedback handling and scenarios (integrated as `ui/request_feedback.py`). |
| **Yashmit Sai Katakam** — optimization and shopping cart | [@Yashmit11](https://github.com/Yashmit11) | Budget- and stock-aware recommendation/quantity optimizer (`optimizer.py`); interactive cart editing (`ui/cart_display.py`); cart totals, quantity constraints, budget feedback, and workflow tests. |
| **Andrew** — PayPal payments | [@andreww-ww](https://github.com/andreww-ww) | PayPal Sandbox Orders API integration (`paypal_api.py`), cart approval and checkout UI (`ui/checkout.py`), and payment-validation groundwork. |
| **Set Moe** — catalog and product presentation | *GitHub username not verified from commit metadata* | Creation of the 46-product catalog and catalog loader (`data/products.json`, `catalog.py`), plus the product-display interface (`ui/product_display.py`) and associated work. |

**Attribution note:** Set Moe's commits are attributed to the name “Set Moe” but do not resolve to a GitHub account in the available repository metadata. A profile link can be added once the correct handle is confirmed. Some final hardening, integration and tests were performed after teammates' components were combined; the table distinguishes initial component ownership from integration work.

## Shared contracts (agree before changing)

- `parse_request(message: str) -> dict`: `{budget: float, people: int, categories: list[str], priority: str}`
- `recommend_cart(request: dict, catalog: dict) -> list[dict]`: each item `{id: str, quantity: int}`
- `calculate_total(cart, catalog) -> Decimal`: validated total using trusted catalog prices
- `create_order(approved_cart, catalog) -> dict`: `{order_id, status, total, approval_url}`

Never accept LLM-provided prices for payment. Recompute totals from the trusted catalog. Require explicit approval before checkout.

## Collaboration

Use `feature/llm`, `feature/optimizer`, `feature/paypal`, `feature/integration`, `feature/frontend`, `feature/testing` branches. Open pull requests; avoid committing to `main` directly. Never commit secrets.

## Timeline

- Oct 14–20: agree contracts, mock modules, credentials
- Oct 21–27: AI parser, optimizer, frontend; PayPal standalone test
- Oct 28–Nov 3: integration and end-to-end sandbox checkout
- Nov 4–11: testing, demo, documentation and submission
