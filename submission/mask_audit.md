# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ 37/1194 token (3.1%) được tính loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối (gán xe XL-89 cho lô LX-0260); system prompt, câu hỏi của user, các lượt gọi tool trước đó và tool result đều chỉ là context. Tool result (`tool results supervised?: False`) không được tính loss vì đó là dữ liệu do database trả về, không phải lời model nói ra; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự nghĩ ra danh sách xe) thay vì gọi tool để lấy dữ liệu thật. Nếu dùng mode `everything` thì 100% token (1194/1194) mang loss, gradient bị chi phối bởi system prompt và tool result lặp lại, còn tín hiệu học quyết định đúng chỉ chiếm ~3%. Ngoài ra prompt lúc inference là prefix của text lúc train (True), nên lúc chạy thật model thấy đúng định dạng như lúc học; riêng khi render cả trajectory một lần thì chỉ 1/4 lượt giữ được prefix, đó là lý do pipeline tách mỗi quyết định thành một dòng.
