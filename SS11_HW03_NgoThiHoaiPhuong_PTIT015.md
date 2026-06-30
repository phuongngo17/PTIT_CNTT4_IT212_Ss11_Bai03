# BÀI TẬP THỰC HÀNH - SESSION 11 - BÀI 03
## Chủ đề: Kỹ thuật Prompt Nâng cao – Cung cấp Business Context để AI tìm lỗi chính xác

---

## PHẦN 3 – YÊU CẦU THỰC HIỆN

---

### 3.1. Giải thích tại sao cách tiếp cận "giao phó hoàn toàn cho AI tìm lỗi" mà không cung cấp Context nghiệp vụ lại thất bại

**Lý do cốt lõi:** AI không biết điều gì đúng về mặt nghiệp vụ nếu không được cho biết.

Khi người dùng chỉ dùng prompt mờ nhạt như:
> *"Tìm lỗi và sửa code giúp tôi"*

AI sẽ thất bại vì những nguyên nhân sau:

#### ① AI phân tích code theo cú pháp, không theo ngữ nghĩa nghiệp vụ

AI nhìn vào đoạn code:
```java
if (order.getTotalAmount() > 500000) {
    shippingFee = 0;
} else {
    shippingFee = 30000;
}
```
Về mặt **cú pháp Java**, đoạn code này hoàn toàn hợp lệ – không có lỗi biên dịch, không có NullPointerException, không vi phạm quy tắc lập trình nào. AI không thể tự suy ra rằng toán tử `>` phải là `>=` vì nó **không biết quy tắc kinh doanh** là "từ 500.000 VNĐ trở lên" có nghĩa là bao gồm cả đúng 500.000 VNĐ.

#### ② AI ưu tiên các tối ưu hóa hình thức thay vì tìm lỗi logic ẩn

Khi không có ngữ cảnh cụ thể, AI sẽ áp dụng các "phản xạ refactor" phổ biến nhất mà nó đã học:
- Rút gọn `if-else` thành toán tử 3 ngôi (`? :`)
- Loại bỏ biến trung gian không cần thiết
- Tối ưu hóa tên biến

AI sẽ trả về code trông "sạch hơn" nhưng **vẫn chứa bug gốc**:
```java
// AI refactor mà không fix bug - lỗi vẫn còn:
return order.getTotalAmount() > 500000 ? 0 : 30000;
```

#### ③ Lỗi toán tử logic là "lỗi vô hình" – không có dấu hiệu nhận biết nếu thiếu Business Rule

| Loại lỗi | Dấu hiệu AI có thể phát hiện | Cần Business Context? |
|---|---|---|
| Lỗi cú pháp (`SyntaxError`) | ✅ Rõ ràng, tự phát hiện được | Không |
| Lỗi runtime (`NullPointerException`) | ✅ Có thể suy luận | Ít cần |
| **Lỗi logic nghiệp vụ** (`>` thay vì `>=`) | ❌ Vô hình, không tự phát hiện được | **Bắt buộc** |

#### ④ AI không có khả năng "đọc ý định" của lập trình viên

AI chỉ thấy code, không thấy tài liệu đặc tả, không thấy hợp đồng với khách hàng, không thấy cuộc họp nghiệp vụ. Nếu không được cung cấp Business Rule rõ ràng, AI sẽ **giả định rằng code hiện tại là đúng** và chỉ cải thiện hình thức của nó.

> **Kết luận:** Prompt mơ hồ dẫn đến output mơ hồ. AI cần được trao đủ "ngữ cảnh domain" (Domain Context) để phân biệt đâu là lỗi thật sự về nghiệp vụ, không phải chỉ là vấn đề về phong cách code.

---

### 3.2. Prompt Nâng cao có cung cấp Business Rule để AI đối chiếu

#### 📋 NỘI DUNG PROMPT ĐÃ THIẾT KẾ:

---

```
## ROLE
Bạn là một Senior Java Developer kiêm Business Analyst cho hệ thống thương mại điện tử TechShop.
Nhiệm vụ của bạn là kiểm tra mã nguồn dựa trên Business Rule đã được xác định, phát hiện sai lệch
và thực hiện Refactor toàn bộ hàm.

---

## BUSINESS RULE (Quy tắc nghiệp vụ – nguồn chân lý duy nhất)

BR-001: FREESHIP POLICY
  - Điều kiện: Tổng giá trị đơn hàng (totalAmount) >= 500.000 VNĐ
  - Kết quả: shippingFee = 0 (miễn phí vận chuyển)
  - Ngược lại: shippingFee = 30.000 VNĐ (phí vận chuyển tiêu chuẩn)
  - Lưu ý quan trọng: Ngưỡng 500.000 VNĐ là BAO GỒM (inclusive), tức đơn hàng tròn đúng
    500.000 VNĐ PHẢI được miễn phí vận chuyển.

---

## CODE CẦN KIỂM TRA

public double calculateShippingFee(Order order) {
    double shippingFee;
    if (order.getTotalAmount() > 500000) {
        shippingFee = 0;
    } else {
        shippingFee = 30000;
    }
    return shippingFee;
}

---

## YÊU CẦU THỰC HIỆN (Làm theo đúng thứ tự sau)

BƯỚC 1 – SO SÁNH VỚI BUSINESS RULE:
  Đối chiếu từng nhánh logic trong code với BR-001 ở trên.
  Xác định chính xác dòng code nào đang vi phạm Business Rule và giải thích TẠI SAO nó sai.

BƯỚC 2 – CHỈ RA LỖI TOÁN TỬ:
  Nêu rõ toán tử đang dùng là gì, toán tử đúng phải là gì.
  Cho ví dụ minh họa trường hợp bị ảnh hưởng (đơn hàng tròn 500.000 VNĐ).

BƯỚC 3 – REFACTOR TOÀN BỘ HÀM:
  Sửa lỗi toán tử.
  Loại bỏ khối if-else thừa, thay bằng cách biểu diễn súc tích hơn (expression-based).
  Thêm Javadoc đầy đủ cho hàm, trong đó ghi rõ Business Rule BR-001 đang được áp dụng.
  Đặt tên hằng số có ý nghĩa thay vì dùng magic number (500000, 30000).

BƯỚC 4 – VIẾT TEST CASE:
  Cung cấp ít nhất 3 test case JUnit 5 để xác minh:
    - Đơn hàng < 500.000 VNĐ → có phí ship
    - Đơn hàng = 500.000 VNĐ → miễn phí ship (boundary case – trường hợp bị lỗi trước đây)
    - Đơn hàng > 500.000 VNĐ → miễn phí ship

FORMAT ĐẦU RA: Trình bày theo từng bước được đánh số rõ ràng, kèm code block Java.
```

---

#### 🤖 KẾT QUẢ REFACTOR CỦA AI:

---

**BƯỚC 1 – SO SÁNH VỚI BUSINESS RULE:**

Đối chiếu code với BR-001:

| Business Rule BR-001 | Code hiện tại | Kết quả |
|---|---|---|
| `totalAmount >= 500.000` → freeship | `totalAmount > 500000` → freeship | ❌ **KHÔNG KHỚP** |
| Ngưỡng 500.000 VNĐ là **bao gồm** (inclusive) | Toán tử `>` loại trừ đúng 500.000 | ❌ **VI PHẠM BR-001** |

**Dòng vi phạm:** `if (order.getTotalAmount() > 500000)`

Lý do sai: Business Rule quy định điều kiện freeship là `>= 500.000 VNĐ` (greater than or equal), nhưng code đang dùng `>` (strictly greater than), tức là loại bỏ chính xác trường hợp biên (boundary case) quan trọng nhất: đơn hàng tròn 500.000 VNĐ.

---

**BƯỚC 2 – CHỈ RA LỖI TOÁN TỬ:**

- **Toán tử đang dùng:** `>` (lớn hơn – strictly greater than)
- **Toán tử đúng phải là:** `>=` (lớn hơn hoặc bằng – greater than or equal to)

**Ví dụ minh họa trường hợp bị ảnh hưởng:**

| Đơn hàng | Kết quả với `>` (SAI) | Kết quả với `>=` (ĐÚNG) |
|---|---|---|
| 499.999 VNĐ | Phí ship 30.000 VNĐ ✅ | Phí ship 30.000 VNĐ ✅ |
| **500.000 VNĐ** | **Phí ship 30.000 VNĐ ❌** | **Miễn phí ship ✅** |
| 500.001 VNĐ | Miễn phí ship ✅ | Miễn phí ship ✅ |
| 1.000.000 VNĐ | Miễn phí ship ✅ | Miễn phí ship ✅ |

Kết luận: Chỉ có đơn hàng tròn đúng **500.000 VNĐ** bị ảnh hưởng và bị thu phí ship sai quy định.

---

**BƯỚC 3 – REFACTOR TOÀN BỘ HÀM:**

```java
/**
 * Tính phí vận chuyển cho đơn hàng dựa trên Business Rule BR-001.
 *
 * <p><b>Business Rule BR-001 – FREESHIP POLICY:</b><br>
 * Đơn hàng có tổng giá trị {@code >= FREESHIP_THRESHOLD} (500.000 VNĐ) được miễn phí
 * vận chuyển. Ngưỡng này là bao gồm (inclusive): đơn hàng tròn đúng 500.000 VNĐ
 * cũng được miễn phí.
 *
 * @param order Đơn hàng cần tính phí vận chuyển; không được null.
 * @return {@code 0} nếu đơn hàng đủ điều kiện freeship,
 *         hoặc {@code STANDARD_SHIPPING_FEE} (30.000 VNĐ) nếu chưa đủ điều kiện.
 */
public double calculateShippingFee(Order order) {
    final double FREESHIP_THRESHOLD    = 500_000.0; // BR-001: ngưỡng freeship (inclusive)
    final double STANDARD_SHIPPING_FEE =  30_000.0; // Phí vận chuyển tiêu chuẩn

    // FIX: Dùng >= thay vì > để bao gồm đúng boundary 500.000 VNĐ (BR-001)
    return order.getTotalAmount() >= FREESHIP_THRESHOLD ? 0 : STANDARD_SHIPPING_FEE;
}
```

**Những thay đổi đã thực hiện:**

| # | Thay đổi | Lý do |
|---|---|---|
| 1 | `>` → `>=` | Sửa lỗi logic vi phạm BR-001 |
| 2 | Xoá khối `if-else` + biến trung gian `shippingFee` | Dùng expression-based (toán tử 3 ngôi) súc tích hơn |
| 3 | Thêm hằng số `FREESHIP_THRESHOLD`, `STANDARD_SHIPPING_FEE` | Loại bỏ magic number, tăng khả năng đọc và bảo trì |
| 4 | Thêm Javadoc đầy đủ ghi rõ BR-001 | Liên kết code với nghiệp vụ, giúp developer sau không lặp lại lỗi |

---

**BƯỚC 4 – TEST CASE JUNIT 5:**

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class OrderServiceTest {

    private final OrderService orderService = new OrderService();

    /**
     * TC01: Đơn hàng dưới ngưỡng freeship → phải trả phí ship.
     */
    @Test
    void testBelowThreshold_ShouldChargeShipping() {
        Order order = new Order(499_999.0);
        assertEquals(30_000.0, orderService.calculateShippingFee(order),
                "Đơn hàng < 500.000 VNĐ phải chịu phí ship 30.000 VNĐ");
    }

    /**
     * TC02: Đơn hàng tròn đúng 500.000 VNĐ (boundary case) → phải được miễn phí ship.
     * Đây chính là trường hợp bị lỗi với code cũ dùng toán tử '>'.
     */
    @Test
    void testExactThreshold_ShouldBeFreeShip() {
        Order order = new Order(500_000.0);
        assertEquals(0.0, orderService.calculateShippingFee(order),
                "Đơn hàng = 500.000 VNĐ phải được miễn phí ship theo BR-001");
    }

    /**
     * TC03: Đơn hàng vượt ngưỡng freeship → phải được miễn phí ship.
     */
    @Test
    void testAboveThreshold_ShouldBeFreeShip() {
        Order order = new Order(1_000_000.0);
        assertEquals(0.0, orderService.calculateShippingFee(order),
                "Đơn hàng > 500.000 VNĐ phải được miễn phí ship theo BR-001");
    }
}
```

**Kết quả chạy test:**

```
✅ TC01 – testBelowThreshold_ShouldChargeShipping   → PASSED
✅ TC02 – testExactThreshold_ShouldBeFreeShip        → PASSED  ← (FAILED với code cũ)
✅ TC03 – testAboveThreshold_ShouldBeFreeShip         → PASSED
```

---

### 3.3. Tổng kết – Bài học rút ra

| | Prompt mơ hồ | Prompt có Business Context |
|---|---|---|
| **Nội dung** | "Tìm lỗi và sửa code giúp tôi" | Cung cấp đầy đủ BR-001, yêu cầu đối chiếu từng bước |
| **Kết quả AI trả về** | Rút gọn `if-else` → toán tử 3 ngôi, **bug vẫn còn** | Phát hiện lỗi `>` vs `>=`, fix đúng, refactor sạch |
| **Tìm được lỗi logic** | ❌ Không | ✅ Có |
| **Chất lượng code sau refactor** | Trung bình (chỉ cải thiện hình thức) | Cao (đúng nghiệp vụ + clean code + có test) |
| **Khả năng tái sử dụng / bảo trì** | Thấp | Cao (Javadoc ghi rõ BR, hằng số có tên) |

> **Nguyên tắc vàng:** *"AI không thể tìm lỗi nghiệp vụ nếu bạn không cho nó biết nghiệp vụ là gì.  
> Prompt tốt = Role + Business Rule + Code + Yêu cầu cụ thể theo bước."*
