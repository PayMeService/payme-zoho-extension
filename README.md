# PayMe Payments for Zoho CRM

A Zoho CRM extension (Sigma) that lets a business take payments with [PayMe](https://www.payme.io) from its CRM:

- **Payment links.** Deals and Invoices get a "Send PayMe Payment Link" button that creates a sale on PayMe's hosted payment page.
- **Saved cards.** The card of a customer who paid once is kept as a PayMe token, and "Charge Saved Card" charges it again with no customer present.
- **Refunds and subscriptions.** Full refunds, and monthly subscriptions with a signup link.
- **Status sync.** PayMe's callback updates the record's *PayMe Status*. A daily reconciliation catches anything missed, including refunds and chargebacks made outside CRM.
- **Seller KYC sync.** Accounts show their PayMe seller's KYC status.

> For **Zoho Books** invoices, PayMe is a custom payment gateway that runs on PayMe's side. It needs no extension code: see [Zoho Books](#zoho-books) below.

## How it talks to PayMe

The extension is a plain client of the [public PayMe API](https://docs.payme.io). There is no middleware service.

| Who | Credential | Where it lives |
|---|---|---|
| A seller (most businesses) | The seller's **MPL key** (`seller_payme_id`) | The *PayMe Seller ID* field on each **Account**. A record is paid to its Account's seller. |
| A PayMe platform partner with many sellers | The partner key (`payme_client_key`) | Org variable `payme__payme_partner_key`. It's used only by the list and reconciliation functions; payments still use each Account's seller key. |

A seller key can create and refund that seller's own sales only, and read only its own data.

| Function | PayMe API |
|---|---|
| Payment link, saved-card charge | `generate-sale` (with `buyer_key` for a saved card) |
| Refund | `refund-sale` |
| Subscription | `generate-subscription`, `get-subscriptions` |
| Status after a callback, reconciliation, Recent Transactions | `get-sales` |
| KYC sync, Test Connection | `get-sellers` |

Environment: `payme__payme_env` = `sandbox` (`https://sandbox.payme.io/api`) or `live` (`https://live.payme.io/api`).

### Callbacks

PayMe posts sale and subscription callbacks to the `payme_callback` REST function. Its URL, including its zapikey, goes in `payme__payme_callback_url`. The body is treated as a hint only:

- The status is re-read from PayMe with the seller key stored on the org's **own** record, so a forged callback can't set a status PayMe doesn't report.
- The saved-card token (`buyer_key`) arrives only in the callback. It is stored on the Contact only when PayMe confirms the sale is `completed`. A `buyer_key` can only be charged together with that seller's own key.

Without the webhook, statuses still update at the daily reconciliation (02:00).

## Repository layout

```
functions/        Deluge functions, one file per function, named as in the extension
app/              settings widget (widget.html) + translations (en, he)
server/           zet dev server for the widget (npm start → https://127.0.0.1:5000)
scripts/          generate-record-functions.py: builds the Deal/Invoice button pairs from one template
docs/SETUP.md     every component to create in the Sigma editor (org variables, fields, modules, buttons, schedule)
```

The Deal and Invoice button functions are **generated**. Edit `scripts/generate-record-functions.py`, run it, and commit both the script and the regenerated `functions/*.dg`:

```bash
python3 scripts/generate-record-functions.py
```

## Install / develop

1. Create the components listed in [docs/SETUP.md](docs/SETUP.md) in the Sigma editor, and paste each `functions/*.dg` file into the function with the same name.
2. Widget development:
   - Put a self-signed `key.pem` / `cert.pem` in the repo root (git-ignored).
   - Run `npm install && npm start`, and allow `https://127.0.0.1:5000` in the browser.
   - Publish with `zet pack` (upload the zip as the settings widget).
3. Test in a sandbox CRM org:
   - Set `payme__payme_env=sandbox`, set up the webhook, and add a sandbox seller's MPL key on an Account.
   - Run Test Connection.
   - On a Deal: send a link → pay with a test card → the status becomes `paid` → charge the saved card → refund.

## Zoho Books

For Zoho Books, PayMe is a **custom payment gateway connector** hosted by PayMe (signed requests from Books, hosted payment page, signed result back). A merchant sets it up in Books → Settings → Online Payments → PayMe with two values from PayMe: the **Account ID** (their MPL key) and a **Sign Key**. There's nothing to install from this repo.

## Security

- No PayMe secret is in this code. The seller key is per Account; the optional partner key is an org variable visible to CRM admins only.
- Card details are typed only on PayMe's hosted page (`*.payme.io`) and never reach Zoho.
- Report security issues to PayMe, not as public issues.
