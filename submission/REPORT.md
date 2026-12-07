# LAB 21 · Báo cáo

Nhóm cá nhân: Dương Thị Huyền (2A202604077) · Máy: Windows CPU · Adapter: n21-lora-smoke (smoke run, live) · Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DuongThiHuyen-2A202604077-LoRASFT · Link adapter / GGUF: không có (adapter quá nặng, không commit; GGUF chưa export được trên Windows) · Công cụ AI đã dùng: ChatGPT (Codex), Claude Code

## 1 · Mask audit

Ở task A-0002, decision 3/4, loss chỉ áp dụng lên lệnh `assign_vehicle` cuối cùng và token kết thúc lượt: 37/1.194 token (3,1%). Tool results và lịch sử là context, không mang loss; tool results là observation của môi trường, không phải nội dung model cần học để tự phát sinh. Nếu dùng mode `everything`, toàn bộ 1.194 token sẽ mang loss, gồm cả observation. Prompt inference của quyết định cuối là prefix của training text; trong bốn lượt của trajectory, chỉ lượt cuối đạt kiểm tra prefix.

## 2 · Train

Config: LoRA r=16, α=32, all-linear, lr=2e-4, 1 epoch, `--smoke` (32 dòng). Pipeline lọc verdict → khử trùng cho 727 dòng; lấy ngẫu nhiên 32 dòng cho smoke run. Dataset: 34.252 token, 977 token supervised (2,85%). Trainable params: 10.092.544 / 606.142.464 (1,67%). Thiết bị: CPU (fp32). Train loss cuối: 0,6815. Thời gian: 14,8 phút (4 steps). Adapter lưu tại `adapters/n21-lora-smoke` nhưng không commit vì nằm trong `.gitignore`; không có link ngoài.

Giới hạn: smoke run chỉ dùng 32/727 dòng và 4 steps; không đại diện cho full training. Không có GPU nên không chạy full 727 dòng (ước tính vài giờ trên CPU).

## 3 · Base vs adapted và regression

Chạy: `python steps/3_compare.py --adapter adapters/n21-lora-smoke --limit 5 --k 3 --label live`. Đánh giá trên 5 dev task đầu mỗi contract, k=3, nhiệt độ=0,7. Tất cả run đều là live.

| Đo lường | Kết quả |
|---|---|
| Base, prompt tốt nhất (few-shot), pass^k | **0.60** |
| Adapted (smoke), pass^k | **0.40** |
| Tokens / task giải được · base few | 6444 |
| Tokens / task giải được · adapted zero | 6373 |
| Regression SQL · base few → adapted few | 0.20 → 0.20 (delta = 0.0) |

Bảng đầy đủ:

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.40 | 0.40 | 1.00 | 945 | 4214 | live |
| base-tool-few | tool | few | 0.60 | 0.60 | 1.00 | 1906 | 6444 | live |
| base-sql-few | sql | few | 0.27 | 0.20 | 0.60 | 471 | 1908 | live |
| adapted-tool-zero | tool | zero | 0.47 | 0.40 | 1.00 | 1033 | 6373 | live |
| adapted-sql-few | sql | few | 0.27 | 0.20 | 0.87 | 471 | 1916 | live |

**Kết luận:** Adapted (smoke) thua base few-shot (0.40 < 0.60). Điều này hợp lý: smoke run chỉ có 32 dòng và 4 bước train, không đủ để model học contract tốt hơn few-shot prompting. Regression SQL không thay đổi (delta = 0.0): adapter không làm hỏng contract không được train.

## 4 · Export GGUF

Chạy: `python steps/4_export.py --adapter adapters/n21-lora-smoke --limit 5`. Đã thêm Windows support vào `labkit/export.py` để tải `llama-b12977-bin-win-cpu-x64.zip`.

Luồng: merge (W + α/r·BA) → GGUF f16 (1198,2 MB) → Q8_0 (639,4 MB) → Q4_K_M (396,7 MB) → llama-server → chạy lại 5 dev task.

| File | Size (MB) | pass^k | pass^1 | format |
|---|---|---|---|---|
| adapted HF (trước export) | — | 0.40 | 0.47 | 1.00 |
| n21-f16.gguf | 1198.2 | 0.40 | 0.53 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 0.40 | 0.47 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.40 | 0.53 | 1.00 |

Chat template lưu trong GGUF: có (`template_in_gguf: true`). Tất cả GGUF chạy trên cùng task IDs với HF. Quantize không làm mất điểm: pass^k giữ nguyên 0.40 qua f16, Q8_0, Q4_K_M.

## 5 · Giới hạn

- CP2: Chỉ smoke run (32/727 dòng, 4 steps, 14,8 phút CPU). Adapter kém hiệu quả do train quá ít.
- CP3: Chạy với `--limit 5` (5 task thay vì toàn bộ dev set) và k=3 để giữ thời gian inference hợp lý trên CPU.
- CP4: Thêm Windows support cho `fetch_binaries()` để tải llama.cpp CPU build; chạy thành công trên Windows.
- Transformers 5.20.2 được dùng thay cho phiên bản pin 5.26.0 (chưa có trên package index tại thời điểm chạy).
- Tất cả run là live (không dùng adapter recorded của GV). File GGUF không commit vì quá lớn (396–1198 MB).
