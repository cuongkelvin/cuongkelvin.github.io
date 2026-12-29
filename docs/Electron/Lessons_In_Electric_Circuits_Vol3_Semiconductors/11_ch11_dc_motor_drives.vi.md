# Chương 11: BỘ TRUYỀN ĐỘNG ĐỘNG CƠ DC (DC MOTOR DRIVES)

**\*\*\* CHƯA HOÀN THÀNH (INCOMPLETE) \*\*\***

## 11.1 Điều chế độ rộng xung (Pulse Width Modulation)

Điều chế độ rộng xung (Pulse Width Modulation, PWM) dùng tín hiệu số để điều khiển các ứng dụng power, đồng thời khá dễ chuyển ngược về analog với lượng phần cứng tối thiểu.

Các hệ thống analog, như nguồn cấp tuyến tính, có xu hướng sinh nhiều nhiệt vì về cơ bản chúng là các điện trở thay đổi mang nhiều dòng điện. Các hệ thống số nhìn chung không sinh nhiều nhiệt như vậy. Gần như toàn bộ nhiệt do một linh kiện chuyển mạch sinh ra là trong lúc chuyển trạng thái (vốn diễn ra nhanh), khi linh kiện không bật cũng không tắt, mà ở giữa. Điều này là vì power tuân theo công thức sau:

P = E I, hay Watt = Điện áp X Dòng điện

Nếu điện áp hoặc dòng điện gần bằng không thì power sẽ gần bằng không. PWM tận dụng triệt để điều này.

PWM có thể có nhiều đặc điểm của một hệ điều khiển analog, ở chỗ tín hiệu số có thể chạy tự do (free wheeling). PWM không phải thu thập dữ liệu, dù có những ngoại lệ với các bộ điều khiển cao cấp hơn.

Một trong các tham số của bất kỳ sóng vuông nào là chu kỳ làm việc. Hầu hết sóng vuông là 50%, đây là chuẩn khi nói về chúng, nhưng chúng không nhất thiết phải đối xứng. Thời gian BẬT có thể thay đổi hoàn toàn từ khi tín hiệu tắt tới khi bật hoàn toàn, 0% tới 100%, và mọi mức ở giữa.

Dưới đây là các ví dụ về chu kỳ làm việc 10%, 50% và 90%. Dù tần số như nhau ở mỗi ví dụ, đây không phải là yêu cầu bắt buộc.

![](images/p481_1.png)

Lý do PWM phổ biến rất đơn giản. Nhiều tải, như resistor, tích phân power thành một con số khớp với tỷ lệ phần trăm. Việc chuyển sang giá trị analog tương đương rất đơn giản. LED rất phi tuyến trong đáp ứng với dòng điện, cho LED một nửa dòng điện định mức thì bạn vẫn có nhiều hơn một nửa lượng ánh sáng mà LED có thể tạo ra. Với PWM, mức ánh sáng do LED tạo ra rất tuyến tính. Động cơ, sẽ được bàn sau, cũng đáp ứng rất tốt với PWM.

Một trong vài cách tạo PWM là dùng một dạng sóng răng cưa và một bộ so sánh. Như vẽ dưới đây, sóng răng cưa (hay sóng tam giác) không cần đối xứng, nhưng độ tuyến tính của dạng sóng là quan trọng. Tần số của dạng sóng răng cưa là tốc độ lấy mẫu cho tín hiệu.

![](images/p481_2.png)

Nếu không có tính toán nào, PWM có thể nhanh. Yếu tố giới hạn là đáp ứng tần số của bộ so sánh. Điều này có thể không phải là vấn đề vì khá nhiều ứng dụng có tốc độ khá thấp. Một số vi điều khiển có tích hợp PWM, và có thể ghi hoặc tạo tín hiệu theo yêu cầu.

Ứng dụng của PWM rất đa dạng. Nó là trái tim của các bộ khuếch đại âm thanh lớp D, bằng cách tăng điện áp bạn tăng đầu ra tối đa, và bằng cách chọn một tần số vượt ngưỡng nghe của con người (thường là 44Khz) có thể dùng PWM. Loa không đáp ứng với tần số cao, nhưng tái tạo tần số thấp, vốn là tín hiệu âm thanh. Có thể dùng tốc độ lấy mẫu cao hơn để có độ trung thực còn tốt hơn, và 100Khz hay cao hơn nhiều không phải là chưa từng có.

![](images/p482_1.png)

Một ứng dụng phổ biến khác là điều khiển tốc độ động cơ. Động cơ nói chung cần dòng điện rất cao để hoạt động. Có thể thay đổi tốc độ của chúng bằng PWM làm tăng hiệu suất của toàn hệ thống khá nhiều. PWM hiệu quả hơn các phương pháp tuyến tính trong việc điều khiển tốc độ động cơ ở RPM thấp.

PWM thường được dùng cùng với cầu H (H-Bridge). Cấu hình này được đặt tên như vậy vì nó giống chữ H, và cho phép điện áp hiệu dụng trên tải được tăng gấp đôi, vì nguồn cấp có thể được chuyển mạch qua cả hai phía của tải. Trong trường hợp tải cảm ứng, như động cơ, diode được dùng để dập các gai cảm ứng, vốn có thể làm hỏng transistor. Điện cảm trong động cơ cũng có xu hướng loại bỏ thành phần tần số cao của dạng sóng. Cấu hình này cũng có thể được dùng với loa cho các bộ khuếch đại âm thanh lớp D.

Dù về cơ bản là chính xác, sơ đồ cầu H (H-Bridge) này có một khuyết điểm nghiêm trọng, trong lúc chuyển trạng thái giữa các MOSFET, có khả năng cả hai transistor trên và dưới cùng bật đồng thời, và sẽ hứng toàn bộ những gì nguồn cấp có thể cung cấp. Tình trạng này được gọi là *dẫn xuyên* (shoot through), và có thể xảy ra với bất kỳ loại transistor nào dùng trong cầu H (H-Bridge). Nếu nguồn cấp đủ mạnh, các transistor sẽ không sống sót. Vấn đề này được xử lý bằng cách dùng các mạch kích (driver) phía trước transistor cho phép một chiếc tắt trước khi cho chiếc kia bật.

![](images/p482_2.png)

Nguồn cấp chế độ chuyển mạch (Switching Mode Power Supplies, SMPS) cũng có thể dùng PWM, dù cũng có các phương pháp khác. Thêm các topology dùng năng lượng tích trữ trong cả cuộn cảm lẫn tụ điện sau các linh kiện chuyển mạch chính có thể nâng hiệu suất của các thiết bị này lên khá cao, vượt 90% trong một số trường hợp. Dưới đây là một ví dụ về cấu hình như vậy.

![](images/p483_1.png)

Hiệu suất trong trường hợp này được đo theo số watt (wattage). Nếu bạn có một SMPS hiệu suất 90%, và nó chuyển 12VDC thành 5VDC ở 10 Ampere, phía 12V sẽ kéo xấp xỉ 4.6 Ampere. 10% (5 watt) không tính vào sẽ xuất hiện dưới dạng nhiệt thải. Dù hơi nhiễu hơn một chút, loại bộ ổn áp này sẽ chạy mát hơn nhiều so với phiên bản tuyến tính tương ứng.

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Bill Marsden** (Tháng 2 năm 2010) Tác giả mục “Điều chế độ rộng xung” (Pulse Width Modulation).
