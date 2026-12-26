# Thí nghiệm 17: Một ý tưởng báo động

Một mạch báo động đột nhập phát cảnh báo nghe được bên trong nhà sẽ không đủ to để báo cho hàng xóm, nhưng nó có thể hữu ích để đánh thức bạn khi đang ngủ. Hơn nữa, nếu có người khác trong nhà, họ có thể thích ý tưởng một báo động sẽ thông báo cho họ nếu cửa ra vào hoặc cửa sổ bị mở. Dù thế nào, đây là một dự án lý tưởng để vận dụng kiến thức và kỹ năng bạn đã có đến giờ.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- AC adapter 9V. Nếu bạn chạy mạch này lâu, nó có thể dùng quá nhiều dòng điện đối với pin 9V.

- Resistor: 100 ohm (1), 470 ohm (4), 10K (5), 47K (4), 470K (2).

- Capacitor: 0.01µF (2), 0.47µF (2), 10µF (3), 100µF (2).

- Chip 555 timer (3).

- Tactile switch (1).

- Signal diode 1N4148 (1).

- Slide switch SPST hoặc SPDT cắm vừa breadboard (1).

- LED đỏ thông dụng (4).

## Lập kế hoạch

Tôi thường nhận được email từ độc giả hỏi cách thiết kế mạch. Tôi chưa bao giờ được đào tạo chính quy trong lĩnh vực này, nên tôi không có câu trả lời có thẩm quyền—nhưng tôi có thể kể bạn nghe tôi đã tiếp cận dự án cụ thể này thế nào, và tôi cũng sẽ mô tả cách tôi làm cho nó hoạt động sau khi nhận ra mình đã mắc lỗi giữa chừng.

Tôi nghĩ yêu cầu đầu tiên của thiết kế mạch là trí tưởng tượng. Bạn phải hình dung việc dùng thứ bạn muốn lắp, vì nếu bạn bắt đầu ghép linh kiện mà không nghĩ trước, bạn dễ phát hiện ra mình đã không cân nhắc một điều quan trọng.

![](images/fig320.png)

*Hình 17-1. Nỗ lực đầu tiên hình dung các chức năng báo động.*

Với suy nghĩ đó, tôi phác ra một kế hoạch sơ bộ, tóm tắt trong Hình 17-1. Nó gọi các timer là IC1, IC2 và IC3 vì đây là cách mạch tích hợp thường được ghi trong sơ đồ. Đây là các bước chi tiết:

**1 . Bạn bật báo động. Một LED sáng lên để xác**

nhận khi mọi cửa ra vào và cửa sổ đã đóng.

**2 . Nếu bạn định rời khỏi khu vực, hãy ấn một nút**

để bắt đầu một độ trễ khoảng 30 giây, trong thời gian đó bạn có thể mở cửa mà không kích báo động. Tôi gọi đây là “exit delay” (độ trễ ra).

**3 . Khi kết thúc exit delay, báo động tự kích hoạt. 4 . Giờ nếu một cửa ra vào hoặc cửa sổ bị mở, việc này bắt đầu**

một độ trễ khác, mà tôi gọi là “last-chance delay” (độ trễ cơ hội cuối). Trong khoảng thời gian này, nếu bạn quay về khu vực bằng cách mở cửa, bạn có cơ hội cuối để huỷ báo động trước khi nó kêu.

**5 . Nếu bạn không huỷ báo động trước khi kết thúc last-**

chance delay, nó bắt đầu kêu.

Tôi nghĩ trình tự này có vẻ khả thi, nên bước tiếp theo của tôi là chọn linh kiện. Trong Ấn bản thứ Hai của *Make: Electronics* tôi đã gợi ý một mạch báo động dùng transistor và relay, nhưng sau vài năm cân nhắc lại các lựa chọn, tôi quyết định rằng mình có thể đơn giản hoá dự án chỉ với ba 555 timer.

## Cảm biến từ

Trước khi đi xa hơn, tôi nên dừng lại để giải thích một hệ thống báo động đơn giản hoạt động thế nào. Thường thì, bạn lắp cho mỗi cửa ra vào hoặc cửa sổ một cảm biến gồm hai module như trong Hình 17-2. Một module chứa nam châm còn module kia chứa một *reed switch* (công tắc lưỡi gà).

Switch gồm hai tiếp điểm bên trong một ống thuỷ tinh kín. Các tiếp điểm được từ hoá, để từ trường sẽ đẩy chúng chạm nhau (nếu chúng thường mở) hoặc kéo chúng tách ra (nếu chúng thường đóng).

Hình 17-3 cho thấy một reed switch, phòng khi bạn thắc mắc nó trông thế nào, và Hình 17-4 cho thấy cảm biến báo động hoạt động thế nào. (Chữ N và S là north và south, hai cực của nam châm.) Lưu ý rằng nếu bạn có bao giờ mua cảm biến để tự làm hệ thống báo động, bạn nên chọn loại có tiếp điểm thường mở, không phải loại có tiếp điểm thường đóng.

![](images/fig321.png)

*Hình 17-2. Hai module của một cảm biến báo động.*

![](images/fig322.png)

*Hình 17-3. Một reed switch điển hình. Ống thuỷ tinh có đường kính khoảng 2mm.*

Bạn gắn mỗi module nam châm lên một cửa ra vào hoặc cửa sổ, và gắn mỗi module switch lên khung kế bên sao cho nó gần chạm module nam châm khi cửa ra vào hoặc cửa sổ đóng. Trong Hình 17-5, các module nam châm là hình chữ nhật xanh dương còn các module switch màu đỏ và báo động nằm trong hộp xanh lá. Vì các switch được đấu nối tiếp, nếu một switch mở, tính liên tục của mạch bị ngắt.

![](images/fig323.png)

*Hình 17-4. Khi module nam châm đến gần reed switch, từ trường sẽ làm các tiếp điểm dịch chuyển.*

![](images/fig324.png)

*Hình 17-5. Các cảm biến báo động đấu nối tiếp. Xanh dương là module nam châm, còn đỏ chứa reed switch.*

Đây được gọi là kiểu mạch “break-to-make”, vì bất kỳ chỗ đứt nào trong nó cũng làm báo động kêu. Mạch cũng sẽ bị đứt nếu ai đó cố can thiệp vào nó—ví dụ, bằng cách cắt dây.

Bước đầu tiên của tôi là quyết định hệ thống này sẽ giao tiếp thế nào với IC2, chip điều khiển phần giữa (mid-section) của trình tự trong Hình 17-1. Nếu tôi không tìm ra cách kích một timer bằng các cảm biến báo động, thí nghiệm của tôi sẽ không đi được xa.

## Giữ cho các timer vui vẻ

Tôi có xu hướng coi linh kiện như những sinh vật sống. Nhiệm vụ của tôi là giữ cho chúng vui vẻ bằng cách cho chúng thứ chúng cần, để chúng sống lâu và cư xử đúng mực.

Trong trường hợp 555 timer, nó cần một điện áp xác định rõ ràng trên Trigger Pin. Như bạn đã biết từ Thí nghiệm 15, nếu điện áp trên Chân 2 giảm xuống dưới một phần ba (one-third) nguồn, output từ timer lên high. Nếu điện áp giữ trên một phần ba (one-third) nguồn, output ở mức low và timer chỉ nằm đó chờ. Nhưng nếu không có điện áp cụ thể nào được đặt vào Trigger Pin, timer sẽ hành xử khó lường. Nó sẽ không vui, và nếu nó không vui, tôi cũng sẽ không vui.

![](images/fig325.png)

*Hình 17-6. Khái niệm cơ bản cho một mạch cảm biến báo động.*

Với suy nghĩ đó, tôi quyết định đặt một điện áp dương vào một đầu của chuỗi cảm biến báo động, dẫn đến Trigger Pin của timer, như trong Hình 17-6. Chừng nào mọi cảm biến còn đóng, Trigger Pin có điện áp tương đối cao, và timer vẫn vui vẻ, không làm gì.

Nếu bất kỳ switch nào bị mở, kết nối dương bị đứt. Trong tình huống này một pulldown resistor tiếp quản và kích timer. Khi timer bị kích, output của nó lên high—điều mà tôi nghĩ mình có thể dùng theo cách nào đó, dù lúc đó tôi chưa chắc lắm là bằng cách nào.

Nhân tiện, bạn đã thấy một cách sắp xếp tương tự trong Hình 15- 12, chỉ khác là trong trường hợp đó tôi dùng pullup resistor thay vì pulldown resistor, và pushbutton có kết nối âm.

Tiếp theo tôi nghĩ về IC1. Nhiệm vụ của nó là tạo một khoảng dừng 30-second để cung cấp exit delay. Một output high từ IC1 bằng cách nào đó phải *ngăn* IC2 bị kích khi bất kỳ cảm biến báo động nào bị mở trong exit delay.

Hình 17-7 cho thấy một cách rất đơn giản để làm điều này. Trước tiên, bạn ấn “Go Button” khi sẵn sàng đi, và việc này kích một xung high duy nhất từ IC1, vì nó sẽ được đấu dây ở chế độ monostable. Giả sử output từ IC1 giữ mức high trong 30 giây. Nó đi qua một diode, lấn át pulldown resistor, và đảm bảo Trigger Pin của IC2 giữ ở trạng thái high, kể cả khi ai đó mở một sensor switch. Chừng nào Trigger Pin còn high, IC2 sẽ bỏ qua các sensor switch.

![](images/fig326.png)

*Hình 17-7. Thêm IC1 để cung cấp khoảng ân hạn 30-second .*

Bạn có thể coi diode và pulldown resistor như một voltage divider. Diode có một điện trở hiệu dụng nào đó, nhưng rất nhỏ so với pulldown resistor, vốn sẽ là 10K. Do đó, điện áp giữa chúng sẽ gần với điện áp output của IC1, khoảng 8V. Mức đó thừa sức để ngăn pulldown resistor kích Chân 2 của IC2.

Nhưng tại sao tôi lại dùng diode? Vì output từ IC1 ở mức low khi nó không tạo xung exit. Tôi không muốn output low đi tới IC2, nên tôi chặn nó bằng diode.

Tóm tắt tiến độ của tôi đến giờ:

- Bạn ấn một nút để khởi động IC1, và nó tạo ra một output high kéo dài 30 giây.

- Bạn mở cửa để rời khu vực, nhưng IC2 không để ý, vì điện áp từ IC1 ngăn nó bị kích.

- Khi kết thúc exit delay, output của IC1 xuống low. Nó không còn ảnh hưởng gì đến IC2 nữa, và báo động nhạy với bất kỳ switch nào bị mở.

- Bạn về nhà và mở cửa, việc này kích IC2. Chip này sẽ được đấu dây ở chế độ monostable, nên nó sẽ tạo output high riêng trong 30 giây. Tôi chưa chắc chính xác dùng nó thế nào, nhưng trong last-chance delay bạn có thể tắt báo động. Nếu bạn không tắt, xung high từ IC2 sẽ kết thúc sau 30 giây, và sẽ kích IC3—bằng cách nào đó, sẽ xác định sau.

Mọi thứ có vẻ khá dễ. Nhưng có lẽ nó quá dễ. Bạn có thấy lỗ hổng lớn trong kịch bản này không? Tôi đã không thấy, cho đến khi tôi nghĩ thêm.

Vấn đề là thế này. Sau exit delay, báo động đã được kích hoạt và sẵn sàng phát hiện đột nhập. Giả sử ai đó vào qua một cửa ra vào hoặc cửa sổ, rồi *để nó mở?* Sensor switch kích IC2, bắt đầu last-chance delay. Nhưng có lẽ bạn còn nhớ rằng khi Input Pin của 555 timer bị giữ ở mức low, output high tiếp tục vô thời hạn. Do đó, nếu kẻ đột nhập để cửa ra vào hoặc cửa sổ mở, Input Pin của IC2 giữ mức low, và việc này sẽ liên tục kích lại IC2, nên output của nó sẽ giữ mức high vô thời hạn. Khi đó last-chance delay sẽ không bao giờ kết thúc, và IC2 sẽ không bao giờ bảo IC3 phát báo động.

![](images/fig327.png)

*Hình 17-8. Làm sao gửi một xung âm tới IC2?*

Úi.

Giờ tôi phải nghĩ lại mọi thứ, và tôi thấy lỗi mình đã mắc: Tôi đã không giữ cho IC2 vui vẻ. 555 timer không bao giờ nên bị đặt vào tình thế bị kích vô thời hạn bởi một input kẹt ở trạng thái low. Timer được thiết kế để được kích bằng một *xung ngắn*.

Thật ra, IC2 nên có pullup resistor, không phải pulldown resistor. Đó là thứ 555 timer thích: Giữ Trigger Pin của nó bình thường ở mức high. Rồi nó có thể bị kích bởi một xung low ngắn (bằng cách này hay cách khác) trước khi chân trở về trạng thái high.

Tôi sẽ sắp xếp điều này thế nào? Hình 17-8 minh họa vấn đề.

Chà, bất cứ khi nào cần một xung ngắn, tôi nghĩ đến coupling capacitor. Nếu bạn lật lại Hình 9-12, bạn sẽ nhớ rằng một thay đổi điện thế đột ngột trên một bản cực của capacitor gửi một xung dòng điện dịch sang bản cực kia. Đó là xung high khi bản cực thứ nhất có điện áp tăng đột ngột, nhưng sẽ là xung low nếu có sự giảm đột ngột.

![](images/fig328.png)

*Hình 17-9. Một cách đấu dây các sensor switch để tạo xung âm.*

(Thật ra nghĩ theo kiểu “xung high” hay “xung low” không hoàn toàn chính xác, vì cả hai sự kiện này chỉ là dòng electron chạy theo chiều này hoặc chiều kia. Nhưng xung high và xung low là một cách tiện lợi để hình dung điều xảy ra.)

Tôi tự hỏi liệu mình có thể nối các sensor switch như trong Hình 17-9 không. Khi mọi switch đóng, đường tiêu hao dòng điện duy nhất là qua một pulldown resistor, dễ dàng được đáp ứng bởi kết nối dương ở đầu xa của chuỗi switch. Trong khi đó, pullup resistor trên Chân 2 của IC2 giữ chân ở mức dương, và timer vui vẻ nằm yên không làm gì.

Khi một switch bị mở, như ở nửa dưới của Hình 17-9, kết nối dương bị đứt đột ngột. Phía trái của capacitor xuống âm, do pulldown resistor. Sự thay đổi điện áp đột ngột này gửi một xung low qua capacitor, lấn át ảnh hưởng của pullup resistor.

Màu sắc trong schematic hơi cường điệu một chút, vì input vào chip sẽ không hoàn toàn ở mức điện áp nguồn, và khi một switch bị mở (ở nửa dưới của schematic) mạch sẽ không hoàn toàn xuống 0VDC. Dù vậy, nó sẽ gần như vậy.

Nó có hoạt động không? Cách duy nhất để biết là lắp thử trên breadboard, và—không, nó không hoạt động đáng tin cậy.

Thất vọng lớn! Nếu một hệ thống báo động không đáng tin cậy, nó chẳng mấy hữu ích, và lúc này tôi cảm thấy nản lòng và bực bội vì không thành công với một dự án mà tôi nghĩ lẽ ra phải đơn giản.

Trong tình huống như thế này, nghỉ một lát là ý hay. Đến khi quay lại, đầu óc tôi đã sáng suốt hơn và tôi tin chắc rằng nó *lẽ ra* phải hoạt động, nên tôi làm điều lẽ ra phải làm từ trước: Tôi dùng một cách tiếp cận có phương pháp. Tôi thử vài giá trị khác nhau cho pullup resistor (vốn phải có mặt, để giữ input của IC2 ở mức high khi không có gì khác xảy ra). Tôi cũng thay pulldown resistor, và kích cỡ capacitor (vốn phải đủ lớn để cấp một xung đáng kể).

Ban đầu tôi dùng một capacitor 0.1µF và hai resistor 10K. Cuối cùng tôi dùng một capacitor 0.47µF, một pulldown resistor 10K và một pullup resistor 47K. Giờ tôi có một xung âm sụt xuống hẳn dưới 1V, khi tôi đo nó trên Trigger Pin của timer. Mức này thấp hơn nhiều so với 3V cần để kích chip.

Vậy, rốt cuộc có lẽ việc này sẽ thành công.

Giờ tôi phải quay lại và đưa IC1 với diode của nó vào. Tôi vẫn cần đảm bảo rằng khi output từ IC1 lên high trong exit delay, và dòng điện dương chạy xuống qua diode, thì việc này đủ để giữ Input Pin của IC2 ở mức high, để nó bỏ qua các sensor switch. Nói cách khác, điện áp dương sẽ chặn mọi xung âm đi qua capacitor. Hình 17-10, ở trang sau, cho thấy điều tôi hình dung.

Hoá ra cách này hoạt động, khi tôi đo điện áp trên Input Pin của IC2, nên tôi có thể tiếp tục lắp mạch cuối cùng. Bài học: Khi có gì đó không hoạt động, hãy nghỉ một lát và làm việc có phương pháp.

![](images/fig329.png)

*Hình 17-10. Dòng điện dương từ IC1 qua diode có thể đủ để chặn xung âm qua capacitor.*

Tôi cũng tìm ra cách IC2 có thể kích IC3. Tôi cần nối chúng qua một coupling capacitor khác, để tạo một xung low khác. Tôi sẽ mô tả điều đó ngay sau đây.

Trong Hình 17-11 bạn thấy mạch hoàn chỉnh lắp trên breadboard. Nếu số lượng linh kiện trông đáng sợ, hãy nhớ rằng mẫu bố trí resistor và capacitor quanh mỗi timer về cơ bản giống như trong các mạch thử bạn đã thấy trong Thí nghiệm 15. Khái niệm mới duy nhất là cách các timer được nối với nhau.

Tôi chỉ dùng một switch ở đầu board để mô phỏng một chuỗi switch trong hệ thống báo động thực. Khi switch đóng, điều này giống như một chuỗi sensor switch mà tất cả đều đóng. Khi switch mở, điều này tương đương với một sensor switch mở.

Trong Hình 17-12 bạn thấy giá trị các linh kiện. Hãy để ý rằng để thử nghiệm và phát triển, tôi đã dùng timing resistor 47K với IC1 và IC2. Chúng chỉ tạo độ trễ 3-second, vì tôi không muốn ngồi chờ suốt độ trễ 30-second khi thử mạch. Nếu bạn muốn lắp phiên bản hoàn chỉnh, hãy dùng timing resistor 470K thay vì resistor 47K. Chúng có trong danh sách linh kiện.

![](images/fig330.png)

*Hình 17-11. Mạch hoàn chỉnh cho báo động đột nhập.*

Trong Hình 17-13 là schematic. Ở đây bạn sẽ thấy cách tôi thêm IC3, với C8, một coupling capacitor khác. Khi last-chance delay do IC2 tạo ra kết thúc, sự sụt điện áp đột ngột từ Output Pin của nó tạo một xung âm qua C8. Việc này kích IC3, được đấu dây ở chế độ bistable, để output của nó giữ nguyên low hoặc high. Output của nó trong schematic chỉ đi qua một LED, để cho bạn thấy điều đang xảy ra, nhưng với một báo động thực, bạn sẽ dùng output từ IC3 làm nguồn cho một loại cảnh báo âm thanh nào đó. Đó có thể là một chiếc beeper off-the-shelf, hoặc một trong các mạch astable multivibrator tôi đã mô tả trước đây. Output 8VDC từ IC3 thừa đủ để cấp nguồn cho một trong các mạch đó.

![](images/fig331.png)

*Hình 17-12. Phiên bản chỉ có linh kiện (components-only) của mạch báo động đột nhập.*

Khi thử mạch, trước tiên hãy đóng sensor switch để mô phỏng việc đóng mọi cửa ra vào và cửa sổ nơi lắp hệ thống báo động. D1 sáng lên để xác nhận tính liên tục.

![](images/fig332.png)

*Hình 17-13. Schematic cho báo động đột nhập.*

Giờ bạn có thể ấn nút Go, làm sáng D2, đèn báo “Time to leave!” (Đến giờ đi!), cảnh báo rằng bạn chỉ có 30 giây. Khi D2 sáng, exit delay đang có hiệu lực. Bạn có thể mở sensor switch, và sẽ không có gì xảy ra. Dùng các giá trị thử cho R3 và C1, độ trễ chỉ kéo dài ba giây, nhưng vẫn đủ thời gian để bạn mở và đóng sensor switch.

Khi kết thúc exit delay, D2 tắt. Giờ báo động đã được kích hoạt và sẵn sàng, và nếu bạn mở sensor switch, việc này gửi một xung âm qua C4 và kích IC2, bắt đầu last-chance delay. Trong khoảng thời gian đó, D3 sáng lên để cảnh báo rằng bạn có một cơ hội cuối để tắt báo động.

Khi kết thúc last-chance delay, output từ Chân 3 của IC2 xuống trạng thái low, gửi một xung âm qua C8. Việc này kích IC3, chip bật lên và tự giữ ở trạng thái bật, vì nó được đấu dây ở chế độ bistable. D4 sáng lên để cho bạn biết rằng nếu có gắn một nguồn âm thanh, nó sẽ đang nhận điện từ IC3 và phát ra tiếng.

Phòng khi trình tự này vẫn chưa hoàn toàn rõ ràng, tôi đã thêm một sơ đồ trong Hình 17-14 cho thấy các timer kích nhau thế nào.

Lỗi duy nhất tôi để ý khi thử mạch là khi tôi mới bật nguồn, đôi khi IC2 tự kích. Có lẽ điều này liên quan đến một đoạn dây tương đối dài chạy tới Trigger Pin của nó, nhưng tôi đã sửa bằng cách tăng giá trị capacitor C7 và C9 lên 100µF thay vì 1µF thông thường mà tôi dùng để ngăn timer phát ra xung ban đầu.

Các capacitor 100µF này có thể gây một trục trặc nhỏ riêng: Khi bạn tắt nguồn rồi bật lại rất nhanh, chúng vẫn còn một ít điện tích, nên chúng kích IC2 và IC3 thay vì chặn chúng. Để tránh điều này, hãy để mạch tắt mười giây trước khi bật lại.

Sau khi bắt đầu thử mạch, tôi bắt đầu nghĩ đến vài tính năng bổ sung. Đặc biệt, tôi muốn có thêm một 555 timer tạo ra một chuỗi tiếng bíp nhỏ trong exit delay, để thêm cảm giác khẩn trương. Cùng tính năng này có thể được kích trong last-chance delay, để nhắc bạn tắt báo động. Tôi để bạn tự suy nghĩ về việc thêm tính năng đó.

![](images/fig333.png)

*Hình 17-14. Tương tác giữa các timer.*

Một tính năng hay khác sẽ là một bàn phím (keypad) yêu cầu bạn nhập mã để tắt nguồn báo động. Trong thí nghiệm tiếp theo tôi sẽ cung cấp một mạch keypad—nhưng giờ tôi đã đi đủ xa với dự án báo động rồi.

## Hoàn thiện

Nếu bạn muốn làm một phiên bản cố định, lắp đặt hẳn của mạch báo động thì sao? Tôi sẽ đi qua các bước liên quan. (Vì những cải tiến này là tuỳ chọn, các món như switch, đầu nối và hộp dự án có lẽ sẽ không có trong các bộ kit cơ bản cho cuốn sách này.)

Mạch này cực kỳ phù hợp với loại perforated board được mạ dây dẫn theo cùng mẫu với breadboard của bạn. Thực ra, các linh kiện có thể vừa trên một board nửa cỡ (half-size) như chiếc trong Hình 17-15, mà tôi đã mua trên mạng từ Adafruit, một trong các nhà cung cấp liệt kê trong Phụ lục B. (Nhớ cân nhắc dùng đế cho các chip timer. Xem Hình 15-4.)

![](images/fig334.png)

*Hình 17-15. Một perforated board nửa cỡ (half-size) được mạ dây dẫn theo cấu hình breadboard.*

![](images/fig335.png)

*Hình 17-16. Các linh kiện này có thể được gắn trên nắp hộp dự án.*

![](images/fig336.png)

*Hình 17-17. Nếu các LED, switch và pushbutton được dời lên nắp, các linh kiện còn lại sẽ dễ dàng vừa trên một board nửa cỡ (half-size).*

Trong Hình 17-16 tôi đã gợi ý cách dời một số linh kiện ra khỏi bo mạch, gắn ở mặt dưới nắp hộp dự án.

Trong Hình 17-17, bạn có thể thấy mạch được thu gọn thế nào sau khi các input và output đã được dời ra khỏi board.

Chọn một on-off switch thực, một pushbutton, các LED và đầu nối cho dây báo động là chuyện sở thích cá nhân. Bạn thích LED 5mm hay 3mm? Bạn thích một switch to, thô kệch, hay một chiếc nhỏ xíu? Cá nhân tôi, khi mua switch, tôi thích được xem tận mắt (up-close) thay vì mua trên mạng, nên tôi mua chúng ở cửa hàng phụ kiện ô tô và các cửa hàng kim khí cỡ lớn (big-box).

Nếu bạn dùng hộp dự án bằng nhựa, bạn có thể in một bản bố trí như trong Hình 17-18, và đánh dấu các vị trí trên nhựa bằng cách dùng dùi chọc xuyên qua giấy. Rồi đo các linh kiện và khoan lỗ có kích cỡ phù hợp, như trong Hình 17-19.

Tôi giả định rằng nếu bạn chịu khó làm vỏ hộp cho mạch, bạn sẽ muốn hàn các linh kiện, và bạn có thể thấy perforated board mạ đồng (copper-plated) dễ xử lý hơn loại board không mạ mà tôi dùng trong Thí nghiệm 14. Hình 17-20 đến 17-23 minh họa quy trình. Tôi đã dùng hình dựng 3D, vì mối hàn thực khó chụp rõ.

Một đường mạch đồng bao quanh mỗi lỗ và nối nó với các lỗ khác. Nhiệm vụ của bạn là làm chảy thiếc hàn sao cho nó bám vào đồng và cả vào dây, nhưng không bám vào đường mạch đồng nào khác hay dây nào khác.

![](images/fig337.png)

*Hình 17-18. Một bản bố trí cho switch và LED dưới nắp hộp.*

![](images/fig338.png)

*Hình 17-19. Nắp hộp sau khi khoan.*

![](images/fig339.png)

*Hình 17-20. Mặt dưới của perforated board, với lượng thiếc hàn lý tưởng.*

![](images/fig340.png)

*Hình 17-21. Sau khi thiếc hàn đã nguội và cứng lại, bạn cắt bỏ phần dây nhô ra.*

![](images/fig341.png)

*Hình 17-22. Nếu bạn dùng quá nhiều thiếc hàn, nó sẽ lan đến những chỗ bạn không muốn.*

![](images/fig342.png)

*Hình 17-23. Không đủ thiếc hàn có thể để lại một khe nhỏ xíu giữa dây và đường mạch đồng, gây ra lỗi chập chờn.*

Giữ perforated board bằng Helping Hands hoặc dụng cụ tương tự, uốn nhẹ các chân của linh kiện ra ngoài để nó không rơi khỏi board, và nhớ làm nóng dây *và* đường mạch đồng trên board trước khi thử đưa thiếc hàn vào. Sau năm đến mười giây, thiếc hàn sẽ bắt đầu chảy.

Để đủ thiếc hàn tạo thành một gò tròn bịt kín dây và đồng, như trong 17-20. Chờ thiếc hàn cứng hẳn, rồi kẹp dây bằng kìm mũi nhọn (pointed-nosed) và lắc nó để chắc chắn bạn có một kết nối chắc chắn. Nếu mọi thứ ổn, cắt phần dây nhô ra bằng kìm cắt như trong Hình 17-21.

## Các lỗi thường gặp khi làm perfboard

**Quá nhiều thiếc hàn . Trước khi bạn kịp nhận ra, thiếc hàn đã bò ngang**

board, chạm vào đường mạch đồng kế bên, và bám vào đó, như mô tả trong Hình 17-22. Khi điều này xảy ra, bạn có thể thử hút nó bằng một bộ gỡ hàn, hoặc cạo nó đi bằng dao. Cá nhân tôi thích dùng dao hơn, vì nếu bạn hút bằng bóng cao su hoặc dây hút thiếc, một phần thiếc sẽ có xu hướng còn sót lại.

Ngay cả một vệt thiếc hàn cực nhỏ cũng đủ tạo ngắn mạch. Kiểm tra đường dây bằng kính lúp trong khi xoay perforated board để ánh sáng chiếu vào từ nhiều góc khác nhau.

**Không đủ thiếc hàn . Nếu mối hàn mỏng, dây có thể bung**

khỏi thiếc hàn khi nó nguội. Ngay cả một vết nứt cực nhỏ cũng đủ làm mạch ngừng hoạt động. Đôi khi thiếc hàn bám vào dây, và bám vào đường mạch đồng quanh dây, nhưng lại không tạo một cầu nối chắc chắn giữa hai thứ, để lại sợi dây bị thiếc hàn bao quanh nhưng không chạm vào, như trong Hình 17-23. Có thể bạn không thấy được điều này trên sản phẩm của mình nếu không phóng đại.

Nếu bạn cần thêm thiếc hàn vào mối hàn nào chưa đủ, hãy chắc chắn làm nóng lại mối hàn thật kỹ.

**Đặt sai linh kiện . Rất dễ cắm**

một linh kiện lệch một lỗ so với vị trí đúng của nó. Cũng dễ quên tạo một kết nối. Tôi đề nghị bạn in một bản phóng to của schematic, và mỗi lần tạo một kết nối trên perforated board, hãy gạch bỏ dây đó trên bản in bằng bút dạ quang.

**Mảnh vụn . Khi bạn cắt dây, những mẩu nhỏ**

bạn cắt ra không biến mất. Chúng bắt đầu bày bừa chỗ làm việc của bạn, và một mẩu có thể dễ dàng mắc kẹt dưới các dây trên perforated board, tạo một kết nối điện ở chỗ bạn không muốn.

Lau sạch mặt dưới board bằng một chiếc bàn chải đánh răng cũ (khô) trước khi cấp nguồn cho nó, và giữ chỗ làm việc càng gọn gàng càng tốt. Bạn càng tỉ mỉ, sau này bạn càng ít gặp vấn đề.

Và, tôi biết tôi đang lặp lại, nhưng hãy luôn kiểm tra mọi mối hàn bằng kính lúp.

## Dò lỗi trên Perforated Board

Nếu mạch đã hoạt động trên breadboard lại không hoạt động sau khi bạn hàn nó lên perforated board, quy trình dò lỗi của bạn sẽ hơi khác so với quy trình tôi đã phác thảo trước đây.

Trước tiên hãy xem vị trí linh kiện, vì đây là điều dễ kiểm chứng nhất. Nếu mọi linh kiện đã được đặt đúng, kẹp cố định lead đen của meter vào phía âm của nguồn, rồi bật nguồn và đi qua mạch từng điểm một, từ trên xuống dưới, kiểm tra điện áp tại mỗi điểm bằng lead đỏ của meter trong khi bẻ nhẹ board. Trong hầu hết các mạch, gần như mọi phần đều phải có ít nhất một điện áp nào đó. Nếu có một vùng chết, hoặc nếu meter phản hồi chập chờn, bạn có thể khoanh vùng một mối hàn có vấn đề, dù bề ngoài nó trông tốt. Hãy nhớ rằng một khe hở 0.001” hoặc nhỏ hơn hoàn toàn đủ để làm mạch ngừng hoạt động.

Hình 17-24 cho thấy perforated board có mạ khi quá trình hàn mới làm được một phần (part-way).

![](images/fig343.png)

*Hình 17-24. Không phải sản phẩm gọn gàng nhất, nhưng đủ dùng.*

## Lắp đặt

Bạn có thể dùng keo epoxy để gắn LED và speaker vào mặt dưới nắp hộp dự án, như trong Hình 17-25. Switch hoặc pushbutton thường (nhưng không phải luôn luôn) được sản xuất với cổ có ren, và nên được bán kèm một đai ốc vừa với nó. Nếu bạn cố mua đai ốc cho một switch có sẵn, bạn sẽ thấy đủ loại kích cỡ, một số hệ mét và một số không. Mua trọn bộ đai ốc và switch đi kèm nhau dễ hơn nhiều.

Nếu bạn có thước cặp, nó sẽ rất hữu ích để đo từng chi tiết và khoan lỗ đúng cỡ. Nếu không, hãy ước lượng số đo tốt nhất có thể, dùng thước kẻ. Giờ chọn mũi khoan nhỏ hơn kế tiếp, và nong rộng lỗ sau đó nếu cần. Một dụng cụ cầm tay gọi là *reamer* (mũi doa) được thiết kế riêng để nong rộng lỗ một chút. Một *deburring tool* (dụng cụ vát bavia) có thể được dùng cho cùng mục đích. Lưu ý rằng lỗ 3/16” hơi nhỏ một chút cho LED 5mm, nhưng chỉ cần doa một chút, chúng sẽ vừa khít.

![](images/fig344.png)

*Hình 17-25. Gắn linh kiện dưới nắp hộp.*

Khoan lỗ lớn trên lớp nhựa mỏng, mềm của hộp dự án có thể là một thử thách. Mũi khoan có xu hướng ăn sâu và làm hỏng. Bạn có thể xử lý vấn đề này theo một trong ba cách:

- Dùng mũi khoan Forstner nếu bạn có. Nó tạo lỗ rất sạch.

- Khoan một loạt lỗ có kích cỡ tăng dần.

- Khoan một lỗ nhỏ, rồi làm nó to hơn bằng mũi khoét loe (countersink), loại sẽ không ăn vào nhựa như mũi khoan.

Dù dùng cách nào, bạn sẽ cần kẹp hoặc giữ nắp hộp dự án với mặt ngoài úp xuống (face-down) trên một miếng gỗ vụn. Luôn khoan từ mặt trong, để mũi khoan sẽ xuyên qua nhựa và vào gỗ.

Trước khi lắp switch, hãy dùng meter để tìm xem các cực nào được nối khi bạn gạt switch, để bạn lắp nó đúng chiều. Hãy nhớ, cực ở giữa bên dưới bất kỳ switch double-throw nào gần như luôn là cực (pole) của switch. Bạn chỉ cần một switch single-throw để cấp nguồn cho mạch này, nhưng cuối cùng tôi dùng switch double-throw vì không có loại single-throw theo kiểu dáng tôi thích.

![](images/fig345.png)

*Hình 17-26. Các cặp dây xoắn (wire-pairs) nối với board.*

Khi bạn hàn dây hoặc linh kiện vào các cực trên switch, mỏ hàn 15-watt sẽ phải vật lộn để cấp đủ nhiệt khi các cực hút nhiệt đi. Mỏ hàn 30-watt làm việc này dễ hơn nhiều, nhưng trong trường hợp đó bạn sẽ cần dùng heat sink khi hàn LED.

Hình 17-26 cho thấy các cặp dây xoắn được hàn vào các linh kiện đã gắn dưới nắp hộp dự án. Trong những dự án phức tạp hơn dự án này, có thể bạn muốn giảm thiểu mớ dây rối bằng cách nối mặt trên với bo mạch bằng *ribbon cable* (cáp dẹt) nhiều màu. Rồi bạn có thể dùng các đầu nối kiểu phích và ổ cắm (plug-and-socket) thu nhỏ gọi là *header*, cho phép bạn tháo bo mạch ra sau này nếu một mối hàn hỏng và bạn muốn thử nó dễ dàng.

## Đặt board

Bo mạch có thể nằm ở đáy hộp, được giữ cố định bằng vít máy (bu lông) #4-size với long đền và đai ốc khoá nylon-insert. Tôi thích dùng đai ốc và bu lông hơn là keo, để board có thể tháo ra được. Đai ốc khoá sẽ loại bỏ rủi ro một đai ốc lỏng ra và rơi vào giữa các linh kiện, nơi nó có thể gây ngắn mạch.

Có thể bạn cần khoan lỗ gắn trên perforated board, và có thể bạn phải cắt nó cho vừa bằng cưa sắt. Hãy nhớ rằng perforated board thường chứa sợi thuỷ tinh có thể làm cùn cưa gỗ. Kiểm tra mặt dưới board xem có mẩu đường mạch đồng lỏng nào không sau khi cắt xong.

Dùng long đền nylon hoặc miếng đệm khác trên bu lông bên dưới perforated board, thay vì vặn nó áp sát vào mặt trong hộp. Các mối hàn lồi lõm dưới board có thể khiến nó không nằm phẳng với hộp, và nếu bạn siết bu lông, bạn có thể tạo ứng suất uốn làm gãy một mối hàn hoặc một đường mạch đồng trên board.

Nếu bạn dùng hộp nhôm, bạn phải đặt một tấm vật liệu cách điện dưới bo mạch để ngăn nó chạm vào hộp và gây ngắn mạch. Bạn có thể sáng tạo khi chọn vật liệu. Ví dụ, một tấm lót chuột cũ có thể được cắt cho vừa, hoặc loại tấm nhựa được bán để lót ngăn kéo bếp. Dù dùng gì, nó nên mềm và dẻo.

Nếu bạn chọn tạo âm thanh báo động bằng một trong các mạch astable multivibrator tôi đã bàn trước đây, nó sẽ được gắn trên một board riêng. Để xếp chồng nó với board chính, bạn có thể sáng tạo. Dán băng dính các board lại với nhau với lớp xốp bong bóng ở giữa cũng không phải là không thể! Cảm giác của tôi là nếu người ta sẽ không nhìn vào bên trong hộp, tôi không cần quá bận tâm về hình thức.

## Đi dây

Để nối hộp với một mạng cảm biến báo động, bạn có thể lắp một cặp *binding post* (cọc đấu dây) trên hộp. Phiên bản hoàn chỉnh của tôi được cho trong Hình 17-27, với các binding post ở dưới cùng.

![](images/fig346.png)

*Hình 17-27. Chiếc hộp hoàn chỉnh.*

Nếu bạn định hoàn tất dự án này với các sensor switch, hãy thử từng chiếc trước bằng cách đưa module nam châm lại gần module switch rồi ra xa nó, trong khi dùng meter để kiểm tra tính liên tục.

- Hãy nhớ, switch phải đóng khi nó ở cạnh nam châm, và mở khi nam châm được dời đi.

Trước khi bắt đầu lắp các switch, hãy vẽ phác cách bạn sẽ đi dây nối chúng với nhau. Luôn nhớ rằng chúng phải mắc nối tiếp, không phải song song! Bạn có thể xem lại Hình 17-5 để biết khái niệm đi dây báo động. Hình 17-28 cho thấy cách nối dây two-conductor để các switch của bạn mắc nối tiếp. Nếu bạn định bọc các mối nối bằng ống heat-shrink, nhớ luồn các đoạn ống qua dây *trước khi* hàn, và cẩn thận đừng vô tình làm nóng ống bằng mỏ hàn. Để thừa vài inch dây ở mỗi nhánh của mạch, và cắt nó đúng chiều dài sau khi đã làm xong các mối nối.

![](images/fig347.png)

*Hình 17-28. Thêm một nhánh vào dây báo động.*

Loại dây điện áp thấp (low-voltage), dual-conductor, màu trắng, lõi bện được bán cho chuông cửa hoặc thermostat lò sưởi là phù hợp để nối các cảm biến báo động. Nó nên ít nhất là 20-gauge. Bạn sẽ thấy tổng điện trở của toàn bộ dây trong mạch nhỏ hơn 50 ohm, khi đi dây xong.

Sau khi lắp mọi switch, đặt meter ở chế độ kiểm tra tính liên tục, gắn nó vào mạch, và mở từng cửa sổ hoặc cửa ra vào, mỗi lần một cái, để kiểm tra mạch hoạt động đúng. Nếu mọi thứ ổn, gắn dây báo động vào các binding post trên hộp dự án.

Việc duy nhất còn lại là dán nhãn cho switch, nút, LED và binding post trên hộp. Bạn biết chức năng của chúng, nhưng không ai khác biết, và có thể bạn muốn cho khách dùng báo động khi bạn đi vắng. Dù sao đi nữa, vài tháng hay vài năm nữa, chính bạn cũng có thể quên một số chi tiết.

## Kết luận

Đây là tóm tắt các bước trong dự án này:

- Hình dung bạn sẽ dùng thiết bị thế nào.

- Quyết định loại linh kiện nào phù hợp.

- Phác một sơ đồ khối các chức năng.

- Vẽ một schematic đơn giản hoá.

- Ghép vài linh kiện lại để thử nhanh.

- Sửa lại ý tưởng nếu nó không hoạt động.

- Lắp linh kiện lên breadboard, và thử.

- Chuyển sang perforated board, thử, và dò lỗi.

- Thêm switch, nút, jack nguồn và phích cắm.

- Gắn mọi thứ vào một hộp (và thêm nhãn).
