# LAB 21 · Báo cáo

Nhóm cá nhân: Dương Thị Huyền (2A202604077) · Máy: Windows CPU · Adapter: chưa có adapter hoàn tất · Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DuongThiHuyen-2A202604077-LoRASFT · Link adapter / GGUF: chưa có · Công cụ AI đã dùng: ChatGPT (Codex)

## 1 · Mask audi

Ở task A-0002, decision 3/4, loss chỉ áp dụng lên lệnh `assign_vehicle` cuối cùng và token kết thúc lượt: 37/1.194 token (3,1%). Tool results và lịch sử là context, không mang loss; tool results là observation của môi trường, không phải nội dung model cần học để tự phát sinh. Nếu dùng mode `everything`, toàn bộ 1.194 token sẽ mang loss, gồm cả observation. Prompt inference của quyết định cuối là prefix của training text; trong bốn lượt của trajectory, chỉ lượt cuối đạt kiểm tra prefix.

## 2 · Train

Config dự kiến theo lab: LoRA r=16, α=32, all-linear, lr=2e-4, 1 epoch. Smoke run đã bắt đầu bằng CPU với 32/727 dòng sau lọc verdict và khử trùng, 34.252 token, 977 token supervised (2,85%), nhưng phải dừng trước khi hoàn tất do thời gian huấn luyện CPU quá dài. Vì vậy không có adapter, loss cuối, hoặc thời gian train hoàn chỉnh để báo cáo; không dùng smoke run dở dang làm kết quả huấn luyện.

## 3 · Base vs adapted và regression

Chưa chạy: không có adapter đã train hoặc adapter recorded để so sánh. Do đó chưa có pass^k, token/task, hay regression SQL; không thể kết luận fine-tune thắng prompt tốt nhất của base.

| Đo lường | Kết quả |
|---|---|
| Base, prompt tốt nhất, pass^k | Chưa đo |
| Adapted, pass^k | Chưa đo |
| Tokens / task giải được | Chưa đo |
| Regression SQL, base → adapted | Chưa đo → chưa đo |

## 4 · Expor

Chưa chạy: chưa có adapter hoàn tất để merge và export GGUF. `results/export.json` và link GGUF chưa có.

## 5 · Giới hạn

Chỉ CP1 đã hoàn tất và được lưu trong `results/mask_audit.json`. CP2 dừng giữa smoke run; CP3 và CP4 chưa chạy, nên báo cáo này không đưa ra so sánh hiệu năng. Môi trường hiện tại không có GPU; bộ thư viện pin trong repo cũng không cài trực tiếp được ở đây vì `transformers==5.26.0` chưa có trên package index. Đã dùng Transformers 5.20.2 để thực hiện mask audit; đây là phiên bản tương thích thay thế, không phải phiên bản pin của lab.
