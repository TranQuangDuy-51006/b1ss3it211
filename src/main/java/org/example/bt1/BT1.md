**1. Khái niệm Web Service**

Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và
trao đổi dữ liệu với nhau thông qua mạng Internet hoặc mạng nội bộ.

Các ứng dụng có thể được viết bằng các ngôn ngữ khác nhau như Java, PHP,
Python, C#,... nhưng vẫn có thể trao đổi dữ liệu nhờ Web Service.

**Ví dụ thực tế:**

-   Ứng dụng đặt vé máy bay gọi API của ngân hàng để thanh toán online.

-   Ứng dụng thời tiết lấy dữ liệu nhiệt độ từ server của dịch vụ thời
    tiết.

-   Website bán hàng gọi API của đơn vị vận chuyển để tra cứu trạng thái
    đơn hàng.

**2. Bảng so sánh SOAP và REST**

  ------------------------------------------------------------------------
  **Tiêu chí**            **SOAP**                     **REST**
  ----------------------- ---------------------------- -------------------
  Giao thức truyền tải    Chỉ hoạt động chủ yếu với    Chủ yếu dùng HTTP
                          HTTP, SMTP                   

  Định dạng dữ liệu chính XML                          JSON, XML

  Trạng thái              Có thể stateful hoặc         Stateless
                          stateless                    

  Tính dễ dàng triển khai Phức tạp hơn                 Đơn giản, dễ triển
                                                       khai

  Tốc độ xử lý            Chậm hơn do XML nặng         Nhanh hơn

  Tính bảo mật            Bảo mật cao (WS-Security)    Phụ thuộc HTTPS/JWT

  Độ phổ biến             Ít phổ biến hơn hiện nay     Rất phổ biến
  ------------------------------------------------------------------------

**3. Chuyển JSON sang XML**

**JSON:**

{
    "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
    }
}

**XML tương ứng:**

<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>

**4. Ưu điểm của JSON so với XML**

1.  JSON ngắn gọn hơn XML\
    → Giúp giảm dung lượng dữ liệu khi truyền tải.

2.  Tốc độ xử lý nhanh hơn\
    → JSON dễ parse hơn nên hiệu năng tốt hơn XML.

3.  Dễ đọc và dễ viết\
    → Cú pháp JSON gần giống object trong JavaScript.

4.  Phù hợp với REST API hiện đại\
    → Hầu hết Web Service hiện nay sử dụng JSON.
