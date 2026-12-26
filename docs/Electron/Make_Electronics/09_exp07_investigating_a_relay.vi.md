# Thí nghiệm 7: Khảo sát relay

Bước tiếp theo trong việc khám phá chuyển mạch là dùng một switch điều khiển từ xa (remote-controlled) tự bật khi bạn gửi cho nó một tín hiệu. Loại switch này được gọi là *relay*, vì nó chuyển tiếp (relay) một lệnh từ phần này của mạch sang phần khác. Nó là một thiết bị *điện cơ* (electromechanical), vì nó dùng và chuyển mạch điện nhưng chứa các bộ phận cơ khí gồm tiếp điểm và cần gạt. Transistor đã thay thế relay trong nhiều ứng dụng, nhưng không phải tất cả. Ví dụ, ô tô vẫn có relay, và tôi nghĩ có lẽ bạn sẽ tìm thấy ít nhất một chiếc bên trong máy rửa bát, tủ lạnh hoặc máy điều hoà.

**Bạn sẽ cần:**

- Pin 9V (1).

- Relay DPDT 9VDC (1).

- Tuỳ chọn: Relay bổ sung (1).

- Tactile switch (1).

- Test lead, (1 đỏ, 1 đen, 1 màu khác).

- Dao rọc giấy (1).

- Multimeter (1).

## Relay

Loại relay tôi muốn bạn dùng có hai chân ở một đầu và sáu chân ở đầu kia. Sáu chân xếp thành hai hàng ba, giống sáu chấm trên xúc xắc, như ở trang sau trong Hình 7-1, nơi relay được đặt lộn ngược (upside-down) với các chân chĩa lên. Để biết thêm chi tiết về loại relay phù hợp cho thí nghiệm này, xem Phụ lục A.

Một số relay loại nặng (heavy-duty) kiểu cũ (old-school) được đóng trong vỏ nhựa trong suốt, để bạn có thể thấy cơ cấu bên trong. Tiếc là hầu hết relay không cho bạn sự xa xỉ này, nhưng bạn có thể cắt mở một chiếc để khảo sát. Nếu bạn làm việc này rất, rất cẩn thận, nó vẫn có thể dùng được sau đó. Nếu không—thì, bạn đã trả một khoản nhỏ cho việc Học bằng Khám phá.

## Cẩn thận: Vấn đề cực tính

Nguồn điện bạn cấp cho relay để làm nó hoạt động được gọi là *dòng điện hoạt động* (operating current). Nguồn này được đặt vào cặp chân ở một đầu, được nối với một *coil* bên trong relay.

Ở nhiều relay, coil không có cực tính—phía dương của nguồn có thể nối với chân nào cũng được. Ở các relay khác, cực tính là quan trọng. Loại relay tôi đề nghị cho thí nghiệm này không kén cực tính, nhưng nếu bạn dùng loại relay khác, hãy luôn kiểm tra datasheet của nó để chắc chắn.

## Làm cho nó kêu bíp

Bước đầu tiên là đảm bảo relay của bạn hoạt động. Trong Hình 7-1, một relay được đấu sao cho một pushbutton (tên đúng là tactile switch) nối nguồn pin vào coil bên trong relay. Meter của bạn, đặt ở chế độ thông mạch, sẽ kêu bíp khi switch bên trong relay nối hai chân đang được meter probe chạm vào. Bạn cũng sẽ nghe một tiếng “tách” nhỏ khi relay đáp ứng—hoặc nếu bạn nghe kém, bạn có thể cảm thấy nó giật nhẹ khi switch bên trong chuyển động.

Giờ hãy thử chuyển test lead đen sang chân còn trống gần bạn hơn một nấc. Hành vi của meter bị đảo ngược, nên nó kêu bíp khi bạn không ấn nút, và ngừng kêu khi bạn ấn. Nếu bạn đang nghĩ rằng có lẽ bên trong relay có một switch double-throw, bạn hoàn toàn đúng. Nguồn từ pin gạt switch.

Tại sao điều này hữu ích? Vì relay có thể được kích hoạt bởi một điện áp nhỏ và một dòng điện nhỏ, nhưng có thể chuyển mạch điện áp lớn hơn hoặc dòng điện cao hơn. Ví dụ, khi bạn khởi động ô tô, một ổ khoá điện tương đối nhỏ, rẻ (hoặc một cảm biến được điều khiển bằng remote cầm tay) gửi một tín hiệu nhỏ qua một sợi dây mảnh, rẻ tiền tới một relay đặt gần motor khởi động. Relay kích hoạt motor qua một sợi dây dày hơn, đắt hơn nhiều, có khả năng mang tới 100 amp. Tương tự, bên trong máy giặt, ở đâu đó có một timer gửi tín hiệu tới một relay nối nguồn cho motor quay lồng giặt đầy quần áo ướt.

![](images/fig129.png)

*Hình 7-1. Bước đầu tiên để tìm hiểu chuyện gì đang xảy ra bên trong relay.*

## Chuyện gì diễn ra bên trong

Hình 7-2 cho thấy hình nhìn xuyên thấu x-ray bên trong relay trước khi bạn ấn nút.

Trong Hình 7-3, nút đã được ấn và từ trường từ coil đóng các switch bên trong. Hãy để ý rằng đây tình cờ là một relay DPDT—nó có hai cực, dù chúng ta chỉ dùng cực bên trái.

Có thể bạn đang thắc mắc tại sao coil trong relay lại có vẻ đẩy switch bên trong ra xa nó. Lý do là bên trong relay có một cần gạt chuyển lực kéo thành lực đẩy. Bạn sẽ có thể xem xét điều này khi tôi đến bước mở relay, ở phần sau của thí nghiệm này.

![](images/fig130.png)

*Hình 7-2. Bên trong relay.*

![](images/fig131.png)

*Hình 7-3. Coil làm di chuyển các switch bên trong relay.*

![](images/fig132.png)

*Hình 7-4. Chức năng chân thể hiện trên datasheet của một relay.*

## Các relay khác

Tôi tin rằng chức năng chân tôi đã mô tả là phổ biến nhất cho relay cỡ này. Tuy nhiên, một số relay làm khác. Khi gặp một relay lần đầu, bạn có thể tìm hiểu cách nó hoạt động bằng cách xem datasheet, hoặc bằng cách thử các cặp chân khác nhau bằng meter trong khi đặt điện áp vào coil. Bằng phương pháp loại trừ, bạn có thể tìm ra cách các chân được nối. Hầu như luôn luôn, một cặp chân sẽ tách biệt khỏi mọi chân khác, và cặp này sẽ kích hoạt coil.

Nếu xem datasheet, bạn sẽ thấy các sơ đồ như trong Hình 7-4, do một nhà sản xuất của loại relay bạn đang dùng cung cấp. Kiểu sơ đồ này khác với kiểu tôi dùng trong Hình 7-3, nhưng bạn có thể thấy các kết nối là như nhau.

Đây là vài sự thật hữu ích về relay:

- Một số relay là loại *latching*, nghĩa là các switch bên trong giữ nguyên ở vị trí nào đó khi mất nguồn. Loại này ít phổ biến hơn, nhưng nó có một ưu điểm: Bạn không phải cấp nguồn liên tục cho nó để giữ nó “bật”. Bạn gửi cho nó một xung ngắn để gạt nó sang một trạng thái, rồi một xung khác để gạt nó trở lại.

- Một số relay có hai cực, một số chỉ có một; một số là double-throw, và một số là single-throw.

- Một số coil dùng dòng điện hoạt động AC thay vì DC.

Hình 7-5 cho thấy một số ký hiệu schematic cho nhiều loại relay. Loại A là single-pole, single-throw. Loại B là single-pole, double-throw. Loại C là single-pole, single-throw, vẽ theo kiểu tôi thích dùng, với một hình chữ nhật trắng nhắc bạn rằng các bộ phận được đóng gói trong một linh kiện duy nhất. Loại D là single-pole, double-throw. Loại E là double-pole, double throw. Loại F là single-pole, double-throw, latching.

![](images/fig133.png)

*Hình 7-5. Ký hiệu schematic cho nhiều kiểu relay.*

Hầu hết các ký hiệu relay yêu cầu bạn hình dung rằng điện áp trong coil sẽ kéo các tiếp điểm cực về phía nó. Tiếc là, như bạn đã thấy, nhiều relay thực tế tạo ấn tượng rằng chúng làm điều ngược lại. Luôn kiểm tra datasheet để tìm ra điều gì thực sự đang xảy ra.

Schematic của relay luôn được vẽ với switch bên trong ở vị trí *nghỉ* (relaxed), khi không có nguồn—ngoại trừ relay latching, nơi vị trí của switch là tuỳ ý.

Loại relay bạn đang thử là *small-signal relay*, nghĩa là nó không thể chuyển mạch nhiều dòng điện. Datasheet sẽ cho bạn biết giới hạn của nó. Relay lớn hơn có thể có khả năng chuyển mạch nhiều ampere, và điều quan trọng là chọn relay có tiếp điểm được định mức cho dòng điện tối đa trong mạch, cũng giống như bạn phải dùng bất kỳ switch nào được định mức đúng công suất.

Trong các thí nghiệm sau, bạn sẽ khám phá vài ứng dụng thực tế của relay—ví dụ, trong một khoá số điện tử. Trước khi đến đó, tôi sẽ chỉ bạn cách biến relay thành một bộ dao động (oscillator). Và trước *cả việc đó*, tôi nghĩ chúng ta nên xem bên trong.

## Mở nó ra

Nếu bạn là người thiếu kiên nhẫn, bạn có thể mở relay bằng những phương pháp như trong Hình 7-6 hoặc Hình 7-7. Tuy nhiên, nói chung có lẽ bạn nên dùng một dụng cụ bình thường nhất: Dao cắt hộp hoặc dao rọc giấy.

Hình 7-8 và 7-9 minh họa kỹ thuật tôi thích dùng. Bạn dùng dao rọc giấy vát các cạnh của vỏ nhựa, vát cho đến khi thấy một khe hở mảnh như sợi tóc (hair-thin). Đừng đi xa hơn; các bộ phận bên trong rất, rất gần lưỡi dao của bạn. Giờ hãy bật nắp lên. Lặp lại quy trình này với các cạnh còn lại của vỏ, và nếu bạn thực sự cẩn thận, relay sẽ lộ ra nhưng vẫn hoạt động khi bạn cấp điện cho coil.

![](images/fig134.png)

*Hình 7-6. Phương án 1 để mở relay (có lẽ không nên dùng).*

![](images/fig135.png)

*Hình 7-7. Phương án 2 để mở relay (chắc chắn không nên dùng).*

![](images/fig136.png)

*Hình 7-8. Vát các cạnh hộp nhựa của relay là bước đầu tiên để mở nó. Luôn cắt hướng ra xa bạn và hướng xuống mặt bàn làm việc.*

![](images/fig137.png)

*Hình 7-9. Sau khi vát các cạnh, bạn sẽ có thể cạy mở một phần của vỏ.*

Quy trình này an toàn nhất nếu bạn có thể giữ relay bằng kẹp hoặc ê tô trong khi làm. Luôn giữ ngón tay càng xa lưỡi dao càng tốt, và luôn cắt hướng xuống.

![](images/fig138.png)

*Hình 7-10. Các bộ phận của relay. Xem chi tiết trong bài.*

![](images/fig139.png)

*Hình 7-11. Bên trong một small signal relay.*

## Bên trong có gì?

Hình 7-10 cho thấy hình đơn giản hoá các bộ phận trong một relay điển hình. Coil, A, hút một cần gạt, B. Một phần nối dài bằng nhựa, C, đẩy ra ngoài vào các lá kim loại đàn hồi và di chuyển các cực của relay, D, giữa các tiếp điểm.

Bạn có thể so sánh sơ đồ với một relay thật mà tôi đã mở ra, trong Hình 7-11. Nó đang đứng trên một tấm lót chia thành các ô vuông one-inch.

Nhiều cỡ relay được cho với vỏ đã tháo trong Hình 7-12. Tất cả đều tình cờ được thiết kế cho 12 volt DC. Relay ô tô ở ngoài cùng bên trái đơn giản nhất và dễ hiểu nhất, vì những người thiết kế nó không phải lo nhiều về kích thước. Có khá nhiều chỗ bên trong thân xe cho các relay mỗi cạnh dài một inch.

Relay nhỏ hơn được thiết kế khéo léo hơn, phức tạp hơn và khó tìm hiểu hơn. Thường, nhưng không phải luôn luôn, relay nhỏ hơn được thiết kế để chuyển mạch dòng điện nhỏ hơn relay lớn.

![](images/fig140.png)

*Hình 7-12. Nhiều relay 12VDC.*

## Thuật ngữ về relay

*Điện áp coil* (Coil voltage) là điện áp lý tưởng mà relay muốn nhận khi bạn cấp điện cho nó.

*Điện áp hút* (Set voltage) là mức tối thiểu chưa lý tưởng (less-than-ideal) mà coil cần để đóng switch. Trong thực tế, relay có lẽ vẫn hoạt động với điện áp thấp hơn cả điện áp hút, nhưng chức năng của nó sẽ không được đảm bảo.

*Dòng điện hoạt động* (Operating current) là mức tiêu thụ điện của coil, thường tính bằng milliamp, khi relay được cấp điện. Đôi khi công suất được biểu thị bằng milliwatt.

*Switching capacity* là lượng dòng điện tối đa mà các tiếp điểm bên trong relay có thể chuyển mạch mà không bị hỏng. Thường con số này dành cho tải điện trở (resistive load), nghĩa là một thiết bị thụ động như bóng đèn sợi đốt kiểu cũ (old-school). Hãy nhớ rằng một tải như motor hút một dòng khởi động ban đầu, thường gấp đôi dòng điện nó tiêu thụ sau khi đã chạy.
