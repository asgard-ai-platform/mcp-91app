# MCP 91APP

[![PyPI version](https://img.shields.io/pypi/v/mcp-91app)](https://pypi.org/project/mcp-91app/)
[![Python versions](https://img.shields.io/pypi/pyversions/mcp-91app)](https://pypi.org/project/mcp-91app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/asgard-ai-platform/mcp-91app)](https://github.com/asgard-ai-platform/mcp-91app/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/asgard-ai-platform/mcp-91app)](https://github.com/asgard-ai-platform/mcp-91app/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/asgard-ai-platform/mcp-91app)](https://github.com/asgard-ai-platform/mcp-91app/commits/main)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io/)

[繁體中文](README.zh-TW.md)

MCP Server for **91app Admin API** — query-only tools for e-commerce operations.

## What This Does

- **103 query-only tools** across 16 API categories and 4 authentication methods, covering orders, delivery, products, promotions, POS, invoices, IMS (brand and channel), payments and members
- **MCP server** over stdio, built for Claude Code, Claude Cowork and any MCP-compatible client
- All 91app Admin APIs use **POST** with a JSON body, even for read/query operations; the tools hide that behind plain query parameters

## Quick Start

### Install

```bash
pip install git+https://github.com/asgard-ai-platform/mcp-91app.git
```

mcp-91app is not published on PyPI yet, so install it from GitHub. To work from source instead:

```bash
git clone https://github.com/asgard-ai-platform/mcp-91app.git
cd mcp-91app
pip install -e .
cp .env.example .env
# Fill in your 91app API key and shop ID
python mcp_server.py
```

### Use with Claude Code

```bash
claude mcp add --transport stdio 91app -e APP_91APP_API_KEY=your-api-key -e APP_91APP_BASE_URL=https://api.91app.com -e APP_91APP_SHOP_ID=your-shop-id -- mcp-91app
```

If you clone the repo locally, the `.mcp.json` config is auto-detected by Claude Code.

### Use with Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "91app": {
      "command": "mcp-91app",
      "env": {
        "APP_91APP_API_KEY": "your-api-key",
        "APP_91APP_BASE_URL": "https://api.91app.com",
        "APP_91APP_SHOP_ID": "your-shop-id"
      }
    }
  }
}
```

## Tools (103)

### Order (13)

| Tool | Description |
|------|-------------|
| `get_order_list` | Query orders by date range (max 7 days), status and delivery method |
| `get_order_detail` | Get full order details by TGCode/TMCode, optionally a sub-order by TSCode |
| `get_return_order_list` | Query return orders by date range (max 7 days) and status |
| `get_return_order_detail` | Get return order details |
| `get_exchange_order_list` | Query exchange orders by date range (max 7 days) and status |
| `get_exchange_order_detail` | Get exchange order details (items, return method, new shipment) |
| `get_recharge_receipt` | Get one recharge receipt (amount, payment status, original order) |
| `get_recharge_receipt_list` | Query recharge receipts by date range (max 7 days) |
| `get_not_issue_invoice_order` | Get carrier data for an order that has no invoice issued yet (e-invoice integration) |
| `get_not_issue_invoice_order_list` | List carrier data for orders without an issued invoice |
| `get_shipping_processing_list` | List orders in shipping processing, for monitoring pending shipments |
| `get_regular_order_sequence` | Get installment info of a recurring-purchase order (schedule, amount, status) |
| `get_third_party_payment_info` | Get third-party payment info of an order (method, transaction number, status) |

### Delivery (12)

| Tool | Description |
|------|-------------|
| `get_shipping_order` | Get shipping order details |
| `get_shipping_countries` | List shipping countries of the configured delivery methods |
| `get_cross_border_shipping_invoices` | List download links of cross-border shipping invoices |
| `get_logistics_booking_note` | Get the 91APP logistics center home-delivery booking note (PDF/label) |
| `get_logistics_return_shipping` | Get the shipping history of a 91APP logistics center home-delivery return |
| `get_seven_eleven_label_pdf` | Get the 7-ELEVEN store-pickup label PDF |
| `get_family_store_label` | Get FamilyMart store-pickup label print info |
| `get_family_store_freezer_label` | Get FamilyMart frozen store-pickup label print info |
| `get_hilife_store_label` | Get Hi-Life store-pickup label print info |
| `get_okmart_store_label` | Get OK mart store-pickup label print info |
| `get_dispatch_order` | Get one dispatch (transfer) order, including source/target warehouses and items |
| `get_dispatch_order_list` | List dispatch orders by date range |

### Product (14)

| Tool | Description |
|------|-------------|
| `get_product_list` | Query the product (SalePage) SKU list by date, on/off-shelf status and shop category |
| `get_product_detail` | Get full details of one product |
| `get_product_stock` | Query stock of all SKUs of a product, or of a single SKU |
| `get_shop_categories` | Get the shop's custom categories |
| `get_category_tree` | Get the 91app system category tree |
| `get_shop_payment_methods` | List enabled payment methods |
| `get_shop_shipping_methods` | List enabled shipping methods |
| `get_shop_category_detail` | Get category details (name, order, parent, image) |
| `get_gift_list` | List all gifts created in the shop |
| `get_gift_detail` | Get gift details |
| `get_gift_add_in_salepages` | List the SalePages a gift has been added to |
| `get_gifts_by_salepage` | List the gifts attached to a SalePage |
| `get_sale_product_tag` | Get the tags of a SalePage |
| `get_spec_sheet` | Get the spec sheet of a SalePage (size, material, etc.) |

### Promotion (9)

| Tool | Description |
|------|-------------|
| `get_promotions` | Query promotions by time range, status and type |
| `get_promotion_detail` | Get full promotion details (rules, thresholds, scope, gifts) |
| `get_promotion_salepages` | Get products (SalePages) in a promotion |
| `get_promotion_category_ids` | Get category IDs a promotion applies to |
| `get_promotion_addons_salepages` | Get the add-on products of a promotion |
| `get_promotion_gifts` | Get the gifts of a promotion |
| `get_promotion_must_salepages` | Get the must-buy products of a promotion |
| `get_promotion_registers` | Get the registration list of a registration-type promotion |
| `get_custom_ranking_salepage` | Get the custom product ordering inside a promotion |

### Location (2)

| Tool | Description |
|------|-------------|
| `get_app_referee` | Get store referee info (name, store, referral code) |
| `get_frontline_cellphone` | Get the member phone number entered by store staff (POS scenarios) |

### Multilingual (1)

| Tool | Description |
|------|-------------|
| `get_multilingual_content` | Get translations of a given content in each language |

### POS (6)

| Tool | Description |
|------|-------------|
| `get_pos_member_info` | Get POS member profile (name, tier, birthday, cumulative spend) |
| `get_pos_member_coupon` | List coupons held by a member |
| `get_pos_member_point` | Get member points, including points about to expire |
| `get_pos_order_list` | List offline POS transactions by date range |
| `get_pos_order_summary` | Get the summary of one POS transaction |
| `get_pos_actions` | Get POS operation records (order creation, redemption, returns, etc.) |

### Invoice (7)

| Tool | Description |
|------|-------------|
| `get_sales_order_final_list` | List main-order carrier data for e-invoice integration |
| `get_shipping_fail_fee_list` | List carrier data of shipping-fee invoices caused by uncollected parcels |
| `get_sales_order_fee_refund` | Get shipping-fee refund details |
| `get_sales_order_fee_refund_list` | List shipping-fee refunds by date range |
| `get_sales_order_refund` | Get order refund details, including shipping fee |
| `get_sales_order_refund_list` | List order refunds, including shipping fee, by date range |
| `get_my_invoice_sales_order` | Get invoice details of a Malaysian order |

### IMS Brand (11)

| Tool | Description |
|------|-------------|
| `get_ims_brand_orders` | List IMS brand orders |
| `get_ims_brand_order` | Get one IMS brand order |
| `get_ims_brand_fulfillment_list` | List IMS brand fulfillment orders |
| `get_ims_brand_fulfillment` | Get one IMS brand fulfillment order |
| `get_ims_brand_return_orders` | List IMS brand return orders |
| `get_ims_brand_return_order` | Get one IMS brand return order |
| `get_ims_brand_sku_available_qtys` | List sellable quantity per SKU |
| `get_ims_brand_warehouse_stocks` | List stock per SKU of a warehouse |
| `get_ims_brand_warehouse_calculate_rule` | Get the stock calculation rule of a warehouse |
| `get_ims_brand_warehouse_reserved_qtys` | Get reserved stock per SKU of a warehouse |
| `get_ims_brand_warehouses` | List IMS brand warehouses |

### IMS Channel (9)

| Tool | Description |
|------|-------------|
| `get_ims_channel_products` | List IMS channel products |
| `get_ims_channel_salepages` | List IMS channel SalePages |
| `get_ims_channel_salepage` | Get one IMS channel SalePage |
| `get_ims_channel_fulfillment_list` | List IMS channel fulfillment orders |
| `get_ims_channel_fulfillment` | Get one IMS channel fulfillment order |
| `get_ims_channel_reverse_fulfillment_list` | List IMS channel reverse fulfillment (return-to-stock) orders |
| `get_ims_channel_reverse_fulfillment` | Get one IMS channel reverse fulfillment order |
| `get_ims_channel_proposals` | List IMS channel proposals (stock-in/return requests to the brand) |
| `get_ims_channel_proposal` | Get one IMS channel proposal |

### Payment (11)

| Tool | Description |
|------|-------------|
| `get_payment_trade` | Get one payment trade (amount, status, method) |
| `get_payment_trade_record` | Get the status-change history of a trade |
| `get_stored_value_account` | Get stored-value account info |
| `get_stored_value_account_detail` | Get stored-value account details (balance breakdown, expiry) |
| `get_stored_value_transactions` | List stored-value transactions |
| `get_stored_value_withdrawals` | List stored-value withdrawal requests |
| `get_stored_value_withdrawal_records` | Get the status history of a withdrawal request |
| `verify_promotion_bin_code` | Verify whether a credit card BIN code qualifies for a promotion |
| `get_ledger_request` | Get ledger transaction info |
| `get_payment_methods` | List payment methods bound by a shop member |
| `get_payment_method_by_token` | Get a bound payment method by its binding token |

### Member (8)

| Tool | Description |
|------|-------------|
| `get_members` | Query members by phone, email or member ID |
| `query_members` | Advanced multi-condition member query |
| `get_tag_keys` | Batch query the tags inside a tag group |
| `get_tag_key` | Get one tag's details |
| `get_member_collections` | List member collections (offset pagination) |
| `get_member_collections_cursor` | List member collections (cursor pagination) |
| `get_member_collection` | Get one member collection |
| `get_member_collection_histories` | Get the change history of a member collection |

## Configuration

| Variable | Required | Description |
|---|---|---|
| `APP_91APP_API_KEY` | ✅ | API key from 91APP OMNI admin panel |
| `APP_91APP_BASE_URL` | ✅ | e.g., `https://api.91app.com` |
| `APP_91APP_SHOP_ID` | Recommended | Default ShopId (used when not passed explicitly) |

The code reads these additional variables for the other authentication methods (see `.env.example`): `APP_91APP_N1_API_KEY`, `APP_91APP_IMS_BASE_URL` (IMS tools, n1-api-key), `APP_91APP_HMAC_SECRET`, `APP_91APP_PAYMENTS_BASE_URL` (payment tools, HMAC), `APP_91APP_NY_API_TOKEN`, `APP_91APP_MEMBER_BASE_URL` (member tools, ny-api-token).

## Architecture Notes

- All 91app Admin APIs use **POST** with JSON body — even read/query operations
- Auth: `x-api-key` header
- Response envelope: `{"Status": "Success"|"Error", "Data": ..., "ErrorMessage": ""}`
- `get_shipping_order` and `get_order_detail` return PII (receiver name, phone, address)

## Testing

```bash
# Verify connection
python scripts/auth/test_connection.py

# Run all tool tests
python tests/test_all_tools.py
```

## API Specification

- Full endpoint inventory: [`_spec/api-tools-list.md`](./_spec/api-tools-list.md)
- Machine-readable manifest: [`_spec/tool-manifest.json`](./_spec/tool-manifest.json)
- Official docs: https://developer.91app.com/zh-tw/

## License

MIT
