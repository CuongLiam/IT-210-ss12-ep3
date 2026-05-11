# BÀI 3 – MODULE CẤU HÌNH THÔNG SỐ BỆNH VIỆN (application.properties)

## 1. Mục tiêu

### Kiến thức

* Hiểu cơ chế cấu hình ứng dụng trong Spring Boot thông qua file `application.properties`
* Hiểu vai trò của annotation `@Value`

### Kỹ năng

* Khai báo biến cấu hình trong file properties
* Đọc dữ liệu cấu hình từ file vào Java class
* Sử dụng `@Component` để quản lý Bean

---

# 2. Bối cảnh nghiệp vụ

Ứng dụng quản lý bệnh viện cần lưu trữ các thông tin dùng chung như:

* Tên bệnh viện
* Hotline hỗ trợ
* Địa chỉ IP Database Server

Ban đầu lập trình viên đang hard-code trực tiếp dữ liệu vào Java:

```java id="sb3_1"
String hospitalName = "Bệnh viện Đa khoa Quốc tế";
System.out.println("Chào mừng đến với " + hospitalName);
```

Cách làm này gây khó khăn khi:

* đổi tên bệnh viện
* đổi hotline
* đổi server database

vì phải sửa ở rất nhiều file khác nhau.

---

# 3. Phân tích lợi ích của application.properties

## ❌ Hard-code trong Java

### Nhược điểm

* Khó bảo trì
* Dễ sửa sót
* Không linh hoạt
* Mỗi lần thay đổi phải build lại ứng dụng

---

## ✅ Sử dụng application.properties

### Ưu điểm

| Lợi ích                    | Giải thích                          |
| -------------------------- | ----------------------------------- |
| Dễ bảo trì                 | Chỉ sửa tại 1 nơi                   |
| Tách biệt cấu hình và code | Code sạch hơn                       |
| Linh hoạt môi trường       | Có thể cấu hình riêng dev/test/prod |
| Không cần sửa Java         | Chỉ đổi properties                  |
| Dễ quản lý                 | Toàn bộ config tập trung            |

---

# 4. Cấu hình application.properties

## 📄 File:

```text id="sb3_2"
src/main/resources/application.properties
```

## Nội dung:

```properties id="sb3_3"
hospital.name=Bệnh viện Đa khoa Quốc tế
hospital.hotline=1900-9999
hospital.db.ip=192.168.1.100
```

---

# 5. Tạo lớp Component đọc cấu hình

## 📄 HospitalConfig.java

```java id="sb3_4"
package com.example.demo.component;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component
public class HospitalConfig {

    @Value("${hospital.name}")
    private String hospitalName;

    @Value("${hospital.hotline}")
    private String hotline;

    @Value("${hospital.db.ip}")
    private String dbIp;

    @PostConstruct
    public void init() {

        System.out.println("===== HOSPITAL CONFIG =====");
        System.out.println("Hospital Name: " + hospitalName);
        System.out.println("Hotline: " + hotline);
        System.out.println("Database IP: " + dbIp);
    }
}
```

---

# 6. Giải thích kỹ thuật

## ✅ @Value

```java id="sb3_5"
@Value("${hospital.name}")
```

→ Dùng để đọc giá trị từ:

```properties id="sb3_6"
hospital.name
```

trong file:

```text id="sb3_7"
application.properties
```

---

## ✅ @Component

```java id="sb3_8"
@Component
```

→ Giúp Spring Boot quản lý class dưới dạng Bean.

---

## ✅ @PostConstruct

```java id="sb3_9"
@PostConstruct
```

→ Hàm sẽ tự động chạy sau khi Bean được khởi tạo.

---

# 7. Kết quả khi chạy ứng dụng

Console:

```text id="sb3_10"
===== HOSPITAL CONFIG =====
Hospital Name: Bệnh viện Đa khoa Quốc tế
Hotline: 1900-9999
Database IP: 192.168.1.100
```

---

# 8. Kết luận

* `application.properties` giúp cấu hình ứng dụng linh hoạt hơn
* Annotation `@Value` hỗ trợ đọc dữ liệu cấu hình dễ dàng
* Việc tách cấu hình ra khỏi Java code giúp:

  * dễ bảo trì
  * dễ mở rộng
  * chuyên nghiệp hơn

---
