# Thí nghiệm 15: Phát ra một xung

Tôi sẽ bắt đầu với con chip thành công nhất từng được chế tạo: *555 timer*. Bạn có thể tìm thấy rất nhiều hướng dẫn về nó trên mạng, nhưng tôi có ba lý do để đưa nó vào đây:

**Nó là nền tảng . Bạn đơn giản là phải biết về con**

chip này. Cho đến tương đối gần đây, một số nguồn ước tính có hơn 1 tỷ chiếc được sản xuất mỗi năm. Tôi sẽ dùng nó theo cách này hay cách khác trong hầu hết các mạch còn lại của cuốn sách này.

**Nó hữu ích . 555 có lẽ là con chip đa năng nhất**

đang tồn tại. Output tương đối mạnh của nó (cấp tới 200mA) có thể điều khiển các tải đáng kể như relay và motor nhỏ, và bản thân con chip không dễ bị hỏng.

**Nó bị hiểu sai. Tôi đã đọc theo đúng nghĩa đen hàng chục bản hướng dẫn,**

bắt đầu với một datasheet đời đầu của Signetics và lần lượt qua nhiều tài liệu cho người chơi nghiệp dư, và thấy rằng hoạt động bên trong của con chip hiếm khi được giải thích chi tiết. Tôi muốn bạn có một hình dung rõ ràng về điều xảy ra bên trong 555 timer, vì điều này sẽ giúp bạn dùng con chip một cách sáng tạo.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9VDC (pin hoặc AC adapter).

- Resistor: 470 ohm (1), 10K (3).

- Capacitor: 0.01µF (1), 10µF (1).

- Trimmer: 500K (1).

- Chip 555 timer (1).

- Slide switch SPDT (1).

- Tactile switch (2).

![](images/fig289.png)

*Hình 15-9. Chip 555 timer có ở dạng package DIP 8-pin through-hole.*

## Nhận diện con chip của bạn

Bạn sẽ dùng package through-hole phổ biến nhất cho 555 timer: DIP 8-pin, như trong Hình 15- 9. Nó gần vuông, mỗi cạnh nhỏ hơn nửa inch (half-an-inch) một chút.

Một part number sẽ được in trên 555 của bạn, như NE555P hoặc KA555. Tiền tố two-letter cho biết nhà sản xuất (Texas Instruments hoặc On Semiconductor, trong các ví dụ này), còn một chữ cái ở cuối cho bạn biết thêm về phiên bản cụ thể này của sản phẩm, như dải nhiệt độ của nó.

Hình 15-10 ở trang sau cho thấy thông tin về chức năng các chân của chip 555, giả định nhìn timer từ trên xuống. Những nhãn như thế này thường được gọi là *pinout* của chip.

Trong tất cả các chip tôi sẽ dùng, các chân được đánh số bắt đầu từ 1 ở góc top-left (khi nhìn từ trên xuống), và việc đánh số tiếp tục theo chiều ngược kim đồng hồ (counter-clockwise). Nhưng làm sao bạn biết cầm chip theo chiều nào? Một khấc trên lớp nhựa cho biết đầu trên, và bạn phải hướng nó về phía đầu trên của breadboard. Bạn cũng có thể thấy một vết lõm tròn cạnh Chân 1, nhưng một số nhà sản xuất bỏ qua đặc điểm này.

- Khấc trên package của mọi chip through-hole phải hướng về phía đầu trên của breadboard.

Thường thì (nhưng không phải luôn luôn) khoảng cách ngang giữa hai hàng chân dọc trong chip DIP là 0.3”, nghĩa là nó nằm gọn vắt ngang rãnh chạy dọc giữa breadboard, và các dây dẫn bên trong breadboard cho phép truy cập từng chân của chip. Đúng vậy, *đó* là lý do breadboard được thiết kế như thế.

![](images/fig290.png)

*Hình 15-10. Pinout của 555 timer.*

## Thử Monostable

Hình 15-11 cho thấy mạch đầu tiên tôi muốn bạn lắp, để thử các tính năng của chip khi nó chạy ở chế độ *monostable* (đơn ổn). Ở chế độ đó, khi timer được kích (trigger) bởi một thay đổi điện áp trên một chân của nó, nó tạo ra một xung duy nhất từ một chân khác.

Timer cũng có thể được đấu dây để hoạt động ở chế độ *astable*, phát ra một chuỗi xung giống astable multivibrator mà bạn đã lắp trong Thí nghiệm 11, nhưng tôi sẽ không khám phá điều này cho đến Thí nghiệm 16.

- Trong thí nghiệm này tôi bắt đầu dùng các bus đôi của breadboard, vì chúng làm việc đi dây đơn giản hơn nhiều. Với suy nghĩ đó, Hình 15-11 có hai jumper dài ở đầu board để phân phối nguồn dương và âm dọc cả hai bên. Xin hãy cẩn thận khi cấp nguồn cho bất kỳ chip nào bạn dùng, vì bạn có thể gây hư hỏng vĩnh viễn nếu không tuân thủ đúng cực tính.

Khi đi dây mạch này, hãy cẩn thận đặt jumper xanh lá nhỏ chỉ dài 0.1”, gần mép phải của chip. Đếm lỗ cẩn thận khi cắm linh kiện. Nối nguồn, và nếu không có gì xảy ra, timer đang chờ bạn kích nó.

Vặn trimmer 500K về giữa dải. Giờ ấn rồi nhả nút trên, và LED sẽ sáng. Nó sáng trong một khoảng thời gian cố định, sau đó tự tắt.

![](images/fig291.png)

*Hình 15-11. Thử 555 timer ở chế độ monostable.*

Nhìn lại Hình 15-10, và bạn sẽ thấy Chân 2 của timer được gọi là Trigger Pin (chân kích). Trong Hình 15-11 bạn có thể thấy nó được nối với bus dương ở phía trái board, qua một resistor 10K. Có lẽ bạn còn nhớ, tôi đã nhắc đến khái niệm pullup resistor ở Phần Hai. Đây, một ví dụ. Nhiệm vụ của nó là giữ Trigger Pin của timer ở điện áp nguồn dương—cho đến khi nút trên được ấn, tạo một kết nối trực tiếp với negative ground, lấn át resistor 10K. Sự sụt điện áp kích timer, khiến nó gửi một xung dương ra từ Chân 3, qua jumper vàng, làm sáng LED.

- Điện áp dương trên Trigger Pin ngăn timer bị kích.

- Nối đất Trigger Pin sẽ kích timer.

- LED sẽ tiếp tục sáng trong một khoảng thời gian cố định sau khi bạn ấn rồi nhả nút.

Trong Hình 15-12 bạn sẽ thấy cùng mạch này dưới dạng schematic, với các linh kiện được đặt nhãn để tôi tiện nhắc đến. Bạn có thể đặt độ dài xung trong mạch này bằng cách chỉnh trimmer, P1. Bạn cũng có thể thử thay C1 bằng một capacitor khác, vì—như có lẽ bạn đã để ý—C1 tích điện qua P1 + R1, mà bạn có thể nhận ra là một mạng RC.

![](images/fig292.png)

*Hình 15-12. Phiên bản schematic của Hình 15-11.*

Đây là một việc khác để thử. Đặt P1 cho xung dài, chạm Nút A, rồi giữ Nút B. Việc này huỷ output. Nếu bạn tiếp tục giữ Nút B trong khi ấn Nút A lần nữa, không có gì xảy ra.

Chân 4 là Reset Pin. Chừng nào Chân 4 còn được giữ gần điện áp nguồn bởi pullup resistor 10K, timer sẽ phản hồi khi bị kích. Khi bạn nối đất Chân 4, bạn buộc timer ngắt bất cứ việc gì nó đang làm, và sẽ không có gì xảy ra nữa cho đến khi bạn giải phóng chân 4 khỏi kết nối với negative ground. Chân 4 nên được giữ ở trạng thái high để cho phép timer hoạt động.

- Khi timer chạy ở chế độ monostable, Chân 4 phải luôn được giữ ở trạng thái *high* (gần điện áp của nguồn). Nếu nó không được nối với gì, nó ở trạng thái *thả nổi* (floating), và kết quả có thể không đoán trước được.

Hình 15-13 cho thấy hành vi của timer dưới dạng đồ thị. 555 chuyển đổi thế giới không hoàn hảo xung quanh nó thành một output chính xác và đáng tin cậy, và nó bật tắt nhanh đến mức phản hồi có vẻ tức thì.

![](images/fig293.png)

*Hình 15-13. Tác động của Trigger Pin và Reset Pin lên output.*

Trong phần tóm tắt tính năng, tôi đã dùng các cụm “gần nguồn” và “gần negative ground”—nhưng gần là gần đến mức nào?

- 555 timer coi rằng trên Trigger Pin, mọi điện áp trên hai phần ba (two-thirds) nguồn là input “high” còn mọi điện áp dưới một phần ba (one-third) nguồn là input “low”.

- Trên Reset Pin, bạn có thể phải đặt điện áp dưới một phần ba (one-third) nguồn để có kết quả. Timer từ các nhà sản xuất khác nhau không nhất quán về điều này.

Một phép thử cuối. Thả nút B, giữ nút A, và tiếp tục giữ nó quá thời điểm kết thúc chu kỳ “on” của timer. Việc này kéo dài xung từ timer. Nó giữ mức high cho đến khi bạn thả nút A. Datasheet gọi điều này là timer tự *retriggering* (kích lại).

- Giữ điện áp thấp trên trigger pin của timer sẽ kéo dài xung output vô thời hạn.

Giờ, nó hoạt động thế nào? Bạn có thể dùng meter để khảo sát hành vi của timer. Trong Hình 15-12, đặt P1 để tạo xung dài, và đo điện áp ở phía dương của C1, capacitor 10µF, so với negative ground. Bạn sẽ thấy điện áp leo lên—cho đến khi đạt khoảng sáu volt, lúc đó điện tích đột ngột sụt xuống. Nó đi đâu? À, Chân 7 trên 555 được gọi là Discharge Pin (chân xả), xả capacitor vào chip. Tôi sẽ giải thích thêm về hoạt động bên trong của chip ngay sau đây.

Bạn cũng có thể dùng meter để đo output từ timer ở Chân 3, khi chip đã bị kích. Điện áp tăng gần đến 8 volt—nhưng không cao hơn. Timer chứa đầy transistor, và chúng lấy đi một phần điện áp giống như các transistor NPN mà bạn đã làm việc trước đây.

Cuối cùng, có thể bạn thắc mắc về mục đích của C2, capacitor 0.01µF nối với Chân 5. Đây là Control Pin, nghĩa là nếu bạn đặt một điện áp trung gian vào nó, bạn có thể điều chỉnh độ dài xung output từ timer. Vì chúng ta chưa dùng chức năng này, nên đặt một capacitor 0.01µF trên Chân 5 để bảo vệ nó khỏi dao động điện áp có thể gây nhiễu hoạt động bình thường là một thói quen tốt. Bạn sẽ thường thấy các mạch thiếu C2, nhưng tôi luôn đặt nó vào, để phòng hờ.

## Coi chừng xáo trộn chân (Pin-Shuffling)!

Trong mọi schematic của cuốn sách này, chip được vẽ như bạn sẽ thấy chúng trên breadboard, với khấc hướng lên trên và các chân theo thứ tự số.

Schematic trên các trang web hay trong sách làm khác. Các chân có thể bị xáo trộn và sắp lại thứ tự để đặt nguồn ở đầu mạch, với dòng điện quy ước nhìn chung chảy xuống dưới. Để cho bạn một ví dụ, mạch trong Hình 15-14 giống hệt về chức năng với mạch trong Hình 15-12. Về một số mặt, nó có thể cho bạn hiểu nhanh hơn mạch làm gì, nhưng nếu bạn bắt gặp schematic này và muốn lắp mạch trên breadboard, có thể bạn phải vẽ một bản phác trung gian để tính cách sắp xếp linh kiện. Vì *Make: Electronics* là một cuốn sách thực hành (hands-on), các schematic của tôi theo hướng bám theo breadboard (breadboard-oriented).

![](images/fig294.png)

*Hình 15-14. Mạch này giống hệt về chức năng với mạch thử trong Hình 15-12. Lưu ý rằng Vcc chỉ điện áp nguồn, còn các tam giác chĩa xuống chỉ negative ground.*

## Độ dài xung

Khi bạn tự làm mạng RC trong Thí nghiệm 9, bạn đã phải làm vài phép tính khó chịu để tính xem capacitor mất bao lâu để đạt một điện áp nào đó. Với 555 timer, mọi thứ dễ hơn nhiều: Bạn có thể tra độ dài xung output của nó trong một bảng như bảng trong Hình 15-15.

Trong mạch bạn đã lắp, tổng giá trị của trimmer và resistor mắc nối tiếp với nó điều khiển thời gian nạp của capacitor, nên tổng điện trở này được ghi ở đầu bảng. Giá trị của C1 được ghi dọc bên trái, và các con số trong bảng cho bạn biết độ dài xấp xỉ của xung tính bằng giây.

555 timer là một tác phẩm thiết kế chip tuyệt vời. Bạn có thể thay đổi timing resistor, timing capacitor và nguồn trong một dải cực rộng, và chip vẫn cho kết quả chính xác, nhất quán. Chỉ cần tuân theo vài hướng dẫn:

![](images/fig295.png)

*Hình 15-15. Độ dài xung, tính bằng giây, của 555 timer ở chế độ monostable, theo giá trị của timing resistor và timing capacitor. Thời gian được làm tròn đến hai chữ số.*

- Đừng dùng resistor giá trị thấp giữa nguồn dương và Discharge Pin. Chúng sẽ gây tiêu thụ điện quá mức. Mức tối thiểu tuyệt đối là 1K, nhưng tôi đề nghị 10K.

- Nếu bạn dùng timing capacitor lớn hơn 1,000µF, rò rỉ bên trong của nó trở nên tương đương với tốc độ nạp, gây kết quả không chính xác.

- 555 timer cần nguồn từ 5VDC đến 16VDC. Nó không đáng tin cậy ngoài các giới hạn này.

Nếu bạn muốn một độ dài không có trong bảng thì sao? Có một công thức đơn giản, trong đó T là thời gian xung tính bằng *giây*, R là timing resistance tính bằng *kilohm* và C là timing capacitance tính bằng *microfarad*:

```
T = R * C * 0.0011
```

Giả sử bạn biết thời gian mình muốn. Bạn có một capacitor, và bạn muốn biết nên dùng resistor lớn đến đâu. Sắp xếp lại công thức như sau:

```
R = T / ( C * 0.0011 )
```

Nếu bạn có capacitor 47µF, C = 47. Nếu bạn muốn xung 3-second (3 giây), T = 3. Vậy, bạn đưa các số đó vào công thức:

```
R = 3 / ( 47 * 0.0011 )
```

Trước tiên nhân 47 * 0.0011 và bạn được 0.0517. Lấy 3 chia cho số đó, và bạn được xấp xỉ 58—vậy, bạn cần resistor 58K. Đó không phải giá trị chuẩn, nhưng resistor 56K thì phổ biến. Hoặc, bạn có thể làm theo cách dễ: Dùng một trimmer 100K, đặt nó ở khoảng giữa (half-way), và chỉnh thử cho đến khi bạn có đúng một xung 3-second.

Chỉ cần cẩn thận đừng bao giờ giảm tổng timing resistance về không. Đó là lý do tôi đặt một resistor 10K nối tiếp với trimmer P1 trong hình 15-11 và 15-12. Ngay cả khi trimmer được vặn xuống đáy thang, resistor 10K vẫn còn đó. Nếu không có nó, capacitor sẽ được nối trực tiếp với phía dương của nguồn, nên nó sẽ nạp tức thì rồi không bao giờ xả. Tệ hơn nữa, Discharge Pin sẽ được nối trực tiếp với nguồn, điều này sẽ làm hỏng chip.

- Trong mạch 555 timer, luôn đặt một điện trở nào đó giữa Chân 7 và nguồn dương. Tôi đề nghị tối thiểu 10K.

## Bên trong 555 ở chế độ Monostable

Tôi nghĩ nếu bạn hình dung được hoạt động bên trong của 555 timer, việc dùng nó có thể trở nên dễ hơn. Thân nhựa của chip chứa quá nhiều transistor để tôi có thể vẽ hết, nhưng tôi có thể tóm tắt cách chúng hoạt động, như trong Hình 15-16 ở trang sau.

Trái tim của timer là một *flip-flop*, một mạch transistor hoạt động như một switch double-throw. Thực ra, tôi đã minh họa nó theo cách đó trong sơ đồ, để dễ hình dung hơn. Con flip-flop được điều khiển bởi hai *comparator* (bộ so sánh), ký hiệu A và B. Mỗi comparator so sánh hai điện áp, và thay đổi output tuỳ theo điện áp nào cao hơn.

![](images/fig296.png)

*Hình 15-16. Bên trong 555 timer.*

Comparator A so sánh điện áp trên Chân 2 (Trigger Pin) với một điện áp cố định bằng một phần ba (one-third) nguồn. Khi Chân 2 xuống *dưới* mức đó để kích chip, Comparator A kéo flip-flop về phía nó, chuyển dòng điện dương tới Chân 3 (Output Pin).

Comparator B so sánh điện áp trên Chân 6 (Threshold Pin) với một điện áp cố định bằng hai phần ba (two-thirds) nguồn. Khi Chân 6 tăng *lên trên* mức đó, Comparator B kéo flip-flop về phía nó, việc này nối đất Chân 3 và cũng nối đất Chân 7 (Discharge Pin). Vì Chân 7 được nối với timing capacitor, capacitor tự xả vào chip. Đây là điều xảy ra ở cuối một xung từ timer.

Ban đầu, giả sử timer vừa được kích bởi điện áp thấp trên Chân 2. Comparator A cảm nhận điều này, và kéo flip-flop sang trái, bắt đầu một xung dương và gỡ nối đất (un-grounds) timing capacitor bên ngoài. Capacitor bắt đầu nạp, cho đến khi vượt quá hai phần ba (two-thirds) điện áp nguồn. Comparator B cảm nhận điều này và kéo flip-flop sang phải. Việc này kết thúc xung và nối đất capacitor.

Tuy nhiên, vào bất kỳ lúc nào trong một xung, điện áp thấp trên Chân 4 có thể lấn át trạng thái của timer và buộc Comparator B kéo switch sang phải và xả capacitor, đồng thời tắt output từ chip.

Và, một điện áp thay đổi trên Chân 5 làm thay đổi điện áp tham chiếu cho Comparator B, để tăng hoặc giảm điện áp ngắt cho capacitor. Điều này rất ít đáng quan tâm khi timer ở chế độ monostable, nhưng nó sẽ mở ra nhiều khả năng khi timer được đấu dây lại để trở thành astable.

## Chặn xung khởi động

Khi timer được cấu hình ở chế độ monostable, việc cấp nguồn có thể khiến nó tự phát ra một xung duy nhất, dù chưa bị kích. Đôi khi điều này có thể khá phiền, nhưng có một giải pháp đơn giản: Thêm một capacitor 1µF giữa Reset Pin và negative ground. Capacitor hút dòng điện từ chân khi nguồn vừa được bật, và giữ chân ở mức low trong một phần nhỏ của giây—vừa đủ lâu để ngăn timer phát ra xung khi thức dậy (waking-up). Sau khi capacitor 1µF đã nạp, nó không làm gì thêm, và một pullup resistor 10K có thể giữ reset pin ở mức dương thường trực (normally-positive), nên capacitor sẽ không cản trở hoạt động của timer. Hình 15-17 cho thấy chỗ bạn có thể thêm capacitor 1µF ở góc bottom-left của mạch thử monostable.

Tôi sẽ dùng khái niệm chặn xung (pulse-suppression) trong các thí nghiệm sau.

## Tại sao 555 hữu ích

Bạn có thể làm gì với một xung có độ dài cố định nhưng lập trình được từ 555 timer? Hãy nghĩ theo hướng timer điều khiển các linh kiện khác, như một đèn ngoài trời, mà bạn chỉ muốn nó sáng trong thời gian ngắn sau khi bị kích bởi cảm biến chuyển động. Timer cũng có thể điều khiển máy nướng bánh mì, hoặc đèn nhấp nháy cây thông Noel (Christmas-tree). Chiếc máy tính Apple ][ nguyên bản đời cũ dùng một con 555 để nhấp nháy con trỏ. Trong vài dự án tới, bạn sẽ thấy tôi áp dụng timer theo nhiều cách bất ngờ.

![](images/fig297.png)

*Hình 15-17. Một capacitor 1µF để ngăn xung khởi động từ timer đã được thêm ở góc bottom-left.*

Microcontroller nay được dùng trong nhiều ứng dụng mà trước đây dùng 555 timer—như độ trễ điều chỉnh được cho cần gạt nước gián đoạn trên ô tô, hay trong lò vi sóng. Nhưng microcontroller phải được lập trình, và khi bạn đang phát triển một mạch, 555 timer có thể nhanh hơn và đơn giản hơn. Nó cũng cấp công suất gấp mười lần microcontroller.

Khi đến mạch báo động đột nhập trong Thí nghiệm 17, bạn sẽ muốn có độ trễ 30-second trước khi báo động tự kích hoạt, để bạn có thời gian ra ngoài và đóng cửa. Rồi bạn sẽ muốn một độ trễ 30-second khác khi bạn quay vào, để cho bạn thời gian tắt báo động. Tôi sẽ dùng chip 555 cho mỗi sự kiện này.

Thí nghiệm bạn vừa thực hiện có vẻ tầm thường, nhưng nó mở ra rất nhiều khả năng.

## Chế độ Bistable

Có một cách khác để dùng timer, gọi là *chế độ bistable* (lưỡng ổn), được cho trong Hình 15-18. Mạch này giống Hình 15-11, nhưng bỏ hết các linh kiện định thời, và Chân 6 được nối với negative ground. Tại sao bạn lại muốn làm vậy?

![](images/fig298.png)

*Hình 15-18. Timer giờ được đấu dây ở chế độ bistable.*

Chạm nhanh Nút A, và LED sáng. Trong bao lâu? Chừng nào mạch còn được cấp nguồn. Output từ timer tiếp tục vô thời hạn.

Giờ chạm Nút B, và LED tắt. Trong bao lâu? Cho đến khi bạn ấn Nút A lần nữa.

Bình thường, khi bạn kích timer, xung output của nó kết thúc khi một timing capacitor nối với chân 6 tích được hai phần ba (two-thirds) điện áp nguồn. Nhưng capacitor đã bị loại bỏ, và chân 6 được nối đất, nên nó không bao giờ đạt được hai phần ba (two-thirds) điện áp nguồn. Do đó, khi bạn kích timer, xung output sẽ không bao giờ kết thúc.

Bạn có thể dừng output bằng cách ấn Nút B để đặt điện áp thấp vào reset pin, nhưng một khi output đã dừng, không có lý do gì để nó bắt đầu lại. Chân 2 có pullup resistor, nên nó sẽ không bị kích cho đến khi bạn ấn Nút A lần nữa.

Cấu hình này được gọi là bistable vì nó giữ nguyên ở một trong hai trạng thái, khi output ở mức high và khi nó ở mức low. Điều này tương tự hành vi của một flip-flop, và cũng có thể được gọi là *latch* (chốt).

Tại sao bạn cần một 555 timer hoạt động như vậy? Vì có thể bạn muốn một ứng dụng được bật bằng cách chạm một nút và dừng bằng cách chạm một nút khác. Đèn bàn của tôi hoạt động như vậy, và máy cưa vòng trong xưởng của tôi cũng thế. Khi bạn đến mạch thử phản xạ trong Thí nghiệm 18, bạn sẽ thấy nó được khởi động và reset bằng một timer đấu dây ở chế độ bistable.

Để các chân 5 và 7 không nối trong mạch này cũng không sao, vì tôi đang đẩy timer vào các trạng thái cực đoan, nơi mọi tín hiệu ngẫu nhiên từ các chân đó sẽ bị bỏ qua. Đây là một tình huống mà chân thả nổi là chấp nhận được.

## Chế độ Reverse

Tôi sẽ nhắc thêm chỉ một cách đấu dây 555 timer nữa. Ở *chế độ reverse* (đảo), output từ timer bị đảo ngược, nghĩa là nó xuống low bất cứ khi nào input ở mức high, hoặc lên high bất cứ khi nào input xuống low. Điều này tương tự mạch bistable, chỉ khác là nó không tự chốt ở trạng thái này hay trạng thái kia.

![](images/fig299.png)

*Hình 15-19. Một 555 timer đấu dây ở chế độ reverse.*

Bạn có thể mua một chip trong họ 74xx gọi là *inverter* (bộ đảo) làm việc này, nhưng đó là chip logic với output hạn chế. Output 200mA của 555 timer tiện lợi khi bạn cần nhiều dòng điện hơn, có lẽ để chạy một relay hoặc một motor rất nhỏ.

(Cũng có một sản phẩm power-supply gọi là inverter, chuyển đổi DC sang AC, nhưng nó rất khác với chip logic gọi là inverter.)

Tại sao bạn lại muốn đảo một input? Đôi khi nó hữu ích. Bạn thấy mình đang thiết kế một mạch mà input âm phải tạo output dương, và input dương phải tạo output âm. Hình 15-19 cho thấy cách làm timer làm điều này.

Hãy để ý rằng chân 2 và 6 được nối với nhau, để input vào Chân 2 cũng được đặt vào Chân 6. Hãy nhớ rằng Chân 2 bị kích bởi điện áp thấp, và bỏ qua trạng thái high, còn Chân 6 bỏ qua trạng thái low nhưng bị kích bởi trạng thái high (vì nó được thiết kế để phản hồi một capacitor đã nạp). Do đó, khi input ở mức high, Chân 6 phản ứng bằng cách tắt output. Khi input ở mức low, Chân 2 phản ứng bằng cách bắt đầu một xung output sẽ kéo dài vô thời hạn. Tôi vẽ một switch double-throw cấp input để nhắc bạn rằng Chân 2 phải được đặt điện áp âm hoặc dương; không được để nó thả nổi.

Tôi thấy một cách rất tiện để triển khai điều này, dùng một chip gọi là 556. Chip này chứa hai 555 timer trong một package. Nếu bạn đang dùng timer thứ nhất theo cách bình thường, nhưng muốn đảo output của nó, bạn chỉ cần đưa nó qua timer thứ hai, được đấu dây như tôi đã mô tả. Tôi để bạn tự tra cứu chip 556 nếu bạn quan tâm.

Ngoài ra, một timer ở chế độ reverse có thể cung cấp dịch vụ hữu ích là chuyển một tín hiệu thay đổi liên tục thành output high rõ ràng hoặc low rõ ràng, với một khoảng *hysteresis* (trễ) ở giữa. Tôi sẽ giải thích điều này ở đây, vì tôi không định nhắc đến nó ở chỗ nào khác trong sách.

## Hysteresis

Giả sử bạn có một bộ điều nhiệt (thermostat) mà bạn đặt để bật hệ thống sưởi khi nhiệt độ giảm xuống 65 độ Fahrenheit. Bạn có muốn thermostat tắt sưởi lần nữa khi nhiệt độ leo lên 65.01 độ không? Có lẽ không; hệ thống có thể không chạy hiệu quả lắm nếu nó tự tắt gần như ngay sau khi tự bật. Thermostat thường sẽ chờ đến khi nhiệt độ là 67 hoặc 68 độ rồi mới tắt sưởi.

Giờ nhiệt độ là 68, và hệ thống sưởi đã tắt. Bạn có muốn nó bật lại khi nhiệt độ giảm xuống 67.99 không? Không, không, bạn muốn nó chờ cho đến khi giảm trở lại 65.

Bạn có thể coi thermostat như một “switch dính.” Nó dính ở trạng thái bật một lúc khi nhiệt độ tăng, rồi dính ở trạng thái tắt khi nhiệt độ giảm. Hành vi này được gọi là hysteresis, và nó rất hữu ích bất cứ khi nào bạn nhận một input thay đổi liên tục (analog) cần được chuyển thành output “bật hoặc tắt”.

Một 555 timer đấu dây ở chế độ reverse hoạt động như vậy. Nếu bạn thay switch bằng một điện áp thay đổi liên tục giảm xuống một phần ba (one-third) nguồn, output timer lên high. Rồi nếu điện áp bắt đầu tăng lại, output timer giữ mức high cho đến khi điện áp đạt hai phần ba (two-thirds) nguồn. Việc đó tắt output, và nó giữ tắt cho đến khi điện áp trên Chân 2 giảm trở lại một phần ba (one-third).

Một số chip được thiết kế riêng với hysteresis tích hợp sẵn. Thường chúng dùng một input gọi là *Schmitt trigger*. Tôi đang lạc đề (off-topic) ở đây, nên tôi để bạn tự tra cứu điều đó.

## Lịch sử của timer

Sự phát triển của 555 timer là một câu chuyện tuyệt vời. Hồi năm 1970, khi mới chỉ khoảng nửa tá (half-dozen) “mầm” doanh nghiệp bén rễ trên mảnh đất màu mỡ của Silicon Valley, một công ty tên Signetics đã mua một ý tưởng từ một kỹ sư tên Hans Camenzind (trong Hình 15-20). Đó không phải là một khái niệm đột phá lớn—chỉ 23 transistor và một loạt resistor sẽ phát ra một xung duy nhất hoặc một chuỗi xung. Mạch sẽ đa năng, ổn định và đơn giản, nhưng những ưu điểm này không phải là điểm bán hàng chính. Dùng công nghệ mạch tích hợp mới nổi, Signetics có thể tái tạo toàn bộ mạch trên một chip silicon. Thật là một ý tưởng!

Hans làm việc một mình như một chuyên gia tư vấn độc lập, ban đầu lắp toàn bộ mạch bằng transistor, resistor và diode off-the-shelf trên một breadboard rất lớn. Nó hoạt động, nên sau đó ông bắt đầu thay các giá trị hơi khác cho các linh kiện để xem mạch có chịu được sai khác trong quá trình sản xuất không. Ông đã làm ít nhất 10 phiên bản khác nhau của mạch.

Tiếp theo là phần thủ công. Hans ngồi bên bàn vẽ kỹ thuật và dùng một con dao X-Acto gắn đặc biệt để khắc mạch của mình lên một tấm nhựa lớn. Ông không thể dùng máy tính để bàn để thiết kế, vì năm 1970 chưa có máy tính để bàn.

Signetics sau đó thu nhỏ hình ảnh bằng phương pháp chụp ảnh với tỉ lệ khoảng 300:1. Họ khắc nó lên những tấm wafer nhỏ xíu, và gắn mỗi tấm vào một khối nhựa đen hình chữ nhật có in part number trên mặt. Trưởng bộ phận bán hàng gọi nó là 555 vì ông có linh cảm rằng con chip này có thể thành công lớn, và ông muốn part number dễ nhớ.

Nó được phát hành năm 1971 và hoá ra là con chip thành công nhất trong lịch sử, cả về số lượng bán ra (hàng chục tỷ chiếc và vẫn đang tăng) lẫn tuổi thọ thiết kế (không thay đổi đáng kể trong 50 năm).

Ngày nay, chip được thiết kế bởi các nhóm lớn và được kiểm thử bằng cách mô phỏng hành vi của chúng bằng phần mềm máy tính. Như vậy, chip bên trong máy tính giúp thiết kế chip mới. Thời hoàng kim của những nhà thiết kế đơn độc như Hans Camenzind đã qua từ lâu, nhưng thiên tài của ông sống trong mỗi con 555 timer ra đời từ nhà máy chế tạo.

Năm 2010, khi lần đầu viết *Make: Electronics*, tôi tìm Hans trên mạng và thấy ông duy trì trang web riêng, có cả số điện thoại. Theo bốc đồng, tôi gọi cho ông, và ông trả lời ngay. Đó là một khoảnh khắc kỳ lạ, được nói chuyện với người mà thiết kế chip của ông tôi đã dùng hàng thập kỷ. Ông thân thiện (dù không phí lời), và tử tế đồng ý xem lại bản thảo cuốn sách của tôi. Tử tế hơn nữa, sau khi đọc, ông đã nhiệt liệt giới thiệu nó.

![](images/fig300.png)

*Hình 15-20. Hans Camenzind, người đã một mình phát triển 555 timer, và bán mạch cho Signetics.*

Sau đó tôi đọc một cuốn lịch sử ngắn về điện tử do chính ông viết, tựa đề *Much Ado About Almost Nothing*. Nó vẫn có trên mạng, và tôi giới thiệu nó. Tôi cảm thấy vinh dự vì có cơ hội nói chuyện với một trong những người tiên phong trong thiết kế mạch tích hợp, và đã buồn khi nghe tin ông qua đời năm 2012. Ấn bản này của *Make: Electronics* được dành để tưởng nhớ ông.

## Không phải timer nào cũng như nhau

Mọi điều tôi đã nói đến giờ là về phiên bản *TTL* nguyên bản đời cũ của 555 timer. TTL là từ viết tắt của *transistor-transistor logic*, có trước các chip CMOS hiện đại dùng ít điện hơn nhiều (“CMOS” là từ viết tắt của *complementary metal oxide semiconductor*). Phiên bản TTL cũ của 555 còn được gọi là *phiên bản bipolar*, vì nó chứa transistor bipolar.

555 TTL có ba ưu điểm: Nó rẻ, bền, và có thể cấp tới 200mA. Tuy nhiên, nó không hiệu quả, và còn có một thói xấu nổi tiếng (well-known) là tạo ra một xung nhọn điện áp khi nó bật output. Spike cực kỳ ngắn nhưng tăng cao hơn điện áp nguồn hơn 50%, như trong Hình 15-21.

Phiên bản mới hơn của 555 timer, dùng transistor CMOS, dùng ít điện hơn và không tạo xung nhọn điện áp. Tiếc là nó đắt hơn một chút, dễ bị hỏng bởi tĩnh điện hơn, và cấp ít dòng điện hơn. Ít hơn bao nhiêu? Điều đó tuỳ vào nhà sản xuất cụ thể. Thiếu sự chuẩn hoá giữa các phiên bản CMOS của 555, một số nhà sản xuất tuyên bố cấp 100mA trong khi số khác ghi 10mA.

Các phiên bản CMOS không có part number chuẩn hoá. Một phiên bản được gọi là 7555, phân biệt nó với 555 nguyên bản đời cũ, nhưng các phiên bản khác giữ số 555 và chỉ thêm phía trước một nhóm chữ cái khác, mà có thể bạn không nhận ra ý nghĩa. Ví dụ, LMC555CN thực ra là một timer CMOS.

![](images/fig301.png)

*Hình 15-21. Khi 555 timer bật output, nó tạo ra xung nhọn điện áp như trong hình.*

Nói chung, mọi phiên bản CMOS trên trang web nhà cung cấp thường đắt gấp đôi phiên bản TTL, và có thể nhận điện áp nguồn tối thiểu dưới 5VDC. Dù vậy, bạn không thực sự dựa vào các dấu hiệu này được. Thật ra, khi mua một sản phẩm tự gọi là “555 timer,” bạn nên kiểm tra datasheet của nó để xem nó có phải chip CMOS không và thông số kỹ thuật ra sao. Nếu bạn nhầm và dùng phiên bản CMOS thay cho phiên bản TTL, nó có thể chỉ cho bạn một phần mười (one-tenth) dòng điện output.

Trong cuốn sách này, để tránh nhầm lẫn và giữ mọi thứ đơn giản, tôi chỉ dùng phiên bản TTL cũ của 555 timer, còn gọi là phiên bản bipolar. Trong các mạch chứa chip logic số nhạy cảm, tôi sẽ thêm một capacitor làm mượt để chặn xung nhọn điện áp từ timer.
