# Thí nghiệm 20: Bộ mở khoá

Giả sử bạn muốn ngăn người khác dùng máy tính của mình. Tôi có thể nghĩ ra hai cách để làm việc này: dùng phần mềm, hoặc dùng phần cứng.

Phần mềm sẽ là một loại chương trình khởi động chặn trình tự boot bình thường và yêu cầu mật khẩu, có thể an toàn hơn một chút so với tính năng bảo vệ bằng mật khẩu chuẩn của hệ điều hành Windows và Mac.

Tuy nhiên, cá nhân tôi nghĩ làm bằng phần cứng thú vị hơn (và phù hợp hơn với cuốn sách này). Điều tôi hình dung là một bàn phím số yêu cầu người dùng nhập một tổ hợp bí mật trước khi máy tính có thể được bật.

Tôi sẽ gọi thiết bị này là “Unlocker” (Bộ mở khoá), dù nó thực ra không chứa khoá nào. Ý tưởng của nó là đi tắt qua nút “start” mà bạn thường dùng khi bật máy tính.

## Cẩn thận: Hãy cân nhắc kỹ việc này!

Câu hỏi lớn là liệu dự án này có phải ý hay không. Để triển khai Unlocker cho máy tính, bạn sẽ phải mở nó ra, cắt một sợi dây, và gắn dây của riêng bạn vào.

Bạn sẽ không đụng đến bo mạch nào, và bạn chỉ làm việc với nút “start”, vốn dùng điện áp thấp. Dù vậy, cụm từ “làm mất hiệu lực bảo hành” vẫn xuất hiện trong đầu.

Có lẽ bạn chỉ nên lắp mạch này trên breadboard, để mô phỏng việc mở khoá một máy tính. Rồi hãy quyết định có muốn đi xa hơn không.

Bạn luôn có thể áp dụng nó cho một thiết bị khác— như mạch báo động đột nhập từ Thí nghiệm 17. Đó có thể là ý hay hơn.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9V, có lẽ là pin trong trường hợp này.

- LED đỏ thông dụng (1).

- Voltage regulator LM7805 (1).

- Chip logic 74HC08 quad 2-input AND (2).

- Chip 555 timer (1).

- Relay DPDT 9VDC (1).

- Resistor: 470 (1), 10K (9), 100K (1).

- Capacitor: 0.01µF (1), 0.1µF (1), 0.47µF (2), 10µF (1).

- Tactile switch (9).

- Transistor 2N3904 (1).

## Hệ thống mật mã

Trước tiên tôi muốn bạn xem xét một mã bảo mật thường hoạt động thế nào. Giả sử bạn đến thăm ai đó sống trong một khu dân cư có cổng, hoặc bạn muốn gửi vài món đồ tại một kho chứa đồ cho thuê (mini-storage). Bạn thấy mình đang nhìn một bàn phím có 10 hoặc 12 nút, và bạn phải nhập một số gồm ba hoặc bốn chữ số. Nếu nhập đúng, cổng hoặc cửa sẽ mở.

Nghe thì đơn giản—nhưng thực sự không phải vậy. Yêu cầu đầu tiên, trong một thiết bị loại này, là lưu mỗi lần ấn phím (key-press) cho đến khi toàn bộ chuỗi đã được nhập. Việc này cần một loại bộ nhớ nào đó, và dù chip nhớ cơ bản dễ kiếm, chúng cần các chip khác để hoạt động. Bạn cũng sẽ cần dịch mỗi lần ấn phím (key-press) thành một mã hoặc mẫu phù hợp để lưu vào bộ nhớ.

Và rồi, một quy trình xác minh sẽ phải so sánh các chữ số đã nhập với mã đúng, vốn cũng được lưu trong bộ nhớ. Ngay cả thế cũng chưa phải toàn bộ câu chuyện, vì hệ thống phải xử lý lỗi của người dùng. Nó nên phản ứng thế nào nếu ai đó nhập năm chữ số thay vì bốn? Nó nên bỏ qua chữ số đầu—hay chữ số cuối? Nó có nên từ chối mã hoàn toàn và bảo người đó nhập lại từ đầu? Trong trường hợp đó, nó cho phép thử bao nhiêu lần, và nó có cần một màn hình LCD nhỏ để hiển thị thông báo lỗi không?

![](images/fig385.png)

*Hình 20-1. Relay tạo một kết nối cơ học giữa coil và các tiếp điểm, nhưng không có kết nối điện.*

Có lẽ bạn thấy một dự án như thế này có xu hướng leo thang thế nào. Cho cuốn sách này, tôi cần thứ gì đó đơn giản hơn: Một mạch dễ lắp trong khoảng một giờ, dùng các cổng logic vừa trên breadboard. Đó là nhiệm vụ.

Với suy nghĩ đó, tôi đã đơn giản hoá nó một chút. Thay vì ai đó nhập một chuỗi chữ số, người đó sẽ giữ đồng thời một nhóm nút được chọn. Chip logic có thể xử lý việc đó bằng cách nhìn vào mẫu, và nếu nó đúng, có lẽ một 555 timer (như có thể bạn đã đoán) sẽ kích hoạt một relay.

Relay là cần thiết vì tôi không muốn nguồn cho mạch của mình có bất kỳ kết nối điện nào với nguồn của thiết bị khác mà bạn đang bật tắt. Relay chậm và thô kệch, nhưng chúng được thiết kế để coil chỉ có kết nối cơ học với các tiếp điểm, và không có kết nối điện. Hình 20-1 cho thấy ý tôi.

## Bao nhiêu chữ số?

Ấn nhiều nút đồng thời là một cách tiếp cận khác thường, nhưng tôi nghĩ nó có thể cung cấp đủ bảo mật nếu bạn có đủ nút. Hơn nữa nó có thể an toàn vì người ta sẽ không biết cách dùng nó. Tôi đang hình dung một kịch bản như thế này:

![](images/fig386.png)

*Hình 20-2. Số cách chọn một nhóm từ tám nút trong bài toán “n choose r”.*

Kẻ bẻ khoá hệ thống gan dạ khao khát đến mức muốn xem các tệp trên ổ cứng của bạn, hắn nghĩ hắn có thể đi tắt qua mật khẩu hệ thống của bạn bằng cách boot từ một ổ flash Unix hắn mang theo—nhưng khoan, cái gì đây? Một bàn phím số!

Hắn giả định nó được thiết kế để nhập một chuỗi chữ số, như mọi bàn phím khác. Được thôi, hắn bắt tay vào việc. Hắn thử mọi con số có ý nghĩa trong đời bạn. Hắn nhập năm sinh của bạn, ngày bạn tốt nghiệp trung học, số điện thoại của bạn, hoặc ba chữ số trên biển số xe của bạn. Và không có gì hiệu quả!

Ngay cả nếu bằng cách nào đó hắn đoán được (có lẽ nhờ đọc cuốn sách này?) rằng phải ấn nhiều phím cùng lúc, không có cách nào biết là bao nhiêu phím. Chắc chắn sẽ là hai hoặc nhiều hơn—nhưng giả sử có tám nút để chọn. Có bao nhiêu cách để ấn đồng thời một nhóm?

Đó là một câu hỏi thú vị. Trong toán học, loại bài toán này được gọi là “`n` choose `r`” (tổ hợp chập `r` của `n`), trong đó `n` là số đối tượng trong một tập, và `r` là số đối tượng bạn chọn. (Tại sao dùng chữ “r”? Tôi rất tiếc phải nói là tôi không biết.)

Bạn có thể tra công thức “`n` choose `r`” trên mạng, nơi một số trang web thậm chí sẽ tính giúp bạn. Ví dụ, giả sử tôi sẽ dùng tám nút trong thí nghiệm này. Hình 20-2 cho thấy số cách ấn một nhóm. Nếu bạn chỉ ấn hai nút, bạn có thể chọn 1 và 2, hoặc 1 và 3, hoặc 2 và 3, hoặc 2 và 4 . . . và cứ thế, và tổng cộng sẽ có 28 tổ hợp.

Bạn sẽ để ý trong bảng rằng số tổ hợp tăng rồi giảm theo kích cỡ của nhóm bạn chọn. Bạn có thấy tại sao điều này xảy ra không? Đó là vì chọn một số đối tượng cũng là quá trình không chọn (not-choosing) các đối tượng còn lại. Tức là, số tổ hợp `r` bằng với `n-r`. Nhưng bạn không đọc cuốn sách này để nghe tôi nói về toán học. Quay lại vấn đề chính:

Nếu bạn tăng giá trị `n` (số nút) lên trên tám, tổng số tổ hợp cho một nhóm tăng vọt rất nhanh. Có 252 cách chọn năm trong mười nút, và 924 cách chọn sáu trong mười hai . . . nhưng tôi giả định bạn sẽ không muốn mua và đi dây nhiều hơn tám nút, nên tôi sẽ chấp nhận dùng tám và yêu cầu người dùng ấn bốn nút trong số đó. Điều này cho phép 70 tổ hợp, không phải con số cao lắm, nhưng tôi vẫn nghĩ kế hoạch của mình cung cấp mức bảo mật hợp lý, xét đến kịch bản kẻ bẻ khoá gan dạ (intrepid-system-cracker) mà tôi đã phác thảo ở trên.

Tôi có ý tưởng cho những cách bổ sung để tăng bảo mật cho Unlocker, nhưng tôi sẽ nói đến chúng sau.

## Sơ đồ logic

Bằng cách nào đó tôi cần các cổng logic để xác minh rằng đúng bốn nút trong tám nút đã được ấn. Nhưng còn một yêu cầu bổ sung: Bốn nút còn lại phải *không* được ấn. Nếu không, ai đó có thể chỉ cần giữ cả tám nút cùng lúc, và Unlocker sẽ thấy tổ hợp đúng nằm trong số đó.

Giả sử tôi đánh số các nút từ 1 đến 8, và tổ hợp bí mật gồm các nút 1, 2, 3 và 4. Dĩ nhiên trong phiên bản cuối cùng của thiết bị bảo mật này, tôi sẽ không nhóm các nút đúng lại với nhau—tôi sẽ rải chúng theo một mẫu không trực quan. Nhưng cho mục đích demo và thử nghiệm, tôi sẽ đặt các nút 1 đến 4 cùng nhau ở đầu breadboard, và đặt các nút 5 đến 8 xa hơn bên dưới.

Giờ hãy để tôi tóm tắt điều cần xảy ra. Để hệ thống mở khoá:

*Tất cả* các nút 1, 2, 3 và 4 phải được ấn cùng nhau.

*Không* nút nào trong các nút 5, 6, 7 hoặc 8 được ấn.

![](images/fig387.png)

*Hình 20-3. Sơ đồ logic cho ba cổng AND xếp chồng.*

Tôi nên dùng linh kiện nào để làm việc này? Khi tôi viết các nút “1, 2, 3 và 4. . . .” bạn có để ý từ “và” (and) trong cụm đó không? Đúng vậy, tôi nên dùng cổng AND.

Nếu lật lại Hình 19-23, bạn sẽ thấy rằng chip 7421 nào cũng chứa một cổng AND 4-input (thực ra, một cặp). Một trong các cổng đó sẽ lý tưởng cho mục đích của tôi, nhưng tôi không muốn độc giả mua nhiều linh kiện hơn mức cần thiết. Tôi đã dùng một AND 2-input trong thí nghiệm trước, nên có lẽ tôi có thể dùng lại chip đó bằng cách nào đó. Nó thực ra chứa bốn AND 2-input, nên hẳn phải có cách để tôi kết hợp chúng, để xử lý bốn input.

Quả thật là có, và Hình 20-3 cho thấy cách làm. Nó cho thấy nhiều kiểu input từ nút, và tôi để bạn tự xem xét mọi tổ hợp khác, nếu muốn.

![](images/fig388.png)

*Hình 20-4. Sơ đồ đi dây cho ba cổng AND xếp chồng.*

Hãy nhớ từ Hình 19-16 rằng mỗi cổng AND có một output bình thường ở mức logic-low, và cách duy nhất để làm nó lên high là cả hai input đều high. Sau khi xem xét Hình 20-3, tôi nghĩ bạn sẽ đồng ý rằng để tạo output logic-high ở dưới cùng, *mọi* input ở trên cùng phải high. Vậy, nếu các nút 1, 2, 3 và 4 cấp điện áp dương vào các input ở tầng trên cùng của các cổng, output ở dưới cùng sẽ chỉ dương nếu mọi nút đều được ấn. Hình 20-4 cho thấy cách thêm các nút và pulldown resistor, với phần tóm tắt ở dưới cùng.

Nhân tiện, với các input của cổng AND thứ ba, không cần pulldown resistor, vì output từ các cổng phía trên nó luôn ở logic-high hoặc logic-low, và chúng không bao giờ thả nổi.

![](images/fig389.png)

*Hình 20-5. Sơ đồ logic cho ba cổng OR xếp chồng.*

- Bạn luôn có thể thêm cổng logic vào một chuỗi mà không cần dùng pullup hay pulldown resistor.

Giờ, còn các nút *không* được ấn thì sao? Nghe như thể tôi cần thứ ngược lại với cổng AND. Đó sẽ là cổng OR? Hay cổng NAND? Hay cái gì?

Chà, bạn có thể dùng một chồng cổng OR, như trong Hình 20-5. Output từ mỗi OR ở mức logic-low nếu cả hai input của nó đều logic-low. Nếu một trong hai input lên high (hoặc cả hai), output OR lên high. Nếu tôi nối các pushbutton với nguồn dương, ấn bất kỳ nút nào cũng sẽ làm output OR lên dương, và đây có thể là tín hiệu cho thấy người đang cố mở khoá mạch đã ấn sai nút.

![](images/fig390.png)

*Hình 20-6. AND các nút không được ấn.*

Thực ra khi tôi thiết kế Unlocker, trực giác bảo tôi dùng cổng OR, vì như tôi đã viết ở trên, “Không nút nào trong các nút 5, 6, 7 hoặc 8 được ấn,” và có một chữ “hoặc” (or) trong câu đó.

Không nghi ngờ gì, dùng OR sẽ hoạt động, chỉ có điều—tôi sẽ dùng output thế nào?

Chồng cổng AND của tôi sẽ cho output *high* nếu các nút *đúng* được ấn. Chồng cổng OR sẽ cho output *high* nếu một hoặc nhiều nút *sai* được ấn. Nhưng tôi sẽ kết hợp các yếu tố này thế nào? Tôi sẽ cần một mạch nói rằng, “Nếu các cổng AND cho output high, cứ mở khoá, trừ khi các cổng OR cho output high, trong trường hợp đó, đừng.”

![](images/fig391.png)

*Hình 20-7. AND tất cả các nút.*

Hừm. Tôi không thấy cách xử lý việc này dễ dàng. Nhưng rồi tôi nảy ra một ý: Đảo ngược các điện áp! Nhóm nút “không được ấn” có thể được xử lý qua một chồng cổng AND khác, nếu các điện áp được đảo ngược.

Hãy nhìn Hình 20-6. Các pullup resistor giữ mọi input của các cổng AND ở mức high, nên output ở dưới cùng sẽ high—trừ khi một nút ở trên cùng được ấn. Việc đó sẽ khiến output xuống low. Xem lại Hình 20-3 nếu bạn cần làm rõ.

Bạn có thấy tại sao phương án mới của tôi là một cải tiến lớn không? Giờ tôi có hai chồng cổng, một chồng có output *high* khi các nút *đúng* được ấn, và chồng kia có output *high* chừng nào các nút *sai* *không* được ấn. Khi chồng thứ nhất high, và chồng thứ hai high, thì có thể mở khoá hệ thống.

Bạn có để ý lại từ “và” (and) trong câu vừa rồi không? Tôi có thể dùng thêm một cổng AND để nối cả hai chồng lại với nhau, và output high ở dưới cùng nghĩa là, “được phép mở khoá.” Hình 20-7 cho thấy ý tôi. Một cổng AND bổ sung nối với Reset Pin của một 555 timer, và như tôi chắc bạn còn nhớ, khi Reset pin lên high, nó cho phép timer hoạt động.

Lúc này người dùng Unlocker ấn thêm một nút nữa, mà tôi gọi là “nút Go.” Việc này khiến timer tạo ra một xung, sẽ cấp điện cho relay. Dĩ nhiên, đây là một schematic đơn giản hoá: Tôi chưa vẽ resistor và capacitor sẽ điều khiển độ dài xung từ timer.

Tôi thực sự ngạc nhiên khi nhận ra mạch này có thể được lắp chỉ bằng bảy cổng AND và không cần logic nào khác. Đôi khi một dự án có thể đơn giản hơn bạn tưởng.

## Unlocker trên breadboard

Giờ tôi chỉ cần xếp mọi linh kiện lên một breadboard. Việc này luôn phiền phức khi có nhiều tactile switch, vì chúng có xu hướng chiếm quá nhiều chỗ, và bạn phải cẩn thận để các chân output của chúng đều nằm ở các hàng lỗ riêng biệt trên board. Tôi đã cố giữ bố trí đơn giản, trong Hình 20-8.

Ở trang sau, bạn sẽ thấy thêm hai phiên bản của mạch: chỉ có linh kiện (Components-only), trong Hình 20-9, và schematic trong Hình 20-10.

![](images/fig392.png)

*Hình 20-8. Mạch Unlocker hoàn chỉnh.*

![](images/fig393.png)

*Hình 20-9 (trái). Phiên bản chỉ có linh kiện (Components-only) của Unlocker.*

![](images/fig394.png)

*Hình 20-10 (trên). Schematic của Unlocker.*

Hãy để ý rằng tôi đã thêm một transistor để điều khiển relay. Đó là vì tôi giả định bạn không muốn mua một relay 5V mới chỉ cho mạch này, và bạn đã có sẵn một relay 9V còn lại từ Thí nghiệm 7. Một transistor có thể lấy output 5V từ 555 timer và dùng nó để chuyển mạch 9V cho relay. (Dĩ nhiên, nếu bạn tình cờ có relay 5V, bạn có thể bỏ transistor và đấu coil relay giữa output 555 và ground.)

Để thử mạch, có thể bạn muốn thêm một đèn báo LED và một resistor nối tiếp giữa output của 555 timer và negative ground, thay cho “External device.”

Giờ hãy ấn mọi nút từ 1 đến 4 và không ấn nút nào từ 5 đến 8. Việc đó gửi một tín hiệu high tới Reset Pin của 555 timer, để khi bạn ấn nút Go, timer sẽ phản hồi. Nếu bạn không ấn đủ bốn nút trên, hoặc nếu bạn ấn bất kỳ nút nào trong bốn nút dưới, tín hiệu “unlock” sẽ không được tạo ra.

Resistor 100K và capacitor 10µF gắn với 555 timer sẽ cấp một xung three-second, đủ những gì bạn cần nếu định dùng mạch này với nút “on” của máy tính. Nếu bạn định dùng nó cho thiết bị khác, có thể bạn muốn đấu dây lại timer ở chế độ bistable, để output của nó tiếp tục chừng nào Unlocker còn được cấp nguồn.

Hãy cẩn thận giữ nguồn 9V tách biệt với nguồn 5V đến từ voltage regulator. Tôi có thể đảm bảo rằng chip logic 5V sẽ không thích nếu bạn cố cấp nguồn 9V cho chúng. Tuy nhiên, đồng thời, nguồn 9V của bạn phải dùng chung negative ground với nguồn 5V—nếu không, transistor sẽ không hoạt động. Điều bạn có thể làm là chạy một dây dài từ input 9VDC ở đầu board, xuống tận đầu phải của coil relay mà tôi đã ghi nhãn phù hợp.

Có thể bạn để ý rằng tôi đã thêm một diode bên dưới coil relay, quay ngược chiều dòng điện quy ước. Nó đôi khi được gọi là *freewheeling diode* (diode dập). Khi dòng điện được cấp vào một coil rồi bị ngắt, điều này gây ra một đợt tăng vọt ngắn từ năng lượng tích trữ trong coil, và nó có thể làm hỏng các linh kiện như transistor đang chuyển mạch relay trong mạch này. Diode chặn dòng điện thuận, nhưng cho phép đợt tăng vọt ngược đi qua nó thay vì đập vào transistor.

- Khi các linh kiện điện tử nhạy cảm dùng chung mạch với một thiết bị chứa coil, freewheeling diode là một biện pháp phòng ngừa cần thiết.

## Giao tiếp với máy tính

Nếu bạn thực sự muốn dùng Unlocker trên máy tính để bàn, hãy tự chịu rủi ro. Tôi không khuyên làm vậy, nhưng đây là cách làm.

Trước tiên, hãy chắc chắn bạn đã đấu dây mạch khoá số đúng. Một lỗi đi dây duy nhất có thể khiến mạch cấp 9VDC qua các tiếp điểm left-hand của relay thay vì chỉ đơn thuần đóng một switch. Điều này quan trọng!

Giờ hãy xem xét máy tính của bạn bình thường hoạt động thế nào khi bạn muốn bật nó.

Máy tính đời cũ từng có một switch lớn ở mặt sau, gắn với chiếc hộp kim loại nặng bên trong máy tính, thứ biến đổi điện lưới thành các điện áp DC đã ổn áp mà máy tính cần. Máy tính hiện đại không được thiết kế như vậy; bạn để máy tính cắm điện, và bạn chạm vào một nút nhỏ trên thùng máy (nếu là máy Windows) hoặc bàn phím (nếu là máy Mac), nút này được nối bằng một dây bên trong tới bo mạch chủ.

Điều này lý tưởng theo quan điểm của chúng ta, vì ta không phải đụng đến điện áp cao. Bên trong máy tính, đừng hề nghĩ đến việc mở chiếc hộp kim loại có gắn quạt, chứa bộ nguồn máy tính. Chỉ cần tìm sợi dây (thường chứa hai dây dẫn, trên máy Windows) chạy từ nút “power up” tới bo mạch chủ.

Trước tiên, *hãy chắc chắn máy tính đã được rút phích*. Thứ hai, hãy tự nối đất nếu có thể. Giờ tìm sợi dây. Rất cẩn thận cắt chỉ một trong hai dây dẫn trong sợi dây. Giờ cắm điện máy tính và thử dùng nút “power up”. Nếu không có gì xảy ra, có lẽ bạn đã cắt đúng dây. (Ngay cả nếu bạn cắt sai dây, nó vẫn ngăn máy tính khởi động, đúng như điều bạn muốn, nên bạn vẫn có thể dùng nó.)

Hãy nhớ, bạn sẽ không đưa bất kỳ điện áp nào vào sợi dây này. Bạn chỉ dùng relay như một switch để nối lại dây dẫn bạn đã cắt. Bạn sẽ không gặp vấn đề gì nếu giữ thái độ bình tĩnh, điềm đạm, làm việc có phương pháp, và tìm đúng sợi dây duy nhất khởi động mọi thứ.

Sau khi tìm thấy sợi dây và cắt chỉ một dây dẫn của nó, hãy để máy tính rút phích trong các bước tiếp theo.

Tuốt lớp cách điện ở hai đầu dây bạn đã cắt, và hàn thêm một đoạn dây two-conductor, như trong Hình 20-11, với ống heat-shrink để bảo vệ các mối hàn.

![](images/fig395.png)

*Hình 20-11. Nếu bạn định thêm một switch vào máy tính, đây có thể là cách bạn làm.*

Chạy đoạn dây mới tới relay, đảm bảo bạn gắn nó vào cặp tiếp điểm đóng lại khi relay được Unlocker cấp điện. Bạn không muốn mắc lỗi mở khoá máy tính khi bạn nghĩ mình đang khoá nó.

Cắm điện máy tính, và ấn nút “start” của máy tính. Nếu không có gì xảy ra, vậy là tốt! Giờ ấn tổ hợp bí mật trên bàn phím và thử nút “start” lần nữa trong ba giây relay đang đóng. Relay mắc nối tiếp với nút trên máy tính, nên cả hai đều phải đóng thì nút mới hoạt động.

## Lắp đặt

Sau khi đã thử mạch, việc duy nhất còn lại là lắp đặt cố định. Chỉ cần nhớ tháo hẳn vỏ ra khỏi phần còn lại của máy tính nếu bạn đang tính làm điều gì đó theo kiểu như trong Hình 20-12.

## Cải tiến

Tôi đã làm dự án này đơn giản nhất có thể, nghĩa là tôi có thể nghĩ ra rất nhiều cải tiến để làm nó phức tạp hơn.

**Thêm nút . Giả sử tổ hợp bí mật của bạn**

gồm việc ấn một nửa tổng số nút, số tổ hợp sẽ tăng gấp đôi, xấp xỉ, với mỗi nút thêm vào. Dĩ nhiên, bạn sẽ phải mua thêm vài chip AND để xử lý các nút thêm—hay không cần?

**Thêm nút giả . Bạn có thể dùng các nút không**

nối với gì cả. Điều này vẫn sẽ làm tăng số tổ hợp khả dĩ, dù bạn sẽ không thể kiểm tra xem các nút mới có không bị ấn hay không.

**Thêm bộ đếm thất bại . Bạn có thể dùng một chip counter để**

đếm số lần nhập mật khẩu không thành công, và khoá các lần thử tiếp theo trong một khoảng thời gian. Để làm việc này, bạn sẽ thêm một decade counter có *decoded output* (output đã giải mã), nghĩa là nó có 10 chân output lên logic-high lần lượt từng chân một (one-at-a-time). Khi chân thứ ba hoặc thứ tư lên high, nó có thể kích một timer tạo xung 30-minute. Bạn sẽ đấu dây lại mạch sao cho thay vì cấp nguồn cho nút Go từ bus âm, bạn cấp nguồn cho nó từ output của timer dài hạn (long-term) mới. Khi output timer lên high, nút ngừng hoạt động. Phần khó duy nhất là tìm cách reset counter về không. Có lẽ bạn có thể thêm một coupling capacitor giữa output của timer dài hạn (long-term) và reset pin của counter, nhưng điều này sẽ tuỳ vào việc counter được reset bởi chuyển trạng thái low-to-high hay high-to-low.

**Mua một bàn phím . Trong ấn bản đầu tiên của cuốn sách này, tôi đã gợi ý**

dùng một bàn phím số cho dự án này. Một số người thấy bàn phím quá đắt, và số khác gặp khó khăn khi tìm đúng loại bàn phím. Đó vẫn là một khả năng, miễn là bạn sẵn lòng tìm mua kỹ, và bạn mua loại bàn phím mà mỗi phím đóng cặp tiếp điểm riêng của nó. Nếu bạn mua bàn phím loại *matrix encoded* (mã hoá ma trận), nó thực sự dành cho microcontroller, và sẽ không tương thích với các cổng AND của bạn.

![](images/fig396.png)

*Hình 20-12. Một phương án lắp bàn phím (không nhất thiết được khuyên dùng).*

**Bảo vệ máy tính . Để dự án này an toàn hơn,**

bạn có thể thêm vít chống tháo (tamper-proof) vào vỏ máy. Đương nhiên, bạn cũng sẽ cần dụng cụ đặc biệt vừa với loại vít đó, để bạn có thể lắp chúng (hoặc tháo chúng ra, nếu hệ thống bảo mật của bạn trục trặc vì lý do nào đó).

**Cho phép cập nhật mã . Một cải tiến khác sẽ là một**

cách để dễ dàng thay đổi mã bí mật nếu bạn thấy cần. Việc này sẽ khó nếu bạn làm phiên bản hàn của mạch, nhưng bạn có thể lắp header để cho phép hoán đổi các dây. Bạn cũng có thể cân nhắc thêm *DIP switch* (dual-inline-pin switches . . . bạn có thể tìm thuật ngữ này trên mạng, và xem bạn tìm được gì).

![](images/fig397.png)

*Hình 20-13. Một hệ thống nung chảy/tự huỷ (meltdown/self-destruct) cung cấp sự bảo vệ toàn diện.*

**Bảo mật huỷ diệt . Với những ai hoàn toàn, tuyệt**

đối, triệt để hoang tưởng, bạn có thể bố trí sao cho việc nhập sai mã sẽ lật một relay dòng lớn (high-amperage) thứ hai cấp một lượng quá tải điện khổng lồ, làm chảy CPU và gửi một xung lớn qua một coil từ kẹp vào ổ cứng, ngay lập tức biến dữ liệu thành rác.

Không nghi ngờ gì: Phá hỏng phần cứng có những lợi thế lớn so với việc cố bảo vệ dữ liệu bằng phần mềm. Nó nhanh hơn, khó ngăn chặn, và có xu hướng vĩnh viễn. Vậy, khi Hiệp hội Công nghiệp Ghi âm Hoa Kỳ (Record Industry Association of America) đến nhà bạn và yêu cầu bật máy tính để họ tìm kiếm việc chia sẻ tệp bất hợp pháp, chỉ cần “vô tình” đưa họ một mã mở khoá sai, ngồi lại, và chờ mùi hăng của lớp cách điện đang chảy—hoặc một chùm tia gamma, nếu bạn chọn phương án hạt nhân (xem Hình 20-13).

Ở mức độ thực tế hơn, không hệ thống nào an toàn tuyệt đối. Giá trị của một thiết bị khoá phần cứng là nếu ai đó vượt qua được nó (ví dụ, bằng cách tìm ra cách tháo vít chống tháo (tamper-proof) của bạn, hoặc đơn giản là xé bàn phím ra khỏi vỏ máy bằng kéo cắt kim loại), ít nhất bạn sẽ biết rằng có chuyện đã xảy ra—nhất là nếu bạn chấm vài giọt sơn nhỏ lên các vít để cho thấy chúng đã bị động vào. Ngược lại, nếu bạn dùng phần mềm bảo vệ bằng mật khẩu và ai đó vượt qua được nó, có thể bạn sẽ không bao giờ biết hệ thống của mình đã bị xâm phạm.

Các biện pháp bảo mật máy tính là vậy. Thí nghiệm tiếp theo sẽ thực tế hơn một chút.
