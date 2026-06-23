# BÀI LÀM BÀI TẬP VỀ NHÀ: SESSION 6
**Môn học:** Học máy ứng dụng / Công cụ AI hỗ trợ lập trình
**Họ và tên:** Trần Khánh An
**Mã Sinh viên:** PTIT118
**Mã bài tập:** SS06_HW02

---

## ĐÁP ÁN BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP (CHAIN-OF-THOUGHT - COT)

### 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính/kế toán

Trong các hệ thống thương mại điện tử và ERP, thứ tự thực hiện các phép tính chiết khấu và thuế không phải là vấn đề toán học đơn thuần mà là **quy định pháp lý và quy tắc nghiệp vụ**.
* **Tuân thủ pháp luật về Thuế (VAT):** Theo quy định, Thuế Giá trị gia tăng (VAT) phải được tính trên **giá bán cuối cùng** mà người mua phải trả cho hàng hóa/dịch vụ (tức là sau khi đã trừ đi tất cả các khoản chiết khấu thương mại, giảm giá). Nếu tính VAT trước khi giảm giá, doanh nghiệp sẽ nộp khống tiền thuế cho nhà nước, gây thất thoát dòng tiền.
* **Nguyên tắc "Tỷ lệ trên số dư giảm dần":** Việc áp dụng mã giảm giá cố định (Ví dụ: Trừ 50K) trước hay sau mã giảm giá theo phần trăm (Ví dụ: Giảm 5% hạng Gold) sẽ cho ra kết quả hoàn toàn khác nhau. Thông thường, chiết khấu phần trăm hạng thành viên sẽ áp dụng trên số tiền *đã trừ voucher* để bảo vệ biên lợi nhuận của doanh nghiệp, tránh hiện tượng "giảm giá kép chồng chéo" gây lỗ vốn. 
* **Điều kiện logic phụ thuộc:** Phí vận chuyển (Freeship) phụ thuộc vào tổng giá trị đơn hàng cuối cùng (sau giảm giá, trước thuế). Nếu tính sai thứ tự, hệ thống có thể vô tình kích hoạt Freeship cho một đơn hàng không đủ điều kiện, gây thiệt hại chi phí logistics.

---

### 2. Nội dung Prompt thiết kế theo kỹ thuật Chain-of-Thought (CoT)

```text
Hãy đóng vai trò là một Chuyên gia phân tích nghiệp vụ tài chính (Business Analyst) và Lập trình viên Java Senior. Nhiệm vụ của bạn là xây dựng thuật toán tính tổng tiền thanh toán cho hệ thống SpeedyCart.

Quy tắc tính tiền (Luật nghiệp vụ):
1. Tính tổng tiền gốc các mặt hàng trong giỏ.
2. Áp dụng Giảm giá sản phẩm (Product Discount - chỉ áp dụng cho sản phẩm có đánh dấu giảm giá trực tiếp).
3. Áp dụng Mã giảm giá (Coupon Code - giảm 10% nhưng tối đa 100,000 VND. Điều kiện: Tổng đơn sau khi trừ giảm giá sản phẩm phải >= 500,000 VND).
4. Áp dụng Chiết khấu thành viên (Loyalty Discount - Gold: -5%, Platinum: -10%. Tính trên tổng tiền sau khi đã trừ mã Coupon).
5. Cộng Thuế VAT (10% tính trên tổng tiền sau tất cả các khoản chiết khấu trên).
6. Cộng Phí vận chuyển (Shipping Fee - 30,000 VND cho 10km đầu, mỗi km tiếp theo cộng 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau chiết khấu và trước thuế VAT > 1,000,000 VND).

YÊU CẦU THỰC HIỆN (Chain-of-Thought):
Đừng viết code ngay. Hãy phân tích và suy luận từng bước theo thứ tự sau:

Bước 1: Phân tích và xác định thứ tự thực hiện đúng của các quy tắc tính toán trên để đảm bảo logic tài chính. Liệt kê công thức tính chi tiết cho từng bước.
Bước 2: Chạy thử bằng tay (Dry-run) với kịch bản sau:
- Giỏ hàng: 2 sản phẩm A (Giá gốc 400,000 VND/SP, đang giảm trực tiếp 10%), 1 sản phẩm B (Giá gốc 300,000 VND, không giảm).
- Khách hàng nhập mã coupon giảm 50,000 VND cố định (Lưu ý: Áp dụng voucher cố định 50K này thay cho luật Coupon 10% ở trên, yêu cầu đơn tối thiểu 500K vẫn giữ nguyên).
- Hạng thành viên: Gold.
- Khoảng cách giao hàng: 12km.
Tính toán chi tiết từng con số ra văn bản.

Bước 3: Dựa trên luồng logic đã phân tích, sinh ra class Java OrderCalculator chứa phương thức tính toán. Bắt buộc sử dụng kiểu dữ liệu BigDecimal để tính toán tiền tệ và cấu hình RoundingMode.HALF_UP. Viết code rõ ràng, Clean Code, có comments giải thích.
```

---

### 3. Minh chứng chạy thực tế (Log phản hồi của AI)

```text
[AI RESPONSE]
Dưới đây là phần phân tích logic nghiệp vụ tài chính, chạy thử dữ liệu và mã nguồn Java hoàn chỉnh theo yêu cầu.

--- BƯỚC 1: PHÂN TÍCH THỨ TỰ THỰC HIỆN VÀ CÔNG THỨC ---
Thứ tự thực hiện chuẩn để tránh thất thoát tài chính và tính sai thuế VAT:
1. Tính Subtotal 1 (Tiền sau giảm giá sản phẩm): 
   Công thức: SUM(Giá gốc SP_i * Số lượng_i * (1 - % Giảm_giá_SP_i))
2. Tính Subtotal 2 (Tiền sau Coupon): 
   Điều kiện: Nếu Subtotal 1 >= 500,000. 
   Công thức: Subtotal 1 - Giá trị Coupon.
3. Tính Subtotal 3 (Tiền sau Chiết khấu thành viên - Đây là số tiền chịu thuế): 
   Công thức: Subtotal 2 * (1 - % Chiết_khấu_hạng).
4. Tính Thuế VAT: 
   Công thức: Subtotal 3 * 10%.
5. Tính Phí vận chuyển: 
   Điều kiện: Nếu Subtotal 3 > 1,000,000 -> Phí = 0. 
   Ngược lại: Phí = 30,000 + MAX(0, Khoảng_cách - 10) * 5,000.
6. Tính Tổng thanh toán cuối cùng (Grand Total): 
   Công thức: Subtotal 3 + Thuế VAT + Phí vận chuyển.

--- BƯỚC 2: CHẠY THỬ BẰNG TAY (DRY-RUN) KỊCH BẢN THỰC TẾ ---
Dữ liệu đầu vào:
- SP A: 2 cái x 400,000, giảm 10%.
- SP B: 1 cái x 300,000, không giảm.
- Coupon: -50,000 (Min order: 500k).
- Hạng: Gold (-5%).
- Khoảng cách: 12km.

Tính toán:
1. Subtotal 1 (Giảm giá sản phẩm):
   - Thành tiền SP A: 2 * 400,000 * (1 - 0.1) = 720,000 VND
   - Thành tiền SP B: 1 * 300,000 = 300,000 VND
   - Subtotal 1 = 720,000 + 300,000 = 1,020,000 VND.

2. Subtotal 2 (Coupon):
   - Kiểm tra điều kiện: 1,020,000 >= 500,000 (Thỏa mãn).
   - Subtotal 2 = 1,020,000 - 50,000 = 970,000 VND.

3. Subtotal 3 (Thành viên - Hạng Gold 5%):
   - Subtotal 3 = 970,000 * (1 - 0.05) = 970,000 * 0.95 = 921,500 VND.
   (Đây là số tiền cơ sở để tính VAT và xét Freeship).

4. Thuế VAT (10%):
   - VAT = 921,500 * 0.10 = 92,150 VND.

5. Phí vận chuyển:
   - Kiểm tra Freeship: 921,500 không lớn hơn 1,000,000 (Không được Freeship).
   - Khoảng cách 12km. Phí = 30,000 (cho 10km đầu) + 2km * 5,000 = 40,000 VND.

6. Tổng thanh toán (Grand Total):
   - Grand Total = Subtotal 3 + VAT + Shipping
   - Grand Total = 921,500 + 92,150 + 40,000 = 1,053,650 VND.

--- BƯỚC 3: MÃ NGUỒN JAVA ORDER CALCULATOR ---

package com.speedycart.service;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal GOLD_DISCOUNT = new BigDecimal("0.05");
    private static final BigDecimal PLATINUM_DISCOUNT = new BigDecimal("0.10");
    
    private static final BigDecimal MIN_ORDER_FOR_COUPON = new BigDecimal("500000");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD = new BigDecimal("1000000");
    
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_KM_FEE = new BigDecimal("5000");
    private static final BigDecimal BASE_SHIPPING_DISTANCE = new BigDecimal("10");

    /**
     * Tính toán tổng tiền cuối cùng của đơn hàng theo chuẩn tài chính
     */
    public BigDecimal calculateTotal(OrderRequest order) {
        // 1. Tính Subtotal 1 (Đã bao gồm giảm giá sản phẩm)
        BigDecimal subtotal1 = calculateProductBaseTotal(order);

        // 2. Tính Subtotal 2 (Áp dụng Coupon cố định 50k nếu có)
        BigDecimal subtotal2 = subtotal1;
        if (order.getCouponValue() != null && subtotal1.compareTo(MIN_ORDER_FOR_COUPON) >= 0) {
            subtotal2 = subtotal1.subtract(order.getCouponValue());
            // Đảm bảo số tiền sau giảm không bị âm
            subtotal2 = subtotal2.max(BigDecimal.ZERO);
        }

        // 3. Tính Subtotal 3 (Áp dụng Chiết khấu hạng thành viên)
        BigDecimal loyaltyDiscountRate = BigDecimal.ZERO;
        if ("GOLD".equalsIgnoreCase(order.getMemberTier())) {
            loyaltyDiscountRate = GOLD_DISCOUNT;
        } else if ("PLATINUM".equalsIgnoreCase(order.getMemberTier())) {
            loyaltyDiscountRate = PLATINUM_DISCOUNT;
        }
        
        BigDecimal loyaltyDiscountAmount = subtotal2.multiply(loyaltyDiscountRate);
        BigDecimal subtotal3 = subtotal2.subtract(loyaltyDiscountAmount);

        // 4. Tính Thuế VAT 10%
        BigDecimal vatAmount = subtotal3.multiply(VAT_RATE);

        // 5. Tính phí vận chuyển
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (subtotal3.compareTo(FREE_SHIPPING_THRESHOLD) <= 0) {
            BigDecimal distance = order.getDistanceKm();
            shippingFee = BASE_SHIPPING_FEE;
            
            if (distance.compareTo(BASE_SHIPPING_DISTANCE) > 0) {
                BigDecimal extraKm = distance.subtract(BASE_SHIPPING_DISTANCE);
                shippingFee = shippingFee.add(extraKm.multiply(EXTRA_KM_FEE));
            }
        }

        // 6. Tổng hợp Grand Total
        BigDecimal grandTotal = subtotal3.add(vatAmount).add(shippingFee);

        // Làm tròn tài chính 0 số thập phân cho VNĐ
        return grandTotal.setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProductBaseTotal(OrderRequest order) {
        BigDecimal total = BigDecimal.ZERO;
        for (ProductItem item : order.getItems()) {
            BigDecimal itemPrice = item.getBasePrice();
            if (item.getDiscountPercent() != null) {
                BigDecimal discountMultiplier = BigDecimal.ONE.subtract(item.getDiscountPercent());
                itemPrice = itemPrice.multiply(discountMultiplier);
            }
            BigDecimal lineTotal = itemPrice.multiply(new BigDecimal(item.getQuantity()));
            total = total.add(lineTotal);
        }
        return total;
    }
}
```
