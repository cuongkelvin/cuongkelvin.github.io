# Chương 12: MẠCH ĐO LƯỜNG AC (AC METERING CIRCUITS)

## 12.1 Voltmeter và ammeter AC

Meter movement điện cơ AC có hai kiểu bố trí cơ bản: kiểu dựa trên thiết kế movement DC, và kiểu được thiết kế riêng cho dùng với AC. Meter movement cuộn dây động nam châm vĩnh cửu (Permanent-magnet moving coil) (PMMC) sẽ không hoạt động đúng nếu nối trực tiếp với dòng điện xoay chiều, vì chiều chuyển động của kim sẽ đổi theo mỗi nửa chu kỳ (half-cycle) của AC. (Hình 12.1) Meter movement nam châm vĩnh cửu (Permanent-magnet), giống như motor nam châm vĩnh cửu (permanent-magnet), là những thiết bị có chuyển động phụ thuộc vào cực tính của điện áp đặt vào (hoặc, bạn có thể nghĩ theo chiều của dòng điện).

Để dùng một meter movement kiểu DC (DC-style) như thiết kế D’Arsonval, dòng điện xoay chiều phải được *chỉnh lưu* (rectified) thành DC. Điều này dễ thực hiện nhất bằng các linh kiện gọi là *diodes*. Ta đã thấy diode được dùng trong một mạch ví dụ minh hoạ việc tạo ra tần số hài từ một sóng sin bị méo (hoặc được chỉnh lưu). Không đi vào chi tiết diode hoạt động thế nào và tại sao, chỉ cần nhớ rằng mỗi diode hoạt động như một van một chiều (one-way) cho dòng electron: hoạt động như conductor với một cực tính và như insulator với cực tính kia. Kỳ lạ thay, đầu mũi tên trong mỗi ký hiệu diode chỉ *ngược* chiều dòng electron được phép thay vì cùng chiều như người ta có thể chờ đợi. Sắp xếp thành cầu, bốn diode sẽ

![](images/p383_1.png)

Hình 12.1: Cho AC qua meter movement D’Arsonval này làm kim rung vô ích.

dẫn AC qua meter movement theo một chiều không đổi suốt mọi phần của chu kỳ AC: (Hình 12.2)

![](images/p383_2.png)

Hình 12.2: Cho AC qua meter movement AC chỉnh lưu này sẽ lái nó theo một chiều.

Một chiến lược khác cho meter movement AC thực tế là thiết kế lại movement mà không có tính nhạy cực tính vốn có của các loại DC. Điều này có nghĩa là tránh dùng nam châm vĩnh cửu. Có lẽ thiết kế đơn giản nhất là dùng một lá sắt (vane) không bị từ hoá để làm kim chuyển động chống lại lực lò xo, lá sắt bị hút về phía một cuộn dây đứng yên được cấp bởi đại lượng AC cần đo như ở Hình 12.3.

![](images/p384_1.png)

Hình 12.3: Meter movement điện cơ kiểu lá sắt (Iron-vane).

Lực hút tĩnh điện giữa hai tấm kim loại cách nhau bởi một khe không khí là một cơ chế thay thế để tạo ra lực làm chuyển động kim (needle-moving) tỷ lệ với điện áp đặt vào. Cơ chế này hoạt động với AC tốt như với DC, hay đúng hơn, kém như nhau! Các lực liên quan rất nhỏ, nhỏ hơn nhiều so với lực hút từ giữa một cuộn dây được cấp điện và một lá sắt, và vì vậy những meter movement “tĩnh điện” này thường mỏng manh và dễ bị xáo trộn bởi chuyển động vật lý. Nhưng với một số ứng dụng AC điện áp cao (high-voltage), movement tĩnh điện là một công nghệ tinh tế. Nếu không vì điều gì khác, công nghệ này có ưu điểm là trở kháng đầu vào cực cao, nghĩa là không cần hút dòng điện từ mạch đang được kiểm tra. Ngoài ra, meter movement tĩnh điện có khả năng đo điện áp rất cao mà không cần resistor thang đo hay thiết bị bên ngoài khác.

Khi cần đổi thang (re-ranged) một meter movement nhạy để hoạt động như một voltmeter AC, có thể dùng các resistor “nhân” (multiplier) mắc nối tiếp (series-connected) và/hoặc bộ chia điện áp điện trở giống như trong thiết kế meter DC: (Hình 12.4)

Tuy nhiên, có thể dùng capacitor thay cho resistor để làm mạch chia voltmeter. Chiến lược này có ưu điểm là không tiêu tán (non-dissipative) (không tiêu thụ power thực và không sinh nhiệt): (Hình 12.5)

Nếu meter movement là tĩnh điện, và do đó vốn có bản chất điện dung, có thể nối nối tiếp một capacitor “nhân” duy nhất để cho nó thang đo điện áp lớn hơn, giống như một resistor nhân mắc nối tiếp (series-connected) cho một meter movement cuộn dây động (moving-coil) (vốn có bản chất điện trở) thang điện áp lớn hơn: (Hình 12.6)

Ống tia cathode (Cathode Ray Tube, CRT) đã nhắc tới trong chương đo lường DC rất phù hợp để đo điện áp AC, đặc biệt nếu chùm electron được quét qua lại (side-to-side) ngang màn hình

![](images/p385_1.png)

Hình 12.4: Resistor nhân (a) hoặc bộ chia điện trở (b) chia tỷ lệ thang đo của meter movement cơ bản.

![](images/p385_2.png)

Hình 12.5: Voltmeter AC với bộ chia điện dung.

![](images/p385_3.png)

Hình 12.6: Một meter movement tĩnh điện có thể dùng một bộ nhân điện dung để nhân thang đo của meter movement cơ bản..

của ống trong khi điện áp AC được đo lái chùm tia lên xuống. Với một thiết bị như vậy, có thể dễ dàng có được một biểu diễn đồ hoạ hình dạng sóng AC chứ không chỉ một số đo độ lớn. Tuy nhiên, CRT có những nhược điểm bất lợi là trọng lượng, kích thước, tiêu thụ power đáng kể và mỏng manh (vì làm bằng thuỷ tinh hút chân không). Vì những lý do này, meter movement AC điện cơ vẫn có chỗ đứng trong sử dụng thực tế.

Với một số ưu và nhược điểm của các công nghệ meter movement này đã được thảo luận, còn một yếu tố khác cực kỳ quan trọng mà người thiết kế và người dùng thiết bị đo AC cần biết. Đó là vấn đề đo RMS. Như ta đã biết, các phép đo AC thường được đặt theo thang tương đương power DC, gọi là *RMS* (**R**oot-**M**ean-**S**quare, căn bậc hai của trung bình bình phương) để có những so sánh có ý nghĩa với DC và với các dạng sóng AC khác có hình dạng khác nhau. Không công nghệ meter movement nào thảo luận cho tới giờ vốn đo giá trị RMS của một đại lượng AC. Các meter movement dựa vào chuyển động của một kim cơ khí (D’Arsonval “chỉnh lưu”, lá sắt (iron-vane) và tĩnh điện) đều có xu hướng lấy trung bình cơ học các giá trị tức thời thành một giá trị trung bình tổng thể cho dạng sóng. Giá trị trung bình này không nhất thiết giống RMS, dù nhiều lần nó bị nhầm như vậy. Giá trị trung bình và RMS so với nhau như sau cho ba hình dạng sóng phổ biến này: (Hình 12.7)

![](images/p386_1.png)

Hình 12.7: Giá trị RMS, trung bình và đỉnh-đỉnh (Peak-to-Peak) của sóng sin, sóng vuông và sóng tam giác.

Vì RMS có vẻ là loại phép đo mà hầu hết mọi người muốn có được với một thiết bị đo, và meter movement điện cơ tự nhiên cho ra số đo *trung bình* thay vì RMS, người thiết kế meter AC phải làm gì? Gian lận, tất nhiên! Thông thường người ta giả định hình dạng sóng cần đo sẽ là sin (cho tới nay là phổ biến nhất, đặc biệt với hệ thống power), rồi thang của meter movement được thay đổi theo hệ số nhân phù hợp. Với sóng sin, ta thấy RMS bằng 0.707 lần giá trị đỉnh còn trung bình bằng 0.637 lần đỉnh, nên có thể chia con số này cho con số kia để có hệ số chuyển đổi trung bình sang RMS (average-to-RMS) là 1.109:

![](images/p386_2.png)

Nói cách khác, meter movement sẽ được hiệu chuẩn để chỉ cao hơn xấp xỉ 1.11 lần so với mức nó bình thường (tự nhiên) chỉ khi không có điều chỉnh đặc biệt nào. Cần nhấn mạnh rằng “gian lận” này chỉ hoạt động tốt khi meter được dùng để đo các nguồn sóng sin thuần. Hãy để ý rằng với sóng tam giác, tỷ số giữa RMS và trung bình không giống như với sóng sin:

![](images/p387_1.png)

Với sóng vuông, giá trị RMS và trung bình giống hệt nhau! Một meter AC được hiệu chuẩn để đọc chính xác điện áp hoặc dòng điện RMS trên một sóng sin thuần sẽ *không* cho giá trị đúng khi chỉ độ lớn của bất cứ thứ gì không phải sóng sin hoàn hảo. Điều này gồm sóng tam giác, sóng vuông, hay bất kỳ loại sóng sin bị méo nào. Với việc hài trở thành một hiện tượng luôn có mặt (ever-present) trong các hệ thống power AC lớn, vấn đề đo RMS chính xác này không phải chuyện nhỏ.

Người đọc tinh ý sẽ để ý rằng tôi đã bỏ qua “movement” CRT trong phần thảo luận RMS/trung bình. Đó là vì CRT với “movement” chùm electron gần như không có trọng lượng của nó hiển thị giá trị đỉnh (hay đỉnh-đỉnh (Peak-to-Peak) nếu bạn muốn) của một dạng sóng AC thay vì giá trị trung bình hay RMS. Tuy vậy, một vấn đề tương tự nảy sinh: làm sao xác định giá trị RMS của một dạng sóng từ nó? Hệ số chuyển đổi giữa đỉnh và RMS chỉ đúng chừng nào dạng sóng thuộc gọn vào một loại hình dạng đã biết (sin, tam giác và vuông là những ví dụ duy nhất có hệ số chuyển đổi đỉnh/RMS/trung bình được cho ở đây!).

Một câu trả lời là thiết kế meter movement dựa trên chính định nghĩa của RMS: giá trị gia nhiệt hiệu dụng của một điện áp/dòng điện AC khi nó cấp điện cho một load điện trở. Giả sử nguồn AC cần đo được nối qua một resistor có giá trị đã biết, và nhiệt lượng đầu ra của resistor đó được đo bằng một thiết bị như thermocouple. Điều này sẽ cung cấp một phương tiện đo RMS trực tiếp hơn nhiều so với bất kỳ hệ số chuyển đổi nào, vì nó sẽ hoạt động với BẤT KỲ hình dạng sóng nào: (Hình 12.8)

![](images/p387_2.png)

Hình 12.8: Voltmeter RMS nhiệt đọc trực tiếp thích ứng với mọi hình dạng sóng.

Dù thiết bị trình bày ở trên khá thô sơ và sẽ gặp những vấn đề kỹ thuật riêng của nó, khái niệm được minh hoạ là rất đúng đắn. Resistor chuyển đại lượng điện áp hoặc dòng điện AC thành một đại lượng nhiệt, thực chất là bình phương các giá trị theo thời gian thực (real-time). Khối lượng của hệ thống tác động lấy trung bình các giá trị này theo nguyên lý quán tính nhiệt, rồi chính thang meter được hiệu chuẩn để cho số chỉ dựa trên căn bậc hai (square-root) của số đo nhiệt: chỉ thị Root-Mean-Square hoàn hảo, tất cả trong một thiết bị! Thực tế, một nhà sản xuất thiết bị đo lớn đã áp dụng kỹ thuật này vào dòng multimeter điện tử cầm tay cao cấp (high-end) của mình để có khả năng “RMS thực (true-RMS)”.

Hiệu chuẩn voltmeter và ammeter AC cho các thang đo toàn thang (full-scale) khác nhau gần giống như với thiết bị đo DC: các resistor “nhân” (multiplier) nối tiếp được dùng để cho movement voltmeter thang cao hơn, và các resistor “shunt” song song được dùng để cho phép movement ammeter đo dòng điện vượt quá thang tự nhiên của chúng. Tuy nhiên, ta không bị giới hạn ở các kỹ thuật này như với DC: vì có thể dùng transformer với AC, thang meter có thể được “tăng” (stepped up) hoặc “hạ” (stepped down) bằng điện từ thay vì bằng điện trở, đôi khi vượt xa mức mà resistor có thể cho phép trên thực tế. Potential Transformer (PT) và Current Transformer (CT) là các thiết bị đo chính xác được sản xuất để tạo ra các tỷ số biến đổi rất chính xác giữa cuộn sơ cấp và thứ cấp. Chúng có thể cho phép các meter movement AC nhỏ, đơn giản chỉ thị điện áp và dòng điện cực cao trong hệ thống power với độ chính xác và cách ly điện hoàn toàn (điều mà resistor nhân và resistor shunt không bao giờ làm được): (Hình 12.9)

![](images/p388_1.png)

Hình 12.9: (CT) Current transformer chia tỷ lệ dòng điện xuống. (PT) Potential transformer chia tỷ lệ điện áp xuống.

Trình bày ở đây là một bảng meter điện áp và dòng điện của một hệ thống AC ba pha (three-phase). Có thể thấy ba current transformer (CT) “donut” ở phía sau bảng. Ba ammeter AC (mỗi cái định mức độ lệch toàn thang (full-scale) 5 amp) ở mặt trước bảng chỉ dòng điện qua mỗi conductor đi qua một CT. Vì bảng này đã được tháo khỏi vận hành, không còn conductor mang dòng điện (current-carrying) nào luồn qua tâm các “donut” CT nữa: (Hình 12.10)

Vì chi phí (và thường là kích thước lớn) của transformer đo lường, chúng không được dùng để chia tỷ lệ meter AC cho bất kỳ ứng dụng nào khác ngoài điện áp cao và dòng điện lớn. Để chia tỷ lệ một movement milliamp hoặc microamp lên thang 120 volt hoặc 5 amp, người ta dùng các resistor chính xác thông thường (resistor nhân và resistor shunt), giống như với DC.

- **ÔN TẬP:**

![](images/p389_1.png)

Hình 12.10: Các current transformer hình xuyến chia tỷ lệ mức dòng điện lớn xuống để dùng với ammeter AC toàn thang (full-scale) 5 A.

- Meter movement phân cực (DC) phải dùng các linh kiện gọi là *diodes* để có thể chỉ thị các đại lượng AC.
- Meter movement điện cơ, dù là điện từ hay tĩnh điện, tự nhiên cho giá trị *trung bình* của một đại lượng AC được đo. Các thiết bị này có thể được chia thang để chỉ giá trị RMS, nhưng chỉ khi hình dạng của dạng sóng AC đã được biết chính xác từ trước!
- Cái gọi là (So-called) meter *true RMS* (RMS thực) dùng công nghệ khác để cho số chỉ biểu diễn giá trị RMS thực tế (thay vì giá trị trung bình hay đỉnh bị lệch) của một dạng sóng AC.

## 12.2 Đo tần số và pha

Một đại lượng điện quan trọng không có tương đương trong mạch DC là *tần số*. Đo tần số rất quan trọng trong nhiều ứng dụng của dòng điện xoay chiều, đặc biệt trong các hệ thống power AC được thiết kế để chạy hiệu quả ở một tần số và chỉ một tần số. Nếu AC được tạo ra bởi một alternator điện cơ, tần số sẽ tỷ lệ thuận với tốc độ trục của máy, và tần số có thể được đo đơn giản bằng cách đo tốc độ của trục. Tuy nhiên, nếu cần đo tần số ở một khoảng cách nào đó so với alternator, sẽ cần các phương tiện đo khác.

Một phương pháp đo tần số đơn giản nhưng thô sơ trong hệ thống power sử dụng nguyên lý cộng hưởng cơ học. Mọi vật thể vật lý có tính đàn hồi (tính lò xo) đều có một tần số vốn có mà nó ưa dao động. Âm thoa là một ví dụ tuyệt vời về điều này: gõ nó một lần và nó sẽ tiếp tục dao động ở một âm đặc trưng cho chiều dài của nó. Âm thoa dài hơn có tần số cộng hưởng thấp hơn: âm của chúng sẽ thấp hơn trên thang âm nhạc so với âm thoa ngắn hơn.

Hãy tưởng tượng một dãy âm thoa có kích thước tăng dần (progressively-sized) xếp cạnh nhau (side-by-side). Tất cả được gắn trên một đế chung, và đế đó được làm rung ở tần số của điện áp (hoặc dòng điện) AC được đo bằng một nam châm điện. Âm thoa nào có tần số cộng hưởng gần nhất với tần số rung đó sẽ có xu hướng rung mạnh nhất (hay kêu to nhất). Nếu các nhánh của âm thoa đủ mảnh, ta có thể thấy chuyển động tương đối của từng cái qua chiều dài vệt mờ mà ta thấy khi quan sát từng cái từ góc nhìn đầu mút (end-view). Vậy, hãy làm một tập hợp “âm thoa” từ một dải kim loại tấm cắt theo hình giống cái cào, và bạn có meter tần số *lưỡi rung* (vibrating reed): (Hình 12.11)

![](images/p390_1.png)

Hình 12.11: Sơ đồ meter tần số lưỡi rung (Vibrating reed).

Người dùng meter này quan sát đầu của tất cả các lưỡi có chiều dài không bằng nhau đó khi chúng cùng bị rung ở tần số của điện áp AC đặt vào cuộn dây. Lưỡi có tần số cộng hưởng gần nhất với AC đặt vào sẽ rung mạnh nhất, trông đại loại như Hình 12.12.

![](images/p390_2.png)

Hình 12.12: Mặt trước meter tần số lưỡi rung (Vibrating reed).

Meter lưỡi rung (Vibrating reed), hiển nhiên, không phải là thiết bị đo chính xác, nhưng chúng rất đơn giản và do đó dễ sản xuất bền chắc. Chúng thường có trên các bộ máy phát nhỏ chạy động cơ (engine-driven) để chỉnh tốc độ động cơ sao cho tần số khá gần 60 (50 ở châu Âu) Hertz.

Dù meter kiểu lưỡi (reed-type) không chính xác, nguyên lý hoạt động của chúng thì có. Thay cho cộng hưởng cơ học, ta có thể dùng cộng hưởng điện và thiết kế một meter tần số dùng một inductor và một capacitor dưới dạng một tank circuit (inductor và capacitor song song). Xem Hình 12.13. Một hoặc cả hai linh kiện được làm điều chỉnh được, và một meter được đặt trong mạch để chỉ biên độ cực đại của điện áp trên hai linh kiện. (Các) núm điều chỉnh được hiệu chuẩn để cho thấy tần số cộng hưởng ứng với bất kỳ vị trí đặt nào, và tần số được đọc từ chúng sau khi thiết bị đã được chỉnh để có số chỉ cực đại trên meter. Về cơ bản, đây là một mạch lọc có thể dò chỉnh, được điều chỉnh rồi đọc theo cách tương tự một mạch cầu (phải được cân bằng tới trạng thái “null” rồi mới đọc).

![](images/p391_1.png)

Hình 12.13: Meter tần số cộng hưởng “đạt đỉnh” khi tần số cộng hưởng L-C được chỉnh tới tần số cần đo.

Kỹ thuật này phổ biến với những người chơi vô tuyến nghiệp dư (hoặc ít nhất đã từng phổ biến trước khi có các thiết bị đo tần số kỹ thuật số rẻ tiền gọi là *counters* (bộ đếm)), đặc biệt vì nó không cần nối trực tiếp vào mạch. Miễn là inductor và/hoặc capacitor có thể bắt đủ trường ký sinh (lần lượt là từ trường hoặc điện trường) từ mạch đang kiểm tra để làm meter chỉ thị, nó sẽ hoạt động.

Trong đo tần số cũng như các loại phép đo điện khác, phương tiện đo chính xác nhất thường là những phương tiện so sánh một đại lượng chưa biết với một *chuẩn* đã biết, thiết bị cơ bản chẳng làm gì khác ngoài chỉ thị khi hai đại lượng bằng nhau. Đây là nguyên lý cơ bản đằng sau mạch cầu DC (Wheatstone) và là một nguyên lý đo lường học đúng đắn được áp dụng khắp các ngành khoa học. Nếu ta có một chuẩn tần số chính xác (một nguồn điện áp AC giữ rất chính xác ở một tần số duy nhất), thì việc đo bất kỳ tần số chưa biết nào bằng cách so sánh sẽ tương đối dễ.

Để có chuẩn tần số đó, ta quay lại với âm thoa, hay ít nhất là một biến thể hiện đại hơn của nó gọi là *quartz crystal* (tinh thể thạch anh). Thạch anh là một khoáng chất tự nhiên có một tính chất rất thú vị gọi là *piezoelectricity* (hiệu ứng áp điện). Vật liệu áp điện tạo ra một điện áp dọc theo chiều dài của chúng khi bị ứng suất vật lý, và sẽ biến dạng vật lý khi một điện áp bên ngoài được đặt dọc theo chiều dài của chúng. Trong hầu hết trường hợp, sự biến dạng này rất, rất nhỏ, nhưng nó có tồn tại.

Đá thạch anh có tính đàn hồi (tính lò xo) trong phạm vi uốn nhỏ đó mà một điện áp bên ngoài có thể tạo ra, nghĩa là nó sẽ có một tần số cộng hưởng cơ học riêng có thể thể hiện thành một tín hiệu điện áp. Nói cách khác, nếu một mảnh thạch anh bị gõ, nó sẽ “ngân” với tần số độc nhất của riêng nó, do chiều dài của mảnh quyết định, và dao động cộng hưởng đó sẽ tạo ra một điện áp tương đương giữa nhiều điểm trên mảnh thạch anh, có thể lấy ra bằng các dây gắn trên bề mặt mảnh. Theo cách thuận nghịch, mảnh thạch anh sẽ có xu hướng rung mạnh nhất khi nó được “kích” bởi một điện áp AC đặt vào ở đúng tần số, giống như các lưỡi trên meter tần số lưỡi rung (vibrating-reed).

Các mảnh đá thạch anh có thể được cắt chính xác cho tần số cộng hưởng mong muốn, và mảnh đó được gắn chắc chắn bên trong một vỏ bảo vệ với các dây kéo ra để nối với mạch điện bên ngoài. Khi được đóng gói như vậy, thiết bị thu được được gọi đơn giản là *crystal* (thạch anh) (hoặc đôi khi là “*xtal*”). Ký hiệu sơ đồ được cho ở Hình 12.14.

![](images/p392_1.png)

Hình 12.14: Ký hiệu sơ đồ của crystal (phần tử xác định tần số).

Về điện, mảnh thạch anh đó tương đương với một mạch cộng hưởng LC nối tiếp. (Hình 12.15) Tính chất điện môi của thạch anh góp thêm một phần tử điện dung vào mạch tương đương.

![](images/p392_2.png)

Hình 12.15: Mạch tương đương của tinh thể thạch anh.

“Điện dung” và “điện cảm” trình bày nối tiếp chỉ là các tương đương điện của các tính chất cộng hưởng cơ học của thạch anh: chúng không tồn tại như các linh kiện rời bên trong crystal. Điện dung trình bày song song do các đầu nối dây qua thân thạch anh điện môi (cách điện) là có thật, và nó có ảnh hưởng tới đáp ứng cộng hưởng của toàn hệ thống. Không cần thảo luận đầy đủ về động lực học crystal ở đây, nhưng điều cần hiểu về crystal là sự tương đương mạch cộng hưởng này và cách nó có thể được tận dụng trong một mạch dao động để có được một điện áp đầu ra với tần số ổn định, đã biết.

Crystal, với vai trò phần tử cộng hưởng, thường có giá trị “Q” (*quality*, phẩm chất) cao hơn nhiều so với tank circuit làm từ inductor và capacitor, chủ yếu do gần như không có điện trở ký sinh, khiến tần số cộng hưởng của chúng rất xác định và chính xác. Vì tần số cộng hưởng chỉ phụ thuộc vào tính chất vật lý của thạch anh (một chất rất ổn định về mặt cơ học), sự thay đổi tần số cộng hưởng theo thời gian của một tinh thể thạch anh là rất, rất thấp. Đây là cách đồng hồ *quartz movement* (máy thạch anh) có độ chính xác cao: nhờ một mạch dao động điện tử được ổn định bởi tác động cộng hưởng của một tinh thể thạch anh.

Tuy nhiên, với các ứng dụng phòng thí nghiệm, có thể cần độ ổn định tần số còn cao hơn. Để đạt được điều này, crystal đang xét có thể được đặt trong một môi trường ổn định nhiệt độ (thường là một lò), nhờ đó loại bỏ sai số tần số do giãn nở và co lại vì nhiệt của thạch anh.

Tuy nhiên, để có chuẩn tần số tối thượng, chưa có gì được phát hiện cho tới nay vượt qua độ chính xác của một nguyên tử đơn lẻ đang cộng hưởng. Đây là nguyên lý của cái gọi là (so-called) *atomic clock* (đồng hồ nguyên tử), dùng một nguyên tử thuỷ ngân (hoặc cesi) lơ lửng trong chân không, được năng lượng bên ngoài kích thích để cộng hưởng ở tần số độc nhất của riêng nó. Tần số thu được được phát hiện dưới dạng tín hiệu sóng vô tuyến (radio-wave) và tạo thành cơ sở cho những đồng hồ chính xác nhất mà loài người biết. Các phòng thí nghiệm chuẩn quốc gia trên khắp thế giới duy trì một vài đồng hồ siêu chính xác (hyper-accurate) này, và phát các tín hiệu tần số dựa trên dao động của những nguyên tử đó để các nhà khoa học và kỹ thuật viên dò thu và dùng cho mục đích hiệu chuẩn tần số.

Giờ ta tới phần thực tế: một khi đã có một *nguồn* tần số chính xác, làm sao ta so sánh nó với một tần số chưa biết để có được một phép đo? Một cách là dùng CRT làm thiết bị so sánh tần số (frequency-comparison). Ống tia cathode thường có phương tiện làm lệch chùm electron theo trục ngang cũng như trục dọc. Nếu dùng các tấm kim loại để làm lệch electron bằng tĩnh điện, sẽ có một cặp tấm ở bên trái và bên phải chùm tia cũng như một cặp tấm ở trên và dưới chùm tia như ở Hình 12.16.

![](images/p393_1.png)

Hình 12.16: Ống tia cathode (CRT) với các tấm lái tia dọc và ngang.

Nếu ta cho một tín hiệu AC làm lệch chùm tia lên xuống (nối nguồn điện áp AC đó vào các tấm lái tia “dọc”) và một tín hiệu AC khác làm lệch chùm tia sang trái sang phải (dùng cặp tấm lái tia kia), các hình sẽ được tạo ra trên màn hình CRT biểu thị *tỷ số* của hai tần số AC này. Các hình này được gọi là *Lissajous figures* (hình Lissajous) và là một phương tiện đo tần số bằng so sánh phổ biến trong điện tử.

Nếu hai tần số bằng nhau, ta sẽ có một hình đơn giản trên màn hình CRT, hình dạng của hình đó phụ thuộc vào độ lệch pha giữa hai tín hiệu AC. Đây là một số mẫu hình Lissajous cho hai tín hiệu sóng sin (sine-wave) cùng tần số, trình bày như chúng sẽ hiện ra trên mặt một oscilloscope (một thiết bị đo điện áp AC (voltage-measuring) dùng CRT làm “movement” của nó). Hình đầu tiên là hình Lissajous tạo bởi hai điện áp AC hoàn toàn cùng pha với nhau: (Hình 12.17)

![](images/p394_1.png)

Hình 12.17: Hình Lissajous: cùng tần số, độ lệch pha không độ.

Nếu hai điện áp AC không cùng pha với nhau, sẽ không tạo thành một đường thẳng. Thay vào đó, hình Lissajous sẽ có dạng một hình bầu dục, trở thành hình tròn hoàn hảo nếu độ lệch pha giữa hai tín hiệu đúng bằng 90<sup>o</sup>, và nếu biên độ của chúng bằng nhau: (Hình 12.18)

Cuối cùng, nếu hai tín hiệu AC ngược pha trực tiếp với nhau (lệch 180<sup>o</sup>), ta sẽ lại có một đường thẳng, chỉ khác là lần này nó sẽ được định hướng theo chiều ngược lại: (Hình 12.19)

Khi gặp các tần số tín hiệu không bằng nhau, hình Lissajous trở nên phức tạp hơn khá nhiều. Hãy xét các ví dụ sau và các tỷ số tần số dọc/ngang được cho: (Hình 12.20)

Tỷ số giữa tần số ngang và dọc càng phức tạp, hình Lissajous càng phức tạp. Hãy xét hình minh hoạ sau của tỷ số tần số 3:1 giữa ngang và dọc: (Hình 12.21)

. . . và tỷ số tần số 3:2 (ngang = 3, dọc = 2) ở Hình 12.22. Trong các trường hợp tần số của hai tín hiệu AC không đúng bằng một tỷ số đơn giản của nhau (nhưng gần), hình Lissajous sẽ có vẻ “chuyển động”, từ từ thay đổi hướng khi góc pha giữa hai dạng sóng trôi giữa 0<sup>o</sup> và 180<sup>o</sup>. Nếu hai tần số được khoá ở một tỷ số nguyên chính xác với nhau, hình Lissajous sẽ đứng yên trên

![](images/p395_1.png)

Hình 12.18: Hình Lissajous: cùng tần số, độ lệch pha 90 hoặc 270 độ.

![](images/p395_2.png)

Hình 12.19: Hình Lissajous: cùng tần số, độ lệch pha 180 độ.

![](images/p395_3.png)

Hình 12.20: Hình Lissajous: tần số ngang gấp đôi tần số dọc.

![](images/p396_1.png)

Hình 12.21: Hình Lissajous: tần số ngang gấp ba lần tần số dọc.

![](images/p396_2.png)

Hình 12.22: Hình Lissajous: tỷ số tần số ngang/dọc là 3:2.

màn hình của CRT.

Vật lý của hình Lissajous giới hạn tính hữu ích của chúng như một kỹ thuật so sánh tần số (frequency-comparison) vào những trường hợp tỷ số tần số là các giá trị nguyên đơn giản (1:1, 1:2, 1:3, 2:3, 3:4, v.v.). Bất chấp hạn chế này, hình Lissajous là một phương tiện so sánh tần số phổ biến ở bất cứ nơi nào có sẵn một chuẩn tần số (máy phát tín hiệu).

- **ÔN TẬP:**
- Một số meter tần số hoạt động theo nguyên lý cộng hưởng cơ học, chỉ thị tần số bằng dao động tương đối giữa một bộ “lưỡi” được chỉnh riêng biệt, bị rung ở tần số được đo.
- Các meter tần số khác dùng mạch cộng hưởng điện (thường là tank circuit LC) để chỉ thị tần số. Một hoặc cả hai linh kiện được làm điều chỉnh được, với một núm điều chỉnh được hiệu chuẩn chính xác, và một meter nhạy được đọc để tìm điện áp hoặc dòng điện cực đại tại điểm cộng hưởng.
- Tần số có thể được đo theo kiểu so sánh, như khi dùng CRT để tạo ra *Lissajous figures* (hình Lissajous). Các tín hiệu tần số tham chiếu có thể được tạo với độ chính xác cao bằng các mạch dao động dùng tinh thể thạch anh làm linh kiện cộng hưởng. Để có độ chính xác cực cao, có thể dùng các chuẩn tín hiệu đồng hồ nguyên tử (dựa trên tần số cộng hưởng của từng nguyên tử).

## 12.3 Đo power

Đo power trong mạch AC có thể phức tạp hơn khá nhiều so với mạch DC vì lý do đơn giản là độ lệch pha làm vấn đề phức tạp hơn việc chỉ nhân các con số điện áp với dòng điện có được bằng meter. Cái cần là một thiết bị đo có khả năng xác định tích (phép nhân) của điện áp và dòng điện *tức thời*. May mắn là movement electrodynamometer thông dụng với cuộn dây đứng yên và cuộn dây động của nó làm tốt việc này.

Đo power ba pha có thể thực hiện bằng hai movement dynamometer với một trục chung liên kết hai cuộn dây động với nhau để một kim duy nhất ghi power trên thang của meter movement. Điều này, hiển nhiên, tạo ra một cơ cấu movement khá đắt tiền và phức tạp, nhưng là một giải pháp khả thi.

Một phương pháp khéo léo để tạo ra một meter power điện tử (meter tạo ra một tín hiệu điện biểu diễn power trong hệ thống thay vì chỉ làm kim chuyển động) dựa trên hiệu ứng Hall. Hiệu ứng Hall là một hiệu ứng khác thường được E. H. Hall để ý thấy lần đầu năm 1879, theo đó một điện áp được sinh ra dọc theo bề rộng của một conductor mang dòng điện (current-carrying) đặt trong một từ trường vuông góc: (Hình 12.23)

Điện áp sinh ra qua bề rộng của conductor phẳng, hình chữ nhật tỷ lệ thuận với cả độ lớn dòng điện qua nó lẫn cường độ từ trường. Về mặt toán học, nó là tích (phép nhân) của hai biến này. Lượng “Hall Voltage” (điện áp Hall) tạo ra với bất kỳ bộ điều kiện nào cũng phụ thuộc vào loại vật liệu dùng cho conductor phẳng, hình chữ nhật. Người ta đã thấy rằng các vật liệu “semiconductor” được chế tạo đặc biệt tạo ra điện áp Hall lớn hơn so với kim loại, nên các linh kiện Hall Effect hiện đại được làm từ những vật liệu này.

![](images/p398_1.png)

Hình 12.23: Hiệu ứng Hall: điện áp tỷ lệ với dòng điện và cường độ từ trường vuông góc.

Vậy hợp lý khi nghĩ rằng nếu ta chế tạo một thiết bị dùng cảm biến hiệu ứng Hall (Hall-effect) trong đó dòng điện qua conductor được đẩy bởi điện áp AC từ một mạch bên ngoài và từ trường được thiết lập bởi một cặp cuộn dây được cấp bởi dòng điện của mạch power AC, điện áp Hall sẽ tỷ lệ thuận với tích của dòng điện và điện áp mạch. Vì không có khối lượng nào phải chuyển động (không giống movement điện cơ), thiết bị này có khả năng cho phép đo power *tức thời*: (Hình 12.24)

Điện áp đầu ra của linh kiện hiệu ứng Hall không chỉ biểu diễn power tức thời tại bất kỳ thời điểm nào, mà còn là một tín hiệu DC! Đó là vì cực tính điện áp Hall phụ thuộc vào *cả* cực tính của từ trường lẫn chiều dòng điện qua conductor. Nếu cả chiều dòng điện lẫn cực tính từ trường cùng đảo – như sẽ xảy ra mỗi nửa chu kỳ (half-cycle) của power AC – cực tính điện áp đầu ra sẽ giữ nguyên.

Nếu điện áp và dòng điện trong mạch power lệch pha 90<sup>o</sup> (power factor bằng không, nghĩa là *không* có power thực nào được cấp tới load), các đỉnh luân phiên của dòng điện qua linh kiện Hall và của từ trường sẽ không bao giờ trùng nhau: khi cái này ở đỉnh, cái kia sẽ bằng không. Tại những thời điểm đó, điện áp đầu ra Hall cũng sẽ bằng không, vì nó là tích (phép nhân) của dòng điện và cường độ từ trường. Giữa những thời điểm đó, điện áp đầu ra Hall sẽ dao động đều giữa dương và âm, tạo ra một tín hiệu tương ứng với sự hấp thụ và giải phóng power tức thời qua load điện kháng. Điện áp đầu ra DC ròng sẽ bằng không, cho thấy power thực trong mạch bằng không.

Bất kỳ độ lệch pha nào giữa điện áp và dòng điện trong mạch power nhỏ hơn 90<sup>o</sup> sẽ dẫn tới một điện áp đầu ra Hall dao động giữa dương và âm, nhưng ở phía dương lâu hơn phía âm. Do đó sẽ có một điện áp đầu ra DC ròng. Được điều hoà qua một mạch lọc thông thấp (low-pass), điện áp DC ròng này có thể được tách khỏi phần AC trộn lẫn với

![](images/p399_1.png)

Hình 12.24: Cảm biến power hiệu ứng Hall đo power tức thời.

nó, tín hiệu đầu ra cuối cùng được ghi trên một meter movement DC nhạy.

Thường thì hữu ích nếu có một meter để cộng dồn lượng power sử dụng qua một khoảng thời gian thay vì tức thời. Đầu ra của một meter như vậy có thể được đặt theo đơn vị Joule, tức tổng năng lượng tiêu thụ, vì *power* là thước đo công được thực hiện *trên* một đơn vị thời gian. Hoặc, phổ biến hơn, đầu ra của meter có thể được đặt theo đơn vị Watt-giờ (Watt-Hours).

Các phương tiện cơ khí để đo Watt-giờ (Watt-Hours) thường xoay quanh khái niệm motor: chế tạo một motor AC quay với tốc độ tỷ lệ với power tức thời trong mạch, rồi cho motor đó quay một cơ cấu đếm kiểu “đồng hồ cây số” (odometer) để giữ tổng năng lượng tiêu thụ cộng dồn. “Motor” dùng trong các meter này có rotor làm từ một đĩa nhôm mỏng, với từ trường quay được thiết lập bởi các bộ cuộn dây được cấp bởi điện áp lưới và dòng điện load, sao cho tốc độ quay của đĩa phụ thuộc vào cả điện áp lẫn dòng điện.

## 12.4 Đo chất lượng power

Trước đây với các hệ thống power AC lớn, “chất lượng power” là một khái niệm chưa ai nghe tới (unheard-of), ngoài power factor. Hầu hết mọi load đều thuộc loại “tuyến tính”, nghĩa là chúng không làm méo hình dạng sóng sin điện áp, hay gây ra dòng điện không sin (non-sinusoidal) chạy trong mạch. Điều này không còn đúng nữa. Các load được điều khiển bằng linh kiện điện tử “phi tuyến” ngày càng phổ biến cả trong gia đình lẫn công nghiệp, nghĩa là điện áp và dòng điện trong (các) hệ thống power cấp cho các load này giàu hài: những điện áp và dòng điện sóng sin lẽ ra gọn gàng, sạch sẽ đang trở nên méo nặng, điều tương đương với sự có mặt của một chuỗi vô hạn các sóng sin tần số cao (high-frequency) ở các bội số của tần số lưới power cơ bản.

Hài quá mức trong một hệ thống power AC có thể làm quá nhiệt transformer, gây ra dòng điện conductor trung tính cực cao trong hệ thống ba pha (three-phase), tạo ra “nhiễu” điện từ dưới dạng phát xạ vô tuyến có thể gây nhiễu thiết bị điện tử nhạy cảm, giảm mã lực đầu ra của motor điện, và có thể khó xác định chính xác. Với những vấn đề như vậy gây khó khăn cho hệ thống power, kỹ sư và kỹ thuật viên cần những cách để phát hiện và đo chính xác các điều kiện này.

*Power Quality* (chất lượng power) là thuật ngữ chung dùng để biểu thị mức độ một hệ thống power AC không có thành phần hài. Một meter “chất lượng power” là meter cho một dạng chỉ thị nào đó về thành phần hài.

Một cách đơn giản để kỹ thuật viên xác định chất lượng power trong hệ thống của họ mà không cần thiết bị phức tạp là so sánh số đọc điện áp giữa hai voltmeter chính xác đo cùng một điện áp hệ thống: một meter thuộc loại “lấy trung bình” (như một meter movement điện cơ) và meter kia thuộc loại “RMS thực (true-RMS)” (như một meter kỹ thuật số chất lượng cao (high-quality)). Hãy nhớ rằng meter loại “lấy trung bình” được hiệu chuẩn để thang của chúng chỉ volt RMS, *dựa trên giả định rằng điện áp AC được đo có dạng sin*. Nếu điện áp có bất kỳ hình dạng nào khác ngoài sóng sin (sinewave-shaped), meter lấy trung bình sẽ *không* ghi đúng giá trị, trong khi meter RMS thực (true-RMS) luôn ghi đúng, bất kể hình dạng sóng. Quy tắc kinh nghiệm ở đây là: chênh lệch giữa hai meter càng lớn, chất lượng power càng kém, và thành phần hài của nó càng lớn. Một hệ thống power có power chất lượng tốt phải cho số đọc điện áp bằng nhau giữa hai meter, trong phạm vi dung sai sai số định mức của hai thiết bị.

Một phép đo định tính khác về chất lượng power là phép thử bằng oscilloscope: nối một oscilloscope (CRT) với điện áp AC và quan sát hình dạng sóng. Bất cứ thứ gì không phải một sóng sin sạch đều có thể là dấu hiệu có vấn đề: (Hình 12.25)

![](images/p400_1.png)

Hình 12.25: Đây là một sóng “sin” khá xấu xí. Chắc chắn có thành phần hài ở đây!

Tuy vậy, nếu cần phân tích định lượng (những con số xác định, cụ thể), không gì thay thế được một thiết bị được thiết kế riêng cho mục đích đó. Một thiết bị như vậy được gọi là *power quality meter* (meter chất lượng power) và đôi khi được biết rõ hơn trong giới điện tử là một *spectrum analyzer* (máy phân tích phổ) tần số thấp (low-frequency). Việc thiết bị này làm là cung cấp một biểu diễn đồ hoạ trên CRT hoặc màn hình kỹ thuật số về “phổ” tần số của điện áp AC. Giống như lăng kính tách một chùm ánh sáng trắng thành các thành phần màu cấu thành của nó (bao nhiêu đỏ, cam, vàng, lục và lam trong ánh sáng đó), máy phân tích phổ tách một tín hiệu nhiều tần số (mixed-frequency) thành các tần số cấu thành của nó, và hiển thị kết quả dưới dạng một biểu đồ cột (histogram): (Hình 12.26)

![](images/p401_1.png)

Hình 12.26: Meter chất lượng power là một máy phân tích phổ tần số thấp.

Mỗi số trên thang ngang của meter này biểu diễn một hài của tần số cơ bản. Với hệ thống power Mỹ, “1” biểu diễn 60 Hz (hài bậc 1, hay *tần số cơ bản*), “3” cho 180 Hz (hài bậc 3), “5” cho 300 Hz (hài bậc 5), và cứ thế. Các hình chữ nhật đen biểu diễn độ lớn tương đối của từng thành phần hài này trong điện áp AC được đo. Một sóng sin 60 Hz thuần sẽ chỉ cho thấy một cột đen cao trên “1” mà hoàn toàn không có cột đen nào trên các vạch tần số khác của thang, vì một sóng sin thuần không có thành phần hài.

Các meter chất lượng power như thế này có lẽ nên được gọi là meter *overtone* (bội âm) thì hơn, vì chúng được thiết kế để chỉ hiển thị những tần số được biết là do hệ thống power tạo ra. Trong hệ thống power AC ba pha (three-phase) (chiếm ưu thế cho các ứng dụng power lớn), các hài bậc chẵn (even-numbered) có xu hướng bị triệt tiêu, nên các hài duy nhất có mặt với mức đáng kể là các hài bậc lẻ (odd-numbered).

Các meter như thế này rất hữu ích trong tay một kỹ thuật viên lành nghề, vì các loại load phi tuyến khác nhau có xu hướng tạo ra các “chữ ký” phổ khác nhau, có thể gợi ý cho người xử lý sự cố về nguồn gốc vấn đề. Các meter này hoạt động bằng cách lấy mẫu rất nhanh điện áp AC tại nhiều điểm khác nhau dọc theo hình dạng sóng, số hoá các điểm thông tin đó, và dùng một bộ vi xử lý (máy tính nhỏ) để thực hiện phân tích Fourier bằng số (thuật toán *Fast Fourier Transform* hay “*FFT*”) trên các điểm dữ liệu đó để có được độ lớn các tần số hài. Quá trình này không khác lắm so với những gì chương trình SPICE bảo máy tính làm khi thực hiện phân tích Fourier trên một dạng sóng điện áp hay dòng điện của mạch mô phỏng.

## 12.5 Mạch cầu AC

Như ta đã thấy với các mạch đo DC, cấu hình mạch được biết là *bridge* (cầu) có thể là một cách rất hữu ích để đo các giá trị điện trở chưa biết. Điều này cũng đúng với AC, và ta có thể áp dụng chính nguyên lý đó để đo chính xác các trở kháng chưa biết.

Để ôn lại, mạch cầu hoạt động như một cặp bộ chia điện áp hai linh kiện (two-component) nối qua cùng một điện áp nguồn, với một meter movement *null-detector* (bộ chỉ không) nối giữa chúng để chỉ trạng thái “cân bằng” tại không volt: (Hình 12.27)

![](images/p402_1.png)

Hình 12.27: Một cầu cân bằng cho thấy số đọc “null”, hay cực tiểu, trên bộ chỉ thị.

Bất kỳ resistor nào trong bốn resistor của cầu trên đều có thể là resistor có giá trị chưa biết, và giá trị của nó có thể được xác định bằng một tỷ số của ba resistor kia, vốn đã được “hiệu chuẩn”, hay có điện trở được biết ở mức chính xác. Khi cầu ở trạng thái cân bằng (điện áp bằng không như bộ chỉ không chỉ thị), tỷ số này là:

![](images/p402_2.png)

Một trong những ưu điểm của việc dùng mạch cầu để đo điện trở là điện áp của nguồn power không liên quan. Trên thực tế, điện áp nguồn càng cao, bộ chỉ không càng dễ phát hiện trạng thái mất cân bằng giữa bốn resistor, và do đó nó càng nhạy. Điện áp nguồn lớn hơn dẫn tới khả năng tăng độ chính xác phép đo. Tuy nhiên, sẽ không có sai số cơ bản nào phát sinh do điện áp nguồn power nhỏ hơn hay lớn hơn, không giống các phương pháp đo điện trở khác.

Cầu trở kháng hoạt động tương tự, chỉ khác là phương trình cân bằng là với các đại lượng *phức*, vì cả độ lớn lẫn pha trên các linh kiện của hai bộ chia đều phải bằng nhau thì bộ chỉ không mới chỉ “không”. Tất nhiên, bộ chỉ không phải là thiết bị có khả năng phát hiện điện áp AC rất nhỏ. Người ta thường dùng oscilloscope cho việc này, dù cũng có thể dùng meter movement điện cơ rất nhạy và thậm chí tai nghe (loa nhỏ) nếu tần số nguồn nằm trong dải âm thanh.

Một cách để tối đa hoá hiệu quả của tai nghe âm thanh làm bộ chỉ không là nối chúng với nguồn tín hiệu qua một transformer phối hợp trở kháng (impedance-matching). Loa tai nghe thường là thiết bị trở kháng thấp (low-impedance) (8 Ω), cần dòng điện đáng kể để lái, nên một transformer hạ áp (step-down) giúp “phối hợp” tín hiệu dòng điện nhỏ (low-current) với trở kháng của loa tai nghe. Một transformer đầu ra âm thanh làm tốt việc này: (Hình 12.28)

![](images/p403_1.png)

Hình 12.28: Tai nghe Ohm thấp (low-Ohm) “hiện đại” cần một transformer phối hợp trở kháng để dùng làm bộ chỉ không nhạy.

Dùng một bộ tai nghe trùm kín tai (loại “chụp kín” (closed-cup)), tôi đã có thể phát hiện dòng điện nhỏ hơn 0.1 µA với mạch chỉ không đơn giản này. Hiệu năng gần tương đương có được khi dùng hai transformer hạ áp (step-down) khác nhau: một transformer power nhỏ (tỷ số 120/6 volt), và một transformer đầu ra âm thanh (tỷ số trở kháng 1000:8 ohm). Với công tắc nút nhấn đặt vào để ngắt dòng điện, mạch này dùng được để phát hiện tín hiệu từ DC tới trên 2 MHz: ngay cả khi tần số nằm xa trên hoặc dưới dải âm thanh, sẽ nghe thấy một tiếng “tách” từ tai nghe mỗi lần nhấn và nhả công tắc.

Nối với một cầu điện trở, toàn bộ mạch trông như Hình 12.29. Nghe tai nghe trong khi điều chỉnh một hoặc nhiều “nhánh” resistor của cầu, trạng thái cân bằng sẽ đạt được khi tai nghe không còn phát ra tiếng “tách” (hay âm, nếu tần số nguồn power của cầu nằm trong dải âm thanh) khi tác động công tắc.

Khi mô tả các cầu AC tổng quát, nơi *trở kháng* chứ không chỉ điện trở phải ở đúng tỷ lệ để cân bằng, đôi khi sẽ hữu ích nếu vẽ các nhánh cầu tương ứng dưới dạng các linh kiện hình hộp (box-shaped), mỗi cái có một trở kháng nhất định: (Hình 12.30)

Để dạng tổng quát này của cầu AC cân bằng, tỷ số trở kháng của mỗi nhánh phải bằng nhau:

![](images/p404_1.png)

Hình 12.29: Cầu với bộ chỉ không AC nhạy.

![](images/p404_2.png)

Hình 12.30: Cầu trở kháng AC tổng quát: Z = trở kháng phức không cụ thể.

![](images/p405_1.png)

Một lần nữa, cần nhấn mạnh rằng các đại lượng trở kháng trong phương trình trên *phải* là phức, tính tới cả độ lớn lẫn góc pha. Chỉ cân bằng độ lớn trở kháng thôi là không đủ; nếu góc pha cũng không cân bằng, vẫn sẽ có điện áp trên các cực của bộ chỉ không và cầu sẽ không cân bằng.

Mạch cầu có thể được chế tạo để đo hầu như bất kỳ giá trị linh kiện nào mong muốn, dù là điện dung, điện cảm, điện trở, hay thậm chí “Q”. Như mọi khi trong các mạch đo cầu, đại lượng chưa biết luôn được “cân bằng” với một chuẩn đã biết, có được từ một linh kiện chất lượng cao (high-quality), đã hiệu chuẩn, có thể điều chỉnh giá trị cho tới khi thiết bị chỉ không chỉ thị trạng thái cân bằng. Tuỳ theo cách thiết lập cầu, giá trị của linh kiện chưa biết có thể được xác định trực tiếp từ vị trí đặt của chuẩn đã hiệu chuẩn, hoặc suy ra từ chuẩn đó qua một công thức toán học.

Vài mạch cầu đơn giản được trình bày dưới đây, một cho điện cảm (Hình 12.31) và một cho điện dung: (Hình 12.32)

![](images/p405_2.png)

Hình 12.31: Cầu đối xứng đo inductor chưa biết bằng cách so sánh với một inductor chuẩn.

Các cầu “đối xứng” đơn giản như thế này được đặt tên như vậy vì chúng thể hiện tính đối xứng (giống nhau như ảnh gương (mirror-image)) từ trái sang phải. Hai mạch cầu trình bày ở trên được cân bằng bằng cách điều chỉnh linh kiện điện kháng đã hiệu chuẩn (L<sub>s</sub> hoặc C<sub>s</sub>). Chúng được đơn giản hoá một chút so với các đối tác thực tế (real-life) của chúng, vì các mạch cầu đối xứng thực tế thường có một resistor biến đổi đã hiệu chuẩn nối tiếp hoặc song song với linh kiện điện kháng để cân bằng điện trở ký sinh trong linh kiện chưa biết. Nhưng trong thế giới giả định của các linh kiện hoàn hảo, các mạch cầu đơn giản này đủ tốt để minh hoạ khái niệm cơ bản.

Một ví dụ về việc thêm chút phức tạp để bù cho các hiệu ứng của thế giới thực (real-world) có thể thấy ở cái gọi là (so-called) *Wien bridge* (cầu Wien), dùng một trở kháng chuẩn capacitor-resistor song song để cân bằng một tổ hợp capacitor-resistor nối tiếp chưa biết. (Hình 12.33) Mọi capacitor đều có một lượng điện trở trong nào đó, dù là theo nghĩa đen hay tương đương (dưới dạng tổn hao nhiệt

![](images/p406_1.png)

Hình 12.32: Cầu đối xứng đo capacitor chưa biết bằng cách so sánh với một capacitor chuẩn.

điện môi), vốn có xu hướng làm hỏng bản chất thuần điện kháng lẽ ra hoàn hảo của chúng. Điện trở trong này có thể đáng quan tâm để đo, nên cầu Wien cố làm điều đó bằng cách cung cấp một trở kháng cân bằng cũng không “thuần”:

![](images/p406_2.png)

Hình 12.33: Cầu Wien đo cả thành phần điện dung C<sub>x</sub> lẫn thành phần điện trở R<sub>x</sub> của capacitor “thực”.

Vì có hai linh kiện chuẩn cần điều chỉnh (một resistor và một capacitor), cầu này sẽ mất nhiều thời gian hơn một chút để cân bằng so với các cầu khác ta đã thấy cho tới giờ. Tác dụng kết hợp của R<sub>s</sub> và C<sub>s</sub> là thay đổi độ lớn và góc pha cho tới khi cầu đạt trạng thái cân bằng. Một khi đạt cân bằng, vị trí đặt của R<sub>s</sub> và C<sub>s</sub> có thể được đọc từ các núm đã hiệu chuẩn của chúng, trở kháng song song của hai linh kiện được xác định bằng toán học, và điện dung và điện trở chưa biết được xác định bằng toán học từ phương trình cân bằng (Z<sub>1</sub>/Z<sub>2</sub> = Z<sub>3</sub>/Z<sub>4</sub>).

Trong hoạt động của cầu Wien, người ta giả định capacitor chuẩn có điện trở trong không đáng kể, hoặc ít nhất điện trở đó đã được biết để có thể đưa vào phương trình cân bằng. Cầu Wien hữu ích để xác định giá trị của các thiết kế capacitor “tổn hao” như capacitor điện phân, nơi điện trở trong tương đối cao. Chúng cũng được dùng làm meter tần số, vì sự cân bằng của cầu phụ thuộc tần số (frequency-dependent). Khi dùng theo cách này, các capacitor được làm cố định (và thường có giá trị bằng nhau) còn hai resistor trên được làm biến đổi và được điều chỉnh bằng cùng một núm.

Một biến thể thú vị của chủ đề này có ở mạch cầu tiếp theo, dùng để đo chính xác điện cảm.

![](images/p407_1.png)

Hình 12.34: Cầu Maxwell-Wien đo một inductor theo một capacitor chuẩn.

Mạch cầu khéo léo này được biết là *Maxwell-Wien bridge* (cầu Maxwell-Wien) (đôi khi được gọi đơn giản là *Maxwell bridge* (cầu Maxwell)), và được dùng để đo điện cảm chưa biết theo điện trở và điện dung đã hiệu chuẩn. (Hình 12.34) Inductor cấp hiệu chuẩn (Calibration-grade) khó sản xuất hơn capacitor có độ chính xác tương tự, nên việc dùng một cầu điện cảm “đối xứng” đơn giản không phải lúc nào cũng thực tế. Vì độ lệch pha của inductor và capacitor hoàn toàn ngược nhau, một trở kháng điện dung có thể cân bằng một trở kháng điện cảm nếu chúng nằm ở các nhánh đối diện của cầu, như ở đây.

Một ưu điểm khác của việc dùng cầu Maxwell để đo điện cảm thay vì cầu điện cảm đối xứng là loại bỏ được sai số đo do hỗ cảm giữa hai inductor. Từ trường có thể khó che chắn, và ngay cả một lượng ghép nhỏ giữa các cuộn dây trong một cầu cũng có thể gây ra sai số đáng kể trong một số điều kiện. Không có inductor thứ hai để tương tác trong cầu Maxwell, vấn đề này được loại bỏ.

Để vận hành dễ nhất, capacitor chuẩn (C<sub>s</sub>) và resistor song song với nó (R<sub>s</sub>) được làm biến đổi, và cả hai phải được điều chỉnh để đạt cân bằng. Tuy nhiên, có thể làm cầu hoạt động nếu capacitor cố định (không biến đổi (non-variable)) và nhiều hơn một resistor được làm biến đổi (ít nhất là resistor song song với capacitor, và một trong hai resistor kia). Tuy nhiên, trong cấu hình sau, cần nhiều lần điều chỉnh thử và sai (trial-and-error) hơn để đạt cân bằng, vì các resistor biến đổi khác nhau tương tác lẫn nhau khi cân bằng độ lớn và pha.

Không giống cầu Wien thông thường, sự cân bằng của cầu Maxwell-Wien không phụ thuộc vào tần số nguồn, và trong một số trường hợp cầu này có thể được làm cân bằng khi có các tần số trộn lẫn từ nguồn điện áp AC, yếu tố giới hạn là độ ổn định của inductor trên một dải tần số rộng.

Còn nhiều biến thể khác ngoài các thiết kế này, nhưng không cần thảo luận đầy đủ ở đây. Có những mạch cầu trở kháng đa dụng (General-purpose) được sản xuất, có thể chuyển sang nhiều hơn một cấu hình để linh hoạt tối đa khi sử dụng.

Một vấn đề tiềm tàng trong các mạch cầu AC nhạy là điện dung ký sinh giữa một trong hai đầu của bộ chỉ không và điện thế ground (đất). Vì điện dung có thể “dẫn” dòng điện xoay chiều bằng cách nạp và phóng điện, chúng tạo thành các đường dòng điện ký sinh tới nguồn điện áp AC, có thể ảnh hưởng tới sự cân bằng của cầu: (Hình 12.35)

![](images/p408_1.png)

Hình 12.35: Điện dung ký sinh xuống ground có thể gây ra sai số trong cầu.

Dù meter kiểu lưỡi (reed-type) không chính xác, nguyên lý hoạt động của chúng thì có. Thay cho cộng hưởng cơ học, ta có thể dùng cộng hưởng điện và thiết kế một meter tần số dùng một inductor và một capacitor dưới dạng một tank circuit (inductor và capacitor song song). Một hoặc cả hai linh kiện được làm điều chỉnh được, và một meter được đặt trong mạch để chỉ biên độ cực đại của điện áp trên hai linh kiện. (Các) núm điều chỉnh được hiệu chuẩn để cho thấy tần số cộng hưởng ứng với bất kỳ vị trí đặt nào, và tần số được đọc từ chúng sau khi thiết bị đã được chỉnh để có số chỉ cực đại trên meter. Về cơ bản, đây là một mạch lọc có thể dò chỉnh, được điều chỉnh rồi đọc theo cách tương tự một mạch cầu (phải được cân bằng tới trạng thái “null” rồi mới đọc). Vấn đề còn tệ hơn nếu nguồn điện áp AC được nối đất chắc chắn ở một đầu, khiến tổng trở kháng ký sinh cho dòng điện rò nhỏ đi nhiều và do đó mọi dòng điện rò qua các điện dung ký sinh này lớn hơn: (Hình 12.36)

![](images/p409_1.png)

Hình 12.36: Sai số do điện dung ký sinh nghiêm trọng hơn nếu một phía của nguồn AC được nối ground.

Một cách giảm mạnh hiệu ứng này là giữ bộ chỉ không ở điện thế ground, để không có điện áp AC nào giữa nó và ground, và do đó không có dòng điện qua điện dung ký sinh. Tuy nhiên, nối trực tiếp bộ chỉ không xuống ground không phải là một lựa chọn, vì nó sẽ tạo ra một đường dòng điện *trực tiếp* cho các dòng điện ký sinh, điều còn tệ hơn bất kỳ đường điện dung nào. Thay vào đó, có thể dùng một mạch chia điện áp đặc biệt gọi là *Wagner ground* hay *Wagner earth* (đất Wagner) để duy trì bộ chỉ không ở điện thế ground mà không cần nối trực tiếp bộ chỉ không. (Hình 12.37)

Mạch Wagner earth chẳng là gì khác ngoài một bộ chia điện áp, được thiết kế để có tỷ số điện áp và độ lệch pha như mỗi phía của cầu. Vì điểm giữa của bộ chia Wagner được nối ground trực tiếp, bất kỳ mạch chia nào khác (kể cả một trong hai phía của cầu) có cùng tỷ lệ điện áp và pha như bộ chia Wagner, và được cấp bởi cùng nguồn điện áp AC, cũng sẽ ở điện thế ground. Do đó, bộ chia Wagner earth buộc bộ chỉ không ở điện thế ground, mà không cần nối trực tiếp giữa bộ chỉ không và ground.

Thường có một biện pháp trong kết nối bộ chỉ không để xác nhận vị trí đặt đúng của mạch chia Wagner earth: một công tắc hai vị trí (two-position), (Hình 12.38) để một đầu của bộ chỉ không có thể được nối với cầu hoặc với Wagner earth. Khi bộ chỉ không ghi tín hiệu bằng không ở cả hai vị trí công tắc, không chỉ cầu được bảo đảm cân bằng, mà bộ chỉ không cũng được bảo đảm ở điện thế bằng không so với

![](images/p410_1.png)

Hình 12.37: Wagner ground cho nguồn AC giảm thiểu ảnh hưởng của điện dung ký sinh xuống ground lên cầu.

ground, nhờ đó loại bỏ mọi sai số do dòng điện rò qua các điện dung ký sinh từ bộ chỉ không xuống ground (detector-to-ground):

- **ÔN TẬP:**
- Mạch cầu AC hoạt động theo cùng nguyên lý cơ bản như mạch cầu DC: một tỷ số trở kháng (thay vì điện trở) cân bằng sẽ dẫn tới trạng thái “cân bằng” như thiết bị chỉ không (null-detector) chỉ thị.
- Bộ chỉ không cho cầu AC có thể là meter movement điện cơ nhạy, oscilloscope (CRT), tai nghe (có khuếch đại hoặc không), hay bất kỳ thiết bị nào khác có khả năng ghi nhận các mức điện áp AC rất nhỏ. Giống như bộ chỉ không DC, điểm duy nhất cần độ chính xác hiệu chuẩn của nó là tại không.
- Mạch cầu AC có thể thuộc loại “đối xứng”, trong đó một trở kháng chưa biết được cân bằng bởi một trở kháng chuẩn cùng loại ở cùng phía (trên hoặc dưới) của cầu. Hoặc chúng có thể “không đối xứng”, dùng trở kháng song song để cân bằng trở kháng nối tiếp, hay thậm chí điện dung cân bằng điện cảm.
- Mạch cầu AC thường có nhiều hơn một nút điều chỉnh, vì cả độ lớn trở kháng *lẫn* góc pha đều phải được phối hợp đúng để cân bằng.
- Một số mạch cầu trở kháng nhạy với tần số (frequency-sensitive) còn số khác thì không. Các loại nhạy với tần số (frequency-sensitive) có thể được dùng làm thiết bị đo tần số nếu mọi giá trị linh kiện đều được biết chính xác.

![](images/p411_1.png)

Hình 12.38: Vị trí công tắc gạt lên (Switch-up) cho phép điều chỉnh Wagner ground.

- *Wagner earth* hay *Wagner ground* (đất Wagner) là một mạch chia điện áp được thêm vào cầu AC để giúp giảm sai số do điện dung ký sinh ghép bộ chỉ không với ground.

## 12.6 Transducer đo lường AC

Cũng như đã có những thiết bị được chế tạo để đo một số đại lượng vật lý và truyền lại thông tin đó dưới dạng tín hiệu điện DC (thermocouple, strain gauge, đầu dò pH, v.v.), đã có những thiết bị đặc biệt được chế tạo để làm điều tương tự với AC.

Thường cần có khả năng phát hiện và truyền vị trí vật lý của các bộ phận cơ khí qua tín hiệu điện. Điều này đặc biệt đúng trong các lĩnh vực điều khiển máy công cụ tự động và robot. Một cách đơn giản và dễ dàng để làm điều này là dùng potentiometer: (Hình 12.39)

Tuy nhiên, potentiometer có những vấn đề riêng của chúng. Thứ nhất, chúng dựa vào tiếp xúc vật lý giữa “con trượt” (wiper) và dải điện trở, nghĩa là chúng chịu ảnh hưởng của mài mòn vật lý theo thời gian. Khi potentiometer mòn, đầu ra tỷ lệ theo vị trí trục của chúng ngày càng kém chắc chắn. Có thể bạn đã trải nghiệm hiệu ứng này khi chỉnh núm âm lượng trên một chiếc radio cũ: khi vặn núm, bạn có thể nghe thấy tiếng “sột soạt” phát ra từ loa. Những tiếng ồn đó là kết quả của tiếp xúc con trượt kém trong potentiometer chỉnh âm lượng.

Ngoài ra, tiếp xúc vật lý giữa con trượt và dải điện trở này tạo ra khả năng phóng hồ quang (tia lửa) giữa hai thứ khi con trượt di chuyển. Với hầu hết các mạch potentiometer, dòng điện thấp tới mức hồ quang ở con trượt không đáng kể, nhưng đó là một khả năng cần xét tới. Nếu potentiometer được vận hành trong môi trường có hơi hoặc bụi dễ cháy, khả năng

![](images/p412_1.png)

Hình 12.39: Điện áp điểm ra của potentiometer chỉ vị trí của một vật được gắn theo trục.

phóng hồ quang này đồng nghĩa với khả năng gây nổ!

Dùng AC thay vì DC, ta có thể hoàn toàn tránh được tiếp xúc trượt giữa các bộ phận nếu dùng một *variable transformer* (transformer biến đổi) thay vì potentiometer. Các thiết bị chế tạo cho mục đích này được gọi là LVDT, viết tắt của **L**inear **V**ariable **D**ifferential **T**ransformers (transformer vi sai biến đổi tuyến tính). Thiết kế của một LVDT trông như thế này: (Hình 12.40)

![](images/p412_2.png)

Hình 12.40: Đầu ra AC của linear variable differential transformer (LVDT) chỉ vị trí lõi.

Hiển nhiên, thiết bị này là một *transformer*: nó có một cuộn sơ cấp duy nhất được cấp bởi một nguồn điện áp AC bên ngoài, và hai cuộn thứ cấp nối theo kiểu nối tiếp trừ (series-bucking). Nó *variable* (biến đổi) vì lõi tự do di chuyển giữa các cuộn dây. Nó *differential* (vi sai) vì cách nối hai cuộn thứ cấp. Việc được bố trí để chống lại nhau (lệch pha 180<sup>o</sup>) có nghĩa là đầu ra của thiết bị này sẽ là *hiệu* giữa điện áp đầu ra của hai cuộn thứ cấp. Khi lõi ở chính giữa và cả hai cuộn dây xuất ra cùng điện áp, kết quả ròng tại các cực đầu ra sẽ là không volt. Nó được gọi là *linear* (tuyến tính) vì lõi chuyển động tự do theo đường thẳng (straight-line).

Điện áp AC đầu ra của LVDT chỉ vị trí của lõi di động. Không volt có nghĩa là lõi ở chính giữa. Lõi càng xa vị trí giữa, phần trăm điện áp đầu vào (“kích thích”) thấy ở đầu ra càng lớn. Pha của điện áp đầu ra so với điện áp kích thích chỉ lõi lệch về phía nào so với chính giữa.

Ưu điểm chính của LVDT so với potentiometer trong cảm biến vị trí là không có tiếp xúc vật lý giữa phần chuyển động và phần đứng yên. Lõi không chạm vào các cuộn dây, mà trượt ra vào trong một ống không dẫn điện. Do đó, LVDT không bị “mòn” như potentiometer, cũng không có khả năng tạo hồ quang.

Điện áp kích thích LVDT thường là 10 volt RMS hoặc thấp hơn, ở các tần số từ tần số lưới power tới dải âm thanh cao (20 kHz). Một nhược điểm tiềm tàng của LVDT là thời gian đáp ứng của nó, chủ yếu phụ thuộc vào tần số của nguồn điện áp AC. Nếu muốn thời gian đáp ứng rất nhanh, tần số phải cao hơn để cho các mạch cảm biến điện áp (voltage-sensing) đủ số chu kỳ AC để xác định mức điện áp khi lõi di chuyển. Để minh hoạ vấn đề tiềm tàng ở đây, hãy tưởng tượng kịch bản phóng đại này: một LVDT được cấp bởi nguồn điện áp 60 Hz, với lõi được di chuyển ra vào hàng trăm lần mỗi giây. Đầu ra của LVDT này thậm chí sẽ không trông giống sóng sin vì lõi sẽ di chuyển hết phạm vi chuyển động của nó trước khi điện áp nguồn AC kịp hoàn thành một chu kỳ! Gần như không thể xác định vị trí tức thời của lõi nếu nó di chuyển nhanh hơn điện áp nguồn tức thời.

Một biến thể của LVDT là RVDT, hay **R**otary **V**ariable **D**ifferential **T**ransformer (transformer vi sai biến đổi quay). Thiết bị này hoạt động gần như theo cùng nguyên lý, chỉ khác là lõi quay trên một trục thay vì di chuyển theo đường thẳng. RVDT có thể được chế tạo cho chuyển động giới hạn trong 360<sup>o</sup> (trọn vòng (full-circle)).

Tiếp tục với nguyên lý này, ta có cái được biết là *Synchro* hay *Selsyn*, một thiết bị được chế tạo rất giống một motor hay máy phát AC nhiều pha rotor dây quấn (wound-rotor). Rotor tự do quay trọn 360<sup>o</sup>, giống như một motor. Trên rotor là một cuộn dây duy nhất nối với một nguồn điện áp AC, rất giống cuộn sơ cấp của LVDT. Các cuộn stator thường có dạng Y ba pha (three-phase), dù cũng đã có synchro được chế tạo với nhiều hơn ba pha. (Hình 12.41) Một thiết bị có stator hai pha (two-phase) được biết là *resolver*. Resolver tạo ra các đầu ra sin và cosin chỉ vị trí trục.

Các điện áp cảm ứng trong cuộn stator từ sự kích thích AC của rotor *không* lệch pha (phase-shifted) 120<sup>o</sup> như trong một máy phát ba pha (three-phase) thực. Nếu rotor được cấp dòng điện DC thay vì AC và trục quay liên tục, thì các điện áp sẽ là ba pha (three-phase) thực sự. Nhưng đây không phải là cách synchro được thiết kế để vận hành. Thay vào đó, đây là một thiết bị *cảm biến vị trí (position-sensing)* rất giống RVDT, chỉ khác là tín hiệu đầu ra của nó xác định hơn nhiều. Với rotor được cấp AC, điện áp cuộn stator sẽ tỷ lệ về độ lớn với vị trí góc của rotor, pha lệch 0<sup>o</sup> hoặc 180<sup>o</sup>, giống như một LVDT hay RVDT thông thường. Bạn có thể coi nó như một transformer với một cuộn sơ cấp và ba cuộn thứ cấp, mỗi cuộn thứ cấp được định hướng ở một góc riêng. Khi rotor được quay chậm, lần lượt mỗi cuộn dây sẽ thẳng hàng trực tiếp với rotor, tạo ra điện áp đầy đủ, trong khi các cuộn kia tạo ra điện áp nhỏ hơn mức đầy đủ.

Synchro thường được dùng theo cặp. Với rotor của chúng nối song song và được cấp bởi cùng nguồn điện áp AC, trục của chúng sẽ khớp vị trí với độ chính xác cao: (Hình 12.42)

Các cặp “máy phát/máy thu” (transmitter/receiver) như vậy đã được dùng trên tàu thuỷ để truyền vị trí bánh lái, hoặc để truyền vị trí con quay dẫn đường qua những khoảng cách khá xa. Khác biệt duy nhất giữa “máy phát” và “máy thu” là cái nào được một lực bên ngoài quay. “Máy thu”

![](images/p414_1.png)

Hình 12.41: Synchro được quấn với một cuộn stator ba pha (three-phase), và một trường quay. Resolver có stator hai pha (two-phase).

![](images/p414_2.png)

Hình 12.42: Các trục synchro được gắn theo nhau. Quay một trục sẽ làm trục kia chuyển động.

cũng có thể dễ dàng được dùng làm “máy phát” bằng cách buộc trục của nó quay và để synchro bên trái khớp vị trí.

Nếu rotor của máy thu không được cấp điện, nó sẽ hoạt động như một bộ phát hiện sai lệch vị trí (position-error), tạo ra một điện áp AC tại rotor nếu trục lệch khác 90<sup>o</sup> hoặc 270<sup>o</sup> so với vị trí trục của máy phát. Rotor máy thu sẽ không còn tạo ra mô-men xoắn nào và do đó sẽ không còn tự động khớp vị trí với máy phát: (Hình 12.43)

![](images/p415_1.png)

Hình 12.43: Voltmeter AC ghi điện áp nếu rotor máy thu không quay lệch đúng 90 hoặc 270 độ so với rotor máy phát.

Điều này có thể được coi gần như một kiểu mạch cầu chỉ đạt cân bằng khi trục máy thu được đưa tới một trong hai vị trí (khớp) với trục máy phát.

Một ứng dụng khá khéo léo của synchro là tạo ra một thiết bị dịch pha (phase-shifting), với điều kiện stator được cấp AC ba pha (three-phase): (Hình 12.44)

![](images/p415_2.png)

Hình 12.44: Quay trọn vòng rotor sẽ dịch pha một cách trơn tru từ 0<sup>o</sup> tới tận 360<sup>o</sup> (trở về 0<sup>o</sup>).

Khi rotor của synchro được quay, cuộn rotor sẽ lần lượt thẳng hàng với từng cuộn stator, các từ trường tương ứng của chúng lệch pha (phase-shifted) 120<sup>o</sup> với nhau. Giữa các vị trí đó, các trường lệch pha (phase-shifted) này sẽ trộn lẫn để tạo ra một điện áp rotor với độ lệch nằm đâu đó giữa 0<sup>o</sup>, 120<sup>o</sup> hoặc 240<sup>o</sup>. Kết quả thực tế là một thiết bị có khả năng cung cấp một điện áp AC có pha biến đổi vô cấp (variable-phase) chỉ bằng một cú vặn núm (gắn vào trục rotor).

Synchro hay resolver có thể đo chuyển động thẳng nếu được ghép với một cơ cấu thanh răng và bánh răng (rack and pinion). Một chuyển động thẳng vài inch (hoặc cm) dẫn tới nhiều vòng quay của synchro (resolver) tạo ra một chuỗi sóng sin. *Inductosyn*® là một phiên bản tuyến tính của resolver. Nó xuất ra tín hiệu giống như resolver; dù về hình dáng thì chỉ hơi giống.

Inductosyn gồm hai phần: một cuộn dây hình rắn lượn cố định có bước 0.1 in hoặc 2 mm, và một cuộn dây di động được biết là *slider* (con trượt). (Hình 12.45) Con trượt có một cặp cuộn dây có cùng bước với cuộn dây cố định. Các cuộn dây con trượt lệch nhau một phần tư bước để chuyển động tạo ra cả sóng sin lẫn cosin. Một cuộn dây con trượt là đủ để đếm xung, nhưng không cung cấp thông tin về chiều. Các cuộn dây 2 pha (2-phase) cung cấp thông tin về chiều qua sự định pha của sóng sin và cosin. Di chuyển một bước tạo ra một chu kỳ sóng sin và cosin; nhiều bước tạo ra một chuỗi sóng.

![](images/p416_1.png)

Hình 12.45: Inductosyn: (a) cuộn dây hình rắn lượn cố định, (b) các cuộn dây 2 pha (2-phase) của con trượt di động. Phỏng theo Hình 6.16 [1]

Khi nói sóng sin và cosin được tạo ra theo hàm của chuyển động thẳng, ý ta thực ra là một sóng mang tần số cao được điều biên khi con trượt di chuyển. Phải đo hai tín hiệu AC của con trượt để xác định vị trí trong một bước, tức vị trí tinh. Con trượt đã di chuyển bao nhiêu bước? Quan hệ giữa tín hiệu sin và cosin không cho biết điều đó. Tuy nhiên, số bước (số sóng) có thể được đếm từ một điểm bắt đầu đã biết, cho ra vị trí thô. Đây là một *incremental encoder* (encoder tương đối). Nếu cần biết vị trí tuyệt đối bất kể điểm bắt đầu, một resolver phụ được ghép bánh răng cho một vòng quay trên mỗi chiều dài sẽ cho vị trí thô. Điều này tạo thành một *absolute encoder* (encoder tuyệt đối).

Một Inductosyn tuyến tính có tỷ số transformer 100:1. Hãy so sánh với tỷ số 1:1 của resolver. Vài volt AC kích thích vào một Inductosyn cho ra vài millivolt. Mức tín hiệu thấp này được chuyển sang định dạng số 12 bit (12-bit) bởi một *resolver to digital converter (RDC)* (bộ chuyển đổi resolver sang số). Có thể đạt độ phân giải 25 microinch.

Cũng có một phiên bản quay của Inductosyn có 360 bước hoa văn mỗi vòng. Khi dùng với một bộ chuyển đổi resolver sang số 12 bit (12-bit), có thể đạt độ phân giải tốt hơn 1 giây cung. Đây là một encoder tương đối. Cần đếm số bước từ một điểm bắt đầu đã biết để xác định vị trí tuyệt đối. Hoặc, một resolver có thể xác định vị trí tuyệt đối thô. [1]

Cho tới giờ, các transducer được thảo luận đều thuộc loại điện cảm. Tuy nhiên, cũng có thể chế tạo transducer hoạt động dựa trên điện dung biến đổi, AC được dùng để cảm nhận sự thay đổi điện dung và tạo ra một điện áp đầu ra biến đổi.

Hãy nhớ rằng điện dung giữa hai bề mặt dẫn điện thay đổi theo ba yếu tố chính: diện tích chồng lấn của hai bề mặt đó, khoảng cách giữa chúng, và hằng số điện môi của vật liệu ở giữa các bề mặt. Nếu hai trong ba biến này có thể được cố định (ổn định) và biến thứ ba được phép thay đổi, thì mọi phép đo điện dung giữa các bề mặt sẽ chỉ biểu thị sự thay đổi của biến thứ ba đó.

Các nhà nghiên cứu y học từ lâu đã dùng cảm biến điện dung để phát hiện những thay đổi sinh lý trong cơ thể sống. Ngay từ năm 1907, một nhà nghiên cứu người Đức tên H. Cremer đã đặt hai tấm kim loại ở hai bên một trái tim ếch đang đập và đo những thay đổi điện dung do tim lần lượt đầy máu và rỗng máu. Các phép đo tương tự đã được thực hiện trên người với các tấm kim loại đặt trên ngực và lưng, ghi lại hoạt động hô hấp và tim qua những thay đổi điện dung. Để đo điện dung hoạt động của cơ quan chính xác hơn, người ta đã đưa các đầu dò kim loại vào các cơ quan (đặc biệt là tim) ở đầu các ống thông (catheter), điện dung được đo giữa đầu dò kim loại và cơ thể đối tượng. Với tần số kích thích AC đủ cao và bộ phát hiện điện áp đủ nhạy, không chỉ hoạt động bơm mà cả *âm thanh* của tim đang hoạt động cũng có thể được diễn giải dễ dàng.

Giống như transducer điện cảm, transducer điện dung cũng có thể được chế tạo thành các thiết bị độc lập (self-contained), không giống các ví dụ sinh lý trực tiếp mô tả ở trên. Một số transducer hoạt động bằng cách làm một trong các bản capacitor di động được, theo cách làm thay đổi diện tích chồng lấn hoặc khoảng cách giữa các bản. Các transducer khác hoạt động bằng cách di chuyển một vật liệu điện môi ra vào giữa hai bản cố định: (Hình 12.46)

![](images/p417_1.png)

Hình 12.46: Transducer điện dung biến đổi thay đổi; (a) diện tích chồng lấn, (b) khoảng cách giữa các bản, (c) lượng điện môi giữa các bản.

Có thể có được transducer có độ nhạy cao hơn và miễn nhiễm tốt hơn với sự thay đổi của các biến khác bằng thiết kế vi sai, rất giống khái niệm đằng sau LVDT (Linear Variable *Differential* Transformer). Đây là vài ví dụ về transducer điện dung vi sai: (Hình 12.47)

Như bạn thấy, mọi thiết bị vi sai trình bày trong hình minh hoạ trên đều có *ba* đầu nối dây thay vì hai: một dây cho mỗi bản “đầu” và một dây cho bản “chung”. Khi điện dung giữa một trong các bản “đầu” và bản “chung” thay đổi,

![](images/p418_1.png)

Hình 12.47: Transducer điện dung vi sai thay đổi tỷ số điện dung bằng cách thay đổi: (a) diện tích chồng lấn, (b) khoảng cách giữa các bản, (c) điện môi giữa các bản.

điện dung giữa bản “đầu” kia và bản “chung” sẽ thay đổi theo chiều ngược lại. Loại transducer này rất phù hợp để triển khai trong một mạch cầu: (Hình 12.48)

![](images/p418_2.png)

Hình 12.48: Mạch đo cầu cho transducer điện dung vi sai.

Transducer điện dung cung cấp điện dung tương đối nhỏ cho mạch đo làm việc, thường trong dải *pico*farad. Vì vậy, thường cần tần số nguồn power cao (trong dải megahertz!) để giảm các dung kháng này xuống mức hợp lý. Với điện dung nhỏ mà các transducer điện dung thông thường cung cấp, điện dung ký sinh có khả năng là nguồn sai số đo lớn. Che chắn conductor tốt là *thiết yếu* cho mạch transducer điện dung tin cậy và chính xác!

Mạch cầu không phải là cách duy nhất để diễn giải hiệu quả đầu ra điện dung vi sai của một transducer như vậy, nhưng nó là một trong những cách đơn giản nhất để triển khai và hiểu. Cũng như LVDT, điện áp đầu ra của cầu tỷ lệ với độ dịch chuyển hoạt động của transducer so với vị trí giữa, và chiều lệch sẽ được chỉ thị bằng độ lệch pha. Kiểu mạch cầu này tương tự về chức năng với kiểu dùng cho strain gauge: nó không nhằm luôn ở trạng thái “cân bằng”, mà mức độ mất cân bằng biểu diễn độ lớn của đại lượng được đo.

Một phương án thay thế thú vị cho mạch cầu để diễn giải điện dung vi sai là *twin-T* (T kép). Nó cần dùng diode, những “van một chiều (one-way)” cho dòng điện đã nhắc tới ở đầu chương: (Hình 12.49)

![](images/p419_1.png)

Hình 12.49: Mạch đo “T kép (Twin-T)” cho transducer điện dung vi sai.

Mạch này có thể dễ hiểu hơn nếu được vẽ lại (re-drawn) cho giống cấu hình cầu hơn: (Hình 12.50)

![](images/p419_2.png)

Hình 12.50: Mạch đo “T kép (Twin-T)” cho transducer capacitor vi sai vẽ lại thành cầu. Đầu ra lấy trên R<sub>load</sub> .

Capacitor C<sub>1</sub> được nguồn điện áp AC nạp trong mỗi nửa chu kỳ (half-cycle) dương (dương khi đo so với điểm ground), còn C<sub>2</sub> được nạp trong mỗi nửa chu kỳ (half-cycle) âm. Trong khi một capacitor đang được nạp, capacitor kia phóng điện (với tốc độ chậm hơn lúc nạp) qua mạng ba resistor (three-resistor). Hệ quả là C<sub>1</sub> duy trì một điện áp DC dương so với ground, còn C<sub>2</sub> một điện áp DC âm so với ground.

Nếu transducer điện dung bị dịch khỏi vị trí giữa, một capacitor sẽ tăng điện dung còn capacitor kia sẽ giảm. Điều này ít ảnh hưởng tới điện áp nạp đỉnh của mỗi capacitor, vì điện trở trong đường dòng điện nạp từ nguồn tới capacitor không đáng kể, dẫn tới hằng số thời gian (τ) rất ngắn. Tuy nhiên, khi tới lúc phóng điện qua các resistor, capacitor có giá trị điện dung lớn hơn sẽ giữ điện tích lâu hơn, dẫn tới điện áp DC trung bình theo thời gian lớn hơn so với capacitor có giá trị nhỏ hơn (lesser-value).

Resistor load (R<sub>load</sub>), một đầu nối vào điểm giữa hai resistor bằng giá trị (equal-value) (R) và đầu kia nối ground, sẽ không có sụt áp DC nào nếu điện áp DC nạp của hai capacitor bằng nhau về độ lớn. Mặt khác, nếu một capacitor duy trì điện áp DC nạp lớn hơn capacitor kia do khác biệt điện dung, resistor load sẽ có sụt áp tỷ lệ với hiệu giữa các điện áp này. Do đó, điện dung vi sai được chuyển thành một điện áp DC trên resistor load.

Trên resistor load có cả điện áp AC lẫn DC, chỉ có điện áp DC là có ý nghĩa đối với khác biệt điện dung. Nếu muốn, có thể thêm một bộ lọc thông thấp (low-pass) vào đầu ra của mạch này để chặn AC, chỉ để lại tín hiệu DC cho mạch đo diễn giải: (Hình 12.51)

![](images/p420_1.png)

Hình 12.51: Thêm bộ lọc thông thấp (low-pass) vào “T kép (twin-T)” cấp DC thuần cho bộ chỉ thị đo.

Là một mạch đo cho cảm biến điện dung vi sai, cấu hình T kép (twin-T) có nhiều ưu điểm so với cấu hình cầu tiêu chuẩn. Trước hết và quan trọng nhất, độ dịch chuyển của transducer được chỉ thị bằng một điện áp DC đơn giản, chứ không phải một điện áp AC mà độ lớn *lẫn* pha phải được diễn giải để biết điện dung nào lớn hơn. Hơn nữa, với giá trị linh kiện và đầu ra nguồn power phù hợp, tín hiệu đầu ra DC này có thể đủ mạnh để lái trực tiếp một meter movement điện cơ, loại bỏ nhu cầu về mạch khuếch đại. Một ưu điểm quan trọng khác là mọi phần tử mạch quan trọng đều có một cực nối trực tiếp xuống ground: nguồn, resistor load, và cả hai capacitor đều lấy ground làm chuẩn (ground-referenced). Điều này giúp giảm thiểu tác hại của điện dung ký sinh thường gây khó khăn cho các mạch đo cầu, đồng thời loại bỏ nhu cầu về các biện pháp bù như Wagner earth.

Mạch này cũng dễ chọn linh kiện. Thông thường, một mạch đo có các diode bổ sung cho nhau cần chọn các diode “phối cặp” để có độ chính xác tốt. Với mạch này thì không! Miễn là điện áp nguồn power lớn hơn đáng kể so với độ chênh lệch sụt áp giữa hai diode, ảnh hưởng của sự không khớp là tối thiểu và góp rất ít vào sai số đo. Hơn nữa, sự thay đổi tần số nguồn có ảnh hưởng tương đối thấp tới độ lợi (bao nhiêu điện áp đầu ra được tạo ra với một lượng dịch chuyển transducer nhất định), và điện áp nguồn sóng vuông (square-wave) hoạt động tốt như sóng sin (sine-wave), tất nhiên với giả định chu kỳ làm việc (duty cycle) 50% (nửa chu kỳ (half-cycles) dương và âm bằng nhau).

Kinh nghiệm cá nhân khi dùng mạch này đã xác nhận hiệu năng ấn tượng của nó. Không chỉ dễ làm mẫu thử và kiểm tra, mà độ nhạy tương đối thấp của nó với điện dung ký sinh và điện áp đầu ra cao so với các mạch cầu truyền thống khiến nó trở thành một phương án thay thế rất vững chắc.

## 12.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).

## Tài liệu tham khảo

[1] Walt Kester, “Position and Motion Sensors”, Analog Devices. `https://www.analog.com/media/en/training-seminars/design-handbooks/Practical-Design-Techniques-Sensor-Signal/Section6.PDF`
