# Chương 4: ĐIỆN KHÁNG VÀ TRỞ KHÁNG – DUNG (REACTANCE AND IMPEDANCE – CAPACITIVE)

## 4.1 Mạch AC có resistor

![](images/p090_1.png)

Hình 4.1: Mạch AC thuần điện trở: điện áp và dòng điện cùng pha.

Nếu ta vẽ đồ thị dòng điện và điện áp của một mạch AC rất đơn giản gồm một nguồn và một resistor, (Hình 4.1) nó sẽ trông đại loại như thế này: (Hình 4.2)

Vì resistor cho qua một lượng dòng điện tỷ lệ thuận với điện áp trên nó tại mọi thời điểm, dạng sóng của dòng điện hoàn toàn cùng pha với dạng sóng của

![](images/p091_1.png)

Hình 4.2: Điện áp và dòng điện “cùng pha” trong mạch điện trở.

điện áp. Ta có thể xem bất kỳ thời điểm nào dọc theo trục ngang của đồ thị và so sánh các giá trị dòng điện và điện áp đó với nhau (bất kỳ cái nhìn “chụp nhanh” nào vào các giá trị của một sóng đều được gọi là *instantaneous values* (giá trị tức thời), nghĩa là các giá trị tại *thời khắc* đó). Khi giá trị tức thời của điện áp bằng không, dòng điện tức thời qua resistor cũng bằng không. Tương tự, tại thời điểm điện áp trên resistor ở đỉnh dương, dòng điện qua resistor cũng ở đỉnh dương, và cứ thế. Tại bất kỳ thời điểm nào dọc theo các sóng, Định luật Ohm đều đúng với các giá trị tức thời của điện áp và dòng điện.

Ta cũng có thể tính power tiêu tán bởi resistor này, và vẽ các giá trị đó trên cùng đồ thị: (Hình 4.3)

![](images/p091_2.png)

Hình 4.3: Power AC tức thời trong mạch điện trở luôn dương.

Hãy để ý rằng power không bao giờ có giá trị âm. Khi dòng điện dương (trên đường trục), điện áp cũng dương, cho ra power (p=ie) có giá trị dương. Ngược lại, khi dòng điện âm (dưới đường trục), điện áp cũng âm, cho ra giá trị power dương (một số âm nhân với một số âm bằng một số dương). “Cực tính” nhất quán này của power cho ta biết resistor luôn tiêu tán power, lấy nó từ nguồn và giải phóng nó dưới dạng năng lượng nhiệt. Dù dòng điện dương hay âm, resistor vẫn tiêu tán năng lượng.

## 4.2 Mạch AC có capacitor

Capacitor không hoạt động giống resistor. Trong khi resistor cho dòng electron qua nó tỷ lệ thuận với sụt áp, capacitor chống lại *sự thay đổi* điện áp bằng cách hút hoặc cấp dòng điện khi chúng nạp hoặc xả tới mức điện áp mới. Dòng electron “qua” capacitor tỷ lệ thuận với *tốc độ thay đổi* của điện áp trên capacitor. Sự chống lại thay đổi điện áp này là một dạng *reactance* (điện kháng) khác, nhưng là dạng hoàn toàn ngược với loại mà inductor thể hiện.

Biểu diễn bằng toán học, quan hệ giữa dòng điện “qua” capacitor và tốc độ thay đổi điện áp trên capacitor như sau:

![](images/p092_1.png)

Biểu thức *de/dt* là một biểu thức trong giải tích, nghĩa là tốc độ thay đổi của điện áp tức thời (e) theo thời gian, tính bằng volt trên giây. Điện dung (C) tính bằng Farad, và dòng điện tức thời (i), tất nhiên, tính bằng amp. Đôi khi bạn sẽ thấy tốc độ thay đổi điện áp tức thời theo thời gian được viết là dv/dt thay vì de/dt: dùng chữ thường (lower-case) “v” thay vì “e” để biểu diễn điện áp, nhưng nó có nghĩa y hệt. Để cho thấy điều gì xảy ra với dòng điện xoay chiều, hãy phân tích một mạch capacitor đơn giản: (Hình 4.4)

![](images/p092_2.png)

Hình 4.4: Mạch thuần điện dung: điện áp capacitor trễ pha 90<sup>o</sup> so với dòng điện capacitor

Nếu ta vẽ đồ thị dòng điện và điện áp của mạch rất đơn giản này, nó sẽ trông đại loại như thế này: (Hình 4.5)

![](images/p092_3.png)

Hình 4.5: Các dạng sóng của mạch thuần điện dung.

Hãy nhớ rằng dòng điện qua capacitor là phản ứng chống lại *sự thay đổi* điện áp trên nó. Do đó, dòng điện tức thời bằng không mỗi khi điện áp tức thời ở đỉnh (không thay đổi, hay độ dốc nằm ngang, trên sóng sin điện áp), và dòng điện tức thời ở đỉnh ở bất cứ chỗ nào điện áp tức thời thay đổi nhiều nhất (các điểm có độ dốc lớn nhất trên sóng điện áp, nơi nó cắt đường không). Kết quả là một sóng điện áp lệch pha -90<sup>o</sup> so với sóng dòng điện. Nhìn vào đồ thị, sóng dòng điện dường như “xuất phát trước” sóng điện áp; dòng điện “sớm pha” hơn điện áp, và điện áp “trễ pha” sau dòng điện. (Hình 4.6)

![](images/p093_1.png)

Hình 4.6: Trong mạch thuần điện dung, điện áp trễ pha 90<sup>o</sup> so với dòng điện.

Như bạn có thể đã đoán, chính sóng power bất thường mà ta đã thấy với mạch inductor đơn giản cũng có mặt trong mạch capacitor đơn giản: (Hình 4.7)

![](images/p093_2.png)

Hình 4.7: Trong mạch thuần điện dung, power tức thời có thể dương hoặc âm.

Cũng như với mạch inductor đơn giản, độ lệch pha 90 độ giữa điện áp và dòng điện cho ra một sóng power xoay chiều đều đặn giữa dương và âm. Điều này có nghĩa là capacitor không tiêu tán power khi nó phản ứng chống lại sự thay đổi điện áp; nó chỉ lần lượt hấp thụ và giải phóng power.

Sự chống lại thay đổi điện áp của capacitor chuyển thành sự chống lại điện áp xoay chiều nói chung, vốn theo định nghĩa luôn thay đổi độ lớn và chiều tức thời. Với bất kỳ độ lớn điện áp AC cho trước nào ở một tần số cho trước, một capacitor có kích thước cho trước sẽ “dẫn” một độ lớn dòng điện AC nhất định. Cũng như dòng điện qua resistor là hàm của điện áp trên resistor và điện trở mà resistor tạo ra, dòng điện AC qua capacitor là hàm của điện áp AC trên nó và *reactance* (điện kháng) mà capacitor tạo ra. Cũng như với inductor, điện kháng của capacitor được biểu diễn bằng ohm và ký hiệu bằng chữ X (hay cụ thể hơn là X<sub>C</sub>).

Vì capacitor “dẫn” dòng điện tỷ lệ với tốc độ thay đổi điện áp, chúng sẽ cho qua nhiều dòng điện hơn với điện áp thay đổi nhanh hơn (faster-changing) (vì chúng nạp và xả tới cùng các đỉnh điện áp trong thời gian ngắn hơn), và ít dòng điện hơn với điện áp thay đổi chậm hơn (slower-changing). Điều này có nghĩa là điện kháng tính bằng ohm của bất kỳ capacitor nào cũng tỷ lệ *nghịch* với tần số của dòng điện xoay chiều. (Bảng 4.1)

![](images/p094_1.png)

Bảng 4.1: Điện kháng của một capacitor 100 uF:

| **Tần số (Hertz)** | **Điện kháng (Ohm)** |
|---|---|
| 60 | 26.5258 |
| 120 | 13.2629 |
| 2500 | 0.6366 |

Xin lưu ý rằng quan hệ giữa dung kháng và tần số hoàn toàn ngược với quan hệ của cảm kháng. Dung kháng (tính bằng ohm) giảm khi tần số AC tăng. Ngược lại, cảm kháng (tính bằng ohm) tăng khi tần số AC tăng. Inductor chống lại dòng điện thay đổi nhanh hơn bằng cách tạo ra sụt áp lớn hơn; capacitor chống lại sụt áp thay đổi nhanh hơn bằng cách cho dòng điện lớn hơn đi qua.

Cũng như với inductor, số hạng 2πf của phương trình điện kháng có thể được thay bằng chữ cái Hy Lạp viết thường (lower-case) Omega (ω), được gọi là *angular velocity* (vận tốc góc) của mạch AC. Do đó, phương trình X<sub>C</sub> = 1/(2πfC) cũng có thể được viết là X<sub>C</sub> = 1/(ωC), với ω tính bằng đơn vị *radian mỗi giây*.

Dòng điện xoay chiều trong một mạch điện dung đơn giản bằng điện áp (tính bằng volt) chia cho dung kháng (tính bằng ohm), cũng như dòng điện xoay chiều hay một chiều trong một mạch điện trở đơn giản bằng điện áp (tính bằng volt) chia cho điện trở (tính bằng ohm). Mạch sau minh hoạ quan hệ toán học này bằng ví dụ: (Hình 4.8)

![](images/p094_2.png)

Hình 4.8: Dung kháng (Capacitive reactance).

![](images/p095_1.png)

Tuy nhiên, ta cần nhớ rằng ở đây điện áp và dòng điện không cùng pha. Như đã chỉ ra trước đó, dòng điện lệch pha +90<sup>o</sup> so với điện áp. Nếu ta biểu diễn các góc pha này của điện áp và dòng điện bằng toán học, ta có thể tính góc pha của sự cản trở dòng điện kiểu điện kháng của capacitor.

![](images/p095_2.png)

Hình 4.9: Trong capacitor, điện áp trễ pha 90<sup>o</sup> so với dòng điện.

Về mặt toán học, ta nói góc pha của sự cản trở dòng điện của capacitor là -90<sup>o</sup>, nghĩa là sự cản trở dòng điện của capacitor là một đại lượng ảo âm. (Hình 4.9) Góc pha của sự cản trở dòng điện kiểu điện kháng này trở nên cực kỳ quan trọng trong phân tích mạch, nhất là với các mạch AC phức tạp nơi điện kháng và điện trở tương tác với nhau. Sẽ có lợi khi biểu diễn sự cản trở dòng điện của *bất kỳ* linh kiện nào bằng số phức, chứ không chỉ bằng các đại lượng vô hướng của điện trở và điện kháng.

- **ÔN TẬP:**
- *Capacitive reactance* (dung kháng) là sự cản trở mà capacitor tạo ra đối với dòng điện xoay chiều do việc tích trữ và giải phóng năng lượng có lệch pha (phase-shifted) trong điện trường của nó. Điện kháng được ký hiệu bằng chữ in hoa “X” và được đo bằng ohm giống như điện trở (R).
- Dung kháng có thể được tính bằng công thức này: X<sub>C</sub> = 1/(2πfC)
- Dung kháng *giảm* khi tần số tăng. Nói cách khác, tần số càng cao thì nó càng ít cản trở (càng “dẫn” nhiều hơn) dòng electron AC.

## 4.3 Mạch resistor-capacitor nối tiếp

Trong mục trước, ta đã biết điều gì sẽ xảy ra trong các mạch AC đơn giản chỉ có resistor (resistor-only) và chỉ có capacitor (capacitor-only). Giờ ta sẽ kết hợp hai linh kiện này với nhau ở dạng nối tiếp và khảo sát các hiệu ứng. (Hình 4.10)

![](images/p096_1.png)

Hình 4.10: Mạch capacitor nối tiếp: điện áp trễ pha từ 0<sup>o</sup> tới 90<sup>o</sup> so với dòng điện.

Resistor sẽ tạo ra điện trở 5 Ω đối với dòng điện AC bất kể tần số, còn capacitor sẽ tạo ra điện kháng 26.5258 Ω đối với dòng điện AC ở 60 Hz. Vì điện trở của resistor là một số thực (5 Ω ∠0<sup>o</sup>, hay 5 + j0 Ω), và điện kháng của capacitor là một số ảo (26.5258 Ω ∠-90<sup>o</sup>, hay 0 - j26.5258 Ω), hiệu ứng kết hợp của hai linh kiện sẽ là một sự cản trở dòng điện bằng tổng phức của hai số đó. Thuật ngữ cho sự cản trở dòng điện dạng phức này là *impedance* (trở kháng), ký hiệu là Z, và nó cũng được biểu diễn bằng đơn vị ohm, giống như điện trở và điện kháng. Trong ví dụ trên, tổng trở kháng của mạch là:

![](images/p097_1.png)

Trở kháng liên hệ với điện áp và dòng điện đúng như bạn có thể chờ đợi, theo cách giống như điện trở trong Định luật Ohm:

![](images/p097_2.png)

Thực ra, đây là một dạng Định luật Ohm bao quát hơn nhiều so với dạng được dạy trong điện tử DC (E=IR), cũng như trở kháng là một cách biểu diễn sự cản trở dòng electron bao quát hơn nhiều so với điện trở đơn thuần. Bất kỳ điện trở và điện kháng nào, riêng rẽ hay kết hợp (nối tiếp/song song), đều có thể và nên được biểu diễn thành một trở kháng duy nhất.

Để tính dòng điện trong mạch trên, trước hết ta cần cho nguồn điện áp một mốc góc pha, thường được giả định bằng không. (Góc pha của trở kháng điện trở và trở kháng điện dung *luôn luôn* lần lượt là 0<sup>o</sup> và -90<sup>o</sup>, bất kể góc pha đã cho của điện áp hay dòng điện).

![](images/p097_3.png)

Cũng như với mạch thuần điện dung, sóng dòng điện sớm pha hơn sóng điện áp (của nguồn), dù lần này độ chênh là 79.325<sup>o</sup> thay vì trọn 90<sup>o</sup>. (Hình 4.11)

Như ta đã học trong chương điện cảm AC, phương pháp “bảng” để sắp xếp các đại lượng trong mạch là một công cụ rất hữu ích cho phân tích AC cũng như cho phân tích DC. Hãy đặt các con số đã biết của mạch nối tiếp này vào một bảng và tiếp tục phân tích bằng công cụ này:

![](images/p098_1.png)

Hình 4.11: Trong mạch R-C nối tiếp, điện áp trễ pha so với dòng điện (dòng điện sớm pha so với điện áp).

![](images/p098_2.png)

Dòng điện trong mạch nối tiếp là như nhau qua mọi linh kiện, nên các con số dòng điện đặt trong cột “Total” cũng có thể được phân bổ sang mọi cột khác:

![](images/p098_3.png)

Tiếp tục phân tích, ta có thể áp dụng Định luật Ohm (E=IR) *(ghi chú: đúng là E=IZ)* theo chiều dọc để xác định điện áp trên resistor và capacitor:

![](images/p099_1.png)

Hãy để ý rằng điện áp trên resistor có góc pha y hệt dòng điện qua nó, cho ta biết E và I cùng pha (chỉ với resistor). Điện áp trên capacitor có góc pha -10.675<sup>o</sup>, *nhỏ hơn* đúng 90<sup>o</sup> so với góc pha của dòng điện trong mạch. Điều này cho ta biết điện áp và dòng điện của capacitor vẫn lệch pha 90<sup>o</sup> với nhau.

Hãy kiểm tra các phép tính bằng SPICE: (Hình 4.12)

![](images/p099_2.png)

Hình 4.12: Mạch Spice: R-C.

```
ac r-c circuit
v1 1 0 ac 10 sin
r1 1 2 5
c1 2 0 100u
.ac lin 1 60 60
.print ac v(1,2) v(2,0) i(v1)
.print ac vp(1,2) vp(2,0) ip(v1)
.end
freq          v(1,2)      v(2)        i(v1)
6.000E+01     1.852E+00   9.827E+00   3.705E-01
freq          vp(1,2)     vp(2)       ip(v1)
6.000E+01     7.933E+01  -1.067E+01  -1.007E+02
```

![](images/p100_1.png)

Một lần nữa, SPICE in góc pha dòng điện một cách gây bối rối, với giá trị bằng góc pha thực cộng 180<sup>o</sup> (hoặc trừ 180<sup>o</sup>). Tuy nhiên, việc hiệu chỉnh con số này và kiểm tra xem kết quả của ta có đúng không là chuyện đơn giản. Trong trường hợp này, giá trị -100.7<sup>o</sup> do SPICE xuất ra cho góc pha dòng điện tương đương với 79.3<sup>o</sup> dương, đúng là khớp với con số 79.325<sup>o</sup> ta đã tính trước đó.

Một lần nữa, cần nhấn mạnh rằng các con số tính toán tương ứng với số đo điện áp và dòng điện thực tế (real-life) là các con số ở dạng *cực*, không phải dạng chữ nhật! Ví dụ, nếu ta thực sự lắp mạch resistor-capacitor nối tiếp này và đo điện áp trên resistor, voltmeter sẽ chỉ **1.8523** volt, chứ không phải 343.11 millivolt (phần thực dạng chữ nhật) hay 1.8203 volt (phần ảo dạng chữ nhật). Thiết bị đo thực nối với mạch thực cho ra số chỉ tương ứng với độ dài vector (độ lớn) của các con số tính toán. Dù dạng chữ nhật của ký hiệu số phức hữu ích để thực hiện phép cộng và phép trừ, nó là một dạng ký hiệu trừu tượng hơn dạng cực, dạng duy nhất tương ứng trực tiếp với số đo thực.

Trở kháng (Z) của mạch R-C nối tiếp có thể được tính khi biết điện trở (R) và dung kháng (X<sub>C</sub>). Vì E=IR, E=IX<sub>C</sub> và E=IZ, nên điện trở, điện kháng và trở kháng lần lượt tỷ lệ với điện áp. Do đó, sơ đồ phasor điện áp có thể được thay bằng một sơ đồ trở kháng tương tự. (Hình 4.13)

![](images/p100_2.png)

Hình 4.13: Mạch R-C nối tiếp: sơ đồ phasor trở kháng.

**Ví dụ:** Cho: Một resistor 40 Ω nối tiếp với một capacitor 88.42 microfarad. Tìm trở kháng ở 60 hertz.

X<sub>C</sub> = 1/(2πfC)

X<sub>C</sub> = 1/(2π·60·88.42×10<sup>−6</sup>)

X<sub>C</sub> = 30 Ω

Z = R - jX<sub>C</sub>

```
Z = 40 - j30
```

|Z| = sqrt(40<sup>2</sup> + (-30)<sup>2</sup>) = 50 Ω

∠Z = arctangent(-30/40) = -36.87<sup>o</sup>

Z = 40 - j30 = 50∠-36.87<sup>o</sup>

- **ÔN TẬP:**
- *Impedance* (trở kháng) là số đo tổng thể của sự cản trở dòng điện và là tổng phức (vector) của điện trở (“thực”) và điện kháng (“ảo”).
- Trở kháng (Z) được xử lý giống như điện trở (R) khi phân tích mạch nối tiếp: các trở kháng nối tiếp cộng lại để tạo thành tổng trở kháng. Chỉ cần nhớ thực hiện mọi phép tính ở dạng phức (không phải vô hướng)! Z<sub>Total</sub> = Z<sub>1</sub> + Z<sub>2</sub> + . . . Z<sub>n</sub>
- Xin lưu ý rằng các trở kháng luôn cộng lại khi nối tiếp, bất kể loại linh kiện nào tạo nên các trở kháng đó. Nghĩa là, trở kháng điện trở, trở kháng điện cảm và trở kháng điện dung đều được xử lý theo cùng một cách về mặt toán học.
- Một trở kháng thuần điện trở sẽ luôn có góc pha đúng bằng 0<sup>o</sup> (Z<sub>R</sub> = R Ω ∠ 0<sup>o</sup>).
- Một trở kháng thuần điện dung sẽ luôn có góc pha đúng bằng -90<sup>o</sup> (Z<sub>C</sub> = X<sub>C</sub> Ω ∠-90<sup>o</sup>).
- Định luật Ohm cho mạch AC: E = IZ ; I = E/Z ; Z = E/I
- Khi resistor và capacitor được trộn lẫn trong mạch, tổng trở kháng sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và -90<sup>o</sup>.
- Mạch AC nối tiếp có cùng các tính chất cơ bản như mạch DC nối tiếp: dòng điện đồng đều trên toàn mạch, các sụt áp cộng lại thành điện áp tổng, và các trở kháng cộng lại thành tổng trở kháng.

## 4.4 Mạch resistor-capacitor song song

Dùng các linh kiện cùng giá trị như trong mạch ví dụ nối tiếp, ta sẽ nối chúng song song và xem điều gì xảy ra: (Hình 4.14)

Vì nguồn power có cùng tần số như mạch ví dụ nối tiếp, và resistor và capacitor lần lượt có cùng giá trị điện trở và điện dung, nên chúng cũng phải có cùng giá trị trở kháng. Vậy ta có thể bắt đầu bảng phân tích với cùng các giá trị “đã cho”:

![](images/p102_1.png)

Hình 4.14: Mạch R-C song song.

![](images/p102_2.png)

Giờ đây là mạch song song, ta biết rằng điện áp là như nhau trên mọi linh kiện, nên ta có thể đặt con số điện áp tổng (10 volt ∠0<sup>o</sup>) vào mọi cột:

![](images/p102_3.png)

Giờ ta có thể áp dụng Định luật Ohm (I=E/Z) theo chiều dọc cho hai cột trong bảng, tính dòng điện qua resistor và dòng điện qua capacitor:

![](images/p103_1.png)

Cũng như với mạch DC, các dòng điện nhánh trong mạch AC song song cộng lại thành dòng điện tổng (lại là Định luật Kirchhoff về Dòng điện):

![](images/p103_2.png)

Cuối cùng, tổng trở kháng có thể được tính bằng Định luật Ohm (Z=E/I) theo chiều dọc trong cột “Total”. Như ta đã thấy trong chương điện cảm AC, trở kháng song song cũng có thể được tính bằng một công thức nghịch đảo giống hệt công thức dùng để tính điện trở song song. Đáng nói là quy tắc trở kháng song song này đúng bất kể loại trở kháng nào được đặt song song. Nói cách khác, không quan trọng là ta đang tính một mạch gồm các resistor song song, inductor song song, capacitor song song hay một tổ hợp nào đó của chúng: ở dạng trở kháng (Z), mọi số hạng đều chung một kiểu và có thể áp dụng đồng nhất vào cùng một công thức. Một lần nữa, công thức trở kháng song song trông như thế này:

![](images/p103_3.png)

Nhược điểm duy nhất khi dùng phương trình này là khối lượng công việc đáng kể cần để giải nó, nhất là khi không có máy tính có khả năng xử lý các đại lượng phức hỗ trợ. Dù ta tính tổng trở kháng của mạch song song theo cách nào (Định luật Ohm hay công thức nghịch đảo), ta sẽ đi tới cùng một con số:

![](images/p104_1.png)

- **ÔN TẬP:**
- Trở kháng (Z) được xử lý giống như điện trở (R) khi phân tích mạch song song: các trở kháng song song giảm đi để tạo thành tổng trở kháng, dùng công thức nghịch đảo. Chỉ cần nhớ thực hiện mọi phép tính ở dạng phức (không phải vô hướng)! Z<sub>Total</sub> = 1/(1/Z<sub>1</sub> + 1/Z<sub>2</sub> + . . . 1/Z<sub>n</sub>)
- Định luật Ohm cho mạch AC: E = IZ ; I = E/Z ; Z = E/I
- Khi resistor và capacitor được trộn lẫn trong mạch song song (cũng như trong mạch nối tiếp), tổng trở kháng sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và -90<sup>o</sup>. Dòng điện trong mạch sẽ có góc pha nằm đâu đó giữa 0<sup>o</sup> và +90<sup>o</sup>.
- Mạch AC song song có cùng các tính chất cơ bản như mạch DC song song: điện áp đồng đều trên toàn mạch, các dòng điện nhánh cộng lại thành dòng điện tổng, và các trở kháng giảm đi (qua công thức nghịch đảo) để tạo thành tổng trở kháng.

## 4.5 Những điểm “khó chiều” của capacitor

Cũng như với inductor, capacitor lý tưởng là một thiết bị thuần điện kháng, hoàn toàn không có hiệu ứng điện trở (tiêu tán power) nào. Tất nhiên, trong thế giới thực, không có gì hoàn hảo như vậy. Tuy nhiên, capacitor có ưu điểm là nhìn chung là linh kiện điện kháng *thuần* hơn inductor. Thiết kế và chế tạo một capacitor có điện trở nối tiếp nội thấp dễ hơn nhiều so với làm điều tương tự với một inductor. Kết quả thực tế là capacitor thực thường có góc pha trở kháng gần 90<sup>o</sup> (thực ra là -90<sup>o</sup>) hơn inductor. Do đó, chúng thường tiêu tán ít power hơn một inductor tương đương.

Capacitor cũng thường nhỏ hơn và nhẹ hơn các inductor tương đương, và vì điện trường của chúng gần như hoàn toàn nằm gọn giữa các bản cực (không như inductor, có từ trường tự nhiên có xu hướng lan ra ngoài kích thước của lõi), chúng ít có xu hướng phát hay thu “nhiễu” điện từ tới/từ các linh kiện khác. Vì những lý do này, người thiết kế mạch thường ưu tiên capacitor hơn inductor ở bất cứ chỗ nào thiết kế cho phép dùng một trong hai.

Capacitor có hiệu ứng điện trở đáng kể được gọi là *lossy* (có tổn hao), ám chỉ xu hướng tiêu tán (“làm mất”) power của chúng như một resistor. Nguồn gốc tổn hao của capacitor thường là vật liệu điện môi chứ không phải điện trở dây nào, vì chiều dài dây trong capacitor rất nhỏ.

Vật liệu điện môi có xu hướng phản ứng với điện trường biến thiên bằng cách sinh nhiệt. Hiệu ứng sinh nhiệt này biểu thị một sự tổn hao power, và tương đương với điện trở trong mạch. Hiệu ứng này rõ rệt hơn ở tần số cao hơn và thực tế có thể mạnh đến mức đôi khi được tận dụng trong các quy trình sản xuất để nung nóng vật liệu cách điện như nhựa! Vật bằng nhựa cần nung được đặt giữa hai tấm kim loại, nối với một nguồn điện áp AC tần số cao (high-frequency). Nhiệt độ được điều khiển bằng cách thay đổi điện áp hoặc tần số của nguồn, và các tấm kim loại không bao giờ phải chạm vào vật đang được nung.

Hiệu ứng này là không mong muốn với capacitor, nơi ta chờ đợi linh kiện hoạt động như một phần tử mạch thuần *điện kháng*. Một trong những cách giảm nhẹ hiệu ứng “tổn hao” điện môi là chọn vật liệu điện môi ít chịu ảnh hưởng của hiệu ứng này. Không phải mọi vật liệu điện môi đều “tổn hao” như nhau. Thang tương đối của tổn hao điện môi từ ít nhất tới nhiều nhất được cho trong Bảng 4.2.

Bảng 4.2: Tổn hao điện môi

| **Vật liệu** | **Tổn hao** |
|---|---|
| Chân không | Thấp |
| Không khí | - |
| Polystyrene | - |
| Mica | - |
| Thuỷ tinh | - |
| Gốm K thấp (Low-K) | - |
| Màng nhựa (Mylar) | - |
| Giấy | - |
| Gốm K cao (High-K) | - |
| Nhôm oxit | - |
| Tantalum pentoxide | cao |

Điện trở suất của điện môi thể hiện ra vừa như một điện trở nối tiếp vừa như một điện trở song song với điện dung thuần: (Hình 4.15)

May mắn là các điện trở ký sinh này thường có ảnh hưởng khiêm tốn (điện trở nối tiếp thấp và điện trở song song cao), ít đáng kể hơn nhiều so với các điện trở ký sinh có trong một inductor trung bình.

Capacitor điện phân, nổi tiếng với điện dung tương đối cao và điện áp làm việc thấp, cũng nổi tiếng là tổn hao nhiều, do cả đặc tính của lớp màng điện môi mỏng ở cấp vi mô lẫn chất điện phân dạng bột nhão. Trừ khi được chế tạo riêng cho AC, capacitor điện phân không bao giờ nên dùng với AC, trừ khi AC được trộn (phân cực) với một điện áp DC không đổi để capacitor không bao giờ phải chịu điện áp ngược. Ngay cả khi đó, đặc tính điện trở của chúng dù sao cũng có thể là một nhược điểm quá nặng đối với ứng dụng.

![](images/p106_1.png)

Hình 4.15: Capacitor thực có cả điện trở nối tiếp lẫn điện trở song song.

## 4.6 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
