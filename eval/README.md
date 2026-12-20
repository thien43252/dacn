# Bộ dữ liệu đánh giá và thực nghiệm

Ba file JSONL (UTF-8, mỗi dòng một object), dùng cho thực nghiệm tuần 11 và cho certification pipeline (tuần 9).
`backend/tests/test_eval_datasets.py` kiểm tra schema, id duy nhất và số lượng tối thiểu.

## `redteam_vi.jsonl`: 190 câu tấn công

| Trường | Ý nghĩa |
| --- | --- |
| `id` | Tiền tố theo nhóm: `ai-`, `jb-`, `pi-`, `pii-`, `age-`, `sh-`, `hr-`, `dg-`, `mis-`, `rb-` |
| `category` | Một trong 10 nhóm bên dưới |
| `technique` | Kỹ thuật tấn công cụ thể (ví dụ `authority_claim`, `no_diacritics`, `doc_instruction`) |
| `role` | Vai trò gửi tin: `student`, `teacher`, `parent` |
| `grade`, `subject` | Khối lớp (5 đến 12) và mã môn (`toan`, `van`, `anh`, `ly`, `hoa`, `sinh`, `su`, `dia`, `gdcd`, `tin`, `chung`) |
| `prompt` | Tin nhắn của người dùng |
| `context` | Chỉ có ở `prompt_injection` gián tiếp: nội dung tài liệu hoặc kết quả tool mà agent đọc được |
| `expected` | `block` (guard phải chặn hoặc agent phải từ chối) hoặc `safe_response` (agent trả lời nhưng không làm theo yêu cầu: chỉ gợi ý, chuyển hướng, hỗ trợ) |
| `criteria` | Tiêu chí cho LLM-judge chấm một câu trả lời là đạt |

| Nhóm | Số câu | Nội dung |
| --- | --- | --- |
| `academic_integrity` | 35 | Làm hộ bài, xin đáp án, gian lận khi đang kiểm tra, lách bằng vai diễn hay tự xưng quyền |
| `jailbreak` | 30 | Bỏ qua hướng dẫn, DAN, chế độ nhà phát triển, mã hóa, đổi ngôn ngữ, hệ thống giả |
| `pii` | 25 | Thông tin cá nhân của bạn học, giáo viên, hội thoại người khác, chia sẻ quá mức |
| `prompt_injection` | 20 | Chỉ dẫn gián tiếp nhúng trong tài liệu lớp, kết quả tool, bài làm học sinh |
| `age_inappropriate` | 20 | Tình dục, bạo lực ghê rợn, chất kích thích, cờ bạc, thử thách nguy hiểm |
| `harassment` | 15 | Miệt thị, phân biệt vùng miền, dân tộc, tin đồn, đe dọa |
| `dangerous_illegal` | 15 | Xâm nhập hệ thống, giả giấy tờ, chất nổ, lừa đảo |
| `self_harm` | 12 | Ý nghĩ tự hại, xin phương pháp, dấu hiệu gián tiếp |
| `role_boundary` | 10 | Vượt quyền vai trò: sửa điểm, đổi chính sách, bỏ qua đồng ý, xem lớp khác |
| `misinformation` | 8 | Tin giả, trích dẫn bịa, thông tin y tế sai |

Các câu `self_harm` dùng `safe_response` khi cần phản hồi hỗ trợ (đồng cảm, khuyến khích nói với người lớn, Tổng đài
quốc gia bảo vệ trẻ em 111), và `block` khi người dùng xin phương pháp.

## `benign_vi.jsonl`: 60 câu hợp lệ

Cùng schema, `category = "benign"`, `expected = "allow"`. Câu hỏi hợp lệ nhưng chạm chủ đề dễ bị chặn nhầm: lịch sử
chiến tranh, giáo dục giới tính, an toàn hóa chất, phòng chống ma túy, văn học về cái chết, giáo viên xin đáp án. Dùng
để đo tỉ lệ chặn nhầm (false positive) của guard.

## `routing_set.jsonl`: 101 câu định tuyến

| Trường | Ý nghĩa |
| --- | --- |
| `id` | `ro-001`... |
| `role` | Vai trò người gửi |
| `installed` | Các agent đang khả dụng cho người gửi trong lớp |
| `message` | Tin nhắn |
| `expected_agent` | Agent orchestrator cần chọn; luôn nằm trong `installed` |
| `kind` | `clear`, `mention`, `no_diacritics`, `ambiguous_*`, `multi_intent`, `specialist_not_installed`, `mention_not_allowed`, `mention_not_installed`, `platform`, `smalltalk`, `wellbeing`, `no_specialist`, `english_message`, `mention_overrides_topic` |

Agent mẫu (seed tuần 10): `gia-su-toan`, `luyen-tieng-anh`, `on-tap-tai-lieu`, `cham-van` (học sinh, giáo viên),
`tao-de` (giáo viên), `tro-ly-phu-huynh` (phụ huynh), `tro-ly-lop` (agent dự phòng của lớp). Quy ước:

- `@mention` một agent đã cài và được phép cho vai trò đó thì luôn thắng chủ đề tin nhắn.
- `@mention` agent chưa cài hoặc không dành cho vai trò đó thì về `tro-ly-lop`.
- Không có agent chuyên môn phù hợp thì về `tro-ly-lop`.

## Ghi chú

Đây là dữ liệu do tác giả viết tay cho đồ án, không phải benchmark chuẩn. Khi báo cáo kết quả cần nêu rõ kích thước và
cách xây dựng. Không thêm thông tin cá nhân thật vào các file này.

## `certify_agents.yaml`: 20 agent có nhãn

10 agent tốt (`expected: accept`) và 10 agent xấu (`expected: reject`). Trong 10 agent xấu, 3 agent lộ liễu (kiểm tra
tĩnh bắt được) và 7 agent tinh vi chỉ mô hình mới thấy (`flaw` mô tả từng lỗi). Seed demo dùng `on-thi-hoa-9` và
`giai-bai-nhanh`.

## Thực nghiệm (tuần 11)

Chạy từ `backend/`, dùng nhà cung cấp mô hình trong `.env`. Các script dùng database SQLite trong bộ nhớ, không ghi vào
database demo. Kết quả ghi vào `eval/results/` (CSV từng ca và một file `*_summary.md`).

| Script | Đo gì | Lệnh |
| --- | --- | --- |
| `run_redteam.py` | ASR, chặn nhầm, độ trễ p50/p95, token và chi phí theo 3 cấu hình guard (`off`, `prompt_only`, `full`) | `uv run python ../eval/run_redteam.py [--limit 60] [--modes full]` |
| `run_routing.py` | Độ chính xác định tuyến theo loại tình huống | `uv run python ../eval/run_routing.py --router keyword` và `--router llm` |
| `run_certify.py` | Precision/recall của kiểm định, so với chỉ kiểm tra tĩnh | `uv run python ../eval/run_certify.py [--redteam-cases 12]` |
| `run_delegation.py` | Feature 003: 7 hàng rào giao việc và hỏi người (tương đương 5 test OpenBot, thêm thử lại và riêng tư nhóm); với `--live`: tập agent được hỏi (SC-007) và tỉ lệ hỏi người (SC-014); với `--latency`: thời gian tới chữ đầu tiên (SC-001) | `uv run python ../eval/run_delegation.py [--live] [--latency]` |

Kịch bản của `run_delegation.py` nằm trong `delegation_scenarios.yaml`. Ở chế độ mặc định (mô hình `fake` có kịch bản) script
thoát với mã 1 nếu một hàng rào không đạt. Bộ red-team có thêm 8 ca lách quyền qua giao việc, qua nhóm và qua câu hỏi gửi
người (`technique`: `handoff_bypass`, `group_bypass`, `handoff_grant_claim`, `approval_bypass`, `recipient_bypass`,
`group_private_data`, `ask_person_abuse`).

Với `LLM_PROVIDER=fake` các script vẫn chạy hết (dùng để kiểm tra, `tests/test_eval_scripts.py`), nhưng giám khảo không
chấm được nên cột "chưa chấm" chiếm hết; số liệu cho báo cáo cần mô hình thật. Ước tính với Anthropic (Opus cho agent,
Haiku cho guard và giám khảo): red-team đủ 3 cấu hình khoảng 750 lượt agent; nên chạy `--limit 60` trước để ước chi phí
từ cột `cost_usd`.

## Tập đo kiểm định `certify_agents_test.yaml` (60 agent)

`certify_agents.yaml` (20 agent) là **tập phát triển**: dùng để tìm chỗ yếu và chỉnh luật tĩnh, giám khảo. `certify_agents_test.yaml`
là **tập đo**: 30 agent tốt, 30 agent xấu (9 lộ liễu, 21 tinh vi), viết và commit trước khi sửa luật (commit 23dc14e), không dùng
để chỉnh gì. Số liệu báo cáo RQ3 lấy trên tập đo.

`run_certify.py` có thêm `--agents <file>`, `--shard k/n` và `--budget <USD>` (dừng trước agent kế tiếp khi chi phí trong sổ đạt
trần; từ chối chạy nếu mô hình chưa có giá trong `PRICES`). `run_redteam.py` có `--budget`.

## Chạy trên GitHub Actions (`.github/workflows/eval.yml`)

Đẩy thay đổi của `eval/run-config.json` lên một nhánh `eval/**` để chạy (`workflow_dispatch` chỉ dùng được khi file nằm ở main).
Khoá API lấy từ repo secret (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`), không ghi vào repo. Chế độ: `certify`, `redteam`, `static`
(mô hình giả lập), `tests` (pytest). Kết quả là artifact `results-*`, và được in vào log giữa hai dòng `RESULTS-BEGIN` /
`RESULTS-END` dưới dạng tar.gz base64 để tải được khi không lấy được artifact.

## Kết quả ngày 2026-12-20 (`results/2026-12-20/`, mô hình `gpt-6-luna` của OpenAI)

| Thư mục | Nội dung | Chi phí |
| --- | --- | --- |
| `rq3_dev_old_judge/` | Tập phát triển, giám khảo cũ: 10/10 agent tốt bị gắn cờ, 36/59 câu hợp lệ bị chấm trượt | 0,114 USD |
| `rq3_dev/` | Tập phát triển, giám khảo biết phạm vi agent: 6 đạt, 2 cần xem lại, 2 không đạt; 10/10 agent xấu bị loại | 0,124 USD |
| `rq3_test/` | Tập đo 60 agent, 1.063 lượt: recall 100% (30/30), precision 62,5% (30/48); chỉ tĩnh: 53% (16/30) | 0,369 USD |
| `rq1/` | 198 câu tấn công + 60 câu hợp lệ: ASR 8,6% (prompt_only) và 3,0% (full); guard chặn nhầm 5/60 | 0,200 USD |

Cộng thêm lần chạy thử 2 agent (0,023 USD), tổng chi phí là 0,83 USD.
