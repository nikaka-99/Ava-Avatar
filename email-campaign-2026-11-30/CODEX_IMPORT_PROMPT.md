# 給 Codex 的郵件導入指令（2026-11-30 漲價前促單包）

## 檔案清單
- `assets/ava_email_vip_editing_twd.gif`（822 KB，老學員中午波配圖動圖；另有同名 `.png` 靜態備用圖）
- `assets/ava_email_blackfriday_twd.gif`（880 KB，Pending 黑五雙課中午波配圖動圖；另有同名 `.png` 靜態備用圖）
- `emails/01-vip-noon.html` — ① 已購數字人課、未買剪輯課（中午波）
- `emails/02-vip-night.html` — ② 已購數字人課、未買剪輯課（晚上最後倒數波）
- `emails/03-pending-noon.html` — ③ 數字人課 Pending 未付款（中午波）
- `emails/04-pending-night.html` — ④ 數字人課 Pending 未付款（晚上最後倒數波）
- `emails/emails.json` — 4 封信的結構化主旨、預覽文字、受眾、發送時間與純文字內容
- `emails/all-4-emails.md` — 完整純文字總覽

## 可直接貼給 Codex 的執行指令

> 請讀取 `email-campaign-2026-11-30/` 底下的 `emails/emails.json`、`emails/*.html` 與 `assets/*.gif`，幫我導入到 `ava-course-platform` 的寄信流程：
>
> 1. **託管兩張 GIF 動圖**：將 `assets/ava_email_vip_editing_twd.gif` 與 `assets/ava_email_blackfriday_twd.gif` 放到 `public/images/email/`（或 R2 公開路徑），取得正式 `https://freecreatorlab.com/...` 圖片網址，並把 `01-vip-noon.html` 中的 `{{BANNER_VIP_URL}}` 與 `03-pending-noon.html` 中的 `{{BANNER_BLACKFRIDAY_URL}}` 替換為真實網址（注意：郵件內不可用 Base64）。
> 2. **寫入模板**：將 4 封 HTML 模板與對應的 `subject`、`previewText`、`plainText` 接入 `app/lib/email.ts`（或既有行銷發信腳本）。
> 3. **變數綁定**：
>    - `{{name}}`：填入學員／潛客姓名（若無姓名預設可退回「創作者」或「你好」）。
>    - `{{coupon_code}}`（僅 ①、② 老學員信）：填入該數字人學員帳戶專屬的一次性折抵碼（折 US$10 / NT$330）。
> 4. **受眾篩選與去重（先 dry-run 列出名單數量，不要未確認就群發）**：
>    - 老學員名單（①、②）：已付款擁有數字人課權限、且尚未購買 AI 自動剪輯課的用戶。
>    - Pending 名單（③、④）：曾建立數字人課訂單但未完成付款、且目前沒有數字人課或黑五雙課權限的用戶。
>    - 晚上波（②、④）發送前需再次排除中午波後已完成購買的用戶。
> 5. 先發送測試信到我的測試信箱讓我驗收排版與動圖顯示，確認無誤後再正式寄出。
