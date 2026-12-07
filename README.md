# Mẫu Khóa luận / Đồ án Tốt nghiệp UIT (LaTeX Chuẩn)

Bộ mã nguồn LaTeX mẫu dành cho sinh viên Trường Đại học Công nghệ Thông tin -- ĐHQG TP.HCM (UIT), đã cấu hình sẵn đầy đủ quy chuẩn định dạng, cấu trúc 6 chương, đánh số trang 2 vùng, PDF Bookmarks và tệp hướng dẫn cho AI (`GEMINI.md`).

## 1. Thành phần trong thư mục
- `GEMINI.md`: Quy tắc tự động dành cho trợ lý AI (Antigravity / Gemini) khi mở thư mục dự án để viết hoặc chỉnh sửa LaTeX.
- `Quy_tac_trinh_bay_chuan.md` & `Quy_tac_trinh_bay_chuan.pdf`: Bản tài liệu quy chuẩn trình bày (dạng Markdown và PDF) để đọc và đối chiếu.
- `main.tex`: Tệp LaTeX gốc điều phối toàn bộ khóa luận.
- `uit-thesis.sty`: Tệp định dạng trang bìa, khung viền `#002060`, lề trang, tiêu đề và đánh số trang 2 vùng.
- `references.bib`: Tệp tài liệu tham khảo chuẩn `biblatex` / `biber` (kiểu `ieee`).
- `misc/`: Chứa trang bìa (`cover.tex`), danh sách hội đồng (`commitee.tex`), lời cảm ơn (`acknowledgements.tex`), danh mục từ viết tắt (`abbreviation.tex`) và tóm tắt khóa luận (`abstraction.tex`).
- `chapters/`: Chứa 6 chương chuẩn:
  1. `chapter1.tex` -- `CHƯƠNG 1. GIỚI THIỆU VẤN ĐỀ`
  2. `chapter2.tex` -- `CHƯƠNG 2. CÁC NGHIÊN CỨU LIÊN QUAN`
  3. `chapter3.tex` -- `CHƯƠNG 3. GIỚI THIỆU VỀ BỘ DỮ LIỆU`
  4. `chapter4.tex` -- `CHƯƠNG 4. CƠ SỞ LÝ THUYẾT`
  5. `chapter5.tex` -- `CHƯƠNG 5. THỰC NGHIỆM`
  6. `conclusion.tex` -- `CHƯƠNG 6. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN`
- `figures/`: Thư mục lưu hình ảnh minh họa của đồ án.

## 2. Yêu cầu môi trường và cách biên dịch
Cài đặt **MiKTeX** (Windows) hoặc **TeX Live** (Linux/macOS) có đầy đủ `pdflatex` và `biber`.

Biên dịch theo đúng chuỗi 4 bước sau (không dùng `bibtex`):
```bash
pdflatex main
biber main
pdflatex main
pdflatex main
```

## 3. Hướng dẫn bắt đầu nhanh
1. Mở `misc/cover.tex` để điền tên đề tài, khoa/bộ môn, họ tên sinh viên, MSSV và giảng viên hướng dẫn.
2. Cập nhật thông tin PDF metadata (`pdfauthor`, `pdftitle`, `pdfsubject`, `pdfkeywords`) trong `main.tex`.
3. Chỉnh sửa `misc/acknowledgements.tex`, `misc/abbreviation.tex`, `misc/abstraction.tex` và nội dung các chương trong `chapters/`.
4. Thêm tài liệu tham khảo vào `references.bib` và trích dẫn bằng `\cite{...}`.
