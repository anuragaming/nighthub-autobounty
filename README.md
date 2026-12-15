# Night Hub Auto Bounty — bản sửa (15/12/2026)

File: `AutoBountyCore_fixed.lua`

Bản gốc: `AutoBountyCore_pretty.lua` / `AutoBountyCore_clean.lua` trong zip
`NightHubAutoBounty.zip` (deobfuscate từ Luraph v15.2 ngày 06/12/2026).
Bản này giữ nguyên logic chính, chỉ sửa lỗi khởi động/khoảng trắng nguy hiểm.

## Đã sửa gì

1. **Lớp tương thích executor** ở đầu file:
   - `getgenv`, `newcclosure`, `checkcaller`, `getnamecallmethod`, `isfile`,
     `readfile`, `writefile`: tự tạo fallback nếu executor thiếu.
   - `request`: tự dò `request` → `syn.request` → `http_request` → `http.request`,
     có `pcall`; executor không có HTTP thì script vẫn chạy (chỉ mất hop server/webhook).
   - `Drawing`: nếu executor không có Drawing, tạo stub để ESP không làm chết script.
2. **Nhân vật / dữ liệu người chơi**
   - Chờ `LocalPlayer` trước khi đọc `.Team` (tránh lỗi nil khi inject sớm).
   - Chờ `leaderstats` và `Data.Level` của chính mình.
   - `CanTarget` kiểm tra `Data.Level` của mục tiêu thay vì index thẳng vào `arg.Data`.
3. **TeamCheck**: loại đồng đội theo team thực tế, không hard-code "Marines".
4. **HUD / kỹ năng**: `AtRisk`, `Skills.IsReady`, `WaitForChild` đều kiểm tra nil.
5. **Target UI**: bọc `SetTarget` + `GetUserThumbnailAsync` trong `pcall`, tránh chết
   vòng poll khi người chơi rời game giữa chừng.
6. **Bounty Lock**: kiểm tra `Bounty/Honor` trước khi đọc, tránh lỗi khi stat chưa load.
7. **Hook / effect**
   - Chỉ cài `hookmetamethod` nếu executor hỗ trợ; thiếu thì aim bằng namecall vẫn chạy
     ở mức cơ bản, script không chết.
   - `Mouse` module / `Receiver` / `Payload` / `Global` / `IsTransformed` / `BoatInfo`
     đều được `pcall` + kiểm tra tồn tại.
   - Lưu danh sách effect connection bị `Disable()` để có thể bật lại.
8. **Server hop / webhook**
   - Dùng `httpRequest` thay vì gọi `request` trực tiếp.
   - Chờ `__ServerBrowser` trước khi `InvokeServer`.
   - Webhook dựng payload gọn hơn, không crash nếu API avatar lỗi.
9. **Cleanup thủ công**: thêm `genv.AutoBountyUnload()` để dừng và khôi phục
   `Lighting.FogEnd`, `Intensity`, effect connection, `Mouse.Hit`, hook, UI.

## Cách chạy thử

1. Dùng executor có hỗ trợ Roblox Luau + `hookmetamethod` / `getconnections`
   (Delta, Codex, ... trên Android; hoặc executor PC tương ứng).
2. Vào Blox Fruits, tốt nhất là server riêng hoặc alt account.
3. Dán toàn bộ `AutoBountyCore_fixed.lua` vào executor và Execute.
4. UI "Auto Bounty" hiện ở giữa màn hình. Nếu không thấy UI, xem console lỗi.
5. Dừng: chạy `genv.AutoBountyUnload()` trong executor.

## Kiểm tra đã làm

- `luau-compile --only-parse`: pass (cú pháp Luau hợp lệ).
- Chạy trong mock Roblox (Instance, service, player, 1 mục tiêu, UI, vòng lặp chính,
  Heartbeat/RenderStepped/Stepped): chạy 12 giây, trạng thái "Hunting",
  không có warning/lỗi runtime.

## Lưu ý

- Chưa thể test trong Roblox thật ở môi trường này. Nếu game đổi tên remote/module
  (`CommF_`, `CommE`, `Effect`, `Modules.BoatInfo`, `__ServerBrowser`...), script sẽ
  bỏ qua phần đó thay vì chết, nhưng chức năng tương ứng có thể không hoạt động.
- Đây là script cheat, vi phạm ToS Roblox và có rủi ro ban tài khoản.
- File gốc trong zip không bị sửa.
