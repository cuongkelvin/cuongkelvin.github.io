# Chương 4: TRANSISTOR LƯỠNG CỰC TIẾP GIÁP (BIPOLAR JUNCTION TRANSISTORS)

## 4.1 Giới thiệu

Việc phát minh ra transistor lưỡng cực năm 1948 đã mở ra một cuộc cách mạng trong điện tử học. Những kỳ tích kỹ thuật trước đây cần tới các đèn chân không tương đối lớn, dễ vỡ về cơ học và ngốn nhiều power (power-hungry) bỗng trở nên khả thi với những mẩu silicon tinh thể nhỏ xíu, bền chắc về cơ học và tiết kiệm power (power-thrifty). Cuộc cách mạng này giúp thiết kế và sản xuất được các thiết bị điện tử nhẹ, rẻ mà ngày nay ta coi là đương nhiên. Hiểu cách transistor hoạt động là điều tối quan trọng đối với bất kỳ ai muốn hiểu điện tử học hiện đại.

Ý định của tôi ở đây là tập trung hết mức có thể vào chức năng và ứng dụng thực tế của transistor lưỡng cực, thay vì khám phá thế giới lượng tử của lý thuyết semiconductor. Theo ý tôi, các thảo luận về lỗ trống và electron tốt hơn nên để cho một chương khác. Ở đây tôi muốn khám phá cách *dùng* các linh kiện này, không phân tích các chi tiết bên trong sâu xa của chúng. Tôi không có ý xem nhẹ tầm quan trọng của việc hiểu vật lý semiconductor, nhưng đôi khi việc tập trung quá mức vào vật lý chất rắn (solid-state) lại cản trở việc hiểu chức năng của các linh kiện này ở cấp độ linh kiện. Tuy nhiên, khi theo cách tiếp cận này, tôi giả định rằng người đọc có một lượng kiến thức tối thiểu nhất định về semiconductor: sự khác nhau giữa semiconductor pha tạp “P” và “N”, các đặc tính chức năng của một tiếp giáp PN (diode), và ý nghĩa của các thuật ngữ “phân cực ngược” (reverse biased) và “phân cực thuận” (forward biased). Nếu các khái niệm này chưa rõ với bạn, tốt nhất hãy xem lại các chương trước trong cuốn sách này trước khi đọc tiếp chương này.

Một transistor lưỡng cực gồm một “bánh kẹp” ba lớp (three-layer) vật liệu semiconductor pha tạp (ngoại lai (extrinsic)), hoặc P-N-P như trong Hình 4.1(b) hoặc N-P-N như ở (d). Mỗi lớp tạo nên transistor có một tên riêng, và mỗi lớp có một tiếp điểm dây để nối vào mạch. Các ký hiệu sơ đồ được vẽ trong Hình 4.1(a) và (d).

![](images/p183_1.png)

Hình 4.1: Transistor BJT: (a) ký hiệu sơ đồ PNP, (b) bố trí vật lý (c) ký hiệu NPN, (d) bố trí.

Khác biệt về chức năng giữa transistor PNP và transistor NPN là cách phân cực (cực tính) đúng của các tiếp giáp khi hoạt động. Với bất kỳ trạng thái hoạt động nào, chiều dòng điện và cực tính điện áp của mỗi loại transistor đều ngược hẳn nhau.

Transistor lưỡng cực hoạt động như *bộ ổn dòng* (regulator) điều khiển bằng dòng điện (current-controlled). Nói cách khác, transistor hạn chế lượng dòng điện đi qua theo một dòng điện điều khiển nhỏ hơn. Dòng điện chính *được điều khiển* đi từ collector tới emitter, hoặc từ emitter tới collector, tuỳ theo loại transistor (lần lượt là PNP hoặc NPN). Dòng điện nhỏ *điều khiển* dòng điện chính đi từ base tới emitter, hoặc từ emitter tới base, một lần nữa tuỳ theo loại transistor (lần lượt là PNP hoặc NPN). Theo các tiêu chuẩn ký hiệu semiconductor, mũi tên luôn chỉ *ngược* chiều dòng electron. (Hình 4.2)

![](images/p184_1.png)

Hình 4.2: Dòng điện Base-Emitter nhỏ điều khiển dòng điện Collector-Emitter lớn chạy ngược mũi tên emitter.

Transistor lưỡng cực được gọi là *lưỡng* cực (*bi*polar) vì dòng electron chính qua chúng diễn ra trong *hai* loại vật liệu semiconductor: P và N, khi dòng điện chính đi từ emitter tới collector (hoặc ngược lại). Nói cách khác, hai loại hạt tải điện – electron và lỗ trống – tạo nên dòng điện chính qua transistor.

Như bạn thấy, dòng điện *điều khiển* và dòng điện *được điều khiển* luôn gộp lại với nhau qua dây emitter, và electron của chúng luôn chạy *ngược* chiều mũi tên của transistor. Đây là quy tắc đầu tiên và quan trọng nhất khi dùng transistor: mọi dòng điện phải đi đúng chiều thì linh kiện mới hoạt động như một bộ ổn dòng. Dòng điện điều khiển nhỏ thường được gọi đơn giản là *dòng điện base* (base current) vì nó là dòng điện duy nhất đi qua dây base của transistor. Ngược lại, dòng điện lớn được điều khiển được gọi là *dòng điện collector* (collector current) vì nó là dòng điện duy nhất đi qua dây collector. Dòng điện emitter là tổng của dòng điện base và dòng điện collector, tuân theo Định luật Kirchhoff về dòng điện.

Không có dòng điện qua base, transistor tắt như một công tắc hở và ngăn dòng điện qua collector. Có dòng điện base, transistor bật như một công tắc đóng và cho một lượng dòng điện tỷ lệ đi qua collector. Dòng điện collector chủ yếu bị giới hạn bởi dòng điện base, bất kể lượng điện áp sẵn có để đẩy nó. Mục tiếp theo sẽ khảo sát chi tiết hơn việc dùng transistor lưỡng cực làm phần tử chuyển mạch.

- **ÔN TẬP:**
- Transistor lưỡng cực được gọi như vậy vì dòng điện được điều khiển phải đi qua *hai* loại vật liệu semiconductor: P và N. Dòng điện gồm cả dòng electron lẫn dòng lỗ trống, ở các phần khác nhau của transistor.
- Transistor lưỡng cực có cấu trúc “bánh kẹp” semiconductor hoặc P-N-P hoặc N-P-N.
- Ba chân của transistor lưỡng cực được gọi là *Emitter*, *Base* và *Collector*.
- Transistor hoạt động như bộ ổn dòng bằng cách cho phép một dòng điện nhỏ *điều khiển* một dòng điện lớn hơn. Lượng dòng điện được phép chạy giữa collector và emitter chủ yếu được quyết định bởi lượng dòng điện chạy giữa base và emitter.
- Để transistor hoạt động đúng như một bộ ổn dòng, dòng điện điều khiển (base) và dòng điện được điều khiển (collector) phải đi đúng chiều: cộng gộp lại tại emitter và đi *ngược* chiều ký hiệu mũi tên emitter.

## 4.2 Transistor làm công tắc

Vì dòng điện collector của transistor bị giới hạn tỷ lệ theo dòng điện base, nó có thể được dùng như một loại công tắc điều khiển bằng dòng điện (current-controlled). Một dòng electron tương đối nhỏ đưa qua base của transistor có khả năng điều khiển một dòng electron lớn hơn nhiều qua collector.

Giả sử ta có một bóng đèn muốn bật và tắt bằng một công tắc. Mạch như vậy sẽ cực kỳ đơn giản như trong Hình 4.3(a).

Để minh hoạ, hãy chèn một transistor vào chỗ công tắc để cho thấy nó có thể điều khiển dòng electron qua bóng đèn như thế nào. Hãy nhớ rằng dòng điện được điều khiển qua transistor phải đi giữa collector và emitter. Vì đó là dòng điện qua bóng đèn mà ta muốn điều khiển, ta phải đặt collector và emitter của transistor vào chỗ hai tiếp điểm của công tắc. Ta cũng phải bảo đảm rằng dòng điện của bóng đèn sẽ chạy *ngược* chiều ký hiệu mũi tên emitter để bảo đảm tiếp giáp của transistor được phân cực đúng như trong Hình 4.3(b).

![](images/p185_1.png)

Hình 4.3: (a) công tắc cơ khí, (b) công tắc transistor NPN, (c) công tắc transistor PNP.

Cũng có thể chọn một transistor PNP cho việc này. Cách dùng nó được vẽ trong Hình 4.3(c).

Việc chọn giữa NPN và PNP thực ra là tuỳ ý. Điều duy nhất quan trọng là duy trì đúng chiều dòng điện để các tiếp giáp được phân cực đúng (dòng electron đi *ngược* mũi tên của ký hiệu transistor).

Trở lại với transistor NPN trong mạch ví dụ, ta cần thêm một thứ gì đó để có dòng điện base. Không có kết nối vào dây base của transistor, dòng điện base sẽ bằng không, và transistor không thể bật, dẫn tới bóng đèn luôn tắt. Hãy nhớ rằng với transistor NPN, dòng điện base phải gồm các electron chạy từ emitter tới base (ngược chiều ký hiệu mũi tên emitter, giống như dòng điện bóng đèn). Có lẽ cách đơn giản nhất là nối một công tắc giữa dây base và dây collector của transistor như trong Hình 4.4 (a).

![](images/p186_1.png)

Hình 4.4: Transistor: (a) ngắt (cutoff), đèn tắt; (b) bão hoà, đèn sáng.

Nếu công tắc mở như trong Hình 4.4 (a), dây base của transistor sẽ bị để “thả nổi” (không nối vào đâu) và sẽ không có dòng điện qua nó. Ở trạng thái này, transistor được gọi là ở trạng thái *ngắt* (cutoff). Nếu công tắc đóng như trong Hình 4.4 (b), electron sẽ có thể chạy từ emitter tới base của transistor, qua công tắc, lên phía trái của bóng đèn, trở về cực dương của pin. Dòng điện base này cho phép một dòng electron lớn hơn nhiều chạy từ emitter tới collector, nhờ đó làm sáng bóng đèn. Ở trạng thái dòng điện mạch tối đa này, transistor được gọi là *bão hoà* (saturated).

Dĩ nhiên, dùng transistor theo cách này để điều khiển bóng đèn có vẻ vô nghĩa. Rốt cuộc, ta vẫn dùng một công tắc trong mạch, phải không? Nếu ta vẫn dùng công tắc để điều khiển bóng đèn – dù chỉ là gián tiếp – thì có transistor để điều khiển dòng điện để làm gì? Sao không quay lại mạch ban đầu và dùng trực tiếp công tắc để điều khiển dòng điện bóng đèn?

Thực ra có thể nêu hai điểm ở đây. Thứ nhất, khi dùng theo cách này, các tiếp điểm công tắc chỉ cần chịu một lượng dòng điện base nhỏ cần thiết để bật transistor; bản thân transistor chịu phần lớn dòng điện của bóng đèn. Đây có thể là một ưu điểm quan trọng nếu công tắc có định mức dòng điện thấp: có thể dùng một công tắc nhỏ để điều khiển một tải dòng điện tương đối cao (high-current). Quan trọng hơn, hành vi điều khiển dòng điện (current-controlling) của transistor cho phép ta dùng một thứ hoàn toàn khác để bật hoặc tắt bóng đèn. Hãy xét Hình 4.5, trong đó một cặp pin mặt trời cung cấp 1 V để vượt qua 0.7 V<sub>BE</sub> của transistor, tạo ra dòng điện base, dòng điện này lại điều khiển bóng đèn.

Hoặc ta có thể dùng một cặp nhiệt điện (thermocouple) (nhiều cái nối tiếp) để cung cấp dòng điện base cần thiết để bật transistor như trong Hình 4.6.

Ngay cả một microphone (Hình 4.7) có đủ điện áp và dòng điện đầu ra (từ một bộ khuếch đại) cũng có thể bật transistor, miễn là đầu ra của nó được chỉnh lưu từ AC sang DC để tiếp giáp PN emitter-base bên trong transistor luôn được phân cực thuận (forward-biased):

Tới đây điều này hẳn đã khá rõ ràng: *bất kỳ* nguồn dòng điện DC đủ lớn nào cũng có thể được dùng để bật transistor, và nguồn dòng điện đó chỉ cần bằng một phần nhỏ của dòng điện cần để cấp điện cho bóng đèn. Ở đây ta thấy transistor hoạt động không chỉ như một công tắc, mà như một *bộ khuếch đại* thực sự: dùng một tín hiệu power tương đối thấp (low-power) để *điều khiển* một lượng power tương đối lớn. Lưu ý rằng power thực sự để làm sáng bóng đèn đến từ pin ở bên phải sơ đồ. Không phải là dòng điện tín hiệu nhỏ từ pin mặt trời, cặp nhiệt điện, hay microphone được biến đổi một cách thần kỳ thành một lượng power lớn hơn. Đúng hơn, các nguồn power nhỏ đó chỉ đơn giản là *điều khiển* power của pin để làm sáng bóng đèn.

![](images/p187_1.png)

Hình 4.5: Pin mặt trời đóng vai trò cảm biến ánh sáng.

![](images/p187_2.png)

Hình 4.6: Một cặp nhiệt điện đơn lẻ cung cấp dưới 40 mV. Nhiều cặp nối tiếp có thể tạo ra điện áp vượt quá 0.7 V V<sub>BE</sub> của transistor để tạo ra dòng điện base và kéo theo dòng điện collector tới bóng đèn.

![](images/p187_3.png)

Hình 4.7: Tín hiệu microphone đã khuếch đại được chỉnh lưu thành DC để phân cực base của transistor, cho ra một dòng điện collector lớn hơn.

- **ÔN TẬP:**
- Transistor có thể được dùng làm phần tử chuyển mạch để điều khiển power DC tới tải. Dòng điện được chuyển mạch (được điều khiển) đi giữa emitter và collector; dòng điện điều khiển đi giữa emitter và base.
- Khi transistor không có dòng điện qua nó, nó được gọi là ở trạng thái *ngắt* (cutoff) (hoàn toàn không dẫn).
- Khi transistor có dòng điện tối đa qua nó, nó được gọi là ở trạng thái *bão hoà* (saturation) (dẫn hoàn toàn).

## 4.3 Kiểm tra transistor bằng meter

Transistor lưỡng cực được cấu tạo từ một “bánh kẹp” semiconductor ba lớp (three-layer), hoặc PNP hoặc NPN. Vì vậy, khi được kiểm tra bằng chức năng “điện trở” hoặc “kiểm tra diode” của multimeter, transistor biểu hiện như hai diode mắc ngược đầu nhau (back-to-back) như minh hoạ trong hình dưới đây. Số đo điện trở thấp trên base với que đo đen âm (-) tương ứng với vật liệu loại N (N-type) ở base của transistor PNP. Trên ký hiệu, vật liệu loại N (N-type) được mũi tên của tiếp giáp base-emitter “chỉ” vào, chính là base trong ví dụ này. Emitter loại P (P-type) tương ứng với đầu kia của mũi tên tiếp giáp base-emitter, tức emitter. Collector rất giống emitter, và cũng là vật liệu loại P (P-type) của tiếp giáp PN.

![](images/p188_1.png)

Hình 4.8: Kiểm tra transistor PNP bằng meter: (a) B-E, B-C thuận, điện trở thấp; (b) B-E, B-C ngược, điện trở là ∞.

Ở đây tôi giả định dùng một multimeter chỉ có một chức năng thang thông mạch (điện trở) duy nhất để kiểm tra các tiếp giáp PN. Một số multimeter được trang bị hai chức năng kiểm tra thông mạch riêng biệt: điện trở và “kiểm tra diode”, mỗi chức năng có mục đích riêng. Nếu meter của bạn có chức năng “kiểm tra diode” chuyên dụng, hãy dùng chức năng đó thay vì thang “điện trở”, và meter sẽ hiển thị điện áp thuận thực tế của tiếp giáp PN chứ không chỉ cho biết nó có dẫn dòng điện hay không.

Dĩ nhiên, với transistor NPN, số đo của meter sẽ ngược hẳn lại, vì cả hai tiếp giáp PN đều quay theo chiều kia. Số đo điện trở thấp khi que đỏ (+) đặt trên base là tình trạng “ngược lại” đối với transistor NPN.

Nếu dùng multimeter có chức năng “kiểm tra diode” trong phép thử này, sẽ thấy rằng tiếp giáp emitter-base có sụt áp thuận lớn hơn một chút so với tiếp giáp collector-base. Chênh lệch điện áp thuận này là do sự khác biệt về nồng độ pha tạp giữa vùng emitter và vùng collector của transistor: emitter là một mẩu vật liệu semiconductor được pha tạp đậm hơn nhiều so với collector, khiến tiếp giáp của nó với base có sụt áp thuận cao hơn.

Biết điều này, ta có thể xác định chân nào là chân nào trên một transistor không có ký hiệu. Điều này quan trọng vì, đáng tiếc là, vỏ transistor không được tiêu chuẩn hoá. Dĩ nhiên mọi transistor lưỡng cực đều có ba chân, nhưng vị trí của ba chân trên vỏ vật lý thực tế không được sắp xếp theo một thứ tự tiêu chuẩn chung nào cả.

Giả sử một kỹ thuật viên tìm thấy một transistor lưỡng cực và tiến hành đo thông mạch bằng multimeter đặt ở chế độ “kiểm tra diode”. Đo giữa từng cặp chân và ghi lại các giá trị meter hiển thị, kỹ thuật viên thu được dữ liệu trong Hình 4.9.

![](images/p189_1.png)

  - Meter chạm chân 1 (+) và 2 (-): “OL”
  - Meter chạm chân 1 (-) và 2 (+): “OL”
  - Meter chạm chân 1 (+) và 3 (-): 0.655 V
  - Meter chạm chân 1 (-) và 3 (+): “OL”
  - Meter chạm chân 2 (+) và 3 (-): 0.621 V
  - Meter chạm chân 2 (-) và 3 (+): “OL”

Hình 4.9: Transistor lưỡng cực chưa biết. Cực nào là emitter, base và collector? Số đo Ω-meter giữa các cực.

Các tổ hợp điểm đo duy nhất cho số đo có dẫn là chân 1 và 3 (que đo đỏ trên 1 và que đo đen trên 3), và chân 2 và 3 (que đo đỏ trên 2 và que đo đen trên 3). Hai số đo này *phải* cho thấy tiếp giáp emitter-base (emitter-to-base) được phân cực thuận (0.655 volt) và tiếp giáp collector-base (collector-to-base) được phân cực thuận (0.621 volt).

Giờ ta tìm chân chung cho cả hai bộ số đo có dẫn. Đó phải là chân base của transistor, vì base là lớp duy nhất của linh kiện ba lớp (three-layer) chung cho cả hai tiếp giáp PN (emitter-base và collector-base). Trong ví dụ này, chân đó là số 3, chung cho cả hai tổ hợp điểm đo 1-3 và 2-3. Trong cả hai bộ số đo đó, que đo *đen* (-) của meter chạm chân 3, cho ta biết base của transistor này được làm từ vật liệu semiconductor loại N (N-type) (đen = âm). Vì vậy, transistor là PNP với base ở chân 3, emitter ở chân 1 và collector ở chân 2 như mô tả trong Hình 4.10.

![](images/p190_1.png)

  - E và C R cao: 1 (+) và 2 (-): “OL”
  - C và E R cao: 1 (-) và 2 (+): “OL”
  - E và B thuận: 1 (+) và 3 (-): 0.655 V
  - E và B ngược: 1 (-) và 3 (+): “OL”
  - C và B thuận: 2 (+) và 3 (-): 0.621 V
  - C và B ngược: 2 (-) và 3 (+): “OL”

Hình 4.10: Các cực BJT được xác định bằng Ω-meter.

Lưu ý rằng dây base trong ví dụ này *không* phải là chân giữa của transistor, như người ta có thể nghĩ từ model “bánh kẹp” ba lớp (three-layer) của transistor lưỡng cực. Điều này khá thường gặp, và hay làm người mới học điện tử bối rối. Cách duy nhất để chắc chắn chân nào là chân nào là kiểm tra bằng meter, hoặc tra tài liệu “datasheet” của nhà sản xuất cho mã linh kiện transistor đó.

Biết rằng transistor lưỡng cực biểu hiện như hai diode mắc ngược đầu nhau (back-to-back) khi kiểm tra bằng meter đo độ dẫn sẽ giúp nhận diện một transistor chưa biết chỉ bằng số đo của meter. Nó cũng giúp kiểm tra nhanh chức năng của transistor. Nếu kỹ thuật viên đo được thông mạch ở nhiều hơn hai hoặc ít hơn hai trong sáu tổ hợp que đo, họ sẽ biết ngay transistor bị hỏng (hoặc nó *không phải* là transistor lưỡng cực mà là thứ gì khác – một khả năng rõ ràng nếu không tra được mã linh kiện nào để nhận diện chắc chắn!). Tuy nhiên, model “hai diode” của transistor không giải thích được nó hoạt động như một linh kiện khuếch đại bằng cách nào hay tại sao.

Để minh hoạ rõ hơn nghịch lý này, hãy khảo sát một trong các mạch công tắc transistor dùng sơ đồ vật lý trong Hình 4.11 thay vì ký hiệu sơ đồ để biểu diễn transistor. Bằng cách này, hai tiếp giáp PN sẽ dễ thấy hơn.

Một mũi tên chéo màu xám (grey-colored) cho thấy chiều dòng electron qua tiếp giáp emitter-base. Phần này hợp lý, vì electron chạy từ emitter loại N (N-type) sang base loại P (P-type): tiếp giáp rõ ràng được phân cực thuận (forward-biased). Tuy nhiên, tiếp giáp base-collector lại là chuyện hoàn toàn khác. Hãy để ý mũi tên dày màu xám (grey-colored) chỉ theo chiều dòng electron (hướng lên, up-wards) từ base tới collector. Với base làm từ vật liệu loại P (P-type) và collector làm từ vật liệu loại N (N-type), chiều dòng electron này rõ ràng ngược với chiều thường gắn với một tiếp giáp PN! Một tiếp giáp PN bình thường sẽ không cho phép dòng chạy theo chiều “ngược” này, ít nhất là không mà không gây cản trở đáng kể. Tuy nhiên, một transistor bão hoà gây rất ít cản trở cho electron, suốt từ emitter tới collector, bằng chứng là bóng đèn sáng!

![](images/p191_1.png)

Hình 4.11: Một dòng điện base nhỏ chạy trong tiếp giáp base-emitter phân cực thuận cho phép một dòng điện lớn chạy qua tiếp giáp base-collector phân cực ngược.

Rõ ràng là có điều gì đó đang diễn ra ở đây mà model giải thích “hai diode” (two-diode) đơn giản của transistor lưỡng cực không giải thích được. Khi mới học về hoạt động của transistor, tôi đã thử tự tạo transistor từ hai diode mắc ngược đầu nhau (back-to-back), như trong Hình 4.12.

![](images/p191_2.png)

Hình 4.12: Một cặp diode mắc ngược đầu nhau (back-to-back) không hoạt động như một transistor!

Mạch của tôi không hoạt động, và tôi rất bối rối. Dù mô tả “hai diode” của transistor có hữu ích đến đâu cho mục đích kiểm tra, nó không giải thích được transistor hoạt động như một công tắc được điều khiển bằng cách nào.

Điều xảy ra trong transistor là thế này: phân cực ngược của tiếp giáp base-collector ngăn dòng điện collector khi transistor ở chế độ ngắt (tức là khi không có dòng điện base). Nếu tiếp giáp base-emitter được tín hiệu điều khiển phân cực thuận, tác dụng chặn bình thường (normally-blocking) của tiếp giáp base-collector bị vô hiệu hoá và dòng điện được phép đi qua collector, bất chấp việc electron đang đi “sai chiều” qua tiếp giáp PN đó. Tác dụng này phụ thuộc vào vật lý lượng tử của các tiếp giáp semiconductor, và chỉ có thể xảy ra khi hai tiếp giáp được đặt cách nhau đúng mức và nồng độ pha tạp của ba lớp được phân bổ đúng tỷ lệ. Hai diode nối tiếp không đáp ứng được các tiêu chí này; diode phía trên không bao giờ “bật” được khi nó bị phân cực ngược, bất kể bao nhiêu dòng điện đi qua diode phía dưới trong vòng dây base. Xem Transistor lưỡng cực tiếp giáp, Ch 2 để biết thêm chi tiết.

Việc nồng độ pha tạp đóng vai trò then chốt trong các khả năng đặc biệt của transistor còn được chứng minh thêm bởi thực tế là collector và emitter không thể hoán đổi cho nhau. Nếu chỉ xem transistor như hai tiếp giáp PN mắc ngược đầu nhau (back-to-back), hoặc chỉ như một “bánh kẹp” vật liệu N-P-N hay P-N-P đơn thuần, có vẻ như đầu nào của transistor cũng có thể làm collector hoặc emitter. Tuy nhiên, điều này không đúng. Nếu được nối “ngược” trong mạch, dòng điện base-collector sẽ không điều khiển được dòng điện giữa collector và emitter. Dù cả lớp emitter lẫn lớp collector của transistor lưỡng cực đều có cùng *loại* pha tạp (N hoặc P), collector và emitter chắc chắn không giống hệt nhau!

Dòng điện qua tiếp giáp emitter-base cho phép dòng điện đi qua tiếp giáp base-collector phân cực ngược (reverse-biased). Tác dụng của dòng điện base có thể được hình dung như việc “mở một cánh cổng” cho dòng điện qua collector. Cụ thể hơn, một lượng dòng điện emitter-base (emitter-to-base) bất kỳ *cho phép một lượng giới hạn* dòng điện base-collector (base-to-collector). Cứ mỗi electron đi qua tiếp giáp emitter-base rồi ra dây base, sẽ có một số lượng electron nhất định đi qua tiếp giáp base-collector, và không hơn.

Trong mục tiếp theo, tác dụng hạn dòng (current-limiting) này của transistor sẽ được khảo sát chi tiết hơn.

- **ÔN TẬP:**
- Khi kiểm tra bằng multimeter ở chế độ “điện trở” hoặc “kiểm tra diode”, transistor biểu hiện như hai tiếp giáp PN (diode) mắc ngược đầu nhau (back-to-back).
- Tiếp giáp PN emitter-base có sụt áp thuận lớn hơn một chút so với tiếp giáp PN collector-base, vì lớp semiconductor emitter được pha tạp đậm hơn.
- Tiếp giáp base-collector phân cực ngược (reverse-biased) bình thường chặn mọi dòng điện đi qua transistor giữa emitter và collector. Tuy nhiên, tiếp giáp đó bắt đầu dẫn nếu có dòng điện được kéo qua dây base. Dòng điện base có thể được hình dung như việc “mở một cánh cổng” cho một lượng dòng điện nhất định, có giới hạn, đi qua collector.

## 4.4 Hoạt động ở chế độ tích cực (Active mode)

Khi transistor ở trạng thái tắt hoàn toàn (fully-off) (như một công tắc hở), nó được gọi là ở trạng thái *ngắt* (cutoff). Ngược lại, khi nó dẫn hoàn toàn giữa emitter và collector (cho đi qua collector nhiều dòng điện nhất mà nguồn cấp collector và tải cho phép), nó được gọi là *bão hoà* (saturated). Đây là hai chế độ hoạt động đã được khảo sát cho tới giờ khi dùng transistor làm công tắc.

Tuy nhiên, transistor lưỡng cực không nhất thiết bị giới hạn ở hai chế độ hoạt động cực đoan này. Như đã học ở mục trước, dòng điện base “mở một cánh cổng” cho một lượng dòng điện có giới hạn đi qua collector. Nếu giới hạn này của dòng điện được điều khiển lớn hơn không nhưng nhỏ hơn mức tối đa mà nguồn cấp và mạch tải cho phép, transistor sẽ “tiết lưu” dòng điện collector ở một chế độ nằm đâu đó giữa ngắt và bão hoà. Chế độ hoạt động này được gọi là chế độ *tích cực* (active).

Một phép so sánh với ô tô cho hoạt động của transistor như sau: *ngắt* (cutoff) là tình trạng các bộ phận cơ khí của xe không sinh ra lực đẩy nào để làm xe chạy. Ở chế độ ngắt, phanh được đạp (dòng điện base bằng không), ngăn xe chuyển động (dòng điện collector). *Chế độ tích cực* (active mode) là xe chạy ở một tốc độ không đổi, được kiểm soát (dòng điện collector không đổi, được kiểm soát) theo ý người lái. *Bão hoà* (saturation) là xe đang leo một con dốc cao khiến nó không chạy nhanh được như người lái muốn. Nói cách khác, một chiếc xe “bão hoà” là xe có bàn đạp ga đạp hết cỡ (dòng điện base đòi nhiều dòng điện collector hơn mức mà nguồn cấp/mạch tải có thể cung cấp).

Hãy dựng một mạch để mô phỏng SPICE nhằm minh hoạ điều xảy ra khi transistor ở chế độ hoạt động tích cực. (Hình 4.13)

![](images/p193_1.png)

```
bipolar transistor
simulation
i1 0 1 dc 20u
q1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 npn
.dc v1 0 2 0.05
.plot dc
i(vammeter)
.end
```

Hình 4.13: Mạch mô phỏng SPICE “chế độ tích cực”, và netlist.

“Q” là chữ cái chuẩn để ký hiệu transistor trong sơ đồ mạch, cũng như “R” cho resistor và “C” cho tụ điện. Trong mạch này, ta có một transistor NPN được cấp nguồn bởi một pin (V<sub>1</sub>) và được điều khiển bằng dòng điện qua một *nguồn dòng* (current source) (I<sub>1</sub>). Nguồn dòng là một thiết bị cho ra một lượng dòng điện xác định, tạo ra điện áp nhiều hay ít trên các cực của nó tuỳ theo cần để bảo đảm đúng lượng dòng điện đó đi qua nó. Nguồn dòng nổi tiếng là khó tìm thấy trong tự nhiên (không như nguồn điện áp, vốn ngược lại cố duy trì một điện áp không đổi, cho ra dòng điện nhiều hay ít để hoàn thành nhiệm vụ đó), nhưng có thể được mô phỏng bằng một nhóm nhỏ linh kiện điện tử. Như ta sắp thấy, bản thân transistor có xu hướng bắt chước hành vi dòng điện không đổi (constant-current) của một nguồn dòng nhờ khả năng *ổn định* dòng điện ở một giá trị cố định.

Trong mô phỏng SPICE, ta sẽ đặt nguồn dòng ở giá trị không đổi 20 µA, rồi thay đổi nguồn điện áp (V<sub>1</sub>) trong khoảng 0 tới 2 volt và theo dõi lượng dòng điện đi qua nó. Pin “giả” (V<sub>ammeter</sub>) trong Hình 4.13 với đầu ra 0 volt chỉ có tác dụng cung cấp cho SPICE một phần tử mạch để đo dòng điện.

Dòng điện base không đổi 20 µA đặt giới hạn dòng điện collector ở 2 mA, đúng gấp 100 lần. Hãy để ý đường cong dòng điện collector trong (Hình 4.15) *(ghi chú: đúng là Hình 4.14)* phẳng như thế nào trong dải điện áp pin từ 0 tới 2 volt. Ngoại lệ duy nhất trên đồ thị đơn điệu này là ở ngay đầu, nơi điện áp pin tăng từ 0 volt lên 0.25 volt. Ở đó, dòng điện collector tăng nhanh từ 0 ampere tới giới hạn 2 mA của nó.

Hãy xem điều gì xảy ra nếu ta thay đổi điện áp pin trong một dải rộng hơn, lần này từ 0 tới 50 volt. Ta sẽ giữ dòng điện base ổn định ở 20 µA. (Hình 4.15)

Kết quả vẫn vậy! Dòng điện collector trong Hình 4.15 giữ hoàn toàn ổn định ở 2 mA, dù điện áp pin (v1) thay đổi suốt từ 0 tới 50 volt. Từ mô phỏng có vẻ như điện áp collector-emitter (collector-to-emitter) ít ảnh hưởng tới dòng điện collector, trừ ở các mức rất thấp (ngay trên 0 volt). Transistor đang hoạt động như một bộ ổn dòng, cho đúng 2 mA đi qua collector và không hơn.

![](images/p194_1.png)

Hình 4.14: Quét điện áp collector từ 0 tới 2 V với dòng điện base không đổi 20 µA cho dòng điện collector không đổi 2 mA trong vùng bão hoà.

![](images/p194_2.png)

```
bipolar transistor
simulation
i1 0 1 dc 20u
q1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 npn
.dc v1 0 50 2
.plot dc
i(vammeter)
.end
```

Hình 4.15: Quét điện áp collector từ 0 tới 50 V với dòng điện base không đổi 20 µA cho dòng điện collector không đổi 2 mA.

Giờ hãy xem điều gì xảy ra nếu ta tăng dòng điện điều khiển (I<sub>1</sub>) từ 20 µA lên 75 µA, một lần nữa quét điện áp pin (V<sub>1</sub>) từ 0 tới 50 volt và vẽ đồ thị dòng điện collector trong Hình 4.16.

![](images/p195_1.png)

```
bipolar transistor
simulation
i1 0 1 dc 75u
q1 2 1 0 mod1
vammeter 3 2 dc 0
v1 3 0 dc
.model mod1 npn
.dc v1 0 50 2 i1
15u 75u 15u
.plot dc
i(vammeter)
.end
```

Hình 4.16: Quét điện áp collector từ 0 tới 50 V (.dc v1 0 50 2) với dòng điện base không đổi 75 µA cho dòng điện collector không đổi 7.5 mA. Các đường cong khác được tạo ra bằng cách quét dòng điện (i1 15u 75u 15u) trong câu lệnh phân tích DC (.dc v1 0 50 2 i1 15u 75u 15u).

Không có gì ngạc nhiên, SPICE cho ta một đồ thị tương tự: một đường phẳng, lần này giữ ổn định ở 7.5 mA – đúng gấp 100 lần dòng điện base – trong dải điện áp pin từ ngay trên 0 volt tới 50 volt. Có vẻ như dòng điện base là yếu tố quyết định dòng điện collector, còn điện áp pin V<sub>1</sub> không liên quan, chừng nào nó còn trên một mức tối thiểu nhất định.

Mối quan hệ điện áp/dòng điện này hoàn toàn khác với những gì ta quen thấy trên một resistor. Với resistor, dòng điện tăng tuyến tính khi điện áp trên nó tăng. Ở đây, với transistor, dòng điện từ emitter tới collector vẫn bị giới hạn ở một giá trị tối đa cố định, bất kể điện áp giữa emitter và collector tăng cao tới đâu.

Thường thì việc chồng nhiều đồ thị dòng điện/điện áp collector cho các dòng điện base khác nhau lên cùng một đồ thị như trong Hình 4.17 là hữu ích. Một tập hợp đường cong như thế này – mỗi đường cong ứng với một mức dòng điện base riêng – cho một transistor cụ thể được gọi là *họ đường đặc tính* (characteristic curves) của transistor:

Mỗi đường cong trên đồ thị thể hiện dòng điện collector của transistor, vẽ theo một dải điện áp collector-emitter (collector-to-emitter), ứng với một lượng dòng điện base cho trước. Vì transistor có xu hướng hoạt động như một bộ ổn dòng, giới hạn dòng điện collector theo một tỷ lệ do dòng điện base đặt ra, nên việc biểu diễn tỷ lệ này thành một thước đo hiệu năng transistor chuẩn là hữu ích. Cụ thể, tỷ số giữa dòng điện collector và dòng điện base được gọi là tỷ số *Beta* (ký hiệu bằng chữ Hy Lạp β ):

![](images/p196_1.png)

Hình 4.17: Điện áp collector-emitter theo dòng điện collector với nhiều dòng điện base khác nhau.

![](images/p196_2.png)

Đôi khi tỷ số β được ký hiệu là “h<sub>f e</sub>”, một nhãn dùng trong một nhánh phân tích semiconductor bằng toán học gọi là “tham số lai” (hybrid parameters), nhánh này cố gắng dự đoán chính xác hiệu năng transistor bằng các phương trình chi tiết. Biến tham số lai có rất nhiều, nhưng mỗi biến đều được ký hiệu bằng chữ cái chung “h” và một chỉ số dưới riêng. Biến “h<sub>f e</sub>” chỉ là một cách khác (đã chuẩn hoá) để biểu diễn tỷ số dòng điện collector trên dòng điện base, và có thể dùng thay cho “β.” Tỷ số β không có đơn vị.

β của bất kỳ transistor nào được quyết định bởi thiết kế của nó: không thể thay đổi sau khi sản xuất. Hiếm khi có hai transistor cùng thiết kế khớp nhau hoàn toàn, vì các biến số vật lý ảnh hưởng tới β . Nếu một thiết kế mạch dựa vào việc nhiều transistor có tỷ số β bằng nhau, có thể mua các “bộ đã ghép cặp” (matched sets) transistor với chi phí cao hơn. Tuy nhiên, thiết kế mạch có những phụ thuộc như vậy thường bị coi là cách thiết kế tồi.

β của transistor không ổn định trong mọi điều kiện hoạt động. Với một transistor thực, tỷ số β có thể thay đổi hơn 3 lần trong giới hạn dòng điện làm việc của nó. Ví dụ, một transistor được công bố có β bằng 50 thực tế có thể đo được tỷ số I<sub>c</sub>/I<sub>b</sub> thấp tới 30 và cao tới 100, tuỳ theo lượng dòng điện collector, nhiệt độ của transistor, và tần số của tín hiệu được khuếch đại, cùng các yếu tố khác. Cho mục đích hướng dẫn, giả định β không đổi cho một transistor cho trước là đủ; hãy hiểu rằng thực tế không đơn giản như vậy!

Đôi khi, để dễ hiểu, người ta “mô hình hoá” các linh kiện điện tử phức tạp bằng một tập hợp các linh kiện đơn giản hơn, dễ hiểu hơn (better-understood). Model trong Hình 4.18 được dùng trong nhiều sách điện tử nhập môn.

![](images/p197_1.png)

Hình 4.18: Model transistor sơ cấp gồm diode và resistor.

Model này coi transistor là tổ hợp của một diode và một rheostat (biến trở). Dòng điện qua diode base-emitter điều khiển điện trở của rheostat collector-emitter (như được ngụ ý bởi đường đứt nét nối hai linh kiện), nhờ đó điều khiển dòng điện collector. Hình vẽ mô hình hoá một transistor NPN, nhưng một transistor PNP sẽ chỉ khác chút ít (chỉ diode base-emitter bị đảo chiều). Model này minh hoạ thành công khái niệm cơ bản của khuếch đại bằng transistor: tín hiệu dòng điện base có thể điều khiển dòng điện collector như thế nào. Tuy nhiên, tôi không thích model này vì nó truyền đạt sai ý niệm rằng có một lượng điện trở collector-emitter xác định ứng với một lượng dòng điện base cho trước. Nếu điều này đúng, transistor sẽ hoàn toàn không *ổn định* dòng điện collector như các họ đường đặc tính cho thấy. Thay vì các đường cong dòng điện collector nằm ngang sau một đoạn tăng ngắn khi điện áp collector-emitter tăng, dòng điện collector sẽ tỷ lệ thuận với điện áp collector-emitter, tăng đều theo một đường thẳng trên đồ thị.

Một model transistor tốt hơn, thường thấy trong các sách giáo khoa nâng cao hơn, được vẽ trong Hình 4.19.

![](images/p197_2.png)

Hình 4.19: Model nguồn dòng của transistor.

Nó coi transistor là tổ hợp của một diode và một nguồn dòng, đầu ra của nguồn dòng được đặt bằng một bội số (tỷ số β) của dòng điện base. Model này chính xác hơn nhiều trong việc mô tả các đặc tính vào/ra thực sự của transistor: dòng điện base thiết lập một lượng *dòng điện* collector nhất định, chứ không phải một lượng *điện trở* collector-emitter nhất định như model thứ nhất ngụ ý. Ngoài ra, model này được ưa dùng khi phân tích mạch transistor, vì nguồn dòng là một linh kiện lý thuyết đã được hiểu rõ (well-understood). Đáng tiếc là việc dùng nguồn dòng để mô hình hoá hành vi điều khiển dòng điện (current-controlling) của transistor có thể gây hiểu lầm: transistor không bao giờ hoạt động như một *nguồn* năng lượng điện theo bất kỳ cách nào. Nguồn dòng không mô hình hoá được thực tế là nguồn năng lượng của nó là một nguồn cấp bên ngoài, tương tự như một bộ khuếch đại.

- **ÔN TẬP:**
- Transistor được gọi là ở chế độ *tích cực* (active) nếu nó hoạt động ở đâu đó giữa bật hoàn toàn (bão hoà) và tắt hoàn toàn (ngắt).
- Dòng điện base ổn định dòng điện collector. *Ổn định* (regulate) ở đây có nghĩa là không thể có dòng điện collector lớn hơn mức mà dòng điện base cho phép.
- Tỷ số giữa dòng điện collector và dòng điện base được gọi là “Beta” (β ) hoặc “h<sub>f e</sub>”.
- Tỷ số β khác nhau đối với mỗi transistor, và
- β thay đổi theo các điều kiện hoạt động khác nhau.

## 4.5 Mạch khuếch đại emitter chung (common-emitter)

Ở đầu chương này, ta đã thấy transistor có thể được dùng làm công tắc như thế nào, hoạt động ở chế độ “bão hoà” hoặc “ngắt”. Ở mục trước, ta đã thấy transistor hoạt động thế nào trong chế độ “tích cực”, giữa hai giới hạn xa là bão hoà và ngắt. Vì transistor có thể điều khiển dòng điện theo kiểu analog (chia nhỏ vô hạn), chúng được dùng làm bộ khuếch đại cho tín hiệu analog.

Một trong những mạch khuếch đại transistor đơn giản hơn để nghiên cứu là mạch đã minh hoạ khả năng chuyển mạch của transistor trước đây. (Hình 4.20)

![](images/p198_1.png)

Hình 4.20: Transistor NPN làm công tắc đơn giản.

Nó được gọi là cấu hình *emitter chung* (common-emitter) vì (bỏ qua pin nguồn cấp) cả nguồn tín hiệu lẫn tải đều dùng chung chân emitter làm điểm nối chung như trong Hình 4.21. Đây không phải là cách duy nhất để dùng transistor làm bộ khuếch đại, như ta sẽ thấy ở các mục sau của chương này.

![](images/p199_1.png)

Hình 4.21: Mạch khuếch đại emitter chung (Common-emitter): Tín hiệu vào và tín hiệu ra đều có chung một điểm nối tới emitter.

Trước đây, một dòng điện nhỏ từ pin mặt trời đã làm bão hoà transistor, làm sáng bóng đèn. Giờ đã biết rằng transistor có thể “tiết lưu” dòng điện collector theo lượng dòng điện base do nguồn tín hiệu vào cung cấp, ta hẳn thấy rằng độ sáng của bóng đèn trong mạch này có thể được điều khiển bằng lượng ánh sáng chiếu vào pin mặt trời. Khi chỉ có một chút ánh sáng chiếu vào pin mặt trời, bóng đèn sẽ sáng mờ. Độ sáng của bóng đèn sẽ tăng dần khi có nhiều ánh sáng chiếu vào pin mặt trời hơn.

Giả sử ta muốn dùng pin mặt trời làm một dụng cụ đo cường độ ánh sáng. Ta muốn đo cường độ ánh sáng tới bằng pin mặt trời bằng cách dùng dòng điện đầu ra của nó để điều khiển một meter movement. Có thể nối trực tiếp một meter movement vào pin mặt trời (Hình 4.22) cho mục đích này. Thực ra, các máy đo sáng (light-exposure meter) đơn giản nhất dùng trong nhiếp ảnh được thiết kế như thế này.

![](images/p199_2.png)

Hình 4.22: Ánh sáng cường độ cao điều khiển trực tiếp máy đo sáng.

Dù cách này có thể dùng được để đo cường độ ánh sáng vừa phải, nó sẽ không hoạt động tốt bằng khi đo cường độ ánh sáng thấp. Vì pin mặt trời phải đáp ứng nhu cầu power của meter movement, hệ thống tất yếu bị giới hạn về độ nhạy. Giả sử nhu cầu ở đây là đo cường độ ánh sáng mức rất thấp (low-level), ta buộc phải tìm một giải pháp khác.

Có lẽ giải pháp trực tiếp nhất cho bài toán đo này là dùng một transistor (Hình 4.23) để *khuếch đại* dòng điện của pin mặt trời, nhờ đó có được độ lệch kim meter lớn hơn với ít ánh sáng tới hơn.

Dòng điện qua meter movement trong mạch này sẽ bằng β lần dòng điện pin mặt trời. Với transistor có β bằng 100, đây là một mức tăng đáng kể về độ nhạy đo. Cần lưu ý rằng power bổ sung để làm lệch kim meter đến từ pin ở tận bên phải mạch, không phải từ chính pin mặt trời. Tất cả những gì dòng điện của pin mặt trời làm là *điều khiển* dòng điện từ pin tới meter để cho số đo meter lớn hơn mức pin mặt trời có thể tự cung cấp khi không có trợ giúp.

![](images/p200_1.png)

Hình 4.23: Dòng điện của cell phải được khuếch đại khi ánh sáng cường độ thấp.

Vì transistor là một linh kiện ổn dòng (current-regulating), và vì số chỉ của meter movement dựa trên dòng điện qua cuộn dây của movement, số chỉ meter trong mạch này chỉ phụ thuộc vào dòng điện từ pin mặt trời, không phụ thuộc vào lượng điện áp do pin cung cấp. Điều này có nghĩa là độ chính xác của mạch sẽ không phụ thuộc vào tình trạng pin, một đặc điểm quan trọng! Tất cả những gì cần ở pin là một điện áp tối thiểu nhất định và khả năng cấp dòng điện đầu ra đủ để điều khiển meter lệch hết thang (full-scale).

Một cách khác để dùng cấu hình emitter chung (common-emitter) là tạo ra một *điện áp* đầu ra suy ra từ tín hiệu vào, thay vì một *dòng điện* đầu ra cụ thể. Hãy thay meter movement bằng một resistor thông thường và đo điện áp giữa collector và emitter như trong Hình 4.24

![](images/p200_2.png)

Hình 4.24: Mạch khuếch đại emitter chung tạo ra điện áp đầu ra nhờ dòng điện qua resistor tải.

Khi pin mặt trời bị che tối (không có dòng điện), transistor sẽ ở chế độ ngắt và biểu hiện như một công tắc hở giữa collector và emitter. Điều này tạo ra sụt áp tối đa giữa collector và emitter, cho V<sub>output</sub> tối đa, bằng toàn bộ điện áp của pin.

Ở power tối đa (chiếu sáng tối đa), pin mặt trời sẽ đưa transistor vào chế độ bão hoà, khiến nó biểu hiện như một công tắc đóng giữa collector và emitter. Kết quả là sụt áp tối thiểu giữa collector và emitter, tức điện áp đầu ra gần bằng không. Thực tế, một transistor bão hoà không bao giờ đạt được sụt áp bằng không giữa collector và emitter vì có hai tiếp giáp PN mà dòng điện collector phải đi qua. Tuy nhiên, “điện áp bão hoà collector-emitter” này sẽ khá thấp, khoảng vài phần mười volt, tuỳ theo transistor cụ thể được dùng.

Với các mức chiếu sáng nằm đâu đó giữa không và đầu ra tối đa của pin mặt trời, transistor sẽ ở chế độ tích cực, và điện áp đầu ra sẽ nằm đâu đó giữa không và toàn bộ điện áp pin. Một tính chất quan trọng cần lưu ý ở đây về cấu hình emitter chung (common-emitter) là điện áp đầu ra bị *đảo* so với tín hiệu vào. Nghĩa là điện áp đầu ra giảm khi tín hiệu vào tăng. Vì lý do này, cấu hình khuếch đại emitter chung (common-emitter) được gọi là bộ khuếch đại *đảo* (inverting).

Một mô phỏng SPICE nhanh (Hình 4.26) của mạch trong Hình 4.25 sẽ xác nhận các kết luận định tính của ta về mạch khuếch đại này.

![](images/p201_1.png)

```
*common-emitter
amplifier
i1 0 1 dc
q1 2 1 0 mod1
r 3 2 5000
v1 3 0 dc 15
.model mod1 npn
.dc i1 0 50u 2u
.plot dc v(2,0)
.end
```

Hình 4.25: Sơ đồ emitter chung với số node và netlist SPICE tương ứng.

![](images/p201_2.png)

Hình 4.26: Emitter chung: điện áp đầu ra collector theo dòng điện vào base.

Ở đầu mô phỏng trong Hình 4.26, nơi nguồn dòng (pin mặt trời) cho ra dòng điện bằng không, transistor ở chế độ ngắt và toàn bộ 15 volt từ pin xuất hiện ở đầu ra bộ khuếch đại (giữa node 2 và 0). Khi dòng điện pin mặt trời bắt đầu tăng, điện áp đầu ra giảm tỷ lệ, cho tới khi transistor đạt bão hoà ở dòng điện base 30 µA (dòng điện collector 3 mA). Hãy để ý vệt điện áp đầu ra trên đồ thị tuyến tính hoàn hảo (bước 1 volt từ 15 volt xuống 1 volt) cho tới điểm bão hoà, nơi nó không bao giờ hoàn toàn đạt tới không. Đây là hiệu ứng đã nói trước đó: transistor bão hoà không bao giờ đạt được sụt áp đúng bằng không giữa collector và emitter do các hiệu ứng tiếp giáp bên trong. Điều ta thấy là điện áp đầu ra giảm mạnh từ 1 volt xuống 0.2261 volt khi dòng điện vào tăng từ 28 µA lên 30 µA, rồi tiếp tục giảm từ đó trở đi (dù với các bước ngày càng nhỏ). Điện áp đầu ra thấp nhất trong mô phỏng này là 0.1299 volt, tiệm cận về không.

Cho tới giờ, ta đã thấy transistor được dùng làm bộ khuếch đại cho tín hiệu DC. Trong ví dụ máy đo sáng dùng pin mặt trời, ta quan tâm tới việc khuếch đại đầu ra DC của pin mặt trời để điều khiển một meter movement DC, hoặc để tạo ra một điện áp đầu ra DC. Tuy nhiên, đây không phải là cách duy nhất để dùng transistor làm bộ khuếch đại. Thường thì người ta cần một bộ khuếch đại *AC* để khuếch đại các tín hiệu dòng điện và điện áp *xoay chiều*. Một ứng dụng phổ biến của nó là trong điện tử âm thanh (radio, tivi, và hệ thống phát thanh công cộng (public-address)). Trước đây, ta đã thấy ví dụ về đầu ra âm thanh của một âm thoa kích hoạt một công tắc transistor. (Hình 4.27) Hãy xem liệu ta có thể sửa mạch đó để gửi power tới một loa thay vì tới bóng đèn như trong Hình 4.28 hay không.

![](images/p202_1.png)

Hình 4.27: Công tắc transistor được kích hoạt bằng âm thanh.

Trong mạch ban đầu, một bộ chỉnh lưu cầu toàn sóng (full-wave) được dùng để chuyển tín hiệu đầu ra AC của microphone thành điện áp DC để điều khiển đầu vào của transistor. Tất cả những gì ta quan tâm lúc đó là bật bóng đèn bằng một tín hiệu âm thanh từ microphone, và cách bố trí này đủ cho mục đích đó. Nhưng giờ ta muốn thực sự tái tạo tín hiệu AC và điều khiển một loa. Điều này có nghĩa là ta không thể chỉnh lưu đầu ra của microphone nữa, vì ta cần tín hiệu AC không méo để điều khiển transistor! Hãy bỏ bộ chỉnh lưu cầu và thay bóng đèn bằng một loa:

Vì microphone có thể tạo ra điện áp vượt quá sụt áp thuận của tiếp giáp PN (diode) base-emitter, tôi đã đặt một resistor nối tiếp với microphone. Hãy mô phỏng mạch trong Hình 4.29 bằng SPICE. Netlist có trong (Hình 4.30)

Mô phỏng vẽ (Hình 4.30) cả điện áp vào (một tín hiệu AC biên độ đỉnh 1.5 volt và tần số 2000 Hz) lẫn dòng điện qua pin 15 volt, bằng với dòng điện qua loa. Điều ta thấy ở đây là một sóng sin AC đầy đủ, đổi chiều cả theo chiều dương lẫn chiều âm, và một dạng sóng dòng điện đầu ra nửa sóng (half-wave) chỉ tạo xung theo một chiều. Nếu ta thực sự điều khiển loa bằng dạng sóng này, âm thanh tạo ra sẽ méo khủng khiếp.

![](images/p203_1.png)

Hình 4.28: Mạch khuếch đại emitter chung điều khiển loa bằng tín hiệu tần số âm thanh.

![](images/p203_2.png)

Hình 4.29: Phiên bản SPICE của mạch khuếch đại âm thanh emitter chung.

![](images/p203_3.png)

```
common-emitter
amplifier
vinput 1 0 sin (0
1.5 2000 0 0)
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 8
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.74m
.plot tran v(1,0)
i(v1)
.end
```

Hình 4.30: Tín hiệu bị xén ở collector do thiếu phân cực DC cho base.

Mạch có vấn đề gì? Tại sao nó không tái tạo trung thực toàn bộ dạng sóng AC từ microphone? Câu trả lời được tìm thấy khi xem xét kỹ model nguồn dòng diode của transistor trong Hình 4.31.

![](images/p204_1.png)

Hình 4.31: Model cho thấy dòng điện base chạy theo một chiều.

Dòng điện collector được điều khiển, hay được ổn định, thông qua cơ chế dòng điện không đổi (constant-current) theo nhịp do dòng điện qua diode base-emitter đặt ra. Lưu ý rằng cả hai đường dòng điện qua transistor đều đơn hướng: *chỉ một chiều!* Dù ta định dùng transistor để khuếch đại một tín hiệu *AC*, về bản chất nó là một linh kiện *DC*, chỉ xử lý được dòng điện theo một chiều. Ta có thể đặt một tín hiệu điện áp vào AC giữa base và emitter, nhưng electron không thể chạy trong mạch đó trong phần chu kỳ làm diode base-emitter bị phân cực ngược (reverse-biases). Vì vậy, transistor sẽ ở chế độ ngắt suốt phần đó của chu kỳ. Nó sẽ chỉ “bật” ở chế độ tích cực khi điện áp vào có cực tính đúng để phân cực thuận (forward-bias) diode base-emitter, và chỉ khi điện áp đó đủ cao để vượt qua sụt áp thuận của diode. Hãy nhớ rằng transistor lưỡng cực là *linh kiện điều khiển bằng dòng điện* (current-controlled devices): chúng ổn định dòng điện collector dựa trên sự tồn tại của *dòng điện* base-emitter (base-to-emitter), không phải *điện áp* base-emitter (base-to-emitter).

Cách duy nhất để transistor tái tạo toàn bộ dạng sóng thành dòng điện qua loa là giữ transistor ở chế độ tích cực suốt thời gian. Điều này có nghĩa là ta phải duy trì dòng điện qua base trong suốt chu kỳ dạng sóng vào. Do đó, tiếp giáp diode base-emitter phải luôn được phân cực thuận (forward-biased). May mắn là việc này có thể thực hiện bằng một *điện áp phân cực* (bias voltage) DC cộng vào tín hiệu vào. Bằng cách nối một điện áp DC đủ lớn nối tiếp với nguồn tín hiệu AC, phân cực thuận (forward-bias) có thể được duy trì tại mọi điểm trong suốt chu kỳ sóng. (Hình 4.32)

Khi có nguồn điện áp phân cực 2.3 volt, transistor vẫn ở chế độ tích cực suốt toàn bộ chu kỳ sóng, tái tạo trung thực dạng sóng ở loa. (Hình 4.33) Hãy để ý rằng điện áp vào (đo giữa node 1 và 0) dao động giữa khoảng 0.8 volt và 3.8 volt, điện áp đỉnh-đỉnh (peak-to-peak) 3 volt đúng như dự kiến (điện áp nguồn = 1.5 volt đỉnh). Dòng điện đầu ra (loa) thay đổi giữa không và gần 300 mA, lệch pha 180<sup>o</sup> so với tín hiệu vào (microphone).

Hình minh hoạ trong Hình 4.34 là một góc nhìn khác của cùng mạch đó, lần này với vài máy hiện sóng (“scopemeter”) nối vào các điểm then chốt để hiển thị mọi tín hiệu liên quan.

![](images/p205_1.png)

Hình 4.32: V<sub>bias</sub> giữ transistor trong vùng tích cực.

![](images/p205_2.png)

```
common-emitter
amplifier
vinput 1 5 sin (0
1.5 2000 0 0)
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 8
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(1,0)
i(v1)
.end
```

Hình 4.33: Dòng điện đầu ra không méo I(v(1) nhờ Vbias

![](images/p206_1.png)

Hình 4.34: Đầu vào được phân cực dịch lên ở base. Đầu ra bị đảo.

Nhu cầu phân cực mạch khuếch đại transistor để tái tạo đầy đủ dạng sóng là một điều cần cân nhắc quan trọng. Một mục riêng của chương này sẽ dành hoàn toàn cho chủ đề phân cực và các kỹ thuật phân cực. Hiện tại, chỉ cần hiểu rằng phân cực có thể cần thiết để bộ khuếch đại cho điện áp và dòng điện đầu ra đúng.

Giờ đã có một mạch khuếch đại hoạt động, ta có thể khảo sát độ lợi điện áp, độ lợi dòng điện và độ lợi power của nó. Transistor thông dụng (generic) dùng trong các phân tích SPICE này có β bằng 100, như được chỉ ra bởi bản in thống kê transistor ngắn gọn kèm trong đầu ra văn bản ở Bảng 4.1 (các thống kê này đã được cắt khỏi hai phân tích trước cho ngắn gọn).

Bảng 4.1: Các tham số model SPICE của BJT.

```
type        npn
is        1.00E-16
bf         100.000
nf           1.000
br           1.000
nr           1.000
```

β được liệt kê dưới chữ viết tắt “bf,” thực ra là viết tắt của “**b**eta, **f**orward”. Nếu muốn đưa tỷ số β của riêng mình vào một phân tích, ta có thể làm điều đó ở dòng `.model` của netlist SPICE.

Vì β là tỷ số dòng điện collector trên dòng điện base, và ta có tải mắc nối tiếp với cực collector của transistor còn nguồn mắc nối tiếp với base, tỷ số dòng điện đầu ra trên dòng điện vào bằng beta. Vì vậy, độ lợi dòng điện của mạch khuếch đại ví dụ này là 100, tức 40 dB.

Độ lợi điện áp tính phức tạp hơn một chút so với độ lợi dòng điện ở mạch này. Như mọi khi, độ lợi điện áp được định nghĩa là tỷ số điện áp đầu ra chia cho điện áp vào. Để xác định nó bằng thực nghiệm, ta sửa phân tích SPICE vừa rồi để vẽ điện áp đầu ra thay vì dòng điện đầu ra, nhờ đó có hai đồ thị điện áp để so sánh như trong Hình 4.35.

![](images/p207_1.png)

```
common-emitter
amplifier
vinput 1 5 sin (0
1.5 2000 0 0)
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 8
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(1,0)
v(3)
.end
```

Hình 4.35: V(3), điện áp đầu ra trên r<sub>spkr</sub>, so với đầu vào.

Vẽ trên cùng một thang (từ 0 tới 4 volt), ta thấy dạng sóng đầu ra trong Hình 4.35

Nói thật, độ lợi điện áp thấp này không phải là đặc trưng của *mọi* mạch khuếch đại emitter chung (common-emitter). Nó là hệ quả của sự chênh lệch lớn giữa điện trở vào và điện trở tải. Điện trở vào (R<sub>1</sub>) ở đây là 1000 Ω, trong khi tải (loa) chỉ là 8 Ω. Vì độ lợi dòng điện của mạch khuếch đại này chỉ được quyết định bởi β của transistor, và vì con số β đó cố định, độ lợi dòng điện của mạch khuếch đại này sẽ không thay đổi khi một trong hai điện trở này thay đổi. Tuy nhiên, độ lợi điện áp *có* phụ thuộc vào các điện trở này. Nếu ta thay đổi điện trở tải, cho nó giá trị lớn hơn, nó sẽ có sụt áp lớn hơn tương ứng trong dải dòng điện tải của nó, dẫn tới dạng sóng đầu ra lớn hơn. Hãy thử một mô phỏng khác, lần này với tải 30 Ω như trong Hình 4.36 thay vì tải 8 Ω.

Lần này dạng sóng điện áp đầu ra trong Hình 4.36 có biên độ lớn hơn đáng kể so với dạng sóng vào. Nhìn kỹ, ta thấy dạng sóng đầu ra dao động giữa 0 và khoảng 9 volt: xấp xỉ 3 lần biên độ của điện áp vào.

Ta có thể phân tích mạch này thêm một lần nữa bằng máy tính, lần này bảo SPICE phân tích nó theo quan điểm AC, cho ta các con số điện áp đỉnh của đầu vào và đầu ra thay vì đồ thị dạng sóng theo thời gian (time-based). (Bảng 4.2)

Các số đo điện áp đỉnh của đầu vào và đầu ra cho thấy đầu vào 1.5 volt và đầu ra 4.418 volt. Điều này cho ta tỷ số độ lợi điện áp 2.9453 (4.418 V / 1.5 V), tức 9.3827 dB.

![](images/p208_1.png)

```
common-emitter
amplifier
vinput 1 5 sin (0
1.5 2000 0 0)
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 30
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(1,0)
v(3)
.end
```

Hình 4.36: Tăng r<sub>spkr</sub> lên 30 Ω làm tăng điện áp đầu ra.

Bảng 4.2: Netlist SPICE để in điện áp vào và ra AC.

```
common-emitter amplifier
vinput 1 5 ac 1.5
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 30
v1 4 0 dc 15
.model mod1 npn
.ac lin 1 2000 2000
.print ac v(1,0) v(4,3)
.end
freq          v(1)        v(4,3)
2.000E+03     1.500E+00   4.418E+00
```

![](images/p209_1.png)

Vì độ lợi dòng điện của mạch khuếch đại emitter chung (common-emitter) được cố định bởi β, và vì điện áp vào và ra sẽ bằng dòng điện vào và ra nhân với resistor tương ứng của chúng, ta có thể suy ra một phương trình cho độ lợi điện áp xấp xỉ:

![](images/p209_2.png)

Như bạn thấy, kết quả dự đoán cho độ lợi điện áp khá gần với kết quả mô phỏng. Nếu transistor hoạt động tuyến tính hoàn hảo, hai bộ số liệu sẽ khớp nhau hoàn toàn. SPICE tính tới khá tốt nhiều “điểm kỳ quặc” trong hoạt động của transistor lưỡng cực khi phân tích, do đó có sự chênh lệch nhỏ về độ lợi điện áp dựa trên đầu ra của SPICE.

Các độ lợi điện áp này giữ nguyên bất kể ta đo điện áp đầu ra ở đâu trong mạch: giữa collector và emitter, hay trên resistor tải nối tiếp như ta đã làm ở phân tích trước. Lượng *thay đổi* điện áp đầu ra ứng với một lượng điện áp vào cho trước vẫn giữ nguyên. Hãy xét hai phân tích SPICE sau đây làm bằng chứng. Mô phỏng thứ nhất trong Hình 4.37 là theo thời gian (time-based), để vẽ đồ thị điện áp vào và ra. Bạn sẽ để ý thấy hai tín hiệu lệch pha 180<sup>o</sup> với nhau. Mô phỏng thứ hai trong Bảng 4.3 là phân tích AC, để cho các số đo điện áp đỉnh đơn giản của đầu vào và đầu ra.

Ta vẫn có điện áp đầu ra đỉnh 4.418 volt với điện áp vào đỉnh 1.5 volt. Khác biệt duy nhất so với loạt mô phỏng trước là *pha* của điện áp đầu ra.

Cho tới giờ, các mạch ví dụ trình bày trong mục này đều dùng transistor NPN. Transistor PNP cũng dùng được như NPN trong *bất kỳ* cấu hình khuếch đại nào, chừng nào duy trì đúng cực tính và chiều dòng điện, và mạch khuếch đại emitter chung (common-emitter) cũng không ngoại lệ. Sự đảo đầu ra và độ lợi của mạch khuếch đại transistor PNP giống như của mạch NPN tương ứng, chỉ có cực tính pin là khác. (Hình 4.38)

![](images/p210_1.png)

```
common-emitter
amplifier
vinput 1 5 sin (0
1.5 2000 0 0)
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 30
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.74m
.plot tran v(1,0)
v(3,0)
.end
```

Hình 4.37: Mạch khuếch đại emitter chung (Common-emitter) cho thấy có độ lợi điện áp với R<sub>spkr</sub>=30Ω

Bảng 4.3: Netlist SPICE cho phân tích AC

```
common-emitter amplifier
vinput 1 5 ac 1.5
vbias 5 0 dc 2.3
r1 1 2 1k
q1 3 2 0 mod1
rspkr 3 4 30
v1 4 0 dc 15
.model mod1 npn
.ac lin 1 2000 2000
.print ac v(1,0) v(3,0)
.end
freq          v(1)        v(3)
2.000E+03     1.500E+00   4.418E+00
```

![](images/p211_1.png)

Hình 4.38: Phiên bản PNP của mạch khuếch đại emitter chung.

- **ÔN TẬP:**
- Mạch khuếch đại transistor *emitter chung* (Common-emitter) được gọi như vậy (so-called) vì các điểm điện áp vào và ra dùng chung chân emitter của transistor, không tính tới nguồn cấp nào.
- Transistor về bản chất là linh kiện DC: chúng không thể trực tiếp xử lý điện áp hoặc dòng điện đổi chiều. Để chúng hoạt động được khi khuếch đại tín hiệu AC, tín hiệu vào phải được dịch mức bằng một điện áp DC để giữ transistor ở chế độ tích cực suốt toàn bộ chu kỳ sóng. Việc này được gọi là *phân cực* (biasing).
- Nếu điện áp đầu ra được đo giữa emitter và collector của một mạch khuếch đại emitter chung (common-emitter), nó sẽ lệch pha 180<sup>o</sup> so với dạng sóng điện áp vào. Vì vậy, mạch khuếch đại emitter chung (common-emitter) được gọi là mạch khuếch đại *đảo* (inverting).
- Độ lợi dòng điện của mạch khuếch đại transistor emitter chung (common-emitter) với tải mắc nối tiếp với collector bằng β. Độ lợi điện áp của mạch khuếch đại transistor emitter chung (common-emitter) được cho xấp xỉ như sau:
- ![](images/p211_2.png)
- Trong đó “R<sub>out</sub>” là resistor mắc nối tiếp với collector và “R<sub>in</sub>” là resistor mắc nối tiếp với base.

## 4.6 Mạch khuếch đại collector chung (common-collector)

Cấu hình transistor tiếp theo cần nghiên cứu đơn giản hơn một chút về tính toán độ lợi. Được gọi là cấu hình *collector chung* (common-collector), sơ đồ của nó được vẽ trong Hình 4.39.

![](images/p212_1.png)

Hình 4.39: Mạch khuếch đại collector chung có collector chung cho cả đầu vào lẫn đầu ra.

Nó được gọi là cấu hình *collector chung* (common-collector) vì (bỏ qua pin nguồn cấp) cả nguồn tín hiệu lẫn tải đều dùng chung chân collector làm điểm nối chung như trong Hình 4.40.

![](images/p212_2.png)

Hình 4.40: Collector chung: Đầu vào được đặt vào base và collector. Đầu ra lấy từ mạch emitter-collector.

Hẳn đã rõ rằng resistor tải trong mạch khuếch đại collector chung (common-collector) nhận cả dòng điện base lẫn dòng điện collector, vì nó được đặt nối tiếp với emitter. Vì chân emitter của transistor là chân chịu nhiều dòng điện nhất (tổng của dòng điện base và dòng điện collector, vì dòng điện base và dòng điện collector luôn gộp lại thành dòng điện emitter), sẽ hợp lý khi cho rằng mạch khuếch đại này có độ lợi dòng điện rất lớn. Giả định này thực sự đúng: độ lợi dòng điện của mạch khuếch đại collector chung (common-collector) khá lớn, lớn hơn mọi cấu hình khuếch đại transistor khác. Tuy nhiên, đó không hẳn là điều làm nó khác biệt so với các thiết kế khuếch đại khác.

Hãy chuyển ngay sang phân tích SPICE mạch khuếch đại này, và bạn sẽ thấy ngay điều độc đáo của mạch khuếch đại này. Mạch nằm trong Hình 4.41. Netlist nằm trong Hình 4.42.

Không như mạch khuếch đại emitter chung (common-emitter) ở mục trước, mạch collector chung (common-collector) tạo ra một điện áp đầu ra tỷ lệ *thuận* chứ không phải tỷ lệ *nghịch* với điện áp vào đang tăng. Xem Hình 4.42. Khi điện áp vào tăng, điện áp đầu ra cũng tăng. Hơn nữa, xem xét kỹ sẽ thấy điện áp đầu ra gần như *giống hệt* điện áp vào, chỉ trễ sau khoảng 0.7 volt.

![](images/p213_1.png)

Hình 4.41: Mạch khuếch đại collector chung để mô phỏng SPICE.

![](images/p213_2.png)

```
common-collector
amplifier
vin 1 0
q1 2 1 3 mod1
v1 2 0 dc 15
rload 3 0 5k
.model mod1 npn
.dc vin 0 5 0.2
.plot dc v(3,0)
.end
```

Hình 4.42: Collector chung: Đầu ra bằng đầu vào trừ đi sụt áp V<sub>BE</sub> 0.7 V.

Đây là tính chất độc đáo của mạch khuếch đại collector chung (common-collector): điện áp đầu ra gần bằng điện áp vào. Xét từ góc độ *thay đổi* điện áp đầu ra ứng với một lượng *thay đổi* điện áp vào cho trước, mạch khuếch đại này có độ lợi điện áp gần như đúng bằng một (1), tức 0 dB. Điều này đúng với transistor có giá trị β bất kỳ, và với resistor tải có giá trị điện trở bất kỳ.

Thật dễ hiểu tại sao điện áp đầu ra của mạch khuếch đại collector chung (common-collector) luôn gần bằng điện áp vào. Xem model transistor nguồn dòng diode trong Hình 4.43, ta thấy dòng điện base phải đi qua tiếp giáp PN base-emitter, tương đương với một diode chỉnh lưu bình thường. Nếu tiếp giáp này được phân cực thuận (forward-biased) (transistor dẫn dòng điện ở chế độ tích cực hoặc bão hoà), nó sẽ có sụt áp khoảng 0.7 volt, giả sử cấu tạo bằng silicon. Sụt áp 0.7 volt này phần lớn không phụ thuộc vào độ lớn thực tế của dòng điện base; vì vậy, ta có thể coi nó là không đổi:

![](images/p214_1.png)

Hình 4.43: Mạch theo emitter (emitter follower): Điện áp emitter theo điện áp base (trừ đi sụt áp V<sub>BE</sub> 0.7 V.)

Với cực tính điện áp trên tiếp giáp PN base-emitter và trên resistor tải, ta thấy chúng *phải* cộng lại bằng điện áp vào, theo Định luật Kirchhoff về điện áp. Nói cách khác, điện áp tải sẽ luôn thấp hơn điện áp vào khoảng 0.7 volt trong mọi điều kiện mà transistor đang dẫn. Ngắt xảy ra ở điện áp vào dưới 0.7 volt, và bão hoà ở điện áp vào vượt quá điện áp pin (nguồn cấp) cộng 0.7 volt.

Vì hành vi này, mạch khuếch đại collector chung (common-collector) còn được gọi là mạch khuếch đại *theo điện áp* (voltage-follower) hay *theo emitter* (emitter-follower), vì điện áp tải ở emitter bám theo đầu vào rất sát.

Áp dụng mạch collector chung (common-collector) để khuếch đại tín hiệu AC đòi hỏi cùng kiểu “phân cực” đầu vào đã dùng trong mạch emitter chung (common-emitter): phải cộng một điện áp DC vào tín hiệu vào AC để giữ transistor ở chế độ tích cực trong suốt chu kỳ. Khi làm vậy, kết quả là mạch khuếch đại không đảo (non-inverting) trong Hình 4.44.

Kết quả mô phỏng SPICE trong Hình 4.45 cho thấy đầu ra bám theo đầu vào. Đầu ra có cùng biên độ đỉnh-đỉnh (peak-to-peak) với đầu vào. Tuy vậy, mức DC bị dịch xuống một sụt áp diode V<sub>BE</sub>.

![](images/p215_1.png)

```
common-collector
amplifier
vin 1 4 sin(0 1.5
2000 0 0)
vbias 4 0 dc 2.3
q1 2 1 3 mod1
v1 2 0 dc 15
rload 3 0 5k
.model mod1 npn
.tran .02m .78m
.plot tran v(1,0)
v(3,0)
.end
```

Hình 4.44: Mạch khuếch đại collector chung (theo emitter (emitter-follower)).

![](images/p215_2.png)

Hình 4.45: Collector chung (theo emitter (emitter-follower)): Đầu ra V3 bám theo đầu vào V1 trừ đi sụt áp VBE 0.7 V.

Đây là một góc nhìn khác của mạch (Hình 4.46) với các máy hiện sóng nối vào một số điểm cần quan tâm.

![](images/p216_1.png)

Hình 4.46: Độ lợi điện áp không đảo (non-inverting) của mạch collector chung là 1.

Vì cấu hình khuếch đại này không cho độ lợi điện áp nào (thực ra, trong thực tế nó có độ lợi điện áp hơi *nhỏ hơn* 1), yếu tố khuếch đại duy nhất của nó là dòng điện. Cấu hình khuếch đại emitter chung (common-emitter) khảo sát ở mục trước có độ lợi dòng điện bằng β của transistor, vì dòng điện vào đi qua base và dòng điện đầu ra (tải) đi qua collector, và theo định nghĩa β là tỷ số giữa dòng điện collector và dòng điện base. Tuy nhiên, trong cấu hình collector chung (common-collector), tải được đặt nối tiếp với emitter, nên dòng điện của nó bằng dòng điện emitter. Vì emitter mang dòng điện collector *và* dòng điện base, tải trong loại mạch khuếch đại này có toàn bộ dòng điện của collector chạy qua *cộng* với dòng điện vào của base. Điều này cho độ lợi dòng điện bằng β cộng 1:

![](images/p216_2.png)

Một lần nữa, transistor PNP cũng dùng được trong cấu hình collector chung (common-collector) như transistor NPN. Các phép tính độ lợi đều giống nhau, và tín hiệu được khuếch đại cũng không bị đảo (non-inverting) như vậy. Khác biệt duy nhất là cực tính điện áp và chiều dòng điện như trong Hình 4.47.

Một ứng dụng phổ biến của mạch khuếch đại collector chung (common-collector) là trong các nguồn cấp DC ổn áp, nơi một nguồn điện áp DC chưa ổn định (thay đổi) được xén ở một mức xác định để cung cấp điện áp ổn định (đều) cho tải. Dĩ nhiên, diode zener đã thực hiện chức năng ổn định điện áp này như trong Hình 4.48.

Tuy nhiên, khi dùng trực tiếp theo cách này, lượng dòng điện có thể cung cấp cho tải thường khá hạn chế. Về bản chất, mạch này ổn định điện áp trên tải bằng cách giữ dòng điện qua resistor nối tiếp ở mức đủ cao để toàn bộ phần điện áp nguồn dư rơi trên nó, còn diode zener tiêu thụ nhiều hay ít dòng điện tuỳ theo cần để giữ điện áp trên chính nó ổn định. Với tải dòng điện cao (high-current), một mạch ổn áp diode zener đơn thuần sẽ phải rẽ nhánh một dòng điện lớn qua diode để ổn định hiệu quả điện áp tải khi điện trở tải hoặc nguồn điện áp thay đổi lớn.

![](images/p217_1.png)

Hình 4.47: Phiên bản PNP của mạch khuếch đại collector chung (common-collector).

![](images/p217_2.png)

Hình 4.48: Mạch ổn áp diode zener.

Một cách phổ biến để tăng khả năng chịu dòng điện (current-handling) của một mạch ổn áp như thế này là dùng một transistor collector chung (common-collector) để khuếch đại dòng điện tới tải, nhờ đó mạch diode zener chỉ phải chịu lượng dòng điện cần thiết để điều khiển base của transistor. (Hình 4.49)

![](images/p217_3.png)

Hình 4.49: Ứng dụng collector chung: mạch ổn áp.

Thực sự chỉ có một lưu ý với cách này: điện áp tải sẽ thấp hơn điện áp diode zener khoảng 0.7 volt, do sụt áp base-emitter 0.7 volt của transistor. Vì chênh lệch 0.7 volt này khá ổn định trong một dải dòng điện tải rộng, có thể chọn một diode zener có định mức cao hơn 0.7 volt cho ứng dụng.

Đôi khi độ lợi dòng điện cao của cấu hình collector chung (common-collector) một transistor (single-transistor) không đủ cho một ứng dụng cụ thể. Nếu vậy, nhiều transistor có thể được ghép tầng với nhau theo một cấu hình phổ biến gọi là *cặp Darlington* (Darlington pair), chỉ là một mở rộng của khái niệm collector chung (common-collector) như trong Hình 4.50.

![](images/p218_1.png)

Hình 4.50: Một cặp darlington NPN.

Về bản chất, cặp Darlington đặt một transistor làm tải collector chung (common-collector) cho một transistor khác, nhờ đó nhân các độ lợi dòng điện riêng của chúng với nhau. Dòng điện base qua transistor phía trên bên trái (upper-left) được khuếch đại qua emitter của transistor đó, emitter này nối trực tiếp với base của transistor phía dưới bên phải (lower-right), nơi dòng điện lại được khuếch đại. Độ lợi dòng điện tổng như sau:

![](images/p218_2.png)

Độ lợi điện áp vẫn gần bằng 1 nếu toàn bộ cụm được nối với tải theo kiểu collector chung (common-collector), dù điện áp tải sẽ thấp hơn điện áp vào đủ 1.4 volt như trong Hình 4.51.

Cặp Darlington có thể mua dưới dạng linh kiện rời (hai transistor trong cùng một vỏ), hoặc có thể ghép từ một cặp transistor riêng lẻ. Dĩ nhiên, nếu muốn độ lợi dòng điện còn cao hơn mức có được từ một cặp, có thể lắp các cụm Darlington bộ ba hoặc bộ bốn.

- **ÔN TẬP:**
- Mạch khuếch đại transistor *collector chung* (Common-collector) được gọi như vậy (so-called) vì các điểm điện áp vào và ra dùng chung chân collector của transistor, không tính tới nguồn cấp nào.

![](images/p219_1.png)

Hình 4.51: Mạch khuếch đại collector chung (common-collector) dựa trên cặp Darlington mất hai sụt áp diode V<sub>BE</sub>.

- Mạch khuếch đại collector chung (common-collector) còn được gọi là mạch theo emitter (emitter-follower).
- Điện áp đầu ra của mạch khuếch đại collector chung (common-collector) sẽ cùng pha với điện áp vào, khiến mạch collector chung (common-collector) là một mạch khuếch đại *không đảo* (non-inverting).
- Độ lợi dòng điện của mạch khuếch đại collector chung (common-collector) bằng β cộng 1. Độ lợi điện áp xấp xỉ bằng 1 (trong thực tế, nhỏ hơn một chút).
- *Cặp Darlington* (Darlington pair) là một cặp transistor “cõng” lên nhau sao cho emitter của transistor này cấp dòng điện cho base của transistor kia theo kiểu collector chung (common-collector). Kết quả là độ lợi dòng điện tổng bằng tích (phép nhân) các độ lợi dòng điện collector chung (common-collector) riêng của chúng (β cộng 1).

## 4.7 Mạch khuếch đại base chung (common-base)

Cấu hình khuếch đại transistor cuối cùng (Hình 4.52) ta cần nghiên cứu là *base chung* (common-base). Cấu hình này phức tạp hơn hai cấu hình kia, và ít phổ biến hơn do các đặc tính hoạt động kỳ lạ của nó.

Nó được gọi là cấu hình *base chung* (common-base) vì (gác nguồn power DC sang một bên), nguồn tín hiệu và tải dùng chung base của transistor làm điểm nối chung như trong Hình 4.53.

Có lẽ đặc điểm nổi bật nhất của cấu hình này là nguồn tín hiệu vào phải mang toàn bộ dòng điện emitter của transistor, như được chỉ ra bởi các mũi tên đậm trong hình minh hoạ đầu tiên. Như ta biết, dòng điện emitter lớn hơn mọi dòng điện khác trong transistor, vì nó là tổng của dòng điện base và dòng điện collector. Trong hai cấu hình khuếch đại trước, nguồn tín hiệu được nối vào chân base của transistor, nhờ đó chịu dòng điện *nhỏ nhất* có thể.

![](images/p220_1.png)

Hình 4.52: Mạch khuếch đại base chung (Common-base)

![](images/p220_2.png)

Hình 4.53: Mạch khuếch đại base chung (Common-base): Đầu vào giữa emitter và base, đầu ra giữa collector và base.

Vì dòng điện vào vượt quá mọi dòng điện khác trong mạch, kể cả dòng điện đầu ra, độ lợi dòng điện của mạch khuếch đại này thực ra *nhỏ hơn 1* (hãy để ý R<sub>load</sub> được nối vào collector, nên mang dòng điện hơi nhỏ hơn nguồn tín hiệu). Nói cách khác, nó *làm suy giảm* dòng điện thay vì *khuếch đại* nó. Với các cấu hình khuếch đại emitter chung (common-emitter) và collector chung (common-collector), tham số transistor gắn chặt nhất với độ lợi là β. Trong mạch base chung (common-base), ta theo dõi một tham số transistor cơ bản khác: tỷ số giữa dòng điện collector và dòng điện emitter, một phân số luôn nhỏ hơn 1. Giá trị phân số này của bất kỳ transistor nào được gọi là tỷ số *alpha*, hay tỷ số α.

Vì rõ ràng nó không thể tăng dòng điện tín hiệu, có vẻ hợp lý khi kỳ vọng nó tăng điện áp tín hiệu. Một mô phỏng SPICE của mạch trong Hình 4.54 sẽ chứng minh giả định đó.

![](images/p220_3.png)

Hình 4.54: Mạch base chung (Common-base) để phân tích SPICE DC.

Hãy để ý trong Hình 4.55 rằng điện áp đầu ra đi từ gần như không có gì (ngắt) lên 15.75 volt (bão hoà) khi điện áp vào được quét trong dải 0.6 volt tới 1.2 volt. Thực ra, đồ thị điện áp đầu ra không thấy tăng cho tới khi đầu vào khoảng 0.7 volt, và bị ngắt (nằm ngang) ở đầu vào khoảng 1.12 volt. Điều này thể hiện một độ lợi điện áp khá lớn, với khoảng điện áp đầu ra 15.75 volt và khoảng điện áp vào chỉ 0.42 volt: tỷ số độ lợi 37.5, tức 31.48 dB. Cũng hãy để ý điện áp đầu ra (đo trên R<sub>load</sub>) thực ra vượt quá nguồn cấp (15 volt) khi bão hoà, do hiệu ứng nối tiếp cùng chiều (series-aiding) của nguồn điện áp vào.

![](images/p221_1.png)

```
common-base
amplifier
vin 0 1
r1 1 2 100
q1 4 0 2 mod1
v1 3 0 dc 15
rload 3 4 5k
.model mod1 npn
.dc vin 0.6 1.2
.02
.plot dc v(3,4)
.end
```

Hình 4.55: Hàm truyền DC của mạch khuếch đại base chung (Common-base).

Loạt phân tích SPICE thứ hai (mạch trong Hình 4.56) với một nguồn tín hiệu AC (và điện áp phân cực DC) cho thấy cùng câu chuyện: độ lợi điện áp cao

![](images/p221_2.png)

Hình 4.56: Mạch base chung (Common-base) để phân tích SPICE AC.

Như bạn thấy, các dạng sóng vào và ra trong Hình 4.57 cùng pha với nhau. Điều này cho ta biết mạch khuếch đại base chung (common-base) là mạch không đảo (non-inverting).

Phân tích SPICE AC trong Bảng 4.4 ở một tần số duy nhất 2 kHz cung cấp điện áp vào và ra để tính độ lợi.

![](images/p222_1.png)

```
common-base
amplifier
vin 5 2 sin (0
0.12 2000 0 0)
vbias 0 1  dc 0.95
r1 2 1 100
q1 4 0 5 mod1
v1 3 0 dc 15
rload 3 4 5k
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(5,2)
v(4)
.end
```

Hình 4.57:

Bảng 4.4: Phân tích AC base chung (Common-base) ở 2 kHz– netlist kèm theo đầu ra.

```
common-base amplifier
vin 5 2  ac 0.1 sin
vbias 0 1  dc 0.95
r1 2 1 100
q1 4 0 5 mod1
v1 3 0 dc 15
rload 3 4 5k
.model mod1 npn
.ac dec 1 2000 2000
.print ac vm(5,2) vm(4,3)
.end
frequency       mag(v(5,2))     mag(v(4,3))
--------------------------------------------
0.000000e+00    1.000000e-01    4.273864e+00
```

Các con số điện áp từ phân tích thứ hai (Bảng 4.4) cho thấy độ lợi điện áp 42.74 (4.274 V / 0.1 V), tức 32.617 dB:

![](images/p223_1.png)

Đây là một góc nhìn khác của mạch trong Hình 4.58, tóm tắt quan hệ pha và độ dịch DC (offset) của các tín hiệu khác nhau trong mạch vừa mô phỏng.

![](images/p223_2.png)

Hình 4.58: Quan hệ pha và độ dịch mức của mạch khuếch đại base chung NPN.

. . . và với transistor PNP: Hình 4.59.

Dự đoán độ lợi điện áp của cấu hình khuếch đại base chung (common-base) khá khó, và liên quan tới các xấp xỉ về hành vi transistor khó đo trực tiếp. Không như các cấu hình khuếch đại khác, nơi độ lợi điện áp hoặc được đặt bằng tỷ số của hai resistor (emitter chung (common-emitter)), hoặc cố định ở một giá trị không thay đổi được (collector chung (common-collector)), độ lợi điện áp của mạch khuếch đại base chung (common-base) phụ thuộc phần lớn vào lượng phân cực DC trên tín hiệu vào. Hoá ra điện trở bên trong transistor giữa emitter và base đóng vai trò chính trong việc quyết định độ lợi điện áp, và điện trở này thay đổi theo các mức dòng điện khác nhau qua emitter.

Dù hiện tượng này khó giải thích, nó khá dễ minh hoạ bằng mô phỏng máy tính. Điều tôi sắp làm ở đây là chạy vài mô phỏng SPICE trên một mạch khuếch đại base chung (common-base) (Hình 4.56), thay đổi nhẹ điện áp phân cực DC (vbias trong Hình 4.60 ) trong khi giữ biên độ tín hiệu AC và mọi tham số mạch khác không đổi. Khi độ lợi điện áp thay đổi từ mô phỏng này sang mô phỏng khác, sẽ ghi nhận được các biên độ điện áp đầu ra khác nhau.

![](images/p224_1.png)

Hình 4.59: Quan hệ pha và độ dịch mức của mạch khuếch đại base chung PNP.

Dù tất cả các phân tích này sẽ được thực hiện ở chế độ “hàm truyền” (transfer function), mỗi phân tích trước tiên đều được “kiểm chứng” ở chế độ phân tích quá độ (điện áp vẽ theo thời gian) để bảo đảm toàn bộ sóng được tái tạo trung thực và không bị “xén” do phân cực không đúng. Xem ”*.tran 0.02m 0.78m” trong Hình 4.60, câu lệnh phân tích quá độ đã bị “chú thích hoá” (commented out). Không thể tính độ lợi dựa trên các dạng sóng bị méo. SPICE có thể tính độ lợi DC tín hiệu nhỏ cho ta bằng câu lệnh “.tf v(4) vin”. Đầu ra là **v(4)** và đầu vào là **vin**.

Tại dòng lệnh, **spice -b filename.cir** tạo ra một bản in đầu ra nhờ câu lệnh **.tf**: transfer_function (hàm truyền), output_impedance (trở kháng ra) và input_impedance (trở kháng vào). Danh sách đầu ra rút gọn là từ các lần chạy với **vbias** ở 0.85, 0.90, 0.95, 1.00 V như ghi trong Bảng 4.5.

Một xu hướng hẳn đã rõ trong Bảng 4.5. Khi điện áp phân cực DC tăng, độ lợi điện áp (transfer_function) cũng tăng. Ta thấy độ lợi điện áp đang tăng vì mỗi mô phỏng tiếp theo (vbias= 0.85, 0.8753, 0.90, 0.95, 1.00 V) lần lượt cho độ lợi lớn hơn (transfer_function= 37.6, 39.4 40.8, 42.7, 44.0). Các thay đổi phần lớn là do những biến động cực nhỏ của điện áp phân cực.

Ba dòng cuối của Bảng 4.5(phải) cho thấy độ lợi dòng điện **I(v1)/Iin** là 0.99. (Hai dòng cuối có vẻ không hợp lệ.) Điều này hợp lý với β =100; α= β/(β +1), α=0.99=100/(100-1) *(ghi chú: đúng là 100/(100+1))*. Sự kết hợp giữa độ lợi dòng điện thấp (luôn nhỏ hơn 1) và độ lợi điện áp khá khó dự đoán cùng chống lại thiết kế base chung (common-base), khiến nó chỉ có ít ứng dụng thực tế.

Những ứng dụng ít ỏi đó gồm các bộ khuếch đại tần số vô tuyến. Base nối đất giúp che chắn đầu vào ở emitter khỏi đầu ra collector, ngăn sự mất ổn định trong các bộ khuếch đại RF. Cấu hình base chung dùng được ở tần số cao hơn so với emitter chung hay collector chung. Xem “Bộ khuếch đại power RF 750 mW base chung (common-base) lớp C” (trang 441). Để xem một mạch công phu hơn, xem “Bộ khuếch đại base chung (common-base) tín hiệu nhỏ (small-signal) độ lợi cao lớp A” (trang 442).

- **ÔN TẬP:**
- Mạch khuếch đại transistor *base chung* (Common-base) được gọi như vậy (so-called) vì các điểm điện áp vào và ra dùng chung chân base của transistor, không tính tới nguồn cấp nào.
- Độ lợi dòng điện của mạch khuếch đại base chung (common-base) luôn nhỏ hơn 1. Độ lợi điện áp là hàm của điện trở vào và điện trở ra, và cả điện trở bên trong của tiếp giáp emitter-base, vốn thay đổi theo biến động của điện áp phân cực DC. Chỉ cần nói rằng độ lợi điện áp của mạch khuếch đại base chung (common-base) có thể rất cao.

```
                           common-base amp current gain
                           Iin 55 5 0A
                           vin 55 2  sin (0 0.12 2000 0
                           0)
                           vbias 0 1  dc 0.8753
                           r1 2 1 100
                           q1 4 0 5 mod1
                           v1 3 0 dc 15
common-base amp            rload 3 4 5k
vbias=0.85V                .model mod1 npn
vin 5 2  sin (0 0.12 2000  *.tran 0.02m 0.78m
0 0)                       .tf I(v1) Iin
vbias 0 1  dc 0.85         .end
r1 2 1 100                 Transfer function
q1 4 0 5 mod1              information:
v1 3 0 dc 15               transfer function =
rload 3 4 5k               9.900990e-01
.model mod1 npn            iin input impedance =
*.tran 0.02m 0.78m         9.900923e+11
.tf v(4) vin               v1 output impedance =
.end                       1.000000e+20
```

Hình 4.60: Net list SPICE: Base chung (Common-base), hàm truyền (độ lợi điện áp) với nhiều điện áp phân cực DC khác nhau. Net list SPICE: Độ lợi dòng điện của mạch khuếch đại base chung (Common-base); Lưu ý câu lệnh .tf v(4) vin. Hàm truyền cho độ lợi dòng điện DC I(vin)/Iin; Lưu ý câu lệnh .tf I(vin) Iin.

Bảng 4.5: Đầu ra SPICE: Hàm truyền của mạch base chung (Common-base).

```
Circuit: common-base amp vbias=0.85V
transfer_function = 3.756565e+01
output_impedance_at_v(4) = 5.000000e+03
vin#input_impedance = 1.317825e+02

Circuit: common-base amp vbias=0.8753V Ic=1 mA
Transfer function information:
transfer_function = 3.942567e+01
output_impedance_at_v(4) = 5.000000e+03
vin#input_impedance = 1.255653e+02

Circuit: common-base amp vbias=0.9V
transfer_function = 4.079542e+01
output_impedance_at_v(4) = 5.000000e+03
vin#input_impedance = 1.213493e+02

Circuit: common-base amp vbias=0.95V
transfer_function = 4.273864e+01
output_impedance_at_v(4) = 5.000000e+03
vin#input_impedance = 1.158318e+02

Circuit: common-base amp vbias=1.00V
transfer_function = 4.401137e+01
output_impedance_at_v(4) = 5.000000e+03
vin#input_impedance = 1.124822e+02
```

- Tỷ số dòng điện collector trên dòng điện emitter của transistor được gọi là α. Giá trị α của bất kỳ transistor nào luôn nhỏ hơn đơn vị, hay nói cách khác, nhỏ hơn 1.

## 4.8 Mạch khuếch đại cascode

Dù mạch khuếch đại C-B (base chung (common-base)) được biết đến với băng thông rộng hơn cấu hình C-E (emitter chung (common-emitter)), trở kháng vào thấp (hàng chục Ω) của C-B là một hạn chế đối với nhiều ứng dụng. Giải pháp là đặt trước tầng C-B một tầng C-E độ lợi thấp có trở kháng vào khá cao (hàng kΩ). Xem Hình 4.61. Các tầng ở cấu hình *cascode*, xếp chồng nối tiếp, khác với ghép tầng (cascade) trong một chuỗi khuếch đại tiêu chuẩn. Xem “Mạch khuếch đại emitter chung (common-emitter) ba tầng ghép tụ” (trang 253) để có ví dụ về ghép tầng (cascade). Cấu hình khuếch đại cascode vừa có băng thông rộng vừa có trở kháng vào khá cao.

![](images/p227_1.png)

Hình 4.61: Mạch khuếch đại cascode là sự kết hợp emitter chung (common-emitter) và base chung (common-base). Đây là mạch tương đương AC với pin và tụ điện được thay bằng ngắn mạch.

Chìa khoá để hiểu băng thông rộng của cấu hình cascode là *hiệu ứng Miller* (Miller effect). (trang 277) là phép nhân điện dung collector-base, thứ ăn mòn băng thông, với độ lợi điện áp A<sub>v</sub>. Điện dung C-B này nhỏ hơn điện dung E-B. Vì vậy, người ta có thể nghĩ rằng điện dung C-B sẽ ít ảnh hưởng. Tuy nhiên, trong cấu hình C-E, tín hiệu đầu ra collector ngược pha với đầu vào ở base. Tín hiệu collector ghép ngược trở lại qua điện dung sẽ chống lại tín hiệu base. Hơn nữa, hồi tiếp từ collector lớn hơn tín hiệu base (1-A<sub>v</sub>) lần. Hãy nhớ rằng A<sub>v</sub> là số âm đối với mạch khuếch đại C-E đảo. Vì vậy, điện dung C-B nhỏ trông như lớn hơn giá trị thực của nó (1+A|<sub>v</sub>|) lần. Hồi tiếp điện dung làm giảm độ lợi này tăng theo tần số, làm giảm đáp ứng tần số cao của mạch khuếch đại C-E.

Độ lợi điện áp xấp xỉ của mạch khuếch đại C-E trong Hình 4.62 là -R<sub>L</sub>/r<sub>EE</sub>. Dòng điện emitter được đặt ở 1.0 mA bằng phân cực. R<sub>EE</sub>= 26mV/I<sub>E</sub> = 26mV/1.0ma = 26 Ω. Vì vậy, A<sub>v</sub> = -R<sub>L</sub>/R<sub>EE</sub> = -4700/26 = -181. Datasheet pn2222 ghi C<sub>cbo</sub> = 8 pF.[5] Điện dung miller là C<sub>cbo</sub> (1-A<sub>v</sub>). Độ lợi A<sub>v</sub> = -181, âm vì đây là độ lợi đảo. C<sub>miller</sub> = C<sub>cbo</sub>(1-A<sub>v</sub>) = 8pF(1-(-181)=1456pF

Cấu hình base chung (common-base) không chịu hiệu ứng Miller vì base nối đất che chắn tín hiệu collector khỏi bị hồi tiếp về đầu vào emitter. Vì vậy, mạch khuếch đại C-B có đáp ứng tần số cao tốt hơn. Để có trở kháng vào khá cao, tầng C-E vẫn cần thiết. Mấu chốt là giảm độ lợi của tầng C-E (xuống khoảng 1), việc này làm giảm hồi tiếp C-B do hiệu ứng Miller xuống 1·C<sub>CBO</sub>. Tổng hồi tiếp C-B là điện dung hồi tiếp 1·C<sub>CB</sub> cộng điện dung thực C<sub>CB</sub>, tổng cộng là 2·C<sub>CBO</sub>. Đây là mức giảm đáng kể so với 181·C<sub>CBO</sub>. Điện dung miller của tầng C-E độ lợi -2 *(ghi chú: đúng là -1)* là C<sub>miller</sub> = C<sub>cbo</sub> (1-A<sub>v</sub>)= C<sub>miller</sub> = C<sub>cbo</sub>(1-(-1)) = C<sub>cbo</sub>·2.

Cách giảm độ lợi emitter chung (common-emitter) là giảm điện trở tải. Độ lợi của mạch khuếch đại C-E xấp xỉ bằng R<sub>C</sub>/R<sub>E</sub>. Điện trở emitter bên trong r<sub>EE</sub> ở dòng điện emitter 1mA là 26Ω. Để biết chi tiết về 26Ω, xem “Suy ra R<sub>EE</sub>”, xem (trang 241). Tải collector R<sub>C</sub> là điện trở của emitter tầng C-B đặt tải lên tầng C-E, lại là 26Ω. Độ lợi mạch khuếch đại CE xấp xỉ bằng A<sub>v</sub> = R<sub>C</sub>/R<sub>E</sub>=26/26=1. Điện dung Miller này là C<sub>miller</sub> = C<sub>cbo</sub> (1-A<sub>v</sub>) = 8pF(1-(-1)=16pF. Giờ ta có một tầng C-E trở kháng vào khá cao mà không chịu hiệu ứng Miller, nhưng không có độ lợi điện áp dB nào ở C-E. Tầng C-B cho độ lợi điện áp cao, A<sub>V</sub> = -181. Độ lợi dòng điện của cascode là β của tầng C-E, 1 của C-B, tổng cộng là β. Vì vậy, cascode có trở kháng vào khá cao của C-E, độ lợi tốt, và băng thông tốt của C-B.

![](images/p228_1.png)

Hình 4.62: SPICE: Cascode và emitter chung (common-emitter) để so sánh.

Phiên bản SPICE của cả mạch khuếch đại cascode lẫn, để so sánh, một mạch khuếch đại emitter chung (common-emitter) được vẽ trong Hình 4.62. Netlist nằm trong Bảng 4.6. Nguồn AC V3 điều khiển cả hai mạch khuếch đại qua node 4. Các resistor phân cực cho mạch này được tính trong một bài toán ví dụ (trang 246).

Các dạng sóng trong Hình 4.63 cho thấy hoạt động của tầng cascode. Tín hiệu vào được hiển thị nhân với 10 để có thể vẽ cùng các đầu ra. Lưu ý rằng các đầu ra Cascode, Common-emitter và Va (điểm trung gian) đều bị đảo so với đầu vào. Cả Cascode lẫn Common emitter đều có đầu ra biên độ lớn. Điểm Va có mức DC khoảng 10V, khoảng giữa 20V và đất. Tín hiệu lớn hơn mức có thể giải thích bằng độ lợi C-E bằng 1, Nó lớn hơn dự kiến ba lần.

![](images/p229_1.png)

Hình 4.63: Các dạng sóng SPICE. Lưu ý rằng Input được nhân với 10 để dễ nhìn.

![](images/p229_2.png)

Hình 4.64: Băng thông của cascode so với emitter chung (common-emitter).

Bảng 4.6: Netlist SPICE để in điện áp vào và ra AC.

```
*SPICE circuit <03502.eps> from XCircuit v3.20
V1 19 0 10
Q1 13 15 0 q2n2222
Q2 3 2 A q2n2222
R1 19 13 4.7k
V2 16 0 1.5
C1 4 15 10n
R2 15 16 80k
Q3 A 5 0 q2n2222
V3 4 6 SIN(0 0.1 1k)  ac 1
R3 1 2 80k
R4 3 9 4.7k
C2 2 0 10n
C3 4 5 10n
R5 5 6 80k
V4 1 0 11.5
V5 9 0 20
V6 6 0 1.5
.model q2n2222 npn (is=19f bf=150
+ vaf=100 ikf=0.18 ise=50p ne=2.5 br=7.5
+ var=6.4 ikr=12m isc=8.7p nc=1.2 rb=50
+ re=0.4 rc=0.3 cje=26p tf=0.5n
+ cjc=11p tr=7n xtb=1.5 kf=0.032f af=1)
.tran 1u 5m
.AC DEC 10 1k 100Meg
.end
```

Hình 4.64 cho thấy đáp ứng tần số của cả mạch khuếch đại cascode lẫn emitter chung (common-emitter). Các câu lệnh SPICE đảm nhiệm phân tích AC, trích từ listing:

```
V3 4 6 SIN(0 0.1 1k)  ac 1
.AC DEC 10 1k 100Meg
```

Lưu ý rằng “ac 1” là cần thiết ở cuối câu lệnh V3. Cascode có độ lợi dải giữa (mid-band) tốt hơn một chút. Tuy nhiên, điều ta chủ yếu quan tâm là băng thông đo tại các điểm -3dB, giảm so với độ lợi dải giữa của mỗi mạch khuếch đại. Điều này được thể hiện bằng các đường liền thẳng đứng trong Hình 4.64. Cũng có thể in dữ liệu cần quan tâm ra màn hình từ nutmeg, trình xem đồ hoạ của SPICE (lệnh, dòng đầu tiên):

```
nutmeg 6 -> print frequency db(vm(3)) db(vm(13))
Index   frequency     db(vm(3))  db(vm(13))
22      0.158MHz      47.54      45.41
33      1.995MHz      46.95      42.06
37      5.012MHz      44.63      36.17
```

Index 22 cho độ lợi dB dải giữa của Cascode vm(3)=47.5dB và của Common-emitter vm(13)=45.4dB. Trong số nhiều dòng được in ra, Index 33 là gần nhất với mức giảm 3dB so với 45.4dB, ở 42.0dB cho mạch Common-emitter. Tần số tương ứng với Index 33 xấp xỉ 2Mhz, là băng thông của mạch emitter chung (common-emitter). Index 37 vm(3)=44.6db xấp xỉ giảm 3db so với 47.5db. Tần số tương ứng với Index37 là 5Mhz, là băng thông của cascode. Vì vậy, mạch khuếch đại cascode có băng thông rộng hơn. Ta không quan tâm tới sự suy giảm độ lợi ở tần số thấp. Nó là do các tụ điện, có thể khắc phục bằng các tụ lớn hơn.

Băng thông 5MHz của ví dụ cascode, dù tốt hơn ví dụ emitter chung (common-emitter), không phải là mẫu mực cho một bộ khuếch đại RF (tần số vô tuyến). Nên dùng một cặp transistor RF hoặc vi ba có điện dung giữa các điện cực thấp hơn để có băng thông cao hơn. Trước khi phát minh ra MOSFET cổng kép RF, có thể bắt gặp mạch khuếch đại cascode BJT trong các bộ điều hưởng TV UHF (ultra high frequency, tần số siêu cao).

- ÔN TẬP
- Mạch khuếch đại *cascode* gồm một tầng emitter chung (common-emitter) được đặt tải bởi emitter của một tầng base chung (common-base).
- Tầng C-E chịu tải nặng có độ lợi thấp bằng 1, vượt qua được *hiệu ứng Miller*
- Mạch khuếch đại cascode có độ lợi cao, trở kháng vào khá cao, trở kháng ra cao, và băng thông rộng.

## 4.9 Các kỹ thuật phân cực

Trong mục emitter chung (common-emitter) của chương này, ta đã thấy một phân tích SPICE trong đó dạng sóng đầu ra giống dạng chỉnh lưu nửa sóng (half-wave): chỉ một nửa dạng sóng vào được tái tạo, nửa kia bị cắt bỏ hoàn toàn. Vì mục đích của ta khi đó là tái tạo toàn bộ dạng sóng, điều này là một vấn đề. Giải pháp cho vấn đề này là cộng thêm một điện áp phân cực nhỏ vào đầu vào bộ khuếch đại để transistor ở chế độ tích cực suốt toàn bộ chu kỳ sóng. Phần cộng thêm này được gọi là *điện áp phân cực* (bias voltage).

Đầu ra nửa sóng (half-wave) không phải là vấn đề với một số ứng dụng. Thực ra, một số ứng dụng có thể *cần* đúng kiểu khuếch đại này. Vì có thể cho bộ khuếch đại hoạt động ở các chế độ khác ngoài tái tạo toàn sóng (full-wave), và các ứng dụng cụ thể cần các dải tái tạo khác nhau, nên việc mô tả mức độ một bộ khuếch đại tái tạo dạng sóng vào bằng cách xếp nó theo *lớp* (class) là hữu ích. Hoạt động theo lớp của bộ khuếch đại được phân loại bằng các chữ cái: A, B, C và AB.

*Với hoạt động Lớp A*, toàn bộ dạng sóng vào được tái tạo trung thực. Dù tôi chưa giới thiệu khái niệm này hồi ở mục emitter chung (common-emitter), đây là điều ta mong đạt được trong các mô phỏng. Hoạt động Lớp A chỉ có thể đạt được khi transistor ở chế độ tích cực suốt thời gian, không bao giờ chạm tới ngắt hoặc bão hoà. Để đạt được điều này, điện áp phân cực DC đủ lớn thường được đặt ở mức cần thiết để đưa transistor tới đúng điểm giữa ngắt và bão hoà. Bằng cách này, tín hiệu vào AC sẽ được “căn giữa” hoàn hảo giữa các mức giới hạn tín hiệu cao và thấp của bộ khuếch đại.

![](images/p232_1.png)

Hình 4.65: Lớp A: Đầu ra của bộ khuếch đại tái tạo trung thực đầu vào.

Hoạt động *Lớp B* là điều ta đã có lần đầu tiên đặt một tín hiệu AC vào mạch khuếch đại emitter chung (common-emitter) mà không có điện áp phân cực DC. Transistor ở chế độ tích cực một nửa thời gian, và nửa còn lại ở chế độ ngắt khi điện áp vào quá thấp (hoặc thậm chí sai cực tính!) để phân cực thuận (forward-bias) tiếp giáp base-emitter của nó.

![](images/p232_2.png)

Hình 4.66: Lớp B: Phân cực sao cho một nửa (180<sup>o</sup>) dạng sóng được tái tạo.

Tự bản thân nó, một bộ khuếch đại hoạt động ở chế độ lớp B không mấy hữu ích. Trong hầu hết trường hợp, sự méo nghiêm trọng gây ra cho dạng sóng do loại bỏ một nửa của nó là không chấp nhận được. Tuy nhiên, hoạt động lớp B là một chế độ phân cực hữu ích nếu hai bộ khuếch đại hoạt động thành một cặp *đẩy-kéo* (push-pull), mỗi bộ khuếch đại chỉ xử lý một nửa dạng sóng tại một thời điểm:

![](images/p233_1.png)

Hình 4.67: Mạch khuếch đại đẩy kéo lớp B: Mỗi transistor tái tạo một nửa dạng sóng. Ghép hai nửa lại tạo ra bản tái tạo trung thực của toàn bộ sóng.

Transistor Q<sub>1</sub> “đẩy” (đưa điện áp đầu ra theo chiều dương so với đất), trong khi transistor Q<sub>2</sub> “kéo” điện áp đầu ra (theo chiều âm, về phía 0 volt so với đất). Xét riêng, mỗi transistor này hoạt động ở chế độ lớp B, chỉ tích cực trong một nửa (one-half) chu kỳ dạng sóng vào. Tuy nhiên, cùng nhau, cả hai hoạt động như một đội để tạo ra dạng sóng đầu ra giống hệt dạng sóng vào về hình dạng.

Một ưu điểm rõ rệt của thiết kế khuếch đại lớp B (đẩy-kéo (push-pull)) so với thiết kế lớp A là khả năng cho power đầu ra lớn hơn. Với thiết kế lớp A, transistor tiêu tán năng lượng đáng kể dưới dạng nhiệt vì nó không bao giờ ngừng dẫn dòng điện. Tại mọi điểm trong chu kỳ sóng, nó ở chế độ tích cực (dẫn), dẫn dòng điện đáng kể và có sụt áp đáng kể. Có một lượng power đáng kể bị transistor tiêu tán suốt chu kỳ. Trong thiết kế lớp B, mỗi transistor ở chế độ ngắt một nửa thời gian, khi đó nó tiêu tán power bằng không (dòng điện bằng không = tiêu tán power bằng không). Điều này cho mỗi transistor thời gian “nghỉ” và nguội đi trong khi transistor kia gánh tải. Bộ khuếch đại lớp A có thiết kế đơn giản hơn, nhưng thường bị giới hạn ở các ứng dụng tín hiệu power thấp (low-power) vì lý do đơn giản là sự tiêu tán nhiệt của transistor.

Một lớp hoạt động khuếch đại khác gọi là *lớp AB*, nằm đâu đó giữa lớp A và lớp B: transistor dẫn dòng điện hơn 50% nhưng dưới 100% thời gian.

Nếu phân cực tín hiệu vào của bộ khuếch đại hơi âm (ngược với cực tính phân cực cho hoạt động lớp A), dạng sóng đầu ra sẽ bị “xén” nhiều hơn so với khi phân cực lớp B, dẫn tới hoạt động trong đó transistor ở chế độ ngắt phần lớn thời gian:

![](images/p234_1.png)

Hình 4.68: Lớp C: Dẫn trong ít hơn nửa chu kỳ (< 180<sup>o</sup>).

Thoạt đầu, cách làm này có vẻ hoàn toàn vô nghĩa. Rốt cuộc, một bộ khuếch đại xén dạng sóng tệ như thế này thì hữu ích được đến đâu? Nếu đầu ra được dùng trực tiếp mà không qua xử lý gì, nó quả thực có công dụng đáng ngờ. Tuy nhiên, khi áp dụng một mạch bể (tổ hợp cuộn cảm-tụ điện (inductor-capacitor) cộng hưởng song song) vào đầu ra, các xung đầu ra thỉnh thoảng do bộ khuếch đại tạo ra có thể khởi động một dao động tần số cao hơn (higher-frequency) được mạch bể duy trì. Có thể ví điều này với một cỗ máy trong đó một bánh đà nặng thỉnh thoảng được “đá” một cái để giữ nó quay:

![](images/p234_2.png)

Hình 4.69: Mạch khuếch đại lớp C điều khiển một mạch cộng hưởng.

Được gọi là hoạt động *lớp C*, cách làm này cũng có hiệu suất power cao vì (các) transistor ở chế độ ngắt phần lớn thời gian, khi đó chúng tiêu tán power bằng không. Tốc độ suy giảm dạng sóng đầu ra (biên độ dao động giảm dần giữa các “cú đá” từ bộ khuếch đại) được phóng đại ở đây để dễ minh hoạ. Vì có mạch bể đã điều hưởng ở đầu ra, mạch này chỉ dùng được để khuếch đại các tín hiệu có biên độ xác định, cố định. Bộ khuếch đại lớp C có thể được dùng trong máy phát thanh FM (frequency modulation, điều tần). Tuy nhiên, bộ khuếch đại lớp C không thể khuếch đại trực tiếp tín hiệu AM (amplitude modulated, điều biên) do méo.

Một kiểu hoạt động khuếch đại khác, khác hẳn Lớp A, B, AB hay C, được gọi là *Lớp D*. Nó không đạt được bằng cách đặt một mức điện áp phân cực cụ thể như các lớp hoạt động khác, mà đòi hỏi thiết kế lại (re-design) triệt để chính mạch khuếch đại. Hơi sớm trong chương này để khảo sát chính xác cách một bộ khuếch đại lớp D được chế tạo, nhưng không quá sớm để bàn về nguyên lý hoạt động cơ bản của nó.

Bộ khuếch đại lớp D tái tạo hình dạng của dạng sóng điện áp vào bằng cách tạo ra một đầu ra sóng vuông xung nhanh (rapidly-pulsing). Chu kỳ làm việc (duty cycle) của dạng sóng đầu ra này (thời gian “bật” so với tổng thời gian chu kỳ) thay đổi theo biên độ tức thời của tín hiệu vào. Các đồ thị trong (Hình 4.70 minh hoạ nguyên lý này.

Điện áp tức thời của tín hiệu vào càng lớn, chu kỳ làm việc của xung sóng vuông đầu ra càng lớn. Nếu có thể nêu ra một mục tiêu nào của thiết kế lớp D, thì đó là tránh cho transistor hoạt động ở chế độ tích cực (active-mode). Vì transistor đầu ra của bộ khuếch đại lớp D không bao giờ ở chế độ tích cực, chỉ ngắt hoặc bão hoà, nên nó sẽ tiêu tán rất ít năng lượng nhiệt. Điều này cho bộ khuếch đại hiệu suất power rất cao. Dĩ nhiên, nhược điểm của chiến lược này là sự hiện diện áp đảo của các hài ở đầu ra. May mắn là vì các tần số hài này thường lớn hơn nhiều so với tần số của tín hiệu vào, chúng có thể được lọc bỏ khá dễ dàng bằng một bộ lọc thông thấp (low-pass), cho ra đầu ra giống dạng sóng tín hiệu vào ban đầu hơn. Công nghệ lớp D thường thấy ở những nơi gặp mức power cực cao và tần số tương đối thấp, như trong các bộ nghịch lưu công nghiệp (thiết bị chuyển power DC thành AC để chạy động cơ và các thiết bị lớn khác) và các bộ khuếch đại âm thanh hiệu năng cao (high-performance).

![](images/p235_1.png)

Hình 4.70: Bộ khuếch đại lớp D: Tín hiệu vào và đầu ra chưa lọc.

Một thuật ngữ bạn nhiều khả năng sẽ gặp khi học điện tử là *tĩnh* (quiescent), một từ bổ nghĩa chỉ điều kiện đầu vào bằng không của một mạch. Ví dụ, dòng điện tĩnh là lượng dòng điện trong mạch khi không có điện áp tín hiệu vào nào được đặt vào. Điện áp phân cực trong mạch transistor buộc transistor hoạt động ở một mức dòng điện collector khác khi điện áp tín hiệu vào bằng không so với khi không có điện áp phân cực đó. Vì vậy, lượng phân cực trong một mạch khuếch đại quyết định các giá trị tĩnh của nó.

Trong bộ khuếch đại lớp A, dòng điện tĩnh phải bằng đúng một nửa giá trị bão hoà của nó (nằm giữa bão hoà và ngắt, mà theo định nghĩa ngắt bằng không). Bộ khuếch đại lớp B và lớp C có giá trị dòng điện tĩnh bằng không, vì chúng được cho là ở trạng thái ngắt khi không có tín hiệu. Bộ khuếch đại lớp AB có giá trị dòng điện tĩnh rất thấp, ngay trên mức ngắt. Để minh hoạ điều này bằng đồ thị, đôi khi người ta vẽ một “đường tải” (load line) chồng lên họ đường đặc tính của transistor để minh hoạ dải hoạt động của nó khi được nối với một điện trở tải có giá trị xác định như trong Hình 4.71.

Đường tải là đồ thị điện áp collector-emitter (collector-to-emitter) theo một dải dòng điện collector. Ở góc dưới bên phải (lower-right) của đường tải, điện áp ở mức tối đa và dòng điện bằng không, biểu diễn tình trạng ngắt. Ở góc trên bên trái (upper-left) của đường, điện áp bằng không trong khi dòng điện ở mức tối đa, biểu diễn tình trạng bão hoà. Các chấm đánh dấu nơi đường tải cắt các đường cong transistor khác nhau biểu diễn các điều kiện hoạt động thực tế cho các dòng điện base tương ứng.

![](images/p236_1.png)

Hình 4.71: Ví dụ đường tải vẽ trên họ đường đặc tính transistor, từ V<sub>supply</sub> tới dòng điện bão hoà.

Các điều kiện hoạt động tĩnh có thể được thể hiện trên đồ thị này dưới dạng một chấm duy nhất trên đường tải. Với bộ khuếch đại lớp A, điểm tĩnh sẽ nằm ở giữa đường tải như trong (Hình 4.72.

![](images/p236_2.png)

Hình 4.72: Điểm tĩnh (chấm) cho lớp A.

Trong hình minh hoạ này, điểm tĩnh tình cờ rơi vào đường cong biểu diễn dòng điện base 40 µA. Nếu ta đổi điện trở tải trong mạch này thành một giá trị lớn hơn, nó sẽ ảnh hưởng tới độ dốc của đường tải, vì điện trở tải lớn hơn sẽ giới hạn dòng điện collector tối đa khi bão hoà, nhưng không thay đổi điện áp collector-emitter khi ngắt. Trên đồ thị, kết quả là một đường tải có điểm trên bên trái (upper-left) khác và cùng điểm dưới bên phải (lower-right) như trong (Hình 4.73)

![](images/p237_1.png)

Hình 4.73: Đường tải thu được khi tăng điện trở tải.

Hãy để ý đường tải mới không cắt đường cong 75 µA ở đoạn phẳng của nó như trước. Điều này rất quan trọng cần nhận ra, vì phần không nằm ngang (non-horizontal) của một đường đặc tính biểu diễn tình trạng bão hoà. Việc đường tải cắt đường cong 75 µA bên ngoài đoạn nằm ngang của đường cong có nghĩa là bộ khuếch đại sẽ bão hoà ở lượng dòng điện base đó. Việc tăng giá trị resistor tải là nguyên nhân khiến đường tải cắt đường cong 75 µA tại điểm mới này, và nó cho thấy bão hoà sẽ xảy ra ở một giá trị dòng điện base nhỏ hơn trước.

Với resistor tải cũ có giá trị thấp hơn (lower-value) trong mạch, dòng điện base 75 µA sẽ cho ra dòng điện collector tỷ lệ (dòng điện base nhân với β). Trong đồ thị đường tải đầu tiên, dòng điện base 75 µA cho dòng điện collector gần gấp đôi mức có được ở 40 µA, đúng như tỷ số β dự đoán. Tuy nhiên, dòng điện collector chỉ tăng chút ít giữa các dòng điện base 75 µA và 40 µA, vì transistor bắt đầu mất đủ điện áp collector-emitter để tiếp tục ổn định dòng điện collector.

Để duy trì hoạt động tuyến tính (không méo (no-distortion)), không nên cho bộ khuếch đại transistor hoạt động ở các điểm mà transistor sẽ bão hoà; tức là nơi đường tải có khả năng sẽ không rơi vào đoạn nằm ngang của một đường cong dòng điện collector. Ta sẽ phải thêm vài đường cong nữa vào đồ thị trong Hình 4.74 trước khi có thể biết ta có thể “đẩy” transistor này tới mức nào với dòng điện base tăng lên trước khi nó bão hoà.

Trên đồ thị này, có vẻ điểm có dòng điện cao nhất (highest-current) trên đường tải mà vẫn rơi vào đoạn thẳng của một đường cong là điểm trên đường cong 50 µA. Điểm mới này nên được coi là mức tín hiệu vào tối đa cho phép đối với hoạt động lớp A. Cũng đối với hoạt động lớp A, phân cực nên được đặt sao cho điểm tĩnh nằm giữa điểm tối đa mới này và điểm ngắt như trong Hình 4.75.

Giờ đã biết thêm một chút về hệ quả của các mức điện áp phân cực DC khác nhau, đã đến lúc khảo sát các kỹ thuật phân cực thực tế. Cho tới giờ, tôi đã vẽ một nguồn điện áp DC nhỏ (pin) mắc nối tiếp với tín hiệu vào AC để phân cực bộ khuếch đại cho bất kỳ lớp hoạt động mong muốn nào. Trong thực tế, việc nối một pin được hiệu chỉnh chính xác (precisely-calibrated) vào đầu vào của bộ khuếch đại đơn giản là không thực tế. Ngay cả nếu có thể đặt làm một pin cho ra đúng lượng điện áp cho bất kỳ yêu cầu phân cực nào, pin đó cũng sẽ không giữ mãi điện áp lúc sản xuất. Một khi nó bắt đầu xả và điện áp đầu ra của nó sụt xuống, bộ khuếch đại sẽ bắt đầu trôi về phía hoạt động lớp B.

![](images/p238_1.png)

Hình 4.74: Thêm các đường cong dòng điện base cho thấy chi tiết vùng bão hoà.

![](images/p238_2.png)

Hình 4.75: Điểm tĩnh mới tránh vùng bão hoà.

Lấy ví dụ mạch này, đã được minh hoạ ở mục emitter chung (common-emitter) cho một mô phỏng SPICE, trong Hình 4.76.

![](images/p239_1.png)

Hình 4.76: Phân cực bằng pin ở base không thực tế.

Pin “V<sub>bias</sub>” 2.3 volt đó sẽ không thực tế để đưa vào một mạch khuếch đại thực. Một cách thực tế hơn nhiều để có điện áp phân cực cho bộ khuếch đại này là tạo ra 2.3 volt cần thiết bằng một mạch chia áp nối trên pin 15 volt. Rốt cuộc, pin 15 volt đã có sẵn ở đó vì cần thiết, và mạch chia áp dễ thiết kế và lắp ráp. Hãy xem nó trông thế nào trong Hình 4.77.

![](images/p239_2.png)

Hình 4.77: Phân cực bằng mạch chia áp.

Nếu ta chọn một cặp giá trị resistor cho R<sub>2</sub> và R<sub>3</sub> sẽ tạo ra 2.3 volt trên R<sub>3</sub> từ tổng cộng 15 volt (chẳng hạn 8466 Ω cho R<sub>2</sub> và 1533 Ω cho R<sub>3</sub>), ta sẽ có giá trị mong muốn 2.3 volt giữa base và emitter để phân cực khi không có tín hiệu vào. Vấn đề duy nhất là cấu hình mạch này đặt nguồn tín hiệu vào AC trực tiếp song song với R<sub>3</sub> của mạch chia áp. Điều này không chấp nhận được, vì nguồn AC sẽ có xu hướng lấn át mọi điện áp DC rơi trên R<sub>3</sub>. Các linh kiện song song *phải* có cùng điện áp, nên nếu một nguồn điện áp AC được nối trực tiếp lên một resistor của mạch chia áp DC, nguồn AC sẽ “thắng” và sẽ không có điện áp phân cực DC nào được cộng vào tín hiệu.

Một cách để làm cho cách bố trí này hoạt động, dù có thể không rõ ngay *tại sao* nó hoạt động, là đặt một *tụ ghép* (coupling capacitor) giữa nguồn điện áp AC và mạch chia áp như trong Hình 4.78.

![](images/p240_1.png)

Hình 4.78: Tụ ghép ngăn phân cực từ mạch chia áp chạy vào bộ tạo tín hiệu.

Tụ điện tạo thành một bộ lọc thông cao (high-pass) giữa nguồn AC và mạch chia áp DC, cho gần như toàn bộ điện áp tín hiệu AC đi tới transistor trong khi chặn mọi điện áp DC khỏi bị nối tắt qua nguồn tín hiệu AC. Điều này dễ hiểu hơn nhiều nếu bạn hiểu định lý xếp chồng và cách nó hoạt động. Theo nguyên lý xếp chồng, bất kỳ mạch tuyến tính, song phương nào cũng có thể được phân tích từng phần bằng cách chỉ xét một nguồn power tại một thời điểm, rồi cộng đại số tác dụng của tất cả các nguồn power để có kết quả cuối cùng. Nếu ta tách tụ điện và mạch chia áp R<sub>2</sub>−−R<sub>3</sub> khỏi phần còn lại của bộ khuếch đại, có thể dễ hiểu hơn sự xếp chồng AC và DC này hoạt động thế nào.

Khi chỉ có nguồn tín hiệu AC tác dụng, và một tụ điện có trở kháng thấp tuỳ ý ở tần số tín hiệu, gần như toàn bộ điện áp AC xuất hiện trên R<sub>3</sub>:

Khi chỉ có nguồn DC tác dụng, tụ điện trông như một mạch hở, nên cả nó lẫn nguồn tín hiệu AC bị nối tắt đều sẽ không ảnh hưởng gì tới hoạt động của mạch chia áp R<sub>2</sub>−−R<sub>3</sub> trong Hình 4.80.

Kết hợp hai phân tích riêng biệt này trong Hình 4.81, ta có sự xếp chồng của (gần) 1.5 volt AC và 2.3 volt DC, sẵn sàng để nối vào base của transistor.

Nói thế đủ rồi – đã đến lúc mô phỏng SPICE toàn bộ mạch khuếch đại trong Hình 4.82. Ta sẽ dùng tụ điện giá trị 100 µF để có trở kháng thấp tuỳ ý (0.796 Ω) ở 2000 Hz:

Hãy để ý sự méo đáng kể ở dạng sóng đầu ra trong Hình 4.82. Sóng sin bị xén trong phần lớn nửa chu kỳ (half-cycle) âm của tín hiệu vào. Điều này cho biết transistor đang đi vào chế độ ngắt khi lẽ ra không được như vậy (tôi giả định mục tiêu là hoạt động lớp A như trước). Tại sao vậy? Kỹ thuật phân cực mới này lẽ ra phải cho ta đúng lượng điện áp phân cực DC như trước, phải không?

![](images/p241_1.png)

Hình 4.79: Do tụ ghép có trở kháng rất thấp ở tần số tín hiệu, nó hoạt động gần giống một đoạn dây dẫn, nên có thể bỏ qua ở bước này của phân tích xếp chồng.

![](images/p241_2.png)

Hình 4.80: Đối với phân tích DC, tụ điện trông như một mạch hở

![](images/p241_3.png)

Hình 4.81: Mạch kết hợp AC và DC.

![](images/p242_1.png)

```
voltage divider
biasing
vinput 1 0 sin (0
1.5 2000 0 0)
c1 1 5 100u
r1 5 2 1k
r2 4 5 8466
r3 5 0 1533
q1 3 2 0 mod1
rspkr 3 4 8
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(1,0)
i(v1)
.end
```

Hình 4.82: Mô phỏng SPICE phân cực bằng mạch chia áp.

Khi tụ điện và mạch resistor R<sub>2</sub>−−R<sub>3</sub> không mang tải, nó sẽ cung cấp đúng 2.3 volt phân cực DC. Tuy nhiên, một khi ta nối mạch này vào transistor, nó không còn ở trạng thái không tải nữa. Dòng điện được kéo qua base của transistor sẽ đặt tải lên mạch chia áp, nhờ đó làm giảm điện áp phân cực DC sẵn có cho transistor. Dùng model transistor nguồn dòng diode trong Hình 4.83 để minh hoạ, vấn đề phân cực trở nên rõ ràng.

![](images/p242_2.png)

Hình 4.83: Model diode transistor cho thấy mạch chia áp bị đặt tải.

Đầu ra của mạch chia áp không chỉ phụ thuộc vào kích thước các resistor cấu thành nó, mà còn phụ thuộc vào lượng dòng điện bị chia ra khỏi nó qua tải. Tiếp giáp PN base-emitter của transistor là một tải làm giảm điện áp DC rơi trên R<sub>3</sub>, vì dòng điện phân cực gộp với dòng điện của R<sub>3</sub> để đi qua R<sub>2</sub>, làm đảo lộn tỷ lệ chia trước đó được đặt bởi các giá trị điện trở của R<sub>2</sub> và R<sub>3</sub>. Để có điện áp phân cực DC 2.3 volt, giá trị của R<sub>2</sub> và/hoặc R<sub>3</sub> phải được điều chỉnh để bù cho tác dụng của tải do dòng điện base. Để *tăng* điện áp DC rơi trên R<sub>3</sub>, hãy giảm giá trị R<sub>2</sub>, tăng giá trị R<sub>3</sub>, hoặc cả hai.

![](images/p243_1.png)

```
voltage divider
biasing
vinput 1 0 sin (0
1.5 2000 0 0)
c1 1 5 100u
r1 5 2 1k
r2 4 5 6k  <--- R2
decreased to 6 k
r3 5 0 4k  <--- R3
increased to 4 k
q1 3 2 0 mod1
rspkr 3 4 8
v1 4 0 dc 15
.model mod1 npn
.tran 0.02m 0.78m
.plot tran v(1,0)
i(v1)
.end
```

Hình 4.84: Đầu ra không bị méo sau khi điều chỉnh R2 và R3.

Các giá trị resistor mới 6 kΩ và 4 kΩ (lần lượt là R<sub>2</sub> và R<sub>3</sub>) trong Hình 4.84 cho kết quả tái tạo dạng sóng lớp A, đúng như ta muốn.

- **ÔN TẬP:**
- Hoạt động *lớp A* là khi bộ khuếch đại được phân cực để ở chế độ tích cực suốt toàn bộ chu kỳ dạng sóng, nhờ đó tái tạo trung thực toàn bộ dạng sóng.
- Hoạt động *lớp B* là khi bộ khuếch đại được phân cực sao cho chỉ một nửa dạng sóng vào được tái tạo: hoặc nửa dương hoặc nửa âm. Transistor ở chế độ tích cực một nửa thời gian và ở chế độ ngắt một nửa thời gian. Các cặp transistor bù (complementary) chạy ở hoạt động lớp B thường được dùng để khuếch đại power cao trong các hệ thống tín hiệu âm thanh, mỗi transistor của cặp xử lý một nửa riêng của chu kỳ dạng sóng. Hoạt động lớp B cho hiệu suất power tốt hơn bộ khuếch đại lớp A có power đầu ra tương tự.
- Hoạt động *lớp AB* là khi bộ khuếch đại được phân cực tại một điểm nằm đâu đó giữa lớp A và lớp B.
- *Lớp C* là khi bộ khuếch đại được phân cực để chỉ khuếch đại một phần nhỏ của dạng sóng. Transistor ở chế độ ngắt phần lớn thời gian. Để có một dạng sóng hoàn chỉnh ở đầu ra, người ta thường dùng một mạch bể cộng hưởng làm “bánh đà” để duy trì dao động trong vài chu kỳ sau mỗi “cú đá” từ bộ khuếch đại. Vì transistor không dẫn phần lớn thời gian, hiệu suất power của bộ khuếch đại lớp C cao.
- Hoạt động *lớp D* đòi hỏi một thiết kế mạch nâng cao, và hoạt động dựa trên nguyên lý biểu diễn biên độ tức thời của tín hiệu vào bằng chu kỳ làm việc của một sóng vuông tần số cao (high-frequency). (Các) transistor đầu ra không bao giờ hoạt động ở chế độ tích cực, chỉ ở ngắt và bão hoà. Lượng năng lượng nhiệt tiêu tán ít khiến hiệu suất năng lượng cao.
- Điện áp phân cực DC trên tín hiệu vào, cần thiết cho một số lớp hoạt động (đặc biệt là lớp A và lớp C), có thể có được bằng cách dùng một mạch chia áp và một *tụ ghép* (coupling capacitor) thay vì một pin mắc nối tiếp với nguồn tín hiệu AC.

## 4.10 Tính toán phân cực

Dù các mạch chuyển mạch transistor hoạt động không cần phân cực, hiếm khi mạch analog hoạt động mà không có phân cực. Một trong số ít ví dụ là “TR One, radio một transistor” (trang 435) với một mạch tách sóng AM (amplitude modulation, điều biên) có khuếch đại. Hãy để ý mạch đó không có resistor phân cực ở base. Trong mục này, ta xem xét vài mạch phân cực cơ bản có thể đặt một dòng điện emitter I<sub>E</sub> được chọn. Với một dòng điện emitter I<sub>E</sub> mong muốn, cần các resistor phân cực R<sub>B</sub>, R<sub>E</sub>, v.v. có giá trị bao nhiêu?

### 4.10.1 Phân cực base (Base Bias)

Cách phân cực đơn giản nhất đặt một resistor *phân cực base* (base-bias) giữa base và một pin base V<sub>BB</sub>. Dùng nguồn V<sub>CC</sub> sẵn có thay vì một nguồn phân cực mới sẽ tiện lợi hơn. Một ví dụ về tầng khuếch đại âm thanh dùng phân cực base (base-biasing) là “Radio tinh thể với một transistor . . . ” (trang 435). Hãy để ý resistor từ base tới cực của pin. Một mạch tương tự được vẽ trong Hình 4.85.

Viết một phương trình KVL (định luật Kirchhoff về điện áp) cho vòng gồm pin, R<sub>B</sub> và sụt áp diode V<sub>BE</sub> trên transistor trong Hình 4.85. Lưu ý rằng ta dùng V<sub>BB</sub> cho nguồn base, dù thực ra nó là V<sub>CC</sub>. Nếu β lớn, ta có thể xấp xỉ I<sub>C</sub> =I<sub>E</sub>. Với transistor silicon, V<sub>BE</sub>∼=0.7V.

![](images/p244_1.png)

Hình 4.85: Phân cực base (Base-bias)

Transistor silicon tín hiệu nhỏ thường có β trong khoảng 100-300. Giả sử ta có transistor β =100, cần resistor phân cực base (base-bias) giá trị bao nhiêu để có dòng điện emitter 1mA?

Giải phương trình phân cực base (base-bias) IE theo R<sub>B</sub> và thay β, V<sub>BB</sub>, V<sub>BE</sub> , và I<sub>E</sub> vào, ta được 930kΩ. Giá trị tiêu chuẩn gần nhất là 910kΩ.

![](images/p245_1.png)

Dòng điện emitter với resistor 910kΩ là bao nhiêu? Dòng điện emitter là bao nhiêu nếu ta tình cờ nhận được một transistor β=300?

![](images/p245_2.png)

Dòng điện emitter thay đổi rất ít khi dùng resistor giá trị tiêu chuẩn 910kΩ. Tuy nhiên, khi β thay đổi từ 100 lên 300, dòng điện emitter đã tăng gấp ba. Điều này không chấp nhận được trong một bộ khuếch đại power nếu ta muốn điện áp collector dao động từ gần V<sub>CC</sub> tới gần đất. Tuy nhiên, với tín hiệu mức thấp từ micro-volts tới khoảng một volt, điểm phân cực có thể được căn giữa cho β bằng căn bậc hai của (100·300)=173. Điểm phân cực vẫn sẽ trôi một lượng đáng kể. Tuy nhiên, tín hiệu mức thấp sẽ không bị xén.

Tự bản thân phân cực base (Base-bias) không phù hợp với dòng điện emitter cao, như dùng trong các bộ khuếch đại power. Dòng điện emitter khi phân cực base (base-biased) không ổn định theo nhiệt độ. *Thoát nhiệt* (thermal run away) là kết quả của việc dòng điện emitter cao làm nhiệt độ tăng, nhiệt độ tăng lại làm dòng điện emitter tăng, và dòng điện này lại làm nhiệt độ tăng thêm.

### 4.10.2 Phân cực hồi tiếp collector (Collector-feedback)

Biến động phân cực do nhiệt độ và beta có thể được giảm bớt bằng cách chuyển đầu V<sub>BB</sub> của resistor phân cực base (base-bias) sang collector như trong Hình 4.86. Nếu dòng điện emitter tăng, sụt áp trên R<sub>C</sub> tăng, làm giảm V<sub>C</sub>, làm giảm I<sub>B</sub> hồi tiếp về base. Đến lượt nó, điều này làm giảm dòng điện emitter, sửa lại mức tăng ban đầu.

Viết một phương trình KVL cho vòng gồm pin, R<sub>C</sub> , R<sub>B</sub> và sụt áp V<sub>BE</sub>. Thay I<sub>C</sub>∼=I<sub>E</sub> và I<sub>B</sub>∼=I<sub>E</sub>/β . Giải theo I<sub>E</sub> ta được phương trình phân cực CFB (CFB-bias) IE. Giải theo I<sub>B</sub> ta được phương trình phân cực CFB (CFB-bias) IB.

Tìm resistor phân cực hồi tiếp collector cần thiết cho dòng điện emitter 1 mA, resistor tải collector 4.7K, và transistor có β=100 . Tìm điện áp collector V<sub>C</sub>. Nó phải nằm khoảng giữa V<sub>CC</sub> và đất.

![](images/p246_1.png)

Hình 4.86: Phân cực hồi tiếp collector (Collector-feedback).

![](images/p246_2.png)

Giá trị tiêu chuẩn gần nhất với resistor phân cực hồi tiếp collector 460k là 470k. Tìm dòng điện emitter I<sub>E</sub> với resistor 470 K. Tính lại dòng điện emitter cho transistor có β =100 và β=300.

![](images/p246_3.png)

Ta thấy khi beta thay đổi từ 100 lên 300, dòng điện emitter tăng từ 0.989mA lên 1.48mA. Đây là một cải thiện so với mạch phân cực base (base-bias) trước đó, vốn tăng từ 1.02mA lên 3.07mA. Phân cực hồi tiếp collector ổn định gấp đôi so với phân cực base (base-bias) đối với biến động beta.

### 4.10.3 Phân cực emitter (Emitter-bias)

Chèn một resistor R<sub>E</sub> vào mạch emitter như trong Hình 4.87 gây ra *suy biến* (degeneration), còn gọi là hồi tiếp âm. Điều này chống lại sự thay đổi dòng điện emitter I<sub>E</sub> do thay đổi nhiệt độ, dung sai resistor, biến động beta, hoặc dung sai nguồn cấp. Các dung sai điển hình như sau: resistor— 5%, beta— 100-300, nguồn cấp— 5%. Tại sao resistor emitter lại có thể ổn định sự thay đổi dòng điện? Cực tính của sụt áp trên R<sub>E</sub> là do pin collector V<sub>CC</sub>. Đầu resistor gần cực (-) của pin nhất là (-), đầu gần cực (+) nhất là (+). Lưu ý rằng đầu (-) của R<sub>E</sub> được nối qua pin V<sub>BB</sub> và R<sub>B</sub> tới base. Bất kỳ sự tăng dòng điện nào qua R<sub>E</sub> cũng sẽ làm tăng độ lớn của điện áp âm đặt vào mạch base, làm giảm dòng điện base, làm giảm dòng điện emitter. Dòng điện emitter giảm này bù một phần cho mức tăng ban đầu.

![](images/p247_1.png)

Hình 4.87: Phân cực emitter (Emitter-bias)

Lưu ý rằng pin phân cực base (base-bias) V<sub>BB</sub> được dùng thay cho V<sub>CC</sub> để phân cực base trong Hình 4.87. Sau này ta sẽ cho thấy phân cực emitter (emitter-bias) hiệu quả hơn với pin phân cực base thấp hơn. Trong lúc này, ta viết phương trình KVL cho vòng qua mạch base-emitter, chú ý tới cực tính trên các linh kiện. Ta thay I<sub>B</sub>∼=I<sub>E</sub>/β và giải theo dòng điện emitter I<sub>E</sub>. Phương trình này có thể được giải theo R<sub>B</sub> , phương trình: RB emitter-bias, Hình 4.87.

Trước khi áp dụng các phương trình: RB emitter-bias và IE emitter-bias, Hình 4.87, ta cần chọn giá trị cho R<sub>C</sub> và R<sub>E</sub> . R<sub>C</sub> liên quan tới nguồn collector V<sub>CC</sub> và dòng điện collector mong muốn I<sub>C</sub>, mà ta giả sử xấp xỉ bằng dòng điện emitter I<sub>E</sub>. Bình thường, điểm phân cực của V<sub>C</sub> được đặt bằng một nửa V<sub>CC</sub>. Tuy vậy, nó có thể được đặt cao hơn để bù cho sụt áp trên resistor emitter R<sub>E</sub>. Dòng điện collector là bất kỳ giá trị nào ta cần hoặc chọn. Nó có thể từ micro-Amps tới Ampere tuỳ theo ứng dụng và định mức transistor. Ta chọn I<sub>C</sub> = 1mA, điển hình cho một mạch transistor tín hiệu nhỏ (small-signal). Ta tính một giá trị cho R<sub>C</sub> và chọn một giá trị tiêu chuẩn gần đó. Một resistor emitter bằng 10-50% resistor tải collector thường hoạt động tốt.

![](images/p247_2.png)

Ví dụ đầu tiên của ta đặt nguồn phân cực base (base-bias) ở mức cao V<sub>BB</sub> = V<sub>CC</sub> = 10V để cho thấy tại sao điện áp thấp hơn lại đáng mong muốn. Xác định giá trị cần thiết của resistor phân cực base (base-bias) R<sub>B</sub>. Chọn một resistor giá trị tiêu chuẩn. Tính dòng điện emitter cho β=100 và β =300. So sánh độ ổn định dòng điện với các mạch phân cực trước.

![](images/p248_1.png)

Đã tính được resistor 883k cho R<sub>B</sub> , chọn 870k. Ở β=100, I<sub>E</sub> là 1.01mA.

![](images/p248_2.png)

Với β=300, các dòng điện emitter được trình bày trong Bảng 4.7.

Bảng 4.7: So sánh dòng điện emitter với β =100, β=300.

| **Mạch phân cực** | **IC** β **=100** | **IC** β **=300** |
|---|---|---|
| phân cực base (base-bias) | 1.02mA | 3.07mA |
| phân cực hồi tiếp collector | 0.989mA | 1.48mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =10V | 1.01mA | 2.76mA |

Bảng 4.7 cho thấy với V<sub>BB</sub> = 10V, phân cực emitter (emitter-bias) ổn định dòng điện emitter không tốt lắm. Ví dụ phân cực emitter (emitter-bias) tốt hơn ví dụ phân cực base (base-bias) trước, nhưng không hơn bao nhiêu. Chìa khoá để phân cực emitter hiệu quả là hạ nguồn base V<sub>BB</sub> xuống gần với lượng phân cực emitter.

Ta có bao nhiêu phân cực emitter? Làm tròn, đó là dòng điện emitter nhân với resistor emitter: I<sub>E</sub> R<sub>E</sub> = (1mA)(470) = 0.47V. Ngoài ra, ta cần vượt qua V<sub>BE</sub> = 0.7V. Vì vậy, ta cần V<sub>BB</sub> >(0.47 + 0.7)V tức >1.17V. Nếu dòng điện emitter lệch đi, con số này sẽ thay đổi so với nguồn base cố định V<sub>BB</sub>, gây ra sự hiệu chỉnh dòng điện base I<sub>B</sub> và dòng điện emitter I<sub>E</sub>. Một giá trị tốt cho V<sub>B</sub> >1.17V là 2V.

![](images/p248_3.png)

Resistor base tính được là 83k, thấp hơn nhiều so với 883k trước đó. Ta chọn 82k từ danh sách giá trị tiêu chuẩn. Các dòng điện emitter với R<sub>B</sub> 82k cho β=100 và β=300 là:

![](images/p249_1.png)

So sánh các dòng điện emitter của phân cực emitter (emitter-bias) với V<sub>BB</sub> = 2V ở β =100 và β=300 với các ví dụ mạch phân cực trước trong Bảng 4.8, ta thấy cải thiện đáng kể ở 1.75mA, dù không tốt bằng 1.48mA của hồi tiếp collector.

Bảng 4.8: So sánh dòng điện emitter với β =100, β=300.

| **Mạch phân cực** | **IC** β **=100** | **IC** β **=300** |
|---|---|---|
| phân cực base (base-bias) | 1.02mA | 3.07mA |
| phân cực hồi tiếp collector | 0.989mA | 1.48mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =10V | 1.01mA | 2.76mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =2V | 1.01mA | 1.75mA |

Làm sao cải thiện hiệu năng của phân cực emitter (emitter-bias)? Hoặc tăng resistor emitter R<sub>E</sub>, hoặc giảm nguồn phân cực base (base-bias) V<sub>BB</sub>, hoặc cả hai. Làm ví dụ, ta tăng gấp đôi resistor emitter lên giá trị tiêu chuẩn gần nhất là 910Ω.

![](images/p249_2.png)

R<sub>B</sub> = 39k tính được là một resistor giá trị tiêu chuẩn. Không cần tính lại I<sub>E</sub> cho β = 100. Với β = 300, nó là:

![](images/p249_3.png)

Hiệu năng của mạch phân cực emitter (emitter-bias) với resistor emitter 910¡Onega¿ *(ghi chú: đúng là 910Ω)* được cải thiện nhiều. Xem Bảng 4.9.

Để làm bài tập, hãy làm lại ví dụ phân cực emitter (emitter-bias) với resistor emitter trở lại 470Ω, và nguồn phân cực base (base-bias) giảm xuống 1.5V.

![](images/p249_4.png)

Bảng 4.9: So sánh dòng điện emitter với β =100, β=300.

| **Mạch phân cực** | **IC** β **=100** | **IC** β **=300** |
|---|---|---|
| phân cực base (base-bias) | 1.02mA | 3.07mA |
| phân cực hồi tiếp collector | 0.989mA | 1.48mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =10V | 1.01mA | 2.76mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =2V, R <sub>E</sub> =470 | 1.01mA | 1.75mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =2V, R <sub>E</sub> =910 | 1.00mA | 1.25mA |

Resistor base 33k là một giá trị tiêu chuẩn, dòng điện emitter ở β = 100 là được. Dòng điện emitter ở β = 300 là:

![](images/p250_1.png)

Bảng 4.10 dưới đây so sánh kết quả bài tập 1mA và 1.38mA với các ví dụ trước.

Bảng 4.10: So sánh dòng điện emitter với β=100, β=300.

| **Mạch phân cực** | **IC** β **=100** | **IC** β **=300** |
|---|---|---|
| phân cực base (base-bias) | 1.02mA | 3.07mA |
| phân cực hồi tiếp collector | 0.989mA | 1.48mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =10V | 1.01mA | 2.76mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =2V, R <sub>B</sub> =470 *(ghi chú: đúng là R<sub>E</sub>)* | 1.01mA | 1.75mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =2V, R <sub>B</sub> =910 *(ghi chú: đúng là R<sub>E</sub>)* | 1.00mA | 1.25mA |
| phân cực emitter (emitter-bias), V <sub>BB</sub> =1.5V, R <sub>B</sub> =470 *(ghi chú: đúng là R<sub>E</sub>)* | 1.00mA | 1.38mA |

Các phương trình phân cực emitter (emitter-bias) được nhắc lại trong Hình 4.88, có tính tới điện trở emitter bên trong để chính xác hơn. *Điện trở emitter bên trong* (internal emitter resistance) là điện trở trong mạch emitter nằm bên trong vỏ transistor. Điện trở bên trong r<sub>EE</sub> này đáng kể khi resistor emitter (bên ngoài) R<sub>E</sub> nhỏ, hoặc thậm chí bằng không. Giá trị điện trở bên trong R<sub>EE</sub> là hàm của dòng điện emitter I<sub>E</sub>, Bảng 4.11.

Bảng 4.11: Suy ra r<sub>EE</sub>

r<sub>EE</sub> = KT/I<sub>E</sub>m

```
where:
```

K=1.38×10<sup>−23</sup> watt-sec/<sup>o</sup>C, hằng số Boltzmann

```
T= temperature in Kelvins ∼=300.
```

I<sub>E</sub> = dòng điện emitter

```
m = varies from 1 to 2 for Silicon
```

r<sub>EE</sub> ∼= 0.026V/I<sub>E</sub> = 26mV/I<sub>E</sub>

Để tham khảo, xấp xỉ 26mV được liệt kê thành phương trình r<sub>EE</sub> trong Hình 4.88.

Các phương trình phân cực emitter (emitter-bias) chính xác hơn trong Hình 4.88 có thể được suy ra bằng cách viết một phương trình KVL. Cách khác là bắt đầu từ các phương trình IE emitter-bias và R<sub>B</sub> emitter-bias trong Hình 4.87, thay R<sub>E</sub> bằng r<sub>EE</sub>+R<sub>E</sub>. Kết quả lần lượt là các phương trình IE EB và RB EB trong Hình 4.88.

![](images/p251_1.png)

Hình 4.88: Các phương trình phân cực emitter (Emitter-bias) có tính tới điện trở emitter bên trong r<sub>EE</sub>..

Làm lại phép tính R<sub>B</sub> ở ví dụ trước (trang 239) có tính tới r<sub>EE</sub> và so sánh kết quả.

![](images/p251_2.png)

Việc tính tới r<sub>EE</sub> trong phép tính cho giá trị resistor base R<sub>B</sub> thấp hơn như trong Bảng 4.12. Nó rơi xuống dưới resistor giá trị tiêu chuẩn 82k thay vì ở trên.

Bảng 4.12: Ảnh hưởng của việc tính tới r<sub>EE</sub> đối với R<sub>B</sub> tính được

| **r** <sub>EE</sub> **?** | **Giá trị r** <sub>EE</sub> |
|---|---|
| Không có r <sub>EE</sub> | 83k |
| Có r <sub>EE</sub> | 80.4k |

**Tụ thoát (bypass) cho R**<sub>E</sub>

Một vấn đề của phân cực emitter là một phần đáng kể của tín hiệu đầu ra rơi trên resistor emitter R<sub>E</sub> (Hình 4.89). Sụt áp này trên resistor emitter nối tiếp với base và có cực tính ngược với tín hiệu vào. (Điều này tương tự cấu hình collector chung có độ lợi <1.) Sự suy biến này làm giảm mạnh độ lợi từ base tới collector. Giải pháp cho các bộ khuếch đại tín hiệu AC là cho resistor emitter thoát qua một tụ điện. Điều này khôi phục độ lợi AC vì tụ điện là ngắn mạch đối với tín hiệu AC. Dòng điện emitter DC vẫn chịu suy biến trong resistor emitter, nhờ đó ổn định dòng điện DC.

![](images/p252_1.png)

Hình 4.89: Cần có Cbypass để ngăn độ lợi AC bị giảm.

Tụ thoát nên có giá trị bao nhiêu? Điều đó phụ thuộc vào tần số thấp nhất cần khuếch đại. Với tần số vô tuyến, Cbpass sẽ nhỏ. Với bộ khuếch đại âm thanh xuống tới 20Hz, nó sẽ lớn. Một “quy tắc kinh nghiệm” cho tụ thoát là điện kháng phải bằng 1/10 điện trở emitter hoặc nhỏ hơn. Tụ điện nên được thiết kế để đáp ứng tần số thấp nhất cần khuếch đại. Tụ điện cho bộ khuếch đại âm thanh phủ từ 20Hz tới 20kHz sẽ là:

![](images/p252_2.png)

Lưu ý rằng điện trở emitter bên trong r<sub>EE</sub> không được tụ thoát cho thoát qua.

### 4.10.4 Phân cực bằng mạch chia áp

Phân cực emitter ổn định cần một nguồn phân cực base điện áp thấp, Hình 4.90. Thay cho nguồn base V<sub>BB</sub> là một mạch chia áp dựa trên nguồn collector V<sub>CC</sub>.

Kỹ thuật thiết kế là trước tiên tính ra một thiết kế phân cực emitter (emitter-bias), Rồi chuyển nó sang cấu hình phân cực bằng mạch chia áp bằng Định lý Thevenin. [4] Các bước được thể hiện bằng hình trong Hình 4.91. Vẽ mạch chia áp mà không gán giá trị. Tách mạch chia áp khỏi base. (Base của transistor là tải.) Áp dụng Định lý Thevenin để có một điện trở tương đương Thevenin duy nhất Rth và nguồn điện áp Vth.

Điện trở tương đương Thevenin là điện trở nhìn từ điểm tải (mũi tên) khi pin (V<sub>CC</sub>) được hạ về 0 (đất). Nói cách khác, R1||R2.Điện áp tương đương Thevenin là điện áp hở mạch (bỏ tải). Phép tính này dùng phương pháp tỷ số chia áp.

![](images/p253_1.png)

Hình 4.90: Phân cực bằng mạch chia áp thay pin base bằng mạch chia áp.

![](images/p253_2.png)

Hình 4.91: Định lý Thevenin chuyển mạch chia áp thành một nguồn đơn Vth và điện trở Rth.

R1 có được bằng cách khử R2 khỏi cặp phương trình của Rth và Vth. Phương trình của R1 được biểu diễn theo các đại lượng đã biết Rth, Vth, Vcc. Lưu ý rằng Rth chính là R<sub>B</sub> , resistor phân cực từ thiết kế phân cực emitter (emitter-bias). Phương trình của R2 được biểu diễn theo R1 và Rth.

![](images/p254_1.png)

Chuyển ví dụ phân cực emitter (emitter-bias) trước đó sang phân cực bằng mạch chia áp.

![](images/p254_2.png)

Hình 4.92: Ví dụ phân cực emitter (Emitter-bias) được chuyển sang phân cực bằng mạch chia áp.

Các giá trị này đã được chọn hoặc tính trước đó cho một ví dụ phân cực emitter (emitter-bias)

![](images/p254_3.png)

Thay V<sub>CC</sub> , V<sub>BB</sub> , R<sub>B</sub> vào ta được R1 và R2 cho cấu hình phân cực bằng mạch chia áp.

![](images/p255_1.png)

R1 là giá trị tiêu chuẩn 220K. Giá trị tiêu chuẩn gần nhất cho R2 tương ứng với 38.8k là 39k. Điều này không thay đổi I<sub>E</sub> đủ để ta phải tính lại.

**Bài toán:** Tính các resistor phân cực cho mạch khuếch đại cascode trong Hình 4.93. V<sub>B2</sub> là điện áp phân cực cho tầng emitter chung. V<sub>B1</sub> là một điện áp khá cao ở 11.5 vì ta muốn tầng base chung (common-base) giữ emitter ở 11.5-0.7=10.8V, khoảng 11V. (Nó sẽ là 10V sau khi tính tới sụt áp trên R<sub>B1</sub> .) Tức là, tầng base chung (common-base) là tải, thay cho một resistor, đối với collector của tầng emitter chung (common-emitter). Ta muốn dòng điện emitter 1mA.

![](images/p255_2.png)

Hình 4.93: Phân cực cho mạch khuếch đại cascode.

**Bài toán:** Chuyển các resistor phân cực base của mạch khuếch đại cascode thành các resistor phân cực bằng mạch chia áp được cấp bởi V<sub>CC</sub> 20V.

![](images/p256_1.png)

Sơ đồ mạch cuối cùng được vẽ trong chương “Các mạch analog thực tế”, “Mạch khuếch đại cascode lớp A . . . ” (trang 441).

- **ÔN TẬP:**
- Xem Hình 4.94.
- Chọn cấu hình mạch phân cực
- Chọn R<sub>C</sub> và I<sub>E</sub> cho ứng dụng dự định. Các giá trị R<sub>C</sub> và I<sub>E</sub> bình thường nên đặt điện áp collector V<sub>C</sub> bằng 1/2 V<sub>CC</sub> .
- Tính resistor base R<sub>B</sub> để đạt được dòng điện emitter mong muốn.
- Tính lại dòng điện emitter I<sub>E</sub> với các resistor giá trị tiêu chuẩn nếu cần.
- Với phân cực bằng mạch chia áp, hãy tính phân cực emitter (emitter-bias) trước, rồi xác định R1 và R2.
- Với bộ khuếch đại AC, một tụ thoát mắc song song với R<sub>E</sub> cải thiện độ lợi AC. Đặt X<sub>C</sub>≤0.10R<sub>E</sub> ở tần số thấp nhất.

## 4.11 Ghép đầu vào và đầu ra

Để vượt qua thách thức tạo ra điện áp phân cực DC cần thiết cho tín hiệu vào của bộ khuếch đại mà không phải chèn một pin nối tiếp với nguồn tín hiệu AC, ta đã dùng một mạch chia áp nối trên nguồn power DC. Để cách này hoạt động cùng với một tín hiệu vào AC, ta đã “ghép” nguồn tín hiệu vào mạch chia áp qua một tụ điện, đóng vai trò một bộ lọc thông cao (high-pass). Khi có bộ lọc đó, trở kháng thấp của nguồn tín hiệu AC không thể “nối tắt” điện áp DC rơi trên resistor dưới của mạch chia áp. Một giải pháp đơn giản, nhưng không phải không có nhược điểm.

![](images/p257_1.png)

Hình 4.94: Tóm tắt các phương trình phân cực.

Rõ ràng nhất là việc dùng một tụ lọc thông cao (high-pass) để ghép nguồn tín hiệu với bộ khuếch đại có nghĩa là bộ khuếch đại chỉ có thể khuếch đại tín hiệu AC. Một điện áp DC ổn định đặt vào đầu vào sẽ bị tụ ghép chặn lại, giống như điện áp phân cực của mạch chia áp bị chặn khỏi nguồn vào. Hơn nữa, vì dung kháng phụ thuộc tần số (frequency-dependent), các tín hiệu AC tần số thấp hơn (lower-frequency) sẽ không được khuếch đại nhiều bằng các tín hiệu tần số cao hơn (higher-frequency). Các tín hiệu không hình sin (Non-sinusoidal) sẽ có xu hướng bị méo, vì tụ điện đáp ứng khác nhau với từng hài cấu thành tín hiệu. Một ví dụ cực đoan của điều này là một tín hiệu sóng vuông (square-wave) tần số thấp (low-frequency) như trong Hình 4.95.

![](images/p258_1.png)

Hình 4.95: Sóng vuông (square-wave) tần số thấp ghép qua tụ bị méo.

Nhân tiện, cùng vấn đề này xảy ra khi đầu vào máy hiện sóng được đặt ở chế độ “ghép AC” (AC coupling) như trong Hình 4.97. Ở chế độ này, một tụ ghép được chèn nối tiếp với tín hiệu điện áp cần đo để loại bỏ mọi độ dịch theo chiều dọc của dạng sóng hiển thị do điện áp DC kết hợp với tín hiệu. Cách này hoạt động tốt khi thành phần AC của tín hiệu đo có tần số khá cao, và tụ điện gây ít trở kháng cho tín hiệu. Tuy nhiên, nếu tín hiệu có tần số thấp, hoặc chứa lượng hài đáng kể trên một dải tần rộng, hiển thị dạng sóng của máy hiện sóng sẽ không chính xác. (Hình 4.97) Có thể xem tín hiệu tần số thấp bằng cách đặt máy hiện sóng ở chế độ “ghép DC” (DC coupling) như trong Hình 4.96.

Trong các ứng dụng mà hạn chế của ghép tụ (Hình 4.95) là không chấp nhận được, có thể dùng một giải pháp khác: *ghép trực tiếp* (direct coupling). Ghép trực tiếp tránh dùng tụ điện hay bất kỳ linh kiện ghép phụ thuộc tần số (frequency-dependent) nào khác mà dùng resistor. Một mạch khuếch đại ghép trực tiếp (direct-coupled) được vẽ trong Hình 4.98.

Vì không có tụ điện để lọc tín hiệu vào, kiểu ghép này không phụ thuộc vào tần số. Tín hiệu DC và AC sẽ đều được transistor khuếch đại với cùng độ lợi (bản thân transistor có thể có xu hướng khuếch đại một số tần số tốt hơn các tần số khác, nhưng đó lại là một chủ đề hoàn toàn khác!).

Nếu ghép trực tiếp dùng được cho cả tín hiệu DC lẫn AC, thì tại sao lại dùng ghép tụ cho *bất kỳ* ứng dụng nào? Một lý do có thể là để tránh mọi điện áp phân cực DC *không mong muốn* vốn có sẵn trong tín hiệu cần khuếch đại. Một số tín hiệu AC có thể được chồng lên một điện áp DC không kiểm soát ngay từ nguồn, và một điện áp DC không kiểm soát sẽ khiến việc phân cực transistor một cách tin cậy là không thể. Việc lọc thông cao (high-pass) do tụ ghép cung cấp sẽ hoạt động tốt ở đây để tránh các vấn đề phân cực.

![](images/p259_1.png)

Hình 4.96: Với ghép DC, máy hiện sóng thể hiện đúng hình dạng của sóng vuông đến từ bộ tạo tín hiệu.

Một lý do khác để dùng ghép tụ thay vì ghép trực tiếp là nó tương đối ít làm suy giảm tín hiệu. Ghép trực tiếp qua resistor có nhược điểm là làm nhỏ đi, hay làm suy giảm, tín hiệu vào, nên chỉ một phần của nó tới được base của transistor. Trong nhiều ứng dụng, dù sao cũng cần một chút suy giảm để ngăn mức tín hiệu “kích quá” (overdriving) transistor vào ngắt và bão hoà, nên bất kỳ suy giảm nào vốn có ở mạch ghép dù sao cũng hữu ích. Tuy nhiên, một số ứng dụng đòi hỏi *không* có tổn hao tín hiệu nào từ điểm nối đầu vào tới base của transistor để có độ lợi điện áp tối đa, và một cách ghép trực tiếp với mạch chia áp để phân cực đơn giản là sẽ không đủ.

Cho tới giờ, ta đã bàn về vài phương pháp ghép tín hiệu *vào* với bộ khuếch đại, nhưng chưa đề cập vấn đề ghép *đầu ra* của bộ khuếch đại với tải. Mạch ví dụ dùng để minh hoạ ghép đầu vào cũng sẽ minh hoạ tốt các vấn đề liên quan tới ghép đầu ra.

Trong mạch ví dụ, tải là một loa. Hầu hết loa có thiết kế điện từ: tức là chúng dùng lực do một cuộn nam châm điện nhẹ treo trong một từ trường nam châm vĩnh cửu (permanent-magnet) mạnh tạo ra để làm chuyển động một màng loa hình nón bằng giấy hoặc nhựa mỏng, tạo ra dao động trong không khí mà tai ta cảm nhận là âm thanh. Một điện áp đặt vào có một cực tính sẽ đẩy màng loa ra ngoài, còn điện áp có cực tính ngược sẽ kéo màng loa vào trong. Để khai thác toàn bộ tự do chuyển động của màng loa, loa phải nhận được điện áp AC thực sự (không phân cực). Phân cực DC đặt vào cuộn dây loa làm lệch màng loa khỏi vị trí trung tâm tự nhiên của nó, và điều này giới hạn chuyển động tới lui (back-and-forth) mà nó có thể đáp ứng theo điện áp AC đặt vào mà không bị đi quá hành trình. Tuy nhiên, mạch ví dụ của ta (Hình 4.98) đặt lên loa một điện áp thay đổi chỉ có *một* cực tính, vì loa được mắc nối tiếp với transistor, vốn chỉ dẫn dòng điện theo một chiều. Điều này không chấp nhận được với bất kỳ bộ khuếch đại âm thanh công suất cao (high-power) nào.

![](images/p260_1.png)

Hình 4.97: Tần số thấp: Với ghép AC, việc lọc thông cao (high-pass) của tụ ghép làm méo hình dạng sóng vuông, nên những gì thấy được không thể hiện chính xác tín hiệu thực.

![](images/p260_2.png)

Hình 4.98: Mạch khuếch đại ghép trực tiếp: ghép trực tiếp tới loa.

Bằng cách nào đó, ta cần cách ly loa khỏi phân cực DC của dòng điện collector để nó chỉ nhận điện áp AC. Một cách để đạt mục tiêu này là ghép mạch collector của transistor với loa qua một biến áp như trong Hình 4.99)

![](images/p261_1.png)

Hình 4.99: Ghép biến áp cách ly DC khỏi tải (loa).

Điện áp cảm ứng trong cuộn thứ cấp (phía loa (speaker-side)) của biến áp sẽ hoàn toàn do các *biến động* của dòng điện collector, vì hỗ cảm của biến áp chỉ tác dụng với các *thay đổi* của dòng điện cuộn dây. Nói cách khác, chỉ phần AC của tín hiệu dòng điện collector sẽ được ghép sang phía thứ cấp để cấp power cho loa. Loa sẽ “thấy” dòng điện xoay chiều thực sự ở các cực của nó, không có phân cực DC nào.

Ghép đầu ra bằng biến áp có tác dụng, và có thêm lợi ích là có thể phối hợp trở kháng giữa mạch transistor và cuộn dây loa bằng tỷ số vòng dây tuỳ chỉnh. Tuy nhiên, biến áp thường lớn và nặng, đặc biệt là với các ứng dụng công suất cao (high-power). Ngoài ra, rất khó chế tạo một biến áp xử lý được tín hiệu trên một dải tần rộng, điều hầu như luôn cần cho các ứng dụng âm thanh. Tệ hơn nữa, dòng điện DC qua cuộn sơ cấp cộng thêm vào sự từ hoá lõi theo chỉ một cực tính, khiến lõi biến áp dễ bão hoà hơn ở một chu kỳ cực tính AC so với chu kỳ kia. Vấn đề này gợi nhớ tới việc nối loa trực tiếp nối tiếp với transistor: một dòng điện phân cực DC có xu hướng giới hạn biên độ tín hiệu đầu ra mà hệ thống xử lý được mà không bị méo. Tuy vậy, nhìn chung có thể thiết kế một biến áp chịu được dòng điện phân cực DC lớn hơn nhiều so với loa mà không gặp rắc rối, nên ghép biến áp vẫn là một giải pháp khả thi trong hầu hết trường hợp. Xem biến áp ghép giữa Q4 và loa, (trang 435) làm ví dụ về ghép biến áp.

Một phương pháp khác để cách ly loa khỏi phân cực DC trong tín hiệu đầu ra là sửa mạch một chút và dùng một tụ ghép theo cách tương tự như ghép tín hiệu vào (Hình 4.100) với bộ khuếch đại.

Mạch trong Hình 4.100 này giống dạng thông thường hơn của mạch khuếch đại emitter chung (common-emitter), với collector của transistor nối với pin qua một resistor. Tụ điện đóng vai trò bộ lọc thông cao (high-pass), cho phần lớn điện áp AC đi tới loa trong khi chặn mọi điện áp DC. Một lần nữa, giá trị của tụ ghép này được chọn sao cho trở kháng của nó ở tần số tín hiệu dự kiến sẽ thấp tuỳ ý.

![](images/p262_1.png)

Hình 4.100: Ghép tụ cách ly DC khỏi tải.

Việc chặn điện áp DC khỏi đầu ra bộ khuếch đại, dù qua biến áp hay tụ điện, không chỉ hữu ích khi ghép bộ khuếch đại với tải, mà còn khi ghép một bộ khuếch đại với một bộ khuếch đại khác. Các bộ khuếch đại “nhiều tầng” thường được dùng để đạt độ lợi power cao hơn mức có thể với một transistor duy nhất như trong Hình 4.101.

![](images/p262_2.png)

Hình 4.101: Mạch khuếch đại emitter chung (common-emitter) ba tầng ghép tụ.

Dù có thể ghép trực tiếp mỗi tầng với tầng sau (qua một resistor thay vì một tụ điện), cách này khiến toàn bộ bộ khuếch đại *rất* nhạy với biến động điện áp phân cực DC của tầng đầu, vì điện áp DC đó sẽ được khuếch đại cùng với tín hiệu AC cho tới tầng cuối. Nói cách khác, phân cực của tầng đầu sẽ ảnh hưởng tới phân cực của tầng thứ hai, và cứ thế. Tuy nhiên, nếu các tầng được ghép tụ như trong hình minh hoạ trên, phân cực của một tầng không ảnh hưởng gì tới phân cực của tầng tiếp theo, vì điện áp DC bị chặn không cho đi sang tầng tiếp theo.

Ghép biến áp giữa các tầng khuếch đại cũng là một khả năng, nhưng ít gặp hơn do một số vấn đề vốn có của biến áp đã nêu trước đó. Một ngoại lệ đáng chú ý của quy tắc này là trong các bộ khuếch đại tần số vô tuyến (radio-frequency) (Hình 4.102) với các biến áp ghép nhỏ, lõi không khí (khiến chúng miễn nhiễm với hiệu ứng bão hoà), là một phần của mạch cộng hưởng để chặn các tần số hài không mong muốn đi sang các tầng sau. Việc dùng mạch cộng hưởng giả định rằng tần số tín hiệu giữ không đổi, điều điển hình trong mạch vô tuyến. Ngoài ra, hiệu ứng “bánh đà” của mạch bể LC cho phép hoạt động lớp C để có hiệu suất cao.

![](images/p263_1.png)

Hình 4.102: Mạch khuếch đại RF ba tầng điều hưởng minh hoạ ghép biến áp.

Hãy để ý ghép biến áp giữa các transistor Q1, Q2, Q3 và Q4, (trang 435). Ba biến áp trung tần (intermediate frequency, IF) bên trong các hộp đứt nét ghép tín hiệu IF từ collector sang base của các transistor khuếch đại IF tiếp theo. Các bộ khuếch đại *trung tần* là bộ khuếch đại RF, chỉ khác là ở một tần số khác với đầu vào RF từ anten.

Nói như vậy rồi, cũng phải nói rằng *có thể* dùng ghép trực tiếp bên trong một mạch khuếch đại transistor nhiều tầng (multi-stage). Trong các trường hợp bộ khuếch đại phải xử lý tín hiệu DC, đây là lựa chọn duy nhất.

Xu hướng điện tử dùng mạch tích hợp ngày càng rộng rãi đã khuyến khích dùng ghép trực tiếp thay vì ghép biến áp hay ghép tụ. Linh kiện mạch tích hợp duy nhất dễ sản xuất là transistor. Cũng có thể sản xuất resistor chất lượng vừa phải. Tuy vậy, transistor được ưa dùng hơn. Tụ điện tích hợp chỉ có thể tới vài chục pF. Tụ điện lớn không tích hợp được. Nếu cần, chúng có thể là linh kiện bên ngoài. Biến áp cũng vậy. Vì transistor tích hợp rẻ, người ta thay càng nhiều transistor càng tốt cho các tụ điện và biến áp gây phiền toái. Càng nhiều độ lợi ghép trực tiếp càng tốt được thiết kế vào IC giữa các linh kiện ghép bên ngoài. Dù vẫn dùng tụ điện và biến áp bên ngoài, người ta thậm chí đang thiết kế để loại bỏ chúng nếu có thể. Kết quả là một radio IC hiện đại (Xem “Radio IC”, (trang 438)) trông chẳng giống chút nào radio 4 transistor (4-transistor) ban đầu (trang 435).

Ngay cả transistor rời cũng rẻ so với biến áp. Các biến áp âm thanh cồng kềnh có thể được thay bằng transistor. Ví dụ, cấu hình collector chung (common-collector) (theo emitter) có thể phối hợp trở kháng với một trở kháng ra thấp như loa. Cũng có thể thay các tụ ghép lớn bằng mạch transistor.

Ta vẫn thích minh hoạ sách bằng các bộ khuếch đại âm thanh ghép biến áp. Các mạch đơn giản. Số linh kiện ít. Và, đây là các mạch nhập môn tốt— dễ hiểu.

Mạch trong Hình 4.103 (a) là một bộ khuếch đại âm thanh *đẩy-kéo* (push-pull) ghép biến áp đã đơn giản hoá. Trong mạch đẩy-kéo (push-pull), cặp transistor luân phiên khuếch đại phần dương và phần âm của tín hiệu vào. Không transistor nào dẫn khi không có tín hiệu vào. Một tín hiệu vào dương sẽ dương ở đầu trên của cuộn thứ cấp biến áp, khiến transistor phía trên dẫn. Một tín hiệu vào âm sẽ cho tín hiệu dương ở đầu dưới của cuộn thứ cấp, đưa transistor phía dưới vào trạng thái dẫn. Vì vậy, các transistor khuếch đại luân phiên các nửa của tín hiệu. Như đã vẽ, không transistor nào trong Hình 4.103 (a) sẽ dẫn với đầu vào dưới 0.7 Vpeak. Một mạch thực tế nối điểm giữa cuộn thứ cấp vào một mạch chia áp bằng resistor 0.7 V (hoặc lớn hơn) thay vì nối đất, để phân cực cả hai transistor cho lớp B thực sự.

![](images/p264_1.png)

Hình 4.103: (a) Mạch khuếch đại đẩy-kéo (push-pull) ghép biến áp. (b) Mạch khuếch đại *cặp bù* (complementary-pair) ghép trực tiếp thay biến áp bằng transistor.

Mạch trong Hình 4.103 (b) là phiên bản hiện đại thay các chức năng của biến áp bằng transistor. Transistor Q<sub>1</sub> và Q<sub>2</sub> là các bộ khuếch đại emitter chung, đảo tín hiệu với độ lợi từ base tới collector. Transistor Q<sub>3</sub> và Q<sub>4</sub> được gọi là *cặp bù* (complementary pair) vì các transistor NPN và PNP này khuếch đại luân phiên các nửa (lần lượt là dương và âm) của dạng sóng. Việc nối song song các base cho phép tách pha mà không cần biến áp vào như ở (a). Loa là tải emitter của Q<sub>3</sub> và Q<sub>4</sub>. Việc nối song song các emitter của transistor NPN và PNP loại bỏ biến áp ra có điểm giữa (center-tapped) như ở (a) Trở kháng ra thấp của mạch theo emitter giúp phối hợp trở kháng thấp 8 Ω của loa với tầng emitter chung phía trước. Vì vậy, các transistor rẻ tiền thay thế cho biến áp. Để xem mạch đầy đủ, xem “ Bộ khuếch đại âm thanh 3 w đối xứng bù ghép trực tiếp,” (trang 433)

- **ÔN TẬP:**
- Ghép tụ hoạt động như một bộ lọc thông cao (high-pass) ở đầu vào của bộ khuếch đại. Điều này có xu hướng làm độ lợi điện áp của bộ khuếch đại giảm ở các tần số tín hiệu thấp hơn. Các bộ khuếch đại ghép tụ (Capacitive-coupled) hầu như không đáp ứng với tín hiệu vào DC.
- Ghép trực tiếp bằng một resistor nối tiếp thay vì một tụ điện nối tiếp tránh được vấn đề độ lợi phụ thuộc tần số (frequency-dependent), nhưng có nhược điểm là làm giảm độ lợi của bộ khuếch đại ở mọi tần số tín hiệu do làm suy giảm tín hiệu vào.
- Có thể dùng biến áp và tụ điện để ghép đầu ra của bộ khuếch đại với tải, nhằm ngăn điện áp DC đi tới tải.
- Các bộ khuếch đại nhiều tầng (Multi-stage) thường dùng ghép tụ giữa các tầng để loại bỏ vấn đề phân cực của tầng này ảnh hưởng tới phân cực của tầng khác.

## 4.12 Hồi tiếp

Nếu một tỷ lệ phần trăm tín hiệu đầu ra của bộ khuếch đại được nối về đầu vào, sao cho bộ khuếch đại khuếch đại một phần tín hiệu đầu ra của chính nó, ta có cái gọi là *hồi tiếp* (feedback). Hồi tiếp có hai loại: *dương* (còn gọi là *tái sinh* (regenerative)) và *âm* (còn gọi là *suy biến* (degenerative)). Hồi tiếp dương tăng cường chiều thay đổi điện áp đầu ra của bộ khuếch đại, còn hồi tiếp âm làm điều ngược lại.

Một ví dụ quen thuộc về hồi tiếp xảy ra trong hệ thống phát thanh công cộng (public-address, “PA”) khi ai đó cầm microphone quá gần loa: một tiếng “rít” hay “hú” the thé (high-pitched) xuất hiện, vì hệ thống khuếch đại âm thanh đang thu và khuếch đại chính tiếng ồn của nó. Cụ thể, đây là ví dụ về hồi tiếp *dương* hay *tái sinh*, vì bất kỳ âm thanh nào microphone thu được đều được khuếch đại và biến thành âm thanh to hơn qua loa, rồi lại được microphone thu, và cứ thế . . . kết quả là một tiếng ồn có âm lượng tăng dần cho tới khi hệ thống bị “bão hoà” và không thể tạo ra âm lượng lớn hơn nữa.

Người ta có thể thắc mắc hồi tiếp có ích lợi gì cho một mạch khuếch đại, khi có một ví dụ khó chịu như tiếng “hú” của hệ thống PA. Nếu ta đưa hồi tiếp dương, hay tái sinh, vào một mạch khuếch đại, nó có xu hướng tạo ra và duy trì dao động, với tần số được quyết định bởi giá trị các linh kiện xử lý tín hiệu hồi tiếp từ đầu ra về đầu vào. Đây là một cách tạo mạch *dao động* (oscillator) để tạo ra AC từ một nguồn cấp DC. Mạch dao động là những mạch rất hữu ích, nên hồi tiếp có một ứng dụng thực tế, rõ ràng đối với ta. Xem “Mạch dao động dịch pha” (trang 433) để thấy một ứng dụng thực tế của hồi tiếp dương.

Mặt khác, hồi tiếp âm có tác dụng “làm dịu” bộ khuếch đại: nếu tín hiệu đầu ra tình cờ tăng về độ lớn, tín hiệu hồi tiếp đưa một tác động làm giảm vào đầu vào của bộ khuếch đại, nhờ đó chống lại sự thay đổi của tín hiệu đầu ra. Trong khi hồi tiếp dương đẩy mạch khuếch đại về phía mất ổn định (dao động), hồi tiếp âm đẩy nó theo chiều ngược lại: về phía ổn định.

Một mạch khuếch đại có một lượng hồi tiếp âm nhất định không chỉ ổn định hơn, mà còn ít làm méo dạng sóng vào hơn và nhìn chung có thể khuếch đại một dải tần rộng hơn. Cái giá phải trả cho các ưu điểm này (hồi tiếp âm *phải* có nhược điểm nào đó chứ, đúng không?) là độ lợi giảm. Nếu một phần tín hiệu đầu ra của bộ khuếch đại được “hồi tiếp” về đầu vào để chống lại mọi thay đổi ở đầu ra, sẽ cần biên độ tín hiệu vào lớn hơn để đưa đầu ra của bộ khuếch đại tới cùng biên độ như trước. Điều này tạo thành sự giảm độ lợi. Tuy nhiên, các ưu điểm về độ ổn định, độ méo thấp hơn và băng thông lớn hơn đáng để đánh đổi lấy độ lợi giảm trong nhiều ứng dụng.

Hãy khảo sát một mạch khuếch đại đơn giản và xem ta có thể đưa hồi tiếp âm vào nó như thế nào, bắt đầu với Hình 4.104.

Cấu hình khuếch đại vẽ ở đây là emitter chung (common-emitter), với một mạch phân cực bằng resistor tạo bởi R<sub>1</sub> và R<sub>2</sub>. Tụ điện ghép V<sub>input</sub> với bộ khuếch đại để nguồn tín hiệu không bị mạch chia áp R<sub>1</sub>/R<sub>2</sub> áp một điện áp DC lên nó. Resistor R<sub>3</sub> có mục đích điều khiển độ lợi điện áp. Ta có thể bỏ nó để có độ lợi điện áp tối đa, nhưng vì các resistor base như thế này thường gặp trong mạch khuếch đại emitter chung (common-emitter), ta sẽ giữ nó trong sơ đồ này.

![](images/p266_1.png)

Hình 4.104: Mạch khuếch đại emitter chung (Common-emitter) không có hồi tiếp.

Như mọi mạch khuếch đại emitter chung (common-emitter), mạch này *đảo* tín hiệu vào khi khuếch đại. Nói cách khác, điện áp vào đi lên (positive-going) làm điện áp đầu ra giảm, hay đi về phía âm, và ngược lại. Các dạng sóng trên máy hiện sóng được vẽ trong Hình 4.105.

![](images/p266_2.png)

Hình 4.105: Mạch khuếch đại emitter chung (Common-emitter), không có hồi tiếp, với các dạng sóng tham chiếu để so sánh.

Vì đầu ra là bản tái tạo bị đảo, hay ảnh gương (mirror-image), của tín hiệu vào, bất kỳ kết nối nào giữa dây đầu ra (collector) và dây đầu vào (base) của transistor trong Hình 4.106 cũng sẽ tạo ra hồi tiếp *âm*.

Các điện trở R<sub>1</sub>, R<sub>2</sub>, R<sub>3</sub> và R<sub>f eedback</sub> cùng hoạt động như một mạch trộn tín hiệu (signal-mixing), sao cho điện áp tại base của transistor (so với đất) là trung bình có trọng số của điện áp vào và điện áp hồi tiếp, dẫn tới tín hiệu có biên độ giảm đi vào transistor. Vì vậy, mạch khuếch đại trong Hình 4.106 sẽ có độ lợi điện áp giảm, nhưng độ tuyến tính được cải thiện (giảm méo) và băng thông tăng.

![](images/p267_1.png)

Hình 4.106: Hồi tiếp âm, hồi tiếp collector, làm giảm tín hiệu đầu ra.

Tuy nhiên, một resistor nối collector với base không phải là cách duy nhất để đưa hồi tiếp âm vào mạch khuếch đại này. Một phương pháp khác, dù thoạt đầu khó hiểu hơn, là đặt một resistor giữa cực emitter của transistor và đất của mạch như trong Hình 4.107.

![](images/p267_2.png)

Hình 4.107: Hồi tiếp emitter: Một phương pháp khác để đưa hồi tiếp âm vào mạch.

Resistor hồi tiếp mới này có sụt áp tỷ lệ với dòng điện emitter qua transistor, và theo cách chống lại ảnh hưởng của tín hiệu vào lên tiếp giáp base-emitter của transistor. Hãy xem kỹ hơn tiếp giáp emitter-base và xem resistor mới này tạo ra khác biệt gì trong Hình 4.108.

Khi không có resistor hồi tiếp nối emitter xuống đất như trong Hình 4.108 (a) , bất kỳ mức tín hiệu vào (V<sub>input</sub>) nào đi qua được tụ ghép và mạch resistor R<sub>1</sub>/R<sub>2</sub>/R<sub>3</sub> đều sẽ được đặt trực tiếp lên tiếp giáp base-emitter làm điện áp vào của transistor (V<sub>B−E</sub>). Nói cách khác, khi không có resistor hồi tiếp, V<sub>B−E</sub> bằng V<sub>input</sub> . Vì vậy, nếu V<sub>input</sub> tăng 100 mV, thì V<sub>B−E</sub> tăng 100 mV: thay đổi ở cái này cũng là thay đổi ở cái kia, vì hai điện áp bằng nhau.

Giờ hãy xét tác dụng của việc chèn một resistor (R<sub>f eedback</sub>) giữa chân emitter của transistor và đất như trong Hình 4.108 (b).

![](images/p268_1.png)

Hình 4.108: (a) Không có hồi tiếp so với (b) hồi tiếp emitter. Dạng sóng ở collector bị đảo so với base. Ở (b), dạng sóng emitter cùng pha (in-phase) (theo emitter) với base, ngược pha với collector. Vì vậy, tín hiệu emitter bị trừ khỏi tín hiệu đầu ra collector.

Hãy để ý điện áp rơi trên R<sub>f eedback</sub> cộng với V<sub>B−E</sub> thành V<sub>input</sub>. Khi có R<sub>f eedback</sub> trong vòng V<sub>input</sub> −− V<sub>B−E</sub>, V<sub>B−E</sub> sẽ không còn bằng V<sub>input</sub>. Ta biết R<sub>f eedback</sub> sẽ có sụt áp tỷ lệ với dòng điện emitter, dòng điện này lại được điều khiển bởi dòng điện base, mà dòng điện base lại được điều khiển bởi điện áp rơi trên tiếp giáp base-emitter của transistor (V<sub>B−E</sub>). Vì vậy, nếu V<sub>input</sub> tăng theo chiều dương, nó sẽ làm tăng V<sub>B−E</sub>, gây ra nhiều dòng điện base hơn, gây ra nhiều dòng điện collector (tải) hơn, gây ra nhiều dòng điện emitter hơn, và gây ra nhiều điện áp hồi tiếp rơi trên R<sub>f eedback</sub> hơn. Tuy nhiên, sự tăng sụt áp này trên resistor hồi tiếp lại *trừ* khỏi V<sub>input</sub> để làm giảm V<sub>B−E</sub>, nên mức tăng điện áp thực tế của V<sub>B−E</sub> sẽ nhỏ hơn mức tăng điện áp của V<sub>input</sub>. Một mức tăng 100 mV ở V<sub>input</sub> sẽ không còn cho mức tăng đủ 100 mV ở V<sub>B−E</sub>, vì hai điện áp *không* bằng nhau.

Do đó, điện áp vào kiểm soát transistor kém hơn trước, và độ lợi điện áp của bộ khuếch đại giảm: đúng như ta kỳ vọng từ hồi tiếp âm.

Trong các mạch emitter chung (common-emitter) thực tế, hồi tiếp âm không chỉ là thứ xa xỉ; nó là thứ cần thiết để hoạt động ổn định. Trong một thế giới hoàn hảo, ta có thể chế tạo và vận hành một mạch khuếch đại transistor emitter chung (common-emitter) không có hồi tiếp âm, và có toàn bộ biên độ V<sub>input</sub> đặt lên tiếp giáp base-emitter của transistor. Điều này sẽ cho ta độ lợi điện áp lớn. Tuy nhiên, đáng tiếc là mối quan hệ giữa điện áp base-emitter và dòng điện base-emitter thay đổi theo nhiệt độ, như “phương trình diode” dự đoán. Khi transistor nóng lên, sụt áp thuận trên tiếp giáp base-emitter sẽ nhỏ hơn ứng với một dòng điện cho trước. Điều này gây ra vấn đề cho ta, vì mạch chia áp R<sub>1</sub>/R<sub>2</sub> được thiết kế để cung cấp đúng dòng điện tĩnh qua base của transistor để nó hoạt động ở bất kỳ lớp hoạt động nào ta muốn (trong ví dụ này, tôi đã vẽ bộ khuếch đại hoạt động ở chế độ lớp A (class-A)). Nếu mối quan hệ điện áp/dòng điện của transistor thay đổi theo nhiệt độ, lượng điện áp phân cực DC cần thiết cho lớp hoạt động mong muốn sẽ thay đổi. Một transistor nóng sẽ kéo nhiều dòng điện phân cực hơn với cùng lượng điện áp phân cực, khiến nó còn nóng lên hơn, kéo còn nhiều dòng điện phân cực hơn. Kết quả, nếu không được kiểm soát, được gọi là *thoát nhiệt* (thermal runaway).

Tuy nhiên, các bộ khuếch đại collector chung (Common-collector) (Hình 4.109) không bị thoát nhiệt. Tại sao vậy? Câu trả lời hoàn toàn liên quan tới hồi tiếp âm.

![](images/p269_1.png)

Hình 4.109: Mạch khuếch đại collector chung (theo emitter).

Lưu ý rằng mạch khuếch đại collector chung (common-collector) (Hình 4.109) có resistor tải đặt đúng vào chỗ ta đã đặt resistor R<sub>f eedback</sub> trong mạch trước ở Hình 4.108 (b): giữa emitter và đất. Điều này có nghĩa là điện áp duy nhất đặt lên tiếp giáp base-emitter của transistor là *hiệu* giữa V<sub>input</sub> và V<sub>output</sub>, dẫn tới độ lợi điện áp rất thấp (thường gần bằng 1 đối với mạch khuếch đại collector chung (common-collector)). Thoát nhiệt là không thể xảy ra với mạch khuếch đại này: nếu dòng điện base tình cờ tăng do transistor nóng lên, dòng điện emitter cũng sẽ tăng theo, gây sụt áp lớn hơn trên tải, sụt áp này lại *trừ* khỏi V<sub>input</sub> để làm giảm lượng điện áp rơi giữa base và emitter. Nói cách khác, hồi tiếp âm có được nhờ vị trí đặt resistor tải khiến vấn đề thoát nhiệt *tự điều chỉnh* (self-correcting). Đổi lại độ lợi điện áp giảm mạnh, ta có độ ổn định tuyệt vời và miễn nhiễm với thoát nhiệt.

Bằng cách thêm một resistor “hồi tiếp” giữa emitter và đất trong một mạch khuếch đại emitter chung (common-emitter), ta khiến bộ khuếch đại hoạt động bớt giống một mạch emitter chung (common-emitter) “lý tưởng” một chút và giống một mạch collector chung (common-collector) hơn một chút. Giá trị resistor hồi tiếp thường nhỏ hơn tải khá nhiều, giảm thiểu lượng hồi tiếp âm và giữ độ lợi điện áp khá cao.

Một lợi ích khác của hồi tiếp âm, thấy rõ trong mạch collector chung (common-collector), là nó có xu hướng làm độ lợi điện áp của bộ khuếch đại ít phụ thuộc vào đặc tính của transistor hơn. Lưu ý rằng trong mạch khuếch đại collector chung (common-collector), độ lợi điện áp gần bằng đơn vị (1), bất kể β của transistor. Điều này có nghĩa là, trong số những điều khác, ta có thể thay transistor trong mạch khuếch đại collector chung (common-collector) bằng một transistor có β khác mà không thấy thay đổi đáng kể nào về độ lợi điện áp. Trong mạch emitter chung (common-emitter), độ lợi điện áp phụ thuộc nhiều vào β. Nếu ta thay transistor trong mạch emitter chung (common-emitter) bằng một transistor khác có β khác, độ lợi điện áp của bộ khuếch đại sẽ thay đổi đáng kể. Trong một mạch khuếch đại emitter chung (common-emitter) có hồi tiếp âm, độ lợi điện áp vẫn sẽ phụ thuộc vào β của transistor ở một mức độ nào đó, nhưng không nhiều như trước, khiến mạch dễ dự đoán hơn bất chấp biến động β của transistor.

Việc phải đưa hồi tiếp âm vào mạch khuếch đại emitter chung (common-emitter) để tránh thoát nhiệt là một giải pháp không thoả đáng. Có thể tránh thoát nhiệt mà không phải triệt tiêu độ lợi điện áp vốn cao của bộ khuếch đại không? Một giải pháp vẹn cả đôi đường (best-of-both-worlds) cho tình thế khó xử này có sẵn cho ta nếu ta xem xét kỹ vấn đề: độ lợi điện áp mà ta phải giảm thiểu để tránh thoát nhiệt là độ lợi điện áp *DC*, không phải độ lợi điện áp *AC*. Rốt cuộc, không phải tín hiệu vào AC châm ngòi cho thoát nhiệt: mà là điện áp phân cực DC cần cho một lớp hoạt động nhất định: tín hiệu DC tĩnh mà ta dùng để “đánh lừa” transistor (về cơ bản là linh kiện DC) khuếch đại một tín hiệu AC. Ta có thể triệt tiêu độ lợi điện áp DC trong một mạch khuếch đại emitter chung (common-emitter) mà không triệt tiêu độ lợi điện áp AC nếu tìm ra cách cho hồi tiếp âm chỉ tác dụng với DC. Tức là, nếu ta chỉ hồi tiếp một tín hiệu DC đã đảo từ đầu ra về đầu vào, chứ không hồi tiếp tín hiệu AC đã đảo.

Resistor emitter R<sub>f eedback</sub> tạo ra hồi tiếp âm bằng cách có sụt áp tỷ lệ với dòng điện tải. Nói cách khác, hồi tiếp âm được thực hiện bằng cách chèn một trở kháng vào đường dòng điện emitter. Nếu muốn hồi tiếp DC nhưng không hồi tiếp AC, ta cần một trở kháng cao với DC nhưng thấp với AC. Loại mạch nào có trở kháng cao với DC nhưng trở kháng thấp với AC? Dĩ nhiên là một bộ lọc thông cao (high-pass)!

Bằng cách nối một tụ điện song song với resistor hồi tiếp như trong Hình 4.110, ta tạo ra đúng tình huống cần thiết: một đường từ emitter xuống đất dễ đi với AC hơn với DC.

![](images/p270_1.png)

Hình 4.110: Độ lợi điện áp AC cao được thiết lập lại nhờ thêm C<sub>bypass</sub> song song với R<sub>f eedback</sub>

Tụ điện mới cho AC “thoát” từ emitter của transistor xuống đất, nên sẽ không có điện áp AC đáng kể nào rơi từ emitter xuống đất để “hồi tiếp” về đầu vào và triệt tiêu độ lợi điện áp. Mặt khác, dòng điện một chiều không thể đi qua tụ thoát, nên phải đi qua resistor hồi tiếp, tạo ra một điện áp DC giữa emitter và đất, làm giảm độ lợi điện áp DC và ổn định đáp ứng DC của bộ khuếch đại, ngăn thoát nhiệt. Vì ta muốn điện kháng của tụ điện này (X<sub>C</sub>) càng thấp càng tốt, C<sub>bypass</sub> nên có giá trị tương đối lớn. Vì cực tính trên tụ điện này sẽ không bao giờ thay đổi, có thể an toàn dùng tụ phân cực (tụ hoá) cho nhiệm vụ này.

Một cách tiếp cận khác đối với vấn đề hồi tiếp âm làm giảm độ lợi điện áp là dùng bộ khuếch đại nhiều tầng (multi-stage) thay vì bộ khuếch đại một transistor (single-transistor). Nếu độ lợi đã bị suy giảm của một transistor không đủ cho nhiệm vụ, ta có thể dùng nhiều transistor để bù cho mức giảm do hồi tiếp. Một mạch ví dụ cho thấy hồi tiếp âm trong một mạch khuếch đại emitter chung (common-emitter) ba tầng (three-stage) là Hình 4.111.

![](images/p271_1.png)

Hình 4.111: Hồi tiếp vòng qua một số “lẻ” tầng ghép trực tiếp tạo ra hồi tiếp âm.

Đường hồi tiếp từ đầu ra cuối cùng về đầu vào đi qua một resistor duy nhất, R<sub>f eedback</sub>. Vì mỗi tầng là một mạch khuếch đại emitter chung (common-emitter) (nên có đảo), số tầng lẻ từ đầu vào tới đầu ra sẽ đảo tín hiệu đầu ra; hồi tiếp sẽ là âm (suy biến). Có thể dùng lượng hồi tiếp tương đối lớn mà không hy sinh độ lợi điện áp, vì ba tầng khuếch đại ngay từ đầu đã cho rất nhiều độ lợi.

Thoạt đầu, triết lý thiết kế này có vẻ kém thanh nhã và thậm chí phản tác dụng (counter-productive). Chẳng phải đây là một cách khá thô để bù tổn hao độ lợi do dùng hồi tiếp âm, chỉ đơn giản là lấy lại độ lợi bằng cách thêm hết tầng này tới tầng khác sao? Tạo ra một độ lợi điện áp khổng lồ bằng ba tầng transistor để làm gì nếu ta dù sao cũng sẽ làm suy giảm toàn bộ độ lợi đó bằng hồi tiếp âm? Điểm mấu chốt, dù có thể thoạt đầu không rõ ràng, là tăng tính dự đoán được và độ ổn định của toàn mạch. Nếu ba tầng transistor được thiết kế để cho độ lợi điện áp cao tuỳ ý (hàng chục nghìn, hoặc hơn) khi không có hồi tiếp, sẽ thấy rằng việc thêm hồi tiếp âm làm độ lợi điện áp tổng ít phụ thuộc vào độ lợi của từng tầng hơn, và xấp xỉ bằng tỷ số đơn giản R<sub>f eedback</sub>/R<sub>in</sub>. Mạch càng có nhiều độ lợi điện áp (khi không có hồi tiếp), độ lợi điện áp sẽ càng xấp xỉ sát R<sub>f eedback</sub>/R<sub>in</sub> khi đã thiết lập hồi tiếp. Nói cách khác, độ lợi điện áp trong mạch này được cố định bởi giá trị của hai resistor, và không gì khác.

Đây là một ưu điểm đối với việc sản xuất hàng loạt (mass-production) mạch điện tử: nếu có thể chế tạo bộ khuếch đại có độ lợi dự đoán được bằng các transistor có giá trị β biến động rộng, việc chọn và thay thế linh kiện sẽ dễ dàng hơn. Nó cũng có nghĩa là độ lợi của bộ khuếch đại ít thay đổi theo nhiệt độ. Nguyên lý kiểm soát độ lợi ổn định thông qua một bộ khuếch đại độ lợi cao (high-gain) được “thuần hoá” bằng hồi tiếp âm này được nâng lên gần như thành một nghệ thuật trong các mạch điện tử gọi là *bộ khuếch đại thuật toán* (operational amplifiers), hay *op-amp* (op-amps). Bạn có thể đọc thêm nhiều về các mạch này ở một chương sau của cuốn sách này!

- **ÔN TẬP:**
- *Hồi tiếp* (feedback) là việc ghép đầu ra của bộ khuếch đại với đầu vào của nó.
- Hồi tiếp *dương*, hay *tái sinh* (regenerative), có xu hướng làm mạch khuếch đại mất ổn định, khiến nó tạo ra dao động (AC). Tần số của các dao động này phần lớn được quyết định bởi các linh kiện trong mạch hồi tiếp.
- Hồi tiếp *âm*, hay *suy biến* (degenerative), có xu hướng làm mạch khuếch đại ổn định hơn, khiến đầu ra của nó thay đổi *ít hơn* ứng với một tín hiệu vào cho trước so với khi không có hồi tiếp. Điều này làm giảm độ lợi của bộ khuếch đại, nhưng có ưu điểm là giảm méo và tăng băng thông (dải tần số mà bộ khuếch đại xử lý được).
- Có thể đưa hồi tiếp âm vào mạch emitter chung (common-emitter) bằng cách ghép collector với base, hoặc bằng cách chèn một resistor giữa emitter và đất.
- Resistor “hồi tiếp” từ emitter xuống đất (emitter-to-ground) thường có trong mạch emitter chung (common-emitter) như một biện pháp phòng ngừa *thoát nhiệt* (thermal runaway).
- Hồi tiếp âm còn có ưu điểm là làm độ lợi điện áp của bộ khuếch đại phụ thuộc nhiều hơn vào giá trị resistor và ít phụ thuộc hơn vào đặc tính của transistor.
- Các bộ khuếch đại collector chung (Common-collector) có rất nhiều hồi tiếp âm, do vị trí đặt resistor tải giữa emitter và đất. Hồi tiếp này giải thích độ lợi điện áp cực kỳ ổn định của bộ khuếch đại, cũng như khả năng miễn nhiễm với thoát nhiệt của nó.
- Có thể thiết lập lại (re-established) độ lợi điện áp cho mạch emitter chung (common-emitter) mà không hy sinh khả năng miễn nhiễm với thoát nhiệt, bằng cách nối một *tụ thoát* (bypass capacitor) song song với “resistor hồi tiếp” ở emitter.
- Nếu độ lợi điện áp của bộ khuếch đại cao tuỳ ý (hàng chục nghìn, hoặc hơn), và hồi tiếp âm được dùng để giảm độ lợi xuống mức hợp lý, sẽ thấy rằng độ lợi sẽ xấp xỉ bằng R<sub>f eedback</sub>/R<sub>in</sub>. Các thay đổi về β của transistor hoặc giá trị các linh kiện bên trong khác sẽ ít ảnh hưởng tới độ lợi điện áp khi có hồi tiếp, cho ra một bộ khuếch đại ổn định và dễ thiết kế.

## 4.13 Trở kháng của bộ khuếch đại

Trở kháng vào thay đổi đáng kể theo cấu hình mạch như trong Hình 4.112. Nó cũng thay đổi theo phân cực. Không được xét ở đây là việc trở kháng vào là số phức và thay đổi theo tần số. Với emitter chung (common-emitter) và collector chung (common-collector), nó bằng điện trở base nhân với β. Điện trở base có thể vừa ở bên trong vừa ở bên ngoài transistor. Với collector chung (common-collector):

R<sub>in</sub> = βR<sub>E</sub>

Với mạch emitter chung (common-emitter) thì phức tạp hơn một chút. Ta cần biết điện trở emitter bên trong r<sub>EE</sub> . Nó được cho bởi:

r<sub>EE</sub> = KT/I<sub>E</sub>m

```
where:
```

K=1.38×10<sup>−23</sup> watt-sec/<sup>o</sup>C, hằng số Boltzmann

```
T= temperature in Kelvins ∼=300.
```

I<sub>E</sub> = dòng điện emitter

```
m = varies from 1 to 2 for Silicon
```

R<sub>E</sub> ∼= 0.026V/I<sub>E</sub> = 26mV/I<sub>E</sub> *(ghi chú: đúng là r<sub>EE</sub> ∼= 0.026V/I<sub>E</sub>)*

Vì vậy, với mạch emitter chung (common-emitter), Rin là

Rin = βr<sub>EE</sub>

Ví dụ, điện trở vào của một cấu hình CE có β = 100, được phân cực ở 1 mA là:

**r**<sub>EE</sub> **= 26mV/1mA = 26**Ω

Rin = β r<sub>EE</sub> = 100(26) = 2600Ω

Hơn nữa, một Rin chính xác hơn cho collector chung (common-collector) lẽ ra phải tính cả r<sub>EE</sub>

Rin = β (R<sub>E</sub> + r<sub>EE</sub>)

Phương trình này (ở trên) cũng áp dụng được cho cấu hình emitter chung (common-emitter) có resistor emitter.

Trở kháng vào của cấu hình base chung (common-base) là Rin = r<sub>EE</sub>.

Trở kháng vào cao của cấu hình collector chung (common-collector) phối hợp với các nguồn trở kháng cao. Microphone tinh thể hoặc gốm là một nguồn trở kháng cao như vậy. Cách bố trí base chung (common-base) đôi khi được dùng trong các mạch RF (tần số vô tuyến) để phối hợp với một nguồn trở kháng thấp, ví dụ như đường cấp cáp đồng trục 50 Ω. Với các nguồn trở kháng vừa phải, emitter chung (common-emitter) là lựa chọn phối hợp tốt. Một ví dụ là microphone động.

Trở kháng ra của ba cấu hình cơ bản được liệt kê trong Hình 4.112. Trở kháng ra vừa phải của cấu hình emitter chung (common-emitter) góp phần làm nó trở thành lựa chọn phổ biến cho mục đích chung. Trở kháng ra thấp của collector chung (common-collector) được dùng hiệu quả trong phối hợp trở kháng, ví dụ, phối hợp không biến áp với loa 4 Ohm. Có vẻ không có công thức đơn giản nào cho trở kháng ra. Tuy nhiên, R. Victor Jones có xây dựng các biểu thức cho điện trở ra. [3]

- **ÔN TẬP:**
- Xem Hình 4.112.

## 4.14 Gương dòng điện (Current mirror)

Một mạch dùng transistor lưỡng cực tiếp giáp hay được sử dụng (often-used) là cái gọi là (so-called) *gương dòng điện* (current mirror), đóng vai trò một bộ ổn dòng đơn giản, cung cấp dòng điện gần như không đổi cho tải trong một dải điện trở tải rộng.

Ta biết rằng ở một transistor hoạt động trong chế độ tích cực, dòng điện collector bằng dòng điện base nhân với tỷ số β. Ta cũng biết tỷ số giữa dòng điện collector và dòng điện emitter được gọi là α. Vì dòng điện collector bằng dòng điện base nhân với β, và dòng điện emitter là tổng của dòng điện base và dòng điện collector, α phải suy ra được bằng toán học từ β. Nếu làm phép tính đại số, bạn sẽ thấy α = β/(β+1) với bất kỳ transistor nào.

Ta đã thấy việc duy trì dòng điện base không đổi qua một transistor đang tích cực dẫn tới việc ổn định dòng điện collector như thế nào, theo tỷ số β. Tỷ số α cũng hoạt động tương tự: nếu dòng điện emitter được giữ không đổi, dòng điện collector sẽ giữ ở một giá trị ổn định, được điều tiết, chừng nào transistor còn đủ sụt áp collector-emitter (collector-to-emitter) để duy trì nó ở chế độ tích cực. Vì vậy, nếu ta có cách giữ dòng điện emitter qua transistor không đổi, transistor sẽ làm việc để ổn định dòng điện collector ở một giá trị không đổi.

![](images/p274_1.png)

Hình 4.112: Các đặc tính của bộ khuếch đại, phỏng theo GE Transistor Manual, Hình 1.21.[2]

Hãy nhớ rằng tiếp giáp base-emitter của BJT không gì hơn một tiếp giáp PN, giống như một diode, và “phương trình diode” chỉ rõ bao nhiêu dòng điện sẽ đi qua một tiếp giáp PN ứng với sụt áp thuận và nhiệt độ tiếp giáp cho trước:

![](images/p274_2.png)

Nếu cả điện áp tiếp giáp lẫn nhiệt độ đều được giữ không đổi, thì dòng điện qua tiếp giáp PN sẽ không đổi. Theo lập luận này, nếu ta giữ điện áp base-emitter của transistor không đổi, thì dòng điện emitter của nó sẽ không đổi, với điều kiện nhiệt độ không đổi. (Hình 4.113)

![](images/p275_1.png)

Hình 4.113: V<sub>BE</sub> không đổi cho I<sub>B</sub> không đổi, I<sub>E</sub> không đổi và I<sub>C</sub> không đổi.

Dòng điện emitter không đổi này, nhân với một tỷ số α không đổi, cho một dòng điện collector không đổi qua R<sub>load</sub>, nếu có đủ điện áp pin để giữ transistor ở chế độ tích cực với mọi thay đổi điện trở của R<sub>load</sub>.

Để duy trì một điện áp không đổi trên tiếp giáp base-emitter của transistor, hãy dùng một diode phân cực thuận (forward-biased) để thiết lập một điện áp không đổi khoảng 0.7 volt, và nối nó song song với tiếp giáp base-emitter như trong Hình 4.114.

![](images/p275_2.png)

Hình 4.114: Tiếp giáp diode 0.7 V duy trì điện áp base không đổi, và dòng điện base không đổi.

Điện áp rơi trên diode có lẽ sẽ không đúng bằng 0.7 volt. Lượng điện áp thuận chính xác rơi trên nó phụ thuộc vào dòng điện qua diode và nhiệt độ của diode, tất cả theo phương trình diode. Nếu dòng điện diode tăng (chẳng hạn bằng cách giảm điện trở của R<sub>bias</sub>), sụt áp của nó sẽ tăng nhẹ, làm tăng sụt áp trên tiếp giáp base-emitter của transistor, điều này sẽ làm tăng dòng điện emitter theo cùng tỷ lệ, giả sử tiếp giáp PN của diode và tiếp giáp base-emitter của transistor khớp tốt (well-matched) với nhau. Nói cách khác, dòng điện emitter của transistor sẽ luôn gần bằng dòng điện diode. Nếu bạn thay đổi dòng điện diode bằng cách thay đổi giá trị điện trở của R<sub>bias</sub>, thì dòng điện emitter của transistor sẽ thay đổi theo, vì dòng điện emitter được mô tả bằng cùng phương trình với dòng điện diode, và cả hai tiếp giáp PN đều chịu cùng sụt áp.

Hãy nhớ rằng dòng điện collector của transistor gần bằng dòng điện emitter của nó, vì tỷ số α của một transistor điển hình gần bằng đơn vị (1). Nếu ta kiểm soát được dòng điện emitter của transistor bằng cách đặt dòng điện diode qua một thao tác chỉnh resistor đơn giản, thì ta cũng kiểm soát được dòng điện collector của transistor. Nói cách khác, dòng điện collector bắt chước, hay *phản chiếu*, dòng điện diode.

Vì vậy, dòng điện qua resistor R<sub>load</sub> là hàm của dòng điện do resistor phân cực đặt ra, hai dòng điện gần bằng nhau. Đây là chức năng của mạch gương dòng điện: ổn định dòng điện qua resistor tải bằng cách điều chỉnh thuận tiện giá trị của R<sub>bias</sub>. Dòng điện qua diode được mô tả bằng một phương trình đơn giản: điện áp nguồn cấp trừ điện áp diode (một giá trị gần như không đổi), chia cho điện trở của R<sub>bias</sub>.

Để khớp tốt hơn đặc tính của hai tiếp giáp PN (tiếp giáp diode và tiếp giáp base-emitter của transistor), có thể dùng một transistor thay cho diode thông thường, như trong Hình 4.115 (a).

![](images/p276_1.png)

Hình 4.115: Các mạch gương dòng điện.

Vì nhiệt độ là một yếu tố trong “phương trình diode”, và ta muốn hai tiếp giáp PN hoạt động giống hệt nhau trong mọi điều kiện hoạt động, ta nên giữ hai transistor ở đúng cùng một nhiệt độ. Điều này dễ làm với linh kiện rời bằng cách dán hai vỏ transistor quay lưng vào nhau (back-to-back). Nếu các transistor được sản xuất cùng nhau trên một chip silicon duy nhất (thành cái gọi là (so-called) *mạch tích hợp* (integrated circuit), hay *IC*), người thiết kế nên đặt hai transistor gần nhau để tạo điều kiện truyền nhiệt giữa chúng.

Mạch gương dòng điện vẽ với hai transistor NPN trong Hình 4.115 (a) đôi khi được gọi là kiểu *hút dòng* (current-sinking), vì transistor ổn định dẫn dòng điện tới tải *từ đất* (“hút” dòng điện), thay vì *từ cực dương của pin* (“cấp” dòng điện). Nếu muốn có tải nối đất và một mạch gương *cấp dòng* (current sourcing), ta có thể dùng transistor PNP như Hình 4.115 (b).

Dù có thể sản xuất resistor trong IC, chế tạo transistor thì dễ hơn. Người thiết kế IC tránh bớt resistor bằng cách thay resistor tải bằng nguồn dòng. Một mạch như bộ khuếch đại thuật toán lắp từ linh kiện rời sẽ có ít transistor và nhiều resistor. Phiên bản mạch tích hợp sẽ có nhiều transistor và ít resistor. Trong Hình 4.116, một điện áp tham chiếu, Q1, điều khiển nhiều nguồn dòng: Q2, Q3 và Q4. Nếu Q2 và Q3 là các transistor có diện tích bằng nhau, các dòng điện tải I<sub>load</sub> sẽ bằng nhau. Nếu cần 2·I<sub>load</sub>, hãy mắc song song Q2 và Q3. Tốt hơn nữa, hãy chế tạo một transistor, chẳng hạn Q3, có diện tích gấp đôi Q2. Khi đó dòng điện I3 sẽ gấp đôi I2. Nói cách khác, dòng điện tải tỷ lệ theo diện tích transistor.

![](images/p277_1.png)

Hình 4.116: Nhiều gương dòng điện có thể được điều khiển chung từ một nguồn điện áp duy nhất (Q1 - R<sub>bias</sub>).

Lưu ý rằng theo thông lệ, đường điện áp base được vẽ xuyên qua các ký hiệu transistor khi có nhiều gương dòng điện! Hoặc như trường hợp Q4 trong Hình 4.116, hai nguồn dòng gắn với một ký hiệu transistor duy nhất. Các resistor tải được vẽ gần như vô hình để nhấn mạnh rằng chúng không tồn tại trong hầu hết trường hợp. Tải thường là một mạch transistor (nhiều transistor) khác, chẳng hạn một cặp emitter của bộ khuếch đại vi sai, ví dụ Q3 và Q4 trong ”Một bộ khuếch đại thuật toán đơn giản” (trang 408). Thường thì tải collector của một transistor không phải là resistor mà là một gương dòng điện. Ví dụ, tải collector của Q4 (trang 408) là một gương dòng điện (Q2).

Để xem ví dụ về gương dòng điện có nhiều đầu ra collector, xem Q13 trong model op-amp 741 (trang 408). Các đầu ra gương dòng điện Q13 thay thế resistor làm tải collector cho Q15 và Q17. Từ các ví dụ này, ta thấy trong mạch tích hợp, gương dòng điện được ưa dùng làm tải hơn resistor.

- **ÔN TẬP:**
- *Gương dòng điện* (current mirror) là một mạch transistor ổn định dòng điện qua một điện trở tải, điểm ổn định được đặt bằng một thao tác chỉnh resistor đơn giản.
- Các transistor trong mạch gương dòng điện phải được giữ ở cùng nhiệt độ để hoạt động chính xác. Khi dùng transistor rời, bạn có thể dán các vỏ của chúng vào nhau để làm điều này.
- Mạch gương dòng điện có hai loại cơ bản: cấu hình *hút* dòng (sinking), trong đó transistor ổn định nối tải xuống đất; và cấu hình *cấp* dòng (sourcing), trong đó transistor ổn định nối tải tới cực dương của nguồn cấp DC.

## 4.15 Định mức và vỏ đóng gói transistor

Như mọi linh kiện điện và điện tử, transistor bị giới hạn về lượng điện áp và dòng điện mà mỗi chiếc chịu được mà không bị hư hại. Vì transistor phức tạp hơn một số linh kiện khác mà bạn đã quen tới lúc này, chúng thường có nhiều loại định mức hơn. Dưới đây là mô tả từng mục một số định mức transistor điển hình.

*Tiêu tán power* (Power dissipation): Khi transistor dẫn dòng điện giữa collector và emitter, nó cũng có sụt áp giữa hai điểm đó. Tại bất kỳ thời điểm nào, power do transistor tiêu tán bằng tích (phép nhân) của dòng điện collector và điện áp collector-emitter. Giống như resistor, transistor được định mức theo số watt mà mỗi chiếc có thể tiêu tán an toàn mà không bị hư hại. Nhiệt độ cao là kẻ thù chết người của mọi linh kiện semiconductor, và transistor lưỡng cực thường dễ bị hư hại do nhiệt hơn hầu hết các loại khác. Định mức power luôn được tham chiếu theo nhiệt độ không khí môi trường (xung quanh). Khi transistor được dùng trong môi trường nóng hơn (>25<sub>o</sub>, *(ghi chú: đúng là (>25 <sup>o</sup>C),)* định mức power của chúng phải được *giảm định mức* (derated) để tránh rút ngắn tuổi thọ.

*Điện áp ngược* (Reverse voltages): Như với diode, transistor lưỡng cực được định mức theo điện áp phân cực ngược (reverse-bias) tối đa cho phép trên các tiếp giáp PN của chúng. Điều này gồm định mức điện áp cho tiếp giáp emitter-base V<sub>EB</sub> , tiếp giáp collector-base V<sub>CB</sub> , và cả từ collector tới emitter V<sub>CE</sub> .

V<sub>EB</sub> , điện áp ngược tối đa từ emitter tới base, khoảng 7 V đối với một số transistor tín hiệu nhỏ. Một số người thiết kế mạch dùng BJT rời làm diode zener 7 V với một resistor hạn dòng nối tiếp. Các đầu vào transistor của mạch tích hợp analog cũng có định mức V<sub>EB</sub>, nếu vượt quá sẽ gây hư hại, không được phép để các đầu vào hoạt động như zener.

Định mức điện áp collector-emitter tối đa V<sub>CE</sub> có thể được hiểu là điện áp tối đa nó chịu được khi ở chế độ ngắt hoàn toàn (full-cutoff) (không có dòng điện base). Định mức này đặc biệt quan trọng khi dùng transistor lưỡng cực làm công tắc. Giá trị điển hình cho một transistor tín hiệu nhỏ là 60 tới 80 V. Ở transistor power, nó có thể lên tới 1000 V, ví dụ như transistor lái tia quét ngang trong màn hình ống tia âm cực.

*Dòng điện collector*: Nhà sản xuất sẽ cho một giá trị tối đa của dòng điện collector I<sub>C</sub> tính bằng ampere. Giá trị điển hình cho transistor tín hiệu nhỏ là hàng chục tới hàng trăm mA, hàng chục A đối với transistor power. Hãy hiểu rằng con số tối đa này giả định trạng thái bão hoà (sụt áp collector-emitter tối thiểu). Nếu transistor *không* bão hoà, và thực tế đang có sụt áp đáng kể giữa collector và emitter, định mức tiêu tán power tối đa nhiều khả năng sẽ bị vượt trước định mức dòng điện collector tối đa. Chỉ là một điều cần ghi nhớ khi thiết kế mạch transistor!

*Điện áp bão hoà*: Lý tưởng, một transistor bão hoà hoạt động như một tiếp điểm công tắc đóng giữa collector và emitter, có sụt áp bằng không ở dòng điện collector tối đa. Trong thực tế, điều này *không bao giờ* đúng. Nhà sản xuất sẽ chỉ rõ sụt áp tối đa của transistor khi bão hoà, cả giữa collector và emitter, lẫn giữa base và emitter (sụt áp thuận của tiếp giáp PN đó). Sụt áp Collector-emitter khi bão hoà thường được kỳ vọng là 0.3 volt hoặc nhỏ hơn, nhưng con số này dĩ nhiên phụ thuộc vào loại transistor cụ thể. Transistor điện áp thấp, V<sub>CE</sub> thấp, có điện áp bão hoà thấp hơn. Điện áp bão hoà cũng thấp hơn khi dòng điện kích base cao hơn.

Sụt áp thuận Base-emitter, kV<sub>BE</sub> *(ghi chú: đúng là V<sub>BE</sub>)* , tương tự như của một diode tương đương, ∼=0.7 V, điều này không có gì ngạc nhiên.

*Beta*: Tỷ số dòng điện collector trên dòng điện base, β là tham số cơ bản đặc trưng cho khả năng khuếch đại của transistor lưỡng cực. β thường được giả định là một con số không đổi trong các phép tính mạch, nhưng đáng tiếc là trong thực tế điều này còn xa mới đúng. Vì vậy, nhà sản xuất cung cấp một tập các con số β (hoặc “h<sub>f e</sub>”) cho một transistor trong một dải điều kiện hoạt động rộng, thường dưới dạng các định mức tối đa/tối thiểu/điển hình. Có thể bạn sẽ ngạc nhiên khi thấy β có thể thay đổi rộng đến mức nào trong các giới hạn hoạt động bình thường. Một transistor tín hiệu nhỏ (small-signal) phổ biến, 2N3903, được công bố có β từ 15 tới 150 tuỳ theo lượng dòng điện collector. Nhìn chung, β cao nhất ở dòng điện collector trung bình, giảm ở dòng điện collector rất thấp và rất cao. h<sub>f e</sub> là độ lợi AC tín hiệu nhỏ; h<sub>F E</sub> là độ lợi tín hiệu AC lớn hoặc độ lợi DC.

*Alpha*: tỷ số dòng điện collector trên dòng điện emitter, α=I<sub>C</sub>/I<sub>E</sub> . α có thể được suy ra từ β, với α=β/(β +1) .

Transistor lưỡng cực có rất nhiều loại vỏ vật lý. Loại vỏ chủ yếu phụ thuộc vào mức tiêu tán power yêu cầu của transistor, giống như resistor: tiêu tán power tối đa càng lớn, linh kiện càng phải lớn để giữ mát. Hình 4.117 cho thấy vài loại vỏ tiêu chuẩn cho linh kiện semiconductor ba cực (three-terminal), loại nào cũng có thể dùng để chứa một transistor lưỡng cực. Có nhiều linh kiện semiconductor khác ngoài transistor lưỡng cực cũng có ba điểm nối. Lưu ý rằng sơ đồ chân của transistor vỏ nhựa có thể khác nhau ngay trong cùng một loại vỏ, ví dụ TO-92 trong Hình 4.117. *Không thể* nhận diện chắc chắn một linh kiện semiconductor ba cực (three-terminal) mà không tra mã linh kiện in trên nó, hoặc đem nó qua một loạt phép thử điện.

![](images/p279_1.png)

Hình 4.117: Các loại vỏ transistor, kích thước tính bằng mm.

Các vỏ transistor nhựa nhỏ như TO-92 có thể tiêu tán vài trăm milliwatt. Các vỏ kim loại, TO-18 và TO-39, có thể tiêu tán nhiều power hơn, vài trăm milliwatt. Các vỏ transistor power bằng nhựa như TO-220 và TO-247 tiêu tán hơn 100 watt rất nhiều, gần bằng mức tiêu tán của TO-3 toàn kim loại. Các định mức tiêu tán liệt kê trong Hình 4.117 là mức tối đa mà tác giả từng gặp với các linh kiện công suất cao (high powered). Hầu hết transistor power có định mức bằng một nửa hoặc thấp hơn số watt liệt kê. Hãy tra datasheet của linh kiện cụ thể để biết định mức thực tế. Die semiconductor trong vỏ nhựa TO-220 và TO-247 được gắn lên một khối kim loại dẫn nhiệt, khối này truyền nhiệt từ mặt sau của vỏ sang một *tản nhiệt* (heatsink) kim loại, không vẽ. Một lớp mỡ dẫn nhiệt mỏng được phết lên kim loại trước khi gắn transistor lên tản nhiệt. Vì khối kim loại của TO-220 và TO-247, và vỏ TO-3, được nối với collector, đôi khi cần cách điện chúng khỏi một tản nhiệt nối đất bằng một long đen mica hoặc polymer đặt xen giữa. Các định mức trong datasheet cho các vỏ power chỉ có giá trị khi gắn lên tản nhiệt. Không có tản nhiệt, một TO-220 tiêu tán an toàn khoảng 1 watt trong không khí tự do.

Các định mức tiêu tán power tối đa trong datasheet khó đạt được trong thực tế. Tiêu tán power tối đa dựa trên việc tản nhiệt giữ vỏ transistor ở không quá 25<sup>o</sup>C. Điều này khó làm với tản nhiệt làm mát bằng không khí. Mức tiêu tán power cho phép giảm khi nhiệt độ tăng. Điều này được gọi là giảm định mức (derating). Nhiều datasheet linh kiện power có đồ thị tiêu tán theo nhiệt độ vỏ.

- **ÔN TẬP:**
- *Tiêu tán power* (Power dissipation): mức tiêu tán power tối đa cho phép khi hoạt động liên tục.
- *Điện áp ngược* (Reverse voltages): V<sub>CE</sub> , V<sub>CB</sub> , V<sub>EB</sub> tối đa cho phép.
- *Dòng điện collector*: dòng điện collector tối đa cho phép.
- *Điện áp bão hoà* là sụt áp V<sub>CE</sub> ở một transistor bão hoà (dẫn hoàn toàn).
- *Beta*: β=I<sub>C</sub>/I<sub>B</sub>
- *Alpha*: α=I<sub>C</sub>/I<sub>E</sub> α= β/(β +1)
- *Vỏ* (Packages) transistor là một yếu tố chính trong tiêu tán power. Vỏ lớn hơn tiêu tán nhiều power hơn.

## 4.16 Các điểm kỳ quặc của BJT

Một transistor lý tưởng sẽ có độ méo 0% khi khuếch đại tín hiệu. Độ lợi của nó sẽ trải tới mọi tần số. Nó sẽ điều khiển hàng trăm ampere dòng điện, ở hàng trăm độ C. Trong thực tế, các linh kiện hiện có đều gây méo. Khuếch đại bị giới hạn ở đầu tần số cao của phổ. Linh kiện thực chỉ chịu được hàng chục ampere khi có biện pháp phòng ngừa. Phải cẩn thận khi mắc song song transistor để có dòng điện cao hơn. Hoạt động ở nhiệt độ cao có thể phá huỷ transistor nếu không có biện pháp phòng ngừa.

![](images/p281_1.png)

Hình 4.118: Méo trong mạch khuếch đại emitter chung (common-emitter) tín hiệu lớn.

### 4.16.1 Tính phi tuyến

Mạch khuếch đại emitter chung (common-emitter) lớp A (tương tự Hình 4.34) được kích gần tới mức bị xén trong Hình 4.118 . Lưu ý rằng đỉnh dương phẳng hơn các đỉnh âm. Sự méo này không chấp nhận được trong nhiều ứng dụng như âm thanh độ trung thực cao (high-fidelity).

Bộ khuếch đại tín hiệu nhỏ tương đối tuyến tính vì chúng dùng một đoạn tuyến tính nhỏ của đặc tính transistor. Bộ khuếch đại tín hiệu lớn không tuyến tính 100% vì các đặc tính transistor như β không cố định, mà thay đổi theo dòng điện collector. β cao ở dòng điện collector thấp, và thấp ở dòng điện rất thấp hoặc dòng điện cao. Tuy vậy, điều ta chủ yếu gặp là β giảm khi dòng điện collector tăng.

Listing SPICE trong Bảng 4.119 minh hoạ cách định lượng mức độ méo. Lệnh ”.fourier 2000 v(2)” bảo SPICE thực hiện phân tích fourier ở 2000 Hz trên đầu ra v(2). Tại dòng lệnh, ”spice -b circuitname.cir” tạo ra đầu ra phân tích Fourier trong Bảng 4.119. Nó cho thấy THD (total harmonic distortion, tổng méo hài) hơn 10%, và đóng góp của từng hài riêng lẻ.

Một giải pháp một phần cho sự méo này là giảm dòng điện collector hoặc cho bộ khuếch đại hoạt động trên một phần nhỏ hơn của đường tải. Giải pháp triệt để là áp dụng hồi tiếp âm. Xem (trang 256).

### 4.16.2 Trôi theo nhiệt độ

Nhiệt độ ảnh hưởng tới các đặc tính AC và DC của transistor. Hai khía cạnh của vấn đề này là biến động nhiệt độ môi trường và tự gia nhiệt (self-heating). Một số ứng dụng, như quân sự và ô tô, đòi hỏi hoạt động trong một dải nhiệt độ mở rộng. Các mạch trong môi trường ôn hoà vẫn chịu tự gia nhiệt (self-heating), đặc biệt là các mạch công suất cao (high power).

```
common-emitter amplifier
Vbias 4 0 0.74
Vsig  5 4 sin (0 125m 2000 0 0)     spice -b ce.cir
rbias 6 5 2k                        Fourier analysis
q1 2 6 0 q2n2222                    v(2):
r 3 2 1000                          THD: 10.4688
v1 3 0 dc 10                        Har Freq  Norm Mag
.model q2n2222 npn (is=19f bf=150   --- ----  --------
+ vaf=100 ikf=0.18 ise=50p ne=2.5   0   0     0
+ br=7.5                            1   2000  1
+ var=6.4 ikr=12m isc=8.7p nc=1.2   2   4000  0.097992
+ rb=50                             3   6000  0.036541
+ re=0.4 rc=0.3 cje=26p tf=0.5n     4   8000  0.004387
+ cjc=11p tr=7n xtb=1.5 kf=0.032f   5  10000  0.001158
+ af=1)                             6  12000  0.000893
.fourier 2000 v(2)                  7  14000  0.000211
.tran 0.02m 0.74m                   8  16000  3.81e-05
.end                                9  18000  3.37e-05
```

Hình 4.119: Net list SPICE: cho phân tích quá độ và phân tích fourier. Phân tích Fourier cho thấy tổng méo hài (total harmonic distortion, THD) 10%.

Dòng điện rò I<sub>CO</sub> và β tăng theo nhiệt độ. β DC h<sub>F E</sub> tăng theo hàm mũ. β AC h<sub>f e</sub> tăng, nhưng không nhanh bằng. Nó tăng gấp đôi trong dải từ -55<sup>o</sup> tới 85<sup>o</sup> C. Khi nhiệt độ tăng, sự tăng h<sub>f e</sub> sẽ cho đầu ra emitter chung (common-emitter) lớn hơn, có thể bị xén trong trường hợp cực đoan. Sự tăng h<sub>F E</sub> làm dịch điểm phân cực, có thể làm xén một đỉnh. Sự dịch điểm phân cực bị khuếch đại trong các bộ khuếch đại nhiều tầng (multi-stage) ghép trực tiếp (direct-coupled). Giải pháp là một dạng hồi tiếp âm nào đó để ổn định điểm phân cực. Điều này cũng ổn định độ lợi AC.

Nhiệt độ tăng trong Hình 4.120 (a) sẽ làm giảm V<sub>BE</sub> so với mức danh định 0.7V đối với transistor silicon. V<sub>BE</sub> giảm làm tăng dòng điện collector trong mạch khuếch đại emitter chung (common-emitter), làm dịch điểm phân cực thêm nữa. Cách chữa cho V<sub>BE</sub> bị dịch là một cặp transistor cấu hình thành bộ khuếch đại vi sai. Nếu cả hai transistor trong Hình 4.120 (b) ở cùng nhiệt độ, V<sub>BE</sub> sẽ thay đổi theo nhau khi nhiệt độ thay đổi và triệt tiêu lẫn nhau.

Nhiệt độ tiếp giáp tối đa khuyến nghị cho linh kiện silicon thường là 125<sup>o</sup> C. Tuy vậy, nên giảm định mức mức này để có độ tin cậy cao hơn. Tác dụng transistor chấm dứt khi vượt quá 150<sup>o</sup> C. Transistor silicon carbide và kim cương sẽ hoạt động ở nhiệt độ cao hơn đáng kể.

### 4.16.3 Thoát nhiệt

Vấn đề của việc nhiệt độ tăng làm dòng điện collector tăng là dòng điện tăng làm tăng power do transistor tiêu tán, điều này lại làm tăng nhiệt độ của nó. Chu trình tự củng cố (self-reinforcing) này được gọi là *thoát nhiệt* (thermal run away), có thể phá huỷ transistor. Một lần nữa, giải pháp là một sơ đồ phân cực có một dạng hồi tiếp âm nào đó để ổn định điểm phân cực.

![](images/p283_1.png)

Hình 4.120: (a) mạch khuếch đại CE một đầu (single ended) so với (b) mạch khuếch đại vi sai có triệt tiêu V<sub>BE</sub>.

### 4.16.4 Điện dung tiếp giáp

Điện dung tồn tại giữa các cực của transistor. Điện dung collector-base C<sub>CB</sub> và điện dung emitter-base C<sub>EB</sub> làm giảm độ lợi của mạch emitter chung ở tần số cao hơn.

Trong mạch khuếch đại emitter chung, hồi tiếp điện dung từ collector về base thực chất nhân C<sub>CB</sub> với β. Lượng hồi tiếp âm làm giảm độ lợi (gain-reducing) liên quan tới cả độ lợi dòng điện lẫn lượng điện dung collector-base. Điều này được gọi là *hiệu ứng Miller* (Miller effect), (trang 277).

### 4.16.5 Nhiễu

Độ nhạy tối đa của các bộ khuếch đại tín hiệu nhỏ bị giới hạn bởi nhiễu do biến động ngẫu nhiên của dòng điện. Hai nguồn nhiễu chính trong transistor là *nhiễu bắn* (shot noise) do dòng hạt tải chạy trong base và *nhiễu nhiệt* (thermal noise). Nguồn gốc của nhiễu nhiệt là điện trở của linh kiện, và nó tăng theo nhiệt độ:

![](images/p283_2.png)

Nhiễu trong bộ khuếch đại transistor được định nghĩa theo *nhiễu dư* (excess noise) do bộ khuếch đại tạo ra, không phải nhiễu được khuếch đại từ đầu vào tới đầu ra, mà là nhiễu sinh ra bên trong bộ khuếch đại. Nó được xác định bằng cách đo *tỷ số tín hiệu trên nhiễu* (signal to noise ratio, S/N) ở đầu vào và đầu ra bộ khuếch đại. Điện áp AC đầu ra của bộ khuếch đại khi có tín hiệu vào nhỏ tương ứng với S+N, tín hiệu cộng nhiễu. Điện áp AC khi không có tín hiệu vào tương ứng với nhiễu N. *Hệ số nhiễu* (noise figure) F được định nghĩa theo S/N của đầu vào và đầu ra bộ khuếch đại:

![](images/p284_1.png)

Hệ số nhiễu F của các transistor RF (tần số vô tuyến) thường được ghi trên datasheet transistor theo decibel, F<sub>dB</sub> . Một hệ số nhiễu VHF (very high frequency, tần số rất cao, 30 MHz tới 300 Mhz) tốt là < 1 dB. Hệ số nhiễu trên dải VHF tăng đáng kể, 20 dB mỗi decade như trong Hình 4.121.

![](images/p284_2.png)

Hình 4.121: Hệ số nhiễu của transistor tín hiệu nhỏ theo Tần số. Theo Thiele, Hình 11.147 [1]

Hình 4.121 cũng cho thấy nhiễu ở tần số thấp tăng 10 dB mỗi decade khi tần số giảm. Nhiễu này được gọi là *nhiễu 1/f* (1/f noise).

Hệ số nhiễu thay đổi theo loại transistor (mã linh kiện). Các transistor RF tín hiệu nhỏ dùng ở đầu vào anten của máy thu vô tuyến được thiết kế riêng để có hệ số nhiễu thấp. Hệ số nhiễu thay đổi theo dòng điện phân cực và phối hợp trở kháng. Hệ số nhiễu tốt nhất của một transistor đạt được ở dòng điện phân cực thấp hơn, và có thể với một sự lệch trở kháng.

### 4.16.6 Lệch nhiệt (vấn đề khi mắc song song transistor)

Nếu hai transistor power giống hệt nhau được mắc song song để có dòng điện cao hơn, người ta sẽ kỳ vọng chúng chia đều dòng điện. Do khác biệt về đặc tính, các transistor không chia đều dòng điện.

Không thực tế khi chọn các transistor giống hệt nhau. β của transistor tín hiệu nhỏ thường trong khoảng 100-300, transistor power: 20-50. Ngay cả nếu ghép cặp được từng chiếc, một chiếc vẫn có thể chạy nóng hơn chiếc kia do điều kiện môi trường. Transistor nóng hơn kéo nhiều dòng điện hơn, dẫn tới thoát nhiệt. Giải pháp khi mắc song song transistor lưỡng cực là chèn các resistor emitter gọi là *resistor cân bằng* (ballast resistors) có giá trị dưới một ohm. Nếu transistor nóng hơn kéo nhiều dòng điện hơn, sụt áp trên resistor cân bằng tăng— hồi tiếp âm.

![](images/p285_1.png)

Hình 4.122: Các transistor mắc song song để tăng power cần resistor cân bằng ở emitter

Điều này làm giảm dòng điện. Gắn tất cả các transistor lên cùng một tản nhiệt cũng giúp cân bằng dòng điện.

### 4.16.7 Các hiệu ứng tần số cao

Hiệu năng của bộ khuếch đại transistor tương đối ổn định, cho tới một điểm nào đó, như được thể hiện bằng độ lợi dòng điện tín hiệu nhỏ của mạch emitter chung (common-emitter) khi tần số tăng trong Hình 4.123. Vượt quá điểm đó, hiệu năng của transistor suy giảm khi tần số tăng.

**Tần số cắt beta** (Beta cutoff frequency), f<sub>T</sub> là tần số tại đó độ lợi dòng điện tín hiệu nhỏ của emitter chung (common-emitter) (h<sub>f e</sub>) giảm xuống bằng đơn vị. (Hình 4.123) Một bộ khuếch đại thực tế phải có độ lợi >1. Vì vậy, không thể dùng transistor trong một bộ khuếch đại thực tế ở f<sub>T</sub> . Giới hạn dùng được hơn cho transistor là 0.1·f<sub>T</sub> .

![](images/p285_2.png)

Hình 4.123: Độ lợi dòng điện tín hiệu nhỏ của emitter chung (Common-emitter) (h<sub>f e</sub>) theo tần số.

Một số transistor lưỡng cực silicon RF dùng được làm bộ khuếch đại tới vài GHz. Các linh kiện silicon-germanium (Silicon-germanium) mở rộng giới hạn trên tới 10 GHz.

**Tần số cắt alpha** (Alpha cutoff frequency), f<sub>alpha</sub> là tần số tại đó α giảm xuống 0.707 của α tần số thấp,<sub>0</sub> α=0.707α<sub>0</sub>. Tần số cắt alpha và tần số cắt beta gần bằng nhau: f<sub>alpha</sub>∼=f<sub>T</sub> Tần số cắt beta f<sub>T</sub> là thước đo được ưa dùng cho hiệu năng tần số cao.

**f**<sub>max</sub> là tần số dao động cao nhất có thể trong các điều kiện phân cực và phối hợp trở kháng thuận lợi nhất. Đó là tần số tại đó độ lợi power bằng đơn vị. Toàn bộ đầu ra được hồi tiếp về đầu vào để duy trì dao động. f<sub>max</sub> là giới hạn trên của tần số hoạt động của transistor như một linh kiện tích cực. Tuy vậy, một bộ khuếch đại thực tế sẽ không dùng được ở f<sub>max</sub>.

**Hiệu ứng Miller:** Giới hạn tần số cao của transistor liên quan tới các điện dung tiếp giáp. Ví dụ, PN2222A có điện dung vào C<sub>obo</sub>=9pF và điện dung ra C<sub>ibo</sub>=25pF, lần lượt từ C-B và E-B. [5] Dù điện dung C-E *(ghi chú: đúng là E-B)* 25 pF có vẻ lớn, nó ít quan trọng hơn điện dung C-B (9pF). Vì *hiệu ứng Miller*, điện dung C-B có tác dụng lên base tương đương beta lần điện dung đó trong mạch khuếch đại emitter chung (common-emitter). Tại sao lại như vậy? Mạch khuếch đại emitter chung (common-emitter) đảo tín hiệu từ base sang collector. Tín hiệu collector đã đảo hồi tiếp về base chống lại đầu vào ở base. Tín hiệu collector lớn hơn đầu vào beta lần. Với PN2222A, β=50–300. Vì vậy, điện dung C-E *(ghi chú: đúng là C-B)* 9pF trông như từ 9·50=450pF tới 9·300=2700pF.

Giải pháp cho vấn đề điện dung tiếp giáp là chọn một transistor tần số cao cho các ứng dụng băng thông rộng— transistor RF (tần số vô tuyến) hoặc vi ba. Băng thông có thể được mở rộng thêm bằng cách dùng cấu hình base chung (common-base) thay vì emitter chung (common-emitter). Base nối đất che chắn đầu vào emitter khỏi hồi tiếp điện dung từ collector. Cách bố trí cascode hai transistor (two-transistor) sẽ cho cùng băng thông như base chung (common-base), với trở kháng vào cao hơn của emitter chung (common-emitter).

- **ÔN TẬP:**
- Bộ khuếch đại transistor gây méo vì β thay đổi theo dòng điện collector.
- I<sub>c</sub> , V<sub>BE</sub>, β và điện dung tiếp giáp thay đổi theo nhiệt độ.
- Nhiệt độ tăng có thể làm I<sub>C</sub> tăng, làm nhiệt độ tăng, một vòng luẩn quẩn gọi là *thoát nhiệt* (thermal runaway).
- Điện dung tiếp giáp giới hạn độ lợi tần số cao của transistor. *Hiệu ứng Miller* làm C<sub>cb</sub> trông lớn hơn β lần tại base của mạch khuếch đại CE.
- Nhiễu transistor giới hạn khả năng khuếch đại tín hiệu nhỏ. *Hệ số nhiễu* (noise figure) là một thước đo liên quan tới nhiễu transistor.
- Khi mắc song song các transistor power để tăng dòng điện, hãy chèn *resistor cân bằng* (ballast resistors) nối tiếp với các emitter để cân bằng dòng điện.
- F<sub>T</sub> là giới hạn tần số trên tuyệt đối của mạch khuếch đại CE, tại đó độ lợi dòng điện tín hiệu nhỏ giảm xuống bằng đơn vị, h<sub>f e</sub>=1.
- F<sub>max</sub> là giới hạn tần số trên của một bộ dao động trong các điều kiện lý tưởng nhất.

## Tài liệu tham khảo

[1] A. G. Thiele in Loyd P. Hunter, “Handbook of Semiconductor Electronics,” Low Frequency Amplifiers, ISBN -07-031305-9, 1970

[2] “GE Transistor Manual”, General Electric, 1964.

[3] R. Victor Jones, “Basic BJT Amplifier Configurations”, November 7, 2001. at `http://people.seas.harvard.edu/˜jones/es154/lectures/lecture_3/bjt_amps/bjt_amps.html`

[4] Tony Kuphaldt,“Lessons in Electric Circuits”, Vol. 1, DC, DC Network Analysis, Thevenin’s Theorem, at `http://www.openbookproject.net/electricCircuits/DC/DC_10.html#xtocid102679`

[5] “PN2222 Datasheet”,Fairchild Semiconductor Corporation, 2007 at `http://www.fairchildsemi.com/ds/PN/PN2222A.pdf`
