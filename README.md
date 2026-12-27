---
mssv: "K235480106070"
ho_ten: "Trần Thị Thùy"
lop: "K59KTP.K01"
x: 0
y: 7
z: 0
min_val: 3
max_val: 32
x_mod_4: 0
y_mod_3: 1
z_mod_3: 0
---
## Cau_1_EP_BVA
### 1.1_Bang_Phan_Vung_EP

| Ma_Vung | Mo_Ta_Phan_Vung | Loai (Valid/Invalid) | Gia_Tri_Dai_Dien | Ket_Qua_Mong_Doi |
| :--- | :--- | :--- | :--- | :--- |
| EP1 | Chuỗi có độ dài từ 3 đến 32 ký tự, không chứa khoảng trắng và không chứa script | Valid | `Demo_K235480106070` | Accept – Tạo bài viết thành công |
| EP2 | Chuỗi rỗng | Invalid | `""` | Reject – Báo tiêu đề không được để trống |
| EP3 | Chuỗi chỉ chứa khoảng trắng | Invalid | `"   "` | Reject – Báo tiêu đề không hợp lệ |
| EP4 | Chuỗi có độ dài nhỏ hơn Min (3 ký tự) | Invalid | `ab` | Reject – Báo tiêu đề phải có ít nhất 3 ký tự |
| EP5 | Chuỗi có độ dài lớn hơn Max (32 ký tự) | Invalid | `ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567` | Reject – Báo tiêu đề không được vượt quá 32 ký tự |
| EP6 | Chuỗi chứa khoảng trắng ở giữa | Invalid | `Bai viet` | Reject – Báo tiêu đề không được chứa khoảng trắng |
| EP7 | Chuỗi chứa thẻ script | Invalid | `<script>alert(1)</script>` | Reject – Từ chối nội dung chứa script |

### 1.2_Bang_Gia_Tri_Bien_BVA

| Diem_Bien | Gia_Tri_Cu_The | Du_Lieu_Mau | Ket_Qua_Mong_Doi (Accept/Reject) |
| :--- | :--- | :--- | :--- |
| Min - 1 | 2 | `AA` | Reject |
| Min | 3 | `AAA` | Accept |
| Min + 1 | 4 | `AAAA` | Accept |
| Max - 1 | 31 | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | Accept |
| Max | 32 | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | Accept |
| Max + 1 | 33 | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | Reject |

## Cau_2_Decision_Table
### 2.1_Bang_Day_Du_8_Quy_Tac

| Dieu_Kien_Hanh_Dong | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| C1: Trong vòng 7 ngày | T | T | T | T | F | F | F | F |
| C2: Tem niêm phong còn nguyên | T | T | F | F | T | T | F | F |
| C3: Có hóa đơn điện tử hợp lệ | T | F | T | F | T | F | T | F |
| Ket_Qua | Hoàn tiền 100% | Từ chối | Đổi mới/Bảo hành | Từ chối | Từ chối | Từ chối | Từ chối | Từ chối |

### 2.2_Bang_Rut_Gon

| Dieu_Kien_Hanh_Dong | G1 | G2 | G3 | G4 |
| :--- | :-: | :-: | :-: | :-: |
| C1: Trong vòng 7 ngày | F | T | T | T |
| C2: Tem niêm phong còn nguyên | - | - | F | T |
| C3: Có hóa đơn điện tử hợp lệ | - | F | T | T |
| Ket_Qua | Từ chối yêu cầu | Từ chối yêu cầu | Chỉ hỗ trợ đổi mới/Bảo hành | Hoàn tiền 100% |

- **So_Test_Case_Toi_Thieu:** 4

## Cau_3_State_Transition_Use_Case
### 3.1_Chuyen_Doi_Hop_Le

| STT | Trang_Thai_Hien_Tai | Su_Kien_Hanh_Dong | Trang_Thai_Dich |
| :---: | :--- | :--- | :--- |
| ST1 | Requested | Khách hàng gửi yêu cầu đổi trả và hệ thống xác nhận đủ điều kiện (trong 7 ngày, tem còn nguyên, có hóa đơn hợp lệ) | Approved |
| ST2 | Approved | Khách hàng gửi trả sản phẩm và đơn vị vận chuyển xác nhận đã nhận hàng | Returned |
| ST3 | Returned | Bộ phận kho xác nhận sản phẩm đã được nhận và hệ thống thực hiện hoàn tiền thành công | Refunded |
| ST4 | Requested | Hệ thống kiểm tra phát hiện yêu cầu không đủ điều kiện (quá 7 ngày hoặc không có hóa đơn hợp lệ) | Rejected |

### 3.2_Chuyen_Doi_Cam

| STT | Trang_Thai_Hien_Tai | Su_Kien_Cam | Ket_Qua_Mong_Doi_Khi_Chan |
| :---: | :--- | :--- | :--- |
| NG1 | Rejected | Nhân viên thử phê duyệt lại phiếu yêu cầu đổi trả đã bị từ chối | Hệ thống không cho phép chuyển trạng thái từ Rejected sang Approved; trạng thái vẫn giữ nguyên Rejected và hiển thị thông báo lỗi |
| NG2 | Refunded | Người dùng thử thực hiện hoàn tiền lần thứ hai cho cùng một phiếu RMA đã hoàn tiền thành công | Hệ thống chặn thao tác hoàn tiền trùng lặp; trạng thái vẫn giữ nguyên Refunded, không phát sinh giao dịch hoàn tiền mới |

### 3.3_Use_Case_Testing

- **Tac_Nhan:**
  - Khách hàng.
  - Nhân viên chăm sóc khách hàng.
  - Nhân viên kho.
  - Hệ thống RMA và hệ thống thanh toán.

- **Tien_Dieu_Kien:**
  - Khách hàng đã đăng nhập vào hệ thống.
  - Đơn hàng đã được giao thành công.
  - Yêu cầu đổi trả được gửi trong vòng 7 ngày kể từ ngày nhận hàng.
  - Sản phẩm còn nguyên tem niêm phong.
  - Khách hàng có hóa đơn điện tử hợp lệ.
  - Phiếu RMA chưa được tạo trước đó.

- **Luong_Chinh:**
  1) Khách hàng đăng nhập hệ thống, chọn đơn hàng đã nhận và chọn chức năng "Yêu cầu đổi trả".
  2) Khách hàng nhập lý do đổi trả, thông tin sản phẩm và gửi yêu cầu RMA.
  3) Hệ thống kiểm tra thời hạn 7 ngày, tình trạng tem niêm phong và hóa đơn điện tử hợp lệ.
  4) Nếu đáp ứng đầy đủ điều kiện, hệ thống chấp nhận yêu cầu và chuyển trạng thái từ Requested sang Approved.
  5) Khách hàng gửi trả sản phẩm theo hướng dẫn của hệ thống.
  6) Nhân viên kho xác nhận đã nhận sản phẩm và cập nhật trạng thái Returned.
  7) Hệ thống thực hiện hoàn tiền 100% và cập nhật trạng thái Refunded.
  8) Hệ thống thông báo kết quả hoàn tiền thành công cho khách hàng.

- **Luong_Ngoai_Le:**
  - Nếu yêu cầu được gửi quá 7 ngày kể từ ngày nhận hàng, hệ thống từ chối yêu cầu và chuyển trạng thái Requested sang Rejected.
  - Nếu khách hàng không có hóa đơn điện tử hợp lệ, hệ thống từ chối yêu cầu đổi trả.
  - Nếu sản phẩm không còn nguyên tem niêm phong nhưng vẫn đáp ứng C1 và C3, hệ thống không hoàn tiền 100%, chỉ hỗ trợ đổi mới/bảo hành theo chính sách.
  - Nếu phiếu RMA đã ở trạng thái Rejected, hệ thống không cho phép phê duyệt lại.
  - Nếu phiếu RMA đã ở trạng thái Refunded, hệ thống không cho phép thực hiện hoàn tiền lần thứ hai.
    
## Cau_4_Test_Cases_Va_Phan_Bien
### 4.1_Hai_Test_Case_Chuan

| TC_ID | Ten_TC | Tien_Dieu_Kien | Du_Lieu_Dau_Vao | Cac_Buoc | Ket_Qua_Mong_Doi | Loai_Ky_Thuat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_01 | Tạo bài viết với tiêu đề hợp lệ có độ dài bằng Min | Người dùng đã đăng nhập Flaskr, có quyền tạo bài viết và đang ở trang tạo bài viết | `title = "AAA"` (3 ký tự) | 1. Mở form tạo bài viết. 2. Nhập `AAA` vào trường Tiêu đề. 3. Nhấn nút Lưu/Đăng. | Hệ thống chấp nhận tiêu đề; bài viết được tạo thành công; dữ liệu lưu có title = "AAA"; hiển thị thông báo thành công. | Positive / EP-BVA |
| TC_02 | Từ chối yêu cầu RMA quá thời hạn 7 ngày | Đơn hàng đã giao thành công cách đây 8 ngày; khách hàng đã đăng nhập; đơn hàng có hóa đơn hợp lệ; sản phẩm còn nguyên tem; chưa có phiếu RMA trước đó | Ngày nhận hàng: 8 ngày trước; C1 = F; C2 = T; C3 = T | 1. Mở danh sách đơn hàng. 2. Chọn đơn hàng đã giao. 3. Chọn chức năng Yêu cầu đổi trả. 4. Nhập lý do đổi trả. 5. Nhấn Gửi yêu cầu. | Hệ thống từ chối yêu cầu vì đã quá thời hạn 7 ngày; phiếu không được chuyển sang Approved; nếu hệ thống tạo phiếu để lưu lịch sử thì trạng thái là Rejected; không phát sinh giao dịch hoàn tiền. | Negative / Decision Table – State Transition |

### 4.2_Phan_Bien_Peer_Review

- **Loi_1:** Thiếu tiền điều kiện (Preconditions). TC_BAD không mô tả trạng thái ban đầu của hệ thống, người dùng đã đăng nhập hay chưa, tài khoản có tồn tại hay không. Điều này khiến người kiểm thử không biết cần chuẩn bị dữ liệu và môi trường như thế nào trước khi thực hiện kiểm thử.

- **Loi_2:** Kết quả mong đợi không rõ ràng và không đo lường được (Expected Result). TC_BAD chỉ ghi "Hệ thống chạy đúng, không có lỗi xảy ra" mà không xác định cụ thể hệ thống phải phản hồi như thế nào, có đăng nhập thành công hay không, chuyển đến trang nào và hiển thị thông báo gì. Vì vậy không thể xác định chính xác kết quả Pass hoặc Fail.

| TC_ID | Ten_TC | Tien_Dieu_Kien | Du_Lieu_Dau_Vao | Cac_Buoc | Ket_Qua_Mong_Doi | Loai_Ky_Thuat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_FIX | Đăng nhập thành công với tài khoản hợp lệ | Người dùng đang ở trang đăng nhập; tài khoản user_test01 đã được tạo và đang hoạt động; người dùng chưa đăng nhập; hệ thống xác thực đang hoạt động | Username: `user_test01`; Password: `[MAT_KHAU_HOP_LE]` | 1. Mở trang đăng nhập. 2. Nhập username `user_test01`. 3. Nhập mật khẩu hợp lệ. 4. Nhấn nút Đăng nhập. | Hệ thống xác thực thông tin thành công; tạo phiên đăng nhập cho user_test01; chuyển người dùng đến trang chủ hoặc trang sau đăng nhập; hiển thị trạng thái đã đăng nhập; không hiển thị thông báo lỗi. | Positive / Functional Testing |
