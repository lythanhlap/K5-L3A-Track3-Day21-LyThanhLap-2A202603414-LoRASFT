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

Chỉ quyết định cuối của dòng (một khối `<tool_call>` gọi `assign_vehicle` kèm `<|im_end|>`) mang loss: 37/1194 token, tức 3.1%. Toàn bộ system prompt (5 luật và schema 6 tool), câu của user, hai lượt gọi tool trước đó và cả hai `<tool_response>` đều nằm trong phần xám, chỉ làm context. Tool result bị loại vì đó là dữ liệu do database trả về chứ không phải thứ model phải sinh; nếu tính loss trên nó, model sẽ học cách tự bịa observation (ví dụ tự viết danh sách xe) thay vì gọi tool rồi đọc kết quả thật. Với mode `everything`, số token mang loss tăng từ 37 lên 1194 (gấp khoảng 32 lần), nên gradient chủ yếu dùng để học thuộc system prompt và output của tool, và tín hiệu cho đúng quyết định cần học bị pha loãng; mode `all-assistant` (106 token) còn tính loss cả những lượt gọi tool trước, vốn đã có dòng training riêng. Prompt lúc inference là prefix của text lúc train (assert pass), còn render cả trajectory một lần chỉ đúng prefix ở 1/4 lượt (template Qwen3 xử lý khối `<think>` của các lượt cũ khác đi), đó là lý do mỗi quyết định được tách thành một dòng riêng.
