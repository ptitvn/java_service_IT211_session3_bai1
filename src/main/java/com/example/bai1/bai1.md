Câu 1:  Trình bày khái niệm Web Service. Cho ví dụ thực tế.
Web Service là một dịch vụ phần mềm cho phép các ứng dụng khác nhau giao tiếp
và trao đổi dữ liệu qua mạng bằng các giao thức chuẩn như HTTP, XML, JSON.  
Ví dụ thực tế: Ứng dụng thời tiết trên điện thoại gọi đến Web Service của
OpenWeatherMap để lấy dữ liệu nhiệt độ, độ ẩm, dự báo mưa… thông qua API RESTful.

Câu 2: Hoàn thành bảng so sánh sau giữa SOAP và REST (ít nhất 4 tiêu chí):
Tiêu chí
Giao thức truyền tải
SOAP
Hỗ trợ nhiều giao thức (HTTP,
SMTP, TCP)
REST
Chủ yếu dùng HTTP
Định dạng dữ liệu chính
XML
JSON, XML, Text
Trạng thái
(stateful/stateless)
Thường stateful (giữ trạng thái
phiên làm việc)
Stateless (mỗi request
độc lập)
Tính dễ dàng triển khai
Phức tạp, cần WSDL để mô tả
dịch vụ
Đơn giản, dễ triển khai,
phổ biến hơn

Câu 3: Cho đoạn dữ liệu sau đang được viết dưới dạng JSON, hãy chuyển đổi sang XML
tương ứng:
{
}
"sinhvien": {
"maso": "SV001",
"hoten": "Nguyễn Văn A",
"diem": [8.5, 7.0, 9.0]
}
XML tương ứng:
xml
<sinhvien>
<maso>SV001</maso>
<hoten>Nguyễn Văn A</hoten>
<diem>8.5</diem>
<diem>7.0</diem>
<diem>9.0</diem>
</sinhvien>

Câu 4:  Nêu ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service  
• Dễ đọc, dễ viết, cú pháp ngắn gọn hơn XML.
• Truyền tải nhanh hơn do kích thước nhỏ.
• Tương thích tốt với JavaScript và các ngôn ngữ lập trình hiện đại.
• Dễ parse (chuyển đổi) sang đối tượng trong code. 