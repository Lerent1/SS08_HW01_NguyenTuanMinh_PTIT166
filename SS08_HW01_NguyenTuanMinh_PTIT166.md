# BÀI 1: Tích hợp & Sinh Code - Import giao dịch JSON

---

## 1. Phân tích các trường hợp biên (Edge Cases)

Khi đọc dữ liệu JSON từ hệ thống cũ, có thể gặp các lỗi sau:

### 1.1 Lỗi cấu trúc JSON
- JSON không hợp lệ (thiếu dấu `}`, `]`)
- Sai kiểu (object thay vì array)

### 1.2 Lỗi dữ liệu từng field
- `id`:
    - null, rỗng
- `amount`:
    - là chuỗi ("abc")
    - số âm
    - chứa ký tự đặc biệt
- `status`:
    - không thuộc ["SUCCESS", "FAILED"]
- `transactionDate`:
    - sai format (ví dụ: "2024/99/99")
    - null

### 1.3 Lỗi logic nghiệp vụ
- amount = 0 hoặc < 0
- status không hợp lệ
- thiếu field bắt buộc

### 1.4 Lỗi runtime khi parse
- JsonProcessingException
- DateTimeParseException
- NumberFormatException

### 1.5 Yêu cầu xử lý quan trọng
- Không được crash toàn bộ chương trình
- Phải:
    - Bỏ qua dòng lỗi
    - Ghi log lỗi

---

## 2. Prompt tối ưu

Hãy đóng vai trò là Senior Java Developer.

[Input]
Một chuỗi JSON thô đại diện cho danh sách giao dịch, mỗi phần tử gồm:
- id (String)
- amount (có thể là number hoặc string lỗi)
- status (String)
- transactionDate (String)

JSON có thể chứa dữ liệu lỗi như:
- id rỗng/null
- amount = "abc", số âm
- status không hợp lệ
- date sai format

[Output]
Trả về List<TransactionDTO>, trong đó:
- TransactionDTO là Java record:
  (String id, double amount, String status, LocalDateTime transactionDate)

[Processing & Constraints]
- Sử dụng Jackson ObjectMapper
- Validate:
    - id không null/rỗng
    - amount > 0
    - status ∈ {SUCCESS, FAILED}
    - parse được LocalDateTime
- Nếu dòng lỗi:
    - Bỏ qua
    - Ghi log (không throw exception làm crash)
- Code theo Java 17, clean code

[Dry-run CoT]
Không viết code ngay.
Thực hiện:
1. Viết pseudocode thuật toán parse + validate
2. Mô phỏng với JSON có dòng lỗi (amount = "abc", sai date)
3. Sau đó mới sinh code hoàn chỉnh

---

## 3. Minh chứng phản hồi AI (Dry-run + Code)

### 3.1 Pseudocode

- Parse JSON thành List<Map<String, Object>>
- For mỗi phần tử:
    - Lấy id, amount, status, date
    - Validate:
        - id != null && !empty
        - amount parse được && > 0
        - status hợp lệ
        - parse date thành LocalDateTime
    - Nếu lỗi:
        - log lỗi
        - continue
    - Nếu hợp lệ:
        - add vào list kết quả

---

### 3.2 Dry-run

Input mẫu:
```json
[
  {"id": "T1", "amount": "abc", "status": "SUCCESS", "transactionDate": "2024-01-01T10:00:00"},
  {"id": "T2", "amount": 200, "status": "INVALID", "transactionDate": "2024-01-01T10:00:00"},
  {"id": "T3", "amount": 300, "status": "SUCCESS", "transactionDate": "invalid-date"}
]
```

Xử lý:
- T1 → amount lỗi → skip
- T2 → status sai → skip
- T3 → date lỗi → skip

→ Kết quả: danh sách rỗng

---

### 3.3 Mã nguồn Java

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.core.type.TypeReference;

import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.*;

public class TransactionParser {

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String json) {
        List<TransactionDTO> result = new ArrayList<>();

        try {
            List<Map<String, Object>> rawList =
                    objectMapper.readValue(json, new TypeReference<>() {});

            for (Map<String, Object> item : rawList) {

                try {
                    String id = (String) item.get("id");
                    Object amountObj = item.get("amount");
                    String status = (String) item.get("status");
                    String dateStr = (String) item.get("transactionDate");

                    if (id == null || id.isBlank()) {
                        log("Invalid id");
                        continue;
                    }

                    double amount;
                    try {
                        if (amountObj instanceof Number) {
                            amount = ((Number) amountObj).doubleValue();
                        } else {
                            amount = Double.parseDouble(amountObj.toString());
                        }
                    } catch (Exception e) {
                        log("Invalid amount: " + amountObj);
                        continue;
                    }

                    if (amount <= 0) {
                        log("Amount must > 0");
                        continue;
                    }

                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        log("Invalid status: " + status);
                        continue;
                    }

                    LocalDateTime date;
                    try {
                        date = LocalDateTime.parse(dateStr);
                    } catch (DateTimeParseException e) {
                        log("Invalid date: " + dateStr);
                        continue;
                    }

                    result.add(new TransactionDTO(id, amount, status, date));

                } catch (Exception e) {
                    log("Unexpected error: " + e.getMessage());
                }
            }

        } catch (Exception e) {
            log("Invalid JSON format");
        }

        return result;
    }

    private void log(String message) {
        System.err.println("[ERROR] " + message);
    }
}

record TransactionDTO(String id, double amount, String status, LocalDateTime transactionDate) {}
```