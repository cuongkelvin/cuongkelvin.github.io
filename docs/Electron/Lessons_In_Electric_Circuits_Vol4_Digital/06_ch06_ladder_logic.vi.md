# Chương 6: LADDER LOGIC

## 6.1 Sơ đồ ”ladder”

Sơ đồ ladder (ladder diagram) là loại sơ đồ mạch chuyên biệt thường được dùng để mô tả tài liệu cho các hệ thống logic điều khiển công nghiệp. Chúng được gọi là sơ đồ ”ladder” (”cái thang”) vì trông giống một cái thang, với hai thanh dọc (nguồn cấp) và số ”bậc thang” (”rungs”), tức các đường nằm ngang, bằng số mạch điều khiển cần biểu diễn. Nếu ta muốn vẽ một sơ đồ ladder đơn giản cho thấy một bóng đèn được điều khiển bằng một switch tay, nó sẽ trông như thế này:

![](images/p144_1.png)

Các ký hiệu ”L<sub>1</sub>” và ”L<sub>2</sub>” chỉ hai cực của một nguồn 120 VAC, trừ khi có ghi chú khác. L<sub>1</sub> là dây ”nóng” (”hot”), và L<sub>2</sub> là dây ”trung tính” (”neutral”) được nối đất. Các ký hiệu này chẳng liên quan gì đến inductor, cứ như là để gây nhầm lẫn vậy. Biến áp hay máy phát thực sự cấp power cho mạch này được lược bỏ cho đơn giản. Trên thực tế, mạch trông giống như thế này:

![](images/p145_1.png)

Thông thường trong các mạch logic relay công nghiệp, nhưng không phải luôn luôn, điện áp hoạt động cho các tiếp điểm switch và cuộn dây relay sẽ là 120 volt AC. Các hệ thống AC điện áp thấp hơn và thậm chí DC đôi khi cũng được xây dựng và mô tả tài liệu theo sơ đồ ”ladder”:

![](images/p145_2.png)

Chừng nào các tiếp điểm switch và cuộn dây relay đều có định mức phù hợp, thì thực sự không quan trọng chọn mức điện áp nào để hệ thống hoạt động.

Hãy để ý số ”1” trên dây giữa switch và bóng đèn. Trong thực tế, dây đó sẽ được đánh nhãn bằng số đó, dùng ống co nhiệt (heat-shrink) hoặc nhãn dán, ở bất cứ chỗ nào thuận tiện để nhận dạng. Các dây dẫn tới switch sẽ lần lượt được đánh nhãn ”L<sub>1</sub>” và ”1”. Các dây dẫn tới bóng đèn sẽ lần lượt được đánh nhãn ”1” và ”L<sub>2</sub>”. Các số dây này làm cho việc lắp ráp và bảo trì rất dễ dàng. Mỗi dây dẫn có số dây riêng, duy nhất trong hệ thống điều khiển mà nó được dùng. Số dây không thay đổi tại bất kỳ chỗ nối hay node nào, kể cả khi kích thước, màu sắc hay chiều dài dây thay đổi khi đi vào hoặc ra khỏi một điểm kết nối. Tất nhiên, nên giữ màu dây nhất quán, nhưng điều này không phải lúc nào cũng thực tế. Điều quan trọng là bất kỳ điểm nào liên tục về điện (electrically continuous) trong một mạch điều khiển cũng có cùng số dây. Lấy ví dụ phần mạch này, với dây #25 là một điểm duy nhất liên tục về điện, đi tới nhiều thiết bị khác nhau:

![](images/p146_1.png)

Trong sơ đồ ladder, thiết bị tải (bóng đèn, cuộn dây relay, cuộn solenoid, v.v.) hầu như luôn được vẽ ở phía bên phải (right-hand) của bậc thang. Mặc dù về mặt điện, vị trí cuộn dây relay trong bậc thang không quan trọng, nhưng đầu nào của nguồn cấp cho ladder được nối đất thì *lại* quan trọng để hoạt động tin cậy.

Chẳng hạn, hãy xem mạch này:

![](images/p146_2.png)

Ở đây, bóng đèn (tải) nằm ở phía bên phải (right-hand) của bậc thang, và kết nối đất của nguồn power cũng vậy. Đây không phải tình cờ hay trùng hợp; thay vào đó, nó là một yếu tố có chủ đích của thực hành thiết kế tốt. Giả sử dây #1 vô tình chạm đất, lớp cách điện của dây đó bị cọ mòn khiến dây dẫn trần chạm vào ống luồn dây kim loại được nối đất. Mạch của ta giờ sẽ hoạt động như thế này:

![](images/p147_1.png)

Khi cả hai phía của bóng đèn đều nối đất, bóng đèn sẽ bị ”nối tắt” và không thể nhận power để sáng. Nếu switch đóng, sẽ có ngắn mạch (short-circuit), làm cháy cầu chì ngay lập tức.

Tuy nhiên, hãy xét điều gì sẽ xảy ra với mạch khi có cùng sự cố đó (dây #1 chạm đất), chỉ khác lần này ta đổi chỗ switch và cầu chì (L<sub>2</sub> vẫn nối đất):

![](images/p147_2.png)

Lần này, việc dây #1 vô tình chạm đất sẽ buộc power đi tới bóng đèn trong khi switch không còn tác dụng. Một hệ thống làm cháy cầu chì khi có sự cố chạm đất an toàn hơn nhiều so với một hệ thống cấp điện mất kiểm soát cho bóng đèn, relay hay solenoid khi có cùng sự cố đó. Vì lý do này, (các) tải phải luôn được đặt gần dây dẫn power nối đất nhất trong sơ đồ ladder.

- **ÔN TẬP:**
- Sơ đồ ladder (đôi khi được gọi là ”ladder logic”) là một loại ký pháp và ký hiệu điện thường được dùng để minh hoạ cách các switch và relay cơ điện được nối với nhau.
- Hai đường thẳng đứng được gọi là ”rail” (thanh) và được nối vào hai cực đối nhau của một nguồn cấp, thường là 120 volt AC. L<sub>1</sub> chỉ dây AC ”nóng” và L<sub>2</sub> chỉ dây dẫn ”trung tính” (nối đất).
- Các đường nằm ngang trong sơ đồ ladder được gọi là ”rung” (bậc thang), mỗi bậc biểu diễn một nhánh mạch song song riêng giữa hai cực của nguồn cấp.
- Thông thường, dây trong hệ thống điều khiển được đánh dấu bằng số và/hoặc chữ để nhận dạng. Quy tắc là: mọi điểm được nối cố định với nhau (chung về điện) phải mang cùng một nhãn.

## 6.2 Chức năng logic digital

Ta có thể xây dựng các chức năng logic đơn giản cho mạch bóng đèn giả định của ta, dùng nhiều tiếp điểm, và mô tả tài liệu cho các mạch này khá dễ dàng và dễ hiểu bằng các bậc thang bổ sung vào ”ladder” ban đầu. Nếu ta dùng ký hiệu nhị phân chuẩn cho trạng thái của các switch và bóng đèn (0 cho không bị tác động hay mất điện (de-energized); 1 cho bị tác động hay có điện), có thể lập một bảng chân trị để cho thấy logic hoạt động thế nào:

![](images/p148_1.png)

Bây giờ, bóng đèn sẽ sáng nếu tiếp điểm A hoặc tiếp điểm B bị tác động, vì tất cả những gì cần để bóng đèn được cấp điện là có ít nhất một đường cho dòng điện từ dây L<sub>1</sub> tới dây 1. Thứ ta có là một chức năng logic OR đơn giản, được triển khai chỉ bằng tiếp điểm và một bóng đèn.

Ta có thể mô phỏng chức năng logic AND bằng cách nối hai tiếp điểm nối tiếp thay vì song song:

![](images/p149_1.png)

Bây giờ, bóng đèn chỉ có điện nếu tiếp điểm A *và* tiếp điểm B cùng lúc bị tác động. Có đường cho dòng điện từ dây L<sub>1</sub> tới bóng đèn (dây 2) khi và chỉ khi *cả hai* tiếp điểm switch đều đóng.

Phép đảo logic, hay chức năng NOT, có thể được thực hiện trên một đầu vào tiếp điểm đơn giản bằng cách dùng tiếp điểm thường đóng (normally-closed) thay vì tiếp điểm thường hở (normally-open):

![](images/p149_2.png)

Bây giờ, bóng đèn có điện nếu tiếp điểm *không* bị tác động, và mất điện (de-energizes) khi tiếp điểm *bị* tác động.

Nếu ta lấy chức năng OR và đảo từng ”đầu vào” bằng cách dùng tiếp điểm thường đóng (normally-closed), ta sẽ được chức năng NAND. Trong một nhánh toán học đặc biệt gọi là *đại số Boole* (*Boolean algebra*), hiệu ứng thay đổi bản chất chức năng cổng khi đảo các tín hiệu đầu vào này được mô tả bởi *Định lý DeMorgan*, một chủ đề sẽ được tìm hiểu chi tiết hơn trong một chương sau.

![](images/p150_1.png)

Bóng đèn sẽ có điện nếu *một trong hai* tiếp điểm không bị tác động. Nó chỉ tắt nếu *cả hai* tiếp điểm cùng lúc bị tác động.

Tương tự, nếu ta lấy chức năng AND và đảo từng ”đầu vào” bằng cách dùng tiếp điểm thường đóng (normally-closed), ta sẽ được chức năng NOR:

![](images/p150_2.png)

Một khuôn mẫu nhanh chóng lộ ra khi so sánh các mạch ladder với các mạch cổng logic tương ứng:

- Tiếp điểm song song tương đương với cổng OR.
- Tiếp điểm nối tiếp tương đương với cổng AND.
- Tiếp điểm thường đóng (Normally-closed) tương đương với cổng NOT (bộ đảo).

Ta cũng có thể xây dựng các chức năng logic tổ hợp bằng cách nhóm các tiếp điểm theo cách bố trí nối tiếp-song song (series-parallel). Trong ví dụ sau, ta có một chức năng Exclusive-OR được xây dựng từ tổ hợp các cổng AND, OR và bộ đảo (NOT):

![](images/p151_1.png)

Bậc thang trên cùng (tiếp điểm NC A nối tiếp với tiếp điểm NO B) tương đương với tổ hợp cổng NOT/AND phía trên. Bậc thang dưới cùng (tiếp điểm NO A nối tiếp với tiếp điểm NC B) tương đương với tổ hợp cổng NOT/AND phía dưới. Kết nối song song giữa hai bậc thang tại dây số 2 tạo thành tương đương của cổng OR, khi cho phép bậc 1 *hoặc* bậc 2 cấp điện cho bóng đèn.

Để tạo chức năng Exclusive-OR, ta đã phải dùng hai tiếp điểm cho mỗi đầu vào: một cho đầu vào trực tiếp và một cho đầu vào ”đảo”. Hai tiếp điểm ”A” được tác động vật lý bởi cùng một cơ cấu, hai tiếp điểm ”B” cũng vậy. Mối liên hệ chung giữa các tiếp điểm được biểu thị bằng nhãn của tiếp điểm. Không có giới hạn nào về số tiếp điểm trên mỗi switch có thể được biểu diễn trong sơ đồ ladder, vì mỗi tiếp điểm mới trên bất kỳ switch hay relay nào (thường hở (normally-open) hay thường đóng (normally-closed)) được dùng trong sơ đồ chỉ cần được đánh dấu bằng cùng nhãn.

Đôi khi, nhiều tiếp điểm trên một switch (hay relay) duy nhất được ký hiệu bằng nhãn ghép, như ”A-1” và ”A-2” thay vì hai nhãn ”A”. Điều này có thể đặc biệt hữu ích nếu bạn muốn chỉ rõ bộ tiếp điểm nào trên mỗi switch hay relay đang được dùng cho phần nào của mạch. Cho đơn giản, tôi sẽ không dùng cách đánh nhãn chi tiết như vậy trong bài này. Nếu bạn thấy một nhãn chung cho nhiều tiếp điểm, bạn biết các tiếp điểm đó đều được tác động bởi cùng một cơ cấu.

Nếu ta muốn đảo *đầu ra* của bất kỳ chức năng logic nào tạo bởi switch (switch-generated), ta phải dùng một relay có tiếp điểm thường đóng (normally-closed). Chẳng hạn, nếu ta muốn cấp điện cho một tải dựa trên giá trị nghịch đảo, hay NOT, của một tiếp điểm thường hở (normally-open), ta có thể làm thế này:

![](images/p152_1.png)

Ta sẽ gọi relay là ”control relay 1” (relay điều khiển số một), hay CR<sub>1</sub>. Khi cuộn dây của CR<sub>1</sub> (được ký hiệu bằng cặp ngoặc đơn trên bậc thang thứ nhất) được cấp điện, tiếp điểm trên bậc thang thứ hai *mở ra*, nhờ đó làm mất điện (de-energizing) bóng đèn. Từ switch A tới cuộn dây của CR<sub>1</sub>, chức năng logic là không đảo. Tiếp điểm thường đóng (normally-closed) được tác động bởi cuộn dây relay CR<sub>1</sub> cung cấp chức năng đảo logic để điều khiển bóng đèn ngược với trạng thái tác động của switch.

Áp dụng chiến lược đảo này cho một trong các chức năng có đầu vào đảo (inverted-input) đã tạo trước đây, như OR thành NAND (OR-to-NAND), ta có thể đảo đầu ra bằng một relay để tạo một chức năng không đảo:

![](images/p153_1.png)

Từ các switch tới cuộn dây của CR<sub>1</sub>, chức năng logic là chức năng của cổng NAND. Tiếp điểm thường đóng (normally-closed) của CR<sub>1</sub> cung cấp phép đảo cuối cùng để biến chức năng NAND thành chức năng AND.

- **ÔN TẬP:**
- Tiếp điểm song song tương đương về logic với cổng OR.
- Tiếp điểm nối tiếp tương đương về logic với cổng AND.
- Tiếp điểm thường đóng (N.C.) tương đương về logic với cổng NOT.
- Phải dùng relay để đảo *đầu ra* của một chức năng cổng logic, trong khi các tiếp điểm switch thường đóng (normally-closed) đơn giản là đủ để biểu diễn *đầu vào* cổng bị đảo.

## 6.3 Mạch cho phép và mạch khoá liên động

Một ứng dụng thực tế của logic switch và relay là trong các hệ thống điều khiển mà nhiều điều kiện quy trình phải được thoả mãn trước khi một thiết bị được phép khởi động. Một ví dụ điển hình là điều khiển đầu đốt cho các lò đốt lớn. Để các đầu đốt trong một lò lớn được khởi động an toàn, hệ thống điều khiển yêu cầu ”sự cho phép” từ nhiều switch quy trình, bao gồm áp suất nhiên liệu cao và thấp, kiểm tra lưu lượng quạt gió, vị trí van gió ống khói thải, vị trí cửa thăm, v.v. Mỗi điều kiện quy trình được gọi là một *permissive* (điều kiện cho phép), và mỗi tiếp điểm switch cho phép được nối nối tiếp, để nếu bất kỳ cái nào phát hiện tình trạng không an toàn, mạch sẽ bị hở:

![](images/p154_1.png)

Nếu mọi điều kiện cho phép đều được thoả mãn, CR<sub>1</sub> sẽ có điện và đèn xanh sẽ sáng. Trong thực tế, không chỉ có một đèn xanh được cấp điện: thường thì một relay điều khiển hay solenoid van nhiên liệu sẽ được đặt trong bậc thang đó của mạch để được cấp điện khi mọi tiếp điểm cho phép đều ”tốt”: tức là đều đóng. Nếu bất kỳ điều kiện cho phép nào không được thoả mãn, chuỗi tiếp điểm switch nối tiếp sẽ bị ngắt, CR<sub>2</sub> sẽ mất điện (de-energize), và đèn đỏ sẽ sáng.

Lưu ý rằng tiếp điểm áp suất nhiên liệu cao là thường đóng (normally-closed). Đó là vì ta muốn tiếp điểm switch mở ra nếu áp suất nhiên liệu quá cao. Vì trạng thái ”bình thường” của bất kỳ switch áp suất nào là khi áp suất đặt lên nó bằng không (thấp), và ta muốn switch này mở ra khi áp suất quá mức (cao), ta phải chọn một switch đóng ở trạng thái bình thường.

Một ứng dụng thực tế khác của logic relay là trong các hệ thống điều khiển mà ta muốn bảo đảm hai sự kiện không tương thích không thể xảy ra cùng lúc. Một ví dụ là điều khiển động cơ đảo chiều, trong đó hai contactor động cơ được đi dây để đảo cực tính (hoặc thứ tự pha) cấp cho một động cơ điện, và ta không muốn contactor chạy thuận và contactor chạy ngược được cấp điện cùng lúc:

![](images/p155_1.png)

Khi contactor M<sub>1</sub> được cấp điện, 3 pha (A, B và C) được nối trực tiếp lần lượt tới các cực 1, 2 và 3 của động cơ. Tuy nhiên, khi contactor M<sub>2</sub> được cấp điện, pha A và B bị đảo, A đi tới cực 2 của động cơ và B đi tới cực 1 của động cơ. Sự đảo dây pha này làm động cơ quay theo chiều ngược lại. Hãy xem xét mạch điều khiển cho hai contactor này:

![](images/p155_2.png)

Hãy để ý tiếp điểm ”OL” thường đóng (normally-closed), là tiếp điểm quá tải nhiệt được kích hoạt bởi các phần tử ”nhiệt” mắc nối tiếp với mỗi pha của động cơ AC. Nếu các phần tử nhiệt quá nóng, tiếp điểm sẽ đổi từ trạng thái bình thường (đóng) sang hở, điều này sẽ ngăn cả hai contactor được cấp điện.

Hệ thống điều khiển này sẽ hoạt động tốt, chừng nào không ai nhấn cả hai nút cùng lúc. Nếu ai đó làm vậy, pha A và B sẽ bị ngắn mạch (short-circuited) với nhau do contactor M<sub>1</sub> đưa thẳng pha A và B tới động cơ còn contactor M<sub>2</sub> đảo chúng; pha A sẽ bị nối tắt với pha B và ngược lại. Rõ ràng, đây là một thiết kế hệ thống điều khiển tồi!

Để ngăn chuyện này xảy ra, ta có thể thiết kế mạch sao cho việc cấp điện cho contactor này ngăn việc cấp điện cho contactor kia. Điều này được gọi là *khoá liên động* (*interlocking*), và được thực hiện bằng cách dùng các tiếp điểm phụ trên mỗi contactor, như sau:

![](images/p156_1.png)

Bây giờ, khi M<sub>1</sub> được cấp điện, tiếp điểm phụ thường đóng (normally-closed) trên bậc thang thứ hai sẽ hở, nhờ đó ngăn M<sub>2</sub> được cấp điện, kể cả khi nút nhấn ”Reverse” (Chạy ngược) bị tác động. Tương tự, việc cấp điện cho M<sub>1</sub> bị ngăn khi M<sub>2</sub> đang có điện. Cũng hãy để ý cách các số dây bổ sung (4 và 5) đã được thêm vào để phản ánh những thay đổi đi dây.

Cần lưu ý rằng đây không phải cách duy nhất để khoá liên động các contactor nhằm ngăn tình trạng ngắn mạch (short-circuit). Một số contactor có tuỳ chọn khoá liên động *cơ khí*: một cần gạt nối phần ứng của hai contactor với nhau để chúng bị ngăn về mặt vật lý không thể đóng cùng lúc. Để an toàn hơn, vẫn có thể dùng khoá liên động điện, và do mạch đơn giản nên không có lý do chính đáng nào để không dùng chúng thêm vào khoá liên động cơ khí.

- **ÔN TẬP:**
- Các tiếp điểm switch được lắp trong một bậc thang của ladder logic, được thiết kế để ngắt mạch nếu các điều kiện vật lý nhất định không được thoả mãn, được gọi là tiếp điểm *cho phép* (*permissive*), vì hệ thống cần sự cho phép từ các đầu vào này để kích hoạt.
- Các tiếp điểm switch được thiết kế để ngăn hệ thống điều khiển thực hiện cùng lúc hai hành động không tương thích (như cấp điện cho động cơ điện chạy thuận và chạy ngược cùng lúc) được gọi là *khoá liên động* (*interlocks*).

## 6.4 Mạch điều khiển động cơ

Các tiếp điểm khoá liên động được lắp trong mạch điều khiển động cơ ở mục trước hoạt động tốt, nhưng động cơ sẽ chỉ chạy chừng nào mỗi switch nút nhấn còn được giữ. Nếu ta muốn giữ động cơ chạy ngay cả sau khi người vận hành bỏ tay khỏi (các) switch điều khiển, ta có thể thay đổi mạch theo vài cách khác nhau: ta có thể thay các switch nút nhấn bằng switch gạt, hoặc thêm một ít logic relay để ”chốt” mạch điều khiển chỉ với một lần tác động nhấn nhả của một trong hai switch. Hãy xem cách thứ hai được triển khai thế nào, vì nó thường được dùng trong công nghiệp:

![](images/p157_1.png)

Khi nút nhấn ”Forward” (Chạy thuận) bị tác động, M<sub>1</sub> sẽ có điện, đóng tiếp điểm phụ thường hở (normally-open) mắc song song với switch đó. Khi nút nhấn được nhả ra, tiếp điểm phụ M<sub>1</sub> đang đóng sẽ duy trì dòng điện tới cuộn dây của M<sub>1</sub>, nhờ đó chốt mạch ”Forward” ở trạng thái ”bật”. Điều tương tự sẽ xảy ra khi nút nhấn ”Reverse” được nhấn. Các tiếp điểm phụ song song này đôi khi được gọi là tiếp điểm *tự giữ* (*seal-in*), từ ”seal” về cơ bản có nghĩa giống từ *latch* (chốt).

Tuy nhiên, điều này tạo ra một vấn đề mới: làm sao *dừng* động cơ! Như mạch hiện tại, động cơ sẽ chạy thuận hoặc chạy ngược một khi switch nút nhấn tương ứng được nhấn, và sẽ tiếp tục chạy chừng nào còn có power. Để dừng một trong hai mạch (chạy thuận hay chạy ngược), ta cần một cách nào đó để người vận hành ngắt power tới các contactor động cơ. Ta sẽ gọi switch mới này là *Stop* (Dừng):

![](images/p157_2.png)

Bây giờ, nếu mạch chạy thuận hoặc chạy ngược đang được chốt, chúng có thể được ”bỏ chốt” bằng cách nhấn nhả nút nhấn ”Stop”, điều này sẽ mở mạch chạy thuận hoặc chạy ngược, làm mất điện (de-energizing) contactor đang có điện, và đưa tiếp điểm tự giữ (seal-in) về trạng thái bình thường (hở). Switch ”Stop”, có tiếp điểm thường đóng (normally-closed), sẽ dẫn power tới mạch chạy thuận hoặc chạy ngược khi được nhả ra.

Đến giờ vẫn ổn. Hãy xét thêm một khía cạnh thực tế khác của sơ đồ điều khiển động cơ trước khi ngừng bổ sung. Nếu động cơ giả định của ta quay một tải cơ khí có quán tính lớn, như một quạt gió lớn, động cơ có thể tiếp tục quay trơn trong một khoảng thời gian đáng kể sau khi nút dừng đã được nhấn. Điều này có thể gây rắc rối nếu người vận hành cố đảo chiều động cơ mà không đợi quạt ngừng quay. Nếu quạt vẫn đang quay trơn theo chiều thuận và nút nhấn ”Reverse” được nhấn, động cơ sẽ phải vật lộn để thắng quán tính của chiếc quạt lớn khi cố bắt đầu quay ngược, lấy dòng điện quá mức và có thể làm giảm tuổi thọ của động cơ, cơ cấu truyền động và quạt. Thứ ta có thể muốn có là một loại chức năng trễ thời gian (time-delay) nào đó trong hệ thống điều khiển động cơ này để ngăn việc khởi động sớm như vậy xảy ra.

Hãy bắt đầu bằng cách thêm hai cuộn dây relay trễ thời gian (time-delay), mỗi cuộn mắc song song với một cuộn dây contactor động cơ. Nếu ta dùng các tiếp điểm trễ khi trở về trạng thái bình thường, các relay này sẽ cho ta một ”bộ nhớ” về chiều quay mà động cơ được cấp điện lần cuối. Điều ta muốn mỗi tiếp điểm trễ thời gian (time-delay) làm là mở nhánh switch khởi động (starting-switch) của mạch quay chiều ngược lại trong vài giây, trong khi quạt quay trơn tới khi dừng.

![](images/p158_1.png)

Nếu động cơ đang chạy theo chiều thuận, cả M<sub>1</sub> lẫn TD<sub>1</sub> đều đã được cấp điện. Khi đó, tiếp điểm thường đóng, đóng có định thời (normally-closed, timed-closed) của TD<sub>1</sub> giữa dây 8 và 5 đã mở ngay lập tức vào lúc TD<sub>1</sub> được cấp điện. Khi nút dừng được nhấn, tiếp điểm TD<sub>1</sub> chờ trong khoảng thời gian quy định trước khi trở về trạng thái thường đóng (normally-closed), nhờ đó giữ mạch nút nhấn chạy ngược hở trong suốt khoảng thời gian đó để M<sub>2</sub> không thể được cấp điện. Khi TD<sub>1</sub> hết giờ, tiếp điểm sẽ đóng và mạch sẽ cho phép M<sub>2</sub> được cấp điện, nếu nút nhấn chạy ngược được nhấn. Tương tự, TD<sub>2</sub> sẽ ngăn nút nhấn ”Forward” cấp điện cho M<sub>1</sub> cho đến hết độ trễ thời gian quy định sau khi M<sub>2</sub> (và TD<sub>2</sub>) đã mất điện (de-energized).

Người quan sát cẩn thận sẽ để ý rằng các chức năng khoá liên động theo thời gian (time-interlocking) của TD<sub>1</sub> và TD<sub>2</sub> làm cho các tiếp điểm khoá liên động M<sub>1</sub> và M<sub>2</sub> trở nên thừa. Ta có thể bỏ các tiếp điểm phụ M<sub>1</sub> và M<sub>2</sub> dùng cho khoá liên động và chỉ dùng tiếp điểm của TD<sub>1</sub> và TD<sub>2</sub>, vì chúng mở ngay lập tức khi cuộn dây relay tương ứng được cấp điện, nhờ đó ”khoá” một contactor nếu contactor kia đang có điện. Mỗi relay trễ thời gian sẽ phục vụ hai mục đích: ngăn contactor kia được cấp điện khi động cơ đang chạy, và ngăn chính contactor đó được cấp điện cho đến một thời gian quy định sau khi động cơ tắt. Mạch thu được có ưu điểm là đơn giản hơn ví dụ trước:

![](images/p159_1.png)

- **ÔN TẬP:**
- Cuộn dây contactor động cơ (hay ”bộ khởi động” (”starter”)) thường được ký hiệu bằng chữ ”M” trong sơ đồ ladder logic.
- Có thể cho động cơ chạy liên tục với một switch ”khởi động” (”start”) loại nhấn nhả nếu một tiếp điểm ”tự giữ” (”seal-in”) thường hở (normally-open) của contactor được mắc song song với switch khởi động, để một khi contactor đã có điện, nó tự duy trì power cho chính nó và giữ mình ở trạng thái ”chốt” bật.
- Relay trễ thời gian thường được dùng trong các mạch điều khiển động cơ lớn để ngăn động cơ được khởi động (hoặc đảo chiều) cho đến khi một khoảng thời gian nhất định đã trôi qua kể từ một sự kiện.

## 6.5 Thiết kế an toàn khi hỏng (Fail-safe design)

Các mạch logic, dù gồm relay cơ điện hay cổng bán dẫn (solid-state), đều có thể được xây dựng theo nhiều cách khác nhau để thực hiện cùng chức năng. Thường không có một cách ”đúng” duy nhất để thiết kế một mạch logic phức tạp, nhưng thường có những cách tốt hơn những cách khác.

Trong các hệ thống điều khiển, an toàn là (hoặc ít nhất nên là) một ưu tiên thiết kế quan trọng. Nếu có nhiều cách thiết kế một mạch điều khiển digital để thực hiện một nhiệm vụ, và một trong những cách đó có những ưu điểm nhất định về an toàn so với các cách khác, thì thiết kế đó là thiết kế tốt hơn nên chọn.

Hãy xem một hệ thống đơn giản và xét xem nó có thể được triển khai thế nào bằng logic relay. Giả sử một phòng thí nghiệm lớn hay một toà nhà công nghiệp được trang bị hệ thống báo cháy, được kích hoạt bởi bất kỳ switch nào trong số nhiều switch có chốt (latching) lắp khắp cơ sở. Hệ thống phải hoạt động sao cho còi báo động sẽ có điện nếu bất kỳ switch nào bị tác động. Thoạt nhìn, có vẻ logic relay sẽ cực kỳ đơn giản: chỉ cần dùng các tiếp điểm switch thường hở (normally-open) và nối tất cả song song với nhau:

![](images/p160_1.png)

Về bản chất, đây là chức năng logic OR được triển khai với bốn đầu vào switch. Ta có thể mở rộng mạch này để bao gồm bao nhiêu đầu vào switch cũng được, mỗi switch mới được thêm vào mạng song song, nhưng tôi sẽ giới hạn ở bốn trong ví dụ này cho đơn giản. Dù sao đi nữa, đó là một hệ thống sơ đẳng và có vẻ ít khả năng gặp trục trặc.

Ấy là trừ khi có sự cố đi dây. Bản chất của mạch điện là các sự cố ”hở” (tiếp điểm switch hở, kết nối dây bị đứt, cuộn dây relay bị đứt, cầu chì bị cháy, v.v.) về mặt thống kê có nhiều khả năng xảy ra hơn bất kỳ loại sự cố nào khác. Với điều đó trong đầu, hợp lý là thiết kế mạch sao cho chịu được sự cố như vậy càng tốt. Giả sử một kết nối dây của Switch #2 bị hỏng hở:

![](images/p161_1.png)

Nếu sự cố này xảy ra, kết quả là Switch #2 sẽ không còn cấp điện cho còi khi bị tác động. Rõ ràng, điều này không tốt trong một hệ thống báo cháy. Trừ khi hệ thống được kiểm tra thường xuyên (dù sao cũng là một ý hay), sẽ không ai biết có vấn đề cho đến khi có người cố dùng switch đó trong trường hợp khẩn cấp.

Điều gì xảy ra nếu hệ thống được thiết kế lại (re-engineered) để phát báo động khi có sự cố hở? Bằng cách đó, một sự cố đi dây sẽ dẫn đến báo động giả, một tình huống đáng mong muốn hơn nhiều so với việc một switch âm thầm hỏng và không hoạt động khi cần. Để đạt mục tiêu thiết kế này, ta sẽ phải đi dây lại (re-wire) các switch sao cho tiếp điểm *hở* phát báo động, thay vì tiếp điểm *đóng*. Khi đó, các switch sẽ phải là thường đóng (normally-closed) và nối tiếp với nhau, cấp điện cho một cuộn dây relay, cuộn dây này sau đó tác động một tiếp điểm thường đóng (normally-closed) cho còi:

![](images/p161_2.png)

Khi tất cả các switch không bị tác động (trạng thái hoạt động thường ngày của hệ thống này), relay CR<sub>1</sub> sẽ có điện, nhờ đó giữ tiếp điểm CR<sub>1</sub> hở, ngăn còi được cấp power. Tuy nhiên, nếu bất kỳ switch nào bị tác động, relay CR<sub>1</sub> sẽ mất điện (de-energize), đóng tiếp điểm CR<sub>1</sub> và phát báo động. Ngoài ra, nếu có chỗ đứt dây ở bất kỳ đâu trên bậc thang trên cùng của mạch, báo động sẽ kêu. Khi phát hiện ra báo động là giả, công nhân trong cơ sở sẽ biết có gì đó đã hỏng trong hệ thống báo động và cần được sửa chữa.

Phải thừa nhận rằng mạch phức tạp hơn trước khi thêm relay điều khiển, và hệ thống vẫn có thể hỏng ở chế độ ”im lặng” nếu có kết nối bị đứt ở bậc thang dưới cùng, nhưng nó vẫn là một thiết kế an toàn hơn mạch ban đầu, và do đó đáng chọn hơn xét từ góc độ an toàn.

Thiết kế mạch này được gọi là *an toàn khi hỏng* (*fail-safe*), vì nó được thiết kế có chủ đích để mặc định về chế độ an toàn nhất khi có một sự cố thường gặp như kết nối bị đứt trong dây nối switch. Thiết kế an toàn khi hỏng (Fail-safe) luôn bắt đầu với một giả định về loại sự cố đi dây hay linh kiện có nhiều khả năng xảy ra nhất, rồi cố bố trí mọi thứ sao cho sự cố như vậy sẽ làm mạch hoạt động theo cách an toàn nhất, với ”cách an toàn nhất” được xác định bởi các đặc tính vật lý của quy trình.

Lấy ví dụ một van tác động bằng điện (electrically-actuated) (solenoid) để mở nước làm mát cho một máy. Cấp điện cho cuộn solenoid sẽ di chuyển một phần ứng, phần ứng này khi đó hoặc mở hoặc đóng cơ cấu van, tuỳ theo loại van ta chỉ định. Một lò xo sẽ đưa van về vị trí ”bình thường” khi solenoid mất điện (de-energized). Ta đã biết rằng sự cố hở trong dây nối hay cuộn solenoid có nhiều khả năng xảy ra hơn ngắn mạch hay bất kỳ loại sự cố nào khác, nên ta nên thiết kế hệ thống này ở chế độ an toàn nhất khi solenoid mất điện (de-energized).

Nếu thứ ta điều khiển bằng van này là nước làm mát, rất có thể việc để nước làm mát bật lên khi có sự cố sẽ an toàn hơn là tắt đi, vì hậu quả của việc máy chạy mà không có chất làm mát thường nghiêm trọng. Điều này có nghĩa là ta nên chỉ định một van mở ra khi mất điện (de-energized) và đóng lại khi có điện. Bố trí van theo cách này có vẻ ”ngược đời”, nhưng rốt cuộc nó sẽ tạo ra một hệ thống an toàn hơn.

Một ứng dụng thú vị của thiết kế an toàn khi hỏng (fail-safe) là trong ngành phát điện và phân phối điện, nơi các cầu dao lớn cần được mở và đóng bằng tín hiệu điều khiển điện từ các relay bảo vệ. Nếu một relay 50/51 (quá dòng tức thời và quá dòng có thời gian) sẽ ra lệnh cho cầu dao nhảy (mở) khi có dòng điện quá mức, ta nên thiết kế sao cho relay *đóng* một tiếp điểm switch để gửi tín hiệu ”trip” (cắt) tới cầu dao, hay *mở* một tiếp điểm switch để ngắt một tín hiệu thường ”bật” nhằm khởi động việc cắt cầu dao? Ta biết rằng kết nối hở sẽ có nhiều khả năng xảy ra nhất, nhưng trạng thái an toàn nhất của hệ thống là gì: cầu dao mở hay cầu dao đóng?

Thoạt đầu, có vẻ như để một cầu dao lớn nhảy (mở ra và cắt power) khi có sự cố hở trong mạch điều khiển relay bảo vệ sẽ an toàn hơn, giống như ta đã cho hệ thống báo cháy mặc định về trạng thái báo động khi có bất kỳ sự cố switch hay dây nối nào. Tuy nhiên, mọi thứ không đơn giản như vậy trong thế giới công suất lớn. Để một cầu dao lớn nhảy mở một cách tuỳ tiện không phải là chuyện nhỏ, đặc biệt khi khách hàng phụ thuộc vào việc cấp điện liên tục để cung cấp cho bệnh viện, hệ thống viễn thông, hệ thống xử lý nước và các cơ sở hạ tầng quan trọng khác. Vì lý do này, các kỹ sư hệ thống điện nói chung đã thống nhất thiết kế mạch relay bảo vệ để xuất ra tín hiệu tiếp điểm *đóng* (có cấp power) nhằm mở các cầu dao lớn, nghĩa là mọi sự cố hở trong dây điều khiển sẽ không bị phát hiện, đơn giản để cầu dao ở nguyên vị trí hiện trạng.

Đây có phải là tình huống lý tưởng không? Tất nhiên là không. Nếu một relay bảo vệ phát hiện tình trạng quá dòng trong khi dây điều khiển đang bị hỏng hở, nó sẽ không thể cắt cầu dao. Giống như thiết kế hệ thống báo cháy đầu tiên, sự cố ”im lặng” sẽ chỉ lộ ra khi cần đến hệ thống. Tuy nhiên, thiết kế mạch điều khiển theo cách kia – để bất kỳ sự cố hở nào cũng ngay lập tức cắt cầu dao, có khả năng làm mất điện những phần lớn của lưới điện – thực sự không phải là lựa chọn tốt hơn.

Có thể viết cả một cuốn sách về các nguyên lý và thực hành thiết kế hệ thống an toàn khi hỏng (fail-safe) tốt. Ít nhất ở đây, bạn đã biết vài điều cơ bản: dây nối có xu hướng hỏng hở thường xuyên hơn là chập, và chế độ hỏng (hở) của một hệ thống điều khiển điện phải sao cho nó chỉ báo và/hoặc tác động lên quy trình thực tế (real-life) ở chế độ thay thế an toàn nhất. Các nguyên lý cơ bản này cũng mở rộng sang các hệ thống không dùng điện (non-electrical): xác định chế độ hỏng phổ biến nhất, rồi thiết kế hệ thống sao cho chế độ hỏng có khả năng xảy ra đặt hệ thống vào tình trạng an toàn nhất.

- **ÔN TẬP:**
- Mục tiêu của thiết kế *an toàn khi hỏng* (*fail-safe*) là làm cho hệ thống điều khiển chịu được càng nhiều càng tốt các sự cố dây nối hay linh kiện có khả năng xảy ra.
- Loại sự cố dây nối và linh kiện phổ biến nhất là mạch ”hở”, hay kết nối bị đứt. Vì vậy, một hệ thống an toàn khi hỏng (fail-safe) nên được thiết kế để mặc định về chế độ hoạt động an toàn nhất trong trường hợp hở mạch.

## 6.6 Bộ điều khiển logic khả trình (Programmable logic controllers)

Trước khi mạch logic bán dẫn (solid-state) ra đời, các hệ thống điều khiển logic được thiết kế và xây dựng hoàn toàn dựa trên relay cơ điện. Relay còn lâu mới lỗi thời trong thiết kế hiện đại, nhưng đã bị thay thế ở nhiều vai trò trước đây của chúng như các thiết bị điều khiển mức logic (logic-level), và thường bị đẩy sang những ứng dụng đòi hỏi chuyển mạch dòng điện cao và/hoặc điện áp cao.

Các hệ thống và quy trình cần điều khiển ”bật/tắt” có rất nhiều trong thương mại và công nghiệp hiện đại, nhưng những hệ thống điều khiển như vậy hiếm khi được xây dựng từ relay cơ điện hay cổng logic rời. Thay vào đó, máy tính digital đáp ứng nhu cầu này, vì chúng có thể được *lập trình* để thực hiện nhiều chức năng logic khác nhau.

Vào cuối những năm 1960, một công ty Mỹ tên là Bedford Associates đã tung ra một thiết bị tính toán mà họ gọi là *MODICON*. Là từ viết tắt, nó có nghĩa là **Mod**ular **Di**gital **Con**troller (bộ điều khiển digital dạng module), và sau này trở thành tên của một bộ phận công ty chuyên thiết kế, sản xuất và bán các máy tính điều khiển chuyên dụng (special-purpose) này. Các công ty kỹ thuật khác phát triển phiên bản riêng của thiết bị này, và cuối cùng nó được biết đến bằng tên gọi không độc quyền (non-proprietary) là *PLC*, hay **P**rogrammable **L**ogic **C**ontroller (bộ điều khiển logic khả trình). Mục đích của PLC là thay thế trực tiếp relay cơ điện trong vai trò phần tử logic, thay vào đó dùng một máy tính digital bán dẫn (solid-state) có chương trình lưu trữ, có thể mô phỏng việc nối nhiều relay với nhau để thực hiện những nhiệm vụ logic nhất định.

PLC có nhiều cực ”đầu vào”, qua đó nó diễn giải các trạng thái logic ”cao” và ”thấp” từ cảm biến và switch. Nó cũng có nhiều cực đầu ra, qua đó nó xuất ra các tín hiệu ”cao” và ”thấp” để cấp điện cho đèn, solenoid, contactor, động cơ nhỏ và các thiết bị khác phù hợp với điều khiển bật/tắt. Nhằm làm cho PLC dễ lập trình, ngôn ngữ lập trình của chúng được thiết kế giống sơ đồ ladder logic. Nhờ đó, một thợ điện công nghiệp hay kỹ sư điện đã quen đọc sơ đồ ladder logic sẽ thấy thoải mái khi lập trình PLC để thực hiện cùng các chức năng điều khiển.

PLC là máy tính công nghiệp, và vì vậy tín hiệu đầu vào và đầu ra của chúng thường là 120 volt AC, giống như các relay điều khiển cơ điện mà chúng được thiết kế để thay thế. Mặc dù một số PLC có khả năng nhận vào và xuất ra các tín hiệu điện áp DC mức thấp (low-level) có độ lớn như dùng trong mạch cổng logic, đây là ngoại lệ chứ không phải quy tắc.

Tiêu chuẩn kết nối tín hiệu và lập trình có khác nhau đôi chút giữa các model PLC khác nhau, nhưng chúng đủ giống nhau để cho phép giới thiệu ”chung” về lập trình PLC ở đây. Hình minh hoạ sau đây cho thấy một PLC đơn giản, nhìn từ phía trước. Hai cực bắt vít, đánh nhãn L1 và L2, cung cấp kết nối tới 120 volt AC để cấp nguồn cho mạch bên trong của PLC. Sáu cực bắt vít ở phía bên trái (left-hand) cung cấp kết nối tới các thiết bị đầu vào, mỗi cực biểu diễn một ”kênh” đầu vào khác nhau với nhãn ”X” riêng. Cực bắt vít ở góc dưới bên trái (lower-left) là kết nối ”Common” (chung), thường được nối tới L2 (trung tính) của nguồn power 120 VAC.

![](images/p164_1.png)

Bên trong vỏ PLC, nối giữa mỗi cực đầu vào và cực Common, là một linh kiện cách ly quang (opto-isolator) (Light-Emitting Diode) cung cấp tín hiệu logic ”cao” được cách ly về điện cho mạch của máy tính (một transistor quang (photo-transistor) diễn giải ánh sáng của LED) khi có power 120 VAC đặt giữa cực đầu vào tương ứng và cực Common. Một LED chỉ báo trên mặt trước của PLC cho chỉ báo trực quan về một đầu vào ”có điện”:

![](images/p164_2.png)

Tín hiệu đầu ra được tạo ra khi mạch máy tính của PLC kích hoạt một linh kiện chuyển mạch (transistor, TRIAC, hoặc thậm chí relay cơ điện), nối cực ”Source” (Nguồn) tới bất kỳ cực đầu ra nào có nhãn ”Y-”. Tương ứng, cực ”Source” thường được nối tới phía L1 của nguồn power 120 VAC. Cũng như với mỗi đầu vào, một LED chỉ báo trên mặt trước của PLC cho chỉ báo trực quan về một đầu ra ”có điện”:

![](images/p165_1.png)

Bằng cách này, PLC có thể giao tiếp với các thiết bị trong thế giới thực (real-world) như switch và solenoid.

*Logic* thực sự của hệ thống điều khiển được thiết lập bên trong PLC bằng một chương trình máy tính. Chương trình này quy định đầu ra nào được cấp điện dưới những điều kiện đầu vào nào. Mặc dù bản thân chương trình trông giống một sơ đồ ladder logic, với các ký hiệu switch và relay, không có tiếp điểm switch hay cuộn dây relay thực sự nào hoạt động bên trong PLC để tạo ra các quan hệ logic giữa đầu vào và đầu ra. Có thể nói đây là các tiếp điểm và cuộn dây *ảo*. Chương trình được nhập và xem qua một máy tính cá nhân nối với cổng lập trình của PLC.

Hãy xét mạch và chương trình PLC sau:

![](images/p166_1.png)

Khi switch nút nhấn không bị tác động (không được nhấn), không có power nào được gửi tới đầu vào X1 của PLC. Theo chương trình, vốn cho thấy một tiếp điểm X1 thường hở (normally-open) nối tiếp với một cuộn dây Y1, sẽ không có ”power” nào được gửi tới cuộn dây Y1. Do đó, đầu ra Y1 của PLC vẫn mất điện (de-energized), và đèn chỉ báo nối với nó vẫn tối.

Tuy nhiên, nếu switch nút nhấn được nhấn, power sẽ được gửi tới đầu vào X1 của PLC. Mọi tiếp điểm X1 xuất hiện trong chương trình sẽ nhận trạng thái bị tác động (không bình thường (non-normal)), như thể chúng là các tiếp điểm relay được tác động khi cấp điện cho một cuộn dây relay tên là ”X1”. Trong trường hợp này, cấp điện cho đầu vào X1 sẽ làm tiếp điểm X1 thường hở (normally-open) ”đóng”, gửi ”power” tới cuộn dây Y1. Khi cuộn dây Y1 của chương trình ”có điện”, đầu ra Y1 thực sẽ có điện, làm sáng bóng đèn nối với nó:

![](images/p167_1.png)

Cần hiểu rằng tiếp điểm X1, cuộn dây Y1, các dây nối và ”power” xuất hiện trên màn hình máy tính cá nhân đều là *ảo*. Chúng không tồn tại dưới dạng linh kiện điện thực. Chúng tồn tại dưới dạng các lệnh trong một chương trình máy tính – chỉ là một phần mềm – mà tình cờ trông giống một sơ đồ mạch relay thật.

Cũng quan trọng không kém là hiểu rằng máy tính cá nhân dùng để hiển thị và chỉnh sửa chương trình của PLC không cần thiết cho hoạt động liên tục của PLC. Một khi chương trình đã được nạp vào PLC từ máy tính cá nhân, máy tính cá nhân có thể được rút khỏi PLC, và PLC sẽ tiếp tục thực hiện theo các lệnh đã lập trình. Tôi đưa màn hình máy tính cá nhân vào các hình minh hoạ này chỉ vì bạn, nhằm giúp hiểu mối quan hệ giữa các điều kiện thực tế (real-life) (switch đóng và trạng thái đèn) và trạng thái của chương trình (”power” qua các tiếp điểm ảo và cuộn dây ảo).

Sức mạnh và tính linh hoạt thực sự của PLC lộ ra khi ta muốn thay đổi hành vi của một hệ thống điều khiển. Vì PLC là thiết bị khả trình, ta có thể thay đổi hành vi của nó bằng cách đổi các lệnh ta đưa cho nó, mà không phải cấu hình lại các linh kiện điện nối với nó. Ví dụ, giả sử ta muốn làm cho mạch switch-và-đèn (switch-and-lamp) này hoạt động theo kiểu đảo ngược: nhấn nút để đèn *tắt*, và nhả ra để đèn *bật*. Giải pháp ”phần cứng” sẽ đòi hỏi thay switch thường hở (normally-open) hiện có bằng một switch nút nhấn thường đóng (normally-closed). Giải pháp ”phần mềm” dễ hơn nhiều: chỉ cần sửa chương trình để tiếp điểm X1 là thường đóng (normally-closed) thay vì thường hở (normally-open).

Trong hình minh hoạ sau, ta có hệ thống đã sửa được trình bày ở trạng thái nút nhấn không bị tác động (*không* được nhấn):

![](images/p168_1.png)

Trong hình minh hoạ tiếp theo, switch được trình bày ở trạng thái bị tác động (được nhấn):

![](images/p169_1.png)

Một trong những ưu điểm của việc triển khai điều khiển logic bằng phần mềm thay vì bằng phần cứng là tín hiệu đầu vào có thể được dùng lại (re-used) trong chương trình bao nhiêu lần tuỳ ý. Ví dụ, hãy xem mạch và chương trình sau, được thiết kế để cấp điện cho đèn nếu có ít nhất hai trong ba switch nút nhấn cùng lúc bị tác động:

![](images/p170_1.png)

Để xây dựng một mạch tương đương bằng relay cơ điện, sẽ phải dùng ba relay, mỗi relay có hai tiếp điểm thường hở (normally-open), để có hai tiếp điểm cho mỗi switch đầu vào. Tuy nhiên, dùng PLC, ta có thể lập trình bao nhiêu tiếp điểm tuỳ ý cho mỗi đầu vào ”X” mà không cần thêm phần cứng, vì mỗi đầu vào và mỗi đầu ra chẳng là gì khác ngoài một bit duy nhất trong memory digital của PLC (0 hoặc 1), và có thể được gọi lại bao nhiêu lần cũng được.

Hơn nữa, vì mỗi đầu ra trong PLC cũng chẳng là gì khác ngoài một bit trong memory của nó, ta có thể gán các tiếp điểm trong chương trình PLC ”được tác động” bởi trạng thái của một đầu ra (Y). Chẳng hạn, hãy xem hệ thống tiếp theo này, một mạch điều khiển khởi động-dừng (start-stop) động cơ:

![](images/p171_1.png)

Switch nút nhấn nối với đầu vào X1 đóng vai trò switch ”Start” (Khởi động), còn switch nối với đầu vào X2 đóng vai trò switch ”Stop” (Dừng). Một tiếp điểm khác trong chương trình, tên là Y1, dùng trực tiếp trạng thái cuộn dây đầu ra làm tiếp điểm tự giữ (seal-in), để contactor động cơ sẽ tiếp tục có điện sau khi switch nút nhấn ”Start” được nhả ra. Bạn có thể thấy tiếp điểm thường đóng (normally-closed) X2 xuất hiện trong một khối có màu, cho thấy nó đang ở trạng thái đóng (”dẫn điện”).

Nếu ta nhấn nút ”Start”, đầu vào X1 sẽ có điện, nhờ đó ”đóng” tiếp điểm X1 trong chương trình, gửi ”power” tới ”cuộn dây” Y1, cấp điện cho đầu ra Y1 và đặt power 120 volt AC vào cuộn dây contactor động cơ thực. Tiếp điểm Y1 song song cũng sẽ ”đóng”, nhờ đó chốt ”mạch” ở trạng thái có điện:

![](images/p172_1.png)

Bây giờ, nếu ta nhả nút nhấn ”Start”, ”tiếp điểm” X1 thường hở (normally-open) sẽ trở về trạng thái ”hở”, nhưng động cơ sẽ tiếp tục chạy vì ”tiếp điểm” tự giữ (seal-in) Y1 tiếp tục tạo ”sự thông mạch” để ”cấp power” cho cuộn dây Y1, nhờ đó giữ đầu ra Y1 có điện:

![](images/p173_1.png)

Để dừng động cơ, ta phải nhấn nhả nút nhấn ”Stop”, điều này sẽ cấp điện cho đầu vào X2 và ”mở” ”tiếp điểm” thường đóng (normally-closed), ngắt sự thông mạch tới ”cuộn dây” Y1:

![](images/p174_1.png)

Khi nút nhấn ”Stop” được nhả ra, đầu vào X2 sẽ mất điện (de-energize), đưa ”tiếp điểm” X2 về trạng thái bình thường, ”đóng”. Tuy nhiên, động cơ sẽ không khởi động lại cho đến khi nút nhấn ”Start” bị tác động, vì ”sự tự giữ” (”seal-in”) của Y1 đã mất:

![](images/p175_1.png)

Một điểm quan trọng cần nêu ở đây là thiết kế *an toàn khi hỏng* (*fail-safe*) quan trọng trong các hệ thống điều khiển bằng PLC (PLC-controlled) không kém gì trong các hệ thống điều khiển bằng relay cơ điện (relay-controlled). Ta luôn nên xét đến ảnh hưởng của dây nối bị hỏng (hở) đối với thiết bị hay các thiết bị được điều khiển. Trong ví dụ mạch điều khiển động cơ này, ta có một vấn đề: nếu dây đầu vào cho X2 (switch ”Stop”) bị hỏng hở, sẽ không có cách nào để dừng động cơ!

Giải pháp cho vấn đề này là đảo ngược logic giữa ”tiếp điểm” X2 bên trong chương trình PLC và switch nút nhấn ”Stop” thực tế:

![](images/p176_1.png)

Khi switch nút nhấn ”Stop” thường đóng (normally-closed) không bị tác động (không được nhấn), đầu vào X2 của PLC sẽ có điện, nhờ đó ”đóng” ”tiếp điểm” X2 bên trong chương trình. Điều này cho phép động cơ được khởi động khi đầu vào X1 có điện, và cho phép nó tiếp tục chạy khi nút nhấn ”Start” không còn được nhấn. Khi nút nhấn ”Stop” bị tác động, đầu vào X2 sẽ mất điện (de-energize), nhờ đó ”mở” ”tiếp điểm” X2 bên trong chương trình PLC và tắt động cơ. Vì vậy, ta thấy không có khác biệt nào về vận hành giữa thiết kế mới này và thiết kế trước.

Tuy nhiên, nếu dây đầu vào ở đầu vào X2 bị hỏng hở, đầu vào X2 sẽ mất điện (de-energize) theo cùng cách như khi nút nhấn ”Stop” được nhấn. Khi đó, kết quả của một sự cố dây nối ở đầu vào X2 là động cơ sẽ tắt ngay lập tức. Đây là một thiết kế an toàn hơn thiết kế trình bày trước đó, nơi sự cố dây nối switch ”Stop” sẽ dẫn đến việc *không thể* tắt động cơ.

Ngoài các phần tử chương trình đầu vào (X) và đầu ra (Y), PLC còn cung cấp các cuộn dây và tiếp điểm ”nội bộ” không có kết nối nội tại nào với thế giới bên ngoài. Chúng được dùng gần giống như cách dùng ”relay điều khiển” (CR1, CR2, v.v.) trong mạch relay chuẩn: để đảo tín hiệu logic khi cần.

Để minh hoạ cách một trong các relay ”nội bộ” này có thể được dùng, hãy xét mạch và chương trình ví dụ sau, được thiết kế để mô phỏng chức năng của một cổng NAND ba đầu vào (three-input). Vì các phần tử chương trình PLC thường được ký hiệu bằng một chữ cái, tôi sẽ gọi relay điều khiển nội bộ là ”C1” thay vì ”CR1” như thường lệ trong mạch điều khiển relay:

![](images/p177_1.png)

Trong mạch này, đèn sẽ vẫn sáng chừng nào *bất kỳ* nút nhấn nào vẫn không bị tác động (không được nhấn). Để đèn tắt, ta sẽ phải tác động (nhấn) *cả* ba switch, như thế này:

![](images/p178_1.png)

Mục về bộ điều khiển logic khả trình này chỉ minh hoạ một mẫu nhỏ trong số khả năng của chúng. Là máy tính, PLC có thể thực hiện các chức năng định thời (tương đương relay trễ thời gian (time-delay)), sắp xếp trình tự kiểu trống (drum sequencing), và các chức năng nâng cao khác với độ chính xác và độ tin cậy cao hơn nhiều so với những gì có thể đạt được bằng thiết bị logic cơ điện. Hầu hết PLC có khả năng xử lý nhiều hơn sáu đầu vào và sáu đầu ra rất nhiều. Bức ảnh sau đây cho thấy vài module đầu vào và đầu ra của một PLC Allen-Bradley duy nhất.

![](images/p179_1.png)

Với mỗi module có mười sáu ”điểm” đầu vào hoặc đầu ra, PLC này có khả năng giám sát và điều khiển hàng chục thiết bị. Đặt vào một tủ điều khiển, PLC chiếm ít chỗ, đặc biệt khi xét đến khoảng không gian tương đương mà relay cơ điện sẽ cần để thực hiện cùng các chức năng:

![](images/p179_2.png)

Một ưu điểm của PLC mà relay cơ điện đơn giản là *không thể* tái tạo được là giám sát và điều khiển từ xa qua mạng máy tính digital. Vì PLC chẳng là gì khác ngoài một máy tính digital chuyên dụng (special-purpose), nó có khả năng giao tiếp với các máy tính khác khá dễ dàng. Bức ảnh sau đây cho thấy một máy tính cá nhân hiển thị hình ảnh đồ hoạ của một quy trình mức chất lỏng (liquid-level) thực (một trạm bơm, hay trạm ”nâng” (”lift”), của một hệ thống xử lý nước thải thành phố) được điều khiển bởi PLC. Trạm bơm thực tế nằm cách màn hình máy tính cá nhân hàng dặm:

![](images/p180_1.png)

## 6.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Roger Hollingsworth** (tháng 5, 2003): Đề xuất một cách làm cho mạch điều khiển động cơ bằng PLC an toàn khi hỏng (fail-safe).
