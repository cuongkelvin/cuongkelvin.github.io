# Chương 9: TRANSFORMER (TRANSFORMERS)

## 9.1 Hỗ cảm và hoạt động cơ bản

Giả sử ta quấn một cuộn dây cách điện quanh một vòng vật liệu sắt từ và cấp điện cho cuộn dây này bằng một nguồn điện áp AC: (Hình 9.1 (a))

![](images/p229_1.png)

Hình 9.1: Cuộn dây cách điện trên vòng sắt từ có cảm kháng, làm giới hạn dòng điện AC.

Là một inductor, ta sẽ chờ đợi cuộn dây lõi sắt (iron-core) này chống lại điện áp đặt vào bằng cảm kháng của nó, giới hạn dòng điện qua cuộn dây như các phương trình X<sub>L</sub> = 2πfL và I=E/X (hay I=E/Z) dự đoán. Tuy nhiên, cho mục đích của ví dụ này, ta cần xem xét chi tiết hơn sự tương tác giữa điện áp, dòng điện và từ thông trong thiết bị.

Định luật Kirchhoff về điện áp mô tả tổng đại số của mọi điện áp trong một vòng phải bằng không. Trong ví dụ này, ta có thể áp dụng định luật cơ bản này của điện để mô tả các điện áp tương ứng của nguồn và của cuộn inductor. Ở đây, cũng như trong bất kỳ mạch một nguồn, một load (one-source, one-load) nào, điện áp sụt trên load phải bằng điện áp do nguồn cấp, giả định không có điện áp sụt dọc theo điện trở của các dây nối. Nói cách khác, load (cuộn inductor) phải tạo ra một điện áp chống lại có độ lớn bằng nguồn, để nó có thể cân bằng với điện áp nguồn và tạo ra tổng điện áp đại số trong vòng bằng không. Điện áp chống lại này từ đâu mà ra? Nếu load là một resistor (Hình 9.1 (b)), sụt áp bắt nguồn từ tổn hao năng lượng điện, tức “ma sát” của electron chạy qua điện trở. Với một inductor lý tưởng (dây cuộn không có điện trở), điện áp chống lại đến từ một cơ chế khác: *phản ứng* đối với từ thông biến thiên trong lõi sắt. Khi dòng điện AC thay đổi, từ thông Φ thay đổi. Từ thông biến thiên cảm ứng một sức phản điện động (counter EMF).

Michael Faraday đã phát hiện ra quan hệ toán học giữa từ thông (Φ) và điện áp cảm ứng bằng phương trình này:

![](images/p229_2.png)

Điện áp tức thời (điện áp sụt tại bất kỳ thời điểm nào) trên một cuộn dây bằng số vòng của cuộn dây đó quanh lõi (N) nhân với tốc độ thay đổi (rate-of-change) tức thời của từ thông (dΦ/dt) móc vòng qua cuộn dây. Khi vẽ đồ thị, (Hình 9.2) điều này hiện ra thành một bộ sóng sin (giả định nguồn điện áp dạng sin), sóng từ thông trễ pha 90<sup>o</sup> sau sóng điện áp:

![](images/p230_1.png)

Hình 9.2: Từ thông trễ pha 90<sup>o</sup> so với điện áp đặt vào vì từ thông tỷ lệ với một tốc độ thay đổi, dΦ/dt.

Từ thông qua một vật liệu sắt từ tương tự như dòng điện qua một conductor: phải có một lực nào đó thúc đẩy thì nó mới xảy ra. Trong mạch điện, lực thúc đẩy này là điện áp (còn gọi là sức điện động (electromotive force), hay EMF). Trong “mạch” từ, lực thúc đẩy này là *magnetomotive force* (sức từ động), hay *mmf*. Sức từ động (mmf) và từ thông (Φ) liên hệ với nhau qua một tính chất của vật liệu từ gọi là *reluctance* (từ trở) (đại lượng sau được ký hiệu bằng một chữ “R” trông khá lạ (strange-looking)):

![](images/p230_2.png)

Trong ví dụ của ta, mmf cần để tạo ra từ thông biến thiên này (Φ) phải được cấp bởi một dòng điện biến thiên qua cuộn dây. Sức từ động do một cuộn dây nam châm điện tạo ra bằng lượng dòng điện qua cuộn dây đó (tính bằng amp) nhân với số vòng của cuộn dây quanh lõi (đơn vị SI của mmf là *ampe-vòng (amp-turn)*). Vì quan hệ toán học giữa từ thông và mmf là tỷ lệ thuận, và vì quan hệ toán học giữa mmf và dòng điện cũng là tỷ lệ thuận (không có tốc độ thay đổi (rates-of-change) nào trong cả hai phương trình), dòng điện qua cuộn dây sẽ cùng pha (in-phase) với sóng từ thông như ở (Hình 9.3)

Đây là lý do dòng điện xoay chiều qua một inductor trễ pha 90<sup>o</sup> so với dạng sóng điện áp đặt vào: vì đó là điều cần để tạo ra một từ thông biến thiên mà tốc độ thay đổi (rate-of-change) của nó tạo ra một điện áp chống lại cùng pha (in-phase) với điện áp đặt vào. Do chức năng cung cấp lực từ hoá (mmf) cho lõi, dòng điện này đôi khi được gọi là *magnetizing current* (dòng điện từ hoá).

Cần nói rằng dòng điện qua một inductor lõi sắt (iron-core) không hoàn toàn có dạng sin (hình sóng sin (sine-wave shaped)), do đường cong từ hoá B/H phi tuyến của sắt. Thực tế, nếu

![](images/p231_1.png)

Hình 9.3: Từ thông, giống như dòng điện, trễ pha 90<sup>o</sup> so với điện áp đặt vào.

inductor được chế tạo rẻ tiền, dùng càng ít sắt càng tốt, mật độ từ thông có thể đạt mức cao (tiến gần bão hoà), dẫn tới dạng sóng dòng điện từ hoá trông đại loại như Hình 9.4

![](images/p231_2.png)

Hình 9.4: Khi mật độ từ thông tiến gần bão hoà, dạng sóng dòng điện từ hoá bị méo.

Khi một vật liệu sắt từ tiến gần tới bão hoà từ thông, cần các mức lực từ trường (mmf) lớn không tương xứng để tạo ra những mức tăng bằng nhau của từ thông (Φ). Vì mmf tỷ lệ với dòng điện qua cuộn từ hoá (mmf = NI, trong đó “N” là số vòng dây trong cuộn và “I” là dòng điện qua nó), những mức tăng lớn của mmf cần để cung cấp mức tăng từ thông cần thiết dẫn tới những mức tăng lớn của dòng điện cuộn dây. Do đó, dòng điện cuộn dây tăng mạnh ở các đỉnh để duy trì một dạng sóng từ thông không bị méo, giải thích cho các nửa chu kỳ (half-cycles) hình chuông (bell-shaped) của dạng sóng dòng điện trong đồ thị trên.

Tình hình còn phức tạp hơn do tổn hao năng lượng trong lõi sắt. Các hiệu ứng từ trễ và dòng điện xoáy cùng góp phần làm méo và làm phức tạp thêm dạng sóng dòng điện, khiến nó càng kém dạng sin và làm thay đổi pha của nó thành trễ hơi ít hơn 90<sup>o</sup> sau dạng sóng điện áp đặt vào. Dòng điện cuộn dây này, kết quả của tổng mọi hiệu ứng từ trong lõi (từ hoá dΦ/dt cộng với tổn hao từ trễ, tổn hao dòng điện xoáy, v.v.), được gọi là *exciting current* (dòng điện kích từ). Sự méo dòng điện kích từ của một inductor lõi sắt (iron-core) có thể được giảm thiểu nếu nó được thiết kế cho và vận hành ở mật độ từ thông rất thấp. Nói chung, điều này đòi hỏi một lõi có diện tích tiết diện (cross-sectional) lớn, khiến inductor cồng kềnh và đắt tiền. Tuy nhiên, để đơn giản, ta sẽ giả định lõi ví dụ của ta còn xa bão hoà và không có tổn hao nào, cho ra dòng điện kích từ hoàn toàn dạng sin.

Như ta đã thấy trong chương về inductor, việc có một dạng sóng dòng điện lệch pha 90<sup>o</sup> so với dạng sóng điện áp tạo ra một trạng thái trong đó power lần lượt được inductor hấp thụ và trả lại cho mạch. Nếu inductor là lý tưởng (không có điện trở dây, không có tổn hao lõi từ, v.v.), nó sẽ tiêu tán power bằng không.

Giờ hãy xét cùng thiết bị inductor đó, chỉ khác là lần này có thêm một cuộn dây thứ hai (Hình 9.5) quấn quanh cùng lõi sắt. Cuộn thứ nhất sẽ được gọi là cuộn *primary* (sơ cấp), còn cuộn thứ hai sẽ được gọi là cuộn *secondary* (thứ cấp):

![](images/p232_1.png)

Hình 9.5: Lõi sắt từ với cuộn sơ cấp (được kích bằng AC) và cuộn thứ cấp.

Nếu cuộn thứ cấp này chịu cùng sự thay đổi từ thông như cuộn sơ cấp (điều phải xảy ra, giả định từ thông được giữ trọn vẹn trong lõi chung), và có cùng số vòng quanh lõi, một điện áp có độ lớn và pha bằng điện áp đặt vào sẽ được cảm ứng dọc theo chiều dài của nó. Trong đồ thị sau, (Hình 9.6) dạng sóng điện áp cảm ứng được vẽ nhỏ hơn một chút so với dạng sóng điện áp nguồn chỉ để phân biệt cái này với cái kia:

Hiệu ứng này được gọi là *mutual inductance* (hỗ cảm): sự cảm ứng điện áp trong một cuộn dây để đáp ứng với sự thay đổi dòng điện trong cuộn dây kia. Giống như điện cảm thông thường (tự cảm), nó được đo bằng đơn vị Henry, nhưng không giống điện cảm thông thường, nó được ký hiệu bằng chữ in hoa “M” thay vì chữ “L”:

![](images/p233_1.png)

Hình 9.6: Cuộn thứ cấp hở mạch thấy cùng từ thông Φ như cuộn sơ cấp. Do đó điện áp thứ cấp cảm ứng e<sub>s</sub> có cùng độ lớn và pha với điện áp sơ cấp e<sub>p.</sub>

![](images/p233_2.png)

Sẽ không có dòng điện nào trong cuộn thứ cấp, vì nó đang hở mạch (open-circuited). Tuy nhiên, nếu ta nối một resistor load vào nó, một dòng điện xoay chiều sẽ chạy qua cuộn dây, cùng pha (in-phase) với điện áp cảm ứng (vì điện áp trên một resistor và dòng điện qua nó *luôn luôn* cùng pha (in-phase) với nhau). (Hình 9.7)

Thoạt đầu, ta có thể chờ đợi dòng điện cuộn thứ cấp này gây thêm từ thông trong lõi. Thực ra thì không. Nếu có thêm từ thông được cảm ứng trong lõi, nó sẽ làm cảm ứng thêm điện áp trong cuộn sơ cấp (hãy nhớ rằng e = dΦ/dt). Điều này không thể xảy ra, vì điện áp cảm ứng của cuộn sơ cấp phải giữ nguyên độ lớn và pha để cân bằng với điện áp đặt vào, theo định luật Kirchhoff về điện áp. Do đó, từ thông trong lõi không thể bị dòng điện cuộn thứ cấp ảnh hưởng. Tuy nhiên, thứ *có* thay đổi là lượng mmf trong mạch từ.

Sức từ động được tạo ra bất cứ khi nào electron chuyển động qua một sợi dây. Thông thường, mmf này đi kèm với từ thông, theo phương trình “Định luật Ohm cho từ” mmf=ΦR. Tuy nhiên, trong trường hợp này, không được phép có thêm từ thông, nên cách duy nhất để mmf của cuộn thứ cấp có thể tồn tại là nếu cuộn sơ cấp tạo ra một mmf đối kháng, có độ lớn bằng và ngược pha. Quả thật, đây là điều xảy ra, một dòng điện xoay chiều hình thành trong cuộn sơ cấp – lệch pha 180<sup>o</sup> so với dòng điện cuộn thứ cấp – để tạo ra mmf đối kháng này và ngăn thêm từ thông trong lõi. Các ký hiệu cực tính và mũi tên chiều dòng điện đã được thêm vào hình minh hoạ để làm rõ quan hệ pha: (Hình 9.8)

Nếu bạn thấy quá trình này hơi khó hiểu, đừng lo. Động lực học transformer là một chủ đề

![](images/p234_1.png)

Hình 9.7: Load điện trở trên cuộn thứ cấp có điện áp và dòng điện cùng pha (in-phase).

![](images/p234_2.png)

Hình 9.8: Từ thông giữ không đổi khi có load. Tuy nhiên, cuộn thứ cấp có load tạo ra một mmf đối kháng.

phức tạp. Điều quan trọng cần hiểu là: khi một điện áp AC được đặt vào cuộn sơ cấp, nó tạo ra một từ thông trong lõi, từ thông này cảm ứng điện áp AC trong cuộn thứ cấp cùng pha (in-phase) với điện áp nguồn. Bất kỳ dòng điện nào được hút qua cuộn thứ cấp để cấp điện cho load đều cảm ứng một dòng điện tương ứng trong cuộn sơ cấp, hút dòng điện từ nguồn.

Hãy để ý cuộn sơ cấp đang hoạt động như một load đối với nguồn điện áp AC, và cuộn thứ cấp đang hoạt động như một nguồn đối với resistor. Thay vì năng lượng chỉ lần lượt được hấp thụ và trả lại cho mạch cuộn sơ cấp, giờ năng lượng được *ghép* (coupled) sang cuộn thứ cấp, nơi nó được đưa tới một load tiêu tán (tiêu thụ năng lượng (energy-consuming)). Theo những gì nguồn “biết”, nó đang trực tiếp cấp điện cho resistor. Tất nhiên, cũng có thêm một dòng điện cuộn sơ cấp trễ pha 90<sup>o</sup> so với điện áp đặt vào, vừa đủ để từ hoá lõi nhằm tạo ra điện áp cần thiết để cân bằng với nguồn (*dòng điện kích từ*).

Ta gọi loại thiết bị này là *transformer* (biến áp), vì nó biến đổi năng lượng điện thành năng lượng từ, rồi lại thành năng lượng điện. Vì hoạt động của nó phụ thuộc vào cảm ứng điện từ giữa hai cuộn dây đứng yên và một từ thông có độ lớn và “cực tính” biến thiên, transformer tất yếu là thiết bị AC. Ký hiệu sơ đồ của nó trông như hai inductor (cuộn dây) dùng chung một lõi từ: (Hình 9.9)

![](images/p235_1.png)

Hình 9.9: Ký hiệu sơ đồ của transformer gồm hai ký hiệu inductor, ngăn cách bởi các đường thẳng biểu thị lõi sắt từ.

Hai cuộn inductor dễ dàng phân biệt trong ký hiệu trên. Cặp đường thẳng đứng biểu diễn một lõi sắt chung cho cả hai inductor. Dù nhiều transformer có vật liệu lõi sắt từ, có một số loại không có, các inductor cấu thành của chúng được liên kết từ với nhau qua không khí.

Bức ảnh sau cho thấy một transformer power loại dùng trong chiếu sáng phóng điện khí (gas-discharge). Ở đây, có thể thấy rõ hai cuộn inductor quấn quanh một lõi sắt. Dù hầu hết các thiết kế transformer bọc cuộn dây và lõi trong một khung kim loại để bảo vệ, transformer cụ thể này để hở cho dễ xem nên rất phù hợp cho mục đích minh hoạ: (Hình 9.10)

Có thể thấy cả hai cuộn dây ở đây với lớp cách điện vecni màu đồng (copper-colored). Cuộn trên lớn hơn cuộn dưới, có số “vòng” quanh lõi nhiều hơn. Trong transformer, các cuộn inductor thường được gọi là *windings* (cuộn quấn), ám chỉ quy trình sản xuất trong đó dây được *quấn* (wound) quanh vật liệu lõi. Như được mô hình hoá trong ví dụ ban đầu của ta, inductor được cấp điện của transformer được gọi là cuộn *primary* (sơ cấp), còn cuộn không được cấp điện được gọi là cuộn *secondary* (thứ cấp).

Trong bức ảnh tiếp theo, Hình 9.11, một transformer được cắt làm đôi, để lộ tiết diện (cross-section) của lõi sắt cũng như cả hai cuộn dây. Giống như transformer trình bày trước đó, transformer này cũng dùng cuộn sơ cấp và cuộn thứ cấp có số vòng khác nhau. Cũng có thể thấy cỡ dây khác nhau giữa cuộn sơ cấp và cuộn thứ cấp. Lý do cho sự khác biệt cỡ dây này sẽ được làm rõ trong mục tiếp theo của chương này. Ngoài ra, trong bức ảnh này có thể thấy lõi sắt được làm từ nhiều lá mỏng (lá thép (laminations)) thay vì một

![](images/p236_1.png)

Hình 9.10: Ví dụ một transformer cho chiếu sáng phóng điện khí (gas-discharge).

khối đặc. Lý do cho điều này cũng sẽ được giải thích trong một mục sau của chương này.

![](images/p236_2.png)

Hình 9.11: Mặt cắt tiết diện (cross-section) transformer cho thấy lõi và các cuộn dây.

Có thể dễ dàng minh hoạ hoạt động transformer đơn giản bằng SPICE, lập cuộn sơ cấp và cuộn thứ cấp của transformer mô phỏng thành một cặp inductor “tương hỗ”. (Hình 9.12) Hệ số ghép từ trường được cho ở cuối dòng “`k`” trong mô tả mạch SPICE, ví dụ này được đặt rất gần mức hoàn hảo (1.000). Hệ số này mô tả hai inductor “liên kết” chặt với nhau về mặt từ đến mức nào. Hai inductor này được ghép từ càng tốt thì sự truyền năng lượng giữa chúng càng hiệu quả.

Lưu ý: các resistor R<sub>bogus</sub> là cần thiết để thoả mãn một số điểm “khó chiều” của SPICE. Resistor thứ nhất phá

![](images/p237_1.png)

Hình 9.12: Mạch Spice cho các inductor ghép.

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 100
l2 3 5 100
** This line tells SPICE that the two inductors
** l1 and l2 are magnetically ‘‘linked’’ together
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 1k
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end
```

vòng liên tục giữa nguồn điện áp và L<sub>1</sub>, thứ mà SPICE không cho phép. Resistor thứ hai tạo một đường dẫn tới ground (node 0) từ mạch thứ cấp, cần thiết vì SPICE không thể hoạt động với bất kỳ mạch nào không nối ground.

```
freq          v(2)        i(v1)
6.000E+01     1.000E+01   9.975E-03   Primary winding

freq          v(3,5)      i(vi1)
6.000E+01     9.962E+00   9.962E-03   Secondary winding
```

Hãy để ý rằng với điện cảm bằng nhau cho cả hai cuộn dây (mỗi cuộn 100 Henry), điện áp và dòng điện AC của hai cuộn gần như bằng nhau. Sự chênh lệch giữa dòng điện sơ cấp và thứ cấp là dòng điện từ hoá đã nói trước đó: dòng điện trễ pha 90<sup>o</sup> cần để từ hoá lõi. Như thấy ở đây, nó thường rất nhỏ so với dòng điện sơ cấp do load cảm ứng ra, nên dòng điện sơ cấp và thứ cấp gần như bằng nhau. Điều bạn đang thấy ở đây khá điển hình cho hiệu suất transformer. Bất cứ hiệu suất nào dưới 95% đều bị coi là kém đối với các thiết kế transformer power hiện đại, và việc truyền power này diễn ra mà không có bộ phận chuyển động hay linh kiện nào khác bị mài mòn.

Nếu ta giảm điện trở load để hút nhiều dòng điện hơn với cùng lượng điện áp, ta thấy dòng điện qua cuộn sơ cấp tăng lên tương ứng. Dù nguồn power AC không được nối trực tiếp với điện trở load (mà được “ghép” điện từ), lượng dòng điện hút từ nguồn sẽ gần như bằng lượng dòng điện sẽ được hút nếu load được nối trực tiếp với nguồn. Hãy xem kỹ hai mô phỏng SPICE tiếp theo, cho thấy điều gì xảy ra với các giá trị resistor load khác nhau:

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 100
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
** Note load resistance value of 200 ohms
rload 4 5 200
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   4.679E-02

freq          v(3,5)      i(vi1)
6.000E+01     9.348E+00   4.674E-02
```

Hãy để ý dòng điện sơ cấp bám sát dòng điện thứ cấp như thế nào. Trong mô phỏng đầu tiên, cả hai dòng điện đều xấp xỉ 10 mA, nhưng giờ cả hai đều khoảng 47 mA. Trong mô phỏng thứ hai này, hai dòng điện gần bằng nhau hơn, vì dòng điện từ hoá vẫn như trước còn dòng điện load đã tăng. Cũng hãy để ý điện áp thứ cấp đã giảm đi một chút với load nặng hơn (dòng điện lớn hơn). Hãy thử một mô phỏng khác với giá trị điện trở load còn thấp hơn nữa (15 Ω):

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 100
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 15
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   1.301E-01

freq          v(3,5)      i(vi1)
6.000E+01     1.950E+00   1.300E-01
```

Dòng điện load của ta giờ là 0.13 amp, tức 130 mA, cao hơn đáng kể so với lần trước. Dòng điện sơ cấp vẫn gần như bằng, nhưng hãy để ý điện áp thứ cấp đã giảm xuống thấp hơn nhiều so với điện áp sơ cấp (1.95 volt so với 10 volt ở sơ cấp). Lý do là một điểm không hoàn hảo trong thiết kế transformer của ta: vì điện cảm sơ cấp và thứ cấp không liên kết *hoàn hảo* (hệ số `k` bằng 0.999 thay vì 1.000) nên có điện cảm “ký sinh” hay “*leakage*” (rò). Nói cách khác, một phần từ trường không móc vòng qua cuộn thứ cấp, và do đó không thể ghép năng lượng sang nó: (Hình 9.13)

Do đó, từ thông “rò” này chỉ tích trữ và trả năng lượng về mạch nguồn qua tự cảm (self-inductance), thực chất hoạt động như một trở kháng nối tiếp trong cả mạch sơ cấp lẫn thứ cấp. Điện áp sụt trên trở kháng nối tiếp này, dẫn tới điện áp load giảm: điện áp trên load bị “sụt” khi dòng điện load tăng. (Hình 9.14)

Nếu ta đổi thiết kế transformer để có ghép từ tốt hơn giữa cuộn sơ cấp và cuộn thứ cấp, các con số điện áp giữa cuộn sơ cấp và cuộn thứ cấp sẽ lại gần bằng nhau hơn nhiều:

Ở đây ta thấy điện áp thứ cấp đã trở lại bằng điện áp sơ cấp, và dòng điện thứ cấp cũng bằng dòng điện sơ cấp. Đáng tiếc là chế tạo một transformer thực với mức ghép trọn vẹn như vậy là rất khó. Một giải pháp dung hoà là thiết kế cả cuộn sơ cấp lẫn thứ cấp với điện cảm nhỏ hơn, chiến lược ở đây là tổng điện cảm nhỏ hơn dẫn tới điện cảm “rò” nhỏ hơn để gây rắc rối, với bất kỳ mức độ kém hiệu quả ghép

![](images/p240_1.png)

Hình 9.13: Điện cảm rò là do từ thông không cắt qua cả hai cuộn dây.

![](images/p240_2.png)

Hình 9.14: Mạch tương đương mô hình hoá điện cảm rò thành các inductor nối tiếp độc lập với “transformer lý tưởng”.

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 100
l2 3 5 100
** Coupling factor = 0.99999 instead of 0.999
k l1 l2 0.99999
vi1 3 4 ac 0
rload 4 5 15
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end
freq          v(2)        i(v1)
6.000E+01     1.000E+01   6.658E-01
freq          v(3,5)      i(vi1)
6.000E+01     9.987E+00   6.658E-01
```

từ cho trước nào. Điều này dẫn tới điện áp load gần lý tưởng hơn với cùng load (nặng, dòng điện lớn) và cùng hệ số ghép:

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
** inductance = 1 henry instead of 100 henrys
l1 2 0 1
l2 3 5 1
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 15
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   6.664E-01
freq          v(3,5)      i(vi1)
6.000E+01     9.977E+00   6.652E-01
```

Chỉ đơn giản bằng cách dùng cuộn sơ cấp và thứ cấp có điện cảm nhỏ hơn, điện áp load cho load nặng (dòng điện lớn) này đã được đưa trở lại gần mức lý tưởng (9.977 volt). Tới đây, ta có thể hỏi: “Nếu chỉ cần điện cảm nhỏ hơn là đạt hiệu năng gần lý tưởng (near-ideal) dưới load nặng, thì sao phải lo về hiệu quả ghép làm gì? Nếu không thể chế tạo transformer với ghép hoàn hảo, nhưng lại dễ thiết kế cuộn dây có điện cảm thấp, thì sao không chế tạo mọi transformer với cuộn dây điện cảm thấp (low-inductance) và có hiệu suất tuyệt vời ngay cả khi ghép từ kém?”

Câu trả lời cho câu hỏi này nằm trong một mô phỏng khác: cùng transformer điện cảm thấp (low-inductance) đó, nhưng lần này với load nhẹ hơn (dòng điện nhỏ hơn) 1 kΩ thay vì 15 Ω:

Với điện cảm cuộn dây thấp hơn, điện áp sơ cấp và thứ cấp gần bằng nhau hơn, nhưng dòng điện sơ cấp và thứ cấp thì không. Trong trường hợp cụ thể này, dòng điện sơ cấp là 28.35 mA còn dòng điện thứ cấp chỉ là 9.990 mA: dòng điện ở sơ cấp gần gấp ba ở thứ cấp. Tại sao vậy? Với điện cảm nhỏ hơn trong cuộn sơ cấp, cảm kháng nhỏ hơn, và do đó dòng điện từ hoá lớn hơn nhiều. Một lượng đáng kể dòng điện qua cuộn sơ cấp chỉ dùng để từ hoá lõi thay vì *truyền* năng lượng hữu ích sang cuộn thứ cấp và load.

Một transformer lý tưởng với cuộn sơ cấp và thứ cấp giống hệt nhau sẽ thể hiện điện áp và dòng điện bằng nhau ở cả hai bộ cuộn dây với mọi điều kiện load. Trong một thế giới hoàn hảo, trans-

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 1
l2 3 5 1
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 1k
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   2.835E-02
freq          v(3,5)      i(vi1)
6.000E+01     9.990E+00   9.990E-03
```

former sẽ truyền power điện từ sơ cấp sang thứ cấp trơn tru như thể load được nối trực tiếp vào nguồn power sơ cấp, hoàn toàn không có transformer ở đó. Tuy nhiên, có thể thấy mục tiêu lý tưởng này chỉ đạt được nếu có sự ghép từ thông *hoàn hảo* giữa cuộn sơ cấp và cuộn thứ cấp. Vì điều này không thể đạt được, transformer phải được thiết kế để hoạt động trong những dải điện áp và load dự kiến nhất định, nhằm đạt hiệu năng càng gần lý tưởng càng tốt. Hiện giờ, điều quan trọng nhất cần ghi nhớ là nguyên lý hoạt động cơ bản của transformer: truyền power từ mạch sơ cấp sang mạch thứ cấp qua ghép điện từ.

- **ÔN TẬP:**
- *Mutual inductance* (hỗ cảm) là khi từ thông của hai hay nhiều inductor được “liên kết” sao cho điện áp được cảm ứng trong một cuộn dây tỷ lệ với tốc độ thay đổi (rate-of-change) của dòng điện trong một cuộn khác.
- *Transformer* (biến áp) là một thiết bị làm từ hai hay nhiều inductor, một trong số đó được cấp điện AC, cảm ứng một điện áp AC trên inductor thứ hai. Nếu inductor thứ hai được nối với một load, power sẽ được ghép điện từ từ nguồn power của inductor thứ nhất sang load đó.
- Inductor được cấp điện trong transformer được gọi là *primary winding* (cuộn sơ cấp). Inductor không được cấp điện trong transformer được gọi là *secondary winding* (cuộn thứ cấp).
- Từ thông trong lõi (Φ) trễ pha 90<sup>o</sup> sau dạng sóng điện áp nguồn. Dòng điện mà cuộn sơ cấp hút từ nguồn để tạo ra từ thông này được gọi là *magnetizing current* (dòng điện từ hoá), và nó cũng trễ pha 90<sup>o</sup> so với điện áp nguồn.
- Tổng dòng điện sơ cấp trong một transformer không tải được gọi là *exciting current* (dòng điện kích từ), gồm dòng điện từ hoá cộng với bất kỳ dòng điện bổ sung nào cần để bù tổn hao lõi. Nó không bao giờ có dạng sin hoàn hảo trong một transformer thực, nhưng có thể được làm gần sin hơn nếu transformer được thiết kế và vận hành sao cho mật độ từ thông được giữ ở mức tối thiểu.
- Từ thông lõi cảm ứng một điện áp trong bất kỳ cuộn dây nào quấn quanh lõi. (Các) điện áp cảm ứng về lý tưởng là cùng pha (in- phase) với điện áp nguồn của cuộn sơ cấp và có cùng hình dạng sóng.
- Bất kỳ dòng điện nào được load hút qua cuộn thứ cấp đều sẽ được “phản ánh” sang cuộn sơ cấp và được hút từ nguồn điện áp, như thể nguồn đang trực tiếp cấp điện cho một load tương tự.

## 9.2 Transformer tăng áp (Step-up) và hạ áp (step-down)

Cho tới giờ, ta đã quan sát các mô phỏng transformer trong đó cuộn sơ cấp và cuộn thứ cấp có điện cảm giống hệt nhau, cho mức điện áp và dòng điện xấp xỉ bằng nhau ở cả hai mạch. Tuy nhiên, việc điện áp và dòng điện bằng nhau giữa phía sơ cấp và phía thứ cấp của transformer không phải là chuẩn mực cho mọi transformer. Nếu điện cảm của hai cuộn dây không bằng nhau, một điều thú vị xảy ra:

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 10000
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 1k
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   9.975E-05    Primary winding
freq          v(3,5)      i(vi1)
6.000E+01     9.962E-01   9.962E-04    Secondary winding
```

Hãy để ý điện áp thứ cấp nhỏ hơn xấp xỉ mười lần so với điện áp sơ cấp (0.9962 volt so với 10 volt), trong khi dòng điện thứ cấp lớn hơn xấp xỉ mười lần (0.9962 mA so với 0.09975 mA). Thứ ta có ở đây là một thiết bị *hạ* điện áp mười lần và *tăng* dòng điện mười lần: (Hình 9.15)

Đây quả là một thiết bị rất hữu ích. Với nó, ta có thể dễ dàng nhân hoặc chia điện áp và dòng điện trong mạch AC. Thật vậy, transformer đã biến việc truyền tải power điện đường dài (long-distance) thành hiện thực khả thi, vì điện áp AC có thể được “tăng lên” (stepped up) và dòng điện được “hạ xuống” (stepped down) để giảm tổn hao power do điện trở dây dọc theo các đường dây power nối nhà máy phát điện với

![](images/p244_1.png)

Hình 9.15: Tỷ số vòng dây 10:1 cho tỷ số điện áp sơ cấp:thứ cấp 10:1 và tỷ số dòng điện sơ cấp:thứ cấp 1:10.

các load. Ở cả hai đầu (cả máy phát lẫn các load), mức điện áp được transformer hạ xuống để vận hành an toàn hơn và thiết bị rẻ hơn. Transformer làm tăng điện áp từ sơ cấp sang thứ cấp (số vòng cuộn thứ cấp nhiều hơn số vòng cuộn sơ cấp) được gọi là transformer *tăng áp (step-up)*. Ngược lại, transformer được thiết kế để làm điều hoàn toàn ngược lại được gọi là transformer *hạ áp (step-down)*.

Hãy xem lại (re-examine) một bức ảnh đã trình bày ở mục trước: (Hình 9.16)

![](images/p244_2.png)

Hình 9.16: Mặt cắt tiết diện (cross-section) transformer cho thấy cuộn sơ cấp và thứ cấp, cao vài inch (khoảng 10 cm).

Đây là một transformer hạ áp (step-down), bằng chứng là số vòng cao của cuộn sơ cấp và số vòng thấp của cuộn thứ cấp. Là một thiết bị hạ áp (step-down), transformer này chuyển power điện áp cao, dòng điện nhỏ (high-voltage, low-current) thành power điện áp thấp, dòng điện lớn (low-voltage, high-current). Dây cỡ lớn hơn (larger-gauge) dùng trong cuộn thứ cấp là cần thiết do dòng điện tăng. Cuộn sơ cấp, vốn không phải dẫn nhiều dòng điện như vậy, có thể làm từ dây cỡ nhỏ hơn (smaller-gauge).

Trong trường hợp bạn thắc mắc, *hoàn toàn có thể* vận hành ngược bất kỳ loại transformer nào trong hai loại này (cấp điện cho cuộn thứ cấp bằng một nguồn AC và để cuộn sơ cấp cấp điện cho một load) để thực hiện chức năng ngược lại: một transformer tăng áp (step-up) có thể hoạt động như hạ áp (step-down) và ngược lại. Tuy nhiên, như ta đã thấy ở mục đầu chương này, vận hành hiệu quả một transformer đòi hỏi điện cảm từng cuộn dây được thiết kế cho những dải điện áp và dòng điện vận hành cụ thể, nên nếu một transformer được dùng “ngược” như vậy thì nó phải được dùng trong các thông số thiết kế điện áp và dòng điện ban đầu của từng cuộn dây, kẻo nó tỏ ra kém hiệu quả (hoặc kẻo nó bị *hỏng* do điện áp hoặc dòng điện quá mức!).

Transformer thường được chế tạo theo cách mà không dễ thấy dây nào dẫn tới cuộn sơ cấp và dây nào dẫn tới cuộn thứ cấp. Một quy ước dùng trong ngành công nghiệp power điện để giúp giảm nhầm lẫn là dùng ký hiệu “H” cho cuộn điện áp cao hơn (higher-voltage) (cuộn sơ cấp trong thiết bị hạ áp (step-down); cuộn thứ cấp trong thiết bị tăng áp (step-up)) và ký hiệu “X” cho cuộn điện áp thấp hơn (lower-voltage). Do đó, một transformer power đơn giản sẽ có các dây được ghi nhãn “H<sub>1</sub>”, “H<sub>2</sub>”, “X<sub>1</sub>” và “X<sub>2</sub>”. Việc đánh số các dây (H<sub>1</sub> so với H<sub>2</sub>, v.v.) thường có ý nghĩa, điều mà ta sẽ tìm hiểu ở phần sau của chương này.

Việc điện áp và dòng điện bị “chuyển bậc” theo hai chiều ngược nhau (một lên, một xuống) hoàn toàn hợp lý khi bạn nhớ lại rằng power bằng điện áp nhân dòng điện, và nhận ra rằng transformer không thể *tạo ra* power, chỉ chuyển đổi nó. Bất kỳ thiết bị nào có thể xuất ra nhiều power hơn lượng nó nhận vào đều vi phạm *Law of Energy Conservation* (Định luật bảo toàn năng lượng) trong vật lý, tức năng lượng không thể được tạo ra hay bị phá huỷ, chỉ được chuyển đổi. Cũng như với ví dụ transformer đầu tiên ta đã xem, hiệu suất truyền power từ phía sơ cấp sang phía thứ cấp của thiết bị là rất tốt.

Ý nghĩa thực tế của điều này càng rõ hơn khi xét một phương án thay thế: trước khi có transformer hiệu suất cao, việc chuyển đổi mức điện áp/dòng điện chỉ có thể đạt được bằng các bộ motor/máy phát. Hình vẽ một bộ motor/máy phát cho thấy nguyên lý cơ bản liên quan: (Hình 9.17)

![](images/p245_1.png)

Hình 9.17: Motor-máy phát minh hoạ nguyên lý cơ bản của transformer.

Trong một cỗ máy như vậy, một motor được ghép cơ khí với một máy phát, máy phát được thiết kế để tạo ra mức điện áp và dòng điện mong muốn tại tốc độ quay của motor. Dù cả motor lẫn máy phát đều là những thiết bị khá hiệu quả, việc dùng cả hai theo cách này làm cộng dồn sự kém hiệu quả của chúng, khiến hiệu suất tổng thể ở khoảng 90% hoặc thấp hơn. Hơn nữa, vì các bộ motor/máy phát hiển nhiên cần bộ phận chuyển động, mài mòn cơ khí và cân bằng là những yếu tố ảnh hưởng tới cả tuổi thọ lẫn hiệu năng. Ngược lại, transformer có thể chuyển đổi mức điện áp và dòng điện AC với hiệu suất rất cao mà không có bộ phận chuyển động nào, giúp việc phân phối và sử dụng power điện rộng khắp mà ta coi là đương nhiên trở thành khả thi.

Công bằng mà nói, cần lưu ý rằng các bộ motor/máy phát không hẳn đã bị transformer làm cho lỗi thời trong *mọi* ứng dụng. Dù transformer rõ ràng vượt trội so với bộ motor/máy phát trong việc chuyển đổi mức điện áp và dòng điện AC, chúng không thể chuyển power AC từ tần số này sang tần số khác, hoặc (tự chúng) chuyển DC thành AC hay ngược lại. Các bộ motor/máy phát có thể làm tất cả những điều này khá đơn giản, dù có những hạn chế về hiệu suất và yếu tố cơ khí đã mô tả. Các bộ motor/máy phát cũng có một tính chất độc đáo là tích trữ động năng: tức là nếu nguồn power của motor bị ngắt tạm thời vì bất kỳ lý do gì, mô-men động lượng của nó (quán tính của khối lượng quay đó) sẽ duy trì máy phát quay trong một khoảng thời gian ngắn, nhờ đó cách ly mọi load do máy phát cấp điện khỏi những “trục trặc” (glitches) trong hệ thống power chính.

Xem kỹ các con số trong phân tích SPICE, ta sẽ thấy một sự tương ứng giữa tỷ số của transformer và hai điện cảm. Hãy để ý inductor sơ cấp (l1) có điện cảm lớn gấp 100 lần inductor thứ cấp (10000 H so với 100 H), và tỷ số hạ áp (step-down) đo được là 10 trên 1. Cuộn dây có điện cảm lớn hơn sẽ có điện áp cao hơn và dòng điện nhỏ hơn cuộn kia. Vì hai inductor được quấn quanh cùng vật liệu lõi trong transformer (để ghép từ giữa hai cuộn hiệu quả nhất), các thông số ảnh hưởng tới điện cảm của hai cuộn dây là bằng nhau, trừ số vòng của mỗi cuộn. Nếu xem lại công thức điện cảm, ta thấy điện cảm tỷ lệ với *bình phương* số vòng dây:

![](images/p246_1.png)

Vậy hẳn đã rõ rằng hai inductor trong mạch ví dụ transformer SPICE vừa rồi – với tỷ số điện cảm 100:1 – phải có tỷ số vòng dây 10:1, vì 10 bình phương bằng 100. Điều này hoá ra đúng bằng tỷ số ta tìm thấy giữa điện áp và dòng điện sơ cấp và thứ cấp (10:1), nên ta có thể nói thành quy tắc rằng tỷ số biến đổi điện áp và dòng điện bằng tỷ số vòng dây giữa sơ cấp và thứ cấp.

Hiệu ứng tăng/hạ áp (step-up/step-down) của tỷ số vòng dây trong transformer (Hình 9.18) tương tự như tỷ số răng trong các hệ bánh răng cơ khí, biến đổi giá trị tốc độ và mô-men xoắn theo cách gần như tương tự: (Hình 9.19)

Transformer tăng áp (Step-up) và hạ áp (step-down) cho mục đích phân phối power có thể khổng lồ so với các transformer power đã trình bày trước đó, một số thiết bị cao bằng một ngôi nhà. Bức ảnh sau cho thấy một transformer trạm biến áp cao khoảng mười hai feet: (Hình 9.20)

- **ÔN TẬP:**
- Transformer “tăng” hoặc “hạ” điện áp theo tỷ số vòng dây sơ cấp trên thứ cấp.

![](images/p247_1.png)

Hình 9.18: Transformer hạ áp (Step-down): (nhiều vòng :ít vòng).

![](images/p247_2.png)

Hình 9.19: Bộ truyền bánh răng giảm mô-men xoắn làm hạ mô-men xoắn, đồng thời tăng tốc độ.

![](images/p247_3.png)

Hình 9.20: Transformer trạm biến áp.

- ![](images/p248_1.png)
- Transformer được thiết kế để tăng điện áp từ sơ cấp sang thứ cấp được gọi là transformer *tăng áp (step-up)*. Transformer được thiết kế để giảm điện áp từ sơ cấp sang thứ cấp được gọi là transformer *hạ áp (step-down)*.
- Tỷ số biến đổi của một transformer sẽ bằng căn bậc hai của tỷ số điện cảm (L) sơ cấp trên thứ cấp của nó.
- ![](images/p248_2.png)

## 9.3 Cách ly điện

Ngoài khả năng dễ dàng chuyển đổi giữa các mức điện áp và dòng điện khác nhau trong mạch AC và DC, transformer còn cung cấp một tính năng cực kỳ hữu ích gọi là *isolation* (cách ly), tức khả năng ghép một mạch với mạch khác mà không cần nối dây trực tiếp. Ta có thể minh hoạ một ứng dụng của hiệu ứng này bằng một mô phỏng SPICE khác: lần này cho thấy các kết nối “ground” của hai mạch, đặt một điện áp DC cao giữa một mạch và ground bằng cách dùng thêm một nguồn điện áp:(Hình 9.21)

![](images/p248_3.png)

Hình 9.21: Transformer cách ly 10 V<sub>ac</sub> tại V<sub>1</sub> khỏi 250 V<sub>DC</sub> tại V<sub>2</sub>.

```
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
v2 5 0 dc 250
l1 2 0 10000
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 1k
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

DC voltages referenced to ground (node 0):
(1)    0.0000    (2)    0.0000    (3)  250.0000
(4)  250.0000    (5)  250.0000
AC voltages:
freq          v(2)        i(v1)
6.000E+01     1.000E+01   9.975E-05    Primary winding
freq          v(3,5)      i(1)
6.000E+01     9.962E-01   9.962E-04    Secondary winding
```

SPICE cho thấy 250 volt DC được đặt lên các phần tử mạch thứ cấp so với ground, (Hình 9.21) nhưng như bạn thấy, không có ảnh hưởng gì tới mạch sơ cấp (điện áp DC bằng không) tại node 1 và 2, và sự biến đổi power AC từ mạch sơ cấp sang thứ cấp vẫn như trước. Điện áp được đặt vào trong ví dụ này thường được gọi là điện áp *common-mode* (chế độ chung) vì nó xuất hiện tại nhiều hơn một điểm trong mạch so với điểm chung là ground. Transformer cách ly điện áp common-mode này để nó hoàn toàn không đặt lên mạch sơ cấp, mà bị cô lập ở phía thứ cấp. Nói thêm cho rõ, việc điện áp common-mode là DC cũng không quan trọng. Nó có thể là AC, thậm chí ở một tần số khác, và transformer vẫn sẽ cách ly nó khỏi mạch sơ cấp y như vậy.

Có những ứng dụng cần cách ly điện giữa hai mạch AC mà không biến đổi mức điện áp hay dòng điện. Trong những trường hợp này, người ta dùng các transformer gọi là *isolation transformers* (transformer cách ly) có tỷ số biến đổi 1:1. Một transformer cách ly để bàn được cho ở Hình 9.22.

- **ÔN TẬP:**
- Nhờ có thể truyền power từ mạch này sang mạch khác mà không cần conductor nối giữa hai mạch, transformer cung cấp tính năng hữu ích là *electrical isolation* (cách ly điện).
- Transformer được thiết kế để cung cấp cách ly điện mà không tăng hay hạ điện áp và dòng điện được gọi là *isolation transformers* (transformer cách ly).

![](images/p250_1.png)

Hình 9.22: Transformer cách ly cách ly power đầu ra khỏi đường dây power.

## 9.4 Định pha

Vì transformer về bản chất là thiết bị AC, ta cần lưu ý quan hệ pha giữa mạch sơ cấp và thứ cấp. Dùng ví dụ SPICE từ trước, ta có thể vẽ các dạng sóng (Hình 9.23) của mạch sơ cấp và thứ cấp và tự mình thấy quan hệ pha:

```
spice transient analysis file for use with nutmeg:
transformer
v1 1 0 sin(0 15 60 0 0)
rbogus1 1 2 1e-12
v2 5 0 dc 250
l1 2 0 10000
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 1k
.tran 0.5m 17m
.end
nutmeg commands:
setplot tran1
plot v(2) v(3,5)
```

Khi đi từ sơ cấp, V(2), sang thứ cấp, V(3,5), điện áp bị hạ mười lần, (Hình 9.23) , và dòng điện được tăng 10 lần. (Hình 9.24) Cả dạng sóng dòng điện (Hình 9.24) lẫn điện áp (Hình 9.23) đều cùng pha (in-phase) khi đi từ sơ cấp sang thứ cấp.

![](images/p251_1.png)

Hình 9.23: Điện áp thứ cấp V(3,5) cùng pha (in-phase) với điện áp sơ cấp V(2), và bị hạ mười lần.

```
nutmeg commands:
setplot tran1
plot I(L1#branch) I(L2#branch)
```

![](images/p252_1.png)

Hình 9.24: Dòng điện sơ cấp và thứ cấp cùng pha (in-phase). Dòng điện thứ cấp được tăng mười lần.

Có vẻ như cả điện áp lẫn dòng điện của hai cuộn dây transformer đều cùng pha (in-phase) với nhau, ít nhất với load điện trở của ta. Điều này đủ đơn giản, nhưng sẽ tốt nếu biết nên nối transformer *theo chiều nào* để bảo đảm giữ đúng quan hệ pha. Rốt cuộc, transformer chẳng là gì khác ngoài một bộ inductor liên kết từ (magnetically-linked) với nhau, và inductor thường không có ký hiệu cực tính nào. Nếu nhìn một transformer không có ký hiệu, ta không có cách nào biết nên nối nó vào mạch theo chiều nào để có điện áp và dòng điện cùng pha (in-phase) (hay lệch pha (out-of-phase) 180<sup>o</sup>): (Hình 9.25)

![](images/p252_2.png)

Hình 9.25: Trên thực tế, cực tính của transformer có thể không rõ ràng.

Vì đây là một mối quan tâm thực tế, các nhà sản xuất transformer đã đưa ra một kiểu tiêu chuẩn ký hiệu cực tính để biểu thị quan hệ pha. Nó được gọi là *dot convention* (quy ước dấu chấm), và chẳng là gì khác ngoài một dấu chấm đặt cạnh mỗi chân tương ứng của cuộn dây transformer: (Hình 9.26)

Thông thường, transformer sẽ đi kèm một dạng sơ đồ nào đó ghi nhãn các dây dẫn ra của cuộn sơ cấp và thứ cấp. Trên sơ đồ sẽ có một cặp dấu chấm tương tự như

![](images/p253_1.png)

Hình 9.26: Một cặp dấu chấm biểu thị cùng cực tính.

những gì thấy ở trên. Đôi khi dấu chấm bị bỏ qua, nhưng khi dùng nhãn “H” và “X” để ghi nhãn các dây cuộn transformer, các chỉ số dưới được dùng để biểu thị cực tính cuộn dây. Các dây “1” (H<sub>1</sub> và X<sub>1</sub>) biểu thị vị trí mà các dấu chấm đánh dấu cực tính (polarity-marking) thường được đặt.

Việc các dấu chấm này được đặt giống nhau cạnh đầu trên của cuộn sơ cấp và thứ cấp cho ta biết rằng cực tính điện áp tức thời nào thấy trên cuộn sơ cấp thì cũng y như vậy trên cuộn thứ cấp. Nói cách khác, độ lệch pha từ sơ cấp sang thứ cấp sẽ là không độ.

Mặt khác, nếu các dấu chấm trên mỗi cuộn dây của transformer *không* khớp nhau, độ lệch pha giữa sơ cấp và thứ cấp sẽ là 180<sup>o</sup>, như thế này: (Hình 9.27)

![](images/p253_2.png)

Hình 9.27: Lệch pha: sơ cấp đỏ nối dấu chấm, thứ cấp đen nối dấu chấm.

Tất nhiên, quy ước dấu chấm chỉ cho bạn biết đầu nào của mỗi cuộn dây là đầu nào, so với (các) cuộn dây kia. Nếu bạn muốn tự đảo quan hệ pha, tất cả những gì cần làm là đổi chỗ các đầu nối cuộn dây như thế này: (Hình 9.28)

- **ÔN TẬP:**
- Quan hệ pha của điện áp và dòng điện giữa mạch sơ cấp và thứ cấp của transformer là trực tiếp: về lý tưởng, độ lệch pha bằng không.
- *Dot convention* (quy ước dấu chấm) là một kiểu đánh dấu cực tính cho các cuộn dây transformer, cho thấy đầu nào của cuộn dây là đầu nào, so với các cuộn dây khác.

![](images/p254_1.png)

Hình 9.28: Cùng pha: sơ cấp đỏ nối dấu chấm, thứ cấp đỏ nối dấu chấm.

## 9.5 Các cấu hình cuộn dây

Transformer là những thiết bị rất linh hoạt. Khái niệm cơ bản về truyền năng lượng giữa các inductor tương hỗ đã đủ hữu ích giữa một cuộn sơ cấp và một cuộn thứ cấp, nhưng transformer không nhất thiết chỉ được chế tạo với hai bộ cuộn dây. Hãy xét mạch transformer này: (Hình 9.29)

![](images/p254_2.png)

Hình 9.29: Transformer có nhiều cuộn thứ cấp, cung cấp nhiều điện áp đầu ra.

Ở đây, ba cuộn inductor dùng chung một lõi từ, “ghép” hay “liên kết” chúng với nhau về mặt từ. Quan hệ giữa tỷ số vòng dây và tỷ số điện áp thấy ở một cặp inductor tương hỗ vẫn đúng ở đây cho nhiều cặp cuộn dây. Hoàn toàn có thể lắp ráp một transformer như trên (một cuộn sơ cấp, hai cuộn thứ cấp) trong đó một cuộn thứ cấp là hạ áp (step-down) còn cuộn kia là tăng áp (step-up). Thực tế, thiết kế transformer này khá phổ biến trong các mạch nguồn power đèn điện tử chân không (vacuum tube), vốn cần cấp điện áp thấp cho sợi đốt của đèn (thường là 6 hoặc 12 volt) và điện áp cao cho anode (plate) của đèn (vài trăm volt) từ một điện áp sơ cấp danh định 110 volt AC. Với một transformer như vậy, không chỉ có thể có điện áp và dòng điện với độ lớn hoàn toàn khác nhau, mà mọi mạch còn được cách ly điện với nhau.

Transformer ở Hình 9.30 được dùng để cung cấp cả điện áp cao lẫn thấp cần thiết trong một hệ thống điện tử dùng đèn chân không. Điện áp thấp cần để cấp điện cho sợi đốt của đèn chân không, còn điện áp cao cần để tạo hiệu điện thế giữa các phần tử anode (plate) và cathode của mỗi đèn. Một transformer có nhiều cuộn dây là đủ để cung cấp một cách gọn gàng mọi mức điện áp cần thiết từ một nguồn 115 V duy nhất. Các dây của transformer này (15 dây!) không thấy trong ảnh, vì bị che khuất.

![](images/p255_1.png)

Hình 9.30: Ảnh một transformer nhiều cuộn dây (multiple-winding) với sáu cuộn dây, một cuộn sơ cấp và năm cuộn thứ cấp.

Nếu cách ly điện giữa các mạch thứ cấp không quá quan trọng, có thể đạt hiệu ứng tương tự bằng cách “lấy điểm ra” (tapping) một cuộn thứ cấp duy nhất tại nhiều điểm dọc theo chiều dài của nó, như Hình 9.31.

![](images/p255_2.png)

Hình 9.31: Một cuộn thứ cấp có điểm ra (tapped) duy nhất cung cấp nhiều điện áp.

Điểm ra (tap) chẳng là gì khác ngoài một đầu nối dây được thực hiện tại một điểm nào đó trên cuộn dây, nằm giữa hai đầu tận cùng. Chẳng có gì ngạc nhiên, quan hệ số vòng/độ lớn điện áp của một transformer thông thường vẫn đúng cho mọi đoạn cuộn dây có điểm ra. Thực tế này có thể được tận dụng để tạo ra một transformer có nhiều tỷ số: (Hình 9.32)

Đưa khái niệm điểm ra cuộn dây đi xa hơn, ta có một “transformer biến đổi” (variable transformer), trong đó một tiếp điểm trượt được di chuyển dọc theo chiều dài của một cuộn thứ cấp để trần, có thể tiếp xúc với nó tại bất kỳ điểm nào dọc theo chiều dài. Hiệu ứng tương đương với việc có một điểm ra cuộn dây tại mỗi vòng dây, và một công tắc có cực tại mỗi vị trí điểm ra: (Hình 9.33)

Một ứng dụng tiêu dùng của transformer biến đổi là bộ điều khiển tốc độ cho các bộ tàu hoả mô hình, đặc biệt là các bộ tàu của thập niên 1950 và 1960. Các transformer này về cơ bản là thiết bị hạ áp (step-down), điện áp cao nhất lấy được từ cuộn thứ cấp nhỏ hơn đáng kể so với điện áp sơ cấp 110 tới 120 volt AC. Tiếp điểm quét biến đổi (variable-sweep) cung cấp một phương tiện điều khiển điện áp đơn giản với ít power bị lãng phí, hiệu quả hơn nhiều so với điều khiển bằng resistor biến đổi!

![](images/p256_1.png)

Hình 9.32: Một cuộn thứ cấp có điểm ra dùng công tắc để chọn một trong nhiều điện áp có thể có.

![](images/p256_2.png)

Hình 9.33: Một tiếp điểm trượt trên cuộn thứ cấp thay đổi liên tục điện áp thứ cấp.

Tiếp điểm trượt di động (Moving-slide) quá bất tiện để dùng trong các thiết kế transformer power công nghiệp lớn, nhưng công tắc nhiều cực (multi-pole) và điểm ra cuộn dây là phổ biến để điều chỉnh điện áp. Trong hệ thống power, cần điều chỉnh định kỳ để thích ứng với thay đổi của load qua nhiều tháng hoặc nhiều năm, và các mạch chuyển mạch này cung cấp một phương tiện thuận tiện để làm việc đó. Thông thường, những “công tắc điểm ra” (tap switches) như vậy không được thiết kế để chịu dòng điện đầy tải (full-load), mà chỉ được tác động khi transformer đã được ngắt điện (de-energized) (không có power).

Vì ta có thể lấy điểm ra bất kỳ cuộn dây transformer nào để có được tương đương của nhiều cuộn dây (dù mất cách ly điện giữa chúng), hợp lý khi nghĩ rằng có thể bỏ hẳn cách ly điện và chế tạo một transformer từ một cuộn dây duy nhất. Quả thật điều này khả thi, và thiết bị thu được gọi là *autotransformer* (biến áp tự ngẫu): (Hình 9.34)

![](images/p257_1.png)

Hình 9.34: Autotransformer này tăng điện áp bằng một cuộn dây có điểm ra duy nhất, tiết kiệm đồng, hy sinh cách ly.

Autotransformer mô tả ở trên thực hiện chức năng tăng áp (step-up). Một autotransformer hạ áp (step-down) sẽ trông đại loại như Hình 9.35.

Autotransformer được dùng phổ biến trong các ứng dụng cần tăng hoặc giảm nhẹ điện áp cho một load. Phương án thay thế với một transformer thông thường (cách ly) là hoặc phải có đúng tỷ số vòng dây sơ cấp/thứ cấp làm riêng cho việc đó, hoặc dùng một cấu hình hạ áp (step-down) với cuộn thứ cấp nối theo kiểu nối tiếp cộng (series-aiding) (“boosting”, tăng áp) hoặc nối tiếp trừ (series-opposing) (“bucking”, giảm áp). Các điện áp sơ cấp, thứ cấp và load được cho để minh hoạ cách làm việc này.

Trước hết là cấu hình “boosting” (tăng áp). Ở Hình 9.36, cực tính của cuộn thứ cấp được định hướng sao cho điện áp của nó cộng trực tiếp vào điện áp sơ cấp.

Tiếp theo là cấu hình “bucking” (giảm áp). Ở Hình 9.37, cực tính của cuộn thứ cấp được định hướng sao cho điện áp của nó trừ trực tiếp khỏi điện áp sơ cấp:

Ưu điểm chính của autotransformer là cùng chức năng tăng áp hoặc giảm áp đạt được chỉ với một cuộn dây duy nhất, khiến nó rẻ hơn và nhẹ hơn khi sản xuất so với một transformer thông thường (cách ly) có cả cuộn sơ cấp lẫn thứ cấp.

Giống như transformer thông thường, cuộn dây autotransformer có thể được lấy điểm ra để cung cấp các tỷ số khác nhau. Ngoài ra, chúng có thể được làm biến đổi liên tục với một tiếp điểm trượt để lấy điểm ra

![](images/p258_1.png)

Hình 9.35: Autotransformer này hạ điện áp bằng một cuộn dây có điểm ra duy nhất tiết kiệm đồng (copper-saving).

![](images/p258_2.png)

Hình 9.36: Transformer thông thường đấu thành autotransformer để tăng (boost) điện áp lưới.

![](images/p258_3.png)

Hình 9.37: Transformer thông thường đấu thành autotransformer để giảm (buck) điện áp lưới.

cuộn dây tại bất kỳ điểm nào dọc theo chiều dài của nó. Cấu hình sau phổ biến tới mức có hẳn tên riêng: *Variac*. (Hình 9.38)

![](images/p259_1.png)

Hình 9.38: Variac là một autotransformer có điểm ra trượt.

Variac nhỏ để bàn là những thiết bị được người thử nghiệm điện tử ưa chuộng, có khả năng hạ điện áp AC gia dụng (hoặc đôi khi cả tăng) với dải điều khiển rộng, tinh chỉ bằng một cú vặn núm đơn giản.

- **ÔN TẬP:**
- Transformer có thể được trang bị nhiều hơn chỉ một cặp cuộn sơ cấp và cuộn thứ cấp. Điều này cho phép có nhiều tỷ số tăng áp (step-up) và/hoặc hạ áp (step-down) trong cùng một thiết bị.
- Cuộn dây transformer cũng có thể được “lấy điểm ra” (tapped): tức là được nối ra tại nhiều điểm để chia một cuộn dây thành nhiều đoạn.
- Transformer biến đổi có thể được chế tạo bằng cách dùng một cần di động quét dọc theo chiều dài cuộn dây, tiếp xúc với cuộn dây tại bất kỳ điểm nào dọc theo chiều dài. Tất nhiên, cuộn dây phải để trần (không cách điện) ở vùng cần quét qua.
- Autotransformer là một cuộn inductor có điểm ra duy nhất, dùng để tăng hoặc hạ điện áp như một transformer, chỉ khác là không cung cấp cách ly điện.
- *Variac* là một autotransformer biến đổi.

## 9.6 Độ ổn định điện áp

Như ta đã thấy trong vài phân tích SPICE ở đầu chương này, điện áp đầu ra của transformer thay đổi phần nào khi điện trở load thay đổi, ngay cả với điện áp đầu vào không đổi. Mức độ thay đổi chịu ảnh hưởng của điện cảm cuộn sơ cấp và thứ cấp, cùng với các yếu tố khác, trong đó không kém phần quan trọng là điện trở cuộn dây và mức độ hỗ cảm (ghép từ) giữa cuộn sơ cấp và thứ cấp. Với các ứng dụng transformer power, nơi transformer được load coi (về lý tưởng) là một nguồn điện áp không đổi, tốt nhất là điện áp thứ cấp thay đổi càng ít càng tốt khi dòng điện load thay đổi trong dải rộng.

Thước đo mức độ một transformer power duy trì điện áp thứ cấp không đổi trên một dải dòng điện load được gọi là *voltage regulation* (độ ổn định điện áp) của transformer. Nó có thể được tính từ công thức sau:

![](images/p260_1.png)

“Đầy tải” (Full-load) có nghĩa là điểm mà tại đó transformer đang hoạt động ở dòng điện thứ cấp cực đại cho phép. Điểm hoạt động này sẽ được xác định chủ yếu bởi cỡ dây cuộn (khả năng chịu dòng (ampacity)) và phương pháp làm mát transformer. Lấy mô phỏng transformer SPICE đầu tiên làm ví dụ, hãy so sánh điện áp đầu ra với load 1 kΩ so với load 200 Ω (giả định load 200 Ω sẽ là trạng thái “đầy tải” của ta). Xin nhớ lại rằng điện áp sơ cấp không đổi của ta là 10.00 volt AC:

```
freq          v(3,5)      i(vi1)
6.000E+01     9.962E+00   9.962E-03    Output with 1k ohm load
freq          v(3,5)      i(vi1)
6.000E+01     9.348E+00   4.674E-02    Output with 200 ohm load
```

Hãy để ý điện áp đầu ra giảm khi load nặng hơn (dòng điện lớn hơn). Giờ hãy lấy cùng mạch transformer đó và đặt một điện trở load có độ lớn cực cao trên cuộn thứ cấp để mô phỏng trạng thái “không tải” (no-load): (Xem ”transformer” spice list”)

```
transformer
v1 1 0 ac 10 sin
rbogus1 1 2 1e-12
rbogus2 5 0 9e12
l1 2 0 100
l2 3 5 100
k l1 l2 0.999
vi1 3 4 ac 0
rload 4 5 9e12
.ac lin 1 60 60
.print ac v(2,0) i(v1)
.print ac v(3,5) i(vi1)
.end

freq          v(2)        i(v1)
6.000E+01     1.000E+01   2.653E-04
freq          v(3,5)      i(vi1)
6.000E+01     9.990E+00   1.110E-12   Output with (almost) no load
```

Vậy ta thấy điện áp đầu ra (thứ cấp) trải trong khoảng từ 9.990 volt khi (gần như) không tải tới 9.348 volt tại điểm ta quyết định gọi là “đầy tải”. Tính độ ổn định điện áp với các con số này, ta có:

![](images/p261_1.png)

Nhân tiện, đây sẽ được coi là độ ổn định khá kém (hay “lỏng”) đối với một transformer power. Khi cấp điện cho một load điện trở đơn giản như thế này, một transformer power tốt phải thể hiện tỷ lệ phần trăm ổn định nhỏ hơn 3%. Load điện cảm có xu hướng tạo ra tình trạng ổn định điện áp kém hơn, nên phân tích này với load thuần điện trở là trường hợp “tốt nhất” (best-case).

Tuy nhiên, có một số ứng dụng thực ra lại mong muốn độ ổn định kém. Một trường hợp như vậy là chiếu sáng phóng điện, nơi cần một transformer tăng áp (step-up) để ban đầu tạo ra điện áp cao (cần để “mồi” đèn), rồi điện áp được chờ đợi là giảm xuống khi đèn bắt đầu hút dòng điện. Đó là vì yêu cầu điện áp của đèn phóng điện có xu hướng thấp hơn nhiều sau khi đã thiết lập được dòng điện qua đường hồ quang. Trong trường hợp này, một transformer tăng áp (step-up) có độ ổn định điện áp kém hoàn toàn đáp ứng tốt nhiệm vụ điều hoà power cho đèn.

Một ứng dụng khác là điều khiển dòng điện cho máy hàn hồ quang AC, vốn chẳng là gì khác ngoài các transformer hạ áp (step-down) cung cấp power điện áp thấp, dòng điện lớn (low-voltage, high-current) cho quá trình hàn. Cần điện áp cao để giúp “mồi” hồ quang (làm nó bắt đầu), nhưng giống như đèn phóng điện, hồ quang không cần nhiều điện áp như vậy để tự duy trì một khi không khí đã được nung nóng tới mức ion hoá. Do đó, điện áp thứ cấp giảm dưới dòng điện load lớn lại là điều tốt. Một số thiết kế máy hàn hồ quang cho phép điều chỉnh dòng điện hồ quang bằng một lõi sắt di động trong transformer, được người vận hành quay tay đưa vào hoặc rút ra khỏi cụm cuộn dây. Đưa khối sắt ra xa các cuộn dây làm giảm độ mạnh ghép từ giữa các cuộn dây, điều này làm giảm điện áp thứ cấp không tải (no-load) *và* làm độ ổn định điện áp kém đi.

Không bài trình bày nào về độ ổn định của transformer có thể gọi là đầy đủ nếu không nhắc tới một thiết bị khác thường gọi là *ferroresonant transformer* (transformer sắt từ cộng hưởng). “Ferroresonance” (sắt từ cộng hưởng) là một hiện tượng gắn với hoạt động của lõi sắt khi vận hành gần điểm bão hoà từ (nơi lõi bị từ hoá mạnh tới mức tăng thêm dòng điện cuộn dây dẫn tới từ thông tăng rất ít hoặc không tăng).

Dù hơi khó mô tả mà không đi sâu vào lý thuyết điện từ, ferroresonant transformer là một transformer power được thiết kế để hoạt động trong trạng thái lõi bão hoà liên tục. Tức là lõi sắt của nó bị “nhồi đầy” đường sức từ trong một phần lớn chu kỳ AC, sao cho các biến động điện áp nguồn (dòng điện cuộn sơ cấp) ít ảnh hưởng tới mật độ từ thông của lõi, nghĩa là cuộn thứ cấp xuất ra một điện áp gần như không đổi dù điện áp nguồn (cuộn sơ cấp) biến động đáng kể. Thông thường, bão hoà lõi trong transformer dẫn tới méo hình dạng sóng sin, và ferroresonant transformer cũng không ngoại lệ. Để chống lại tác dụng phụ này, ferroresonant transformer có một cuộn thứ cấp phụ mắc song song với một hoặc nhiều capacitor, tạo thành một mạch cộng hưởng được chỉnh theo tần số nguồn power. “Tank circuit” này đóng vai trò bộ lọc để loại bỏ các hài do bão hoà lõi tạo ra, và mang lại thêm lợi ích là tích trữ năng lượng dưới dạng dao động AC, sẵn có để duy trì điện áp cuộn đầu ra trong những khoảng ngắn mất điện áp đầu vào (cỡ vài mili giây, nhưng chắc chắn còn hơn không). (Hình 9.39)

![](images/p262_1.png)

Hình 9.39: Ferroresonant transformer cung cấp độ ổn định điện áp cho đầu ra.

Ngoài việc chặn các hài do lõi bão hoà tạo ra, mạch cộng hưởng này còn “lọc bỏ” các tần số hài do các load phi tuyến (chuyển mạch) trong mạch cuộn thứ cấp sinh ra và mọi hài có trong điện áp nguồn, cung cấp power “sạch” cho load.

Ferroresonant transformer có nhiều tính năng hữu ích trong điều hoà power AC: điện áp đầu ra không đổi khi điện áp đầu vào biến động đáng kể, lọc hài giữa nguồn power và load, và khả năng “vượt qua” (ride through) những lần mất power ngắn nhờ giữ một lượng năng lượng dự trữ trong tank circuit cộng hưởng của nó. Các transformer này cũng chịu đựng rất tốt quá tải và các xung điện áp quá độ (thoáng qua). Thực tế, chúng chịu đựng tốt tới mức một số có thể được mắc song song trong thời gian ngắn với các nguồn power AC không đồng bộ, cho phép chuyển một load từ nguồn power này sang nguồn khác theo kiểu “đóng trước khi cắt” (make-before-break) mà không gián đoạn power ở phía thứ cấp!

Đáng tiếc là các thiết bị này cũng có những nhược điểm đáng chú ý không kém: chúng lãng phí nhiều năng lượng (do tổn hao từ trễ trong lõi bão hoà), sinh ra nhiệt *đáng kể* trong quá trình đó, và không chịu được biến động tần số, nghĩa là chúng không hoạt động tốt lắm khi được cấp điện bằng máy phát nhỏ chạy động cơ (engine-driven) có độ ổn định tốc độ kém. Điện áp sinh ra trong mạch cuộn dây cộng hưởng/capacitor có xu hướng rất cao, đòi hỏi capacitor đắt tiền và đặt kỹ thuật viên bảo trì trước những điện áp làm việc rất nguy hiểm. Tuy nhiên, một số ứng dụng có thể đặt ưu điểm của ferroresonant transformer lên trên nhược điểm. Có những mạch bán dẫn để “điều hoà” power AC thay thế cho thiết bị ferroresonant, nhưng không mạch nào sánh được với transformer này về độ đơn giản thuần tuý.

- **ÔN TẬP:**
- *Voltage regulation* (độ ổn định điện áp) là thước đo mức độ một transformer power có thể duy trì điện áp thứ cấp không đổi khi điện áp sơ cấp không đổi và dòng điện load thay đổi trong dải rộng. Tỷ lệ phần trăm càng thấp (càng gần không), điện áp thứ cấp càng ổn định và độ ổn định nó mang lại càng tốt.
- *Ferroresonant* transformer là một transformer đặc biệt được thiết kế để ổn định điện áp ở một mức ổn định bất chấp điện áp đầu vào biến động trong dải rộng.

## 9.7 Transformer đặc biệt và ứng dụng

### 9.7.1 Phối hợp trở kháng

Vì transformer có thể chuyển điện áp và dòng điện sang các mức khác nhau, và vì power được truyền tương đương giữa cuộn sơ cấp và thứ cấp, chúng có thể được dùng để “chuyển đổi” trở kháng của một load sang một mức khác. Cụm từ vừa rồi cần được giải thích, vậy hãy tìm hiểu ý nghĩa của nó.

Mục đích của một load (thường) là làm điều gì đó hữu ích với power mà nó tiêu tán. Trong trường hợp một phần tử gia nhiệt điện trở, mục đích thực tế của power tiêu tán là làm nóng thứ gì đó. Load được thiết kế để tiêu tán an toàn một lượng power cực đại nhất định, nhưng hai load có cùng định mức power không nhất thiết giống hệt nhau. Hãy xét hai phần tử gia nhiệt điện trở 1000 watt này: (Hình 9.40)

![](images/p263_1.png)

Hình 9.40: Các phần tử gia nhiệt tiêu tán 1000 watt, ở các định mức điện áp và dòng điện khác nhau.

Cả hai bộ gia nhiệt đều tiêu tán đúng 1000 watt power, nhưng chúng làm vậy ở các mức điện áp và dòng điện khác nhau (hoặc 250 volt và 4 amp, hoặc 125 volt và 8 amp). Dùng Định luật Ohm để xác định điện trở cần thiết của các phần tử gia nhiệt này (R=E/I), ta có các con số lần lượt là 62.5 Ω và 15.625 Ω. Nếu đây là load AC, ta có thể nói về sự cản trở dòng điện của chúng theo trở kháng thay vì điện trở thuần, dù trong trường hợp này chúng chỉ gồm có điện trở (không có điện kháng). Bộ gia nhiệt 250 volt sẽ được gọi là load trở kháng cao hơn bộ gia nhiệt 125 volt.

Nếu ta muốn vận hành phần tử gia nhiệt 250 volt trực tiếp trên một hệ thống power 125 volt, ta sẽ thất vọng. Với trở kháng (điện trở) 62.5 Ω, dòng điện sẽ chỉ là 2 amp (I=E/R; 125/62.5), và power tiêu tán sẽ chỉ là 250 watt (P=IE; 125 x 2), tức một phần tư (one-quarter) power định mức của nó. Trở kháng của bộ gia nhiệt và điện áp của nguồn sẽ không khớp nhau, và ta không thể đạt được power tiêu tán định mức đầy đủ từ bộ gia nhiệt.

Tuy vậy, chưa phải hết hy vọng. Với một transformer tăng áp (step-up), ta có thể vận hành phần tử gia nhiệt 250 volt trên hệ thống power 125 volt như Hình 9.41.

Tỷ số cuộn dây của transformer cung cấp mức tăng áp (step-up) điện áp *và* mức hạ (step-down) dòng điện mà ta cần để load vốn không khớp này hoạt động đúng trên hệ thống này. Hãy xem kỹ các con số của mạch sơ cấp: 125 volt ở 8 amp. Theo những gì nguồn power “biết”, nó đang cấp điện cho một load 15.625 Ω (R=E/I) ở 125 volt, không phải một load 62.5 Ω! Các con số điện áp và dòng điện của cuộn sơ cấp biểu thị trở kháng load 15.625 Ω, không phải 62.5 Ω thực tế của chính load. Nói cách khác, transformer tăng áp (step-up) của ta không chỉ biến đổi điện áp và dòng điện, mà còn biến đổi cả *trở kháng*.

Tỷ số biến đổi trở kháng bằng bình phương tỷ số biến đổi điện áp/dòng điện, giống như tỷ số điện cảm cuộn dây:

![](images/p264_1.png)

Hình 9.41: Transformer tăng áp (Step-up) vận hành bộ gia nhiệt 1000 watt 250 V từ nguồn power 125 V

![](images/p264_2.png)

Điều này khớp với ví dụ transformer tăng áp (step-up) 2:1 và tỷ số trở kháng 62.5 Ω trên 15.625 Ω (tỷ số 4:1, tức 2:1 bình phương). Biến đổi trở kháng là một khả năng rất hữu ích của transformer, vì nó cho phép một load tiêu tán trọn power định mức ngay cả khi hệ thống power không ở đúng điện áp để trực tiếp làm việc đó.

Hãy nhớ lại từ phần học phân tích mạng *Maximum Power Transfer Theorem* (Định lý truyền power cực đại), phát biểu rằng lượng power cực đại sẽ được tiêu tán bởi một điện trở load khi điện trở load đó bằng điện trở Thevenin/Norton của mạng cấp power. Thay từ “trở kháng” cho “điện trở” trong định nghĩa đó và bạn có phiên bản AC của định lý. Nếu ta đang cố đạt được power tiêu tán cực đại lý thuyết từ một load, ta phải có khả năng phối hợp đúng trở kháng load và trở kháng nguồn (Thevenin/Norton) với nhau. Điều này nhìn chung là mối quan tâm nhiều hơn trong các mạch điện chuyên dụng như hệ thống máy phát vô tuyến/antenna và bộ khuếch đại âm thanh/loa. Hãy lấy một hệ thống khuếch đại âm thanh và xem nó hoạt động thế nào: (Hình 9.42)

Với trở kháng trong 500 Ω, bộ khuếch đại chỉ có thể cấp trọn power cho một load (loa) cũng có trở kháng 500 Ω. Một load như vậy sẽ có sụt áp cao hơn và hút ít dòng điện hơn so với một loa 8 Ω tiêu tán cùng lượng power. Nếu một loa 8 Ω được

![](images/p265_1.png)

Hình 9.42: Bộ khuếch đại có trở kháng 500 Ω lái loa 8 Ω ở mức thấp hơn nhiều so với power cực đại.

nối trực tiếp vào bộ khuếch đại 500 Ω như hình, *sự không khớp trở kháng* (impedance mismatch) sẽ dẫn tới hiệu năng rất kém (power đỉnh thấp). Ngoài ra, bộ khuếch đại sẽ có xu hướng tiêu tán nhiều hơn phần power đáng lẽ của nó dưới dạng nhiệt khi cố lái loa trở kháng thấp.

Để hệ thống này hoạt động tốt hơn, ta có thể dùng một transformer để phối hợp những trở kháng không khớp này. Vì ta đi từ một nguồn trở kháng cao (điện áp cao, dòng điện nhỏ) tới một load trở kháng thấp (điện áp thấp, dòng điện lớn), ta sẽ cần dùng một transformer hạ áp (step-down): (Hình 9.43)

![](images/p265_2.png)

Hình 9.43: Transformer phối hợp trở kháng phối hợp bộ khuếch đại 500 Ω với loa 8 Ω để đạt hiệu suất cực đại.

Để có tỷ số biến đổi trở kháng 500:8, ta cần tỷ số cuộn dây bằng căn bậc hai của 500:8 (căn bậc hai của 62.5:1, tức 7.906:1). Với một transformer như vậy, loa sẽ làm load cho bộ khuếch đại ở đúng mức, hút power ở đúng mức điện áp và dòng điện để thoả mãn Định lý truyền power cực đại và làm cho việc cấp power tới load hiệu quả nhất. Việc dùng transformer cho vai trò này được gọi là *impedance matching* (phối hợp trở kháng).

Bất kỳ ai từng đi xe đạp nhiều tốc độ (multi-speed) đều có thể hiểu trực giác nguyên lý phối hợp trở kháng. Chân người sẽ tạo ra power cực đại khi quay giò đạp xe ở một tốc độ cụ thể (khoảng 60 tới 90 vòng/phút). Trên hoặc dưới tốc độ quay đó, cơ chân người tạo power kém hiệu quả hơn. Mục đích của các “líp” xe đạp là phối hợp trở kháng (impedance-match) chân người đạp với điều kiện đạp xe để chân luôn quay giò ở tốc độ tối ưu.

Nếu người đạp cố bắt đầu di chuyển khi xe đạp đang ở líp “cao nhất”, họ sẽ thấy rất khó khởi động. Có phải vì người đạp yếu? Không, đó là vì tỷ số tăng (step-up) cao của xích và đĩa xe ở líp cao nhất đó tạo ra sự không khớp giữa điều kiện (nhiều quán tính cần vượt qua) và chân của họ (cần quay ở 60-90 RPM để có power đầu ra cực đại). Mặt khác, chọn một líp quá thấp sẽ cho phép người đạp di chuyển ngay lập tức, nhưng giới hạn tốc độ tối đa họ có thể đạt được. Một lần nữa, việc thiếu tốc độ có phải là dấu hiệu chân người đạp yếu? Không, đó là vì tỷ số tốc độ thấp hơn của líp được chọn tạo ra một kiểu không khớp khác giữa điều kiện (load nhẹ) và chân người đạp (mất power nếu quay nhanh hơn 90 RPM). Với nguồn power điện và load cũng gần như vậy: phải có sự phối hợp trở kháng để hệ thống đạt hiệu suất cực đại. Trong mạch AC, transformer thực hiện cùng chức năng phối hợp như đĩa và xích (“líp”) trên xe đạp, để phối hợp các nguồn và load vốn không khớp.

Transformer phối hợp trở kháng về cơ bản không khác bất kỳ loại transformer nào khác về cấu tạo hay hình dáng. Một transformer phối hợp trở kháng (impedance-matching) nhỏ (rộng khoảng hai centimet) cho các ứng dụng tần số âm thanh (audio-frequency) được cho trong bức ảnh sau: (Hình 9.44)

![](images/p266_1.png)

Hình 9.44: Transformer phối hợp trở kháng tần số âm thanh.

Có thể thấy một transformer phối hợp trở kháng (impedance-matching) khác trên bảng mạch in này, ở góc trên bên phải, ngay bên trái các resistor R<sub>2</sub> và R<sub>1</sub>. Nó được ghi nhãn “T1”: (Hình 9.45)

### 9.7.2 Transformer đo điện áp (Potential transformers)

Transformer cũng có thể được dùng trong các hệ thống đo lường điện. Nhờ khả năng tăng hoặc hạ điện áp và dòng điện của transformer, và sự cách ly điện mà chúng cung cấp,

![](images/p267_1.png)

Hình 9.45: Transformer phối hợp trở kháng âm thanh gắn trên bảng mạch in, trên cùng bên phải.

chúng có thể đóng vai trò một cách nối thiết bị đo điện với các hệ thống power điện áp cao, dòng điện lớn (high-voltage, high current). Giả sử ta muốn đo chính xác điện áp của một hệ thống power 13.8 kV (một điện áp phân phối power rất phổ biến trong công nghiệp Mỹ): (Hình 9.46)

![](images/p267_2.png)

Hình 9.46: Đo trực tiếp điện áp cao bằng voltmeter là một mối nguy an toàn tiềm tàng.

Thiết kế, lắp đặt và bảo trì một voltmeter có khả năng đo trực tiếp 13,800 volt AC không phải là việc dễ. Riêng mối nguy an toàn khi đưa các conductor 13.8 kV vào một bảng thiết bị đo đã là nghiêm trọng, chưa kể tới việc thiết kế chính voltmeter. Tuy nhiên, bằng cách dùng một transformer hạ áp (step-down) chính xác, ta có thể hạ 13.8 kV xuống một mức điện áp an toàn với một tỷ số không đổi, và cách ly nó khỏi các đầu nối thiết bị đo, thêm một lớp an toàn cho hệ thống đo: (Hình 9.47)

Giờ voltmeter đọc một phần chính xác, hay một tỷ số, của điện áp hệ thống thực tế, thang đo của nó được đặt để đọc như thể nó đang đo trực tiếp điện áp. Transformer giữ điện áp thiết bị đo ở mức an toàn và cách ly điện nó khỏi hệ thống power, nên không có kết nối trực tiếp nào giữa các đường dây power và thiết bị đo hay dây nối thiết bị đo. Khi được dùng cho vai trò này, transformer được gọi là *Potential Transformer* (transformer đo điện áp), hay đơn giản là *PT*.

Potential transformer được thiết kế để cung cấp tỷ số hạ áp (step-down) điện áp càng chính xác càng tốt. Để giúp ổn định điện áp chính xác, load được giữ ở mức tối thiểu: voltmeter được

![](images/p268_1.png)

Hình 9.47: Ứng dụng đo lường: “Potential transformer” chia tỷ lệ chính xác điện áp cao nguy hiểm xuống một giá trị an toàn phù hợp với một voltmeter thông thường.

chế tạo có trở kháng đầu vào cao để hút càng ít dòng điện từ PT càng tốt. Như bạn thấy, một cầu chì được nối nối tiếp với cuộn sơ cấp của PT, để an toàn và dễ dàng ngắt PT khỏi mạch.

Điện áp thứ cấp tiêu chuẩn của PT là 120 volt AC, ứng với điện áp đường dây power định mức đầy đủ (full-rated). Thang voltmeter tiêu chuẩn đi kèm PT là 150 volt toàn thang (full-scale). Có thể chế tạo PT với tỷ số cuộn dây tuỳ chỉnh cho phù hợp với mọi ứng dụng. Điều này rất thuận lợi cho việc tiêu chuẩn hoá trong công nghiệp chính các thiết bị voltmeter, vì PT sẽ được chọn kích cỡ để hạ điện áp hệ thống xuống mức thiết bị đo tiêu chuẩn này.

### 9.7.3 Transformer đo dòng điện (Current transformers)

Theo cùng hướng suy nghĩ đó, ta có thể dùng một transformer để hạ dòng điện qua một đường dây power, nhờ đó có thể đo an toàn và dễ dàng các dòng điện hệ thống lớn bằng ammeter rẻ tiền. Tất nhiên, một transformer như vậy sẽ được nối nối tiếp với đường dây power, như (Hình 9.48).

Hãy để ý rằng trong khi PT là một thiết bị hạ áp (step-down), *Current Transformer* (transformer đo dòng điện) (hay *CT*) là một thiết bị tăng áp (step-up) (xét về điện áp), đó là điều cần để *hạ* dòng điện đường dây power. Rất thường gặp là CT được chế tạo thành thiết bị hình bánh donut (doughnut-shaped) mà conductor đường dây power được luồn qua, chính đường dây power đóng vai trò cuộn sơ cấp một vòng (single-turn): (Hình 9.49)

Một số CT được chế tạo để mở ra theo bản lề, cho phép lắp quanh một conductor power mà hoàn toàn không làm xáo trộn conductor. Dòng điện thứ cấp tiêu chuẩn công nghiệp của CT là dải 0 tới 5 amp AC. Giống như PT, CT có thể được chế tạo với tỷ số cuộn dây tuỳ chỉnh để phù hợp với hầu như mọi ứng dụng. Vì dòng điện thứ cấp “đầy tải” của chúng là 5 amp, tỷ số CT thường được mô tả theo số amp sơ cấp đầy tải (full-load) trên 5 amp, như thế này:

![](images/p269_1.png)

Hình 9.48: Ứng dụng đo lường: “Current transformer” hạ dòng điện lớn xuống một giá trị phù hợp với một ammeter thông thường.

![](images/p269_2.png)

Hình 9.49: Conductor mang dòng điện cần đo được luồn qua lỗ. Dòng điện đã được chia tỷ lệ xuống có ở các dây dẫn ra.

![](images/p270_1.png)

CT “donut” trong ảnh có tỷ số 50:5. Tức là khi conductor xuyên qua tâm hình xuyến (torus) đang mang 50 amp dòng điện (AC), sẽ có 5 amp dòng điện được cảm ứng trong cuộn dây của CT.

Vì CT được thiết kế để cấp điện cho ammeter, vốn là load trở kháng thấp (low-impedance), và chúng được quấn như transformer tăng điện áp (step-up), chúng không bao giờ, *không bao giờ* được vận hành với cuộn thứ cấp hở mạch (open-circuited). Không tuân theo cảnh báo này sẽ khiến CT tạo ra điện áp thứ cấp cực cao, nguy hiểm cho cả thiết bị lẫn con người. Để thuận tiện bảo trì thiết bị ammeter, các công tắc ngắn mạch (short-circuiting) thường được lắp song song với cuộn thứ cấp của CT, để đóng lại mỗi khi tháo ammeter ra bảo trì: (Hình 9.50)

![](images/p270_2.png)

Hình 9.50: Công tắc ngắn mạch (Short-circuit) cho phép tháo ammeter khỏi một mạch current transformer đang hoạt động.

Dù có vẻ lạ khi *cố ý* làm ngắn mạch (short-circuit) một linh kiện của hệ thống power, việc đó hoàn toàn đúng đắn và khá cần thiết khi làm việc với current transformer.

### 9.7.4 Transformer lõi không khí

Một loại transformer đặc biệt khác, thường thấy trong mạch tần số vô tuyến (radio-frequency), là transformer *lõi không khí* (air core). (Hình 9.51) Đúng như tên gọi, transformer lõi không khí có cuộn dây quấn quanh một khung không từ tính, thường là một ống rỗng làm từ vật liệu nào đó. Mức độ ghép (hỗ cảm) giữa các cuộn dây trong một transformer như vậy nhỏ hơn nhiều lần so với một transformer lõi sắt (iron-core) tương đương, nhưng các đặc tính không mong muốn của lõi sắt từ (tổn hao dòng điện xoáy, từ trễ, bão hoà, v.v.) hoàn toàn bị loại bỏ. Chính trong các ứng dụng tần số cao (high-frequency) mà những hiệu ứng này của lõi sắt gây nhiều vấn đề nhất.

Cuộn solenoid có điểm ra phía trong, (Hình (a) 9.51), khi không có cuộn quấn chồng, có thể phối hợp

![](images/p271_1.png)

Hình 9.51: Transformer lõi không khí có thể được quấn trên khung hình trụ (a) hoặc hình xuyến (b). Cuộn sơ cấp có điểm ra ở giữa cùng cuộn thứ cấp (a). Cuộn quấn song song hai dây (bifilar) trên khung hình xuyến (b).

các trở kháng không bằng nhau khi không cần cách ly DC. Khi cần cách ly, cuộn quấn chồng được thêm vào phía trên một đầu của cuộn chính. Transformer lõi không khí được dùng ở tần số vô tuyến khi tổn hao lõi sắt quá cao. Transformer lõi không khí thường được mắc song song với một capacitor để chỉnh nó tới cộng hưởng. Trong một ứng dụng như vậy, cuộn quấn chồng được nối giữa antenna vô tuyến và ground. Cuộn thứ cấp được chỉnh tới cộng hưởng bằng một capacitor biến đổi. Đầu ra có thể được lấy từ điểm ra để khuếch đại hoặc tách sóng. Các transformer lõi không khí nhỏ cỡ milimet được dùng trong máy thu vô tuyến. Các máy phát vô tuyến lớn nhất có thể dùng cuộn dây cỡ mét. Các transformer solenoid lõi không khí không bọc chắn được lắp vuông góc với nhau để tránh ghép ký sinh.

Ghép ký sinh được giảm thiểu khi transformer được quấn trên khung hình xuyến (toroid). (Hình (b) 9.51) Transformer lõi không khí hình xuyến cũng cho mức độ ghép cao hơn, đặc biệt với cuộn dây *bifilar* (quấn song song hai dây). Cuộn bifilar được quấn từ một cặp dây xoắn nhẹ. Điều này ngụ ý tỷ số vòng 1:1. Có thể gộp ba hoặc bốn dây để có tỷ số 1:2 và các tỷ số nguyên khác. Cuộn dây không nhất thiết phải là bifilar. Điều đó cho phép tỷ số vòng tuỳ ý. Tuy nhiên, mức độ ghép bị giảm. Transformer lõi không khí hình xuyến hiếm gặp trừ khi làm việc ở VHF (Very High Frequency, tần số rất cao). Với các tần số vô tuyến thấp hơn, người ta ưa dùng vật liệu lõi khác ngoài không khí như bột sắt hoặc ferrite.

### 9.7.5 Tesla Coil

Một ví dụ đáng chú ý về transformer lõi không khí (air-core) là *Tesla Coil* (cuộn Tesla), đặt theo tên thiên tài điện người Serbia Nikola Tesla, người cũng đã phát minh ra motor AC từ trường quay, hệ thống power AC nhiều pha, và nhiều thành phần của công nghệ vô tuyến. Tesla Coil là một transformer tăng áp (step-up) tần số cao (high-frequency) cộng hưởng dùng để tạo ra điện áp cực cao. Một trong những giấc mơ của Tesla là dùng công nghệ cuộn dây của ông để phân phối power điện mà không cần dây, chỉ đơn giản phát nó dưới dạng sóng vô tuyến có thể được thu và dẫn tới load bằng antenna. Sơ đồ cơ bản của một Tesla Coil được cho ở Hình 9.52.

Capacitor, cùng với cuộn sơ cấp của transformer, tạo thành một tank circuit. Cuộn thứ cấp được quấn rất gần cuộn sơ cấp, thường quanh cùng một khung không từ tính. Có nhiều lựa chọn để “kích” mạch sơ cấp, đơn giản nhất là một nguồn AC điện áp cao, tần số thấp (high-voltage, low-frequency) và một khe phóng tia lửa (spark gap): (Hình 9.53)

![](images/p272_1.png)

Hình 9.52: Tesla Coil: một vài vòng sơ cấp dây to, nhiều vòng thứ cấp.

![](images/p272_2.png)

Hình 9.53: Sơ đồ mức hệ thống của Tesla coil được kích bằng khe phóng tia lửa.

Mục đích của nguồn power AC điện áp cao, tần số thấp (high-voltage, low-frequency) là “nạp” tank circuit sơ cấp. Khi khe phóng tia lửa phóng điện, trở kháng thấp của nó khép kín tank circuit capacitor/cuộn sơ cấp, cho phép nó dao động ở tần số cộng hưởng. Các inductor “RFC” là các “Radio Frequency Choke” (cuộn chặn tần số vô tuyến), đóng vai trò trở kháng cao để ngăn nguồn AC can thiệp vào tank circuit đang dao động.

Phía thứ cấp của transformer Tesla coil cũng là một tank circuit, dựa vào điện dung ký sinh tồn tại giữa cực phóng điện và đất (earth ground) để bổ sung cho điện cảm của cuộn thứ cấp. Để hoạt động tối ưu, tank circuit thứ cấp này được chỉnh tới cùng tần số cộng hưởng với mạch sơ cấp, với năng lượng trao đổi không chỉ giữa capacitor và inductor trong dao động cộng hưởng, mà còn qua lại (back-and-forth) giữa cuộn sơ cấp và cuộn thứ cấp. Kết quả nhìn thấy được thật ngoạn mục: (Hình 9.54)

![](images/p273_1.png)

Hình 9.54: Phóng điện điện áp cao tần số cao từ Tesla coil.

Tesla Coil chủ yếu được dùng như những thiết bị trình diễn mới lạ, xuất hiện ở các hội chợ khoa học trường trung học, xưởng dưới tầng hầm, và thỉnh thoảng trong phim khoa học viễn tưởng (science-fiction) kinh phí thấp.

Cần lưu ý rằng Tesla coil có thể là thiết bị cực kỳ nguy hiểm. Bỏng do dòng điện tần số vô tuyến (radio-frequency) (“RF”), giống như mọi bỏng điện, có thể rất sâu, không giống bỏng da do tiếp xúc với vật nóng hay lửa. Dù phóng điện tần số cao (high-frequency) của Tesla coil có tính chất kỳ lạ là vượt quá tần số “cảm nhận điện giật” của hệ thần kinh người, điều này không có nghĩa là Tesla coil không thể làm bạn bị thương hay thậm chí giết chết bạn! Tôi đặc biệt khuyên nên tìm sự trợ giúp của một người thử nghiệm Tesla coil có kinh nghiệm nếu bạn định tự chế tạo một cái.

### 9.7.6 Saturable reactor (Cuộn kháng bão hoà)

Cho tới giờ, ta đã tìm hiểu transformer như một thiết bị chuyển đổi các mức điện áp, dòng điện, và cả trở kháng khác nhau từ mạch này sang mạch khác. Giờ ta sẽ xem nó như một loại thiết bị hoàn toàn khác: một thiết bị cho phép một tín hiệu điện nhỏ thực hiện *điều khiển* một lượng power điện lớn hơn nhiều. Ở chế độ này, transformer hoạt động như một *amplifier* (bộ khuếch đại).

Thiết bị mà tôi đang nói tới được gọi là *saturable-core reactor* (cuộn kháng lõi bão hoà), hay đơn giản là *saturable reactor* (cuộn kháng bão hoà). Thực ra, nó hoàn toàn không phải là transformer, mà là một loại inductor đặc biệt có điện cảm có thể thay đổi bằng cách đưa một dòng điện DC qua một cuộn dây thứ hai quấn quanh cùng lõi sắt. Giống như ferroresonant transformer, saturable reactor dựa vào nguyên lý bão hoà từ. Khi một vật liệu như sắt bị bão hoà hoàn toàn (tức mọi miền từ của nó đều đã xếp thẳng hàng theo lực từ hoá đặt vào), tăng thêm dòng điện qua cuộn từ hoá sẽ không làm từ thông tăng thêm.

Giờ, điện cảm là thước đo mức độ một inductor chống lại sự thay đổi dòng điện bằng cách sinh ra một điện áp theo chiều chống lại. Khả năng sinh ra điện áp chống lại này của inductor liên hệ trực tiếp với sự thay đổi từ thông bên trong inductor do sự thay đổi dòng điện gây ra, và số vòng dây trong inductor. Nếu một inductor có lõi bão hoà, tăng thêm dòng điện sẽ không tạo thêm từ thông, và do đó sẽ không có điện áp nào được cảm ứng để chống lại sự thay đổi dòng điện. Nói cách khác, inductor mất điện cảm (khả năng chống lại sự thay đổi dòng điện) khi lõi của nó bị bão hoà từ.

Nếu điện cảm của một inductor thay đổi, thì điện kháng (và trở kháng) của nó đối với dòng điện AC cũng thay đổi. Trong một mạch có nguồn điện áp không đổi, điều này sẽ dẫn tới thay đổi dòng điện: (Hình 9.55)

![](images/p274_1.png)

Hình 9.55: Nếu điện cảm của L thay đổi, Z<sub>L</sub> sẽ thay đổi tương ứng, do đó làm thay đổi dòng điện trong mạch.

Saturable reactor tận dụng hiệu ứng này bằng cách ép lõi vào trạng thái bão hoà bằng một từ trường mạnh do dòng điện qua một cuộn dây khác tạo ra. Cuộn “power” của reactor là cuộn mang dòng điện load AC, còn cuộn “điều khiển” là cuộn mang dòng điện DC đủ mạnh để đẩy lõi vào bão hoà: (Hình 9.56)

Ký hiệu transformer trông khá lạ (strange-looking) trong sơ đồ trên biểu diễn một saturable-core reactor, cuộn trên là cuộn điều khiển DC còn cuộn dưới là cuộn “power” mà dòng điện AC được điều khiển chạy qua. Dòng điện điều khiển DC tăng tạo ra nhiều từ thông hơn trong lõi reactor, đẩy nó gần hơn tới trạng thái bão hoà, do đó làm giảm điện cảm của cuộn power, giảm trở kháng của nó, và tăng dòng điện tới

![](images/p275_1.png)

Hình 9.56: DC, qua cuộn điều khiển, làm bão hoà lõi. Nhờ đó điều biến điện cảm, trở kháng và dòng điện của cuộn power.

load. Do đó, dòng điện điều khiển DC có khả năng thực hiện *điều khiển* dòng điện AC cấp tới load.

Mạch như hình sẽ hoạt động, nhưng sẽ không hoạt động tốt lắm. Vấn đề thứ nhất là hoạt động transformer tự nhiên của saturable reactor: dòng điện AC qua cuộn power sẽ cảm ứng một điện áp trong cuộn điều khiển, điều này có thể gây rắc rối cho nguồn power DC. Ngoài ra, saturable reactor có xu hướng chỉ điều chỉnh power AC theo một chiều: trong một nửa chu kỳ AC, mmf của hai cuộn dây cộng vào nhau; trong nửa kia, chúng trừ nhau. Do đó, lõi sẽ có nhiều từ thông hơn trong một nửa chu kỳ AC so với nửa kia, và sẽ bão hoà trước trong nửa chu kỳ đó, cho dòng điện load qua dễ dàng hơn theo một chiều so với chiều kia. May mắn là cả hai vấn đề đều có thể khắc phục với chút khéo léo: (Hình 9.57)

![](images/p275_2.png)

Hình 9.57: Các cuộn điều khiển DC lệch pha cho phép điều khiển AC đối xứng.

Hãy để ý vị trí các dấu chấm định pha trên hai reactor: các cuộn power “cùng pha” còn các cuộn điều khiển “lệch pha”. Nếu cả hai reactor giống hệt nhau, mọi điện áp do dòng điện load qua cuộn power cảm ứng vào cuộn điều khiển sẽ triệt tiêu về không tại các cực của pin, nhờ đó loại bỏ vấn đề thứ nhất đã nêu. Hơn nữa, vì dòng điện điều khiển DC qua cả hai reactor tạo ra từ thông theo các chiều khác nhau qua các lõi reactor, một reactor sẽ bão hoà nhiều hơn trong một chu kỳ của power AC còn reactor kia sẽ bão hoà nhiều hơn trong chu kỳ kia, nhờ đó cân bằng tác động điều khiển qua mỗi nửa chu kỳ (half-cycle) để power AC được “tiết lưu” đối xứng. Việc định pha các cuộn điều khiển này có thể thực hiện bằng hai reactor riêng như hình, hoặc trong một thiết kế reactor duy nhất với cách bố trí cuộn dây và lõi thông minh.

Công nghệ saturable reactor thậm chí đã được thu nhỏ tới mức bảng mạch (circuit-board) trong những vỏ gọn nhẹ, được biết rộng rãi hơn với tên *magnetic amplifiers* (bộ khuếch đại từ). Cá nhân tôi thấy điều này thật hấp dẫn: hiệu ứng khuếch đại (một tín hiệu điện điều khiển một tín hiệu khác), vốn thường cần dùng đèn chân không mỏng manh về vật lý hoặc linh kiện bán dẫn “mỏng manh” về điện, có thể được thực hiện trong một thiết bị bền chắc cả về vật lý lẫn về điện. Bộ khuếch đại từ có những nhược điểm so với các đối tác mỏng manh hơn, cụ thể là kích thước, trọng lượng, tính phi tuyến và băng thông (đáp ứng tần số), nhưng sự đơn giản tuyệt đối của chúng vẫn đáng được trân trọng ở một mức độ nào đó, dù không phải về ứng dụng thực tế.

Saturable-core reactor ít phổ biến hơn với tên “saturable-core inductor” (inductor lõi bão hoà) hay *transductors*.

### 9.7.7 Transformer Scott-T

Hệ thống power nhiều pha ban đầu của Nikola Tesla dựa trên các linh kiện 2 pha (2-phase) dễ chế tạo. Tuy nhiên, khi khoảng cách truyền tải tăng lên, hệ thống 3 pha (3-phase) hiệu quả hơn về đường dây truyền tải trở nên nổi bật hơn. Cả linh kiện 2-φ lẫn 3-φ đã cùng tồn tại trong nhiều năm. Cách đấu transformer Scott-T cho phép kết nối các linh kiện 2-φ và 3-φ như motor và alternator với nhau. Yamamoto và Yamaguchi:

Năm 1896, General Electric đã xây dựng một đường dây truyền tải ba pha (three-phase) dài 35.5 km (22 dặm) vận hành ở 11 kV để truyền power tới Buffalo, New York, từ Dự án thác Niagara. Power phát ra hai pha (two-phase) được chuyển thành ba pha (three-phase) bằng các phép biến đổi Scott-T. [1]

Bộ transformer Scott-T, Hình 9.58, gồm một transformer có điểm ra ở giữa T1 và một transformer có điểm ra 86.6% T2 ở phía 3-φ của mạch. Cuộn sơ cấp của cả hai transformer được nối với các điện áp 2-φ. Một đầu của cuộn thứ cấp 86.6% của T2 là một đầu ra 3-φ, đầu kia được nối với điểm ra ở giữa của cuộn thứ cấp T1. Hai đầu của cuộn thứ cấp T1 là hai đầu nối 3-φ còn lại.

Việc đưa power từ máy phát 2-φ Niagara vào đã tạo ra một đầu ra 3-φ cho đường dây truyền tải 3-φ hiệu quả hơn. Ngày nay phổ biến hơn là đưa power 3-φ vào để tạo ra một đầu ra 2-φ nhằm lái một motor 2-φ cũ.

Trong Hình 9.59, ta dùng vector ở cả ký hiệu dạng cực lẫn dạng phức để chứng minh rằng Scott-T chuyển một cặp điện áp 2-φ thành 3-φ. Trước hết, một trong các điện áp 3-φ giống hệt một điện áp 2-φ do tỷ số 1:1 của transformer T1, V<sub>P12</sub>= V<sub>2P1</sub>. Cuộn thứ cấp có điểm ra ở giữa của T1 tạo ra các cực tính ngược nhau của 0.5V<sub>2P1</sub> ở hai đầu cuộn thứ cấp. Giá trị ∠0<sup>o</sup> này được trừ theo vector khỏi điện áp thứ cấp T2 do các phương trình KVL V<sub>31</sub>, V<sub>23</sub>. Điện áp thứ cấp T2 là 0.866V<sub>2P2</sub>

![](images/p277_1.png)

Hình 9.58: Transformer Scott-T chuyển 2-φ thành 3-φ, hoặc ngược lại.

do điểm ra 86.6%. Hãy nhớ rằng pha thứ 2 này của 2-φ là ∠90<sup>o</sup>. Giá trị 0.866V<sub>2P2</sub> này được cộng ở V<sub>31</sub>, trừ ở V<sub>23</sub> trong các phương trình KVL.

![](images/p277_2.png)

Hình 9.59: Các phương trình chuyển đổi 2-φ sang 3-φ của transformer Scott-T.

Ta vẽ các cực tính “DC” khắp mạch chỉ có AC này, để theo dõi cực tính các vòng điện áp Kirchhoff. Trừ ∠0<sup>o</sup> tương đương với cộng ∠180<sup>o</sup>. Điểm mấu chốt là khi cộng 86.6% của ∠90<sup>o</sup> với 50% của ∠180<sup>o</sup> ta được ∠120<sup>o</sup>. Trừ 86.6% của ∠90<sup>o</sup> khỏi 50% của ∠180<sup>o</sup> cho ∠-120<sup>o</sup> hay ∠240<sup>o</sup>.

Trong Hình 9.60, ta biểu diễn bằng đồ thị các vector 2-φ ở (a). Ở (b), các vector được transformer T1 và T2 chia tỷ lệ lần lượt thành 0.5 và 0.866. Ở (c), 1∠120<sup>o</sup> = -0.5∠0<sup>o</sup> + 0.866∠90<sup>o</sup>, và 1∠240<sup>o</sup> = -0.5∠0<sup>o</sup> - 0.866∠90<sup>o</sup>. Ba pha đầu ra là 1∠120<sup>o</sup> và 1∠240<sup>o</sup> từ (c), cùng

![](images/p278_1.png)

Hình 9.60: Giải thích bằng đồ thị các phương trình trong Hình 9.59.

với đầu vào 1∠0<sup>o</sup> (a).

### 9.7.8 Linear Variable Differential Transformer (Transformer vi sai biến đổi tuyến tính)

*Linear variable differential transformer* (transformer vi sai biến đổi tuyến tính) (LVDT) có một cuộn sơ cấp được kích bằng AC quấn giữa hai cuộn thứ cấp trên một khung lõi không khí hình trụ. (Hình 9.61) Một khối sắt từ di động chuyển đổi độ dịch chuyển thành một điện áp biến đổi bằng cách thay đổi mức ghép giữa cuộn sơ cấp được kích và các cuộn thứ cấp. LVDT là một transducer (bộ chuyển đổi) đo độ dịch chuyển hay khoảng cách. Có các thiết bị để đo độ dịch chuyển trên khoảng cách từ một phần milimet tới nửa mét. LVDT bền chắc và chịu bụi bẩn tốt so với encoder quang tuyến tính.

![](images/p278_2.png)

Hình 9.61: LVDT: linear variable differential transformer (transformer vi sai biến đổi tuyến tính).

Điện áp kích thích nằm trong khoảng 0.5 tới 10 VAC ở tần số 1 tới 200 Khz. Lõi ferrite phù hợp ở các tần số này. Nó được kéo dài ra ngoài thân bằng một thanh không từ tính (non-magnetic). Khi lõi được dịch về phía cuộn trên, điện áp trên cuộn này tăng do mức ghép tăng, trong khi điện áp trên cuộn dưới giảm. Nếu lõi được dịch về phía cuộn dưới, điện áp trên cuộn này tăng khi điện áp trên cuộn trên giảm. Về lý thuyết, khối lõi ở chính giữa cho điện áp bằng nhau trên cả hai cuộn. Trên thực tế, điện cảm rò ngăn điểm không (null) giảm hẳn xuống 0 V.

Với khối lõi ở chính giữa, các cuộn thứ cấp đấu nối tiếp trừ (series-opposing) triệt tiêu nhau cho V<sub>13</sub> = 0. Dịch khối lõi lên làm tăng V<sub>13</sub>. Hãy để ý rằng nó cùng pha (in-phase) với V<sub>1</sub>, cuộn trên, và lệch pha 180<sup>o</sup> với V<sub>3</sub>, cuộn dưới.

Dịch khối lõi xuống từ vị trí chính giữa làm tăng V<sub>13</sub>. Tuy nhiên, nó lệch pha 180<sup>o</sup> với V<sub>1</sub>, cuộn trên, và cùng pha (in-phase) với V<sub>3</sub>, cuộn dưới. Dịch khối lõi từ trên xuống dưới cho thấy một cực tiểu tại điểm giữa, với sự đảo pha 180<sup>o</sup> khi đi qua điểm giữa.

- **ÔN TẬP:**
- Transformer có thể được dùng để biến đổi trở kháng cũng như điện áp và dòng điện. Khi việc này được thực hiện để cải thiện sự truyền power tới một load, nó được gọi là *impedance matching* (phối hợp trở kháng).
- *Potential Transformer* (PT) là một transformer đo lường đặc biệt được thiết kế để cung cấp tỷ số hạ áp (step-down) điện áp chính xác cho voltmeter đo điện áp của hệ thống power cao áp.
- *Current Transformer* (CT) là một transformer đo lường đặc biệt khác được thiết kế để hạ dòng điện qua một đường dây power xuống mức an toàn để ammeter đo.
- Transformer *lõi không khí (air-core)* là transformer không có lõi sắt từ.
- *Tesla Coil* là một transformer tăng áp (step-up), lõi không khí (air-core), cộng hưởng, được thiết kế để tạo ra điện áp AC rất cao ở tần số cao.
- *Saturable reactor* (cuộn kháng bão hoà) là một loại inductor đặc biệt, có điện cảm có thể được điều khiển bằng dòng điện DC qua một cuộn dây thứ hai quanh cùng lõi. Với đủ dòng điện DC, lõi từ có thể bị bão hoà, làm giảm điện cảm của cuộn power một cách có kiểm soát.
- *Scott-T transformer* (transformer Scott-T) chuyển power 3-φ thành power 2-φ và ngược lại.
- *Linear variable differential transformer* (transformer vi sai biến đổi tuyến tính), còn gọi là LVDT, là một thiết bị đo khoảng cách. Nó có một lõi sắt từ di động để thay đổi mức ghép giữa cuộn sơ cấp được kích và một cặp cuộn thứ cấp.

## 9.8 Những lưu ý thực tế

### 9.8.1 Khả năng chịu power

Như đã thấy, transformer phải được thiết kế tốt để đạt được mức ghép power chấp nhận được, độ ổn định điện áp chặt chẽ và méo dòng điện kích từ thấp. Ngoài ra, transformer phải được thiết kế để mang các giá trị dòng điện cuộn sơ cấp và thứ cấp dự kiến mà không gặp rắc rối gì. Điều này có nghĩa là conductor cuộn dây phải được làm từ dây có cỡ phù hợp để tránh mọi vấn đề quá nhiệt. Một transformer lý tưởng sẽ có ghép hoàn hảo (không có điện cảm rò), độ ổn định điện áp hoàn hảo, dòng điện kích từ hoàn toàn dạng sin, không có tổn hao từ trễ hay dòng điện xoáy, và dây đủ dày để chịu bất kỳ lượng dòng điện nào. Đáng tiếc là transformer lý tưởng sẽ phải lớn và nặng vô hạn để đáp ứng các mục tiêu thiết kế này. Do đó, trong công việc thiết kế transformer *thực tế*, phải có những thoả hiệp.

Lõi sắt của transformer phải có kích thước đủ để chịu tổng từ thông mà không bị bão hoà quá mức. Định mức volt-amp và các tính chất từ của vật liệu lõi xác định tổng từ thông cho phép, Một transformer có định mức volt-amp cao hơn cần lõi lớn hơn với ít vòng dây đường kính lớn hơn. Quá ít vòng dây đối với một kích thước lõi cụ thể sẽ gây bão hoà từ trong lõi, dẫn tới dòng điện quá mức và quá nhiệt.

Ngoài ra, cách điện của conductor cuộn dây là một mối quan tâm khi gặp điện áp cao, như thường gặp trong các transformer phân phối power tăng áp (step-up) và hạ áp (step-down). Không chỉ các cuộn dây phải được cách điện tốt khỏi lõi sắt, mà mỗi cuộn dây còn phải được cách điện đủ với cuộn kia để duy trì cách ly điện giữa các cuộn dây.

Tôn trọng những giới hạn này, transformer được định mức cho những mức điện áp và dòng điện cuộn sơ cấp và thứ cấp nhất định, dù định mức dòng điện thường được suy ra từ định mức volt-amp (VA) gán cho transformer. Ví dụ, lấy một transformer hạ áp (step-down) với định mức điện áp sơ cấp 120 volt, định mức điện áp thứ cấp 48 volt, và định mức VA là 1 kVA (1000 VA). Dòng điện cuộn dây cực đại có thể được xác định như sau:

![](images/p280_1.png)

Đôi khi cuộn dây sẽ mang định mức dòng điện tính bằng amp, nhưng điều này thường thấy ở các transformer nhỏ. Transformer lớn hầu như luôn được định mức theo điện áp cuộn dây và VA hoặc kVA.

### 9.8.2 Thiết kế cuộn dây

Số vòng của cuộn thứ cấp transformer được tính dễ dàng dựa trên tỷ số điện áp và số vòng sơ cấp Ns=Np(Vs/Vp). Vấn đề là xác định số vòng sơ cấp cho một transformer power lõi sắt. Mật độ từ thông và diện tích tiết diện của lõi sắt xác định số vòng tối thiểu của cuộn sơ cấp. Các yếu tố khác gồm điện áp và tần số sơ cấp, mức tăng nhiệt độ cho phép trên nhiệt độ môi trường. Mục đích của mục này là xác định số vòng sơ cấp tối thiểu cho một kích thước lõi cho trước.

**Thiết kế lõi và cuộn dây transformer**

- Bắt đầu với một trong hai: định mức volt-amp mong muốn, hoặc diện tích lõi đã biết
  - **VA mong muốn:** Tính diện tích tiết diện A’ cần thiết cho lõi. Phương trình (1) Hình 9.63.
  - **Diện tích lõi đã biết:** Với một lõi có sẵn, đo và tính A’ theo Hình 9.62. Tính VA mà lõi sẽ chịu được bằng phương trình (2) Hình 9.63.
- Tra Bảng 9.1, chọn dòng VA kế tiếp cao hơn VA của lõi của bạn. Chọn mật độ từ thông B từ dòng đó.
- Tính số vòng sơ cấp Np bằng phương trình (3), dùng phần A hoặc A’ của phương trình (3) Hình 9.63.
- Cỡ dây
  - Tra Bảng 9.1, cùng dòng như trước, lấy giá trị cir-mil/Amp. Đây là số circular-mils trên mỗi Amp tiết diện cần cho cuộn sơ cấp trên lõi.

![](images/p281_1.png)

Hình 9.62: Diện tích lõi transformer

  - Diện tích dây cir-mil = Ip * cir-mil/Amp từ Bảng 9.1.
  - Chọn cỡ dây AWG tương ứng với Diện tích dây cir-mil ở trên trong Xem Tập V - Tham khảo, Chương 1 Các phương trình hữu ích, Chọn cỡ dây cho inductor. Chọn dòng có giá trị circular-mil lớn hơn kế tiếp. AWG tương ứng là cỡ cho cuộn sơ cấp
- Chọn Es là điện áp thứ cấp. Phương trình (5) Hình 9.63 cho số vòng thứ cấp. Hãy để ý hệ số 1.05 bù cho tổn hao trong một transformer thực tế
- Is = Ip(Ep/Es)
- Xác định cỡ dây AWG cho cuộn thứ cấp tương tự như quy trình cho cỡ dây sơ cấp, dùng cùng giá trị cir-mil/Amp.

Bảng 9.2 cho thấy kết quả tính toán cho các lõi khác nhau trong bảng 9.1.

- VA volt-amps và Mật độ từ thông B - chép từ Bảng 9.1)
- Diện tích lõi A’ sq-in - kết quả từ phương trình (1)
- Diện tích lõi A sq-in - kết quả từ phương trình (1b)
- Mật độ dòng điện Amp/sq-in - Amp/sq-in từ [2]
- Mật độ dòng điện quy đổi từ Amp/sq-in sang cir-mil/Amp - cir-mil/Amp = (1.27e6)/(Amp/sq-in)
- Số vòng sơ cấp Np - Tính từ phương trình (3)

![](images/p282_1.png)

Hình 9.63: Các phương trình thiết kế transformer, theo ITT [2]

Bảng 9.1: Chọn kích thước lõi và dây transformer. Theo ITT[2]

| VA | B | Amp/sq-in | cir-mil/Amp |
|---|---|---|---|
| 24 | 13,500 | 2330 | 545 |
| 37 | 13,000 | 2130 | 596 |
| 54 | 13,000 | 2030 | 626 |
| 82 | 12,500 | 1800 | 706 |
| 110 | 12,000 | 1770 | 718 |
| 145 | 12,000 | 1600 | 794 |
| 195 | 11,000 | 1500 | 847 |
| 525 | 10,500 | 1220 | 1041 |

- diện tích dây cir-mil - Tính: (Mật độ dòng điện cir-mil/Amp)*(Ip), Ip từ phương trình (4)
- Cỡ AWG của dây sơ cấp tương ứng với Tập V - Tham khảo, Chương 1 Các phương trình hữu ích, Chọn cỡ dây cho inductor

Bảng Tập V - Tham khảo, Chương 1 Các phương trình hữu ích, Chọn cỡ dây cho inductor

Bảng 9.2: Chọn kích thước lõi và dây transformer cho các lõi ví dụ

| VA | Mật độ | Diện tích | Diện tích | Mật độ | Mật độ | Số vòng | Diện tích | A |
|---|---|---|---|---|---|---|---|---|
|  | từ thông | lõi | lõi | dòng điện | dòng điện | sơ cấp | dây | W |
| Ep*Ip | B | A’ sq-in | A sq-cm | Amp/sq-in | cir-mil/Amp | Np | cir-mil | G |
| 24 | 13,500 | 0.878 | 5.665 | 2330 | 545 | 589 | 109 | 29 |
| 37 | 13,000 | 1.09 | 7.032 | 2130 | 596 | 493 | 184 | 27 |
| 54 | 13,000 | 1.317 | 8.497 | 2030 | 626 | 408 | 282 | 25 |
| 82 | 12,500 | 1.623 | 10.471 | 1800 | 706 | 344 | 482 | 23 |
| 110 | 12,000 | 1.88 | 12.129 | 1770 | 718 | 309 | 658 | 21 |
| 145 | 12,000 | 2.158 | 13.923 | 1600 | 794 | 270 | 959 | 20 |
| 195 | 11,000 | 2.503 | 16.148 | 1500 | 847 | 254 | 1376 | 18 |
| 525 | 10,500 | 4.106 | 26.49 | 1220 | 1041 | 162 | 4554 | 13 |

### 9.8.3 Tổn hao năng lượng

Khi transformer truyền power, chúng làm vậy với tổn hao tối thiểu. Như đã nói trước đây, các thiết kế transformer power hiện đại thường vượt 95% hiệu suất. Tuy nhiên, cũng nên biết một phần power bị tổn hao này đi đâu, và điều gì làm nó bị tổn hao.

Tất nhiên, có power bị tổn hao do điện trở của các cuộn dây. Trừ khi dùng dây siêu dẫn, sẽ luôn có power bị tiêu tán dưới dạng nhiệt qua điện trở của các conductor mang dòng điện (current-carrying). Vì transformer cần dây dài như vậy, tổn hao này có thể là một yếu tố đáng kể. Tăng cỡ dây cuộn là một cách để giảm thiểu tổn hao này, nhưng chỉ đổi lại bằng việc tăng đáng kể chi phí, kích thước và trọng lượng.

Gác tổn hao điện trở sang một bên, phần lớn tổn hao power của transformer là do các hiệu ứng từ trong lõi. Có lẽ đáng kể nhất trong số các “tổn hao lõi” này là *eddy-current loss* (tổn hao dòng điện xoáy), tức sự tiêu tán power trên điện trở do các dòng điện cảm ứng chạy qua sắt của lõi. Vì sắt là conductor của điện đồng thời là một “conductor” từ thông tuyệt vời, sẽ có dòng điện được cảm ứng trong sắt giống như có dòng điện được cảm ứng trong các cuộn thứ cấp từ từ trường xoay chiều. Các dòng điện cảm ứng này – như mô tả bởi điều khoản về tính vuông góc của Định luật Faraday – có xu hướng lưu thông qua tiết diện (cross-section) của lõi vuông góc với các vòng dây sơ cấp. Chuyển động tròn của chúng mang lại cho chúng cái tên khác thường: giống như những xoáy nước trong dòng chảy lưu thông vòng quanh thay vì chuyển động theo đường thẳng.

Sắt là một conductor điện tạm được, nhưng không tốt bằng đồng hay nhôm, vật liệu thường dùng làm cuộn dây. Do đó, các “dòng điện xoáy” này phải vượt qua một điện trở đáng kể khi lưu thông qua lõi. Khi vượt qua điện trở do sắt tạo ra, chúng tiêu tán power dưới dạng nhiệt. Vì vậy, ta có một nguồn gây kém hiệu quả trong transformer khó loại bỏ.

Hiện tượng này rõ rệt tới mức nó thường được tận dụng làm một phương tiện gia nhiệt vật liệu sắt (chứa sắt (iron-containing)). Bức ảnh ở (Hình 9.64) cho thấy một thiết bị “gia nhiệt cảm ứng” (induction heating) đang làm tăng nhiệt độ một đoạn ống lớn. Các vòng dây phủ cách điện chịu nhiệt cao (high-temperature) bao quanh chu vi ống, cảm ứng dòng điện xoáy trong thành ống bằng cảm ứng điện từ. Để tối đa hoá hiệu ứng dòng điện xoáy, người ta dùng dòng điện xoay chiều tần số cao (high-frequency) thay vì tần số lưới power (60 Hz). Các thiết bị dạng hộp ở bên phải ảnh tạo ra AC tần số cao (high-frequency) và điều khiển lượng dòng điện trong dây để ổn định nhiệt độ ống tại một “điểm đặt” (set-point) định trước (pre-determined).

![](images/p284_1.png)

Hình 9.64: Gia nhiệt cảm ứng: cuộn sơ cấp cách điện cảm ứng dòng điện vào ống sắt có tổn hao (thứ cấp).

Chiến lược chính để giảm nhẹ các dòng điện xoáy lãng phí này trong lõi transformer là làm lõi sắt thành các lá, mỗi lá được phủ một lớp vecni cách điện để lõi được chia thành những lát mỏng. Kết quả là bề rộng trong lõi để dòng điện xoáy lưu thông rất nhỏ: (Hình 9.65)

![](images/p284_2.png)

Hình 9.65: Chia lõi sắt thành các lá thép mỏng cách điện giảm thiểu tổn hao dòng điện xoáy.

Lõi *ghép lá* (laminated) như lõi trình bày ở đây là tiêu chuẩn trong hầu hết các transformer tần số thấp (low-frequency). Hãy nhớ lại từ bức ảnh transformer bị cắt làm đôi rằng lõi sắt gồm nhiều lá mỏng thay vì một khối đặc. Tổn hao dòng điện xoáy tăng theo tần số, nên transformer được thiết kế để chạy với power tần số cao hơn (higher-frequency) (như 400 Hz, dùng trong nhiều ứng dụng quân sự và máy bay) phải dùng lá thép mỏng hơn để giữ tổn hao ở mức tối thiểu chấp nhận được. Điều này có tác dụng không mong muốn là làm tăng chi phí sản xuất transformer.

Một kỹ thuật khác, tương tự, để giảm thiểu tổn hao dòng điện xoáy, hoạt động tốt hơn cho các ứng dụng tần số cao (high-frequency), là làm lõi từ bột sắt thay vì các lá sắt mỏng. Giống như các lá thép, những hạt sắt này được phủ riêng từng hạt một lớp vật liệu cách điện, khiến lõi không dẫn điện ngoại trừ trong phạm vi bề rộng của mỗi hạt. Lõi bột sắt thường thấy trong các transformer xử lý dòng điện tần số vô tuyến (radio-frequency).

Một “tổn hao lõi” khác là *hysteresis* (từ trễ) từ. Mọi vật liệu sắt từ đều có xu hướng giữ lại một mức độ từ hoá nào đó sau khi tiếp xúc với từ trường bên ngoài. Xu hướng giữ từ tính này được gọi là “hysteresis” (từ trễ), và cần một lượng năng lượng nhất định để vượt qua sự chống lại thay đổi này mỗi khi từ trường do cuộn sơ cấp tạo ra đổi cực tính (hai lần mỗi chu kỳ AC). Loại tổn hao này có thể được giảm nhẹ bằng cách chọn vật liệu lõi tốt (chọn hợp kim lõi có từ trễ thấp, thể hiện qua đường cong từ trễ B/H “mảnh”), và thiết kế lõi cho mật độ từ thông tối thiểu (diện tích tiết diện (cross-sectional) lớn).

Tổn hao năng lượng của transformer có xu hướng tệ hơn khi tần số tăng. Hiệu ứng bề mặt trong conductor cuộn dây làm giảm diện tích tiết diện (cross-sectional) khả dụng cho dòng electron, do đó làm tăng điện trở hiệu dụng khi tần số tăng và tạo ra nhiều power bị tổn hao hơn qua tiêu tán điện trở. Tổn hao lõi từ cũng bị khuếch đại ở tần số cao hơn, các hiệu ứng dòng điện xoáy và từ trễ trở nên nghiêm trọng hơn. Vì lý do này, các transformer có kích thước đáng kể được thiết kế để hoạt động hiệu quả trong một dải tần số hạn chế. Trong hầu hết các hệ thống phân phối power, nơi tần số lưới rất ổn định, người ta sẽ nghĩ tần số quá mức không bao giờ gây vấn đề. Đáng tiếc là nó có gây vấn đề, dưới dạng các hài do load phi tuyến tạo ra.

Như ta đã thấy ở các chương trước, dạng sóng không sin tương đương với một chuỗi cộng nhiều dạng sóng sin ở các biên độ và tần số khác nhau. Trong hệ thống power, các tần số khác này là bội số nguyên (whole-number) của tần số cơ bản (tần số lưới), nghĩa là chúng luôn cao hơn, chứ không thấp hơn, tần số thiết kế của transformer. Ở mức đáng kể, chúng có thể gây quá nhiệt nghiêm trọng cho transformer. Transformer power có thể được thiết kế để chịu những mức hài nhất định của hệ thống power, và khả năng này đôi khi được biểu thị bằng một định mức “K factor” (hệ số K).

### 9.8.4 Điện dung và điện cảm ký sinh

Ngoài định mức power và tổn hao power, transformer thường ẩn chứa những hạn chế không mong muốn khác mà người thiết kế mạch phải được biết. Giống như các đối tác đơn giản hơn của chúng – inductor – transformer thể hiện điện dung do chất điện môi cách điện giữa các conductor: từ cuộn này sang cuộn kia, từ vòng này sang vòng kia (trong một cuộn dây), và từ cuộn dây sang lõi. Thông thường điện dung này không đáng lo trong ứng dụng power, nhưng các ứng dụng tín hiệu nhỏ (đặc biệt ở tần số cao) có thể không chịu được điểm “khó chiều” này. Ngoài ra, hiệu ứng có điện dung cùng với điện cảm thiết kế của cuộn dây mang lại cho transformer khả năng *cộng hưởng* tại một tần số cụ thể, chắc chắn là một mối quan tâm thiết kế trong các ứng dụng tín hiệu nơi tần số đặt vào có thể đạt tới điểm này (thường tần số cộng hưởng của transformer power nằm xa hơn nhiều so với tần số của power AC mà nó được thiết kế để hoạt động).

Giữ từ thông (bảo đảm từ thông của transformer không thoát ra để gây nhiễu thiết bị khác, và bảo đảm từ thông của các thiết bị khác được chắn khỏi lõi transformer) là một mối quan tâm khác chung cho cả inductor lẫn transformer.

Liên quan mật thiết tới vấn đề giữ từ thông là điện cảm rò. Ta đã thấy tác hại của điện cảm rò đối với độ ổn định điện áp qua các mô phỏng SPICE ở đầu chương này. Vì điện cảm rò tương đương với một điện cảm nối nối tiếp với cuộn dây transformer, nó thể hiện thành một trở kháng nối tiếp với load. Do đó, load hút càng nhiều dòng điện, điện áp có tại các cực cuộn thứ cấp càng thấp. Thông thường, độ ổn định điện áp tốt là điều mong muốn trong thiết kế transformer, nhưng có những ứng dụng ngoại lệ. Như đã nói trước đây, mạch chiếu sáng phóng điện cần một transformer tăng áp (step-up) có độ ổn định điện áp “lỏng” (kém) để bảo đảm điện áp giảm sau khi hồ quang đã được thiết lập qua đèn. Một cách để đáp ứng tiêu chí thiết kế này là thiết kế transformer với các đường rò từ thông để từ thông đi vòng qua (các) cuộn thứ cấp. Từ thông rò thu được sẽ tạo ra điện cảm rò, điều này đến lượt nó tạo ra độ ổn định kém cần cho chiếu sáng phóng điện.

### 9.8.5 Bão hoà lõi

Hiệu năng của transformer cũng bị ràng buộc bởi giới hạn từ thông của lõi. Với transformer lõi sắt từ, ta phải lưu ý giới hạn bão hoà của lõi. Hãy nhớ rằng vật liệu sắt từ không thể chịu mật độ từ thông vô hạn: chúng có xu hướng “bão hoà” ở một mức nhất định (do vật liệu và kích thước lõi quyết định), nghĩa là tăng thêm lực từ trường (mmf) không dẫn tới tăng từ thông (Φ) tương ứng.

Khi cuộn sơ cấp của transformer bị quá tải do điện áp đặt vào quá mức, từ thông lõi có thể đạt mức bão hoà trong những thời điểm đỉnh của chu kỳ sóng sin AC. Nếu điều này xảy ra, điện áp cảm ứng trong cuộn thứ cấp sẽ không còn khớp hình dạng sóng (wave-shape) với điện áp cấp cho cuộn sơ cấp. Nói cách khác, transformer bị quá tải sẽ *làm méo* hình dạng sóng từ cuộn sơ cấp sang cuộn thứ cấp, tạo ra hài trong đầu ra của cuộn thứ cấp. Như đã thảo luận trước đây, thành phần hài trong hệ thống power AC thường gây ra vấn đề.

Các transformer đặc biệt gọi là *peaking transformers* (transformer tạo xung đỉnh) tận dụng nguyên lý này để tạo ra các xung điện áp ngắn gần đỉnh của dạng sóng điện áp nguồn. Lõi được thiết kế để bão hoà nhanh và đột ngột, ở các mức điện áp thấp hơn nhiều so với đỉnh. Điều này dẫn tới một dạng sóng từ thông sóng sin (sine-wave) bị cắt cụt nặng, và các xung điện áp thứ cấp chỉ xuất hiện khi từ thông đang thay đổi (dưới mức bão hoà): (Hình 9.66)

Một nguyên nhân khác gây bão hoà lõi transformer bất thường là vận hành ở tần số thấp hơn bình thường. Ví dụ, nếu một transformer power được thiết kế để hoạt động ở 60 Hz bị buộc phải hoạt động ở 50 Hz, từ thông phải đạt mức đỉnh lớn hơn trước để tạo ra cùng điện áp chống lại cần để cân bằng với điện áp nguồn. Điều này đúng ngay cả khi điện áp nguồn vẫn như trước. (Hình 9.67)

Vì điện áp tức thời của cuộn dây tỷ lệ với *tốc độ thay đổi* của từ thông tức thời trong transformer, một dạng sóng điện áp đạt cùng giá trị đỉnh, nhưng mất nhiều thời gian hơn để hoàn thành mỗi nửa chu kỳ (half-cycle), đòi hỏi từ thông duy trì cùng

![](images/p287_1.png)

Hình 9.66: Các dạng sóng điện áp và từ thông của một peaking transformer.

![](images/p287_2.png)

Hình 9.67: Từ thông cao hơn trong lõi transformer được kích bằng 50 Hz so với 60 Hz với cùng điện áp.

tốc độ thay đổi như trước, nhưng trong những khoảng thời gian dài hơn. Do đó, nếu từ thông phải tăng với cùng tốc độ như trước, nhưng trong thời gian dài hơn, nó sẽ tăng tới một giá trị đỉnh lớn hơn. (Hình 9.68)

Về mặt toán học, đây là một ví dụ khác của giải tích trong thực tế. Vì điện áp tỷ lệ với tốc độ thay đổi (rate-of-change) của từ thông, ta nói dạng sóng điện áp là *derivative* (đạo hàm) của dạng sóng từ thông, “đạo hàm” là phép toán giải tích định nghĩa một hàm toán học (dạng sóng) theo tốc độ thay đổi (rate-of-change) của một hàm khác. Tuy nhiên, nếu nhìn theo góc ngược lại, và liên hệ dạng sóng ban đầu với đạo hàm của nó, ta có thể gọi dạng sóng ban đầu là *integral* (tích phân) của dạng sóng đạo hàm. Trong trường hợp này, dạng sóng điện áp là đạo hàm của dạng sóng từ thông, và dạng sóng từ thông là tích phân của dạng sóng điện áp.

Tích phân của bất kỳ hàm toán học nào tỷ lệ với diện tích tích luỹ bên dưới đường cong của hàm đó. Vì mỗi nửa chu kỳ (half-cycle) của dạng sóng 50 Hz tích luỹ nhiều diện tích giữa nó và đường không của đồ thị hơn dạng sóng 60 Hz – và ta biết rằng từ thông là tích phân của điện áp – từ thông sẽ đạt giá trị cao hơn ở Hình 9.68.

![](images/p288_1.png)

Hình 9.68: Từ thông thay đổi với cùng tốc độ tăng tới mức cao hơn ở 50 Hz so với ở 60 Hz.

Thêm một nguyên nhân khác gây bão hoà transformer là sự có mặt của dòng điện DC trong cuộn sơ cấp. Bất kỳ lượng điện áp DC nào sụt trên cuộn sơ cấp của transformer đều sẽ gây thêm từ thông trong lõi. Phần từ thông “phân cực” (bias) hay “lệch” (offset) thêm này sẽ đẩy dạng sóng từ thông xoay chiều gần bão hoà hơn trong một nửa chu kỳ (half-cycle) so với nửa kia. (Hình 9.69)

Với hầu hết transformer, bão hoà lõi là một hiệu ứng rất không mong muốn, và nó được tránh nhờ thiết kế tốt: thiết kế cuộn dây và lõi sao cho mật độ từ thông giữ thấp hơn nhiều so với mức bão hoà. Điều này bảo đảm quan hệ giữa mmf và Φ tuyến tính hơn suốt chu kỳ từ thông, điều tốt vì nó giúp dạng sóng dòng điện từ hoá ít méo hơn. Ngoài ra, thiết kế lõi cho mật độ từ thông thấp tạo ra một biên an toàn giữa các đỉnh từ thông bình thường và giới hạn bão hoà lõi để thích ứng với các điều kiện bất thường thỉnh thoảng xảy ra như biến động tần số và độ lệch DC (DC offset).

![](images/p289_1.png)

Hình 9.69: DC trong cuộn sơ cấp dịch các đỉnh dạng sóng về phía giới hạn bão hoà trên.

### 9.8.6 Dòng điện khởi động (Inrush current)

Khi một transformer mới được nối vào nguồn điện áp AC, có thể có một xung dòng điện đáng kể qua cuộn sơ cấp gọi là *inrush current* (dòng điện khởi động). (Hình 9.74) Điều này tương tự như dòng điện khởi động mà một motor điện thể hiện khi được khởi động bằng cách nối đột ngột vào nguồn power, dù inrush của transformer là do một hiện tượng khác gây ra.

Ta biết rằng tốc độ thay đổi của từ thông tức thời trong lõi transformer tỷ lệ với sụt áp tức thời trên cuộn sơ cấp. Hay, như đã nói trước đây, dạng sóng điện áp là đạo hàm của dạng sóng từ thông, và dạng sóng từ thông là tích phân của dạng sóng điện áp. Trong một transformer hoạt động liên tục (continuously-operating), hai dạng sóng này lệch pha (phase-shifted) 90<sup>o</sup>. (Hình 9.70) Vì từ thông (Φ) tỷ lệ với sức từ động (mmf) trong lõi, và mmf tỷ lệ với dòng điện cuộn dây, dạng sóng dòng điện sẽ cùng pha (in-phase) với dạng sóng từ thông, và cả hai đều trễ pha 90<sup>o</sup> so với dạng sóng điện áp:

![](images/p289_2.png)

Hình 9.70: Hoạt động xác lập (steady-state) liên tục: từ thông, giống như dòng điện, trễ pha 90<sup>o</sup> so với điện áp đặt vào.

Giả sử cuộn sơ cấp của một transformer được nối đột ngột vào một nguồn điện áp AC đúng vào thời điểm điện áp tức thời ở giá trị đỉnh dương. Để transformer tạo ra một sụt áp chống lại cân bằng với điện áp nguồn đặt vào này, phải sinh ra một từ thông có giá trị tăng nhanh. Kết quả là dòng điện cuộn dây tăng nhanh, nhưng thực ra không nhanh hơn trong điều kiện bình thường: (Hình 9.71)

![](images/p290_1.png)

Hình 9.71: Nối transformer vào lưới tại đỉnh volt AC: từ thông tăng nhanh từ không, giống như hoạt động xác lập (steady-state).

Cả từ thông lõi lẫn dòng điện cuộn dây đều bắt đầu từ không và tăng tới cùng các giá trị đỉnh như khi hoạt động liên tục. Do đó, không có “xung” dòng điện hay “dòng điện khởi động” nào trong kịch bản này. (Hình 9.71)

Ngược lại, hãy xét điều gì xảy ra nếu transformer được nối vào nguồn điện áp AC đúng vào thời điểm điện áp tức thời bằng không. Trong hoạt động liên tục (khi transformer đã được cấp điện khá lâu), đây là thời điểm cả từ thông lẫn dòng điện cuộn dây ở đỉnh âm, với tốc độ thay đổi (rate-of-change) bằng không (dΦ/dt = 0 và di/dt = 0). Khi điện áp tăng lên đỉnh dương, các dạng sóng từ thông và dòng điện tăng tới tốc độ thay đổi (rates-of-change) dương cực đại, rồi tiếp tục lên tới đỉnh dương khi điện áp giảm về mức không:

Tuy nhiên, có một khác biệt đáng kể giữa hoạt động ở chế độ liên tục (continuous-mode) và điều kiện khởi động đột ngột giả định trong kịch bản này: trong hoạt động liên tục, mức từ thông và dòng điện ở đỉnh âm khi điện áp ở điểm không; còn trong một transformer đã để không, cả từ thông lẫn dòng điện cuộn dây đều phải bắt đầu từ *không*. Khi từ thông tăng để đáp ứng với điện áp đang tăng, nó sẽ tăng từ không trở lên, chứ không phải từ một trạng thái âm (đã từ hoá) trước đó như ta thường có trong một transformer đã được cấp điện một lúc. Do đó, trong một transformer vừa “khởi động”, từ thông sẽ đạt xấp xỉ gấp đôi độ lớn đỉnh bình thường khi nó “tích phân” diện tích dưới nửa chu kỳ (half-cycle) đầu tiên của dạng sóng điện áp: (Hình 9.73)

Trong một transformer lý tưởng, dòng điện từ hoá cũng sẽ tăng tới xấp xỉ gấp đôi giá trị đỉnh bình thường, tạo ra mmf cần thiết để tạo từ thông cao hơn bình thường (higher-than-normal) này. Tuy nhiên, hầu hết transformer không được thiết kế với đủ biên giữa đỉnh từ thông bình thường và giới hạn bão hoà để tránh bão hoà trong một điều kiện như thế này, nên lõi gần như chắc chắn sẽ bão hoà trong nửa chu kỳ (half-cycle) điện áp đầu tiên này. Trong khi bão hoà, cần lượng mmf không tương xứng để tạo ra từ thông. Điều này có nghĩa là dòng điện

![](images/p291_1.png)

Hình 9.72: Bắt đầu tại e=0 V không giống như chạy liên tục ở Hình 9.3. Các dạng sóng dự kiến này là sai – Φ và i phải bắt đầu từ không.

![](images/p291_2.png)

Hình 9.73: Bắt đầu tại e=0 V, Φ bắt đầu từ điều kiện ban đầu Φ=0, tăng tới gấp đôi giá trị bình thường, giả định nó không làm bão hoà lõi.

cuộn dây, thứ tạo ra mmf để gây ra từ thông trong lõi, sẽ tăng không tương xứng tới một giá trị *dễ dàng vượt quá* gấp đôi đỉnh bình thường của nó: (Hình 9.74)

![](images/p292_1.png)

Hình 9.74: Bắt đầu tại e=0 V, dòng điện cũng tăng tới gấp đôi giá trị bình thường đối với lõi không bão hoà, hoặc cao hơn đáng kể trong trường hợp bão hoà (theo thiết kế).

Đây là cơ chế gây ra dòng điện khởi động trong cuộn sơ cấp của transformer khi được nối vào một nguồn điện áp AC. Như bạn thấy, độ lớn của dòng điện khởi động phụ thuộc mạnh vào thời điểm chính xác thực hiện kết nối điện với nguồn. Nếu transformer tình cờ có một chút từ dư trong lõi vào lúc nối với nguồn, dòng khởi động có thể còn nghiêm trọng hơn. Vì vậy, các thiết bị bảo vệ quá dòng của transformer thường thuộc loại “tác động chậm” (slow-acting), để chịu được những xung dòng điện như thế này mà không ngắt mạch.

### 9.8.7 Nhiệt và tiếng ồn

Ngoài các hiệu ứng điện không mong muốn, transformer còn có thể thể hiện những hiệu ứng vật lý không mong muốn, đáng chú ý nhất là sinh nhiệt và tiếng ồn. Tiếng ồn chủ yếu là một hiệu ứng gây phiền toái, nhưng nhiệt là một vấn đề có thể nghiêm trọng vì cách điện cuộn dây sẽ bị hỏng nếu để quá nhiệt. Có thể giảm thiểu sinh nhiệt bằng thiết kế tốt, bảo đảm lõi không tiến gần mức bão hoà, dòng điện xoáy được giảm thiểu, và cuộn dây không bị quá tải hay vận hành quá gần khả năng chịu dòng (ampacity) cực đại.

Transformer power lớn có lõi và cuộn dây ngâm trong bể dầu để truyền nhiệt và giảm tiếng ồn, đồng thời đẩy hơi ẩm ra, thứ mà nếu không sẽ làm suy giảm tính toàn vẹn của cách điện cuộn dây. Các ống “tản nhiệt” (radiator) tiêu tán nhiệt (Heat-dissipating) ở bên ngoài vỏ transformer tạo một đường dòng dầu đối lưu để truyền nhiệt từ lõi transformer ra không khí xung quanh: (Hình 9.75)

![](images/p293_1.png)

Hình 9.75: Transformer power lớn được ngâm trong dầu cách điện tản nhiệt.

Transformer không dầu (Oil-less), hay transformer “khô”, thường được định mức theo “độ tăng” nhiệt độ vận hành cực đại (mức tăng nhiệt độ so với môi trường) theo một hệ thống cấp chữ cái (letter-class): A, B, F hoặc H. Các mã chữ cái này được sắp xếp theo thứ tự chịu nhiệt từ thấp nhất tới cao nhất:

- **Cấp A:** Độ tăng nhiệt độ cuộn dây không quá 55<sup>o</sup> Celsius, ở nhiệt độ không khí môi trường 40<sup>o</sup> Celsius (cực đại).
- **Cấp B:** Độ tăng nhiệt độ cuộn dây không quá 80<sup>o</sup> Celsius, ở nhiệt độ không khí môi trường 40<sup>o</sup> Celsius (cực đại).
- **Cấp F:** Độ tăng nhiệt độ cuộn dây không quá 115<sup>o</sup> Celsius, ở nhiệt độ không khí môi trường 40<sup>o</sup> Celsius (cực đại).
- **Cấp H:** Độ tăng nhiệt độ cuộn dây không quá 150<sup>o</sup> Celsius, ở nhiệt độ không khí môi trường 40<sup>o</sup> Celsius (cực đại).

Tiếng ồn nghe được là một hiệu ứng chủ yếu bắt nguồn từ hiện tượng *magnetostriction* (từ giảo): sự thay đổi nhẹ về chiều dài mà một vật sắt từ thể hiện khi bị từ hoá. Tiếng “ù” quen thuộc nghe thấy quanh các transformer power lớn là âm thanh của lõi sắt giãn ra và co lại ở 120 Hz (gấp đôi tần số hệ thống, là 60 Hz ở Hoa Kỳ) – một chu kỳ co và giãn lõi cho mỗi đỉnh của dạng sóng từ thông – cộng với tiếng ồn do các lực cơ học giữa cuộn sơ cấp và thứ cấp tạo ra. Một lần nữa, duy trì mức từ thông thấp trong lõi là chìa khoá để giảm thiểu hiệu ứng này, điều đó giải thích tại sao ferroresonant transformer – vốn phải hoạt động trong bão hoà suốt một phần lớn dạng sóng dòng điện – vừa nóng vừa ồn khi hoạt động.

Một hiện tượng sinh tiếng ồn (noise-producing) khác trong transformer power là phản lực vật lý giữa cuộn sơ cấp và thứ cấp khi chịu load nặng. Nếu cuộn thứ cấp hở mạch (open-circuited), sẽ không có dòng điện qua nó, và do đó không có sức từ động (magneto-motive force) (mmf) nào do nó tạo ra. Tuy nhiên, khi cuộn thứ cấp “có load” (dòng điện được cấp cho load), cuộn dây sinh ra một mmf, mmf này bị một mmf “phản ánh” trong cuộn sơ cấp đối kháng để ngăn mức từ thông lõi thay đổi. Các mmf đối kháng này sinh ra giữa cuộn sơ cấp và thứ cấp do dòng điện thứ cấp (load) tạo ra một lực vật lý đẩy nhau giữa các cuộn dây, có xu hướng làm chúng rung. Người thiết kế transformer phải xét tới các lực vật lý này khi chế tạo các cuộn dây, để bảo đảm có đủ giá đỡ cơ khí chịu được các ứng suất. Tuy nhiên, trong điều kiện load nặng (dòng điện lớn), các ứng suất này có thể đủ lớn để gây ra tiếng ồn nghe được phát ra từ transformer.

- **ÔN TẬP:**
- Transformer power bị giới hạn về lượng power mà chúng có thể truyền từ cuộn sơ cấp sang (các) cuộn thứ cấp. Các thiết bị lớn thường được định mức theo VA (volt-amps) hoặc kVA (kilo volt-amps).
- Điện trở trong cuộn dây transformer góp phần gây kém hiệu quả, vì dòng điện sẽ tiêu tán nhiệt, lãng phí năng lượng.
- Một mục tiêu thiết kế cuộn dây là xác định số vòng sơ cấp tối thiểu và cỡ dây sao cho không làm bão hoà và quá nhiệt lõi.
- Các hiệu ứng từ trong lõi sắt của transformer cũng góp phần gây kém hiệu quả. Trong số các hiệu ứng đó có *eddy currents* (dòng điện xoáy) (dòng điện cảm ứng lưu thông trong lõi sắt) và *hysteresis* (từ trễ) (power bị tổn hao do phải vượt qua xu hướng từ hoá theo một chiều cụ thể của sắt).
- Tần số tăng dẫn tới tổn hao power tăng trong transformer power. Sự có mặt của hài trong hệ thống power là một nguồn tần số cao hơn bình thường đáng kể, có thể gây quá nhiệt trong các transformer lớn.
- Cả transformer lẫn inductor đều ẩn chứa một lượng điện dung không thể tránh khỏi do cách điện dây (chất điện môi) ngăn cách các vòng dây với lõi sắt và với nhau. Điện dung này có thể đủ lớn để mang lại cho transformer một *resonant frequency* (tần số cộng hưởng) tự nhiên, điều có thể gây vấn đề trong các ứng dụng tín hiệu.
- *Leakage inductance* (điện cảm rò) là do từ thông không được ghép 100% giữa các cuộn dây trong transformer. Bất kỳ từ thông nào không tham gia vào việc *truyền* năng lượng từ cuộn này sang cuộn khác sẽ tích trữ và giải phóng năng lượng, đó là cách (tự) cảm hoạt động. Điện cảm rò có xu hướng làm xấu đi độ ổn định điện áp của transformer (điện áp thứ cấp “sụt” nhiều hơn với một lượng dòng điện load cho trước).
- *Saturation* (bão hoà) từ của lõi transformer có thể do điện áp sơ cấp quá mức, vận hành ở tần số quá thấp, và/hoặc do sự có mặt của dòng điện DC trong bất kỳ cuộn dây nào. Có thể giảm thiểu hoặc tránh bão hoà bằng thiết kế thận trọng, tạo ra một biên an toàn đủ giữa các giá trị mật độ từ thông đỉnh và giới hạn bão hoà của lõi.
- Transformer thường chịu *inrush currents* (dòng điện khởi động) đáng kể khi mới được nối vào một nguồn điện áp AC. Dòng điện khởi động nghiêm trọng nhất khi kết nối với nguồn AC được thực hiện vào lúc điện áp nguồn tức thời bằng không.
- Tiếng ồn là một hiện tượng phổ biến ở transformer – đặc biệt là transformer power – và chủ yếu do *magnetostriction* (từ giảo) của lõi gây ra. Các lực vật lý gây rung cuộn dây cũng có thể sinh tiếng ồn trong điều kiện cuộn thứ cấp chịu load nặng (dòng điện lớn).

## 9.9 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Bart Anderson** (tháng 1 năm 2004): Sửa các lỗi khái niệm liên quan tới hoạt động và an toàn của Tesla coil.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).

## Tài liệu tham khảo

[1] Mitsuyoshi Yamamoto, Mitsugi Yamaguchi, “Electric Power In Japan, Rapid Electrification a Century Ago”, EDN, (4/11/2002). `http://www.ieee.org/organizations/pes/public/2005/mar/peshistory.html`

[2] “Reference Data for Radio Engineers, pp 274 ITT, 1956.
