# Chương 3: ĐIỆN KHÁNG VÀ TRỞ KHÁNG – CẢM (REACTANCE AND IMPEDANCE – INDUCTIVE)

## 3.1 Mạch AC có resistor

![](images/p066_1.png)

Hình 3.1: Mạch AC thuần điện trở: điện áp và dòng điện của resistor cùng pha.

Nếu ta vẽ đồ thị dòng điện và điện áp của một mạch AC rất đơn giản gồm một nguồn và một resistor (Hình 3.1), nó sẽ trông đại loại như thế này: (Hình 3.2)

![](images/p067_1.png)

Hình 3.2: Điện áp và dòng điện “cùng pha” trong mạch điện trở.

Vì resistor chỉ đơn giản và trực tiếp cản trở dòng electron tại mọi thời điểm, dạng sóng của sụt áp trên resistor hoàn toàn cùng pha với dạng sóng của dòng điện qua nó. Ta có thể xem bất kỳ thời điểm nào dọc theo trục ngang của đồ thị và so sánh các giá trị dòng điện và điện áp đó với nhau (bất kỳ cái nhìn “chụp nhanh” nào vào các giá trị của một sóng đều được gọi là *instantaneous values* (giá trị tức thời), nghĩa là các giá trị tại *thời khắc* đó). Khi giá trị tức thời của dòng điện bằng không, điện áp tức thời trên resistor cũng bằng không. Tương tự, tại thời điểm dòng điện qua resistor ở đỉnh dương, điện áp trên resistor cũng ở đỉnh dương, và cứ thế. Tại bất kỳ thời điểm nào dọc theo các sóng, Định luật Ohm đều đúng với các giá trị tức thời của điện áp và dòng điện.

Ta cũng có thể tính power tiêu tán bởi resistor này, và vẽ các giá trị đó trên cùng đồ thị: (Hình 3.3)

![](images/p067_2.png)

Hình 3.3: Power AC tức thời trong mạch thuần điện trở luôn dương.

Hãy để ý rằng power không bao giờ có giá trị âm. Khi dòng điện dương (trên đường trục), điện áp cũng dương, cho ra power (p=ie) có giá trị dương. Ngược lại, khi dòng điện âm (dưới đường trục), điện áp cũng âm, cho ra giá trị power dương (một số âm nhân với một số âm bằng một số dương). “Cực tính” nhất quán này của power cho ta biết resistor luôn tiêu tán power, lấy nó từ nguồn và giải phóng nó dưới dạng năng lượng nhiệt. Dù dòng điện dương hay âm, resistor vẫn tiêu tán năng lượng.

## 3.2 Mạch AC có inductor

Inductor không hoạt động giống resistor. Trong khi resistor chỉ đơn giản cản trở dòng electron qua nó (bằng cách gây sụt một điện áp tỷ lệ thuận với dòng điện), inductor cản trở *sự thay đổi* dòng điện qua nó, bằng cách gây sụt một điện áp tỷ lệ thuận với *tốc độ thay đổi* của dòng điện. Theo *Định luật Lenz* (Lenz’s Law), điện áp cảm ứng này luôn có cực tính sao cho cố duy trì dòng điện ở giá trị hiện tại. Nghĩa là, nếu dòng điện đang tăng về độ lớn, điện áp cảm ứng sẽ “đẩy ngược” dòng electron; nếu dòng điện đang giảm, cực tính sẽ đảo lại và “đẩy cùng” dòng electron để chống lại sự giảm đó. Sự cản trở thay đổi dòng điện này được gọi là *reactance* (điện kháng), chứ không phải điện trở.

Biểu diễn bằng toán học, quan hệ giữa điện áp sụt trên inductor và tốc độ thay đổi dòng điện qua inductor như sau:

![](images/p068_1.png)

Biểu thức *di/dt* là một biểu thức trong giải tích, nghĩa là tốc độ thay đổi của dòng điện tức thời (i) theo thời gian, tính bằng amp trên giây. Điện cảm (L) tính bằng Henry, và điện áp tức thời (e), tất nhiên, tính bằng volt. Đôi khi bạn sẽ thấy điện áp tức thời được ký hiệu là “v” thay vì “e” (v = L di/dt), nhưng nó có nghĩa y hệt. Để cho thấy điều gì xảy ra với dòng điện xoay chiều, hãy phân tích một mạch inductor đơn giản: (Hình 3.4)

![](images/p068_2.png)

Hình 3.4: Mạch thuần điện cảm: dòng điện inductor trễ pha 90<sup>o</sup> so với điện áp inductor.

Nếu ta vẽ đồ thị dòng điện và điện áp của mạch rất đơn giản này, nó sẽ trông đại loại như thế này: (Hình 3.5)

Hãy nhớ rằng điện áp sụt trên inductor là phản ứng chống lại *sự thay đổi* dòng điện qua nó. Do đó, điện áp tức thời bằng không mỗi khi dòng điện tức thời ở đỉnh (không thay đổi, hay độ dốc nằm ngang, trên sóng sin dòng điện), và điện áp tức thời ở đỉnh ở bất cứ chỗ nào dòng điện tức thời thay đổi nhiều nhất (các điểm có độ dốc lớn nhất trên sóng dòng điện, nơi nó cắt đường không). Kết quả là một sóng điện áp lệch pha 90<sup>o</sup> so với sóng dòng điện. Nhìn vào đồ thị, sóng điện áp dường như “xuất phát trước” sóng dòng điện; điện áp “sớm pha” hơn dòng điện, và dòng điện “trễ pha” sau điện áp. (Hình 3.6)

Mọi chuyện còn thú vị hơn khi ta vẽ power của mạch này: (Hình 3.7) Vì power tức thời là tích của điện áp tức thời và dòng điện tức thời (p=ie), power bằng không mỗi khi dòng điện *hoặc* điện áp tức thời bằng

![](images/p069_1.png)

Hình 3.5: Mạch thuần điện cảm, các dạng sóng.

![](images/p069_2.png)

Hình 3.6: Trong mạch thuần điện cảm, dòng điện trễ pha 90<sup>o</sup> so với điện áp.

![](images/p069_3.png)

Hình 3.7: Trong mạch thuần điện cảm, power tức thời có thể dương hoặc âm

không. Mỗi khi dòng điện và điện áp tức thời đều dương (trên đường trục), power dương. Cũng như ví dụ resistor, power cũng dương khi dòng điện và điện áp tức thời đều âm (dưới đường trục). Tuy nhiên, vì sóng dòng điện và sóng điện áp lệch pha 90<sup>o</sup>, có những lúc cái này dương trong khi cái kia âm, dẫn tới *power tức thời âm* xuất hiện thường xuyên ngang với power dương.

Nhưng power *âm* có nghĩa là gì? Nó có nghĩa là inductor đang trả power ngược lại cho mạch, còn power dương nghĩa là nó đang hấp thụ power từ mạch. Vì các chu kỳ power dương và âm bằng nhau về độ lớn và thời gian, inductor trả lại cho mạch đúng bằng lượng power mà nó hấp thụ trong khoảng một chu kỳ trọn vẹn. Về mặt thực tế, điều này có nghĩa là điện kháng của inductor tiêu tán năng lượng ròng bằng không, hoàn toàn khác với điện trở của resistor, vốn tiêu tán năng lượng dưới dạng nhiệt. Xin lưu ý, điều này chỉ đúng với inductor lý tưởng, không có điện trở dây.

Sự cản trở thay đổi dòng điện của inductor chuyển thành sự cản trở dòng điện xoay chiều nói chung, vốn theo định nghĩa luôn thay đổi độ lớn và chiều tức thời. Sự cản trở dòng điện xoay chiều này giống điện trở, nhưng khác ở chỗ nó luôn gây ra độ lệch pha giữa dòng điện và điện áp, và nó tiêu tán power bằng không. Vì những khác biệt này, nó có một tên khác: *reactance* (điện kháng). Điện kháng đối với AC được tính bằng ohm, giống như điện trở, chỉ khác là ký hiệu toán học của nó là X thay vì R. Cụ thể, điện kháng gắn với inductor thường được ký hiệu bằng chữ in hoa X với chữ L làm chỉ số dưới, như thế này: X<sub>L</sub>.

Vì inductor gây sụt áp tỷ lệ với tốc độ thay đổi dòng điện, chúng sẽ gây sụt nhiều điện áp hơn với dòng điện thay đổi nhanh hơn (faster-changing), và ít điện áp hơn với dòng điện thay đổi chậm hơn (slower-changing). Điều này có nghĩa là điện kháng tính bằng ohm của bất kỳ inductor nào cũng tỷ lệ thuận với tần số của dòng điện xoay chiều. Công thức chính xác để xác định điện kháng như sau:

![](images/p070_1.png)

Nếu cho một inductor 10 mH chịu các tần số 60, 120 và 2500 Hz, nó sẽ thể hiện các điện kháng trong Bảng 3.1.

Bảng 3.1: Điện kháng của một inductor 10 mH:

| **Tần số (Hertz)** | **Điện kháng (Ohm)** |
|---|---|
| 60 | 3.7699 |
| 120 | 7.5398 |
| 2500 | 157.0796 |

Trong phương trình điện kháng, số hạng “2πf” (mọi thứ ở vế phải (right-hand) trừ L) tự nó có một ý nghĩa đặc biệt. Đó là số radian mỗi giây mà dòng điện xoay chiều đang “quay”, nếu bạn hình dung một chu kỳ AC biểu diễn một vòng quay tròn trọn vẹn. *Radian* là một đơn vị đo góc: có 2π radian trong một vòng tròn trọn vẹn, cũng như có 360<sup>o</sup> trong một vòng tròn trọn vẹn. Nếu alternator tạo ra AC là loại hai cực (double-pole), nó sẽ tạo ra một chu kỳ cho mỗi vòng quay trọn vẹn của trục, tức là mỗi 2π radian, hay 360<sup>o</sup>. Nếu nhân hằng số 2π này với tần số tính bằng Hertz (chu kỳ mỗi giây), kết quả sẽ là một con số tính bằng radian mỗi giây, được gọi là *angular velocity* (vận tốc góc) của hệ thống AC.

Vận tốc góc có thể được biểu diễn bằng biểu thức 2πf, hoặc bằng ký hiệu riêng của nó, chữ cái Hy Lạp viết thường (lower-case) Omega, trông giống chữ La Mã viết thường (lower-case) “w” của ta: ω. Do đó, công thức điện kháng X<sub>L</sub> = 2πfL cũng có thể được viết là X<sub>L</sub> = ωL.

Cần hiểu rằng “vận tốc góc” này là một biểu thức cho biết các dạng sóng AC tuần hoàn nhanh đến mức nào, một chu kỳ trọn vẹn bằng 2π radian. Nó không nhất thiết biểu diễn tốc độ quay thực của trục alternator tạo ra AC. Nếu alternator có nhiều hơn hai cực, vận tốc góc sẽ là bội số của tốc độ trục. Vì lý do này, ω đôi khi được biểu diễn bằng đơn vị radian *điện* mỗi giây thay vì radian (thông thường) mỗi giây, để phân biệt nó với chuyển động cơ học.

Dù ta biểu diễn vận tốc góc của hệ thống theo cách nào, rõ ràng nó tỷ lệ thuận với điện kháng của inductor. Khi tần số (hay tốc độ trục alternator) tăng lên trong một hệ thống AC, inductor sẽ cản trở dòng điện đi qua nhiều hơn, và ngược lại. Dòng điện xoay chiều trong một mạch điện cảm đơn giản bằng điện áp (tính bằng volt) chia cho cảm kháng (tính bằng ohm), cũng như dòng điện xoay chiều hay một chiều trong một mạch điện trở đơn giản bằng điện áp (tính bằng volt) chia cho điện trở (tính bằng ohm). Một mạch ví dụ được cho ở đây: (Hình 3.8)

![](images/p071_1.png)

Hình 3.8: Cảm kháng (Inductive reactance)

![](images/p071_2.png)

Tuy nhiên, ta cần nhớ rằng ở đây điện áp và dòng điện không cùng pha. Như đã chỉ ra trước đó, điện áp lệch pha +90<sup>o</sup> so với dòng điện. (Hình 3.9) Nếu ta biểu diễn các góc pha này của điện áp và dòng điện bằng toán học dưới dạng số phức, ta sẽ thấy sự cản trở dòng điện của inductor cũng có một góc pha:

![](images/p072_1.png)

Hình 3.9: Trong inductor, dòng điện trễ pha 90<sup>o</sup> so với điện áp.

Về mặt toán học, ta nói góc pha của sự cản trở dòng điện của inductor là 90<sup>o</sup>, nghĩa là sự cản trở dòng điện của inductor là một đại lượng ảo dương. Góc pha của sự cản trở dòng điện kiểu điện kháng này trở nên cực kỳ quan trọng trong phân tích mạch, nhất là với các mạch AC phức tạp nơi điện kháng và điện trở tương tác với nhau. Sẽ có lợi khi biểu diễn sự cản trở dòng điện của *bất kỳ* linh kiện nào bằng số phức thay vì các đại lượng vô hướng của điện trở và điện kháng.

- **ÔN TẬP:**
- *Inductive reactance* (cảm kháng) là sự cản trở mà inductor tạo ra đối với dòng điện xoay chiều do việc tích trữ và giải phóng năng lượng có lệch pha (phase-shifted) trong từ trường của nó. Điện kháng được ký hiệu bằng chữ in hoa “X” và được đo bằng ohm giống như điện trở (R).
- Cảm kháng có thể được tính bằng công thức này: X<sub>L</sub> = 2πfL
- *Angular velocity* (vận tốc góc) của mạch AC là một cách khác để biểu diễn tần số của nó, theo đơn vị radian điện mỗi giây thay vì chu kỳ mỗi giây. Nó được ký hiệu bằng chữ cái Hy Lạp viết thường (lower-case) “omega,” hay ω.
- Cảm kháng *tăng* khi tần số tăng. Nói cách khác, tần số càng cao thì nó càng cản trở dòng electron AC.

## 3.3 Mạch resistor-inductor nối tiếp

Trong mục trước, ta đã tìm hiểu điều gì sẽ xảy ra trong các mạch AC đơn giản chỉ có resistor (resistor-only) và chỉ có inductor (inductor-only). Giờ ta sẽ trộn hai linh kiện này với nhau ở dạng nối tiếp và khảo sát các hiệu ứng.

Lấy mạch này làm ví dụ để làm việc: (Hình 3.10)

![](images/p073_1.png)

Hình 3.10: Mạch resistor inductor nối tiếp: dòng điện trễ pha từ 0<sup>o</sup> tới 90<sup>o</sup> so với điện áp đặt vào.

Resistor sẽ tạo ra điện trở 5 Ω đối với dòng điện AC bất kể tần số, còn inductor sẽ tạo ra điện kháng 3.7699 Ω đối với dòng điện AC ở 60 Hz. Vì điện trở của resistor là một số thực (5 Ω ∠0<sup>o</sup>, hay 5 + j0 Ω), và điện kháng của inductor là một số ảo (3.7699 Ω ∠90<sup>o</sup>, hay 0 + j3.7699 Ω), hiệu ứng kết hợp của hai linh kiện sẽ là một sự cản trở dòng điện bằng tổng phức của hai số đó. Sự cản trở kết hợp này sẽ là một tổ hợp vector của điện trở và điện kháng. Để biểu diễn sự cản trở này một cách ngắn gọn, ta cần một thuật ngữ bao quát hơn cho sự cản trở dòng điện so với riêng điện trở hay điện kháng. Thuật ngữ này được gọi là *impedance* (trở kháng), ký hiệu là Z, và nó cũng được biểu diễn bằng đơn vị ohm, giống như điện trở và điện kháng. Trong ví dụ trên, tổng trở kháng của mạch là:

![](images/p073_2.png)

Trở kháng liên hệ với điện áp và dòng điện đúng như bạn có thể chờ đợi, theo cách giống như điện trở trong Định luật Ohm:

![](images/p074_1.png)

Thực ra, đây là một dạng Định luật Ohm bao quát hơn nhiều so với dạng được dạy trong điện tử DC (E=IR), cũng như trở kháng là một cách biểu diễn sự cản trở dòng electron bao quát hơn nhiều so với điện trở. *Bất kỳ* điện trở và điện kháng nào, riêng rẽ hay kết hợp (nối tiếp/song song), đều có thể và nên được biểu diễn thành một trở kháng duy nhất trong mạch AC.

Để tính dòng điện trong mạch trên, trước hết ta cần cho nguồn điện áp một mốc góc pha, thường được giả định bằng không. (Góc pha của trở kháng điện trở và trở kháng điện cảm *luôn luôn* lần lượt là 0<sup>o</sup> và +90<sup>o</sup>, bất kể góc pha đã cho của điện áp hay dòng điện).

![](images/p074_2.png)

Cũng như với mạch thuần điện cảm, sóng dòng điện trễ pha sau sóng điện áp (của nguồn), dù lần này độ trễ không lớn bằng: chỉ 37.016<sup>o</sup> so với trọn 90<sup>o</sup> như trong trường hợp mạch thuần điện cảm. (Hình 3.11)

![](images/p074_3.png)

Hình 3.11: Trong mạch L-R nối tiếp, dòng điện trễ pha so với điện áp.

Với resistor và inductor, quan hệ pha giữa điện áp và dòng điện không thay đổi. Điện áp trên resistor cùng pha (lệch 0<sup>o</sup>) với dòng điện qua nó; còn điện áp trên inductor lệch pha +90<sup>o</sup> so với dòng điện đi qua nó. Ta có thể kiểm chứng điều này bằng toán học:

![](images/p075_1.png)

Điện áp trên resistor có góc pha y hệt dòng điện qua nó, cho ta biết E và I cùng pha (chỉ với resistor).

![](images/p075_2.png)

Điện áp trên inductor có góc pha 52.984<sup>o</sup>, trong khi dòng điện qua inductor có góc pha -37.016<sup>o</sup>, chênh lệch đúng 90<sup>o</sup> giữa hai giá trị. Điều này cho ta biết E và I vẫn lệch pha 90<sup>o</sup> (chỉ với inductor).

Ta cũng có thể chứng minh bằng toán học rằng các giá trị phức này cộng lại thành điện áp tổng, đúng như Định luật Kirchhoff về Điện áp dự đoán:

![](images/p075_3.png)

Hãy kiểm tra tính đúng đắn của các phép tính bằng SPICE: (Hình 3.12)

![](images/p076_1.png)

Hình 3.12: Mạch Spice: R-L.

```
ac r-l circuit
v1 1 0 ac 10 sin
r1 1 2 5
l1 2 0 10m
.ac lin 1 60 60
.print ac v(1,2) v(2,0) i(v1)
.print ac vp(1,2) vp(2,0) ip(v1)
.end

freq          v(1,2)      v(2)        i(v1)
6.000E+01     7.985E+00   6.020E+00   1.597E+00
freq          vp(1,2)     vp(2)       ip(v1)
6.000E+01    -3.702E+01   5.298E+01   1.430E+02
```

![](images/p076_2.png)

Hãy để ý rằng cũng như với mạch DC, SPICE xuất các con số dòng điện như thể chúng âm (lệch pha 180<sup>o</sup>) so với điện áp nguồn. Thay vì góc pha -37.016<sup>o</sup>, ta có góc pha dòng điện 143<sup>o</sup> (-37<sup>o</sup> + 180<sup>o</sup>). Đây chỉ là một đặc điểm riêng của SPICE và không biểu thị điều gì quan trọng trong chính mô phỏng mạch. Hãy để ý cách các số đọc pha điện áp của cả resistor và inductor khớp với các phép tính của ta (lần lượt -37.02<sup>o</sup> và 52.98<sup>o</sup>), đúng như ta chờ đợi.

Với tất cả những con số cần theo dõi này ngay cả cho một mạch đơn giản như thế này, sẽ có lợi nếu ta dùng phương pháp “bảng”. Áp dụng bảng cho mạch resistor-inductor nối tiếp đơn giản này sẽ tiến hành như sau. Trước hết, lập một bảng cho các con số E/I/Z và điền mọi giá trị linh kiện theo các đại lượng này (nói cách khác, đừng điền giá trị điện trở hay điện cảm thực tính lần lượt bằng Ohm và Henry vào bảng; thay vào đó, hãy chuyển chúng thành các con số trở kháng phức rồi điền vào):

![](images/p077_1.png)

Dù không bắt buộc, tôi thấy hữu ích khi viết *cả* dạng chữ nhật lẫn dạng cực của mỗi đại lượng trong bảng. Nếu bạn dùng máy tính có khả năng thực hiện số học phức mà không cần chuyển đổi giữa dạng chữ nhật và dạng cực, thì phần ghi thêm này hoàn toàn không cần thiết. Tuy nhiên, nếu bạn buộc phải làm số học phức “bằng tay” (cộng và trừ ở dạng chữ nhật, nhân và chia ở dạng cực), thì viết mỗi đại lượng ở cả hai dạng quả thật sẽ hữu ích.

Giờ các con số “đã cho” đã được điền vào vị trí tương ứng trong bảng, ta có thể tiến hành giống như với DC: xác định tổng trở kháng từ các trở kháng riêng lẻ. Vì đây là mạch nối tiếp, ta biết rằng sự cản trở dòng electron (điện trở *hoặc* trở kháng) cộng lại để tạo thành tổng sự cản trở:

![](images/p077_2.png)

Giờ ta đã biết điện áp tổng và tổng trở kháng, ta có thể áp dụng Định luật Ohm (I=E/Z) để xác định dòng điện tổng:

![](images/p078_1.png)

Cũng như với DC, dòng điện tổng trong mạch AC nối tiếp là như nhau qua mọi linh kiện. Điều này vẫn đúng vì trong mạch nối tiếp chỉ có một đường duy nhất cho electron chạy, do đó tốc độ chảy của chúng phải đồng đều trên suốt đường đi. Vì vậy, ta có thể chuyển các con số dòng điện vào cả cột của resistor lẫn inductor:

![](images/p078_2.png)

Giờ chỉ còn phải tính sụt áp lần lượt trên resistor và inductor. Việc này được làm bằng Định luật Ohm (E=IZ), áp dụng theo chiều dọc trong mỗi cột của bảng:

![](images/p079_1.png)

Và thế là bảng của ta đã hoàn thành. Chính những quy tắc ta đã áp dụng khi phân tích mạch DC cũng áp dụng cho mạch AC, với lưu ý rằng mọi đại lượng phải được biểu diễn và tính toán ở dạng phức thay vì dạng vô hướng. Miễn là độ lệch pha được biểu diễn đúng trong các phép tính, không có khác biệt cơ bản nào trong cách ta tiếp cận phân tích mạch AC cơ bản so với DC.

Giờ là lúc thích hợp để ôn lại quan hệ giữa các con số tính toán được này và các số đọc do thiết bị đo điện áp và dòng điện thực tế cho ra. Các con số ở đây liên hệ trực tiếp với số đo thực tế (real-life) là các con số ở *ký hiệu dạng cực*, không phải dạng chữ nhật! Nói cách khác, nếu bạn nối một voltmeter qua resistor trong mạch này, nó sẽ chỉ **7.9847** volt, chứ không phải 6.3756 (phần thực dạng chữ nhật) hay 4.8071 (phần ảo dạng chữ nhật) volt. Mô tả bằng hình ảnh, thiết bị đo chỉ đơn giản cho bạn biết vector của đại lượng cụ thể đó (điện áp hay dòng điện) dài bao nhiêu.

Ký hiệu dạng chữ nhật, dù thuận tiện cho phép cộng và phép trừ số học, là một dạng ký hiệu trừu tượng hơn dạng cực khi liên hệ với số đo trong thế giới thực (real-world). Như đã nói trước đây, tôi sẽ ghi cả dạng cực lẫn dạng chữ nhật của mỗi đại lượng trong các bảng phân tích mạch AC của mình chỉ để tiện tính toán. Điều này không thực sự cần thiết, nhưng có thể hữu ích cho những ai theo dõi mà không có máy tính cao cấp. Nếu phải giới hạn mình chỉ dùng một dạng ký hiệu, lựa chọn tốt nhất sẽ là dạng cực, vì nó là dạng duy nhất có thể tương ứng trực tiếp với số đo thực.

Trở kháng (Z) của mạch R-L nối tiếp có thể được tính khi biết điện trở (R) và cảm kháng (X<sub>L</sub>). Vì E=IR, E=IX<sub>L</sub> và E=IZ, nên điện trở, điện kháng và trở kháng lần lượt tỷ lệ với điện áp. Do đó, sơ đồ phasor điện áp có thể được thay bằng một sơ đồ trở kháng tương tự. (Hình 3.13)

**Ví dụ:** Cho: Một resistor 40 Ω nối tiếp với một inductor 79.58 millihenry. Tìm trở kháng ở 60 hertz.

X<sub>L</sub> = 2πfL

X<sub>L</sub> = 2π·60·79.58×10<sup>−3</sup>

X<sub>L</sub> = 30 Ω

Z = R + jX<sub>L</sub>

```
Z = 40 + j30
```

![](images/p080_1.png)

Hình 3.13: Mạch R-L nối tiếp: sơ đồ phasor trở kháng.

|Z| = sqrt(40<sup>2</sup> + 30<sup>2</sup>) = 50 Ω

∠Z = arctangent(30/40) = 36.87<sup>o</sup>

Z = 40 + j30 = 50∠36.87<sup>o</sup>

- **ÔN TẬP:**
- *Impedance* (trở kháng) là số đo tổng thể của sự cản trở dòng điện và là tổng phức (vector) của điện trở (“thực”) và điện kháng (“ảo”). Nó được ký hiệu bằng chữ “Z” và đo bằng ohm, giống như điện trở (R) và điện kháng (X).
- Trở kháng (Z) được xử lý giống như điện trở (R) khi phân tích mạch nối tiếp: các trở kháng nối tiếp cộng lại để tạo thành tổng trở kháng. Chỉ cần nhớ thực hiện mọi phép tính ở dạng phức (không phải vô hướng)! Z<sub>Total</sub> = Z<sub>1</sub> + Z<sub>2</sub> + . . . Z<sub>n</sub>
- Một trở kháng thuần điện trở sẽ luôn có góc pha đúng bằng 0<sup>o</sup> (Z<sub>R</sub> = R Ω ∠ 0<sup>o</sup>).
- Một trở kháng thuần điện cảm sẽ luôn có góc pha đúng bằng +90<sup>o</sup> (Z<sub>L</sub> = X<sub>L</sub> Ω ∠90<sup>o</sup>).
- Định luật Ohm cho mạch AC: E = IZ ; I = E/Z ; Z = E/I
- Khi resistor và inductor được trộn lẫn trong mạch, tổng trở kháng sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và +90<sup>o</sup>. Dòng điện trong mạch sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và -90<sup>o</sup>.
- Mạch AC nối tiếp có cùng các tính chất cơ bản như mạch DC nối tiếp: dòng điện đồng đều trên toàn mạch, các sụt áp cộng lại thành điện áp tổng, và các trở kháng cộng lại thành tổng trở kháng.

## 3.4 Mạch resistor-inductor song song

Hãy lấy chính các linh kiện của mạch ví dụ nối tiếp và nối chúng song song: (Hình 3.14)

Vì nguồn power có cùng tần số như mạch ví dụ nối tiếp, và resistor và inductor lần lượt có cùng giá trị điện trở và điện cảm,

![](images/p081_1.png)

Hình 3.14: Mạch R-L song song.

nên chúng cũng phải có cùng giá trị trở kháng. Vậy ta có thể bắt đầu bảng phân tích với cùng các giá trị “đã cho”:

![](images/p081_2.png)

Khác biệt duy nhất trong kỹ thuật phân tích lần này là ta sẽ áp dụng các quy tắc của mạch song song thay vì các quy tắc của mạch nối tiếp. Cách tiếp cận về cơ bản giống như với DC. Ta biết rằng điện áp là như nhau trên mọi linh kiện trong mạch song song, nên ta có thể chuyển con số điện áp tổng (10 volt ∠0<sup>o</sup>) vào cột của mọi linh kiện:

![](images/p081_3.png)

Giờ ta có thể áp dụng Định luật Ohm (I=E/Z) theo chiều dọc cho hai cột của bảng, tính dòng điện qua resistor và dòng điện qua inductor:

![](images/p082_1.png)

Cũng như với mạch DC, các dòng điện nhánh trong mạch AC song song cộng lại thành dòng điện tổng (Định luật Kirchhoff về Dòng điện vẫn đúng với AC như với DC):

![](images/p082_2.png)

Cuối cùng, tổng trở kháng có thể được tính bằng Định luật Ohm (Z=E/I) theo chiều dọc trong cột “Total”. Nhân tiện, trở kháng song song cũng có thể được tính bằng một công thức nghịch đảo giống hệt công thức dùng để tính điện trở song song.

![](images/p082_3.png)

Vấn đề duy nhất khi dùng công thức này là nó thường đòi hỏi bấm rất nhiều phím máy tính. Và nếu bạn quyết tâm làm một công thức như thế này “bằng tay”, hãy chuẩn bị cho một khối lượng công việc rất lớn! Nhưng cũng như với mạch DC, ta thường có nhiều lựa chọn khi tính các đại lượng trong bảng phân tích, và ví dụ này cũng không khác. Dù bạn tính tổng trở kháng theo cách nào (Định luật Ohm hay công thức nghịch đảo), bạn sẽ đi tới cùng một con số:

![](images/p083_1.png)

- **ÔN TẬP:**
- Trở kháng (Z) được xử lý giống như điện trở (R) khi phân tích mạch song song: các trở kháng song song giảm đi để tạo thành tổng trở kháng, dùng công thức nghịch đảo. Chỉ cần nhớ thực hiện mọi phép tính ở dạng phức (không phải vô hướng)! Z<sub>Total</sub> = 1/(1/Z<sub>1</sub> + 1/Z<sub>2</sub> + . . . 1/Z<sub>n</sub>)
- Định luật Ohm cho mạch AC: E = IZ ; I = E/Z ; Z = E/I
- Khi resistor và inductor được trộn lẫn trong mạch song song (cũng như trong mạch nối tiếp), tổng trở kháng sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và +90<sup>o</sup>. Dòng điện trong mạch sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và -90<sup>o</sup>.
- Mạch AC song song có cùng các tính chất cơ bản như mạch DC song song: điện áp đồng đều trên toàn mạch, các dòng điện nhánh cộng lại thành dòng điện tổng, và các trở kháng giảm đi (qua công thức nghịch đảo) để tạo thành tổng trở kháng.

## 3.5 Những điểm “khó chiều” của inductor

Trong trường hợp lý tưởng, inductor hoạt động như một thiết bị thuần điện kháng. Nghĩa là, sự cản trở dòng điện AC của nó hoàn toàn dựa trên phản ứng điện cảm đối với sự thay đổi dòng điện, chứ không phải ma sát electron như với các linh kiện điện trở. Tuy nhiên, inductor không hoàn toàn thuần tuý như vậy trong hành vi điện kháng của chúng. Trước hết, chúng được làm bằng dây, và ta biết rằng mọi dây đều có một lượng điện trở đo được nào đó (trừ khi đó là dây siêu dẫn). Điện trở có sẵn (built-in) này hoạt động như thể nó được nối nối tiếp với điện cảm lý tưởng của cuộn dây, như thế này: (Hình 3.15)

Do đó, trở kháng của bất kỳ inductor thực nào cũng sẽ luôn là một tổ hợp phức của điện trở và cảm kháng.

Làm vấn đề thêm trầm trọng là một thứ gọi là *skin effect* (hiệu ứng bề mặt), tức là xu hướng của AC chạy qua các vùng ngoài của tiết diện (cross-section) conductor thay vì qua giữa.

![](images/p084_1.png)

Hình 3.15: Mạch tương đương của một inductor thực.

Khi electron chạy theo một chiều duy nhất (DC), chúng dùng toàn bộ diện tích tiết diện (cross-sectional) của conductor để di chuyển. Còn electron đổi chiều chạy thì có xu hướng tránh đi qua chính giữa conductor, làm hạn chế diện tích tiết diện (cross-sectional) hiệu dụng có thể dùng. Hiệu ứng bề mặt càng rõ rệt khi tần số càng tăng.

Ngoài ra, từ trường xoay chiều của một inductor được cấp điện AC có thể bức xạ ra không gian như một phần của sóng điện từ, nhất là khi AC có tần số cao. Năng lượng bức xạ này không quay về inductor, nên nó thể hiện ra như điện trở (power tiêu tán) trong mạch.

Cộng thêm vào tổn hao điện trở của dây và bức xạ, còn có những hiệu ứng khác tác động trong các inductor lõi sắt (iron-core), thể hiện ra như điện trở bổ sung giữa hai đầu dây. Khi một inductor được cấp điện AC, các từ trường xoay chiều sinh ra có xu hướng cảm ứng các dòng điện chạy vòng trong lõi sắt, gọi là *eddy currents* (dòng điện xoáy). Các dòng điện này trong lõi sắt phải vượt qua điện trở do sắt tạo ra, vốn không phải là conductor tốt bằng đồng. Tổn hao do dòng điện xoáy chủ yếu được chống lại bằng cách chia lõi sắt thành nhiều lá mỏng (lá thép (laminations)), mỗi lá được ngăn cách với lá kia bằng một lớp vecni cách điện mỏng. Với tiết diện (cross-section) lõi được chia thành nhiều phần cách điện với nhau, dòng điện không thể chạy vòng trong diện tích tiết diện (cross-sectional) đó và sẽ không có (hoặc rất ít) tổn hao điện trở từ hiệu ứng đó.

Như bạn có thể đã đoán, tổn hao do dòng điện xoáy trong lõi inductor kim loại thể hiện ra dưới dạng nhiệt. Hiệu ứng này rõ rệt hơn ở tần số cao hơn, và có thể mạnh đến mức đôi khi được tận dụng trong các quy trình sản xuất để nung nóng vật kim loại! Thực tế, quy trình “nung nóng cảm ứng” (inductive heating) này thường được dùng trong các xưởng đúc kim loại độ tinh khiết cao (high-purity), nơi các nguyên tố kim loại và hợp kim phải được nung trong môi trường chân không để tránh bị không khí làm nhiễm bẩn, và do đó công nghệ nung bằng đốt cháy tiêu chuẩn sẽ vô dụng. Đây là một công nghệ “không tiếp xúc” (non-contact), vật được nung không cần chạm vào (các) cuộn dây tạo ra từ trường.

Khi làm việc ở tần số cao (high-frequency), dòng điện xoáy thậm chí có thể phát sinh trong tiết diện (cross-section) của chính sợi dây, góp phần gây thêm các hiệu ứng điện trở. Để chống lại xu hướng này, có thể dùng loại dây đặc biệt làm từ rất nhiều sợi rất mảnh được cách điện riêng rẽ gọi là *Litz wire* (dây Litz, viết tắt của *Litzendraht*). Lớp cách điện ngăn cách các sợi với nhau ngăn không cho dòng điện xoáy chạy vòng qua toàn bộ diện tích tiết diện (cross-sectional) của dây.

Ngoài ra, bất kỳ hiện tượng từ trễ (magnetic hysteresis) nào cần được vượt qua mỗi lần từ trường của inductor đảo chiều đều tạo thành một sự tiêu hao năng lượng, thể hiện ra như điện trở trong mạch. Một số vật liệu lõi (như ferrite) đặc biệt nổi tiếng về hiệu ứng từ trễ. Chống lại hiệu ứng này tốt nhất là bằng cách chọn vật liệu lõi phù hợp và giới hạn cường độ từ trường đỉnh sinh ra trong mỗi chu kỳ.

Tổng hợp lại, các tính chất điện trở ký sinh của một inductor thực (điện trở dây, tổn hao bức xạ, dòng điện xoáy và tổn hao từ trễ) được biểu diễn dưới một thuật ngữ duy nhất là “điện trở hiệu dụng” (effective resistance): (Hình 3.16)

![](images/p085_1.png)

Hình 3.16: Mạch tương đương của một inductor thực với tổn hao hiệu ứng bề mặt (skin-effect), bức xạ, dòng điện xoáy và từ trễ.

Đáng lưu ý là hiệu ứng bề mặt và tổn hao bức xạ áp dụng cho các đoạn dây thẳng trong mạch AC cũng như cho dây quấn thành cuộn. Thường thì hiệu ứng kết hợp của chúng quá nhỏ để nhận thấy, nhưng ở tần số vô tuyến chúng có thể khá lớn. Ví dụ, một antenna máy phát vô tuyến được thiết kế với mục đích rõ ràng là tiêu tán lượng năng lượng lớn nhất dưới dạng bức xạ điện từ.

Điện trở hiệu dụng trong một inductor có thể là một vấn đề nghiêm trọng đối với người thiết kế mạch AC. Để giúp định lượng lượng điện trở hiệu dụng tương đối trong một inductor, có một giá trị khác gọi là *Q factor* (hệ số Q), hay “hệ số phẩm chất” (quality factor), được tính như sau:

![](images/p085_2.png)

Ký hiệu “Q” không liên quan gì tới điện tích (coulomb), điều này dễ gây nhầm lẫn. Vì lý do nào đó, những Người Có Thẩm Quyền đã quyết định dùng cùng một chữ cái để ký hiệu một đại lượng hoàn toàn khác.

Giá trị “Q” càng cao thì inductor càng “thuần”. Vì rất dễ thêm điện trở khi cần, một inductor Q cao (high-Q) tốt hơn một inductor Q thấp (low-Q) cho mục đích thiết kế. Một inductor lý tưởng sẽ có Q bằng vô cùng, với điện trở hiệu dụng bằng không.

Vì cảm kháng (X) thay đổi theo tần số, Q cũng vậy. Tuy nhiên, vì các hiệu ứng điện trở của inductor (hiệu ứng bề mặt của dây, tổn hao bức xạ, dòng điện xoáy và từ trễ) cũng thay đổi theo tần số, Q không thay đổi tỷ lệ với điện kháng. Để một giá trị Q có ý nghĩa chính xác, nó phải được chỉ rõ tại một tần số thử cụ thể.

Điện trở ký sinh không phải là điểm “khó chiều” duy nhất của inductor mà ta cần biết. Do nhiều vòng dây tạo nên inductor được ngăn cách với nhau bằng một khe cách điện (không khí, vecni hay một loại vật liệu cách điện nào khác), có khả năng phát sinh điện dung giữa các vòng. Điện dung AC sẽ được tìm hiểu trong chương tiếp theo, nhưng lúc này chỉ cần nói rằng nó hoạt động rất khác với điện cảm AC, và do đó càng “làm vẩn đục” thêm tính thuần điện kháng của inductor thực.

## 3.6 Thêm về “hiệu ứng bề mặt”

Như đã nói trước đây, hiệu ứng bề mặt là khi dòng điện xoay chiều có xu hướng tránh đi qua tâm của một conductor đặc, chỉ dẫn điện gần bề mặt. Điều này trên thực tế làm hạn chế diện tích tiết diện (cross-sectional) conductor có thể dùng để mang dòng electron xoay chiều, làm điện trở của conductor đó tăng lên so với giá trị bình thường đối với dòng điện một chiều: (Hình 3.17)

![](images/p086_1.png)

Hình 3.17: Hiệu ứng bề mặt: độ sâu bề mặt giảm khi tần số tăng.

Điện trở của conductor khi toàn bộ diện tích tiết diện (cross-sectional) được dùng được gọi là “điện trở DC” (DC resistance), còn “điện trở AC” (AC resistance) của cùng conductor đó là một con số cao hơn do hiệu ứng bề mặt. Như bạn thấy, ở tần số cao, dòng điện AC tránh đi qua phần lớn diện tích tiết diện (cross-sectional) của conductor. Xét về mục đích dẫn dòng điện, sợi dây có rỗng ruột cũng chẳng khác gì!

Trong một số ứng dụng vô tuyến (đáng chú ý nhất là antenna), hiệu ứng này được tận dụng. Vì dòng điện AC tần số vô tuyến (radio-frequency) (“RF”) dù sao cũng không đi qua giữa conductor, sao không dùng luôn thanh kim loại rỗng thay vì dây kim loại đặc để tiết kiệm cả trọng lượng lẫn chi phí? (Hình 3.18) Vì lý do này, hầu hết các kết cấu antenna và conductor power RF đều được làm bằng ống kim loại rỗng.

Trong bức ảnh sau, bạn có thể thấy vài inductor lớn dùng trong một mạch phát vô tuyến 50 kW. Các inductor này là những ống đồng rỗng được mạ bạc, để có độ dẫn điện tuyệt vời ở “bề mặt” của ống:

![](images/p087_1.png)

Hình 3.18: Inductor công suất lớn (high power) tạo từ ống rỗng.

Mức độ tần số ảnh hưởng tới điện trở hiệu dụng của một conductor dây đặc phụ thuộc vào cỡ dây (gauge) của dây đó. Theo quy tắc chung, dây cỡ lớn (large-gauge) thể hiện hiệu ứng bề mặt (thay đổi điện trở so với DC) rõ rệt hơn dây cỡ nhỏ (small-gauge) ở bất kỳ tần số cho trước nào. Phương trình để xấp xỉ hiệu ứng bề mặt ở tần số cao (lớn hơn 1 MHz) như sau:

![](images/p088_1.png)

Bảng 3.2 cho các giá trị gần đúng của hệ số “k” cho các cỡ dây tròn khác nhau.

Bảng 3.2: Hệ số “k” cho các cỡ dây AWG khác nhau.

| **cỡ dây** | **hệ số k** | **cỡ dây** | **hệ số k** |
|---|---|---|---|
| 4/0 | 124.5 | 8 | 34.8 |
| 2/0 | 99.0 | 10 | 27.6 |
| 1/0 | 88.0 | 14 | 17.6 |
| 2 | 69.8 | 18 | 10.9 |
| 4 | 55.5 | 22 | 6.86 |
| 6 | 47.9 | - | - |

Ví dụ, một đoạn dây cỡ số 10 (10-gauge) có điện trở DC đầu-cuối (end-to-end) là 25 Ω sẽ có điện trở AC (hiệu dụng) là 2.182 kΩ ở tần số 10 MHz:

![](images/p088_2.png)

Xin nhớ rằng con số này *không phải* là trở kháng, và nó *không* xét bất kỳ hiệu ứng điện kháng nào, dù là điện cảm hay điện dung. Đây chỉ đơn giản là một con số ước tính điện trở thuần của conductor (sự cản trở dòng electron AC *có* tiêu tán power dưới dạng nhiệt), đã được hiệu chỉnh cho hiệu ứng bề mặt. Điện kháng, và hiệu ứng kết hợp của điện kháng và điện trở (trở kháng), là những chuyện hoàn toàn khác.

## 3.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jim Palmer** (tháng 6 năm 2001): Phát hiện và đề xuất sửa lỗi đánh máy trong phép tính số phức.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
