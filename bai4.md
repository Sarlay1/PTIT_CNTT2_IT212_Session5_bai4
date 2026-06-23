# BÀI 4: PHÂN TÍCH & LỰA CHỌN (PROMPT HỌC KIẾN THỨC KỸ THUẬT NÂNG CAO)

## Đáp án lựa chọn

**Phương án B**

---

# Phân tích tại sao phương án B là tối ưu nhất

Phương án B đáp ứng đầy đủ các nguyên tắc học kiến thức kỹ thuật nâng cao:

* Level-based Explanation (Giải thích nhiều cấp độ)
* Comparative Analysis (So sánh khái niệm)
* Practical Examples (Ví dụ thực tiễn)

Đây là những yếu tố rất quan trọng khi học một chủ đề trừu tượng như Spring AOP.

---

## 1. Level-based Explanation (Giải thích theo nhiều cấp độ)

Prompt B yêu cầu:

### Cấp độ 1

Giải thích cho người mới bằng phép ẩn dụ.

Ví dụ:

* Trạm kiểm soát giao thông
* Bộ lọc camera
* Camera an ninh

Điều này giúp người học hình dung được:

```text
AOP là cơ chế chèn thêm hành vi
mà không cần sửa code gốc.
```

---

### Cấp độ 2

Giải thích bằng thuật ngữ chuyên sâu:

* Aspect
* JoinPoint
* Pointcut
* Advice

Điều này giúp người học chuyển từ:

```text
Hiểu trực quan
      ↓
Hiểu kỹ thuật
```

Đây là phương pháp giảng dạy rất hiệu quả.

---

## 2. Comparative Analysis (So sánh khái niệm)

Prompt B yêu cầu:

```text
So sánh AOP và OOP
```

Điều này rất quan trọng.

Nhiều người mới học thường nhầm rằng:

```text
AOP thay thế OOP
```

Thực tế:

```text
AOP bổ sung cho OOP
```

Ví dụ:

| OOP               | AOP                                |
| ----------------- | ---------------------------------- |
| Quản lý nghiệp vụ | Quản lý các mối quan tâm cắt ngang |
| UserService       | Logging                            |
| ProductService    | Security                           |
| OrderService      | Monitoring                         |

Nhờ đó người học hiểu được:

```text
Khi nào dùng OOP
Khi nào dùng AOP
```

---

## 3. Practical Example (Ví dụ thực tế)

Prompt B yêu cầu:

```text
Ví dụ Spring Boot thực tế
```

với:

```java
@Aspect
@Before
@After
```

Điều này giúp:

* Hiểu lý thuyết.
* Thấy ứng dụng thực tế.
* Có thể áp dụng ngay vào dự án.

---

## 4. Đáp ứng cấu trúc Prompt hoàn chỉnh

| Thành phần | Có trong B |
| ---------- | ---------- |
| Role       | ✅          |
| Goal       | ✅          |
| Context    | ✅          |
| Constraint | ✅          |
| Format     | ✅          |

Prompt B cung cấp đầy đủ thông tin nhất cho AI.

---

# Tại sao loại phương án A?

## Nội dung

```text
Giải thích Spring AOP là gì và viết cho tôi một ví dụ ghi log bằng Spring AOP.
```

### Nhược điểm

* Không có vai trò chuyên gia.
* Không yêu cầu giải thích theo nhiều cấp độ.
* Không có phần so sánh AOP và OOP.
* Không có cấu trúc học tập rõ ràng.

AI thường sẽ trả lời:

```text
Định nghĩa
↓
Ví dụ code
```

Người học dễ:

* Thuộc cú pháp.
* Không hiểu bản chất.

---

# Tại sao loại phương án C?

## Nội dung

```text
Hãy viết một class Aspect trong Spring Boot để ghi log khi chạy ứng dụng.
```

### Nhược điểm

Tập trung quá sớm vào:

```text
Code
```

thay vì:

```text
Hiểu khái niệm
```

Người học có thể:

* Copy code chạy được.
* Không biết Aspect là gì.
* Không hiểu Pointcut hoạt động ra sao.
* Không biết khi nào nên dùng AOP.

Đây là kiểu học:

```text
Code trước
Hiểu sau
```

không phù hợp với kiến thức nâng cao.

---

# Mã nguồn Java ví dụ Aspect ghi log

## LoggingAspect.java

```java
package com.example.demo.aop;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Slf4j
public class LoggingAspect {

    /**
     * Chạy trước mọi phương thức
     * bên trong package service
     */
    @Before("execution(* com.example.demo.service.*.*(..))")
    public void beforeMethod(JoinPoint joinPoint) {

        String methodName =
                joinPoint.getSignature().getName();

        log.info(
                "Bắt đầu thực thi phương thức: {}",
                methodName
        );
    }

    /**
     * Chạy sau khi phương thức hoàn thành
     */
    @After("execution(* com.example.demo.service.*.*(..))")
    public void afterMethod(JoinPoint joinPoint) {

        String methodName =
                joinPoint.getSignature().getName();

        log.info(
                "Kết thúc phương thức: {}",
                methodName
        );
    }
}
```

---

## Ví dụ Service

```java
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    public void createUser() {

        System.out.println("Creating user...");
    }
}
```

---

## Kết quả log

```text
Bắt đầu thực thi phương thức: createUser

Creating user...

Kết thúc phương thức: createUser
```

---

# Giải thích các thành phần AOP

| Thành phần | Ý nghĩa                     |
| ---------- | --------------------------- |
| Aspect     | Module chứa logic cắt ngang |
| JoinPoint  | Điểm thực thi phương thức   |
| Pointcut   | Quy tắc chọn JoinPoint      |
| Advice     | Hành động chạy trước/sau    |
| @Before    | Chạy trước method           |
| @After     | Chạy sau method             |

---

