# THÔNG TIN ĐỒ ÁN / CHUYÊN ĐỀ TỐT NGHIỆP (UIT)
- **Tên đề tài:** `<Tên đề tài tiếng Việt>`
- **Tên tiếng Anh:** `<Tên đề tài tiếng Anh (nếu có)>`
- **Đơn vị:** Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (`<KHOA / BỘ MÔN>`)
- **Giảng viên hướng dẫn:** `<Học vị. Họ và tên Giảng viên hướng dẫn>`
- **Nhóm sinh viên thực hiện:**
  1. `<Họ và tên Sinh viên 1> – MSSV: <MSSV 1>`
  2. `<Họ và tên Sinh viên 2> – MSSV: <MSSV 2>` *(nếu có)*

# QUY TẮC BẮT BUỘC KHI SỬA LATEX
- Tuân thủ đầy đủ mọi thông số định dạng trong mục **QUY CHUẨN ĐỊNH DẠNG CHÍNH THỨC** dưới đây khi thiết lập hoặc chỉnh sửa `main.tex`, `uit-thesis.sty` và các tệp nội dung. Không tự ý thay đổi font chữ, cỡ chữ, lề trang hay cấu trúc đánh số mục.
- Viết văn phong học thuật tiếng Việt chuẩn xác, mạch lạc; chú ý không lặp dấu chấm cuối câu, không để ký tự Unicode thô hay dấu `_` chưa thoát trong văn bản thường.
- Công thức toán học dùng chuẩn LaTeX: `$...$` cho công thức cùng dòng và `\begin{equation}...\end{equation}` cho công thức tách dòng (đánh số tự động theo chương bên lề phải như `(3.1)`, `(3.2)`).
- Chú thích hình vẽ & bảng biểu đánh số theo chương (`Hình 3.1:`, `Bảng 4.1:`, dùng `labelsep=colon`): tiêu đề Bảng đặt **phía trên** bảng (dùng `booktabs`), tiêu đề Hình đặt **phía dưới** hình, căn giữa.
- Tài liệu tham khảo dùng `biblatex` với `backend=biber`, `style=ieee` đánh số `[1]`, `[2]` theo thứ tự xuất hiện, khớp `references.bib`.
- Chuỗi biên dịch chuẩn: `pdflatex -> biber -> pdflatex * 2` (không dùng `bibtex` hay `latexmk`), đảm bảo 0 Errors, 0 Overfull `\hbox`, 0 Undefined references.
- **PDF Bookmarks (Navigation Pane) và Tiêu đề Heading:** Tất cả các phần chính từ `LỜI CẢM ƠN` trở đi phải được gắn vào cấu trúc Heading / PDF Bookmarks (`hyperref` / `\pdfbookmark` hoặc `\addcontentsline`) để hiển thị đầy đủ trên thanh điều hướng khi xuất PDF, trong đó các chương phải giữ đầy đủ tiền tố `CHƯƠNG <N>.` theo đúng danh sách: `LỜI CẢM ƠN`, `MỤC LỤC`, `DANH MỤC HÌNH VẼ`, `DANH MỤC BẢNG`, `DANH MỤC TỪ VIẾT TẮT`, `TÓM TẮT KHÓA LUẬN`, `CHƯƠNG 1. GIỚI THIỆU VẤN ĐỀ`, `CHƯƠNG 2. CÁC NGHIÊN CỨU LIÊN QUAN`, `CHƯƠNG 3. GIỚI THIỆU VỀ BỘ DỮ LIỆU`, `CHƯƠNG 4. CƠ SỞ LÝ THUYẾT`, `CHƯƠNG 5. THỰC NGHIỆM`, `CHƯƠNG 6. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN`, `TÀI LIỆU THAM KHẢO`.
- **Trích dẫn trước khi hiển thị:** Mọi Bảng, Hình vẽ và Công thức đều phải được trích dẫn (`\ref{...}`, `\eqref{...}`) và diễn giải ngắn gọn nội dung **phía trên** trước khi khối `table`, `figure` hoặc `equation` xuất hiện bên dưới.
- **Không tự ý in đậm trong đoạn văn:** Tuyệt đối không dùng `\textbf{...}` để nhấn mạnh cụm từ bên trong đoạn văn xuôi; chỉ in đậm các tiêu đề Chương/Mục, tiêu đề cột trong bảng (và các phần trang bìa/tiêu đề không số) đúng như mẫu chuẩn.
- **Xóa dấu vết dùng AI:** Viết văn phong học thuật tự nhiên, mạch lạc; tránh lạm dụng liệt kê gạch đầu dòng in đậm lặp khuôn mẫu, tránh dấu gạch ngang dài (`—`) kiểu tiếng Anh và các tính từ cường điệu sáo rỗng; không để lại comment giải thích kiểu trợ giảng trong mã nguồn trích dẫn.
- **Không để khoảng trống lớn trên 1 trang:** Sắp xếp vị trí hình/bảng hợp lý, tránh dùng `\FloatBarrier` cứng gây đẩy cả khối sang trang mới làm nửa trang trước bị trống; cân chỉnh tỷ lệ hình/bảng gọn gàng để văn bản phân bố đều.
- **Trình bày đầy đủ kiến trúc từng tầng & tham số (Parameter/Layer Config):**
  - Với mô hình mạng nơ-ron (MLP, CNN, RNN, GNN, Transformer, v.v.): phải liệt kê bảng kiến trúc từng lớp (tên lớp, loại lớp, kích thước đầu vào/đầu ra, hàm kích hoạt) và số lượng tham số huấn luyện được (trọng số, độ lệch, tổng số tham số của từng lớp và toàn mô hình).
  - Với mô hình phi mạng nơ-ron (GBDT, Random Forest, SVM, thuật toán truyền thống, v.v.): trình bày rõ từng tầng xử lý trong pipeline (tên tầng, đầu vào/đầu ra, chức năng) và thống kê tham số thực tế của mô hình (ví dụ: số cây sau Early Stopping, độ sâu, tổng số nút chia nhánh, tổng số nút lá), tuyệt đối không gán ghép hay tự bịa trọng số/hàm kích hoạt kiểu mạng nơ-ron.
- **Thực nghiệm tìm kiếm siêu tham số (Grid Search hoặc tương đương):** Phải có thực nghiệm chạy nhiều tổ hợp siêu tham số khác nhau (trên tập Train, đánh giá trên tập Validation bằng các độ đo phù hợp với bài toán) để đối sánh và chứng minh bộ tham số đang chọn là tối ưu.
- **Trực quan hóa bước tiền xử lý dữ liệu bằng ví dụ thực tế:** Lấy một mẫu ví dụ thực tế từ bộ dữ liệu gốc (dạng bảng CSV, văn bản thô, ảnh gốc...) và minh họa trực quan kết quả sau khi chuyển đổi sang biểu diễn đầu vào của mô hình (chẳng hạn cụm đồ thị nhỏ 4–5 nút kèm các cạnh nối, tensor đặc trưng hoặc chuỗi token), kèm phân tích giải thích ý nghĩa trực quan (vì sao dữ liệu thô khó nhận diện nhưng qua bước tiền xử lý/biểu diễn mới lại bộc lộ rõ bản chất bài toán).

# QUY CHUẨN ĐỊNH DẠNG CHÍNH THỨC

## 1. Khổ giấy và Lề trang
- **Khổ giấy:** A4 đứng (`21.00 cm × 29.70 cm`).
- **Lề trang (áp dụng thống nhất cho cả 2 trang bìa và nội dung):**
  - Lề trên (`top`): `3.00 cm`
  - Lề dưới (`bottom`): `3.50 cm`
  - Lề trái (`left` - đóng gáy): `3.50 cm`
  - Lề phải (`right`): `2.00 cm`
  - Khoảng cách Header / Footer: `1.25 cm` – `1.27 cm`

## 2. Font chữ, Cỡ chữ, Giãn dòng và Căn lề
- **Normal (Nội dung chính):**
  - Font: `Times New Roman`, cỡ **`13 pt`**, màu đen (`#000000`).
  - Căn lề: Căn đều hai bên (`justified`), **không thụt đầu dòng** (`\parindent = 0 pt`).
  - Giãn dòng: **`1.5 lines`** (`\renewcommand{\baselinestretch}{1.5}`).
  - Khoảng cách đoạn: `space_before = 0 pt`, `space_after = 4 pt` (`\parskip = 4 pt`).
  - Danh sách gạch đầu dòng (`itemize`): Dùng dấu gạch ngang ngắn **`--` (en-dash)**, dòng đầu thụt vào `1.1 cm`, các dòng tiếp theo căn thẳng lề trái (`0 cm`).
- **Mục lục (`MỤC LỤC`):**
  - Toàn bộ các mục (kể cả tên Chương) dùng **chữ thường không in đậm** (`\normalfont`). Các mục đánh số trang có đường chấm dẫn đến số trang; các mục Vùng 1 không đánh số trang không hiển thị số trang ảo.
- **Heading 1 (Chương):**
  - Định dạng tiêu đề: **`CHƯƠNG <N>. <TÊN CHƯƠNG IN HOA>`** (ví dụ: `CHƯƠNG 1. GIỚI THIỆU VẤN ĐỀ`), luôn đứng **trên** mục `1.1.`.
  - Font: `Times New Roman`, cỡ **`14 pt`**, **in đậm**, màu đen (`#000000`), **căn giữa** (`center`), luôn sang trang mới.
- **Tiêu đề không số:**
  - Áp dụng cho: `DANH SÁCH HỘI ĐỒNG BẢO VỆ KHÓA LUẬN`, `LỜI CẢM ƠN`, `MỤC LỤC`, `DANH MỤC HÌNH VẼ`, `DANH MỤC BẢNG`, `DANH MỤC TỪ VIẾT TẮT`, `TÓM TẮT KHÓA LUẬN`, `ABSTRACT` *(nếu có)*, `TÀI LIỆU THAM KHẢO`.
  - Font: `Times New Roman`, cỡ **`14 pt`**, **in đậm**, **căn giữa** (`center`), chữ in hoa.
- **Heading 2 (Mục cấp 2, ví dụ `1.1.`) & Heading 3 (Mục cấp 3, ví dụ `3.1.1.`):**
  - Có dấu chấm sau số mục (`1.1.`, `3.1.1.`).
  - Font: `Times New Roman`, cỡ **`13 pt`**, **in đậm**, căn trái, `space_before = 8 pt`, `space_after = 4 pt`.

## 3. Trang bìa chính, Trang bìa phụ và Trang Hội đồng
- **Khung viền trang bìa:** Viền đôi màu xanh đậm **`#002060`** (`eso-pic` + TikZ) cho cả bìa chính và bìa phụ, nằm gọn 1 trang mỗi bìa.
- **Bố cục chữ trên trang bìa (Times New Roman, in đậm, căn giữa):**
  - `ĐẠI HỌC QUỐC GIA TP. HỒ CHÍ MINH` (`14 pt`)
  - `TRƯỜNG ĐẠI HỌC CÔNG NGHỆ THÔNG TIN` (`16 pt`)
  - `<KHOA / BỘ MÔN IN HOA>` (`16 pt`)
  - `<HỌ TÊN SINH VIÊN – MSSV>` (`14 pt`, mỗi sinh viên 1 dòng)
  - `<LOẠI BÁO CÁO: ĐỒ ÁN TỐT NGHIỆP / KHÓA LUẬN TỐT NGHIỆP>` (`16 pt`)
  - `<TÊN ĐỀ TÀI TIẾNG VIỆT IN HOA>` (`18 pt`)
  - `<BẬC ĐÀO TẠO & NGÀNH, VÍ DỤ: CỬ NHÂN NGÀNH CÔNG NGHỆ THÔNG TIN>` (`14 pt`)
  - *(Trang bìa phụ không chèn logo UIT; thêm:* `GIẢNG VIÊN HƯỚNG DẪN` / `<HỌC VỊ. HỌ TÊN GVHD IN HOA>` *cỡ `14 pt`, in đậm ngay trên dòng địa điểm/năm)*
  - `<ĐỊA ĐIỂM, NĂM>` (`14 pt`, ví dụ: `TP. HỒ CHÍ MINH, 2026`)
- **Trang Hội đồng (`misc/commitee.tex`):** 4 dòng thành viên (`Chủ tịch`, `Thư ký`, `Ủy viên`, `Ủy viên`) dùng bảng `tabular` không viền, căn thẳng hàng lề trái.

## 4. Header, Footer và Quy tắc 2 Vùng Đánh số trang
- **Header:** Trống hoàn toàn (không chữ, không đường kẻ ngang).
- **Footer:** Không đường kẻ ngang; hiển thị **số trang `13 pt` căn giữa ở chân trang** khi được bật.
- **Vùng 1 – Không đánh số trang (`\pagestyle{empty}`):**
  - Trang bìa chính, Trang bìa phụ, `DANH SÁCH HỘI ĐỒNG BẢO VỆ KHÓA LUẬN`, `LỜI CẢM ƠN` (trọn 1 trang), `MỤC LỤC`, `DANH MỤC HÌNH VẼ`, `DANH MỤC BẢNG`, `DANH MỤC TỪ VIẾT TẮT`.
- **Vùng 2 – Đánh số trang Ả Rập (`1, 2, 3, ...`, `\pagestyle{plain}`):**
  - Bắt đầu từ **`1`** ngay tại trang đầu của **`TÓM TẮT KHÓA LUẬN`**, đánh liên tục qua `ABSTRACT` *(nếu có)*, `CHƯƠNG 1` đến `CHƯƠNG 6. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN` và `TÀI LIỆU THAM KHẢO`.

## 5. Thứ tự các phần trong Khóa luận / Đồ án
1. Trang bìa chính (`cover`)
2. Trang bìa phụ (`cover`)
3. `DANH SÁCH HỘI ĐỒNG BẢO VỆ KHÓA LUẬN` (`misc/commitee.tex`)
4. `LỜI CẢM ƠN` (`misc/acknowledgements.tex`, không có Lời cam đoan)
5. `MỤC LỤC` (`\tableofcontents`)
6. `DANH MỤC HÌNH VẼ` (`\listoffigures`)
7. `DANH MỤC BẢNG` (`\listoftables`)
8. `DANH MỤC TỪ VIẾT TẮT` (`misc/abbreviation.tex`)
9. `TÓM TẮT KHÓA LUẬN` (`misc/abstraction.tex`) — **bắt đầu trang 1** *(thêm `ABSTRACT` nếu đề cương yêu cầu)*
10. `CHƯƠNG 1. GIỚI THIỆU VẤN ĐỀ` (`chapters/chapter1.tex`)
11. `CHƯƠNG 2. CÁC NGHIÊN CỨU LIÊN QUAN` (`chapters/chapter2.tex`)
12. `CHƯƠNG 3. GIỚI THIỆU VỀ BỘ DỮ LIỆU` (`chapters/chapter3.tex`)
13. `CHƯƠNG 4. CƠ SỞ LÝ THUYẾT` (`chapters/chapter4.tex`)
14. `CHƯƠNG 5. THỰC NGHIỆM` (`chapters/chapter5.tex`)
15. `CHƯƠNG 6. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN` (`chapters/conclusion.tex`)
16. `TÀI LIỆU THAM KHẢO` (`references.bib`)
