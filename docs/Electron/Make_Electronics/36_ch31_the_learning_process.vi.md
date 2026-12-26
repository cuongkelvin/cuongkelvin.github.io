# Chương 31: Quá trình học tập

Ngôn ngữ C chưa bao giờ được coi là cách dễ nhất để học lập trình. May mắn là có nhiều phương án thay thế, và trong chương này tôi sẽ gợi ý hai trong số đó. Một là lựa chọn hiển nhiên, còn lựa chọn kia hoàn toàn không hiển nhiên, và có thể có vẻ hơi kỳ quặc. Tuy nhiên, có lẽ bạn đã để ý rằng tôi không ngại khác thường nếu tôi cảm thấy thứ gì đó hiệu quả.

Tôi cũng sẽ gợi ý hai lựa chọn không phải Arduino (non-Arduino) cho phần cứng microcontroller. Một trong số đó sẽ lại là một lựa chọn kỳ quặc—nên hãy để tôi nói về nó trước, trước khi kết thúc bằng những lựa chọn thông thường sẽ làm mọi người hài lòng.

## Quay lại BASIC?

Ngôn ngữ máy tính BASIC được giới thiệu từ rất, rất lâu, năm 1964, để giúp sinh viên đại học dễ tiếp cận lập trình hơn. Ban đầu nó chỉ gồm một tập lệnh nhỏ, và mỗi dòng phải bắt đầu bằng một số dòng, do bạn gõ bằng tay. Soạn thảo văn bản toàn màn hình (Full-screen) chưa tồn tại, và quá trình viết chương trình là cổ lỗ theo tiêu chuẩn ngày nay.

Dù vậy, BASIC vẫn tồn tại, vì nó dễ học và khá linh hoạt. Bill Gates thích nó, nên Microsoft đã phát triển một phiên bản. Một phiên bản mở rộng tiếp nối cho IBM-PC, rồi năm 1985 Microsoft phát hành QuickBASIC, đủ mạnh cho một số ứng dụng kinh doanh. Các đối thủ độc lập như PowerBASIC còn đẩy khả năng đi xa hơn, gồm các tính năng hữu ích trong lập trình cơ sở dữ liệu.

Trong những năm 1990, việc Windows được áp dụng rộng rãi bắt đầu xói mòn thị trường cho các phương ngữ BASIC chạy dưới MS-DOS. Lúc đó ngôn ngữ này lẽ ra có thể đã chìm vào quên lãng, nếu không phải vì Microsoft từ chối từ bỏ nó. Họ giới thiệu Visual BASIC để tận dụng đầy đủ giao diện người dùng đồ hoạ của Windows, rồi tiếp tục với những bản sửa đổi lớn giúp duy trì lượng người dùng sang thế kỷ 21.

Ngày nay, nhiều người dường như không biết BASIC vẫn còn tồn tại. Nó chưa bao giờ hợp thời, một phần vì cái tên của nó là một sự kỳ thị. BASIC nghe có vẻ—chà—cơ bản! Và nếu bạn tra từ viết tắt, nó là Beginner’s All-purpose Symbolic Instruction Code. Nó được thiết kế cho người mới bắt đầu, vậy tại sao ta phải bận tâm đến nó?

Tuy vậy, những người ủng hộ ngôn ngữ này khá cứng đầu, và năm 1999 một công ty Anh tự gọi mình là Revolution Education đã tạo ra phương ngữ BASIC riêng cho một loạt microcontroller. Phiên bản của họ có các tính năng tích hợp sẵn (built-in) như pulse-width modulation để điều khiển motor DC, giao thức I2C để giao tiếp với các thiết bị khác, chuyển đổi analog-digital, các lệnh riêng cho điều khiển servo-motor, và dĩ nhiên quản lý trạng thái high/low của chân.

Revolution Education đặt tên cho development system của họ là PICaxe, vì họ chọn dòng microcontroller PIC làm nền tảng. Có lẽ họ cảm thấy một cái tên vui nhộn là chấp nhận được vì họ đang bán các chip đã sửa đổi cho mục đích giáo dục, nhưng sự kết hợp “PICaxe” với “BASIC” không giúp được mấy để xoá đi sự kỳ thị cũ. Cá nhân tôi không quan tâm điều đó; tôi chỉ muốn thứ gì đó hoạt động.

Năm 2005 tôi đang phát triển một thiết bị làm lạnh nhanh khá phức tạp cho một phòng thí nghiệm nghiên cứu ở California. Tôi cần một microcontroller để làm việc này, nhưng tôi không muốn lập trình chip bằng hợp ngữ, nên các lựa chọn của tôi lúc đó bị hạn chế. Các sản phẩm Arduino không có ích gì với tôi, vì không board nào của họ có đủ chân i/o cho sáu máy bơm, nhiều switch và nút, và hơn một chục cảm biến nhiệt độ và áp suất mà tôi đang xử lý. Hơn nữa, tôi biết khách hàng có lẽ sẽ muốn tôi sửa code tại chỗ (on-site), và để làm việc đó với Arduino, tôi sẽ phải chuyển chip microcontroller vào và ra khỏi development board.

Hệ thống PICaxe là câu trả lời cho mọi yêu cầu của tôi. Một trong các PIC của họ có 40 chân, và mọi chip của họ đều có bootloader cài sẵn nên bạn không cần bất kỳ phần cứng phụ trợ nào. Chỉ cần lắp chip PIC vào một board mạch và dùng một cáp USB tuỳ biến để chuyển chương trình vào nó, và bạn đã sẵn sàng.

Revolution Education vẫn đang bán sản phẩm PICaxe, và ba chip của họ được cho trong Hình 31-1. Tôi nghĩ tôi nên nhắc rằng tôi chỉ là một người dùng cuối (end-user); tôi không có quan hệ kinh doanh hay quan hệ nào khác với công ty hay nhân viên của họ.

Dự án của tôi thành công, nhưng khách hàng yêu cầu thêm nhiều tính năng đến mức tôi phải làm một phiên bản lớn hơn nhiều. Tôi có thể vẫn dùng sản phẩm PICaxe không? Có, dù tôi phải thêm một chip 40-pin khác và nhiều linh kiện hơn. Tôi đưa bố trí board vào Hình 31-2 phòng khi vẫn có ai đó hoài nghi rằng BASIC trên một microcontroller PIC có thể được dùng cho các ứng dụng nghiêm túc. Lưu ý rằng có hơn 50 kết nối i/o dọc mép right-hand của board.

Một yếu tố quan trọng giúp tôi làm được công việc này là tài liệu PICaxe rất xuất sắc. Lý do tôi nhắc đến điều này sẽ sớm trở nên rõ ràng. Trang web của họ cung cấp:

- Tham khảo ngôn ngữ đầy đủ.

- Một tài liệu hướng dẫn tốt và dài.

- Mọi thứ có sẵn ở một chỗ. Không cần tìm kiếm hay duyệt web nào khác.

- Hỗ trợ kỹ thuật phản hồi trong vòng 24 giờ (24-hour).

IDE của họ cũng cho phép tôi chạy mô phỏng code tôi viết, trước khi nạp nó vào microcontroller. Mọi tính năng này vẫn có từ Revolution Education vào lúc viết sách.

![](images/fig507.png)

*Hình 31-1 (trên). Với bootloader PICaxe đã cài, các microcontroller PIC này có thể được lập trình mà không dùng phần cứng nào ngoài một cáp USB đặc biệt.*

![](images/fig508.png)

*Hình 31-2 (phải). Một bố trí board dùng chip PICaxe để điều khiển một hệ thống làm lạnh.*

## Các giới hạn

Những người chỉ trích sẽ lập luận rằng kiểu BASIC cũ (old-school) được cung cấp cho PICaxe là một ngõ cụt, và không phù hợp với code có cấu trúc tốt (well-structured). Tôi nghĩ bạn có thể viết code có cấu trúc tốt (well-structured) bằng bất kỳ ngôn ngữ nào, nếu bạn cố gắng, nhưng dù sao, tôi không chắc đây là mối lo lớn khi bạn đang lập trình một microcontroller. Thông thường, một khối code thực thi trong một vòng lặp lớn. Nó đọc input từ cảm biến và nút, điều khiển motor hay LED, rồi lặp lại. Có lẽ cấu trúc không phải là vấn đề cấp bách khi không có nhiều cấu trúc.

Điều quan trọng với tôi khi bắt đầu làm việc với microcontroller là một ngôn ngữ phải viết nhanh và dễ hiểu—nhất là nếu có thể một hai năm sau tôi sẽ quay lại xem code. Đây là một đoạn nhỏ từ bộ điều khiển thiết bị làm lạnh (cooling-device) của tôi:

```
checkinputs:
temp = icepin
if temp < icestatus then : outbits =_
  outbits or 1 : endif
if temp > icestatus then : outbits =_
  outbits or 2 : endif
icestatus = temp
if noperfcool = 1 then
  if perfstatus = 1 then
    perfstatus = 0
    outbits = outbits or 4
  endif
else
  temp = perfpin
  if temp < perfstatus then :_
    outbits = outbits or 4 : endif
  if temp > perfstatus then :_
    outbits = outbits or 8 : endif
  perfstatus = temp
endif
```

Bạn sẽ không biết các tên biến có nghĩa là gì hay các routine dùng để làm gì, nhưng bạn có thể thấy đó là một chuỗi lệnh đơn giản với dấu câu tối thiểu.

Những người chỉ trích cũng có thể phàn nàn rằng vì sản phẩm của Revolution Education không mở mã nguồn (open-sourced), chúng chưa bao giờ thu hút được một cộng đồng nhà phát triển đưa ra các sản phẩm mới, sáng tạo. Điều này đúng, nhưng tôi coi đó là một lợi thế. Tôi thích làm việc với một công ty giữ quyền kiểm soát phần cứng bên cạnh ngôn ngữ lập trình. Tài liệu sẽ không bị lỗi thời, và tôi sẽ không phải lo về các phiên bản khác nhau tiến hoá nhanh cho các loại chip khác nhau.

Các chip PIC cũ bị hạn chế, theo tiêu chuẩn hiện nay. Chúng không có nhiều bộ nhớ, và thiếu các tính năng quan trọng như số học floating-point (dù có sẵn một bộ đồng xử lý). Dù vậy, tôi nghĩ chúng vẫn là một lựa chọn tốt nếu bạn đang bắt đầu khám phá lĩnh vực này, và bạn muốn đạt được điều gì đó tương đối đơn giản mà không tốn quá nhiều tiền. Tôi không nghĩ độ tinh vi của microcontroller quan trọng lắm trong tình huống đó.

Đã trình bày quan điểm của mình, tôi sẽ dừng ở đó, vì ngôn ngữ lập trình luôn là chủ đề gây tranh cãi, và tôi biết nhiều người sẽ không đồng ý với tôi. Hãy để tôi chuyển sang phương án thay thế hiển nhiên nhất.

## Python

Ngôn ngữ tên Python được tạo ra bởi một lập trình viên người Hà Lan tên Guido van Rossum, người tình cờ là fan của nhóm hài Anh Monty Python’s Flying Circus. Thực ra đây lại là một cái tên phù phiếm, nhưng Python đã đáp ứng một số nhu cầu nghiêm túc khi được phát hành năm 1991. Theo Python Institute, van Rossum muốn nó là:

- Một ngôn ngữ dễ và trực quan, nhưng mạnh ngang các ngôn ngữ của những đối thủ lớn.

- Mã nguồn mở, để bất kỳ ai cũng có thể đóng góp vào sự phát triển của nó.

- Code dễ hiểu như tiếng Anh thông thường.

- Phù hợp cho các tác vụ hằng ngày, cho phép thời gian phát triển ngắn.

Theo một số cách, đây có thể là phản ứng chống lại một số khía cạnh của ngôn ngữ C++. Dù sao, các mục tiêu này đã gây được tiếng vang với mọi người, nhất là khi Python có thêm một số khả năng nâng cao như thực thi thủ tục qua Internet. Ngôn ngữ này trở nên cực kỳ phổ biến và được dạy rộng rãi trong trường học.

Python được viết cho máy tính để bàn, và ở mức đơn giản nhất, nó dễ hiểu như BASIC. Đây là một đoạn code để đếm số từ trong input của người dùng:

```
# Number of words
wds = input("Type some words, press Enter: ")
total = 1
for n in range(len(wds)):
  if(wds[n] == ' '):
    total = total + 1
print("Number of words = ", total)
```

Từ “print” nghĩa là “hiển thị trên màn hình,” dù nó có thể được điều chỉnh để gửi output tới một thiết bị in. Bạn có thể thấy Python thân mật và gần gũi khi bạn dùng nó để thực hiện một tác vụ sơ đẳng như thế này.

Có những thiếu sót hiển nhiên trong routine tôi đã trích, vì nó không xử lý được các vấn đề như một người gõ nhiều hơn một khoảng trắng giữa mỗi cặp từ. Hơn nữa, Python cho phép những cách dễ hơn để đạt cùng mục tiêu. Tôi đưa mẫu này vào chỉ để so sánh.

Một routine tương đương trong Microsoft BASIC cho thấy sự giống nhau rõ rệt như người trong một gia đình:

```
' Number of words
print"Type some words, press Enter:";
line input wds$
total = 1
for n=1 to len (wds$)
  if mid$(wds$,n,1)=" " then_
    total = total + 1
next
print"Number of words="; total
```

Một mẫu Python dài hơn xuất hiện trong Hình 31-3. Nó làm y hệt chương trình Xúc xắc xinh hơn viết bằng Arduino C mà tôi đã in lại trong Hình 30-2. Bạn có thể so sánh hai chương trình.

Thực ra, khi bạn không viết một chương trình quá dài hay phức tạp, sự khác biệt giữa các ngôn ngữ có thể có vẻ tương đối nhỏ.

Quyết định dùng ngôn ngữ nào trở nên phức tạp hơn nếu bạn đang nghĩ rằng mình có thể sẽ nghiêm túc với lập trình máy tính. Trong trường hợp đó, học Python sẽ là một bước đi sự nghiệp khôn ngoan.

Nhưng câu hỏi lớn nhất và khó nhất, giả sử bạn có chút quan tâm đến Python, là làm sao bạn có thể học một phiên bản cho microcontroller theo cách logic và tiết kiệm thời gian (time-efficient) nhất, bắt đầu từ chỗ chưa có kinh nghiệm viết chương trình nói chung.

![](images/fig509.png)

*Hình 31-3. Chương trình Xúc xắc xinh hơn từ Hình 30-2, nơi nó được viết bằng Arduino C, xuất hiện ở đây được viết lại bằng Python.*

Việc này không đơn giản như nghe.

Năm 2014, MicroPython được giới thiệu dành riêng cho microcontroller, và tôi nghĩ hầu hết mọi người sẽ đồng ý rằng nó dễ học hơn bất kỳ phiên bản C nào. Do đó, tôi sẽ bắt đầu với nó.

## micro:bit

Một chỗ hợp lý để bắt đầu quá trình học tập có thể là một development system dành thuần tuý cho mục đích giáo dục, và *micro:bit* đáp ứng yêu cầu đó. Được BBC phát triển ở Anh, nó được mô tả là một “máy tính tí hon” nhưng có các tính năng điển hình của một microcontroller, như input từ pushbutton và cảm biến.

micro:bit có thể được lập trình bằng ba ngôn ngữ: Python, Scratch và MakeCode. Python là một phiên bản của MicroPython, với một số tính năng riêng cho phần cứng micro:bit, trong khi Scratch (phát triển tại MIT) là một ngôn ngữ trực quan, và MakeCode là một ngôn ngữ trực quan khác (do Microsoft phát triển). Tôi sẽ nói về Scratch trước, vì nó có vẻ được dự định là điểm khởi đầu đơn giản nhất có thể để vào lập trình.

Scratch hiển thị các từ code dưới dạng các mảnh ghép hình mà bạn kéo quanh trên màn hình máy tính để bàn, để tạo chương trình mà bạn sẽ chép vào microcontroller. Vì các mảnh chỉ có thể ghép với nhau theo một số cách hạn chế, chúng ngăn bạn mắc lỗi. Nếu bạn ghép hình, gần như ngay lập tức bạn thấy hoạt ảnh chuyển động trên màn hình. Hình 31-4 cho thấy một màn hình Scratch mẫu của một chương trình điều khiển chuyển động của những con cá trong cửa sổ.

Vấn đề của tôi với Scratch là nó dường như giả định rằng học sinh có khả năng tập trung ngắn và sẽ không muốn gõ gì cả. Điều này làm tôi thấy kỳ lạ, trong một thế giới mà người ở mọi lứa tuổi đều bận rộn gửi tin nhắn cho nhau trong những khoảng thời gian dài dán mắt vào màn hình.

Nghiêm trọng hơn, tôi nghĩ các ngôn ngữ thuần trực quan đánh giá thấp khả năng của học sinh, và chúng cũng tạo ra ấn tượng sai lệch rằng lập trình có thể là một thao tác kéo-thả (drag-and-drop) với phản hồi tức thì. Hơn nữa, một ngôn ngữ trực quan không cho phép chuyển tiếp dễ dàng sang các ứng dụng tham vọng hơn. Nó có thể là một cách tốt để thu hút sự chú ý của trẻ rất nhỏ, nhưng tôi không nghĩ nó hữu ích như một bước tiến tới công việc nghiêm túc.

Với suy nghĩ này, tôi sẽ chuyển sang bản triển khai Python cho micro:bit, được ghi chép tại microbit.org với nhiều bài hướng dẫn. Phần lớn chúng gồm các mẫu code ngắn gọn (bite-sized) mà bạn có thể gõ lại (copy-type) hoặc copy-paste để xem kết quả. Cách tiếp cận này có vẻ giống chiến lược của tôi trong cuốn sách này, nơi “Học bằng Khám phá” cho phép bạn thử điều gì đó trước khi học tại sao nó hoạt động. Tuy nhiên, tài liệu micro:bit có xu hướng bỏ qua phần “tại sao”, điều mà tôi nghĩ là một vấn đề. Để giải thích tại sao, tôi sẽ dùng một ví dụ.

![](images/fig510.png)

*Hình 31-4. Ảnh chụp màn hình một chương trình đang được xây dựng bằng ngôn ngữ Scratch.*

Nhiều mẫu micro:bit dùng một vòng lặp `while True`. Tôi chỉ tìm được một bài hướng dẫn có nhắc rằng các câu lệnh bên dưới dòng đầu tiên của vòng lặp phải được thụt lề, nhưng nó không nói tại sao, và các khía cạnh khác của lệnh `while` không được giải thích. Ví dụ, `True` có chữ cái đầu viết hoa, nhưng `while` thì không. Chữ hoa đầu có cần thiết không? `True` có phải là một loại thuật ngữ đặc biệt, không giống tên một biến không? Làm sao bạn phân biệt được? Quy tắc chọn tên biến là gì? Ký tự nào được phép, và ký tự nào không? Và làm sao bạn thoát khỏi một vòng lặp `while`, giả sử bạn muốn?

Những câu hỏi này không thiết yếu, miễn là bạn chỉ muốn có ý niệm nhanh về một chương trình là gì; nhưng ngay khi bạn muốn tạo code của riêng mình, các câu hỏi trở nên thực sự rất quan trọng. Để viết phần mềm, bạn phải hiểu *cú pháp* (syntax), là tập quy tắc cho bạn biết cách soạn các lệnh. Bạn có thể coi cú pháp như ngữ pháp và chính tả trong ngôn ngữ của con người.

Giả sử bạn đang học tiếng Anh lần đầu, và bạn gặp những từ chứa chữ I và E như ceiling, hierarchy, pier, piece, receipt, deceive . . . Bạn sẽ để ý rằng đôi khi I đứng trước E, nhưng đôi khi ngược lại, và bạn sẽ thắc mắc tại sao.

Có một quy tắc đơn giản: “Viết I trước E, trừ khi đứng sau C.” Nó không phải lúc nào cũng đúng, nhưng còn hơn là không có chỉ dẫn nào.

Còn ngữ pháp trong tiếng Anh, có các quy tắc hướng dẫn bạn dùng dấu nháy đơn (apostrophe), hay sự khác biệt giữa động từ “lie” và “lay”—và cứ thế.

Nếu không ai từng nói cho bạn các quy tắc này, bạn có thể phí rất nhiều thời gian xem xét các mẫu văn bản và cố tự mình tìm ra mọi thứ. Thực ra, tôi nghĩ bạn sẽ học tốt hơn theo cách có cấu trúc, có phương pháp.

Trong ngôn ngữ máy tính, điều này còn quan trọng hơn. Khi bạn viết một chương trình, nếu bạn không làm mọi thứ đúng chính xác, code sẽ không chạy, và bạn sẽ bị mắng bằng các thông báo `syntax error`.

Tôi không nghĩ có ai phủ nhận được rằng cú pháp là thiết yếu, nhưng theo những gì tôi thấy, các bài hướng dẫn nhập môn micro:bit không nhắc đến nó. Ở khía cạnh này, chúng tiêu biểu cho nhiều nguồn trên mạng cho bạn xem các mẫu code nhưng không giải thích các quy tắc bạn phải tuân theo để tự viết.

Một người ủng hộ mã nguồn mở (open-source) có thể nói, “Ồ, nếu bạn muốn vượt ra ngoài việc chép các mẫu code, bạn có thể tra cú pháp khá dễ. Tất cả đều có sẵn miễn phí trên mạng.”

Đúng, nhưng điều này đưa tôi đến một vấn đề khác: Có một khoảng cách lớn giữa các mẫu code đơn giản tầm thường và tài liệu chính thức. Lặp đi lặp lại, khi bạn tìm sự khai sáng trên các trang như python.org, bạn thấy những tài liệu mắc phải một vấn đề mà tôi gọi là “không giải thích điều hiển nhiên.”

Bản thân tôi cũng gặp điều này, với tư cách người viết sách giáo dục. Người viết phải am hiểu chủ đề, nhưng bạn càng thành thạo, càng khó nhớ cảm giác hoàn toàn không biết gì là thế nào. Kết quả là bạn quên giải thích những khái niệm đã trở nên quá quen thuộc với bạn đến mức chúng có vẻ hiển nhiên.

Nếu bạn đã biết một ngôn ngữ lập trình khác, hoặc nếu bạn quen dùng Unix, các bài hướng dẫn ở python.org sẽ hữu ích. Nếu bạn không có nhiều kiến thức trước, tôi nghĩ có thể bạn phải tìm ở chỗ khác. Điều đó không thành vấn đề, vì có rất nhiều nguồn khác trên mạng; vậy mà theo một cách nào đó, chính điều này lại là một vấn đề, vì với số lượng trang lớn như vậy để chọn, làm sao bạn biết nên dùng trang nào?

Giả sử bạn muốn các quy tắc cú pháp cho một vòng lặp `while`. Bạn có thể thử từ khoá tìm kiếm này:

```
micropython while syntax
```

Và có thể bạn sẽ đến, như tôi, trang

```
https://realpython.com/python-while-loop/
```

Trang này hoá ra là một bản tóm tắt rất tốt và kỹ lưỡng, và một lý do nó hữu ích là nó không ngắn gọn kiểu bite-sized. Tuy nhiên, nó chỉ đề cập một chủ đề đó, và vì đây là một trang Python (dù tôi đã chỉ định micropython làm từ khoá tìm kiếm), một số chủ đề riêng cho microcontroller sẽ bị thiếu. Ví dụ, trang này sẽ không chỉ bạn làm trạng thái của một chân output đổi từ low sang high.

Điều tôi muốn (và có lẽ điều bạn muốn) có thể được tóm tắt là “ba cái một”:

- Một nguồn tài liệu được tổ chức tốt (well-organized), dành cho một ngôn ngữ, và riêng cho một loại phần cứng.

Nguồn tài liệu sẽ chứa các mẫu code, nhưng theo sau chúng là những lời giải thích được sắp xếp để xây dựng một sự hiểu biết tích luỹ, có cấu trúc về ngôn ngữ. Khi đến cuối, bạn sẽ có thể tự viết ngôn ngữ đó. Tìm một nguồn như vậy cho các microcontroller hiện đại có thể khó đến bất ngờ.

Vai trò tự nhận (self-appointed) của tôi, trong chương này, là làm người hướng dẫn nếu bạn muốn học lập trình microcontroller, nên tôi thấy bực bội khi phải nói với bạn rằng tôi chưa tìm được một lựa chọn nào có thể giới thiệu hết lòng. Tôi biết có người đã học bằng cách xem các mẫu, so sánh chúng, và cố tìm ra cú pháp theo cách đó, nhưng đó không phải là một phương pháp hiệu quả.

Hơn nữa, nó có một mặt trái đáng kể: Rốt cuộc bạn có những gì tôi gọi là khoảng trống kiến thức.

Tôi từng gặp hiện tượng này khi dạy các lớp máy tính nhập môn, nơi một số học viên đến lớp với những mẩu thông tin họ đã lượm lặt ở nơi khác. Không tránh khỏi, vì họ đã thu thập các mảnh theo cách không có hệ thống (non-systematic), họ đã bỏ lỡ một số mảnh. Khoảng trống kiến thức của họ giống như bọt khí trong bê tông hay lỗ trong pho mát Thuỵ Sĩ, và khía cạnh phiền toái nhất là người ta không nhận thức được khoảng trống kiến thức của chính mình, vì họ không thể biết những gì họ không biết.

Tôi đã dành ba tuần nghiên cứu tài liệu liên quan đến Python và MicroPython, và tôi cũng mua phần cứng như pyboard, một nền tảng phát triển MicroPython. Nó đến mà không có bất kỳ tài liệu nào, và công ty bán nó cho tôi có rất ít thông tin trên trang web của họ. Họ cung cấp một đường link đưa tôi đến trang MicroPython, nơi tôi gặp một số khó khăn trong việc tìm chính xác những gì tôi cần để chạy pyboard, và—

Tôi sẽ không liệt kê tất cả các trang tôi đã ghé và các sản phẩm tôi đã thử, vì việc này chẳng phục vụ mục đích gì. Tôi chỉ nói rằng đó là một trải nghiệm bực bội.

Tuy nhiên, trên đường đi tôi quyết định rằng có lẽ microcontroller RP2040 có thể là một lựa chọn tốt.

## Từ Pi đến Pico

Tháng 1 năm 2021, RP2040 được công bố bởi Raspberry Pi, một công ty Anh nổi tiếng với một single-board computer đã bán được hàng triệu chiếc. Họ đã tự phát triển (in-house) chip như một microcontroller tối tân (state-of-the-art) với thông số ấn tượng, và họ bán nó trên một board mini tên Pico, với 264K SRAM và 2MB bộ nhớ flash on-board.

Pico trông xấp xỉ như Arduino Nano nhưng mạnh hơn nhiều. Chip RP2040 đang được cấp phép cho các công ty khác dùng trong sản phẩm của họ, nhưng ở đây tôi sẽ chỉ nói về Pico.

Lời công bố ban đầu dường như thừa nhận một nhu cầu nhất định chưa được đáp ứng. Nó có câu: “Tham vọng của chúng tôi với RP2040 không chỉ là tạo ra con chip tốt nhất, mà là hỗ trợ con chip đó bằng tài liệu tốt nhất.”

Những người ở Raspberry Pi cũng xuất bản cuốn sách nhập môn (intro-level) của riêng họ, *Get Started with MicroPython on Raspberry Pi Pico*. Dù cuốn sách có những nhân vật hoạt hình là trẻ nhỏ, nó thực sự giúp bạn bắt đầu.

Vẫn còn một khoảng cách giữa cuốn sách vỡ lòng (ground-level) này và các trang thông tin của Raspberry Pi, vốn có xu hướng mắc vấn đề “quá hiển nhiên để giải thích”, nhưng công ty có thể khắc phục thiếu sót này, và trong lúc chờ đợi khoảng cách đang được lấp đầy bằng những cuốn sách xuất bản độc lập. Sau khi đọc thử chúng ở phiên bản Kindle, có một cuốn đặc biệt đáp ứng ít nhất một số yêu cầu của tôi: *Programming the Raspberry Pi Pico in MicroPython* của Harry Fairhead và Mike James. (Tôi không có liên hệ hay quan hệ gì với các tác giả.)

Cuốn sách này dùng các ví dụ toàn bằng MicroPython (all-MicroPython), và khuyên tải phiên bản mới nhất của ngôn ngữ từ một URL cụ thể: “Vào lúc viết sách, file có tên: rp2-pico-20210205-unstable-v1.14-8-g1f800cac3.uf2 nhưng điều này có thể sẽ thay đổi.” Tôi đã phải vượt qua sự miễn cưỡng khi cài một ngôn ngữ có chữ “unstable” trong tên file. Thật kỳ lạ là phần cứng điện tử được bán ra ở trạng thái hoàn chỉnh, trong khi phần mềm dường như mãi mãi đang được phát triển.

Cuốn sách đi rất cụ thể vào các kỹ thuật hằng ngày để thực hiện các tác vụ phổ biến nhất trong microcontroller: Nhận input, chống nảy một pushbutton, dùng interrupt, pulse-width modulation, giao tiếp với các thiết bị khác qua bus I2C (cần thiết cho một số loại cảm biến và màn hình văn bản), và xử lý chuyển đổi analog-digital.

Có thể bạn vẫn muốn biết thêm về ngôn ngữ Python, nhưng ít nhất các mẫu code trong cuốn sách này dài hơn và có công dụng thực tế, đồng thời được giải thích kỹ lưỡng và dễ hiểu.

Đây là một mẫu nhận một lần ấn nút và xác định xem người dùng có đang giữ nút trong một khoảng thời gian dài không, một dạng input mà người ta đã quen dùng với nút chuột và trình duyệt:

```
s=0
while True:
  i=pinIn.value()
  t=time.ticks_add(time.
ticks_us(),1000*100)
  if s==0: #button not pushed
    if i:
      s=1
      tpush=t
    elif s==1: #button pushed
      if not i:
        s=0
        if time.ticks_diff(t, tpush) >
        2000000:
        print(“Button held \n\r”)
      else:
        print(“Button pushed \n\r”)
      else:
         s=0
  while time.ticks_us()<t:
    pass
```

Vào lúc bạn đọc điều này, hẳn đã có thêm nhiều sách MicroPython, dành riêng cho Pico. Trong lúc chờ đợi, tôi sẽ tạm kết luận rằng nếu bạn muốn một ngôn ngữ thân thiện hơn C, và bạn muốn dùng một microcontroller mạnh hơn, MicroPython trên Pico có thể có một tương lai đầy hứa hẹn. Hoặc, bạn vẫn có thể quay lại Arduino—và tôi vẫn giữ tình cảm lập dị của mình với PICaxe đáng kính.

## Vượt ra ngoài cuốn sách này

Rời khỏi microcontroller, và quay lại với linh kiện rời—nếu bạn đã dành thời gian làm hết các thí nghiệm trong cuốn sách này, còn gì nữa để bạn học về phần cứng?

Đây là một số lĩnh vực mà tôi chưa khám phá.

**Toán học. Quá trình Học bằng Khám phá**

nhẹ về lý thuyết, và tôi đã tránh phần lớn toán học mà bạn sẽ phải học trong một khoá điện tử nhập môn chặt chẽ hơn. Nếu bạn có năng khiếu toán học, nó có thể cho bạn cái nhìn sâu sắc hơn về cách các mạch hoạt động.

**Dòng điện xoay chiều. Trong lĩnh vực này, có nhiều toán học hơn.**

Cách AC hành xử là một chủ đề hấp dẫn, nhưng không phải là một chủ đề đơn giản.

**Linh kiện Surface-mount. Một số người thích**

thử thách tạo ra những mạch thực sự tí hon dùng những linh kiện thực sự tí hon. Đó không phải là việc tôi muốn làm, nhưng nếu bạn có đủ kiên nhẫn, kết quả có thể đáng kinh ngạc. Hãy tìm trên mạng

```
DIY surface-mount
```

và bạn sẽ tìm thấy một số video hướng dẫn khiến việc này trông gần như dễ dàng, nếu bạn kiên nhẫn và có đôi tay vững (tôi không có cả hai).

**Đèn điện tử chân không. Đến thời điểm này, chúng chủ yếu có giá trị**

lịch sử. Nhưng có điều gì đó rất đặc biệt và đẹp đẽ ở những ống thuỷ tinh chứa các phần tử nung nóng phát ra ánh sáng màu cam, nhất là nếu bạn có thể đặt chúng trong những chiếc tủ gỗ cầu kỳ. Trong tay một người thợ lành nghề, amplifier đèn và radio đèn trở thành những tác phẩm nghệ thuật. Bạn phải làm việc với điện áp tương đối cao, nhưng nếu bạn cẩn thận về điều đó, tôi nghĩ rủi ro là chấp nhận được.

**PCB ăn mòn. Sau khi thiết kế một mạch, bạn có thể tạo một**

bố trí đường đồng trên một *printed circuit board* (board mạch in), thường gọi là *PCB*. Bạn làm việc này bằng cách vẽ bằng phần mềm máy tính lưu ở định dạng mà các nhà sản xuất PCB nhận diện được. Có thể bạn thậm chí muốn tự ăn mòn board, việc này không đặc biệt khó, nhưng dĩ nhiên cần một số vật liệu và vật tư cụ thể.

**Thử nghiệm với điện áp cao . Đây là một chủ đề mà tôi**

hoàn toàn không nhắc đến. Những tia lửa khổng lồ kiểu mà Nikola Tesla thích đùa nghịch không có ứng dụng thực tế nào, và chúng kéo theo các vấn đề an toàn—nhưng chúng ấn tượng đến choáng ngợp, và bạn có thể dễ dàng có được thông tin cần thiết để chế tạo thiết bị.

**Op-amps và transistor MOSFET là những chủ đề quan trọng**

cần khám phá. Tôi tiếc là không có chỗ cho chúng trong cuốn sách này.

**Âm thanh là cả một lĩnh vực với những thách thức riêng, đặc**

biệt nếu bạn muốn đi vào mã hoá số các tín hiệu analog.

## Lời kết

Tôi tin rằng mục đích của một cuốn sách nhập môn là mở ra một loạt khả năng rộng lớn, để bạn tự quyết định mình muốn đi đâu.

Điện tử cho bạn lựa chọn đó, vì hầu như bất kỳ ứng dụng nào—từ robot, đến máy bay điều khiển vô tuyến (radio-controlled), đến viễn thông, đến phần cứng máy tính—đều có thể được theo đuổi bởi chỉ một người, làm việc tại nhà, với nguồn lực hạn chế.

Trong ấn bản đầu tiên của cuốn sách này, nhà xuất bản đã ngạc nhiên khi tôi muốn đưa vào một địa chỉ email để độc giả có thể liên hệ với tôi. Tôi mừng là đã làm vậy, vì tôi đã nhận được những lời chứng thực từ những người đã làm được những điều tuyệt vời. Mới đây, tôi được một độc giả ở Anh tên Assad Ebrahim liên hệ, anh ấy bắt đầu đọc *Make: Electronics* với rất ít kiến thức về phần cứng, nhưng đã viết một dạng ngôn ngữ Forth để điều khiển Arduino theo kiểu tương tác. Anh ấy đã có thể nghĩ ra một chương trình Photo Frame tí hon có thể quay vòng qua các ảnh độ phân giải cao (high-res) trên một màn hình OLED tí hon dùng chưa đến 1KB bộ nhớ chương trình. Anh ấy đã trình diễn nó cho tôi trong một cuộc gọi Zoom.

Cá nhân tôi, tôi không đặc biệt có năng khiếu khi nói đến phần cứng điện tử. Tôi đã không học nó dễ dàng. Kỹ năng của tôi là giải thích mọi thứ bằng cách viết về chúng và vẽ sơ đồ. Nếu bạn tình cờ có năng khiếu thực sự về điện tử, bạn sẽ có thể đi xa hơn nhiều so với bất cứ điều gì tôi biết cách làm, giống như Assad đã làm. Và có lẽ một lúc nào đó bạn có thể kể cho tôi về các dự án của bạn.

Nếu cuốn sách này mở ra những khả năng mới cho bạn, thì nó đã hoàn thành mục đích của mình.
