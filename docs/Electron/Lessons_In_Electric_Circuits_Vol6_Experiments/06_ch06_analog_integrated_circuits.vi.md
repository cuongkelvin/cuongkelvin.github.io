# Chương 6: MẠCH TÍCH HỢP ANALOG (ANALOG INTEGRATED CIRCUITS)

## 6.1 Giới thiệu

Mạch *analog* là các mạch xử lý tín hiệu được tự do biến đổi từ không đến toàn bộ điện áp nguồn. Điều này tương phản với mạch *digital*, vốn gần như chỉ dùng các tín hiệu ”tất cả hoặc không có gì”: điện áp bị giới hạn ở các giá trị không và toàn bộ điện áp nguồn, không có trạng thái hợp lệ nào ở giữa các giới hạn cực trị đó. Mạch analog thường được gọi là mạch *tuyến tính* (linear) để nhấn mạnh tính liên tục hợp lệ của dải tín hiệu vốn bị cấm trong mạch digital, nhưng đáng tiếc là nhãn này gây hiểu lầm. Chỉ vì một tín hiệu điện áp hay dòng điện được phép biến đổi liên tục giữa các cực trị không và toàn bộ điện áp nguồn không nhất thiết có nghĩa là mọi quan hệ toán học giữa các tín hiệu này đều tuyến tính theo nghĩa ”đường thẳng” (”straight-line”) hay ”tỷ lệ” của từ này. Như bạn sẽ thấy trong chương này, nhiều mạch được gọi là (so-called) ”tuyến tính” lại khá *phi* tuyến trong hành vi của chúng, hoặc do tất yếu vật lý hoặc do thiết kế.

Các mạch trong chương này dùng các linh kiện *IC*, hay *mạch tích hợp* (integrated circuit). Những linh kiện như vậy thực ra là các mạng linh kiện nối với nhau được chế tạo trên một tấm vật liệu bán dẫn duy nhất. Các mạch tích hợp cung cấp vô số chức năng được thiết kế sẵn (pre-engineered) có giá rất thấp, mang lại lợi ích cho học viên, người chơi điện tử và cả nhà thiết kế mạch chuyên nghiệp. Hầu hết mạch tích hợp cung cấp cùng chức năng như các mạch bán dẫn ”rời” với độ tin cậy cao hơn và chỉ bằng một phần nhỏ chi phí. Thông thường, việc lắp mạch bằng linh kiện rời (discrete-component) chỉ được ưa chuộng khi mức công suất tiêu tán quá cao để mạch tích hợp xử lý được.

Có lẽ mạch tích hợp analog linh hoạt và quan trọng nhất mà học viên cần nắm vững là *bộ khuếch đại thuật toán* (operational amplifier), hay *op-amp*. Về cơ bản không gì khác hơn là một bộ khuếch đại vi sai có hệ số khuếch đại điện áp rất cao, op-amps là ”ngựa thồ” của thế giới thiết kế analog. Bằng cách khéo léo áp dụng hồi tiếp từ đầu ra của op-amp về một hoặc nhiều đầu vào của nó, có thể có được rất nhiều hành vi khác nhau từ linh kiện duy nhất này. Có nhiều model op-amp khác nhau với giá rẻ, nhưng các mạch mô tả trong chương này sẽ chỉ dùng các model op-amp phổ biến dễ kiếm.

## 6.2 Bộ so sánh điện áp

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ khuếch đại thuật toán, khuyên dùng model 1458 hoặc 353 (lần lượt là Radio Shack catalog # 276-038 và 900-6298)
- Ba pin 6 volt
- Hai potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)
- Một resistor 330 Ω
- Một resistor 470 Ω

Thí nghiệm này chỉ cần một bộ khuếch đại thuật toán. Model 1458 và 353 đều là các op-amp ”kép” (”dual”), với hai mạch khuếch đại hoàn chỉnh nằm trong cùng một vỏ DIP 8 chân (8-pin). Tôi khuyên bạn mua và dùng op-amps ”kép” thay vì op-amps ”đơn” ngay cả khi một dự án chỉ cần một cái, vì chúng linh hoạt hơn (cùng một op-amp có thể dùng cho cả dự án chỉ cần một bộ khuếch đại lẫn dự án cần hai). Xét theo lợi ích của việc mua và trữ ít loại linh kiện nhất cho phòng thí nghiệm tại nhà, điều này là hợp lý.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng op-amp làm bộ so sánh

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p299_1.png)

**HÌNH MINH HỌA**

![](images/p300_1.png)

**HƯỚNG DẪN**

Mạch *bộ so sánh* (comparator) so sánh hai tín hiệu điện áp và xác định cái nào lớn hơn. Kết quả của phép so sánh này được chỉ thị bởi điện áp ra: nếu đầu ra của op-amp bão hòa theo chiều dương, đầu vào không đảo (+) có điện áp lớn hơn, hay dương hơn, đầu vào đảo (-), mọi điện áp đều đo so với đất. Nếu điện áp của op-amp gần với điện áp nguồn âm (trong trường hợp này là 0 volt, hay điện thế đất), điều đó có nghĩa là đầu vào đảo (-) được đặt điện áp lớn hơn đầu vào không đảo (+).

Hành vi này dễ hiểu hơn nhiều khi thử nghiệm với một mạch so sánh so với khi đọc mô tả bằng lời của ai đó. Trong thí nghiệm này, hai potentiometer cung cấp các điện áp biến đổi để op-amp so sánh. Trạng thái đầu ra của op-amp được chỉ thị trực quan bằng LED. Bằng cách chỉnh hai potentiometer và quan sát LED, người ta có thể dễ dàng hiểu chức năng của một mạch so sánh.

Để hiểu sâu hơn về hoạt động của mạch này, bạn có thể muốn nối một cặp voltmeter vào các cực vào của op-amp (cả hai voltmeter đều lấy đất làm tham chiếu) để có thể so sánh hai điện áp vào với nhau dưới dạng số, rồi so sánh các chỉ thị meter này với trạng thái LED:

![](images/p301_1.png)

Mạch so sánh được dùng rộng rãi để so sánh các đại lượng đo vật lý, miễn là các biến vật lý đó có thể được chuyển thành tín hiệu điện áp. Chẳng hạn, nếu một máy phát nhỏ được gắn vào bánh xe của máy đo gió để tạo ra một điện áp tỷ lệ với tốc độ gió, tín hiệu tốc độ gió đó có thể được so sánh với một điện áp ”điểm đặt” (”set-point”) bởi một op-amp để kích hoạt cảnh báo tốc độ gió cao:

![](images/p301_2.png)

## 6.3 Mạch theo điện áp chính xác

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ khuếch đại thuật toán, khuyên dùng model 1458 hoặc 353 (lần lượt là Radio Shack catalog # 276-038 và 900-6298)
- Ba pin 6 volt
- Một potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng op-amp làm mạch theo điện áp
- Mục đích của hồi tiếp âm
- Chiến lược troubleshooting (dò lỗi)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p302_1.png)

**HÌNH MINH HỌA**

![](images/p303_1.png)

**HƯỚNG DẪN**

Trong thí nghiệm op-amp trước, bộ khuếch đại được dùng ở chế độ ”vòng hở” (”open-loop”); tức là không có *hồi tiếp* (feedback) nào từ đầu ra về đầu vào. Như vậy, toàn bộ hệ số khuếch đại điện áp của bộ khuếch đại thuật toán được tận dụng, dẫn đến điện áp ra bão hòa với hầu như bất kỳ lượng điện áp vi sai nào đặt giữa hai cực vào. Điều này tốt nếu ta muốn hoạt động như bộ so sánh, nhưng nếu ta muốn op-amp hoạt động như một *bộ khuếch đại* thực sự, ta cần nó có hệ số khuếch đại điện áp kiểm soát được.

Vì ta không có điều kiện tháo rời mạch tích hợp của op-amp và thay đổi giá trị resistor để có hệ số khuếch đại điện áp nhỏ hơn, ta bị giới hạn ở các kết nối và linh kiện bên ngoài. Thực ra, điều này không phải là bất lợi như người ta có thể nghĩ, vì sự kết hợp giữa hệ số khuếch đại điện áp vòng hở (open-loop) cực cao với hồi tiếp cho phép ta dùng op-amp cho nhiều mục đích hơn rất nhiều, dễ dàng hơn nhiều so với khi ta chọn sửa đổi mạch bên trong của nó.

Nếu ta nối đầu ra của op-amp với đầu vào đảo (-) của nó, điện áp ra sẽ tìm đến bất kỳ mức nào cần thiết để cân bằng điện áp của đầu vào đảo với điện áp đặt vào đầu vào không đảo (+). Nếu kết nối hồi tiếp này là trực tiếp, như một đoạn dây thẳng, điện áp ra sẽ ”theo” chính xác điện áp của đầu vào không đảo. Không giống mạch *theo điện áp* (voltage follower) làm từ một transistor duy nhất (xem chương 5: Mạch bán dẫn rời), vốn xấp xỉ điện áp vào trong phạm vi vài phần mười volt, mạch theo điện áp này sẽ cho ra một điện áp chính xác tới mức chỉ lệch vài *microvolt* so với điện áp vào!

Hãy đo điện áp vào của mạch này bằng một voltmeter nối giữa cực vào không đảo (+) của op-amp và đất của mạch (phía âm của nguồn), và đo điện áp ra giữa cực ra của op-amp và đất của mạch. Hãy quan sát điện áp ra của op-amp theo điện áp vào khi bạn chỉnh potentiometer qua toàn bộ dải của nó.

Bạn có thể đo trực tiếp hiệu, hay *sai số*, giữa điện áp ra và điện áp vào bằng cách nối voltmeter giữa hai cực vào của op-amp. Trong phần lớn dải của potentiometer, điện áp sai số này sẽ gần như bằng không.

Hãy thử di chuyển potentiometer tới một trong các vị trí tận cùng của nó, hết cỡ theo chiều kim đồng hồ hoặc hết cỡ ngược chiều kim đồng hồ. Đo điện áp sai số, hoặc so sánh điện áp ra với điện áp vào. Bạn có nhận thấy điều gì bất thường không? Nếu bạn đang dùng op-amp model 1458 hoặc model 353 cho thí nghiệm này, bạn sẽ đo được một điện áp sai số đáng kể, tức là hiệu giữa đầu ra và đầu vào. Nhiều op-amps, kể cả các model được nêu, không thể ”đưa” điện áp ra của chúng đến đúng các mức điện áp nguồn đầy đủ (”rail”). Trong trường hợp này, các điện áp ”rail” lần lượt là +18 volt và 0 volt. Do những hạn chế trong mạch bên trong của 1458, điện áp ra của nó không thể đạt đúng các giới hạn cao và thấp này. Bạn có thể thấy nó chỉ có thể đến gần ”rail” nguồn trong phạm vi một hai volt. Đây là một hạn chế rất quan trọng cần hiểu khi thiết kế mạch dùng bộ khuếch đại thuật toán. Nếu thiết kế mạch đòi hỏi điện áp ra dao động đầy đủ từ rail đến rail (”rail-to-rail”), có thể chọn các model op-amp khác có khả năng này. Model 3130 là một op-amp như vậy.

Mạch theo điện áp chính xác hữu ích nếu tín hiệu điện áp cần khuếch đại không chịu được ”tải”; tức là nếu nó có trở kháng nguồn cao. Vì theo định nghĩa mạch theo điện áp có hệ số khuếch đại điện áp bằng 1, mục đích của nó không liên quan gì đến khuếch đại điện áp, mà là khuếch đại khả năng cung cấp *dòng điện* cho tải của một tín hiệu.

Mạch theo điện áp còn có một công dụng quan trọng khác cho người lắp mạch: chúng cho phép thử op-amp một cách tuyến tính đơn giản. Một trong những kỹ thuật troubleshooting (dò lỗi) mà tôi khuyên dùng là *đơn giản hóa và lắp lại*. Giả sử bạn đang lắp một mạch dùng một hoặc nhiều op-amps để thực hiện một chức năng nâng cao nào đó. Nếu một trong những op-amps đó có vẻ đang gây ra vấn đề và bạn nghi nó có thể bị hỏng, hãy thử nối lại (re-connecting) nó thành một mạch theo điện áp đơn giản và xem nó có hoạt động ở vai trò đó không. Một op-amp không hoạt động được như mạch theo điện áp chắc chắn sẽ không hoạt động được trong bất kỳ vai trò nào phức tạp hơn!

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p304_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Voltage follower
vinput 1 0
rbogus 1 0 1meg
e1 2 0 1 2 999meg
rload 2 0 10k
.dc vinput 5 5 1
.print dc v(1,0) v(2,0) v(1,2)
.end
```

Có thể mô phỏng một bộ khuếch đại thuật toán lý tưởng trong SPICE bằng một *nguồn điện áp phụ thuộc* (dependent voltage source) (`e1` trong netlist). Các nút ra được chỉ định trước (`2 0`), sau đó là hai nút vào, đầu vào không đảo trước (`1 2`). Hệ số khuếch đại vòng hở (Open-loop) được chỉ định sau cùng (`999meg`) trong dòng nguồn điện áp phụ thuộc.

Vì SPICE coi trở kháng vào của một nguồn phụ thuộc là vô cùng, phải đưa vào một lượng điện trở hữu hạn nào đó để tránh lỗi phân tích. Đây là mục đích của R<sub>bogus</sub>: tạo một đường DC xuống đất cho nguồn điện áp V<sub>input</sub>. Những điện trở ”giả” (”bogus”) như vậy nên lớn tùy ý. Trong mô phỏng này tôi chọn 1 MΩ làm giá trị R<sub>bogus</sub>.

Một resistor tải được đưa vào mạch cũng vì lý do tương tự: tạo một đường DC cho dòng điện ở đầu ra của nguồn điện áp phụ thuộc. Như bạn có thể thấy, SPICE không thích hở mạch!

## 6.4 Bộ khuếch đại không đảo

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ khuếch đại thuật toán, khuyên dùng model 1458 hoặc 353 (lần lượt là Radio Shack catalog # 276-038 và 900-6298)
- Ba pin 6 volt
- Hai potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng op-amp làm bộ khuếch đại đơn cực (single-ended)
- Dùng hồi tiếp âm có chia áp

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p306_1.png)

**HÌNH MINH HỌA**

![](images/p307_1.png)

**HƯỚNG DẪN**

Mạch này khác mạch theo điện áp chỉ ở một điểm: điện áp ra được ”đưa ngược” về đầu vào đảo (-) qua một potentiometer chia điện áp (voltage-dividing) thay vì được nối trực tiếp. Khi chỉ có một *phần* điện áp ra được đưa ngược về đầu vào đảo, op-amp sẽ cho ra một *bội số* tương ứng của điện áp cảm nhận được ở đầu vào không đảo (+) để giữ điện áp vi sai đầu vào gần bằng không. Nói cách khác, op-amp lúc này sẽ hoạt động như một bộ khuếch đại có hệ số khuếch đại điện áp điều khiển được, hệ số đó được thiết lập bởi vị trí của potentiometer hồi tiếp (R<sub>2</sub>).

Đặt R<sub>2</sub> ở khoảng vị trí giữa (mid-position). Điều này sẽ cho hệ số khuếch đại điện áp khoảng 2. Đo cả điện áp vào lẫn điện áp ra ở vài vị trí của potentiometer đầu vào R<sub>1</sub>. Di chuyển R<sub>2</sub> sang một vị trí khác và đo lại (re-take) điện áp ở vài vị trí của R<sub>1</sub>. Với bất kỳ vị trí R<sub>2</sub> nào, tỷ số giữa điện áp ra và điện áp vào phải như nhau.

Bạn cũng sẽ nhận thấy điện áp vào và điện áp ra luôn dương so với đất. Vì điện áp ra tăng theo chiều dương khi điện áp vào tăng dương, bộ khuếch đại này được gọi là *không đảo* (noninverting). Nếu điện áp ra và điện áp vào liên hệ với nhau theo kiểu nghịch đảo (tức là điện áp vào tăng dương dẫn đến đầu ra giảm dương hoặc tăng âm), thì bộ khuếch đại sẽ được biết đến là loại *đảo* (inverting).

Khả năng tận dụng op-amp theo cách này để tạo ra một bộ khuếch đại có hệ số khuếch đại điện áp điều khiển được khiến mạch này cực kỳ hữu ích. Sẽ cần nhiều công sức thiết kế và troubleshooting (dò lỗi) hơn hẳn để tạo ra một mạch tương tự dùng transistor rời.

Hãy thử chỉnh R<sub>2</sub> để có hệ số khuếch đại điện áp tối đa và tối thiểu. Hệ số khuếch đại điện áp *thấp nhất* có thể đạt được với cấu hình khuếch đại này là bao nhiêu? Bạn nghĩ tại sao lại như vậy?

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p308_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Noninverting amplifier
vinput 1 0
r2 3 2 5k
r1 2 0 5k
rbogus 1 0 1meg
e1 3 0 1 2 999meg
rload 3 0 10k
.dc vinput 5 5 1
.print dc v(1,0) v(3,0)
.end
```

Với R<sub>1</sub> và R<sub>2</sub> cùng được đặt bằng 5 kΩ trong mô phỏng, nó mô phỏng potentiometer hồi tiếp của mạch thực ở vị trí giữa (mid-position) (50%). Để mô phỏng potentiometer ở vị trí 75%, hãy đặt R<sub>2</sub> bằng 7.5 kΩ và R<sub>1</sub> bằng 2.5 kΩ.

## 6.5 Voltmeter trở kháng cao (High-impedance)

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ khuếch đại thuật toán, khuyên dùng model TL082 (Radio Shack catalog # 276-1715)
- Bộ khuếch đại thuật toán, khuyên dùng model LM1458 (Radio Shack catalog # 276-038)
- Bốn pin 6 volt
- Một cơ cấu meter, dòng điện lệch hết thang (full-scale) 1 mA (Radio Shack catalog #22-410)
- Resistor chính xác 15 kΩ
- Bốn resistor 1 MΩ

Cơ cấu meter 1 mA do Radio Shack bán được quảng cáo là một meter 0-15 VDC, nhưng thực ra là một cơ cấu 1 mA được bán kèm một resistor thang đo (multiplier) 15 kΩ dung sai +/- 1%. Nếu bạn mua cơ cấu meter Radio Shack này, bạn có thể dùng resistor 15 kΩ kèm theo làm resistor được nêu trong danh sách linh kiện.

Thí nghiệm meter này dựa trên một op-amp đầu vào JFET (JFET-input) như TL082. Còn op-amp kia (model 1458) được dùng trong thí nghiệm này để minh họa việc không bị latch-up: một vấn đề cố hữu của TL082.

Bạn không cần resistor 1 MΩ *chính xác*. Bất kỳ resistor có điện trở rất cao nào cũng đủ dùng.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Hiệu ứng tải của voltmeter: nguyên nhân và cách khắc phục
- Cách làm một voltmeter trở kháng cao (high-impedance) dùng op-amp
- Hiện tượng ”latch-up” của op-amp là gì và cách tránh nó

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p310_1.png)

**HÌNH MINH HỌA**

![](images/p310_2.png)

**HƯỚNG DẪN**

Một voltmeter lý tưởng có trở kháng vào vô cùng, nghĩa là nó không lấy dòng điện nào từ mạch đang thử. Như vậy, sẽ không có ”tác động” nào lên mạch khi điện áp đang được đo. Voltmeter lấy càng nhiều dòng điện từ mạch đang thử, điện áp đo được càng bị ”sụt” do hiệu ứng tải của meter, giống như một đồng hồ đo áp suất lốp (tire-pressure) xả khí ra khỏi chiếc lốp đang được đo: khí xả ra khỏi lốp càng nhiều thì áp suất lốp càng bị tác động trong quá trình đo. Hiệu ứng tải này rõ rệt hơn với các mạch có điện trở cao, như mạch chia điện áp làm từ các resistor 1 MΩ trong sơ đồ nguyên lý.

Nếu bạn làm một voltmeter thang 0-15 volt đơn giản bằng cách nối cơ cấu meter 1 mA nối tiếp với resistor chính xác 15 kΩ, và thử dùng voltmeter này để đo điện áp tại TP1, TP2, hoặc TP3 (so với đất), bạn sẽ gặp sai số đo *nghiêm trọng* do ”tác động” của meter gây ra:

![](images/p311_1.png)

Hãy thử dùng cơ cấu meter và resistor 15 kΩ như hình để đo ba điện áp này. Meter đọc sai cao lên hay sai thấp xuống? Bạn nghĩ tại sao lại như vậy?

Nếu ta tăng trở kháng vào của meter, ta sẽ giảm dòng điện mà nó lấy hay ”tải” lên mạch đang thử và do đó cải thiện độ chính xác đo của nó. Một op-amp có đầu vào trở kháng cao (high-impedance) (dùng tầng vào transistor JFET thay vì tầng vào BJT) hoạt động tốt cho ứng dụng này.

Lưu ý rằng cơ cấu meter là một phần của vòng hồi tiếp của op-amp từ đầu ra về đầu vào đảo. Mạch này điều khiển cơ cấu meter bằng một dòng điện tỷ lệ với điện áp đặt vào đầu vào không đảo (+), dòng điện cần thiết được cung cấp trực tiếp từ pin qua các chân nguồn của op-amp, không phải từ mạch đang thử qua que đo. Thang đo của meter được đặt bởi resistor nối đầu vào đảo (-) xuống đất.

Hãy lắp mạch meter dùng op-amp như hình và đo lại (re-take) điện áp tại TP1, TP2, và TP3. Lần này bạn sẽ thành công hơn nhiều, với cơ cấu meter đo chính xác các điện áp này (lần lượt xấp xỉ 3, 6, và 9 volt).

Bạn có thể chứng kiến độ nhạy cực cao của voltmeter này bằng cách chạm vào que đo bằng một tay và cực dương nhất của pin bằng tay kia. Để ý cách bạn có thể đẩy kim lên trên thang đo chỉ bằng cách đo điện áp pin qua điện trở cơ thể của bạn: một việc không thể làm được với mạch voltmeter ban đầu không có khuếch đại. Nếu bạn chạm que đo xuống đất, meter sẽ đọc đúng 0 volt.

Sau khi đã chứng minh mạch này hoạt động, hãy sửa nó bằng cách đổi nguồn từ kép (dual) sang đơn (split). Việc này đòi hỏi tháo kết nối đất điểm giữa (center-tap) giữa pin thứ 2 và thứ 3, và thay vào đó nối đất cực âm ngoài cùng của dãy pin:

![](images/p312_1.png)

Sự thay đổi nguồn này làm tăng điện áp tại TP1, TP2, và TP3 lần lượt lên 6, 12, và 18 volt. Với resistor thang đo 15 kΩ và cơ cấu meter 1 mA, đo 18 volt sẽ làm kim meter hơi ”kịch” thang, nhưng bạn vẫn đo được các điểm đo 6 và 12 volt bình thường.

Hãy thử chạm que đo của meter xuống đất. Việc này *lẽ ra* phải đưa kim meter về đúng 0 volt như trước, nhưng nó sẽ không như vậy! Điều đang xảy ra ở đây là một hiện tượng của op-amp gọi là *latch-up* (chốt): khi đầu ra op-amp bị đẩy lên một điện áp dương khi điện áp đồng pha (common-mode) đầu vào vượt quá giới hạn cho phép. Trong trường hợp này, cũng như với nhiều op-amps đầu vào JFET (JFET-input), không đầu vào nào được phép đến gần điện áp rail nguồn nào. Với nguồn đơn, rail nguồn âm của op-amp ở điện thế đất (0 volt), nên nối đất que đo sẽ đưa đầu vào không đảo (+) đến đúng điện áp rail đó. Điều này không tốt cho một op-amp JFET, và đẩy đầu ra lên dương mạnh, dù có vẻ như lẽ ra không phải như vậy, dựa trên cách op-amps được cho là hoạt động.

Khi op-amp chạy bằng nguồn ”kép” (+12/-12 volt, thay vì nguồn ”đơn” +24 volt), rail nguồn âm cách đất (0 volt) 12 volt, nên nối đất que đo không vi phạm giới hạn điện áp đồng pha (common-mode) của op-amp. Tuy nhiên, với nguồn ”đơn” +24 volt, ta gặp vấn đề. Lưu ý rằng một số op-amps không bị ”chốt” (”latch-up”) theo kiểu model TL082 bị. Bạn có thể thay TL082 bằng một op-amp LM1458, vốn tương thích từng chân (pin-for-pin) (không cần thay đổi đi dây trên breadboard). Model 1458 sẽ không bị ”latch-up” khi que đo được nối đất, dù bạn vẫn có thể nhận được số đọc meter sai khi điện áp đo đúng bằng rail nguồn âm. Theo quy tắc chung, bạn luôn nên bảo đảm các điện áp rail nguồn của op-amp vượt quá các điện áp vào dự kiến.

## 6.6 Mạch tích phân

**LINH KIỆN VÀ VẬT LIỆU**

- Bốn pin 6 volt
- Bộ khuếch đại thuật toán, khuyên dùng model 1458 (Radio Shack catalog # 276-038)
- Một potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Hai capacitor, mỗi cái 0.1 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-135)
- Hai resistor 100 kΩ
- Ba resistor 1 MΩ

Hầu như bất kỳ model bộ khuếch đại thuật toán nào cũng hoạt động tốt cho thí nghiệm mạch tích phân này, nhưng tôi chỉ định model 1458 thay vì 353 vì 1458 có dòng phân cực đầu vào lớn hơn nhiều. Thông thường, dòng phân cực đầu vào lớn là một đặc tính xấu đối với op-amp trong mạch khuếch đại DC chính xác (và đặc biệt là mạch tích phân!). Tuy nhiên, tôi muốn dòng phân cực lớn để tác hại của nó được phóng đại, và để bạn học được một phương pháp chống lại tác hại đó.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Phương pháp giới hạn độ rộng dải của potentiometer
- Mục đích của mạch tích phân
- Cách bù dòng phân cực của op-amp

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p313_1.png)

**HÌNH MINH HỌA**

![](images/p314_1.png)

**HƯỚNG DẪN**

Như bạn có thể thấy từ sơ đồ nguyên lý, potentiometer được nối vào các ”rail” của nguồn qua các resistor 100 kΩ, mỗi đầu một cái. Điều này để giới hạn độ rộng dải của potentiometer, sao cho xoay hết hành trình chỉ tạo ra một dải điện áp vào khá nhỏ cho op-amp xử lý. Ở một đầu hành trình của potentiometer, một điện áp khoảng 0.5 volt (so với điểm đất ở giữa dãy pin nối tiếp) sẽ được tạo ra tại con trượt potentiometer. Ở đầu hành trình kia, một điện áp khoảng -0.5 volt sẽ được tạo ra. Khi potentiometer được đặt chính giữa (dead-center), điện áp con trượt sẽ đo được không volt.

Nối một voltmeter giữa cực ra của op-amp và điểm đất của mạch. Di chuyển núm potentiometer từ từ trong khi theo dõi điện áp ra. Điện áp ra sẽ *thay đổi* với tốc độ được thiết lập bởi độ lệch của potentiometer khỏi vị trí không (giữa). Dùng thuật ngữ giải tích, ta sẽ nói điện áp ra biểu diễn *tích phân* (theo thời gian) của hàm điện áp vào. Tức là, mức điện áp vào thiết lập *tốc độ biến thiên theo thời gian* của điện áp ra. Điều này chính xác ngược lại với *vi phân*, trong đó *đạo hàm* của một tín hiệu hay hàm số là tốc độ biến thiên tức thời của nó.

Nếu bạn có hai voltmeter, bạn có thể dễ dàng thấy quan hệ này giữa điện áp vào và *tốc độ biến thiên điện áp* ra bằng cách đo điện áp con trượt (giữa con trượt potentiometer và đất) bằng một meter và điện áp ra (giữa cực ra của op-amp và đất) bằng meter kia. Chỉnh potentiometer để cho không volt sẽ dẫn đến tốc độ biến thiên (rate-of-change) điện áp ra chậm nhất. Ngược lại, điện áp đưa vào mạch này càng lớn, điện áp ra của nó sẽ thay đổi, hay ”dốc lên”, càng nhanh.

Hãy thử nối capacitor 0.1 µF thứ hai song song với cái thứ nhất. Việc này sẽ tăng gấp đôi lượng điện dung trong vòng hồi tiếp của op-amp. Điều này ảnh hưởng gì đến tốc độ tích phân của mạch với bất kỳ vị trí potentiometer nào?

Hãy thử nối thêm một resistor 1 MΩ song song với resistor vào (resistor nối con trượt potentiometer với cực đảo của op-amp). Việc này sẽ giảm một nửa điện trở vào của mạch tích phân. Điều này ảnh hưởng gì đến tốc độ tích phân của mạch?

Mạch tích phân là một trong những chức năng ”khối xây dựng” (”building-block”) cơ bản của máy tính analog. Bằng cách nối các mạch tích phân với các bộ khuếch đại, bộ cộng, và potentiometer (bộ chia), hầu như bất kỳ phương trình vi phân nào cũng có thể được mô hình hóa, và lời giải có được bằng cách đo các điện áp tạo ra tại các điểm khác nhau trong mạng mạch. Vì phương trình vi phân mô tả rất nhiều quá trình vật lý, máy tính analog hữu ích như các bộ mô phỏng. Trước khi máy tính digital hiện đại ra đời, các kỹ sư dùng máy tính analog để mô phỏng các quá trình như rung động máy móc, quỹ đạo tên lửa, và đáp ứng của hệ thống điều khiển. Dù máy tính analog bị coi là lỗi thời theo tiêu chuẩn hiện đại, các linh kiện cấu thành chúng vẫn là công cụ học tập tốt cho các khái niệm giải tích.

Di chuyển potentiometer cho đến khi điện áp ra của op-amp gần bằng không nhất có thể, và di chuyển chậm nhất có thể. Tháo đầu vào của mạch tích phân khỏi chân con trượt của potentiometer và thay vào đó nối nó xuống đất, như thế này:

![](images/p315_1.png)

![](images/p316_1.png)

Đặt điện áp đúng bằng không vào đầu vào của một mạch tích phân lẽ ra, về lý tưởng, phải làm tốc độ biến thiên (rate-of-change) điện áp ra bằng không. Khi bạn thực hiện thay đổi này cho mạch, bạn sẽ nhận thấy điện áp ra giữ ở một mức không đổi hoặc thay đổi rất chậm.

Với đầu vào mạch tích phân vẫn nối tắt xuống đất, hãy nối tắt qua resistor 1 MΩ nối đầu vào không đảo (+) của op-amp xuống đất. Lẽ ra không cần resistor này trong một mạch op-amp lý tưởng, vì vậy bằng cách nối tắt qua nó, ta sẽ thấy nó đảm nhận chức năng gì trong mạch op-amp rất *thực* này:

![](images/p317_1.png)

Ngay khi resistor ”nối đất” bị nối tắt bằng một dây jumper, điện áp ra của op-amp sẽ bắt đầu thay đổi, hay trôi. Lý tưởng thì điều này không được xảy ra, vì mạch tích phân vẫn có tín hiệu vào bằng không volt. Tuy nhiên, các bộ khuếch đại thuật toán thực có một lượng dòng điện rất nhỏ đi vào mỗi cực vào, gọi là *dòng phân cực* (bias current). Các dòng phân cực này sẽ gây sụt áp trên mọi điện trở trên đường đi của chúng. Vì resistor vào 1 MΩ dẫn một lượng dòng phân cực nào đó bất kể độ lớn tín hiệu vào, nó sẽ gây sụt áp trên hai đầu của nó do dòng phân cực, từ đó làm ”lệch” lượng điện áp tín hiệu thấy được tại cực đảo của op-amp. Nếu đầu vào kia (không đảo) được nối trực tiếp xuống đất như ta đã làm ở đây, điện áp ”lệch” (”offset”) này do điện áp sụt sinh ra bởi dòng phân cực sẽ khiến mạch tích phân từ từ ”tích phân” như thể nó đang nhận một tín hiệu vào rất nhỏ.

Resistor ”nối đất” được biết đến nhiều hơn với tên *resistor bù* (compensating resistor), vì nó có tác dụng bù sai số điện áp do dòng phân cực gây ra. Vì các dòng phân cực qua mỗi cực vào của op-amp xấp xỉ bằng nhau, một lượng điện trở bằng nhau đặt trên đường đi của mỗi dòng phân cực sẽ tạo ra điện áp sụt xấp xỉ như nhau. Các điện áp sụt bằng nhau thấy được tại hai đầu vào bổ sung của op-amp triệt tiêu lẫn nhau, do đó triệt tiêu sai số lẽ ra do dòng phân cực gây ra.

Hãy tháo dây jumper nối tắt qua resistor bù và để ý cách đầu ra op-amp trở về trạng thái tương đối ổn định. Nó có thể vẫn còn trôi chút ít, nhiều khả năng là do sai số *điện áp phân cực* (bias voltage) trong chính op-amp, nhưng đó lại là một chủ đề hoàn toàn khác!

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p318_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
DC integrator
vinput 1 0 dc 0.05
r1 1 2 1meg
c1 2 3 0.1u ic=0
e1 3 0 0 2 999k
.tran 1 30 uic
.plot tran v(1,0) v(3,0)
.end
```

## 6.7 Bộ dao động âm tần dùng 555

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6 volt
- Một capacitor, 0.1 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-135)
- Một IC định thời 555 (Radio Shack catalog # 276-1723)
- Hai diode phát quang (light-emitting) (Radio Shack catalog # 276-026 hoặc tương đương)
- Một resistor 1 MΩ
- Một resistor 100 kΩ
- Hai resistor 510 Ω
- Bộ dò âm thanh có tai nghe
- Oscilloscope (khuyên dùng, nhưng không bắt buộc)

Một oscilloscope sẽ hữu ích trong việc phân tích các dạng sóng do mạch này tạo ra, nhưng không thiết yếu. Bộ dò âm thanh là một thiết bị đo rất hữu ích cho thí nghiệm này, nhất là nếu bạn không có oscilloscope.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng bộ định thời 555 làm astable multivibrator (đa hài phi ổn)
- Kiến thức thực dụng về chu kỳ nhiệm vụ (duty cycle)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p319_1.png)

**HÌNH MINH HỌA**

![](images/p320_1.png)

**HƯỚNG DẪN**

Mạch tích hợp ”555” là một bộ định thời đa dụng (general-purpose) hữu ích cho nhiều chức năng. Trong thí nghiệm này, ta khám phá việc dùng nó làm astable multivibrator (đa hài phi ổn), hay bộ dao động. Khi được nối với một capacitor và hai resistor như hình, nó sẽ dao động tự do, bật tắt các LED bằng một điện áp ra dạng sóng vuông (square-wave).

Mạch này hoạt động theo nguyên lý nạp và xả luân phiên một capacitor. 555 bắt đầu xả capacitor bằng cách nối đất cực `Disch` khi điện áp do cực `Thresh` phát hiện vượt quá 2/3 điện áp nguồn (V<sub>cc</sub>). Nó ngừng xả capacitor khi điện áp do cực `Trig` phát hiện giảm xuống dưới 1/3 điện áp nguồn. Vì vậy, khi cả hai cực `Thresh` và `Trig` được nối vào cực dương của capacitor, điện áp capacitor sẽ dao động giữa 1/3 và 2/3 điện áp nguồn theo dạng ”răng cưa”.

Trong chu kỳ nạp, capacitor nhận dòng điện nạp qua tổ hợp nối tiếp của resistor 1 MΩ và 100 kΩ. Ngay khi cực `Disch` trên bộ định thời 555 xuống điện thế đất (một transistor bên trong 555 nối giữa cực đó và đất bật lên), dòng điện xả của capacitor chỉ phải đi qua resistor 100 kΩ. Kết quả là hằng số thời gian RC khi nạp dài hơn nhiều so với khi xả, dẫn đến thời gian nạp vượt xa thời gian xả.

Cực `Out` của 555 tạo ra một tín hiệu điện áp dạng sóng vuông (square-wave) ở mức ”cao” (gần V<sub>cc</sub>) khi capacitor đang nạp, và ở mức ”thấp” (gần 0 volt) khi capacitor đang xả. Tín hiệu điện áp cao/thấp luân phiên này điều khiển hai LED theo các chế độ ngược nhau: khi một cái sáng, cái kia sẽ tắt. Vì thời gian nạp và xả của capacitor không bằng nhau, thời gian ”cao” và ”thấp” của dạng sóng vuông (square-wave) ở đầu ra cũng sẽ không bằng nhau. Điều này có thể thấy được qua độ sáng tương đối của hai LED: một cái sẽ sáng hơn nhiều so với cái kia, vì nó sáng trong khoảng thời gian dài hơn trong mỗi chu kỳ.

Sự bằng nhau hay không bằng nhau giữa thời gian ”cao” và ”thấp” của một sóng vuông được biểu thị bằng *chu kỳ nhiệm vụ* (duty cycle) của sóng đó. Một sóng vuông có chu kỳ nhiệm vụ 50% là hoàn toàn đối xứng: thời gian ”cao” của nó đúng bằng thời gian ”thấp”. Một sóng vuông ”cao” 10% thời gian và ”thấp” 90% thời gian được gọi là có chu kỳ nhiệm vụ 10%. Trong mạch này, dạng sóng ra có thời gian ”cao” vượt quá thời gian ”thấp”, dẫn đến chu kỳ nhiệm vụ lớn hơn 50%.

Hãy dùng bộ dò âm thanh (hoặc oscilloscope) để khảo sát các dạng sóng điện áp khác nhau do mạch này tạo ra. Thử các giá trị resistor và/hoặc giá trị capacitor khác nhau để xem chúng ảnh hưởng thế nào đến tần số ra hoặc thời gian nạp/xả.

## 6.8 Bộ tạo sóng dốc dùng 555

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6 volt
- Một capacitor, điện phân 470 µF, 35 WVDC (Radio Shack catalog # 272-1030 hoặc tương đương)
- Một capacitor, 0.1 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-135)
- Một IC định thời 555 (Radio Shack catalog # 276-1723)
- Hai transistor PNP – khuyên dùng model 2N2907 hoặc 2N3906 (Radio Shack catalog # 276-1604 là một gói mười lăm transistor PNP, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai diode phát quang (light-emitting) (Radio Shack catalog # 276-026 hoặc tương đương)
- Một resistor 100 kΩ
- Một resistor 47 kΩ
- Hai resistor 510 Ω
- Bộ dò âm thanh có tai nghe

Điện áp định mức của capacitor 470 µF không quan trọng, miễn là nó vượt xa điện áp nguồn tối đa. Trong mạch cụ thể này, điện áp tối đa đó là 12 volt. Hãy nhớ nối capacitor này vào mạch đúng cách, tôn trọng cực tính!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 13: ”Capacitor (Capacitors)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng bộ định thời 555 làm astable multivibrator (đa hài phi ổn)
- Một ứng dụng thực tế của mạch gương dòng điện
- Hiểu quan hệ giữa dòng điện capacitor và tốc độ biến thiên (rate-of-change) điện áp capacitor

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p323_1.png)

**HÌNH MINH HỌA**

![](images/p323_2.png)

**HƯỚNG DẪN**

Một lần nữa, ta dùng IC định thời 555 làm astable multivibrator (đa hài phi ổn), hay bộ dao động. Tuy nhiên, lần này ta sẽ so sánh hoạt động của nó ở hai chế độ nạp capacitor (capacitor-charging) khác nhau: RC truyền thống và dòng điện không đổi (constant-current).

Nối điểm đo #1 (TP1) với điểm đo #3 (TP3) bằng một dây jumper. Việc này cho phép capacitor nạp qua một resistor 47 kΩ. Khi capacitor đã đạt 2/3 điện áp nguồn, bộ định thời 555 chuyển sang chế độ ”xả” và xả capacitor xuống mức 1/3 điện áp nguồn gần như ngay lập tức. Chu kỳ nạp bắt đầu lại tại thời điểm này. Đo điện áp trực tiếp trên capacitor bằng voltmeter (nên dùng voltmeter digital), và ghi nhận tốc độ nạp của capacitor theo thời gian. Nó sẽ tăng nhanh lúc đầu, rồi chậm dần khi tiến tới 2/3 điện áp nguồn, đúng như bạn mong đợi ở một mạch nạp RC.

Tháo dây jumper khỏi TP3, và nối lại (re-connect) nó vào TP2. Việc này cho phép capacitor được nạp qua nhánh dòng điện được điều khiển (controlled-current) của một mạch gương dòng điện tạo bởi hai transistor PNP. Đo lại điện áp trực tiếp trên capacitor, ghi nhận khác biệt về tốc độ nạp theo thời gian so với cấu hình mạch trước.

Khi nối TP1 với TP2, capacitor nhận một dòng điện nạp gần như không đổi. Dòng điện nạp capacitor không đổi cho ra một đường cong điện áp tuyến tính, như phương trình i = C(de/dt) mô tả. Nếu dòng điện của capacitor không đổi, tốc độ biến thiên (rate-of-change) điện áp theo thời gian của nó cũng sẽ không đổi. Kết quả là một dạng sóng ”dốc” (”ramp”) thay vì một dạng sóng ”răng cưa”:

![](images/p324_1.png)

Có thể đo trực tiếp dòng điện nạp của capacitor bằng cách thay dây jumper bằng một ammeter. Ammeter sẽ cần được đặt để đo dòng điện trong khoảng hàng trăm microamp (phần mười milliamp). Khi nối giữa TP1 và TP3, bạn sẽ thấy một dòng điện bắt đầu ở giá trị tương đối cao ở đầu chu kỳ nạp, và giảm dần về cuối. Tuy nhiên, khi nối giữa TP1 và TP2, dòng điện sẽ ổn định hơn nhiều.

Ở thời điểm này, một thí nghiệm thú vị là thay đổi nhiệt độ của một trong hai transistor gương dòng điện bằng cách chạm ngón tay vào nó. Khi transistor ấm lên, nó sẽ dẫn nhiều dòng điện collector hơn với cùng điện áp base-emitter. Nếu chạm vào transistor *điều khiển* (cái nối với resistor 100 kΩ), dòng điện giảm. Nếu chạm vào transistor *được điều khiển*, dòng điện tăng. Để gương dòng điện hoạt động ổn định nhất, hai transistor nên được dán chặt với nhau để nhiệt độ của chúng không bao giờ chênh lệch đáng kể.

Mạch này hoạt động tốt ở tần số cao không kém ở tần số thấp. Hãy thay capacitor 470 µF bằng một capacitor 0.1 µF, và dùng bộ dò âm thanh để cảm nhận dạng sóng điện áp tại cực ra của 555. Bộ dò sẽ phát ra một âm thanh dễ nghe. Lúc này điện áp của capacitor sẽ thay đổi quá nhanh để quan sát bằng voltmeter ở chế độ DC, nhưng ta vẫn có thể đo dòng điện capacitor bằng ammeter.

Với ammeter nối giữa TP1 và TP3 (chế độ RC), hãy đo cả microamp DC lẫn microamp AC. Ghi lại các con số dòng điện này ra giấy. Bây giờ, nối ammeter giữa TP1 và TP2 (chế độ dòng điện không đổi (constant-current)). Đo cả microamp DC lẫn microamp AC, ghi nhận mọi khác biệt về số đọc dòng điện giữa cấu hình mạch này và cấu hình trước. Đo dòng điện AC bên cạnh dòng điện DC là một cách dễ dàng để xác định cấu hình mạch nào cho dòng điện nạp ổn định nhất. Nếu mạch gương dòng điện hoàn hảo – dòng điện nạp capacitor tuyệt đối không đổi – meter sẽ đo được dòng điện AC bằng không.

## 6.9 Bộ điều khiển công suất PWM

**LINH KIỆN VÀ VẬT LIỆU**

- Bốn pin 6 volt
- Một capacitor, điện phân 100 µF, 35 WVDC (Radio Shack catalog # 272-1028 hoặc tương đương)
- Một capacitor, 0.1 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-135)
- Một IC định thời 555 (Radio Shack catalog # 276-1723)
- Bộ khuếch đại thuật toán kép, khuyên dùng model 1458 (Radio Shack catalog # 276-038)
- Một transistor công suất NPN – (Radio Shack catalog # 276-2041 hoặc tương đương)
- Ba diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Một potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một resistor 33 kΩ
- Bóng đèn hậu ô tô (tail-light) 12 volt
- Bộ dò âm thanh có tai nghe

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng bộ định thời 555 làm astable multivibrator (đa hài phi ổn)
- Cách dùng op-amp làm bộ so sánh
- Cách dùng diode để sụt bớt điện áp DC không mong muốn
- Cách điều khiển công suất cấp cho tải bằng điều chế độ rộng xung (pulse-width modulation)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p325_1.png)

**HÌNH MINH HỌA**

![](images/p326_1.png)

**HƯỚNG DẪN**

Mạch này dùng một bộ định thời 555 để tạo ra một dạng sóng điện áp răng cưa trên một capacitor, rồi so sánh tín hiệu đó với một điện áp ổn định do potentiometer cung cấp, dùng một op-amp làm bộ so sánh. Việc so sánh hai tín hiệu điện áp này tạo ra một đầu ra dạng sóng vuông (square-wave) từ op-amp, với chu kỳ nhiệm vụ thay đổi theo vị trí của potentiometer. Tín hiệu có chu kỳ nhiệm vụ thay đổi này sau đó điều khiển cực base của một transistor công suất, đóng ngắt dòng điện qua tải. Tần số dao động của 555 cao hơn nhiều so với khả năng biến đổi nhiệt theo chu kỳ (nóng lên và nguội đi) của sợi đốt bóng đèn, vì vậy mọi thay đổi về chu kỳ nhiệm vụ, hay *độ rộng xung* (pulse width), đều có tác dụng điều khiển tổng công suất mà tải tiêu tán theo thời gian.

![](images/p327_1.png)

Điều khiển công suất điện qua một tải bằng cách bật tắt nó nhanh, và thay đổi thời gian ”bật”, được gọi là *điều chế độ rộng xung* (pulse-width modulation), hay *PWM*. Đây là một phương tiện điều khiển công suất điện rất hiệu quả vì phần tử điều khiển (transistor công suất) tiêu tán tương đối ít công suất khi bật tắt, nhất là khi so với công suất bị lãng phí do một rheostat tiêu tán trong tình huống tương tự. Khi transistor ở trạng thái ngắt (cutoff), công suất tiêu tán của nó bằng không vì không có dòng điện chạy qua nó. Khi transistor bão hòa, công suất tiêu tán của nó rất thấp vì có rất ít điện áp sụt giữa collector và emitter trong khi nó đang dẫn dòng điện.

PWM là một khái niệm dễ hiểu qua thử nghiệm hơn là qua đọc. Sẽ thật hay nếu quan sát được điện áp capacitor, điện áp potentiometer, và dạng sóng ra của op-amp trên cùng một oscilloscope (ba tia (triple-trace)) để thấy chúng liên hệ với nhau và với công suất tải ra sao. Tuy nhiên, hầu hết chúng ta không có oscilloscope ba tia (triple-trace), càng không nói đến bất kỳ oscilloscope nào, vì vậy một phương pháp thay thế là làm chậm bộ dao động 555 đủ để có thể so sánh ba điện áp bằng một voltmeter DC đơn giản. Hãy thay capacitor 0.1 µF bằng một cái 100 µF hoặc lớn hơn. Việc này sẽ làm chậm tần số dao động đi ít nhất một nghìn lần, cho phép bạn đo điện áp capacitor tăng *từ từ* theo thời gian, và đầu ra op-amp chuyển từ ”cao” sang ”thấp” khi điện áp capacitor trở nên lớn hơn điện áp potentiometer. Với tần số dao động chậm như vậy, công suất tải sẽ không được phân chia tỷ lệ như trước. Thay vào đó, bóng đèn sẽ bật tắt theo những khoảng thời gian đều đặn. Cứ thoải mái thử nghiệm với các giá trị capacitor hoặc resistor khác để tăng tốc dao động đủ để bóng đèn không bao giờ bật hoặc tắt hoàn toàn, mà được ”điều tiết” bởi các xung bật-tắt (on-and-off) nhanh của transistor.

Khi xem sơ đồ nguyên lý, bạn sẽ để ý thấy *hai* bộ khuếch đại thuật toán nối song song. Điều này được làm để cung cấp dòng điện ra tối đa cho cực base của transistor công suất. Một op-amp duy nhất (một nửa (one-half) của IC 1458) có thể không cung cấp đủ dòng điện ra để đưa transistor vào bão hòa, vì vậy hai op-amps được dùng song song. Chỉ nên làm vậy nếu các op-amps đang xét được bảo vệ quá tải (overload-protected), mà dòng op-amps 1458 thì có. Nếu không, có khả năng (dù khó xảy ra) một op-amp bật trước cái kia, và gây hư hỏng do hai đầu ra ngắn mạch (short-circuiting) lẫn nhau (một cái đẩy lên ”cao” và cái kia đẩy xuống ”thấp” cùng lúc). Khả năng bảo vệ ngắn mạch (short-circuit) cố hữu của 1458 cho phép điều khiển trực tiếp cực base của transistor công suất mà không cần resistor giới hạn dòng điện (current-limiting).

Ba diode nối tiếp nối các đầu ra của op-amps với cực base của transistor có mặt để sụt bớt điện áp và bảo đảm transistor rơi vào trạng thái ngắt khi các đầu ra op-amp xuống ”thấp”. Vì op-amp 1458 không thể đưa điện áp ra của nó xuống tận điện thế đất, mà chỉ tới khoảng 2 volt trên đất, một kết nối trực tiếp từ op-amp tới transistor sẽ khiến transistor không bao giờ tắt hoàn toàn. Thêm ba diode silicon nối tiếp làm sụt xấp xỉ 2.1 volt (0.7 volt nhân 3) để bảo đảm điện áp tại cực base của transistor là tối thiểu khi các đầu ra op-amp xuống ”thấp”.

Thật thú vị khi nghe tín hiệu ra của op-amp qua bộ dò âm thanh trong khi potentiometer được chỉnh qua toàn bộ hành trình. Chỉnh potentiometer không ảnh hưởng đến tần số tín hiệu, nhưng ảnh hưởng mạnh đến chu kỳ nhiệm vụ. Hãy để ý sự khác biệt về chất lượng âm, hay *âm sắc* (timbre), khi potentiometer thay đổi chu kỳ nhiệm vụ từ 0% đến 50% đến 100%. Thay đổi chu kỳ nhiệm vụ có tác dụng thay đổi thành phần hài của dạng sóng, khiến âm thanh nghe khác đi.

Bạn có thể nhận thấy một nét độc đáo riêng của âm thanh nghe qua tai nghe của bộ dò khi potentiometer ở vị trí giữa (chu kỳ nhiệm vụ 50% – công suất tải 50%), so với một kiểu tương tự về âm thanh ở ngay trên hoặc dưới chu kỳ nhiệm vụ 50%. Điều này là do sự vắng mặt hay có mặt của các hài bậc chẵn (even-numbered). Bất kỳ dạng sóng nào đối xứng phía trên và phía dưới đường tâm của nó, như sóng vuông có chu kỳ nhiệm vụ 50%, đều *không* chứa hài bậc chẵn (even-numbered) nào, chỉ có bậc lẻ (odd-numbered). Nếu chu kỳ nhiệm vụ dưới hoặc trên 50%, dạng sóng sẽ *không* có tính đối xứng này, và sẽ có các hài bậc chẵn (even-numbered). Tai người có thể nhận ra sự có mặt của các tần số hài bậc chẵn (even-numbered) này, vì một số trong chúng tương ứng với các *quãng tám* (octaves) của tần số cơ bản và do đó ”khớp” tự nhiên hơn vào hệ thống âm.

## 6.10 Bộ khuếch đại âm thanh lớp B

**LINH KIỆN VÀ VẬT LIỆU**

- Bốn pin 6 volt
- Bộ khuếch đại thuật toán kép, khuyên dùng model TL082 (Radio Shack catalog # 276-1715)
- Một transistor công suất NPN vỏ TO-220 – (Radio Shack catalog # 276-2020 hoặc tương đương)
- Một transistor công suất PNP vỏ TO-220 – (Radio Shack catalog # 276-2027 hoặc tương đương)
- Một diode chuyển mạch 1N914 (Radio Shack catalog # 276-1620)
- Một capacitor, điện phân 47 µF, 35 WVDC (Radio Shack catalog # 272-1015 hoặc tương đương)
- Hai capacitor, 0.22 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-1070)
- Một potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)

Hãy nhớ dùng op-amp có *slew rate* (tốc độ thay đổi điện áp ra) cao. Vì lý do này, hãy tránh LM741 hoặc LM1458.

Hai transistor càng khớp nhau càng tốt. Nếu có thể, hãy cố tìm transistor TIP41 và TIP42, là các transistor công suất NPN và PNP khớp nhau sát, với công suất tiêu tán định mức 65 watt mỗi cái. Nếu không mua được transistor NPN TIP41, TIP3055 (có bán ở Radio Shack) là một lựa chọn thay thế tốt. Đừng dùng transistor công suất rất lớn (tức là vỏ TO-3), vì op-amp có thể gặp khó khăn khi cấp đủ dòng điện cho cực base của chúng để hoạt động tốt.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Cách lắp một bộ khuếch đại lớp B ”push-pull” (đẩy-kéo) dùng các transistor lưỡng cực bù nhau
- Ảnh hưởng của ”méo giao điểm” (”crossover distortion”) trong một mạch khuếch đại push-pull (đẩy-kéo)
- Dùng hồi tiếp âm qua op-amp để sửa tính phi tuyến của mạch

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p330_1.png)

**HÌNH MINH HỌA**

![](images/p330_2.png)

**HƯỚNG DẪN**

Dự án này là một bộ khuếch đại âm thanh phù hợp để khuếch đại tín hiệu ra từ một chiếc radio nhỏ, máy cassette, đầu CD, hay bất kỳ nguồn tín hiệu âm thanh nào khác. Để hoạt động stereo, phải lắp hai bộ khuếch đại giống hệt nhau, một cho kênh trái và cái kia cho kênh phải. Để có tín hiệu vào cho bộ khuếch đại này khuếch đại, chỉ cần nối nó vào đầu ra của một chiếc radio hay thiết bị âm thanh khác như thế này:

![](images/p331_1.png)

Mạch khuếch đại này cũng hoạt động tốt trong việc khuếch đại tín hiệu âm thanh ”mức line” (”line-level”) từ các thiết bị stereo dạng module chất lượng cao (high-quality). Nó cung cấp một lượng công suất âm thanh đáng ngạc nhiên khi phát qua một loa lớn, và có thể chạy mà không cần tản nhiệt trên các transistor (dù bạn nên thử nghiệm với nó một chút trước khi quyết định bỏ tản nhiệt, vì công suất tiêu tán thay đổi theo loại loa được dùng).

Mục tiêu của bất kỳ mạch khuếch đại nào là tái tạo dạng sóng vào chính xác nhất có thể. Tất nhiên, tái tạo hoàn hảo là không thể, và mọi khác biệt giữa dạng sóng ra và dạng sóng vào được gọi là *méo* (distortion). Trong một bộ khuếch đại âm thanh, méo có thể khiến các âm khó chịu chồng lên âm thanh thật. Có nhiều cấu hình mạch khuếch đại âm thanh khác nhau, mỗi cấu hình có ưu và nhược điểm riêng. Mạch cụ thể này được gọi là mạch *push-pull* (đẩy-kéo), ”lớp B”.

Hầu hết các bộ khuếch đại ”công suất” âm thanh dùng cấu hình lớp B, trong đó một transistor cấp công suất cho tải trong một nửa (one-half) chu kỳ dạng sóng (nó *đẩy*) và một transistor thứ hai cấp công suất cho tải trong nửa chu kỳ còn lại (nó *kéo*). Trong cách bố trí này, không transistor nào ”bật” suốt toàn bộ chu kỳ, cho mỗi cái một thời gian để ”nghỉ” và nguội đi trong chu kỳ dạng sóng. Điều này tạo ra một mạch khuếch đại hiệu quả về công suất (power-efficient), nhưng dẫn đến một kiểu phi tuyến riêng biệt gọi là ”méo giao điểm” (”crossover distortion”).

Đây là một dạng sóng hình sin (sine-wave), tương đương với một âm thanh không đổi có âm lượng không đổi:

![](images/p331_2.png)

Trong một mạch khuếch đại push-pull (đẩy-kéo), hai transistor lần lượt khuếch đại các nửa chu kỳ (half-cycles) luân phiên của dạng sóng như thế này:

![](images/p332_1.png)

Tuy nhiên, nếu việc ”chuyển giao” (”hand-off”) giữa hai transistor không được đồng bộ chính xác, dạng sóng ra của bộ khuếch đại có thể trông giống thế này thay vì một sóng sin thuần túy:

![](images/p332_2.png)

Ở đây, méo xuất phát từ thực tế là có một độ trễ giữa thời điểm một transistor tắt và transistor kia bật. Kiểu méo này, trong đó dạng sóng bị ”dẹt” tại điểm giao giữa nửa chu kỳ (half-cycles) dương và âm, được gọi là *méo giao điểm* (crossover distortion). Một phương pháp thông dụng để giảm nhẹ méo giao điểm là phân cực các transistor sao cho các điểm bật/tắt (turn-on/turn-off) của chúng thực sự chồng lên nhau, sao cho *cả hai* transistor đều ở trạng thái dẫn trong một khoảnh khắc ngắn trong thời đoạn giao điểm:

![](images/p332_3.png)

Hình thức khuếch đại này về mặt kỹ thuật được gọi là lớp *AB* thay vì lớp B, vì mỗi transistor ”bật” hơn 50% thời gian trong một chu kỳ dạng sóng đầy đủ. Tuy nhiên, nhược điểm của việc làm này là tăng mức tiêu thụ công suất của mạch khuếch đại, vì trong những khoảnh khắc mà cả hai transistor đều đang dẫn, có dòng điện dẫn qua các transistor mà *không* đi qua tải, mà chỉ đơn thuần bị ”nối tắt” từ rail nguồn này sang rail nguồn kia (từ -V sang +V). Đây không chỉ là lãng phí năng lượng, mà còn tiêu tán thêm nhiệt năng trong các transistor. Khi transistor tăng nhiệt độ, đặc tính của chúng thay đổi (điện áp sụt thuận V<sub>be</sub>, β, điện trở tiếp giáp, v.v.), khiến việc phân cực đúng trở nên khó khăn.

Trong thí nghiệm này, các transistor hoạt động ở chế độ lớp B thuần túy. Tức là, chúng không bao giờ dẫn cùng lúc. Điều này tiết kiệm năng lượng và giảm tiêu tán nhiệt, nhưng dễ dẫn đến méo giao điểm. Giải pháp được dùng trong mạch này là dùng một op-amp có hồi tiếp âm để nhanh chóng đẩy các transistor vượt qua vùng ”chết” gây ra méo giao điểm và giảm mức ”dẹt” của dạng sóng tại điểm giao.

Chiếc op-amp thứ nhất (bên trái nhất) trong sơ đồ nguyên lý không gì khác hơn là một bộ đệm (buffer). Bộ đệm giúp giảm hiệu ứng tải lên mạng capacitor/resistor đầu vào, vốn được đặt vào mạch để lọc bỏ mọi điện áp phân cực DC khỏi tín hiệu vào, ngăn không cho bất kỳ điện áp DC nào bị mạch khuếch đại và gửi tới loa, nơi nó có thể gây hư hỏng. Nếu không có op-amp đệm, mạch lọc capacitor/resistor làm giảm đáp ứng tần số thấp (low-frequency) (”bass”) của bộ khuếch đại, và làm nổi bật tần số cao (high-frequency) (”treble”).

Chiếc op-amp thứ hai hoạt động như một bộ khuếch đại đảo có hệ số khuếch đại được điều khiển bởi potentiometer 10 kΩ. Việc này không gì khác hơn là cung cấp núm chỉnh âm lượng cho bộ khuếch đại. Thông thường, các mạch op-amp đảo có (các) resistor hồi tiếp nối trực tiếp từ cực ra của op-amp tới cực vào đảo như thế này:

![](images/p333_1.png)

Tuy nhiên, nếu ta dùng tín hiệu ra thu được để điều khiển các cực base của cặp transistor push-pull (đẩy-kéo), ta sẽ gặp méo giao điểm đáng kể, vì sẽ có một vùng ”chết” trong hoạt động của các transistor khi điện áp base đi từ + 0.7 volt đến - 0.7 volt:

![](images/p333_2.png)

Nếu bạn đã lắp mạch khuếch đại ở dạng cuối cùng, bạn có thể đơn giản hóa nó về dạng này và nghe sự khác biệt về chất lượng âm thanh. Nếu bạn chưa bắt đầu lắp mạch, sơ đồ nguyên lý ở trên sẽ là một điểm khởi đầu tốt. Nó sẽ khuếch đại tín hiệu âm thanh, nhưng sẽ nghe rất tệ!

Lý do của méo giao điểm là khi tín hiệu ra của op-amp nằm giữa + 0.7 volt và - 0.7 volt, không transistor nào dẫn, và điện áp ra tới loa sẽ bằng 0 volt trong suốt khoảng 1.4 volt của biên độ dao động điện áp base. Như vậy, có một ”vùng” trong dải tín hiệu vào mà điện áp ra của loa không thay đổi gì. Đây là chỗ các kỹ thuật phân cực tinh vi thường được đưa vào mạch để giảm ”khoảng trống” 1.4 volt này trong đáp ứng tín hiệu vào của transistor. Thông thường, người ta làm như thế này:

![](images/p334_1.png)

Hai diode nối tiếp (series-connected) sẽ sụt xấp xỉ 1.4 volt, bằng tổng điện áp sụt thuận V<sub>be</sub> của hai transistor, dẫn đến tình huống mỗi transistor vừa ở ngưỡng bật khi tín hiệu vào bằng không volt, loại bỏ vùng tín hiệu ”chết” 1.4 volt đã tồn tại trước đó.

Tuy nhiên, đáng tiếc là giải pháp này không hoàn hảo: khi các transistor nóng lên do dẫn công suất tới tải, điện áp sụt thuận V<sub>be</sub> của chúng sẽ giảm từ 0.7 volt xuống thấp hơn, như 0.6 volt hoặc 0.5 volt. Các diode, vốn không chịu cùng hiệu ứng nóng lên vì chúng không dẫn dòng điện đáng kể nào, sẽ không trải qua cùng sự thay đổi điện áp sụt thuận. Vì vậy, các diode sẽ tiếp tục cung cấp cùng điện áp phân cực 1.4 volt dù các transistor cần điện áp phân cực nhỏ hơn do nóng lên. Kết quả là mạch sẽ trôi sang hoạt động lớp AB, trong đó *cả hai* transistor sẽ ở trạng thái dẫn trong một phần thời gian. Tất nhiên, điều này sẽ dẫn đến tiêu tán nhiệt nhiều hơn qua các transistor, làm trầm trọng thêm vấn đề thay đổi điện áp sụt thuận.

Một giải pháp thông dụng cho vấn đề này là chèn các resistor ”hồi tiếp” bù nhiệt độ (temperature-compensation) vào các nhánh emitter của mạch transistor push-pull (đẩy-kéo):

![](images/p335_1.png)

Giải pháp này không ngăn được việc hai transistor bật (turn-on) đồng thời, mà chỉ giảm mức nghiêm trọng của vấn đề và ngăn trôi nhiệt. Nó cũng có tác dụng không mong muốn là chèn điện trở vào đường dòng điện tải, giới hạn dòng điện ra của bộ khuếch đại. Giải pháp tôi chọn trong thí nghiệm này là một giải pháp tận dụng nguyên lý hồi tiếp âm của op-amp để khắc phục các hạn chế cố hữu của mạch ra transistor push-pull (đẩy-kéo). Tôi dùng một diode để cung cấp điện áp phân cực 0.7 volt cho cặp push-pull (đẩy-kéo). Điều này không đủ để loại bỏ vùng tín hiệu ”chết”, nhưng giảm nó đi ít nhất 50%:

![](images/p335_2.png)

Vì điện áp sụt của một diode duy nhất sẽ luôn nhỏ hơn tổng điện áp sụt của các tiếp giáp base-emitter của hai transistor, các transistor không bao giờ có thể bật đồng thời, nhờ đó ngăn hoạt động lớp AB. Tiếp theo, để giúp loại bỏ phần méo giao điểm còn lại, tín hiệu hồi tiếp của op-amp được lấy từ cực ra của bộ khuếch đại (các cực emitter của transistor) như thế này:

![](images/p336_1.png)

Chức năng của op-amp là cho ra bất kỳ tín hiệu điện áp nào cần thiết để giữ hai cực vào của nó ở cùng điện áp (vi sai 0 volt). Bằng cách nối dây hồi tiếp vào các cực emitter của các transistor push-pull (đẩy-kéo), op-amp có khả năng cảm nhận bất kỳ vùng ”chết” nào mà không transistor nào dẫn, và cho ra một tín hiệu điện áp thích hợp tới các cực base của transistor để nhanh chóng đẩy chúng vào trạng thái dẫn trở lại nhằm ”theo kịp” dạng sóng tín hiệu vào. Điều này đòi hỏi một op-amp có *slew rate* cao (khả năng tạo ra điện áp ra tăng nhanh (fast-rising) hoặc giảm nhanh (fast-falling)), đó là lý do op-amp TL082 được chỉ định cho mạch này. Các op-amps chậm hơn như LM741 hoặc LM1458 có thể không theo kịp dv/dt cao (tốc độ biến thiên (rate-of-change) điện áp theo thời gian, còn gọi là *de/dt*) cần thiết cho hoạt động ít méo (low-distortion).

Chỉ cần thêm một vài capacitor vào mạch này để đưa nó về dạng cuối cùng: một capacitor 47 µF nối song song với diode giúp giữ điện áp phân cực 0.7 volt không đổi bất chấp các dao động điện áp lớn ở đầu ra op-amp, còn một capacitor 0.22 µF nối giữa cực base và emitter của transistor NPN giúp giảm méo giao điểm ở mức âm lượng thấp:

![](images/p337_1.png)
