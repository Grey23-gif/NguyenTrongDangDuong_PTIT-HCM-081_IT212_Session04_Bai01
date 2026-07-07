# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế Prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn

**Đáp án đúng: B**

---

# Phân tích chi tiết vì sao phương án B là tối ưu nhất

Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ **5 thành phần của một Prompt hiệu quả**, giúp AI hiểu chính xác yêu cầu và tạo ra kết quả đúng mong muốn.

## 1. Vai trò (Role)

Prompt quy định rõ:

> "Hãy đóng vai trò là một Java Senior Developer."

Việc xác định vai trò giúp AI phản hồi dưới góc nhìn của một lập trình viên Java nhiều kinh nghiệm, áp dụng tư duy Clean Code và kỹ thuật Refactoring chuyên nghiệp.

---

## 2. Mục tiêu (Goal)

Prompt nêu rõ nhiệm vụ:

> "Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Mục tiêu được mô tả cụ thể nên AI biết chính xác cần thực hiện điều gì, tránh việc chỉ chỉnh sửa giao diện mã nguồn hoặc thay đổi theo hướng không mong muốn.

---

## 3. Ngữ cảnh (Context)

Prompt cung cấp đầy đủ ngữ cảnh:

* Đối tượng cần xử lý là **class DiscountService**.
* Đoạn mã hiện tại sử dụng quá nhiều **if-else lồng nhau**.
* Mong muốn chuyển sang kỹ thuật **Guard Clauses (return sớm)** để mã nguồn dễ đọc và dễ bảo trì hơn.

Nhờ có ngữ cảnh đầy đủ, AI hiểu rõ vấn đề đang gặp phải và áp dụng đúng giải pháp phù hợp.

---

## 4. Ràng buộc (Constraints)

Prompt đưa ra các ràng buộc rất rõ ràng:

* Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu.
* Không thay đổi kiểu dữ liệu đầu vào và đầu ra.
* Sử dụng Java 11.

Các ràng buộc này giúp đảm bảo sau khi refactor, chương trình vẫn hoạt động đúng như ban đầu và tương thích với môi trường yêu cầu.

---

## 5. Định dạng đầu ra (Output Format)

Prompt yêu cầu:

* Trả về toàn bộ mã nguồn Java hoàn chỉnh.
* Kèm theo phần giải thích ngắn bằng tiếng Việt.

Điều này giúp kết quả rõ ràng, dễ kiểm tra và dễ đối chiếu với mã nguồn ban đầu.

---

# Phân tích lý do loại trừ các phương án còn lại

## Phương án A

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

* Yêu cầu quá chung chung.
* Không xác định vai trò của AI.
* Không nêu rõ mục tiêu sử dụng Guard Clauses.
* Không cung cấp ngữ cảnh cụ thể.
* Không có ràng buộc giữ nguyên nghiệp vụ.
* Không quy định phiên bản Java.
* Không yêu cầu định dạng đầu ra.

### Nguy cơ

AI có thể:

* Chỉ đổi tên biến hoặc format lại mã nguồn.
* Refactor theo nhiều hướng khác nhau.
* Vô tình thay đổi logic tính chiết khấu.

Do đó phương án A không đảm bảo đúng yêu cầu đề bài.

---

## Phương án C

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

* Java Stream API không phù hợp để xử lý các điều kiện rẽ nhánh như bài toán này.
* Mục tiêu "viết ngắn gọn nhất" không đồng nghĩa với Clean Code.
* Không yêu cầu sử dụng Guard Clauses.
* Không có ràng buộc giữ nguyên logic nghiệp vụ.
* Không quy định kiểu dữ liệu đầu vào và đầu ra.
* Không yêu cầu định dạng đầu ra.

### Nguy cơ

AI có thể:

* Lạm dụng Stream API khiến mã nguồn khó đọc.
* Thay đổi logic tính chiết khấu.
* Sinh ra đoạn mã ngắn nhưng khó bảo trì.

Vì vậy phương án C không phải lựa chọn phù hợp.

---

# Kết luận

**Đáp án đúng là: B.**

Phương án B là prompt tối ưu nhất vì đáp ứng đầy đủ **5 thành phần của một Prompt hiệu quả**:

1. Vai trò (Role)
2. Mục tiêu (Goal)
3. Ngữ cảnh (Context)
4. Ràng buộc (Constraints)
5. Định dạng đầu ra (Output Format)

Nhờ đó, AI sẽ tái cấu trúc mã nguồn theo **Guard Clauses (return sớm)**, vẫn giữ nguyên logic nghiệp vụ, tương thích với Java 11 và trả về kết quả đúng định dạng yêu cầu. Đây là phương án đáp ứng đầy đủ nhất các yêu cầu của đề bài và hạn chế tối đa nguy cơ phát sinh lỗi logic trong quá trình refactor.
