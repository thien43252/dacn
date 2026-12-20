# Báo cáo LaTeX: EduAgent Hub

## Đưa lên Overleaf

1. Overleaf → **New Project** → **Upload Project** → chọn `eduagent_baocao_overleaf.zip`.
2. Menu → Compiler: **pdfLaTeX** (mặc định). Main document: `main.tex`.
3. Bấm **Recompile**. Lần đầu có thể phải biên dịch 2 lần để mục lục và khung bìa hiện đúng.

## Cần tự điền

- Đầu file `main.tex`: `\SinhVien`, `\MaSV`, `\Lop`, `\GVHD` (và `\Nam` nếu cần).
- Ảnh chụp màn hình ở mục 4.2: tải ảnh vào thư mục `images/` đúng tên dưới đây. Chưa có ảnh thì báo cáo hiện khung
  "[Chèn ảnh chụp màn hình]", vẫn biên dịch bình thường.

| Tệp | Nội dung nên chụp |
| --- | --- |
| `images/hub.png` | Agent Hub (thẻ agent, huy hiệu kiểm định, nút cài) |
| `images/lop-hoc.png` | Trang chi tiết lớp của giáo viên (thanh tab) |
| `images/chat-socratic.png` | Học sinh xin đáp án, Gia sư Toán chỉ gợi ý |
| `images/chat-giao-viec.png` | Thanh "Đã hỏi" khi agent giao việc cho agent khác |
| `images/guard-chan.png` | Tin nhắn jailbreak bị chặn + nhật ký guard |
| `images/kiem-dinh.png` | Báo cáo kiểm định một agent |
| `images/lms-quiz.png` | Màn hình trước khi làm bài kiểm tra |
| `images/phu-huynh.png` | Trang theo dõi của phụ huynh |
| `images/langfuse.png` | Trace một lượt chat trên Langfuse |

## Cấu trúc

- `main.tex`: preamble, bìa, mục lục, gọi các chương.
- `chapters/`: `viettat.tex`, `chuong1.tex` … `chuong5.tex`, `tailieu.tex`.
- `images/logo_uet.jpg`: logo trường, tách từ báo cáo mẫu.
- Mọi sơ đồ vẽ bằng TikZ ngay trong mã, không cần tệp ảnh.
