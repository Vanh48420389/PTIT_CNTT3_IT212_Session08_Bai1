## **Phân tích các trường hợp biên (Edge Cases) từ hệ thống cũ**

Khi tích hợp dữ liệu dạng chuỗi JSON thô từ một hệ thống Legacy Core Banking, việc phân tích dữ liệu không chỉ dừng ở đúng định dạng mà còn phải lường trước các dị thường về kiểu dữ liệu và logic nghiệp vụ. Dưới đây là các trường hợp biên cần xử lý:

1. **Lỗi cấu trúc của từng phần tử (Element-level Parsing Error):** Hệ thống cũ có thể trả về một mảng JSON `[...]`, nhưng một số phần tử bên trong bị sai kiểu dữ liệu nghiêm trọng (ví dụ: `amount` là chuỗi `"abc"` thay vì số). Nếu dùng cơ chế mapping trực tiếp của Jackson sang DTO (`readValue(json, List.class)`), một phần tử lỗi sẽ ném ra `JsonMappingException` và làm sập toàn bộ quá trình đọc của cả danh sách.  
2. **Trường `id` (Mã giao dịch):**  
   * Bị thiếu key `id` trong chuỗi JSON.  
   * Key `id` tồn tại nhưng giá trị là `null`, chuỗi rỗng `""`, hoặc chỉ chứa khoảng trắng `" "`.  
3. **Trường `amount` (Số tiền):**  
   * Số tiền âm (ví dụ: `-50000`) hoặc bằng `0`.  
   * Chứa ký tự không thể ép kiểu sang số (ví dụ: `100,000` thay vì `100000`, hoặc `"mười ngàn"`).  
   * Giá trị `null` hoặc bị khuyết.  
4. **Trường `status` (Trạng thái):**  
   * Khác biệt về chữ hoa/chữ thường (ví dụ: `"success"`, `"Failed"`).  
   * Chứa các trạng thái rác ngoài vùng cho phép (ví dụ: `"PENDING"`, `"TIMEOUT"`, `"UNKNOWN"`).  
5. **Trường `transactionDate` (Thời gian):**  
   * Sai định dạng chuẩn ISO-8601 (ví dụ: `2023/12/31` thay vì `2023-12-31T10:15:30`).  
   * Giá trị thời gian phi logic (ví dụ: ngày giao dịch trong tương lai hoặc quá cũ).

**Bước 1: Luồng suy luận (Chain of Thought)**

Để xử lý chuỗi JSON đầu vào an toàn và linh hoạt, tôi sẽ sử dụng `ObjectMapper.readTree()` của Jackson để chuyển đổi dữ liệu thành dạng cấu trúc cây (`JsonNode`) thay vì bind trực tiếp vào Object. Trình phân tích cú pháp sẽ lặp qua từng node phần tử và áp dụng các bước xác thực tuần tự: kiểm tra sự tồn tại của `id`, parse và so sánh giá trị của `amount`, chuẩn hóa chuỗi `status`, và parse `transactionDate` theo chuẩn ISO-8601. Mọi thao tác parse dữ liệu có rủi ro sinh lỗi (như định dạng số hoặc ngày tháng) đều được bọc trong các khối `try-catch` cục bộ; nếu xảy ra lỗi, hệ thống sẽ sử dụng SLF4J để ghi log cảnh báo với lý do cụ thể và tiếp tục xử lý phần tử tiếp theo mà không làm gián đoạn toàn bộ luồng.

**Bước 2: Cung cấp mã nguồn**

Dưới đây là mã nguồn của Java 17 Record `TransactionDTO` và class `TransactionParser`.

Java  
import com.fasterxml.jackson.databind.JsonNode;  
import com.fasterxml.jackson.databind.ObjectMapper;  
import org.slf4j.Logger;  
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;  
import java.time.LocalDateTime;  
import java.time.format.DateTimeFormatter;  
import java.time.format.DateTimeParseException;  
import java.util.ArrayList;  
import java.util.List;

// Java 17 Record cho TransactionDTO  
public record TransactionDTO(  
        String id,  
        BigDecimal amount,  
        String status,  
        LocalDateTime transactionDate  
) {}

// Class xử lý parse dữ liệu  
public class TransactionParser {

    private static final Logger logger \= LoggerFactory.getLogger(TransactionParser.class);  
    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {  
        this.objectMapper \= objectMapper;  
    }

    public List\<TransactionDTO\> parseTransactions(String rawJson) {  
        List\<TransactionDTO\> validTransactions \= new ArrayList\<\>();

        if (rawJson \== null || rawJson.isBlank()) {  
            logger.warn("Chuỗi JSON đầu vào rỗng hoặc null.");  
            return validTransactions;  
        }

        try {  
            JsonNode rootNode \= objectMapper.readTree(rawJson);

            if (\!rootNode.isArray()) {  
                logger.error("Dữ liệu JSON không phải là một mảng (Array). Bỏ qua xử lý.");  
                return validTransactions;  
            }

            for (int i \= 0; i \< rootNode.size(); i++) {  
                JsonNode node \= rootNode.get(i);  
                TransactionDTO parsedDto \= processSingleTransaction(node, i);  
                if (parsedDto \!= null) {  
                    validTransactions.add(parsedDto);  
                }  
            }

        } catch (Exception e) {  
            // Lỗi ở mức cấu trúc JSON, không thể parse thành JsonNode  
            logger.error("Lỗi nghiêm trọng khi đọc cấu trúc JSON thô: {}", e.getMessage(), e);  
        }

        return validTransactions;  
    }

    private TransactionDTO processSingleTransaction(JsonNode node, int index) {  
        // 1\. Kiểm tra ID  
        JsonNode idNode \= node.path("id");  
        if (idNode.isMissingNode() || idNode.isNull() || idNode.asText().isBlank()) {  
            logger.warn("Dòng {}: Bỏ qua giao dịch vì 'id' bị thiếu hoặc rỗng.", index);  
            return null;  
        }  
        String id \= idNode.asText().trim();

        // 2\. Kiểm tra và parse Amount  
        JsonNode amountNode \= node.path("amount");  
        if (amountNode.isMissingNode() || amountNode.isNull()) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'amount' bị thiếu hoặc null.", id);  
            return null;  
        }  
          
        BigDecimal amount;  
        try {  
            amount \= new BigDecimal(amountNode.asText().trim());  
            if (amount.compareTo(BigDecimal.ZERO) \<= 0\) {  
                logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'amount' nhỏ hơn hoặc bằng 0 ({}).", id, amount);  
                return null;  
            }  
        } catch (NumberFormatException e) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'amount' không đúng định dạng số ({}).", id, amountNode.asText());  
            return null;  
        }

        // 3\. Kiểm tra và chuẩn hóa Status  
        JsonNode statusNode \= node.path("status");  
        if (statusNode.isMissingNode() || statusNode.isNull() || statusNode.asText().isBlank()) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'status' bị thiếu hoặc rỗng.", id);  
            return null;  
        }  
          
        String status \= statusNode.asText().trim().toUpperCase();  
        if (\!status.equals("SUCCESS") && \!status.equals("FAILED")) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'status' không hợp lệ ({}). Chỉ chấp nhận SUCCESS/FAILED.", id, status);  
            return null;  
        }

        // 4\. Kiểm tra và parse TransactionDate  
        JsonNode dateNode \= node.path("transactionDate");  
        if (dateNode.isMissingNode() || dateNode.isNull() || dateNode.asText().isBlank()) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'transactionDate' bị thiếu hoặc rỗng.", id);  
            return null;  
        }

        LocalDateTime transactionDate;  
        try {  
            // ObjectMapper theo chuẩn mặc định cấu hình ISO-8601  
            transactionDate \= LocalDateTime.parse(dateNode.asText().trim(), DateTimeFormatter.ISO\_DATE\_TIME);  
        } catch (DateTimeParseException e) {  
            logger.warn("Giao dịch \[{}\]: Bỏ qua vì 'transactionDate' sai định dạng ISO-8601 ({}).", id, dateNode.asText());  
            return null;  
        }

        // Khởi tạo và trả về đối tượng hợp lệ  
        return new TransactionDTO(id, amount, status, transactionDate);  
    }  
}  
