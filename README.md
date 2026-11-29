# Robot 2027 — Phiên Bản V3.1 Pro

Dự án Capacitor 6 Android hoàn chỉnh, sẵn sàng import vào **Spck Editor** và tự động biên dịch file `.apk` trên **GitHub Actions** (`.github/workflows/build-apk.yml`).

## Các nâng cấp chính trong V3.1 Pro
1. **Hệ thống 4 phím cứng `A / B / C / D` 3 tầng toàn diện:**
   - **Tầng 3:** Bàn phím ảo, Modal, Phiên ghi âm 30s, Video/Game đang chạy (`A` đóng/thoát lùi về Tầng 2).
   - **Tầng 2:** Nội dung từng tab (`A` lùi lên **Tầng 1 — Thanh 6 Icon Menu chính** 📖 🤖 ▶️ 🎮 ⚙️ ❗).
   - **Tầng 1 (6 Icon Menu):** `C`/`D` chọn giữa 6 chức năng, `B` mở ngay, `A` về màn hình Robot.
   - Vá triệt để cơ chế chống kẹt nút `A` ở iframe (timeout ACK 400ms + nhấn đúp `A` 600ms thoát khẩn cấp).
2. **Bluetooth ESP32-C3 tối ưu (Chốt gọn 6 nút, bỏ Đèn tay):**
   - 6 nút: `Quét & Kết nối Bluetooth`, `Xoay trái` (gửi `M:RIGHT`), `Về giữa` (`M:CENTER`), `Xoay phải` (gửi `M:LEFT`), `Đèn đầu` (3 nấc: Tắt → Đèn ngủ dịu `L:NIGHT` → Sáng mạnh `L:HEAD_ON`), `Tự động di chuyển` (`M:AUTO_ON` / `M:AUTO_OFF`).
   - Tự động kết nối lại Bluetooth chạy nền mỗi 15 giây, ưu tiên BLE cho thiết bị `RB-*`, tự đồng bộ lại trạng thái `Tự động di chuyển` và `MOSFET` sau khi nối lại 700ms.
3. **Cải tiến Giọng nói, Micro & Học tiếng Anh:**
   - Smart STT Backoff (`800ms -> 1500ms -> 2500ms`) chống nghẽn Google Speech khi chạy nền lâu.
   - Hỗ trợ nói *"Bắt đầu đọc"* / *"Bé đọc"* để tự kích hoạt phiên ghi âm 30 giây rảnh tay.
   - Đọc chậm (`0.72x`) 1–2 từ bé đọc sai khi chưa đạt ngưỡng giúp bé nghe sửa phát âm trực tiếp.
4. **WebView CookieManager & Camera 24/7 Thầm Lặng:**
   - Bật `setAcceptThirdPartyCookies(wv, true)` trong `MainActivity.java` giúp `youtube.php` và `games.php` giữ trọn vẹn `PHPSESSID` & cookie trong iframe.
