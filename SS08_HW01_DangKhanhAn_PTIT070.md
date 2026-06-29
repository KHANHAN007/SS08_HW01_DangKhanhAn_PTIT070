# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống cũ

Khi nhập dữ liệu giao dịch từ hệ thống Core Banking cũ, có thể gặp các lỗi sau:

* Chuỗi JSON bị `null` hoặc rỗng.
* JSON sai định dạng, thiếu dấu ngoặc, thiếu dấu phẩy.
* Trường `id` bị thiếu, null hoặc rỗng.
* Trường `amount` bị âm, bằng 0, null hoặc chứa ký tự không phải số như `"abc"`, `"10@@"`.
* Trường `status` không hợp lệ, ví dụ `"PENDING"`, `"ERROR"`, `"DONE"`.
* Trường `transactionDate` bị thiếu hoặc sai định dạng ngày giờ.
* Một số object giao dịch thiếu trường bắt buộc.
* JSON có nhiều dòng hợp lệ và không hợp lệ trộn lẫn nhau.

Vì yêu cầu là không làm sập toàn bộ tiến trình đọc, parser cần bỏ qua giao dịch lỗi, ghi log cảnh báo, sau đó tiếp tục xử lý các giao dịch còn lại.

---

## 2. Prompt tối ưu gửi AI

```text
Hãy đóng vai trò là Senior Java Developer trong dự án Spring Boot SecureBank.

[Nhiệm vụ]
Hãy viết mã nguồn Java 17 cho class TransactionParser dùng để parse một chuỗi JSON thô từ hệ thống Core Banking cũ thành danh sách TransactionDTO.

[Input]
Đầu vào là một String rawJson đại diện cho danh sách giao dịch.
Mỗi giao dịch gồm các trường:
- id
- amount
- status
- transactionDate

Ví dụ JSON có thể chứa cả dữ liệu hợp lệ và không hợp lệ:
[
  {"id":"TX001","amount":1500.75,"status":"SUCCESS","transactionDate":"2026-06-29T10:15:30"},
  {"id":"","amount":200,"status":"SUCCESS","transactionDate":"2026-06-29T10:20:00"},
  {"id":"TX003","amount":"abc","status":"FAILED","transactionDate":"2026-06-29T10:25:00"},
  {"id":"TX004","amount":-500,"status":"SUCCESS","transactionDate":"2026-06-29T10:30:00"},
  {"id":"TX005","amount":300,"status":"PENDING","transactionDate":"2026-06-29T10:35:00"},
  {"id":"TX006","amount":800,"status":"FAILED","transactionDate":"wrong-date"}
]

[Processing]
1. Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
2. Kiểm tra rawJson không được null hoặc rỗng.
3. Kiểm tra id không được null hoặc rỗng.
4. Kiểm tra amount phải là số hợp lệ và lớn hơn 0.
5. Kiểm tra status chỉ được nhận một trong hai giá trị: SUCCESS hoặc FAILED.
6. Kiểm tra transactionDate phải parse được thành LocalDateTime.
7. Nếu một giao dịch không hợp lệ, hãy bỏ qua giao dịch đó, ghi log cảnh báo, không làm sập toàn bộ tiến trình.
8. Nếu toàn bộ JSON sai định dạng khiến ObjectMapper không đọc được, ném custom exception TransactionParsingException.
9. Không log dữ liệu nhạy cảm quá chi tiết, chỉ log line index hoặc id nếu có.

[Output]
Trả về List<TransactionDTO>.
TransactionDTO là Java record gồm:
- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

[Language / Technical Constraints]
1. Java 17.
2. Spring Boot.
3. Jackson ObjectMapper.
4. Lombok @Slf4j để logging.
5. Không dùng thư viện ngoài không cần thiết.
6. Code phải rõ ràng, dễ bảo trì, phù hợp chuẩn doanh nghiệp.

[Dry-run]
Trước khi viết code, hãy trình bày:
1. Phác thảo thuật toán xử lý từng bước bằng pseudocode.
2. Dry-run ngắn với JSON mẫu ở trên, chỉ ra dòng nào hợp lệ, dòng nào bị bỏ qua và lý do.
3. Sau đó mới sinh mã nguồn Java hoàn chỉnh gồm:
   - TransactionParser
   - TransactionDTO record
   - TransactionParsingException
```

---

## 3. Minh chứng chạy thực tế: Log phản hồi AI

### AI Response

#### 1. Phác thảo thuật toán

```text
Pseudocode:

function parse(rawJson):
    if rawJson is null or blank:
        throw TransactionParsingException

    try:
        read rawJson into List<JsonNode> using ObjectMapper
    catch JsonProcessingException:
        throw TransactionParsingException

    create empty result list

    for each node in json array:
        read id
        read amount
        read status
        read transactionDate

        if id is null or blank:
            log warning and skip

        if amount is missing or cannot be converted to BigDecimal:
            log warning and skip

        if amount <= 0:
            log warning and skip

        if status is not SUCCESS or FAILED:
            log warning and skip

        if transactionDate cannot be parsed to LocalDateTime:
            log warning and skip

        create TransactionDTO
        add to result list

    return result list
```

#### 2. Dry-run với JSON mẫu

```text
Dòng 1:
id = TX001, amount = 1500.75, status = SUCCESS, transactionDate hợp lệ
=> Thêm vào danh sách kết quả.

Dòng 2:
id rỗng
=> Bỏ qua, ghi log warning.

Dòng 3:
amount = "abc", không parse được thành BigDecimal
=> Bỏ qua, ghi log warning.

Dòng 4:
amount = -500, không lớn hơn 0
=> Bỏ qua, ghi log warning.

Dòng 5:
status = PENDING, không thuộc SUCCESS hoặc FAILED
=> Bỏ qua, ghi log warning.

Dòng 6:
transactionDate = wrong-date, sai định dạng LocalDateTime
=> Bỏ qua, ghi log warning.

Kết quả cuối cùng:
Danh sách trả về chỉ có 1 giao dịch hợp lệ: TX001.
```

---

## 4. Mã nguồn Java hoàn chỉnh

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

@Slf4j
public class TransactionParser {

    private static final Set<String> VALID_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        if (objectMapper == null) {
            throw new IllegalArgumentException("ObjectMapper must not be null");
        }
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            throw new TransactionParsingException("Raw JSON must not be null or blank");
        }

        JsonNode rootNode = readRootNode(rawJson);

        if (!rootNode.isArray()) {
            throw new TransactionParsingException("Raw JSON must be an array of transactions");
        }

        List<TransactionDTO> transactions = new ArrayList<>();

        for (int index = 0; index < rootNode.size(); index++) {
            JsonNode transactionNode = rootNode.get(index);

            try {
                parseSingleTransaction(transactionNode, index)
                        .ifPresent(transactions::add);
            } catch (Exception e) {
                log.warn("Skipping transaction at index {} because of unexpected parsing error", index);
            }
        }

        log.info("Parsed {} valid transaction(s) from raw JSON", transactions.size());
        return transactions;
    }

    private JsonNode readRootNode(String rawJson) {
        try {
            return objectMapper.readTree(rawJson);
        } catch (JsonProcessingException e) {
            log.error("Failed to parse raw JSON because JSON format is invalid");
            throw new TransactionParsingException("Invalid JSON format", e);
        }
    }

    private java.util.Optional<TransactionDTO> parseSingleTransaction(JsonNode node, int index) {
        String id = readText(node, "id");

        if (id == null || id.isBlank()) {
            log.warn("Skipping transaction at index {} because id is missing or blank", index);
            return java.util.Optional.empty();
        }

        BigDecimal amount = readAmount(node, index, id);
        if (amount == null) {
            return java.util.Optional.empty();
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Skipping transaction id {} at index {} because amount must be greater than 0", id, index);
            return java.util.Optional.empty();
        }

        String status = readText(node, "status");
        if (!VALID_STATUSES.contains(status)) {
            log.warn("Skipping transaction id {} at index {} because status is invalid", id, index);
            return java.util.Optional.empty();
        }

        LocalDateTime localDateTime = readTransactionDate(node, index, id);
        if (localDateTime == null) {
            return java.util.Optional.empty();
        }

        return java.util.Optional.of(new TransactionDTO(id, amount, status, localDateTime));
    }

    private String readText(JsonNode node, String fieldName) {
        JsonNode fieldNode = node.get(fieldName);
        if (fieldNode == null || fieldNode.isNull()) {
            return null;
        }
        return fieldNode.asText().trim();
    }

    private BigDecimal readAmount(JsonNode node, int index, String id) {
        JsonNode amountNode = node.get("amount");

        if (amountNode == null || amountNode.isNull()) {
            log.warn("Skipping transaction id {} at index {} because amount is missing", id, index);
            return null;
        }

        try {
            return new BigDecimal(amountNode.asText().trim());
        } catch (NumberFormatException e) {
            log.warn("Skipping transaction id {} at index {} because amount is not a valid number", id, index);
            return null;
        }
    }

    private LocalDateTime readTransactionDate(JsonNode node, int index, String id) {
        String transactionDateText = readText(node, "transactionDate");

        if (transactionDateText == null || transactionDateText.isBlank()) {
            log.warn("Skipping transaction id {} at index {} because transactionDate is missing", id, index);
            return null;
        }

        try {
            return LocalDateTime.parse(transactionDateText);
        } catch (DateTimeParseException e) {
            log.warn("Skipping transaction id {} at index {} because transactionDate has invalid format", id, index);
            return null;
        }
    }
}
```

---

## 5. TransactionDTO record

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

## 6. TransactionParsingException

```java
public class TransactionParsingException extends RuntimeException {

    public TransactionParsingException(String message) {
        super(message);
    }

    public TransactionParsingException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 7. Kết luận

Prompt trên đầy đủ 4 cấu phần kỹ thuật:

* **Input:** mô tả rõ cấu trúc JSON và ví dụ dữ liệu lỗi.
* **Processing:** nêu rõ cách parse, validate, skip lỗi và log.
* **Output:** quy định rõ `List<TransactionDTO>`.
* **Language:** Java 17, Spring Boot, Jackson ObjectMapper, Lombok `@Slf4j`.

Ngoài ra, prompt còn yêu cầu AI dry-run trước khi sinh code, giúp kiểm tra logic xử lý dữ liệu lỗi trước khi tạo mã nguồn.
