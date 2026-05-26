
### 1. Tại sao Line Coverage cao (90%) vẫn tiềm ẩn nhiều bug logic?
Line Coverage (Độ phủ dòng lệnh) chỉ đo lường tỷ lệ phần trăm các dòng code được thực thi ít nhất một lần bởi bộ test. Tuy nhiên, một dòng code có thể chứa nhiều mệnh đề logic hoặc nằm trong một cấu trúc điều kiện phức tạp.
- **Thiếu kịch bản:** Line Coverage không đảm bảo rằng tất cả các giá trị đầu vào quan trọng (edge cases) đã được kiểm tra.
- **Chỉ thực thi, không kiểm tra kết quả:** Một dòng lệnh có thể được "chạy qua" nhưng giá trị trả về hoặc trạng thái hệ thống sau đó không được kiểm chứng (assert).
- **Logic rẽ nhánh:** Trong các câu lệnh điều kiện, nếu chỉ kiểm tra nhánh `true` mà bỏ qua nhánh `false` (hoặc ngược lại), dòng lệnh đó vẫn có thể được tính là đã phủ sóng nếu nó nằm ngoài khối điều kiện hoặc trong nhánh được chạy, nhưng logic của nhánh còn lại hoàn toàn bị bỏ trống.

### 2. Phân biệt Line Coverage và Branch Coverage
- **Line Coverage (Độ phủ dòng):** Tập trung vào việc trả lời câu hỏi "Dòng code này có được thực thi không?". Nó tính toán dựa trên số dòng mã nguồn đã chạy trên tổng số dòng mã nguồn có thể thực thi.
- **Branch Coverage (Độ phủ nhánh):** Tập trung vào các điểm quyết định (decision points) trong mã nguồn (if, else, switch, case). Nó yêu cầu mỗi nhánh của mỗi cấu trúc điều khiển phải được thực thi ít nhất một lần. Nếu một câu lệnh `if` không có `else`, Branch Coverage vẫn yêu cầu kiểm tra cả hai trường hợp: biểu thức trong `if` là `true` và là `false`.

### 3. Tại sao Branch Coverage quan trọng hơn trong việc tìm lỗi logic?
Branch Coverage đi sâu vào các "con đường" (paths) mà dữ liệu có thể đi qua. Nó buộc người viết test phải suy nghĩ về tất cả các khả năng có thể xảy ra tại một điểm quyết định. Việc đạt 100% Branch Coverage đảm bảo rằng không có luồng logic nào bị bỏ sót, từ đó phát hiện ra các lỗi như:
- Thiếu xử lý trường hợp phủ định (ngược lại).
- Sai sót trong các toán tử logic phức tạp (AND/OR).
- Các điều kiện biên không được tính đến.

### 4. Ví dụ minh họa

#### Ví dụ 1: Câu lệnh IF thiếu ELSE (Java)
```java
public double calculateDiscount(double price, boolean isMember) {
    double discount = 0;
    if (isMember && price > 100) {
        discount = price * 0.1;
    }
    return price - discount;
}
```
- **Line Coverage cao:** Nếu ta test với `price = 120, isMember = true`, tất cả các dòng đều được thực thi (100% Line Coverage).
- **Branch Coverage thấp:** Ở đây có 2 nhánh: (isMember && price > 100) là `true` và là `false`. Test trên chỉ phủ nhánh `true`. Nếu logic thực tế yêu cầu nếu `price <= 100` vẫn có một mức giảm giá nhỏ nhưng dev quên viết `else`, Branch Coverage sẽ nhắc nhở chúng ta cần test trường hợp `false` để phát hiện thiếu sót này.

#### Ví dụ 2: Logic phức tạp trong một câu lệnh điều kiện (Java)
```java
public String processOrder(Order order) {
    if (order.getStatus().equals("SHIPPED") || order.isUrgent()) {
        updateInventory(order);
    }
    return "Done";
}
```
- **Line Coverage:** Chỉ cần một test case với `order.status = "SHIPPED"` là dòng `updateInventory(order)` đã được chạy, đạt Line Coverage cao cho khối `if`.
- **Branch Coverage:** Yêu cầu phải kiểm tra cả khi `order.status` không phải "SHIPPED" VÀ `order.isUrgent` là `false`. Nếu chúng ta bỏ qua trường hợp này (nhánh `false`), ta có thể không nhận ra rằng khi cả hai điều kiện đều sai, hệ thống sẽ không cập nhật kho, điều này có thể đúng hoặc sai tùy yêu cầu nghiệp vụ nhưng Branch Coverage sẽ ép ta phải xác nhận luồng logic đó.



