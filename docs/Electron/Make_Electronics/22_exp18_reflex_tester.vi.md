# Thí nghiệm 18: Máy thử phản xạ

Vì 555 timer có thể chạy ở tốc độ đúng nghĩa đen hàng triệu chu kỳ mỗi giây, bạn có thể dùng nó để đo phản xạ của con người. Bạn có thể thi với bạn bè xem ai phản ứng nhanh nhất—và để ý xem phản ứng của bạn thay đổi thế nào tuỳ vào tâm trạng, thời điểm trong ngày, hay đêm qua bạn ngủ được bao nhiêu.

Mạch này chỉ vừa đủ khít trên một breadboard có 60 hàng lỗ, nhưng nếu bạn làm cẩn thận, tôi nghĩ toàn bộ dự án có thể được lắp trong vài giờ.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9V (ưu tiên AC adapter).

- Chip counter 4026B (3).

- 555 timer (3).

- Resistor: 470 ohm (2), 1K (3), 4.7K (1), 10K (5), 47K (1), 470K (2).

- Capacitor: 0.01µF (2), 0.047µF (1), 0.47µF (2), 10µF (1), 100µF (1).

- Tactile switch (3).

- LED (3), ưu tiên hai đỏ và một vàng, ưu tiên 3mm.

- Trimmer, 10K (1).

- Màn hình LED số seven-segment một chữ số (Single-digit), kích thước module xấp xỉ 0.5” x 0.75”, ưu tiên màu đỏ dòng thấp (low-current), khoảng cách chân 0.1” (2.54mm). Ví dụ:

Lite-On `LTS-547AHR` Kingbright `SC56-21EWA` Broadcom/Avago `HDSP-513E` Inolux `INND-TS56RCB`

## Cẩn thận: Bảo vệ chip khỏi tĩnh điện

555 timer không dễ bị hỏng, nhưng trong thí nghiệm này bạn cũng sẽ dùng một chip CMOS (counter 4026B) dễ bị tổn thương bởi tĩnh điện hơn.

Khả năng bạn làm hỏng chip do cầm nắm phụ thuộc vào các yếu tố như độ ẩm nơi bạn ở, loại giày bạn đi, và loại vật liệu lót sàn ở chỗ làm việc. Một số người có vẻ tích tĩnh điện dễ hơn người khác, và tôi không có lời giải thích cho điều này. Cá nhân tôi chưa bao giờ làm hỏng chip vì tĩnh điện, nhưng tôi biết có người đã từng.

Nếu tĩnh điện là một rủi ro với bạn, có lẽ bạn sẽ biết điều đó, vì bạn sẽ bị giật nhẹ đột ngột khi với tay vào tay nắm cửa kim loại hoặc vòi nước bằng thép. Nếu bạn cảm thấy cần bảo vệ chip khỏi kiểu phóng điện này, biện pháp triệt để nhất là tự nối đất cho mình. *Cách sai* để làm việc này là quấn đầu trần của một đoạn dây quanh cổ tay và gắn đầu tự do vào bất kỳ vật kim loại lớn nào. Đây là ý tồi, vì nếu bạn bị điện giật qua bàn tay kia, dòng điện sẽ tự nối đất qua cơ thể bạn.

*Cách đúng* là bỏ ra một khoản nhỏ mua một *vòng đeo tay anti-static* (wrist strap). Nó có một resistor đủ để bảo vệ bạn, nhưng vẫn nối đất được điện tích tĩnh. Thường thì dây từ vòng đeo kết thúc bằng một kẹp cá sấu. Lý tưởng nhất là bạn gắn nó vào một ống nước bằng thép hoặc đồng, nhưng một tủ hồ sơ bằng thép cũng được.

- Đừng bao giờ cố tự nối đất qua ổ điện. Đây là một ý tưởng nguy hiểm.

Khi bạn nhận chip qua đặt hàng bưu điện, chúng thường được đóng trong các thanh nhựa dẫn điện, hoặc với chân cắm vào xốp dẫn điện. Nhựa hoặc xốp bảo vệ chip bằng cách đảm bảo mọi chân có điện thế xấp xỉ bằng nhau. Nếu bạn muốn đóng gói lại chip, nhưng không muốn tốn tiền mua xốp dẫn điện, bạn có thể cắm chân chúng xuyên qua giấy nhôm.

## Một demo nhanh

Các màn hình số mà tôi chỉ định cho dự án này có pinout được chuẩn hoá cho cỡ chữ số đó. Nếu bạn dùng màn hình cỡ khác, pinout sẽ khác. Nếu bạn dùng cỡ lớn hơn, nó sẽ không vừa với các linh kiện khác trên breadboard. Loại bạn cần được cho trong Hình 18-1.

![](images/fig348.png)

*Hình 18-1. Loại màn hình 7-segment dùng trong thí nghiệm này.*

Ở một số màn hình, bề mặt quanh chữ số màu đen, còn ở số khác thì màu trắng. Điều này không quan trọng theo quan điểm của chúng ta. Khi chữ số sáng, các đoạn có thể màu đỏ, hổ phách, xanh lá hoặc xanh dương; theo kinh nghiệm của tôi, màu đỏ cho nhiều ánh sáng hơn ở dòng điện thấp sẽ dùng trong thí nghiệm này.

Tôi đề nghị bạn bắt đầu bằng một phép thử nhanh một chữ số và chip 4026B sẽ điều khiển nó. Trong Hình 18-2 bạn có thể thấy một mạch đơn giản lắp trên breadboard sẽ đếm lặp đi lặp lại từ 0 đến 9, còn Hình 18-3 cho thấy schematic. Tôi đã đưa vào các chip và chữ số bổ sung mà bạn sẽ dùng sau trong thí nghiệm này, vì tôi muốn bạn đặt mọi thứ chính xác trên board.

Làm từ trên xuống, và đếm hàng lỗ cẩn thận! Cũng đảm bảo bạn lắp các màn hình số đúng chiều. Dấu chấm thập phân ở mỗi chữ số phải nằm ở góc top-right khi nhìn breadboard theo hướng thông thường. Một jumper xanh dương được ghi là tạm thời, vì nó sẽ bị gỡ bỏ khi các chip timer bổ sung được nối chuỗi với nhau ở phần thứ hai của thí nghiệm này.

![](images/fig349.png)

*Hình 18-2 (trái): Một mạch demo nhanh.*

![](images/fig350.png)

*Hình 18-3 (trên). Phiên bản schematic của Hình 18-2.*

Cấp nguồn từ pin nine-volt hoặc AC adapter, và bạn sẽ thấy màn hình số đếm lặp đi lặp lại từ 0 đến 9.

Giờ hãy để tôi giải thích điều đang xảy ra, dùng các nhãn linh kiện trong Hình 18-3. Các nhãn này có vẻ được đánh số kỳ lạ, nhưng đó là vì tôi sẽ thêm các linh kiện khác phía trên chúng ở nửa sau của thí nghiệm.

555 timer được đấu dây ở chế độ astable. Các timing resistor và capacitor không được sắp xếp đúng như bạn đã thấy trước đây, vì tôi phải tiết kiệm chỗ cho phần còn lại của mạch. Dù vậy, các kết nối vẫn giống như trong các thí nghiệm trước. Tổ hợp R9 (470K) và C5 (0.47µF) sẽ tạo tốc độ xung khoảng 3Hz, để bạn có thời gian thấy các chữ số thay đổi. Đương nhiên bạn có thể tăng tốc độ rất nhiều bằng cách giảm giá trị linh kiện.

Bạn có thể thấy Chân 3, Output Pin của timer, được nối trực tiếp với Chân 1 của chip counter 4026B. Điều này có nghĩa là timer đang bảo counter đếm nhanh đến mức nào? Đúng, chính xác!

Giữ nút reset, và counter reset về không. Thả nút ra, và nó bắt đầu đếm lại. Vì R10 có vẻ là một pulldown resistor, và nút reset đi tắt qua nó, bạn có thể suy ra rằng input high vào Chân 15 của counter buộc nó reset, còn input low để nó yên.

Nếu mạch của bạn không hoạt động thì sao? Nếu bạn không thấy chữ số nào cả, hãy kiểm tra điện áp quanh breadboard. Nếu một số đoạn của chữ số hiện ra, nhưng chúng lộn xộn, bạn đã mắc lỗi ở các dây xanh lá đi ra từ counter. Rất dễ đặt lệch vài dây này một lỗ theo hướng này hay hướng kia.

Nếu màn hình hiện số 0 không thay đổi, bạn đã đấu dây 555 timer sai, hoặc không nối timer với chip 4026B đúng cách.

Mạch này là cơ sở cho máy thử phản xạ. Tất cả những gì bạn cần làm là nối thêm hai chữ số và vài nút nữa, và tăng tốc độ đếm. Tuy nhiên, trước tiên, tôi cần cho bạn biết thêm về các linh kiện bạn đang dùng.

## Màn hình LED

Thuật ngữ “LED” có thể gây nhầm lẫn. Loại linh kiện bạn đã dùng trong các thí nghiệm trước là một khối nhựa tròn nhỏ với hai lead dài thò ra ở đế. Nó được gọi đúng tên là *standard LED*, *through-hole LED*, hoặc *LED indicator* (đèn báo LED), nhưng chúng trở nên phổ biến đến mức người ta bắt đầu gọi chúng đơn giản là “LED.”

Diode phát sáng nay được dùng trong hàng nghìn linh kiện khác, kể cả chữ số phát sáng hiện đang cắm trên breadboard của bạn. Nó được gọi đúng tên là *LED display* (màn hình LED). Chính xác hơn, nó là một *màn hình LED một chữ số (single-digit) 7-segment*.

Hãy nhìn Hình 18-4. Hai chân được ghi “Negative ground,” nhưng vì chúng được nối với nhau bên trong, chỉ cần nối đất một chân. Các chân ở hai bên chúng nối với các đoạn của chữ số được ký hiệu bằng chữ cái từ a đến g, dấu chấm thập phân được ký hiệu là dp. (Một số nhà sản xuất ký hiệu nó bằng chữ h.)

Trong cuốn sách này tôi chọn dùng các chữ số có package vật lý kích thước khoảng 0.5” x 0.75” (12.7mm x 19mm). Loại này thường có chân ở mỗi đầu, như trong hình. Chữ số nhỏ hơn thường có chân dọc mỗi bên.

Bảy đoạn sáng lên khi chúng nhận nguồn dương. Đây được gọi là kiểu màn hình LED *common cathode* (cathode chung), vì các đầu âm của các diode bên trong đều được nối chung với nhau. Hãy nhớ, đầu dương của diode là anode, và đầu âm là cathode.

Ở màn hình *common anode* (anode chung), tình huống đảo ngược, và bạn sẽ kích hoạt các đoạn bằng cách đặt nguồn âm vào từng đoạn, trong khi tất cả dùng chung một kết nối dương bên trong. Bạn dùng loại màn hình nào tiện trong mạch, nhưng màn hình common-cathode có lẽ phổ biến hơn, và chip counter 4026B có output dương, nên nó dùng được với màn hình common-cathode.

Đến đây vẫn ổn, nhưng tôi đã bỏ qua một thông tin quan trọng: như mọi LED, các đoạn trong một chữ số phải được bảo vệ bằng resistor nối tiếp. Việc này phiền phức, và có thể bạn thắc mắc tại sao nhà sản xuất không tích hợp resistor vào package. Câu trả lời là màn hình phải dùng được với nhiều mức điện áp khác nhau, và điện áp sẽ quyết định giá trị resistor bạn cần.

Chà—tại sao ta không thể dùng chỉ một resistor mà mọi đoạn dùng chung? Có, ta có thể làm vậy, và thực ra tôi đã làm vậy trong mạch demo của bạn. Nó được ký hiệu là R11 trong Hình 18-3, đặt giữa chân negative-ground của chữ số và bus âm trên breadboard. Tuy nhiên, một resistor đó làm sụt điện áp và hạn chế dòng điện cho khi thì 2 đoạn, khi thì 5 đoạn, và khi thì cả 7 đoạn, tuỳ chữ số nào đang được hiển thị. Do đó, một số chữ số sẽ sáng hơn số khác.

![](images/fig351.png)

*Hình 18-4. Kích thước và pinout của màn hình LED số 7-segment được chọn cho dự án này.*

Điều này có thực sự quan trọng không? Cho bản demo này, tôi quyết định sự đơn giản quan trọng hơn sự hoàn hảo, nên tôi dùng một resistor duy nhất. Đây không phải quy trình đúng, nhưng bạn sẽ lắp ba màn hình seven-segment trong dự án này, và tôi nghĩ bạn sẽ vui khi chỉ dùng ba resistor nối tiếp thay vì 21.

Bạn sẽ để ý trong Hình 18-2 rằng resistor nối tiếp bên cạnh chữ số có giá trị 1K. Điều này sẽ khiến chữ số trông hơi mờ, nhưng nó vẫn dùng được, và tôi không muốn làm quá tải output của counter. Nếu bạn có màn hình LED đỏ hiệu suất cao (high-efficiency), nó có thể trông sáng hơn.

## Counter

Chip 4026B được gọi là *decade counter* (bộ đếm thập phân), vì nó đếm theo hàng chục. Hầu hết các counter có *coded output* (output mã hoá), nghĩa là chúng xuất các số theo định dạng mã nhị phân (binary-coded) (điều tôi sẽ bàn trong một dự án sau). Counter này không làm như vậy. Nó có bảy chân output, và nó cấp nguồn cho chúng theo các mẫu tình cờ đúng với màn hình seven-segment. Trong khi các counter khác cần một *driver* để chuyển output nhị phân sang các mẫu seven-segment, 4026B cho bạn mọi thứ trong một chip.

![](images/fig352.png)

*Hình 18-5. Pinout của chip counter 4026B.*

Một số nhà sản xuất tuyên bố chip có thể hoạt động với nguồn từ 3V đến 18V, nhưng datasheet nguyên bản đời cũ của Texas Instruments ghi “điều kiện hoạt động khuyến nghị” từ 5V đến 15V, mà tôi nghĩ là thực tế hơn.

Tiếc là 4026B không thể cấp nhiều dòng điện output. Datasheet khuyên bạn chỉ lấy khoảng 1mA từ mỗi chân output khi dùng nguồn 9VDC, nhưng theo kinh nghiệm của tôi, 5mA là chấp nhận được nếu counter không chạy ở tần số cao. Quá trình đếm bên trong thực ra tiêu thụ nhiều năng lượng ở tần số cao, và sinh nhiệt. Tôi sẽ dùng nó ở khoảng 1kHz, mức không phải là “cao” trong thế giới chip số. Counter hoàn toàn có thể chạy nhanh gấp 1,000 lần.

Lý tưởng nhất là bạn nên khuếch đại các output từ counter, và thực ra bạn có thể mua một chip chứa bảy cặp transistor cho đúng mục đích này. Nó được gọi là *Darlington array*. (Nếu bạn muốn hiển thị cả dấu chấm thập phân, cũng như bảy đoạn thì sao? Không vấn đề gì. Bạn có thể mua một Darlington array khác chứa tám cặp transistor.)

Nếu tôi đã dùng ba chip Darlington-array để điều khiển ba màn hình LED trong dự án này, chúng có thể sáng thật rực—nhưng điều đó sẽ thêm độ phức tạp và chi phí, và tôi sẽ cần hai breadboard. (Hơn nữa, vì cách Darlington array được đấu dây bên trong, tôi sẽ phải dùng màn hình số common-anode thay vì common-cathode.) Cân nhắc tất cả những điều này, tôi quyết định không dùng Darlington array.

Giờ tôi sẽ cho bạn vài chi tiết về hoạt động bên trong của 4026B. Hãy nhìn lại Hình 18-5, cho thấy pinout của chip. Các chân có nhãn như “To segment a” rất dễ hiểu. Bạn chỉ cần chạy một dây từ chân đó tới chân tương ứng trên màn hình LED.

Chân 8 và 16 của chip lần lượt dành cho negative-ground và nguồn dương. Chip sẽ không hoạt động nếu thiếu các kết nối này. Hầu như mọi chip số đều cần cấp nguồn vào hai góc đối diện (ngoại trừ 555 timer—dù, thật ra, nó được xếp loại là chip analog).

Pulldown resistor và pullup resistor còn quan trọng hơn với chip số CMOS so với các 555 timer bạn đã dùng. Chip số thực sự cần biết một chân input ở mức high hay low, và sẽ cho bạn những kết quả rất khó hiểu nếu bạn vi phạm quy tắc này.

- Với các chân output không được dùng, có thể để chúng không nối.

Đôi khi chip có một input mà bạn hoàn toàn không cần. Ví dụ, 4026B cho tôi biết Chân 3 là input “display enable”. Tôi muốn màn hình luôn được bật, nên trong mạch của mình tôi nối Chân 3 trực tiếp với bus dương theo kiểu đặt một lần rồi để đó (set-it-and-forget-it).

- Nếu bạn sẽ không dùng một chân input, chân đó vẫn phải có một trạng thái xác định. Bạn có thể đấu chân đó trực tiếp vào phía dương hoặc âm của nguồn.

Giờ tôi sẽ điểm qua các tính năng khác của 4026B.

**Clock Input (Chân 1) nhận một chuỗi xung high và**

low. Chip không quan tâm xung dài bao lâu. Nó chỉ phản hồi bằng cách cộng 1 vào số đếm, mỗi lần nó cảm nhận điện áp input tăng từ low lên high. Nó đếm trên *sườn lên* (rising edge) của mỗi xung.

**Clock Disable (chân 2) bảo counter bỏ qua**

clock input. Như mọi chân khác trên chip, chân này là *active-high*, nghĩa là nó thực hiện chức năng khi lên trạng thái high. Trên breadboard của bạn, tôi đã chạy một dây xanh dương tạm thời để giữ chân 2 ở mức low. Nói cách khác, tôi đã vô hiệu hoá chân Clock Disable. Điều này dễ gây rối, nên tôi sẽ tóm tắt tình hình:

- Khi chân Clock Disable ở trạng thái high, nó bảo counter bỏ qua chuỗi xung trên Chân 1.

- Khi chân Clock Display *(ghi chú: đúng là Clock Disable)* bị kéo xuống negative ground, nó cho phép counter đếm các xung đi vào.

Chân 4 được nhà sản xuất mô tả là **Display En-**

**able Out, thứ không đáng quan tâm trong cuốn sách này, nên tôi không**

buồn ghi nhãn cho nó. Bạn có thể để nó thả nổi, vì nó là một chân output không dùng.

**Carry Out** (chân 5) là thiết yếu nếu bạn muốn đếm cao hơn 9. Trạng thái chân này chuyển từ low sang high khi counter cố đếm vượt quá 9 và quay vòng về 0. Nếu bạn lấy output này và nối nó với chân Clock Input của một counter 4026B thứ hai, counter thứ hai sẽ đếm theo hàng chục. Rồi bạn có thể dùng chân carry output của nó để báo cho counter thứ ba, counter này sẽ đếm theo hàng trăm. Tôi sẽ dùng tính năng này.

**Chân 14 có thể được dùng để khởi động lại counter sau khi nó đếm**

qua 0, 1 và 2. Điều này hữu ích cho chữ số đầu tiên của đồng hồ 24-hour, nhưng không liên quan đến chúng ta ở đây. Nó là một chân output mà chúng ta sẽ không dùng, nên tôi để nó không nối.

Có lẽ tất cả các tính năng này có vẻ rối rắm, nhưng nếu bạn có bao giờ gặp một chip counter chưa từng thấy, bạn có thể tìm hiểu nó (nếu kiên nhẫn và có phương pháp) bằng cách tra datasheet của nhà sản xuất.

Rồi bạn có thể thử nó bằng LED và tactile switch, để chắc chắn không có hiểu lầm nào. Thực ra, từ lâu, đây chính là cách tôi đã làm quen với 4026B.

![](images/fig353.png)

*Hình 18-6. Mạch hoàn chỉnh cho Máy thử phản xạ.*

## Đến lúc lập kế hoạch

Máy thử phản xạ nên hoạt động thế nào? Đây là danh sách mong muốn của tôi:

**1 . Tôi cần một nút start. 2 . Sau khi nút start được ấn, có một khoảng trễ trong**

đó không có gì xảy ra. Đột nhiên có một tín hiệu nhắc bằng hình ảnh, thách người chơi phản ứng.

**3 . Trong khi đó, số đếm bắt đầu tăng từ 000, tính bằng mili-**

giây. (Có 1,000 mili giây trong một giây.)

**4 . Người chơi phải ấn một nút để dừng quá trình**

đếm.

**5 . Số đếm đứng yên, cho thấy bao nhiêu thời gian đã trôi qua**

giữa tín hiệu nhắc và thời điểm dừng. Điều này đo phản xạ của người dùng. Đơn giản!

**6 . Một nút reset đặt số đếm về 000.**

## Mạch hoàn chỉnh

Hình 18-6 cho thấy mạch hoàn chỉnh đáp ứng các yêu cầu của tôi cho máy thử phản xạ. Nó dùng 555 timer theo cách khá giống trong dự án báo động đột nhập, dù ở đây chúng phải hoạt động tương thích với các chip counter, làm tăng độ phức tạp. Trước khi lắp mạch này, nhớ gỡ jumper xanh dương tạm thời đã được chỉ ra trong Hình 18-2.

Giá trị các linh kiện được cho trong Hình 18-7. Bạn phải thêm hai counter nữa không có trong hình này, cộng với ba chữ số và một resistor nối tiếp 1K cho mỗi chữ số. Tôi không buồn vẽ chúng, vì bạn có thể thấy chúng nằm đâu trong Hình 18-6.

Sau khi thử mạch, tôi sẽ chỉ bạn cách đẩy tốc độ lên rồi hiệu chỉnh nó để cho một phép đo thời gian khá chính xác. Việc này sẽ cần ba linh kiện bổ sung được liệt kê trong Hình 18-7 dưới tiêu đề “Enhancements.” Mọi linh kiện bạn sẽ cần được tóm tắt ở dưới cùng của Hình 18-7.

Tôi sẽ mô tả mạch hoạt động thế nào dùng các nhãn linh kiện trong Hình 18-8.

Khi bạn cấp nguồn—giả sử bạn không mắc lỗi đi dây nào—counter lập tức bắt đầu đếm mà không cần được yêu cầu. Điều này phiền, nhưng dễ xử lý. Ấn Nút Stop để dừng đếm. Ấn Nút Reset để đặt số đếm về không. Giờ bạn đã sẵn sàng.

![](images/fig354.png)

*Hình 18-7 (trên). Hình nhìn chỉ có linh kiện (Components-only) của máy thử phản xạ.*

![](images/fig355.png)

*Hình 18-8 (phải). Schematic hoàn chỉnh cho máy thử phản xạ.*

Ấn nút Start, việc này tạo một khoảng trễ ban đầu. Trong khoảng trễ này, đèn báo LED thứ nhất sáng. Khoảng trễ kéo dài khoảng bảy giây, lúc đó LED tắt và LED thứ hai sáng, đó là tín hiệu để bạn ấn Nút Stop nhanh nhất có thể. Số đếm đứng yên để cho bạn thấy bạn mất bao nhiêu thời gian để phản ứng. Giờ bạn có thể ấn Nút Reset và thử lại.

Vì IC3 đang chạy chậm, bạn sẽ không gặp nhiều khó khăn để dừng counter trước khi nó đếm lên cao. Tôi đề nghị bạn để nó chạy một lúc, để kiểm tra rằng cả ba chữ số hiển thị đúng. Ngoài ra, bạn cần xác minh rằng màn hình thứ hai sẽ tăng từ 0 lên 1 khi màn hình thứ nhất đạt 9 và bắt đầu lại từ 0, và bạn cần xác minh rằng màn hình thứ ba cũng sẽ làm như vậy.

Giờ, nó hoạt động thế nào?

Trong Hình 18-9 bạn có thể thấy các counter, nút và timer tương tác với nhau thế nào. Cách tốt nhất để hiểu sơ đồ này là bắt đầu từ dưới cùng và đi lên.

IC3, ở dưới cùng, chạy liên tục ở chế độ astable. Nó không bao giờ dừng, và output của nó được nối cố định với Chân 1 của counter thứ nhất.

Nút Reset rất đơn giản, và bạn đã dùng nó. Nút này chỉ bảo counter reset màn hình về 0.

Trong Hình 18-6 bạn có thể thấy Chân 15 của counter thứ nhất được nối bằng một jumper vàng dài tới Chân 15 của counter thứ hai, và một jumper vàng khác nối nó với counter thứ ba, để khi bạn reset counter thứ nhất, bạn reset cả ba.

Quá trình đếm được điều khiển bởi IC2, một 555 timer đấu dây ở chế độ bistable. Output của nó đi tới Chân 2 của counter thứ nhất. Hãy nhớ, Chân 2 trên counter là Clock Disable Pin. Điện áp cao bảo nó bỏ qua các xung đi vào trên Chân 1. Điện áp thấp cho phép nó đếm chúng.

Khi bạn ấn nút Stop, nó cấp một xung low vào Trigger Pin của IC2, lật output của nó sang trạng thái high và ngăn counter phản hồi các xung đi vào. Rồi khi IC2 nhận một xung low vào Chân 4 (Reset Pin của nó), việc này lật output của nó sang trạng thái low—bảo counter tiếp tục đếm xung.

![](images/fig356.png)

*Hình 18-9. Tương tác giữa counter, nút và timer trong mạch Máy thử phản xạ.*

IC2 nhận xung vào Chân 4 từ đâu? Từ IC1, timer tạo ra khoảng chờ ban đầu. Khi kết thúc khoảng đó, output sụt xuống, và sự chuyển trạng thái này đi qua một coupling capacitor tới Chân 4 của IC2.

Toàn bộ chuỗi sự kiện bắt đầu khi bạn ấn nút Start, việc này kích output high có định thời từ IC1. Khi output đó kết thúc, nó gửi một xung âm tới IC2, làm output của nó xuống low. Output low cho phép counter bắt đầu đếm.

Cái khó khi thiết kế mạch này là làm cho các 555 timer hoà hợp với các counter 4026B. Mọi chip đều phải vui vẻ, nhưng chúng không nói cùng một ngôn ngữ. Trong thế giới 555 timer, input low trên Chân 2 kích output high trên Chân 3, thường được dùng để bảo một linh kiện khác bắt đầu làm gì đó. Nhưng counter 4026B lại cho rằng input high (trên Chân 2 của nó) nghĩa là nó nên *dừng* đếm. Do đó tôi phải hỏi IC2 xem nó có phiền không nếu giữ output high hầu hết thời gian, và hạ nó xuống để bảo counter bắt đầu đếm.

Điều này đòi hỏi tôi kích IC2 bằng cách gửi một xung tới Reset Pin của nó, và hoá ra việc này có vấn đề. Trigger Pin của 555 timer rất dễ đoán: Nếu trạng thái của nó xuống dưới một phần ba (one-third) điện áp nguồn, nó kích timer. Reset Pin thực ra cần điện áp thấp hơn thế để dừng timer. Thấp hơn bao nhiêu? Điều này có vẻ tuỳ vào nhà sản xuất. Điện áp chính xác không được nhắc đến trong bất kỳ datasheet nào tôi từng thấy.

Trong schematic ở Hình 18-8, bạn có thể thấy hai resistor, R6 và R7, cả hai đều nối với Reset Pin của IC2. R6 là 10K, còn R7 là 47K. Các resistor này hoạt động như một voltage divider, kéo điện áp trên Chân 4 xuống một chút, để khi một xung đi tới qua C4, điện áp trên Chân 4 sẽ xuống hẳn về không. Bất kỳ mức nào lớn hơn không có thể không đủ thấp để làm IC2 thoả mãn.

Nếu bạn gặp vấn đề khi khiến IC2 khởi động counter, hãy thay R7 bằng một resistor thấp hơn một chút.

Tôi chỉ định đèn báo LED 3mm cho mạch này vì không có nhiều chỗ cho chúng. Bạn có thể dùng loại 5mm nếu xếp vừa. Tôi cũng đề nghị dùng màu khác nhau, vì một LED bảo bạn “Chuẩn bị” còn LED kia bảo bạn “Đi.”

Trong Hình 18-8 bạn có thể thấy hai LED quay theo hai chiều ngược nhau, để chiếc thứ nhất hút dòng điện vào IC1 khi output của nó ở mức low, còn chiếc thứ hai sáng khi output từ IC1 ở mức high. Trước đây tôi chưa nhắc rằng bạn có thể sink (hút) dòng điện vào Chân 3 của 555 timer, nhưng thực ra nó không gặp vấn đề gì khi hút dòng điện lúc ở trạng thái low.

Tính năng duy nhất khác tôi cần giải thích là C1, capacitor 100µF ngay ở đầu mạch. Trong Hình 18-6 nó trông như được nghĩ thêm sau cùng, nhưng thực ra nó rất quan trọng. Nó chặn các xung nhọn điện áp mà 555 timer tạo ra khi bật output. Vậy thì—nó không nên đặt gần các timer hơn sao? Không, những spike khó chịu đó lan khắp toàn mạch, và C1 có vẻ xử lý được chúng ở vị trí như trong hình.

Phần giải thích của tôi đến đây là hết. Giờ đến phần quan trọng: Làm nó chạy nhanh hơn, và hiệu chỉnh nó.

## Hiệu chỉnh

Hãy nhớ rằng tốc độ đếm được điều khiển bởi IC3, timer ở thấp nhất trong ba timer trên breadboard. R8, R9 và C5 điều khiển tần số của nó.

R8 là 10K, và như bạn biết, tôi không thích dùng giá trị thấp hơn thế. R9 là 470K, và giá trị của nó có thể thấp hơn nhiều. C5 là 0.47µF, và giá trị đó cũng có thể thấp hơn.

Bắt đầu bằng việc thay C5 bằng một capacitor 47nF. Việc đó sẽ nhân tốc độ chạy lên 10 lần. Rồi nếu bạn dùng giá trị khoảng 10K cho R9, bảng trong Hình 16-5 cho tôi biết bạn sẽ được tần số khoảng 1kHz, đúng là thứ bạn muốn, nhớ rằng 1kHz nghĩa là timer sẽ cấp 1,000 xung mỗi giây.

Tuy nhiên, nó sẽ không chính xác. Bạn sẽ cần tinh chỉnh (fine-tune) nó, và việc đó sẽ cần một trimmer.

May mắn là tôi đã chừa một chút chỗ trên breadboard vừa đủ lớn cho một trimmer 10K. Trong Hình 18-10, bạn có thể thấy nó vừa vào đó thế nào.

Trước khi lắp trimmer, hãy gỡ R9, resistor 470K bạn đang dùng. Thay nó bằng một resistor 4.7K, như trong Hình 18-10. Tôi nghĩ bạn sẽ thấy lead của resistor đủ dài để bắc qua khoảng trống đó.

Giờ nếu bạn vặn trimmer 10K về điểm giữa (mid-point), nó sẽ cho điện trở khoảng 5K, và nếu cộng với resistor 4.7K, bạn có tổng gần 10K.

Đừng quên rằng bạn cũng phải thay C5 bằng một capacitor 47nF.

Giờ khi bạn kích hoạt mạch, màn hình số trên cùng đếm phần nghìn giây, màn hình giữa đếm phần trăm, và màn hình dưới cùng đếm phần mười—xấp xỉ vậy.

![](images/fig357.png)

*Hình 18-10. Thêm một trimmer để chỉnh tốc độ đếm.*

![](images/fig358.png)

*Hình 18-11. Cắm một LED để việc hiệu chỉnh dễ hơn.*

“Hiệu chỉnh” (calibration) nghĩa là điều chỉnh mạch để tốc độ của nó khớp với một nguồn bạn có thể tin cậy. May mắn là có nhiều nguồn thời gian chính xác, như tính năng bấm giờ trên điện thoại. Nhưng bạn sẽ khớp nó với các chữ số nhấp nháy trên màn hình dưới cùng thế nào?

Tôi sẽ gợi ý một cách.

Trên counter dưới cùng, Chân 5 là chân “Carry Out”. Nó lên high mỗi khi counter đạt 9 và reset về 0. Điều này có nghĩa là trong khi counter đang đếm theo phần mười giây, Chân 5 chỉ thay đổi một lần mỗi giây. Ah-hah!

Hình 18-11 cho thấy cách bạn có thể cắm một LED giữa Chân 5 trên counter dưới cùng, và chân giữa của chữ số dưới cùng. Hãy nhớ rằng chân giữa bên trái nối thông với chân giữa ở phía bên kia của chữ số, chân này được nối đất qua một resistor 1K. Vậy nếu bạn cắm một LED như trong Hình 18-11, nó sẽ không làm quá tải counter, và nó sẽ nháy mỗi giây. (Thực ra, nó hơi chập chờn khi tải trên counter thay đổi trong chu kỳ đếm, nhưng sẽ đủ rõ để bạn thấy các lần nháy.)

Giờ bạn chỉ cần đặt nguồn thời gian tin cậy ngay cạnh LED đang nháy. Khởi động Máy thử phản xạ, và để nó chạy. Chỉnh trimmer, và bạn sẽ có thể đồng bộ LED với nguồn thời gian nếu bạn kiên nhẫn và quan sát thật kỹ.

## Phản xạ của con người

Khi bạn đo phản xạ của mình, có lẽ chúng có vẻ hơi—chậm?

Thực ra, phản xạ của con người chậm, nhất là khi so với linh kiện điện tử. Thời gian phản ứng điển hình với một kích thích thị giác là 250 mili giây, dĩ nhiên là một phần tư giây. Làm sao con người có thể làm những việc như lái xe đua hay lái máy bay, khi họ mất nhiều thời gian đến vậy để phản ứng với một sự kiện? Tôi không biết, nhưng sự thật là vậy.

Sau khi hiệu chỉnh mạch đo thời gian phản xạ (reaction-timer), nếu bạn được kết quả 200 hoặc thấp hơn cho thời gian phản ứng, bạn đang làm tốt đấy.

Phản xạ bị ảnh hưởng bởi nhiều yếu tố, bao gồm việc dùng thuốc kê đơn và rượu bia. Một điều tôi phải yêu cầu bạn là xin đừng dùng Máy thử phản xạ để xem mình có đủ tỉnh táo để lái xe không. Khả năng lái xe an toàn phụ thuộc vào khả năng phán đoán cũng như phản xạ, và luôn bị suy giảm bởi rượu bia. Máy thử phản xạ chỉ dành cho mục đích giải trí.
