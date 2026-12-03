# Kết nối Google Sheets + Gmail (5 phút)

App tĩnh không tự gửi mail được. Phần này dùng **Google Apps Script của chính anh**:
app gửi dữ liệu lên một Web App, script ghi vào Google Sheets trong Drive và gửi mail
kèm file Excel **mỗi khi một lô được đánh dấu hoàn tất**. Miễn phí, không lộ mật khẩu.
Ngoài tổng tiến độ, script còn ghi **chi tiết từng hàng**, **danh sách cảnh báo** và
**nhật ký nhập** (ai/máy nào sửa hàng nào, lúc nào).

## Cài đặt

1. Mở app → menu (☰) → **Đồng bộ Google & báo cáo mail** → mở **Hướng dẫn cài đặt** →
   bấm **Sao chép mã Code.gs** (hoặc tải file `Code.gs` trong thư mục này).
2. Vào [script.google.com](https://script.google.com/) → **Dự án mới**, đặt tên “KK2027”.
3. Xoá nội dung mặc định trong `Code.gs`, dán toàn bộ mã vừa sao chép.
4. (Tuỳ chọn) Sửa dòng đầu:
   ```js
   const EMAIL_NHAN = ''; // để trống = gửi về Gmail đang đăng nhập
   ```
   Muốn nhận ở địa chỉ khác thì điền, ví dụ `'ten@gmail.com'`.
5. Bấm **Chạy** hàm `testSetup` một lần → Google hỏi quyền → **Cho phép**
   (Drive, Trang tính, Gửi email; sau đó thêm **Kết nối với dịch vụ bên ngoài**
   để script tải file `.xlsx` từ Google Sheets làm tệp đính kèm).
   Script sẽ tạo file **“KK2027 - Tiến độ kiểm kê”** trong Drive của anh
   (kiểm tra bằng link trong phần Kết quả chạy).
6. Bấm **Triển khai → Triển khai mới → Ứng dụng web**:
   - **Thực thi với tư cách:** Tôi
   - **Ai có quyền truy cập:** Mọi người
   - Bấm **Triển khai**, cấp quyền nếu được hỏi.
7. Sao chép URL dạng `https://script.google.com/macros/s/…/exec`.
8. App đã điền sẵn URL này; máy mới mở app là đồng bộ được ngay.
   Nếu anh tự tạo dự án Apps Script khác, dán URL của mình vào ô **URL Web App**,
   bấm **Lưu cấu hình**, rồi **Gửi thử**.
   - Nhận được mail “Mail thử kết nối” là xong.
   - Nếu không thấy mail, kiểm tra mục **Thư rác/Spam**.

## Cách hoạt động

- Sau mỗi lần lưu dữ liệu, app tự gửi bản mới lên Google sau ~5 giây
  (bật/tắt bằng ô **Tự đồng bộ sau khi lưu dữ liệu**).
- Điền **Tên máy / người nhập** trong menu **Đồng bộ Google** (một lần trên mỗi
  điện thoại) để cột “Máy / người nhập” trong các tab ghi đúng người thực hiện.
- Khi bấm **Đánh dấu hoàn tất** một lô, app gửi ngay và Google gửi 1 mail kèm **2 file Excel**:
  file **KK2027_Lo_…xlsx** của chính lô đó (đúng mẫu **Xuất Excel lô**: sheet `Lô …` + `Đối chiếu 2026`)
  và file tiến độ chung của cả vườn.
- Trong Google Sheets có 7 tab:
  - **Tiến độ**: 95 lô + KV, trạng thái, tổng 2026/2027, lệch, giờ hoàn tất.
  - **Theo ngày**: mỗi ngày một dòng (lô đã nhập, đã xong, cảnh báo, tổng cây…)
    để xem tiến độ theo ngày.
  - **Chi tiết**: từng hàng của từng lô — Tổng ĐT, G, +, C, K1, K2, O, số 2026,
    lệch phúc tra, trạng thái, người nhập, máy nhập, giờ cập nhật, **Hướng** (A/B/C
    với lô 117 và 351).
  - **Cảnh báo**: tự lọc hàng lệch tổng 6 cột, trùng số hàng, thiếu số hàng và
    lệch phúc tra ≥ 2 cây; hàng phúc tra tô vàng cam, lỗi khác tô hồng đỏ; hàng
    của lô chia hướng ghi rõ “Hướng A/B/C”.
  - **Nhật ký nhập**: ai/máy nào thêm, sửa hay xoá hàng nào, giá trị cũ → mới.
    Lần đồng bộ đầu tiên ghi gọn “Nhập lần đầu: N hàng” cho mỗi lô.
  - **Nhật ký**: mỗi lần đồng bộ có thay đổi, lô hoàn tất hoặc đồng bộ tay là một
    dòng: thời điểm, lý do, lô/KV/trạng thái, tổng 2027–2026, lệch, người KK, máy
    nhập, ngày, số lô/số hàng **đã đổi**, danh sách lô vừa thay đổi. Tab này giữ
    lâu dài để xem lại; app đọc qua `?action=history&days=N` cho mục **Thông báo →
    Lịch sử** (lọc 7/30/90/365 ngày và theo máy nhập). Các lần tự đồng bộ liên tiếp
    trong 15 phút của cùng một máy được gộp thành một dòng kèm số lần. Với các dòng cũ chỉ có giờ,
    script dựng lại số hàng/lô đã sửa và máy nhập từ tab **Nhật ký nhập** trong
    khoảng giữa hai lần đồng bộ, ghi rõ “theo Nhật ký nhập”.
  - **Xoá lô**: mỗi lô bị xoá sạch để phúc tra lại một dòng (lô, giờ xoá, máy xoá).
    Máy khác đọc tab này để tự làm trống lô cũ trên máy mình.
- Nhiều máy/điện thoại dùng **cùng một URL** sẽ ghi về cùng một Sheet. Mỗi lần gửi,
  script **gộp theo lô**: lô nào đã có số liệu và mới hơn (theo thời điểm lưu trên máy)
  thì giữ bản mới, máy khác không xoá mất lô đã nhập. Các lần đồng bộ trùng nhau được
  **xếp hàng bằng LockService**, nên máy gửi sau không đè mất lô máy khác vừa ghi.
  Ngoại lệ duy nhất: máy nào **thực sự xoá hết hàng có số liệu của một lô** (app gửi
  kèm mốc `clearedAt` mới hơn bản trên Sheet) thì script mới gỡ các dòng cũ của lô đó
  ở tab **Tiến độ** và **Chi tiết**, đồng thời ghi lô vào tab **Xoá lô**. Máy khác
  khi tải tiến độ hoặc mở lô sẽ thấy lệnh xoá này và tự làm trống lô trên máy mình
  (trừ khi máy đó đã sửa lô sau mốc xoá). Máy chỉ mở lô hoặc sửa thông tin phiếu (hướng,
  ngày, người KK…) không còn xoá dữ liệu của máy khác.
- Khi **mở một lô**, app tự đọc bản mới nhất của lô đó từ tab **Chi tiết** và **Tiến độ**.
  Nếu máy khác lưu sau, app tải bản đó về máy và hiện cảnh báo “Lô này vừa được
  … sửa lúc …”. Nếu máy đang dùng có bản chưa đồng bộ mới hơn, hoặc đang có bản nháp
  nhập dở, app giữ bản trên máy để tránh ghi đè; khi bị chặn vì nháp, banner có nút
  **Bỏ nháp, tải bản Google** để lấy bản trên Sheet (nháp lưu y hệt dữ liệu cũ thì tự
  bỏ qua). Bản tải về gồm số liệu từng hàng,
  trạng thái hoàn tất và người KK; hướng lô và ghi chú vẫn giữ trên máy.
- Trong app, bấm **Đồng bộ Google → Tải tiến độ đội về máy** (hoặc mở tab **Bản đồ tiến độ**)
  để đọc tiến độ các máy khác về bản đồ: lô do máy khác nhập/hoàn tất hiện viền nét đứt.
  Dữ liệu chỉ để xem, không ghi vào dữ liệu của máy đang dùng.
- Muốn xem **từng hàng** đã đồng bộ ngay trong app: menu ☰ → **Chi tiết đồng bộ (Google)**,
  hoặc bấm **Chi tiết đồng bộ** khi đang mở một lô. Màn hình này đọc tab **Chi tiết** trên
  Sheet, có chọn lô, tô màu cảnh báo/phúc tra và chỉ để xem — không sửa dữ liệu máy.

## Khi sửa Code.gs

Sửa xong phải vào **Triển khai → Quản lý triển khai → biểu tượng bút → Phiên bản: Mới**
rồi **Triển khai**. Không cần đổi URL nếu vẫn dùng đúng deployment cũ.

Bản mới tự tạo thêm các tab **Chi tiết**, **Cảnh báo**, **Nhật ký nhập** và **Xoá lô**
ngay lần đồng bộ kế tiếp. Muốn tạo trước, chạy hàm `testSetup` trong editor.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| App báo “HTTP 401/403” hoặc trả về trang đăng nhập | Kiểm tra lại quyền truy cập Web App = **Mọi người** |
| Gửi thử báo “không đọc được phản hồi” | Trình duyệt chặn CORS; dữ liệu vẫn được ghi nhưng app không hiện được link Sheet. Mở Drive kiểm tra file “KK2027 - Tiến độ kiểm kê”. |
| Không nhận được mail | Xem Spam; kiểm tra `EMAIL_NHAN`; tài khoản Gmail còn hạn mức gửi mail |
| Muốn đổi nơi lưu | Xoá property `SPREADSHEET_ID` trong Apps Script (Cài đặt dự án → Thuộc tính tập lệnh), chạy `testSetup` lại |
