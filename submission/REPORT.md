# LAB 21 · Báo cáo (1 trang)

Nhóm: Lý Thanh Lập (cá nhân) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LyThanhLap-2A202603414-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa có (adapter `adapters/n21-lora` và file GGUF nằm trong runtime Colab; chưa upload được lên HF/Drive vì hết quota GPU Colab trong ngày) · Công cụ AI đã dùng: Claude (Claude Code) để đọc hướng dẫn, soạn notebook chạy trên Colab và soạn nháp báo cáo; mọi số lấy từ `results/`

## 1 · Mask audit
Chỉ quyết định cuối của dòng (khối `<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%). System prompt, câu user, các lượt gọi tool trước và mọi `<tool_response>` bị loại: tool result là lời của database, train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train; mode `everything` sẽ tính loss trên 1194 token (gấp ~32 lần) và pha loãng tín hiệu của quyết định.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch (effective batch 8, seed 21) · rows: 1040 · thời gian: 11.5 phút.
Loss giảm từ 0.645 (step 5) xuống 0.0041 (step 130), nhưng loss chỉ đo việc bắt chước token trên dữ liệu train (vốn đã lọc PASS), không đo chuỗi tool call có đưa database tới đúng state cuối trên task dev chưa thấy hay không, nên kết luận dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3413 |
| regression: contract còn lại | base → adapted | 0.17 → 0.25 | |

(60 dev task tool-call và 60 dev task SQL, k = 3, temperature 0.7; base zero-shot chỉ đạt 0.07. Chi tiết: `results/summary.md`, `results/compare.json`.)

Kết luận: Trên contract tool-call, adapter chạy zero-shot thắng rõ prompt tốt nhất của base (few-shot, 4 ví dụ): pass^k 0.98 so với 0.27, đồng thời tốn ít token/task giải được hơn khoảng 3.9 lần (3413 so với 13283), vì prompt không cần ví dụ và gần như mọi lượt đều PASS. Contract SQL không được train không bị hỏng: pass^k đi từ 0.17 lên 0.25 với cùng prompt few-shot (format SQL hợp lệ tăng từ 0.68 lên 0.97). Mức tăng này nhỏ trên 60 task với k = 3, nên chỉ kết luận được là "không thấy regression", chưa đủ để nói adapter làm SQL tốt hơn.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

(Cùng 10 dev task tool-call đầu tiên, k = 3, prompt zero, `--jinja` có gửi `enable_thinking=false`; số "trước export" là adapter HF tính lại trên đúng 10 task đó. Chi tiết: `results/export.json`, `results/export-n21-*.json`.)
Merge (W + α/r·BA) rồi convert sang GGUF f16 không làm mất điểm: f16 đạt 1.00 như bản HF, và `template_in_gguf = true` (template Qwen3 dài 4168 ký tự nằm trong file, llama-server dùng chính template này). Quantize xuống Q4_K_M (nhỏ hơn khoảng 3 lần) làm pass^k giảm còn 0.80: 3/30 lượt hỏng ở hai task gán xe (A-0036, A-0044), trong đó 2 lượt dừng sau 2 turn mà không đổi trạng thái xe và 1 lượt chọn sai loại xe (truck thay vì van). Vậy file Q4_K_M phải coi là một model khác, cần đo lại chứ không được mặc định ngang bản HF. Giới hạn: chỉ 10 task, nên 0.80 so với 1.00 là chênh 2 task; Q8_0 đã được tạo ở lần chạy đầu nhưng chưa kịp chấm vì hết quota GPU, và llama-server chạy bằng CPU trên Colab.

## 5 · Điều chúng tôi chưa chắc
Chỉ 60 dev task mỗi contract, k = 3 ở temperature 0.7 và một seed train duy nhất, nên khoảng chênh vài điểm (như regression SQL +0.08) có thể là nhiễu. Chỉ thử một cấu hình LoRA, không sweep. Dev task sinh từ cùng thế giới LogiX và cùng phân phối với task train (chỉ khác task_id), nên 0.98 đo khả năng làm đúng contract này, không đo khả năng tổng quát sang môi trường khác. Regression chỉ đo trên SQL của LogiX, chưa đo năng lực chung khác của model. Bước 3 phải chạy lại với `--batch 4` vì batch mặc định 16 hết VRAM trên T4; batch chỉ ảnh hưởng tốc độ, không đổi task hay k.
