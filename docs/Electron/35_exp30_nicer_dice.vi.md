# Thí nghiệm 30: Xúc xắc xinh hơn

Giờ tôi sẽ đi qua các bước để xây dựng một chương trình tham vọng hơn một chút, mô phỏng dự án Xúc xắc xinh mà tôi đã mô tả trong Thí nghiệm 23. Thay vì chip logic, tôi có thể dùng các câu lệnh “if” với toán tử logic trong một chương trình microcontroller. Tôi có thể thay thế vài món phần cứng bằng một chục dòng code máy tính, và một microcontroller sẽ loại bỏ nhu cầu dùng bất kỳ chip nào khác trong mạch này. Đây là một ví dụ tuyệt vời về một ứng dụng phù hợp. (Dĩ nhiên, nó vẫn cần một số LED và resistor nối tiếp.)

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, test lead, multimeter.

- LED thông dụng (7).

- Resistor, 470 ohm (7).

- Board Arduino Uno (1).

- Tuỳ chọn: Board Arduino Nano thay cho Uno (1).

- Cáp USB có đầu nối A-type và B-type ở hai đầu (1).

- Tuỳ chọn: Cáp USB có đầu nối mini, cho board Nano (1).

- Laptop hoặc máy tính để bàn có một cổng USB trống (1).

- Tactile switch (1).

## Giới hạn của Học bằng Khám phá

Học bằng Khám phá hiệu quả khi bạn đang làm quen với một linh kiện điện tử. Bạn có thể đặt nó lên breadboard, cấp điện, và xem điều gì xảy ra. Ngay cả khi đang thiết kế một mạch, bạn có thể dùng chút thử và sai và chỉnh sửa trong lúc làm.

Viết chương trình không hẳn như vậy. Nếu bạn cứ lao vào mà không lên kế hoạch trước, bạn có thể phí rất nhiều thời gian—nên trong dự án cuối cùng này, tôi sẽ mô tả quá trình lập kế hoạch.

## Tính ngẫu nhiên

Câu hỏi đầu tiên có vẻ hiển nhiên: “Tôi thực sự muốn một chương trình xúc xắc điện tử làm gì?”

Tôi muốn nó chọn một số ngẫu nhiên từ 1 đến 6, rồi hiển thị mẫu LED tương ứng. Số ngẫu nhiên trong phiên bản dùng chip được chọn bởi người chơi ấn một nút để ngắt việc đếm nhanh vào một thời điểm tuỳ ý. Arduino có thể tự mình chọn một số ngẫu nhiên cho tôi không?

Để trả lời một câu hỏi như thế này, bước đầu tiên là xem trang web Arduino, nơi bạn có thể tìm thấy một phần tham khảo ngôn ngữ. Nó không đầy đủ như tôi muốn, nhưng là một điểm khởi đầu. Hiện bạn có thể tìm nó từ trang chủ Arduino bằng cách click tab **Documentation** và chọn **Reference**. Ở đây bạn sẽ thấy một tiêu đề phụ cho **Random Numbers, dùng một** hàm `random()`.

Hầu như mọi ngôn ngữ máy tính đều có cách tạo ra các số theo kiểu có vẻ ngẫu nhiên, dù thực ra nó được làm bằng vài công thức toán học. Nếu tôi dùng tính năng này trong ngôn ngữ Arduino C, người dùng chỉ cần ấn một nút, Arduino sẽ chọn một số từ 1 đến 6, chương trình của tôi sẽ chuyển nó thành phần hiển thị LED, và thế là xong. Hoàn tất công việc!

Rồi nếu người chơi cần “gieo xúc xắc” lần thứ hai, một lần ấn nút (button-press) nữa sẽ làm việc đó.

Nghe rất tiện—nhưng giờ tôi đang tự hỏi liệu nó trông có ổn không. Một số hiện ra ngay lập tức có thể khiến người ta nghi rằng nó không thực sự ngẫu nhiên. Quay lại phiên bản phần cứng của dự án này, có lẽ cách nó hoạt động là một tính năng hay, như một máy đánh bạc slot machine ở Las Vegas, khi nó hiển thị một loạt mẫu nhoè nhanh và mời người chơi dừng chuỗi.

Tuy nhiên, một slot machine thật hiển thị một chuỗi ngẫu nhiên không bị nhoè. Các biểu tượng hiện ra vừa đủ nhanh để gây thèm muốn, và bạn có thể cố dừng phần hiển thị khi nó cho bạn thấy thứ bạn muốn.

Tôi thích ý tưởng đó, nên tôi sẽ dùng hàm `random()` tích hợp sẵn (built-in) trong Arduino C để chọn một chuỗi số có vẻ ngẫu nhiên, rồi người dùng có thể ấn một nút để dừng chuỗi.

Được. Rồi sao nữa?

Thêm một nút khác để khởi động lại phần hiển thị số nhanh thì sao? Không, việc đó không cần: cùng một nút có thể làm. Ấn một lần để dừng, ấn lần nữa để khởi động lại.

Đây là điều tôi muốn microcontroller làm. Giờ tôi phải tìm ra cách làm.

## Pseudocode

Trước khi viết một chương trình thực sự, tôi thích viết *pseudocode* (mã giả), là một chuỗi câu lệnh bằng tiếng Anh sẽ dễ dàng được chuyển thành ngôn ngữ máy tính. Vậy, đây là kế hoạch pseudocode của tôi cho chương trình mà tôi sẽ gọi là Xúc xắc xinh hơn. Hãy nhớ rằng microcontroller sẽ thực thi các lệnh này rất nhanh.

**Bước 1 . Chọn một số ngẫu nhiên. Bước 2 . Chuyển nó thành một mẫu chấm xúc xắc, và làm sáng**

các LED tương ứng.

**Bước 3 . Kiểm tra xem một nút đã được ấn chưa. Bước 4 . Nếu chưa có nút nào được ấn, quay lại**

Bước 1 để chọn một số khác và lặp lại.

Nếu một nút đã được ấn:

**Bước 5 . Ngừng cập nhật phần hiển thị. Bước 6 . Chờ người chơi ấn nút lần thứ**

hai. Rồi quay lại Bước 1 và lặp lại.

Bạn có thấy vấn đề gì với chuỗi này không? Hãy thử hình dung nó từ góc nhìn của microcontroller. Bạn có mọi thứ cần thiết để hoàn thành công việc không?

Không, thực ra là không, vì thiếu một số lệnh. Bước 2 nói, “làm sáng các LED tương ứng,” nhưng—không có lệnh nào ở đâu để tắt chúng!

- Máy tính *chỉ* làm điều bạn bảo nó làm.

Nếu tôi muốn các LED đang sáng được tắt trước khi một mẫu mới được hiển thị, tôi phải thêm một lệnh làm việc đó.

Tôi nên đặt nó ở đâu? Có lẽ ngay trước khi mẫu mới được chọn và hiển thị. Tôi sẽ đưa nó vào làm Bước 0:

**Bước 0 . Tắt mọi LED đang sáng.**

Nhưng—làm sao microcontroller biết LED nào đang sáng? Nó sẽ phải lưu mẫu hiện tại trong bộ nhớ. Điều đó sẽ làm tăng độ phức tạp của chương trình, nên tôi nghĩ một giải pháp tốt hơn là bảo microcontroller tắt *tất cả* các LED bằng cách làm mọi chân output xuống low, bất kể ngay lúc này chúng đang sáng hay tắt.

Microcontroller sẽ phí thêm một chút thời gian tuân theo lệnh tắt những LED vốn đã tắt. Điều này có quan trọng không?

Trong những ngày rất sơ khai của máy tính, khi bộ xử lý còn chậm, ai cũng phải tối ưu chương trình để tránh mọi độ trễ dù nhỏ nhất. Nhưng những ngày đó đã qua, và ngay cả một microcontroller nhỏ cũng có thể phí vài chu kỳ xử lý chỗ này chỗ kia. Tôi sẽ tắt mọi LED, bất kể trạng thái hiện tại của chúng, và Bước 0 sẽ trông như thế này:

**Bước 0 . Tắt tất cả các LED.**

## Input từ nút

Danh sách lệnh pseudocode còn thiếu gì nữa không? Có, và việc này sẽ khó hơn. Có một vấn đề về nút.

Một lần nữa, tôi cần hình dung điều tôi muốn chương trình làm, và cần một chút trí tưởng tượng. Hãy hình dung thế này:

- Phần hiển thị nhanh đang quay vòng qua các số rất nhanh.

- Người chơi ấn một nút để dừng nó. Phần hiển thị dừng lại.

- Người chơi thả nút và quan sát phần hiển thị.

- Rồi người chơi ấn nút lần nữa, và phần hiển thị nhanh tiếp tục.

Tôi thấy một vấn đề ở đây. Phần hiển thị sẽ tiếp tục nhanh đến mức ngón tay người chơi vẫn còn trên nút—nên phần hiển thị sẽ lại dừng, vì nút vẫn đang được ấn.

Vậy—khi nút được ấn lần thứ hai, để khởi động lại phần hiển thị, có lẽ tôi sẽ không thực sự khởi động lại nó cho đến khi người chơi thả nút. Nhưng điều đó không đúng, vì nó ngược trực giác (counter-intuitive). Người ta mong điều gì đó xảy ra khi họ ấn một nút, không phải khi họ thả nó.

Chà—có lẽ người chơi có thể học được rằng phải thả nút thì phần hiển thị mới tiếp tục!

Tôi không nghĩ vậy. Một chương trình không bao giờ nên ép một người làm điều gì đó không tự nhiên. Chương trình phục vụ con người, chứ không phải ngược lại.

Có thể bạn nghĩ việc này đang trở nên hơi vất vả, với quá nhiều chi tiết. Trong trường hợp đó tôi phải nói, “Lập trình là việc chú trọng chi tiết (detail-oriented).” Nó là như vậy.

Dĩ nhiên bạn có thể bỏ ngang và tìm trên mạng các chương trình mô phỏng xúc xắc. Tôi chắc bạn sẽ tìm thấy hàng chục chương trình. Nhưng khi đó bạn sẽ không có được sự hài lòng khi tự làm, và nếu có ai hỏi bạn “Bạn có viết chương trình này không?” bạn sẽ phải thừa nhận rằng người khác đã viết nó.

Dù sao, vấn đề về nút không quá khó. Tôi nghĩ điều tôi cần là phần hiển thị tiếp tục, và trong một hai giây đầu, chương trình không quan tâm người chơi có còn đang ấn nút hay không, vì nó bỏ qua nút hoàn toàn. Cho mục đích này, tôi sẽ cần microcontroller đếm vài giây. Như thế này:

**Trước Bước 0: Đặt một timer bên trong về không, và cho**

nó bắt đầu chạy.

[các bước khác]

**Bước 4 . Nếu nút được ấn, AND đồng hồ đã**

đếm quá 2 giây, thì kiểm tra nút.

Nhưng vẫn còn một vấn đề nữa: Contact bounce. Microcontroller đủ nhanh và nhạy đến mức nó dễ hiểu nhầm contact bounce là nhiều lần ấn nút.

Toàn bộ chuyện ấn nút (button-pressing) hoá ra phức tạp hơn tôi tưởng, nên tôi sẽ đặt nó vào một routine nhỏ riêng. Pseudocode sẽ trông như thế này (dùng **BR** để phân biệt các lệnh của button routine với phần chính của chương trình):

**BR 1 . Bỏ qua nút trong một khoảnh khắc ngắn trong khi các**

tiếp điểm của nó ổn định sau khi được ấn.

**BR 2 . Giờ theo dõi nút và chờ cho đến khi nó**

được thả.

**BR 3 . Giờ bỏ qua nút trong một khoảnh khắc ngắn trong khi**

các tiếp điểm của nó ổn định sau khi được thả.

**BR 4 . Theo dõi nút và chờ cho đến khi nó được ấn**

lần nữa.

**BR 5 . Giờ quay về routine chính và tiếp tục phần**

hiển thị ngẫu nhiên.

Tôi nghĩ cách này sẽ hiệu quả. Chỉ còn một câu hỏi: Microcontroller có thể đếm giây như một đồng hồ bấm giờ không?

## Đồng hồ hệ thống

Nếu bạn xem phần tham khảo ngôn ngữ, bạn sẽ thấy có một hàm `millis()` đo mili giây. Nó bắt đầu từ không mỗi khi một chương trình khởi chạy, và có khả năng đếm tới một số lớn đến mức phải khoảng 50 ngày trôi qua nó mới chạm giới hạn.

Hay đấy, nhưng Arduino không cho phép chương trình reset đồng hồ hệ thống về không. Nó tự động bắt đầu khi chương trình bắt đầu, và không dừng cho đến khi chương trình kết thúc.

Tôi có thể xử lý việc này thế nào? Theo cùng cách tôi dùng chiếc đồng hồ trên tường bếp, trong đời thực, khi tôi muốn luộc một quả trứng chín kỹ (hard-boiled).

Trước tiên, tôi nhìn đồng hồ và nhẩm ghi nhớ thời điểm nước bắt đầu sôi.

Vào con số đó, tôi cộng số phút tôi muốn, và ghi nhớ tổng. Đây sẽ là thời điểm dừng của tôi.

Khi đồng hồ đạt thời điểm dừng, tôi vớt trứng ra khỏi nước.

Giả sử bây giờ là 5:02pm và tôi muốn luộc trứng trong bảy phút. Tôi tự nhủ, “5:02 cộng bảy phút là 5:09, nên tôi sẽ nhớ 5:09 và vớt trứng ra lúc đó.”

Cách làm việc này trong chương trình xúc xắc là dùng một phần bộ nhớ nhỏ gọi là *biến* (variable), để ghi nhớ thời điểm dừng. Bạn có thể coi một biến như một chiếc hộp có nhãn ở bên ngoài và một con số ở bên trong. Tôi có thể tự đặt một cái tên để ghi lên nhãn, và trong trường hợp này tôi sẽ đặt tên biến là `ignore`, vì nó sẽ chỉ định chương trình nên bỏ qua nút trong bao lâu.

Ở đầu vòng lặp, tôi sẽ bảo chương trình xem giá trị hiện tại của đồng hồ hệ thống. Tôi sẽ cộng 2,000 vào đó (nghĩa là 2,000 mili giây) và đặt kết quả vào trong hộp có nhãn `ignore`. Đây sẽ là giới hạn thời gian mục tiêu của tôi. Rồi trong khi chương trình đang chạy, nó sẽ liên tục kiểm tra đồng hồ hệ thống xem đã vượt giới hạn chưa.

Giờ tôi có một Bước 4 mới:

**Bước 4 . Nếu đồng hồ hệ thống vượt giới hạn** `ignore`, `AND` nút được ấn, thì ghé qua button routine.

## Bản pseudocode cuối cùng

Ghi nhớ tất cả các vấn đề này, đây là chuỗi sự kiện đã sửa và, tôi hy vọng, là cuối cùng:

**Setup: Đặt giá trị** `ignore` bằng giá trị timer, cộng 2,000.

**Bước 0 . Tắt tất cả các LED. Bước 1 . Chọn một số ngẫu nhiên. Bước 2 . Chuyển nó thành một mẫu chấm xúc xắc, và làm sáng**

các LED tương ứng.

**Bước 3 . Kiểm tra xem nút đã được ấn chưa.**

**Bước 4 . Nếu nút đã được ấn** `AND` đồng hồ hệ thống đã vượt giá trị `ignore`, thì ghé qua button routine. Nếu không, quay lại Bước 0.

Button routine:

**BR 1 . Chờ một khoảnh khắc ngắn trong khi các tiếp điểm**

của nút ổn định.

**BR 2 . Theo dõi nút và chờ cho đến khi nó được thả. BR 3 . Sau khi nó được thả, chờ một khoảnh khắc ngắn trong khi**

các tiếp điểm của nó ổn định.

**BR 4 . Theo dõi nút, chờ cho đến khi nó được ấn lần nữa.**

**BR 5 . Reset biến** `ignore` về thời gian hiện tại, cộng 2,000.

**BR 6 . Quay về routine chính và tiếp tục phần hiển thị**

ngẫu nhiên.

Bạn có nghĩ nó sẽ chạy không? Hãy cùng tìm hiểu.

## Bố trí phần cứng

Hình 30-1 cho thấy bảy LED được đi dây trên breadboard để hiển thị các chấm trên một con xúc xắc. Khái niệm giống như trong dự án Xúc xắc xinh ban đầu, chỉ khác là giờ các LED đều được mắc song song, thay vì nối tiếp, vì Arduino có thể cấp nhiều dòng điện hơn một chip logic 74HCxx. Giờ tôi sẽ không phải lo cân bằng độ sáng của các LED.

- Một chân digital output trên Arduino Uno (hoặc Nano) có thể dễ dàng cấp 20mA. Mức tối đa tuyệt đối là 40mA, nhưng bạn nên tránh chạm tới giới hạn đó.

Khi tôi thử một LED đỏ tiêu chuẩn ở 5V với một resistor nối tiếp 470-ohm, nó chỉ lấy 6mA, nhưng sáng ở mức chấp nhận được. Khi một chân output điều khiển hai LED như vậy mắc song song, tổng dòng điện sẽ là 12mA, nên Arduino sẽ không gặp vấn đề gì.

Trong Hình 30-1, bạn có thể thấy cặp LED left-right sẽ được cấp nguồn bởi Chân 1 của microcontroller, Chân 2 sẽ cấp nguồn cho LED giữa, Chân 3 sẽ cấp nguồn cho hai LED góc, và Chân 4 sẽ cấp nguồn cho hai LED góc còn lại. Đó là những lựa chọn tuỳ ý của tôi. Trong khi đó, Chân 0 sẽ là một chân input, nối với pushbutton, và negative-ground sẽ đi tới chân **GND** trên Arduino.

Sau khi lắp các LED lên breadboard, đừng nối negative ground với board Uno vội. Upload chương trình trước thì an toàn hơn, vì Uno có thể đã có sẵn một chương trình khác cài trong nó, và tôi không biết nó có thể đã cấu hình các chân input/output thế nào.

- Bạn phải cẩn thận để mạch không đặt bất kỳ điện áp nào vào một chân digital được cấu hình làm output.

Tôi chỉ dùng các chân từ 0 đến 4 trong mạch này. Tôi có nên nối đất các chân không dùng của Arduino, theo cùng cách như khi dùng một chip logic không?

Tuyệt đối không!

- Các chân không dùng của Arduino phải được để thả nổi.

- Nếu một chân được cấu hình làm output, đừng bao giờ nối nó trực tiếp với đất. Việc này có thể gây hư hỏng vĩnh viễn.

![](images/fig504.png)

*Hình 30-1. Bảy LED được đi dây trên breadboard để hiển thị các mẫu chấm của một con xúc xắc.*

## Giờ, đến chương trình

Hình 30-2 cho thấy chương trình tôi đã viết để khớp với pseudocode. Trước tiên tôi sẽ đưa bạn qua quá trình gõ nó, rồi tôi sẽ giải thích các câu lệnh có nghĩa là gì trong ngôn ngữ Arduino C. Dĩ nhiên, bạn cần một sách hướng dẫn đầy đủ để học ngôn ngữ cho đúng cách; đây chỉ là một bản demo để gợi ý các khả năng.

Lưu ý rằng ở dòng 6, có một ký tự gạch dưới giữa từ `INPUT` và từ `PULLUP`; bạn ấn phím Shift cùng phím gạch nối để tạo dấu gạch dưới.

Ở dòng 23 có hai cặp đường thẳng đứng. Mỗi đường đôi khi được gọi là ký hiệu *pipe*. Trên bàn phím Windows, có lẽ bạn sẽ tìm thấy nó phía trên phím Enter. Bạn tạo nó bằng cách ấn Shift và ký tự \ (gạch chéo ngược).

Khi xong, chọn tuỳ chọn **Sketch > Verify/Compile** trong IDE để xem bạn có mắc lỗi nào không.

![](images/fig505.png)

*Hình 30-2. Mã nguồn chương trình Xúc xắc xinh hơn.*

Tiếc là ngôn ngữ Arduino C dùng nhiều dấu câu mà tôi thấy không trực quan, và một ký hiệu ngoặc nhọn thừa (hoặc thiếu một) sẽ khiến code của bạn không chạy. Bạn đơn giản phải xem xét từng dòng và so sánh rất cẩn thận với mã nguồn của tôi. Mã nguồn được sao chép-dán (copy-pasted) trực tiếp từ Arduino IDE, ngay sau khi tôi chạy nó thành công, nên tôi tin chắc nó không có lỗi (error-free).

Khi thao tác **Verify/Compile** không tìm thấy thông báo lỗi nào nữa, hãy “upload” chương trình. Giờ bạn có thể cắm dây đất nối breadboard với board Uno, và các LED sẽ bắt đầu nháy, vì Arduino luôn tự động bắt đầu chạy chương trình của nó. Chờ vài giây, rồi ấn nút, và phần hiển thị dừng lại, hiển thị một mẫu ngẫu nhiên. Ấn nút lần nữa, và phần hiển thị tiếp tục. Giữ nút, và sau khoảng thời gian “ignore” hai giây (two-second), phần hiển thị lại dừng. Pseudocode đã được triển khai thành công!

## Từng dòng một

Ba dòng đầu khai báo các biến tôi đã đặt ra cho chương trình này. Thuật ngữ `int` nghĩa là *integer* (số nguyên), là một số nguyên không có phần thập phân sau dấu chấm thập phân. Trong Arduino C, một integer phải có giá trị trong khoảng `-32,768` đến `+32,767`.

Tại sao lại là những con số kỳ lạ như vậy? Vì chúng được biểu diễn bên trong microcontroller dưới dạng số nhị phân 16-bit, và khoảng đó tình cờ là giới hạn của 16 bit.

Ở dòng 1, `spots` là tên của một biến sẽ lưu một số từ 1 đến 6, biểu diễn số chấm trên xúc xắc.

Ở dòng 2, biến `outpin` sẽ lưu giá trị của từng chân output nối với một hoặc hai LED. Khi `outpin` có giá trị 1, microcontroller có thể bật tắt các LED nối với Chân 1—và cứ thế.

Từ `long` nghĩa là “long integer” (số nguyên dài), được lưu trong 32 bit, và có thể có giá trị từ `-2,147,483,648` đến `2,147,483,647`. Tôi cần một long integer để lưu giá trị hiện tại của đồng hồ bên trong microcontroller, vì đồng hồ cũng dùng long integer, và giá trị của nó có thể lớn hơn 32,767 mili giây.

Tại sao không dùng long integer cho mọi thứ? Khi đó tôi sẽ không phải lo vượt giới hạn của một integer thông thường. Đúng, nhưng một long integer mất gấp đôi thời gian để xử lý (hoặc hơn), và chiếm gấp đôi bộ nhớ. Ta không có nhiều bộ nhớ trên microcontroller Atmel.

Nếu bạn thắc mắc làm sao tôi biết tất cả những điều này, tôi đã đọc nó trong phần tham khảo ngôn ngữ trên trang web Arduino. Bạn thực sự phải đọc tài liệu, để tự viết chương trình—đó là một chủ đề tôi sẽ bàn trong chương tiếp theo.

Phần `setup()`, bắt đầu ở dòng 5, bảo microcontroller tôi sẽ dùng mỗi chân thế nào.

Từ `PULLUP` bảo microcontroller dùng một pullup resistor bên trong để tôi không phải lắp một cái cùng với nút trên breadboard. Arduino có pullup resistor bên trong, đó là một tính năng hay, nhưng nó không có pulldown resistor. Điều này có nghĩa là một chân input sẽ được giữ ở mức high cho đến khi nút bên ngoài nối nó xuống đất. Trạng thái low trên chân input nghĩa là nút đã được ấn.

Sau phần setup, bạn đến từ `for` ở dòng 15. Đây là một cách rất cơ bản và tiện lợi để làm microcontroller đếm qua một chuỗi số, lưu mỗi số mới vào biến `outpin`. Cú pháp hoạt động như thế này:

- Reserved word `for` bảo microcontroller đếm từ một giá trị đến một giá trị khác, theo các bước được chỉ định.

- Tham số đầu tiên sau `for` là giá trị ban đầu sẽ được lưu vào biến `outpin`.

- Tham số thứ hai bảo microcontroller rằng nó có thể tiếp tục đếm, miễn là chưa chạm giới hạn này. Ký hiệu < nghĩa là “nhỏ hơn,” nên vòng lặp này sẽ tiếp tục đếm trong khi biến outpin có giá trị nhỏ hơn 5. Nói cách khác, nó sẽ đếm từ 1 đến 4. Hãy nhớ, tôi đang dùng các chân từ 1 đến 4 để làm sáng các LED.

- Tham số thứ ba là *bước tăng* (increment). Tức là, lượng mà vòng lặp cộng vào biến `outpin` mỗi lần nó quay vòng. Arduino C cho phép tôi chỉ định điều đó bằng hai ký hiệu ++, nên `outpin++` nghĩa là, “cộng 1 vào biến outpin trong mỗi chu kỳ.”

Một vòng lặp `for` cho phép bạn chỉ định đủ loại điều kiện. Nó cực kỳ linh hoạt. Vòng lặp này chỉ đếm từ 1 đến 4, nhưng nó có thể đếm dễ dàng từ 100 đến 400, hoặc bất kỳ khoảng nào bạn thích, giới hạn bởi kiểu integer dùng trong vòng lặp (`int` hoặc `long`).

Sau khi dòng 15 chỉ định cách vòng lặp sẽ chạy, một thủ tục theo sau ở dòng 16, giữa một cặp dấu ngoặc nhọn, bảo microcontroller phải làm gì trong mỗi chu kỳ của vòng lặp. Chỉ có một thao tác trong thủ tục này: ghi trạng thái `LOW` vào chân được chỉ định bởi biến `outpin`. Vì `outpin` sẽ đếm từ một đến bốn, vòng lặp `for` sẽ tạo output low trên các chân digital từ 1 đến 4.

Có lẽ giờ bạn thấy được tất cả chuyện này là về cái gì. Vòng lặp tắt mọi LED bằng cách đi lần lượt qua các chân output và làm chúng xuống low.

Thay vì một vòng lặp, lẽ ra tôi có thể dùng bốn lệnh riêng biệt này:

```
digitalWrite (1, LOW);
digitalWrite (2, LOW);
digitalWrite (3, LOW);
digitalWrite (4, LOW);
```

Nhưng tôi muốn giới thiệu với bạn khái niệm vòng lặp `for`, vì nó cơ bản và quan trọng. Nếu bạn muốn tắt chín LED thì sao? Hoặc nếu bạn muốn microcontroller nháy một LED 100 lần thì sao? Vòng lặp `for` thường là cách tốt nhất để làm một thủ tục hiệu quả, khi nó phải lặp lại chính nó.

Sau khi vòng lặp `for` đã xoá trắng phần hiển thị xúc xắc, ở dòng 18 bạn đến hàm `random()`, hàm chọn một số nằm giữa các giới hạn trong ngoặc đơn. Tôi muốn một giá trị xúc xắc từ 1 đến 6, nhưng cách Arduino hoạt động là chọn một số ngẫu nhiên từ giá trị dưới, đến giá trị trên trừ 1.

Giờ một giá trị ngẫu nhiên đã được chép vào biến `spots`, chương trình phải làm sáng số LED tương ứng. Các câu lệnh `if` xử lý việc này.

Ở dòng 20, `if` đầu tiên khá đơn giản. Nếu giá trị xúc xắc được chọn ngẫu nhiên là 6 chấm, đây sẽ là trường hợp duy nhất phải gửi giá trị high ra qua Chân 1, chân nối với các LED middle-left và middle-right.

Dấu bằng kép được dùng khi chương trình phải so sánh giữa hai giá trị. Dấu = đơn chỉ được dùng khi một giá trị đang được gán cho một biến, như ở dòng 18 trong mã nguồn.

Có lẽ bạn đang thắc mắc tại sao tôi không viết chương trình làm sáng các chấm góc cũng như các chấm giữa khi giá trị spots là 6. Đó là vì các chấm góc cũng phải được bật cho các giá trị xúc xắc khác, và giảm thiểu số phép kiểm tra `if` thì hiệu quả hơn. Bạn sẽ sớm thấy cách nó hoạt động.

`if` tiếp theo, ở dòng 23, dùng ký hiệu pipe mà tôi đã nhắc trước đây. Một cặp ký hiệu || nghĩa là `OR` trong Arduino C. Vậy, hàm này nói rằng nếu ta có giá trị xúc xắc là 1, `OR` 3, `OR` 5, ta làm sáng LED giữa, bằng cách đặt trạng thái high lên Chân 2.

`if` thứ ba, ở dòng 26, dùng ký hiệu > với nghĩa là với bất kỳ giá trị spots nào lớn hơn 3, làm sáng một cặp chấm chéo.

Ở dòng 29, chương trình nói rằng nếu giá trị spots lớn hơn 1, các LED đặt chéo còn lại phải được làm sáng.

Bạn có thể kiểm tra logic của các phép kiểm tra `if` này bằng cách xem lại các mẫu chấm trong dự án Xúc xắc xinh, ở Hình 23- 10. Các cổng logic trong hình đó được chọn để khớp với output nhị phân từ chip counter, nên chúng hơi khác các phép toán logic trong chương trình này. Dù vậy, các LED được ghép cặp theo cùng cách.

Sau các hàm `if`, tôi chèn một delay 20 mili giây, vì nếu không các LED nháy nhanh đến mức trông như chúng sáng suốt. Với delay, bạn có thể thấy chúng nháy, nhưng chúng vẫn quá nhanh để bạn dừng ở một số mình muốn—dù vậy, bạn có thể thử!

Có thể bạn muốn điều chỉnh giá trị delay thành một số cao hơn hoặc thấp hơn 20.

Giờ đến phần quan trọng: Phép kiểm tra `AND` có thể bảo microcontroller ghé qua button routine. Trong Arduino C, hai dấu và (viết là &&) được hiểu là một phép `AND` logic. Dòng 34 có thể được viết bằng ngôn ngữ thông thường như thế này:

If (đồng hồ hệ thống đã tiến quá giá trị mục tiêu trong biến ignore, AND input nút trên Chân 0 ở mức low) . . . `checkbutton`.

“checkbutton” là gì? Đó là tên tôi đặt cho button routine. Nó ở đâu? Tôi đặt nó ở cuối chương trình, ở dòng 38, đứng trước là một câu lệnh `void` khác.

Tôi không bắt buộc phải làm theo cách này. Lẽ ra tôi có thể đưa button routine vào phần chính của chương trình—nhưng tạo một phần riêng cho mỗi thủ tục là thói quen tốt, vì nó làm chương trình dễ hiểu hơn. Điều này sẽ giúp người khác hiểu nó, và cũng sẽ giúp chính bạn, khi bạn xem lại nó sáu tháng sau và không nhớ nó hoạt động thế nào.

Khái niệm của ngôn ngữ C là mỗi phần của chương trình là một khối riêng, và chương trình chạy chúng bằng cách `calling` (gọi) chúng khi bạn muốn. Hãy coi mỗi khối lệnh như một người giúp việc ngoan ngoãn chỉ làm một việc, như rửa bát hay đổ rác. Khi bạn cần thực hiện việc đó, bạn chỉ việc gọi người giúp việc theo tên.

Các khối được gọi đúng tên là `functions` (hàm), thứ bạn có thể tự viết. Tôi quyết định cách đúng để cấu trúc chương trình này là tách button routine ra thành một hàm. Tôi gọi nó là `checkbutton()` nhưng tôi có thể gọi nó bằng bất cứ tên gì, miễn là từ đó chưa được dùng cho mục đích nào khác.

`void checkbutton()` là `header` của hàm, sau đó thủ tục được chứa trong dấu ngoặc nhọn, như thường lệ.

Hãy nhớ rằng `LOW` là trạng thái trên Chân 0 khi nút được ấn; `HIGH` xảy ra khi nó được thả và pullup resistor tiếp quản. Cũng hãy nhớ rằng các LED đã được làm sáng sẽ vẫn sáng trong khi microcontroller đang xử lý hàm checkbutton. Các LED sẽ không bị tắt cho đến khi microcontroller quay lại vòng lặp `for` ở dòng 16, vòng lặp tắt chúng.

Tôi có thể mô tả hàm checkbutton như thế này:

- Chờ 50ms để contact bounce trong pushbutton dừng lại sau khi người chơi ấn nút.

- Giờ, trong khi nút đang được ấn, chờ nó được thả.

- Chờ thêm 50ms để contact bounce do thả nút gây ra kết thúc.

(Lúc này người chơi đang nhìn mẫu chấm, và chương trình đang chờ để bắt đầu hiển thị thêm các mẫu ngẫu nhiên, ngay khi người chơi ấn nút lần nữa.)

- Trong khi nút không được ấn, chờ nó được ấn lần nữa.

- Reset biến `ignore`.

Khi microcontroller đến cuối hàm, nó đi đâu? Quay lại dòng ngay sau dòng đã gọi hàm. Đó là dòng nào? Dòng 36. Ký hiệu ngoặc nhọn right-hand trên dòng đó bảo microcontroller rằng đây là kết thúc của hàm `loop()`, nhưng vòng lặp luôn lặp lại, nên hoạt động tiếp tục ở dòng 14, nơi có ký hiệu ngoặc nhọn left-hand tương ứng. Các LED được tắt, một số ngẫu nhiên mới được chọn, và hàm loop lặp lại.

Tài liệu Arduino C trên trang Arduino không nói gì về cấu trúc chương trình, có lẽ vì nó muốn giúp bạn bắt đầu làm cho mọi thứ diễn ra đơn giản nhất có thể. Vì vậy Arduino chỉ đơn giản bắt bạn dùng hàm `setup()` bắt buộc, theo sau là hàm `loop()`, rồi để bạn tự tìm hiểu về hàm. Nhưng cấu trúc rất quan trọng, vì ngay khi một chương trình bắt đầu lớn lên về kích thước, bạn thực sự cần chia nhỏ nó, để giữ nó khỏi trở thành một mớ hỗn độn phức tạp. Một tài liệu hướng dẫn ngôn ngữ C (C-language) tiêu chuẩn sẽ giải thích điều này chi tiết hơn.

Có một lợi ích khác khi chia chương trình thành các hàm. Bạn có thể lưu riêng các hàm, và dùng lại chúng trong các chương trình khác sau này. Hàm `checkbutton` có thể được dùng lại trong bất kỳ trò chơi nào mà bạn muốn dừng hành động bằng cách ấn một nút rồi khởi động lại nó bằng cách ấn nút lần thứ hai.

Tương tự, bạn có thể dùng hàm của người khác trong chương trình của mình, miễn là tác giả không hạn chế bạn làm vậy bằng cách giữ bản quyền. Bạn sẽ tìm thấy chúng trong các thư viện mà tôi đã nhắc đến. Dù tôi nghĩ việc mọi người tự viết chương trình là một ý tưởng tuyệt vời, chẳng có gì đáng xấu hổ khi dùng một hàm người khác viết để làm việc gì đó nhàm chán và đơn giản, như chép văn bản lên màn hình LCD. Có một nguyên tắc cơ bản ở đây:

- Sáng tạo là tốt.

Nhưng:

- Đừng phát minh lại bánh xe.

## Biện pháp phòng ngừa

Sau khi viết một chương trình và nạp nó vào Arduino, bạn có thể tiếp tục cấp nguồn cho nó từ cổng USB, hoặc bạn có thể bố trí board với nguồn riêng. Khi chọn cách thứ hai, tôi nghĩ nên ngắt kết nối USB trước khi bạn cấp nguồn từ một nguồn khác. Nếu bạn đặt điện áp vào sai chân, và cáp USB vẫn còn cắm, có nguy cơ làm hỏng chip giao tiếp USB bên trong máy tính của bạn.

Một số biện pháp phòng ngừa bổ sung có thể đáng để bạn cân nhắc. Hãy tìm trên mạng:

```
ten ways to destroy an arduino
```

—và có thể bạn sẽ thấy làm hỏng mọi thứ dễ hơn bạn tưởng.

Khi dùng Uno kết hợp với LED (hoặc linh kiện khác) trên breadboard, bạn sẽ phải xử lý vấn đề nối mọi thứ với nhau. Cách bố trí thông thường được minh họa trong Hình 30-3, dùng các dây jumper dẻo có phích cắm ở mỗi đầu. Bạn đã biết tôi không thích chúng lắm, và đây là một tình huống khác mà chúng có khả năng gây ra vấn đề. Cắm một jumper vào sai socket trên board Arduino quá dễ, và tạo ra nguy cơ một chân output cấp ngược vào một output khác, điều mà microcontroller của bạn hoàn toàn không thích.

Tôi tin rằng nếu bạn quyết định tự viết chương trình, lựa chọn tốt nhất của bạn là mua một Nano, lắp nó lên breadboard, và cấp nguồn 5VDC cho nó từ một regulator LM7805, y hệt như khi cấp nguồn cho một chip logic. Nếu bạn đã lắp một số mạch dùng chip (chip-based) trong Phần Bốn của cuốn sách này, bạn đã biết cách giảm thiểu nguy cơ đi dây sai: Dùng jumper đỏ cho nguồn dương, xanh dương hoặc đen cho negative ground, và các màu khác ở chỗ khác. Những thói quen tốt này sẽ giúp bạn tránh làm hỏng chip.

![](images/fig506.png)

*Hình 30-3. Đi dây Arduino tới breadboard bằng jumper dẻo tiện lợi đầy cám dỗ, nhưng lại dễ gây lỗi.*

Phần trình bày của tôi về board Arduino đến đây là hết. Giờ, nếu bạn muốn thứ gì đó khác, như một microcontroller mạnh hơn, hay một ngôn ngữ dễ học hơn thì sao? Tôi sẽ cố đề cập các lựa chọn này trong chương tiếp theo và cuối cùng.
