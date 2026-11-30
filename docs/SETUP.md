# Extension components (Sigma editor)

Everything the extension needs, in the order to create it. The Sigma editor generates `plugin-manifest.json` from these. API names carry the extension namespace prefix `payme__`.

## 1. Org variables (Custom Properties)

| API name | Type | Value |
|---|---|---|
| `payme__payme_env` | text | `sandbox` or `live` |
| `payme__payme_callback_url` | text | The REST API URL of `payme_callback` with its zapikey (see step 5) |
| `payme__payme_partner_key` | text | Optional. Only for PayMe platform partners: used for lists and reconciliation |
| `payme__payme_default_currency` | text | Optional, default `ILS` |
| `payme__payme_language` | text | Optional, PayMe page language `en` / `he`, default `en` |

## 2. Fields on standard modules

| Module | Label | API name | Type |
|---|---|---|---|
| Accounts | PayMe Seller ID | `payme__PayMe_Seller_ID` | text (the seller's MPL key from PayMe) |
| Accounts | PayMe KYC Status | `payme__PayMe_KYC_Status` | picklist: `pending`, `approved`, `rejected` |
| Contacts | PayMe Buyer Key | `payme__PayMe_Buyer_Key` | text (saved-card token, written by `payme_callback`) |
| Deals | PayMe Sale ID | `payme__PayMe_Sale_ID` | text |
| Deals | PayMe Sale URL | `payme__PayMe_Sale_URL` | website |
| Deals | PayMe Status | `payme__PayMe_Status` | picklist: `initial`, `paid`, `partially_refunded`, `refunded`, `failed`, `authorized`, `chargeback` |
| Deals | PayMe Transaction ID | `payme__PayMe_Transaction_ID` | text |
| Deals | PayMe Seller ID | `payme__PayMe_Seller_ID` | text (the seller that was charged) |
| Deals | PayMe Currency | `payme__PayMe_Currency` | picklist: `ILS`, `USD`, `EUR`, `GBP` (used only when the record has no Zoho currency) |
| Invoices | PayMe Sale ID / Sale URL / Status / Transaction ID / Currency | as on Deals | as on Deals |

## 3. Custom modules

| Module | Fields |
|---|---|
| `payme__PayMe_Sellers` | `Name`, `payme__PayMe_Seller_ID` (text), `payme__KYC_Status` (picklist as on Accounts) |
| `payme__PayMe_Transactions` | `Name`, `payme__PayMe_Sale_ID` (text), `payme__Amount` (decimal), `payme__Status` (picklist as PayMe Status), `payme__Transaction_Date` (date), `payme__Transaction_Deal` (text: `Deals/<id>` or `Invoices/<id>`) |
| `payme__PayMe_Subscriptions` | `Name`, `payme__Sub_PayMe_ID` (text), `payme__Amount` (decimal), `payme__Status` (picklist: `initial`, `active`, `paused`, `failed`, `cancelled`, `completed`), `payme__Next_Payment_Date` (date), `payme__Subscription_Deal` (text: `Deals/<id>` or `Invoices/<id>`) |

## 4. Functions and buttons

| Function (file) | Type | Argument | Button / use |
|---|---|---|---|
| `btn_send_payme_link` | button | `deal` (map) | Deals → "Send PayMe Payment Link" |
| `btn_charge_saved_card` | button | `deal` | Deals → "Charge Saved Card" |
| `btn_refund_payme_deal` | button | `deal` | Deals → "Refund PayMe Payment" |
| `btn_create_subscription_deal` | button | `deal` | Deals → "Create Subscription" |
| `payme_create_sale_invoice` | button | `invoice` (map) | Invoices → "Send PayMe Payment Link" |
| `payme_charge_token_invoice` | button | `invoice` | Invoices → "Charge Saved Card" |
| `payme_refund_invoice` | button | `invoice` | Invoices → "Refund PayMe Payment" |
| `payme_create_subscription_invoice` | button | `invoice` | Invoices → "Create Subscription" |
| `payme_callback` | standalone, **REST API** | `crmAPIRequest` (map) | PayMe's sale / subscription callback |
| `payme_reconciliation` | standalone | none | Schedule: daily 02:00 |
| `payme_get_transactions` | standalone | `dealId` (int, unused) | Widget → Recent Transactions |
| `payme_get_subscriptions` | standalone | `dealId` (int, unused) | Manual / schedule as needed |
| `payme_get_sellers` | standalone | none | KYC sync (manual / schedule) |
| `payme_test_connection` | standalone | none | Widget → Test Connection |
| `payme_oninstallation` | on-install | none | Install / upgrade hook |

## 5. Webhook

1. Developer Hub → Functions → `payme_callback` → **REST API** → enable **API Key** → copy the URL. It looks like `https://www.zohoapis.com/crm/v2/functions/payme__payme_callback/actions/execute?auth_type=apikey&zapikey=…`.
2. Put it in `payme__payme_callback_url`. The payment-link, charge and subscription functions send it to PayMe as `sale_callback_url` / `sub_callback_url`.

## 6. Settings widget

Settings location → `app/widget.html` (the `zet pack` zip). It shows the org variables, a webhook setup guide, Test Connection, and Recent Transactions.
