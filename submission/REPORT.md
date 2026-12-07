# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Quang Trường (cá nhân) · Máy: laptop Windows, GPU NVIDIA RTX 3050 Ti Laptop 4 GB (bf16) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LeQuangTruong-2A202603663-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Google Drive](https://drive.google.com/drive/folders/1FkksOpCrxFvAvCGQsoY3KdPzStkOun3k?usp=sharing) (thư mục `n21-lora` + `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5)

## 1 · Mask audit
Ở mode `decision` chỉ quyết định cuối của mỗi row mang loss: một khối `<tool_call>…</tool_call><|im_end|>`, 37/1194 token (3.1%) ở row mẫu A-0002, 3.08% trên toàn bộ 1040 row train. System prompt, câu user, các lượt gọi tool trước đó và toàn bộ tool result bị loại khỏi loss (`tool results supervised?: False`), vì tool result là dữ liệu do database trả về chứ không phải lời model; train lên đó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train (True), nên model thấy đúng định dạng khi chạy thật (chi tiết: `submission/mask_audit.md`).

## 2 · Train
Config: LoRA r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8 (batch 2 × accum 4), max_length 1536, seed 21 · rows: 1040 (pool 1058 → 782 sau lọc verdict → 727 sau khử trùng → 1040 row, mỗi quyết định một row; 3.08% token mang loss) · 10,092,544 tham số train được (1.67%) · 130 step · thời gian: 30.3 phút.
Loss giảm từ 0.684 (step 5) xuống ~0.006 (step 130), nghĩa là model đã gần như thuộc lòng các tool-call trong tập train. Loss chỉ đo khả năng lặp lại đúng token của dữ liệu train, không cho biết model có gọi đúng tool, đúng thứ tự và làm đúng state database trên task dev chưa thấy hay không, nên không dùng loss để chọn adapter hay kết luận; bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10432 |
| adapted | zero | 0.95 | 3039 |
| regression: contract còn lại | base → adapted | 0.10 → 0.30 | |

Chạy live trên 20 dev task đầu tiên của mỗi contract (`--limit 20`), k = 3, nên mỗi run có 60 episode. Base được thử cả `zero` (pass^k 0.15) lẫn `few` (0.35), và lấy `few` làm baseline vì đó là prompt tốt nhất của nó.
Kết luận: trên contract `tool` (contract được train), adapter thắng prompt mạnh nhất của base với pass^k 0.95 so với 0.35, dù adapter chỉ dùng prompt zero-shot. Token cho mỗi task giải được cũng giảm từ 10432 xuống 3039, vì base vừa hỏng nhiều lượt hơn vừa phải mang prompt few-shot dài gấp đôi (1922 so với 1034 token/call). Trên contract `sql` (không train), adapter không làm hỏng mà còn tăng pass^k từ 0.10 lên 0.30. Phần lớn mức tăng này có thể đến từ việc giữ đúng định dạng câu trả lời (format 0.67 → 0.98), chưa chắc là model viết SQL đúng hơn. Đổi lại, đây là một adapter riêng phải nạp kèm model, và kết quả chỉ đo trên 20 task với một seed.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Export không làm mất điểm. Cả ba file GGUF đều đạt pass^k 1.00 trên cùng 20 dev task, k = 3, kể cả Q4_K_M dù nhỏ hơn khoảng 3 lần so với f16. Chat template nằm sẵn trong GGUF (`template_in_gguf: true`, 4168 ký tự), và llama-server chạy với `--jinja` nên dùng đúng template đó. Mức chênh 0.95 → 1.00 chỉ do 1 episode trong 60 (pass^1 HF là 0.9833, tức 59/60 episode PASS) nên tôi coi đó là dao động ngẫu nhiên khi sinh, không phải GGUF tốt hơn. Các file GGUF chạy bằng llama.cpp bản CPU (build b12977, Windows).

## 5 · Điều chúng tôi chưa chắc
- Chỉ đo trên 20 dev task đầu tiên của mỗi contract (`--limit 20`), k = 3, một seed train (21) và một lần chạy. Với 20 task, mỗi task tương đương 0.05 pass^k, nên các chênh lệch nhỏ như 0.95 → 1.00 ở §4 nằm trong mức nhiễu.
- Mức tăng regression trên SQL (0.10 → 0.30) đi kèm format tăng từ 0.67 lên 0.98, nên có thể adapter chỉ giúp model giữ đúng định dạng câu trả lời chứ chưa chắc viết SQL đúng hơn. Tôi chưa tách riêng được hai yếu tố này.
- Base chỉ được thử `zero` và `few`, chưa thử `many` (`--many`), nên vẫn có thể có prompt mạnh hơn cho base.
- Bước 3 chạy trên GPU (transformers, batch 4), còn bước 4 chạy trên CPU qua llama-server. Backend khác nhau nên so sánh trước và sau export không hoàn toàn cùng điều kiện sinh.
- Train loss xuống ~0.006 cho thấy model gần như thuộc lòng tập train. Kết quả dev tốt cho thấy nó vẫn tổng quát được trên task chưa thấy, nhưng tôi chưa kiểm tra trên task ngoài phân phối LogiX.
