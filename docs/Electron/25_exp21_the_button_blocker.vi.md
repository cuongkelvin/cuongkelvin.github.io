# Thí nghiệm 21: Bộ chặn nút

Đây là một dự án khác dùng cổng logic, lần này để mô phỏng một chương trình đố vui trên TV. Mạch chỉ cần một chip OR và hai timer, nhưng nó minh họa khái niệm hồi tiếp (feedback), và tôi nghĩ bạn sẽ thấy khái niệm này đầy thử thách.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9V (pin hoặc AC adapter).

- Chip 74HC32 quad 2-input OR (1).

- 555 timer (2).

- Slide switch SPDT (1).

- Tactile switch (2).

- Resistor: 470 ohm (3), 10K (3).

- Capacitor: 0.1µF (3), 0.47µF (1).

- Voltage regulator LM7805 (1).

- LED đỏ thông dụng (3).

## Chặn nút

Bất cứ khi nào xem một chương trình đố vui mà người chơi thi xem ai trả lời câu hỏi trước, tôi lại tò mò về phần điện tử. Đâu đó ẩn sau phông cảnh hẳn phải có thứ mà tôi gọi là mạch chặn nút (Button-Blocker). Khi người chơi nhanh nhất ấn nút, nó chặn những người chơi khác. Một phút sau, người dẫn chương trình reset hệ thống cho câu hỏi tiếp theo, bằng cách nào đó. Nhưng bằng cách nào?

Tôi đã thấy các mạch trên mạng làm việc này, nhưng một số có vẻ hơi quá đơn giản, còn số khác có vẻ hơi quá phức tạp. Tôi quyết định tự lắp mạch của mình với thêm “quyền điều khiển của người dẫn chương trình” để trò chơi thực tế hơn. Tôi cũng thiết kế nó để dễ mở rộng, phục vụ gần như bất kỳ số người chơi nào.

![](images/fig398.png)

*Hình 21-1. Người chơi đầu tiên chặn người chơi kia—bằng cách nào đó.*

## Một thí nghiệm khái niệm

Trước tiên hãy để tôi nhắc lại khái niệm cơ bản: Cứ cho là có hai người chơi, mỗi người có một nút để ấn, và nút nào được ấn trước sẽ chặn nút kia.

Bản phác trong Hình 21-1 cho thấy ý tôi. Người đầu tiên ấn nút sẽ làm sáng tín hiệu thắng cuộc, nhưng đồng thời, nút đó sẽ kích hoạt bộ chặn nút của người kia. Tôi đã dùng mũi tên để gợi ý một loại kết nối nào đó mà tôi chưa chắc lắm. Bước đầu tiên này chỉ đơn giản là xác định bài toán.

Giờ nhìn vào nó, tôi thấy một điều mình không thích. Giả sử tôi muốn mở rộng trò chơi này cho ba người chơi. Giờ nút của mỗi người phải kích hoạt bộ chặn nút của hai người khác, và sơ đồ đơn giản gọn gàng của tôi bắt đầu rối rắm, như trong Hình 21-2. Hơn nữa, mỗi bộ chặn nút giờ phải xử lý được nhiều input, và nếu tôi hình dung một trò chơi bốn người (four-player), tình huống sẽ còn phức tạp hơn. Bất cứ khi nào thấy kiểu phức tạp này, tôi nghĩ hẳn phải có cách tốt hơn.

Đây là một điều khác cần lo. Sau khi một người chơi nhấc ngón tay khỏi nút, nút của những người chơi khác sẽ lại hết bị chặn. Thật ra, bộ chặn nút nên là một *latch* (còn gọi là flip-flop).

Hừm. Nếu latch làm hai việc thì sao? Nó khoá output từ nút của người chơi thắng ở trạng thái “on”, đồng thời chặn input mới từ *mọi* nút.

![](images/fig399.png)

*Hình 21-2. Nhiều người chơi hơn, kết nối phức tạp hơn.*

Tôi có thể tóm tắt như sau:

- Người chơi đầu tiên ấn nút của mình.

- Trạng thái thắng cuộc của người đó được chốt (latch).

- Tín hiệu đã chốt hồi tiếp lại và chặn mọi nút.

Hình 21-3 minh họa điều này. Thay vì nhiều kết nối, giờ có một *data bus* (bus dữ liệu) phục vụ mọi người chơi. Cách này sẽ mở rộng được mà không tăng độ phức tạp. (Data bus giống power bus, nhưng dành cho dữ liệu.)

![](images/fig400.png)

*Hình 21-3. Giờ bất kỳ latch nào cũng chặn mọi nút.*

![](images/fig401.png)

*Hình 21-4. Một Quizmaster Switch đã được thêm để cho phép mỗi lượt chơi và reset mỗi latch sau khi một người chơi thắng.*

![](images/fig402.png)

*Hình 21-5. Thêm một cổng OR cách ly mạch latch của người chơi này với người chơi kia.*

Tuy nhiên, còn thiếu một thứ quan trọng: một reset switch, để đưa hệ thống trở về chế độ ban đầu sau khi đã xác định người thắng. Reset switch cũng có thể có vị trí thứ hai, vị trí “start”, để kích hoạt các nút của người chơi. Điều này sẽ ngăn bất kỳ ai ấn nút để thắng trước khi người dẫn chương trình đọc xong câu hỏi.

Để đáp ứng các yêu cầu này, tôi đã thêm một Quizmaster Switch double-throw trong Hình 21-4. Giới hạn không gian chỉ cho phép tôi vẽ hai người chơi, nhưng khái niệm vẫn dễ dàng mở rộng.

Giờ là lúc thực tế hơn một chút và bỏ các mũi tên. Các latch sẽ được reset cùng lúc, nên một kết nối từ Quizmaster Switch có thể được đấu tới tất cả. Phần hồi tiếp tới Button Blocker có thể khó hơn một chút, vì tôi sẽ không muốn output từ một latch vòng xuống, làm sáng tín hiệu thắng cuộc của người chơi kia. Do đó tôi sẽ thêm một cổng OR, trong đó output từ các latch được tách biệt với nhau bên trong. Xem Hình 21-5.

Cổng OR cơ bản chỉ có hai input logic. Điều này có ngăn tôi thêm người chơi không? Không, vì bạn có thể mua OR có tới tám input, hoặc bạn có thể xếp chồng các cổng OR như trong Hình 20-5 ở dự án Unlocker. Mọi cổng OR đều hoạt động như nhau: Nếu bất kỳ input nào high, output sẽ high.

Giờ tôi phải quyết định latch sẽ hoạt động thế nào. Tôi có thể mua một chip flip-flop off-the-shelf, chip này lật “on” nếu nhận một tín hiệu và “off” nếu nhận tín hiệu khác, nhưng chip chứa flip-flops có xu hướng có nhiều tính năng hơn mức tôi cần cho một mạch đơn giản như thế này, và chúng có output công suất thấp (low-powered), như hầu hết chip logic. Tôi sẽ giới thiệu chúng cho bạn ở thí nghiệm tiếp theo, nhưng cho dự án này tôi sẽ lại dùng 555 timer. Chúng cần rất ít kết nối, hoạt động rất đơn giản, và có thể cấp lượng dòng điện khá để điều khiển LED sáng.

Vì mạch này sẽ chứa hai con 555 tương tác với nhau, tôi sẽ nhắc lại cho bạn mỗi con hoạt động thế nào ở chế độ bistable. Trong Hình 21-6 bạn có thể thấy rằng khi Reset Pin ở mức low, điều này tạo output low bất kể trạng thái của Trigger Pin. Đây đúng là điều tôi muốn cho Quizmaster Switch trong mạch Button Blocker.

![](images/fig403.png)

*Hình 21-6. 555 timer hoạt động thế nào ở chế độ bistable.*

Khi Reset Pin ở mức high, nó cho phép Trigger Pin nắm quyền điều khiển. Nếu Trigger pin xuống low, nó kích output high. Nếu sau đó Trigger Pin chuyển từ low lên high, output vẫn không đổi—cho đến khi Reset Pin kéo nó xuống low lần nữa.

Điều duy nhất tôi không thích ở hành vi này là cả Reset Pin và Trigger Pin đều là active-low. Chúng cần input low để phản hồi. Được rồi, vậy thì, trong trường hợp đó, pushbutton của mỗi người chơi sẽ phải gửi tín hiệu low. Và khi pushbutton không được ấn, nó sẽ có một pullup resistor. Bạn có thể thấy phần đầu của mạch này trong Hình 21-7, nơi Quizmaster Switch cũng là active-low. Tôi vẫn đang dùng dạng đơn giản hoá, nên tôi chỉ ra các trạng thái high và low cố định của các chân timer bằng chấm màu. Chỗ nào chân không nối với gì, tôi không vẽ nó.

Tôi vẫn dùng mũi tên ở những chỗ tôi còn mơ hồ về chi tiết. Với Người chơi 1, tôi đã ghi nhãn chúng là A và B, và bằng cách nào đó chúng phải nối với điểm C, Trigger Pin của timer. Tôi cược rằng một cổng logic sẽ làm được việc này, nhưng cổng logic nào?

Tôi sẽ phải suy nghĩ kỹ. Khi Quizmaster Switch ở vị trí reset (gạt sang trái), nó reset các con 555 và output của chúng bị ép xuống low. Rồi switch gạt sang phải, để bắt đầu trò chơi.

Lúc này, vì output timer vẫn ở mức low, các input OR ở mức low. Do đó, tại điểm A, điện áp ở mức low.

Giờ tôi sẽ chỉ xem xét tình huống của Người chơi 1. Nút của người chơi chưa được ấn, nên pullup resistor đặt một điện áp cao vào điểm B. Trong hoàn cảnh này, tôi chưa muốn con 555 phản hồi, nên input của nó phải ở mức high. Do đó:

![](images/fig404.png)

*Hình 21-7. Một mạch đơn giản hoá dùng 555 timer.*

A low, B high: C phải giữ mức high.

Giờ Người chơi 1 ấn nút. Output của nó xuống low. Việc này sẽ kích timer bằng cách kéo C xuống trạng thái low. Vậy:

A low, B low: C phải xuống low.

Timer bị kích, nên output của nó lên high. Nó vòng ngược qua cổng OR, nên giờ OR có một input high. Output của nó lên high, và điện áp tại vị trí A lên high. Điều này phải chặn mọi lần ấn nút (button-presses) tiếp theo. Vậy:

A high, B low-or-high: C phải ở mức high.

![](images/fig405.png)

*Hình 21-8. Bảng chân trị cho input timer trong Hình 21-7.*

Giờ tôi có thể tạo một bảng chân trị, bạn có thể thấy trong Hình 21-8.

So sánh bảng chân trị này với bảng bên trái trong Hình 19-17, và bạn sẽ thấy tôi cần thêm một cổng OR cho mỗi timer.

Vì mạch này hơi khó hiểu, tôi sẽ đưa bạn đi qua nó lần nữa trong bốn bước, bắt đầu với Hình 21-9. Hình này cho thấy tình huống khi người dẫn chương trình đã gạt switch two-way sang chế độ “reset”, ép Reset Pin của mỗi timer vào trạng thái low. Khi các reset pin ở mức low, chúng ép output xuống low. Các output vòng về cổng OR left-hand, mà tôi đã đổi tên là OR1. Output low từ OR1 được chia cho OR2 và OR3, nhưng vì pullup resistor trên pushbutton của mỗi người chơi giữ các chân còn lại của OR2 và OR3 ở mức high, output của chúng khiến Trigger Pin trên mỗi timer ở mức high. Ngay cả nếu một người chơi ấn pushbutton, Quizmaster Switch vẫn ở vị trí reset, nên các pushbutton không được cấp điện và không có tác dụng.

Ở Bước 2, người dẫn chương trình đã đặt câu hỏi và gạt switch của cô ấy sang phải, để cấp nguồn (âm) cho các nút của người chơi. Hãy nhớ, đây là một mạch active-low. Một xung low từ pushbutton của người chơi sẽ kích một timer. Chưa người chơi nào phản hồi, nhưng pullup resistor cạnh switch của người dẫn chương trình giờ đang cấp điện cho Reset Pin trên mỗi timer, nên chúng không còn bị khoá nữa. Giờ timer nào cũng có thể bị kích, ngay khi một người chơi ấn nút.

Ở Bước 3, Người chơi 1 đã ấn pushbutton, gửi một xung low tới OR2. Giờ OR2 có hai input low, output của nó đã xuống low. Xung low đi tới trigger pin của timer left-hand—nhưng linh kiện không phản hồi tức thì, và timer chưa xử lý tín hiệu.

Ở Bước 4, vài micro giây sau, timer đã xử lý tín hiệu input low và tạo ra một xung output high. Xung này làm sáng LED và cũng vòng ngược về OR1. Giờ OR1 có một input high, nó cũng có output high, vì output OR luôn high khi ít nhất một input high. Output high từ OR1 đi tới input của OR2 và OR3, nên output của chúng cũng trở thành high. Các output này đi tới Trigger Pin của các timer, nên mọi tín hiệu low từ pushbutton giờ sẽ bị bỏ qua. Các nút đã bị chặn!

Hãy nhớ, khi Trigger Pin trên 555 timer chuyển từ low lên high, output của nó vẫn không đổi. Do đó Output Pin trên timer 1 vẫn high, và Output Pin trên timer 2 vẫn low.

## Điều gì có thể hỏng?

Chỉ có một tình huống có thể đánh bại Button Blocker. Nếu cả hai người chơi ấn nút gần như cùng một khoảnh khắc, đến mức các linh kiện điện tử không thể phản ứng đủ nhanh để phân biệt thì sao? Cả hai LED sẽ sáng trước khi timer nào kịp chặn timer kia.

Trên các chương trình đố vui truyền hình, bạn không bao giờ thấy điều này. Tuyệt đối không bao giờ! Nếu hệ thống điện tử trong một chương trình ghi nhận phản hồi đồng thời từ hai người chơi, bạn có nghĩ nó có tính năng chọn ngẫu nhiên một người không? Dĩ nhiên chỉ là suy đoán thôi. Nhưng nếu tôi lắp hệ thống đó, tôi sẽ thêm tính năng ấy.

![](images/fig406.png)

*Hình 21-9 đến 21-12 (trang đối diện), từ trên xuống dưới, trái sang phải:*

*Chuỗi sự kiện khi không người chơi nào có thể hành động (Bước 1), các nút được kích hoạt (Bước 2), Người chơi 1 ấn một nút (Bước 3), và LED của Người chơi 1 sáng lên, trong khi Người chơi 2 bị chặn (Bước 4).*

## Lắp trên breadboard

Sơ đồ breadboard được cho trong Hình 21-13, và vì có rất ít linh kiện, tôi không thêm sơ đồ chỉ có linh kiện (components-only) riêng. Schematic có trong Hình 21-14.

Vì các cổng logic duy nhất tôi dùng là cổng OR, và chỉ cần ba cổng, bạn chỉ cần một chip logic: 74HC32, chứa bốn OR 2-input. Hai cổng OR ở đầu trên của chip có cùng chức năng như OR2 và OR3 trong schematic đơn giản hoá của tôi, còn cổng OR ở phía bottom-left của chip hoạt động như OR1, nhận input từ chân 3 của mỗi 555 timer. Nếu có đủ linh kiện, bạn sẽ có thể lắp mạch này trong vòng một giờ. Để thử, hãy bắt đầu với switch two-way có cần gạt ở đầu dưới. Đây là vị trí reset. Giờ gạt cần lên, và một LED sáng để báo cho người chơi rằng họ có thể đua nhau ấn nút. Bạn có thể thử ấn hai nút đồng thời, nhưng tôi cá là Button Blocker chỉ phản hồi một trong hai, và chặn nút kia.

Có thể bạn để ý rằng tôi đã thêm một capacitor 0.1µF giữa Chân 2 của mỗi 555 timer (Input Pin) và Chân 1 (nối với negative ground). Tại sao? Vì khi tôi thử mạch không có các capacitor, đôi khi tôi thấy một hoặc cả hai 555 timer bị kích chỉ vì gạt Quizmaster Switch, mà không ai ấn nút.

Tôi tự hỏi liệu các timer có đang phản hồi những rung động nhỏ xíu và rất nhanh ở các tiếp điểm khi switch được gạt không. Hiện tượng này được gọi là *contact bounce* (nảy tiếp điểm), và quả nhiên, hoá ra nó đang xảy ra. Các capacitor đã giải quyết vấn đề. Chúng có thể làm chậm phản hồi của 555 timer một chút xíu, nhưng không đủ để ảnh hưởng đến phản xạ chậm chạp của con người.

Còn các nút của người chơi, chúng có “nảy” cũng không sao, vì mỗi timer tự khoá ở trạng thái bật ngay từ xung đầu tiên và bỏ qua mọi xung theo sau. Tôi sẽ giải thích thêm về switch bounce, và cách loại bỏ nó, ở thí nghiệm tiếp theo.

![](images/fig407.png)

*Hình 21-13. Mạch breadboard hoàn chỉnh cho Button Blocker.*

![](images/fig408.png)

*Hình 21-14. Schematic cho mạch Button Blocker.*
