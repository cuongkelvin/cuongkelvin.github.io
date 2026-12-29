# Chương 4: MẠCH AC (AC CIRCUITS)

## 4.1 Giới thiệu

”AC” là viết tắt của **A**lternating **C**urrent (dòng điện xoay chiều), có thể chỉ điện áp đổi cực tính luân phiên hoặc dòng điện đổi chiều luân phiên. Các thí nghiệm này được thiết kế để giới thiệu cho bạn một số khái niệm quan trọng riêng của AC.

Một nguồn điện áp AC tiện lợi là điện từ ổ cắm tường (wall-socket) gia dụng, vốn có nguy cơ điện giật đáng kể. Để giảm thiểu nguy cơ này trong khi tận dụng sự tiện lợi của nguồn AC này, một *bộ nguồn* (power supply) nhỏ sẽ là dự án đầu tiên, gồm một *transformer* hạ điện áp nguy hiểm (110 đến 120 volt AC, RMS) xuống 12 volt hoặc thấp hơn. Cái tên ”power supply” (bộ cấp nguồn) có phần gây hiểu lầm. Thiết bị này thực ra không hoạt động như một nguồn hay *bộ cấp* công suất, mà như một bộ *chuyển đổi* công suất, để giảm điện áp nguy hiểm của điện ổ cắm tường (wall-socket) xuống một mức an toàn hơn nhiều.

## 4.2 Transformer – bộ nguồn

**LINH KIỆN VÀ VẬT LIỆU**

- Transformer nguồn, hạ áp (step-down) 120VAC xuống 12VAC, có cuộn thứ cấp có điểm giữa (center-tapped) (Radio Shack catalog # 273-1365, 273-1352, hoặc 273-1511).
- Terminal strip có ít nhất ba cọc.
- Phích cắm và dây điện cắm ổ tường (wall-socket) gia dụng.
- Công tắc trên dây nguồn.
- Hộp (tùy chọn).
- Cầu chì và đế cầu chì (tùy chọn).

Có thể lấy transformer nguồn từ những chiếc radio cũ, thường mua được ở cửa hàng đồ cũ với giá vài đô la (hoặc ít hơn!). Chiếc radio cũng sẽ cung cấp dây nguồn và phích cắm cần cho dự án này. Công tắc dây nguồn có thể mua ở cửa hàng kim khí. Tuy nhiên, nếu bạn muốn hoàn toàn chắc chắn mình đang mua loại transformer nào, bạn nên mua ở một cửa hàng linh kiện điện tử.

Nếu bạn quyết định trang bị cầu chì cho bộ nguồn, hãy nhớ mua loại cầu chì *tác động chậm* (slow-acting), hay *đứt chậm* (slow-blow). Transformer có thể tiêu thụ dòng điện ”xung” lớn khi mới được nối vào nguồn AC, và những dòng điện quá độ này sẽ làm đứt cầu chì tác động nhanh (fast-acting). Hãy xác định dòng điện định mức thích hợp của cầu chì bằng cách chia chỉ số ”VA” của transformer cho 120 volt: nói cách khác, tính dòng điện tối đa cho phép của cuộn sơ cấp và chọn cỡ cầu chì theo đó.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 1: ”Lý thuyết AC cơ bản (Basic AC Theory)”<br>*Lessons In Electric Circuits*, Tập 2, chương 9: ”Transformer (Transformers)”

**MỤC TIÊU HỌC TẬP**

- Hành vi hạ áp (step-down) của transformer.
- Mục đích của các cuộn dây có điểm trích.
- Kỹ thuật đấu dây an toàn cho dây nguồn.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p156_1.png)

**HÌNH MINH HỌA**

![](images/p156_2.png)

**HƯỚNG DẪN**

**Cảnh báo!** *Dự án này có dùng điện áp nguy hiểm.* Bạn phải bảo đảm mọi conductor điện áp cao (high-voltage) (điện gia dụng 120 volt) được cách điện an toàn để không thể vô tình chạm vào. Không được thấy dây trần nào ở bất kỳ đâu phía ”sơ cấp” của mạch transformer. Hãy nhớ *hàn* mọi mối nối dây cho chắc chắn, và dùng băng keo điện thực sự (không phải băng keo vải, băng keo trong, băng keo đóng hàng, hay bất kỳ loại nào khác!) để cách điện các mối hàn.

Nếu bạn muốn đặt transformer vào trong một hộp, bạn có thể dùng một hộp ”nối dây” điện, mua ở cửa hàng kim khí hoặc cửa hàng vật tư điện. Nếu vỏ hộp bằng kim loại thay vì nhựa, nên dùng phích ba chấu (three-prong), với chấu ”đất” (chấu dài nhất trên phích) nối trực tiếp vào vỏ kim loại để an toàn tối đa.

Trước khi cắm phích vào ổ cắm tường, hãy *kiểm tra an toàn* bằng ohmmeter. Với công tắc dây nguồn ở vị trí ”on”, hãy đo điện trở giữa một chấu phích bất kỳ và vỏ transformer. Điện trở phải là vô cùng (cực đại). Nếu meter ghi nhận có liên tục (một giá trị điện trở nào đó nhỏ hơn vô cùng), thì bạn đang có một chỗ ”chạm” giữa một trong các conductor nguồn và vỏ, rất nguy hiểm!

Tiếp theo, hãy kiểm tra tính liên tục của chính các cuộn dây transformer. Với công tắc dây nguồn ở vị trí ”on”, giữa hai chấu phích phải có một điện trở nhỏ. Khi công tắc được chuyển sang ”off,” chỉ thị điện trở phải tăng lên vô cùng (hở mạch – không liên tục). Đo điện trở giữa các cặp dây ở phía thứ cấp. Các cuộn thứ cấp này phải có điện trở thấp hơn nhiều so với cuộn sơ cấp. Tại sao lại như vậy?

Cắm dây vào ổ cắm tường và bật công tắc. Bạn sẽ đo được điện áp AC ở phía thứ cấp của transformer, giữa các cặp cọc. Giữa hai trong số các cọc này, bạn sẽ đo được khoảng 12 volt. Giữa một trong hai cọc này và cọc thứ ba, bạn sẽ đo được một nửa giá trị đó. Dây thứ ba này là dây ”điểm giữa” (center-tap) của cuộn thứ cấp.

Nên giữ nguyên dự án này sau khi lắp để dùng cấp điện cho các thí nghiệm khác trong cuốn sách này. Từ đây trở đi, tôi sẽ ký hiệu ”bộ nguồn AC điện áp thấp (low-voltage)” này bằng hình minh họa sau:

![](images/p157_1.png)

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p157_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
transformer with center-tap secondary
v1 1 0 ac 120 sin
rbogus1 1 2 1e-3
l1 2 0 10
l2 5 4 0.025
l3 4 3 0.025
k1 l1 l2 0.999
k2 l2 l3 0.999
k3 l1 l3 0.999
rbogus2 3 0 1e12
rload1 5 4 1k
rload2 4 3 1k
* Sets up AC analysis at 60 Hz:
.ac lin 1 60 60
* Prints primary voltage between nodes 2 and 0:
.print ac v(2,0)
* Prints (top) secondary voltage between nodes 5 and 4:
.print ac v(5,4)
* Prints (bottom) secondary voltage between nodes 4 and 3:
.print ac v(4,3)
* Prints (total) secondary voltage between nodes 5 and 3:
.print ac v(5,3)
.end
```

## 4.3 Tự làm transformer

**LINH KIỆN VÀ VẬT LIỆU**

- Thép thanh dẹt, 4 thanh
- Bu lông, đai ốc, vòng đệm các loại
- Dây ”điện từ” (magnet wire) cỡ 28
- Bộ nguồn AC điện áp thấp (Low-voltage)

”Dây điện từ” (Magnet wire) là dây cỡ nhỏ (small-gauge) được cách điện bằng một lớp men mỏng. Nó được dùng để làm nam châm điện, vì có thể quấn nhiều ”vòng” dây trong một cuộn dây có đường kính tương đối nhỏ (small-diameter). Dây cỡ nào cũng dùng được, nhưng nên dùng cỡ 28 để làm được cuộn dây có càng nhiều vòng càng tốt trong một đường kính nhỏ.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 9: ”Transformer (Transformers)”

**MỤC TIÊU HỌC TẬP**

- Các hiệu ứng của điện từ.
- Các hiệu ứng của cảm ứng điện từ.
- Ảnh hưởng của sự ghép từ đến độ ổn định điện áp.
- Ảnh hưởng của số vòng dây đến tỷ số ”tăng/hạ” (step).

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p159_1.png)

**HÌNH MINH HỌA**

![](images/p160_1.png)

**HƯỚNG DẪN**

Quấn hai thanh thép dài bằng nhau (equal-length) bằng một lớp mỏng băng keo cách điện (electrically-insulating). Quấn vài trăm vòng dây điện từ quanh hai thanh này. Bạn có thể quấn các cuộn dây này với số vòng bằng nhau hoặc không bằng nhau, tùy vào việc bạn có muốn transformer có khả năng ”tăng” hay ”hạ” điện áp hay không. Tôi khuyên nên bắt đầu với số vòng bằng nhau, rồi sau đó thử nghiệm với các cuộn có số vòng không bằng nhau.

Nối các thanh đó với nhau thành một hình chữ nhật bằng hai thanh thép khác, ngắn hơn. Dùng bu lông để siết chặt các thanh với nhau (nên khoan lỗ bu lông xuyên qua các thanh *trước* khi quấn dây quanh chúng).

Hãy kiểm tra xem cuộn dây có bị chạm không (đọc ohmmeter giữa các đầu dây và thanh thép) sau khi đã quấn xong các cuộn dây. Giữa cuộn dây và thanh thép phải không có tính liên tục (điện trở vô cùng). Kiểm tra tính liên tục giữa hai đầu cuộn dây để bảo đảm dây không bị đứt ở đâu đó trong cuộn. Nếu một trong hai phép đo điện trở cho thấy có vấn đề, cuộn dây phải được quấn lại (re-made).

Cấp điện cho transformer của bạn bằng đầu ra điện áp thấp (low-voltage) của ”bộ nguồn” được mô tả ở đầu chương này. **Không được** cấp điện cho transformer trực tiếp từ điện áp ổ cắm tường (wall-socket) (120 volt), vì các cuộn dây tự làm (home-made) của bạn thực sự không được định mức cho bất kỳ điện áp đáng kể nào!

Đo điện áp ra (cuộn thứ cấp) của transformer bằng voltmeter AC. Nối một loại tải nào đó (bóng đèn là tốt!) vào cuộn thứ cấp và đo lại (re-measure) điện áp. Ghi nhận mức độ ”sụt” điện áp ở cuộn thứ cấp khi dòng điện tải tăng lên.

Nới lỏng hoặc tháo các bu lông nối khỏi một trong các thanh ngắn, nhờ đó làm tăng *từ trở* (reluctance) (tương tự như *điện trở*) của ”mạch” từ ghép hai cuộn dây với nhau. Ghi nhận ảnh hưởng đến điện áp ra và mức ”sụt” điện áp khi có tải.

Nếu bạn đã làm transformer với các cuộn dây có số vòng không bằng nhau (unequal-turn), hãy thử nó ở chế độ tăng áp (step-up) so với chế độ hạ áp (step-down), cấp điện cho các tải AC khác nhau.

## 4.4 Inductor biến đổi

**LINH KIỆN VÀ VẬT LIỆU**

- Ống giấy, từ một cuộn giấy vệ sinh (toilet-paper)
- Thanh sắt hoặc thép, đủ lớn để gần lấp đầy đường kính ống giấy
- Dây ”điện từ” (magnet wire) cỡ 28
- Bộ nguồn AC điện áp thấp (Low-voltage)
- Bóng đèn sợi đốt, định mức theo điện áp bộ nguồn

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 14: ”Từ học và điện từ học (Magnetism and Electromagnetism)”<br>*Lessons In Electric Circuits*, Tập 1, chương 15: ”Inductor (Inductors)”<br>*Lessons In Electric Circuits*, Tập 2, chương 3: ”Điện kháng và trở kháng – Cảm (Reactance and Impedance – Inductive)”

**MỤC TIÊU HỌC TẬP**

- Ảnh hưởng của độ từ thẩm đến độ tự cảm.
- Cảm kháng có thể điều khiển dòng điện trong mạch AC như thế nào.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p161_1.png)

**HÌNH MINH HỌA**

![](images/p162_1.png)

**HƯỚNG DẪN**

Quấn hàng trăm vòng dây điện từ quanh ống giấy. Nối inductor tự làm (home-made) này nối tiếp với một bộ nguồn AC và bóng đèn để tạo thành một mạch. Khi ống rỗng, bóng đèn sẽ sáng rõ. Khi thanh thép được đưa vào ống, bóng đèn mờ đi do độ tự cảm (L) tăng và do đó cảm kháng (X<sub>L</sub>) tăng.

Hãy thử dùng các thanh bằng vật liệu khác nhau, như đồng và thép không gỉ, nếu có. Không phải mọi kim loại đều có cùng một tác động, do khác biệt về *độ từ thẩm* (permeability).

## 4.5 Bộ dò âm thanh nhạy

**LINH KIỆN VÀ VẬT LIỆU**

- Tai nghe âm thanh chất lượng cao (High-quality) loại ”chụp kín” (closed-cup)
- Jack tai nghe: ổ cắm cái cho phích tai nghe (Radio Shack catalog # 274-312)
- Transformer nguồn hạ áp (step-down) nhỏ (Radio Shack catalog # 273-1365 hoặc tương đương, dùng đầu ra cuộn thứ cấp 6-volt)
- Hai diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Resistor 1 kΩ
- Potentiometer 100 kΩ (Radio Shack catalog # 271-092)
- Hai binding post kiểu jack ”banana”, hoặc phụ kiện đầu nối khác, để nối vào mạch potentiometer (Radio Shack catalog # 274-662 hoặc tương đương)
- Hộp lắp ráp bằng nhựa hoặc kim loại

Về tai nghe, chỉ số ”độ nhạy” tính bằng decibel (dB) càng cao càng tốt, nhưng nghe mới tin: nếu bạn nghiêm túc muốn làm một bộ dò có độ nhạy tối đa với các tín hiệu điện nhỏ, bạn nên thử vài model tai nghe khác nhau ở một cửa hàng âm thanh chất lượng cao (high-quality) và ”nghe” xem loại nào cho ra âm thanh nghe được ở mức âm lượng *thấp nhất* trên radio hoặc máy CD. Cẩn thận, vì bạn có thể tiêu hàng trăm đô la cho một bộ tai nghe để có độ nhạy tốt nhất tuyệt đối! Nhưng hãy yên tâm: tôi đã dùng một bộ tai nghe hiệu ”Realistic” *cũ* của Radio Shack với kết quả hoàn toàn đủ dùng, nên bạn không cần mua loại tốt nhất.

Thông thường, transformer dùng trong loại ứng dụng này (phối hợp trở kháng loa âm thanh) được gọi là ”audio transformer,” với cuộn sơ cấp và thứ cấp được biểu thị bằng giá trị trở kháng (1000 Ω : 8 Ω) thay vì điện áp. Audio transformer cũng dùng được, nhưng tôi thấy các transformer nguồn hạ áp (step-down) nhỏ tỷ số 120/6 volt hoàn toàn đủ dùng cho nhiệm vụ này, rẻ hơn (nhất là khi tháo từ một chiếc radio đồng hồ báo thức cũ mua ở cửa hàng đồ cũ (thrift-store)), và bền hơn nhiều.

Chỉ số dung sai (độ chính xác) của resistor 1 kΩ không quan trọng. Potentiometer 100 kΩ là một tùy chọn được khuyên nên đưa vào dự án này, vì nó cho người dùng quyền điều khiển độ lớn âm thanh với bất kỳ tín hiệu nào. Mặc dù potentiometer đặc tính âm thanh (*audio-taper*) sẽ phù hợp cho ứng dụng này, nó không bắt buộc. Potentiometer đặc tính tuyến tính (*linear-taper*) dùng khá tốt.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”<br>*Lessons In Electric Circuits*, Tập 2, chương 9: ”Transformer (Transformers)”<br>*Lessons In Electric Circuits*, Tập 2, chương 12: ”Mạch đo lường AC (AC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Thực hành hàn
- Dùng transformer để phối hợp trở kháng
- Phát hiện các tín hiệu điện cực nhỏ
- Dùng diode để ”xén” điện áp ở một mức tối đa nào đó

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p164_1.png)

**HÌNH MINH HỌA**

![](images/p164_2.png)

**HƯỚNG DẪN**

Thí nghiệm này giống hệt về cấu tạo với ”Bộ dò điện áp nhạy” được mô tả trong chương thí nghiệm DC. Nếu bạn đã làm bộ dò này, bạn có thể bỏ qua thí nghiệm này.

Tai nghe, nhiều khả năng là loại stereo (loa trái và phải riêng biệt), sẽ có phích ba tiếp điểm (three-contact). Bạn sẽ chỉ nối vào hai trong ba điểm tiếp xúc đó. Nếu bạn chỉ có một bộ tai nghe ”mono” với phích hai tiếp điểm (two-contact), chỉ cần nối vào hai điểm tiếp xúc đó. Bạn có thể nối hai loa stereo nối tiếp hoặc song song. Tôi thấy cách nối tiếp cho kết quả tốt nhất, tức là cho ra nhiều âm thanh nhất từ một tín hiệu nhỏ:

![](images/p165_1.png)

Hàn kỹ mọi mối nối dây. Hệ thống bộ dò này cực kỳ nhạy, và mọi mối nối dây lỏng trong mạch sẽ thêm nhiễu không mong muốn vào âm thanh do tín hiệu điện áp đo được tạo ra. Hai diode nối song song với cuộn sơ cấp của transformer, cùng với resistor 1 kΩ nối tiếp (series-connected), phối hợp với nhau để ”xén” điện áp vào ở mức tối đa khoảng 0.7 volt. Việc này làm một việc và chỉ một việc duy nhất: giới hạn lượng âm thanh mà tai nghe có thể phát ra. Hệ thống vẫn hoạt động khi không có diode và resistor, nhưng âm lượng trong mạch sẽ không bị giới hạn, và âm thanh phát ra khi vô tình nối các dây đo qua một nguồn điện áp đáng kể (như một viên pin) có thể làm điếc tai!

Các binding post cung cấp điểm nối cho một cặp que đo có phích kiểu banana (banana-style), một khi các linh kiện của bộ dò đã được gắn vào trong hộp. Bạn có thể dùng que đo multimeter thông thường, hoặc tự làm que đo có kẹp cá sấu ở đầu để nối chắc chắn vào mạch.

Bộ dò được dùng để cân bằng các mạch đo cầu, các mạch voltmeter kiểu potentiometric (cân bằng điểm không (null-balance)), và để phát hiện các tín hiệu AC (”dòng điện xoay chiều”) biên độ cực thấp (low-amplitude) trong dải tần số âm thanh. Đây là một thiết bị đo có giá trị, nhất là với người thí nghiệm ít tiền (low-budget) không có oscilloscope. Nó cũng có giá trị ở chỗ cho phép bạn dùng một giác quan khác của cơ thể để diễn giải hành vi của mạch.

Khi nối qua bất kỳ nguồn điện áp đáng kể (non-trivial) nào (từ 1 volt trở lên), độ nhạy cực cao của bộ dò cần được suy giảm. Điều này có thể thực hiện bằng cách nối một mạch chia điện áp vào ”phía trước” của mạch:

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p165_2.png)

**HÌNH MINH HỌA**

![](images/p166_1.png)

Chỉnh potentiometer chia điện áp 100 kΩ về khoảng giữa dải (mid-range) khi bắt đầu dò một tín hiệu điện áp chưa biết độ lớn. Nếu âm thanh quá to, vặn nhỏ potentiometer và thử lại. Nếu quá nhỏ, vặn to lên và thử lại. Bộ dò này thậm chí còn cảm nhận được cả tín hiệu DC và tín hiệu tần số vô tuyến (radio-frequency) (lần lượt là các tần số dưới và trên dải âm thanh), tiếng ”click” được nghe thấy mỗi khi các dây đo chạm vào hoặc rời khỏi nguồn đang thử. Với bộ tai nghe rẻ tiền của mình, tôi đã phát hiện được các dòng điện DC nhỏ hơn 1/10 microamp (< 0.1 µA), và các tín hiệu RF có độ lớn thấp tương tự (low-magnitude) lên tới 2 MHz.

Một cách minh họa tốt độ nhạy của bộ dò là chạm cả hai dây đo vào đầu lưỡi của bạn, với núm chỉnh độ nhạy đặt ở mức tối đa. Điện áp sinh ra do tiếp xúc kim loại với chất điện phân (metal-to-electrolyte) (gọi là *điện áp galvanic*) rất nhỏ, nhưng đủ để tạo ra những tiếng ”click” nhỏ mỗi lần các dây đo chạm vào và rời khỏi lớp da ướt trên lưỡi.

Hãy thử rút phích tai nghe khỏi jack (ổ cắm) và cũng chạm nó vào đầu lưỡi như vậy. Bạn vẫn sẽ nghe thấy những tiếng click nhỏ, nhưng biên độ của chúng sẽ nhỏ hơn nhiều. Loa tai nghe là thiết bị ”trở kháng thấp”: chúng cần điện áp thấp và dòng điện ”lớn” để phát ra công suất âm thanh đáng kể. Trở kháng là thước đo sự cản trở đối với mọi dạng dòng điện, kể cả dòng điện xoay chiều (AC). Điện trở, để so sánh, thuần túy là thước đo sự cản trở đối với dòng điện *một chiều* (DC). Cũng như điện trở, trở kháng được đo bằng đơn vị Ohm (Ω), nhưng trong phương trình nó được ký hiệu bằng chữ in hoa ”Z” thay vì chữ in hoa ”R”. Ta dùng thuật ngữ ”trở kháng” để mô tả sự cản trở dòng điện của tai nghe vì tai nghe thường chủ yếu phải chịu tín hiệu AC, chứ không phải DC.

Hầu hết các nguồn tín hiệu nhỏ có trở kháng trong lớn, một số lớn hơn nhiều so với trở kháng danh định 8 Ω của loa tai nghe. Đây là một cách nói kỹ thuật rằng chúng không có khả năng cung cấp lượng dòng điện đáng kể. Như Định lý truyền công suất cực đại dự đoán, loa tai nghe sẽ phát ra công suất âm thanh cực đại khi trở kháng của chúng được ”phối hợp” với trở kháng của nguồn điện áp. Transformer làm việc này. Transformer cũng giúp phát hiện các tín hiệu DC nhỏ bằng cách tạo ra ”kickback” cảm ứng mỗi khi mạch dây đo bị ngắt, nhờ đó ”khuếch đại” tín hiệu bằng cách tích trữ năng lượng điện dưới dạng từ và đột ngột giải phóng nó vào loa tai nghe.

Cũng như với thí nghiệm bộ nguồn AC điện áp thấp (low-voltage), tôi khuyên nên làm bộ dò này ở dạng cố định (gắn mọi linh kiện vào trong một hộp, và làm dây đo đẹp) để có thể dễ dàng dùng về sau. Khi được chế tạo như vậy, nó có thể trông giống thế này:

![](images/p167_1.png)

## 4.6 Cảm nhận từ trường AC

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ dò âm thanh có tai nghe
- Cuộn nam châm điện từ relay hoặc solenoid

Thứ cần có làm cuộn nam châm điện là một cuộn dây có *nhiều* vòng dây, để tạo ra điện áp lớn nhất có thể từ sự cảm ứng với các từ trường tản mát. Cuộn dây lấy từ một relay hay solenoid cũ dùng tốt cho mục đích này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”

**MỤC TIÊU HỌC TẬP**

- Các hiệu ứng của cảm ứng điện từ.
- Các kỹ thuật che chắn điện từ.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p168_1.png)

**HÌNH MINH HỌA**

![](images/p168_2.png)

**HƯỚNG DẪN**

Dùng mạch bộ dò âm thanh đã giải thích trước đây để phát hiện điện áp AC ở các tần số âm thanh, một cuộn dây có thể làm cảm biến từ trường AC. Điện áp do cuộn dây tạo ra sẽ khá nhỏ, vì vậy nên chỉnh núm độ nhạy của bộ dò về ”tối đa.”

Có nhiều nguồn từ trường AC trong một ngôi nhà bình thường. Chẳng hạn, hãy thử cầm cuộn dây gần màn hình tivi hoặc hộp cầu dao (circuit-breaker). Hướng đặt cuộn dây cũng quan trọng không kém gì khoảng cách của nó tới nguồn, như bạn sẽ sớm tự khám phá! Nếu muốn nghe những âm thú vị hơn, hãy thử cầm cuộn dây gần bo mạch chủ của một máy tính đang chạy (cẩn thận đừng làm ”chạm” các kết nối trên bo mạch của máy tính với bất kỳ phần kim loại hở nào trên cuộn cảm biến!), hoặc gần ổ cứng của nó trong lúc đang có thao tác đọc/ghi.

Một nguồn từ trường AC *rất* mạnh là dự án transformer tự làm (home-made) được mô tả trước đây. Hãy thử nghiệm với các mức ”ghép” khác nhau giữa các cuộn dây (các thanh thép siết chặt với nhau, so với siết lỏng, so với tháo rời). Một nguồn khác là mạch inductor biến đổi và bóng đèn được mô tả ở một mục khác của chương này.

Lưu ý rằng không cần tiếp xúc vật lý với nguồn từ trường: từ trường lan qua không gian khá dễ dàng. Bạn cũng có thể muốn thử ”che chắn” cuộn dây khỏi một nguồn mạnh bằng các vật liệu khác nhau. Hãy thử giấy nhôm, giấy, thép tấm, nhựa, hay bất kỳ vật liệu nào khác bạn nghĩ ra. Vật liệu nào hiệu quả nhất? Tại sao? Những góc (hướng) đặt cuộn dây nào giảm thiểu sự ghép từ (cho tín hiệu phát hiện được nhỏ nhất)? Điều này cho ta biết gì về việc bố trí inductor nếu nhiễu giữa các mạch (inter-circuit) do các inductor khác gây ra là điều không tốt?

Liệu các từ trường tản mát như thế này có gây nguy hại gì cho sức khỏe con người hay không là một chủ đề đang tranh cãi sôi nổi. Một điều rõ ràng: trong xã hội hiện đại ngày nay, từ trường mức thấp (low-level) ở mọi tần số rất dễ tìm thấy!

## 4.7 Cảm nhận điện trường AC

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ dò âm thanh có tai nghe

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”

**MỤC TIÊU HỌC TẬP**

- Các hiệu ứng của ghép tĩnh điện (điện dung).
- Các kỹ thuật che chắn tĩnh điện.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p170_1.png)

**HÌNH MINH HỌA**

![](images/p170_2.png)

**HƯỚNG DẪN**

Hãy ”nối đất” một dây của bộ dò vào một vật kim loại tiếp xúc với mặt đất (đất cát). Hầu như bất kỳ ống nước hay vòi nước nào trong nhà cũng đủ dùng. Cầm dây còn lại và đưa nó lại gần một thiết bị điện hoặc đèn. **Đừng cố chạm vào thiết bị hay bất kỳ conductor nào bên trong!** Mọi điện trường AC do thiết bị tạo ra sẽ được nghe thấy trong tai nghe như một âm rè rè.

Hãy thử cầm dây ở các vị trí khác nhau cạnh một nguồn điện trường mạnh, tốt. Thử dùng một mẩu giấy nhôm kẹp vào đầu dây để tối đa hóa điện dung (và do đó khả năng thu nhận điện trường của nó). Thử dùng các loại vật liệu khác nhau để ”che chắn” dây khỏi một nguồn điện trường. (Những) vật liệu nào hiệu quả nhất? Điều này so sánh thế nào với thí nghiệm *từ* trường AC?

Cũng như với từ trường, có tranh cãi về việc liệu các điện trường tản mát như thế này có gây nguy hại gì cho sức khỏe con người hay không.

## 4.8 Máy phát điện xe hơi (alternator)

**LINH KIỆN VÀ VẬT LIỆU**

- Máy phát điện xe hơi (alternator) (cần một cái, nhưng nên có hai)

Có thể mua alternator cũ với giá rẻ ở các bãi phá dỡ ô tô. Nhiều bãi có sẵn alternator đã được tháo khỏi xe, cho bạn tiện. Tôi *không* khuyên trả đủ giá cho một alternator mới, vì các bộ đã qua sử dụng rẻ hơn nhiều và hoạt động tốt không kém cho mục đích của thí nghiệm này.

Tôi rất khuyên dùng alternator hiệu Delco-Remy. Đây là loại dùng trên các xe của General Motors (GMC, Chevrolet, Cadillac, Buick, Oldsmobile). Một model cụ thể đã được Delco-Remy sản xuất từ đầu những năm 1960 với rất ít thay đổi thiết kế. Đây là loại *rất* dễ tìm ở bãi phá dỡ, và rất dễ làm việc.

Nếu bạn có được hai alternator, bạn có thể dùng một cái làm máy phát và cái kia làm motor. Các bước cần để chuẩn bị một alternator làm máy phát ba pha (three-phase) và làm motor ba pha (three-phase) là như nhau.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 14: ”Từ học và điện từ học (Magnetism and Electromagnetism)”<br>*Lessons In Electric Circuits*, Tập 2, chương 10: ”Mạch AC nhiều pha (Polyphase AC Circuits)”

**MỤC TIÊU HỌC TẬP**

- Các hiệu ứng của điện từ
- Các hiệu ứng của cảm ứng điện từ
- Cấu tạo của các máy điện từ thực tế
- Cấu tạo và ứng dụng của cuộn dây ba pha (three-phase)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p172_1.png)

Alternator ô tô là một máy phát ba pha (three-phase) có mạch chỉnh lưu tích hợp sẵn (built-in) gồm sáu diode. Khi puli (hầu hết mọi người gọi nó là ”pulley”) được quay bởi một dây đai nối với trục khuỷu của động cơ ô tô, một nam châm được quay ngang qua một bộ cuộn dây ba pha (three-phase) đứng yên (gọi là *stator*), thường được nối theo cấu hình Y. Nam châm quay thực ra là một nam châm điện, không phải nam châm vĩnh cửu. Alternator được thiết kế như vậy để có thể điều khiển cường độ từ trường, nhờ đó điện áp ra có thể được điều khiển độc lập với tốc độ rotor. Cuộn nam châm rotor này (gọi là *cuộn kích từ* (field coil), hay đơn giản là *field*) được cấp điện từ pin, nên chỉ cần cấp một lượng nhỏ công suất điện vào alternator là nó phát ra được nhiều công suất ra.

Công suất điện được dẫn tới cuộn kích từ đang quay qua một cặp ”vành trượt” (slip rings) bằng đồng gắn đồng tâm trên trục, tiếp xúc với các ”chổi than” carbon đứng yên. Các chổi than được giữ tiếp xúc chắc với vành trượt nhờ áp lực lò xo.

Nhiều alternator hiện đại có trang bị mạch ”regulator” (bộ ổn áp) tích hợp sẵn (built-in) tự động đóng ngắt nguồn pin tới cuộn rotor để ổn định điện áp ra. Mạch này, nếu có trong alternator bạn chọn cho thí nghiệm, là không cần thiết và chỉ cản trở việc nghiên cứu của bạn nếu để nguyên. Cứ thoải mái ”phẫu thuật cắt bỏ” nó, chỉ cần bảo đảm bạn vẫn tiếp cận được các cực chổi than để có thể cấp điện cho cuộn kích từ khi alternator đã được lắp ráp hoàn chỉnh.

**HÌNH MINH HỌA**

![](images/p173_1.png)

**HƯỚNG DẪN**

Trước hết, hãy tra sổ tay sửa chữa ô tô để biết các chi tiết cụ thể về alternator của bạn. Tài liệu trong cuốn sách bạn đang đọc được viết chung nhất có thể để phù hợp với các hiệu alternator khác nhau. Bạn có thể cần thông tin cụ thể hơn, và sổ tay bảo dưỡng là nơi tốt nhất để có được thông tin đó.

Trong thí nghiệm này, bạn sẽ nối dây vào các cuộn dây bên trong alternator và kéo dài chúng ra ngoài vỏ alternator, để dễ nối với thiết bị đo và mạch. Đáng tiếc là các cực nối do nhà sản xuất cung cấp không đáp ứng được nhu cầu của ta ở đây, nên bạn cần tự làm các mối nối.

Tháo rời bộ máy và tìm các cực để nối với hai chổi than carbon. Hàn một cặp dây vào các cực này (cỡ ít nhất 20) và luồn những dây này ra ngoài qua các lỗ thông gió trên vỏ alternator, bảo đảm chúng sẽ không bị vướng vào rotor đang quay khi alternator được lắp lại (re-assembled) và sử dụng.

Tìm các đầu nối dây pha của ba pha (three-phase) đi ra từ các cuộn stator và cũng nối dây vào chúng, luồn những dây này ra ngoài vỏ alternator qua một số lỗ thông gió. Dùng cỡ dây lớn nhất mà vẫn tiện thao tác cho những dây này, vì chúng có thể mang dòng điện đáng kể. Cũng như với các dây kích từ, hãy đi dây sao cho rotor quay tự do khi alternator được lắp lại. Các cực dây pha của cuộn stator rất dễ tìm: cả ba nối vào ba cực trên cụm diode, thường bằng các đầu cos vòng (”ring-lug”) hàn vào đầu dây.

![](images/p174_1.png)

Tôi khuyên bạn hàn đầu cos vòng (ring-lug) vào dây của mình, và gắn chúng bên dưới đai ốc của cực cùng với các đầu dây stator, sao cho mỗi cực của khối diode giữ hai đầu cos vòng.

Lắp lại (Re-assemble) alternator, chú ý giữ các chổi than carbon ở vị trí thụt vào để rotor không làm hỏng chúng khi lắp vào lại (re-insertion). Trên alternator Delco-Remy, có một lỗ nhỏ ở nửa vỏ phía sau, và cả ở phía trước cụm giá chổi than, qua đó có thể luồn một chiếc kẹp giấy hoặc dây cỡ mảnh (thin-gauge) để giữ chổi than lùi lại chống lại áp lực lò xo. Hãy tra sổ tay bảo dưỡng để biết thêm chi tiết về việc lắp alternator.

Khi alternator đã được lắp xong, hãy thử xoay trục và lắng nghe mọi âm thanh cho thấy có chi tiết va chạm hoặc dây bị vướng. Nếu có trục trặc như vậy, hãy tháo ra lần nữa và sửa chỗ sai.

Nếu và khi nó quay tự do như mong đợi, hãy nối hai dây ”kích từ” vào một pin 6-volt. Nối một voltmeter vào hai dây bất kỳ trong ba dây pha của ba pha (three-phase):

![](images/p174_2.png)

Với multimeter đặt ở chức năng ”DC volts”, hãy xoay trục alternator *từ từ*. Số đọc của voltmeter sẽ luân phiên giữa dương và âm khi trục quay: một minh chứng cho việc điện áp xoay chiều (điện áp AC) rất chậm đang được tạo ra. Nếu phép thử này thành công, hãy chuyển multimeter sang chế độ ”AC volts” và thử lại. Hãy thử quay trục chậm và nhanh, so sánh số đọc voltmeter giữa hai điều kiện.

Nối tắt (Short-circuit) hai dây bất kỳ trong ba dây pha của ba pha (three-phase) và thử quay alternator. Điều bạn sẽ thấy là trục alternator trở nên khó quay hơn. Tải điện nặng mà bạn tạo ra qua chỗ ngắn mạch gây ra một tải cơ học nặng lên alternator, vì năng lượng cơ học được chuyển thành năng lượng điện.

Bây giờ, hãy thử nối 12 volt DC vào các dây kích từ. Lặp lại các phép thử voltmeter DC, voltmeter AC và ngắn mạch (short-circuit) đã mô tả ở trên. Bạn nhận thấy (những) khác biệt gì?

Hãy tìm vài tải 6 hoặc 12 volt không nhạy cực tính (polarity-insensitive), như bóng đèn sợi đốt nhỏ, và nối chúng vào các dây pha của ba pha (three-phase). Quấn một sợi dây thừng mảnh hoặc dây chắc quanh rãnh puli (”pulley”) và quay alternator thật nhanh, và các tải sẽ hoạt động.

Nếu bạn có alternator thứ hai, hãy sửa nó như đã sửa cái thứ nhất, nối năm dây của riêng bạn lần lượt vào các chổi than kích từ và các cực dây pha của stator. Sau đó bạn có thể dùng nó làm motor ba pha (three-phase), được cấp điện bởi alternator thứ nhất.

Nối từng dây pha của ba pha (three-phase) của alternator thứ nhất vào dây tương ứng của alternator thứ hai. Nối các dây kích từ của một alternator vào một pin 6 volt. Alternator này sẽ là máy phát. Quấn dây thừng quanh puli để chuẩn bị quay nó. Lấy hai dây kích từ của alternator thứ hai và nối tắt chúng với nhau. Alternator này sẽ là motor:

![](images/p175_1.png)

Quay trục máy phát trong khi quan sát chuyển động quay của trục motor. Hãy thử đảo *hai* đầu nối bất kỳ trong ba đầu nối dây pha của ba pha (three-phase) giữa hai bộ máy và quay máy phát lần nữa. Lần này có gì khác?

Nối các dây kích từ của bộ motor vào một pin 6 volt (bạn có thể nối song song (parallel-connect) cuộn kích từ này với cuộn kích từ của bộ máy phát, qua cùng các cực pin, nếu pin đủ mạnh để cung cấp vài ampe dòng điện mà cả hai cuộn cùng tiêu thụ). Việc này sẽ từ hóa rotor của motor. Hãy thử quay máy phát lần nữa và ghi nhận mọi khác biệt trong hoạt động.

Ở cách bố trí motor đầu tiên, khi các dây kích từ chỉ được nối tắt với nhau, motor hoạt động như một *motor cảm ứng* (induction motor). Ở cách bố trí thứ hai, khi rotor của motor được từ hóa, nó hoạt động như một *motor đồng bộ* (synchronous motor).

Nếu bạn cảm thấy đặc biệt tham vọng và có tay nghề gia công kim loại, bạn có thể tự làm một bệ máy phát công suất lớn (high-power) bằng cách nối alternator đã sửa vào một chiếc xe đạp. Tôi đã làm một cách bố trí trông như thế này:

![](images/p176_1.png)

Bánh sau dẫn động puli máy phát bằng một dây đai chữ V (v-belt) *dài*. Dây đai này cũng đỡ phần sau của xe đạp, duy trì một lực căng không đổi khi người lái đang đạp xe. Máy phát được treo từ một kết cấu đỡ bằng thép (tôi dùng ống vuông 2 inch (2-inch) hàn lại, nhưng có thể làm khung bằng gỗ). Cỗ máy này không chỉ thực tế mà còn đủ tin cậy để dùng làm máy tập thể dục, và rẻ để làm:

![](images/p176_2.png)

Bạn có thể thấy một dãy ba bóng đèn ”RV” 12-volt phía sau bộ xe đạp (ở góc dưới bên trái (lower-left) của bức ảnh), mà tôi dùng làm tải khi đạp xe như một máy tập thể dục. Một bộ ba công tắc được gắn ở phía trước xe đạp, nơi tôi có thể bật tắt tải trong khi đạp.

Bằng cách chỉnh lưu công suất AC ba pha (three-phase) tạo ra, có thể để alternator tự cấp điện áp DC cho cuộn kích từ của chính nó, loại bỏ nhu cầu dùng pin. Tuy nhiên, vẫn cần một nguồn điện áp DC độc lập nào đó để khởi động (start-up), vì cuộn kích từ phải được cấp điện *trước khi* có thể tạo ra bất kỳ công suất AC nào.

## 4.9 Motor cảm ứng

**LINH KIỆN VÀ VẬT LIỆU**

- **Nguồn AC: 120VAC**
- Capacitor, 3.3 µF (hoặc 2.2 µF) 120VAC hoặc 350VDC, loại không phân cực (non-polarized)
- Bóng đèn sợi đốt 15 đến 25 watt hoặc resistor 820Ω 25 watt
- Dây điện từ #32 AWG
- tấm gỗ vuông khoảng 5 in.
- Dây nguồn AC có phích cắm
- ống bìa cứng đường kính 1.75 inch (lõi cuộn giấy vệ sinh)
- đui đèn
- **Nguồn AC: 220VAC**
- Capacitor, 1.5 µF 240VAC hoặc 680VDC, loại không phân cực (non-polarized)
- Bóng đèn sợi đốt 25 đến 40 watt hoặc resistor 820Ω 25 watt
- Dây điện từ #32 AWG
- tấm gỗ vuông khoảng 15 cm.
- Dây nguồn AC có phích cắm
- ống bìa cứng đường kính 4.5 đến 5 cm.
- đui đèn

**THAM KHẢO CHÉO (CROSS-REFERENCES)**

*Lessons In Electric Circuits*, Tập 2, chương 13: ”Motor AC (AC motors)”, ”Motor cảm ứng một pha (Single Phase induction motors)”,”Motor capacitor tách pha thường trực (Permanent split-capacitor motor)”.

**MỤC TIÊU HỌC TẬP**

- Chế tạo một motor cảm ứng AC tách pha (split-phase) dùng capacitor thường trực.
- Minh họa sự đơn giản của motor cảm ứng AC.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p179_1.png)

**HÌNH MINH HỌA**

![](images/p179_2.png)

**HƯỚNG DẪN**

Có hai danh sách linh kiện để chọn tùy theo nơi bạn có điện 120VAC hay 220VAC. Hãy chọn danh sách phù hợp với nơi bạn ở. Bộ hướng dẫn này dành cho phiên bản 120VAC.

Đây là một phiên bản đơn giản hóa của ”motor cảm ứng tách pha (split-phase) dùng capacitor thường trực”. Đơn giản hóa ở đây có nghĩa là các cuộn dây chỉ cần vài trăm vòng dây thay vì vài nghìn vòng. Như vậy dễ quấn hơn. Tuy vậy, model lớn hơn với vài nghìn vòng thì rất ấn tượng. Có hai cuộn stator như trong hình minh họa ở trên. Khoảng 440 vòng dây điện từ tráng men #32 AWG (American wire gauge) được quấn trên một đoạn dài một inch của một khúc ống giấy vệ sinh đường kính 1.75 inch dài hơn một chút. Để khỏi phải đếm số vòng, hãy quấn sít (close-wind) bốn lớp dây điện từ trên một bề rộng một inch của ống. Xem (b) ở trên. Chừa vài inch dây điện từ làm dây ra. Dán băng keo cố định đầu dây bắt đầu gần đầu ống sao cho các vòng dây sẽ phủ lên và giữ chặt băng keo. Đừng cắt bề rộng cuối cùng của ống bìa cứng cho đến khi quấn xong. Quấn sít một lớp. Dán băng keo hoặc keo lớp đầu tiên để tránh bị bung ra trước khi chuyển sang lớp thứ hai. Dù có thể quấn thêm các lớp trực tiếp lên các lớp đã có, hãy cân nhắc dán băng keo hoặc giấy giữa các lớp như trong sơ đồ (b). Sau khi quấn xong bốn lớp, dán keo cố định các vòng dây.

Nếu quấn sít bốn lớp dây điện từ là quá khó, hãy quấn lộn xộn 440 vòng dây điện từ trên đầu ống bìa cứng. Tuy nhiên, cuộn dây kiểu quấn sít (close-wound) dễ gắn lên tấm đế hơn. Giữ các vòng dây trong phạm vi dài một inch.

Cắt cuộn dây đã quấn xong khỏi đầu ống bìa cứng bằng dao lam, để phần lõi nhô ra ngoài cuộn dây một chút. Dùng giấy nhám cạo men khỏi một inch ở hai đầu cặp dây ra. Nối các đầu trần vào dây nối (hook-up) có cách điện cỡ lớn hơn. Hàn mối nối. Cách điện bằng băng keo hoặc ống co nhiệt (heat-shrink). Cố định mối nối vào thân cuộn dây. Sau đó tiếp tục làm cuộn thứ hai giống hệt.

Hãy tham khảo cả sơ đồ nguyên lý lẫn hình minh họa để lắp ráp. Lưu ý rằng các cuộn dây được gắn vuông góc với nhau. Chúng có thể được dán keo lên một tấm đế cách điện như gỗ. Bóng đèn 25 watt được đấu nối tiếp với một cuộn dây. Bóng đèn này giới hạn dòng điện chạy qua cuộn dây. Bóng đèn được dùng thay cho một resistor công suất 820 Ω. Capacitor được đấu nối tiếp với cuộn dây kia. Nó cũng giới hạn dòng điện qua cuộn dây. Ngoài ra, nó tạo ra một độ lệch pha sớm của dòng điện so với điện áp. Sơ đồ nguyên lý và hình minh họa không có công tắc nguồn hay cầu chì. Hãy thêm vào nếu muốn.

Rotor phải được làm bằng vật liệu sắt từ như nắp lon thép hoặc nắp chai. Hình minh họa dưới đây cho thấy cách làm rotor. Chọn một rotor hình tròn nhỏ hơn lõi cuộn dây hoặc lớn hơn một chút. Dùng hình học để xác định và đánh dấu tâm. Tâm cần được dập lõm. Chọn một chiếc đinh đường kính một phần tám inch (vài mm) (a) và giũa hoặc mài đầu nhọn cho tròn như ở (b). Đặt rotor lên một miếng gỗ mềm (c) và đóng đầu đinh đã mài tròn vào tâm (d). Hãy tập trước trên một miếng kim loại phế liệu tương tự. Cẩn thận đừng làm thủng rotor. Rotor hình lòng chảo (f) hoặc một cái nắp (g) cân bằng tốt hơn rotor phẳng (e). Điểm trụ xoay (e) có thể là một chiếc ghim thẳng đóng xuyên qua một bệ gỗ di chuyển được, hoặc xuyên qua tấm đế chính. Đầu bút bi (ball-point) cũng dùng được. Nếu rotor không cân bằng trên trụ xoay, hãy bớt kim loại ở phía nặng.

![](images/p180_1.png)

Kiểm tra lại cách đấu dây. Kiểm tra xem mọi dây trần đã được cách điện chưa. Có thể cấp điện (powered-up) cho mạch khi chưa có rotor. Bóng đèn sẽ sáng. Cả hai cuộn dây sẽ ấm lên trong vòng vài phút. Nóng quá mức nghĩa là nên thay bằng bóng đèn công suất thấp hơn (điện trở cao hơn) và capacitor giá trị thấp hơn nối tiếp với các cuộn dây tương ứng.

Đặt rotor lên trụ xoay và di chuyển nó vào giữa hai cuộn dây. Nó sẽ quay. Càng gần thì nó càng quay nhanh. Cả hai cuộn dây phải ấm, cho thấy có công suất. Hãy thử các rotor có kích thước và kiểu dáng khác nhau. Thử một rotor nhỏ ở phía đối diện của các cuộn dây so với hình minh họa.

Nếu không có dây điện từ #32 AWG, hãy thử 440 vòng dây có đường kính lớn hơn một chút (số AWG nhỏ hơn). Như vậy sẽ cần nhiều hơn 4 lớp để đủ số vòng. Một đèn ngủ (night-light) có thể rẻ hơn đui đèn cỡ lớn (full-size) trong hình. Dù bóng đèn ngủ (night-light) có công suất quá thấp, 3 hoặc 7 watt, bóng 15 watt vẫn vừa đui.

## 4.10 Motor cảm ứng, cỡ lớn

**LINH KIỆN VÀ VẬT LIỆU**

- **Nguồn AC: 120VAC**
- Capacitor, 3.3 µF 120VAC hoặc 350VDC, loại không phân cực (non-polarized)
- Dây điện từ #33 AWG, 2 pound
- tấm gỗ vuông khoảng 6 đến 12 in.
- Dây nguồn AC có phích cắm
- chai nước ngọt nhựa 3 lít đường kính 5.1 inch
- bút bi bỏ đi
- các khối gỗ nhỏ linh tinh

**THAM KHẢO CHÉO (CROSS-REFERENCES)**

*Lessons In Electric Circuits*, Tập 2, chương 13: ”Motor AC (AC motors)”, ”Motor cảm ứng một pha (Single Phase induction motors)”,”Motor capacitor tách pha thường trực (Permanent split-capacitor motor)”.

**MỤC TIÊU HỌC TẬP**

- Chế tạo một motor cảm ứng AC capacitor tách pha thường trực (split-capacitor) cỡ lớn để trưng bày.
- Minh họa sự đơn giản của motor cảm ứng AC.

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p182_1.png)

**HÌNH MINH HỌA**

![](images/p183_1.png)

**HƯỚNG DẪN**

Đây là một phiên bản lớn hơn của ”motor cảm ứng tách pha (split-phase) dùng capacitor thường trực”. Có hai cuộn stator khác nhau. Cuộn L2 rộng 1.0 inch gồm 3200 vòng được vẽ trong hình minh họa ở trên (b), quấn trên một khúc chai nước ngọt nhựa 3 lít (3-liter) đường kính 5.1 inch. L1 gồm khoảng 3800 vòng dây điện từ tráng men #33 AWG (American wire gauge) quấn trên bề rộng 1.25 của một khúc chai nước ngọt, rộng hơn hình ở (b). Đánh dấu một hình trụ rộng 1.25 inch với lề 0.25 inch ở mỗi đầu. Dây sẽ được quấn trên vùng 1.25 inch. Lõi được cắt khỏi chai ở các mép ngoài của lề. Các vết cắt dài 0.25 inch từ lề vào vùng quấn dây được bố trí cách nhau 1 inch quanh chu vi cả hai đầu để có thể bẻ lề lên 90<sup>o</sup> giữ dây trên lõi. Để khỏi phải đếm 3800 vòng, hãy quấn lộn xộn một lớp dây điện từ dày 1/8 inch trên bề rộng một inch của lõi. Nếu không, hãy đếm số vòng. Cạo men khỏi 1 inch (1-inch) ở đầu tự do, và chỉ cạo một đoạn nhỏ ở dây nối với cuộn dây nguồn (spool). KHÔNG được cắt dây nối với cuộn nguồn. Đo điện trở, và ước tính cần quấn thêm bao nhiêu dây để đạt 894 Ω. Phủ men, sơn móng tay, băng keo hoặc chất cách điện khác lên chỗ trần trên dây nối với cuộn nguồn. Tiếp tục quấn, và kiểm tra lại điện trở. Khi đã đạt xấp xỉ 894 Ω, chừa vài inch dây điện từ làm dây ra. Cắt dây khỏi cuộn nguồn. Cố định các vòng dây vào lõi bằng dây buộc hoặc cách khác.

Cuộn L1 gồm 3200 vòng có điện trở khoảng 744 Ω và được quấn trên một lõi rộng 1.0 inch như ở (b) theo cách tương tự cuộn L2 trước đó.

Cạo men khỏi 1 inch (1-inch) ở đầu các dây ra bằng dây điện từ nếu chưa làm. Nối các đầu trần vào dây nối (hook-up) có cách điện cỡ lớn hơn. Hàn mối nối. Cách điện bằng băng keo hoặc ống co nhiệt (heat-shrink). Cố định mối nối vào thân cuộn dây. Sau đó tiếp tục làm cuộn thứ hai. Các cuộn dây có thể được gắn ở một góc của đế gỗ. Hoặc, để linh hoạt hơn khi sử dụng, chúng có thể được gắn lên các tấm đỡ di chuyển được.

Hãy tham khảo cả sơ đồ nguyên lý lẫn hình minh họa để lắp ráp. Lưu ý rằng các cuộn dây được gắn vuông góc với nhau. L2, cuộn nhỏ hơn, được đấu vào hai phía của đường dây 120 Vac. Capacitor được đấu nối tiếp với cuộn rộng hơn L1. Capacitor tạo ra một độ lệch pha sớm của dòng điện so với điện áp. Sơ đồ nguyên lý và hình minh họa không có công tắc nguồn hay cầu chì. Nên thêm những thứ này vào.

Nếu thiết bị này được dùng làm hiện vật trưng bày không có người giám sát cho những người không chuyên kỹ thuật (non-technicians), mọi đầu nối trần hở như capacitor phải được làm an toàn khi chạm tay bằng cách che chắn. Công tắc và cầu chì nêu ở trên là cần thiết. Cuối cùng, lớp men trên các cuộn dây chỉ cung cấp một lớp cách điện. Để an toàn, cần một lớp thứ hai như lớp bọc cách điện, hộp Plexiglas, hoặc cách khác. Hãy thay mọi bộ phận bằng gỗ bằng Plexiglas để an toàn cháy nổ tốt hơn khi trưng bày không có người giám sát.

Rotor phải được làm bằng vật liệu sắt từ như lon rau củ bằng thép, hộp bánh trái cây, v.v. Một lon rau củ quá dài có thể được cắt làm đôi. Hình minh họa cho motor cảm ứng nhỏ trước đó cho thấy chi tiết ổ đỡ lõm và trụ xoay của rotor. Rotor có thể nhỏ hơn lõi cuộn dây như trường hợp một lon rau củ đã cắt ngắn. Nó thậm chí có thể nhỏ như rotor nắp lon dùng với motor nhỏ trước đó. Cũng có thể làm quay một rotor lớn hơn các cuộn dây, như trường hợp hộp bánh trái cây. Xác định và đánh dấu tâm của rotor. Tâm cần được dập lõm. Chọn một chiếc đinh đường kính một phần tám inch (vài mm) (a) và giũa hoặc mài đầu nhọn cho tròn. Dùng nó và một khối gỗ để dập lõm rotor như ở motor nhỏ trước đó. Một lon khá dài cân bằng tốt hơn rotor phẳng do trọng tâm thấp hơn. Đầu bút bi dùng tốt làm trụ xoay cho các rotor lớn hơn. Gắn trụ xoay lên một bệ gỗ di chuyển được.

Kiểm tra lại cách đấu dây. Kiểm tra xem mọi dây trần đã được cách điện chưa. Có thể cấp điện (powered-up) cho mạch khi chưa có rotor. Nóng quá mức ở L2 cho thấy cần thêm vòng dây. Nóng quá mức ở L1 đòi hỏi giảm điện dung của C1. Hoàn toàn không nóng cho thấy cuộn dây liên quan bị hở mạch.

Đặt rotor lên trụ xoay và di chuyển nó vào giữa hai cuộn dây đang có điện. Nó sẽ quay. Càng gần thì nó càng quay nhanh. Cả hai cuộn dây phải ấm, cho thấy có công suất. Hãy thử các rotor có kích thước và kiểu dáng khác nhau. Thử một rotor nhỏ ở phía đối diện của các cuộn dây so với hình minh họa.

Ba model của motor này đã được làm bằng dây điện từ #33 AWG vì có sẵn một cuộn lớn. Dây điện từ AWG #32 có lẽ dễ kiếm hơn. Nó sẽ dùng được. Dù vậy dòng điện sẽ lớn hơn do điện trở thấp hơn của dây #32 đường kính lớn hơn. Nếu không có capacitor 3.3µF, hãy dùng một cái có giá trị gần đó miễn là nó có điện áp định mức đủ. Tác giả đã dùng một capacitor chạy motor AC (motor run capacitor) bỏ đi (hình bồn tắm). Đừng dùng capacitor khởi động motor (motor start capacitor) (hình trụ màu đen). Loại này chỉ dùng được vài giây khi khởi động motor, và có thể nổ nếu dùng lâu hơn thế.

**Hãy thử điều này:** Có thể làm quay đồng thời nhiều hơn một rotor. Chẳng hạn, ngoài rotor chính bên trong góc vuông tạo bởi các cuộn dây, hãy đặt một rotor thứ hai nhỏ hơn (nắp lon hoặc nắp chai) gần cặp cuộn dây ở phía ngoài góc vuông, tại đỉnh góc.

Có thể đảo chiều quay bằng cách đảo một trong các cuộn dây. Nếu các cuộn dây được gắn lên tấm đỡ di chuyển được, hãy xoay một cuộn 180<sup>o</sup>. Một cách khác, đặc biệt hữu ích với cuộn dây cố định, là đấu một trong các cuộn dây vào một công tắc đảo cực DPDT. Chẳng hạn, tháo L2 ra và đấu nó vào các tiếp điểm động (tiếp điểm giữa) của công tắc DPDT. Các tiếp điểm trên nối với 120 Vac. Các tiếp điểm trên cũng nối với các tiếp điểm dưới theo kiểu bắt chéo hình chữ X (X-crossover).

## 4.11 Độ lệch pha

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage)
- Hai capacitor, mỗi cái 0.1 µF, loại không phân cực (non-polarized) (Radio Shack catalog # 272-135)
- Hai resistor 27 kΩ

Tôi khuyên dùng capacitor gốm dạng đĩa, vì chúng không nhạy cực tính (không phân cực (non-polarized)), rẻ và bền. Tránh các capacitor có bất kỳ loại ký hiệu cực tính nào, vì chúng sẽ bị phá hủy khi được cấp điện AC!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 1: ”Lý thuyết AC cơ bản (Basic AC Theory)”<br>*Lessons In Electric Circuits*, Tập 2, chương 4: ”Điện kháng và trở kháng – Dung (Reactance and Impedance – Capacitive)”

**MỤC TIÊU HỌC TẬP**

- Các điện áp AC lệch pha (out-of-phase) không cộng theo kiểu đại số, mà theo số học vector (phasor) như thế nào

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p185_1.png)

**HÌNH MINH HỌA**

![](images/p186_1.png)

**HƯỚNG DẪN**

Hãy lắp mạch và đo điện áp sụt trên từng linh kiện bằng voltmeter AC. Đo tổng điện áp (nguồn) bằng cùng voltmeter đó. Bạn sẽ phát hiện rằng các điện áp sụt *không* cộng lại bằng tổng điện áp. Điều này là do độ lệch pha trong mạch: điện áp sụt trên các capacitor lệch pha (out-of-phase) với điện áp sụt trên các resistor, và vì thế các con số điện áp sụt không cộng lại như người ta có thể nghĩ. Khi tính đến góc pha, chúng *có* cộng lại bằng tổng, nhưng voltmeter không đo được góc pha, chỉ đo được biên độ.

Hãy thử đo điện áp sụt trên cả hai resistor cùng lúc. Điện áp sụt này *sẽ* bằng tổng các điện áp sụt đo riêng trên từng resistor. Điều này cho bạn biết rằng dạng sóng điện áp sụt của cả hai resistor cùng pha (in-phase) với nhau, vì chúng cộng lại một cách đơn giản và trực tiếp.

Đo điện áp sụt trên cả hai capacitor cùng lúc. Điện áp sụt này, giống như điện áp sụt đo trên hai resistor, *sẽ* bằng tổng các điện áp sụt đo riêng trên từng capacitor. Tương tự, điều này cho bạn biết rằng dạng sóng điện áp sụt của cả hai capacitor cùng pha (in-phase) với nhau.

Biết rằng tần số của nguồn là 60 Hz (tần số điện gia dụng ở Hoa Kỳ), hãy tính trở kháng của mọi linh kiện và xác định mọi điện áp sụt bằng Định luật Ohm (E=IZ ; I=E/Z ; Z=E/I). Độ lớn dạng cực của các kết quả phải khớp sát với số đọc voltmeter của bạn.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p187_1.png)

Hai resistor giá trị lớn (large-value) R<sub>bogus1</sub> và R<sub>bogus2</sub> được nối qua các capacitor để tạo một đường DC xuống đất nhằm giúp SPICE hoạt động được. Đây là một cách ”chữa” cho một trong những tính khí thất thường của SPICE, để tránh việc nó coi các capacitor là hở mạch trong phân tích. Hai resistor này hoàn toàn không cần thiết trong mạch thực.

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
phase shift
v1 1 0 ac 12 sin
r1 1 2 27k
r2 2 3 27k
c1 3 4 0.1u
c2 4 0 0.1u
rbogus1 3 4 1e9
rbogus2 4 0 1e9
.ac lin 1 60 60
* Voltage across each component:
.print ac v(1,2) v(2,3) v(3,4) v(4,0)
* Voltage across pairs of similar components
.print ac v(1,3) v(3,0)
.end
```

## 4.12 Triệt tiêu âm thanh

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage)
- Hai loa âm thanh
- Hai resistor 220 Ω

Loa tần số thấp (low-frequency) cỡ lớn (”woofer”) là phù hợp nhất cho thí nghiệm này. Để có kết quả tối ưu, các loa nên giống hệt nhau và được lắp trong thùng loa.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 1: ”Lý thuyết AC cơ bản (Basic AC Theory)”

**MỤC TIÊU HỌC TẬP**

- Độ lệch pha có thể khiến các sóng tăng cường hoặc giao thoa triệt tiêu lẫn nhau như thế nào
- Tầm quan trọng của việc ”đồng pha” loa (speaker ”phasing”) trong hệ thống stereo

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p188_1.png)

**HÌNH MINH HỌA**

![](images/p189_1.png)

**HƯỚNG DẪN**

Nối mỗi loa vào bộ nguồn AC điện áp thấp (low-voltage) qua một resistor 220 Ω. Resistor giới hạn lượng công suất mà bộ nguồn cấp cho mỗi loa. Sẽ nghe thấy một âm trầm (low-pitched) 60 Hertz (60-Hertz) phát ra từ các loa. Nếu âm nghe quá to, hãy dùng resistor giá trị cao hơn (higher-value).

Khi cả hai loa đã được nối và đang phát âm, hãy đặt chúng cách nhau chỉ một hai foot, quay mặt vào nhau. Lắng nghe âm lượng của âm 60 Hertz (60-Hertz). Bây giờ, hãy đảo cách nối (”cực tính”) của chỉ *một* loa và ghi nhận âm lượng lần nữa. Hãy thử chuyển đổi qua lại cực tính của một loa giữa ban đầu và đảo ngược, so sánh mức âm lượng ở mỗi cách. Bạn nhận thấy điều gì?

Bằng cách đảo cách nối dây vào một loa, bạn đảo *pha* của sóng âm từ loa đó so với loa kia. Ở một chế độ, các sóng âm sẽ tăng cường lẫn nhau cho âm lượng lớn. Ở chế độ kia, các sóng âm sẽ giao thoa triệt tiêu, dẫn đến âm lượng giảm. Hiện tượng này là chung cho *mọi* hiện tượng sóng: sóng âm, tín hiệu điện (”sóng” điện áp), sóng nước, và thậm chí cả sóng ánh sáng!

Nhiều loa trong một hệ thống âm thanh stereo phải được ”đồng pha” đúng cách để sóng âm của chúng không triệt tiêu lẫn nhau, làm giảm tổng mức âm thanh mà (những) người nghe nghe được. Vì vậy, ngay cả trong một hệ thống AC nơi thực sự không có thứ gọi là ”cực tính” không đổi, thứ tự nối dây vẫn có thể tạo ra khác biệt đáng kể về hiệu năng của hệ thống.

Nguyên lý giảm âm lượng bằng giao thoa triệt tiêu này có thể được khai thác để triệt tiêu tiếng ồn. Những hệ thống như vậy lấy mẫu dạng sóng của tiếng ồn xung quanh, rồi tạo ra một tín hiệu âm thanh giống hệt lệch pha 180<sup>o</sup> so với tiếng ồn. Khi hai tín hiệu âm thanh gặp nhau, chúng triệt tiêu lẫn nhau, lý tưởng là loại bỏ toàn bộ tiếng ồn. Như người ta có thể đoán, việc này dễ thực hiện hơn nhiều với các nguồn ồn có tần số và biên độ ổn định. Triệt tiêu tiếng ồn ngẫu nhiên, phổ rộng (broad-spectrum) rất khó, vì một loại mạch xử lý tín hiệu (signal-processing) nào đó phải lấy mẫu tiếng ồn và tạo ra đúng lượng âm thanh triệt tiêu vào đúng thời điểm thì mới hiệu quả.

## 4.13 Bàn phím nhạc làm signal generator

**LINH KIỆN VÀ VẬT LIỆU**

- ”Bàn phím” điện tử (nhạc cụ)
- Phích kiểu tai nghe (headphone-type) ”mono” (không phải stereo)
- Transformer phối hợp trở kháng (tỷ số 1k Ω sang 8 Ω; Radio Shack catalog # 273-1380)
- Resistor 10 kΩ

Trong thí nghiệm này, bạn sẽ học cách dùng một bàn phím nhạc điện tử làm nguồn tín hiệu điện áp AC có tần số thay đổi được (variable-frequency). Bạn không cần mua một bàn phím đắt tiền cho việc này – nhưng một bàn phím có ít nhất vài chục lựa chọn ”giọng” (piano, sáo, đàn hạc, v.v.) sẽ tốt. Phích ”mono” sẽ được cắm vào jack tai nghe của bàn phím nhạc, vì vậy hãy mua phích có cỡ đúng với bàn phím.

”Transformer phối hợp trở kháng” là một transformer cỡ nhỏ (small-size) dễ mua ở cửa hàng linh kiện điện tử. Có thể tháo lấy một cái từ một chiếc radio nhỏ hỏng: nó nối giữa loa và bo mạch (bộ khuếch đại), nên dễ nhận ra nhờ vị trí. Cuộn sơ cấp được định mức bằng ohm trở kháng (1000 Ω), và thường có điểm giữa (center-tapped). Cuộn thứ cấp là 8 Ω và không có điểm giữa (center-tapped). Những con số trở kháng này không giống điện trở DC, nên đừng mong đọc được 1000 Ω và 8 Ω bằng ohmmeter – tuy nhiên, cuộn 1000 Ω sẽ đọc được điện trở *lớn hơn* cuộn 8 Ω, vì nó có nhiều vòng hơn.

Nếu không có được transformer như vậy cho thí nghiệm, một transformer nguồn hạ áp (step-down) 120V/6V thông thường cũng dùng khá tốt.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 1: ”Lý thuyết AC cơ bản (Basic AC Theory)”<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”

**MỤC TIÊU HỌC TẬP**

- Khác biệt giữa biên độ và tần số
- Đo điện áp, dòng điện AC bằng meter
- Hoạt động của transformer, tăng áp (step-up)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p191_1.png)

**HÌNH MINH HỌA**

![](images/p192_1.png)

**HƯỚNG DẪN**

Thông thường, một học viên điện tử ở trường sẽ được tiếp cận một thiết bị gọi là *signal generator* (máy phát tín hiệu), hay *function generator* (máy phát hàm), dùng để tạo các dạng sóng điện áp có tần số thay đổi được (variable-frequency) để cấp điện cho các mạch AC. Một bàn phím điện tử rẻ tiền là một lựa chọn rẻ hơn so với signal generator thông thường, và có những tính năng mà hầu hết signal generator không sánh được, như tạo ra sóng *nhiều tần số* (mixed-frequency).

Để ”lấy” điện áp AC do bàn phím tạo ra, bạn sẽ cần cắm một phích vào jack tai nghe (đôi khi chỉ ghi là ”phone” trên bàn phím) có kèm hai dây để nối vào các mạch do bạn tự thiết kế. Khi bạn cắm phích vào jack, loa thường gắn sẵn trong bàn phím sẽ bị ngắt (giả sử bàn phím có loa), và tín hiệu vốn dùng để cấp cho loa đó sẽ có mặt ở các dây của phích. Trong thí nghiệm cụ thể này, tôi khuyên dùng bàn phím để cấp điện cho phía 8 Ω của một transformer ”output” âm thanh nhằm tăng điện áp lên mức cao hơn. Nếu dùng transformer nguồn thay cho transformer output âm thanh, hãy nối bàn phím vào cuộn điện áp thấp (low-voltage) để nó hoạt động như một thiết bị tăng áp (step-up). Bàn phím tạo ra tín hiệu điện áp rất thấp, nên không có nguy cơ điện giật trong thí nghiệm này.

Dùng một bàn phím Yamaha rẻ tiền, tôi thấy rằng chế độ giọng ”panflute” (sáo quena) cho dạng sóng hình sin (sine-wave) chuẩn nhất. Dạng sóng này, hoặc một dạng gần với nó (chẳng hạn sáo), được khuyên dùng để bắt đầu thử nghiệm vì nó tương đối ít hài (nhiều dạng sóng trộn lẫn với nhau, có tần số là bội số nguyên (integer-multiple)). Vì chỉ gồm một tần số, nó là dạng sóng ít phức tạp hơn để multimeter của bạn đo. Hãy bảo đảm bàn phím được đặt ở chế độ mà nốt nhạc sẽ được ngân dài khi giữ phím – nếu không, biên độ (điện áp) của dạng sóng sẽ liên tục thay đổi (cao khi phím vừa được nhấn, rồi giảm nhanh về không).

Dùng voltmeter AC, hãy đọc điện áp trực tiếp từ phích tai nghe. Sau đó, đọc điện áp sau khi được transformer tăng lên, ghi nhận tỷ số tăng áp. Nếu multimeter của bạn có chức năng ”tần số”, hãy dùng nó đo tần số của dạng sóng do bàn phím tạo ra. Thử các nốt khác nhau trên bàn phím và ghi lại tần số của chúng. Bạn có nhận thấy quy luật nào về tần số khi nhấn các nốt khác nhau không, nhất là các phím giống nhau (để ý mẫu đen-trắng (black-and-white) 12 phím (12-key) lặp lại trên bàn phím từ trái sang phải)? Nếu bạn không ngại đánh dấu lên bàn phím, hãy viết tần số tính bằng Hertz bằng mực đen lên các phím trắng, gần mép trên nơi ngón tay ít có khả năng chà mất các con số.

Lý tưởng là biên độ tín hiệu (điện áp) không thay đổi khi thử các tần số khác nhau (các nốt trên bàn phím). Nếu bạn chỉnh âm lượng lên xuống, bạn sẽ phát hiện rằng thay đổi biên độ hầu như không ảnh hưởng gì đến phép đo tần số. Biên độ và tần số là hai khía cạnh hoàn toàn độc lập của một tín hiệu AC.

Hãy thử nối đầu ra bàn phím vào một điện trở tải 10 kΩ (qua phích tai nghe), và đo dòng điện AC bằng multimeter. Nếu multimeter của bạn có chức năng tần số, bạn cũng có thể đo tần số của dòng điện này. Nó phải giống với tần số của điện áp đối với bất kỳ nốt nào (phím đàn).

## 4.14 Oscilloscope trên PC

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính cá nhân tương thích IBM (IBM-compatible) có sound card, chạy Windows 3.1 trở lên
- Phần mềm Winscope, tải miễn phí từ internet
- ”Bàn phím” điện tử (nhạc cụ)
- Phích kiểu tai nghe (headphone-type) ”mono” (không phải stereo) cho bàn phím
- Phích kiểu tai nghe (headphone-type) ”mono” (không phải stereo) cho đầu vào microphone của sound card máy tính
- Potentiometer 10 kΩ

Chương trình Winscope mà tôi dùng do Dr. Constantin Zeldovich viết, cho phép sử dụng miễn phí cho mục đích cá nhân và học thuật. Nó vẽ dạng sóng trên màn hình máy tính theo các tín hiệu điện áp AC do đầu vào microphone của sound card thu nhận. Một chương trình tương tự, gọi là *Oscope*, được làm cho hệ điều hành Linux. Nếu bạn không có được phần mềm nào trong hai phần mềm này, bạn có thể dùng tiện ích ”sound recorder” có sẵn trong hầu hết các phiên bản Microsoft Windows để hiển thị dạng sóng một cách thô sơ.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”<br>*Lessons In Electric Circuits*, Tập 2, chương 12: ”Mạch đo lường AC (AC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Sử dụng máy tính
- Chức năng cơ bản của oscilloscope

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p194_1.png)

**HÌNH MINH HỌA**

![](images/p195_1.png)

**HƯỚNG DẪN**

Oscilloscope là một dụng cụ đo không thể thiếu đối với học viên và người làm nghề điện tử. Không phòng thí nghiệm điện tử nghiêm túc nào nên thiếu một cái (hoặc hai!). Đáng tiếc là oscilloscope thương mại thường đắt, và gần như không thể tự thiết kế và chế tạo một cái nếu không có một oscilloscope khác để troubleshooting (dò lỗi) nó! Tuy nhiên, sound card của máy tính cá nhân có khả năng ”số hóa” các tín hiệu AC điện áp thấp (low-voltage) trong khoảng từ vài trăm Hertz đến vài nghìn Hertz với độ phân giải đáng nể, và có phần mềm miễn phí để hiển thị các tín hiệu này dưới dạng oscilloscope trên màn hình máy tính. Vì hầu hết mọi người hoặc có máy tính cá nhân hoặc có thể có một cái với chi phí thấp hơn một oscilloscope, đây trở thành một lựa chọn khả thi cho người thí nghiệm có ngân sách hạn hẹp.

Một lời cảnh báo: **bạn có thể gây hư hỏng phần cứng đáng kể cho máy tính nếu nối các tín hiệu có điện áp quá lớn vào đầu vào microphone của sound card!** Điện áp AC do bàn phím nhạc tạo ra quá thấp để gây hư hỏng cho máy tính qua sound card, nhưng các nguồn điện áp khác có thể nguy hại cho ”sức khỏe” máy tính của bạn. Hãy tự chịu rủi ro khi dùng ”oscilloscope” này!

Dùng cách bố trí bàn phím và phích như mô tả ở thí nghiệm trước, hãy nối đầu ra bàn phím vào hai chân ngoài của một potentiometer 10 kΩ. Hàn hai dây vào các điểm nối trên phích đầu vào microphone của sound card, để bạn có một bộ ”dây đo” cho ”oscilloscope.” Nối các dây đo này vào potentiometer: giữa chân giữa (con trượt) và một trong hai chân ngoài.

Khởi động chương trình Winscope và nhấp vào biểu tượng ”mũi tên” ở góc trên bên trái (upper-left) (nó trông giống mũi tên ”play” trên các nút điều khiển của máy cassette và máy CD). Nếu bạn nhấn một phím trên bàn phím nhạc, bạn sẽ thấy một dạng sóng nào đó hiển thị trên màn hình. Hãy chọn ”panflute” hoặc một giọng giống sáo (flute-like) khác trên bàn phím nhạc để có hình sin (sine-wave) đẹp nhất. Nếu máy tính hiển thị một dạng sóng trông giống sóng vuông, bạn cần chỉnh potentiometer để có tín hiệu biên độ thấp hơn (lower-amplitude). Hầu như bất kỳ dạng sóng nào cũng sẽ bị ”xén” trông giống sóng vuông nếu nó vượt quá giới hạn biên độ của sound card.

Hãy thử các ”giọng” nhạc cụ khác nhau trên bàn phím nhạc và ghi nhận các dạng sóng khác nhau. Để ý một số dạng sóng phức tạp đến mức nào so với giọng panflute. Hãy thử nghiệm với các nút điều khiển khác nhau trong cửa sổ Winscope, ghi nhận chúng làm thay đổi hình dạng của dạng sóng ra sao.

Là một dụng cụ đo, ”oscilloscope” này khá kém. Nó gần như không có khả năng đo điện áp chính xác, dù độ chính xác về tần số tốt đến bất ngờ. Nó *rất* hạn chế về dải điện áp và tần số mà nó có thể hiển thị, khiến nó chỉ dùng được để phân tích các âm thanh tần số thấp và trung (mid-range). Tôi rất ít khi thành công trong việc khiến ”oscilloscope” hiển thị sóng vuông đẹp, có lẽ là do đáp ứng tần số hạn chế của nó. Ngoài ra, capacitor ghép nằm trong mạch đầu vào microphone của sound card ngăn không cho nó đo điện áp DC: giống như thể tính năng ”AC coupling” của một oscilloscope thông thường bị kẹt ở chế độ ”on.”

Bất chấp những thiếu sót này, nó hữu ích như một công cụ minh họa, và cho những khám phá ban đầu về phân tích dạng sóng của người mới học điện tử. Với những ai quan tâm, có một số thiết bị chuyển đổi oscilloscope chất lượng chuyên nghiệp (professional-quality) được sản xuất cho máy tính cá nhân, có hiệu năng vượt xa sound card, và chúng thường được bán với giá thấp hơn một oscilloscope độc lập (stand-alone) hoàn chỉnh (khoảng $400, năm 2002). Radio Shack có bán một cái do Velleman sản xuất, catalog # 910-3914. Dùng máy tính làm phương tiện hiển thị mang lại nhiều ưu điểm, trong đó không thể không kể đến khả năng dễ dàng lưu hình ảnh dạng sóng thành file digital.

## 4.15 Phân tích dạng sóng

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính cá nhân tương thích IBM (IBM-compatible) có sound card, chạy Windows 3.1 trở lên
- Phần mềm Winscope, tải miễn phí từ internet
- ”Bàn phím” điện tử (nhạc cụ)
- Phích kiểu tai nghe (headphone-type) ”mono” (không phải stereo) cho bàn phím
- Phích kiểu tai nghe (headphone-type) ”mono” (không phải stereo) cho đầu vào microphone của sound card máy tính, có dây để nối vào các nguồn điện áp
- Potentiometer 10 kΩ

Linh kiện và thiết bị cho thí nghiệm này giống hệt những thứ cần cho thí nghiệm ”Oscilloscope trên PC”.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”

**MỤC TIÊU HỌC TẬP**

- Hiểu sự khác biệt giữa đồ thị miền thời gian (time-domain) và đồ thị miền tần số (frequency-domain)
- Phát triển cảm nhận định tính về phân tích Fourier

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p197_1.png)

**HÌNH MINH HỌA**

![](images/p198_1.png)

**HƯỚNG DẪN**

Chương trình Winscope có thêm một tính năng khác ngoài màn hình oscilloscope ”miền thời gian” (time-domain) thông thường: màn hình ”miền tần số” (frequency-domain), vẽ biên độ (trục đứng) theo tần số (trục ngang). Màn hình ”miền thời gian” (time-domain) của oscilloscope vẽ biên độ (trục đứng) theo thời gian (trục ngang), vốn rất tốt để hiển thị dạng sóng. Tuy nhiên, khi muốn thấy thành phần hài của một sóng phức tạp, đồ thị miền tần số (frequency-domain) là công cụ tốt nhất.

Nếu dùng Winscope, hãy nhấp vào biểu tượng ”cầu vồng” để chuyển sang chế độ miền tần số (frequency-domain). Tạo một tín hiệu hình sin (sine-wave) bằng bàn phím nhạc (giọng panflute hoặc sáo), và bạn sẽ thấy một ”gai” duy nhất trên màn hình, tương ứng với biên độ của tín hiệu đơn tần (single-frequency). Di chuyển con trỏ chuột xuống dưới đỉnh sẽ làm tần số được hiển thị dạng số ở cuối màn hình.

Nếu nhấn hai nốt trên bàn phím nhạc, đồ thị sẽ cho thấy hai đỉnh riêng biệt, mỗi đỉnh tương ứng với một nốt (tần số) cụ thể. Các hợp âm cơ bản (ba nốt) tạo ra ba gai trên đồ thị miền tần số (frequency-domain), và cứ thế. Hãy đối chiếu với đồ thị oscilloscope thông thường (miền thời gian (time-domain)) bằng cách nhấp lại lần nữa vào biểu tượng ”cầu vồng”. Một hợp âm hiển thị ở dạng miền thời gian (time-domain) là một dạng sóng rất phức tạp, nhưng lại khá dễ tách thành các nốt (tần số) thành phần trên màn hình miền tần số (frequency-domain).

Hãy thử nghiệm với các ”giọng” nhạc cụ khác nhau trên bàn phím nhạc, đối chiếu đồ thị miền thời gian (time-domain) với đồ thị miền tần số (frequency-domain). Các dạng sóng đối xứng phía trên và phía dưới đường tâm của chúng chỉ chứa các hài bậc lẻ (odd-numbered) (các bội số nguyên lẻ (odd-integer) của tần số cơ sở, hay tần số *cơ bản* (fundamental)), trong khi các dạng sóng không đối xứng chứa cả các hài bậc chẵn (even-numbered). Dùng con trỏ để xác định tần số cụ thể của từng đỉnh trên đồ thị, và dùng máy tính bỏ túi để xác định mỗi đỉnh là bậc chẵn (even-) hay bậc lẻ (odd-numbered).

## 4.16 Mạch ”tank” inductor-capacitor (Inductor-capacitor)

**LINH KIỆN VÀ VẬT LIỆU**

- Oscilloscope
- Các loại capacitor không phân cực (non-polarized) (0.1 µF đến 10 µF)
- Transformer nguồn hạ áp (Step-down) (120V / 6 V)
- Resistor 10 kΩ
- Pin sáu volt (Six-volt)

Transformer nguồn được dùng đơn giản như một inductor, chỉ nối một cuộn dây. Cuộn dây không dùng nên để hở. Cũng có thể dùng một inductor lõi sắt, một cuộn dây (single-winding) đơn giản (đôi khi gọi là *choke* (cuộn chặn)), nhưng loại inductor đó khó kiếm hơn transformer nguồn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 6: ”Cộng hưởng (Resonance)”

**MỤC TIÊU HỌC TẬP**

- Cách lắp một mạch cộng hưởng
- Ảnh hưởng của giá trị capacitor đến tần số cộng hưởng
- Cách tạo ra phản cộng hưởng (antiresonance)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p199_1.png)

**HÌNH MINH HỌA**

![](images/p200_1.png)

**HƯỚNG DẪN**

Nếu một inductor và một capacitor được nối song song với nhau, rồi được cấp điện trong chốc lát bằng cách nối vào một nguồn điện áp DC, sẽ xuất hiện dao động khi năng lượng được trao đổi từ capacitor sang inductor và ngược lại. Có thể quan sát các dao động này bằng một oscilloscope nối song song với mạch inductor/capacitor. Mạch inductor/capacitor song song thường được gọi là *mạch tank* (tank circuit).

**Lưu ý quan trọng:** Tôi khuyên *không* nên dùng PC/sound card làm oscilloscope cho thí nghiệm này, vì inductor có thể sinh ra điện áp rất cao khi ngắt pin (”kickback” cảm ứng). Những điện áp cao này chắc chắn sẽ làm hỏng đầu vào của sound card, và có lẽ cả các phần khác của máy tính.

Tần số riêng của mạch tank, gọi là *tần số cộng hưởng* (resonant frequency), được xác định bởi giá trị của inductor và giá trị của capacitor, theo phương trình sau:

![](images/p200_2.png)

Nhiều transformer nguồn nhỏ có độ tự cảm cuộn sơ cấp (120 volt) xấp xỉ 1 H. Hãy dùng con số này làm ước lượng thô về độ tự cảm cho mạch của bạn để tính tần số dao động dự kiến.

Lý tưởng là dao động do mạch tank tạo ra tiếp diễn mãi mãi. Trên thực tế, biên độ dao động sẽ suy giảm qua vài chu kỳ do các tổn hao điện trở và tổn hao từ của inductor. Tất nhiên, inductor có chỉ số ”Q” cao sẽ tạo ra dao động kéo dài hơn so với inductor Q thấp (low-Q).

Hãy thử thay đổi giá trị capacitor và ghi nhận ảnh hưởng đến tần số dao động. Bạn cũng có thể nhận thấy thay đổi về thời gian kéo dài của dao động, do giá trị capacitor. Vì bạn đã biết cách tính tần số cộng hưởng từ độ tự cảm và điện dung, bạn có thể nghĩ ra cách tính độ tự cảm của inductor từ giá trị đã biết của điện dung mạch (đo bằng meter đo điện dung) và tần số cộng hưởng (đo bằng oscilloscope) không?

Có thể chủ ý thêm điện trở vào mạch – nối tiếp hoặc song song – với mục đích rõ ràng là làm tắt dần dao động. Hiệu ứng điện trở làm tắt dần dao động của mạch tank này được gọi là *phản cộng hưởng* (antiresonance). Nó tương tự như tác dụng của bộ giảm xóc trong việc làm tắt dần độ nảy của xe hơi sau khi va vào một ổ gà trên đường.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p201_1.png)

R<sub>stray</sub> được đặt vào mạch để làm tắt dần dao động và cho ra một mô phỏng thực tế hơn. Giá trị R<sub>stray</sub> thấp hơn làm dao động kéo dài hơn (longer-lived) vì ít năng lượng bị tiêu tán hơn. Bỏ resistor này khỏi mạch sẽ dẫn đến dao động không bao giờ dứt.

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
tank circuit with loss
l1 1 0 1 ic=0
rstray 1 2 1000
c1 2 0 0.1u ic=6
.tran 0.1m 20m uic
.plot tran v(1,0)
.end
```

## 4.17 Ghép tín hiệu

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6 volt
- Một capacitor, 0.22 µF (Radio Shack catalog # 272-1070 hoặc tương đương)
- Một capacitor, 0.047 µF (Radio Shack catalog # 272-134 hoặc tương đương)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)
- Bộ dò âm thanh có tai nghe
- Một đoạn cáp điện thoại, dài vài foot (Radio Shack catalog # 278-872)

Cáp điện thoại cũng có bán ở cửa hàng kim khí. Bất kỳ cáp nhiều lõi không có lớp chống nhiễu nào cũng đủ dùng cho thí nghiệm này. Cáp có các conductor mảnh (cáp điện thoại thường là cỡ 24 (24-gauge)) cho hiệu ứng rõ rệt hơn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 7: ”Tín hiệu AC nhiều tần số (Mixed-Frequency AC Signals)”<br>*Lessons In Electric Circuits*, Tập 2, chương 8: ”Bộ lọc (Filters)”

**MỤC TIÊU HỌC TẬP**

- Cách ”ghép” tín hiệu AC và chặn tín hiệu DC tới một dụng cụ đo
- Sự ghép ký sinh xảy ra trong cáp như thế nào
- Các kỹ thuật giảm thiểu sự ghép giữa các cáp (inter-cable)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p202_1.png)

**HÌNH MINH HỌA**

![](images/p203_1.png)

**HƯỚNG DẪN**

Nối motor vào pin bằng hai trong bốn conductor của cáp điện thoại. Motor sẽ chạy, như mong đợi. Bây giờ, hãy nối bộ dò tín hiệu âm thanh qua hai cực motor, với capacitor 0.047 µF nối tiếp, như thế này:

![](images/p204_1.png)

Bạn sẽ nghe thấy một tiếng ”rè” hay ”rít” trong tai nghe, biểu thị điện áp ”nhiễu” AC do motor tạo ra khi các chổi than tiếp xúc và rời khỏi các lá cổ góp đang quay. Mục đích của capacitor nối tiếp là đóng vai trò một bộ lọc thông cao (high-pass), để bộ dò chỉ nhận điện áp AC trên hai cực motor, không nhận bất kỳ điện áp DC nào. Đây chính xác là cách oscilloscope cung cấp tính năng ”AC coupling” để đo thành phần AC của một tín hiệu mà không có điện áp phân cực DC nào: một capacitor được nối nối tiếp với một que đo.

Lý tưởng là người ta chỉ mong đợi điện áp DC thuần túy ở hai cực motor, vì motor được nối song song trực tiếp với pin. Vì các cực của motor là chung về mặt điện với các cực tương ứng của pin, và bản chất của pin là duy trì điện áp DC không đổi, nên chỉ có điện áp DC xuất hiện ở các cực motor, đúng không? Thực ra, do điện trở bên trong pin và dọc theo chiều dài các conductor, các xung dòng điện do motor tiêu thụ tạo ra những ”sụt” điện áp dao động ở các cực motor, gây ra ”nhiễu” AC mà bộ dò nghe thấy:

![](images/p205_1.png)

Dùng bộ dò âm thanh để đo điện áp ”nhiễu” trực tiếp qua pin. Vì nhiễu AC trong mạch này được tạo ra bởi các điện áp sụt dạng xung dọc theo các điện trở ký sinh, điện trở ta đo qua càng nhỏ thì điện áp nhiễu ta phát hiện được càng nhỏ:

![](images/p205_2.png)

Bạn cũng có thể đo điện áp nhiễu sụt dọc theo một trong hai conductor cáp điện thoại cấp điện cho motor, bằng cách nối bộ dò âm thanh giữa hai đầu của một conductor cáp duy nhất. Nhiễu phát hiện được ở đây bắt nguồn từ các xung dòng điện chạy qua điện trở của dây:

![](images/p206_1.png)

Giờ ta đã xác định được nhiễu AC được tạo ra và phân bố thế nào trong mạch này, hãy khám phá cách nó được *ghép* sang các dây kề cận trong cáp. Dùng bộ dò âm thanh để đo điện áp giữa một cực motor và một trong các dây không dùng trong cáp điện thoại. Không cần capacitor 0.047 µF trong bài tập này, vì dù sao giữa các điểm này cũng không có điện áp DC nào để bộ dò phát hiện:

![](images/p206_2.png)

Điện áp nhiễu phát hiện được ở đây là do điện dung ký sinh giữa các conductor kề nhau trong cáp tạo ra một ”đường” dòng điện AC giữa các dây. Hãy nhớ rằng thực ra không có dòng điện nào đi *xuyên qua* một điện dung, nhưng quá trình nạp và xả luân phiên của một điện dung, dù là cố ý hay vô ý, tạo ra một dạng đường đi cho dòng điện *xoay chiều*.

Nếu ta thử dẫn một tín hiệu điện áp giữa một trong các dây không dùng và một điểm chung với motor, tín hiệu đó sẽ bị nhiễm điện áp nhiễu từ motor. Điều này có thể khá tai hại, tùy thuộc vào lượng nhiễu được ghép giữa hai mạch và độ nhạy của mạch này với nhiễu của mạch kia. Vì hiện tượng ghép chủ yếu trong mạch này có bản chất điện dung, các điện áp nhiễu tần số cao hơn (higher-frequency) được ghép mạnh hơn các điện áp nhiễu tần số thấp hơn (lower-frequency).

Nếu tín hiệu bổ sung là một tín hiệu DC, không mong đợi có AC trong đó, ta có thể giảm nhẹ vấn đề nhiễu ghép bằng cách ”khử ghép” (decoupling) nhiễu AC bằng một capacitor tương đối lớn nối qua các conductor của tín hiệu DC. Hãy dùng capacitor 0.22 µF cho mục đích này, như hình:

![](images/p207_1.png)

*Capacitor khử ghép* (decoupling capacitor) hoạt động như một ngắn mạch (short-circuit) thực tế đối với mọi điện áp nhiễu AC, trong khi hoàn toàn không ảnh hưởng đến tín hiệu điện áp DC giữa hai điểm đó. Chừng nào giá trị capacitor khử ghép còn lớn hơn đáng kể so với điện dung ”ghép” ký sinh giữa các conductor của cáp, điện áp nhiễu AC sẽ được giữ ở mức tối thiểu.

Một cách khác để giảm thiểu nhiễu ghép trong cáp là tránh để hai mạch dùng chung một conductor. Để minh họa, hãy nối bộ dò âm thanh giữa hai dây không dùng và lắng nghe tín hiệu nhiễu:

![](images/p208_1.png)

Nhiễu phát hiện được giữa hai conductor không dùng bất kỳ sẽ ít hơn nhiều so với giữa một conductor không dùng và một conductor dùng trong mạch motor. Lý do của sự giảm nhiễu mạnh mẽ này là điện dung ký sinh giữa các conductor cáp có xu hướng ghép *cùng* một điện áp nhiễu vào *cả hai* conductor không dùng với tỷ lệ xấp xỉ bằng nhau. Vì vậy, khi đo điện áp *giữa* hai conductor đó, bộ dò chỉ ”thấy” hiệu của hai tín hiệu nhiễu xấp xỉ giống hệt nhau.
