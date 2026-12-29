# Chương 8: MẠCH ĐỊNH THỜI 555 (555 TIMER CIRCUITS)

**Tác giả gốc: Bill Marsden**

## 8.1 IC 555

Mạch tích hợp 555 là chip phổ biến nhất từng được sản xuất. Được hơn 10 nhà sản xuất sản xuất độc lập, vẫn còn đang được sản xuất, và gần 40 năm tuổi, mạch nhỏ này đã đứng vững trước thử thách của thời gian. Nó đã được thiết kế lại, cải tiến, và cấu hình lại theo nhiều cách, vậy mà thiết kế ban đầu vẫn có thể mua được từ nhiều nhà cung cấp. Thiết kế của chip này đã đúng ngay từ lần đầu.

Được hình thành ý tưởng ban đầu năm 1970 và được Hans R. Camenzind tạo ra năm 1971, hơn 1 tỷ IC này đã được sản xuất trong năm 2003 mà nhu cầu không có vẻ gì giảm đi. Nó đã được dùng trong mọi thứ từ đồ chơi đến tàu vũ trụ. Nhờ tính linh hoạt, dễ kiếm, và giá rẻ, nó vẫn là món ưa thích của người chơi điện tử.

Một trong những bí quyết thành công của nó là nó là một hộp đen thực sự, sơ đồ nguyên lý biểu tượng của nó đơn giản và đủ chính xác để các thiết kế dùng sơ đồ đơn giản hóa này làm tham chiếu có xu hướng hoạt động ngay từ lần đầu. Bạn không cần hiểu từng transistor trong sơ đồ cơ sở để làm nó hoạt động.

Nó đã được dùng để tạo ra 556, một 555 kép, mỗi cái độc lập với cái kia trong một vỏ 14 chân, và là nguồn cảm hứng cho 558, một bộ định thời bốn kênh trong vỏ 16 chân. Số ít điểm yếu mà thiết kế ban đầu có đã được khắc phục bằng các thiết kế lại theo công nghệ CMOS, với dòng điện giảm đáng kể và yêu cầu điện áp được mở rộng, vậy mà phiên bản gốc vẫn còn tồn tại.

Ban đầu được hình thành như một bộ định thời đơn giản, 555 đã được dùng cho bộ dao động, bộ tạo dạng sóng, VCO, phân biệt FM, và nhiều thứ khác. Nó thực sự là một mạch đa năng.

**NGUỒN THAM KHẢO**

- The 555 Timer IC - An Interview with Hans Camenzind ( `http://semiconductormuseum` `.com/Transistors/LectureHall/Camenzind/Camenzind Index.htm` )
- 555 Tutorial ( `http://www.sentex.ca/˜mec1995/gadgets/555/555.html` )
- 555 Timer IC Encyclopedia Article ( `http://www.nationmaster.com/encyclopedia/` `555-timer-IC` )

## 8.2 Schmitt Trigger dùng 555

**LINH KIỆN VÀ VẬT LIỆU**

- Một pin 9V
- Kẹp pin (Radio Shack catalog # 270-325)
- Kẹp móc mini (hàn vào kẹp pin, Radio Shack catalog # 270-372)
- Một potentiometer, 10 KΩ, 15 vòng (15-Turn) (Radio Shack catalog # 271-343)
- Một IC định thời 555 (Radio Shack catalog # 276-1723)
- Một diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- Một diode phát quang (light-emitting) màu xanh lá (Radio Shack catalog # 276-022 hoặc tương đương)
- Hai resistor 1 KΩ
- Một DVM (Digital Volt Meter – đồng hồ đo điện áp digital) hoặc VOM (Volt Ohm Meter – đồng hồ vạn năng)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: “Hồi tiếp dương (Positive Feedback)”<br>*Lessons In Electric Circuits*, Tập 4, chương 3: “Mức điện áp của tín hiệu logic (Logic Signal Voltage Levels)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu Schmitt Trigger hoạt động thế nào
- Cách dùng bộ định thời 555 làm Schmitt Trigger

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p375_1.png)

Schmitt Trigger có một quy ước để biểu thị một cổng đồng thời là Schmitt Trigger, như dưới đây.

![](images/p375_2.png)

Cùng sơ đồ nguyên lý đó vẽ lại theo quy ước này trông giống thế này:

![](images/p375_3.png)

**HÌNH MINH HỌA**

![](images/p376_1.png)

**HƯỚNG DẪN**

Bộ định thời 555 có lẽ là một trong những chip ”hộp đen” linh hoạt hơn cả. Mạch chia điện áp 3 resistor, 2 bộ so sánh, và flip flop set reset tích hợp sẵn của nó được đấu nối để tạo thành một Schmitt Trigger trong thiết kế này. Thú vị là cấu hình này thậm chí không hề giống cấu hình op amp trình bày ở chỗ khác, nhưng kết quả cuối cùng thì giống hệt.

Hãy thử chỉnh potentiometer cho đến khi các đèn đổi trạng thái, rồi đo điện áp. So sánh điện áp này với điện áp nguồn. Chỉnh potentiometer theo chiều ngược lại cho đến khi các LED đổi trạng thái lần nữa, và đo điện áp. Bạn đạt được gần các mốc 1/3 và 2/3 đến mức nào?

Hãy thử thay pin 9V bằng một pin 6 volt, hoặc hai pin 6 volt, và xem các ngưỡng gần các mốc 1/3 và 2/3 đến mức nào.

Schmitt Trigger là một mạch cơ bản có nhiều công dụng. Một là xử lý tín hiệu, chúng có thể lấy dữ liệu digital ra khỏi một số môi trường cực kỳ nhiễu. Các công dụng lớn khác sẽ được trình bày trong các dự án tiếp theo, như một bộ dao động RC cực kỳ đơn giản.

**NGUYÊN LÝ HOẠT ĐỘNG**

Đặc điểm định nghĩa của mọi Schmitt Trigger là trễ (hysteresis) của nó. Trong trường hợp này, nó là 1/3 và 2/3 điện áp nguồn, được xác định bởi mạch chia điện áp bằng resistor tích hợp sẵn trên 555. Các bộ so sánh tích hợp sẵn C1 và C2 so sánh điện áp vào với các mức tham chiếu do mạch chia điện áp cung cấp và dùng kết quả so sánh để lật flip flop tích hợp sẵn, vốn điều khiển tầng ra, một tính năng hay khác của 555. 555 có thể cấp hoặc nhận tới 200ma từ một trong hai phía rail nguồn, tầng ra tạo ra một đường dẫn điện trở rất thấp tới một trong hai phía của các kết nối nguồn. Mạch ”nối tắt” từng phía của mạch LED, để phía kia sáng.

Các resistor 5KΩ không chính xác lắm. Thú vị là công nghệ chế tạo IC nói chung không cho phép làm resistor chính xác, nhưng các resistor khi so với nhau thì có giá trị cực kỳ sát nhau, điều này rất quan trọng đối với hoạt động của mạch.

![](images/p377_1.png)

## 8.3 BỘ DAO ĐỘNG TRỄ DÙNG 555 (555 HYSTERETIC OSCILLATOR)

**LINH KIỆN VÀ VẬT LIỆU**

- Một pin 9V
- Kẹp pin (Radio Shack catalog # 270-325)
- Kẹp móc mini (hàn vào kẹp pin, Radio Shack catalog # 270-372)
- U1 - IC định thời 555 (Radio Shack catalog # 276-1723)
- D1 - Diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- D2 - Diode phát quang (light-emitting) màu xanh lá (Radio Shack catalog # 276-022 hoặc tương đương)
- R1,R2 - Resistor 1 KΩ 1/4W
- R3 - Resistor 10 Ω 1/4W
- R4 - Potentiometer 10 KΩ, 15 vòng (15-Turn) (Radio Shack catalog # 271-343)
- C1 - Capacitor 1 µF (Radio Shack catalog 272-1434 hoặc tương đương)
- C1 - Capacitor 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*Tập 1, chương 16: Tính điện áp và dòng điện (Voltage and current calculations)<br>*Lessons In Electric Circuits*, Tập 1, chương 16: Giải tìm thời gian chưa biết (Solving for unknown time)<br>*Lessons In Electric Circuits*, Tập 4, chương 10: Multivibrator (Multivibrators)<br>*Lessons in Electric Circuits, Tập 3, chương 8: Hồi tiếp dương (Positive Feedback)*

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu cách dùng Schmitt Trigger cho một bộ dao động RC đơn giản
- Tìm hiểu một ứng dụng thực tế của hằng số thời gian RC
- Tìm hiểu một trong vài cấu hình Astable Multivibrator (đa hài phi ổn) dùng bộ định thời 555

**SƠ ĐỒ NGUYÊN LÝ**<br>Đây là một cách vẽ sơ đồ nguyên lý:

![](images/p379_1.png)

Như đã nêu ở thí nghiệm trước, còn có một quy ước khác, như dưới đây:

![](images/p379_2.png)

**HÌNH MINH HỌA**

![](images/p379_3.png)

**HƯỚNG DẪN**

Đây là một trong những bộ dao động RC cơ bản nhất. Nó đơn giản và rất dễ dự đoán. Bất kỳ Schmitt Trigger đảo nào cũng dùng được trong thiết kế này, dù tần số sẽ dịch đi phần nào tùy theo độ trễ (hysteresis) của cổng.

Mạch này có tần số thấp nhất là 0.7 Hertz, nghĩa là mỗi LED sẽ luân phiên sáng trong gần một giây mỗi cái. Khi bạn xoay potentiometer ngược chiều kim đồng hồ, tần số sẽ tăng, lên tận dải âm tần cao. Bạn có thể kiểm chứng điều này bằng Bộ dò âm thanh (Tập VI, Chương 3, Mục 12) hoặc một loa áp điện, khi bạn tiếp tục xoay potentiometer, cao độ của âm thanh sẽ tăng lên. Bạn có thể tăng tần số lên 100 lần bằng cách thay capacitor bằng capacitor 1µF, việc này cũng sẽ nâng tần số tối đa lên tận dải siêu âm, khoảng 70Khz.

555 không đạt rail to rail (nó không hẳn đạt tới điện áp nguồn trên) do các transistor Darlington ở tầng ra của nó, và điều này khiến sóng vuông của bộ dao động không hoàn toàn đối xứng. Bạn có thấy điều này khi nhìn vào các LED không? Điện áp nguồn càng cao, sự bất đối xứng này càng ít rõ rệt, trong khi nó tệ hơn với điện áp nguồn thấp hơn. Nếu đầu ra thực sự rail to rail, nó sẽ là sóng vuông 50%, điều có thể đạt được nếu dùng phiên bản CMOS của 555, như TLC555 (Radio Shack P/N 276-1718).

R3 được thêm vào để tránh nối tắt đầu ra của IC qua C1, vì capacitor nối tắt thành phần AC của đầu ra 555 xuống đất. Với pin đã yếu thì không nhận thấy, nhưng với pin 9V mới thì IC 555 sẽ rất nóng. Nếu bạn bỏ resistor và chỉnh R4 để có tần số tối đa, bạn có thể thử điều này, nó không tốt cho pin hay cho 555, nhưng chúng sẽ chịu được một phép thử ngắn.

**NGUYÊN LÝ HOẠT ĐỘNG**

Đây là một bộ dao động trễ, là một loại bộ dao động relaxation (dao động tích thoát). Nó cũng là một astable multivibrator (đa hài phi ổn). Nó là một phát triển hợp logic từ thí nghiệm Schmitt Trigger dùng 555 trình bày trước đây.

Công thức tính tần số với cấu hình này dùng 555 là:

![](images/p380_1.png)

Độ trễ (hysteresis) của 555 phụ thuộc vào điện áp nguồn, vì vậy tần số của bộ dao động sẽ tương đối độc lập với điện áp nguồn nếu không phải vì đầu ra không đạt rail to rail.

Đầu ra của 555 hoặc xuống đất, hoặc lên tương đối gần điện áp dương. Điều này cho phép resistor và capacitor nạp và xả qua chân ra. Vì đây là một tín hiệu kiểu digital, các LED rất ít ảnh hưởng đến hoạt động của nó. Xung đầu tiên do bộ dao động tạo ra dài hơn các xung còn lại một chút. Điều này và các đường cong nạp/xả được trình bày trong hình minh họa sau, hình này cũng cho thấy vì sao sóng vuông bất đối xứng được tạo ra.

![](images/p380_2.png)

## 8.4 MULTIVIBRATOR ĐƠN ỔN DÙNG 555 (555 MONOSTABLE MULTIVIBRATOR)

**LINH KIỆN VÀ VẬT LIỆU**

- Một pin 9V
- Kẹp pin (Radio Shack catalog # 270-325)
- Kẹp móc mini (hàn vào kẹp pin, Radio Shack catalog # 270-372)
- Một đồng hồ có kim/màn hình giây hoặc một đồng hồ bấm giờ
- Một sợi dây, dài 11/2” đến 2” (3.8 mm đến 5 mm), gập đôi (vẽ là dây màu đỏ trong hình minh họa)
- U1 - IC định thời 555 (Radio Shack catalog # 276-1723)
- D1 - Diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- D2 - Diode phát quang (light-emitting) màu xanh lá (Radio Shack catalog # 276-022 hoặc tương đương)
- R1,R2 - Resistor 1 KΩ 1/4W
- Rt - Resistor 27 KΩ 1/4W
- Rt - Resistor 270 KΩ 1/4W
- C1,C2 - Capacitor 0.1 µF (Radio Shack catalog 272-1069 hoặc tương đương)
- Ct - Capacitor 10 µF (Radio Shack catalog 272-1025 hoặc tương đương)
- Ct - Capacitor 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 13: “Điện trường và điện dung (Electric fields and capacitance)”<br>*Lessons In Electric Circuits*, Tập 1, chương 13: “Capacitor và giải tích (Capacitors and calculus)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Tính điện áp và dòng điện (Voltage and current calculations)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Giải tìm thời gian chưa biết (Solving for unknown time)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: “Multivibrator một trạng thái bền (Monostable multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu Monostable Multivibrator (đa hài đơn ổn) hoạt động thế nào
- Tìm hiểu một ứng dụng thực tế của hằng số thời gian RC
- Cách dùng bộ định thời 555 làm Monostable Multivibrator (đa hài đơn ổn)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p382_1.png)

**HÌNH MINH HỌA**

![](images/p382_2.png)

**HƯỚNG DẪN**

Đây là một trong những mạch 555 cơ bản nhất. Mạch này có trong datasheet của chip này, kèm đầy đủ các phép toán cần để thiết kế theo thông số, và là một trong những lý do 555 được gọi là bộ định thời. LED xanh lá trong hình minh họa sáng khi đầu ra của 555 ở mức cao (tức là được chuyển lên Vcc), và LED đỏ sáng khi đầu ra của 555 ở mức thấp (được chuyển xuống đất).

Multivibrator đơn ổn cụ thể này (còn gọi là mạch đơn ổn hay bộ định thời) không phải loại kích hoạt lại được (retriggerable). Điều này có nghĩa là một khi đã được kích hoạt, nó sẽ bỏ qua các đầu vào tiếp theo trong một chu kỳ định thời, với một ngoại lệ, sẽ được bàn ở đoạn tiếp theo. Bộ định thời bắt đầu khi đầu vào xuống thấp, hay được chuyển xuống mức đất, và đầu ra lên cao. Bạn có thể chứng minh điều này bằng cách nối dây màu đỏ trong hình minh họa giữa đất và điểm B, tháo nó ra, rồi nối lại.

Với thiết kế này, việc đầu vào giữ ở mức thấp quá thời điểm hết thời gian định thời là một điều kiện bất hợp lệ. Vì lý do này, R3 và C1 được thêm vào để tạo một mạch điều hòa tín hiệu, cho phép chỉ kích hoạt theo sườn và ngăn đầu vào bất hợp lệ. Bạn có thể chứng minh điều này bằng cách nối dây đỏ giữa đất và điểm A. Bộ định thời sẽ bắt đầu khi dây được cắm vào protoboard giữa hai điểm này, và bỏ qua các lần tiếp xúc tiếp theo. Nếu bạn ép đầu vào bộ định thời giữ ở mức thấp quá thời điểm hết thời gian định thời, đầu ra sẽ giữ ở mức cao, dù bộ định thời đã kết thúc. Ngay khi bỏ nối đất này, bộ định thời sẽ xuống thấp.

Rt và Ct được chọn cho thời gian định thời 3 giây. Bạn có thể kiểm chứng điều này bằng đồng hồ, 3 giây đủ dài để con người chậm chạp chúng ta thực sự đo được. Hãy thử thay Rt và Ct bằng resistor 27 KΩ và capacitor 100 µF. Vì kết quả của công thức là như nhau, sẽ không có khác biệt gì về cách nó hoạt động. Tiếp theo, hãy thử thay Rt bằng resistor 270 KΩ, vì hằng số thời gian RC lúc này lớn hơn 10 lần, bạn sẽ có gần 30 giây. Resistor và capacitor có lẽ lần lượt có dung sai 5% và 20%, vì vậy thời gian bạn đo được có thể chênh lệch so với tính toán tới 25%, dù thường sẽ sát hơn nhiều.

Một tính năng hay khác của 555 là khả năng miễn nhiễm với điện áp nguồn. Nếu bạn thay pin 9V bằng pin 6V hoặc 12, bạn sẽ có kết quả giống hệt, dù cường độ sáng của LED sẽ thay đổi.

C2 thực ra không cần thiết. IC 555 có tùy chọn này phòng trường hợp bộ định thời được dùng trong môi trường mà đường nguồn bị nhiễu. Bạn có thể bỏ nó ra mà không nhận thấy khác biệt. Bản thân 555 là một nguồn nhiễu, vì có một khoảng thời gian rất ngắn mà các transistor ở cả hai phía của tầng ra đều đang dẫn, tạo ra một xung công suất (đo bằng nano giây) từ nguồn.

Figure 1 5.PNG 45015.png Figure 2 6.PNG 45016.png Figure 3 7.PNG 45017.png Figure 4 8.PNG 45018.png Figure 5 9.PNG 45019.png

**NGUYÊN LÝ HOẠT ĐỘNG**

Nhìn vào sơ đồ nguyên lý chức năng như hình (Hình 8.1), bạn có thể thấy chân 7 là một transistor đi xuống đất.

![](images/p383_1.png)

Hình 8.1:

Transistor này đơn giản là một công tắc bình thường dẫn cho đến khi chân 2 (nối qua bộ so sánh C1, vốn cấp tín hiệu cho flip flop bên trong) bị kéo xuống thấp, cho phép capacitor Ct bắt đầu nạp. Chân 7 giữ tắt cho đến khi điện áp trên Ct nạp tới 2/3 điện áp nguồn, lúc đó bộ định thời hết thời gian và transistor ở chân 7 bật lại, trạng thái bình thường của nó trong mạch này.

Hình sau (Hình 8.2) sẽ cho thấy trình tự chuyển mạch, với màu đỏ là các điện áp cao hơn và màu xanh lá là đất (0 volt), với dải màu ở giữa vì về cơ bản đây là một mạch analog.

![](images/p384_1.png)

Hình 8.2: Đồ thị này cho thấy đường cong nạp trên Ct.

![](images/p384_2.png)

Hình 8.3:

Hình 8.3 là điểm bắt đầu và kết thúc của mạch này, nơi nó đang chờ một tín hiệu kích hoạt để bắt đầu một chu kỳ định thời. Tại thời điểm này, transistor ở chân 7 đang bật, giữ capacitor Ct ở trạng thái đã xả.

Hình 8.4 cho thấy điều xảy ra khi 555 nhận một tín hiệu kích hoạt, bắt đầu trình tự. Ct chưa có thời gian tích điện áp, nhưng quá trình nạp đã bắt đầu.

Hình 8.5 cho thấy capacitor đang nạp, trong thời gian này mạch ở một cấu hình ổn định và đầu ra ở mức cao.

Hình 8.6 cho thấy mạch đang ở giữa quá trình tắt khi nó chạm thời điểm hết thời gian định thời. Capacitor đã nạp tới 67%, giới hạn trên của mạch 555, khiến flip flop bên trong của nó đổi trạng thái. Như hình cho thấy, transistor chưa chuyển mạch, khi chuyển mạch nó sẽ xả Ct.

Hình 8.7 cho thấy mạch sau khi đã ổn định, về cơ bản giống như trong Hình 8.3.

![](images/p385_1.png)

Hình 8.4:

![](images/p385_2.png)

Hình 8.5:

![](images/p385_3.png)

Hình 8.6:

![](images/p386_1.png)

Hình 8.7:

## 8.5 MẠCH NHÁY LED ĐỎ THỜI GIAN DÀI, ÍT LINH KIỆN NHẤT DÙNG CMOS 555 (CMOS 555 LONG DURATION MINIMUM PARTS RED LED FLASHER)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin AAA
- Kẹp pin (Radio Shack catalog # 270-398B)
- Một DVM hoặc VOM
- U1 - T Một IC định thời CMOS TLC555 (Radio Shack catalog # 276-1718 hoặc tương đương)
- D1 - Diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- R1 - Resistor 1.5 MΩ 1/4W 5%
- R2 - Resistor 47 KΩ 1/4W 5%
- C1 - Capacitor tantalum 1 µF (Radio Shack catalog 272-1025 hoặc tương đương)
- C2 - Capacitor điện phân 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Tính điện áp và dòng điện (Voltage and current calculations)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Giải tìm thời gian chưa biết (Solving for unknown time)”<br>*Lessons In Electric Circuits*, Tập 3, chương 9 : “Phóng tĩnh điện (ElectroStatic Discharge)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: “Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu một ứng dụng thực tế của hằng số thời gian RC
- Tìm hiểu một trong vài cấu hình Astable Multivibrator (đa hài phi ổn) dùng bộ định thời 555
- Kiến thức thực dụng về chu kỳ nhiệm vụ (duty cycle)
- Tìm hiểu cách thao tác với linh kiện nhạy ESD (phóng tĩnh điện)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p387_1.png)

**HÌNH MINH HỌA**

![](images/p387_2.png)

**HƯỚNG DẪN**

LƯU Ý! Dự án này dùng một linh kiện nhạy tĩnh điện, CMOS 555. Nếu bạn không dùng biện pháp bảo vệ như mô tả trong Tập 3, Chương 9, *ElectroStatic Discharge* (Phóng tĩnh điện), bạn có nguy cơ phá hủy nó.

555 không phải là thứ ngốn điện, nhưng nó là đứa con của thập niên 1970, được tạo ra năm 1971. Nó sẽ hút cạn một viên pin trong vài ngày, nếu không phải vài giờ. May mắn thay, thiết kế này đã được tái tạo bằng công nghệ CMOS. Phiên bản mới không hoàn hảo, vì nó thiếu khả năng cấp dòng tuyệt vời của bản gốc, nhưng với một linh kiện CMOS thì dòng điện ra vẫn rất tốt. Các ưu điểm chính gồm dải điện áp nguồn rộng hơn (thông số nguồn là 2V đến 18V, và nó sẽ hoạt động với pin 11/2V) và công suất thấp. Dự án này dùng TLC555, một thiết kế của Texas Instruments. Có những CMOS 555 khác ngoài kia, rất giống nhưng có một số khác biệt. Những chip này được thiết kế để thay thế trực tiếp, và hoạt động rất tốt miễn là đầu ra không bị tải nặng.

Thiết kế này biến một nhược điểm thành ưu điểm vì khả năng cấp dòng chỉ càng kém hơn ở điện áp nguồn thấp hơn, thông số của nó là không quá 3ma với 2VDC. Thiết kế này cố gắng làm cho pin dùng được lâu nhất có thể bằng vài cách tiếp cận khác nhau. IC CMOS có dòng điện cực thấp, và gửi cho LED một xung 30ms (là một khoảng thời gian rất ngắn nhưng vẫn nằm trong khả năng lưu ảnh của thị giác con người) cũng như dùng tốc độ nháy chậm (1 giây) với các resistor thực sự lớn để giảm thiểu dòng điện. Với chu kỳ nhiệm vụ 3%, mạch này dành phần lớn thời gian ở trạng thái tắt, và (giả sử LED dùng 20ma) dòng điện trung bình là 0.6ma. Vấn đề lớn là việc dùng khả năng giới hạn dòng điện tích hợp sẵn của IC này, vì nó không được định mức cho một dòng điện cụ thể, và dòng điện LED có thể chênh lệch nhiều giữa các IC CMOS khác nhau.

Có thể gặp vấn đề với capacitor điện phân khi làm việc với dòng điện rất nhỏ (2µa trong trường hợp này) ở chỗ dòng rò có thể quá lớn, một tình trạng hỏng ở ranh giới. Nếu thí nghiệm của bạn có vẻ gặp điều này, có thể sửa bằng cách nạp nó qua pin, rồi xả capacitor C1 qua một conductor bất kỳ vài lần.

Khi bạn hoàn tất mạch này, LED sẽ bắt đầu nháy, và sẽ tiếp tục nháy trong vài tháng. Nếu bạn dùng pin lớn hơn, như pin cỡ D, thời gian này sẽ tăng lên đáng kể.

Để đo dòng điện tiêu thụ cấp cho LED, hãy nối C1+ với Vcc bằng một jumper (vẽ màu đỏ trong Hình minh họa), việc này sẽ bật TLC555. Đo cường độ dòng điện chạy từ pin vào mạch. Dòng điện mục tiêu là 20ma, tôi đo được 9ma đến 24ma với các CMOS 555 khác nhau. Điều này không quan trọng lắm, dù nó sẽ ảnh hưởng đến tuổi thọ pin.

**NGUYÊN LÝ HOẠT ĐỘNG**

Một độc giả tinh ý sẽ nhận thấy đây về cơ bản là cùng mạch đã dùng trong thí nghiệm *BỘ DAO ĐỘNG ÂM TẦN DÙNG 555* (555 AUDIO OSCILLATOR). Nhiều thiết kế dùng cùng các thiết kế và khái niệm cơ bản theo vài cách khác nhau, đây là một trường hợp như vậy. Một IC 555 thông thường sẽ dùng được trong thiết kế này nếu điện áp nguồn không quá thấp và có dùng resistor giới hạn dòng điện cho LED. Ngoài loại transistor được dùng, sơ đồ khối trong Hình 8.8 về cơ bản giống như của một 555 thông thường.

Bộ dao động cụ thể này phụ thuộc vào transistor ở chân 7, rất giống Monostable Multivibrator (đa hài đơn ổn) dùng 555 trình bày ở một thí nghiệm trước. Điều kiện khởi động là capacitor đã xả, đầu ra ở mức cao, và transistor ở chân 7 tắt. Capacitor bắt đầu nạp như trong Hình 8.9.

Khi điện áp trên chân 2 và 6 đạt 2/3 điện áp nguồn, flip flop được reset qua bộ so sánh bên trong C1, làm bật transistor ở chân 7, và bắt đầu xả capacitor C1 qua R2 như trong Hình 8.10. Dòng điện qua R1 như hình chỉ là phụ, và không quan trọng ngoại trừ việc nó làm hao pin. Đây là lý do giá trị resistor này lớn như vậy.

Khi điện áp trên chân 2 và 6 đạt 1/3 điện áp nguồn, flip flop được set qua bộ so sánh bên trong C2, khi đó transistor ở chân 7 tắt, cho phép capacitor bắt đầu nạp lại qua R1 và R2, như trong Hình 8.9. Chu kỳ này lặp lại.

Capacitor C2 kéo dài tuổi thọ pin, vì nó sẽ tích trữ điện áp trong 97% thời gian mạch tắt, và cung cấp dòng điện trong 3% thời gian mạch bật. Sự bổ sung đơn giản này

![](images/p389_1.png)

Hình 8.8:

![](images/p389_2.png)

Hình 8.9:

![](images/p389_3.png)

Hình 8.10: sẽ giúp pin dùng được vượt xa tuổi thọ hữu ích của chúng.

Khi chạy thí nghiệm này, có một cơ chế hồi tiếp mà tôi đã không lường trước. Dòng điện ra của TLC555 không tỷ lệ, khi điện áp nguồn giảm thì dòng điện ra giảm nhiều hơn hẳn. Mạch nháy của tôi đã chạy được 6 tháng trước khi tôi kết thúc thí nghiệm. Nó vẫn còn nháy, chỉ là rất mờ.

## 8.6 MẠCH NHÁY LED XANH DƯƠNG THỜI GIAN DÀI DÙNG CMOS 555 (CMOS 555 LONG DURATION BLUE LED FLASHER)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin AAA
- Kẹp pin (Radio Shack catalog # 270-398B)
- U1 - 1 IC định thời CMOS TLC555 (Radio Shack catalog # 276-1718 hoặc tương đương)
- Q1 - Transistor PNP 2N3906 (Radio Shack catalog #276-1604 (gói 15 cái) hoặc tương đương)
- Q2 - Transistor NPN 2N2222 (Radio Shack catalog #276-1617 (gói 15 cái) hoặc tương đương)
- CR1 - Diode 1N914 (Radio Shack catalog #276-1122 (gói 10 cái) hoặc tương đương, xem phần Hướng dẫn)
- D1 - Diode phát quang (light-emitting) màu xanh dương (Radio Shack catalog # 276-311 hoặc tương đương)
- R1 - Resistor 1.5 MΩ 1/4W 5%
- R2 - Resistor 47 KΩ 1/4W 5%
- R3 - Resistor 2.2 KΩ 1/4W 5%
- R4 - Resistor 620 Ω 1/4W 5%
- R5 - Resistor 82 Ω 1/4W 5%
- C1 - Capacitor tantalum 1 µF (Radio Shack catalog 272-1025 hoặc tương đương)
- C2 - Capacitor điện phân 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)
- C3 - Capacitor điện phân 470 µF (Radio Shack catalog 272-1030 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Tính điện áp và dòng điện (Voltage and current calculations)“<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Giải tìm thời gian chưa biết (Solving for unknown time)”<br>*Lessons In Electric Circuits*, Tập 3, chương 4 : “Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 9 : “Phóng tĩnh điện (ElectroStatic Discharge)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: “Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu một ứng dụng thực tế của hằng số thời gian RC
- Tìm hiểu một trong vài cấu hình Astable Multivibrator (đa hài phi ổn) dùng bộ định thời 555
- Kiến thức thực dụng về chu kỳ nhiệm vụ (duty cycle)
- Cách thao tác với linh kiện nhạy ESD (phóng tĩnh điện)
- Cách dùng transistor để tăng hệ số khuếch đại dòng điện
- Cách dùng capacitor để nhân đôi điện áp bằng một công tắc

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p392_1.png)

**HÌNH MINH HỌA**

![](images/p392_2.png)

**HƯỚNG DẪN**

LƯU Ý! Dự án này dùng một linh kiện nhạy tĩnh điện, CMOS 555. Nếu bạn không dùng biện pháp bảo vệ như mô tả trong Tập 3, Chương 9, *ElectroStatic Discharge* (Phóng tĩnh điện), bạn có nguy cơ phá hủy nó.

Mạch này phát triển từ hai thí nghiệm trước, dùng các tính năng của chúng và bổ sung thêm. LED xanh dương và trắng có Vf (điện áp sụt thuận) cao hơn hầu hết các loại khác, khoảng 3.6V. Pin 3V không thể điều khiển chúng nếu không được trợ giúp, vì vậy cần thêm mạch.

Cũng như trong các mạch trước, LED được cấp một xung 0.03 giây (30ms). C3 được dùng để nhân đôi điện áp của xung này, nhưng nó chỉ làm được việc này trong một thời gian ngắn. Đo dòng điện qua LED là không thực tế với mạch này vì thời gian ngắn như vậy, nhưng LED xanh dương nói chung dễ dự đoán hơn vì chúng được phát minh muộn hơn.

Thiết kế cụ thể này cũng có thể được dùng với một pin 1 1/2V duy nhất. Khái niệm cơ sở được tạo ra với một IC nay đã lỗi thời, LM3909, vốn dùng một LED đỏ, IC đó, và một capacitor. Cũng như mạch này, nó có thể làm nháy một LED đỏ trong hơn một năm chỉ với một pin cỡ D. Khi các LED đỏ đời mới hơn tăng Vf từ 1.5V lên 2.5V, chip cũ này không còn thực tế nữa, và vẫn được nhiều người chơi điện tử nhớ tiếc. Nếu bạn muốn thử pin 11/2V, hãy đổi R5 thành 10Ω và dùng một LED đỏ với một CR1 tốt hơn (xem đoạn tiếp theo) .

CR1 không phải lựa chọn tốt nhất cho linh kiện này, nó được chọn vì là linh kiện phổ biến và dùng được. Hầu như bất kỳ diode nào cũng dùng được trong ứng dụng này. Diode Schottky và diode germanium sụt ít điện áp hơn nhiều, một diode silicon sụt 0.6-0.7V, trong khi diode Schottky sụt 0.1-0.2V, và diode germanium sụt 0.2V-0.3V. Nếu dùng các linh kiện này, điện áp sụt giảm sẽ chuyển thành cường độ sáng LED mạnh hơn, vì hiệu suất của mạch được tăng lên.

**NGUYÊN LÝ HOẠT ĐỘNG**

Q2 là một công tắc, được mạch này sử dụng. Khi Q2 tắt, C3 được nạp tới điện áp pin, trừ đi điện áp sụt trên diode, như trong Hình 8.11. Vì Vf của LED xanh dương là 3.4V đến 3.6V, nó coi như nằm ngoài mạch.

![](images/p393_1.png)

Hình 8.11:

Hình 8.12 cho thấy điều xảy ra khi Q2 bật. Phía + của capacitor C3 được nối đất, việc này đẩy phía - xuống -2.4V. Diode CR1 lúc này bị phân cực ngược, và nằm ngoài mạch. -2.4V được xả qua R5 và D1 tới +3.0V của pin. 5.4V cung cấp rất nhiều điện áp dư để thắp sáng LED xanh dương. Rất lâu trước khi C3 xả hết, mạch đã chuyển trở lại và C3 bắt đầu nạp lại.

![](images/p393_2.png)

Hình 8.12:

Trong LM3909, CR1 là một resistor. Diode được dùng để giảm thiểu dòng điện, bằng cách cho phép R4 có giá trị tối đa.

Bạn có thể nhận thấy một ánh xanh dương mờ ở LED xanh dương khi nó tắt. Điều này cho thấy sự khác biệt giữa lý thuyết và thực hành, 3V đủ để gây ra một chút dòng rò qua LED xanh dương, dù nó không dẫn. Nếu bạn đo dòng điện này, nó sẽ rất nhỏ.

## 8.7 MẠCH NHÁY LED FLYBACK THỜI GIAN DÀI DÙNG CMOS 555 (CMOS 555 LONG DURATION FLYBACK LED FLASHER)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin AAA
- Kẹp pin (Radio Shack catalog # 270-398B)
- U1, U2 - IC định thời CMOS TLC555 (Radio Shack catalog # 276-1718 hoặc tương đương)
- Q1 - Transistor PNP 2N3906 (Radio Shack catalog #276-1604 (gói 15 cái) hoặc tương đương)
- Q2 - Transistor NPN 2N2222 (Radio Shack catalog #276-1617 (gói 15 cái) hoặc tương đương)
- D1 - Diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- D2 - Diode phát quang (light-emitting) màu xanh dương (Radio Shack catalog # 276-311 hoặc tương đương)
- R1 - Resistor 1.5 MΩ 1/4W 5%
- R2 - Resistor 47 KΩ 1/4W 5%
- R3,R5 - Resistor 10 KΩ 1/4W 5%
- R4 - Resistor 1 MΩ 1/4W 5%
- R6 - Resistor 100 KΩ 1/4W 5%
- R7 - Resistor 1 KΩ 1/4W 5%
- C1 - Capacitor tantalum 1 µF (Radio Shack catalog # 272-1025 hoặc tương đương)
- C2 - Capacitor đĩa gốm 100 pF (Radio Shack catalog # 272-123)
- C3 - Capacitor điện phân 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)
- L1 - Choke hoặc inductor 200 µH (Giá trị chính xác không quan trọng, xem cuối chương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 16: Tiêu đề ”Đáp ứng quá độ của inductor (Inductor transient response)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: Tiêu đề ”Tại sao là L/R mà không phải LR? (Why L/R and not LR?)”<br>*Lessons In Electric Circuits*, Tập 3, chương 4: Tiêu đề ”Bộ khuếch đại emitter chung (The common-emitter amplifier)”<br>*Lessons In Electric Circuits*, Tập 3, chương 9: Tiêu đề ”Phóng tĩnh điện (Electrostatic Discharge)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: Tiêu đề ”Multivibrator một trạng thái bền (Monostable multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu một chế độ hoạt động khác của 555
- Cách thao tác với linh kiện ESD
- Cách dùng transistor làm một cổng đơn giản (cổng đảo resistor transistor)
- Inductor có thể chuyển đổi công suất bằng flyback cảm ứng như thế nào
- Cách làm một inductor

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p396_1.png)

**HÌNH MINH HỌA**

![](images/p396_2.png)

**HƯỚNG DẪN**

LƯU Ý! Dự án này dùng một linh kiện nhạy tĩnh điện, CMOS 555. Nếu bạn không dùng biện pháp bảo vệ như mô tả trong Tập 3, Chương 9, *ElectroStatic Discharge* (Phóng tĩnh điện), bạn có nguy cơ phá hủy nó.

Thí nghiệm cụ thể này phát triển từ một thí nghiệm khác, ”Diode chuyển mạch” (”Commutating diode”) (Tập 6, chương 5). Nên ôn lại mục đó trước khi tiếp tục.

Đây là mạch cuối cùng trong loạt mạch nháy LED thời gian dài. Chúng đã cho thấy cách dùng CMOS 555 để làm nháy một LED, và cách tăng điện áp của pin để có thể dùng một LED có điện áp sụt lớn hơn điện áp pin. Ở đây ta làm cùng một việc, nhưng với một inductor thay vì một capacitor.

Khái niệm cơ bản được phỏng theo một phát minh khác, Joule Thief. Joule thief là một bộ dao động transistor đơn giản cũng dùng kickback cảm ứng để thắp sáng một LED ánh sáng trắng từ một pin 11/2, mà LED cần ít nhất 3.6 volt mới bắt đầu dẫn! Giống như joule thief, có thể dùng 11/2 volt để làm mạch này hoạt động. Tuy nhiên, vì CMOS 555 được định mức tối thiểu 2 volt nên không khuyên dùng 11/2 volt, nhưng ta có thể tận dụng hiệu suất cực cao của mạch này. Nếu bạn muốn tìm hiểu thêm về joule thief, có rất nhiều thông tin trên web.

Mạch này cũng có thể điều khiển nhiều hơn 1 hoặc 2 LED nối tiếp. Khi số LED tăng lên, khả năng pin dùng được lâu giảm đi, vì lượng điện áp mà inductor có thể tạo ra phần nào phụ thuộc vào điện áp pin. Cho mục đích của thí nghiệm này, hai LED khác loại đã được dùng để minh họa tính độc lập của mạch đối với điện áp sụt của LED. Cường độ sáng mạnh của LED xanh dương át đi LED đỏ, nhưng nếu nhìn kỹ bạn sẽ thấy LED đỏ đang ở độ sáng tối đa. Bạn có thể dùng hầu như bất kỳ màu LED nào bạn chọn cho thí nghiệm này.

Nói chung, điện áp cao do kickback cảm ứng tạo ra là thứ cần loại bỏ. Mạch này tận dụng nó, nhưng nếu bạn nhầm cực tính của các LED, LED xanh dương, vốn nhạy ESD hơn, nhiều khả năng sẽ hỏng (điều này đã được kiểm chứng). Một xung không được kiểm soát từ một cuộn dây giống như một sự kiện ESD. Transistor và TLC555 cũng có thể gặp nguy hiểm.

Inductor trong mạch này có lẽ là linh kiện ít quan trọng nhất trong thiết kế. Thuật ngữ inductor là chung chung, bạn cũng có thể thấy linh kiện này được gọi là choke hoặc cuộn dây. Một cuộn solenoid cũng dùng được, vì đó cũng là một loại inductor. Cuộn dây của relay cũng vậy. Trong tất cả các linh kiện tôi từng dùng, đây có lẽ là linh kiện ít quan trọng nhất mà tôi từng gặp. Thật vậy, cuộn dây có lẽ là linh kiện thực tế nhất mà bạn có thể tự làm. Tôi sẽ trình bày cách làm một cuộn dây dùng được trong thiết kế này sau phần Nguyên lý hoạt động, nhưng linh kiện trong hình minh họa là một choke 200µH tôi mua ở một cửa hàng điện tử địa phương.

**NGUYÊN LÝ HOẠT ĐỘNG**

Cả capacitor lẫn inductor đều tích trữ năng lượng. Capacitor cố duy trì điện áp không đổi, trong khi inductor cố duy trì dòng điện không đổi. Cả hai đều chống lại sự thay đổi của đại lượng tương ứng. Đây là cơ sở của transformer flyback, một mạch phổ biến dùng trong các mạch CRT cũ và những ứng dụng khác cần điện áp cao mà ít rắc rối nhất. Khi bạn nạp một cuộn dây, một từ trường giãn nở quanh nó, về cơ bản nó là một nam châm điện, và từ trường là năng lượng được tích trữ. Khi dòng điện dừng, từ trường này sụp đổ, tạo ra điện khi từ trường cắt qua các dây trong cuộn dây.

Mạch này dùng hai astable multivibrator (đa hài phi ổn). Multivibrator thứ nhất điều khiển cái thứ hai. Cả hai đều được thiết kế cho dòng điện tối thiểu, cũng như cổng đảo làm bằng Q1. Cả hai bộ dao động rất giống nhau, bộ thứ nhất đã được trình bày ở các thí nghiệm trước. Vấn đề là nó giữ ở trạng thái bật, hay mức cao, 97% thời gian. Ở các mạch trước ta dùng trạng thái thấp để thắp sáng LED, trong trường hợp này mức cao mới là thứ bật multivibrator thứ hai. Dùng một cổng đảo transistor đơn giản được thiết kế cho dòng điện cực thấp giải quyết vấn đề này. Đây thực ra là một họ logic rất cũ, RTL, viết tắt của resistor transistor logic.

Multivibrator thứ hai dao động ở 68.6 KHz, với sóng vuông khoảng 50%. Mạch này dùng đúng các nguyên lý như trình bày trong *Mạch nháy LED ít linh kiện nhất* (Minimum Parts LED Flasher). Một lần nữa, các resistor lớn nhất có thể dùng được được dùng để giảm thiểu dòng điện, và điều này có nghĩa là C2 là một capacitor thực sự nhỏ. Sóng vuông tần số cao này được dùng để bật tắt Q2 như một công tắc đơn giản.

Hình 8.13 cho thấy điều xảy ra khi Q2 đang dẫn, và cuộn dây bắt đầu nạp. Nếu Q2 giữ bật thì sẽ thành một ngắn mạch thực tế qua pin, nhưng vì đây là một phần của bộ dao động nên điều này sẽ không xảy ra. Trước khi cuộn dây có thể đạt dòng điện tối đa, Q2 chuyển mạch, và công tắc mở.

![](images/p398_1.png)

Hình 8.13:

Hình 8.14 cho thấy Q2 khi nó mở, và cuộn dây đã được nạp. Cuộn dây cố duy trì dòng điện, nhưng nếu không có đường xả thì nó không thể làm vậy. Nếu không có đường xả, cuộn dây sẽ tạo ra một xung điện áp cao, tìm cách duy trì dòng điện vốn đang chạy qua nó, và điện áp này sẽ khá cao. Tuy nhiên, ta có một vài LED trên đường xả, nên xung của cuộn dây nhanh chóng lên tới điện áp sụt của các LED cộng lại, rồi đổ phần năng lượng còn lại dưới dạng dòng điện. Kết quả là không có điện áp cao nào được tạo ra, nhưng có một sự chuyển đổi sang điện áp cần thiết để thắp sáng các LED.

![](images/p398_2.png)

Hình 8.14:

Các LED được cấp xung, và đường cong ánh sáng bám khá sát đường cong xả của cuộn dây. Tuy nhiên, mắt người lấy trung bình ánh sáng phát ra này thành thứ mà ta cảm nhận như ánh sáng liên tục.

## 8.8 CÁCH LÀM MỘT INDUCTOR

**LINH KIỆN VÀ VẬT LIỆU**

- 26 Feet (8 mét) dây điện từ 26AWG (Radio Shack catalog #278-1345 hoặc tương đương)
- Vít 6/32X1.5 inch, vít M4X30mm, hoặc một chiếc đinh có đường kính tương tự cắt ngắn cho vừa, bằng thép hoặc sắt, nhưng không phải thép không gỉ
- Đai ốc hãm phù hợp (tùy chọn)
- Băng keo trong (tùy chọn, cần nếu dùng vít)
- Keo dán siêu dính (Super Glue)
- Mỏ hàn, thiếc hàn

Như đã nói trước đây, đây không phải là linh kiện chính xác. Inductor nói chung có thể có sai lệch lớn trong nhiều ứng dụng, và cái này nói riêng có thể lệch về phía cao khá nhiều. Mục tiêu ở đây là lớn hơn 220µH.

Nếu bạn dùng vít, hãy quấn một lớp băng keo trong giữa ren và dây. Việc này để ngăn ren vít cắt vào dây và làm ngắn mạch cuộn dây. Nếu bạn dùng đai ốc hãm, hãy vặn nó vào vít cách đầu vít 1” (25mm). Bắt đầu cách một đầu dây khoảng 1”, dùng keo để dính tạm dây vào đầu đinh hoặc đầu vít như hình. Để keo khô.

![](images/p399_1.png)

Hình 8.15:

Quấn dây gọn gàng và chặt dọc 1” chiều dài vít, một lần nữa dính tạm nó tại chỗ bằng keo siêu dính. (Hình 8.15). Bạn có thể dùng một máy khoan điều tốc để hỗ trợ việc này, miễn là cẩn thận. Như mọi thiết bị dùng điện, nó có thể gây thương tích cho bạn. Giữ chặt dây cho đến khi keo khô, rồi bắt đầu quấn lớp thứ hai lên lớp thứ nhất. Tiếp tục quá trình này cho đến khi dùng hết dây trừ 1” cuối cùng, thỉnh thoảng dùng keo để dính tạm dây. Sắp xếp dây ở lớp cuối sao cho dây ra thứ hai của inductor ở đầu kia của vít, cách xa dây ra thứ nhất. Dính tạm nó lần cuối bằng keo. Để khô hoàn toàn.

Nhẹ nhàng dùng một lưỡi dao sắc cạo men khỏi đầu mỗi dây ra. Tráng thiếc phần đồng lộ ra bằng mỏ hàn và thiếc hàn, và bây giờ bạn đã có một inductor hoạt động được có thể dùng trong thí nghiệm này.

Đây là cái tôi đã làm trông như thế nào: Hình 8.16.

Các kết nối như hình đang được dùng để đo độ tự cảm, kết quả khá gần 220µH.

![](images/p400_1.png)

Hình 8.16:

## 8.9 MẠCH NHÁY LED ĐỎ THỜI GIAN DÀI DÙNG CMOS 555 (CMOS 555 LONG DURATION RED LED FLASHER)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin AAA
- Kẹp pin (Radio Shack catalog # 270-398B)
- Một DVM hoặc VOM
- U1 - IC định thời CMOS TLC555 (Radio Shack catalog # 276-1718 hoặc tương đương)
- Q1 - Transistor PNP 2N3906 (Radio Shack catalog #276-1604 (gói 15 cái) hoặc tương đương)
- Q2 - Transistor NPN 2N2222 (Radio Shack catalog #276-1617 (gói 15 cái) hoặc tương đương)
- D1 - Diode phát quang (light-emitting) màu đỏ (Radio Shack catalog # 276-041 hoặc tương đương)
- R1 - Resistor 1.5 MΩ 1/4W 5%
- R2 - Resistor 47 KΩ 1/4W 5%
- R3 - Resistor 2.2 KΩ 1/4W 5%
- R4 - Resistor 27 Ω 1/4W 5% (hoặc thử chọn một giá trị tốt hơn)
- C1 - Capacitor tantalum 1 µF (Radio Shack catalog 272-1025 hoặc tương đương)
- C2 - Capacitor điện phân 100 µF (Radio Shack catalog 272-1028 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Tính điện áp và dòng điện (Voltage and current calculations)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: “Giải tìm thời gian chưa biết (Solving for unknown time)”<br>*Lessons In Electric Circuits*, Tập 3, chương 4 : “Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 9 : “Phóng tĩnh điện (ElectroStatic Discharge)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: “Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Tìm hiểu một ứng dụng thực tế của hằng số thời gian RC
- Tìm hiểu một trong vài cấu hình Astable Multivibrator (đa hài phi ổn) dùng bộ định thời 555
- Kiến thức thực dụng về chu kỳ nhiệm vụ (duty cycle)
- Cách thao tác với linh kiện nhạy ESD (phóng tĩnh điện)
- Cách dùng transistor để tăng hệ số khuếch đại dòng điện
- Cách tính resistor đúng cho một LED

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p401_1.png)

**HÌNH MINH HỌA**

![](images/p402_1.png)

**HƯỚNG DẪN**

LƯU Ý! Dự án này dùng một linh kiện nhạy tĩnh điện, CMOS 555. Nếu bạn không dùng biện pháp bảo vệ như mô tả trong Tập 3, Chương 9, *ElectroStatic Discharge* (Phóng tĩnh điện), bạn có nguy cơ phá hủy nó.

Mạch trình bày ở thí nghiệm trước, *Mạch nháy LED đỏ thời gian dài, ít linh kiện nhất dùng CMOS 555* (CMOS 555 Long Duration Minimum Parts Red LED Flasher), có một nhược điểm lớn, đó là thiếu khả năng điều khiển dòng điện LED. Thí nghiệm này dùng cùng sơ đồ nguyên lý 555 cơ bản và thêm các tầng điều khiển dùng transistor để khắc phục điều này.

Các linh kiện dùng cho tầng điều khiển transistor này không quan trọng. Nó được thiết kế để tải TLC555 ở mức tối thiểu tuyệt đối mà vẫn bật Q2 hoàn toàn. Điều này quan trọng vì khi điện áp pin tiến gần 2V, khả năng điều khiển từ TLC555 giảm xuống giá trị tối thiểu. Transistor lưỡng cực có thể là những công tắc tốt.

Vì LED có thể sai khác nhau nhiều như vậy, R4 nên được tinh chỉnh để khớp với LED cụ thể được dùng. Dòng điện được giới hạn ở 18.5ma với 27Ω và Vf (điện áp sụt thuận của LED) 2.5V, một LED có Vf 2.1V sẽ tiêu thụ 33ma, và một LED có Vf 1.5 sẽ tiêu thụ 56ma. Mức sau là quá nhiều dòng điện, chưa kể điều đó sẽ ảnh hưởng thế nào đến tuổi thọ pin. Để khắc phục, hãy dùng 47Ω nếu Vf là 2.1V, và 75Ω nếu Vf là 1.5V, giả sử dòng điện mục tiêu là 20ma.

Bạn có thể đo Vf bằng cách dùng jumper vẽ màu đỏ trong hình minh họa, việc này sẽ làm LED sáng liên tục. Bạn có thể tính giá trị R4 bằng phương trình:

R4 = (3V-Vf) / 0.02A

Ở thí nghiệm trước đã nói rằng capacitor C2 kéo dài tuổi thọ pin. Một thí nghiệm thú vị là thỉnh thoảng tháo linh kiện này ra và xem điều gì xảy ra. Lúc đầu bạn sẽ nhận thấy LED mờ đi, và sau một hai tuần mạch sẽ ngừng hoạt động khi thiếu nó, rồi hoạt động lại sau vài giây khi lắp nó trở lại. Mạch nháy này sẽ hoạt động 3 tháng khi dùng pin alkaline AAA mới.

**NGUYÊN LÝ HOẠT ĐỘNG**

Bộ dao động CMOS 555 đã được giải thích đầy đủ ở thí nghiệm trước, vì vậy tầng điều khiển transistor sẽ là trọng tâm của phần giải thích này.

Tầng điều khiển transistor kết hợp các yếu tố của cấu hình collector chung ở Q1, cùng với cấu hình emitter chung ở Q2. Điều này cho phép điện trở vào rất cao trong khi vẫn cho phép Q2 bật hoàn toàn. Điện trở vào của transistor bằng β (hệ số khuếch đại) của transistor nhân với resistor emitter. Nếu Q1 có hệ số khuếch đại là 50 (một giá trị tối thiểu) thì tầng điều khiển tải TLC555 với hơn 100KΩ. Transistor có thể có hệ số khuếch đại sai khác lớn, ngay cả trong cùng một họ.

Khi Q1 bật, 1ma được gửi tới Q2. Như vậy là quá đủ để bật Q2 hoàn toàn, trạng thái được gọi là bão hòa. Q2 được dùng như một công tắc đơn giản cho LED.
