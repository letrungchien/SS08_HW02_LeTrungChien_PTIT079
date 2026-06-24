# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

# 1. Prompt gỡ lỗi do thiết kế

```text
Hãy đóng vai trò là một Java Debugger chuyên nghiệp và chuyên gia phân tích Stack Trace.

[Bối cảnh]

Tôi đang phát triển hệ thống SecureBank và gặp lỗi khi lưu giao dịch vào cơ sở dữ liệu quan hệ.

[Mã nguồn]

import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount) throws Exception {

        // Không kiểm tra sự tồn tại của userId

        String sql =
            "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps =
                connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}

[Stack Trace]

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:

Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)"

SQL statement:

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)

[Yêu cầu]

1. Giải thích ý nghĩa Stack Trace.
2. Xác định nguyên nhân gốc rễ (Root Cause).
3. Chỉ rõ dòng mã gây lỗi.
4. Giải thích Foreign Key Constraint Violation.
5. Kiểm tra userId có tồn tại trong bảng USERS hay không trước khi INSERT.
6. Nếu userId không tồn tại, ném UserNotFoundException.
7. Không để cơ sở dữ liệu ném lỗi làm sập hệ thống.
8. Sử dụng try-with-resources.
9. Sinh mã Java hoàn chỉnh sau khi sửa.
10. Giải thích vì sao giải pháp mới an toàn hơn.
```

---

# 2. Minh chứng phản hồi của AI

## Phân tích Stack Trace

```text
Exception:
JdbcSQLIntegrityConstraintViolationException

Nguyên nhân:
Bảng TRANSACTIONS có khóa ngoại USER_ID
tham chiếu tới bảng USERS(ID).

Giá trị USER_ID = 99 không tồn tại trong bảng USERS.

Do đó cơ sở dữ liệu từ chối câu lệnh INSERT.

Vị trí lỗi:

TransactionRepository.java:13

Dòng gây lỗi:

ps.executeUpdate();
```

---

## Root Cause

```text
Phương thức saveTransaction()
không kiểm tra sự tồn tại của userId.

Khi thực hiện INSERT với userId không tồn tại,
ràng buộc khóa ngoại (Foreign Key Constraint)
bị vi phạm.

Hệ quản trị cơ sở dữ liệu ném ngoại lệ:

JdbcSQLIntegrityConstraintViolationException

Trong môi trường Spring, lỗi này thường được
bao bọc thành DataIntegrityViolationException.
```

---

## Giải thích Foreign Key Constraint

```text
USER_ID trong bảng TRANSACTIONS
phải tồn tại trong bảng USERS.

Ví dụ:

USERS:
ID
1
2
3

Nếu INSERT:

USER_ID = 99

thì cơ sở dữ liệu từ chối vì 99 không tồn tại.
```

---

# 3. UserNotFoundException

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

---

# 4. TransactionRepository sau khi tối ưu

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws SQLException,
                   UserNotFoundException {

        if (transactionId == null ||
                transactionId.isBlank()) {

            throw new IllegalArgumentException(
                    "Transaction ID cannot be empty");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than 0");
        }

        if (!userExists(userId)) {
            throw new UserNotFoundException(
                    "User not found: " + userId);
        }

        String sql =
                "INSERT INTO transactions " +
                "(id, user_id, amount) " +
                "VALUES (?, ?, ?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId)
            throws SQLException {

        String sql =
                "SELECT COUNT(*) " +
                "FROM users " +
                "WHERE id = ?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs =
                         ps.executeQuery()) {

                if (rs.next()) {
                    return rs.getInt(1) > 0;
                }
            }
        }

        return false;
    }
}
```

---

# 5. Luồng xử lý mới

```text
1. Nhận transactionId, userId và amount.

2. Kiểm tra transactionId.

3. Kiểm tra amount.

4. Kiểm tra userId trong bảng USERS.

5. Nếu userId tồn tại:
      INSERT giao dịch.

6. Nếu không tồn tại:
      throw UserNotFoundException.

7. Hệ thống xử lý lỗi nghiệp vụ thay vì lỗi CSDL.
```

---

# 6. Vì sao giải pháp mới an toàn hơn?

| Tiêu chí                 | Trước | Sau   |
| ------------------------ | ----- | ----- |
| Kiểm tra userId          | Không | Có    |
| Kiểm tra dữ liệu đầu vào | Không | Có    |
| Ngoại lệ nghiệp vụ       | Không | Có    |
| Lỗi khóa ngoại           | Có    | Không |
| Quản lý tài nguyên       | Kém   | Tốt   |
| Debug                    | Khó   | Dễ    |
| Bảo trì                  | Khó   | Dễ    |

---

