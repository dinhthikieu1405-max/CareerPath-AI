# BÁO CÁO PHÂN TÍCH PHẠM VI DỰ ÁN
## CAREERPATH AI – Trợ lý nghề nghiệp thông minh

- **Đơn vị:** Trường Đại học Thủy Lợi
- **Học phần / Lớp:** CSE392 – 66HTTT1
- **Nhóm thực hiện:** Nhóm 6
- **Bài thực hành:** Phân tích phạm vi và ưu tiên các hạng mục của một đề tài

---

## 01 | LỰA CHỌN ĐỀ TÀI

* **Tên đề tài gốc :** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường.
* **Bối cảnh:** Sinh viên mới tốt nghiệp thường khó lựa chọn vị trí phù hợp, xác định kỹ năng còn thiếu và chuẩn bị hồ sơ theo yêu cầu tuyển dụng.
* **Mục tiêu:** Đề xuất hệ thống web hỗ trợ người dùng khai báo hồ sơ, khám phá việc làm, đối chiếu CV–JD và nhận tư vấn có căn cứ để chủ động chuẩn bị ứng tuyển.
* **Đối tượng:** Sinh viên năm cuối và sinh viên mới ra trường. Các bên liên quan gồm người dùng, nhóm phát triển, giảng viên và đơn vị cung cấp dữ liệu tuyển dụng (nếu có).

---

## 02 | PHÂN TÍCH PHẠM VI

### Phạm vi trong dự án
* Hệ thống web phiên bản MVP sử dụng hồ sơ do người dùng cung cấp và dữ liệu JD mẫu hoặc nguồn được phép sử dụng. AI hỗ trợ phân tích và đề xuất; người dùng tự quyết định ứng tuyển.
* **Luồng nghiệp vụ:** Hồ sơ/CV → Tìm và lọc JD → Đối chiếu yêu cầu → AI tư vấn → Người dùng xem và quyết định.

### Phạm vi ngoài dự án
* Không vận hành sàn tuyển dụng hoàn chỉnh.
* Không tự động gửi CV.
* Không xây ứng dụng di động riêng.
* Không huấn luyện LLM từ đầu trong giai đoạn học phần.

### Sản phẩm bàn giao dự kiến
* Tài liệu yêu cầu và phạm vi.
* Danh sách hạng mục ưu tiên.
* Nguyên mẫu web hoặc MVP nếu được yêu cầu.
* Bộ dữ liệu JD minh họa.
* Kịch bản kiểm thử và tài liệu hướng dẫn sử dụng.

---

## 03 | PHÂN LOẠI HẠNG MỤC THEO MoSCoW

> **Chú thích:** **Must have** = bắt buộc; **Should have** = nên có; **Could have** = có nếu đủ nguồn lực; **Won’t have** = không thực hiện trong giai đoạn này.

| Mức ưu tiên | Mã | Hạng mục | Lý do |
| :--- | :--- | :--- | :--- |
| **M – MUST HAVE** | **M01** | Hồ sơ và tải CV | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **M – MUST HAVE** | **M02** | Trích xuất nội dung CV | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **M – MUST HAVE** | **M03** | Danh sách, tìm/lọc JD | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **M – MUST HAVE** | **M04** | Đối chiếu CV–JD và gợi ý việc làm | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **M – MUST HAVE** | **M05** | AI tư vấn nghề nghiệp | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **M – MUST HAVE** | **M06** | Bảo vệ và xóa CV | Thiếu một trong các hạng mục này, MVP không đáp ứng mục tiêu cốt lõi hoặc không bảo vệ được hồ sơ cá nhân. |
| **S – SHOULD HAVE** | **S01** | Phân tích khoảng trống kỹ năng chi tiết | Tăng giá trị sử dụng và cá nhân hóa, nhưng MVP vẫn vận hành nếu hoãn. |
| **S – SHOULD HAVE** | **S02** | Lộ trình học tập | Tăng giá trị sử dụng và cá nhân hóa, nhưng MVP vẫn vận hành nếu hoãn. |
| **S – SHOULD HAVE** | **S03** | Gợi ý chỉnh sửa CV | Tăng giá trị sử dụng và cá nhân hóa, nhưng MVP vẫn vận hành nếu hoãn. |
| **S – SHOULD HAVE** | **S04** | Theo dõi ứng tuyển và dashboard | Tăng giá trị sử dụng và cá nhân hóa, nhưng MVP vẫn vận hành nếu hoãn. |
| **C – COULD HAVE** | **C01** | Phỏng vấn thử bằng AI | Tăng trải nghiệm; chỉ triển khai khi đủ thời gian và nguồn lực. |
| **C – COULD HAVE** | **C02** | Gợi ý thư ứng tuyển | Tăng trải nghiệm; chỉ triển khai khi đủ thời gian và nguồn lực. |
| **C – COULD HAVE** | **C03** | Thông báo việc làm | Tăng trải nghiệm; chỉ triển khai khi đủ thời gian và nguồn lực. |
| **C – COULD HAVE** | **C04** | Thống kê xu hướng tuyển dụng | Tăng trải nghiệm; chỉ triển khai khi đủ thời gian và nguồn lực. |
| **W – WON’T HAVE** | **W01** | Tự động gửi CV | Ngoài phạm vi học phần; chi phí, độ phức tạp hoặc rủi ro cao. |
| **W – WON’T HAVE** | **W02** | Sàn tuyển dụng hoàn chỉnh | Ngoài phạm vi học phần; chi phí, độ phức tạp hoặc rủi ro cao. |
| **W – WON’T HAVE** | **W03** | App di động riêng | Ngoài phạm vi học phần; chi phí, độ phức tạp hoặc rủi ro cao. |
| **W – WON’T HAVE** | **W04** | Huấn luyện LLM từ đầu | Ngoài phạm vi học phần; chi phí, độ phức tạp hoặc rủi ro cao. |

* **Nguyên tắc:** Hoàn thành toàn bộ **Must** trước khi mở rộng **Should** và **Could**. **Won’t** là giới hạn phạm vi, không phải chức năng bị loại bỏ vĩnh viễn.

---

## 04 | TIÊU CHÍ NGHIỆM THU VÀ KIỂM SOÁT

* **Tiêu chí nghiệm thu:** MVP đạt mục tiêu khi người dùng có thể nhập hồ sơ, tìm vị trí từ bộ JD, xem đối chiếu CV–JD và nhận tư vấn giải thích những yêu cầu đã có hoặc còn thiếu minh chứng. Hệ thống cho phép xóa dữ liệu CV và không tự động gửi hồ sơ.
* **Rủi ro chính:** JD lỗi thời, phản hồi AI thiếu căn cứ, dữ liệu cá nhân bị lộ và vượt chi phí API.
* **Biện pháp kiểm soát:** Ghi ngày/nguồn JD, hiển thị căn cứ từ CV–JD, hạn chế lưu thông tin nhạy cảm và thiết lập ngân sách API.

---

## 05 | KẾT LUẬN

Nhóm 6 lựa chọn đề tài này vì có giá trị thực tiễn, phù hợp chuyên ngành HTTT và có thể tiếp tục áp dụng cho WBS, Gantt, quản lý rủi ro, backlog và GitHub Projects xuyên suốt học phần. Phạm vi MVP và MoSCoW giúp nhóm cân đối nguồn lực, kiểm soát thay đổi và ưu tiên giá trị cốt lõi.

---

> *Nguồn đề tài: DS đề tài NCKH sinh viên, lần thứ 40.xlsx. Nội dung phạm vi và ưu tiên là phương án phân tích do nhóm đề xuất; chưa phải kết quả nghiên cứu hoặc sản phẩm đã triển khai.*