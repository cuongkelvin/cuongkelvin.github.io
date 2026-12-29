# Chương 6: TRANSISTOR HIỆU ỨNG TRƯỜNG CỔNG CÁCH ĐIỆN (INSULATED-GATE FIELD-EFFECT TRANSISTORS)

**\*\*\* CHƯA HOÀN THÀNH (INCOMPLETE) \*\*\***

## 6.1 Giới thiệu

Như đã nói ở chương trước, có nhiều hơn một loại transistor hiệu ứng trường (field-effect). Transistor hiệu ứng trường tiếp giáp (junction field-effect transistor), hay JFET, dùng điện áp đặt lên một tiếp giáp PN phân cực ngược (reverse-biased) để điều khiển độ rộng vùng nghèo của tiếp giáp đó, từ đó điều khiển độ dẫn điện của một kênh semiconductor mà dòng điện được điều khiển chạy qua. Một loại linh kiện hiệu ứng trường (field-effect) khác – transistor hiệu ứng trường cổng cách điện (insulated gate field-effect transistor), hay IGFET – khai thác một nguyên lý tương tự, là vùng nghèo điều khiển độ dẫn điện qua một kênh semiconductor, nhưng khác JFET chủ yếu ở chỗ không có kết nối *trực tiếp* giữa chân gate và bản thân vật liệu semiconductor. Thay vào đó, chân gate được cách điện với thân transistor bằng một lớp chắn mỏng, do đó có thuật ngữ *cổng cách điện* (insulated gate). Lớp chắn cách điện này đóng vai trò như lớp điện môi của một tụ điện, và cho phép điện áp gate-source (gate-to-source) tác động lên vùng nghèo bằng tĩnh điện thay vì bằng kết nối trực tiếp.

Ngoài việc chọn thiết kế kênh N (N-channel) hay kênh P (P-channel), IGFET có hai loại chính: *tăng cường* (enhancement) và *nghèo* (depletion). Loại nghèo gần với JFET hơn, nên ta sẽ bắt đầu nghiên cứu IGFET với loại này.

## 6.2 IGFET loại nghèo (Depletion-type)

Transistor hiệu ứng trường cổng cách điện (insulated gate field-effect transistor) là linh kiện đơn cực giống JFET: tức là dòng điện được điều khiển không phải đi qua một tiếp giáp PN. Có một tiếp giáp PN bên trong transistor, nhưng mục đích duy nhất của nó là tạo ra vùng nghèo không dẫn điện dùng để hạn chế dòng điện qua kênh.

Đây là sơ đồ một IGFET kênh N (N-channel) loại ”nghèo”:

![](images/p309_1.png)

Hãy để ý các chân source và drain nối vào hai đầu của kênh N, và chân gate gắn vào một tấm kim loại được ngăn cách với kênh bằng một lớp chắn cách điện mỏng. Lớp chắn đó đôi khi được làm từ silicon dioxide (hợp chất hoá học chính có trong cát), một chất cách điện rất tốt. Do cấu trúc **M**etal (Kim loại, gate) - **O**xide (Oxide, lớp chắn) - **S**emiconductor (Bán dẫn, kênh) này, IGFET đôi khi được gọi là MOSFET. Tuy nhiên, có những kiểu cấu tạo IGFET khác, nên ”IGFET” là tên mô tả tốt hơn cho nhóm transistor tổng quát này.

Cũng hãy để ý IGFET có bốn điểm nối. Trong thực tế, chân *đế* (substrate) được nối trực tiếp với chân *source* để hai chân này chung điện. Thường thì kết nối này được thực hiện bên trong IGFET, loại bỏ điểm nối đế riêng, tạo thành một linh kiện ba cực (three-terminal) với ký hiệu sơ đồ hơi khác:

![](images/p310_1.png)

Khi source và đế được nối chung với nhau, các lớp N và P của IGFET rốt cuộc được nối trực tiếp với nhau qua dây bên ngoài. Kết nối này ngăn bất kỳ điện áp nào bị đặt lên tiếp giáp PN. Kết quả là có một vùng nghèo giữa hai vật liệu, nhưng nó không bao giờ có thể mở rộng hay co lại. Hoạt động của JFET dựa trên sự mở rộng vùng nghèo của tiếp giáp PN, nhưng ở IGFET điều đó không thể xảy ra, nên hoạt động của IGFET phải dựa trên một hiệu ứng khác.

Quả thực là vậy, vì khi đặt một điện áp điều khiển giữa gate và source, độ dẫn điện của kênh thay đổi do vùng nghèo *dịch chuyển* lại gần hoặc ra xa gate. Nói cách khác, độ rộng hiệu dụng của kênh thay đổi giống như với JFET, nhưng sự thay đổi độ rộng kênh này là do *sự dịch chuyển* của vùng nghèo chứ không phải *sự mở rộng* của vùng nghèo.

Ở IGFET kênh N (N-channel), một điện áp điều khiển đặt dương (+) vào gate và âm (-) vào source có tác dụng đẩy vùng nghèo của tiếp giáp PN ra xa, mở rộng kênh loại N (N-type) và làm tăng độ dẫn điện:

![](images/p310_2.png)

Đảo cực tính của điện áp điều khiển có tác dụng ngược lại, hút vùng nghèo lại gần và làm hẹp kênh, do đó làm giảm độ dẫn điện của kênh:

![](images/p311_1.png)

Cổng cách điện cho phép dùng điện áp điều khiển có cực tính bất kỳ mà không có nguy cơ phân cực thuận (forward-biasing) một tiếp giáp, như mối lo với JFET. Loại IGFET này, dù được gọi là ”loại nghèo” (depletion-type), thực ra có khả năng làm kênh của nó *hoặc* nghèo đi (kênh hẹp lại) *hoặc* được tăng cường (kênh mở rộng). Cực tính điện áp vào quyết định kênh sẽ bị tác động theo hướng nào.

Hiểu cực tính nào có tác dụng nào không khó như có vẻ. Mấu chốt là xét loại pha tạp semiconductor dùng trong kênh (kênh N (N-channel) hay kênh P (P-channel)?), rồi liên hệ loại pha tạp đó với phía của nguồn điện áp vào được nối với kênh qua chân source. Nếu IGFET là kênh N (N-channel) và điện áp vào được nối sao cho phía dương (+) ở gate còn phía âm (-) ở source, kênh sẽ được tăng cường khi các electron thừa tích tụ ở phía kênh của lớp chắn điện môi. Hãy nghĩ: ”âm (-) tương ứng với loại *N* (*N*-type), nên tăng cường kênh bằng đúng loại hạt tải (electron) và làm nó dẫn điện tốt hơn.” Ngược lại, nếu điện áp vào được nối với IGFET kênh N (N-channel) theo chiều kia, sao cho âm (-) nối với gate còn dương (+) nối với source, các electron tự do sẽ bị ”lấy đi” khỏi kênh khi tụ gate-kênh (gate-channel) nạp điện, nhờ đó làm kênh nghèo hạt tải đa số và làm nó dẫn điện kém hơn.

Với IGFET kênh P (P-channel), cực tính điện áp vào và tác dụng lên kênh tuân theo cùng quy tắc. Nghĩa là, nó cần cực tính ngược hẳn so với IGFET kênh N (N-channel) để làm nghèo hoặc tăng cường kênh:

![](images/p312_1.png)

Minh hoạ các cực tính phân cực đúng bằng các ký hiệu IGFET tiêu chuẩn:

![](images/p313_1.png)

Khi điện áp đặt giữa gate và source bằng không, IGFET sẽ dẫn dòng điện giữa source và drain, nhưng không nhiều bằng khi nó được tăng cường bởi điện áp gate đúng. Điều này đặt IGFET loại nghèo (depletion-type), hay đơn giản là loại *D* (*D-type*), vào một nhóm riêng trong thế giới transistor. Transistor lưỡng cực tiếp giáp là linh kiện *thường tắt* (normally-off): không có dòng điện base, chúng chặn mọi dòng điện đi qua collector. Transistor hiệu ứng trường tiếp giáp (Junction field-effect transistors) là linh kiện *thường bật* (normally-on): khi điện áp gate-source (gate-to-source) đặt vào bằng không, chúng cho dòng điện drain tối đa (thực ra, bạn có thể dỗ JFET cho dòng điện drain lớn hơn bằng cách đặt một điện áp phân cực thuận (forward-bias) rất nhỏ giữa gate và source, nhưng không bao giờ nên làm điều này trong thực tế vì có nguy cơ làm hỏng tiếp giáp PN mỏng manh của nó). Tuy nhiên, IGFET loại D (D-type) là linh kiện *thường bật một nửa* (normally half-on): khi không có điện áp gate-source (gate-to-source), mức dẫn điện của chúng nằm đâu đó giữa ngắt và bão hoà hoàn toàn. Ngoài ra, chúng chịu được điện áp gate-source đặt vào có cực tính bất kỳ, tiếp giáp PN miễn nhiễm với hư hại nhờ lớp chắn cách điện và đặc biệt là nhờ kết nối trực tiếp giữa source và đế ngăn mọi chênh lệch điện áp trên tiếp giáp.

Trớ trêu thay, hành vi dẫn điện của IGFET loại D (D-type) giống một cách đáng kinh ngạc với một đèn điện tử loại triode/tetrode/pentode. Các linh kiện này là những bộ ổn dòng điều khiển bằng điện áp (voltage-controlled) cũng cho dòng điện qua chúng khi điện áp điều khiển đặt vào bằng không. Một điện áp điều khiển có một cực tính (lưới âm và cathode dương) sẽ làm giảm độ dẫn điện qua đèn, còn một điện áp có cực tính kia (lưới dương và cathode âm) sẽ làm tăng độ dẫn điện. Tôi thấy thú vị khi một trong những thiết kế transistor ra đời muộn lại thể hiện cùng các tính chất cơ bản của linh kiện tích cực (điện tử) đầu tiên.

Vài phân tích SPICE sẽ minh hoạ hành vi ổn dòng (current-regulating) của IGFET loại D (D-type). Trước tiên, một phép thử với điện áp vào bằng không (gate nối tắt với source) và nguồn cấp được quét từ 0 tới 50 volt. Đồ thị cho thấy dòng điện drain:

![](images/p314_1.png)

```
n-channel igfet characteristic curve
m1 1 0 0 0 mod1
vammeter 2 1 dc 0
v1 2 0
.model mod1 nmos vto=-1
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p314_2.png)

Như mong đợi với bất kỳ transistor nào, dòng điện được điều khiển giữ ổn định ở một giá trị được điều tiết trong một dải điện áp nguồn cấp rộng. Trong trường hợp này, điểm ổn định đó là 10 µA (1.000E-05). Giờ hãy xem điều gì xảy ra khi ta đặt một điện áp âm vào gate (so với source) và quét nguồn cấp trong cùng dải 0 tới 50 volt:

![](images/p315_1.png)

```
n-channel igfet characteristic curve
m1 1 3 0 0 mod1
vin 0 3 dc 0.5
vammeter 2 1 dc 0
v1 2 0
.model mod1 nmos vto=-1
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p315_2.png)

Không có gì ngạc nhiên, dòng điện drain giờ được ổn định ở giá trị thấp hơn 2.5 µA (giảm từ 10 µA khi điện áp vào bằng không). Giờ hãy đặt một điện áp vào có cực tính kia, để *tăng cường* IGFET:

![](images/p316_1.png)

```
n-channel igfet characteristic curve
m1 1 3 0 0 mod1
vin 3 0 dc 0.5
vammeter 2 1 dc 0
v1 2 0
.model mod1 nmos vto=-1
.dc v1 0 50 2
.plot dc i(vammeter)
.end
```

![](images/p316_2.png)

Khi transistor được tăng cường bởi điện áp điều khiển nhỏ, dòng điện drain giờ ở giá trị tăng lên 22.5 µA (2.250E-05). Từ ba bộ số liệu điện áp và dòng điện này hẳn đã rõ rằng quan hệ giữa dòng điện drain và điện áp gate-source là phi tuyến, giống như với JFET. Với 1/2 volt điện áp làm nghèo, dòng điện drain là 2.5 µA; với đầu vào 0 volt, dòng điện drain tăng lên 10 µA; và với 1/2 volt điện áp tăng cường, dòng điện là 22.5 µA. Để hiểu rõ hơn tính phi tuyến này, ta có thể dùng SPICE vẽ dòng điện drain theo một dải giá trị điện áp vào, quét từ một giá trị âm (làm nghèo) tới một giá trị dương (tăng cường), giữ điện áp nguồn cấp V<sub>1</sub> ở một giá trị không đổi:

```
n-channel igfet
m1 1 3 0 0 mod1
vin 3 0
vammeter 2 1 dc 0
v1 2 0 dc 24
.model mod1 nmos vto=-1
.dc vin -1 1 0.1
.plot dc i(vammeter)
.end
```

![](images/p317_1.png)

Giống như với JFET, tính phi tuyến vốn có này của IGFET có khả năng gây méo trong mạch khuếch đại, vì tín hiệu vào sẽ không được tái tạo chính xác 100 phần trăm ở đầu ra. Cũng hãy để ý rằng điện áp gate-source khoảng 1 volt theo chiều làm nghèo có thể thắt kênh khiến hầu như không có dòng điện drain. IGFET loại D (D-type), giống JFET, có một định mức điện áp thắt kênh (pinch-off) nhất định. Định mức này thay đổi theo thiết kế riêng của transistor, và có thể không giống như trong mô phỏng ở đây.

Vẽ họ đường đặc tính cho IGFET, ta thấy một dạng không khác mấy so với JFET:

![](images/p318_1.png)

- **ÔN TẬP:**
- 
- 
- 

## 6.3 IGFET loại tăng cường (Enhancement-type) – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.4 Hoạt động ở chế độ tích cực (Active-mode) – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.5 Mạch khuếch đại source chung (common-source) – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.6 Mạch khuếch đại drain chung (common-drain) – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.7 Mạch khuếch đại gate chung (common-gate) – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.8 Các kỹ thuật phân cực – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.9 Định mức và vỏ đóng gói transistor – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.10 Các điểm kỳ quặc của IGFET – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.11 MESFET – CHƯA VIẾT (PENDING)

- **ÔN TẬP:**
- 
- 
- 

## 6.12 IGBT

Nhờ có cổng cách điện, IGFET mọi loại đều có độ lợi dòng điện cực cao: không thể có dòng điện gate kéo dài nếu không có *mạch* gate liên tục để electron chạy liên tục. Vì vậy, dòng điện duy nhất ta thấy qua cực gate của IGFET là bất kỳ dòng quá độ (xung ngắn) nào cần để nạp điện dung gate-kênh (gate-channel) và dịch chuyển vùng nghèo khi transistor chuyển từ trạng thái ”bật” sang trạng thái ”tắt”, hoặc ngược lại.

Thoạt đầu, độ lợi dòng điện cao này có vẻ đặt công nghệ IGFET vào thế có lợi rõ rệt so với transistor lưỡng cực trong việc điều khiển dòng điện rất lớn. Nếu dùng transistor lưỡng cực tiếp giáp để điều khiển một dòng điện collector lớn, phải có một dòng điện base đáng kể được mạch điều khiển nào đó cấp hoặc hút, theo tỷ số β. Lấy ví dụ, để một BJT power có β bằng 20 dẫn dòng điện collector 100 ampere, phải có ít nhất 5 ampere dòng điện base, bản thân đó đã là một lượng dòng điện đáng kể đối với mạch điều khiển rời hoặc tích hợp cỡ nhỏ:

![](images/p320_1.png)

Xét từ góc độ mạch điều khiển, sẽ tốt nếu có transistor power với độ lợi dòng điện cao, để cần ít dòng điện hơn nhiều cho việc điều khiển dòng điện tải. Dĩ nhiên, ta có thể dùng transistor cặp Darlington để tăng độ lợi dòng điện, nhưng cách bố trí này vẫn cần dòng điện điều khiển *nhiều hơn hẳn* so với một IGFET power tương đương:

![](images/p321_1.png)

Tuy nhiên, đáng tiếc là IGFET có những vấn đề riêng khi điều khiển dòng điện cao: chúng thường có sụt áp drain-source (drain-to-source) khi bão hoà lớn hơn sụt áp collector-emitter (collector-to-emitter) của một BJT bão hoà. Sụt áp lớn hơn này đồng nghĩa với tiêu tán power cao hơn cho cùng lượng dòng điện tải, hạn chế tính hữu dụng của IGFET làm linh kiện công suất cao (high-power). Dù một số thiết kế chuyên dụng như cái gọi là (so-called) transistor VMOS đã được thiết kế để giảm thiểu nhược điểm cố hữu này, transistor lưỡng cực tiếp giáp vẫn vượt trội về khả năng chuyển mạch dòng điện cao.

Một giải pháp thú vị cho tình thế khó xử này tận dụng các đặc điểm tốt nhất của IGFET với các đặc điểm tốt nhất của BJT, trong một linh kiện gọi là *Transistor lưỡng cực cổng cách điện* (Insulated-Gate Bipolar Transistor), hay *IGBT*. Còn được gọi là *MOSFET chế độ lưỡng cực* (Bipolar-mode MOSFET), *Transistor hiệu ứng trường điều biến độ dẫn* (Conductivity-Modulated Field-Effect Transistor) (*COMFET*), hay đơn giản là *Transistor cổng cách điện* (Insulated-Gate Transistor) (*IGT*), nó tương đương với một cặp Darlington gồm IGFET và BJT:

![](images/p322_1.png)

Về bản chất, IGFET điều khiển dòng điện base của một BJT, BJT này chịu dòng điện tải chính giữa collector và emitter. Bằng cách này, có độ lợi dòng điện cực cao (vì cổng cách điện của IGFET hầu như không kéo dòng điện nào từ mạch điều khiển), nhưng sụt áp collector-emitter (collector-to-emitter) khi dẫn hoàn toàn lại thấp như của một BJT thông thường.

Một nhược điểm của IGBT so với BJT tiêu chuẩn là thời gian tắt (turn-off) chậm hơn. Để chuyển mạch *nhanh* và có khả năng chịu dòng điện cao (current-handling), khó có gì vượt được transistor lưỡng cực tiếp giáp. Có thể đạt thời gian tắt (turn-off) nhanh hơn cho IGBT bằng một số thay đổi trong thiết kế, nhưng chỉ với cái giá là sụt áp bão hoà giữa collector và emitter cao hơn. Tuy nhiên, IGBT là một lựa chọn thay thế tốt cho IGFET và BJT trong các ứng dụng điều khiển công suất cao (high-power).

- **ÔN TẬP:**
- 
- 
-
