# Hướng dẫn thực hành Session 04: Xây dựng trang web HTML có cấu trúc chuẩn

Môn IT-104 - Xây dựng ứng dụng web với HTML, CSS. Buổi thực hành 2 giờ: 90 phút lab (tài liệu này), 30 phút bài tổng hợp tại lớp (thư mục `Bai tong hop tren lop`).

## 1. Mục tiêu của buổi

Sau buổi này bạn tự làm được, không cần ai đọc cho chép:

- Dựng khung một trang bằng thẻ ngữ nghĩa: phần đầu trang có thanh điều hướng, nội dung chính có mục và bài viết, nội dung phụ, chân trang; không dùng `div` cho vùng nào.
- Dựng một biểu mẫu đặt hàng gửi bằng `post` đủ các loại ô đã học ở Session 03: ô chữ, thư điện tử, mật khẩu, số điện thoại, số, ngày, nút chọn một, ô đánh dấu, danh sách thả xuống, vùng văn bản.
- Đặt thuộc tính xác thực theo quy định của cửa hàng, trong đó có một thuộc tính mới: `minlength`.
- Kiểm một trang bằng bốn cách: script kiểm cấu trúc, trình kiểm W3C, gửi thử biểu mẫu, ngăn Accessibility của trình duyệt.
- Soát một trang do AI sinh: tìm vấn đề bằng công cụ, sửa, ghi lại quyết định giữ, sửa hay loại bỏ kèm bằng chứng.

## 2. Bối cảnh

Ba Lô Mây Trắng là một cửa hàng nhỏ bán ba lô vải cho sinh viên. Đến nay khách đặt hàng qua tin nhắn: người quên ghi số điện thoại, người ghi số lượng "vài cái", người không nói trả tiền thế nào, nên ngày nào chủ cửa hàng cũng phải nhắn hỏi lại. Cửa hàng muốn một **cổng đăng ký và đặt hàng trực tuyến**: khách tạo tài khoản và đặt ba lô trong một lần gửi, trình duyệt chặn ngay những ô còn thiếu hoặc sai dạng. Khách chủ yếu mở trang bằng điện thoại. Nội dung trang nằm sẵn trong `noi_dung.txt`; phần dựng trang nhờ bạn.

Cửa hàng, sản phẩm, người trong buổi này đều là hư cấu. Tên sáu tỉnh, thành phố trong danh sách chọn là tên thật, chỉ dùng làm lựa chọn.

### Trang bạn sẽ dựng

Làm xong các chặng chính, trang phải trông như ảnh dưới đây (thanh trên cùng của ảnh là tên tab).

Ở điện thoại (390 px):

![Giao diện mẫu của bài thực hành, 390 px](mau/mau_390.png)

Ở máy tính (1280 px):

![Giao diện mẫu của bài thực hành, 1280 px](mau/mau_1280.png)

## 3. Chuẩn bị

| Thứ cần có | Ghi chú |
|---|---|
| VS Code | Mở cả thư mục `Bai thuc hanh` bằng lệnh Open Folder |
| Trình duyệt nhân Chromium (Chrome hoặc Edge) | Dùng F12, chế độ thiết bị, thẻ Elements và ngăn Accessibility như ở Session 03 |
| Python từ bản 3.10 | Để chạy `kiem_tra.py`; không cần cài thêm gì |
| Mạng | Cho trình kiểm W3C ở chặng 6 và chặng 7; mất mạng thì làm theo hướng dẫn của giảng viên |

Thư mục nhận từ giảng viên (giữ nguyên vị trí, không đổi tên):

```text
cong_cu/
  kiem_html.py            công cụ kiểm dùng chung, không sửa
Bai thuc hanh/
  lab_guide.md            tài liệu này
  kiem_tra.py             script kiểm của chặng 1 đến 5 và phần Nâng cao
  starter/                thư mục dự án của bạn
    index.html            bộ khung tối thiểu, có chú thích việc cần làm
    noi_dung.txt          toàn bộ chữ của trang
    ket_qua_kiem.md       phiếu ghi kết quả kiểm ở chặng 6
  phan_bien_ma_ai/        tài liệu của chặng 7
    trang-ai.html
    nhat_ky.md
    kiem_tra.py
```

Phạm vi của buổi: kiến thức Session 01 và Session 03, cộng thuộc tính `minlength` giới thiệu ở chặng 5. Không CSS (kể cả thuộc tính `style`), không JavaScript, không ARIA (`role`, `aria-...`), không mã máy chủ; không các thẻ và thuộc tính chưa học (`fieldset`, `legend`, `datalist`, `checked`, `selected`, `title`...). Không dùng `div` cho phần nào của trang. Trang hiện bằng kiểu mặc định của trình duyệt: các vùng xếp chồng như những khối chữ thường, không có màu nền hay khung. Đó là đúng; trình bày là việc của CSS từ Session 05.

Quy ước mã của môn: thụt lề 2 khoảng trắng; tên thẻ và thuộc tính viết thường; giá trị thuộc tính trong ngoặc kép; thẻ không rỗng nào cũng có thẻ đóng; mỗi trang một `h1`, cấp tiêu đề không nhảy bậc; `id` viết thường, không dấu, nối bằng gạch ngang; `name` viết thường, không dấu, nối bằng gạch dưới; nhãn đứng riêng và gắn với ô bằng `for` trùng `id` (không bọc ô trong nhãn).

## 4. Các chặng và thời lượng

| Chặng | Việc | Tầng | Mức AI | Thời lượng | Tự kiểm bằng |
|---|---|---|---|---|---|
| 1 | Bộ khung trang | Bắt buộc | AI-0 | 8 phút | `python kiem_tra.py 1` |
| 2 | Khung trang bằng thẻ ngữ nghĩa | Bắt buộc | AI-0 | 15 phút | `python kiem_tra.py 2` |
| 3 | Biểu mẫu đặt mua: các ô chữ | Bắt buộc | AI-0 | 12 phút | `python kiem_tra.py 3` |
| 4 | Biểu mẫu đặt mua: các ô lựa chọn | Bắt buộc | AI-0 | 15 phút | `python kiem_tra.py 4` |
| 5 | Thuộc tính xác thực | Bắt buộc | AI-0 | 12 phút | `python kiem_tra.py 5` |
| 6 | Kiểm bằng trình kiểm W3C, gửi thử, ngăn Accessibility | Bắt buộc | AI-0 | 8 phút | Phiếu `ket_qua_kiem.md` |
| 7 | Phản biện trang do AI sinh | Bắt buộc | AI-2 | 20 phút | Script, trình kiểm, gửi thử, ngăn Accessibility, `nhat_ky.md` |
| | **Tổng tầng Bắt buộc** | | | **90 phút** | |
| 8 | Tra cứu đơn hàng và bảng phí giao hàng | Nâng cao (tùy chọn) | AI-0 | Khoảng 30 phút, ngoài giờ | `python kiem_tra.py nang-cao` |

Thời lượng là ước lượng của người soạn, chưa đo trên lớp thật. Hoàn thành tầng Bắt buộc và bài tổng hợp tại lớp là đạt buổi học. Chặng 8 không tính vào điều kiện đạt.

Chặng nào dùng lại kiến thức nào:

| Chặng | Nội dung của buổi | Kiến thức đã học ở |
|---|---|---|
| 1 | Bộ khung trang chuẩn | Session 01 Lesson 02 |
| 2 | `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`; liên kết tới `id` trong trang | Session 03 Lesson 03; Session 01 Lesson 03 |
| 3 | `form`, `action`, `method`, `label for`, `name`, kiểu ô | Session 03 Lesson 01, 02 |
| 4 | `radio`, `checkbox`, `select`, `textarea`, nút `reset` | Session 03 Lesson 02 |
| 5 | `required`, `placeholder`, `pattern`, `min`, `max`, `value`, `maxlength`; mới: `minlength` | Session 03 Lesson 02; chặng 5 |
| 6 | Trình kiểm W3C, gửi thử, cây trợ năng, chế độ thiết bị | Session 01; Session 03 |
| 7 | Soát một trang đặt hàng do AI viết | Cả hai buổi lý thuyết |

Mức AI:

- **AI-0** (chặng 1 đến 6 và chặng 8): tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi. Được mở lại bài đọc Session 01 và Session 03.
- **AI-2** (chặng 7): được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng bằng công cụ và ghi vào nhật ký.

## 5. Cách dùng script kiểm

Mở cửa sổ dòng lệnh trong thư mục `Bai thuc hanh` (trong VS Code: Terminal, New Terminal), làm xong chặng nào thì gõ số chặng đó:

```text
python kiem_tra.py 3
```

Script đọc `starter/index.html` và kiểm **từ chặng 1 đến chặng bạn gõ**, nên lỡ làm hỏng phần của chặng trước bạn biết ngay. Mỗi mục in "Đạt" hoặc "Chưa đạt" kèm dòng trong tệp cần xem lại. Số mục tăng dần theo chặng; vài mục của nhóm "Quy tắc chung" chỉ xuất hiện khi trang đã có mục, liên kết trong trang hoặc bảng.

Khi chưa làm gì, lệnh `python kiem_tra.py 1` in ra như sau. Đây là điểm xuất phát, không phải lỗi của máy:

<!-- ket-qua: khoi-dau -->
```text
Kiểm bài Lab Session 04, chặng 1 - tệp: starter\index.html
Chặng 1 - Bộ khung trang
  Đạt       Dòng khai báo loại tài liệu ở đầu tệp
  Chưa đạt  Phần tử gốc html có lang="vi"
              - Thẻ <html> chưa có thuộc tính lang="vi".
  Đạt       head và body nằm trong html, head đứng trước
  Chưa đạt  Khai báo bảng mã UTF-8 đứng đầu head
              - Chưa thấy <meta charset="UTF-8"> trong head.
  Chưa đạt  Thẻ viewport trong head
              - Chưa thấy thẻ viewport (<meta name="viewport" ...>) trong head.
  Chưa đạt  Tên trang (title) là "Đặt hàng Ba Lô Mây Trắng"
              - head cần đúng một thẻ title, đang có 0.
  Đạt       Nội dung hiển thị nằm trong body
Quy tắc chung (chặng nào cũng kiểm)
  Đạt       Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự
  Đạt       Thẻ lồng nhau đúng quan hệ cha con
  Đạt       Không có CSS và JavaScript
  Đạt       Không có thẻ, thuộc tính trình bày lỗi thời
  Đạt       Chỉ dùng thẻ đã học ở buổi này
  Đạt       Chỉ dùng kiểu ô, thuộc tính đã học; không dùng ARIA
  Đạt       Thẻ không rỗng không viết kiểu tự đóng
  Đạt       head chỉ dùng cho phần đầu trang (không nhầm với header)
  Đạt       Không dùng div có tên vùng thay cho thẻ ngữ nghĩa
Kết quả: 12/16 mục đạt. Bài chưa đạt, sửa các mục trên rồi chạy lại.
Lệnh vừa chạy kiểm từ chặng 1 đến chặng 1. Còn 4 chặng có kiểm tự động (tới chặng 5).
```

Script không thay được ba việc: nó không biết trang trông thế nào, không bấm gửi biểu mẫu, không đọc cây trợ năng của trình duyệt. Ba việc đó làm ở chặng 6. Dòng cuối của script nhắc "ảnh hiện"; trang của buổi này không có ảnh, bỏ qua ý đó.

---

## Chặng 1. Bộ khung trang

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 8 phút

**Mục tiêu.** Có một tệp `index.html` hợp lệ để các chặng sau đưa nội dung vào.

**Việc cần làm.**

1. Thư mục `starter` là thư mục dự án. Mở `starter/index.html`: tệp mới có bộ khung tối thiểu.
2. Hoàn thiện thẻ `html` và phần đầu trang theo quy ước của môn. Tên trang trên tab ghi ở đầu tệp `noi_dung.txt`.
3. Mở trang bằng trình duyệt để xem tên trang trên tab.

**Tự kiểm.** `python kiem_tra.py 1`

**Kết quả mong đợi.** Trang còn trắng, tab của trình duyệt hiện "Đặt hàng Ba Lô Mây Trắng". Script in:

<!-- ket-qua: 1 -->
```text
Kiểm bài Lab Session 04, chặng 1 - tệp: starter\index.html
Chặng 1 - Bộ khung trang
  Đạt       Dòng khai báo loại tài liệu ở đầu tệp
  Đạt       Phần tử gốc html có lang="vi"
  Đạt       head và body nằm trong html, head đứng trước
  Đạt       Khai báo bảng mã UTF-8 đứng đầu head
  Đạt       Thẻ viewport trong head
  Đạt       Tên trang (title) là "Đặt hàng Ba Lô Mây Trắng"
  Đạt       Nội dung hiển thị nằm trong body
Quy tắc chung (chặng nào cũng kiểm)
  Đạt       Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự
  Đạt       Thẻ lồng nhau đúng quan hệ cha con
  Đạt       Không có CSS và JavaScript
  Đạt       Không có thẻ, thuộc tính trình bày lỗi thời
  Đạt       Chỉ dùng thẻ đã học ở buổi này
  Đạt       Chỉ dùng kiểu ô, thuộc tính đã học; không dùng ARIA
  Đạt       Thẻ không rỗng không viết kiểu tự đóng
  Đạt       head chỉ dùng cho phần đầu trang (không nhầm với header)
  Đạt       Không dùng div có tên vùng thay cho thẻ ngữ nghĩa
Kết quả: 16/16 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
Lệnh vừa chạy kiểm từ chặng 1 đến chặng 1. Còn 4 chặng có kiểm tự động (tới chặng 5).
```

**Lỗi thường gặp.**

- Trình soạn mã tự sinh bộ khung với `lang="en"` và tên trang "Document": đọc lại từng dòng của phần đầu trang.
- Dòng khai báo bảng mã không đứng đầu `head`: xem lại Session 01 Lesson 02.

---

## Chặng 2. Khung trang bằng thẻ ngữ nghĩa

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 15 phút

**Mục tiêu.** Toàn bộ chữ (trừ biểu mẫu) nằm trong một khung trang mà mỗi vùng có vai trò riêng: đọc cây phần tử là biết đâu là phần đầu trang, thanh điều hướng, nội dung chính, nội dung phụ, chân trang.

**Việc cần làm.**

1. Đưa chữ trong `noi_dung.txt` vào phần thân trang, không đổi câu chữ, theo sơ đồ dưới đây. Sơ đồ nói vai trò của từng phần, bạn tự chọn thẻ.

   ```text
   body
     phần đầu trang hiển thị: tên cửa hàng, rồi thanh điều hướng (3 liên kết)
     nội dung chính: tiêu đề của trang, câu giới thiệu
       mục "Sản phẩm": một bài viết trọn ý về Ba lô Mây 20 (tiêu đề, hai đoạn văn)
       mục "Đăng ký và đặt mua": tiêu đề, một câu dẫn (biểu mẫu thêm ở chặng 3)
     nội dung phụ "Lưu ý giao hàng": tiêu đề, ba lưu ý không có thứ tự
     chân trang: hai câu
   ```

2. Bốn vùng phần đầu trang, nội dung chính, nội dung phụ, chân trang nằm ngay trong `body`, theo đúng thứ tự trên. Mỗi mục, mỗi bài viết có tiêu đề của chính nó, đặt bên trong nó.
3. Dàn ý của trang:

   ```text
   Cổng đăng ký và đặt hàng trực tuyến
     Sản phẩm
       Ba lô Mây 20
     Đăng ký và đặt mua
     Lưu ý giao hàng
   ```

4. Thanh điều hướng có ba liên kết nhảy tới ba phần của chính trang này:

   | Chữ bấm | Nhảy tới | `id` của phần đích |
   |---|---|---|
   | Sản phẩm | mục "Sản phẩm" | `san-pham` |
   | Đặt mua | mục "Đăng ký và đặt mua" | `dat-mua` |
   | Lưu ý giao hàng | nội dung phụ | `luu-y` |

5. Không dùng `div` ở bất cứ đâu.

**Tự kiểm.** `python kiem_tra.py 2`. Rồi mở trang, F12, thẻ Elements, chọn từng vùng, mở ngăn Accessibility, đọc vai trò (Role) của nó.

**Kết quả mong đợi.** Trang hiện các khối chữ xếp chồng, ba liên kết là ba dòng có chấm tròn đầu dòng; bấm "Đặt mua" thì địa chỉ thêm `#dat-mua` và trang cuộn tới mục đó. Ngăn Accessibility cho thấy năm vai trò vùng: banner, navigation, main, complementary, contentinfo. Script in thêm nhóm:

<!-- ket-qua: 2 -->
```text
Kiểm bài Lab Session 04, chặng 1 đến 2 - tệp: starter\index.html
Chặng 2 - Khung trang bằng thẻ ngữ nghĩa
  Đạt       Phần đầu trang hiển thị (header) ngay trong body, chứa thanh điều hướng
  Đạt       Tên cửa hàng là một đoạn văn trong phần đầu trang
  Đạt       Thanh điều hướng (nav) có 3 liên kết tới các phần của trang
  Đạt       Đúng một main (nội dung chính)
  Đạt       Nội dung phụ (aside) ngay trong body
  Đạt       Chân trang (footer) ngay trong body
  Đạt       Các vùng theo thứ tự: header, main, aside, footer
  Đạt       Đúng một h1, cấp tiêu đề không nhảy bậc
  Đạt       Dàn ý của trang khớp với đề
  Đạt       Mục Sản phẩm là một section có tiêu đề
  Đạt       Sản phẩm Ba lô Mây 20 là một bài viết (article) có tiêu đề
  Đạt       Bài viết về sản phẩm nằm trong mục Sản phẩm
  Đạt       Mục Đăng ký và đặt mua là một section có tiêu đề
  Đạt       Tiêu đề Lưu ý giao hàng nằm trong nội dung phụ
  Đạt       Ba lưu ý giao hàng là danh sách không thứ tự
  Đạt       Giờ hỗ trợ là một đoạn văn trong chân trang
  Đạt       Không dùng div: mọi phần của trang viết bằng thẻ ngữ nghĩa
  Đạt       Trang có đủ năm vùng: banner, navigation, main, complementary, contentinfo
(...các nhóm khác: mọi mục đạt...)
Kết quả: 36/36 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
Lệnh vừa chạy kiểm từ chặng 1 đến chặng 2. Còn 3 chặng có kiểm tự động (tới chặng 5).
```

**Lỗi thường gặp.**

- Viết `<head>` thay cho phần đầu trang hiển thị: phần đầu trang (`head`) chỉ chứa thông tin cho trình duyệt, nằm ngoài `body`.
- Thanh điều hướng viết bằng `div` có `class="menu"`: trang hiện y hệt, nhưng cây trợ năng chỉ còn 4 vùng.
- Chân trang đặt trong nội dung chính: không còn vùng contentinfo.
- Tiêu đề "Sản phẩm" đặt ngay trên `section` thay vì bên trong: mục không có tiêu đề của chính nó.
- `href="#datmua"` trong khi `id="dat-mua"`: bấm vào không nhảy tới đâu.

**Ảnh mẫu sau chặng 2.**

Ở điện thoại (390 px):

![Kết quả sau chặng 2, 390 px](mau/chang_2_390.png)

---

## Chặng 3. Biểu mẫu đặt mua: các ô chữ

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 12 phút

**Mục tiêu.** Mục "Đăng ký và đặt mua" có một biểu mẫu gửi tới địa chỉ nhận `/dat-mua`; họ tên, mật khẩu, số điện thoại của khách không được nằm trên thanh địa chỉ và lịch sử trình duyệt.

**Việc cần làm.**

1. Đặt biểu mẫu trong mục "Đăng ký và đặt mua", sau câu dẫn. Chọn phương thức gửi theo yêu cầu ở mục tiêu.
2. Thêm sáu ô theo bảng dưới, theo đúng thứ tự. Mỗi cặp nhãn và ô nằm trong một đoạn văn, như bài đọc Session 03. Chọn kiểu ô theo cột "Khách nhập gì".

   | Nhãn | Khách nhập gì | `id` | `name` |
   |---|---|---|---|
   | Họ tên | chữ | `ho-ten` | `ho_ten` |
   | Email | địa chỉ thư điện tử; trình duyệt tự kiểm có "@" | `email` | `email` |
   | Mật khẩu | chữ gõ vào hiện thành dấu chấm | `mat-khau` | `mat_khau` |
   | Số điện thoại | số điện thoại; điện thoại mở bàn phím số | `so-dien-thoai` | `so_dien_thoai` |
   | Số lượng | chỉ nhận số, có nút tăng giảm | `so-luong` | `so_luong` |
   | Ngày nhận hàng | chọn trên lịch | `ngay-nhan` | `ngay_nhan` |

3. Cuối biểu mẫu là nút "Đặt mua" gửi biểu mẫu.
4. Chưa thêm thuộc tính xác thực nào; để chặng 5.

Ô mật khẩu chỉ che chữ trên màn hình. Nó không làm dữ liệu được giữ kín khi gửi đi; `post` cũng chỉ giữ dữ liệu khỏi thanh địa chỉ và lịch sử. Giữ kín trên đường truyền là việc của HTTPS (Session 03 Lesson 01).

**Tự kiểm.** `python kiem_tra.py 3`. Bấm chữ của từng nhãn: con trỏ phải nhảy vào đúng ô.

**Kết quả mong đợi.** Sáu nhãn, sáu ô nằm trên sáu dòng, ô Mật khẩu hiện dấu chấm khi gõ, ô Ngày nhận hàng có biểu tượng lịch. Biểu mẫu lúc này chưa chặn gì: người soạn gõ họ tên một chữ "T", mật khẩu "abc", bỏ trống các ô khác rồi bấm Đặt mua; một máy chủ thử chỉ in lại yêu cầu nhận được `ho_ten=T&email=&mat_khau=abc&so_dien_thoai=&so_luong=&ngay_nhan=`. Chặng 5 sửa điều này. Script in thêm nhóm:

<!-- ket-qua: 3 -->
```text
Kiểm bài Lab Session 04, chặng 1 đến 3 - tệp: starter\index.html
Chặng 3 - Biểu mẫu đặt mua: các ô chữ
  Đạt       Biểu mẫu gửi tới /dat-mua bằng post
  Đạt       Biểu mẫu nằm trong mục Đăng ký và đặt mua
  Đạt       Ô Họ tên: đúng kiểu, có nhãn
  Đạt       Ô Email: đúng kiểu, có nhãn
  Đạt       Ô Mật khẩu: đúng kiểu, có nhãn
  Đạt       Ô Số điện thoại: đúng kiểu, có nhãn
  Đạt       Ô Số lượng: đúng kiểu, có nhãn
  Đạt       Ô Ngày nhận hàng: đúng kiểu, có nhãn
  Đạt       Nút Đặt mua gửi biểu mẫu
  Đạt       Ô nhập và nút nằm trong biểu mẫu, đúng quan hệ cha con
  Đạt       Ô nào cũng có nhãn, for của nhãn trùng id của ô
  Đạt       Ô nào cũng có tên trường (name)
  Đạt       id nối bằng gạch ngang, name nối bằng gạch dưới
(...các nhóm khác: mọi mục đạt...)
Kết quả: 49/49 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
Lệnh vừa chạy kiểm từ chặng 1 đến chặng 3. Còn 2 chặng có kiểm tự động (tới chặng 5).
```

**Lỗi thường gặp.**

- `for` ghi theo `name` (`for="ho_ten"`): nhãn không gắn với ô; `for` trỏ tới `id`.
- Bọc ô trong nhãn: trình duyệt chấp nhận, nhưng quy ước của môn là nhãn đứng riêng và gắn bằng `for`.
- Bỏ nhãn, chỉ để chữ gợi ý trong ô: chữ gợi ý biến mất khi khách bắt đầu gõ.
- Ô thiếu `name`: bấm gửi thì ô đó không được gửi.
- Gửi bằng `get`: họ tên, mật khẩu hiện trên thanh địa chỉ (chặng 6 sẽ thử cho thấy).

**Ảnh mẫu sau chặng 3.**

Ở điện thoại (390 px):

![Kết quả sau chặng 3, 390 px](mau/chang_3_390.png)

---

## Chặng 4. Biểu mẫu đặt mua: các ô lựa chọn

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 15 phút

**Mục tiêu.** Những gì khách chỉ được chọn trong số cửa hàng cho sẵn thì khách chọn, không phải gõ.

**Việc cần làm.** Thêm bốn phần dưới đây vào biểu mẫu, sau ô Ngày nhận hàng và trước nút Đặt mua, theo đúng thứ tự. Sau nút Đặt mua thêm nút "Nhập lại" đưa mọi ô về giá trị ban đầu.

1. **Phương thức thanh toán**: khách chọn đúng một trong hai. Tên trường `thanh_toan`.

   | Nhãn của lựa chọn | `id` | Giá trị gửi đi |
   |---|---|---|
   | Trả tiền mặt khi nhận hàng | `tien-mat` | `tien_mat` |
   | Chuyển khoản trước khi giao | `chuyen-khoan` | `chuyen_khoan` |

2. **Dịch vụ kèm theo**: khách chọn được nhiều hoặc không chọn gì. Tên trường `dich_vu`.

   | Nhãn của lựa chọn | `id` | Giá trị gửi đi |
   |---|---|---|
   | Thêu tên lên ba lô (thêm 30.000 đồng) | `theu-ten` | `theu_ten` |
   | Gói quà (thêm 10.000 đồng) | `goi-qua` | `goi_qua` |
   | Kèm áo mưa trùm ba lô (thêm 25.000 đồng) | `ao-trum` | `ao_trum` |

3. **Tỉnh thành** (nhãn "Tỉnh thành", `id="tinh-thanh"`, `name="tinh_thanh"`): khách chọn trong danh sách thả xuống, theo thứ tự: Hà Nội (`ha_noi`), Hải Phòng (`hai_phong`), Huế (`hue`), Đà Nẵng (`da_nang`), Thành phố Hồ Chí Minh (`ho_chi_minh`), Cần Thơ (`can_tho`). Chữ trong ngoặc là giá trị gửi đi.
4. **Ghi chú giao hàng** (nhãn "Ghi chú giao hàng", `id="ghi-chu"`, `name="ghi_chu"`): khách viết được nhiều dòng.

Câu "Phương thức thanh toán:" và "Dịch vụ kèm theo:" đứng đầu đoạn văn chứa các lựa chọn, như "Cách nhận sách:" trong bài đọc Session 03 Lesson 02.

**Tự kiểm.** `python kiem_tra.py 4`. Bấm lần lượt hai nút thanh toán: chọn nút này thì nút kia tự bỏ. Đánh dấu cả ba dịch vụ: cả ba cùng được chọn.

**Kết quả mong đợi.** Người soạn điền đủ, đánh dấu một dịch vụ, chọn Đà Nẵng, gõ ghi chú, đổi số lượng thành 2 rồi bấm Nhập lại: mọi ô chữ về rỗng, số lượng về giá trị ban đầu (ở chặng 5 là 1), danh sách về Hà Nội, các nút và ô đánh dấu bỏ chọn, không có gì được gửi. Script in thêm nhóm:

<!-- ket-qua: 4 -->
```text
Kiểm bài Lab Session 04, chặng 1 đến 4 - tệp: starter\index.html
Chặng 4 - Biểu mẫu đặt mua: các ô lựa chọn
  Đạt       Phương thức thanh toán: hai nút chọn một cùng nhóm
  Đạt       Dịch vụ kèm theo: ba ô đánh dấu cùng tên trường
  Đạt       Tỉnh thành: danh sách thả xuống đúng sáu lựa chọn
  Đạt       Ô Ghi chú giao hàng: vùng văn bản nhiều dòng, có nhãn
  Đạt       Nút Nhập lại đưa các ô về giá trị ban đầu
  Đạt       Các ô theo đúng thứ tự của đề
(...các nhóm khác: mọi mục đạt...)
Kết quả: 55/55 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
Lệnh vừa chạy kiểm từ chặng 1 đến chặng 4. Còn 1 chặng có kiểm tự động (tới chặng 5).
```

**Lỗi thường gặp.**

- Hai nút thanh toán khác `name`: thành hai nhóm riêng, chọn được cả hai.
- Mỗi ô đánh dấu một `name`: máy chủ không biết các ô đó cùng là "dịch vụ kèm theo".
- `option` thiếu `value`, hoặc `value` viết có dấu: giá trị gửi đi không theo quy ước của cửa hàng.
- Viết `<textarea ... />`: trình duyệt bỏ qua dấu "/", coi mọi thứ phía sau là chữ trong ô; trang mất luôn nội dung phụ và chân trang.
- Nút Nhập lại để kiểu `submit`: bấm vào là gửi đơn.

**Ảnh mẫu sau chặng 4.**

Ở điện thoại (390 px):

![Kết quả sau chặng 4, 390 px](mau/chang_4_390.png)

---

## Chặng 5. Thuộc tính xác thực

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 12 phút

**Mục tiêu.** Trình duyệt chặn đơn thiếu hoặc sai dạng ngay khi khách bấm Đặt mua, theo đúng quy định của cửa hàng.

**Thuộc tính mới: `minlength`.** Session 03 đã dạy `maxlength`: số ký tự tối đa của ô. Thuộc tính đối xứng với nó là `minlength`: **số ký tự tối thiểu**. Ví dụ sau không thuộc bài, chỉ để thử:

```html
<label for="ma-gioi-thieu">Mã giới thiệu</label>
<input type="text" id="ma-gioi-thieu" name="ma_gioi_thieu" minlength="6" maxlength="10">
```

Người soạn gõ thử vào ô rồi bấm gửi (Chromium 157, máy chủ thử chỉ in lại yêu cầu nhận được):

| Gõ vào ô | Kết quả khi bấm gửi |
|---|---|
| `AB12` (4 ký tự) | Bị chặn: con trỏ ở ô Mã giới thiệu, bong bóng báo cần ít nhất 6 ký tự |
| Để trống | Gửi được, máy chủ nhận `ma_gioi_thieu=` (chuỗi rỗng) |
| `AB1234` (6 ký tự) | Gửi được, máy chủ nhận `ma_gioi_thieu=AB1234` |
| `AB12345678XY` (12 ký tự) | Ô chỉ nhận 10 ký tự đầu; gửi được, máy chủ nhận `ma_gioi_thieu=AB12345678` |

Điều rút ra: `minlength` chỉ kiểm khi ô đã có chữ; ô để trống vẫn qua. Ô nào vừa bắt buộc nhập vừa cần đủ số ký tự thì ghi cả `required` lẫn `minlength`. Câu chữ của bong bóng đổi theo trình duyệt và ngôn ngữ, không cần thuộc.

**Việc cần làm.** Thêm thuộc tính cho các ô để trình duyệt kiểm đúng quy định dưới đây.

| Ô | Quy định của cửa hàng |
|---|---|
| Họ tên | Bắt buộc; ít nhất 2 ký tự; chữ gợi ý `Ví dụ: Lê Minh Thư` |
| Email | Bắt buộc; chữ gợi ý `ten@example.com` |
| Mật khẩu | Bắt buộc; ít nhất 8 ký tự |
| Số điện thoại | Bắt buộc; đúng 10 chữ số, chữ số đầu là 0; chữ gợi ý `0912345678` |
| Số lượng | Bắt buộc; từ 1 đến 3; giá trị ban đầu 1 |
| Ngày nhận hàng | Bắt buộc |
| Phương thức thanh toán | Bắt buộc chọn một |
| Dịch vụ kèm theo, Tỉnh thành | Không thêm gì |
| Ghi chú giao hàng | Không bắt buộc; tối đa 200 ký tự; chữ gợi ý `Ví dụ: gọi trước khi giao 15 phút` |

Chữ gợi ý chỉ là ví dụ, không thay được nhãn: ô nào cũng giữ nhãn của nó. Xác thực của trình duyệt chỉ là lớp kiểm đầu: người dùng xóa được thuộc tính trong công cụ của trình duyệt rồi gửi, nên máy chủ của cửa hàng vẫn phải kiểm lại (môn này không học phần đó).

**Tự kiểm.** `python kiem_tra.py 5`, hoặc `python kiem_tra.py` (không ghi số thì kiểm cả năm chặng).

**Kết quả mong đợi.** Ô Họ tên, Email, Số điện thoại, Ghi chú giao hàng hiện chữ gợi ý mờ; ô Số lượng hiện sẵn số 1. Script in thêm nhóm:

<!-- ket-qua: 5 -->
```text
Kiểm bài Lab Session 04, chặng 1 đến 5 - tệp: starter\index.html
Chặng 5 - Thuộc tính xác thực
  Đạt       Họ tên: bắt buộc, có chữ gợi ý
  Đạt       Họ tên: tối thiểu 2 ký tự
  Đạt       Email: bắt buộc, có chữ gợi ý
  Đạt       Mật khẩu: bắt buộc
  Đạt       Mật khẩu: tối thiểu 8 ký tự
  Đạt       Số điện thoại: bắt buộc, có chữ gợi ý, mẫu nhận đúng 10 chữ số bắt đầu bằng 0
  Đạt       Số lượng: bắt buộc, từ 1 đến 3, giá trị ban đầu 1
  Đạt       Ngày nhận hàng: bắt buộc
  Đạt       Phương thức thanh toán: bắt buộc chọn
  Đạt       Ghi chú giao hàng: không bắt buộc, tối đa 200 ký tự, có chữ gợi ý
(...các nhóm khác: mọi mục đạt...)
Kết quả: 65/65 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
```

**Lỗi thường gặp.**

- Ghi `maxlength="8"` cho mật khẩu: đó là tối đa 8 ký tự, ngược với quy định.
- Có `minlength="8"` nhưng quên `required`: để trống mật khẩu vẫn gửi được.
- Mẫu `0[0-9]{8}`: chỉ nhận 9 chữ số, chặn số đúng của khách. Đếm lại: chữ số 0, rồi bao nhiêu chữ số nữa?
- Thêm `required` cho Ghi chú giao hàng: khách không có gì để ghi chú cũng bị chặn.
- Ghi `required` ở cả hai nút thanh toán: không sai, nhưng chỉ cần ở nút đầu là cả nhóm phải chọn (Session 03 Lesson 02).

---

## Chặng 6. Kiểm bằng trình kiểm W3C, gửi thử, ngăn Accessibility

- Tầng: Bắt buộc
- Mức AI: AI-0
- Thời lượng: 8 phút

**Mục tiêu.** Xác nhận trang đạt bốn cách kiểm và ghi lại điều bạn thấy vào phiếu `starter/ket_qua_kiem.md`.

Không có máy chủ nào nhận đơn của bạn. Mở `index.html` trực tiếp bằng trình duyệt (bấm đúp tệp) vẫn thấy được điều cần thấy: trình duyệt có chặn hay không, chặn ở ô nào, và thanh địa chỉ sau khi gửi.

**Việc cần làm.**

1. Script: chạy `python kiem_tra.py`. Ghi số mục đạt vào phiếu.
2. Trình kiểm W3C (bắt buộc khi có mạng): mở `https://validator.w3.org/nu/`, chọn "file upload", gửi `index.html`. Trang đạt khi **không lỗi và không cảnh báo**.
3. Gửi thử, với dữ liệu thử: Họ tên `Lê Minh Thư`, Email `minhthu@example.com`, Mật khẩu `maytrang26`, Số điện thoại `0912345678`, Số lượng 1, Ngày nhận hàng 05/12/2026, Trả tiền mặt khi nhận hàng, Gói quà, Đà Nẵng. Gõ các ô chữ bằng bàn phím.
   - Lần 1: không điền gì, bấm Đặt mua. Ghi con trỏ dừng ở ô nào.
   - Lần 2: điền dữ liệu thử nhưng mật khẩu gõ `may2026` (7 ký tự). Ghi con trỏ dừng ở ô nào.
   - Lần 3: điền đủ dữ liệu thử. Ghi thanh địa chỉ hiện gì sau khi bấm.
   - Lần 4: đổi tạm `method` của biểu mẫu thành `get`, lưu, tải lại trang, gửi như lần 3. Ghi thanh địa chỉ hiện gì. Đổi lại `post`, lưu.
4. Ngăn Accessibility: F12, thẻ Elements, chọn từng vùng rồi từng ô, mở ngăn Accessibility. Ghi số vùng, vai trò từng vùng, tên (Name) của ô mật khẩu.
5. Chế độ thiết bị 390 px rồi bề rộng 1280 px: đọc được, không phải cuộn ngang.

**Kết quả mong đợi** (lời giải mẫu, đo ngày 13/11/2026 bằng trình duyệt nhân Chromium bản 157 và trình kiểm Nu Html Checker):

| Việc kiểm | Kết quả của trang đạt |
|---|---|
| `python kiem_tra.py` | Mọi mục đạt |
| Trình kiểm W3C | 0 lỗi, 0 cảnh báo |
| Gửi thử lần 1 | Bị chặn, con trỏ ở ô Họ tên (ô sai đầu tiên tính từ trên xuống) |
| Gửi thử lần 2 | Bị chặn, con trỏ ở ô Mật khẩu |
| Gửi thử lần 3 | Trình duyệt rời trang, thanh địa chỉ hiện `file:///D:/dat-mua` (chữ ổ đĩa tùy máy), trang báo không tìm thấy tệp; địa chỉ không chứa dữ liệu nào |
| Gửi thử lần 4 (`get`) | Thanh địa chỉ hiện `file:///D:/dat-mua?ho_ten=Lê+Minh+Thư&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&...`: mật khẩu nằm ngay trên địa chỉ |
| Ngăn Accessibility | 5 vùng: banner, navigation, main, complementary, contentinfo; ô mật khẩu có tên "Mật khẩu" (lấy từ nhãn) |
| 390 px và 1280 px | Không cuộn ngang |

Lần 3 "báo không tìm thấy tệp" là dấu hiệu tốt: biểu mẫu đã qua mọi bước kiểm của trình duyệt và được gửi tới địa chỉ nhận `/dat-mua`, chỉ là không có máy chủ ở đó. Với cùng dữ liệu, máy chủ thử của người soạn nhận được yêu cầu `POST /dat-mua`, thân yêu cầu gồm các cặp:

```text
ho_ten = Lê Minh Thư
email = minhthu@example.com
mat_khau = maytrang26
so_dien_thoai = 0912345678
so_luong = 1
ngay_nhan = 2026-12-05
thanh_toan = tien_mat
dich_vu = goi_qua
tinh_thanh = da_nang
ghi_chu =
```

Ô đánh dấu nào không chọn thì không có cặp; ghi chú để trống vẫn gửi chuỗi rỗng.

**Lỗi thường gặp.**

- Kéo hẹp cửa sổ thay cho chế độ thiết bị: luôn dùng chế độ thiết bị.
- Sửa thử ngay trên thẻ Elements rồi tưởng tệp đã đổi: thẻ Elements chỉ sửa cây phần tử đang hiện.
- Phòng máy mất mạng: ghi "chưa kiểm được" ở dòng trình kiểm, làm tiếp các bước khác; giảng viên sẽ thông báo cách kiểm bù.

---

## Chặng 7. Phản biện trang do AI sinh

- Tầng: Bắt buộc
- Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Thời lượng: 20 phút

**Bối cảnh.** Bạn Vân cùng lớp đan móc khóa len để bán trong nhóm lớp với tên "Len Sợi Nhỏ". Vân nhờ một trợ lý AI viết trang đặt hàng; mở trên máy tính thấy ổn nên định gửi đường dẫn vào nhóm lớp tối nay. Các bạn sẽ đặt bằng điện thoại, và Vân cần số điện thoại của từng người để gọi lại khi giao. Vân nhờ bạn soát trước.

**Yêu cầu.** Trang `phan_bien_ma_ai/trang-ai.html` có một số vấn đề thuộc phạm vi Session 01 và Session 03; đề không nói bao nhiêu và ở đâu. Phần lớn trang là đúng.

1. Dùng đủ bốn nguồn bằng chứng: script (trong thư mục `phan_bien_ma_ai`, chạy `python kiem_tra.py`), trình kiểm W3C, gửi thử biểu mẫu như một khách thật (điền mọi ô bằng dữ liệu hợp lệ của bạn, bấm từng nhãn), ngăn Accessibility (số vùng, vai trò và tên của từng ô). Mỗi công cụ thấy một phần khác nhau; có vấn đề chỉ một công cụ thấy.
2. Với mỗi vấn đề: chỉ ra dòng trong tệp, nêu hậu quả với khách hoặc với Vân, sửa ngay trong `trang-ai.html`.
3. Ghi nhật ký giữ - sửa - loại bỏ vào `phan_bien_ma_ai/nhat_ky.md`: ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn bạn đã soát và thấy đúng. Cột bằng chứng ghi điều công cụ báo hoặc điều bạn thấy khi thử, không ghi "em thấy".
4. Nếu có nhờ AI: ghi ở cuối nhật ký bạn đã hỏi gì, đề xuất nào giữ, đề xuất nào loại và vì sao.

**Đầu vào.** `trang-ai.html`, `nhat_ky.md` (có sẵn mẫu bảng và một dòng ví dụ).

**Đầu ra.** `trang-ai.html` đã sửa và `nhat_ky.md` đã điền. Mẫu bảng nhật ký, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` (dòng 53) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| ... | Giữ, Sửa hoặc Loại bỏ | ... | Thông báo của công cụ, ô trình duyệt dừng lại, vai trò hoặc tên trong ngăn Accessibility |

**Kết quả mong đợi sau khi sửa.** Trình kiểm W3C: 0 lỗi, 0 cảnh báo. Ngăn Accessibility: 5 vùng; mỗi ô có tên trùng chữ của nhãn. Gửi thử với dữ liệu hợp lệ: trình duyệt rời trang, tới địa chỉ nhận `/dat-moc-khoa`. Bấm chữ của nhãn nào con trỏ cũng vào đúng ô. Nội dung của trang không mất câu nào, các ô và giá trị gửi đi giữ nguyên. Script in:

<!-- ket-qua: phan-bien-sau -->
```text
Kiểm bài Lab Session 04, chặng 7 (trang do AI sinh) - tệp: trang-ai.html
  Đạt       Dòng khai báo loại tài liệu ở đầu tệp
  Đạt       Phần tử gốc html có lang="vi"
  Đạt       head và body nằm trong html, head đứng trước
  Đạt       Khai báo bảng mã UTF-8 đứng đầu head
  Đạt       Thẻ viewport trong head
  Đạt       Tên trang (title) không rỗng
  Đạt       Nội dung hiển thị nằm trong body
  Đạt       Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự
  Đạt       Thẻ lồng nhau đúng quan hệ cha con
  Đạt       Không có CSS và JavaScript
  Đạt       Không có thẻ, thuộc tính trình bày lỗi thời
  Đạt       Chỉ dùng thẻ đã học ở buổi này
  Đạt       Bảng chỉ dùng cho dữ liệu, có ô tiêu đề
  Đạt       Chỉ dùng kiểu ô, thuộc tính đã học; không dùng ARIA
  Đạt       Thẻ không rỗng không viết kiểu tự đóng
  Đạt       Đúng một h1, cấp tiêu đề không nhảy bậc
  Đạt       Đúng một main (nội dung chính)
  Đạt       head chỉ dùng cho phần đầu trang (không nhầm với header)
  Đạt       Không dùng div có tên vùng thay cho thẻ ngữ nghĩa
  Đạt       section, article nào cũng có tiêu đề
  Đạt       Liên kết trong trang (#...) trỏ tới id có thật
  Đạt       Ô nhập và nút nằm trong biểu mẫu, đúng quan hệ cha con
  Đạt       Ô nào cũng có nhãn, for của nhãn trùng id của ô
  Đạt       Ô nào cũng có tên trường (name)
  Đạt       id nối bằng gạch ngang, name nối bằng gạch dưới
  Đạt       Liên kết nào cũng có href, chữ bấm; mở tab mới thì kèm rel="noopener"
  Đạt       Bảng nào cũng có số cột nhất quán, ô trong đầu bảng là th
Kết quả: 27/27 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
```

Script đạt hết chưa có nghĩa là trang đã ổn: nó chỉ kiểm quy tắc chung, không gửi thử biểu mẫu.

**Lỗi thường gặp.**

- Chỉ sửa điều trình kiểm báo rồi dừng: trình kiểm không đếm vùng và không bấm gửi.
- Thêm `role="..."` để chữa vùng: ARIA chưa học và không thay được thẻ ngữ nghĩa có sẵn.
- Xóa luôn thuộc tính đang gây chặn cho "hết lỗi": khách gõ sai cũng không bị chặn nữa.
- Nhờ AI viết lại cả trang rồi nộp: nhật ký không có bằng chứng, và bản viết lại có thể làm mất phần đang đúng. Mỗi thay đổi phải có một dòng nhật ký.
- Sửa cả những đoạn vốn đúng: trước khi sửa, hỏi công cụ nào cho thấy đoạn đó sai.

---

## Chặng 8. Tra cứu đơn hàng và bảng phí giao hàng

- Tầng: Nâng cao (tùy chọn), làm ngoài giờ
- Mức AI: AI-0
- Thời lượng: khoảng 30 phút

**Mục tiêu.** Trang có thêm một biểu mẫu thứ hai để khách tra cứu đơn và gửi lại được địa chỉ kết quả cho người nhà; nội dung phụ có bảng phí giao hàng.

**Việc cần làm.** Làm tiếp ngay trên trang đã qua chặng 5.

1. Thêm mục "Tra cứu đơn hàng" (`id="tra-cuu"`) vào nội dung chính, ngay sau mục "Đăng ký và đặt mua". Mục có tiêu đề, câu dẫn trong `noi_dung.txt`, rồi một biểu mẫu gửi tới `/tra-cuu`. Địa chỉ kết quả phải lưu và gửi lại được; mã đơn không phải dữ liệu cá nhân. Biểu mẫu có:
   - ô "Mã đơn" (`id="ma-don"`, `name="ma_don"`): bắt buộc; đúng chữ `MT` viết hoa và 6 chữ số; chữ gợi ý `MT260001`;
   - nút "Tra cứu".
2. Thanh điều hướng thêm liên kết "Tra cứu đơn" tới mục mới, đứng giữa "Đặt mua" và "Lưu ý giao hàng".
3. Trong nội dung phụ, sau ba lưu ý: câu "Phí giao hàng theo tỉnh thành:" rồi bảng dưới đây. Ô phí giống nhau của các tỉnh liền nhau chỉ viết một lần, trong một ô cao nhiều hàng; câu miễn phí là ghi chú của cả bảng, một ô rộng hết bề ngang.

   | Tỉnh thành | Phí giao | Thời gian giao |
   |---|---|---|
   | Hà Nội | 20.000 đồng | 1 ngày |
   | Hải Phòng | 30.000 đồng (một ô cao ba hàng) | 2 ngày |
   | Huế | (chung ô với hàng trên) | 3 ngày |
   | Đà Nẵng | (chung ô với hàng trên) | 3 ngày |
   | Thành phố Hồ Chí Minh | 40.000 đồng (một ô cao hai hàng) | 4 ngày |
   | Cần Thơ | (chung ô với hàng trên) | 4 ngày |
   | Đơn từ 2 ba lô được miễn phí giao hàng. (ghi chú, một ô rộng 3 cột) | | |

**Tự kiểm.** `python kiem_tra.py nang-cao`, rồi trình kiểm W3C, chế độ thiết bị 390 px. Mở trang trực tiếp, gõ `MT260001`, bấm Tra cứu; rồi thử `mt260001`.

**Kết quả mong đợi.** Gõ `MT260001` rồi bấm Tra cứu: thanh địa chỉ hiện `file:///D:/tra-cuu?ma_don=MT260001` (qua máy chủ thử: `GET /tra-cuu?ma_don=MT260001`). Gõ `mt260001`: bị chặn ở ô Mã đơn. Trình kiểm W3C: 0 lỗi, 0 cảnh báo; bảng rộng 351 px ở 390 px, không cuộn ngang. Script in:

<!-- ket-qua: nang-cao -->
```text
Kiểm bài Lab Session 04, chặng 1 đến 5 và phần Nâng cao - tệp: starter\index.html
Phần Nâng cao - Tra cứu đơn hàng, bảng phí giao hàng
  Đạt       Mục Tra cứu đơn hàng là một section có tiêu đề
  Đạt       Biểu mẫu tra cứu gửi tới /tra-cuu bằng get
  Đạt       Biểu mẫu tra cứu nằm trong mục Tra cứu đơn hàng
  Đạt       Ô Mã đơn: có nhãn, bắt buộc, có chữ gợi ý, mẫu MT và 6 chữ số
  Đạt       Nút Tra cứu gửi biểu mẫu tra cứu
  Đạt       Bảng phí giao hàng: các phần của bảng (đầu, thân, chân)
  Đạt       Bảng phí giao hàng: mọi hàng chiếm đúng 3 cột
  Đạt       Bảng phí giao hàng: nội dung và loại ô đúng vị trí
  Đạt       Bảng phí giao hàng nằm trong phần Lưu ý giao hàng
(...các nhóm khác: mọi mục đạt...)
Kết quả: 76/76 mục đạt. Phần cấu trúc đã đạt.
Còn hai việc script không làm thay bạn:
  1. Gửi tệp tới trình kiểm W3C (https://validator.w3.org/nu/, chọn file upload): không lỗi, không cảnh báo.
  2. Mở trang bằng trình duyệt, F12, chế độ thiết bị 390 px: đọc được, ảnh hiện, không phải cuộn ngang.
```

**Ảnh mẫu phần Nâng cao.**

Ở điện thoại (390 px):

![Giao diện mẫu phần Nâng cao, 390 px](mau/nang_cao_390.png)

Ở máy tính (1280 px):

![Giao diện mẫu phần Nâng cao, 1280 px](mau/nang_cao_1280.png)

---

## 6. Tổng kết buổi (5 phút cuối của phần lab)

Trả lời miệng với bạn bên cạnh, mỗi câu một ý:

1. Trong bốn cách kiểm, cách nào thấy được điều mà ba cách kia không thấy? Nêu một ví dụ bạn gặp trong buổi.
2. Ô mật khẩu có `minlength="8"` nhưng không có `required`: để trống thì sao, gõ 5 ký tự thì sao?
3. Ở chặng 7, đoạn nào bạn quyết định giữ và bằng chứng là gì?

## 7. Nộp bài

Nén thành một tệp `.zip` đặt tên `[Tên lớp]_IT104_Session04_Lab` (ví dụ `CNTT1_IT104_Session04_Lab.zip`), bên trong có:

- thư mục `starter` (gồm `index.html`, `ket_qua_kiem.md`);
- thư mục `phan_bien_ma_ai` (gồm `trang-ai.html` đã sửa, `nhat_ky.md`).

Nộp theo kênh giảng viên thông báo.

## 8. Thang điểm của lab (10 điểm)

| Phần | Tiêu chí | Điểm |
|---|---|---|
| Trang đặt hàng (chặng 1 đến 6) | Script: tỷ lệ mục đạt của `python kiem_tra.py` | 3,6 |
| | Trình kiểm W3C: không lỗi, không cảnh báo | 1,2 |
| | Trình duyệt: gửi thử đúng như phiếu, 5 vùng, không cuộn ngang ở 390 px và 1280 px | 0,6 |
| | Chất lượng mã script không kiểm được: thụt lề, chữ gợi ý đúng đề, phiếu `ket_qua_kiem.md` ghi kết quả thật | 0,6 |
| Phản biện (chặng 7) | Tìm ra vấn đề, chỉ đúng dòng | 1,2 |
| | Bằng chứng từ công cụ cho từng vấn đề | 0,8 |
| | Tệp đã sửa đạt cả bốn cách kiểm | 1,0 |
| | Nhật ký giữ - sửa - loại bỏ đủ dòng, có dòng "Giữ" hợp lý | 0,8 |
| | Ghi trung thực việc dùng AI | 0,2 |

## 9. Tự học thêm

Những điều bạn có thể thắc mắc trong buổi nhưng thuộc buổi sau hoặc môn khác: tô màu, xếp nhãn và ô thẳng hàng, làm thanh điều hướng nằm ngang (CSS, từ Session 05); máy chủ nhận đơn, lưu mật khẩu và gửi thư xác nhận (lập trình phía máy chủ, không thuộc môn này).

## Phụ lục. Tệp theo từng chặng

| Chặng | Tệp bạn sửa hoặc tạo | Tệp chỉ đọc |
|---|---|---|
| 1 | `starter/index.html` | `starter/noi_dung.txt` |
| 2, 3, 4, 5 | `starter/index.html` | `starter/noi_dung.txt`, tài liệu này |
| 6 | `starter/ket_qua_kiem.md` (và sửa tạm `method` rồi trả lại) | `starter/index.html` |
| 7 | `phan_bien_ma_ai/trang-ai.html`, `phan_bien_ma_ai/nhat_ky.md` | |
| 8 | `starter/index.html` | `starter/noi_dung.txt` |
