
#Kĩ thuật review Walkthrough
Hai phương pháp kiểm thử  chủ yếu là Code Inspections và Walkthroughs.
Hai phương pháp này bao gồm một nhóm người đọc và kiểm tra theo mã lệnh của chương trình. Mục tiêu của chúng là để tìm ra lỗi mà không gỡ lỗi. 

##1. Walkthrough là gì?
   Walkthrough là 1 sự cải tiến của phương pháp kiểm tra mà lập trình viên đọc chương trình của họ trước khi kiểm thử nó. Walkthroughs hiệu quả  là bởi vì những người khác sẽ kiểm thử chương trình tốt hơn chính tác giả của chương trình đó. Walkthroughs và kiểm thử bằng máy tính bổ sung cho nhau. Hiệu quả tìm lỗi sẽ kém đi nếu thiếu đi 1 trong 2 phương pháp. Và đối với việc sửa đổi chương trình cũng nên sử dụng các phương pháp kiểm thử này cũng như các kỹ thuật kiểm thử hồi quy. 
 Walkthrough(tổng duyệt) là một thuật ngữ mô tả sự xem xét kỹ lưỡng của một quá trình ở mức trừu tượng trong đó nhà thiết kế hay lập trình viên lãnh đạo các thành viên trong nhóm và những người có quan tâm khác thông qua một sản phẩm phần mềm, và những người tham gia đặt câu hỏi, và ghi chú những lỗi có thể có, sự vi phạm các chuẩn phát triển và các vấn đề khác. Walkthrough code là 1 tập các thủ tục và các công nghệ dò lỗi cho việc đọc nhóm mã lệnh. Trong một Walkthrough, nhóm các nhà phát triển – với 3 hoặc 4 thành viên là tốt nhất – thực hiện xét duyệt lại. Chỉ 1 trong các thành viên là tác giả của chương trình. 
##2. Ưu điểm
Một ưu điểm  của walkthroughs, hiệu quả trong chi phí gỡ lỗi, là 1 thực tế mà khi một lỗi được tìm thấy, nó thường được định vị chính xác trong mã lệnh. Thêm vào đó, phương pháp này thường tìm ra 1 tập các lỗi, cho phép sau đó các lỗi đó được sửa tất cả với nhau. Mặt khác, kiểm thử dựa trên máy tính,chỉ tìm ra triệu chứng của lỗi (chương trình không kết thúc hoặc đưa ra kết quả vô nghĩa), và các lỗi thường được tìm ra và sửa lần lượt từng lỗi một. 
##3. Đặc điểm 
Cụ thể Walkthroughts có những đặc điểm sau :
+	Được dẫn dắt bởi tác giả của mã nguồn.
+	Tác giả hướng dẫn người tham gia thông qua các tài liệu theo quy trình  để đạt được một sự hiểu biết chung về vấn đề đang thảo luận và để thu thập thông tin phản hồi.
+	Hữu ích cho người  nếu họ không phải là từ các ngành phần mềm, những người không được sử dụng hoặc không thể dễ dàng hiểu được quá trình phát triển phần mềm, những người bên ngoài dự án, mới bắt đầu tham gia 