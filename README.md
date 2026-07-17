# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt cũ

Prompt cũ:

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

### Lỗ hổng

* **Không xác định vai trò (Role)**

  * AI không biết phải phân tích dưới góc nhìn Developer, Business Analyst hay Maintainer.

* **Thiếu ngữ cảnh nghiệp vụ (Context)**

  * Không cung cấp ý nghĩa các biến.
  * AI chỉ có thể suy đoán logic từ tên biến `a`, `b`, `c`.

* **Không có ràng buộc (Constraints)**

  * Không yêu cầu sinh Javadoc.
  * Không yêu cầu comment inline.
  * Không yêu cầu ánh xạ biến sang thuật ngữ nghiệp vụ.

* **Không quy định định dạng đầu ra (Output Format)**

  * AI có thể trả lời dưới dạng mô tả thay vì mã nguồn đã chú thích.

### Rủi ro Hallucination

* AI có thể hiểu sai:

  * `b = 1` là khách hàng mới.
  * `b = 2` là khách VIP.
  * `c` là mã giảm giá thông thường.

* Kết quả giải thích không đồng nhất với nghiệp vụ thực tế của dự án.

---

## 2. Prompt tối ưu

```text
[Role]
Act as a Senior Java Developer and Software Maintainer.

[Goal]
Phân tích đoạn mã nguồn Java cũ, giải thích logic nghiệp vụ, sinh Javadoc và comment để phục vụ bảo trì hệ thống.

[Context]
Đây là hàm tính chiết khấu trong hệ thống E-commerce.

Quy ước nghiệp vụ:
- b = 1 tương ứng khách hàng Silver.
- b = 2 tương ứng khách hàng Gold.
- c biểu thị trạng thái voucher miễn phí vận chuyển (FreeShip Voucher).
- a là giá trị đơn hàng.

Mục tiêu là giúp đội phát triển hiểu chính xác logic hiện tại trước khi chỉnh sửa.

[Constraints]
1. Không thay đổi logic gốc.
2. Phải giải thích ý nghĩa nghiệp vụ của từng biến.
3. Sinh đầy đủ Javadoc cho phương thức.
4. Thêm comment inline cho các đoạn điều kiện hoặc phép tính phức tạp.
5. Nếu phát hiện logic khó hiểu thì giải thích bằng comment thay vì sửa code.
6. Sử dụng thuật ngữ nghiệp vụ Silver, Gold và FreeShip Voucher trong phần mô tả.

[Output Format]
1. Tóm tắt logic nghiệp vụ.
2. Bảng ánh xạ biến.
3. Mã nguồn Java đã bổ sung Javadoc và inline comments.
```

---

## 3. Kết quả AI sinh ra

```java
/**
 * Tính toán mức chiết khấu cho đơn hàng dựa trên hạng thành viên
 * và trạng thái voucher miễn phí vận chuyển.
 *
 * Business Rules:
 * - Silver Member (b = 1): giảm 5% giá trị đơn hàng.
 * - Gold Member (b = 2): giảm 10% giá trị đơn hàng.
 * - FreeShip Voucher (c = true): cộng thêm ưu đãi 20.
 *
 * @param a Giá trị đơn hàng.
 * @param b Hạng thành viên:
 *          1 = Silver,
 *          2 = Gold.
 * @param c Trạng thái sử dụng FreeShip Voucher.
 * @return Tổng giá trị chiết khấu được áp dụng.
 */
public double cD(double a, int b, boolean c) {

    double d = 0;

    // Thành viên Silver được giảm 5%
    if (b == 1) {
        d = a * 0.05;
    }

    // Thành viên Gold được giảm 10%
    else if (b == 2) {
        d = a * 0.10;
    }

    // Nếu khách hàng sử dụng voucher miễn phí vận chuyển
    // thì cộng thêm một khoản ưu đãi cố định
    if (c) {
        d += 20;
    }

    return d;
}
```

### Bảng ánh xạ biến

| Biến | Ý nghĩa nghiệp vụ             |
| ---- | ----------------------------- |
| a    | Giá trị đơn hàng              |
| b    | Loại khách hàng (Silver/Gold) |
| c    | FreeShip Voucher              |
| d    | Tổng giá trị chiết khấu       |

### Tóm tắt logic nghiệp vụ

* Nếu khách hàng thuộc nhóm **Silver** thì được giảm 5% giá trị đơn hàng.
* Nếu khách hàng thuộc nhóm **Gold** thì được giảm 10% giá trị đơn hàng.
* Nếu sử dụng **FreeShip Voucher** thì được cộng thêm ưu đãi cố định.
* Hàm trả về tổng mức chiết khấu cuối cùng áp dụng cho đơn hàng.
