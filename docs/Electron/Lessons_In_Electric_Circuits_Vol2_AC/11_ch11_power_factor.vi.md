# Chương 11: POWER FACTOR (HỆ SỐ CÔNG SUẤT)

## 11.1 Power trong mạch AC điện trở và điện kháng

Hãy xét một mạch cho hệ thống power AC một pha (single-phase), trong đó một nguồn điện áp AC 120 volt, 60 Hz đang cấp power cho một load điện trở: (Hình 11.1)

![](images/p362_1.png)

Hình 11.1: Nguồn AC kích một load thuần điện trở.

![](images/p363_1.png)

Trong ví dụ này, dòng điện tới load sẽ là 2 amp, RMS. Power tiêu tán tại load sẽ là 240 watt. Vì load này thuần điện trở (không có điện kháng), dòng điện cùng pha với điện áp, và các phép tính trông tương tự như trong một mạch DC tương đương. Nếu vẽ các dạng sóng điện áp, dòng điện và power của mạch này, nó sẽ trông như Hình 11.2.

![](images/p363_2.png)

Hình 11.2: Dòng điện cùng pha với điện áp trong mạch điện trở.

Hãy để ý rằng dạng sóng power luôn dương, không bao giờ âm đối với mạch điện trở này. Điều này có nghĩa là power luôn bị load điện trở tiêu tán, và không bao giờ được trả về nguồn như với load điện kháng. Nếu nguồn là một máy phát cơ khí, sẽ cần lượng năng lượng cơ khí tương ứng 240 watt (khoảng 1/3 mã lực) để quay trục.

Cũng hãy để ý rằng dạng sóng power không cùng tần số với điện áp hay dòng điện! Thay vào đó, tần số của nó *gấp đôi* tần số của dạng sóng điện áp hoặc dòng điện. Tần số khác nhau này ngăn ta biểu diễn power trong mạch AC bằng cùng ký hiệu phức (dạng chữ nhật hoặc dạng cực) như dùng cho điện áp, dòng điện và trở kháng, vì dạng ký hiệu toán học này ngụ ý quan hệ pha không đổi. Khi tần số không giống nhau, quan hệ pha thay đổi liên tục.

Nghe có vẻ lạ, nhưng cách tốt nhất để tiến hành tính toán power AC là dùng ký hiệu *vô hướng* (scalar), và xử lý mọi quan hệ pha liên quan bằng lượng giác.

Để so sánh, hãy xét một mạch AC đơn giản với một load thuần điện kháng ở Hình 11.3.

![](images/p364_1.png)

Hình 11.3: Mạch AC với một load thuần điện kháng (điện cảm).

![](images/p364_2.png)

Hình 11.4: Power không bị tiêu tán trong một load thuần điện kháng. Mà nó lần lượt được hấp thụ từ nguồn và trả về nguồn.

Hãy để ý rằng power luân phiên đều nhau giữa các chu kỳ dương và âm. (Hình 11.4) Điều này có nghĩa là power lần lượt được hấp thụ từ nguồn và trả về nguồn. Nếu nguồn là một máy phát cơ khí, (trên thực tế) sẽ không cần năng lượng cơ khí ròng nào để quay trục, vì load không dùng power nào. Trục máy phát sẽ dễ quay, và inductor sẽ không ấm lên như resistor.

Giờ hãy xét một mạch AC với load gồm cả điện cảm lẫn điện trở ở Hình 11.5.

![](images/p365_1.png)

Hình 11.5: Mạch AC có cả điện kháng lẫn điện trở.

![](images/p365_2.png)

Ở tần số 60 Hz, điện cảm 160 millihenry cho ta cảm kháng 60.319 Ω. Điện kháng này kết hợp với điện trở 60 Ω tạo thành tổng trở kháng load 60 + j60.319 Ω, hay 85.078 Ω ∠45.152<sup>o</sup>. Nếu ta không quan tâm tới góc pha (lúc này ta chưa quan tâm), ta có thể tính dòng điện trong mạch bằng cách lấy độ lớn dạng cực của nguồn điện áp (120 volt) chia cho độ lớn dạng cực của trở kháng (85.078 Ω). Với điện áp nguồn power 120 volt RMS, dòng điện load của ta là 1.410 amp. Đây là con số mà một ammeter RMS sẽ chỉ nếu được nối nối tiếp với resistor và inductor.

Ta đã biết rằng linh kiện điện kháng tiêu tán power bằng không, vì chúng hấp thụ power từ phần còn lại của mạch và trả power về cho nó với lượng bằng nhau. Do đó, mọi cảm kháng trong load này cũng sẽ tiêu tán power bằng không. Thứ duy nhất còn lại để tiêu tán power ở đây là phần điện trở của trở kháng load. Nếu xem đồ thị dạng sóng điện áp, dòng điện và tổng power của mạch này, ta thấy tổ hợp này hoạt động thế nào ở Hình 11.6.

![](images/p366_1.png)

Hình 11.6: Một mạch điện trở/điện kháng kết hợp tiêu tán nhiều power hơn lượng nó trả về nguồn. Điện kháng không tiêu tán power; nhưng resistor thì có.

Cũng như với bất kỳ mạch điện kháng nào, power luân phiên giữa các giá trị tức thời dương và âm theo thời gian. Trong một mạch thuần điện kháng, sự luân phiên giữa power dương và âm đó được chia đều, dẫn tới power tiêu tán ròng bằng không. Tuy nhiên, trong các mạch có cả điện trở lẫn điện kháng như mạch này, dạng sóng power vẫn sẽ luân phiên giữa dương và âm, nhưng lượng power dương sẽ vượt quá lượng power âm. Nói cách khác, load điện cảm/điện trở kết hợp sẽ tiêu thụ nhiều power hơn lượng nó trả về nguồn.

Nhìn đồ thị dạng sóng power, hẳn rõ ràng là sóng ở phía dương của đường tâm lâu hơn ở phía âm, cho thấy load hấp thụ nhiều power hơn lượng được trả về mạch. Phần power ít ỏi được trả về là do điện kháng; sự mất cân bằng giữa power dương và âm là do điện trở khi nó tiêu tán năng lượng ra khỏi mạch (thường dưới dạng nhiệt). Nếu nguồn là một máy phát cơ khí, lượng năng lượng cơ khí cần để quay trục sẽ là lượng power trung bình giữa các chu kỳ power dương và âm.

Biểu diễn toán học power trong mạch AC là một thách thức, vì sóng power không cùng tần số với điện áp hay dòng điện. Hơn nữa, góc pha của power có ý nghĩa khá khác với góc pha của điện áp hay dòng điện. Trong khi góc của điện áp hay dòng điện biểu diễn một *độ lệch về thời gian* tương đối giữa hai sóng, góc pha của power biểu diễn một *tỷ số* giữa power tiêu tán và power được trả về. Vì power AC khác điện áp hay dòng điện AC theo cách này, thực ra dễ có được các con số power hơn bằng cách tính với các đại lượng *vô hướng* của điện áp, dòng điện, điện trở và điện kháng so với cố suy ra nó từ các đại lượng *vector*, hay *phức*, của điện áp, dòng điện và trở kháng mà ta đã làm việc cho tới giờ.

- **ÔN TẬP:**
- Trong một mạch thuần điện trở, mọi power của mạch đều bị (các) resistor tiêu tán. Điện áp và dòng điện cùng pha với nhau.
- Trong một mạch thuần điện kháng, (các) load không tiêu tán power nào của mạch. Thay vào đó, power lần lượt được hấp thụ từ nguồn AC và trả về nguồn AC. Điện áp và dòng điện lệch pha 90<sup>o</sup> với nhau.
- Trong một mạch gồm cả điện trở lẫn điện kháng, (các) load sẽ tiêu tán nhiều power hơn lượng trả về, nhưng chắc chắn sẽ có một phần power bị tiêu tán và một phần chỉ được hấp thụ rồi trả về. Điện áp và dòng điện trong một mạch như vậy sẽ lệch pha một giá trị nào đó trong khoảng 0<sup>o</sup> tới 90<sup>o</sup>.

## 11.2 Power thực, power phản kháng và power biểu kiến (True, Reactive, and Apparent power)

Ta biết rằng các load điện kháng như inductor và capacitor tiêu tán power bằng không, nhưng việc chúng có sụt áp và hút dòng điện tạo ra ấn tượng sai lầm rằng chúng thực sự *có* tiêu tán power. “Power ảo” (phantom power) này được gọi là *reactive power* (power phản kháng), và nó được đo bằng một đơn vị gọi là *Volt-Amps-Reactive* (VAR), thay vì watt. Ký hiệu toán học của power phản kháng (đáng tiếc) là chữ in hoa Q. Lượng power thực tế được dùng, hay bị tiêu tán, trong một mạch được gọi là *true power* (power thực), và nó được đo bằng watt (ký hiệu bằng chữ in hoa P, như mọi khi). Tổ hợp của power phản kháng và power thực được gọi là *apparent power* (power biểu kiến), và nó là tích của điện áp và dòng điện của mạch, không xét tới góc pha. Power biểu kiến được đo bằng đơn vị *Volt-Amps* (VA) và được ký hiệu bằng chữ in hoa S.

Theo quy tắc, power thực là hàm của các phần tử tiêu tán của mạch, thường là điện trở (R). Power phản kháng là hàm của điện kháng (X) của mạch. Power biểu kiến là hàm của tổng trở kháng (Z) của mạch. Vì ta đang làm việc với các đại lượng vô hướng để tính power, mọi đại lượng phức ban đầu như điện áp, dòng điện và trở kháng phải được biểu diễn bằng *độ lớn dạng cực* của chúng, không phải bằng các thành phần chữ nhật thực hay ảo. Ví dụ, nếu tôi đang tính power thực từ dòng điện và điện trở, tôi phải dùng độ lớn dạng cực của dòng điện, chứ không chỉ phần “thực” hay “ảo” của dòng điện. Nếu tôi đang tính power biểu kiến từ điện áp và trở kháng, cả hai đại lượng vốn là phức này phải được quy về độ lớn dạng cực của chúng cho phép tính vô hướng.

Có nhiều phương trình power liên hệ ba loại power với điện trở, điện kháng và trở kháng (tất cả đều dùng đại lượng vô hướng):

![](images/p368_1.png)

Xin lưu ý rằng có hai phương trình cho mỗi phép tính power thực và power phản kháng. Có ba phương trình để tính power biểu kiến, trong đó P=IE *(ghi chú: đúng là S=IE)* *chỉ* hữu ích cho mục đích đó. Hãy khảo sát các mạch sau và xem ba loại power này liên hệ với nhau như thế nào cho: một load thuần điện trở ở Hình 11.7, một load thuần điện kháng ở Hình 11.8, và một load điện trở/điện kháng ở Hình 11.9.

Chỉ có load điện trở:

![](images/p368_2.png)

Hình 11.7: Power thực, power phản kháng và power biểu kiến cho một load thuần điện trở.

Chỉ có load điện kháng: Load điện trở/điện kháng: Ba loại power này – thực, phản kháng và biểu kiến – liên hệ với nhau theo dạng lượng giác. Ta gọi đây là *power triangle* (tam giác power): (Hình 11.10).

Dùng các định luật lượng giác, ta có thể giải ra độ dài của bất kỳ cạnh nào (lượng của bất kỳ loại power nào), khi biết độ dài của hai cạnh kia, hoặc độ dài của một cạnh và một góc.

![](images/p369_1.png)

Hình 11.8: Power thực, power phản kháng và power biểu kiến cho một load thuần điện kháng.

![](images/p369_2.png)

Hình 11.9: Power thực, power phản kháng và power biểu kiến cho một load điện trở/điện kháng.

![](images/p370_1.png)

Hình 11.10: Tam giác power liên hệ power biểu kiến với power thực và power phản kháng.

- **ÔN TẬP:**
- Power bị load tiêu tán được gọi là *true power* (power thực). Power thực được ký hiệu bằng chữ P và được đo bằng đơn vị Watt (W).
- Power chỉ được hấp thụ và trả về trong load do tính chất điện kháng của nó được gọi là *reactive power* (power phản kháng). Power phản kháng được ký hiệu bằng chữ Q và được đo bằng đơn vị Volt-Amps-Reactive (VAR).
- Tổng power trong một mạch AC, cả phần bị tiêu tán lẫn phần được hấp thụ/trả về, được gọi là *apparent power* (power biểu kiến). Power biểu kiến được ký hiệu bằng chữ S và được đo bằng đơn vị Volt-Amps (VA).
- Ba loại power này liên hệ với nhau theo lượng giác. Trong một tam giác vuông, P = độ dài cạnh kề, Q = độ dài cạnh đối, và S = độ dài cạnh huyền. Góc đối diện bằng góc pha của trở kháng (Z) của mạch.

## 11.3 Tính power factor

Như đã nói trước đây, góc của “tam giác power” này biểu thị bằng đồ hoạ tỷ số giữa lượng power bị tiêu tán (hay *tiêu thụ*) và lượng power được hấp thụ/trả về. Nó cũng tình cờ là cùng góc với góc của trở kháng mạch ở dạng cực. Khi được biểu diễn dưới dạng phân số, tỷ số giữa power thực và power biểu kiến này được gọi là *power factor* (hệ số công suất) của mạch này. Vì power thực và power biểu kiến lần lượt tạo thành cạnh kề và cạnh huyền của một tam giác vuông, tỷ số power factor cũng bằng cosin của góc pha đó. Dùng các giá trị từ mạch ví dụ vừa rồi:

![](images/p371_1.png)

Cần lưu ý rằng power factor, giống như mọi phép đo tỷ số, là một đại lượng *không có đơn vị*.

Với mạch thuần điện trở, power factor bằng 1 (hoàn hảo), vì power phản kháng bằng không. Ở đây, tam giác power sẽ trông như một đường nằm ngang, vì cạnh đối (power phản kháng) sẽ có độ dài bằng không.

Với mạch thuần điện cảm, power factor bằng không, vì power thực bằng không. Ở đây, tam giác power sẽ trông như một đường thẳng đứng, vì cạnh kề (power thực) sẽ có độ dài bằng không.

Điều tương tự có thể nói cho một mạch thuần điện dung. Nếu không có linh kiện tiêu tán (điện trở) nào trong mạch, thì power thực phải bằng không, khiến mọi power trong mạch đều là thuần phản kháng. Tam giác power cho một mạch thuần điện dung một lần nữa sẽ là một đường thẳng đứng (chỉ xuống dưới thay vì lên trên như với mạch thuần điện cảm).

Power factor có thể là một khía cạnh quan trọng cần xét trong mạch AC, vì bất kỳ power factor nào nhỏ hơn 1 đều có nghĩa là dây dẫn của mạch phải mang nhiều dòng điện hơn mức cần thiết nếu mạch không có điện kháng để cấp cùng lượng power (thực) tới load điện trở. Nếu mạch ví dụ vừa rồi là thuần điện trở, ta đã có thể cấp trọn 169.256 watt tới load với cùng 1.410 amp dòng điện, thay vì chỉ 119.365 watt mà nó hiện đang tiêu tán với cùng lượng dòng điện đó. Power factor kém làm cho hệ thống cấp power kém hiệu quả.

Một cách nghịch lý, power factor kém có thể được hiệu chỉnh bằng cách thêm một load khác vào mạch, hút một lượng power phản kháng bằng và ngược, để triệt tiêu ảnh hưởng của cảm kháng của load. Cảm kháng chỉ có thể bị triệt tiêu bởi dung kháng, nên ta phải thêm một *capacitor* song song vào mạch ví dụ làm load bổ sung. Tác dụng của hai điện kháng đối nghịch song song này là đưa tổng trở kháng của mạch về bằng tổng điện trở của nó (làm góc pha trở kháng bằng, hoặc ít nhất gần hơn, không).

Vì ta biết power phản kháng (chưa hiệu chỉnh) là 119.998 VAR (điện cảm), ta cần tính kích thước capacitor đúng để tạo ra cùng lượng power phản kháng (điện dung). Vì capacitor này sẽ nối trực tiếp song song với nguồn (có điện áp đã biết), ta sẽ dùng công thức power bắt đầu từ điện áp và điện kháng:

![](images/p372_1.png)

Hãy dùng giá trị capacitor làm tròn 22 µF và xem điều gì xảy ra với mạch: (Hình 11.11)

![](images/p372_2.png)

Hình 11.11: Capacitor song song hiệu chỉnh power factor trễ pha của load điện cảm. V2 và các số node: 0, 1, 2 và 3 liên quan tới SPICE, và tạm thời có thể bỏ qua.

![](images/p373_1.png)

Power factor của mạch, nhìn chung, đã được cải thiện đáng kể. Dòng điện chính đã giảm từ 1.41 amp xuống 994.7 milliamp, trong khi power tiêu tán tại resistor load vẫn không đổi ở 119.365 watt. Power factor gần bằng 1 hơn nhiều:

![](images/p373_2.png)

Vì góc trở kháng vẫn là số dương, ta biết rằng mạch, nhìn chung, vẫn thiên về điện cảm hơn điện dung. Nếu nỗ lực hiệu chỉnh power factor của ta hoàn toàn trúng đích (on-target), ta đã có được góc trở kháng đúng bằng không, tức thuần điện trở. Nếu ta thêm một capacitor quá lớn song song, ta sẽ có góc trở kháng âm, cho thấy mạch thiên về điện dung hơn điện cảm.

Một mô phỏng SPICE của mạch ở (Hình 11.11) cho thấy tổng điện áp và tổng dòng điện gần như cùng pha. File mạch SPICE có một nguồn điện áp (voltage-source) không volt (V2) nối tiếp với capacitor để có thể đo dòng điện capacitor. Thời điểm bắt đầu 200 msec ( thay vì 0) trong câu lệnh phân tích quá độ cho phép các điều kiện DC ổn định trước khi thu thập dữ liệu. Xem listing SPICE “pf.cir power factor”.

Đồ thị Nutmeg của các dòng điện khác nhau so với điện áp đặt vào V<sub>total</sub> được cho ở (Hình 11.12). Tham chiếu là V<sub>total</sub>, mà mọi phép đo khác được so sánh với nó. Đó là vì điện áp đặt vào, V<sub>total</sub>, xuất hiện trên các nhánh song song của mạch. Không có dòng điện nào chung cho mọi linh kiện. Ta có thể so sánh các dòng điện đó với V<sub>total</sub>.

Hãy để ý rằng tổng dòng điện (I<sub>total</sub>) cùng pha với điện áp đặt vào (V<sub>total</sub>), cho thấy góc pha gần bằng không. Điều này không phải ngẫu nhiên. Hãy để ý rằng dòng điện trễ pha I<sub>L</sub> của inductor lẽ ra đã khiến tổng dòng điện có pha trễ ở đâu đó giữa (I<sub>total</sub>)

```
pf.cir power factor
V1 1 0 sin(0 170 60)
C1 1 3 22uF
v2 3 0 0
L1 1 2 160mH
R1 2 0 60
# resolution stop start
.tran 1m     200m 160m
.end
```

![](images/p374_1.png)

Hình 11.12: Góc pha bằng không do V<sub>total</sub> và I<sub>total</sub> cùng pha (in-phase). I<sub>L</sub> trễ pha so với V<sub>total</sub> được hiệu chỉnh bởi I<sub>C</sub> sớm pha.

và I<sub>L</sub>. Tuy nhiên, dòng điện capacitor sớm pha, I<sub>C</sub>, bù cho dòng điện inductor trễ pha. Kết quả là góc pha (phase-angle) của tổng dòng điện nằm ở đâu đó giữa dòng điện inductor và dòng điện capacitor. Hơn nữa, tổng dòng điện đó (I<sub>total</sub>) đã bị buộc cùng pha (in-phase) với tổng điện áp đặt vào (V<sub>total</sub>), nhờ tính toán một giá trị capacitor phù hợp.

Vì tổng điện áp và dòng điện cùng pha, tích của hai dạng sóng này, tức power, sẽ luôn dương suốt một chu kỳ 60 Hz, là power thực như ở Hình 11.2. Nếu góc pha (phase-angle) không được hiệu chỉnh về không (PF=1), tích sẽ âm ở những chỗ phần dương của một dạng sóng chồng lên phần âm của dạng sóng kia như ở Hình 11.6. Power âm được trả ngược về máy phát. Nó không thể bán được; nhưng nó có làm lãng phí power trong điện trở của các đường dây điện giữa load và máy phát. Capacitor song song khắc phục vấn đề này.

Hãy để ý rằng việc giảm tổn hao đường dây áp dụng cho các đường dây từ máy phát tới điểm đặt capacitor hiệu chỉnh power factor. Nói cách khác, vẫn có dòng điện tuần hoàn giữa capacitor và load điện cảm. Điều này thường không phải là vấn đề vì bộ hiệu chỉnh power factor được đặt gần chính load gây ra vấn đề đó, chẳng hạn một motor cảm ứng.

Cần lưu ý rằng quá nhiều điện dung trong mạch AC cũng sẽ dẫn tới power factor thấp y như quá nhiều điện cảm. Bạn phải cẩn thận không hiệu chỉnh quá mức (over-correct) khi thêm điện dung vào mạch AC. Bạn cũng phải *rất* cẩn thận dùng đúng loại capacitor cho công việc (có định mức đủ cho điện áp hệ thống power và các xung điện áp thỉnh thoảng do sét đánh, cho vận hành AC liên tục, và có khả năng chịu các mức dòng điện dự kiến).

Nếu một mạch chủ yếu là điện cảm, ta nói power factor của nó là *trễ pha* (lagging) (vì sóng dòng điện của mạch trễ pha sau sóng điện áp đặt vào). Ngược lại, nếu một mạch chủ yếu là điện dung, ta nói power factor của nó là *sớm pha* (leading). Do đó, mạch ví dụ của ta bắt đầu với power factor 0.705 trễ pha, và được hiệu chỉnh thành power factor 0.999 trễ pha.

- **ÔN TẬP:**
- Power factor kém trong mạch AC có thể được “hiệu chỉnh”, hay thiết lập lại (re-established) ở giá trị gần 1, bằng cách thêm một điện kháng song song ngược với tác dụng của điện kháng của load. Nếu điện kháng của load có bản chất điện cảm (điều gần như luôn luôn xảy ra), cái cần để hiệu chỉnh power factor kém là *điện dung* song song.

## 11.4 Hiệu chỉnh power factor trong thực tế

Khi cần hiệu chỉnh power factor kém trong một hệ thống power AC, có lẽ bạn sẽ không có được điều kiện lý tưởng là biết chính xác điện cảm của load tính bằng henry để dùng cho tính toán. Bạn có thể may mắn có một thiết bị gọi là *power factor meter* (đồng hồ đo hệ số công suất) để cho biết power factor là bao nhiêu (một số trong khoảng 0 tới 1), và power biểu kiến (có thể tính bằng cách lấy số đọc voltmeter tính bằng volt nhân với số đọc ammeter tính bằng amp). Trong những hoàn cảnh kém thuận lợi hơn, bạn có thể phải dùng oscilloscope để so sánh dạng sóng điện áp và dòng điện, đo độ lệch pha tính bằng *độ* và tính power factor bằng cosin của độ lệch pha đó.

Nhiều khả năng nhất là bạn sẽ có một wattmeter để đo power thực, số đọc của nó có thể được so sánh với giá trị power biểu kiến tính được (từ tích các số đo tổng điện áp và tổng dòng điện). Từ các giá trị power thực và power biểu kiến, bạn có thể xác định power phản kháng và power factor. Hãy làm một bài ví dụ để xem cách làm: (Hình 11.13)

![](images/p376_1.png)

Hình 11.13: Wattmeter đọc power thực; tích các số đọc của voltmeter và ammeter cho power biểu kiến.

Trước hết, ta cần tính power biểu kiến theo kVA. Ta có thể làm điều này bằng cách nhân điện áp load với dòng điện load:

![](images/p376_2.png)

Như ta thấy, 2.308 kVA là con số lớn hơn nhiều so với 1.5 kW, cho ta biết power factor trong mạch này khá kém (nhỏ hơn 1 đáng kể). Giờ ta tính power factor của load này bằng cách chia power thực cho power biểu kiến:

![](images/p376_3.png)

Dùng giá trị power factor này, ta có thể vẽ một tam giác power, và từ đó xác định power phản kháng của load này: (Hình 11.14)

Để xác định đại lượng tam giác chưa biết (power phản kháng), ta dùng Định lý Pythagore “ngược”, khi biết độ dài cạnh huyền (power biểu kiến) và độ dài cạnh kề (power thực):

![](images/p377_1.png)

Hình 11.14: Power phản kháng có thể được tính từ power thực và power biểu kiến.

![](images/p377_2.png)

Nếu load này là một motor điện, hoặc hầu như bất kỳ load AC công nghiệp nào khác, nó sẽ có power factor trễ pha (điện cảm), nghĩa là ta sẽ phải hiệu chỉnh nó bằng một *capacitor* có kích thước phù hợp, đấu song song. Giờ khi đã biết lượng power phản kháng (1.754 kVAR), ta có thể tính kích thước capacitor cần để triệt tiêu ảnh hưởng của nó:

![](images/p378_1.png)

Làm tròn kết quả này thành 80 µF, ta có thể đặt capacitor cỡ đó vào mạch và tính kết quả: (Hình 11.15)

![](images/p378_2.png)

Hình 11.15: Capacitor song song hiệu chỉnh load trễ pha (điện cảm).

Một capacitor 80 µF sẽ có dung kháng 33.157 Ω, cho dòng điện 7.238 amp, và power phản kháng tương ứng 1.737 kVAR (*chỉ* cho capacitor). Vì dòng điện của capacitor lệch pha 180<sup>o</sup> so với phần đóng góp điện cảm của load vào dòng điện hút, power phản kháng của capacitor sẽ trừ trực tiếp khỏi power phản kháng của load, dẫn tới:

![](images/p378_3.png)

Tất nhiên, việc hiệu chỉnh này sẽ không làm thay đổi lượng power thực mà load tiêu thụ, nhưng sẽ làm giảm đáng kể power biểu kiến, và tổng dòng điện hút từ nguồn 240 Volt: (Hình 11.16)

![](images/p379_1.png)

Hình 11.16: Tam giác power trước và sau khi hiệu chỉnh bằng capacitor.

Power biểu kiến mới có thể được tìm từ các giá trị power thực và power phản kháng mới, dùng dạng chuẩn của Định lý Pythagore:

![](images/p380_1.png)

Điều này cho power factor đã hiệu chỉnh là (1.5kW / 1.5009 kVA), tức 0.99994, và tổng dòng điện mới là (1.50009 kVA / 240 Volts), tức 6.25 amp, một cải thiện đáng kể so với giá trị chưa hiệu chỉnh 9.615 amp! Tổng dòng điện thấp hơn này sẽ chuyển thành tổn hao nhiệt ít hơn trong dây dẫn của mạch, nghĩa là hiệu suất hệ thống cao hơn (ít power bị lãng phí hơn).

## 11.5 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
