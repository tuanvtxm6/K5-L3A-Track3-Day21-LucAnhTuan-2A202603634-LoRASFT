# LAB 21 · Báo cáo (1 trang)

Nhóm: Lục Anh Tuấn (cá nhân) · Máy: laptop Windows, NVIDIA RTX 4050 Laptop 6 GB (bf16); llama-server chạy CPU · Adapter: live do tôi train (`adapters/n21-lora`)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LucAnhTuan-2A202603634-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/tuanvtxm6/K5-L3A-Day21-n21-lora-qwen3-0.6b (adapter ở thư mục gốc; `gguf/n21-Q8_0.gguf`, `gguf/n21-Q4_K_M.gguf`; bản f16 1.2 GB không upload) · Công cụ AI đã dùng: Claude Code (chạy script, đọc log, soạn nháp báo cáo; mọi số lấy từ `results/`)

## 1 · Mask audit
Ở row mẫu A-0002 chỉ 37/1194 token (≈ 3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu của user, các tool call cũ và mọi `<tool_response>` đều bị loại. Tool result là lời của thế giới (SQLite), nếu tính loss thì model học tự bịa observation. Prompt lúc inference là prefix của text training (`prompt_alignment_ok: true`).

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21, chỉ contract tool · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng) · 130 step · 10.1M tham số train được · thời gian: 12.3 phút.
Loss giảm từ 0.68 (step 5) xuống ≈ 0.004 (step 130). Loss chỉ đo khả năng chép lại token của trajectory train, không nói model có gọi đúng tool trên task dev hay không, nên tôi không dùng loss để kết luận mà dùng bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev tool-call và 60 task dev SQL, temperature 0.7, cùng task IDs cho mọi run (từ `results/compare.json`, `results/summary.md`).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13581 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại | base → adapted | 0.12 → 0.27 | |

Base zero-shot chỉ đạt pass^3 = 0.07; few-shot (4 ví dụ) lên 0.27 nên few là baseline cần thắng.
Kết luận: trên contract A (tool-call), adapter zero-shot thắng rõ prompt tốt nhất của base (0.98 so với 0.27). Nó cũng rẻ hơn khoảng 4 lần về token cho mỗi task giải được, vì prompt ngắn hơn (1056 so với 1916 token/call) và ít lượt hỏng. Contract B (SQL, không train) không bị kéo xuống mà còn tăng từ 0.12 lên 0.27, với cùng prompt few-shot. Phần lớn mức tăng có vẻ đến từ format: base SQL có format 0.70, adapted 1.00. Có thể adapter dạy model trả lời gọn, không lan man, nên ít vỡ khối ```` ```sql ````. Tôi chưa kiểm chứng giả thuyết này.

## 4 · Export
Chạy lại 30 dev task đầu, k = 3, qua `llama-server --jinja` (build b12977), có gửi `enable_thinking=false` (từ `results/export.json`).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Merge và f16/Q8_0 không làm mất điểm nào trên slice này. Q4_K_M mất 0.07 pass^k (pass^1 0.98), tức vài lượt hỏng do lượng tử hoá 4-bit. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), và format vẫn 1.00 nên template của GGUF khớp contract.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 task dev mỗi contract, k = 3, một seed train, một lần chạy: chênh lệch nhỏ (ví dụ regression +0.15, Q4_K_M −0.07 trên 30 task = 2 task) có thể là nhiễu.
- Round-trip export chỉ đo 30 task đầu, nơi bản HF đã đạt 1.00; slice này dễ hơn trung bình nên chưa thấy được mất mát nhỏ của Q8_0.
- Dev task sinh từ cùng generator với train (cùng phân phối, khác task_id), nên 0.98 chưa nói gì về yêu cầu thật ngoài LogiX.
- Lần chạy bước 3 đầu với `--batch 16` bị nghẽn ở base few-shot (tràn VRAM 6 GB), nên tôi dừng và chạy lại toàn bộ với `--batch 4`. Mọi số trên lấy từ lần chạy lại đó. Batch chỉ đổi tốc độ, không đổi task hay k, nhưng sampling có thể khác chút do padding.
- Export chạy llama-server trên CPU (bản Windows không có CUDA), còn bước 3 chạy HF trên GPU. Backend khác nhau nên tokens/solved giữa hai bảng không so trực tiếp được.
