# MCP 91app

[English](README.md)

**91app Admin API** 的 MCP Server，提供電商營運用的唯讀查詢工具。

## 功能特色

- **103 個唯讀查詢工具**，涵蓋 16 個 API 分類與 4 種驗證方式，包含訂單、物流、商品、促銷、POS、發票、IMS（品牌與通路）、金流與會員
- **MCP server**（stdio），適用於 Claude Code、Claude Cowork 與任何相容 MCP 的 client
- 91app Admin API 一律使用 **POST** 搭配 JSON body（即使是讀取／查詢操作）；這些工具把細節包成一般的查詢參數

## 快速開始

### 安裝

```bash
pip install git+https://github.com/asgard-ai-platform/mcp-91app.git
```

mcp-91app 目前尚未發佈到 PyPI，請從 GitHub 安裝。若要改從原始碼執行：

```bash
git clone https://github.com/asgard-ai-platform/mcp-91app.git
cd mcp-91app
pip install -e .
cp .env.example .env
# Fill in your 91app API key and shop ID
python mcp_server.py
```

### 搭配 Claude Code 使用

```bash
claude mcp add --transport stdio 91app -e APP_91APP_API_KEY=your-api-key -e APP_91APP_BASE_URL=https://api.91app.com -e APP_91APP_SHOP_ID=your-shop-id -- mcp-91app
```

若已在本機 clone 專案，Claude Code 會自動偵測 `.mcp.json` 設定。

### 搭配 Claude Desktop 使用

加入 `claude_desktop_config.json`：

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

## 工具（103）

### 訂單（13）

| 工具 | 說明 |
|------|------|
| `get_order_list` | 依日期範圍（最多 7 天）、狀態與配送方式查詢訂單 |
| `get_order_detail` | 依 TGCode／TMCode 取得完整訂單明細，可再以 TSCode 指定子訂單 |
| `get_return_order_list` | 依日期範圍（最多 7 天）與狀態查詢退貨單 |
| `get_return_order_detail` | 取得退貨單明細 |
| `get_exchange_order_list` | 依日期範圍（最多 7 天）與狀態查詢換貨單 |
| `get_exchange_order_detail` | 取得換貨單明細（商品、退貨方式、新出貨資訊） |
| `get_recharge_receipt` | 取得單筆儲值收據（金額、付款狀態、原始訂單） |
| `get_recharge_receipt_list` | 依日期範圍（最多 7 天）查詢儲值收據 |
| `get_not_issue_invoice_order` | 取得尚未開立發票之訂單的載具資料（電子發票串接用） |
| `get_not_issue_invoice_order_list` | 列出尚未開立發票之訂單的載具資料 |
| `get_shipping_processing_list` | 列出出貨處理中的訂單，用於監控待出貨項目 |
| `get_regular_order_sequence` | 取得定期購訂單的期數資訊（排程、金額、狀態） |
| `get_third_party_payment_info` | 取得訂單的第三方支付資訊（方式、交易編號、狀態） |

### 物流（12）

| 工具 | 說明 |
|------|------|
| `get_shipping_order` | 取得貨運單明細 |
| `get_shipping_countries` | 列出已設定配送方式所支援的配送國家 |
| `get_cross_border_shipping_invoices` | 列出跨境出貨發票的下載連結 |
| `get_logistics_booking_note` | 取得 91APP 物流中心宅配託運單（PDF／標籤） |
| `get_logistics_return_shipping` | 取得 91APP 物流中心宅配退貨的配送紀錄 |
| `get_seven_eleven_label_pdf` | 取得 7-ELEVEN 超商取貨標籤 PDF |
| `get_family_store_label` | 取得全家超商取貨標籤列印資訊 |
| `get_family_store_freezer_label` | 取得全家冷凍超商取貨標籤列印資訊 |
| `get_hilife_store_label` | 取得萊爾富超商取貨標籤列印資訊 |
| `get_okmart_store_label` | 取得 OK mart 超商取貨標籤列印資訊 |
| `get_dispatch_order` | 取得單筆調撥單，含來源／目的倉庫與商品 |
| `get_dispatch_order_list` | 依日期範圍列出調撥單 |

### 商品（14）

| 工具 | 說明 |
|------|------|
| `get_product_list` | 依日期、上下架狀態與商店分類查詢商品（SalePage）SKU 清單 |
| `get_product_detail` | 取得單一商品的完整明細 |
| `get_product_stock` | 查詢商品所有 SKU 或單一 SKU 的庫存 |
| `get_shop_categories` | 取得商店自訂分類 |
| `get_category_tree` | 取得 91app 系統分類樹 |
| `get_shop_payment_methods` | 列出已啟用的付款方式 |
| `get_shop_shipping_methods` | 列出已啟用的配送方式 |
| `get_shop_category_detail` | 取得分類明細（名稱、排序、上層分類、圖片） |
| `get_gift_list` | 列出商店建立的所有贈品 |
| `get_gift_detail` | 取得贈品明細 |
| `get_gift_add_in_salepages` | 列出贈品已加入的 SalePage |
| `get_gifts_by_salepage` | 列出 SalePage 所附的贈品 |
| `get_sale_product_tag` | 取得 SalePage 的標籤 |
| `get_spec_sheet` | 取得 SalePage 的規格表（尺寸、材質等） |

### 促銷（9）

| 工具 | 說明 |
|------|------|
| `get_promotions` | 依時間範圍、狀態與類型查詢促銷活動 |
| `get_promotion_detail` | 取得完整促銷明細（規則、門檻、適用範圍、贈品） |
| `get_promotion_salepages` | 取得促銷活動中的商品（SalePage） |
| `get_promotion_category_ids` | 取得促銷活動適用的分類 ID |
| `get_promotion_addons_salepages` | 取得促銷活動的加購商品 |
| `get_promotion_gifts` | 取得促銷活動的贈品 |
| `get_promotion_must_salepages` | 取得促銷活動的必買商品 |
| `get_promotion_registers` | 取得報名型促銷活動的報名名單 |
| `get_custom_ranking_salepage` | 取得促銷活動內的自訂商品排序 |

### 門市（2）

| 工具 | 說明 |
|------|------|
| `get_app_referee` | 取得門市推薦人資訊（姓名、門市、推薦碼） |
| `get_frontline_cellphone` | 取得門市人員輸入的會員手機號碼（POS 情境） |

### 多語系（1）

| 工具 | 說明 |
|------|------|
| `get_multilingual_content` | 取得指定內容在各語言的翻譯 |

### POS（6）

| 工具 | 說明 |
|------|------|
| `get_pos_member_info` | 取得 POS 會員資料（姓名、等級、生日、累計消費） |
| `get_pos_member_coupon` | 列出會員持有的優惠券 |
| `get_pos_member_point` | 取得會員點數，含即將到期的點數 |
| `get_pos_order_list` | 依日期範圍列出線下 POS 交易 |
| `get_pos_order_summary` | 取得單筆 POS 交易摘要 |
| `get_pos_actions` | 取得 POS 操作紀錄（建單、核銷、退貨等） |

### 發票（7）

| 工具 | 說明 |
|------|------|
| `get_sales_order_final_list` | 列出電子發票串接用的主訂單載具資料 |
| `get_shipping_fail_fee_list` | 列出因包裹未領取而產生之運費發票的載具資料 |
| `get_sales_order_fee_refund` | 取得運費退款明細 |
| `get_sales_order_fee_refund_list` | 依日期範圍列出運費退款 |
| `get_sales_order_refund` | 取得訂單退款明細，含運費 |
| `get_sales_order_refund_list` | 依日期範圍列出訂單退款，含運費 |
| `get_my_invoice_sales_order` | 取得馬來西亞訂單的發票明細 |

### IMS 品牌（11）

| 工具 | 說明 |
|------|------|
| `get_ims_brand_orders` | 列出 IMS 品牌訂單 |
| `get_ims_brand_order` | 取得單筆 IMS 品牌訂單 |
| `get_ims_brand_fulfillment_list` | 列出 IMS 品牌出貨單 |
| `get_ims_brand_fulfillment` | 取得單筆 IMS 品牌出貨單 |
| `get_ims_brand_return_orders` | 列出 IMS 品牌退貨單 |
| `get_ims_brand_return_order` | 取得單筆 IMS 品牌退貨單 |
| `get_ims_brand_sku_available_qtys` | 列出各 SKU 的可售數量 |
| `get_ims_brand_warehouse_stocks` | 列出倉庫內各 SKU 的庫存 |
| `get_ims_brand_warehouse_calculate_rule` | 取得倉庫的庫存計算規則 |
| `get_ims_brand_warehouse_reserved_qtys` | 取得倉庫內各 SKU 的預留庫存 |
| `get_ims_brand_warehouses` | 列出 IMS 品牌倉庫 |

### IMS 通路（9）

| 工具 | 說明 |
|------|------|
| `get_ims_channel_products` | 列出 IMS 通路商品 |
| `get_ims_channel_salepages` | 列出 IMS 通路 SalePage |
| `get_ims_channel_salepage` | 取得單一 IMS 通路 SalePage |
| `get_ims_channel_fulfillment_list` | 列出 IMS 通路出貨單 |
| `get_ims_channel_fulfillment` | 取得單筆 IMS 通路出貨單 |
| `get_ims_channel_reverse_fulfillment_list` | 列出 IMS 通路逆向出貨（退回入庫）單 |
| `get_ims_channel_reverse_fulfillment` | 取得單筆 IMS 通路逆向出貨單 |
| `get_ims_channel_proposals` | 列出 IMS 通路提案（向品牌提出的入庫／退貨申請） |
| `get_ims_channel_proposal` | 取得單筆 IMS 通路提案 |

### 金流（11）

| 工具 | 說明 |
|------|------|
| `get_payment_trade` | 取得單筆支付交易（金額、狀態、方式） |
| `get_payment_trade_record` | 取得交易的狀態變更歷程 |
| `get_stored_value_account` | 取得儲值帳戶資訊 |
| `get_stored_value_account_detail` | 取得儲值帳戶明細（餘額拆分、到期日） |
| `get_stored_value_transactions` | 列出儲值交易 |
| `get_stored_value_withdrawals` | 列出儲值提領申請 |
| `get_stored_value_withdrawal_records` | 取得提領申請的狀態歷程 |
| `verify_promotion_bin_code` | 驗證信用卡 BIN 碼是否符合促銷資格 |
| `get_ledger_request` | 取得帳務交易資訊 |
| `get_payment_methods` | 列出商店會員已綁定的支付方式 |
| `get_payment_method_by_token` | 以綁定 token 取得已綁定的支付方式 |

### 會員（8）

| 工具 | 說明 |
|------|------|
| `get_members` | 依手機、電子郵件或會員 ID 查詢會員 |
| `query_members` | 多條件進階會員查詢 |
| `get_tag_keys` | 批次查詢標籤群組內的標籤 |
| `get_tag_key` | 取得單一標籤的明細 |
| `get_member_collections` | 列出會員收藏（offset 分頁） |
| `get_member_collections_cursor` | 列出會員收藏（cursor 分頁） |
| `get_member_collection` | 取得單筆會員收藏 |
| `get_member_collection_histories` | 取得會員收藏的異動歷程 |

## 環境變數

| 變數 | 必填 | 說明 |
|---|---|---|
| `APP_91APP_API_KEY` | ✅ | 91APP OMNI 管理後台取得的 API Key |
| `APP_91APP_BASE_URL` | ✅ | API 基底 URL，例如 `https://api.91app.com` |
| `APP_91APP_SHOP_ID` | 建議填寫 | 預設商店序號（呼叫工具時可省略） |

其他驗證方式另外會讀取下列變數（詳見 `.env.example`）：`APP_91APP_N1_API_KEY`、`APP_91APP_IMS_BASE_URL`（IMS 工具，n1-api-key）、`APP_91APP_HMAC_SECRET`、`APP_91APP_PAYMENTS_BASE_URL`（金流工具，HMAC）、`APP_91APP_NY_API_TOKEN`、`APP_91APP_MEMBER_BASE_URL`（會員工具，ny-api-token）。

## 架構說明

- 全部 91app Admin API 均使用 **POST** + JSON body，包含查詢操作
- 認證方式：HTTP Header `x-api-key`
- 回應格式：`{"Status": "Success"|"Error", "Data": ..., "ErrorMessage": ""}`
- `get_shipping_order` 與 `get_order_detail` 回傳含收件人個人資料（PII），請依法處理

## 測試

```bash
# 驗證連線
python scripts/auth/test_connection.py

# 執行所有工具測試
python tests/test_all_tools.py
```

## API 規格文件

- API 工具清單（含排除說明）：[`_spec/api-tools-list.md`](./_spec/api-tools-list.md)
- 機器可讀規格：[`_spec/tool-manifest.json`](./_spec/tool-manifest.json)
- 91app 官方文件：https://developer.91app.com/zh-tw/

## 授權

MIT
