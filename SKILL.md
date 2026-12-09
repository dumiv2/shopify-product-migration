---
name: shopify-product-migration
description: Quy trình chuẩn end-to-end để migrate một sản phẩm dropshipping từ domain cũ / Lark Base sang shopgoodnook.com (16pspb-nk.myshopify.com, theme hv-theme), bao gồm: lọc ảnh sạch, nối CJdropshipping & định giá >63% profit, dựng landing template chuẩn (giống dinosaur-talking-flash-cards-learning-set), thêm video UGC (tiktok-videos), và migrate đủ Judge.me reviews.
---

# Quy Trình Chuẩn Migrate Sản Phẩm Sang `shopgoodnook.com`

Áp dụng cho store **`shopgoodnook.com`** (`16pspb-nk.myshopify.com`), live theme **`hv-theme`** (ID: `#194696446231`), thư mục theme local:
`C:\Users\Admin\.gemini\antigravity\scratch\reviews_work\theme_current`

---

## Bước 1: Thu Thập Ảnh Sạch & Short Video `.mp4`
1. **Ảnh sản phẩm sạch & sắc nét (BẮT BUỘC — CẤM DÙNG ẢNH MỜ/VỠ `w400`/`w500`):**
   - **Ưu tiên lấy ảnh gốc độ phân giải cao từ CJdropshipping** (bỏ query resize `?x-oss-process=...` để lấy ảnh full-res) hoặc AliExpress; nếu ảnh gốc có chữ TQ/badge xấu hoặc chưa đẹp, dùng **`image-generator`** để tạo/chỉnh sửa lại ảnh lifestyle sắc nét đúng theo sản phẩm.
   - **TUYỆT ĐỐI LOẠI BỎ** mọi ảnh có chữ/logo/watermark của domain cũ (Sakerplus, Housewor...), badge giả (`BIG SALE 50%`), hoặc chữ Trung Quốc.
2. **Short Video `.mp4` thật (3–4 video ngắn ĐÚNG SẢN PHẨM & ĐA DẠNG GÓC ĐỘ — CẤM NHÚNG YOUTUBE `<iframe>`, CẤM CẮT 1 VIDEO RA NHIỀU ĐOẠN, CẤM LẤY VIDEO SAI MẪU):**
   - **Bắt buộc kiểm tra frame video trước khi upload (Video Frame Audit Gate):** Trước khi upload bất kỳ file `.mp4` nào lên Shopify, **bắt buộc** dùng `ffmpeg` trích xuất ít nhất 2 frame (`-ss 00:00:02` và `-ss 00:00:06`, `-vframes 1`) và mở xem bằng `read_file` để xác nhận đúng mẫu sản phẩm 100%, không dính watermark shop khác và các clip khác nhau.
   - **Bắt buộc dùng ảnh review THỰC TẾ của khách hàng (Real Buyer Review Photo Gate):** Ảnh trong `.gn-rev-card` và Judge.me **bắt buộc** là ảnh thật do người mua tự chụp lấy từ **AliExpress / Amazon / CJdropshipping** (đã kiểm tra trực quan qua `read_file`). **TUYỆT ĐỐI CẤM** dùng lại ảnh marketing infographic, banner có chữ quảng cáo, hoặc ảnh studio/AI của sản phẩm vào mục Customer Reviews.
   - **Bắt buộc đa dạng nội dung (không trùng 3 video cùng 1 kiểu lắp ráp):** Các ô video phải chia rõ mục đích chuyển đổi:
     - *Video 1:* Trải nghiệm thực tế (thú cưng / người dùng sử dụng thực tế ngoài trời/trong nhà).
     - *Video 2:* Test tính năng nổi bật (tưới nước test chống thấm, test độ bền, giữ nhiệt...).
     - *Video 3:* Mở hộp / lắp ráp nhanh gọn (tối đa **1** video lắp ráp).
   - **Nguồn kiếm video chuẩn:** Tìm trên **TikTok**, **Meta Ad Library** (search tên sản phẩm để lấy video ads thật của đúng mẫu), hoặc video từ CJ / AliExpress.
   - **Nguồn kiếm video:**
     1. Video `<video>` / `.mp4` trực tiếp từ domain cũ (nếu có).
     2. Video sản phẩm trên **CJdropshipping** hoặc **AliExpress**.
     3. **TikTok / YouTube Shorts** tải về thành file `.mp4` ngắn (9:16), cắt/lọc không dính watermark shop khác.
   - **Cách gắn lên Shopify:** Upload các file `.mp4` lên **Shopify Admin → Content → Files** để lấy link `https://cdn.shopify.com/videos/...mp4`, rồi gắn vào khối `.gn-vid-grid` (4 cột `aspect-ratio: 9/16`, `<video data-src="..." autoplay muted loop playsinline preload="none"></video>`).

---

## Bước 2: Nối CJdropshipping & Định Giá Chuẩn
1. **Tìm đúng mẫu trên CJdropshipping:** Đối chiếu đúng hình ảnh, biến thể (Basic / Pro, màu, size) rồi nối SKU tại `cjdropshipping.com/mine/products/connection`.
2. **Công thức định giá (>63% Profit):**
   - `Phí ship = $4.99` | `Doanh thu = Giá bán + 4.99` | `Fee cổng = 4.4% × Doanh thu`
   - `Profit = Doanh thu × 0.956 - (Cost hàng + Ship CJ)`
   - Đảm bảo `% Profit = Profit / Doanh thu > 63%` (và cân đối không chênh quá 30% so với domain cũ trừ khi user chốt mức giá riêng).
   - **`Compare-at price` (BẮT BUỘC — Save 50%):** Luôn đặt `Compare-at price = ~2x Giá bán` (đuôi `.99`, ví dụ bán `$89.99` → compare-at `$179.99`, bán `$29.99` → compare-at `$59.99`) để hiển thị gạch giá giảm 50% đồng bộ với các sản phẩm khác trên store.

---

## Bước 3: Dựng Sản Phẩm & Cấu Trúc Landing Template Chuẩn (`dino-flashcards-landing`)
1. **Trong Shopify Admin (`16pspb-nk`):**
   - Status: **`Active`** | **Media (Gallery chính):**
     - **Xóa sạch toàn bộ ảnh cũ/xấu/mờ/badge giả (`BIG SALE`, `VS` thô)** và **không để trùng video** trong Media.
     - **Thứ tự Media chuẩn:** Vị trí **#1** là ảnh Hero sắc nét nhất; vị trí **#2, #3, #4** là 3 short video `.mp4` khác nhau; các vị trí sau là ảnh chi tiết CJ / lifestyle.
   - **Product Description:** Điền mô tả chuẩn, sạch tên brand cũ.
   - **Inventory:** **KHÔNG bật** `Sell when out of stock` (luôn để unchecked).
2. **Cấu trúc Landing Template (`templates/product.<handle>-landing.json`) — BẮT BUỘC GIỐNG `product.dino-flashcards-landing.json`:**
   1. **`main`**: Gallery ảnh, Title, Giá, Bullet points ngắn dưới tiêu đề (`✓ ...` đúng của sản phẩm), Chọn biến thể/bundle, Nút Add to Cart.
   2. **`custom_liquid` (Landing Content — chuẩn `.gn-dino-sec`)**:
      - **Khối 1 — `Watch It In Action` (`.gn-vid-grid`)**: Lưới 4 cột `9/16` chứa 4 thẻ `<video>` `.mp4` (từ Shopify Files), `autoplay muted loop playsinline`.
      - **Khối 2 — Text & Image xen kẽ (`.gn-twi-row` và `.gn-twi-row is-rev`)**: **Đúng 3 hàng** xen kẽ trái/phải (1 bên ảnh lớn bo góc sạch, 1 bên `<h3>` + 2 đoạn `<p>` giải thích lợi ích/công năng). Không nhồi thêm hàng thứ 4, không dùng lưới 4 card nhỏ hay bảng size thô.
   3. **`custom_liquid` (Photo Reviews Grid — chuẩn `.gn-rev-wrap` / `.gn-rev-grid`)**:
      - Lưới 3 cột hiển thị 6–9 thẻ `.gn-rev-card` có ảnh **review thực tế của khách hàng** (lấy từ Amazon / AliExpress / CJ hoặc trích frame sạch không chữ từ video review thật của khách), tuyệt đối **không** dùng lại ảnh studio/AI của sản phẩm. Kèm 5 sao, tiêu đề, nội dung review và badge `Verified Buyer`.
   4. **`judgeme_apps_reviews`**: Widget Judge.me Reviews.
   5. **`collapsible_content` (FAQ)**: 4–6 câu hỏi thường gặp viết riêng cho đúng sản phẩm đó. Tuyệt đối không để sót chữ mẫu của sản phẩm khác.
3. **Đẩy template & gán cho sản phẩm:**
   ```powershell
   shopify theme push --store 16pspb-nk.myshopify.com --theme 194696446231 --allow-live --only templates/product.<handle>-landing.json
   ```
   Vào Shopify Admin gán `Theme template` = `<handle>-landing` và bấm **Save**.

---

## Bước 4: Migrate Đủ Judge.me Reviews
1. Gom toàn bộ review (text, rating, ngày, tên, ảnh/video) từ domain cũ; nếu ít/không có thì lấy thêm từ **CJdropshipping** và **AliExpress**.
2. Xóa/thay thế mọi tên brand/domain cũ.
3. Xuất CSV chuẩn Judge.me (`title,body,rating,review_date,reviewer_name,reviewer_email,product_id,product_handle,picture_urls`) vào `C:\Users\Admin\.gemini\antigravity\scratch\reviews_work\`.
4. Import vào **Judge.me Reviews** (`admin.shopify.com/store/16pspb-nk/apps/judgeme/dashboards`) và kiểm tra trạng thái **Published**.

---

## Bước 5: Checklist QA Bắt Buộc Trước Khi Báo Done
**KHÔNG ĐƯỢC BÁO DONE** nếu chưa mở trang live trên trình duyệt và xác nhận đủ 4 mục sau:
- [ ] **QA Ảnh & Nội dung:** Ảnh sạch 100% (không logo cũ, không badge `BIG SALE`, không chữ TQ); bullet trong `main`, các hàng `.gn-twi-row` xen kẽ ảnh-chữ và FAQ khớp đúng sản phẩm.
- [ ] **QA Giá & Kho:** Giá đúng công thức >63% profit; đã nối SKU CJ; `Sell when out of stock` **chưa bật**.
- [ ] **QA Short Video & Reviews:** Khối `.gn-vid-grid` chạy `<video>` `.mp4` thật (không phải YouTube `<iframe>` hay placeholder); có khối Photo Reviews `.gn-rev-grid` + Judge.me reviews **Published**.
- [ ] **QA Live Storefront & `visual-qa-critic`:** Mở trực tiếp `https://shopgoodnook.com/products/<handle>` trên trình duyệt, chạy đủ 5 cổng của skill **`visual-qa-critic`** (Price-to-Visual Trust, CJ SKU Fidelity, Gallery Diversity, Video Authenticity, Real Buyer Reviews — tất cả >= 8/10) và kiểm tra `products/<handle>.json`.
