1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống Core Banking cũ

Khi tích hợp dữ liệu từ hệ thống legacy, các lỗi thường gặp không chỉ nằm ở giá trị dữ liệu mà còn ở cấu trúc JSON.

A. Lỗi cấu trúc JSON
Trường hợp	Ví dụ	Hậu quả
JSON không hợp lệ	{id:123}	Jackson ném JsonProcessingException
Thiếu dấu ngoặc	[{"id":"T01"	Parse thất bại toàn bộ
Sai kiểu root	{...} thay vì [...]	Không map được List
B. Lỗi dữ liệu giao dịch
1. ID giao dịch
{
  "id": "",
  "amount": 100
}

Hoặc:

{
  "amount": 100
}

Các trường hợp:

null
rỗng ""
chỉ chứa khoảng trắng

=> Bỏ qua record.

2. Amount không hợp lệ

Ví dụ:

{
  "amount": "abc"
}
{
  "amount": -100
}
{
  "amount": 0
}
{
  "amount": "@@@"
}

Các trường hợp:

Không parse được sang số
Âm
Bằng 0
Null

=> Bỏ qua record.

3. Status không hợp lệ

Yêu cầu:

SUCCESS
FAILED

Các trường hợp lỗi:

{
  "status": "DONE"
}
{
  "status": "OK"
}
{
  "status": ""
}
{
  "status": null
}

=> Bỏ qua record.

4. TransactionDate sai định dạng

Ví dụ hợp lệ:

{
  "transactionDate":"2026-06-24T10:15:30"
}

Các trường hợp lỗi:

{
  "transactionDate":"24/06/2026"
}
{
  "transactionDate":"abc"
}
{
  "transactionDate":"2026-99-99"
}

=> Bỏ qua record.

C. Lỗi hỗn hợp

Ví dụ:

[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2026-06-24T10:00:00"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"DONE",
    "transactionDate":"invalid-date"
  }
]

Yêu cầu:

Dòng 1 được đọc thành công.
Dòng 2 bị bỏ qua.
Ghi log nguyên nhân.
Không làm dừng toàn bộ quá trình import.
2. Prompt tối ưu để yêu cầu AI sinh mã nguồn
ROLE

Bạn là Senior Java Developer, Spring Boot Expert, Clean Code Specialist và Data Integration Architect.

BUSINESS CONTEXT

SecureBank đang thực hiện migration dữ liệu giao dịch từ hệ thống Core Banking cũ.

Dữ liệu đầu vào được truyền vào dưới dạng Raw JSON String và có thể chứa nhiều lỗi dữ liệu do hệ thống cũ sinh ra.

Nhiệm vụ là xây dựng một lớp TransactionParser có khả năng parse, kiểm duyệt và chuẩn hóa dữ liệu trước khi đưa vào hệ thống mới.

OBJECTIVE

Hãy thiết kế và sinh mã nguồn Java 17 hoàn chỉnh cho class TransactionParser.

INPUT

Đầu vào là một chuỗi JSON thô biểu diễn danh sách giao dịch.

Ví dụ:

[
  {
    "id":"TX001",
    "amount":1000.50,
    "status":"SUCCESS",
    "transactionDate":"2026-06-24T10:15:30"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"DONE",
    "transactionDate":"invalid-date"
  }
]
OUTPUT

Trả về:

List<TransactionDTO>

Trong đó:

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

Chỉ các giao dịch hợp lệ mới được đưa vào danh sách kết quả.

TECHNICAL REQUIREMENTS

Sử dụng:

Java 17
Spring Boot 3.x
Jackson ObjectMapper
Lombok
SLF4J Logging

Không sử dụng thư viện JSON khác.

VALIDATION RULES
id
Không được null
Không được rỗng
Không được chỉ chứa khoảng trắng
amount
Phải parse được thành BigDecimal
Phải lớn hơn 0
status

Chỉ chấp nhận:

SUCCESS
FAILED

Các giá trị khác phải bị loại bỏ.

transactionDate
Parse sang LocalDateTime
Định dạng ISO-8601
Nếu parse thất bại phải loại bỏ record
ERROR HANDLING

Yêu cầu hệ thống phải có khả năng xử lý dữ liệu bẩn.

Nếu một record không hợp lệ:

Không throw exception làm dừng chương trình.
Ghi log lỗi bằng SLF4J.
Bỏ qua record đó.
Tiếp tục xử lý các record còn lại.

Nếu toàn bộ JSON bị lỗi cấu trúc:

Log lỗi.
Trả về danh sách rỗng.
CLEAN CODE REQUIREMENTS

Áp dụng:

SOLID
Clean Code
Early Return
Single Responsibility Principle
Không dùng magic string
Tách validation thành các method riêng
Sử dụng Optional khi phù hợp
LOGGING REQUIREMENTS

Sử dụng:

@Slf4j

Log các thông tin sau:

Bắt đầu parse JSON
Tổng số record nhận được
Record bị loại và lý do
Tổng số record hợp lệ
Lỗi parse JSON tổng thể

Sử dụng:

log.info(...)
log.warn(...)
log.error(...)

đúng ngữ cảnh.

DRY-RUN CHAIN OF THOUGHT

Trước khi sinh code, hãy trình bày:

Bước 1:
Phân tích yêu cầu nghiệp vụ.

Bước 2:
Liệt kê tất cả edge cases có thể xảy ra.

Bước 3:
Thiết kế kiến trúc lớp và các phương thức.

Bước 4:
Mô tả thuật toán xử lý dữ liệu theo dạng pseudocode.

Bước 5:
Giải thích chiến lược exception handling.

Sau đó mới sinh mã nguồn hoàn chỉnh.

EXPECTED DELIVERABLES
Phân tích nghiệp vụ.
Danh sách edge cases.
Thiết kế class.
Thuật toán pseudocode.
Mã nguồn TransactionDTO.
Mã nguồn TransactionParser.
Ví dụ dữ liệu đầu vào.
Kết quả đầu ra mong đợi.
Giải thích chi tiết từng phần của code.
1. Phân tích yêu cầu nghiệp vụ
Mục tiêu

Xây dựng một lớp TransactionParser có nhiệm vụ:

Nhận vào một chuỗi JSON thô (Raw JSON String)
Parse dữ liệu thành danh sách giao dịch
Kiểm tra tính hợp lệ của từng record
Chuẩn hóa dữ liệu
Chỉ trả về các giao dịch hợp lệ dưới dạng:
List<TransactionDTO>
Nguyên tắc xử lý
JSON hợp lệ nhưng record lỗi → bỏ record đó
JSON sai cấu trúc → log lỗi và trả về danh sách rỗng
Không được làm dừng chương trình
Hỗ trợ migration dữ liệu bẩn từ hệ thống cũ
2. Edge Cases cần xử lý
JSON Level
JSON null
null
JSON rỗng
""
JSON sai format
[
{
"id":"TX001"
JSON object thay vì array
{
"id":"TX001"
}
ID
null
"id": null
rỗng
"id":""
chỉ khoảng trắng
"id":"   "
Amount
null
"amount": null
string không parse được
"amount":"abc"
số âm
"amount": -100
bằng 0
"amount": 0
khoảng trắng
"amount":" "
Status
null
"status": null
giá trị không hợp lệ
"status":"DONE"
"status":"PENDING"
"status":"OK"
Transaction Date
null
"transactionDate": null
sai định dạng
"transactionDate":"24-06-2026"
chuỗi rác
"transactionDate":"abc"
timestamp không hợp lệ
"transactionDate":"2026-13-40T99:99:99"
3. Thiết kế kiến trúc lớp
DTO
TransactionDTO

Chứa dữ liệu hợp lệ cuối cùng.

RawTransactionRecord

DTO tạm dùng để deserialize JSON.

RawTransactionRecord
TransactionParser
Public API
List<TransactionDTO> parse(String rawJson)
Internal Methods
parseJson()

validateAndConvert()

isValidId()

parseAmount()

isValidStatus()

parseTransactionDate()

Mỗi method chỉ làm một việc (SRP).

4. Thuật toán (Pseudo Code)
parse(json)

log start

try
    parse json -> List<RawTransactionRecord>

    log total records

    result = empty list

    for each record

        validate id
        if invalid
            log warn
            continue

        validate amount
        if invalid
            log warn
            continue

        validate status
        if invalid
            log warn
            continue

        validate date
        if invalid
            log warn
            continue

        create TransactionDTO

        add result

    log total valid records

    return result

catch Exception

    log error

    return empty list
5. Exception Handling Strategy
Trường hợp 1

JSON sai cấu trúc

Ví dụ:

[
{
"id":"TX001"

Khi đó:

ObjectMapper.readValue(...)

ném exception.

Xử lý:

catch (JsonProcessingException e)

Log:

log.error(...)

Trả về:

Collections.emptyList()
Trường hợp 2

Record lỗi dữ liệu

Ví dụ:

{
"id":"",
"amount":"abc"
}

Không throw exception.

Chỉ:

log.warn(...)

và

continue;
6. Mã nguồn TransactionDTO
package com.securebank.migration.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
7. Mã nguồn RawTransactionRecord
package com.securebank.migration.model;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import lombok.Data;

@Data
@JsonIgnoreProperties(ignoreUnknown = true)
public class RawTransactionRecord {

    private String id;

    private Object amount;

    private String status;

    private String transactionDate;
}
8. Mã nguồn TransactionParser
package com.securebank.migration.parser;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.migration.dto.TransactionDTO;
import com.securebank.migration.model.RawTransactionRecord;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.Collections;
import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

@Slf4j
@Component
@RequiredArgsConstructor
public class TransactionParser {

    private static final String STATUS_SUCCESS = "SUCCESS";
    private static final String STATUS_FAILED = "FAILED";

    private final ObjectMapper objectMapper;

    public List<TransactionDTO> parse(String rawJson) {

        log.info("Starting transaction JSON parsing.");

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Input JSON is null or blank.");
            return Collections.emptyList();
        }

        try {

            List<RawTransactionRecord> records = objectMapper.readValue(
                    rawJson,
                    new TypeReference<>() {}
            );

            log.info("Total records received: {}", records.size());

            List<TransactionDTO> result = records.stream()
                    .map(this::validateAndConvert)
                    .flatMap(Optional::stream)
                    .collect(Collectors.toList());

            log.info("Total valid records: {}", result.size());

            return result;

        } catch (Exception ex) {

            log.error(
                    "Failed to parse transaction JSON.",
                    ex
            );

            return Collections.emptyList();
        }
    }

    private Optional<TransactionDTO> validateAndConvert(
            RawTransactionRecord record
    ) {

        if (!isValidId(record.getId())) {

            log.warn(
                    "Record rejected. Invalid id. Record={}",
                    record
            );

            return Optional.empty();
        }

        Optional<BigDecimal> amount =
                parseAmount(record.getAmount());

        if (amount.isEmpty()) {

            log.warn(
                    "Record rejected. Invalid amount. Record={}",
                    record
            );

            return Optional.empty();
        }

        if (!isValidStatus(record.getStatus())) {

            log.warn(
                    "Record rejected. Invalid status. Record={}",
                    record
            );

            return Optional.empty();
        }

        Optional<LocalDateTime> transactionDate =
                parseTransactionDate(record.getTransactionDate());

        if (transactionDate.isEmpty()) {

            log.warn(
                    "Record rejected. Invalid transactionDate. Record={}",
                    record
            );

            return Optional.empty();
        }

        return Optional.of(
                new TransactionDTO(
                        record.getId().trim(),
                        amount.get(),
                        record.getStatus(),
                        transactionDate.get()
                )
        );
    }

    private boolean isValidId(String id) {

        return id != null &&
               !id.isBlank();
    }

    private Optional<BigDecimal> parseAmount(Object amount) {

        if (amount == null) {
            return Optional.empty();
        }

        try {

            BigDecimal value =
                    new BigDecimal(amount.toString().trim());

            if (value.compareTo(BigDecimal.ZERO) <= 0) {
                return Optional.empty();
            }

            return Optional.of(value);

        } catch (NumberFormatException ex) {

            return Optional.empty();
        }
    }

    private boolean isValidStatus(String status) {

        return STATUS_SUCCESS.equals(status)
                || STATUS_FAILED.equals(status);
    }

    private Optional<LocalDateTime> parseTransactionDate(
            String date
    ) {

        if (date == null || date.isBlank()) {
            return Optional.empty();
        }

        try {

            return Optional.of(
                    LocalDateTime.parse(date)
            );

        } catch (DateTimeParseException ex) {

            return Optional.empty();
        }
    }
}
9. Ví dụ dữ liệu đầu vào
[
  {
    "id":"TX001",
    "amount":1000.50,
    "status":"SUCCESS",
    "transactionDate":"2026-06-24T10:15:30"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"DONE",
    "transactionDate":"invalid-date"
  },
  {
    "id":"TX003",
    "amount":"5000",
    "status":"FAILED",
    "transactionDate":"2026-06-24T11:00:00"
  }
]
10. Kết quả đầu ra mong đợi
[
    TransactionDTO(
        "TX001",
        1000.50,
        "SUCCESS",
        2026-06-24T10:15:30
    ),

    TransactionDTO(
        "TX003",
        5000,
        "FAILED",
        2026-06-24T11:00:00
    )
]

Record thứ hai bị loại vì vi phạm đồng thời:

id rỗng
amount không parse được
status không hợp lệ
transactionDate sai định dạng
Điểm nổi bật của thiết kế
Tuân thủ SOLID (đặc biệt là SRP).
Không sử dụng magic string.
Sử dụng Optional cho các bước parse có thể thất bại.
Áp dụng Early Return để giảm nesting.
Không làm gián đoạn luồng migration khi gặp dữ liệu bẩn.
Logging đầy đủ bằng @Slf4j.
Tương thích Java 17 + Spring Boot 3.x + Jackson.
Dễ mở rộng nếu sau này thêm trạng thái như PENDING, REVERSED, CANCELLED.