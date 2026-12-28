# SME-02 | Kho Phát Hành Firmware OTA Chính Thức

Repository này **chỉ chứa các file nhị phân (`.bin`) và cấu hình `manifest.json`** phục vụ cập nhật từ xa (OTA) cho công tơ thông minh **SME-02**. Không chứa mã nguồn gốc.

## Cách Sử Dụng Trên Giao Diện Web SME-02
1. Truy cập giao diện quản trị công tơ SME-02 -> Tab **Hệ Thống (OTA)**.
2. Dán đường dẫn repo này vào ô **Kho Phát Hành Firmware OTA**:
   ```
   https://github.com/ngonluarecca/sme-fimware-release
   ```
3. Nhấn **Tải DS Phiên Bản** -> Chọn phiên bản mong muốn -> Bấm **Kiểm Tra Dung Lượng** -> Nhấn **Tải & Cập Nhật Firmware**.

---

## [NOTES] Lịch Sử Phiên Bản & So Sánh Tính Năng Mới

### v1.10.0 (2026-12-28) - ECDSA P-256 (`V2.2.0`) | FW: 1775 KB | SMEOTA02
- `[UI:wol]` `[Backend]` Nâng cấp giám sát **APC NUT UPS & Telegram**: hiển thị **thời gian dự kiến pin độ** ngay cả khi đang dùng điện lưới (`OL`, nâng DoD LiFePO4 lên `90%`), tự **tăng tốc poll NUT `5s`** khi mất điện, tự **ghi log sự kiện `OL ↔ OB / OB LB / mất-nối lại NUT`** vào Nhật Ký (30 dòng), và bổ sung **hàng đợi gửi bù Telegram** tối đa 4 tin (chờ tối đa 6 giờ khi rớt Wi-Fi/Internet).
- `[UI:secrets]` `[Backend]` `[Fix]` Sửa lỗi nút mắt **Hiện/Ẩn (👁️/🙈)** không hiển thị giá trị thật trên toàn bộ các trường bí mật bị che (**Telegram Bot Token**, **MQTT Password**, **3 mật khẩu Wi-Fi**, **mật khẩu Synology DSM**, **Token công tơ SME-02 khác**): bổ sung endpoint `POST /api/v1/secrets/reveal` (chỉ cho phép phiên đăng nhập **Admin**, `Cache-Control: no-store`), tự reset trạng thái `password`/icon khi mở modal hoặc tải lại tab, và thêm nút hiện/ẩn cho 2 ô đổi mật khẩu nhanh trên màn hình khóa License.
- `[Chore]` Ghim `platform = espressif32 @ 8.0.0` trong `platformio.ini` để tránh PlatformIO tự nâng lên `9.0.0` (ESP-IDF 6 / mbedTLS 4.0) gây lỗi biên dịch các module mã hóa.
- `[UI:secrets]` `[Backend]` `[Fix]` Sửa lỗi nút mắt **Hiện/Ẩn (👁️/🙈)** không hiển thị giá trị thật trên toàn bộ các trường bí mật bị che (**Telegram Bot Token**, **MQTT Password**, **3 mật khẩu Wi-Fi**, **mật khẩu Synology DSM**, **Token công tơ SME-02 khác**): bổ sung endpoint `POST /api/v1/secrets/reveal` (chỉ cho phép phiên đăng nhập **Admin**, `Cache-Control: no-store`), tự reset trạng thái `password`/icon khi mở modal hoặc tải lại tab, và thêm nút hiện/ẩn cho 2 ô đổi mật khẩu nhanh trên màn hình khóa License.
- `[Chore]` Ghim `platform = espressif32 @ 8.0.0` trong `platformio.ini` để tránh PlatformIO tự nâng lên `9.0.0` (ESP-IDF 6 / mbedTLS 4.0) gây lỗi biên dịch các module mã hóa.

### v1.9.0 (2026-12-19) - ECDSA P-256 (`V2.2.0`) | FW: 1767 KB | SMEOTA02
- `[UI:dashboard]` Bổ sung **tooltip tương tác** (rê chuột / chạm tay) hiển thị chi tiết giá trị (`W/V/A`, `kWh/đ`, `%` so sánh kỳ trước) và **nhãn số tự động chống chồng lấp** trực tiếp trên cả biểu đồ phụ tải 24h lẫn biểu đồ cột điện năng LittleFS.
- `[UI:system]` Bổ sung **MAC thiết bị** (viết liền, an toàn trên Windows) và **phiên bản Firmware** vào tên file khi xuất cấu hình JSON (`sme02_cfg_<MAC>_v<FW>_<YYYYMMDD>.json`) để dễ phân biệt nhiều công tơ.
- `[UI:dashboard]` `[Backend]` Thiết kế lại quy ước **3 đèn LED trạng thái** (LED 1 Đỏ: RTC+PZEM; LED 2 Xanh: AP/Tìm Wi-Fi/Chỉ LAN/Có Internet; LED 3 Xanh: MQTT/Cloud sáng đứng, WebSocket-only nháy ngắn; Cả 3 chạy đuổi khi OTA) kèm phát hiện **Internet vs Chỉ LAN** siêu nhẹ (`1.1.1.1:53` / `8.8.8.8:53` + tận dụng NTP/Cloud/Telegram) và hiển thị ngay trên thanh trạng thái Web UI & bước chẩn đoán.
- `[UI:system]` `[Backend]` Nâng cấp **Sao lưu & Phục hồi JSON (`ConfigBackup` schema v2, trần 40 KB)** tự động sao lưu động toàn bộ `sme_cfg` (lọc key gắn chip), file `/*_config.json` & `/*_msgs.json` trên LittleFS và bí mật `sme_wol` (mã hóa AES-256 theo mật khẩu người dùng), thêm 2 tùy chọn bao gồm **WOL/NAS/Automation/Telegram** (mặc định bật) và **độ lệch đồng bộ công tơ cơ** (mặc định tắt).
- `[UI:wol]` `[Backend]` Ghim thẻ **`⚡ Công Tơ Này (Nội bộ)`** ở đầu danh sách thiết bị (menu `⋮` & popup chi tiết quản lý hẹn giờ/auto riêng không cần Bearer Token), hỗ trợ **Hẹn Giờ gửi báo cáo Telegram** (`action=5`, kèm trình soạn HTML/Emoji/biến `{month_kwh}`, `{total_kwh}` lưu trên LittleFS).
- `[UI:settings]` `[Backend]` Thêm nút **Hiện/Ẩn**, **Sao chép** và **Tạo mới** API Bearer Token (xác thực Admin qua `GET /api/v1/api/token`, `no-store`) tại tab **Thiết Lập API / MQTT**.
- `[UI:wol]` `[Backend]` Thêm **sub-tab 3 `✈️ Telegram`** quản lý nhóm/bot Telegram (tối đa 8 nhóm, Bot Token mã hóa AES-256 trong NVS, nút Gửi thử) và **Action `✈️ Gửi tin nhắn Telegram`** trong IF-THEN Automation kèm thanh công cụ định dạng HTML (`B`/`I`/`U`/`S`/`</>`/`↵`), chèn Icon/biến động (`{time}`, `{rule}`, `{v}`, `{i}`, `{p}`, `{kwh}`, `{ups_v}`, `{ups_soc}`, `{ups_min}`, `{ups_status}`), khung xem trước trực tiếp và lưu mẫu tin trên LittleFS tiết kiệm RAM (`POST /api/v1/wol/telegram`, `/delete`, `/test`).
- `[UI:wol]` Bỏ 2 tab Hẹn Giờ & Tự Động Hóa riêng, gom **Hẹn Giờ**, **Tự Động Hóa**, **Sửa**, **Xóa** vào menu **3 chấm (`⋮`)** góc trên phải từng thẻ thiết bị và bổ sung nút **Bật/Tắt**, **Chạy thử**, **Sửa**, **Xóa** ngay trong popup chi tiết từng thiết bị.
- `[UI:dashboard]` `[Fix]` Sửa lỗi nháy đỏ giả (`RTC Lỗi` / `Mất Wi-Fi` / `MQTT Chờ`) trên thanh trạng thái khi chuyển tab do các API con (`/api/v1/mqtt`, `/api/v1/system/time`) trả về dữ liệu thiếu trường; giữ nguyên trạng thái cũ khi trường không có mặt trong payload và cache trạng thái `Internet / Chỉ LAN`.

### v1.8.0 (2026-12-15) - ECDSA P-256 (`V2.2.0`) | FW: 1715 KB | SMEOTA02
- `[Fix]` `[Backend]` Khắc phục lỗi tải Firmware OTA qua HTTPS (`mã -1`) & bổ sung **OTA Quiet Mode** cho cả tải từ link và nạp `.bin` thủ công: tạm giải phóng WebSocket, MQTT/MQTTS, WOL/Automation, Biểu đồ 24h RAM và vòng đọc cảm biến (tự khôi phục toàn bộ nếu lỗi/hủy/timeout), chuyển sang `x509_crt_bundle`, sửa timeout 15s/20s, tự thử lại 1 lần và báo rõ mã lỗi SSL/RAM.

### v1.7.0 (2026-12-15) - ECDSA P-256 (`V2.2.0`) | FW: 1655 KB | SMEOTA02
- `[UI:system]` `[Backend]` Bổ sung thanh tiến trình, trạng thái từng bước (`đồng bộ UTC/SSL` -> `kết nối` -> `tải & nạp % / KB / KB/s` -> `xác thực Flash` -> `khởi động lại`), báo lỗi chi tiết và tự kết nối lại sau reboot khi cập nhật OTA từ link/GitHub (`POST /api/v1/ota/trigger` chạy nền + `GET /api/v1/ota/progress`).
- `[UI:wol]` `[Backend]` Nâng cấp tab WOL & Tự Động Hóa: chuyển khung **Quản Lý NAS & UPS** thành **Popup Chi Tiết Thiết Bị** khi bấm vào thẻ trên danh sách Thiết Bị (hỗ trợ NAS/UPS, PC/Server & Công tơ LAN) và bỏ tab NAS riêng; thêm nút **Chạy thử (`POST /api/v1/wol/rule/trigger`)** kiểm tra nhanh từng quy tắc IF-THEN; hỗ trợ **Popup CRUD**, **DSM 7 2FA Trusted Device (`did`)** và **chuỗi nhiều bước THEN + Delay không chặn**.
- `[Fix]` `[UI:wol]` Sửa lỗi hiển thị `CPU 100%` trên Synology DSM 7 (chỉ cộng `user_load + system_load`, bỏ `other_load`), ẩn mức `0°C` khi Xpenology không đọc cảm biến nhiệt hệ thống, và khắc phục cảnh báo biên dịch `snprintf` trong `wol_manager.cpp`.

### v1.6.0 (2026-12-15) - ECDSA P-256 (`V2.2.0`) | FW: 1609 KB | SMEOTA02
- [Perf] Nâng cấp tối ưu quy mô 100–1.000+ công tơ (Phần E): giữ MQTT LWT KeepAlive 20s (`sme/meter/<mac>/status`), thêm Random Jitter ±15% + giãn khởi động `0–3s` (`MqttManager`) & `0–5s` (`CloudSyncManager`); tối ưu `sme-bridge` với In-Memory Dirty Buffer + Cache TTL 60s + Batch UPSERT 300 dòng mỗi 20s (xả khẩn 1,5s khi LWT `offline`/`pzem_ok=false`), bổ sung RPC `batch_update_meter_status` & index `idx_meters_property_paired_updated` trong `schema_meter_sync.sql`, và log xác nhận Basic Auth khi khởi động.
- [Backend] Bổ sung cơ chế Auto-Reconcile chạy ngầm giãn tải cho 100+ công tơ trong `sme-bridge` (kiểm tra mỗi 6 giờ + sau `00:15` giờ địa phương & khi công tơ vừa online lại), dùng Concurrency Queue giới hạn tối đa 3 công tơ song song chỉ kéo đúng khoảng ngày thiếu (`limit: 20`).
- [Backend] Gỡ bỏ hoàn toàn mDNS (`ESPmDNS`), bổ sung bộ **Quản Lý Tính Năng (`FeatureConfig` bitmask)** giúp giải phóng RAM động (~17.3 KB từ `HistoryBuffer`, WebSocket, Cloud Sync, MQTT/HASS, Giá tiền, Đồng bộ số) và thêm module **WOL & Tự Động Hóa (`WolManager`)** hỗ trợ Wake-on-LAN, Safe Shutdown Synology DSM 7 (HTTP LAN), đọc APC UPS qua NUT (`3493`) kèm ước lượng pin Hybrid LiFePO4/PbAc, đọc công tơ SME-02 khác trong LAN, hẹn giờ & IF-THEN Automation, cùng MQTT/Home Assistant Discovery.
- [UI:system] Thêm thẻ **Quản Lý Tính Năng & Tối Ưu RAM** với 3 cấu hình mẫu nhanh (`Nhà Trọ`, `Gia Đình/Homelab`, `Siêu Nhẹ`) và tự động ẩn/hiện giao diện theo từng module; gỡ bỏ hiển thị mDNS trên toàn bộ UI.
- [UI:wol] Bổ sung tab **WOL & Tự Động** (4 phân trang: Thiết bị + dò MAC ARP + NUT/Peer Meter, Hẹn giờ, Trình tạo khối IF-THEN kèm 3 mẫu nhanh, Nhật ký 20 dòng).
- [Fix] Sửa tràn `outBuf` gói `history_chunk` trên Firmware (`MqttManager` nâng `outBuf[1450]`, format gọn `%.2f`, kẹp `limit` `1..25` & tự rút ngắn chunk kèm tính lại `next_cursor`/`has_more`/`sig` khi sát trần MQTT 1536 B; `CloudSyncManager` hỗ trợ `limit` tối đa `80`).
- [Fix] Hạ mặc định `statusTouchIntervalMs` của `sme-bridge` xuống `60000` ms chống báo "Mất kết nối" ảo, không nuốt lỗi Outbox DB/ACK, và bổ sung upsert dự phòng `meter_daily_readings` (`seq_id = 0`) từ heartbeat/telemetry để không mất ngày khi qua `00:00`.
- [Fix] Vá lỗi xác thực `sig_v2` trong `SyncCrypto::canonicalizeJson()` (`src/core/sync_crypto.cpp`): serialize qua biến `String tmp` trước khi nối vào `out` để tránh `ArduinoJson v7` xóa trắng chuỗi `v2|<cmd>|<cmd_id>|<ts>|...` ở các lệnh có payload (`history_pull`, `set_meter_sync`, `set_tariff`).
- [Fix] Vá lỗi rủi ro tràn stack `NetTaskCore0` khi xử lý `history_pull`: chuyển `recs[25]`, `rowNums[25][2][16]`, `outBuf[1450]` sang `static` trong `MqttManager`, giảm `DailyHistoryRecord chunk[64]` xuống `chunk[16]` trong `DailyHistoryManager` và nâng `STACK_NET_TASK` lên `10240` bytes.
- [Perf] Tăng tốc kéo lịch sử >300 ngày trong `sme-bridge`: nới timeout `history_pull` lên `30s` khi phân trang nhiều chunk và gom RAM 80–100 dòng (`historyBatchFlushSize = 90`) mới gọi `importHistoryBatch` 1 lần.

### v1.5.0 (2026-12-01) - ECDSA P-256 (`V2.2.0`) | FW: 1559 KB | SMEOTA02
- [Backend] Siết bảo mật OTA: bắt buộc tệp firmware mã hóa & ký HMAC-SHA256 (`SMEOTA01`, từ chối file plaintext `0xE9` trừ khi bật cờ dev), bổ sung Root CA GitHub (`Sectigo E46/R46`, `USERTrust ECC`, `ISRG X2`, `DigiCert Root CA`) và bật xác thực SSL TLS cho OTA HTTPS.
- [Backend] Bổ sung lớp mã hóa AES-256-CTR + HMAC-SHA256 gắn theo MAC chip (`NvsCrypto` / `nvs1:`) cho 8 trường nhạy cảm trong `StorageManager` (Wi-Fi, MQTT, API token, AppSync secret/PIN, License), tự động chuyển đổi từ NVS cũ và hỗ trợ giải mã trên `esp32minimal`.
- [Backend] Nâng cấp bảo mật Firmware & Gateway (`security-hardening-handoff`): tắt tự mở SoftAP sau 30s rớt Wi-Fi khi đã có SSID, băm mật khẩu PBKDF2-HMAC-SHA256 (10.000 vòng + salt 16B), phiên đăng nhập CSPRNG 24h, giới hạn CORS LAN, loại bỏ `setInsecure()` khỏi Cloud HTTPS, đồng bộ giờ qua `/api/version`, xác thực `sig_v2` + `resp_sig` + chống replay 300s, ký HMAC MQTT uplink & chặn `pair` khi đã ghép nối.
- [Backend] Chuyển hẳn sang **Phương án 2 (ECDSA P-256 bất đối xứng)**: nâng `NvsCrypto::MAX_PLAIN_LEN` lên `512` byte (dùng buffer động để lưu key `SME2-P256-...`), bổ sung `scripts/gen_license_p256.mjs`, tự động ký `SMEOTA02` trong `build_ota.bat` / `tag.ps1` / `release.ps1`, bật `LICENSE_ECDSA_ONLY=1` + `ALLOW_UNSIGNED_OTA_V1=0` và bỏ phụ thuộc `LICENSE_SALT_SECRET` / `MASTER_APP_SECRET` / `fw_salt_sync.json`.
- [UI:auth] Yêu cầu đăng nhập cả trong AP Mode khi đã đổi mật khẩu mặc định, che mật khẩu `"********"` trên API Wi-Fi/MQTT/App, cập nhật gợi ý License `SME2-P256-...` / OTA `SMEOTA02` và bắt buộc mật khẩu người dùng khi xuất file sao lưu `ConfigBackup` (gỡ khóa cứng).
- [Backend] Tăng cường bảo mật `sme-bridge` & SQL: khóa `:3005/setup` và `:3005/api/*` bằng Basic Auth/fail-closed `403`, xóa secret cũ khi đổi URL + quyền file `0600`, làm sạch `pin` lệnh `pair`, phát/kiểm tra `sig_v2` & HMAC MQTT uplink, siết `search_path`/`REVOKE` trong `schema_meter_sync.sql`.
- [Fix] Gỡ bỏ hoàn toàn nhánh lệnh MQTT `"cutoff"` không chữ ký trong `MqttManager` và yêu cầu xác thực hợp lệ trên `POST /api/v1/auth/logout`.

### v1.4.0 (2026-12-01) - Salt: `V2.1.0` | FW: 1517 KB | AES-256 Encrypted
- [UI:app-sync] Tách riêng 2 ô cấu hình trên Web công tơ ("Chu kỳ cập nhật màn hình Web công tơ" `3–5s` và "Chu kỳ đẩy số liệu về App Nhà Trọ" `5s–24h` kèm các nút chọn nhanh `30s / 5p / 15p / 30p / 1h / 6h / 24h`), bổ sung ô chu kỳ Telemetry riêng trong cấu hình MQTT Broker.
- [Backend] Tách độc lập hoàn toàn 3 chu kỳ (WebSocket LAN, MQTT Telemetry `5s–86400s` + Heartbeat `60s`, Cloud HTTPS `5s–86400s` + Outbox `1–1440 phút` dùng `uint32_t` chống tràn); mọi sự kiện chốt số (tay, từ xa, theo lịch) đẩy **khẩn cấp tức thì (`0–1s`)** với backoff `5s → 15s → 30s` không làm lệch timer định kỳ.
- [UI:app-sync] Thiết kế lại mục **Kết Nối App Nhà Trọ** theo chuẩn mặc định `AUTO` (NAS LAN MQTT ↔ Cloud HTTPS 443), bổ sung khối dán/quét **1 mã `NTLINK|...`**, thanh chẩn đoán kết nối 4 bước tiếng Việt, nút kiểm tra/đẩy số ngay, tùy chọn MQTTS TLS `8883` và thẻ QR v2 (`SME02|...` kèm `TYPE`, `MODE`, `FW`).
- [Backend] Xây dựng `CloudSyncManager` (`/api/meter/link`, `/api/meter/cloud/sync`, `/command-result`, `/history-chunk`) với chuyển mạch `AUTO`, heap guard + CA bundle (`root_ca_bundle.h`), nâng `STACK_NET_TASK` lên `8192`, bổ sung `/api/v1/app/claim`, `/test-connection`, `/sync-now` và hỗ trợ đủ 6 lệnh (`set_meter_sync`, `set_tariff`) trên cả Firmware lẫn `sme-bridge`.
- [Backend] Nâng cấp `sme-bridge` hỗ trợ Zero-Config (`PROPERTY_ID=auto`, `PROPERTY_CODE`), trang Web Setup `:3005/setup` lưu `/data/bridge-config.json` dùng chung mã `NTLINK|...` và vận hành nhiều `BRIDGE_ID` cho mô hình Multi-Property Hybrid.
- [UI:billing] Bổ sung khối **Đồng Bộ Số Công Tơ Cơ (Đối Chiếu)** trong tab Cài Đặt Giá & Chốt Số với ô tích bật/tắt, ô nhập chỉ số đối chiếu, cảnh báo khi thấp hơn sản lượng kỳ chốt đang chạy và nút Lưu riêng biệt.
- [Backend] Thêm API `GET/POST /api/v1/meter_sync` và lưu độ lệch có dấu (`double offsetKwh`) trong NVS `sme_cfg`, thống nhất chỉ số tổng lũy tiến trên Web UI, WebSocket, MQTT, chốt sổ, `/daily_hist.bin` và `SyncOutbox` App Nhà Trọ (bảo toàn qua reset bộ đếm, chỉ xóa khi Factory Reset).
- [Fix] Khắc phục lỗi race condition kết nối MQTT trong `sme-bridge` (`runtime.js`: kiểm tra DB health trước `mqtt.connect()`, gắn listener đồng bộ kèm fallback `mqttClient.connected`, log lỗi MQTT ra console), hoàn thiện UX trang `:3005/setup` (giữ placeholder mật khẩu MQTT đã lưu, tự làm mới trạng thái sau 1.5s) và dùng named volume `sme_bridge_data:/data` tránh lỗi quyền `EACCES` trên Synology NAS.
- [Fix] Cập nhật `sme-bridge` (`config.js`, `runtime.js`, `bridge.js`, `db.js`) đăng ký topic `telemetry` và ánh xạ `energy`/`total_kwh`, `today_kwh`, `since_cutoff_kwh` vào bảng `meters` theo chu kỳ tiết kiệm băng thông **15–30 phút/lần** (ghi ngay lần đầu, khi DB còn 0 hoặc ngay sau lệnh Ping).
- [Fix] Khắc phục lỗi DHCP Hostname hiển thị `esp32-xxxxxx` trên Router bằng cách gọi `WiFi.setHostname()` trước `WiFi.mode()` kèm `WiFi.STA.setHostname()` trước `WiFi.begin()` ở cả `esp32dev` và `esp32minimal`, đồng thời chuẩn hóa hostname theo RFC 1123 thành `SME-<MAC>` (giữ nguyên SoftAP `SME_<MAC>`).

### v1.3.0 (2026-11-19) - Salt: `V2.1.0` | FW: 1887 KB | AES-256 Encrypted
- Bản phát hành ổn định v1.3.0.
- Cập nhật tối ưu hiệu năng và sửa các lỗi phát sinh.

### v1.2.7 (2026-11-18) - Salt: `V2.1.0` | FW: 1887 KB | AES-256 Encrypted
- [UI:backup] Hoàn thiện Sao lưu & Phục hồi cấu hình dùng chung (`sme02_cfg_<YYYYMMDD>.json`) kèm popup chọn mã hóa/xác nhận mật khẩu (có nút 👁️), tự lưu & khởi động lại ESP32 sau khi nạp.
- [Backend] Triển khai module `ConfigBackup` (`/api/v1/config/export`, `/api/v1/config/import`) hỗ trợ đặt mật khẩu `AES-256-CTR + HMAC-SHA256` hoặc JSON thường tự động mã hóa các trường nhạy cảm (`enc1:...` cho `wifi.pass1..3`, `mqtt.pass`, `api.bearer_token`); bỏ qua trường thừa/thiếu và tách khỏi `MAC`/`License`/`AppSync`/kWh.
- [Fix] Đồng bộ cờ `is_default_pwd` khi phục hồi tài khoản Web qua file cấu hình (vẫn giữ nguyên luồng đổi mật khẩu lần đầu và reset về mặc định khi Factory Reset).
- [Chore] Loại bỏ trường dư `recovery_email` không sử dụng khỏi `StorageManager`, `/api/v1/account`, `ConfigBackup` và rút gọn popup xuất cấu hình `.json`.

### v1.2.3 (2026-11-18) - Salt: `V2.1.0` | FW: 1821 KB | AES-256 Encrypted
- [UI:ota] Tải `manifest.json` theo yêu cầu qua commit SHA mới nhất (GitHub API + fallback `raw`), khắc phục độ trễ cache 5 phút của CDN và cập nhật đúng URL file `.bin`.
- [Perf] Gỡ bỏ tự động tải danh sách phiên bản OTA khi mở trang/đổi tab; chỉ lưu tạm danh sách trong RAM trình duyệt khi người dùng bấm nút **Tải DS Phiên Bản** (không lưu trên ESP32).

### v1.2.2 (2026-11-18) - Salt: `V2.1.0` | FW: 1820 KB | AES-256 Encrypted
- [UI:tariff] Bổ sung chế độ chọn điện 1 đơn giá cố định nhà trọ (`isFixedRate` / `fixed_vnd`) và cấu hình thuế VAT (`vat`) trên tab Biểu giá.
- [UI:app-sync] Thêm thẻ Ghép Nối App Nhà Trọ trên tab API & MQTT hiển thị QR offline (không nhúng PIN), đổi/hiện PIN 6-8 số, hủy ghép nối, public URL, webhook URL và trạng thái Outbox.
- [Backend] Triển khai `SyncCrypto`, `SyncOutbox` (`/sync_outbox.bin` Store-and-Forward 512 slot + ACK HMAC), giao thức MQTT 2 chiều (`discovery`/`outbox`/`cmd`/`pair`/`history_pull`) và API `/api/v1/app/*` hỗ trợ cả NAS Bridge lẫn Port-Forward (`direct_http`).
- [DB] Bổ sung dịch vụ Docker `sme-bridge/` (hỗ trợ kép `supabase` & `postgres` NAS), schema idempotent `supabase/schema_meter_sync.sql` cho nhiều khu trọ và tài liệu hợp đồng tích hợp PWA.
- [Fix] Chuẩn hóa logic chốt số qua `BillingOps::executeCutoff` để tính đúng tiền kỳ từ `energySinceCutoff`, giữ nguyên bộ đếm `energyThisMonth` và đồng nhất `POST /api/v1/cutoff`.
- [Fix] Bắt buộc xác thực `X-Auth-Token` / `Bearer` trên các API quản trị LAN, `/update`, WebSocket `8084` (`?token=`) và kết nối nút reset bộ đếm tới `/api/v1/reset_counters` (giữ nguyên tương thích AP SmartConfig).

### v1.2.1 (2026-11-16) - Salt: `V2.1.0` | FW: 1715 KB | AES-256 Encrypted
- [Fix] Khắc phục lỗi `release.ps1` đặt `$OutputEncoding` có UTF-8 BOM làm hỏng `git credential fill`, khiến bỏ qua bước tạo GitHub Release cho Source Repo và OTA Repo khi chạy `release.bat`.

### v1.2.0 (2026-11-16) - Salt: `V2.1.0` | FW: 1715 KB | AES-256 Encrypted
- [UI:system] & [Backend] Bổ sung API `GET /api/v1/system/public_ip` (cache 5 phút, non-blocking khi offline) kèm fallback phía trình duyệt để hiển thị **IP Public** trong bảng Thông Tin Hệ Thống (Tab 6).
- [UI:system] & [Backend] Bổ sung **Quản lý Thời gian RTC & Múi giờ** (`GET/POST /api/v1/system/time`) hỗ trợ múi giờ `UTC-12..UTC+14`, đồng bộ NTP online (`pool.ntp.org` + fallback), tự bù trôi DS3231 mỗi 12h (chỉ ghi khi lệch `>= 2s`), và cài giờ Offline (theo trình duyệt hoặc nhập tay).
- [UI:dashboard] & [Backend] Nâng cấp **Biểu đồ phụ tải 24 giờ thật** (`GET /api/v1/history/24h`) giữ 1440 mẫu hoàn toàn trên **RAM** (triệt tiêu ghi Flash định kỳ), đồng thời bổ sung kho **Lịch sử điện năng & tiền điện hằng ngày** `/daily_hist.bin` trên LittleFS (~3.000 ngày / >8 năm) cùng mục **Tra Cứu & So Sánh Theo Ngày / Tháng / Quý / Năm** (`GET /api/v1/history/energy`).
- [Backend] & [UI:system] Nhúng hoàn toàn Web UI vào Firmware (`EMBEDDED_INDEX_HTML_GZ`), loại bỏ `littlefs.bin` / `uploadfs` / tùy chọn nạp Filesystem khỏi quy trình build (`load_env.py`, `flash_all.bat`, `build_ota.bat`, `tag.ps1`, `release.ps1`, `esp32minimal`, OTA UI) để giữ nguyên dữ liệu lịch sử khi cập nhật Firmware.
- [Chore] & [UI:system] Gỡ bỏ toàn bộ thẻ **Kiểm Tra Kết Nối Phần Cứng** (`GET /api/v1/hardware/diag`), banner WebSocket port 8084 và hàm quét I2C/Modbus chẩn đoán chuyên sâu (`scanI2cBus`, `probeNow`) để tiết kiệm RAM/Flash; làm sạch log Serial (`115200` baud) chỉ xuất thông tin cơ bản (IP, RTC, công tơ, MQTT) và tuyệt đối không in key/token/mật khẩu/Salt/SSID/URL nhạy cảm.
- [Backend] & [Chore] Tích hợp **mã hóa OTA tệp `.bin`** định dạng `SMEOTA01` (AES-256-CTR + HMAC-SHA256 dùng `LICENSE_SALT_SECRET` hoặc `OTA_ENC_SECRET` trong `.env`) cho cả `firmware_vX.Y.Z.bin` và `firmware_minimal_vX.Y.Z.bin` trong `build_ota.bat`, `tag.ps1`, `release.ps1` kèm module giải mã luồng `OtaFirmwareDecryptor` (`mbedtls`) trên cả `esp32dev` và `esp32minimal`.
- [UI:ap] Bổ sung biểu ngữ gợi ý chuyển sang Safari/Chrome khi mở trong popup Wi-Fi và tích hợp mã QR ngoại tuyến (SVG thuần JS) hiển thị trực tiếp link IP mới của công tơ.
- [Backend] Bổ sung đầy đủ các trường MQTT `today_cost`, `yesterday_cost`, `last_month_kwh`, `last_month_cost` vào topic Telemetry và mở rộng Home Assistant Auto Discovery lên 15 entity (công suất, năng lượng, tiền điện từng kỳ).
- [Backend] & [Perf] Tích hợp Hardware Task Watchdog (`esp_task_wdt` 30s cho Core 0/Core 1, vẫn an toàn khi đồng bộ NTP/tải OTA), Self-Healing Heap Guard tự lưu NVS/lịch sử và khởi động lại khi phân mảnh RAM kéo dài, rút timeout TCP/MQTT xuống `2s` và chuyển broadcast WebSocket/MQTT sang stack buffer giảm phân mảnh Heap.
- [Fix] Khắc phục lỗi tràn `millis()` sau ~49.7 ngày tại bộ đếm grace AP SoftAP (`wifi_manager`), bộ đếm khóa đăng nhập Brute-force (`web_server`) và retry OTA 2 bước (`main.cpp`).
- [Fix] & [Backend] Khắc phục triệt để lỗi WebSocket cổng `8084` không kết nối được (do copy nông đối tượng `WebSocketsServer`), đồng thời đồng bộ động chu kỳ cập nhật (`1–3600s`, kèm chú thích Min/Max ở Tab 4) giữa PZEM, WebSocket, MQTT và HTTP fallback.
- [Fix] Đồng bộ lưu `lastRawPzemKwh` (`saveRolloverState`) cùng chu kỳ 60s với `saveEnergyCounters` trong `main.cpp` để tránh cộng lặp điện năng sau khi mất điện/khởi động lại.
- [UI:api] & [Backend] Đưa MQTT Broker mặc định về **TCP `1883`** (gỡ nhãn nhầm 1884/WSS), bổ sung hot-reload kết nối lại ngay khi bấm Lưu mà không cần khởi động lại ESP32, và hiển thị trực tiếp trạng thái/mã lỗi kết nối MQTT (`-2 TCP`, `4 Auth`, `5 ACL`, ...).
- [Fix] & [Backend] Nâng cấp driver DS3231 và PZEM-004T v3.0 với khóa FreeRTOS mutex an toàn đa lõi, tự phục hồi hot-plug I2C, resync khung Modbus chống lệch byte nhiễu, tự dò slave `0xF8`/`0x01` và tự đồng bộ Dashboard qua HTTP Polling 5s (`/api/v1/telemetry`) khi WebSocket `8084` gián đoạn.
- [UI:ap] & [Backend] Khắc phục lỗi mất link IP/mDNS khi rời popup Wi-Fi iOS/Android bằng nút **Sao Chép Link** một chạm (chạy trên HTTP LAN), giữ link mở sang tab trình duyệt riêng và API `POST /api/v1/captive/release` trả `Success` có chủ đích cho iOS CNA.
- [UI:auth] Khắc phục lỗi mất focus khi bấm nút ẩn/hiện mật khẩu (`👁️`/`🙈`) và bổ sung xử lý phím `Enter`/`NumpadEnter` đồng nhất trên màn hình đăng nhập và toàn bộ biểu mẫu.
- [UI:ota] Loại bỏ khung ghi chú cập nhật dài dòng (`NỘI DUNG CẬP NHẬT`) dưới mục chọn phiên bản OTA giúp giao diện gọn nhẹ hơn.
- [UI:system] Gỡ bỏ 3 dòng thông tin phần cứng tĩnh (`Đồng hồ RTC`, `Module Đo PZEM`, `Nút Bấm & LED`) khỏi bảng Thông Tin Hệ Thống (Tab 6) để giao diện gọn gàng hơn.
- [UI:footer] Rút gọn dòng chân trang thành `Công Tơ Điện Tử Thông Minh SME-02 © 2026`.
- [UI:license] Sửa lỗi nút **Sao Chép MAC** (cổng khóa License) và **Xuất Thông Tin Chip** (Tab 3) không hoạt động trên HTTP nội bộ (`192.168.x.x` / `.local`) bằng cơ chế fallback `execCommand('copy')` đồng bộ + `prompt` thủ công.
- [Chore] Tái thiết kế `esp32minimal` (`firmware_minimal.bin`) thành firmware recovery/OTA độc lập (`src/minimal_main.cpp`): loại bỏ đăng nhập và toàn bộ module đo/MQTT/WS/UI nặng, chỉ giữ kết nối Wi-Fi/mDNS/AP dự phòng và 1 trang nạp **Firmware (.bin)** duy nhất (hỗ trợ giải mã gói OTA).

### v1.1.0 (2026-11-15) - Salt: `v1` | FW: 1608 KB
- [UI:auth] Bổ sung hỗ trợ phím Enter và nút 'Go/Done' trên bàn phím ảo di động để gửi form và đăng nhập tức thì trên toàn bộ các màn hình (Login, Đổi mật khẩu, AP Mode, Cài đặt Wi-Fi, Tài khoản, Biểu giá, MQTT, OTA).
- [UI:auth] Triển khai kiến trúc phiên đăng nhập bảo mật đa thiết bị (Per-Client Session Token qua X-Auth-Token), chặn triệt để rò rỉ quyền vào Incognito/máy khác và bổ sung nút Đăng Xuất.
- [UI:account] Tích hợp API GET/POST /api/v1/account tải và cập nhật động Tên tài khoản (Username) và Mật khẩu quản trị, xóa bỏ hoàn toàn giá trị cứng admin.
- [UI:wifi] Nâng cấp nút ẩn/hiện mật khẩu (👁️ <-> 🙈) phản hồi trực quan và nạp mật khẩu đã lưu từ NVS giúp xem/chỉnh sửa mật khẩu Wi-Fi dễ dàng.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh: liên kết thời gian thực các thẻ Hôm qua, Tháng trước, Dòng đỉnh và huy hiệu trạng thái Header (RTC, Wi-Fi, MQTT).
- [Backend] Bổ sung API GET/POST /api/v1/tariff và GET/POST /api/v1/mqtt quản lý động toàn bộ biểu giá điện bậc thang, chu kỳ chốt số và thông số kết nối MQTT/API.
- [UI:ota] Bổ sung ô nhập và lưu đường dẫn cập nhật Firmware OTA từ xa (URL .bin) vào bộ nhớ NVS kèm cơ chế nạp tự động qua HTTPClient.
- [UI:license] Thêm nút ẩn/hiện mật khẩu (👁️) cho trường License Key, hiển thị MAC thật và liên kết API GET /api/v1/license đồng bộ bản quyền.
- [Backend] Bổ sung API GET /api/v1/wifi tải danh sách 3 SSID đã lưu và API GET/POST /api/v1/ota/url quản lý đường dẫn nạp firmware từ xa.
- [UI:ap] Tích hợp màn hình theo dõi và trả về trực tiếp IP Router cấp (LAN IP) ngay trên giao diện 192.168.4.1 kèm liên kết mDNS và nút bấm mở trang quản trị.
- [Backend] Đặt Hostname ESP32 đồng bộ theo tên AP (SME_<MAC>), tích hợp mDNS responder động duy nhất (http://sme-<mac>.local) và giữ SoftAP chạy thêm 90s để báo IP cho client trước khi tắt.
- [Backend] Triển khai cơ chế Wi-Fi Dual-Mode WIFI_AP_STA kết nối song song: tự động chạy ngầm kết nối lại Router mỗi 30s mà không gián đoạn đo đếm Core 1 hay reset chip.
- [UI:onboarding] Triển khai hoàn chỉnh State Machine 4 màn hình: Cài đặt AP Wi-Fi (192.168.4.1) ➔ Đăng nhập LAN ➔ Bắt buộc đổi mật khẩu Admin ➔ Cổng khóa License (khóa API, hiện MAC, kích hoạt, reboot, factory reset) ➔ Full Web.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh trên Dashboard, khởi tạo số đo mặc định 0.0 và cập nhật thời gian thực từ PZEM-004T v3.
- [UI:system] Bổ sung nút "Khởi Động Lại (Reboot)" bên cạnh nút "Khôi Phục Cài Đặt Gốc" trong Full Web và loại bỏ hoàn toàn trường email.
- [Backend] Khóa dữ liệu API Telemetry và WebSocket khi thiết bị chưa kích hoạt bản quyền License Key hợp lệ.
- [Fix] Khắc phục lỗi PlatformIO thiếu cấu hình board_build.filesystem = littlefs dẫn đến nạp nhầm spiffs.bin và LittleFS tự format trắng.
- [UI:fs] Tích hợp bộ nạp giao diện nhúng PROGMEM Gzip dự phòng (embedded_ui.h) đảm bảo luôn hiển thị 100% giao diện kể cả khi chưa nạp LittleFS.
- [Chore] Bổ sung script flash_all.bat nạp tự động trọn gói 2 bước: Firmware + LittleFS trong 1 lần chạy duy nhất.
- [UI:ota] Bổ sung lựa chọn radio nạp Firmware / Filesystem OTA kèm thanh tiến trình và huy hiệu Chip ID F2124B00 trên giao diện web.
- [Backend] Tích hợp bộ xử lý OTA đa phân vùng: U_FLASH cho Firmware .bin, U_SPIFFS cho Filesystem .bin, và nạp trực tiếp file tĩnh (.html) vào LittleFS.
- [Chore] Đưa thư mục sme-PWAsmartconfig-esp32 vào trong ESP32-SME, cấu hình .gitignore cách ly hoàn toàn hai repository độc lập.
- [UI:fs] Tích hợp form tải trực tiếp file giao diện vào LittleFS qua Web (192.168.4.1) và script upload_fs.bat nạp nhanh qua USB.
- [Chore] Khởi tạo tài liệu README.md toàn diện về phần cứng, pinout, máy trạng thái nút bấm và cập nhật quy tắc đồng bộ README trong AGENTS.md.
- [Backend] Hoàn thiện trọn bộ mã nguồn firmware SME-02: Driver PZEM-004T v3 Modbus RTU, DS3231 RTC, Button FSM (GPIO 23), 3 LED Controller, NVS Storage, Multi-SSID Wi-Fi, WebServer, WebSocket 8084 và MQTT 1884.
- [Perf] Tối ưu hóa phân vùng min_spiffs (Flash 66%, RAM 16%), chạy FreeRTOS đa lõi không nghẽn và loại bỏ hoàn toàn cảnh báo biên dịch.
- [Backend] Cập nhật app_config.h và kiến trúc FreeRTOS Dual-Core, phân chia Core 0 (Network) và Core 1 (Sensor/IO), máy trạng thái nút nhấn GPIO 23.
- [UI:dashboard] Xây dựng bản mẫu giao diện người dùng hoàn chỉnh (public/prototype_ui.html) chuẩn UX/UI Pro Max chạy Offline và tối ưu bộ nhớ Flash cho ESP32.
- [Backend] Hoàn thiện bản thiết kế kiến trúc hệ thống SME-02, sơ đồ luồng dữ liệu, bảo mật License HMAC-SHA256 và cơ chế vòng đệm 90 ngày.
- [Backend] Khởi tạo mã nguồn mẫu chẩn đoán phần cứng ESP32 (Kiểm tra chip, Wi-Fi scan, telemetry heap, LED heartbeat và Serial CLI).
- [Chore] Cấu hình PlatformIO môi trường esp32dev cùng các script nạp flash_test.bat và monitor.bat tự động.
- [Backend] Tách `LICENSE_SALT_SECRET` và `LICENSE_SALT_VERSION` sang `.env` (nạp lúc biên dịch qua `load_env.py`), loại bỏ hoàn toàn Salt bí mật khỏi mã nguồn GitHub.
- [Backend] Nâng cấp OTA HTTPS hỗ trợ nạp đồng thời System (`U_SPIFFS` littlefs.bin) + Firmware (`U_FLASH`), kiểm tra dung lượng (`check_space`), nạp vòng 2 bước qua `esp32minimal` và quay về bản cũ (`rollback`).
- [UI:ota] Tích hợp danh sách chọn phiên bản từ `manifest.json` repo `sme-fimware-release`, hiển thị changelog 1-2 dòng, cảnh báo đổi Salt và nút kiểm tra dung lượng.
- [UI:license] Bổ sung hiển thị FW Version / Salt Version và nút "Quay Về Firmware Cũ Trước Khi Update" trên màn hình khóa License.
- [Chore] Hợp nhất quy trình phát hành vào `release.bat`: tự động tạo/ghi đè GitHub Release chính thức (qua GitHub REST API kèm file `.bin` gắn số phiên bản) cho cả repo gốc `ESP32-SME` lẫn repo binary OTA `sme-fimware-release` (bao gồm `manifest.json` & `fw_salt_sync.json` AES-256/HMAC), loại bỏ script rời `release_firmware.bat/.ps1`.
- [Fix] Chuẩn hóa 100% mã ASCII (`\uXXXX` runtime) cho `release_firmware.ps1`/`release.ps1`/`tag.ps1` chống mất BOM, khắc phục `NativeCommandError` khi chạy Git trong `release_firmware.ps1` và xử lý lỗi báo đỏ IDE (`load_env.py`, `.clangd`).
- [Chore] Bổ sung script build_ota.bat tự động biên dịch và gom file .bin (Firmware và Filesystem LittleFS) phục vụ nâng cấp từ xa qua OTA.
- [UI:dashboard] Đồng bộ hiển thị phiên bản Firmware FW v1.0.3 trên thanh tiêu đề và cập nhật động qua API Telemetry/Status.
- [Chore] Nâng cấp tag.ps1/release.ps1 tự động đồng bộ phiên bản Git vào include/app_config.h, data/index.html và public/prototype_ui.html.
- [Backend] Tích hợp endpoint API /api/v1/wifi/stop_ap hỗ trợ tắt SoftAP chủ động từ Web Client giúp điện thoại tự động chuyển về Wi-Fi Router.
- [Backend] Kích hoạt CORS (enableCORS) và hỗ trợ lưu cấu hình Wi-Fi cả dạng JSON lẫn URL-encoded form data tương thích PWA Smart Config.
- [Backend] Bổ sung bí danh API /api/v1/wifi/save và /api/v1/license/save đồng bộ giao thức nạp cấu hình ngoại tuyến.
- [Fix] Loại bỏ khối 2 nút "Khởi Động Lại / Khôi Phục Gốc" bị dán trùng lặp bên ngoài cổng License, trả lại thanh Header Full Web gọn gàng đúng thiết kế.
- [Fix] Đọc địa chỉ MAC trực tiếp từ eFuse phần cứng (esp_read_mac) khắc phục triệt để lỗi DHCP Hostname router bị trả về đuôi SME_000000000000.
- [Fix] Giữ nguyên kết nối STA khi quét Wi-Fi trong chế độ Client, loại bỏ hoàn toàn lỗi ngắt mạng và timeout khi quét Wi-Fi từ Full Web.
- [Fix] Xóa bỏ 100% dữ liệu mockup tĩnh trong bảng Hardware Tab 6 và thẻ License Tab 3, thay thế bằng dữ liệu phần cứng thời gian thực.
- [Fix] Xóa bỏ hoàn toàn chuỗi Wi-Fi mẫu NhaTro_Tang1 còn sót lại trong NVS default và bổ sung cập nhật m_config tức thì sau khi lưu API.
- [Fix] Khắc phục triệt để lỗi ERR_CONNECTION_TIMED_OUT khi quét Wi-Fi bằng cơ chế scan theo yêu cầu (on-demand), giải phóng trạng thái STA connecting và tối ưu thời gian quét 1.5s.
- [Fix] Khắc phục triệt để lỗi cú pháp JavaScript (newline trong alert) làm treo script trình duyệt; kích hoạt ẩn mặc định #screen-full-app và ưu tiên mở ngay AP gate trên 192.168.4.1.
- [Fix] Khắc phục triệt để lỗi phân tích cú pháp ký tự tiếng Việt trong tag.ps1/release.ps1 và chuyển tag.bat/release.bat sang chế độ nạp UTF-8 scriptblock.
- [Fix] Khắc phục lỗi Resolve-Path với public\version.json chưa tồn tại trong tag.ps1 và release.ps1 bằng GetFullPath.
- [Fix] Khắc phục lỗi cú pháp mã hóa tiếng Việt (ANSI vs UTF-8) trên Windows PowerShell cho tag.ps1 và release.ps1 bằng UTF-8 BOM.
- [Fix] Khắc phục lỗi WinError 183 trong PlatformIO builder gây crash khởi tạo metadata và bổ sung .vscode/tasks.json.
- [Fix] Bổ sung tự động dò tìm đường dẫn pio trong flash_test.bat và monitor.bat khi chưa add vào PATH.
- [Fix] Bổ sung thư viện esp_chip_info.h và chuẩn hóa format specifier tương thích ESP-IDF v5 (Arduino core 3.x).
- [Fix] Cấu hình c_cpp_properties.json, compile_commands.json và stdint.h khắc phục lỗi clang thiếu Arduino.h trên VSCode.

### v1.0.5 (2026-11-14) - Salt: `v1` | FW: 1608 KB
- [UI:auth] Bổ sung hỗ trợ phím Enter và nút 'Go/Done' trên bàn phím ảo di động để gửi form và đăng nhập tức thì trên toàn bộ các màn hình (Login, Đổi mật khẩu, AP Mode, Cài đặt Wi-Fi, Tài khoản, Biểu giá, MQTT, OTA).
- [UI:auth] Triển khai kiến trúc phiên đăng nhập bảo mật đa thiết bị (Per-Client Session Token qua X-Auth-Token), chặn triệt để rò rỉ quyền vào Incognito/máy khác và bổ sung nút Đăng Xuất.
- [UI:account] Tích hợp API GET/POST /api/v1/account tải và cập nhật động Tên tài khoản (Username) và Mật khẩu quản trị, xóa bỏ hoàn toàn giá trị cứng admin.
- [UI:wifi] Nâng cấp nút ẩn/hiện mật khẩu (👁️ <-> 🙈) phản hồi trực quan và nạp mật khẩu đã lưu từ NVS giúp xem/chỉnh sửa mật khẩu Wi-Fi dễ dàng.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh: liên kết thời gian thực các thẻ Hôm qua, Tháng trước, Dòng đỉnh và huy hiệu trạng thái Header (RTC, Wi-Fi, MQTT).
- [Backend] Bổ sung API GET/POST /api/v1/tariff và GET/POST /api/v1/mqtt quản lý động toàn bộ biểu giá điện bậc thang, chu kỳ chốt số và thông số kết nối MQTT/API.
- [UI:ota] Bổ sung ô nhập và lưu đường dẫn cập nhật Firmware OTA từ xa (URL .bin) vào bộ nhớ NVS kèm cơ chế nạp tự động qua HTTPClient.
- [UI:license] Thêm nút ẩn/hiện mật khẩu (👁️) cho trường License Key, hiển thị MAC thật và liên kết API GET /api/v1/license đồng bộ bản quyền.
- [Backend] Bổ sung API GET /api/v1/wifi tải danh sách 3 SSID đã lưu và API GET/POST /api/v1/ota/url quản lý đường dẫn nạp firmware từ xa.
- [UI:ap] Tích hợp màn hình theo dõi và trả về trực tiếp IP Router cấp (LAN IP) ngay trên giao diện 192.168.4.1 kèm liên kết mDNS và nút bấm mở trang quản trị.
- [Backend] Đặt Hostname ESP32 đồng bộ theo tên AP (SME_<MAC>), tích hợp mDNS responder động duy nhất (http://sme-<mac>.local) và giữ SoftAP chạy thêm 90s để báo IP cho client trước khi tắt.
- [Backend] Triển khai cơ chế Wi-Fi Dual-Mode WIFI_AP_STA kết nối song song: tự động chạy ngầm kết nối lại Router mỗi 30s mà không gián đoạn đo đếm Core 1 hay reset chip.
- [UI:onboarding] Triển khai hoàn chỉnh State Machine 4 màn hình: Cài đặt AP Wi-Fi (192.168.4.1) ➔ Đăng nhập LAN ➔ Bắt buộc đổi mật khẩu Admin ➔ Cổng khóa License (khóa API, hiện MAC, kích hoạt, reboot, factory reset) ➔ Full Web.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh trên Dashboard, khởi tạo số đo mặc định 0.0 và cập nhật thời gian thực từ PZEM-004T v3.
- [UI:system] Bổ sung nút "Khởi Động Lại (Reboot)" bên cạnh nút "Khôi Phục Cài Đặt Gốc" trong Full Web và loại bỏ hoàn toàn trường email.
- [Backend] Khóa dữ liệu API Telemetry và WebSocket khi thiết bị chưa kích hoạt bản quyền License Key hợp lệ.
- [Fix] Khắc phục lỗi PlatformIO thiếu cấu hình board_build.filesystem = littlefs dẫn đến nạp nhầm spiffs.bin và LittleFS tự format trắng.
- [UI:fs] Tích hợp bộ nạp giao diện nhúng PROGMEM Gzip dự phòng (embedded_ui.h) đảm bảo luôn hiển thị 100% giao diện kể cả khi chưa nạp LittleFS.
- [Chore] Bổ sung script flash_all.bat nạp tự động trọn gói 2 bước: Firmware + LittleFS trong 1 lần chạy duy nhất.
- [UI:ota] Bổ sung lựa chọn radio nạp Firmware / Filesystem OTA kèm thanh tiến trình và huy hiệu Chip ID F2124B00 trên giao diện web.
- [Backend] Tích hợp bộ xử lý OTA đa phân vùng: U_FLASH cho Firmware .bin, U_SPIFFS cho Filesystem .bin, và nạp trực tiếp file tĩnh (.html) vào LittleFS.
- [Chore] Đưa thư mục sme-PWAsmartconfig-esp32 vào trong ESP32-SME, cấu hình .gitignore cách ly hoàn toàn hai repository độc lập.
- [UI:fs] Tích hợp form tải trực tiếp file giao diện vào LittleFS qua Web (192.168.4.1) và script upload_fs.bat nạp nhanh qua USB.
- [Chore] Khởi tạo tài liệu README.md toàn diện về phần cứng, pinout, máy trạng thái nút bấm và cập nhật quy tắc đồng bộ README trong AGENTS.md.
- [Backend] Hoàn thiện trọn bộ mã nguồn firmware SME-02: Driver PZEM-004T v3 Modbus RTU, DS3231 RTC, Button FSM (GPIO 23), 3 LED Controller, NVS Storage, Multi-SSID Wi-Fi, WebServer, WebSocket 8084 và MQTT 1884.
- [Perf] Tối ưu hóa phân vùng min_spiffs (Flash 66%, RAM 16%), chạy FreeRTOS đa lõi không nghẽn và loại bỏ hoàn toàn cảnh báo biên dịch.
- [Backend] Cập nhật app_config.h và kiến trúc FreeRTOS Dual-Core, phân chia Core 0 (Network) và Core 1 (Sensor/IO), máy trạng thái nút nhấn GPIO 23.
- [UI:dashboard] Xây dựng bản mẫu giao diện người dùng hoàn chỉnh (public/prototype_ui.html) chuẩn UX/UI Pro Max chạy Offline và tối ưu bộ nhớ Flash cho ESP32.
- [Backend] Hoàn thiện bản thiết kế kiến trúc hệ thống SME-02, sơ đồ luồng dữ liệu, bảo mật License HMAC-SHA256 và cơ chế vòng đệm 90 ngày.
- [Backend] Khởi tạo mã nguồn mẫu chẩn đoán phần cứng ESP32 (Kiểm tra chip, Wi-Fi scan, telemetry heap, LED heartbeat và Serial CLI).
- [Chore] Cấu hình PlatformIO môi trường esp32dev cùng các script nạp flash_test.bat và monitor.bat tự động.
- [Backend] Tách `LICENSE_SALT_SECRET` và `LICENSE_SALT_VERSION` sang `.env` (nạp lúc biên dịch qua `load_env.py`), loại bỏ hoàn toàn Salt bí mật khỏi mã nguồn GitHub.
- [Backend] Nâng cấp OTA HTTPS hỗ trợ nạp đồng thời System (`U_SPIFFS` littlefs.bin) + Firmware (`U_FLASH`), kiểm tra dung lượng (`check_space`), nạp vòng 2 bước qua `esp32minimal` và quay về bản cũ (`rollback`).
- [UI:ota] Tích hợp danh sách chọn phiên bản từ `manifest.json` repo `sme-fimware-release`, hiển thị changelog 1-2 dòng, cảnh báo đổi Salt và nút kiểm tra dung lượng.
- [UI:license] Bổ sung hiển thị FW Version / Salt Version và nút "Quay Về Firmware Cũ Trước Khi Update" trên màn hình khóa License.
- [Chore] Tạo `release_firmware.bat` tự động biên dịch (FW + System + Minimal), tự động tổng hợp ghi chú thay đổi, mã hóa AES-256 + HMAC-SHA256 gói `fw_salt_sync.json` (`encrypted_bundle`) bằng `MASTER_APP_SECRET` trong `.env` và đẩy bản binary sạch bằng tài khoản Git `ngonluarecca` lên repo OTA; cập nhật `tag.ps1`/`release.ps1` xuất kèm `.bin`.
- [Fix] Chuẩn hóa 100% mã ASCII (`\uXXXX` runtime) cho `release_firmware.ps1`/`release.ps1`/`tag.ps1` chống mất BOM, khắc phục `NativeCommandError` khi chạy Git trong `release_firmware.ps1` và xử lý lỗi báo đỏ IDE (`load_env.py`, `.clangd`).
- [Chore] Bổ sung script build_ota.bat tự động biên dịch và gom file .bin (Firmware và Filesystem LittleFS) phục vụ nâng cấp từ xa qua OTA.
- [UI:dashboard] Đồng bộ hiển thị phiên bản Firmware FW v1.0.3 trên thanh tiêu đề và cập nhật động qua API Telemetry/Status.
- [Chore] Nâng cấp tag.ps1/release.ps1 tự động đồng bộ phiên bản Git vào include/app_config.h, data/index.html và public/prototype_ui.html.
- [Backend] Tích hợp endpoint API /api/v1/wifi/stop_ap hỗ trợ tắt SoftAP chủ động từ Web Client giúp điện thoại tự động chuyển về Wi-Fi Router.
- [Backend] Kích hoạt CORS (enableCORS) và hỗ trợ lưu cấu hình Wi-Fi cả dạng JSON lẫn URL-encoded form data tương thích PWA Smart Config.
- [Backend] Bổ sung bí danh API /api/v1/wifi/save và /api/v1/license/save đồng bộ giao thức nạp cấu hình ngoại tuyến.
- [Fix] Loại bỏ khối 2 nút "Khởi Động Lại / Khôi Phục Gốc" bị dán trùng lặp bên ngoài cổng License, trả lại thanh Header Full Web gọn gàng đúng thiết kế.
- [Fix] Đọc địa chỉ MAC trực tiếp từ eFuse phần cứng (esp_read_mac) khắc phục triệt để lỗi DHCP Hostname router bị trả về đuôi SME_000000000000.
- [Fix] Giữ nguyên kết nối STA khi quét Wi-Fi trong chế độ Client, loại bỏ hoàn toàn lỗi ngắt mạng và timeout khi quét Wi-Fi từ Full Web.
- [Fix] Xóa bỏ 100% dữ liệu mockup tĩnh trong bảng Hardware Tab 6 và thẻ License Tab 3, thay thế bằng dữ liệu phần cứng thời gian thực.
- [Fix] Xóa bỏ hoàn toàn chuỗi Wi-Fi mẫu NhaTro_Tang1 còn sót lại trong NVS default và bổ sung cập nhật m_config tức thì sau khi lưu API.
- [Fix] Khắc phục triệt để lỗi ERR_CONNECTION_TIMED_OUT khi quét Wi-Fi bằng cơ chế scan theo yêu cầu (on-demand), giải phóng trạng thái STA connecting và tối ưu thời gian quét 1.5s.
- [Fix] Khắc phục triệt để lỗi cú pháp JavaScript (newline trong alert) làm treo script trình duyệt; kích hoạt ẩn mặc định #screen-full-app và ưu tiên mở ngay AP gate trên 192.168.4.1.
- [Fix] Khắc phục triệt để lỗi phân tích cú pháp ký tự tiếng Việt trong tag.ps1/release.ps1 và chuyển tag.bat/release.bat sang chế độ nạp UTF-8 scriptblock.
- [Fix] Khắc phục lỗi Resolve-Path với public\version.json chưa tồn tại trong tag.ps1 và release.ps1 bằng GetFullPath.
- [Fix] Khắc phục lỗi cú pháp mã hóa tiếng Việt (ANSI vs UTF-8) trên Windows PowerShell cho tag.ps1 và release.ps1 bằng UTF-8 BOM.
- [Fix] Khắc phục lỗi WinError 183 trong PlatformIO builder gây crash khởi tạo metadata và bổ sung .vscode/tasks.json.
- [Fix] Bổ sung tự động dò tìm đường dẫn pio trong flash_test.bat và monitor.bat khi chưa add vào PATH.
- [Fix] Bổ sung thư viện esp_chip_info.h và chuẩn hóa format specifier tương thích ESP-IDF v5 (Arduino core 3.x).
- [Fix] Cấu hình c_cpp_properties.json, compile_commands.json và stdint.h khắc phục lỗi clang thiếu Arduino.h trên VSCode.

### v1.0.4 (2026-11-14) - Salt: `v1` | FW: 1608 KB
- [UI:auth] Bổ sung hỗ trợ phím Enter và nút 'Go/Done' trên bàn phím ảo di động để gửi form và đăng nhập tức thì trên toàn bộ các màn hình (Login, Đổi mật khẩu, AP Mode, Cài đặt Wi-Fi, Tài khoản, Biểu giá, MQTT, OTA).
- [UI:auth] Triển khai kiến trúc phiên đăng nhập bảo mật đa thiết bị (Per-Client Session Token qua X-Auth-Token), chặn triệt để rò rỉ quyền vào Incognito/máy khác và bổ sung nút Đăng Xuất.
- [UI:account] Tích hợp API GET/POST /api/v1/account tải và cập nhật động Tên tài khoản (Username) và Mật khẩu quản trị, xóa bỏ hoàn toàn giá trị cứng admin.
- [UI:wifi] Nâng cấp nút ẩn/hiện mật khẩu (👁️ <-> 🙈) phản hồi trực quan và nạp mật khẩu đã lưu từ NVS giúp xem/chỉnh sửa mật khẩu Wi-Fi dễ dàng.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh: liên kết thời gian thực các thẻ Hôm qua, Tháng trước, Dòng đỉnh và huy hiệu trạng thái Header (RTC, Wi-Fi, MQTT).
- [Backend] Bổ sung API GET/POST /api/v1/tariff và GET/POST /api/v1/mqtt quản lý động toàn bộ biểu giá điện bậc thang, chu kỳ chốt số và thông số kết nối MQTT/API.
- [UI:ota] Bổ sung ô nhập và lưu đường dẫn cập nhật Firmware OTA từ xa (URL .bin) vào bộ nhớ NVS kèm cơ chế nạp tự động qua HTTPClient.
- [UI:license] Thêm nút ẩn/hiện mật khẩu (👁️) cho trường License Key, hiển thị MAC thật và liên kết API GET /api/v1/license đồng bộ bản quyền.
- [Backend] Bổ sung API GET /api/v1/wifi tải danh sách 3 SSID đã lưu và API GET/POST /api/v1/ota/url quản lý đường dẫn nạp firmware từ xa.
- [UI:ap] Tích hợp màn hình theo dõi và trả về trực tiếp IP Router cấp (LAN IP) ngay trên giao diện 192.168.4.1 kèm liên kết mDNS và nút bấm mở trang quản trị.
- [Backend] Đặt Hostname ESP32 đồng bộ theo tên AP (SME_<MAC>), tích hợp mDNS responder động duy nhất (http://sme-<mac>.local) và giữ SoftAP chạy thêm 90s để báo IP cho client trước khi tắt.
- [Backend] Triển khai cơ chế Wi-Fi Dual-Mode WIFI_AP_STA kết nối song song: tự động chạy ngầm kết nối lại Router mỗi 30s mà không gián đoạn đo đếm Core 1 hay reset chip.
- [UI:onboarding] Triển khai hoàn chỉnh State Machine 4 màn hình: Cài đặt AP Wi-Fi (192.168.4.1) ➔ Đăng nhập LAN ➔ Bắt buộc đổi mật khẩu Admin ➔ Cổng khóa License (khóa API, hiện MAC, kích hoạt, reboot, factory reset) ➔ Full Web.
- [UI:dashboard] Xóa bỏ 100% dữ liệu mẫu mockup tĩnh trên Dashboard, khởi tạo số đo mặc định 0.0 và cập nhật thời gian thực từ PZEM-004T v3.
- [UI:system] Bổ sung nút "Khởi Động Lại (Reboot)" bên cạnh nút "Khôi Phục Cài Đặt Gốc" trong Full Web và loại bỏ hoàn toàn trường email.
- [Backend] Khóa dữ liệu API Telemetry và WebSocket khi thiết bị chưa kích hoạt bản quyền License Key hợp lệ.
- [Fix] Khắc phục lỗi PlatformIO thiếu cấu hình board_build.filesystem = littlefs dẫn đến nạp nhầm spiffs.bin và LittleFS tự format trắng.
- [UI:fs] Tích hợp bộ nạp giao diện nhúng PROGMEM Gzip dự phòng (embedded_ui.h) đảm bảo luôn hiển thị 100% giao diện kể cả khi chưa nạp LittleFS.
- [Chore] Bổ sung script flash_all.bat nạp tự động trọn gói 2 bước: Firmware + LittleFS trong 1 lần chạy duy nhất.
- [UI:ota] Bổ sung lựa chọn radio nạp Firmware / Filesystem OTA kèm thanh tiến trình và huy hiệu Chip ID F2124B00 trên giao diện web.
- [Backend] Tích hợp bộ xử lý OTA đa phân vùng: U_FLASH cho Firmware .bin, U_SPIFFS cho Filesystem .bin, và nạp trực tiếp file tĩnh (.html) vào LittleFS.
- [Chore] Đưa thư mục sme-PWAsmartconfig-esp32 vào trong ESP32-SME, cấu hình .gitignore cách ly hoàn toàn hai repository độc lập.
- [UI:fs] Tích hợp form tải trực tiếp file giao diện vào LittleFS qua Web (192.168.4.1) và script upload_fs.bat nạp nhanh qua USB.
- [Chore] Khởi tạo tài liệu README.md toàn diện về phần cứng, pinout, máy trạng thái nút bấm và cập nhật quy tắc đồng bộ README trong AGENTS.md.
- [Backend] Hoàn thiện trọn bộ mã nguồn firmware SME-02: Driver PZEM-004T v3 Modbus RTU, DS3231 RTC, Button FSM (GPIO 23), 3 LED Controller, NVS Storage, Multi-SSID Wi-Fi, WebServer, WebSocket 8084 và MQTT 1884.
- [Perf] Tối ưu hóa phân vùng min_spiffs (Flash 66%, RAM 16%), chạy FreeRTOS đa lõi không nghẽn và loại bỏ hoàn toàn cảnh báo biên dịch.
- [Backend] Cập nhật app_config.h và kiến trúc FreeRTOS Dual-Core, phân chia Core 0 (Network) và Core 1 (Sensor/IO), máy trạng thái nút nhấn GPIO 23.
- [UI:dashboard] Xây dựng bản mẫu giao diện người dùng hoàn chỉnh (public/prototype_ui.html) chuẩn UX/UI Pro Max chạy Offline và tối ưu bộ nhớ Flash cho ESP32.
- [Backend] Hoàn thiện bản thiết kế kiến trúc hệ thống SME-02, sơ đồ luồng dữ liệu, bảo mật License HMAC-SHA256 và cơ chế vòng đệm 90 ngày.
- [Backend] Khởi tạo mã nguồn mẫu chẩn đoán phần cứng ESP32 (Kiểm tra chip, Wi-Fi scan, telemetry heap, LED heartbeat và Serial CLI).
- [Chore] Cấu hình PlatformIO môi trường esp32dev cùng các script nạp flash_test.bat và monitor.bat tự động.
- [Backend] Tách `LICENSE_SALT_SECRET` và `LICENSE_SALT_VERSION` sang `.env` (nạp lúc biên dịch qua `load_env.py`), loại bỏ hoàn toàn Salt bí mật khỏi mã nguồn GitHub.
- [Backend] Nâng cấp OTA HTTPS hỗ trợ nạp đồng thời System (`U_SPIFFS` littlefs.bin) + Firmware (`U_FLASH`), kiểm tra dung lượng (`check_space`), nạp vòng 2 bước qua `esp32minimal` và quay về bản cũ (`rollback`).
- [UI:ota] Tích hợp danh sách chọn phiên bản từ `manifest.json` repo `sme-fimware-release`, hiển thị changelog 1-2 dòng, cảnh báo đổi Salt và nút kiểm tra dung lượng.
- [UI:license] Bổ sung hiển thị FW Version / Salt Version và nút "Quay Về Firmware Cũ Trước Khi Update" trên màn hình khóa License.
- [Chore] Tạo `release_firmware.bat` tự động biên dịch (FW + System + Minimal), nhập note mô tả thay đổi và đẩy bản binary sạch lên repo phát hành OTA; cập nhật `tag.ps1`/`release.ps1` xuất kèm `.bin`.
- [Fix] Chuẩn hóa 100% mã ASCII (`\uXXXX` runtime) cho `release_firmware.ps1`/`release.ps1`/`tag.ps1` chống mất BOM, khắc phục `NativeCommandError` khi chạy Git trong `release_firmware.ps1` và xử lý lỗi báo đỏ IDE (`load_env.py`, `.clangd`).
- [Chore] Bổ sung script build_ota.bat tự động biên dịch và gom file .bin (Firmware và Filesystem LittleFS) phục vụ nâng cấp từ xa qua OTA.
- [UI:dashboard] Đồng bộ hiển thị phiên bản Firmware FW v1.0.3 trên thanh tiêu đề và cập nhật động qua API Telemetry/Status.
- [Chore] Nâng cấp tag.ps1/release.ps1 tự động đồng bộ phiên bản Git vào include/app_config.h, data/index.html và public/prototype_ui.html.
- [Backend] Tích hợp endpoint API /api/v1/wifi/stop_ap hỗ trợ tắt SoftAP chủ động từ Web Client giúp điện thoại tự động chuyển về Wi-Fi Router.
- [Backend] Kích hoạt CORS (enableCORS) và hỗ trợ lưu cấu hình Wi-Fi cả dạng JSON lẫn URL-encoded form data tương thích PWA Smart Config.
- [Backend] Bổ sung bí danh API /api/v1/wifi/save và /api/v1/license/save đồng bộ giao thức nạp cấu hình ngoại tuyến.
- [Fix] Loại bỏ khối 2 nút "Khởi Động Lại / Khôi Phục Gốc" bị dán trùng lặp bên ngoài cổng License, trả lại thanh Header Full Web gọn gàng đúng thiết kế.
- [Fix] Đọc địa chỉ MAC trực tiếp từ eFuse phần cứng (esp_read_mac) khắc phục triệt để lỗi DHCP Hostname router bị trả về đuôi SME_000000000000.
- [Fix] Giữ nguyên kết nối STA khi quét Wi-Fi trong chế độ Client, loại bỏ hoàn toàn lỗi ngắt mạng và timeout khi quét Wi-Fi từ Full Web.
- [Fix] Xóa bỏ 100% dữ liệu mockup tĩnh trong bảng Hardware Tab 6 và thẻ License Tab 3, thay thế bằng dữ liệu phần cứng thời gian thực.
- [Fix] Xóa bỏ hoàn toàn chuỗi Wi-Fi mẫu NhaTro_Tang1 còn sót lại trong NVS default và bổ sung cập nhật m_config tức thì sau khi lưu API.
- [Fix] Khắc phục triệt để lỗi ERR_CONNECTION_TIMED_OUT khi quét Wi-Fi bằng cơ chế scan theo yêu cầu (on-demand), giải phóng trạng thái STA connecting và tối ưu thời gian quét 1.5s.
- [Fix] Khắc phục triệt để lỗi cú pháp JavaScript (newline trong alert) làm treo script trình duyệt; kích hoạt ẩn mặc định #screen-full-app và ưu tiên mở ngay AP gate trên 192.168.4.1.
- [Fix] Khắc phục triệt để lỗi phân tích cú pháp ký tự tiếng Việt trong tag.ps1/release.ps1 và chuyển tag.bat/release.bat sang chế độ nạp UTF-8 scriptblock.
- [Fix] Khắc phục lỗi Resolve-Path với public\version.json chưa tồn tại trong tag.ps1 và release.ps1 bằng GetFullPath.
- [Fix] Khắc phục lỗi cú pháp mã hóa tiếng Việt (ANSI vs UTF-8) trên Windows PowerShell cho tag.ps1 và release.ps1 bằng UTF-8 BOM.
- [Fix] Khắc phục lỗi WinError 183 trong PlatformIO builder gây crash khởi tạo metadata và bổ sung .vscode/tasks.json.
- [Fix] Bổ sung tự động dò tìm đường dẫn pio trong flash_test.bat và monitor.bat khi chưa add vào PATH.
- [Fix] Bổ sung thư viện esp_chip_info.h và chuẩn hóa format specifier tương thích ESP-IDF v5 (Arduino core 3.x).
- [Fix] Cấu hình c_cpp_properties.json, compile_commands.json và stdint.h khắc phục lỗi clang thiếu Arduino.h trên VSCode.

