# Chương 5: TRANSISTOR HIỆU ỨNG TRƯỜNG TIẾP GIÁP (JUNCTION FIELD-EFFECT TRANSISTORS)

**\*\*\* CHƯA HOÀN THÀNH (INCOMPLETE) \*\*\***

## 5.1 Giới thiệu

*Transistor* là một linh kiện semiconductor tuyến tính điều khiển dòng điện bằng việc đặt vào một tín hiệu điện power thấp hơn (lower-power). Transistor có thể được chia đại khái thành hai nhóm chính: *lưỡng cực* (bipolar) và *hiệu ứng trường* (field-effect). Ở chương trước, ta đã nghiên cứu transistor lưỡng cực, loại dùng một dòng điện nhỏ để điều khiển một dòng điện lớn. Ở chương này, ta sẽ giới thiệu khái niệm chung về transistor hiệu ứng trường (field-effect) – một linh kiện dùng một *điện áp* nhỏ để điều khiển dòng điện – rồi tập trung vào một loại cụ thể: transistor hiệu ứng trường *tiếp giáp* (junction field-effect transistor). Ở chương tiếp theo, ta sẽ khảo sát một loại transistor hiệu ứng trường (field-effect) khác, loại *cổng cách điện* (insulated gate).

Mọi transistor hiệu ứng trường (field-effect) đều là linh kiện *đơn cực* (unipolar) chứ không phải *lưỡng cực* (bipolar). Tức là, dòng điện chính qua chúng gồm hoặc electron đi qua semiconductor loại N (N-type), hoặc lỗ trống đi qua semiconductor loại P (P-type). Điều này càng rõ hơn khi xem sơ đồ vật lý của linh kiện:

![](images/p289_1.png)

Trong transistor hiệu ứng trường tiếp giáp (junction field-effect transistor), hay JFET, dòng điện được điều khiển đi từ source tới drain, hoặc từ drain tới source tuỳ trường hợp. Điện áp điều khiển được đặt giữa gate và source. Hãy để ý dòng điện không phải đi qua một tiếp giáp PN trên đường giữa source và drain: đường đi (gọi là *kênh* (channel)) là một khối vật liệu semiconductor liền mạch. Trong hình vừa vẽ, kênh này là semiconductor loại N (N-type). JFET kênh loại P (P-type) cũng được sản xuất:

![](images/p289_2.png)

Nhìn chung, JFET kênh N (N-channel) được dùng phổ biến hơn kênh P (P-channel). Lý do liên quan tới các chi tiết khó hiểu của lý thuyết semiconductor mà tôi không muốn bàn trong chương này. Như với transistor lưỡng cực, tôi tin rằng cách tốt nhất để giới thiệu cách dùng transistor hiệu ứng trường (field-effect) là tránh lý thuyết khi có thể và thay vào đó tập trung vào các đặc tính hoạt động. Khác biệt thực tế duy nhất giữa JFET kênh N và kênh P (P-channel) mà bạn cần quan tâm lúc này là cách phân cực tiếp giáp PN hình thành giữa vật liệu gate và kênh.

Khi không có điện áp đặt giữa gate và source, kênh là một đường thông thoáng (wide-open) cho electron chạy qua. Tuy nhiên, nếu đặt một điện áp giữa gate và source có cực tính làm tiếp giáp PN bị phân cực ngược (reverse-biases), dòng chạy giữa các cực source và drain sẽ bị giới hạn, hay được điều tiết, giống như với transistor lưỡng cực khi có một lượng dòng điện base nhất định. Điện áp gate-source tối đa sẽ ”thắt” (pinches off) toàn bộ dòng điện qua source và drain, nhờ đó buộc JFET vào chế độ ngắt. Hành vi này là do vùng nghèo của tiếp giáp PN mở rộng dưới tác dụng của điện áp phân cực ngược (reverse-bias), cuối cùng chiếm toàn bộ bề rộng của kênh nếu điện áp đủ lớn. Tác dụng này có thể ví như việc giảm dòng chất lỏng qua một ống mềm bằng cách bóp nó: với lực đủ mạnh, ống sẽ bị thắt đủ để chặn hoàn toàn dòng chảy.

![](images/p290_1.png)

Hãy để ý hành vi hoạt động này ngược hẳn với transistor lưỡng cực tiếp giáp. Transistor lưỡng cực là linh kiện *thường tắt* (normally-off): không có dòng điện qua base thì không có dòng điện qua collector hay emitter. Ngược lại, JFET là linh kiện *thường bật* (normally-on): không có điện áp đặt vào gate thì cho dòng điện tối đa qua source và drain. Cũng hãy lưu ý rằng lượng dòng điện được phép qua JFET được quyết định bởi một tín hiệu *điện áp* chứ không phải một tín hiệu *dòng điện* như với transistor lưỡng cực. Thực ra, khi tiếp giáp PN gate-source bị phân cực ngược (reverse-biased), dòng điện qua cực gate gần như bằng không. Vì lý do này, ta xếp JFET vào loại *linh kiện điều khiển bằng điện áp* (voltage-controlled device), còn transistor lưỡng cực là *linh kiện điều khiển bằng dòng điện* (current-controlled device).

Nếu tiếp giáp PN gate-source được phân cực thuận (forward-biased) bằng một điện áp nhỏ, kênh JFET sẽ ”mở” rộng hơn một chút để cho dòng điện lớn hơn đi qua. Tuy nhiên, bản thân tiếp giáp PN của JFET không được chế tạo để chịu bất kỳ dòng điện đáng kể nào, nên không khuyến nghị phân cực thuận (forward-bias) tiếp giáp trong bất kỳ trường hợp nào.

Đây là phần tổng quan rất cô đọng về hoạt động của JFET. Ở mục tiếp theo, ta sẽ khảo sát việc dùng JFET làm linh kiện chuyển mạch.

## 5.2 Transistor làm công tắc

Giống người anh em lưỡng cực của nó, transistor hiệu ứng trường (field-effect) có thể được dùng làm công tắc bật/tắt điều khiển power điện tới tải. Hãy bắt đầu khảo sát JFET làm công tắc với mạch công tắc/bóng đèn quen thuộc:

![](images/p290_2.png)

Nhớ rằng dòng điện *được điều khiển* trong JFET chạy giữa source và drain, ta thay hai đầu của công tắc trong mạch trên bằng các cực source và drain của một JFET:

![](images/p291_1.png)

Nếu bạn chưa để ý, các cực source và drain của JFET trông giống hệt nhau trên ký hiệu sơ đồ. Không như transistor lưỡng cực tiếp giáp, nơi emitter được phân biệt rõ với collector bằng đầu mũi tên, các đường source và drain của JFET đều chạy vuông góc vào thanh biểu diễn kênh semiconductor. Điều này không phải ngẫu nhiên, vì các đường source và drain của JFET trong thực tế thường hoán đổi được cho nhau! Nói cách khác, JFET thường có thể chịu dòng điện kênh theo cả hai chiều, từ source tới drain hoặc từ drain tới source.

Giờ tất cả những gì ta cần trong mạch là một cách điều khiển sự dẫn điện của JFET. Khi điện áp đặt giữa gate và source bằng không, kênh của JFET sẽ ”mở”, cho toàn bộ dòng điện tới bóng đèn. Để tắt bóng đèn, ta cần nối một nguồn điện áp DC khác giữa các cực gate và source của JFET như thế này:

![](images/p291_2.png)

Đóng công tắc này sẽ ”thắt” kênh của JFET, nhờ đó buộc nó vào trạng thái ngắt và tắt bóng đèn:

![](images/p291_3.png)

Lưu ý rằng không có dòng điện đi qua gate. Là một tiếp giáp PN phân cực ngược (reverse-biased), nó kiên quyết chống lại dòng của bất kỳ electron nào qua nó. Là một linh kiện điều khiển bằng điện áp (voltage-controlled), JFET cần dòng điện vào không đáng kể. Đây là một đặc điểm có lợi của JFET so với transistor lưỡng cực: tín hiệu điều khiển hầu như không cần power.

Mở công tắc điều khiển lần nữa lẽ ra sẽ ngắt điện áp DC phân cực ngược (reverse-biasing) khỏi gate, nhờ đó cho phép transistor bật trở lại. Dù sao thì lý tưởng là như vậy. Trong thực tế, cách này có thể hoàn toàn không hoạt động:

![](images/p292_1.png)

Tại sao vậy? Tại sao kênh của JFET không mở lại và cho dòng điện qua bóng đèn như trước khi không có điện áp đặt giữa gate và source? Câu trả lời nằm ở hoạt động của tiếp giáp gate-source phân cực ngược (reverse-biased). Vùng nghèo bên trong tiếp giáp đó đóng vai trò một hàng rào cách điện ngăn cách gate với source. Vì vậy, nó có một lượng *điện dung* nhất định có khả năng tích trữ một thế điện tích. Sau khi tiếp giáp này bị cưỡng bức phân cực ngược (reverse-biased) bằng một điện áp bên ngoài, nó sẽ có xu hướng giữ điện áp phân cực ngược (reverse-biasing) đó dưới dạng điện tích tích trữ ngay cả sau khi nguồn điện áp đó đã bị ngắt. Điều cần làm để bật JFET lại là xả điện tích tích trữ đó giữa gate và source qua một resistor:

![](images/p292_2.png)

Giá trị của resistor này không quan trọng lắm. Điện dung của tiếp giáp gate-source của JFET rất nhỏ, nên ngay cả một resistor xả có giá trị khá cao (high-value) cũng tạo ra một hằng số thời gian RC nhanh, cho phép transistor dẫn trở lại với ít độ trễ một khi công tắc được mở.

Giống transistor lưỡng cực, điện áp điều khiển đến từ đâu hay từ cái gì không quan trọng. Ta có thể dùng pin mặt trời, cặp nhiệt điện, hay bất kỳ loại thiết bị tạo điện áp (voltage-generating) nào khác để cung cấp điện áp điều khiển sự dẫn điện của JFET. Tất cả những gì cần ở một nguồn điện áp để JFET hoạt động như công tắc là điện áp *đủ* để thắt (pinch-off) kênh JFET. Mức này thường trong khoảng vài volt DC, và được gọi là điện áp *thắt kênh* (pinch-off) hay điện áp *ngắt* (cutoff). Điện áp thắt kênh (pinch-off) chính xác của một JFET bất kỳ là hàm của thiết kế riêng của nó, và không phải là một con số chung như 0.7 volt đối với điện áp tiếp giáp base-emitter của BJT silicon.

- **ÔN TẬP:**
- Transistor hiệu ứng trường (Field-effect) điều khiển dòng điện giữa các cực source và drain bằng một điện áp đặt giữa gate và source. Trong transistor hiệu ứng trường *tiếp giáp* (*junction* field-effect transistor, JFET), có một tiếp giáp PN giữa gate và source, tiếp giáp này bình thường được phân cực ngược (reverse-biased) để điều khiển dòng điện source-drain.
- JFET là linh kiện thường bật (normally-on) (thường bão hoà (normally-saturated)). Việc đặt một điện áp phân cực ngược (reverse-biasing) giữa gate và source làm vùng nghèo của tiếp giáp đó mở rộng, nhờ đó ”thắt” (pinching off) kênh giữa source và drain mà dòng điện được điều khiển đi qua.
- Có thể cần gắn một resistor ”xả” (bleed-off) giữa gate và source để xả điện tích tích trữ tích tụ trên điện dung tự nhiên của tiếp giáp khi điện áp điều khiển bị bỏ đi. Nếu không, điện tích có thể còn lại và giữ JFET ở chế độ ngắt ngay cả sau khi nguồn điện áp đã bị ngắt.

## 5.3 Kiểm tra transistor bằng meter

Kiểm tra JFET bằng multimeter có vẻ là việc tương đối dễ, vì nó chỉ có một tiếp giáp PN cần kiểm tra: đo giữa gate và source, hoặc giữa gate và drain.

![](images/p293_1.png)

![](images/p294_1.png)

Tuy nhiên, kiểm tra thông mạch qua kênh drain-source lại là chuyện khác. Hãy nhớ lại ở mục trước, điện tích tích trữ trên điện dung của tiếp giáp PN gate-kênh (gate-channel) có thể giữ JFET ở trạng thái bị thắt kênh (pinched-off) mà không cần đặt điện áp bên ngoài nào lên nó. Điều này có thể xảy ra ngay cả khi bạn đang cầm JFET trên tay để kiểm tra! Do đó, mọi số đo thông mạch qua kênh đó trên meter đều không dự đoán được, vì bạn không chắc liệu có điện tích đang được tiếp giáp gate-kênh (gate-channel) tích trữ hay không. Dĩ nhiên, nếu bạn biết trước cực nào của linh kiện là gate, source và drain, bạn có thể nối một dây nối tắt giữa gate và source để loại bỏ mọi điện tích tích trữ rồi tiến hành kiểm tra thông mạch source-drain mà không gặp vấn đề gì. Tuy nhiên, nếu bạn *không* biết cực nào là cực nào, tính không dự đoán được của kết nối source-drain có thể làm bạn nhầm lẫn khi xác định các cực.

Một chiến lược tốt khi kiểm tra JFET là cắm các chân của transistor vào xốp chống tĩnh điện (anti-static) (vật liệu dùng để vận chuyển và bảo quản linh kiện điện tử nhạy tĩnh điện (static-sensitive)) ngay trước khi kiểm tra. Tính dẫn điện của xốp sẽ tạo ra một kết nối điện trở giữa mọi cực của transistor khi nó được cắm vào. Kết nối này sẽ bảo đảm mọi điện áp dư tích tụ trên tiếp giáp PN gate-kênh (gate-channel) được trung hoà, nhờ đó ”mở” kênh để meter kiểm tra chính xác thông mạch source-drain (source-to-drain).

Vì kênh JFET là một mẩu vật liệu semiconductor liền mạch duy nhất, thường không có khác biệt gì giữa cực source và cực drain. Kiểm tra điện trở từ source tới drain phải cho cùng giá trị như kiểm tra từ drain tới source. Điện trở này phải tương đối thấp (nhiều nhất vài trăm ohm) khi điện áp tiếp giáp PN gate-source bằng không. Khi đặt một điện áp phân cực ngược (reverse-bias) giữa gate và source, việc thắt kênh (pinch-off) sẽ thể hiện rõ qua số đo điện trở tăng lên trên meter.

## 5.4 Hoạt động ở chế độ tích cực (Active-mode)

JFET, giống transistor lưỡng cực, có thể ”tiết lưu” dòng điện ở một chế độ giữa ngắt và bão hoà gọi là chế độ *tích cực* (active). Để hiểu rõ hơn hoạt động của JFET, hãy dựng một mô phỏng SPICE tương tự mô phỏng đã dùng để khảo sát chức năng cơ bản của transistor lưỡng cực:

![](images/p295_1.png)

```
jfet simulation
vin 0 1 dc 1
j1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 njf
.dc v1 0 2 0.05
.plot dc i(vammeter)
.end
```

Lưu ý rằng transistor có nhãn ”Q<sub>1</sub>” trong sơ đồ được biểu diễn trong netlist SPICE là `j1`. Dù mọi loại transistor thường được gọi là linh kiện ”Q” trong sơ đồ mạch – cũng như resistor được ký hiệu bằng ”R”, và tụ điện bằng ”C” – SPICE cần được cho biết đây là loại transistor nào bằng một chữ cái ký hiệu khác: `q` cho transistor lưỡng cực tiếp giáp, và `j` cho transistor hiệu ứng trường tiếp giáp (junction field-effect transistor).

![](images/p296_1.png)

Ở đây, tín hiệu điều khiển là một điện áp ổn định 1 volt, đặt với cực âm về phía gate của JFET và cực dương về phía source của JFET, để phân cực ngược (reverse-bias) tiếp giáp PN. Trong mô phỏng BJT đầu tiên của chương 4, một nguồn dòng không đổi (constant-current) 20 µA đã được dùng làm tín hiệu điều khiển, nhưng hãy nhớ rằng JFET là linh kiện *điều khiển bằng điện áp* (voltage-controlled), không phải linh kiện điều khiển bằng dòng điện (current-controlled) như transistor lưỡng cực tiếp giáp.

Giống BJT, JFET có xu hướng ổn định dòng điện được điều khiển ở một mức cố định khi trên một điện áp nguồn cấp nhất định, bất kể điện áp đó tăng cao tới đâu. Dĩ nhiên, sự ổn định dòng điện này có giới hạn trong thực tế – không transistor nào chịu được điện áp vô hạn từ nguồn power – và với đủ điện áp drain-source (drain-to-source), transistor sẽ ”đánh thủng” và dòng điện drain sẽ tăng vọt. Nhưng trong các giới hạn hoạt động bình thường, JFET giữ dòng điện drain ở một mức ổn định không phụ thuộc vào điện áp nguồn cấp. Để xác nhận điều này, ta sẽ chạy một mô phỏng máy tính khác, lần này quét điện áp nguồn cấp (V<sub>1</sub>) lên tới 50 volt:

```
jfet simulation
vin 0 1 dc 1
j1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 njf
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p297_1.png)

Quả nhiên, dòng điện drain giữ ổn định ở giá trị 100 µA (1.000E-04 ampere) bất kể điện áp nguồn cấp được chỉnh cao tới đâu.

Vì điện áp vào kiểm soát độ thắt của kênh JFET, hợp lý khi việc thay đổi điện áp này là tác động duy nhất có thể thay đổi điểm ổn dòng của JFET, cũng như thay đổi dòng điện base của BJT là tác động duy nhất có thể thay đổi điểm ổn định dòng điện collector. Hãy giảm điện áp vào từ 1 volt xuống 0.5 volt và xem điều gì xảy ra:

```
jfet simulation
vin 0 1 dc 0.5
j1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 njf
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p298_1.png)

Đúng như dự kiến, dòng điện drain giờ lớn hơn so với mô phỏng trước. Với ít điện áp phân cực ngược (reverse-bias) đặt lên tiếp giáp gate-source hơn, vùng nghèo không rộng như trước, nhờ đó ”mở” kênh cho các hạt tải điện và làm tăng con số dòng điện drain.

Tuy nhiên, hãy lưu ý giá trị thực của con số dòng điện mới này: 225 µA (2.250E-04 ampere). Mô phỏng trước cho dòng điện drain 100 µA, với điện áp gate-source 1 volt. Giờ ta đã giảm điện áp điều khiển đi 2 lần (từ 1 volt xuống 0.5 volt), dòng điện drain tăng, nhưng không theo cùng tỷ lệ 2:1! Hãy giảm điện áp gate-source thêm 2 lần nữa (xuống 0.25 volt) và xem điều gì xảy ra:

```
jfet simulation
vin 0 1 dc 0.25
j1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 njf
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p299_1.png)

Với điện áp gate-source đặt ở 0.25 volt, bằng một nửa (one-half) so với trước, dòng điện drain là 306.3 µA. Dù vẫn tăng so với 225 µA ở mô phỏng trước, nó không *tỷ lệ* với sự thay đổi của điện áp điều khiển.

Để hiểu rõ hơn điều đang diễn ra ở đây, ta nên chạy một kiểu mô phỏng khác: giữ điện áp nguồn cấp không đổi và thay vào đó thay đổi tín hiệu điều khiển (điện áp). Khi chạy kiểu mô phỏng này với BJT, kết quả là một đồ thị đường thẳng (straight-line), cho thấy quan hệ dòng điện vào / dòng điện ra của BJT là tuyến tính. Hãy xem JFET có kiểu quan hệ gì:

```
jfet simulation
vin 0 1 dc
j1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc 25
.model mod1 njf
.dc vin 0 2 0.1
.plot dc i(vammeter)
.end
```

![](images/p300_1.png)

Mô phỏng này trực tiếp cho thấy một đặc tính quan trọng của transistor hiệu ứng trường tiếp giáp (junction field-effect transistor): tác dụng điều khiển của điện áp gate lên dòng điện drain là *phi tuyến*. Hãy để ý dòng điện drain không giảm tuyến tính khi điện áp gate-source tăng. Với transistor lưỡng cực tiếp giáp, dòng điện collector tỷ lệ thuận với dòng điện base: tín hiệu ra bám theo tín hiệu vào theo tỷ lệ. Với JFET thì không như vậy! Tín hiệu điều khiển (điện áp gate-source) ngày càng ít ảnh hưởng tới dòng điện drain khi nó tiến gần tới ngắt. Trong mô phỏng này, phần lớn tác dụng điều khiển (75 phần trăm mức giảm dòng điện drain – từ 400 µA xuống 100 µA) diễn ra trong volt đầu tiên của điện áp gate-source (từ 0 tới 1 volt), còn 25 phần trăm mức giảm dòng điện drain còn lại cần thêm cả một volt tín hiệu vào nữa. Ngắt xảy ra ở đầu vào 2 volt.

Tính tuyến tính nhìn chung quan trọng đối với transistor vì nó cho phép transistor khuếch đại trung thực một dạng sóng mà không làm méo nó. Nếu transistor phi tuyến trong khuếch đại vào/ra, hình dạng dạng sóng vào sẽ bị hỏng theo cách nào đó, dẫn tới sinh ra các hài trong tín hiệu ra. Lúc duy nhất tính tuyến tính *không* quan trọng trong mạch transistor là khi nó được vận hành ở các giới hạn cực đoan là ngắt và bão hoà (lần lượt là tắt và bật, như một công tắc).

Họ đường đặc tính của JFET thể hiện cùng hành vi ổn dòng (current-regulating) như của BJT, và tính phi tuyến giữa điện áp gate-source (gate-to-source) và dòng điện drain thể hiện rõ qua khoảng cách theo chiều dọc không đều giữa các đường cong:

![](images/p301_1.png)

Để hiểu rõ hơn hành vi ổn dòng (current-regulating) của JFET, có thể sẽ hữu ích khi vẽ một model gồm các linh kiện đơn giản, thông dụng hơn, giống như ta đã làm với BJT:

![](images/p301_2.png)

Trong trường hợp JFET, chính *điện áp* trên diode gate-source phân cực ngược (reverse-biased) đặt điểm ổn dòng cho cặp diode dòng điện không đổi (constant-current). Một cặp diode dòng điện không đổi (constant-current) mắc ngược chiều nhau được đưa vào model để cho phép dòng điện theo cả hai chiều giữa source và drain, một đặc điểm có được nhờ bản chất đơn cực của kênh. Vì không có tiếp giáp PN nào mà dòng điện source-drain phải đi qua, dòng điện được điều khiển không nhạy với cực tính. Vì lý do này, JFET thường được gọi là linh kiện *song phương* (bilateral).

So sánh họ đường đặc tính của JFET với họ đường đặc tính của transistor lưỡng cực cho thấy một khác biệt đáng chú ý: phần tuyến tính (thẳng) của vùng không nằm ngang (non-horizontal) của mỗi đường cong dài một cách đáng ngạc nhiên so với các phần tương ứng trên họ đường đặc tính của BJT:

![](images/p302_1.png)

Một transistor JFET hoạt động trong *vùng triode* (triode region) có xu hướng hoạt động rất giống một resistor thông thường khi đo từ drain tới source. Như mọi điện trở đơn giản, đồ thị dòng điện/điện áp của nó là một đường thẳng. Vì lý do này, phần vùng triode (không nằm ngang (non-horizontal)) của đường đặc tính JFET đôi khi được gọi là *vùng ohmic* (ohmic region). Ở chế độ hoạt động này, nơi không có đủ điện áp drain-source (drain-to-source) để đưa dòng điện drain lên tới điểm ổn định, dòng điện drain tỷ lệ thuận với điện áp drain-source (drain-to-source). Trong một mạch được thiết kế cẩn thận, hiện tượng này có thể được tận dụng. Khi hoạt động ở vùng này của đường cong, JFET hoạt động như một *điện trở* điều khiển bằng điện áp (voltage-controlled) chứ không phải một *bộ ổn dòng* điều khiển bằng điện áp (voltage-controlled), và model thích hợp cho transistor sẽ khác:

![](images/p303_1.png)

Ở đây và chỉ ở đây, model rheostat (biến trở) của transistor mới chính xác. Tuy nhiên, phải nhớ rằng model này của transistor chỉ đúng trong một dải hoạt động hẹp của nó: khi nó bão hoà cực mạnh (điện áp đặt giữa drain và source nhỏ hơn nhiều so với mức cần để đạt toàn bộ dòng điện ổn định qua drain). Lượng điện trở (đo bằng ohm) giữa drain và source ở chế độ này được điều khiển bởi lượng điện áp phân cực ngược (reverse-bias) đặt giữa gate và source. Điện áp gate-source (gate-to-source) càng nhỏ, điện trở càng nhỏ (đường trên đồ thị càng dốc).

Vì JFET là các bộ ổn dòng điều khiển bằng *điện áp* (ít nhất là khi chúng được phép hoạt động ở chế độ tích cực), hệ số khuếch đại vốn có của chúng không thể biểu diễn bằng một tỷ số không đơn vị như với BJT. Nói cách khác, JFET không có tỷ số β. Điều này đúng với mọi linh kiện tích cực điều khiển bằng điện áp (voltage-controlled), kể cả các loại transistor hiệu ứng trường (field-effect) khác và thậm chí cả đèn điện tử. Tuy nhiên, có một biểu thức của dòng điện được điều khiển (drain) theo điện áp điều khiển (gate-source), và nó được gọi là *độ dẫn truyền* (transconductance). Đơn vị của nó là Siemens, cùng đơn vị với độ dẫn điện (trước đây gọi là *mho*).

Tại sao lại chọn đơn vị này? Vì phương trình có dạng tổng quát là dòng điện (tín hiệu ra) chia cho điện áp (tín hiệu vào).

![](images/p304_1.png)

Đáng tiếc là giá trị độ dẫn truyền của bất kỳ JFET nào cũng không phải là một đại lượng ổn định: nó thay đổi đáng kể theo lượng điện áp điều khiển gate-source (gate-to-source) đặt vào transistor. Như ta đã thấy trong các mô phỏng SPICE, dòng điện drain không thay đổi tỷ lệ với thay đổi của điện áp gate-source. Để tính dòng điện drain ứng với một điện áp gate-source bất kỳ, có một phương trình khác có thể dùng. Nhìn vào là thấy rõ nó phi tuyến (lưu ý luỹ thừa 2), phản ánh hành vi phi tuyến mà ta đã thấy trong mô phỏng:

![](images/p304_2.png)

- **ÔN TẬP:**
- Ở chế độ tích cực, JFET ổn định dòng điện drain theo lượng điện áp phân cực ngược (reverse-bias) đặt giữa gate và source, giống như BJT ổn định dòng điện collector theo dòng điện base. Tỷ số toán học giữa dòng điện drain (đầu ra) và điện áp gate-source (gate-to-source) (đầu vào) được gọi là *độ dẫn truyền* (transconductance), và được đo bằng đơn vị Siemens.
- Quan hệ giữa điện áp gate-source (điều khiển) và dòng điện drain (được điều khiển) là phi tuyến: khi điện áp gate-source giảm, dòng điện drain tăng theo hàm mũ. Nghĩa là, độ dẫn truyền của JFET không cố định trong dải hoạt động của nó.
- Trong vùng triode, JFET điều tiết *điện trở* drain-source (drain-to-source) theo lượng điện áp phân cực ngược (reverse-bias) đặt giữa gate và source. Nói cách khác, chúng hoạt động như các điện trở điều khiển bằng điện áp (voltage-controlled).

## 5.5 Mạch khuếch đại source chung (common-source) – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
- 

## 5.6 Mạch khuếch đại drain chung (common-drain) – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
- 

## 5.7 Mạch khuếch đại gate chung (common-gate) – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
- 

## 5.8 Các kỹ thuật phân cực – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
- 

## 5.9 Định mức và vỏ đóng gói transistor – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
- 

## 5.10 Các điểm kỳ quặc của JFET – CHƯA VIẾT (PENDING)

**\*\*\* CHƯA VIẾT (PENDING) \*\*\***

- **ÔN TẬP:**
- 
- 
-
