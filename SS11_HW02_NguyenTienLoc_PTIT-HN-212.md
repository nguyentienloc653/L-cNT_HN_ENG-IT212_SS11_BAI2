# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt cũ

**Prompt cũ:**

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

### Lỗ hổng

- Không xác định **Vai trò (Role)** của AI nên AI có thể trả lời theo nhiều góc nhìn khác nhau.
- Không mô tả rõ **Mục tiêu (Task)** ngoài việc giải thích và thêm comment.
- Thiếu **Ngữ cảnh (Context)** của dự án nên AI không hiểu ý nghĩa nghiệp vụ của các biến `a`, `b`, `c`.
- Không có **Ràng buộc (Constraint)** về cách giải thích, quy ước nghiệp vụ hay chuẩn Javadoc.
- Không quy định **Định dạng đầu ra (Output Format)** nên AI có thể trả về giải thích và mã nguồn lẫn lộn, khó sử dụng.
- Prompt quá ngắn nên AI dễ sinh nội dung chung chung, không đúng với nghiệp vụ của dự án.

---

# 2. Prompt tối ưu

```text
Đóng vai Senior Java Developer có hơn 10 năm kinh nghiệm bảo trì các hệ thống Java Enterprise.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây, giải thích chính xác nghiệp vụ của hàm và bổ sung tài liệu để giúp đội phát triển dễ dàng bảo trì.

Ngữ cảnh:
Đây là đoạn code cũ của hệ thống E-commerce do một lập trình viên đã nghỉ việc để lại. Hàm không có Javadoc, không có comment và các biến được đặt tên khó hiểu.

Quy ước nghiệp vụ:
- b = 1 là khách hàng Silver.
- b = 2 là khách hàng Gold.
- c là trạng thái khách hàng có voucher freeship.

Ràng buộc:
- Không thay đổi logic của chương trình.
- Giải thích theo đúng ngôn ngữ nghiệp vụ.
- Map rõ ý nghĩa của từng biến.
- Sinh Javadoc chuẩn cho class và method.
- Thêm comment inline cho các đoạn logic quan trọng.
- Nếu có điểm chưa chắc chắn thì ghi rõ là giả định, không tự suy diễn.

Định dạng đầu ra:
1. Giải thích chức năng của hàm.
2. Bảng mapping các biến.
3. Mã nguồn Java đã được bổ sung đầy đủ Javadoc và comment.
4. Chỉ sử dụng một code block Java.

Đoạn code:

public class DiscountCalculator {
    public double cD(double a, int b, boolean c) {
        double d = 0;
        if (b == 1) d = a * 0.05;
        else if (b == 2) d = a * 0.10;
        if (c) d += 20000;
        return Math.max(a - d, 0);
    }
}
```

---

# 3. Kết quả AI sinh ra

## Giải thích

Hàm `cD()` dùng để tính số tiền cuối cùng khách hàng phải thanh toán sau khi áp dụng các chương trình ưu đãi.

Quy tắc nghiệp vụ:

- Tham số `a` là giá trị đơn hàng.
- Tham số `b` xác định loại khách hàng:
    - `1`: Silver.
    - `2`: Gold.
- Tham số `c` cho biết khách hàng có voucher miễn phí vận chuyển hay không.

Khách hàng Silver được giảm 5% giá trị đơn hàng.

Khách hàng Gold được giảm 10% giá trị đơn hàng.

Nếu khách hàng có voucher freeship thì được giảm thêm 20.000 VNĐ.

Kết quả cuối cùng luôn lớn hơn hoặc bằng 0.

---

## Mapping biến

| Biến | Ý nghĩa nghiệp vụ |
|------|-------------------|
| a | Giá trị đơn hàng |
| b | Loại khách hàng |
| c | Có voucher freeship |
| d | Tổng giá trị chiết khấu |

---

## Mã nguồn Java đã có Javadoc và Comment

```java
/**
 * Lớp hỗ trợ tính toán chiết khấu cho đơn hàng.
 *
 * <p>Quy ước nghiệp vụ:
 * <ul>
 *     <li>b = 1: Khách hàng Silver.</li>
 *     <li>b = 2: Khách hàng Gold.</li>
 *     <li>c = true: Có voucher miễn phí vận chuyển.</li>
 * </ul>
 */
public class DiscountCalculator {

    /**
     * Tính số tiền khách hàng cần thanh toán sau khi áp dụng các chương trình ưu đãi.
     *
     * @param a Giá trị đơn hàng.
     * @param b Loại khách hàng (1 = Silver, 2 = Gold).
     * @param c Trạng thái khách hàng có voucher freeship hay không.
     * @return Tổng tiền sau khi áp dụng toàn bộ ưu đãi.
     */
    public double cD(double a, int b, boolean c) {

        // Tổng số tiền được giảm
        double d = 0;

        // Khách hàng Silver được giảm 5%
        if (b == 1) {
            d = a * 0.05;
        }
        // Khách hàng Gold được giảm 10%
        else if (b == 2) {
            d = a * 0.10;
        }

        // Nếu có voucher freeship thì giảm thêm 20.000 VNĐ
        if (c) {
            d += 20000;
        }

        // Tính số tiền cuối cùng sau khi áp dụng chiết khấu
        double total = a - d;

        // Đảm bảo số tiền thanh toán không âm
        return Math.max(total, 0);
    }
}
```

---

# 4. Kết luận

Prompt mới đã áp dụng đầy đủ **5 thành phần của một Prompt hiệu quả**, bao gồm:

- **Role (Vai trò):** Senior Java Developer.
- **Task (Mục tiêu):** Phân tích nghiệp vụ, giải thích logic và bổ sung Javadoc.
- **Context (Ngữ cảnh):** Đoạn code cũ của hệ thống E-commerce cần bảo trì.
- **Constraint (Ràng buộc):** Giữ nguyên logic, map biến theo nghiệp vụ, sinh Javadoc và comment chuẩn.
- **Output Format (Định dạng đầu ra):** Quy định rõ phần giải thích, bảng mapping và mã nguồn Java.

Nhờ đó, AI tạo ra kết quả đầy đủ, chính xác, bám sát nghiệp vụ và hỗ trợ hiệu quả cho việc bảo trì mã nguồn, đồng thời hạn chế tình trạng AI suy diễn sai hoặc tạo nội dung không liên quan.