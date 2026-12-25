# Thí nghiệm 29: Phần cứng gặp phần mềm

Phần còn lại của cuốn sách này sẽ nói về microcontroller, thứ mà bạn có thể coi là những thiết bị tính toán cỡ một con chip (chip-sized) đặc biệt hữu ích để điều khiển các thiết bị cơ khí hay điện. Khi lò vi sóng kêu bíp để nhắc bạn rằng thức ăn đã chín, một microcontroller đang làm nó kêu như vậy. Trong một chiếc xe có phanh chống bó cứng, một microcontroller sẽ giám sát chúng, trong khi một microcontroller khác điều chỉnh hệ thống phun nhiên liệu. Máy ảnh, máy đo huyết áp (blood-pressure) điện tử, máy giặt—tất cả đều chứa microcontroller.

Khi bạn dùng máy tính để bàn hay laptop, nó nhận input từ bàn phím và hiển thị output trên màn hình. Một microcontroller hoạt động ở mức thấp hơn nhiều, thường tương tác với các linh kiện mà bạn đã học trong cuốn sách này, như trong Hình 29-1.

Thành công của microcontroller dẫn đến sự phát triển của các board nhỏ như Raspberry Pi và BeagleBone, mỗi board có thể được gọi là một *SBC*, nghĩa là *single-board computer* (máy tính một board). Các hệ thống tinh vi cỡ đó nằm ngoài phạm vi của cuốn sách này.

Về cơ bản, microcontroller là một thiết bị single-chip. Khi bạn chép một chương trình vào chip, các lệnh trong chương trình có thể làm các chân output lên high hoặc xuống low, rất giống output từ chip logic. Output khi đó có thể kích một transistor hoặc solid-state relay để kích hoạt một thiết bị tuỳ bạn chọn.

Các chân khác trên microcontroller có thể được cấu hình để nhận input, như phát hiện một nút đã được ấn hay chưa. Microcontroller cũng sẽ chứa một số *analog-digital converters* (bộ chuyển đổi tương tự-số) chuyển một input biến thiên liên tục thành một giá trị số mà chương trình có thể đánh giá.

Dĩ nhiên, để thực hiện bất kỳ tác vụ nào trong số này, microcontroller cần một chương trình bảo nó phải làm gì. Trong những ngày đầu của microcontroller, chương trình được viết bằng hợp ngữ (assembly language); nhưng vào đầu những năm 2000, điều đó bắt đầu thay đổi.

## Arduino xuất hiện

Arduino đầu tiên được giới thiệu năm 2005, gồm một board mạch nhỏ có gắn một microcontroller. Arduino không sản xuất chip; một công ty tên Atmel lo việc đó. Giá trị mà Arduino thêm vào chủ yếu là một phần mềm giúp mọi người lập trình microcontroller dễ dàng hơn, dùng một phiên bản giới hạn của ngôn ngữ C++ mà ở đây tôi sẽ gọi là Arduino C. Tổ hợp phần cứng-phần mềm (hardware-software) này giờ được gọi là một *development system* (hệ thống phát triển), vì bạn có thể dùng nó để phát triển các ứng dụng của riêng mình.

Năm 2005 nhiều người đã biết cách viết chương trình bằng C++, nên họ nhanh chóng đổ về Arduino, và một cộng đồng hình thành. Mọi người chia sẻ các đoạn chương trình của họ trên mạng dưới dạng *thư viện* (libraries), và ngày nay, nếu bạn muốn làm điều gì đó như điều khiển một servo motor trong một máy bay mô hình, có thể bạn sẽ bắt đầu bằng cách tải code từ một thư viện mà người khác đã viết cho đúng mục đích đó. Rồi bạn có thể chỉnh nó nếu nó không làm chính xác điều bạn muốn.

![](images/fig495.png)

*Hình 29-1. So sánh khả năng input và output của một máy tính (trên) với một microcontroller (dưới).*

Cá nhân tôi luôn thích đi theo con đường của riêng mình, và vì đây là một cuốn sách về việc tự tay làm, tôi giả định rằng có thể bạn muốn tự viết chương trình, bắt đầu từ con số không. Với suy nghĩ này, tôi sẽ đưa bạn qua những bước đầu tiên, để bạn hình dung cách làm. Nếu bạn thấy thú vị, bạn sẽ cần tiếp tục với một tài liệu hướng dẫn hoàn toàn dành cho lập trình.

Trước tiên, tôi phải giải thích tại sao tôi sẽ dùng hệ thống Arduino ở đây thay vì một development system nào khác.

## Microcontroller nào?

Trong những năm kể từ khi Arduino đầu tiên được bán ra, các đối thủ cạnh tranh đã mọc lên nhiều. Trong Chương 31 tôi sẽ so sánh một số trong đó, nhưng trong thí nghiệm này tôi chọn Arduino vì bốn lý do:

- Board Arduino vẫn rất phổ biến.

- Vì có lượng người dùng lớn, có sẵn những thư viện code khổng lồ. Ngay cả khi bạn không muốn dùng nguyên các thư viện này (as-is), bạn có thể điều chỉnh một số routine cho mục đích riêng.

- Dù các board Arduino nhập môn (intro-level) thiếu các tính năng tinh vi, điều này lại khiến chúng dễ học hơn.

- Các hệ thống Arduino nhập môn (intro-level) đang ở trạng thái phát triển ổn định. Chúng đã trở thành một thứ cố định, như chip logic 74xx through-hole, loại vẫn đang được bán cho mục đích giáo dục và phát triển năm mươi năm sau khi được giới thiệu. Tôi tin mọi người vẫn sẽ dùng Arduino trong nhiều năm tới.

## Các khái niệm cốt lõi

Bình thường tôi thích lao thẳng vào và gợi ý vài thí nghiệm, nhưng trong trường hợp này, bạn sẽ cần biết một số thuật ngữ.

Danh sách lệnh bạn viết cho microcontroller là một *chương trình* (program). Những người thiết kế hệ thống Arduino gọi nó là *sketch*, có lẽ vì họ nghĩ từ “program” nghe quá kỹ thuật. Tuy nhiên, thực sự nó là một chương trình, và nếu bạn xem trên mạng, bạn sẽ thấy mọi người dùng từ đó thường xuyên ngang với khi họ nói về sketch.

Thông thường bạn viết chương trình trên máy tính để bàn hay laptop bằng một phần mềm gọi là *IDE*, từ viết tắt của *integrated development environment* (môi trường phát triển tích hợp). Bạn có thể coi nó như một trình soạn thảo văn bản đơn giản được chuyên biệt hoá để làm việc với một ngôn ngữ lập trình.

Để có IDE, bạn tải về và cài đặt nó, như bất kỳ phần mềm nào. Sau khi dùng nó để viết chương trình, bạn yêu cầu nó cho biết bạn có mắc lỗi nào không. Rồi bạn bảo IDE *biên dịch* (compile) chương trình, một quá trình nhanh để chuyển các lệnh của bạn thành ngôn ngữ máy mà microcontroller hiểu được.

Cuối cùng, bạn bảo IDE gửi chương trình vào microcontroller qua cáp USB, lúc đó bạn sẽ biết chương trình có làm điều bạn muốn không.

Không phải mọi development system đều hoạt động chính xác theo cách này. Một số ngôn ngữ không cần biên dịch, vì microcontroller chứa một lớp code gọi là *interpreter* (trình thông dịch) có thể chuyển các lệnh của bạn thành ngôn ngữ máy ngay lập tức. Tuy nhiên, ngôn ngữ Arduino C phải được biên dịch.

## Lựa chọn chip

Ảnh một board Arduino Uno được cho trong Hình 29-2, với một số chức năng được ghi nhãn. Các hàng socket input và output dọc mỗi cạnh board được gọi là *header*, nối xuyên qua board với các chân trên microcontroller. Bạn có thể cắm dây vào header để nối microcontroller với thế giới bên ngoài.

Board trong Hình 29-2 chứa một microcontroller ATmega dạng chip DIP through-hole cỡ đầy đủ (full-size), cắm trong một socket. Bạn cũng có thể mua một phiên bản Uno khác trong đó chip là linh kiện surface-mount không tháo được. Phiên bản này rẻ hơn rất ít, nhưng tôi khuyên bạn tránh nó, vì một microcontroller cắm socket cho bạn lựa chọn cạy nó ra khỏi board và dùng ở nơi khác, sau khi lập trình. Thủ tục này không hẳn đơn giản như nghe, nhưng có thể làm được.

Một phương án thay thế cho Arduino Uno là Nano, gần như giống hệt về chức năng, nhưng mọi linh kiện đã được thu gọn để vừa trên một board thu nhỏ có 30 chân theo định dạng DIP. Nó được cho trong Hình 29-3. Ưu điểm của Nano là bạn có thể cắm thẳng nó vào breadboard và dùng nó như một chip integrated circuit. Bản thân tôi thích điều đó, nhưng với nhiều người, Nano có một nhược điểm: Nó không dùng được với *shield*. Đây là một vấn đề tôi phải giải thích để bạn có thể đưa ra quyết định mua hàng sáng suốt.

Shield là một board bổ sung đặt lên trên một Arduino Uno (hoặc board tương tự) và cắm vào header của nó. Shield có thể giống một breadboard thu nhỏ, cho phép bạn cắm linh kiện vào, nhưng ngày nay hầu hết shield là board mạch với linh kiện lắp sẵn (pre-installed).

Thực ra loại shield này là một *daughter board* (board con), giống card đồ hoạ trong máy tính để bàn. Nó cung cấp thêm một số khả năng phần cứng có thể được Arduino bên dưới điều khiển. Một số loại shield được thiết kế để bạn có thể xếp chồng chúng, như các shield trong Hình 29-4 được thiết kế riêng để điều khiển một robot đơn giản.

![](images/fig496.png)

*Hình 29-2. Một board Arduino Uno có microcontroller ATmega do Atmel sản xuất.*

Có hàng trăm loại shield, do nhiều nhà sản xuất bán ra. Giờ có lẽ bạn thấy được Arduino đã phát triển thế nào. Ban đầu nó được bán cho các Maker, những người sẽ viết vài dòng phần mềm. Code có thể bảo Arduino phản ứng với một phototransistor bằng cách bật vài đèn an ninh lúc hoàng hôn, hoặc có thể nó điều khiển nhiệt độ trong nhà kính bằng cách theo dõi một thermistor.

Rồi các thư viện code xuất hiện trên mạng, nên bạn không cần tự viết nhiều phần mềm nữa. Rồi shield được phát triển, nên bạn không cần tự thêm phần cứng nữa.

![](images/fig497.png)

*Hình 29-3. Arduino Nano là loại cắm thẳng được vào breadboard (breadboard-compatible).*

![](images/fig498.png)

*Hình 29-4. Các shield xếp chồng trên một Arduino Uno.*

Xu hướng này có vẻ trái với tinh thần của phong trào maker, nhưng tôi không bận tâm. Một số người muốn một con đường dễ dàng đến một sản phẩm hoàn chỉnh cho kết quả nhanh; những người khác muốn tự làm mọi thứ. Tôi vui vì có thứ cho tất cả mọi người. Tất cả những gì tôi quan tâm ở đây là bạn nên hiểu các lựa chọn của mình trước khi mua một board Arduino. Sự so sánh trông như thế này:

- Uno có thể mua kèm controller cắm socket có thể cấy ghép sau này.

- Uno tương thích với shield, cho thêm một số chức năng.

- Nano phù hợp cho việc phát triển trên breadboard, theo cùng cách như các mạch tôi đã mô tả trong cuốn sách này.

- Cùng một chương trình bạn viết cho Uno cũng sẽ chạy trên Nano (miễn là nó không cần shield).

Ở đây tôi sẽ dùng Uno, vì nó được dùng rộng rãi hơn Nano, và có thể sau này bạn muốn thêm shield vào nó. Nhưng chương trình rất ngắn mà tôi sẽ cho bạn xem sẽ tương thích với cả Uno lẫn Nano.

Giờ tôi đã giải thích xong chưa? Ta đã sẵn sàng bắt đầu chưa?

Gần như rồi. Tôi ghét phải kéo dài phần giới thiệu này, nhưng vẫn còn một vấn đề nữa cần giải quyết: Bạn có nên mua một bản clone không.

## Coi chừng hàng nhái?

Arduino là *open-source* (mã nguồn mở), nghĩa là công ty chọn không kiểm soát và bảo vệ tài sản trí tuệ của họ, vì nhiều người trong thế giới máy tính tin rằng việc chia sẻ thông tin tự do khuyến khích đổi mới.

Tiếc là điều này có nghĩa là bất kỳ ai cũng có thể làm một “board Arduino,” và nếu nó không hoạt động đúng chính xác theo mọi chi tiết, người mua không có cách nào khiếu nại.

Các nguồn như Mouser, Digikey, Maker Shed, Sparkfun và Adafruit đều bán sản phẩm Arduino chính hãng. Trên các trang khác, bạn có thể tìm thấy các bản sao *không được cấp phép* của board Arduino rẻ hơn, đôi khi được mô tả là *clone*. Các bản nhái này không được dùng logo công ty, thứ do Arduino kiểm soát. Để giúp bạn phân biệt board thật với bản nhái, bạn có thể tìm logo trong Hình 29-5.

![](images/fig499.png)

*Hình 29-5. Chỉ các board do Arduino sản xuất hoặc cấp phép mới được phép có logo này.*

Các board không được cấp phép hoàn toàn hợp pháp, và có lẽ chúng đáng tin cậy, nhưng cá nhân tôi mua một board Arduino chính hãng vì tôi muốn ủng hộ công ty, với hy vọng nó sẽ tiếp tục tạo ra sản phẩm mới.

Giờ, cuối cùng, là phần thực hành (hands-on).

**Bạn sẽ cần:**

- Arduino Uno, tốt nhất là loại có chip DIP cắm socket, không phải surface-mount. (1).

- Tuỳ chọn: Arduino Nano thay cho Arduino Uno (1).

- Cáp USB có đầu nối A-type và B-type ở hai đầu (1).

- Tuỳ chọn: Cáp USB có đầu nối A-type ở một đầu và đầu nối mini ở đầu kia, nếu bạn dùng Nano. Lưu ý rằng cáp này phải có đầy đủ chức năng, để truyền dữ liệu; cáp sạc điện thoại có thể không có.

- Một máy tính để bàn hoặc laptop có một cổng USB trống và khoảng 100MB dung lượng đĩa (1).

- LED thông dụng (1).

- Resistor nối tiếp, 470 ohm (1).

![](images/fig500.png)

*Hình 29-6. Bạn sẽ cần loại cáp USB này để nối board Arduino Uno với một cổng USB trên máy tính.*

## Chuẩn bị

Board Arduino không được giao kèm cáp USB cần thiết, nên bạn phải tự mua, trừ khi bạn tình cờ đã có sẵn. Loại cáp cho Uno được cho trong Hình 29-6. Cấu hình này thường được dùng làm cáp máy in, và chúng dễ tìm. Ngay cả Walmart cũng có.

Nano cần một phích mini-USB, và bạn phải cẩn thận để cáp sẽ truyền được dữ liệu. Cáp sạc điện thoại sẽ không dùng được.

Sau khi có cáp, bạn cần phần mềm IDE để có thể bắt đầu viết chương trình. Điều này lại đặt bạn trước một lựa chọn khác: Bạn có thể tải và cài IDE trên máy tính của mình, hoặc bạn có thể dùng một “phiên bản đám mây” mà Arduino duy trì trên mạng. Cá nhân tôi không muốn nhập ngày sinh và địa chỉ email để có thể dùng phần mềm chạy trên đám mây (cloud-based), nên tôi đã tải một bản IDE.

Dù bạn thích lựa chọn nào, bạn sẽ tìm thấy nó tại

```
www.arduino.cc/
```

Vào lúc bạn đọc điều này, có thể Arduino đã sửa đổi các trang web của họ, nhưng tôi cá là bạn vẫn có thể tìm bản tải IDE mà không mấy khó khăn.

Nếu bạn dùng hệ điều hành Windows, hiện Arduino tuyên bố hỗ trợ Windows 7 trở lên, nhưng tôi không hoàn toàn chắc về điều đó. Khi tôi thử trình cài đặt IDE trên một laptop Dell Windows 7 cũ, tôi nhận được vài thông báo lỗi thú vị, việc cài đặt thất bại, và board bị brick (hỏng không dùng được). Tôi không thể khái quát hoá từ một trải nghiệm tồi duy nhất, nhưng tôi có cảm giác dùng IDE với một hệ điều hành hiện hành là ý hay. (Có các phiên bản cho Windows, Mac và Linux.)

![](images/fig501.png)

*Hình 29-7. Template lập trình do Arduino cung cấp khi bạn dùng IDE lần đầu.*

Sau khi đã tải một phiên bản phù hợp của trình cài đặt IDE, bạn double-click biểu tượng của nó và làm theo hướng dẫn cài đặt trên màn hình. Phòng khi bạn cảm thấy không chắc về việc này, bạn có thể tìm thủ tục hiện hành qua một công cụ tìm kiếm. Các từ khoá tìm kiếm này đã hiệu quả với tôi:

```
install arduino ide windows
install arduino ide mac
install arduino ide linux
```

Một số kết quả dẫn tới video, có thể bạn thích hơn văn bản. Đừng cắm board Arduino trong khi bạn đang tải và cài IDE.

Sau khi cài đặt xong, giờ bạn có thể cắm board vào máy tính bằng cáp USB. Board có thể tự lấy nguồn từ kết nối USB, nên lúc này bạn không cần nguồn điện nào khác cho nó. Một LED surface-mount xanh lá sẽ bắt đầu sáng trên board, và một LED vàng sẽ nhấp nháy để báo hiệu truyền dữ liệu.

Trên máy tính, bạn sẽ thấy trình cài đặt đã đặt một biểu tượng cho phần mềm IDE. Double-click nó, và IDE sẽ mở ra hiển thị một template chương trình mặc định trông như Hình 29-7.

Vào lúc tôi viết điều này, một phiên bản IDE mới đang được phát triển, có thể trông hơi khác. Nhưng các nguyên lý vẫn như cũ.

IDE phải nhận diện được board Arduino của bạn; nếu không, bạn sẽ không thể chép chương trình vào nó. Ở đầu cửa sổ IDE, bạn sẽ thấy một số tuỳ chọn menu. Vào menu **Tools** và tìm tuỳ chọn **Board**, tuỳ chọn này sẽ hiển thị Arduino Uno là board bạn đang dùng (hoặc Nano, nếu bạn dùng nó). Nếu cần, mở menu con và click vào tuỳ chọn đúng.

Cũng trong menu Tools, nếu bạn dùng máy tính Windows, hãy xác minh rằng từ **arduino** xuất hiện bên cạnh một cổng **COM**. Khái niệm cổng truyền thông có từ những ngày đầu của hệ điều hành MS-DOS, nhưng di sản này vẫn tồn tại dưới các lớp code Windows. Nếu bạn không thấy từ **arduino** được gán cho một cổng, hãy để menu con mở ra, và xem **arduino** có được gán cho một cổng khác không. Nếu có, click vào cổng đó.

Nếu IDE không thấy microcontroller của bạn, tôi rất tiếc không thể khắc phục sự cố đó giúp bạn ở đây. Tôi gợi ý bạn lên mạng và dùng một từ khoá tìm kiếm như

```
arduino cannot find board
```

để xem một loạt giải pháp khả dĩ.

## Bài kiểm tra Blink kinh điển của Arduino

Giờ bạn đã sẵn sàng đưa cho Arduino vài lệnh. Trong template mặc định ở Hình 29-7, bạn thấy:

```
void setup() {
```

Đây là một dòng code chương trình mà trình biên dịch và microcontroller sẽ hiểu, và nó phải có ở đầu mọi chương trình Arduino.

Từ `void` bảo trình biên dịch rằng thủ tục này sẽ không tạo ra kết quả số hay output nào.

Thuật ngữ `setup()` là tên của một thủ tục chỉ phải làm một lần, ở lúc bắt đầu. Lưu ý rằng có một dấu { theo sau `setup()`, và một dấu } ở phía dưới.

- Mọi thủ tục hoàn chỉnh trong Arduino C phải được chứa trong một ký hiệu { mở và một ký hiệu } đóng.

- Ký hiệu { và ký hiệu } được gọi đúng tên là *braces* (dấu ngoặc nhọn).

Dấu ngoặc nhọn đóng xuất hiện sau một ít khoảng trắng, nhưng trình biên dịch sẽ bỏ qua mọi khoảng trắng và ngắt dòng thừa khi nó làm việc.

Dòng có nội dung

```
// put your setup code here, to run once.
```

là một *comment* (chú thích), để cho bạn biết điều gì đang diễn ra. Trình biên dịch bỏ qua mọi dòng bắt đầu bằng //.

Trước khi bắt đầu viết code mới để sửa template, tôi gợi ý bạn mở menu **File** trong IDE, vào Preferences, và tìm tuỳ chọn **Display line**

**numbers. Click vào ô đánh dấu (check-box) bên cạnh nó, vì tôi sẽ**

nhắc đến số dòng trong các ví dụ lập trình sau đây.

Giờ trong cửa sổ soạn thảo, bạn có thể xoá các dòng comment (nhưng đừng xoá các câu lệnh khác hay dấu ngoặc nhọn). Hãy viết một chương trình nhỏ mà tôi đã in lại trong Hình 29-8.

Nếu bạn đã từng quen với Arduino, bạn sẽ rên rỉ tự nhủ, “Ôi không, lại bài kiểm tra blink kinh điển!” Đúng vậy, và đó là lý do tôi đặt tiêu đề phụ cho phần này là “Bài kiểm tra Blink kinh điển của Arduino.” Đó là chương trình mà hầu như ai cũng dùng làm bài tập khởi đầu, dù tôi đã thay đổi các giá trị delay. Tôi sẽ sớm đến với một dự án thú vị hơn.

Lưu ý rằng trong font Consola tôi dùng cho chương trình này, số không có một đường chéo xuyên qua để phân biệt với chữ O hoa.

Khi bạn bắt đầu gõ, bạn sẽ thấy trình soạn thảo đang giúp bạn bằng cách kiểm tra lỗi. Một thuật ngữ như `pinMode` là một *reserved word* (từ khoá dành riêng) của Arduino, vì nó có ý nghĩa đặc biệt. Mọi reserved word đều *case-sensitive* (phân biệt chữ hoa chữ thường), nghĩa là pinmode hay Pinmode không giống `pinMode`, và sẽ không chạy. Nếu bạn gõ một lệnh đúng, IDE hiển thị nó bằng màu đỏ gỉ sắt (rusty-red). Nếu bạn gõ không đúng, chữ sẽ vẫn màu đen.

Từ `OUTPUT` cũng quan trọng. Nếu bạn gõ nó là output hay Output, đó không giống `OUTPUT`. Khi bạn gõ đúng, từ đó sẽ đổi từ màu đen sang màu xanh ngọc (aqua-blue).

Dấu chấm phẩy đánh dấu kết thúc của lệnh.

- Phải có dấu chấm phẩy ở cuối mỗi lệnh. Luôn luôn! Đừng quên!

Bạn có thể ấn Enter ở cuối mỗi dòng, để bắt đầu một dòng mới.

Chương trình của bạn sẽ không được định dạng chính xác như của tôi, nhưng bạn có thể tạo định dạng dễ dàng. Vào menu **Tools** và chọn **Auto Format**. Như tôi đã nhắc trước đây, trình biên dịch sẽ bỏ qua khoảng trắng thừa, nhưng thụt lề hữu ích cho bạn, vì chúng cho thấy cấu trúc của chương trình.

![](images/fig502.png)

*Hình 29-8. Bài kiểm tra blink kinh điển: Bước đầu tiên vào lập trình Arduino.*

Giờ, các câu lệnh trong chương trình có nghĩa là gì?

`loop()` ở dòng 5 là tên của một phần đi sau phần setup. Ngay khi chương trình được nạp vào Arduino, nó sẽ bắt đầu chạy tự động, và sau khi chip xử lý xong phần setup, nó sẽ lặp lại phần `loop()` vô thời hạn, cho đến khi nguồn bị ngắt.

Ở dòng 6, `digitalWrite` là một lệnh để điều chỉnh output của một chân. Chân nào? Tôi chỉ định 13. Nếu bạn xem lại Hình 29-2, bạn sẽ thấy các số trắng nhỏ được in trên board cạnh header đen ở phía trên ảnh. Các chân input và output lập trình được đánh số từ 0 đến 13, và tôi chọn dùng chân 13, nằm ngay cạnh **GND**, chân negative-ground.

Chân **GND** có thể được dùng kết hợp với các chân digital. Một chương trình có thể bảo microcontroller đặt một chân ở trạng thái `HIGH`, lúc đó nó sẽ cấp voltage dương. Current sẽ đi từ chân, qua một linh kiện nhỏ như LED, và vào chân **GND**.

Chương trình của tôi bảo Arduino rằng Chân 13 sẽ là một digital output, và ở dòng 6 chương trình nói rằng chân này nên lên trạng thái `HIGH`.

`delay` bảo Arduino chờ và không làm gì. Trong bao lâu? `1000` nghĩa là 1,000 mili giây. Có 1,000 mili giây trong một giây, nên Arduino sẽ chờ một giây. Trong thời gian đó, chân 13 sẽ giữ mức high.

Tôi nghĩ bạn có thể tự hiểu dòng 8 và 9 có nghĩa là gì. Giờ bạn đã sẵn sàng cho bước tiếp theo.

## Kiểm tra và biên dịch

Kéo menu **Sketch** trong IDE xuống và chọn **Verify/**

**Compile. IDE xem xét code của bạn, và nếu nó thấy bất kỳ**

vấn đề nào, nó phàn nàn về chúng trong một vùng màu đen ở dưới cùng cửa sổ IDE. Bạn có thể đưa chuột tới lề ngang giữa hai vùng và kéo nó lên để làm vùng đen lớn hơn.

Giả sử bạn mắc lỗi: Bạn gõ Digital Write thay vì `digitalWrite`. Khi bạn thử biên dịch chương trình, bạn sẽ nhận một thông báo chỉ bạn đến `6:3:error`. Điều đó nghĩa là dòng sáu, bắt đầu từ ký tự thứ ba (hai ký tự đầu là khoảng trắng, giả sử bạn đã dùng Auto Format).

Bạn phải sửa văn bản chương trình cho đến khi có thể Compile/ Verify mà không có lỗi nào.

## Upload và chạy

Giờ kéo menu **File** xuống, và chọn **Upload**. Cá nhân tôi nghĩ hình dung rằng mình đang tải xuống (download) từ chiếc máy tính lớn vào chiếc Arduino nhỏ thì hợp lý hơn, nhưng ai cũng gọi nó là upload, và đành vậy thôi.

Nếu upload thành công, bạn sẽ thấy một thông báo nhỏ xíu ghi **Done Uploading** ngay trên cửa sổ lỗi màu đen.

Giờ nhìn vào board Arduino, và chương trình của bạn đã đang chạy, làm LED vàng trên board sáng một giây và tắt một phần mười giây, theo đúng các lệnh trong chương trình. LED vàng tình cờ được mắc song song với Chân 13.

Bạn sẽ cần nối một breadboard với board Uno, và tôi muốn bạn làm việc đó ngay bây giờ. Hình 29- 9 cho thấy ý tôi. Đây là một trường hợp mà những jumper dẻo nhỏ có phích cắm ở mỗi đầu tỏ ra hữu ích, nhưng hookup wire cũng dùng tốt. Bạn có thể thấy một kết nối chạy từ Chân 13 trên header của Arduino, qua một LED và một resistor nối tiếp, rồi trở về **GND** trên header. Giờ LED của bạn đang nháy đồng bộ với LED vàng trên board Arduino.

Điều này có vẻ là một thành tựu nhỏ sau khi trải qua nhiều bước như vậy, nhưng ta phải bắt đầu từ đâu đó, và một LED nháy thường là nơi lập trình microcontroller bắt đầu. Hơn nữa, nó cho phép bạn thử nghiệm bằng cách thay đổi tham số. Trong cửa sổ IDE, đổi câu lệnh delay đầu tiên ở dòng 7 thành

![](images/fig503.png)

*Hình 29-9. Nối board Arduino với một breadboard.*

```
delay(100);
```

Tốc độ nháy của các LED chưa thay đổi, vì bạn vẫn phải biên dịch lại code và upload nó lên Arduino. (Thực ra nếu bạn chỉ chọn tuỳ chọn **Upload**, việc biên dịch sẽ diễn ra tự động.)

Giờ LED chỉ sáng trong một phần mười (one-tenth) giây. Bạn thấy đấy, một khi đã trải qua phiền toái viết một chương trình, việc chỉnh nó rất dễ. Nếu bạn dùng 555 timer để làm việc này, bạn sẽ phải thay resistor hay capacitor và tra thời lượng xung trong một bảng.

Đây là tóm tắt những gì có lẽ bạn đã học được cho đến giờ, và những gì bạn phải làm để lập trình Arduino:

- Bắt đầu một chương trình mới (hay “sketch”). Chọn tuỳ chọn **New** từ menu **File** nếu cần.

- Mọi chương trình phải bắt đầu bằng một hàm `setup`, hàm này sẽ chỉ chạy một lần.

- Khai báo số hiệu của một chân digital, và chế độ của nó, bằng lệnh `pinMode`.

- Chế độ của một chân có thể là `INPUT` hoặc `OUTPUT`.

- Một số số hiệu chân không hợp lệ. Hãy nhìn board Uno để thấy hệ thống đánh số được dùng.

- Một cặp dấu ngoặc nhọn phải bao quanh mọi thủ tục hoàn chỉnh trong chương trình. Chúng có thể nằm trên các dòng riêng, vì trình biên dịch bỏ qua ngắt dòng.

- Mọi lệnh trong một thủ tục phải kết thúc bằng dấu chấm phẩy.

- Mọi chương trình Arduino phải chứa một hàm `loop`, hàm này sẽ chạy lặp đi lặp lại.

- `digitalWrite` là một lệnh làm cho một chân được đặt làm output có trạng thái được chỉ định là `HIGH` hoặc

```
LOW.
```

- `delay` làm Arduino không làm gì trong một số mili giây (phần nghìn giây) được chỉ định.

- Bạn có thể coi các số trong ngoặc đơn sau một lệnh là *tham số* (parameters) bảo Arduino lệnh đó phải được áp dụng thế nào.

- Dùng tuỳ chọn **Verify/Compile** trong menu **Sketch** để kiểm tra chương trình trước khi upload nó lên Arduino.

- Bạn phải sửa mọi lỗi được tìm thấy trong thao tác **Verify/Compile**.

- Reserved word là một bộ từ vựng các lệnh mà Arduino hiểu. Bạn phải viết chúng đúng chính tả. Chữ hoa được coi là khác chữ thường.

- Sau khi bạn upload chương trình, nó sẽ bắt đầu chạy tự động, và sẽ tiếp tục chạy cho đến khi bạn ngắt nguồn của board hoặc upload một chương trình mới.

- Có một nút Reset (một tactile switch) cạnh đầu nối USB trên board Uno. Khi bạn ấn nó, Arduino khởi động lại chương trình từ đầu.

## Cẩn thận: Mất code

Nếu bạn sửa chương trình và upload nó lên microcontroller, phiên bản mới sẽ *ghi đè* (overwrite) phiên bản cũ. Nói cách khác, phiên bản cũ bên trong microcontroller sẽ bị xoá. Nếu bạn không lưu chương trình trên máy tính dưới một tên file khác, nó có thể mất vĩnh viễn. Hãy rất cẩn thận khi upload các chương trình đã sửa. Lưu mỗi phiên bản trên máy tính, dưới một tên mới, là một biện pháp phòng ngừa khôn ngoan. Ngoài ra, hãy nhớ:

- Sau khi các lệnh chương trình đã được upload vào microcontroller, không có cách nào đọc chúng ra lại.

IDE tự động lưu chương trình trong máy tính của bạn, và đặt cho nó một tên mặc định lấy từ ngày bạn viết nó. Dĩ nhiên bạn có thể kéo menu **File** xuống và chọn **Save As . . .** để dùng tên file của riêng mình.

Không được dùng khoảng trắng trong tên file tạo trên Arduino.

## Nguồn điện và bộ nhớ

Có thể bạn đang thắc mắc điều gì xảy ra với chương trình bên trong microcontroller khi bạn ngắt board Arduino khỏi máy tính.

- Microcontroller cần nguồn điện để chạy chương trình. Nhưng:

- Microcontroller không cần nguồn điện để lưu chương trình. Chương trình được lưu tự động như dữ liệu trong một ổ flash.

- Nếu bạn muốn chạy chương trình khi board không nối với máy tính, bạn phải cấp nguồn qua socket tròn màu đen cạnh socket USB trên board.

- Nguồn có thể từ 7VDC đến 12VDC. Nó không cần được ổn áp, vì board Arduino có regulator riêng, giống LM7805 bạn đã dùng với chip logic. Regulator chuyển nguồn input của bạn thành 5VDC cho microcontroller. (Một số Arduino dùng 3.3VDC, nhưng Uno thì không.)

- Jack nguồn có đường kính 2.1mm, chân giữa dương. Bạn có thể mua một AC adapter 9V có loại phích đó trên dây output.

- Nếu bạn nối nguồn ngoài trong khi Arduino cũng đang nối với cáp USB, Arduino tự động dùng nguồn ngoài.

- Bạn có thể ngắt Arduino khỏi cổng USB bất cứ lúc nào, không cần bận tâm dùng tuỳ chọn “Safely Remove Hardware” có trong một số phiên bản Windows.

Về bộ nhớ trên board: Chip ATmega dùng cùng loại bộ nhớ không mất dữ liệu (nonvolatile) ghi lại được như trong ổ cứng solid-state. Dù loại này rất đáng tin cậy, vẫn có những điều chưa chắc chắn về độ bền của nó. Atmel bảo đảm nó cho 10,000 lần ghi, có cơ chế tự động khoá các vị trí bộ nhớ bị hỏng.

Con số này là dư dả với một thẻ nhớ cho điện thoại hay máy ảnh, nhưng một chương trình trong microcontroller có thể dùng một số vùng bộ nhớ tích cực hơn. Điều này có phải là yếu tố đáng kể không tuỳ thuộc vào loại ứng dụng và tần suất dùng chip; nhưng không thể phủ nhận, một microcontroller không có độ tin cậy cực cao của một chip logic kiểu truyền thống (traditional-style). Điều này có quan trọng không? Tôi không nghĩ vậy, nhưng bạn phải tự quyết định.

## Các vấn đề về Uno và Nano

Nano có thể lấy nguồn từ cáp USB, giống Uno, nhưng nó không có jack để nhận nguồn từ AC adapter. Nếu bạn muốn dùng Nano khi nó đã ngắt khỏi máy tính, bạn có thể cấp bất kỳ voltage chưa ổn áp nào từ 6VDC đến 20VDC vào Chân 30 (ghi nhãn **VIN**), hoặc nguồn 5VDC đã ổn áp vào Chân 27 (ghi nhãn **5V**).

Nếu bạn mắc lỗi thì sao? Nếu bạn vô tình đặt voltage cao hơn vào Chân 27, bạn có thể làm hỏng chip. Nếu bạn vô tình đặt 5V vào Chân 30, sẽ không có gì xảy ra. Do đó, dùng nguồn 5V đã ổn áp an toàn hơn, theo cùng cách như khi cấp nguồn cho một chip logic.

Nếu bạn nối Nano với nguồn ngược chiều thì sao? Có lẽ bạn sẽ có một chiếc Nano chết. Nếu bạn dùng Uno, đó sẽ là một chiếc Uno chết.

Nếu bạn mua phiên bản Uno có microcontroller cắm socket, có thể bạn hình dung rằng sau khi lập trình microcontroller, bạn chỉ cần rút nó khỏi socket và cấy ghép nó vào bất cứ đâu bạn thích. Tiếc là có vài trục trặc nhỏ đi kèm với việc này, mà bạn có thể tìm hiểu bằng cách đọc cuốn sách tựa đề *Make: AVR Programming* của Elliot Williams. Nếu bạn sẵn lòng xử lý các vấn đề này, bạn sẽ chỉ cần một board Uno, trong khi bạn có thể mua nhiều chip Atmel rất rẻ. Thực ra, mỗi chip có thể có giá bằng một phần mười (one-tenth) giá một board Uno.

Cắm một chip vào board, lập trình nó, tháo nó ra, và dùng nó trong một dự án độc lập. Cắm một chip khác vào board, chuyển một chương trình khác vào nó, và dùng nó trong một dự án khác. Cứ thế.

Nếu bạn dùng board Nano, cả cụm phải giữ nguyên một khối. Bạn có thể cắm nó vào breadboard, nhưng nếu muốn tạo nhiều bản sao chương trình microcontroller, mua thêm board Nano sẽ đắt hơn nhiều so với mua nhiều chip microcontroller ATmega.

## Tại sao không dùng Arduino cho mọi thứ?

Giờ bạn đã nếm thử quá trình viết một chương trình, và bạn có thể thấy Arduino điều khiển được nhiều loại linh kiện, có thể bạn đang nghĩ rằng lẽ ra mình đã tiết kiệm được thời gian bằng cách dùng microcontroller trong các dự án như báo động đột nhập hay Unlocker.

Tôi không chắc về việc tiết kiệm thời gian, nhưng lẽ ra bạn đã có thể thêm nhiều tính năng hơn cho các mạch đó. Ví dụ, xử lý một mã khoá gồm các số theo thứ tự sẽ tương đối dễ, và bạn cũng có thể hiển thị những thông báo nhỏ trên màn hình LCD.

Điều này khiến microcontroller rất hấp dẫn, nhưng dĩ nhiên chẳng có gì miễn phí. Bạn phải học và hiểu một ngôn ngữ lập trình, sau đó bạn phải làm thêm các bước viết và debug code. Mọi ngôn ngữ đều có vài điểm kỳ quặc và giới hạn, và dần dần bạn đụng phải chúng, điều này có thể gây bực bội. Tài liệu ngôn ngữ có thể không tốt lắm, và nếu bạn tìm lời khuyên trên mạng, có thể nó không phải điều bạn muốn, hoặc có thể nó sai.

Rốt cuộc có thể bạn thấy microcontroller bạn chọn không có tất cả các khả năng bạn thực sự cần, nên bạn bị cám dỗ nâng cấp lên một chip mạnh hơn mà nhà sản xuất đã giới thiệu—hoặc một chip của nhà sản xuất khác. Giờ bạn phải học một phiên bản mới của ngôn ngữ lập trình, hoặc một ngôn ngữ khác.

Nhiều người sẵn lòng xử lý các vấn đề này vì microcontroller mở ra rất nhiều khả năng. Thực ra, một số tác vụ vốn không thực tế hoặc gần như bất khả thi với các linh kiện rời kiểu cũ (old-school) lại tương đối dễ với microcontroller, một khi bạn thông thạo một ngôn ngữ lập trình. Tôi sẽ đưa ra vài so sánh ở trang sau.

## Lập trình hay không lập trình

**Ưu điểm của linh kiện rời:**

- Đơn giản.

- Kết quả tức thì.

- Không cần ngôn ngữ lập trình.

- Rẻ, với mạch nhỏ.

- Kiến thức hôm nay vẫn còn đúng ngày mai.

- Tốt hơn cho các ứng dụng analog như âm thanh.

- Một số vẫn cần đến khi dùng microcontroller.

**Nhược điểm của linh kiện rời:**

- Chỉ có khả năng thực hiện một chức năng.

- Thiết kế mạch đầy thử thách với các ứng dụng liên quan đến logic số.

- Không dễ mở rộng. Mạch lớn khó lắp.

- Sửa đổi một mạch có thể khó hoặc thậm chí bất khả thi.

- Nhiều linh kiện hơn trong một mạch nói chung cần nhiều điện hơn.

**Ưu điểm của microcontroller:**

- Linh hoạt, có thể thực hiện nhiều chức năng.

- Bổ sung hay sửa đổi một mạch có thể dễ dàng (chỉ cần viết lại chương trình).

- Các thư viện ứng dụng trực tuyến khổng lồ và đa dạng, có sẵn miễn phí.

- Lý tưởng cho các ứng dụng liên quan đến logic phức tạp.

**Nhược điểm của microcontroller:**

- Cần kỹ năng lập trình đáng kể.

- Quá trình phát triển tốn thời gian (Time-consuming).

- Công nghệ đang tiến triển, đòi hỏi quá trình học tập liên tục.

- Mỗi microcontroller có các tính năng riêng, đòi hỏi nghiên cứu và ghi nhớ.

- Phức tạp hơn nghĩa là có nhiều thứ có thể trục trặc hơn.

- Cần máy tính để bàn hoặc laptop, và chỗ lưu trữ dữ liệu cho chương trình.

- Dữ liệu có thể bị mất do vô ý.

- Output current hạn chế so với các thiết bị TTL như 555 timer.
