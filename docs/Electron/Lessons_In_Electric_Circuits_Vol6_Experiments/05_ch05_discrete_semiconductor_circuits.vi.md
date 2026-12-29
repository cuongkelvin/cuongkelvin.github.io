# Chương 5: MẠCH BÁN DẪN RỜI (DISCRETE SEMICONDUCTOR CIRCUITS)

## 5.1 Giới thiệu

Một linh kiện *bán dẫn* (semiconductor) là linh kiện làm bằng silicon hoặc một trong nhiều vật liệu được chế tạo đặc biệt khác, được thiết kế để khai thác các tính chất độc đáo của electron trong mạng tinh thể, nơi electron không tự do di chuyển như trong conductor, nhưng linh động hơn nhiều so với trong chất cách điện. Một linh kiện *rời* (discrete) là linh kiện nằm trong vỏ riêng của nó, không được chế tạo trên một đế bán dẫn chung cùng với các linh kiện khác, như trường hợp IC, hay *mạch tích hợp* (integrated circuits). Vì vậy, ”mạch bán dẫn rời” là các mạch được lắp từ các linh kiện bán dẫn riêng lẻ, nối với nhau trên một loại bo mạch hoặc terminal strip nào đó. Các mạch này dùng mọi linh kiện và khái niệm đã khám phá ở các chương trước, vì vậy cần hiểu vững điện DC và AC trước khi bắt tay vào các thí nghiệm này.

Cho vui, phần này có đưa vào một mạch dùng *đèn chân không* (vacuum tube) để khuếch đại thay vì transistor bán dẫn. Trước khi transistor ra đời, ”đèn chân không” là ”ngựa thồ” của ngành điện tử: được dùng để làm mạch chỉnh lưu, bộ khuếch đại, bộ dao động, và nhiều mạch khác. Dù nay bị coi là lỗi thời cho hầu hết mục đích, vẫn còn một số ứng dụng cho đèn chân không, và việc lắp và vận hành các mạch dùng những linh kiện này có thể rất thú vị.

## 5.2 Diode chuyển mạch (Commutating diode)

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6 volt
- Transformer nguồn, hạ áp (step-down) 120VAC xuống 12VAC (Radio Shack catalog # 273-1365, 273-1352, hoặc 273-1511).
- Một diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Một bóng đèn neon (Radio Shack catalog # 272-1102)
- Hai công tắc gạt, SPST (”Single-Pole, Single-Throw” – một cực, một vị trí)

Danh sách nêu một transformer nguồn, nhưng bất kỳ inductor lõi sắt (iron-core) nào cũng đủ dùng, kể cả inductor hay transformer tự làm (home-made) ở chương thí nghiệm AC!

Diode không nhất thiết phải đúng model 1N4001. Bất kỳ diode chỉnh lưu nào thuộc dòng ”1N400X” đều phù hợp cho nhiệm vụ này, và chúng khá dễ kiếm.

Tôi khuyên dùng công tắc đèn gia dụng vì giá rẻ và bền.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 16: ”Hằng số thời gian RC và L/R (RC and L/R Time Constants)”<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Ôn lại ”kickback” cảm ứng
- Học cách triệt ”kickback” bằng diode

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p211_1.png)

**HÌNH MINH HỌA**

![](images/p212_1.png)

**HƯỚNG DẪN**

Khi lắp mạch, hãy hết sức cẩn thận về chiều của diode. Đầu cathode của diode (đầu được đánh dấu bằng một vạch) phải hướng về phía dương (+) của pin. Diode phải được phân cực ngược (reverse-biased) và không dẫn khi công tắc #1 ở vị trí ”on”. Dùng cuộn điện áp cao (high-voltage) (120 V) của transformer làm cuộn inductor. Cuộn sơ cấp của transformer hạ áp (step-down) có độ tự cảm lớn hơn cuộn thứ cấp, và sẽ cho hiệu ứng nháy đèn (lamp-flashing) mạnh hơn.

Đặt công tắc #2 ở vị trí ”off”. Việc này ngắt diode khỏi mạch để nó không có tác dụng gì. Đóng rồi mở nhanh (bật ”on” rồi ”off”) công tắc #1. Khi công tắc đó mở, bóng neon sẽ nháy do hiệu ứng ”kickback” cảm ứng. Sự giảm dòng điện nhanh do công tắc mở khiến inductor tạo ra một điện áp sụt lớn khi nó cố giữ dòng điện ở cùng độ lớn và theo cùng chiều.

Kickback cảm ứng có hại cho tiếp điểm công tắc, vì nó gây ra hồ quang quá mức mỗi khi tiếp điểm mở. Trong mạch này, bóng neon thực ra làm giảm hiệu ứng đó bằng cách tạo một đường dòng điện thay thế cho dòng điện của inductor khi công tắc mở, tiêu tán năng lượng tích trữ của inductor một cách vô hại dưới dạng ánh sáng và nhiệt. Tuy nhiên, vẫn có một điện áp khá cao sụt trên các tiếp điểm đang mở của công tắc #1, gây ra hồ quang quá mức và làm giảm tuổi thọ công tắc.

Nếu công tắc #2 được đóng (bật ”on”), diode lúc này sẽ là một phần của mạch. Đóng rồi mở nhanh công tắc #1 lần nữa, ghi nhận sự khác biệt trong hành vi của mạch. Lần này, bóng neon không nháy. Nối một voltmeter qua inductor để kiểm chứng rằng inductor vẫn nhận toàn bộ điện áp pin khi công tắc #1 đóng. Nếu voltmeter chỉ ghi nhận một điện áp nhỏ khi công tắc #1 ”on”, có lẽ diode bị nối ngược, tạo ra ngắn mạch (short-circuit).

## 5.3 Mạch chỉnh lưu nửa sóng (Half-wave)

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage) (đầu ra 6 volt)
- Pin 6 volt
- Một diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)
- Bộ dò âm thanh có tai nghe
- Capacitor 0.1 µF (Radio Shack catalog # 272-135 hoặc tương đương)

Diode không nhất thiết phải đúng model 1N4001. Bất kỳ diode chỉnh lưu nào thuộc dòng ”1N400X” đều phù hợp cho nhiệm vụ này, và chúng khá dễ kiếm.

Xem chương thí nghiệm AC để có hướng dẫn chi tiết về cách làm ”bộ dò âm thanh” được liệt kê ở đây. Nếu bạn chưa làm, bạn đang bỏ lỡ một công cụ đơn giản mà giá trị cho việc thí nghiệm.

Một capacitor 0.1 µF được chỉ định để ”ghép” bộ dò âm thanh vào mạch, để chỉ có AC tới được mạch bộ dò. Giá trị capacitor này không quan trọng. Tôi đã dùng thành công các capacitor từ 0.27 µF đến 0.015 µF. Capacitor giá trị thấp hơn làm suy giảm các tín hiệu tần số thấp (low-frequency) nhiều hơn, dẫn đến cường độ âm thanh từ tai nghe nhỏ hơn, vì vậy hãy dùng capacitor giá trị lớn hơn (greater-value) nếu bạn thấy khó nghe (các) âm.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Chức năng của diode như một bộ chỉnh lưu
- Hoạt động của motor nam châm vĩnh cửu (Permanent-magnet) với nguồn AC so với nguồn DC
- Đo điện áp ”gợn” (ripple) bằng voltmeter

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p213_1.png)

**HÌNH MINH HỌA**

![](images/p214_1.png)

**HƯỚNG DẪN**

Nối motor vào bộ nguồn AC điện áp thấp (low-voltage) qua diode chỉnh lưu như hình. Diode chỉ cho dòng điện đi qua trong một nửa chu kỳ (half-cycle) của một chu kỳ dương-và-âm (positive-and-negative) đầy đủ của điện áp nguồn, loại bỏ một nửa chu kỳ (half-cycle), không bao giờ cho nó tới được motor. Kết quả là motor chỉ ”thấy” dòng điện theo một chiều, dù là dòng điện *dạng xung*, cho phép nó quay theo một chiều.

Lấy một dây jumper và nối tắt qua diode trong chốc lát, ghi nhận ảnh hưởng đến hoạt động của motor:

![](images/p215_1.png)

Như bạn có thể thấy, motor ”DC” nam châm vĩnh cửu (permanent-magnet) không hoạt động tốt với dòng điện xoay chiều. Hãy tháo dây jumper tạm thời và đảo chiều diode trong mạch. Ghi nhận ảnh hưởng đến motor.

Đo điện áp DC trên motor như thế này:

![](images/p216_1.png)

Sau đó, cũng đo điện áp AC trên motor:

![](images/p216_2.png)

Hầu hết multimeter digital phân biệt tốt điện áp AC với điện áp DC, và hai phép đo này lần lượt cho thấy điện áp trung bình DC và điện áp ”gợn” AC của nguồn điện mà motor ”thấy”. *Điện áp gợn* (ripple voltage) là phần biến đổi của điện áp, được thiết bị đo diễn giải như một đại lượng AC dù dạng sóng điện áp thực ra không bao giờ đổi cực tính. Có thể hình dung gợn như một tín hiệu AC chồng lên một tín hiệu ”phân cực” hay ”offset” DC ổn định. Hãy so sánh các phép đo DC và AC này với các phép đo điện áp trên motor khi được cấp điện bằng pin:

![](images/p217_1.png)

Pin cho nguồn DC rất ”thuần”, và kết quả là điện áp AC đo được trên motor trong mạch này sẽ rất nhỏ. Điện áp AC nào *có* đo được trên motor là do dòng điện dạng xung mà motor tiêu thụ khi các chổi than tiếp xúc và rời khỏi các lá cổ góp đang quay. Dòng điện dạng xung này tạo ra các điện áp dạng xung sụt trên mọi điện trở ký sinh trong mạch, dẫn đến những ”sụt” điện áp dạng xung ở các cực motor.

Có thể đánh giá định tính điện áp gợn bằng cách dùng bộ dò âm thanh nhạy được mô tả trong chương thí nghiệm AC (chính là thiết bị được mô tả là ”bộ dò điện áp nhạy” trong chương thí nghiệm DC). Vặn độ nhạy của bộ dò xuống cho âm lượng nhỏ, và nối nó qua các cực motor thông qua một capacitor nhỏ (0.1 µF), như thế này:

![](images/p218_1.png)

Capacitor đóng vai trò một bộ lọc thông cao (high-pass), chặn không cho điện áp DC tới bộ dò và giúp ”nghe” phần điện áp AC còn lại dễ hơn. Đây chính xác là kỹ thuật được dùng trong mạch oscilloscope cho ”AC coupling,” nơi các tín hiệu DC bị chặn không hiển thị bởi một capacitor nối tiếp (series-connected). Khi pin cấp điện cho motor, gợn sẽ nghe như một tiếng ”rè” hay ”rít” cao (high-pitched). Hãy thử thay pin bằng bộ nguồn AC và diode chỉnh lưu, dùng bộ dò ”nghe” tiếng ”rè” trầm (low-pitched) của nguồn điện được chỉnh lưu nửa sóng (half-wave):

![](images/p219_1.png)

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p219_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Halfwave rectifier
v1 1 0 sin(0 8.485 60 0 0)
rload 2 0 10k
d1 1 2 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,0)
.end
```

Mô phỏng này vẽ điện áp vào dưới dạng một sóng hình sin và điện áp ra dưới dạng một chuỗi các ”bướu” tương ứng với các nửa chu kỳ (half-cycles) dương của điện áp nguồn AC. Đáng tiếc là động lực học của motor DC quá phức tạp để mô phỏng bằng SPICE.

Điện áp nguồn AC được chỉ định là 8.485 thay vì 6 volt vì SPICE chỉ hiểu điện áp AC theo giá trị *đỉnh* (peak). Một điện áp hình sin (sine-wave) 6 volt RMS thực ra là 8.485 volt đỉnh. Trong các mô phỏng mà sự phân biệt giữa giá trị RMS và giá trị đỉnh không quan trọng, tôi sẽ không bận tâm chuyển đổi RMS sang đỉnh (RMS-to-peak) như thế này. Nói thật, sự phân biệt này không mấy quan trọng trong mô phỏng này, nhưng tôi bàn ở đây để bạn mở mang kiến thức.

## 5.4 Mạch chỉnh lưu toàn sóng điểm giữa (Full-wave center-tap)

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage) (đầu ra 6 volt)
- Hai diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)
- Bộ dò âm thanh có tai nghe
- Capacitor 0.1 µF
- Một công tắc gạt, SPST (”Single-Pole, Single-Throw” – một cực, một vị trí)

Điều thiết yếu cho thí nghiệm này là bộ nguồn AC điện áp thấp (low-voltage) phải có điểm giữa. Transformer có cuộn thứ cấp không có điểm trích (non-tapped) đơn giản là sẽ không dùng được cho mạch này.

Diode không nhất thiết phải đúng model 1N4001. Bất kỳ diode chỉnh lưu nào thuộc dòng ”1N400X” đều phù hợp cho nhiệm vụ này, và chúng khá dễ kiếm.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế mạch chỉnh lưu điểm giữa (center-tap)
- Đo điện áp ”gợn” (ripple) bằng voltmeter

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p221_1.png)

**HÌNH MINH HỌA**

![](images/p222_1.png)

**HƯỚNG DẪN**

Mạch chỉnh lưu này được gọi là *toàn sóng* (full-wave) vì nó tận dụng toàn bộ dạng sóng, cả nửa chu kỳ (half-cycles) dương lẫn âm, của điện áp nguồn AC để cấp điện cho tải DC. Kết quả là điện áp ”gợn” mà tải thấy nhỏ hơn. Giá trị RMS (Root-Mean-Square) của đầu ra bộ chỉnh lưu cũng lớn hơn với mạch này so với mạch chỉnh lưu nửa sóng (half-wave).

Dùng voltmeter để đo cả điện áp DC lẫn AC cấp cho motor. Bạn sẽ nhận ra ngay các ưu điểm của mạch chỉnh lưu toàn sóng (full-wave) qua chỉ thị DC lớn hơn và AC nhỏ hơn so với thí nghiệm trước.

Một ưu điểm về mặt thí nghiệm của mạch này là có thể dễ dàng ”chuyển ngược” (de-converted) nó thành mạch chỉnh lưu nửa sóng (half-wave): chỉ cần tháo dây jumper ngắn nối hai đầu cathode của hai diode với nhau trên terminal strip. Tốt hơn nữa, để so sánh nhanh giữa chỉnh lưu nửa sóng và toàn sóng (full-wave), bạn có thể thêm một công tắc vào mạch để đóng mở kết nối này tùy ý:

![](images/p222_2.png)

![](images/p223_1.png)

Với khả năng chuyển nhanh giữa chỉnh lưu nửa sóng (half-) và toàn sóng (full-wave), bạn có thể dễ dàng thực hiện các so sánh định tính giữa hai chế độ hoạt động khác nhau. Dùng bộ dò tín hiệu âm thanh để ”nghe” điện áp gợn có giữa các cực motor ở chế độ chỉnh lưu nửa sóng (half-wave) và toàn sóng (full-wave), ghi nhận cả cường độ lẫn chất lượng của âm. Hãy nhớ dùng một capacitor ghép nối tiếp với bộ dò để nó chỉ nhận điện áp ”gợn” AC chứ không nhận điện áp DC:

![](images/p224_1.png)

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p224_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Fullwave center-tap rectifier
v1 1 0 sin(0 8.485 60 0 0)
v2 0 3 sin(0 8.485 60 0 0)
rload 2 0 10k
d1 1 2 mod1
d2 3 2 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,0)
.end
```

## 5.5 Mạch chỉnh lưu cầu toàn sóng (Full-wave)

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage) (đầu ra 6 volt)
- Bốn diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế mạch chỉnh lưu cầu
- Ưu điểm và nhược điểm của mạch chỉnh lưu cầu, so với mạch điểm giữa (center-tap)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p226_1.png)

**HÌNH MINH HỌA**

![](images/p227_1.png)

**HƯỚNG DẪN**

Mạch này cung cấp chỉnh lưu toàn sóng (full-wave) mà không cần transformer có điểm giữa (center-tapped). Trong các ứng dụng không có nguồn có điểm giữa (center-tapped), hay nguồn *tách pha* (split-phase), đây là phương pháp thực tế duy nhất để chỉnh lưu toàn sóng (full-wave).

Ngoài việc cần nhiều diode hơn mạch điểm giữa (center-tap), mạch cầu toàn sóng (full-wave) còn chịu một nhược điểm nhỏ về hiệu năng: điện áp sụt thêm do dòng điện phải đi qua *hai* diode trong mỗi nửa chu kỳ (half-cycle) thay vì chỉ qua một. Với một nguồn điện áp thấp (low-voltage) như nguồn bạn đang dùng (6 volt RMS), nhược điểm này dễ dàng đo được. Hãy so sánh số đọc điện áp DC trên các cực motor với số đọc có được ở thí nghiệm trước, với cùng bộ nguồn AC và cùng motor.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p227_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Fullwave bridge rectifier
v1 1 0 sin(0 8.485 60 0 0)
rload 2 3 10k
d1 3 1 mod1
d2 1 2 mod1
d3 3 0 mod1
d4 0 2 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,3)
.end
```

## 5.6 Mạch chỉnh lưu/lọc

**LINH KIỆN VÀ VẬT LIỆU**

- Bộ nguồn AC điện áp thấp (Low-voltage)
- Khối chỉnh lưu cầu (Radio Shack catalog # 276-1185 hoặc tương đương)
- Capacitor điện phân, 1000 µF, ít nhất 25 WVDC (Radio Shack catalog # 272-1047 hoặc tương đương)
- Bốn binding post kiểu jack ”banana”, hoặc phụ kiện đầu nối khác, để nối vào mạch potentiometer (Radio Shack catalog # 274-662 hoặc tương đương)
- Hộp kim loại
- Bóng đèn 12-volt, 25 watt
- Đui đèn

Rất nên dùng một ”khối” chỉnh lưu cầu thay vì lắp mạch chỉnh lưu cầu từ các diode riêng lẻ, vì những ”khối” như vậy được chế tạo để bắt vít lên một tản nhiệt kim loại. Nên dùng hộp kim loại thay vì hộp nhựa vì nó có thể đóng vai trò tản nhiệt cho bộ chỉnh lưu.

Có thể dùng capacitor giá trị lớn hơn trong thí nghiệm này, miễn là điện áp làm việc của nó đủ cao. Để an toàn, hãy chọn capacitor có điện áp làm việc định mức ít nhất gấp đôi điện áp AC RMS ở đầu ra của bộ nguồn AC điện áp thấp (low-voltage).

Có thể mua bóng đèn 12-volt công suất lớn (High-wattage) ở các cửa hàng phụ tùng xe nhà di động (RV) và tàu thuyền. Các cỡ phổ biến là 25 watt và 50 watt. Bóng đèn này sẽ được dùng làm tải ”nặng” cho bộ nguồn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 2, chương 8: ”Bộ lọc (Filters)”

**MỤC TIÊU HỌC TẬP**

- Chức năng lọc bằng capacitor trong bộ nguồn AC/DC
- Tầm quan trọng của tản nhiệt đối với linh kiện bán dẫn công suất

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p229_1.png)

**HÌNH MINH HỌA**

![](images/p230_1.png)

**HƯỚNG DẪN**

Thí nghiệm này gồm việc lắp một mạch chỉnh lưu và lọc để gắn vào bộ nguồn AC điện áp thấp (low-voltage) đã làm trước đây. Với thiết bị này, bạn sẽ có một nguồn DC điện áp thấp (low-voltage) phù hợp để thay pin trong các thí nghiệm dùng pin (battery-powered). Nếu bạn muốn biến thiết bị này thành một bộ nguồn 120VAC/DC độc lập, khép kín (self-contained), bạn có thể thêm toàn bộ linh kiện của bộ nguồn AC điện áp thấp (low-voltage) vào phía ”AC in” của mạch này: một transformer, dây nguồn, và phích cắm. Ngay cả khi bạn không chọn làm vậy, tôi khuyên dùng một hộp kim loại lớn hơn mức cần thiết để có chỗ cho mạch ổn định điện áp bổ sung mà bạn có thể chọn thêm vào dự án này sau.

Khối chỉnh lưu cầu phải có dòng điện định mức ít nhất bằng dòng điện định mức của cuộn thứ cấp transformer, và điện áp định mức ít nhất gấp đôi điện áp RMS ở đầu ra transformer (để tính đến điện áp đỉnh, cộng thêm một biên an toàn). Bộ chỉnh lưu Radio Shack nêu trong danh sách linh kiện có định mức 25 ampe và 50 volt, quá đủ cho đầu ra của bộ nguồn AC điện áp thấp (low-voltage) được nêu trong chương thí nghiệm AC.

Các khối chỉnh lưu cỡ này thường được trang bị cực ”tháo nhanh” (”quick-disconnect”). Có bán các đầu cos ”tháo nhanh” (”quick-disconnect”) tương ứng để bấm vào đầu dây trần. Đây là phương pháp nối cực được ưa chuộng. Bạn có thể hàn dây trực tiếp vào chân của bộ chỉnh lưu, nhưng tôi khuyên không nên hàn trực tiếp vào bất kỳ linh kiện bán dẫn nào vì hai lý do: có thể hư hỏng do nhiệt khi hàn, và khó thay linh kiện khi nó hỏng.

Linh kiện bán dẫn dễ hỏng hơn hầu hết các linh kiện được đề cập trong các thí nghiệm cho đến giờ, vì vậy nếu bạn có ý định làm một mạch cố định, bạn nên lắp nó sao cho bảo trì được. ”Lắp ráp có thể bảo trì” bao gồm, trong số các điều khác, việc làm cho mọi linh kiện dễ hỏng đều thay được. Nó cũng có nghĩa là tạo các ”điểm đo” (”test points”) mà que đo của meter tiếp cận được khắp mạch, để có thể troubleshooting (dò lỗi) với ít bất tiện nhất. Terminal strip vốn tự nhiên đã cung cấp điểm đo để đo điện áp, và chúng cũng cho phép dễ dàng tháo dây mà không phải hy sinh độ bền của mối nối.

Bắt vít khối chỉnh lưu vào mặt trong hộp kim loại. Diện tích bề mặt của hộp sẽ đóng vai trò bộ tản nhiệt, giữ cho khối chỉnh lưu mát khi nó dẫn dòng điện lớn. Bất kỳ bề mặt tản nhiệt kim loại nào được thiết kế để giảm nhiệt độ hoạt động của một linh kiện điện tử đều được gọi là *tản nhiệt* (heat sink). Linh kiện bán dẫn nói chung dễ bị hư hỏng do quá nhiệt, vì vậy việc tạo một đường truyền nhiệt từ (các) linh kiện ra không khí xung quanh là rất quan trọng khi mạch đang xét có thể xử lý lượng công suất lớn.

Một capacitor được đưa vào mạch để đóng vai trò *bộ lọc* nhằm giảm điện áp gợn. Hãy bảo đảm bạn nối capacitor đúng cách qua các cực ra DC của bộ chỉnh lưu, sao cho các cực tính khớp nhau. Là một capacitor điện phân, nó dễ bị hỏng khi đảo cực tính. Đặc biệt trong mạch này, nơi điện trở trong của transformer và bộ chỉnh lưu thấp và do đó dòng điện ngắn mạch (short-circuit) cao, nguy cơ hư hỏng là rất lớn. **Cảnh báo:** một capacitor hỏng trong mạch này nhiều khả năng sẽ nổ với lực đáng sợ!

Sau khi lắp xong mạch chỉnh lưu/lọc, hãy nối nó vào bộ nguồn AC điện áp thấp (low-voltage) như thế này:

![](images/p231_1.png)

Đo điện áp AC ở đầu ra của bộ nguồn điện áp thấp (low-voltage). Meter của bạn sẽ chỉ khoảng 6 volt nếu mạch được nối như hình. Số đo điện áp này là điện áp RMS của bộ nguồn AC.

Bây giờ, chuyển multimeter sang chức năng điện áp DC và đo điện áp DC ở đầu ra của mạch chỉnh lưu/lọc. Nó sẽ đọc được giá trị cao hơn đáng kể so với điện áp RMS của đầu vào AC đã đo trước đó. Tác dụng lọc của capacitor cho ra điện áp DC bằng điện áp AC *đỉnh*, do đó chỉ thị điện áp lớn hơn:

![](images/p232_1.png)

Đo độ lớn điện áp gợn AC bằng voltmeter digital đặt ở thang AC volt (hoặc AC millivolt). Bạn sẽ nhận thấy điện áp gợn trong mạch này nhỏ hơn nhiều so với giá trị đo được ở bất kỳ mạch chỉnh lưu không lọc nào đã lắp trước đó. Cứ thoải mái dùng bộ dò âm thanh để ”nghe” điện áp gợn AC ở đầu ra của khối chỉnh lưu/lọc. Như thường lệ, hãy nối một capacitor ”ghép” nhỏ nối tiếp với bộ dò để nó không phản ứng với điện áp DC, mà chỉ với gợn AC. Sẽ chỉ nghe thấy rất ít âm thanh.

Sau khi đo điện áp gợn AC khi không tải, hãy nối bóng đèn 25 watt vào đầu ra của mạch chỉnh lưu/lọc như thế này:

![](images/p232_2.png)

Đo lại (Re-measure) điện áp gợn có giữa các cực ”DC out” của khối chỉnh lưu/lọc. Với tải nặng, capacitor lọc bị xả giữa các đỉnh điện áp đã chỉnh lưu, dẫn đến gợn lớn hơn trước:

![](images/p233_1.png)

Nếu muốn gợn ít hơn trong điều kiện tải nặng (heavy-load), có thể dùng một capacitor lớn hơn, hoặc có thể lắp một mạch lọc phức tạp hơn dùng hai capacitor và một inductor:

![](images/p233_2.png)

Nếu bạn chọn lắp một mạch lọc như vậy, hãy nhớ dùng inductor lõi sắt (iron-core) để có độ tự cảm tối đa, và loại có dây đủ dày để chịu an toàn toàn bộ dòng điện định mức của bộ nguồn. Inductor dùng cho mục đích lọc đôi khi được gọi là *choke* (cuộn chặn), vì chúng ”chặn” điện áp gợn AC không cho tới tải. Nếu không có được choke phù hợp, có thể dùng cuộn thứ cấp của một transformer nguồn hạ áp (step-down) như loại dùng để hạ 120 volt AC xuống 12 hoặc 6 volt AC trong bộ nguồn điện áp thấp (low-voltage). Để hở cuộn sơ cấp (120 volt):

![](images/p233_3.png)

**MÔ PHỎNG MÁY TÍNH**

Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p234_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Fullwave bridge rectifier
v1 1 0 sin(0 8.485 60 0 0)
rload 2 3 10k
c1 2 3 1000u ic=0
d1 3 1 mod1
d2 1 2 mod1
d3 3 0 mod1
d4 0 2 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,3)
.end
```

Bạn có thể giảm giá trị R<sub>load</sub> trong mô phỏng từ 10 kΩ xuống một giá trị thấp hơn để khám phá ảnh hưởng của tải đến điện áp gợn. Với resistor tải 10 kΩ như hiện tại, gợn không thể nhận ra trên dạng sóng do SPICE vẽ.

## 5.7 Mạch ổn áp

**LINH KIỆN VÀ VẬT LIỆU**

- Bốn pin 6 volt
- Diode zener, 12 volt – loại 1N4742 (Radio Shack catalog # 276-563 hoặc tương đương)
- Một resistor 10 kΩ

Bất kỳ diode zener điện áp thấp (low-voltage) nào cũng phù hợp cho thí nghiệm này. Model 1N4742 liệt kê ở đây (điện áp zener = 12 volt) chỉ là một gợi ý. Dù bạn chọn model diode nào, tôi rất khuyên chọn loại có điện áp zener định mức *lớn hơn* điện áp của một pin, để có trải nghiệm học tập tối đa. Điều quan trọng là bạn thấy được diode zener hoạt động thế nào khi chịu một điện áp *nhỏ hơn* mức đánh thủng định mức của nó.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Chức năng của diode zener

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p235_1.png)

**HÌNH MINH HỌA**

![](images/p235_2.png)

**HƯỚNG DẪN**

Hãy lắp mạch đơn giản này, nhớ nối diode theo kiểu ”phân cực ngược” (”reverse-bias”) (cathode dương và anode âm), và đo điện áp trên diode với một pin làm nguồn. Ghi lại điện áp sụt này để tham khảo sau. Đồng thời, đo và ghi lại điện áp sụt trên resistor 10 kΩ.

Sửa mạch bằng cách nối hai pin 6-volt nối tiếp, cho tổng điện áp nguồn là 12 volt. Đo lại (Re-measure) điện áp sụt trên diode, cũng như điện áp sụt trên resistor, bằng voltmeter:

![](images/p236_1.png)

Nối ba, rồi bốn pin 6-volt nối tiếp với nhau, tạo thành lần lượt nguồn 18 volt và 24 volt. Đo và ghi lại điện áp sụt trên diode và resistor cho mỗi điện áp nguồn mới. Bạn nhận thấy gì về điện áp sụt trên diode với bốn điện áp nguồn khác nhau này? Bạn có thấy điện áp diode không bao giờ vượt quá mức 12 volt không? Bạn nhận thấy gì về điện áp sụt trên resistor với bốn mức điện áp nguồn khác nhau này?

Diode zener thường được dùng làm linh kiện *ổn định* điện áp, vì chúng có tác dụng ghim điện áp sụt trên chính chúng ở một mức định trước. Mọi điện áp dư thừa do nguồn cung cấp sẽ sụt trên resistor nối tiếp. Tuy nhiên, điều quan trọng cần lưu ý là diode zener không thể *bù* cho sự thiếu hụt điện áp nguồn. Chẳng hạn, diode zener 12-volt này không sụt 12 volt khi nguồn chỉ mạnh 6 volt. Sẽ hữu ích nếu nghĩ về diode zener như một bộ *giới hạn* điện áp: thiết lập một điện áp sụt tối đa, nhưng không phải một điện áp sụt tối thiểu.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p237_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Zener diode
v1 1 0
r1 1 2 10k
d1 0 2 mod1
.model mod1 d bv=12
.dc v1 18 18 1
.print dc v(2,0)
.end
```

Có thể mô phỏng diode zener trong SPICE bằng một diode thông thường, với tham số đánh thủng ngược (`bv=12`) đặt bằng điện áp đánh thủng zener mong muốn.

## 5.8 Transistor làm công tắc

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Một transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Một resistor 100 kΩ
- Một resistor 560 Ω
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)

Giá trị resistor không quan trọng cho thí nghiệm này. Diode phát quang (LED) cụ thể được chọn cũng vậy.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Khuếch đại dòng điện của transistor lưỡng cực

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p238_1.png)

**HÌNH MINH HỌA**

![](images/p239_1.png)

**HƯỚNG DẪN**

Dây màu đỏ trong sơ đồ (dây kết thúc bằng đầu mũi tên, nối vào một đầu của resistor 100 kΩ) được dự định để lỏng, để bạn có thể chạm nó trong chốc lát vào các điểm khác trong mạch.

Nếu bạn chạm đầu dây lỏng vào bất kỳ điểm nào trong mạch dương hơn nó, như phía dương của nguồn DC, LED sẽ sáng. Cần 20 mA để thắp sáng hoàn toàn một LED tiêu chuẩn, vì vậy hành vi này hẳn sẽ khiến bạn thấy thú vị, vì resistor 100 kΩ gắn với dây lỏng giới hạn dòng điện qua nó ở một giá trị nhỏ hơn 20 mA rất nhiều. Tối đa, tổng điện áp 12 volt trên điện trở 100 kΩ chỉ cho dòng điện 0.12 mA, tức 120 µA! Kết nối được tạo ra khi bạn chạm dây vào một điểm dương trong mạch dẫn dòng điện nhỏ hơn 1 mA rất nhiều, vậy mà nhờ tác dụng khuếch đại của transistor, nó có thể *điều khiển* một dòng điện lớn hơn nhiều qua LED.

Hãy thử dùng một ammeter để nối dây lỏng vào phía dương của nguồn, như thế này:

![](images/p240_1.png)

Bạn có thể phải chọn thang dòng điện nhạy nhất trên meter để đo dòng nhỏ này. Sau khi đo dòng điện *điều khiển* này, hãy thử đo dòng điện của LED (dòng điện *được điều khiển*) và so sánh độ lớn. Đừng ngạc nhiên nếu bạn thấy tỷ số vượt quá 200 (dòng điện được điều khiển lớn gấp 200 lần dòng điện điều khiển)!

Như bạn có thể thấy, transistor đang hoạt động như một loại công tắc điều khiển bằng điện (electrically-controlled), đóng ngắt dòng điện tới LED theo lệnh của một tín hiệu dòng điện nhỏ hơn nhiều dẫn qua cực base của nó.

Để minh họa thêm dòng điện điều khiển nhỏ bé đến mức nào, hãy tháo dây lỏng khỏi mạch và thử ”bắc cầu” đầu chưa nối của resistor 100 kΩ tới cực dương của nguồn bằng hai ngón tay của một bàn tay. Bạn có thể cần làm ướt đầu các ngón tay đó để tối đa hóa độ dẫn điện:

![](images/p241_1.png)

Hãy thử thay đổi áp lực tiếp xúc của các ngón tay với hai điểm này trong mạch để thay đổi lượng điện trở trên đường đi của dòng điện điều khiển. Bạn có thể thay đổi độ sáng của LED bằng cách đó không? Điều này cho thấy gì về khả năng của transistor hoạt động không chỉ như một công tắc; tức là như một *biến đổi được*

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p241_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Transistor as a switch
v1 1 0
r1 1 2 100k
r2 1 3 560
d1 3 4 mod2
q1 4 2 0 mod1
.model mod1 npn bf=200
.model mod2 d is=1e-28
.dc v1 12 12 1
.print dc v(2,0) v(4,0) v(1,2) v(1,3) v(3,4)
.end
```

Trong mô phỏng này, điện áp sụt trên resistor 560 Ω `v(1,3)` hóa ra là 10.26 volt, cho thấy dòng điện LED là 18.32 mA theo Định luật Ohm (I=E/R). Điện áp sụt trên R<sub>1</sub> (điện áp giữa nút 1 và 2) cuối cùng là 11.15 volt, mà trên 100 kΩ chỉ cho dòng điện 111.5 µA. Rõ ràng, một dòng điện rất nhỏ đang điều khiển một dòng điện lớn hơn nhiều trong mạch này.

Nếu bạn thắc mắc, tham số `is=1e-28` trong dòng `.model` của diode có mặt để làm diode hoạt động giống LED hơn, với điện áp sụt thuận cao hơn.

## 5.9 Cảm biến tĩnh điện

**LINH KIỆN VÀ VẬT LIỆU**

- Một transistor hiệu ứng trường tiếp giáp (junction field-effect) kênh N (N-channel), khuyên dùng model 2N3819 hoặc J309 (Radio Shack catalog # 276-2035 là model 2N3819)
- Một pin 6 volt
- Một resistor 100 kΩ
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)
- Lược nhựa

Model transistor hiệu ứng trường tiếp giáp (junction field-effect), hay JFET, cụ thể dùng trong thí nghiệm này không quan trọng. JFET kênh P (P-channel) cũng dùng được, nhưng không phổ biến bằng transistor kênh N (N-channel).

Hãy lưu ý rằng không phải mọi transistor đều có cùng cách gán chân, hay *sơ đồ chân* (pinouts), ngay cả khi chúng trông giống hệt nhau. Điều này sẽ quyết định cách bạn nối các transistor với nhau và với các linh kiện khác, vì vậy hãy nhớ kiểm tra thông số của nhà sản xuất (datasheet linh kiện), dễ dàng lấy được từ website của nhà sản xuất. Hãy lưu ý rằng có khả năng vỏ transistor và thậm chí cả datasheet của nhà sản xuất cho thấy sơ đồ nhận dạng chân sai! Rất nên kiểm tra lại (Double-checking) nhận dạng chân bằng chức năng ”diode check” của multimeter. Để biết chi tiết về cách nhận dạng các chân của transistor hiệu ứng trường tiếp giáp (junction field-effect) bằng multimeter, hãy tham khảo chương 5 của tập Bán dẫn (tập III) trong bộ sách này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 5: ”Transistor hiệu ứng trường tiếp giáp (Junction Field-Effect Transistors)”

**MỤC TIÊU HỌC TẬP**

- JFET được dùng làm công tắc bật/tắt như thế nào
- Hệ số khuếch đại dòng điện của JFET khác với transistor lưỡng cực như thế nào

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p243_1.png)

**HÌNH MINH HỌA**

![](images/p244_1.png)

**HƯỚNG DẪN**

Thí nghiệm này rất giống thí nghiệm trước dùng transistor lưỡng cực (BJT) làm linh kiện chuyển mạch để điều khiển dòng điện qua LED. Trong thí nghiệm này, thay vào đó một *transistor hiệu ứng trường tiếp giáp* (junction field-effect transistor) được dùng, cho độ nhạy được cải thiện đáng kể.

Hãy lắp mạch này và dùng tay chạm vào đầu dây lỏng (dây vẽ màu đỏ trong sơ đồ nguyên lý và trong hình minh họa, nối vào resistor 100 kΩ). Chỉ cần chạm vào dây này nhiều khả năng sẽ ảnh hưởng đến trạng thái của LED. Mạch này là một cảm biến tĩnh điện rất tốt! Hãy thử chà chân lên thảm rồi chạm vào đầu dây nếu chưa thấy tác động nào lên đèn.

Để có một phép thử được kiểm soát hơn, hãy chạm vào dây bằng một tay và luân phiên chạm vào cực dương (+) và cực âm (-) của pin bằng một ngón của tay kia. Cơ thể bạn đóng vai trò một conductor (dù là conductor kém), nối cực gate của JFET với cực này hay cực kia của pin khi bạn chạm vào chúng. Hãy ghi nhận cực nào làm LED bật và cực nào làm LED tắt. Hãy thử liên hệ hành vi này với những gì bạn đã đọc về JFET ở chương 5 của tập Bán dẫn.

Việc một JFET được bật tắt dễ dàng như vậy (cần rất ít dòng điện điều khiển), bằng chứng là có thể điều khiển bật-tắt (on-and-off) hoàn toàn chỉ bằng việc dẫn một dòng điện điều khiển qua cơ thể bạn, cho thấy hệ số khuếch đại dòng điện của nó lớn đến mức nào. Ở thí nghiệm ”công tắc” BJT, cần một kết nối ”chắc chắn” hơn nhiều giữa cực gate của transistor và một nguồn điện áp để bật nó. Với JFET thì không như vậy. Thực ra, chỉ riêng sự có mặt của tĩnh điện cũng có thể bật tắt nó từ xa.

Để thí nghiệm thêm về ảnh hưởng của tĩnh điện lên mạch này, hãy chải tóc bằng lược nhựa rồi vẫy lược gần transistor, quan sát tác động lên LED. Hành động chải tóc bằng một vật bằng nhựa tạo ra một điện áp tĩnh điện cao giữa lược và cơ thể bạn. Mạch này hẳn sẽ phát hiện được điện trường mạnh sinh ra giữa hai vật này từ một khoảng cách đáng kể!

Nếu bạn thắc mắc vì sao không có resistor ”hạ áp” (”dropping”) 560 Ω để giới hạn dòng điện qua LED, thì đó là vì nhiều JFET tín hiệu nhỏ (small-signal) có xu hướng tự giới hạn (self-limit) dòng điện được điều khiển của chúng ở mức LED chấp nhận được. Chẳng hạn, model 2N3819 có dòng điện drain bão hòa (I<sub>DSS</sub>) điển hình là 10 mA và tối đa là 20 mA. Vì hầu hết LED có dòng điện thuận định mức 20 mA, không cần resistor hạ áp để giới hạn dòng điện mạch: JFET tự nó làm việc đó.

## 5.10 Cảm biến ánh sáng dạng xung (Pulsed-light)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Một transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)
- Bộ dò âm thanh có tai nghe

Nếu bạn chưa làm bộ dò âm thanh, bạn có thể dùng một bộ tai nghe âm thanh tốt (kiểu chụp kín (closed-cup), che kín hoàn toàn tai) và một transformer hạ áp (step-down) 120V/6V để làm một bộ dò âm thanh nhạy không có núm chỉnh âm lượng hay bảo vệ quá áp, chỉ dùng cho thí nghiệm này.

Nối các phần này của phích stereo tai nghe vào cuộn thứ cấp (6 volt) của transformer:

![](images/p246_1.png)

Hãy thử cả cách nối tiếp lẫn cách nối song song để có âm thanh to nhất.

Nếu bạn chưa làm bộ dò âm thanh như trình bày trong cả chương thí nghiệm DC lẫn chương thí nghiệm AC, bạn thực sự nên làm – đó là một thiết bị đo giá trị cho bộ sưu tập của bạn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng transistor làm một bộ khuếch đại emitter chung (common-emitter) thô sơ
- Cách dùng LED làm cảm biến ánh sáng

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p247_1.png)

**HÌNH MINH HỌA**

![](images/p247_2.png)

**HƯỚNG DẪN**

Mạch này phát hiện các xung ánh sáng chiếu vào LED và chuyển chúng thành các tín hiệu âm thanh tương đối mạnh để nghe qua tai nghe. Forrest Mims dạy rằng LED có khả năng *tạo ra* dòng điện khi được chiếu sáng, theo cách không khác mấy một pin mặt trời bán dẫn. [1] Tự nó, LED không tạo ra đủ công suất điện để chạy mạch bộ dò âm thanh, vì vậy một transistor được dùng để khuếch đại tín hiệu của LED. Nếu LED được chiếu bởi một nguồn sáng dạng xung, sẽ nghe thấy một âm trong tai nghe.

Các nguồn sáng phù hợp cho thí nghiệm này gồm đèn huỳnh quang và đèn neon, vốn nhấp nháy nhanh theo nguồn AC 60 Hz cấp điện cho chúng. Bạn cũng có thể thử dùng ánh nắng mạnh làm nguồn sáng ổn định, rồi vẫy các ngón tay trước LED. Những cái bóng lướt qua nhanh sẽ khiến LED tạo ra các xung điện áp, tạo ra một tiếng ”rè” ngắn trong tai nghe.

LED dùng làm bộ dò quang (photo-detectors) là các linh kiện dải hẹp (narrow-band), đáp ứng với một dải bước sóng hẹp gần với, nhưng không giống hệt, bước sóng mà chúng thường phát ra. Điều khiển từ xa hồng ngoại là một nguồn chiếu sáng tốt cho LED hồng ngoại gần (near-infrared) dùng làm cảm biến quang (photo-sensors), tạo ra âm thanh ở bộ thu. [3]

Với một chút tưởng tượng, không khó để nắm được khái niệm truyền thông tin âm thanh – như âm nhạc hay tiếng nói – qua một chùm ánh sáng dạng xung. Với một mạch ”phát” phù hợp để bật tắt một LED theo các đỉnh dương và âm của một dạng sóng âm thanh từ microphone, mạch ”thu” trình bày ở đây sẽ chuyển các xung ánh sáng đó trở lại thành tín hiệu âm thanh. [2]

## 5.11 Mạch theo điện áp (Voltage follower)

**LINH KIỆN VÀ VẬT LIỆU**

- Một transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai pin 6-volt
- Hai resistor 1 kΩ
- Một potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)

Hãy lưu ý rằng không phải mọi transistor đều có cùng cách gán chân, hay *sơ đồ chân* (pinouts), ngay cả khi chúng trông giống hệt nhau. Điều này sẽ quyết định cách bạn nối các transistor với nhau và với các linh kiện khác, vì vậy hãy nhớ kiểm tra thông số của nhà sản xuất (datasheet linh kiện), dễ dàng lấy được từ website của nhà sản xuất. Hãy lưu ý rằng có khả năng vỏ transistor và thậm chí cả datasheet của nhà sản xuất cho thấy sơ đồ nhận dạng chân sai! Rất nên kiểm tra lại (Double-checking) nhận dạng chân bằng chức năng ”diode check” của multimeter. Để biết chi tiết về cách nhận dạng các chân của transistor lưỡng cực bằng multimeter, hãy tham khảo chương 4 của tập Bán dẫn (tập III) trong bộ sách này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Mục đích của ”đất” (ground) trong mạch khi không có kết nối thực sự nào với đất
- Dùng resistor shunt để đo dòng điện bằng voltmeter
- Đo hệ số khuếch đại điện áp của bộ khuếch đại
- Đo hệ số khuếch đại dòng điện của bộ khuếch đại
- Biến đổi trở kháng của bộ khuếch đại

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p249_1.png)

**HÌNH MINH HỌA**

![](images/p250_1.png)

**HƯỚNG DẪN**

Một lần nữa, hãy lưu ý rằng transistor bạn chọn cho thí nghiệm này có thể không có cùng cách gán chân như ở đây, và vì vậy cách bố trí trên breadboard trong hình minh họa có thể không đúng với bạn. Trong các hình minh họa của tôi, tôi vẽ mọi transistor vỏ TO-92 với các chân ghi ”CBE”: Collector, Base, và Emitter, từ trái sang phải. Điều này đúng với transistor model 2N2222 và một số loại khác, *nhưng không phải với tất cả*; thậm chí không phải với mọi transistor loại NPN (NPN-type)! Như thường lệ, hãy kiểm tra với nhà sản xuất để biết chi tiết về (các) linh kiện cụ thể bạn chọn cho một dự án. Với transistor lưỡng cực, khá dễ để kiểm chứng cách gán chân bằng multimeter.

*Mạch theo điện áp* (voltage follower) là mạch khuếch đại transistor an toàn nhất và dễ lắp nhất. Mục đích của nó là cấp cho tải một điện áp xấp xỉ bằng điện áp đưa vào bộ khuếch đại, nhưng với dòng điện lớn hơn nhiều. Nói cách khác, nó không có hệ số khuếch đại điện áp, nhưng có hệ số khuếch đại dòng điện.

Lưu ý rằng phía âm (-) của nguồn được vẽ trong sơ đồ nguyên lý là nối với *đất* (ground), như ký hiệu ở góc dưới bên trái (lower-left) của sơ đồ cho thấy. Điều này không nhất thiết biểu thị một kết nối với đất thực sự. Ý nghĩa của nó là điểm này trong mạch – và mọi điểm chung về điện với nó – tạo thành điểm tham chiếu mặc định cho mọi phép đo điện áp trong mạch. Vì điện áp nhất thiết là một đại lượng tương đối giữa hai điểm, một điểm tham chiếu ”chung” được chỉ định trong mạch cho ta khả năng nói một cách có nghĩa về điện áp tại các điểm đơn lẻ cụ thể trong mạch đó.

![](images/p251_1.png)

Chẳng hạn, nếu tôi nói về điện áp *tại* cực base của transistor (V<sub>B</sub>), tôi muốn nói điện áp đo giữa cực base của transistor và phía âm của nguồn (đất), với que đỏ chạm vào cực base và que đen chạm vào đất. Thông thường, nói về điện áp *tại* một điểm đơn lẻ là vô nghĩa, nhưng có một điểm tham chiếu ngầm định cho các phép đo điện áp làm cho những phát biểu như vậy có nghĩa:

![](images/p251_2.png)

Hãy lắp mạch này, và đo điện áp ra so với điện áp vào ở vài vị trí chỉnh potentiometer khác nhau. Điện áp vào là điện áp tại con trượt của potentiometer (điện áp giữa con trượt và đất của mạch), còn điện áp ra là điện áp trên resistor tải (điện áp trên resistor tải, hay điện áp emitter: giữa emitter và đất của mạch). Bạn sẽ thấy hai điện áp này tương quan chặt chẽ: một cái chỉ lớn hơn cái kia một chút (khoảng 0.6 volt?), nhưng một thay đổi ở điện áp vào cho ra thay đổi gần như bằng ở điện áp ra. Vì quan hệ giữa *thay đổi* đầu vào và *thay đổi* đầu ra gần như là 1:1, ta nói rằng hệ số khuếch đại điện áp AC của bộ khuếch đại này gần bằng 1.

Không ấn tượng lắm, phải không? Bây giờ hãy đo dòng điện qua cực base của transistor (dòng điện vào) so với dòng điện qua resistor tải (dòng điện ra). Trước khi ngắt mạch và chèn ammeter để thực hiện các phép đo này, hãy cân nhắc một phương pháp khác: đo *điện áp* trên resistor base và resistor tải, vốn đã biết giá trị điện trở. Dùng Định luật Ohm, có thể dễ dàng tính dòng điện qua mỗi resistor: chia điện áp đo được cho điện trở đã biết (I=E/R). Phép tính này đặc biệt dễ với resistor giá trị 1 kΩ: cứ mỗi volt sụt trên chúng sẽ có 1 milliamp dòng điện. Để có độ chính xác tốt nhất, bạn có thể đo điện trở của từng resistor thay vì giả định giá trị chính xác 1 kΩ, nhưng điều đó thực sự không quan trọng lắm cho mục đích của thí nghiệm này. Khi resistor được dùng để đo dòng điện bằng cách ”chuyển” một dòng điện thành một điện áp tương ứng, chúng thường được gọi là resistor *shunt*.

Bạn nên chờ đợi thấy những khác biệt rất lớn giữa dòng điện vào và dòng điện ra của mạch khuếch đại này. Thực ra, không hiếm gặp hệ số khuếch đại dòng điện vượt xa 200 đối với một transistor tín hiệu nhỏ (small-signal) hoạt động ở mức dòng điện thấp. Đây là mục đích chính của mạch theo điện áp: tăng khả năng cấp dòng điện của một tín hiệu ”yếu” mà không làm thay đổi điện áp của nó.

Một cách khác để nghĩ về chức năng của mạch này là theo *trở kháng*. Phía đầu vào của bộ khuếch đại này nhận một tín hiệu điện áp mà không tiêu thụ nhiều dòng điện. Phía đầu ra của bộ khuếch đại này cung cấp cùng điện áp đó, nhưng với dòng điện chỉ bị giới hạn bởi điện trở tải và khả năng chịu dòng (current-handling) của transistor. Diễn đạt theo trở kháng, ta có thể nói bộ khuếch đại này có trở kháng vào cao (điện áp sụt mà tiêu thụ rất ít dòng điện) và trở kháng ra thấp (điện áp sụt với khả năng cấp dòng (current-sourcing) gần như không giới hạn).

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p252_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Voltage follower
v1 1 0
rpot1 1 2 5k
rpot2 2 0 5k
rbase 2 3 1k
rload 4 0 1k
q1 1 3 4 mod1
.model mod1 npn bf=200
.dc v1 12 12 1
.print dc v(2,0) v(4,0) v(2,3)
.end
```

Khi chạy mô phỏng này bằng chương trình SPICE, nó cho thấy điện áp vào là 5.937 volt và điện áp ra là 5.095 volt, với dòng điện vào là 25.35 µA (2.535E-02 volt sụt trên resistor R<sub>base</sub> 1 kΩ). Tất nhiên, dòng điện ra là 5.095 mA, suy ra từ điện áp ra 5.095 volt sụt trên điện trở tải đúng 1 kΩ. Bạn có thể thay đổi vị trí ”potentiometer” trong mạch này bằng cách chỉnh giá trị của R<sub>pot1</sub> và R<sub>pot2</sub>, luôn giữ tổng của chúng bằng 10 kΩ.

## 5.12 Bộ khuếch đại emitter chung (Common-emitter)

**LINH KIỆN VÀ VẬT LIỆU**

- Một transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai pin 6-volt
- Một potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một resistor 1 MΩ
- Một resistor 100 kΩ
- Một resistor 10 kΩ
- Một resistor 1.5 kΩ

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế một mạch khuếch đại emitter chung (common-emitter) đơn giản
- Cách đo hệ số khuếch đại điện áp của bộ khuếch đại
- Khác biệt giữa bộ khuếch đại đảo và không đảo
- Các cách đưa hồi tiếp âm vào một mạch khuếch đại

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p254_1.png)

**HÌNH MINH HỌA**

![](images/p255_1.png)

**HƯỚNG DẪN**

Hãy lắp mạch này và đo điện áp ra (điện áp đo giữa cực collector của transistor và đất) và điện áp vào (điện áp đo giữa chân con trượt của potentiometer và đất) ở vài vị trí chỉnh của potentiometer. Tôi khuyên nên xác định dải điện áp ra khi potentiometer được chỉnh qua toàn bộ hành trình, rồi chọn vài điện áp trải khắp dải ra đó để đo. Chẳng hạn, nếu xoay hết potentiometer đưa điện áp ra của mạch khuếch đại từ 0.1 volt (thấp) đến 11.7 volt (cao), hãy chọn vài mức điện áp giữa các giới hạn đó (1 volt, 3 volt, 5 volt, 7 volt, 9 volt, và 11 volt). Vừa đo điện áp ra bằng meter, vừa chỉnh potentiometer để có được từng điện áp định trước này ở đầu ra, ghi lại con số chính xác để tham khảo sau. Sau đó, đo điện áp vào chính xác tạo ra điện áp ra đó, và cũng ghi lại con số điện áp đó.

Cuối cùng, bạn sẽ có một bảng các con số biểu thị vài điện áp ra khác nhau cùng với các điện áp vào tương ứng. Lấy hai cặp con số điện áp bất kỳ và tính hệ số khuếch đại điện áp bằng cách chia hiệu các điện áp ra cho hiệu các điện áp vào. Chẳng hạn, nếu điện áp vào 1.5 volt cho tôi điện áp ra 7.0 volt và điện áp vào 1.66 volt cho tôi điện áp ra 1.0 volt, hệ số khuếch đại điện áp của bộ khuếch đại là (7.0 - 1.0)/(1.66 - 1.5), tức 6 chia cho 0.16: tỷ số khuếch đại là 37.50.

Bạn sẽ lập tức nhận thấy hai đặc điểm khi thực hiện các phép đo điện áp này: thứ nhất, tác động từ đầu vào sang đầu ra (input-to-output) bị ”đảo ngược;” tức là, điện áp vào *tăng* dẫn đến điện áp ra *giảm*. Hiệu ứng này được gọi là đảo tín hiệu, và loại bộ khuếch đại này được gọi là bộ khuếch đại *đảo* (inverting). Thứ hai, bộ khuếch đại này thể hiện hệ số khuếch đại điện áp rất mạnh: một thay đổi nhỏ ở điện áp vào dẫn đến một thay đổi lớn ở điện áp ra. Điều này hẳn tương phản rõ rệt với mạch khuếch đại ”theo điện áp” đã bàn trước đây, vốn có hệ số khuếch đại điện áp khoảng 1.

Bộ khuếch đại emitter chung (Common-emitter) được dùng rộng rãi nhờ hệ số khuếch đại điện áp cao, nhưng hiếm khi được dùng ở dạng thô sơ như thế này. Mặc dù mạch khuếch đại này hoạt động được để minh họa khái niệm cơ bản, nó rất nhạy với thay đổi nhiệt độ. Hãy thử để potentiometer ở một vị trí và làm nóng transistor bằng cách nắm chặt nó trong tay hoặc làm nóng nó bằng một nguồn nhiệt khác như máy sấy tóc điện (**CẢNH BÁO**: cẩn thận đừng làm nó nóng đến mức breadboard nhựa của bạn bị chảy!). Bạn cũng có thể khám phá ảnh hưởng của nhiệt độ bằng cách làm mát transistor: chạm một viên đá vào bề mặt nó và ghi nhận sự thay đổi điện áp ra.

Khi nhiệt độ của transistor thay đổi, đặc tính diode base-emitter của nó thay đổi, dẫn đến lượng dòng điện base khác nhau với cùng một điện áp vào. Điều này đến lượt nó làm thay đổi dòng điện được điều khiển qua cực collector, do đó ảnh hưởng đến điện áp ra. Có thể giảm thiểu những thay đổi như vậy bằng cách dùng *hồi tiếp* (feedback) tín hiệu, theo đó một phần điện áp ra được ”đưa ngược” về đầu vào của bộ khuếch đại để có tác động âm, hay triệt tiêu, lên hệ số khuếch đại điện áp. Độ ổn định được cải thiện với cái giá là hệ số khuếch đại điện áp, một giải pháp thỏa hiệp, nhưng dù sao vẫn thực tế.

Có lẽ cách đơn giản nhất để thêm hồi tiếp âm vào một bộ khuếch đại emitter chung (common-emitter) là thêm một điện trở giữa cực emitter và đất, sao cho điện áp vào được chia giữa tiếp giáp PN base-emitter và điện áp sụt trên điện trở mới:

![](images/p256_1.png)

Hãy lặp lại bài tập đo và ghi điện áp tương tự với resistor 1.5 kΩ được lắp vào, tính hệ số khuếch đại điện áp mới (đã giảm). Hãy thử thay đổi nhiệt độ của transistor lần nữa và ghi nhận điện áp ra với một điện áp vào ổn định. Nó thay đổi nhiều hơn hay ít hơn so với khi không có resistor 1.5 kΩ?

Một phương pháp khác để đưa hồi tiếp âm vào mạch khuếch đại này là ”ghép” đầu ra với đầu vào qua một resistor giá trị cao (high-value). Nối một resistor 1 MΩ giữa cực collector và cực base của transistor hoạt động tốt:

![](images/p257_1.png)

Mặc dù phương pháp hồi tiếp khác này đạt được cùng mục tiêu tăng độ ổn định bằng cách giảm hệ số khuếch đại, hai mạch hồi tiếp sẽ không hoạt động giống hệt nhau. Hãy ghi nhận dải điện áp ra có thể có với mỗi cách hồi tiếp (các giá trị điện áp thấp và cao có được khi quét hết potentiometer điện áp vào), và điều này khác nhau thế nào giữa hai mạch.

**MÔ PHỎNG MÁY TÍNH**

Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p258_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Common-emitter amplifier
vsupply 1 0 dc 12
vin 3 0
rc 1 2 10k
rb 3 4 100k
q1 2 4 0 mod1
.model mod1 npn bf=200
.dc vin 0 2 0.05
.plot dc v(2,0) v(3,0)
.end
```

Mô phỏng SPICE này dựng một mạch với một nguồn điện áp DC biến đổi (`vin`) làm tín hiệu vào, và đo điện áp ra tương ứng giữa nút 2 và 0. Điện áp vào được thay đổi, hay ”quét,” từ 0 đến 2 volt theo các bước 0.05 volt. Kết quả được hiển thị trên một đồ thị, với điện áp vào xuất hiện như một đường thẳng và điện áp ra như một hình ”bậc” trong đó điện áp bắt đầu và kết thúc ở mức phẳng, với một thay đổi dốc ở giữa, nơi transistor ở chế độ hoạt động tích cực (active).

## 5.13 Bộ khuếch đại nhiều tầng (Multi-stage)

**LINH KIỆN VÀ VẬT LIỆU**

- Ba transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai pin 6-volt
- Một potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một resistor 1 MΩ
- Ba resistor 100 kΩ
- Ba resistor 10 kΩ

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế một mạch khuếch đại emitter chung (common-emitter) nhiều tầng (multi-stage), ghép trực tiếp (direct-coupled)
- Ảnh hưởng của hồi tiếp âm trong một mạch khuếch đại

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p259_1.png)

**HÌNH MINH HỌA**

![](images/p260_1.png)

**HƯỚNG DẪN**

Bằng cách nối ba mạch khuếch đại emitter chung (common-emitter) với nhau – cực collector của transistor trước nối với cực base (resistor) của transistor sau – hệ số khuếch đại điện áp của mỗi tầng nhân lên với nhau để cho ra một hệ số khuếch đại điện áp tổng rất cao. Tôi khuyên nên lắp mạch này *không có* resistor hồi tiếp 1 MΩ lúc đầu, để tự mình thấy hệ số khuếch đại điện áp không bị hạn chế cao đến mức nào. Bạn có thể thấy không thể chỉnh potentiometer để có điện áp ra ổn định (không bị bão hòa ở toàn bộ điện áp nguồn hoặc bằng không), vì hệ số khuếch đại quá cao.

Ngay cả khi bạn không thể chỉnh điện áp vào đủ tinh để ổn định điện áp ra trong vùng tích cực của transistor cuối cùng, bạn vẫn có thể nhận ra rằng quan hệ từ đầu ra với đầu vào (output-to-input) là đảo; tức là, đầu ra có xu hướng lên điện áp cao khi đầu vào xuống thấp, và ngược lại. Vì bất kỳ ”tầng” emitter chung (common-emitter) nào tự nó cũng là đảo, một số chẵn các tầng khuếch đại emitter chung (common-emitter) cho đáp ứng không đảo, còn một số lẻ các tầng cho đáp ứng đảo. Bạn có thể trải nghiệm các quan hệ này bằng cách đo điện áp collector so với đất (collector-to-ground) *tại mỗi transistor* trong khi chỉnh potentiometer điện áp vào, ghi nhận xem điện áp ra tăng hay giảm khi điện áp vào tăng.

Nối resistor hồi tiếp 1 MΩ vào mạch, ghép cực collector của transistor cuối cùng với cực base của transistor đầu tiên. Vì đáp ứng tổng của bộ khuếch đại ba tầng (three-stage) này là đảo, tín hiệu hồi tiếp được đưa qua resistor 1 MΩ từ đầu ra của transistor cuối về đầu vào của transistor đầu sẽ có bản chất *âm*. Như vậy, nó sẽ có tác dụng ổn định đáp ứng của bộ khuếch đại và giảm thiểu hệ số khuếch đại điện áp. Bạn sẽ nhận thấy ngay sự giảm hệ số khuếch đại qua việc độ nhạy của tín hiệu ra đối với các thay đổi của tín hiệu vào (thay đổi vị trí potentiometer) giảm đi. Nói đơn giản, bộ khuếch đại không còn ”nhạy cảm” như khi chưa có resistor hồi tiếp.

Cũng như với bộ khuếch đại emitter chung (common-emitter) đơn giản đã bàn ở một thí nghiệm trước, ở đây nên lập một bảng các con số điện áp vào so với điện áp ra để từ đó bạn có thể tính hệ số khuếch đại điện áp.

Hãy thử nghiệm với các giá trị điện trở hồi tiếp khác nhau. Bạn nghĩ việc *giảm* điện trở hồi tiếp có ảnh hưởng gì đến hệ số khuếch đại điện áp? Còn việc *tăng* điện trở hồi tiếp thì sao? Hãy thử và tìm hiểu!

Một ưu điểm của việc dùng hồi tiếp âm để ”thuần hóa” một mạch khuếch đại hệ số cao (high-gain) là hệ số khuếch đại điện áp thu được trở nên phụ thuộc nhiều hơn vào giá trị resistor và ít phụ thuộc hơn vào đặc tính của các transistor cấu thành. Điều này tốt, vì sản xuất resistor đồng đều dễ hơn nhiều so với sản xuất transistor đồng đều. Vì vậy, dễ thiết kế một bộ khuếch đại có hệ số khuếch đại dự đoán được hơn bằng cách lắp một mạng transistor nhiều tầng với hệ số khuếch đại điện áp cao tùy ý, rồi giảm bớt hệ số đó một cách chính xác thông qua hồi tiếp âm. Chính nguyên lý này được dùng để làm các mạch *bộ khuếch đại thuật toán* (operational amplifier) hoạt động dễ dự đoán như vậy.

Mạch khuếch đại này đơn giản hơn một chút so với những gì bạn thường gặp trong các mạch nhiều tầng (multi-stage) thực tế. Hiếm khi người ta dùng cấu hình emitter chung (common-emitter) thuần túy (tức là không có resistor từ emitter xuống đất (emitter-to-ground)), và nếu bộ khuếch đại phục vụ tín hiệu AC, việc ghép giữa các tầng (inter-stage) thường là ghép điện dung với các mạng chia điện áp nối vào cực base của mỗi transistor để phân cực đúng cho mỗi tầng. Các mạch khuếch đại tần số vô tuyến (Radio-frequency) thường được ghép bằng transformer (transformer-coupled), với các capacitor nối song song với các cuộn dây transformer để điều hưởng cộng hưởng.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p261_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Multi-stage amplifier
vsupply 1 0 dc 12
vin 2 0
r1 2 3 100k
r2 1 4 10k
q1 4 3 0 mod1
r3 4 7 100k
r4 1 5 10k
q2 5 7 0 mod1
r5 5 8 100k
r6 1 6 10k
q3 6 8 0 mod1
rf 3 6 1meg
.model mod1 npn bf=200
.dc vin 0 2.5 0.1
.plot dc v(6,0) v(2,0)
.end
```

Mô phỏng này vẽ điện áp ra theo điện áp vào, và cho phép so sánh giữa các biến đó ở dạng số: một danh sách các con số điện áp được in ở bên trái đồ thị. Bạn có thể tính hệ số khuếch đại điện áp bằng cách lấy hai điểm phân tích bất kỳ và chia hiệu các điện áp ra cho hiệu các điện áp vào, giống như bạn làm với mạch thực.

Hãy thử nghiệm với các giá trị điện trở hồi tiếp khác nhau (`rf`) và xem tác động lên hệ số khuếch đại điện áp tổng. Bạn có nhận thấy quy luật nào không? Đây là một gợi ý: hệ số khuếch đại điện áp tổng có thể được xấp xỉ sát bằng cách dùng các con số điện trở của `r1` và `rf`, không cần tham chiếu đến bất kỳ linh kiện mạch nào khác!

## 5.14 Gương dòng điện (Current mirror)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai pin 6-volt
- Một potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Hai resistor 10 kΩ
- Bốn resistor 1.5 kΩ

Khuyên dùng transistor tín hiệu nhỏ để có thể trải nghiệm hiện tượng ”trôi nhiệt” (”thermal runaway”) ở phần sau của thí nghiệm. Các transistor ”công suất” lớn hơn có thể không thể hiện cùng hành vi ở các mức dòng điện thấp này. Tuy nhiên, *bất kỳ* cặp transistor NPN giống hệt nhau nào cũng có thể được dùng để lắp một gương dòng điện.

Hãy lưu ý rằng không phải mọi transistor đều có cùng cách gán chân, hay *sơ đồ chân* (pinouts), ngay cả khi chúng trông giống hệt nhau. Điều này sẽ quyết định cách bạn nối các transistor với nhau và với các linh kiện khác, vì vậy hãy nhớ kiểm tra thông số của nhà sản xuất (datasheet linh kiện), dễ dàng lấy được từ website của nhà sản xuất. Hãy lưu ý rằng có khả năng vỏ transistor và thậm chí cả datasheet của nhà sản xuất cho thấy sơ đồ nhận dạng chân sai! Rất nên kiểm tra lại (Double-checking) nhận dạng chân bằng chức năng ”diode check” của multimeter. Để biết chi tiết về cách nhận dạng các chân của transistor lưỡng cực bằng multimeter, hãy tham khảo chương 4 của tập Bán dẫn (tập III) trong bộ sách này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”

**MỤC TIÊU HỌC TẬP**

- Cách lắp một mạch gương dòng điện
- Các giới hạn dòng điện của một mạch gương dòng điện
- Sự phụ thuộc nhiệt độ của BJT
- Trải nghiệm một tình huống ”trôi nhiệt” (”thermal runaway”) có kiểm soát

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p264_1.png)

**HÌNH MINH HỌA**

![](images/p264_2.png)

**HƯỚNG DẪN**

Có thể coi gương dòng điện như một *bộ ổn dòng chỉnh được*, giới hạn dòng điện được đặt dễ dàng bằng một điện trở duy nhất. Đây là một mạch ổn dòng khá thô sơ, nhưng được dùng rộng rãi nhờ sự đơn giản. Trong thí nghiệm này, bạn sẽ có cơ hội lắp một mạch như vậy, khám phá tính chất ổn định dòng điện (current-regulating) của nó, và cũng trực tiếp trải nghiệm một số hạn chế thực tế của nó.

Hãy lắp mạch như trong sơ đồ nguyên lý và hình minh họa. Bạn sẽ thừa một resistor giá trị cố định (fixed-value) 1.5 kΩ trong số linh kiện nêu trong danh sách linh kiện. Bạn sẽ dùng nó ở phần cuối của thí nghiệm này.

Potentiometer đặt lượng dòng điện qua transistor Q<sub>1</sub>. Transistor này được nối để hoạt động như một diode đơn giản: chỉ là một tiếp giáp PN. Tại sao dùng transistor thay vì diode thông thường? Vì điều quan trọng là phải *khớp* đặc tính tiếp giáp của hai transistor này khi dùng chúng trong mạch gương dòng điện. Điện áp sụt trên tiếp giáp base-emitter của Q<sub>1</sub> được đặt lên tiếp giáp base-emitter của transistor kia, Q<sub>2</sub>, khiến nó ”bật” và cũng dẫn dòng điện.

Vì điện áp trên tiếp giáp base-emitter của hai transistor là như nhau – hai cặp tiếp giáp được nối song song với nhau – nên dòng điện qua cực base của chúng cũng phải như nhau, giả sử đặc tính tiếp giáp giống hệt nhau và nhiệt độ tiếp giáp giống hệt nhau. Các transistor được ghép cặp cũng phải có cùng tỷ số β, vì vậy dòng điện base bằng nhau nghĩa là dòng điện collector bằng nhau. Kết quả thực tế của tất cả những điều này là dòng điện collector của Q<sub>2</sub> bắt chước độ lớn dòng điện nào đã được potentiometer thiết lập qua cực collector của Q<sub>1</sub>. Nói cách khác, dòng điện qua Q<sub>2</sub> *phản chiếu* dòng điện qua Q<sub>1</sub>.

Thay đổi điện trở tải (điện trở nối cực collector của Q<sub>2</sub> với phía dương của pin) không ảnh hưởng đến dòng điện của Q<sub>1</sub>, và do đó không ảnh hưởng đến điện áp base-emitter hay dòng điện base của Q<sub>2</sub>. Với dòng điện base không đổi và tỷ số β gần như không đổi, Q<sub>2</sub> sẽ sụt điện áp collector-emitter nhiều hay ít tùy theo mức cần thiết để giữ dòng điện collector (tải) của nó không đổi. Vì vậy, mạch gương dòng điện có tác dụng *ổn định* dòng điện ở một giá trị do potentiometer đặt, bất kể điện trở tải.

Ít nhất thì đó là cách nó được cho là hoạt động. Thực tế không đơn giản như vậy, như bạn sắp thấy. Trong sơ đồ mạch, mạch tải của Q<sub>2</sub> được khép kín tới phía dương của pin qua một ammeter, để dễ đo dòng điện. Thay vì nối cố định que đen của ammeter vào một điểm xác định trong mạch, tôi đã đánh dấu năm *điểm đo* (test points), từ TP1 đến TP5, để bạn chạm que đo đen vào trong khi đo dòng điện. Điều này cho phép bạn thay đổi điện trở tải nhanh chóng và dễ dàng: chạm que vào TP1 cho điện trở tải thực tế bằng không, còn chạm vào TP5 cho điện trở tải xấp xỉ 14.5 kΩ.

Để bắt đầu thí nghiệm, hãy chạm que đo vào TP4 và chỉnh potentiometer qua toàn bộ hành trình. Bạn sẽ thấy ammeter chỉ một dòng điện nhỏ, thay đổi khi bạn di chuyển cơ cấu potentiometer: không quá vài milliamp. Để potentiometer ở vị trí cho ra một số milliamp tròn và di chuyển que đo đen của meter sang TP3. Chỉ thị dòng điện sẽ gần như y như trước. Di chuyển que sang TP2, rồi TP1. Một lần nữa, bạn sẽ thấy lượng dòng điện gần như không đổi. Hãy thử chỉnh potentiometer sang một vị trí khác, cho chỉ thị dòng điện khác, và chạm que đen của meter vào các điểm đo từ TP1 đến TP4, ghi nhận sự ổn định của các chỉ thị dòng điện khi bạn thay đổi điện trở tải. Điều này minh họa hành vi *ổn định* dòng điện của mạch này.

Bạn sẽ thấy việc ổn định dòng điện không hoàn hảo. Dù ổn định dòng điện ở *gần như* cùng giá trị với các điện trở tải từ 0 đến 4.5 kΩ, vẫn có một chút biến thiên trong dải này. Việc ổn định có thể tệ hơn nhiều nếu để điện trở tải tăng quá cao. Hãy thử chỉnh potentiometer để có dòng điện tối đa, theo chỉ thị khi que đo của ammeter nối vào TP1. Để nguyên potentiometer ở vị trí đó, di chuyển que meter sang TP2, rồi TP3, rồi TP4, và cuối cùng TP5, ghi nhận chỉ thị của meter tại mỗi điểm nối. Dòng điện sẽ được ổn định ở một giá trị gần như không đổi cho đến khi que meter được chuyển sang điểm đo cuối cùng, TP5. Ở đó, chỉ thị dòng điện sẽ thấp hơn đáng kể so với ở các điểm đo khác. Tại sao vậy? Vì đã chèn quá nhiều điện trở tải vào mạch của Q<sub>2</sub>. Nói đơn giản, Q<sub>2</sub> không thể ”bật” thêm chút nào nữa so với mức nó đã bật, để duy trì cùng lượng dòng điện với điện trở tải lớn như thế này như với các điện trở tải nhỏ hơn.

Hiện tượng này là chung cho mọi mạch ổn dòng (current-regulator): có một lượng điện trở giới hạn mà bộ ổn dòng có thể xử lý trước khi nó *bão hòa*. Điều này hợp lý, vì bất kỳ mạch ổn dòng nào có khả năng cung cấp một lượng dòng điện không đổi qua *bất kỳ* điện trở tải nào có thể tưởng tượng được sẽ cần một nguồn điện áp không giới hạn để làm được việc đó! Định luật Ohm (E=IR) quy định lượng điện áp cần để đẩy một lượng dòng điện nhất định qua một lượng điện trở nhất định, và với chỉ 12 volt điện áp nguồn trong tay, chắc chắn tồn tại một giới hạn hữu hạn của dòng điện tải và điện trở tải cho mạch này. Vì lý do này, sẽ hữu ích nếu nghĩ về các mạch ổn dòng như các mạch *giới hạn* dòng điện, vì tất cả những gì chúng thực sự làm được là giới hạn dòng điện ở một giá trị tối đa nào đó.

Một lưu ý quan trọng đối với các mạch gương dòng điện nói chung là nhiệt độ của hai transistor phải bằng nhau. Việc ”phản chiếu” dòng điện diễn ra giữa các mạch collector của hai transistor phụ thuộc vào việc các tiếp giáp base-emitter của hai transistor đó có tính chất giống hệt nhau. Như ”phương trình diode” mô tả, quan hệ điện áp/dòng điện của một tiếp giáp PN phụ thuộc mạnh vào *nhiệt độ* tiếp giáp. Tiếp giáp PN càng nóng thì nó càng cho nhiều dòng điện đi qua với một lượng điện áp sụt nhất định. Nếu một transistor nóng hơn transistor kia, nó sẽ cho nhiều dòng điện collector đi qua hơn transistor kia, và mạch sẽ không còn ”phản chiếu” dòng điện như mong đợi. Khi lắp một mạch gương dòng điện thực dùng transistor rời, hai transistor nên được dán epoxy (epoxy-glued) với nhau (lưng áp lưng (back-to-back)) để chúng giữ ở nhiệt độ xấp xỉ như nhau.

Để minh họa sự phụ thuộc vào nhiệt độ bằng nhau này, hãy thử kẹp một transistor giữa các ngón tay để làm nóng nó. Điều gì xảy ra với dòng điện qua các resistor tải khi nhiệt độ của transistor tăng? Bây giờ, hãy buông transistor ra và thổi vào nó để làm mát nó về nhiệt độ môi trường. Kẹp transistor *kia* giữa các ngón tay để làm nóng nó. Lúc này dòng điện tải thế nào?

Trong giai đoạn tiếp theo của thí nghiệm, ta sẽ cố ý để một trong các transistor quá nhiệt và ghi nhận các tác động. Để tránh làm hỏng transistor, quy trình này không nên kéo dài hơn mức cần thiết để quan sát dòng điện tải bắt đầu ”trôi”. Để bắt đầu, chỉnh potentiometer để có dòng điện tối thiểu. Tiếp theo, thay resistor R<sub>limit</sub> 10 kΩ bằng một resistor 1.5 kΩ. Việc này sẽ cho phép dòng điện lớn hơn đi qua Q<sub>1</sub>, và do đó cũng qua Q<sub>2</sub>.

Đặt que đen của ammeter vào TP1 và quan sát chỉ thị dòng điện. Di chuyển potentiometer theo chiều tăng dòng điện cho đến khi bạn đọc được khoảng 10 mA qua ammeter. Tại thời điểm đó, ngừng di chuyển potentiometer và chỉ quan sát dòng điện. Bạn sẽ nhận thấy dòng điện bắt đầu tự tăng lên, không cần di chuyển potentiometer thêm! Hãy ngắt mạch bằng cách nhấc que meter khỏi TP1 khi dòng điện vượt quá 30 mA, để tránh làm hỏng transistor Q<sub>2</sub>.

Nếu bạn cẩn thận chạm một ngón tay vào cả hai transistor, bạn sẽ nhận thấy Q<sub>2</sub> ấm, còn Q<sub>1</sub> mát. **Cảnh báo:** nếu dòng điện của Q<sub>2</sub> đã bị để ”trôi” quá xa hoặc quá lâu, nó có thể trở nên **rất nóng**! Bạn có thể bị bỏng nặng ở đầu ngón tay khi chạm vào một linh kiện bán dẫn quá nhiệt, vì vậy hãy cẩn thận ở đây!

Điều gì vừa xảy ra khiến Q<sub>2</sub> quá nhiệt và mất khả năng điều khiển dòng điện? Khi nối ammeter vào TP1, toàn bộ điện trở tải đã bị loại bỏ, nên Q<sub>2</sub> phải sụt toàn bộ điện áp pin giữa collector và emitter trong khi nó ổn định dòng điện. Transistor Q<sub>1</sub> ít nhất còn có điện trở 1.5 kΩ của R<sub>limit</sub> để sụt phần lớn điện áp pin, nên công suất tiêu tán của nó nhỏ hơn nhiều so với Q<sub>2</sub>. Sự mất cân bằng công suất tiêu tán quá lớn này khiến Q<sub>2</sub> nóng lên nhiều hơn Q<sub>1</sub>. Khi nhiệt độ tăng, Q<sub>2</sub> bắt đầu cho nhiều dòng điện đi qua hơn với cùng lượng điện áp sụt base-emitter. Điều này khiến nó nóng lên còn nhanh hơn, vì nó đang cho nhiều dòng điện collector đi qua hơn trong khi vẫn sụt toàn bộ 12 volt giữa collector và emitter. Hiệu ứng này được gọi là *trôi nhiệt* (thermal runaway), và nó có thể xảy ra trong nhiều mạch transistor lưỡng cực, không chỉ gương dòng điện.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p267_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Current mirror
v1 1 0
vammeter 1 3 dc 0
rlimit 1 2 10k
rload 3 4 3k
q1 2 2 0 mod1
q2 4 2 0 mod1
.model mod1 npn bf=100
.dc v1 12 12 1
.print dc i(vammeter)
.end
```

V<sub>ammeter</sub> không gì khác hơn là một pin DC không volt (zero-volt) được đặt một cách có chủ đích để chặn dòng điện tải. Đây không gì khác hơn là một mẹo để đo dòng điện trong mô phỏng SPICE, vì trong ngôn ngữ SPICE không có linh kiện ”ammeter” chuyên dụng nào.

Điều quan trọng cần nhớ là SPICE chỉ nhận biết tám ký tự đầu tiên của tên linh kiện. Tên ”vammeter” thì được, nhưng nếu ta đưa nhiều hơn một nguồn điện áp đo dòng điện (current-measuring) vào mạch và lần lượt đặt tên chúng là ”vammeter1” và ”vammeter2”, SPICE sẽ coi chúng là hai thể hiện của cùng một linh kiện ”vammeter” (chỉ thấy tám ký tự đầu) và dừng lại với lỗi. Đây là điều cần ghi nhớ khi sửa netlist hoặc tự lập trình mô phỏng SPICE của riêng bạn!

Bạn sẽ phải thử nghiệm với các giá trị điện trở R<sub>load</sub> khác nhau trong mô phỏng này để thấy được bản chất ổn định dòng điện (current-regulating) của mạch. Với R<sub>limit</sub> đặt ở 10 kΩ và điện áp nguồn 12 volt, dòng điện được ổn định qua R<sub>load</sub> sẽ là 1.1 mA. SPICE cho thấy việc ổn định là hoàn hảo (thế giới ảo của mô phỏng máy tính chẳng phải thật dễ chịu sao?), dòng điện tải giữ ở 1.1 mA trong một dải điện trở tải *rộng*. Tuy nhiên, nếu điện trở tải được tăng vượt quá 10 kΩ, ngay cả mô phỏng này cũng cho thấy dòng điện tải bị giảm như ngoài đời thực.

## 5.15 Mạch ổn dòng dùng JFET

**LINH KIỆN VÀ VẬT LIỆU**

- Một transistor hiệu ứng trường tiếp giáp (junction field-effect) kênh N (N-channel), khuyên dùng model 2N3819 hoặc J309 (Radio Shack catalog # 276-2035 là model 2N3819)
- Hai pin 6-volt
- Một potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một resistor 1 kΩ
- Một resistor 10 kΩ
- Ba resistor 1.5 kΩ

Trong thí nghiệm này bạn sẽ cần một JFET kênh N (N-channel), không phải kênh P (P-channel)!

Hãy lưu ý rằng không phải mọi transistor đều có cùng cách gán chân, hay *sơ đồ chân* (pinouts), ngay cả khi chúng trông giống hệt nhau. Điều này sẽ quyết định cách bạn nối các transistor với nhau và với các linh kiện khác, vì vậy hãy nhớ kiểm tra thông số của nhà sản xuất (datasheet linh kiện), dễ dàng lấy được từ website của nhà sản xuất. Hãy lưu ý rằng có khả năng vỏ transistor và thậm chí cả datasheet của nhà sản xuất cho thấy sơ đồ nhận dạng chân sai! Rất nên kiểm tra lại (Double-checking) nhận dạng chân bằng chức năng ”diode check” của multimeter. Để biết chi tiết về cách nhận dạng các chân của transistor hiệu ứng trường tiếp giáp (junction field-effect) bằng multimeter, hãy tham khảo chương 5 của tập Bán dẫn (tập III) trong bộ sách này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 5: ”Transistor hiệu ứng trường tiếp giáp (Junction Field-Effect Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng JFET làm bộ ổn dòng
- JFET tương đối miễn nhiễm với thay đổi nhiệt độ như thế nào

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p270_1.png)

**HÌNH MINH HỌA**

![](images/p270_2.png)

**HƯỚNG DẪN**

Trước đây trong chương này, bạn đã thấy một cặp transistor lưỡng cực (BJT) có thể được dùng để tạo thành một *gương dòng điện* (current mirror) như thế nào, theo đó một transistor sẽ cố duy trì dòng điện qua nó bằng dòng điện qua transistor kia, mức dòng điện của transistor kia được thiết lập bởi một điện trở biến đổi. Mạch này thực hiện cùng nhiệm vụ ổn định dòng điện, nhưng dùng một transistor hiệu ứng trường tiếp giáp (junction field-effect) (JFET) duy nhất thay vì hai BJT.

Hai resistor nối tiếp R<sub>adjust</sub> và R<sub>limit</sub> đặt điểm ổn định dòng điện, còn các resistor tải và các điểm đo giữa chúng chỉ dùng để minh họa dòng điện không đổi bất chấp thay đổi điện trở tải.

Để bắt đầu thí nghiệm, hãy chạm que đo vào TP4 và chỉnh potentiometer qua toàn bộ hành trình. Bạn sẽ thấy ammeter chỉ một dòng điện nhỏ, thay đổi khi bạn di chuyển cơ cấu potentiometer: không quá vài milliamp. Để potentiometer ở vị trí cho ra một số milliamp tròn và di chuyển que đo đen của meter sang TP3. Chỉ thị dòng điện sẽ gần như y như trước. Di chuyển que sang TP2, rồi TP1. Một lần nữa, bạn sẽ thấy lượng dòng điện gần như không đổi. Hãy thử chỉnh potentiometer sang một vị trí khác, cho chỉ thị dòng điện khác, và chạm que đen của meter vào các điểm đo từ TP1 đến TP4, ghi nhận sự ổn định của các chỉ thị dòng điện khi bạn thay đổi điện trở tải. Điều này minh họa hành vi *ổn định* dòng điện của mạch này.

TP5, ở đầu một resistor 10 kΩ, được tạo ra để đưa vào một thay đổi lớn về điện trở tải. Nối que đo đen của ammeter vào điểm đo đó cho tổng điện trở tải là 14.5 kΩ, sẽ là quá nhiều điện trở để transistor duy trì được dòng điện ổn định tối đa qua đó. Để trải nghiệm điều tôi đang mô tả ở đây, hãy chạm que đo đen vào TP1 và chỉnh potentiometer để có dòng điện tối đa. Bây giờ, di chuyển que đo đen sang TP2, rồi TP3, rồi TP4. Với tất cả các vị trí điểm đo này, dòng điện sẽ giữ xấp xỉ không đổi. Tuy nhiên, khi bạn chạm que đen vào TP5, dòng điện sẽ giảm mạnh. Tại sao? Vì ở mức điện trở tải này, điện áp sụt trên transistor không đủ để duy trì việc ổn định. Nói cách khác, transistor sẽ bị bão hòa khi nó cố cung cấp nhiều dòng điện hơn mức điện trở của mạch cho phép.

Di chuyển que đo đen về lại TP1 và chỉnh potentiometer để có dòng điện tối thiểu. Bây giờ, chạm que đo đen vào TP2, rồi TP3, rồi TP4, và cuối cùng TP5. Bạn nhận thấy gì về chỉ thị dòng điện tại tất cả các điểm này? Khi điểm ổn định dòng điện được chỉnh về một giá trị nhỏ hơn, transistor có thể duy trì việc ổn định trên một dải điện trở tải lớn hơn nhiều.

Một lưu ý quan trọng với mạch gương dòng điện BJT là cả hai transistor phải có nhiệt độ bằng nhau thì hai dòng điện mới bằng nhau. Tuy nhiên, với mạch này, nhiệt độ transistor gần như không liên quan. Hãy thử kẹp transistor giữa các ngón tay để làm nóng nó, ghi nhận dòng điện tải bằng ammeter. Sau đó thử làm mát nó bằng cách thổi vào nó. Không chỉ yêu cầu ghép cặp transistor bị loại bỏ (do chỉ dùng *một* transistor), mà các hiệu ứng nhiệt cũng gần như bị loại bỏ nhờ tính miễn nhiễm nhiệt tương đối của transistor hiệu ứng trường (field-effect). Hành vi này cũng làm cho transistor hiệu ứng trường (field-effect) miễn nhiễm với trôi nhiệt; một ưu điểm rõ rệt so với transistor lưỡng cực.

Một ứng dụng thú vị của mạch ổn dòng (current-regulator) này là cái gọi là (so-called) *diode dòng không đổi* (constant-current diode). Được mô tả trong chương ”Diode và mạch chỉnh lưu” của tập III, diode này thực ra hoàn toàn không phải là một linh kiện tiếp giáp PN. Thay vào đó, nó là một JFET với một điện trở cố định nối giữa cực gate và cực source:

![](images/p272_1.png)

Một diode tiếp giáp PN (PN-junction) thông thường được đưa vào nối tiếp với JFET để bảo vệ transistor khỏi hư hỏng do điện áp phân cực ngược (reverse-bias), nhưng ngoài ra khả năng ổn định dòng điện (current-regulating) của linh kiện này hoàn toàn do transistor hiệu ứng trường (field-effect) đảm nhận.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p272_2.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
JFET current regulator
vsource 1 0
rload 1 2 4.5k
j1 2 0 3 mod1
rlimit 3 0 1k
.model mod1 njf
.dc vsource 6 12 0.1
.plot dc i(vsource)
.end
```

SPICE không cho phép ”quét” giá trị điện trở, vì vậy để minh họa việc ổn định dòng điện của mạch này trên một dải điều kiện rộng, tôi đã chọn quét điện áp nguồn từ 6 đến 12 volt theo các bước 0.1 volt. Nếu muốn, bạn có thể đặt `rload` ở các giá trị điện trở khác nhau và kiểm chứng rằng dòng điện mạch giữ không đổi. Với giá trị `rlimit` là 1 kΩ, dòng điện ổn định sẽ là 291.8 µA. Con số dòng điện này nhiều khả năng sẽ *không* giống dòng điện thực trong mạch của bạn, do khác biệt về tham số JFET.

Nhiều nhà sản xuất cung cấp tham số mô hình SPICE cho transistor của họ, có thể gõ vào dòng `.model` của netlist để mô phỏng mạch chính xác hơn.

## 5.16 Bộ khuếch đại vi sai

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Hai transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Hai resistor 22 kΩ
- Hai resistor 10 kΩ
- Một resistor 100 kΩ
- Một resistor 1.5 kΩ

Giá trị resistor không đặc biệt quan trọng trong thí nghiệm này, nhưng đã được chọn để cho hệ số khuếch đại điện áp cao, để có hành vi khuếch đại vi sai ”giống bộ so sánh” (”comparator-like”).

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế cơ bản của một mạch khuếch đại vi sai.
- Định nghĩa thực dụng về điện áp *vi sai* (differential) và điện áp *đồng pha* (common-mode)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p274_1.png)

**HÌNH MINH HỌA**

![](images/p275_1.png)

**HƯỚNG DẪN**

Mạch này tạo thành trái tim của hầu hết các mạch bộ khuếch đại thuật toán: *cặp vi sai* (differential pair). Ở dạng trình bày ở đây, nó là một bộ khuếch đại vi sai khá thô sơ, khá phi tuyến và không đối xứng xét về điện áp ra so với (các) điện áp vào. Tuy nhiên, với hệ số khuếch đại điện áp cao do tỷ số resistor collector/emitter lớn (100 kΩ/1.5 kΩ) tạo ra, nó hoạt động chủ yếu như một bộ so sánh (comparator): điện áp ra thay đổi giá trị nhanh chóng khi hai tín hiệu điện áp vào tiến gần đến bằng nhau.

Hãy đo điện áp ra (điện áp tại cực collector của Q<sub>2</sub> so với đất) khi các điện áp vào được thay đổi. Để ý cách hai potentiometer có tác động khác nhau lên điện áp ra: một đầu vào có xu hướng đẩy điện áp ra theo cùng chiều (không đảo), còn đầu vào kia có xu hướng đẩy điện áp ra theo chiều ngược lại (đảo). Đây là bản chất cốt yếu của một *bộ khuếch đại vi sai* (differential amplifier): hai đầu vào bổ sung cho nhau, với tác động trái ngược lên tín hiệu ra. Lý tưởng là điện áp ra của một bộ khuếch đại như vậy hoàn toàn là hàm của *hiệu* giữa hai tín hiệu vào. Mạch này còn kém xa lý tưởng, như ngay cả một phép thử sơ qua cũng sẽ cho thấy.

Một bộ khuếch đại vi sai lý tưởng bỏ qua mọi *điện áp đồng pha* (common-mode voltage), tức là mức điện áp chung cho cả hai đầu vào. Chẳng hạn, nếu đầu vào đảo ở 3 volt và đầu vào không đảo ở 2.5 volt, điện áp vi sai sẽ là 0.5 volt (3 - 2.5) nhưng điện áp đồng pha (common-mode) sẽ là 2.5 volt, vì đó là mức tín hiệu vào thấp nhất. Lý tưởng là tình trạng này phải cho ra cùng điện áp tín hiệu ra như khi các đầu vào lần lượt được đặt ở 3.5 và 3 volt (vi sai 0.5 volt, với điện áp đồng pha (common-mode) 3 volt). Tuy nhiên, mạch này *không* cho cùng kết quả với hai kịch bản tín hiệu vào khác nhau đó. Nói cách khác, điện áp ra của nó phụ thuộc vào cả điện áp vi sai *lẫn* điện áp đồng pha (common-mode).

Dù bộ khuếch đại vi sai này không hoàn hảo, hành vi của nó còn có thể tệ hơn. Để ý cách các potentiometer tín hiệu vào đã bị các resistor 22 kΩ giới hạn trong dải chỉnh xấp xỉ 0 đến 4 volt, với điện áp nguồn 12 volt. Nếu bạn muốn xem mạch này hoạt động thế nào khi không có giới hạn tín hiệu vào, chỉ cần nối tắt qua các resistor 22 kΩ bằng dây jumper, cho phép toàn bộ dải chỉnh từ 0 đến 12 volt ở mỗi potentiometer.

Đừng lo về việc sinh nhiệt quá mức khi chỉnh potentiometer trong mạch này! Không giống mạch gương dòng điện, mạch này được bảo vệ khỏi trôi nhiệt nhờ resistor emitter (1.5 kΩ), vốn không cho phép dòng điện transistor đủ lớn để gây ra bất kỳ vấn đề nào.

## 5.17 Mạch op-amp đơn giản

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Bốn transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai transistor PNP – khuyên dùng model 2N2907 hoặc 2N3906 (Radio Shack catalog # 276-1604 là một gói mười lăm transistor PNP, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai potentiometer 10 kΩ, một vòng (single-turn), đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Một resistor 270 kΩ
- Ba resistor 100 kΩ
- Một resistor 10 kΩ

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 3, chương 8: ”Bộ khuếch đại thuật toán (Operational Amplifiers)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế một mạch khuếch đại vi sai dùng gương dòng điện.
- Ảnh hưởng của hồi tiếp âm lên một bộ khuếch đại vi sai hệ số cao (high-gain).

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p277_1.png)

**HÌNH MINH HỌA**

![](images/p278_1.png)

**HƯỚNG DẪN**

Thiết kế mạch này cải tiến bộ khuếch đại vi sai trình bày trước đây. Thay vì dùng resistor để sụt điện áp trong mạch cặp vi sai, một bộ gương dòng điện được dùng thay vào đó, kết quả là hệ số khuếch đại điện áp cao hơn và hiệu năng dễ dự đoán hơn. Với hệ số khuếch đại điện áp cao hơn, mạch này có thể hoạt động như một bộ khuếch đại thuật toán thực thụ, hay *op-amp*. Op-amps là nền tảng của rất nhiều mạch bán dẫn analog hiện đại, vì vậy hiểu hoạt động bên trong của một bộ khuếch đại thuật toán là điều quan trọng.

Các transistor PNP Q<sub>1</sub> và Q<sub>2</sub> tạo thành một gương dòng điện cố giữ dòng điện chia đều qua hai transistor của cặp vi sai Q<sub>3</sub> và Q<sub>4</sub>. Các transistor NPN Q<sub>5</sub> và Q<sub>6</sub> tạo thành một gương dòng điện khác, đặt *tổng* dòng điện của cặp vi sai ở một mức được định trước bởi resistor R<sub>prg</sub>.

Hãy đo điện áp ra (điện áp tại cực collector của Q<sub>4</sub> so với đất) khi các điện áp vào được thay đổi. Để ý cách hai potentiometer có tác động khác nhau lên điện áp ra: một đầu vào có xu hướng đẩy điện áp ra theo cùng chiều (không đảo), còn đầu vào kia có xu hướng đẩy điện áp ra theo chiều ngược lại (đảo). Bạn sẽ nhận thấy điện áp ra đáp ứng mạnh nhất với thay đổi ở đầu vào khi hai tín hiệu vào gần bằng nhau.

Một khi đáp ứng vi sai của mạch đã được chứng minh (điện áp ra chuyển đột ngột từ mức cực trị này sang mức cực trị kia khi một đầu vào được chỉnh lên trên và xuống dưới mức điện áp của đầu vào kia), bạn đã sẵn sàng dùng mạch này như một op-amp thực sự. Một mạch op-amp đơn giản gọi là *mạch theo điện áp* (voltage follower) là một cấu hình tốt để thử trước tiên. Để làm mạch theo điện áp, hãy nối trực tiếp đầu ra của bộ khuếch đại với đầu vào đảo của nó. Điều này có nghĩa là nối cực collector và cực base của Q<sub>4</sub> với nhau, và bỏ potentiometer ”đảo”:

![](images/p279_1.png)

Để ý ký hiệu tam giác của op-amp trong sơ đồ nguyên lý phía dưới. Đầu vào đảo và đầu vào không đảo lần lượt được ký hiệu bằng dấu (-) và (+), với cực ra ở đỉnh bên phải. Dây hồi tiếp nối đầu ra với đầu vào đảo được vẽ màu đỏ trong các sơ đồ trên.

Là một mạch theo điện áp, điện áp ra sẽ ”theo” điện áp vào rất sát, lệch không quá vài phần trăm volt. Đây là một mạch theo điện áp chính xác hơn nhiều so với mạch dùng một transistor collector chung (common-collector) duy nhất, được mô tả ở một thí nghiệm trước!

Một mạch op-amp phức tạp hơn được gọi là *bộ khuếch đại không đảo* (noninverting amplifier), và nó dùng một cặp resistor trong vòng hồi tiếp để ”đưa ngược” một phần điện áp ra về đầu vào đảo, khiến bộ khuếch đại cho ra một điện áp bằng một bội số nào đó của điện áp tại đầu vào không đảo. Nếu ta dùng hai resistor có giá trị bằng nhau (equal-value), điện áp hồi tiếp sẽ bằng 1/2 điện áp ra, khiến điện áp ra trở thành gấp đôi điện áp đặt vào đầu vào không đảo. Như vậy, ta có một bộ khuếch đại điện áp với hệ số khuếch đại chính xác là 2:

![](images/p280_1.png)

Khi thử mạch khuếch đại không đảo này, bạn có thể nhận thấy những sai lệch nhỏ giữa điện áp ra và điện áp vào. Theo giá trị các resistor hồi tiếp, hệ số khuếch đại điện áp phải đúng bằng 2. Tuy nhiên, bạn có thể nhận thấy độ lệch cỡ vài phần trăm volt giữa điện áp ra thực tế và giá trị lẽ ra phải có. Những độ lệch này là do sự không hoàn hảo của mạch khuếch đại vi sai, và có thể được giảm đáng kể nếu ta thêm nhiều tầng khuếch đại hơn để tăng hệ số khuếch đại điện áp vi sai. Tuy nhiên, một cách ta có thể tối đa hóa độ chính xác của mạch hiện có là thay đổi điện trở của R<sub>prg</sub>. Resistor này đặt điểm điều khiển của gương dòng điện phía dưới, và qua đó ảnh hưởng đến nhiều tham số hiệu năng của op-amp. Hãy thử thay bằng các giá trị điện trở khác nhau, trong khoảng từ 10 kΩ đến 1 MΩ. Đừng dùng điện trở nhỏ hơn 10 kΩ, nếu không các transistor của gương dòng điện có thể bắt đầu quá nhiệt và ”trôi” nhiệt.

Một số bộ khuếch đại thuật toán có sẵn dưới dạng đóng gói cung cấp cách để người dùng ”lập trình” tương tự cho gương dòng điện của cặp vi sai, và được gọi là op-amps *lập trình được* (programmable). Hầu hết op-amps không lập trình được, và có điểm điều khiển gương dòng điện bên trong được cố định bởi một điện trở bên trong, được tinh chỉnh tới giá trị chính xác tại nhà máy.

## 5.18 Bộ dao động âm tần

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Ba transistor NPN – khuyên dùng model 2N2222 hoặc 2N3403 (Radio Shack catalog # 276-1617 là một gói mười lăm transistor NPN, lý tưởng cho thí nghiệm này và các thí nghiệm khác)
- Hai capacitor 0.1 µF (Radio Shack catalog # 272-135 hoặc tương đương)
- Một resistor 1 MΩ
- Hai resistor 100 kΩ
- Một resistor 1 kΩ
- Các cặp resistor các loại, nhỏ hơn 100 kΩ (vd: hai cái 10 kΩ, hai cái 5 kΩ, hai cái 1 kΩ)
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)
- Bộ dò âm thanh có tai nghe

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 3, chương 4: ”Transistor lưỡng cực tiếp giáp (Bipolar Junction Transistors)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Cách lắp một mạch astable multivibrator (đa hài phi ổn) dùng transistor rời

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p282_1.png)

**HÌNH MINH HỌA**

![](images/p283_1.png)

**HƯỚNG DẪN**

Tên gọi đúng của mạch này là ”*astable multivibrator*” (đa hài phi ổn). Nó là một mạch dao động tự do (free-running) đơn giản, được định thời bởi giá trị của các resistor, capacitor, và điện áp nguồn. Đáng tiếc là dạng sóng ra của nó rất méo, không phải sóng sin cũng không phải sóng vuông. Tuy nhiên, với mục đích đơn giản là tạo ra một âm thanh, độ méo không quan trọng lắm.

Với nguồn 12 volt, resistor 100 kΩ và capacitor 0.1 µF, tần số dao động sẽ ở vùng âm tần thấp. Bạn có thể nghe tín hiệu này bằng bộ dò âm thanh với một que đo nối xuống đất và que kia nối vào một trong các cực collector của transistor. Tôi khuyên đặt một resistor 1 MΩ nối tiếp với bộ dò âm thanh để giảm thiểu cả hiệu ứng tải lên mạch lẫn độ to của tai nghe:

![](images/p283_2.png)

Bản thân multivibrator chỉ gồm hai transistor, hai resistor, và hai capacitor nối chéo (cross-connecting). Transistor thứ ba trong sơ đồ nguyên lý và hình minh họa dùng để điều khiển LED, được dùng làm bộ chỉ thị trực quan cho hoạt động của bộ dao động. Hãy dùng dây que dò nối vào cực base của bộ khuếch đại emitter chung (common-emitter) này để dò điện áp tại các phần khác nhau của mạch so với đất. Với tần số dao động thấp của mạch multivibrator này, bạn sẽ thấy LED nhấp nháy nhanh khi dây que dò được nối vào cực collector của một trong hai transistor multivibrator.

Bạn có thể nhận thấy LED không nhấp nháy khi dây que dò của nó chạm vào cực *base* của một trong hai transistor multivibrator, vậy mà bộ dò âm thanh cho biết có một điện áp dao động ở đó. Tại sao vậy? Bộ khuếch đại transistor collector chung (common-collector) của LED là một mạch theo điện áp, nghĩa là nó không khuếch đại điện áp. Vì vậy, nếu điện áp đang thử nhỏ hơn mức tối thiểu mà LED cần để sáng, nó sẽ không sáng. Vì tiếp giáp base-emitter phân cực thuận (forward-biased) của một transistor đang hoạt động chỉ sụt khoảng 0.7 volt, điện áp tại cực base của hai transistor không đủ để cấp điện cho LED. Tuy nhiên, bộ dò âm thanh, vốn nhạy phi thường, phát hiện tín hiệu điện áp thấp này một cách dễ dàng.

Cứ thoải mái thay bằng resistor giá trị thấp hơn (lower-value) vào chỗ hai resistor 100 kΩ như hình. Điều gì xảy ra với tần số dao động khi bạn làm vậy? Tôi khuyên dùng resistor ít nhất 1 kΩ để tránh dòng điện transistor quá lớn.

Một nhược điểm của nhiều mạch dao động là sự phụ thuộc vào một lượng điện áp nguồn tối thiểu. Điện áp quá thấp thì mạch ngừng dao động. Mạch này không là ngoại lệ. Bạn có thể muốn thử nghiệm với các điện áp nguồn thấp hơn và xác định điện áp tối thiểu cần thiết để dao động, cũng như trải nghiệm ảnh hưởng của thay đổi điện áp nguồn lên tần số dao động.

Một nhược điểm riêng của mạch này là sự phụ thuộc vào việc các linh kiện không khớp nhau để khởi động thành công. Để mạch bắt đầu dao động, một transistor phải bật trước transistor kia. Thường thì có đủ sự không khớp giữa các giá trị linh kiện khác nhau để điều này xảy ra, nhưng có khả năng mạch bị ”đứng” và không dao động khi mới cấp điện (power-up). Nếu điều này xảy ra, hãy thử các linh kiện khác (cùng giá trị, nhưng là chiếc khác) trong mạch.

## 5.19 Bộ khuếch đại âm thanh dùng đèn chân không

**LINH KIỆN VÀ VẬT LIỆU**

- Một đèn chân không triode kép 12AX7
- Hai transformer nguồn, hạ áp (step-down) 120VAC xuống 12VAC (Radio Shack catalog # 273-1365, 273-1352, hoặc 273-1511).
- Module chỉnh lưu cầu (Radio Shack catalog # 276-1173)
- Capacitor điện phân, ít nhất 47 µF, với điện áp làm việc ít nhất 200 volt DC.
- Mô-bin đánh lửa ô tô
- Loa âm thanh, trở kháng 8 Ω
- Hai resistor 100 kΩ
- Một capacitor 0.1 µF, 250 WVDC (Radio Shack catalog # 272-1053)
- ”Bộ nguồn AC điện áp thấp (Low-voltage)” như trình bày ở chương Thí nghiệm AC
- Một công tắc gạt, SPST (”Single-Pole, Single-Throw” – một cực, một vị trí)
- Radio, máy cassette, bàn phím nhạc, hoặc nguồn tín hiệu điện áp âm thanh khác

Bạn hỏi có thể mua đèn 12AX7 ở đâu ư? Những đèn này rất phổ biến trong các tầng ”tiền khuếch đại” (”preamplifier”) của nhiều bộ khuếch đại guitar điện chuyên nghiệp. Hãy đến bất kỳ cửa hàng nhạc cụ tốt nào và bạn sẽ thấy chúng được bán với giá phải chăng ($12 US hoặc ít hơn). Một nhà sản xuất Nga tên Sovtek sản xuất mới những đèn này, nên bạn không cần dựa vào các linh kiện ”New-Old-Stock” (NOS – hàng mới tồn kho cũ) còn sót lại từ các nhà sản xuất Mỹ đã ngừng hoạt động. Model đèn này rất phổ biến vào thời của nó, và có thể tìm thấy trong các thiết bị đo điện tử ”dùng đèn” cũ (oscilloscope, bộ dao động), nếu bạn tình cờ có được những thiết bị như vậy. Tuy nhiên, tôi rất khuyên mua đèn mới thay vì liều dùng đèn tháo từ thiết bị cổ.

Điều quan trọng là chọn capacitor điện phân có điện áp làm việc (WVDC) đủ để chịu được đầu ra của mạch nguồn của bộ khuếch đại này (khoảng 170 volt). Tôi rất khuyên chọn capacitor có điện áp định mức vượt xa điện áp hoạt động dự kiến, để chịu được các xung điện áp bất ngờ hoặc bất kỳ sự cố nào khác có thể gây áp lực lên capacitor. Tôi đã mua bộ capacitor điện phân các loại của Radio Shack (catalog # 272-802), và nó tình cờ có hai capacitor 47 µF, 250 WVDC. Nếu bạn không may mắn như vậy, bạn có thể lắp mạch này dùng năm capacitor, mỗi cái định mức 50 WVDC, để thay cho một cái 250 WVDC:

![](images/p286_1.png)

Hãy nhớ rằng tổng điện dung của mạng năm capacitor (five-capacitor) này sẽ bằng 1/5, tức 20%, giá trị của mỗi capacitor. Đồng thời, để bảo đảm các capacitor trong mạng được nạp đều, hãy chắc chắn mọi giá trị capacitor (tính bằng µF) và mọi giá trị resistor đều giống hệt nhau.

*Mô-bin đánh lửa ô tô* (automotive ignition coil) là một transformer điện áp cao (high-voltage) chuyên dụng (special-purpose) dùng trong động cơ ô tô để tạo ra hàng chục nghìn volt nhằm ”đánh lửa” bugi. Trong thí nghiệm này, nó được dùng (tôi xin nói thêm là rất khác thường!) làm transformer phối hợp trở kháng (impedance-matching) giữa đèn chân không và một loa âm thanh 8 Ω. Việc chọn ”mô-bin” cụ thể không quan trọng, miễn là nó ở tình trạng hoạt động tốt. Đây là ảnh chụp mô-bin tôi đã dùng cho thí nghiệm này:

![](images/p286_2.png)

Loa âm thanh không cần phải xa xỉ. Tôi đã dùng loa ”kệ sách” (”bookshelf”) nhỏ, loa ô tô (6”x9”), cũng như một loa stereo 3 đường tiếng (3-way) cỡ lớn (100 watt) cho thí nghiệm này, và tất cả đều hoạt động tốt. **Không được dùng tai nghe** trong bất kỳ trường hợp nào, vì mô-bin đánh lửa không cung cấp cách ly điện giữa 170 volt DC của nguồn ”plate” (anode) và loa, do đó nâng các điểm nối loa lên điện áp đó so với đất. Vì hiển nhiên việc đặt lên đầu những sợi dây có điện áp cao so với đất sẽ *rất nguy hiểm*, xin đừng dùng tai nghe!

Bạn sẽ cần một nguồn AC tần số âm thanh (audio-frequency) nào đó làm tín hiệu vào cho mạch khuếch đại này. Tôi khuyên dùng một chiếc radio nhỏ chạy pin (battery-powered) hoặc bàn phím nhạc, với một sợi cáp phù hợp cắm vào jack ”headphone” hoặc ”audio out” để đưa tín hiệu tới bộ khuếch đại của bạn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**

*Lessons In Electric Circuits*, Tập 3, chương 13: ”Đèn điện tử (Electron Tubes)”

*Lessons In Electric Circuits*, Tập 3, chương 3: ”Diode và bộ chỉnh lưu (Diodes and Rectifiers)”

*Lessons In Electric Circuits*, Tập 2, chương 9: ”Transformer (Transformers)”

**MỤC TIÊU HỌC TẬP**

- Dùng đèn chân không (triode) làm bộ khuếch đại âm thanh
- Dùng transformer ở cả chế độ hạ áp (step-down) lẫn tăng áp (step-up)
- Cách làm một bộ nguồn DC điện áp cao (high-voltage)
- Dùng transformer để phối hợp trở kháng

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p288_1.png)

![](images/p289_1.png)

**HÌNH MINH HỌA**

![](images/p290_1.png)

**HƯỚNG DẪN**

Chào mừng bạn đến với thế giới điện tử đèn chân không! Dù không hẳn là một ứng dụng của công nghệ bán dẫn (trừ bộ chỉnh lưu của nguồn), mạch này hữu ích như một phần giới thiệu về công nghệ đèn chân không, và là một ứng dụng thú vị của transformer phối hợp trở kháng (impedance-matching). Cần lưu ý rằng **việc lắp và vận hành mạch này liên quan đến điện áp gây chết người!** Bạn phải hết sức cẩn thận khi làm việc với mạch này, vì 170 volt DC có khả năng giật chết bạn!! Người mới bắt đầu nên tìm sự trợ giúp có chuyên môn (thợ điện, kỹ thuật viên điện tử, hoặc kỹ sư có kinh nghiệm) nếu định lắp bộ khuếch đại này.

**CẢNH BÁO: không chạm vào bất kỳ dây hay cực nào khi mạch khuếch đại đang có điện!** Nếu bạn buộc phải tiếp xúc với mạch ở bất kỳ điểm nào, hãy tắt công tắc nguồn ”plate” và chờ capacitor lọc xả xuống dưới 30 volt trước khi chạm vào bất kỳ phần nào của mạch. Nếu đo điện áp mạch khi đang có điện, hãy chỉ dùng một tay nếu có thể để tránh khả năng bị điện giật từ tay sang tay (arm-to-arm).

**Làm bộ nguồn điện áp cao (high-voltage)**

Đèn chân không cần điện áp DC khá cao đặt giữa cực plate và cực cathode để hoạt động hiệu quả. Mặc dù có thể vận hành mạch khuếch đại mô tả trong thí nghiệm này với điện áp thấp tới 24 volt DC, công suất ra sẽ rất nhỏ và chất lượng âm thanh kém. Triode 12AX7 có định mức ”điện áp plate” (điện áp đặt giữa cực plate và cực cathode) tối đa là 330 volt, nên bộ nguồn 170 volt DC của ta được nêu ở đây nằm trong giới hạn tối đa đó một cách thoải mái. Tôi đã vận hành bộ khuếch đại này với điện áp cao tới 235 volt DC, và phát hiện rằng cả chất lượng lẫn cường độ âm thanh đều cải thiện *chút ít*, nhưng theo đánh giá của tôi thì không đủ để biện minh cho nguy hiểm thêm đối với người thí nghiệm.

Bộ nguồn thực ra có hai đầu ra công suất khác nhau: đầu ra DC ”B+” cấp nguồn cho plate, và nguồn ”filament” (sợi đốt), chỉ là 12 volt AC. Đèn cần cấp điện cho một sợi đốt nhỏ (đôi khi gọi là *heater*) để hoạt động, vì cathode phải đủ nóng để phát xạ nhiệt electron, và điều đó không xảy ra ở nhiệt độ phòng! Dùng một transformer nguồn để hạ điện gia dụng 120 volt AC xuống 12 volt AC cung cấp điện áp thấp (low-voltage) cho các sợi đốt, và một transformer khác nối theo kiểu tăng áp (step-up) đưa điện áp trở lại 120 volt. Có thể bạn đang thắc mắc, ”tại sao lại tăng điện áp trở lại 120 volt bằng một transformer khác? Tại sao không lấy thẳng từ phích ổ cắm tường để có nguồn 120 volt AC *trực tiếp*, rồi chỉnh lưu nó thành 170 volt DC?” Câu trả lời có hai phần: thứ nhất, việc cho nguồn chạy qua hai transformer tự nó giới hạn lượng dòng điện có thể đổ vào một chỗ ngắn mạch (short-circuit) vô tình ở phía plate (plate-side) của mạch khuếch đại. Thứ hai, nó cách ly về điện mạch plate khỏi hệ thống dây điện trong nhà bạn. Nếu ta chỉnh lưu điện ổ cắm tường (wall-socket) bằng một cầu diode, cả hai cực DC (+ và -) sẽ bị nâng điện áp so với kết nối nối đất an toàn của hệ thống điện trong nhà bạn, do đó làm tăng nguy cơ điện giật.

Để ý công tắc gạt nối giữa các cuộn 12-volt của hai transformer, ghi là ”Plate supply switch.” Công tắc này điều khiển nguồn cấp cho transformer tăng áp (step-up), do đó điều khiển điện áp plate cấp cho mạch khuếch đại. Tại sao không chỉ dùng công tắc nguồn chính nối với phích 120 volt? Tại sao lại có công tắc thứ hai để tắt điện áp cao DC, khi tắt một công tắc chính cũng đạt được điều tương tự? Câu trả lời nằm ở việc vận hành đèn chân không đúng cách: giống như bóng đèn sợi đốt, đèn chân không bị ”mòn” khi sợi đốt của chúng bị bật tắt nhiều lần, vì vậy có công tắc bổ sung này trong mạch cho phép bạn tắt điện áp cao DC (để an toàn khi sửa đổi hoặc điều chỉnh mạch) mà không phải tắt sợi đốt. Ngoài ra, chờ đèn đạt đến nhiệt độ hoạt động đầy đủ *trước khi* đặt điện áp plate là một thói quen tốt, và công tắc thứ hai này cho phép bạn trì hoãn việc đặt điện áp plate cho đến khi đèn có đủ thời gian đạt nhiệt độ hoạt động.

Trong khi vận hành, bạn nên có một voltmeter nối vào đầu ra ”B+” của bộ nguồn (giữa cực B+ và đất), liên tục chỉ thị điện áp nguồn. Meter này sẽ cho bạn biết khi nào capacitor lọc đã xả xuống dưới giới hạn nguy hiểm điện giật (shock-hazard) (30 volt) khi bạn tắt ”Plate supply switch” để bảo trì mạch khuếch đại.

Cực ”đất” (ground) trên đầu ra DC của mạch nguồn không cần nối với đất thực. Thay vào đó, nó chỉ là một ký hiệu cho thấy một kết nối chung với một ký hiệu cực đất tương ứng trong mạch khuếch đại. Trong mạch bạn lắp, sẽ có một đoạn dây nối hai điểm ”đất” này với nhau. Như mọi khi, việc chỉ định một số điểm chung trong mạch bằng một ký hiệu dùng chung là thông lệ chuẩn trong sơ đồ điện tử.

Bạn sẽ để ý thấy sơ đồ nguyên lý có một resistor 100 kΩ song song với capacitor lọc. Resistor này khá cần thiết, vì nó tạo cho capacitor một đường xả khi nguồn AC bị tắt. Nếu không có resistor ”xả” (”bleeder”) này trong mạch, capacitor nhiều khả năng sẽ giữ một lượng điện tích nguy hiểm trong thời gian dài sau khi ”tắt nguồn” (”power-down”), gây thêm nguy cơ điện giật cho bạn. Trong mạch tôi lắp – với capacitor 47 µF và resistor xả 100 kΩ – hằng số thời gian của mạch RC này là 4.7 giây ngắn ngủi. Nếu bạn tình cờ tìm được capacitor lọc giá trị lớn hơn (tốt để giảm thiểu tiếng ”ù” không mong muốn của nguồn trong loa), bạn sẽ cần dùng resistor xả có giá trị nhỏ hơn tương ứng, hoặc chờ lâu hơn để điện áp xả hết mỗi khi bạn tắt công tắc ”Plate supply”.

Hãy bảo đảm bộ nguồn được lắp an toàn và hoạt động tin cậy trước khi thử dùng nó cấp điện cho mạch khuếch đại. Nói chung đây là thực hành lắp mạch (circuit-building) tốt: lắp và troubleshooting (dò lỗi) bộ nguồn trước, rồi mới lắp mạch bạn định cấp điện bằng nó. Nếu bộ nguồn không hoạt động như mong đợi, thì mạch được cấp điện cũng vậy, bất kể nó được thiết kế và lắp tốt đến đâu.

**Lắp bộ khuếch đại**

Một trong những vấn đề khi lắp mạch đèn chân không ở thế kỷ 21 là *đế cắm* (sockets) cho các linh kiện này có thể khó tìm. Do tuổi thọ hạn chế của hầu hết đèn ”thu” (”receiver”) (vài năm), hầu hết thiết bị điện tử ”dùng đèn” đều dùng đế cắm để gắn đèn, để có thể dễ dàng tháo ra và thay thế. Mặc dù vẫn có thể mua đèn (ở cửa hàng nhạc cụ) tương đối dễ dàng, các đế cắm để cắm chúng vào thì hiếm hơn đáng kể – cửa hàng Radio Shack địa phương của bạn sẽ không có sẵn hàng! Vậy thì làm thế nào ta lắp mạch dùng đèn, nếu có thể không mua được đế cắm cho chúng?

Với đèn nhỏ, có thể lách vấn đề này bằng cách hàn trực tiếp các đoạn ngắn dây đồng đặc cỡ 22 (22-gauge) vào các chân của đèn, nhờ đó cho phép bạn ”cắm” đèn vào breadboard không hàn. Đây là ảnh chụp bộ khuếch đại đèn của tôi, cho thấy 12AX7 ở vị trí lật ngược (chân hướng lên (pin-side-up)). Xin bỏ qua thanh LED bargraph 10 đoạn (10-segment) ở bên trái và cụm công tắc DIP 8 vị trí (8-position) ở bên phải trong ảnh, vì đó là các linh kiện còn sót lại từ một thí nghiệm mạch digital đã lắp trước đó trên breadboard của tôi.

![](images/p292_1.png)

Một lợi ích của việc gắn đèn ở vị trí này là dễ nhận dạng chân, vì hầu hết ”sơ đồ nối chân” của đèn được vẽ nhìn từ phía dưới:

![](images/p293_1.png)

Bạn sẽ để ý thấy trên sơ đồ nguyên lý của bộ khuếch đại, cả hai phần tử triode bên trong vỏ thủy tinh của 12AX7 đều được dùng, mắc song song: plate nối với plate, grid nối với grid, và cathode nối với cathode. Điều này được làm để tối đa hóa công suất ra của đèn, nhưng không cần thiết để minh họa hoạt động cơ bản. Bạn có thể chỉ dùng một triode, cho đơn giản, nếu muốn.

Capacitor 0.1 µF trong sơ đồ nguyên lý ”ghép” nguồn tín hiệu âm thanh (radio, bàn phím nhạc, v.v.) với (các) grid của đèn, cho AC đi qua nhưng chặn DC. Resistor 100 kΩ bảo đảm điện áp DC trung bình giữa grid và cathode bằng không, và không thể ”thả nổi” lên một mức cao nào đó. Thông thường, các mạch phân cực được dùng để giữ grid hơi âm so với đất, nhưng cho mục đích này, một mạch phân cực sẽ thêm độ phức tạp nhiều hơn giá trị nó mang lại.

Khi thử mạch khuếch đại của mình, tôi đã dùng đầu ra của một máy thu radio, và sau đó là đầu ra của một đầu đĩa compact (CD), làm nguồn tín hiệu âm thanh. Dùng một dây nối dài đầu nối ”mono” sang ”phono” (”mono”-to-”phono”) cắm vào jack tai nghe của máy thu/đầu CD, và các dây jumper kẹp cá sấu nối đầu tip ”mono” của dây với các cực vào của bộ khuếch đại đèn, tôi đã có thể dễ dàng gửi cho bộ khuếch đại các tín hiệu âm thanh có biên độ khác nhau để thử hiệu năng của nó trong một dải điều kiện rộng:

![](images/p294_1.png)

Một transformer là thiết yếu ở đầu ra của mạch khuếch đại để ”phối hợp” trở kháng của đèn chân không và loa. Vì đèn chân không là linh kiện điện áp cao, dòng điện nhỏ (high-voltage, low-current), còn hầu hết loa là linh kiện điện áp thấp, dòng điện lớn (low-voltage, high-current), sự không phối hợp giữa chúng sẽ dẫn đến công suất âm thanh ra rất thấp nếu chúng được nối trực tiếp. Để phối hợp thành công nguồn điện áp cao, dòng điện nhỏ (high-voltage, low-current) với tải điện áp thấp (low-voltage), dòng điện lớn, ta phải dùng một transformer hạ áp (step-down).

Vì điện trở Thevenin của mạch đèn chân không ở mức hàng chục nghìn ohm, còn loa chỉ có trở kháng khoảng 8 ohm, ta sẽ cần một transformer có tỷ số trở kháng khoảng 10,000:1. Vì tỷ số trở kháng của transformer là *bình phương* tỷ số vòng dây (hay tỷ số điện áp) của nó, ta đang tìm một transformer có tỷ số vòng dây khoảng 100:1. Một mô-bin đánh lửa ô tô điển hình có tỷ số vòng dây xấp xỉ như vậy, và nó cũng được định mức điện áp cực cao ở cuộn điện áp cao (high-voltage), khiến nó rất phù hợp cho ứng dụng này.

Điểm xấu duy nhất của việc dùng mô-bin đánh lửa là nó không cung cấp cách ly điện giữa cuộn sơ cấp và cuộn thứ cấp, vì linh kiện này thực ra là một autotransformer (biến áp tự ngẫu), với mỗi cuộn dùng chung một cực ở một đầu. Điều này có nghĩa là dây loa sẽ ở điện áp DC cao so với đất của mạch. Chừng nào ta biết điều này, và tránh chạm vào những dây đó trong khi vận hành, sẽ không có vấn đề gì. Tuy nhiên, lý tưởng là transformer vừa cung cấp cách ly hoàn toàn vừa phối hợp trở kháng, và dây loa hoàn toàn an toàn để chạm vào khi sử dụng.

Hãy nhớ, thực hiện mọi kết nối trong mạch *khi đã tắt nguồn!* Sau khi kiểm tra các kết nối bằng mắt và bằng ohmmeter để bảo đảm mạch được lắp đúng theo sơ đồ nguyên lý, hãy cấp điện cho sợi đốt của đèn và chờ khoảng 30 giây để nó đạt nhiệt độ hoạt động. Cả hai sợi đốt sẽ phát ra ánh sáng màu cam dịu, nhìn thấy được từ cả phía trên lẫn phía dưới của đèn.

Vặn núm âm lượng của nguồn tín hiệu radio/đầu CD/bàn phím nhạc về mức tối thiểu, rồi bật công tắc nguồn plate. Voltmeter bạn đã nối giữa cực ra B+ của bộ nguồn và ”đất” sẽ ghi nhận toàn bộ điện áp (khoảng 170 volt). Bây giờ, tăng núm âm lượng trên nguồn tín hiệu và lắng nghe loa. Nếu mọi thứ đều ổn, bạn sẽ nghe rõ âm thanh đúng qua loa.

Việc troubleshooting (dò lỗi) mạch này tốt nhất là dùng bộ dò âm thanh nhạy được mô tả trong các chương DC và AC của tập Thí nghiệm này. Nối một capacitor 0.1 µF nối tiếp với mỗi dây đo để chặn DC tới bộ dò, rồi nối một dây đo xuống đất, trong khi dùng dây đo còn lại để kiểm tra tín hiệu âm thanh tại các điểm khác nhau trong mạch. Hãy dùng capacitor có điện áp định mức cao, như loại dùng ở đầu vào của mạch khuếch đại:

![](images/p295_1.png)

Dùng hai capacitor ghép thay vì chỉ một tăng thêm một mức an toàn, giúp cách ly thiết bị khỏi mọi điện áp DC (cao). Tuy nhiên, ngay cả khi không có capacitor bổ sung, transformer bên trong bộ dò cũng sẽ cung cấp đủ cách ly điện cho sự an toàn của bạn khi dùng nó để kiểm tra tín hiệu trong một mạch điện áp cao (high-voltage) như thế này, nhất là nếu bạn đã làm bộ dò bằng transformer nguồn 120 volt (thay vì transformer ”audio output”) như đã gợi ý. Hãy dùng nó để kiểm tra có tín hiệu tốt ở đầu vào, rồi tại (các) chân grid của đèn, rồi tại plate của đèn, v.v. cho đến khi tìm ra vấn đề. Vì được ghép điện dung, bộ dò cũng có thể kiểm tra tiếng ”ù” quá mức của nguồn: chạm dây đo tự do vào cực B+ của nguồn và lắng nghe tiếng ù 60 Hz lớn. Tiếng ồn này phải rất nhỏ, không được lớn. Nếu nó lớn, bộ nguồn chưa được lọc đủ, và có thể cần thêm điện dung lọc.

Sau khi kiểm tra một điểm trong mạch khuếch đại có điện áp DC lớn so với đất, các capacitor ghép trên bộ dò có thể tích một điện áp đáng kể. Để xả điện áp này, hãy chạm nhanh dây đo tự do vào dây đo đã nối đất. Sẽ nghe thấy tiếng ”bụp” trong tai nghe khi các capacitor ghép xả.

Nếu bạn muốn dùng voltmeter để kiểm tra sự có mặt của tín hiệu âm thanh, bạn có thể làm vậy, đặt nó ở thang điện áp AC nhạy. Tuy nhiên, chỉ thị bạn có được từ voltmeter không cho bạn biết gì về *chất lượng* tín hiệu, chỉ cho biết nó có mặt hay không. Hãy nhớ rằng hầu hết voltmeter AC sẽ ghi nhận một điện áp quá độ khi mới nối qua một nguồn điện áp DC, vì vậy đừng ngạc nhiên khi thấy một ”gai” (một chỉ thị điện áp mạnh, tức thời) ngay tại thời điểm que đo của meter tiếp xúc với mạch, rồi giảm nhanh về giá trị tín hiệu AC thực.

Bạn có thể ngạc nhiên thích thú trước chất lượng và độ sâu của âm thanh từ mạch khuếch đại nhỏ này, nhất là với công suất ra thấp của nó: chưa đến 1 watt công suất âm thanh. Tất nhiên, mạch này khá thô sơ và hy sinh chất lượng để đổi lấy sự đơn giản và dễ kiếm linh kiện, nhưng nó đủ để minh họa nguyên lý cơ bản của khuếch đại bằng đèn chân không. Người chơi và học viên nâng cao có thể muốn thử nghiệm với các mạng phân cực, hồi tiếp âm, các transformer ra khác nhau, các điện áp nguồn khác nhau, và thậm chí các đèn khác nhau, để có thêm công suất và/hoặc chất lượng âm thanh tốt hơn.

Đây là ảnh một mạch khuếch đại rất giống, do cặp vợ chồng (husband-and-wife) Terry và Cheryl Goetz lắp, minh họa những gì có thể làm được khi áp dụng sự cẩn thận và tay nghề vào một dự án như thế này.

![](images/p296_1.png)

## Tài liệu tham khảo

[1] Forrest M. Mims III, “Sun Photometer with Light-Emitting Diodes as Spectrally Selective Detectors”, Applied Optics, 31, 33, 6965-6967, 1992.

[2] Forrest M. Mims III,“Light Emitting Diodes” Howard W. Sams & Co., 1973, pp. 118-119.

[3] Forrest M. Mims III, Trao đổi riêng, ngày 29 tháng 2 năm 2008.
