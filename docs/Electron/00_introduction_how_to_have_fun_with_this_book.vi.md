# Giới thiệu: Cách để vui với cuốn sách này

*Make: Electronics* đảo ngược cách học truyền thống. Thay vì bắt đầu bằng lý thuyết rồi gợi ý một thí nghiệm để kiểm chứng, tôi thích bắt đầu bằng thí nghiệm rồi khuyến khích bạn tự tìm ra lý thuyết. Tôi gọi cách này là Học bằng Khám phá (Learning by Discovery), và tôi thích nó vì hai lý do:

- Nó thú vị hơn.

- Nó gần với cách khoa học được tiến hành trong thế giới thực hơn.

Trong khoa học thực nghiệm, các quan sát có thể dẫn tới một hiểu biết mới về một hiện tượng tự nhiên nào đó. Tại sao người học điện tử lại không được tận hưởng một trải nghiệm tương tự? Với tôi, tự khám phá cách các linh kiện hoạt động nghe thú vị hơn là biết trước câu trả lời trước khi bắt đầu.

Bất lợi duy nhất của cách tiếp cận này là để thu được trọn giá trị của nó, bạn cần làm các dự án thực hành (hands-on). May mắn là các nhà cung cấp linh kiện đã làm ra các bộ kit cho cuốn sách này, nhờ đó bạn có thể mua mọi thứ cần thiết theo kiểu mua sắm một chỗ đủ cả (one-stop shopping) với giá tương đối phải chăng.

## Có gì mới trong Ấn bản thứ Ba

Ấn bản thứ nhất và thứ hai của *Make: Electronics* đã bán được hàng trăm nghìn bản in, và có vài ấn bản tiếng nước ngoài (foreign-language). Tôi vừa ngạc nhiên vừa vui mừng trước thành công này, nhưng cuốn sách của tôi chỉ tiếp tục bán tốt nếu nó đáp ứng được nhu cầu của người đọc. Với suy nghĩ đó, tôi đã làm ra Ấn bản thứ Ba.

Phần lớn nội dung đã được viết lại.

Hầu hết các schematic và sơ đồ đã được cập nhật. Các bố trí breadboard nay dùng hình ảnh linh kiện rõ ràng hơn.

Các gợi ý về dụng cụ đã được cập nhật, một phần để đáp lại phản hồi của người đọc.

Nhiều chỗ đã dùng ảnh chụp rõ nét hơn.

Một số thí nghiệm đã được sửa lại theo phản hồi của người đọc.

Một vài dự án đã được thiết kế lại để dùng ít linh kiện hơn, trong những mạch mà tôi nghĩ nay dễ hiểu hơn.

Ba chương cuối giới thiệu Arduino đã được sửa lại, và tôi bổ sung một phần tổng quan về các loại microcontroller khác.

Tôi đã làm việc với một nhà cung cấp kit hàng đầu cho cuốn sách này để giảm bớt và đơn giản hoá danh mục linh kiện cần cho các thí nghiệm, nhờ đó bạn có thể thực hiện chúng với chi phí thấp hơn.

Một hệ quả của những cải tiến này là các bộ kit dành cho Ấn bản thứ Hai sẽ không cung cấp đúng danh mục linh kiện mà bạn cần cho Ấn bản thứ Ba này. Tôi sẽ nhắc lại điều này nhiều lần, vì tôi không muốn người đọc thất vọng khi mua một bộ kit cũ rồi mới thấy nó không hoàn toàn khớp với nội dung mới. Nếu mua kit, hãy để ý kỹ dòng chữ “Third Edition”.

## Mục đích của cuốn sách này

Ai cũng dùng thiết bị điện tử, nhưng nhiều người không biết rõ điều gì diễn ra bên trong chúng.

Có thể bạn cảm thấy mình không cần biết. Bạn có thể lái ô tô mà không hiểu cách động cơ đốt trong hoạt động, vậy tại sao bạn nên học về điện và điện tử?

Tôi nghĩ có ba lý do:

- Khi học cách công nghệ hoạt động, bạn có khả năng làm chủ thế giới của mình tốt hơn thay vì bị nó điều khiển. Khi gặp trục trặc, bạn có thể tự giải quyết thay vì cảm thấy bực bội vì chúng.

- Học điện tử có thể rất vui, miễn là bạn tiếp cận quá trình này theo đúng cách. Hơn nữa, chi phí cũng phải chăng.

- Kiến thức điện tử có thể nâng cao giá trị của bạn với tư cách người lao động, hoặc thậm chí có thể mở ra cho bạn một sự nghiệp hoàn toàn mới.

## Làm hỏng mọi thứ

Một khía cạnh quan trọng của Học bằng Khám phá là bạn nên chờ đợi việc mắc lỗi. Một mạch có thể không chạy, hoặc bạn có thể làm cháy vài linh kiện.

Tôi coi đây là một khía cạnh tích cực, vì sai lầm là một cách học đáng giá. Tôi muốn bạn làm cháy và làm hỏng mọi thứ, để tự mình thấy hành vi và giới hạn của các bộ phận mà bạn đang làm việc cùng. Các mức voltage rất thấp dùng trong suốt cuốn sách này có thể làm hỏng những linh kiện nhạy cảm, nhưng chúng sẽ không làm hại bạn.

Đừng bao giờ sợ mắc lỗi. Transistor và LED rẻ và dễ thay.

## Liệu có khó không?

Tôi giả định rằng bạn bắt đầu mà không có kiến thức gì từ trước. Vì vậy, vài thí nghiệm đầu tiên sẽ cực kỳ đơn giản, và bạn thậm chí sẽ chưa dùng đến bo mạch thử nghiệm (prototyping board) hay mỏ hàn.

Tôi không tin rằng các khái niệm sẽ khó hiểu. Dĩ nhiên, nếu bạn muốn học điện tử một cách bài bản hơn và tự thiết kế mạch, điều đó có thể khá thử thách. Nhưng trong cuốn sách này tôi giữ lý thuyết ở mức tối thiểu, và phép toán duy nhất bạn cần là cộng, trừ, nhân và chia. Bạn cũng có thể thấy hữu ích (nhưng không hoàn toàn bắt buộc) nếu biết cách nhân và chia cho 10 bằng cách dời dấu thập phân từ vị trí này sang vị trí khác.

## Cuốn sách này được tổ chức thế nào

Phần lớn thông tin được trình bày dưới dạng hướng dẫn từng bước, chỉ có vài phần nhằm mục đích tra cứu về sau.

Tôi giới thiệu các khái niệm và chủ đề theo trình tự tích luỹ. Bạn có thể giở sách ra đọc ngẫu nhiên, nhưng các thí nghiệm ở những chương sau đòi hỏi kiến thức bạn thu được ở các chương trước, nên tôi đề nghị bạn làm lần lượt theo thứ tự số, bỏ qua càng ít càng tốt.

## Nếu có gì đó không chạy

Thường chỉ có một cách để lắp một mạch chạy được, trong khi có hàng trăm cách mắc lỗi khiến nó không chạy. Vì vậy, khả năng có kết cục vui vẻ là thấp nếu bạn không làm việc một cách có phương pháp.

Tôi biết cảm giác bực bội thế nào khi các linh kiện cứ nằm im không làm gì cả, nhưng nếu bạn lắp một mạch không chạy, nổi cáu với nó là phản tác dụng (counter-productive). Cách duy nhất để tìm ra vấn đề là kiểm tra mọi chi tiết một cách có hệ thống.

Tất cả các thí nghiệm đều đã được thử trên bàn thí nghiệm (bench-tested), nên tôi biết các mạch đều đúng. Nếu có gì đó không chạy với bạn, đây là những vấn đề có khả năng nhất:

- Bạn đã đi dây sai. Ai cũng đi dây sai; chính tôi cũng vừa mắc một lỗi như vậy ngay hôm nay. Cơ hội nhìn ra lỗi sẽ tăng lên nếu bạn rời bàn làm việc nửa tiếng, làm việc khác rồi mới quay lại nhìn thêm một lần nữa.

- Có thể bạn đã làm quá tải một linh kiện như transistor hay chip, khiến nó không hoạt động nữa. Hãy cố giữ vài linh kiện dự phòng, phòng khi cần.

- Có thể có tiếp xúc kém giữa một linh kiện và breadboard. Hãy thử lắc nhẹ các linh kiện lỏng, đo voltage, và nếu cần, dời các linh kiện then chốt sang một vị trí hơi khác trên board.

Tôi sẽ có lời khuyên chi tiết hơn về dò lỗi (fault-tracing) ở phần sau của sách. Tôi nhắc đến chủ đề này ở đây vì tôi cần cho bạn biết giải pháp cuối cùng nếu bạn không thể làm cho mạch chạy: Không giống hầu hết các tác giả, tôi duy trì một địa chỉ email mà bạn có thể dùng để liên hệ trực tiếp với tôi. Tất cả những gì tôi yêu cầu là bạn tuân theo vài hướng dẫn.

## Đặt câu hỏi

Thời gian của tôi rõ ràng là có hạn, nhưng tôi cố gắng trả lời mọi tin nhắn. Xin hãy kiên nhẫn. Đôi khi tôi có thể trả lời ngay trong ngày, nhưng có lúc tôi có thể mất một tuần mới phản hồi.

Nếu liên hệ với tôi, xin vui lòng:

- Đính kèm ảnh chụp của dự án không chạy. Tôi phải nhìn được các chi tiết như màu các vạch trên resistor.

- Cho tôi biết bạn đang làm dự án nào, và nêu tên cuốn sách có dự án đó. Hãy nhớ rằng tôi đã viết vài cuốn sách về điện tử, nên tôi cần biết bạn đang dùng cuốn nào.

- Mô tả vấn đề thật rõ ràng! Hãy kể cho tôi về vấn đề theo cùng cách như khi bạn mô tả một triệu chứng cơ thể cho bác sĩ và nhờ chẩn đoán.

Gửi tin nhắn của bạn đến

```
make.electronics@gmail.com
```

và ghi HELP ở dòng tiêu đề.

## Báo lỗi

Khi viết một cuốn sách, tôi còn có nhiều cách mắc lỗi hơn cả khi bạn lắp một mạch. Đương nhiên tôi làm mọi điều có thể để giảm thiểu sai sót, nhưng nếu bạn tìm thấy một lỗi, xin hãy báo cho tôi. Bạn có thể dùng địa chỉ email cá nhân của tôi cho mục đích đó, hoặc vào trang “errata” do O’Reilly and Associates, đơn vị phát hành cuốn sách này, duy trì. Ưu điểm của việc viết cho tôi là tôi có thể trả lời riêng bạn và thảo luận vấn đề nếu cần. Ưu điểm của hệ thống O’Reilly là bạn có thể đọc báo cáo của người khác và xem điều bạn gặp đã được giải quyết hay chưa. Ngoài ra, sau khi bạn gửi báo cáo lên trang web O’Reilly, người khác có thể đọc nó. Trang O’Reilly ở đây:

```
www.oreilly.com/catalog/errata.csp?isbn=9781680456875
```

## Nhận thông tin cập nhật

Ngay cả khi bạn không gặp vấn đề gì hay không có yêu cầu gì, tôi khuyến khích bạn đăng ký địa chỉ email với tôi. Tôi sẽ có thể dùng nó cho các mục đích sau:

- Tôi sẽ thông báo cho bạn nếu phát hiện lỗi đáng kể nào trong cuốn sách này hoặc trong phần tiếp theo của nó, *Make: More Electronics*, và tôi sẽ đưa ra cách khắc phục.

- Tôi sẽ thông báo cho bạn về mọi lỗi hay vấn đề liên quan đến các bộ kit linh kiện bán kèm cuốn sách này hoặc kèm *Make: More Electronics*.

- Tôi sẽ thông báo cho bạn nếu có một ấn bản hoàn toàn mới của cuốn sách này, hoặc của những cuốn sách khác của tôi. Các thông báo này chỉ cách nhau một hoặc hai năm.

Tôi sẽ không dùng địa chỉ email của bạn cho bất kỳ mục đích nào khác, và tôi sẽ không bán hay chia sẻ nó cho ai. (Thật ra tôi cũng chẳng biết cách bán địa chỉ email, hay ai có thể muốn mua chúng.)

Nếu bạn đăng ký địa chỉ email, tôi sẽ gửi bạn một dự án điện tử chưa từng xuất bản kèm bản hướng dẫn lắp ráp dưới dạng một file PDF two-page. Nó sẽ vui, độc đáo và tương đối dễ. Bạn sẽ không thể có được nó bằng cách nào khác.

Lý do tôi khuyến khích bạn tham gia là nếu có một lỗi trong công việc của tôi, mà tôi không có cách nào báo cho bạn, rồi sau này bạn tự phát hiện ra, có lẽ bạn sẽ bực mình. Điều đó sẽ có hại cho uy tín của tôi, nên tôi muốn tránh tình huống bạn có điều phàn nàn.

Chỉ cần gửi một email trống (hoặc kèm vài nhận xét nếu bạn thích) đến

```
make.electronics@gmail.com
```

Vui lòng ghi REGISTER ở dòng tiêu đề.

Tôi phải xử lý email bằng tay, vì đôi khi người ta muốn được trả lời riêng, ngay cả khi họ chỉ đăng ký. Đừng mong đợi một quy trình đăng ký tự động tức thì! Nếu tôi đi nghỉ, có thể vài tuần sau bạn mới nhận được “dự án tặng thêm đặc biệt”. Nhưng cuối cùng bạn sẽ nhận được nó. Chậm trễ là hệ quả không tránh khỏi của việc tôi tự làm mọi thứ một mình.

## Lên tiếng công khai

Nếu thấy bực bội, có thể bạn muốn phàn nàn, và một cách người ta hay phàn nàn là qua đánh giá của người đọc, đặc biệt trên amazon.com. Nếu muốn làm vậy, xin hãy liên hệ với tôi trước để xem tôi có thể giải quyết điều bạn phàn nàn hay không.

Hãy ý thức được sức mạnh mà bạn có với tư cách người đọc, và xin hãy dùng nó một cách công bằng. Một đánh giá tiêu cực duy nhất có thể gây ảnh hưởng lớn hơn bạn tưởng. Nó chắc chắn có thể lấn át nửa tá (half-a-dozen) đánh giá tích cực. Trong một vài trường hợp, người ta đã bực mình vì những chuyện nhỏ như không tìm được nguồn mua một linh kiện. Tôi hẳn đã sẵn lòng giúp họ nếu họ hỏi tôi.

Bán hàng trực tuyến là nguồn thu nhập chính của tôi, và mức đánh giá bốn sao rưỡi (four-and-a-half-star) của tôi rất quan trọng. Dĩ nhiên, nếu bạn đơn giản là không thích cách tôi viết cuốn sách này, bạn nên nói ra.

## Đi xa hơn

Sau khi đi hết *Make: Electronics,* bạn sẽ nắm được nhiều nguyên lý cơ bản liên quan. Tôi muốn nghĩ rằng nếu bạn muốn biết thêm, cuốn tiếp theo của tôi, *Make: More Electronics*, là bước kế tiếp lý tưởng. Nó khó hơn một chút, nhưng dùng cùng phương pháp “Học bằng Khám phá”. Ý định của tôi là bạn sẽ đạt được mức hiểu biết về điện tử mà tôi coi là “trung cấp”.

Tôi không đủ trình độ để viết một cuốn hướng dẫn “nâng cao”, và vì thế tôi không định viết cuốn thứ ba với tiêu đề kiểu như *Make Even More Electronics.*

Bạn có thể cân nhắc mua các sách tra cứu mà tôi đã viết: *The Encyclopedia of Electronic Components* gồm ba tập, hai trong số đó được viết cùng một nhà nghiên cứu rất giỏi tên là Fredrik Jansson. Các linh kiện được liệt kê theo loại, nên nếu bạn tra một linh kiện mà nó không hoàn toàn là thứ bạn muốn, thì linh kiện ngay kế tiếp trong sách—có thể là thứ bạn chưa từng nghe đến—lại có thể là lời giải cho vấn đề của bạn.

Và phòng khi bạn quen ai đó nhỏ tuổi hơn, khó tập trung lâu, tôi đã viết một cuốn ngắn hơn nhiều tên là *Easy Electronics* mà tôi muốn nghĩ là phần nhập môn đơn giản nhất có thể về các ý tưởng cơ bản. Có bộ kit cho cuốn sách đó, và các dự án dễ đến mức bạn thậm chí không cần dụng cụ để lắp ráp. Hãy tưởng tượng xem: Một cuốn sách thực hành (hands-on) mà không cần dụng cụ!

Nếu bạn thích tự chế tạo đồ vật, tôi phải nhắc đến cuốn *Make: Tools,* của tôi, là hướng dẫn dùng dụng cụ cầm tay, theo cùng cách tiếp cận thực hành (hands-on) như *Make: Electronics.* Nó bắt đầu bằng cách mô tả việc dùng cưa tay, và kết thúc bằng việc chỉ bạn cách làm những chiếc hộp nhỏ bằng nhựa—có thể chính là thứ bạn cần cho các dự án điện tử của mình.

*—Charles Platt*
