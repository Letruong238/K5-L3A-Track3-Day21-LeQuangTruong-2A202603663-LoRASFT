# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Quang Trường (cá nhân) · Máy: laptop Windows, GPU NVIDIA RTX 3050 Ti Laptop 4 GB (bf16) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LeQuangTruong-2A202603663-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5)

## 1 · Mask audit
Ở mode `decision` chỉ quyết định cuối của mỗi row mang loss: một khối `<tool_call>…</tool_call><|im_end|>`, 37/1194 token (3.1%) ở row mẫu A-0002, 3.08% trên toàn bộ 1040 row train. System prompt, câu user, các lượt gọi tool trước đó và toàn bộ tool result bị loại khỏi loss (`tool results supervised?: False`), vì tool result là dữ liệu do database trả về chứ không phải lời model; train lên đó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train (True), nên model thấy đúng định dạng khi chạy thật (chi tiết: `submission/mask_audit.md`).

## 2 · Train
Config: LoRA r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8 (batch 2 × accum 4), max_length 1536, seed 21 · rows: 1040 (pool 1058 → 782 sau lọc verdict → 727 sau khử trùng → 1040 row, mỗi quyết định một row; 3.08% token mang loss) · 10,092,544 tham số train được (1.67%) · 130 step · thời gian: 30.3 phút.
Loss giảm từ 0.684 (step 5) xuống ~0.006 (step 130), nghĩa là model đã gần như thuộc lòng các tool-call trong tập train. Loss chỉ đo khả năng lặp lại đúng token của dữ liệu train, không cho biết model có gọi đúng tool, đúng thứ tự và làm đúng state database trên task dev chưa thấy hay không, nên không dùng loss để chọn adapter hay kết luận; bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
