# Chương 9: TÍN HIỆU ĐO LƯỜNG ĐIỆN (ELECTRICAL INSTRUMENTATION SIGNALS)

## 9.1 Tín hiệu analog và digital

Instrumentation (đo lường và điều khiển) là một lĩnh vực nghiên cứu và công việc xoay quanh việc đo và điều khiển các quá trình vật lý. Các quá trình vật lý này bao gồm áp suất, nhiệt độ, lưu lượng và thành phần hoá học. Một thiết bị đo (instrument) là một thiết bị đo và/hoặc tác động để điều khiển bất kỳ loại quá trình vật lý nào. Do các đại lượng điện như điện áp và dòng điện dễ đo, dễ xử lý và dễ truyền đi xa, chúng được dùng rộng rãi để biểu diễn các biến vật lý như vậy và truyền thông tin tới các vị trí ở xa.

*Tín hiệu* (*signal*) là bất kỳ loại đại lượng vật lý nào truyền tải thông tin. Lời nói nghe được chắc chắn là một loại tín hiệu, vì nó truyền tải suy nghĩ (thông tin) của người này tới người khác qua môi trường vật lý là âm thanh. Cử chỉ tay cũng là tín hiệu, truyền tải thông tin bằng ánh sáng. Văn bản này là một loại tín hiệu khác, được tâm trí đã học tiếng Anh (English-trained) của bạn hiểu thành thông tin về mạch điện. Trong chương này, từ *tín hiệu* sẽ được dùng chủ yếu để chỉ một đại lượng điện là điện áp hoặc dòng điện được dùng để *biểu diễn* hay *biểu thị* một đại lượng vật lý nào đó khác.

Tín hiệu *analog* là loại tín hiệu biến thiên liên tục, trái với việc có một số bậc giới hạn dọc theo dải của nó (gọi là *digital*). Một ví dụ nổi tiếng (well-known) về analog và digital là đồng hồ: analog là loại có kim quay chậm quanh một mặt số tròn, còn digital là loại có màn hình hiển thị số thập phân hoặc có ”kim giây” (”second-hand”) giật từng nấc thay vì quay đều. Đồng hồ analog không có giới hạn vật lý nào về mức độ tinh khi hiển thị thời gian, vì ”kim” của nó chuyển động đều, không ngắt quãng. Ngược lại, đồng hồ digital không thể hiển thị bất kỳ đơn vị thời gian nào nhỏ hơn mức màn hình của nó cho phép. Loại đồng hồ có ”kim giây” (”second-hand”) giật theo khoảng 1 giây (1-second) là một thiết bị digital có *độ phân giải* (*resolution*) tối thiểu là một giây.

Cả tín hiệu analog và digital đều được ứng dụng trong điện tử hiện đại, và sự khác biệt giữa hai dạng thông tin cơ bản này là điều sẽ được bàn chi tiết hơn nhiều ở phần sau của cuốn sách. Hiện tại, tôi sẽ giới hạn phạm vi thảo luận này ở tín hiệu analog, vì các hệ thống dùng chúng có xu hướng thiết kế đơn giản hơn.

Với nhiều đại lượng vật lý, đặc biệt là đại lượng điện, tính biến thiên analog rất dễ có được. Nếu một đại lượng vật lý như vậy được dùng làm môi trường tín hiệu, nó sẽ có thể biểu diễn các biến thiên của thông tin với độ phân giải gần như không giới hạn.

Trong những ngày đầu của instrumentation công nghiệp, khí nén được dùng làm môi trường tín hiệu để truyền thông tin từ các thiết bị đo tới các thiết bị chỉ thị và điều khiển đặt ở xa. Lượng áp suất không khí tương ứng với độ lớn của bất kỳ biến nào đang được đo. Không khí sạch, khô ở khoảng 20 pound trên inch vuông (PSI) được cấp từ máy nén khí qua ống tới thiết bị đo và sau đó được thiết bị đó điều chỉnh theo đại lượng đang đo để tạo ra tín hiệu đầu ra tương ứng. Ví dụ, một thiết bị ”transmitter” (bộ phát) mức khí nén (tín hiệu không khí) được thiết lập để đo chiều cao nước (”biến quá trình”, ”process variable”) trong bể chứa sẽ xuất áp suất không khí thấp khi bể rỗng, áp suất trung bình khi bể đầy một phần, và áp suất cao khi bể đầy hoàn toàn.

![](images/p312_1.png)

”Bộ chỉ thị mức nước” (”water level indicator”, LI) chẳng qua chỉ là một đồng hồ áp suất đo áp suất không khí trong đường tín hiệu khí nén. Áp suất không khí này, là một *tín hiệu*, đến lượt nó là sự biểu diễn mức nước trong bể. Bất kỳ biến thiên mức nào trong bể cũng có thể được biểu diễn bằng một biến thiên thích hợp trong áp suất của tín hiệu khí nén. Ngoài một số giới hạn thực tế do cơ học của các thiết bị áp suất không khí áp đặt, tín hiệu khí nén này biến thiên vô hạn, có thể biểu diễn bất kỳ mức độ thay đổi nào của mức nước, và do đó là *analog* theo nghĩa đúng nhất của từ này.

Dù có vẻ thô sơ, kiểu hệ thống tín hiệu khí nén này đã tạo thành xương sống của nhiều hệ thống đo lường và điều khiển công nghiệp trên khắp thế giới, và ngày nay vẫn được dùng nhờ tính đơn giản, an toàn và tin cậy. Tín hiệu áp suất không khí dễ truyền qua các ống rẻ tiền, dễ đo (bằng đồng hồ áp suất cơ khí), và dễ xử lý bằng các thiết bị cơ khí dùng ống xếp, màng, van và các thiết bị khí nén khác. Tín hiệu áp suất không khí không chỉ hữu ích để *đo* các quá trình vật lý, mà còn để *điều khiển* chúng. Với một piston hay màng đủ lớn, một tín hiệu áp suất không khí nhỏ có thể được dùng để tạo ra một lực cơ học lớn, lực này có thể được dùng để di chuyển một van hay thiết bị điều khiển khác. Đã có những hệ thống điều khiển tự động hoàn chỉnh được làm với áp suất không khí là môi trường tín hiệu. Chúng đơn giản, tin cậy và tương đối dễ hiểu. Tuy nhiên, các giới hạn thực tế về độ chính xác tín hiệu áp suất không khí có thể quá hạn chế trong một số trường hợp, đặc biệt khi khí nén không sạch và khô, và khi có khả năng rò rỉ ống.

Với sự ra đời của các bộ khuếch đại điện tử bán dẫn (solid-state) và các tiến bộ công nghệ khác, các đại lượng điện như điện áp và dòng điện trở nên thực tế để dùng làm môi trường tín hiệu cho thiết bị đo analog. Thay vì dùng tín hiệu áp suất khí nén để chuyển tiếp thông tin về độ đầy của bể chứa nước, tín hiệu điện có thể chuyển tiếp cùng thông tin đó qua các dây mảnh (thay vì ống) và không cần sự hỗ trợ của các thiết bị đắt tiền như máy nén khí để hoạt động:

![](images/p313_1.png)

Tín hiệu điện tử analog vẫn là loại tín hiệu chính được dùng trong thế giới instrumentation hiện nay (tháng 1 năm 2001), nhưng nó đang nhường chỗ cho các phương thức truyền thông digital trong nhiều ứng dụng (sẽ nói thêm về chủ đề đó sau). Bất chấp những thay đổi về công nghệ, việc hiểu thấu đáo các nguyên tắc cơ bản luôn là điều tốt, nên những thông tin sau sẽ không bao giờ thực sự lỗi thời.

Một khái niệm quan trọng được áp dụng trong nhiều hệ thống tín hiệu instrumentation analog là ”live zero” (điểm không sống), một cách chuẩn để chia thang tín hiệu sao cho chỉ thị 0 phần trăm có thể được phân biệt với trạng thái của một hệ thống ”chết”. Lấy hệ thống tín hiệu khí nén làm ví dụ: nếu dải áp suất tín hiệu cho transmitter và indicator được thiết kế là 0 tới 12 PSI, với 0 PSI biểu thị 0 phần trăm giá trị đo quá trình và 12 PSI biểu thị 100 phần trăm, thì một tín hiệu nhận được là 0 phần trăm có thể là một giá trị đọc hợp lệ 0 phần trăm *hoặc* có thể nghĩa là hệ thống đang trục trặc (máy nén khí dừng, ống bị vỡ, transmitter trục trặc, v.v.). Khi điểm 0 phần trăm được biểu thị bằng 0 PSI, sẽ không có cách dễ dàng nào để phân biệt trường hợp này với trường hợp kia.

Tuy nhiên, nếu ta chia thang các thiết bị (transmitter và indicator) để dùng thang 3 tới 15 PSI, với 3 PSI biểu thị 0 phần trăm và 15 PSI biểu thị 100 phần trăm, bất kỳ loại trục trặc nào dẫn tới áp suất không khí bằng không tại indicator sẽ cho giá trị đọc -25 phần trăm (0 PSI), rõ ràng là một giá trị lỗi. Khi đó người nhìn vào indicator sẽ có thể biết ngay có điều gì đó không ổn.

Không phải mọi chuẩn tín hiệu đều được thiết lập với đường gốc live zero, nhưng các chuẩn tín hiệu chắc chắn hơn (3-15 PSI, 4-20 mA) thì có, và có lý do chính đáng.

- **ÔN TẬP:**
- *Tín hiệu* là bất kỳ loại đại lượng phát hiện được nào dùng để truyền thông tin.
- Tín hiệu *analog* là tín hiệu có thể biến thiên liên tục, hay vô hạn, để biểu diễn bất kỳ lượng thay đổi nhỏ nào.
- Tín hiệu *khí nén* (*Pneumatic*), hay áp suất không khí, từng được dùng chủ yếu trong các hệ thống tín hiệu instrumentation công nghiệp. Nó đã phần lớn bị thay thế bởi các tín hiệu điện analog như điện áp và dòng điện.
- *Live zero* chỉ một thang tín hiệu analog dùng một đại lượng khác không (non-zero) để biểu thị 0 phần trăm giá trị đo thực tế (real-world), để bất kỳ trục trặc hệ thống nào dẫn tới trạng thái ”nghỉ” tự nhiên với áp suất, điện áp hay dòng điện tín hiệu bằng không đều có thể được nhận ra ngay.

## 9.2 Hệ thống tín hiệu điện áp

Việc dùng điện áp biến đổi cho tín hiệu instrumentation có vẻ là một lựa chọn khá hiển nhiên để khám phá. Hãy xem một thiết bị tín hiệu điện áp có thể được dùng để đo và chuyển tiếp thông tin về mức nước trong bể thế nào:

![](images/p314_1.png)

”Transmitter” trong sơ đồ này chứa nguồn điện áp ổn áp chính xác riêng của nó, và nấc potentiometer được thay đổi theo chuyển động của một phao bên trong bể nước đi theo mức nước. ”Indicator” chẳng qua chỉ là một voltmeter có thang được hiệu chuẩn để đọc theo một đơn vị chiều cao nước nào đó (inch, feet, mét) thay vì volt.

Khi mức nước trong bể thay đổi, phao sẽ di chuyển. Khi phao di chuyển, wiper của potentiometer sẽ di chuyển tương ứng, chia một tỷ lệ khác của điện áp pin để đi qua cáp hai conductor (two-conductor) tới bộ chỉ thị mức. Kết quả là điện áp mà indicator nhận được sẽ biểu thị mức nước trong bể chứa.

Hệ thống transmitter/indicator sơ cấp này tin cậy và dễ hiểu, nhưng nó có những hạn chế. Có lẽ lớn nhất là việc độ chính xác của hệ thống có thể bị ảnh hưởng bởi điện trở cáp quá lớn. Hãy nhớ rằng voltmeter thực lấy một lượng dòng điện nhỏ, dù lý tưởng là voltmeter hoàn toàn không lấy dòng điện nào. Do đó, đặc biệt với loại meter movement analog nặng, chắc chắn có lẽ được dùng cho một hệ thống chất lượng công nghiệp (industrial-quality), sẽ có một lượng dòng điện nhỏ qua các dây của cáp 2 conductor (2-conductor). Cáp, có một lượng điện trở nhỏ dọc theo chiều dài của nó, do đó sẽ làm rơi một lượng điện áp nhỏ, để lại điện áp trên các dây của indicator nhỏ hơn so với trên các dây của transmitter. Sự mất điện áp này, dù nhỏ đến đâu, tạo thành một sai số đo:

![](images/p315_1.png)

Các ký hiệu resistor đã được thêm vào các dây của cáp để cho thấy điều đang xảy ra trong một hệ thống thực. Hãy nhớ rằng các điện trở này có thể được giảm thiểu bằng dây cỡ lớn (heavy-gauge) (tốn thêm chi phí) và/hoặc giảm bớt ảnh hưởng của chúng bằng cách dùng một voltmeter điện trở cao (high-resistance) (null-balance?) làm indicator (phức tạp thêm).

Bất chấp nhược điểm cố hữu này, tín hiệu điện áp vẫn được dùng trong nhiều ứng dụng nhờ thiết kế cực kỳ đơn giản. Một chuẩn tín hiệu phổ biến là 0-10 volt, nghĩa là tín hiệu 0 volt biểu thị 0 phần trăm giá trị đo, 10 volt biểu thị 100 phần trăm giá trị đo, 5 volt biểu thị 50 phần trăm giá trị đo, v.v. Các thiết bị được thiết kế để xuất và/hoặc nhận dải tín hiệu chuẩn này có bán từ các nhà sản xuất lớn. Một dải điện áp phổ biến hơn là 1-5 volt, dải này dùng khái niệm ”live zero” để chỉ thị sự cố mạch.

- **ÔN TẬP:**
- Điện áp DC có thể được dùng làm tín hiệu analog để chuyển tiếp thông tin từ vị trí này tới vị trí khác.
- Một nhược điểm lớn của truyền tín hiệu bằng điện áp là khả năng điện áp tại indicator (voltmeter) sẽ nhỏ hơn điện áp tại nguồn tín hiệu, do điện trở đường dây và dòng điện mà indicator lấy. Sự giảm điện áp này dọc theo chiều dài conductor tạo thành một sai số đo từ transmitter tới indicator.

## 9.3 Hệ thống tín hiệu dòng điện

Bằng cách dùng các bộ khuếch đại điện tử, có thể thiết kế một mạch xuất ra một lượng dòng điện không đổi thay vì một lượng điện áp không đổi. Tập hợp linh kiện này được gọi chung là *nguồn dòng điện* (*current source*), và ký hiệu của nó trông như sau:

![](images/p316_1.png)

Nguồn dòng điện tạo ra bao nhiêu điện áp trên hai cực của nó tuỳ theo cần thiết để tạo ra một lượng dòng điện không đổi qua nó. Điều này hoàn toàn ngược với nguồn điện áp (một pin lý tưởng), vốn sẽ xuất ra bao nhiêu dòng điện tuỳ theo mạch ngoài đòi hỏi để duy trì điện áp đầu ra không đổi. Theo quy ước ký hiệu ”dòng điện quy ước” (”conventional flow”) điển hình của các thiết bị điện tử, mũi tên chỉ *ngược* chiều chuyển động của electron. Xin lỗi vì cách ký hiệu gây nhầm lẫn này: một di sản khác của giả định sai của Benjamin Franklin về dòng electron!

![](images/p316_2.png)

Nguồn dòng điện có thể được chế tạo thành thiết bị biến đổi, giống như nguồn điện áp, và chúng có thể được thiết kế để tạo ra lượng dòng điện rất chính xác. Nếu một thiết bị transmitter được chế tạo với nguồn dòng điện biến đổi thay vì nguồn điện áp biến đổi, ta có thể thiết kế một hệ thống tín hiệu instrumentation dựa trên dòng điện thay vì điện áp:

![](images/p317_1.png)

Cơ chế hoạt động bên trong của nguồn dòng điện của transmitter không cần quan tâm ở đây, chỉ cần biết rằng đầu ra của nó thay đổi theo thay đổi vị trí phao, giống như bố trí potentiometer trong hệ thống tín hiệu điện áp đã thay đổi điện áp đầu ra theo vị trí phao.

Giờ hãy để ý rằng indicator là một ammeter chứ không phải voltmeter (thang được hiệu chuẩn theo inch, feet hay mét nước trong bể, như mọi khi). Vì mạch có cấu hình nối tiếp (kể cả các điện trở cáp), dòng điện sẽ *bằng nhau chính xác* qua mọi linh kiện. Dù có hay không có điện trở cáp, dòng điện tại indicator đúng bằng dòng điện tại transmitter, và do đó không phát sinh sai số như có thể có với hệ thống tín hiệu điện áp. Sự đảm bảo tín hiệu không suy giảm này là một ưu điểm rõ rệt của hệ thống tín hiệu dòng điện so với hệ thống tín hiệu điện áp.

Chuẩn tín hiệu dòng điện phổ biến nhất hiện nay là vòng *4 tới 20 milliamp* (4-20 mA), với 4 milliamp biểu thị 0 phần trăm giá trị đo, 20 milliamp biểu thị 100 phần trăm, 12 milliamp biểu thị 50 phần trăm, v.v. Một đặc điểm tiện lợi của chuẩn 4-20 mA là dễ chuyển đổi tín hiệu sang các thiết bị chỉ thị 1-5 volt. Một resistor chính xác 250 ohm đơn giản nối tiếp với mạch sẽ tạo ra sụt áp 1 volt ở 4 milliamp, sụt áp 5 volt ở 20 milliamp, v.v.:

![](images/p318_1.png)

```
----------------------------------------
| Percent of  |   4-20 mA  |   1-5 V   |
| measurement |   signal   |   signal  |
----------------------------------------
|      0      |   4.0 mA   |   1.0 V   |
----------------------------------------
|     10      |   5.6 mA   |   1.4 V   |
----------------------------------------
|     20      |   7.2 mA   |   1.8 V   |
----------------------------------------
|     25      |   8.0 mA   |   2.0 V   |
----------------------------------------
|     30      |   8.8 mA   |   2.2 V   |
----------------------------------------
|     40      |  10.4 mA   |   2.6 V   |
----------------------------------------
|     50      |  12.0 mA   |   3.0 V   |
----------------------------------------
|     60      |  13.6 mA   |   3.4 V   |
----------------------------------------
|     70      |  15.2 mA   |   3.8 V   |
----------------------------------------
|     75      |  16.0 mA   |   4.0 V   |
---------------------------------------
|     80      |  16.8 mA   |   4.2 V   |
----------------------------------------
|     90      |  18.4 mA   |   4.6 V   |
----------------------------------------
|    100      |  20.0 mA   |   5.0 V   |
----------------------------------------
```

Thang vòng dòng điện 4-20 milliamp không phải lúc nào cũng là chuẩn *duy nhất* cho các thiết bị dòng điện: từng có một thời gian tồn tại cả chuẩn 10-50 milliamp, nhưng chuẩn đó từ lâu đã lỗi thời. Một lý do khiến vòng 4-20 milliamp cuối cùng chiếm ưu thế là an toàn: với điện áp mạch thấp hơn và mức dòng điện thấp hơn so với các thiết kế hệ thống 10-50 mA, ít có khả năng gây thương tích do điện giật cho người và/hoặc phát sinh tia lửa có thể đốt cháy bầu khí quyển dễ cháy trong một số môi trường công nghiệp.

- **ÔN TẬP:**
- *Nguồn dòng điện* là một thiết bị (thường được chế tạo từ nhiều linh kiện điện tử) xuất ra một lượng dòng điện không đổi qua mạch, giống như nguồn điện áp (pin lý tưởng) xuất ra một lượng điện áp không đổi cho mạch.
- Một mạch instrumentation ”vòng” dòng điện dựa vào nguyên tắc của mạch nối tiếp là dòng điện bằng nhau qua mọi linh kiện để đảm bảo không có sai số tín hiệu do điện trở dây.
- Chuẩn tín hiệu dòng điện analog phổ biến nhất hiện nay là ”vòng dòng điện 4 tới 20 milliamp”.

## 9.4 Tachogenerator

Máy phát điện cơ là một thiết bị có khả năng tạo ra điện năng từ năng lượng cơ học, thường là sự quay của một trục. Khi không nối với điện trở load, máy phát sẽ tạo ra điện áp gần tỷ lệ với tốc độ trục. Với cấu tạo và thiết kế chính xác, máy phát có thể được chế tạo để tạo ra điện áp rất chính xác trong một số dải tốc độ trục nhất định, nhờ đó rất phù hợp (well-suited) làm thiết bị đo tốc độ trục trong thiết bị cơ khí. Một máy phát được thiết kế và chế tạo riêng cho mục đích này được gọi là *tachometer* hay *tachogenerator* (máy phát tốc). Thường thì người ta dùng từ ”tach” (phát âm là ”tack”) thay vì cả từ.

![](images/p319_1.png)

Bằng cách đo điện áp do tachogenerator tạo ra, bạn có thể dễ dàng xác định tốc độ quay của bất cứ thứ gì nối cơ khí với nó. Một trong những dải tín hiệu điện áp phổ biến hơn dùng với tachogenerator là 0 tới 10 volt. Hiển nhiên, vì tachogenerator không thể tạo ra điện áp khi nó không quay, điểm không không thể là ”sống” trong chuẩn tín hiệu này. Có thể mua tachogenerator với các tốc độ ”toàn thang” (”full-scale”) (10 volt) khác nhau cho các ứng dụng khác nhau. Dù về lý thuyết có thể dùng mạch chia điện áp với tachogenerator để mở rộng dải tốc độ đo được trong thang 0-10 volt, không nên cho một thiết bị chính xác như thế này chạy quá tốc độ đáng kể, nếu không tuổi thọ của nó sẽ bị rút ngắn.

Tachogenerator cũng có thể chỉ hướng quay bằng cực tính của điện áp đầu ra. Khi chiều quay của một máy phát DC kiểu nam châm vĩnh cửu (permanent-magnet) bị đảo ngược, cực tính điện áp đầu ra của nó sẽ đổi. Trong các hệ thống đo lường và điều khiển cần chỉ thị hướng, tachogenerator là một cách dễ dàng để xác định điều đó.

Tachogenerator thường được dùng để đo tốc độ của motor điện, động cơ, và các thiết bị mà chúng dẫn động: băng tải, máy công cụ, máy trộn, quạt, v.v.

## 9.5 Thermocouple

Một hiện tượng thú vị được ứng dụng trong lĩnh vực instrumentation là hiệu ứng Seebeck, tức là việc tạo ra một điện áp nhỏ dọc theo chiều dài một sợi dây do chênh lệch nhiệt độ dọc theo sợi dây đó. Hiệu ứng này dễ quan sát và ứng dụng nhất với một mối nối của hai kim loại khác nhau tiếp xúc nhau, mỗi kim loại tạo ra một điện áp Seebeck khác nhau dọc theo chiều dài của nó, dẫn tới một điện áp giữa hai đầu dây (không nối). Hầu hết mọi cặp kim loại khác nhau đều tạo ra điện áp đo được khi mối nối của chúng bị nung nóng, một số tổ hợp kim loại tạo ra nhiều điện áp trên mỗi độ nhiệt hơn các tổ hợp khác:

![](images/p320_1.png)

Hiệu ứng Seebeck khá tuyến tính; tức là điện áp do mối nối nóng của hai dây tạo ra tỷ lệ thuận với nhiệt độ. Điều này có nghĩa là nhiệt độ của mối nối dây kim loại có thể được xác định bằng cách đo điện áp tạo ra. Như vậy, hiệu ứng Seebeck cho ta một phương pháp điện để đo nhiệt độ.

Khi một cặp kim loại khác nhau được nối với nhau nhằm mục đích đo nhiệt độ, thiết bị tạo thành được gọi là *thermocouple* (cặp nhiệt điện). Thermocouple làm cho instrumentation dùng kim loại có độ tinh khiết cao để có quan hệ nhiệt độ/điện áp chính xác (tuyến tính và dự đoán được nhất có thể).

Điện áp Seebeck khá nhỏ, cỡ hàng chục millivolt với phần lớn các dải nhiệt độ. Điều này khiến chúng hơi khó đo chính xác. Ngoài ra, việc *bất kỳ* mối nối nào giữa các kim loại khác nhau cũng tạo ra điện áp phụ thuộc nhiệt độ (temperature-dependent) gây ra vấn đề khi ta cố nối thermocouple với voltmeter để hoàn thành mạch:

![](images/p320_2.png)

Mối nối sắt/đồng thứ hai, tạo bởi kết nối giữa thermocouple và meter trên dây phía trên, sẽ tạo ra một điện áp phụ thuộc nhiệt độ (temperature-dependent) có cực tính ngược với điện áp tạo ra tại mối nối đo. Điều này có nghĩa là điện áp giữa hai dây đồng của voltmeter sẽ là hàm của *chênh lệch* nhiệt độ giữa hai mối nối, chứ không chỉ của nhiệt độ tại mối nối đo. Ngay cả với các loại thermocouple mà đồng không phải là một trong hai kim loại khác nhau, sự kết hợp của hai kim loại nối với dây đồng của thiết bị đo cũng tạo thành một mối nối tương đương với mối nối đo:

![](images/p321_1.png)

Mối nối thứ hai này được gọi là mối nối *tham chiếu* (*reference*) hay mối nối *lạnh* (*cold*), để phân biệt với mối nối ở đầu đo, và không có cách nào tránh được việc có nó trong mạch thermocouple. Trong một số ứng dụng, cần đo chênh lệch nhiệt độ giữa hai điểm, và tính chất cố hữu này của thermocouple có thể được khai thác để tạo ra một hệ thống đo rất đơn giản.

![](images/p321_2.png)

Tuy nhiên, trong phần lớn ứng dụng, mục đích là chỉ đo nhiệt độ tại một điểm duy nhất, và trong những trường hợp này mối nối thứ hai trở thành một trở ngại cho chức năng.

Việc bù cho điện áp do mối nối tham chiếu tạo ra thường được thực hiện bằng một mạch đặc biệt được thiết kế để đo nhiệt độ ở đó và tạo ra một điện áp tương ứng để chống lại ảnh hưởng của mối nối tham chiếu. Tới đây có thể bạn thắc mắc: ”Nếu ta phải dùng tới một dạng đo nhiệt độ khác chỉ để khắc phục một đặc điểm kỳ quặc của thermocouple, thì cần gì phải dùng thermocouple để đo nhiệt độ nữa? Sao không dùng luôn dạng đo nhiệt độ khác này, dù nó là gì, để làm việc đó?” Câu trả lời là thế này: vì các dạng đo nhiệt độ khác dùng để bù mối nối tham chiếu không bền bỉ hay linh hoạt bằng một mối nối thermocouple, nhưng làm tốt việc đo nhiệt độ phòng tại vị trí mối nối tham chiếu. Ví dụ, mối nối đo của thermocouple có thể được đưa vào ống khói 1800 độ (F) của một lò giữ nhiệt ở xưởng đúc, trong khi mối nối tham chiếu nằm cách đó cả trăm feet trong một tủ kim loại ở nhiệt độ môi trường, được đo nhiệt độ bằng một thiết bị không bao giờ có thể sống sót trong cái nóng hay bầu khí ăn mòn của lò.

Điện áp do các mối nối thermocouple tạo ra hoàn toàn phụ thuộc vào nhiệt độ. Bất kỳ dòng điện nào trong mạch thermocouple đều là hàm của điện trở mạch chống lại điện áp này (I=E/R). Nói cách khác, quan hệ giữa nhiệt độ và điện áp Seebeck là cố định, còn quan hệ giữa nhiệt độ và dòng điện thì biến đổi, tuỳ thuộc vào điện trở tổng của mạch. Với các conductor thermocouple đủ to, có thể tạo ra dòng điện tới hàng trăm amp từ một cặp mối nối thermocouple duy nhất! (Tôi thực sự đã thấy điều này trong một thí nghiệm ở phòng thí nghiệm, dùng các thanh đồng và hợp kim đồng/nickel to để tạo thành các mối nối và conductor của mạch.)

Vì mục đích đo, voltmeter dùng trong mạch thermocouple được thiết kế để có điện trở rất cao nhằm tránh mọi sụt áp gây sai số (error-inducing) dọc theo dây thermocouple. Vấn đề sụt áp dọc theo chiều dài conductor ở đây còn nghiêm trọng hơn so với các tín hiệu điện áp DC đã bàn trước đó, vì ở đây mối nối chỉ tạo ra vài millivolt điện áp. Ta đơn giản là không thể để có dù chỉ một millivolt sụt áp dọc theo chiều dài conductor mà không gây ra sai số đo nhiệt độ nghiêm trọng.

Vậy thì lý tưởng nhất là dòng điện trong mạch thermocouple bằng không. Các thiết bị chỉ thị thermocouple đời đầu dùng mạch đo điện áp potentiometric null-balance để đo điện áp mối nối. Dòng thiết bị chỉ thị/ghi nhiệt độ ”Speedomax” đời đầu của Leeds & Northrup là một ví dụ tốt của công nghệ này. Các thiết bị hiện đại hơn dùng mạch khuếch đại semiconductor để cho tín hiệu điện áp của thermocouple điều khiển một thiết bị chỉ thị mà lấy rất ít hoặc không lấy dòng điện trong mạch.

Tuy nhiên, thermocouple có thể được chế tạo từ dây cỡ lớn (heavy-gauge) để có điện trở thấp, và được nối theo cách tạo ra dòng điện rất cao cho các mục đích khác ngoài đo nhiệt độ. Một mục đích như vậy là phát điện. Bằng cách nối nhiều thermocouple nối tiếp, xen kẽ nóng/lạnh ở mỗi mối nối, có thể chế tạo một thiết bị gọi là *thermopile* (pin nhiệt điện) để tạo ra lượng điện áp và dòng điện đáng kể:

![](images/p322_1.png)

Khi bộ mối nối bên trái và bên phải ở cùng nhiệt độ, điện áp tại mỗi mối nối sẽ bằng nhau và các cực tính ngược nhau sẽ triệt tiêu cho điện áp cuối cùng bằng không. Tuy nhiên, nếu bộ mối nối bên trái được nung nóng và bộ bên phải được làm lạnh, điện áp tại mỗi mối nối bên trái sẽ lớn hơn mỗi mối nối bên phải, dẫn tới điện áp đầu ra tổng bằng tổng mọi chênh lệch của các cặp mối nối. Trong thermopile, mọi thứ được bố trí chính xác như vậy. Một nguồn nhiệt (đốt cháy, chất phóng xạ mạnh, nhiệt mặt trời, v.v.) được đặt vào một bộ mối nối, trong khi bộ kia được gắn vào một loại tản nhiệt nào đó (làm mát bằng không khí hoặc nước, air- or water-cooled). Thú vị là khi electron chảy qua một mạch load bên ngoài nối với thermopile, năng lượng nhiệt được chuyển từ các mối nối nóng sang các mối nối lạnh, minh hoạ một hiện tượng nhiệt điện (thermo-electric) khác: cái gọi là (so-called) *Peltier Effect* (hiệu ứng Peltier, dòng điện truyền năng lượng nhiệt).

Một ứng dụng khác của thermocouple là đo nhiệt độ *trung bình* giữa nhiều vị trí. Cách dễ nhất để làm việc này là nối nhiều thermocouple song song với nhau. Tín hiệu millivolt do mỗi thermocouple tạo ra sẽ được lấy trung bình tại điểm nối song song. Các chênh lệch điện áp giữa các mối nối rơi trên điện trở của các dây thermocouple:

![](images/p323_1.png)

Tuy nhiên, không may là việc lấy trung bình chính xác các thế điện áp Seebeck này phụ thuộc vào việc điện trở dây của mỗi thermocouple bằng nhau. Nếu các thermocouple đặt ở các vị trí khác nhau và dây của chúng nối song song tại một vị trí duy nhất, khó có khả năng chiều dài dây bằng nhau. Thermocouple có chiều dài dây lớn nhất từ điểm đo tới điểm nối song song sẽ có xu hướng có điện trở lớn nhất, và do đó sẽ có ảnh hưởng ít nhất lên điện áp trung bình tạo ra.

Để giúp bù cho điều này, có thể thêm điện trở vào mỗi nhánh mạch thermocouple song song để làm điện trở tương ứng của chúng bằng nhau hơn. Không cần chọn giá trị resistor theo yêu cầu (custom-sizing) cho từng nhánh (để làm điện trở bằng nhau chính xác giữa mọi thermocouple), có thể chấp nhận đơn giản là lắp các resistor có giá trị bằng nhau, cao hơn đáng kể so với điện trở dây thermocouple để các điện trở dây đó có ảnh hưởng nhỏ hơn nhiều lên điện trở nhánh tổng. Các resistor này được gọi là resistor *swamping* (lấn át), vì giá trị tương đối cao của chúng lấn át hay ”nhấn chìm” (”swamp”) điện trở của chính các dây thermocouple:

![](images/p324_1.png)

Vì mối nối thermocouple tạo ra điện áp thấp như vậy, điều bắt buộc là các mối nối dây phải rất sạch và chặt để hoạt động chính xác và tin cậy. Ngoài ra, vị trí của mối nối tham chiếu (nơi các dây thermocouple kim loại khác nhau (dissimilar-metal) nối với đồng tiêu chuẩn) phải được giữ gần thiết bị đo, để đảm bảo thiết bị có thể bù chính xác cho nhiệt độ mối nối tham chiếu. Bất chấp những yêu cầu có vẻ khắt khe này, thermocouple vẫn là một trong những phương pháp đo nhiệt độ công nghiệp bền bỉ và phổ biến nhất hiện nay.

- **ÔN TẬP:**
- *Seebeck Effect* (hiệu ứng Seebeck) là việc tạo ra một điện áp giữa hai kim loại khác nhau được nối với nhau, điện áp này tỷ lệ với nhiệt độ của mối nối đó.
- Trong bất kỳ mạch thermocouple nào, đều có hai mối nối tương đương được tạo thành giữa các kim loại khác nhau. Mối nối đặt tại vị trí cần đo được gọi là mối nối *đo* (*measurement*), còn mối nối kia (đơn lẻ hay tương đương) được gọi là mối nối *tham chiếu* (*reference*).
- Hai mối nối thermocouple có thể được nối đối nhau để tạo ra một tín hiệu điện áp tỷ lệ với chênh lệch nhiệt độ giữa hai mối nối. Một tập hợp các mối nối được nối như vậy nhằm mục đích phát điện được gọi là *thermopile*.
- Khi electron chảy qua các mối nối của thermopile, năng lượng nhiệt được chuyển từ bộ mối nối này sang bộ kia. Đây được gọi là *Peltier Effect*.
- Nhiều mối nối thermocouple có thể được nối song song với nhau để tạo ra một tín hiệu điện áp biểu thị nhiệt độ trung bình giữa các mối nối. Có thể nối các resistor ”swamping” nối tiếp với mỗi thermocouple để giúp duy trì sự cân bằng giữa các mối nối, để điện áp kết quả biểu thị nhiệt độ trung bình thực hơn.
- Điều bắt buộc là dòng điện trong mạch thermocouple phải được giữ thấp nhất có thể để đo chính xác. Ngoài ra, mọi mối nối dây liên quan phải sạch và chặt. Chỉ vài millivolt sụt áp tại bất kỳ chỗ nào trong mạch cũng sẽ gây ra sai số đo đáng kể.

## 9.6 Đo pH

Một phép đo rất quan trọng trong nhiều quá trình hoá học dạng lỏng (công nghiệp, dược phẩm, sản xuất, sản xuất thực phẩm, v.v.) là đo pH: phép đo nồng độ ion hydro trong một dung dịch lỏng. Dung dịch có giá trị pH thấp được gọi là ”acid”, còn dung dịch có pH cao được gọi là ”caustic” (kiềm). Thang pH thông dụng trải từ 0 (acid mạnh) tới 14 (kiềm mạnh), với 7 ở giữa biểu thị nước tinh khiết (trung tính):

![](images/p325_1.png)

pH được định nghĩa như sau: chữ thường (lower-case) ”p” trong pH là viết tắt của logarit thập phân (cơ số mười) âm, còn chữ in hoa (upper-case) ”H” là ký hiệu nguyên tố hydro. Như vậy, pH là phép đo logarit số mol ion hydro (H<sup>+</sup>) trên mỗi lít dung dịch. Nhân tiện, tiền tố ”p” cũng được dùng với các loại phép đo hoá học khác khi muốn có thang logarit, pCO2 (Carbon Dioxide) và pO2 (Oxygen) là hai ví dụ như vậy.

Thang pH logarit hoạt động như sau: dung dịch có 10<sup>−12</sup> mol ion H<sup>+</sup> trên mỗi lít có pH bằng 12; dung dịch có 10<sup>−3</sup> mol ion H<sup>+</sup> trên mỗi lít có pH bằng 3. Dù rất hiếm gặp, vẫn có acid có pH dưới 0 và kiềm có pH trên 14. Dễ hiểu là những dung dịch như vậy khá đậm đặc và phản ứng *cực kỳ* mạnh.

Dù pH có thể được đo bằng sự đổi màu của một số bột hoá chất (”giấy quỳ” (”litmus strip”) là một ví dụ quen thuộc từ các giờ hoá học ở trường trung học), việc giám sát và điều khiển pH liên tục trong quá trình đòi hỏi một cách tiếp cận tinh vi hơn. Cách tiếp cận phổ biến nhất là dùng một điện cực được chế tạo đặc biệt (specially-prepared), được thiết kế để cho ion hydro trong dung dịch di chuyển qua một rào chắn chọn lọc, tạo ra một chênh lệch thế (điện áp) đo được tỷ lệ với pH của dung dịch:

![](images/p326_1.png)

Thiết kế và lý thuyết hoạt động của điện cực pH là một chủ đề rất phức tạp, ở đây chỉ được tìm hiểu sơ lược. Điều quan trọng cần hiểu là hai điện cực này tạo ra một điện áp tỷ lệ thuận với pH của dung dịch. Ở pH bằng 7 (trung tính), các điện cực sẽ tạo ra 0 volt giữa chúng. Ở pH thấp (acid), một điện áp có một cực tính sẽ hình thành, và ở pH cao (kiềm), một điện áp có cực tính ngược lại sẽ hình thành.

Một ràng buộc thiết kế không may của điện cực pH là một trong hai điện cực (gọi là điện cực *đo*, *measurement*) phải được làm bằng thuỷ tinh đặc biệt để tạo ra rào chắn chọn lọc ion (ion-selective) cần thiết để sàng lọc ion hydro khỏi mọi ion khác trôi nổi trong dung dịch. Thuỷ tinh này được pha tạp hoá học bằng ion lithium, đó là thứ làm nó phản ứng điện hoá với ion hydro. Tất nhiên, thuỷ tinh không hẳn là thứ bạn gọi là ”conductor”; đúng hơn, nó là một insulator cực kỳ tốt. Điều này gây ra một vấn đề lớn nếu ý định của ta là đo điện áp giữa hai điện cực. Đường mạch từ một tiếp điểm điện cực, qua rào chắn thuỷ tinh, qua dung dịch, tới điện cực kia, và trở lại qua tiếp điểm của điện cực kia, là một đường có điện trở *cực kỳ* cao.

Điện cực kia (gọi là điện cực *tham chiếu*, *reference*) được làm từ một dung dịch hoá chất đệm pH trung tính (7) (thường là kali clorua) được cho trao đổi ion với dung dịch quá trình qua một vách ngăn xốp, tạo thành một kết nối điện trở tương đối thấp với chất lỏng cần đo. Thoạt đầu, người ta có thể muốn hỏi: sao không nhúng luôn một sợi dây kim loại vào dung dịch để có kết nối điện với chất lỏng? Lý do cách này không được là vì kim loại có xu hướng phản ứng mạnh trong dung dịch ion và có thể tạo ra một điện áp đáng kể trên bề mặt tiếp xúc kim loại với chất lỏng (metal-to-liquid). Cần dùng một bề mặt tiếp xúc hoá chất ướt với dung dịch cần đo để tránh tạo ra một điện áp như vậy, điện áp mà tất nhiên bất kỳ thiết bị đo nào cũng sẽ hiểu sai là biểu thị pH.

Đây là hình minh hoạ cấu tạo của điện cực đo. Hãy để ý màng thuỷ tinh mỏng pha tạp lithium (lithium-doped), nơi điện áp pH được tạo ra:

![](images/p327_1.png)

Đây là hình minh hoạ cấu tạo của điện cực tham chiếu. Mối nối xốp ở đáy điện cực là nơi dung dịch đệm kali clorua và chất lỏng quá trình tiếp xúc với nhau:

![](images/p328_1.png)

Mục đích của điện cực đo là tạo ra điện áp dùng để đo pH của dung dịch. Điện áp này xuất hiện qua bề dày của thuỷ tinh, đặt dây bạc ở một phía của điện áp và dung dịch lỏng ở phía kia. Mục đích của điện cực tham chiếu là tạo ra kết nối ổn định, có điện áp bằng không (zero-voltage) với dung dịch lỏng để có thể tạo một mạch hoàn chỉnh nhằm đo điện áp của điện cực thuỷ tinh. Trong khi kết nối của điện cực tham chiếu với chất lỏng cần đo có thể chỉ vài kilo-ohms, điện trở của điện cực thuỷ tinh có thể từ mười tới chín trăm mega-ohms, tuỳ theo thiết kế điện cực! Vì bất kỳ dòng điện nào trong mạch này cũng phải đi qua điện trở của *cả hai* điện cực (và điện trở của chính chất lỏng cần đo), các điện trở này nối tiếp với nhau và do đó cộng lại thành một tổng còn lớn hơn.

Một voltmeter analog hay thậm chí digital thông thường có điện trở trong quá thấp để đo điện áp trong một mạch điện trở cao (high-resistance) như vậy. Sơ đồ mạch tương đương của một mạch đầu dò pH điển hình minh hoạ vấn đề:

![](images/p329_1.png)

Ngay cả một dòng điện rất nhỏ trong mạch đi qua các điện trở cao của từng thành phần trong mạch (đặc biệt là màng thuỷ tinh của điện cực đo) cũng sẽ tạo ra sụt áp tương đối đáng kể trên các điện trở đó, làm giảm nghiêm trọng điện áp mà meter thấy. Tệ hơn nữa là chênh lệch điện áp do điện cực đo tạo ra rất nhỏ, ở cỡ millivolt (lý tưởng là 59.16 millivolt trên mỗi đơn vị pH ở nhiệt độ phòng). Meter dùng cho việc này phải rất nhạy và có điện trở vào cực kỳ cao.

Giải pháp phổ biến nhất cho vấn đề đo này là dùng một meter có khuếch đại với điện trở trong cực kỳ cao để đo điện áp điện cực, để lấy ít dòng điện qua mạch nhất có thể. Với các linh kiện semiconductor hiện đại, có thể chế tạo không mấy khó khăn một voltmeter có điện trở vào tới 10<sup>17</sup> Ω. Một cách tiếp cận khác, hiếm thấy ngày nay, là dùng một bố trí đo điện áp potentiometric ”null-balance” để đo điện áp này mà không lấy *bất kỳ* dòng điện nào từ mạch cần đo. Nếu một kỹ thuật viên muốn kiểm tra điện áp đầu ra giữa một cặp điện cực pH, đây có lẽ là cách thực tế nhất để làm việc đó khi chỉ dùng thiết bị đo để bàn (benchtop) tiêu chuẩn:

![](images/p329_2.png)

Như thường lệ, kỹ thuật viên sẽ điều chỉnh nguồn điện áp chính xác cho tới khi null detector ghi nhận số không, rồi đọc voltmeter nối song song với nguồn để có giá trị điện áp. Khi bộ phát hiện đã ”về không” (ghi nhận đúng số không), dòng điện trong mạch điện cực pH sẽ bằng không, và do đó không có điện áp rơi trên điện trở của điện cực nào, cho điện áp điện cực thực tại các cực của voltmeter.

Yêu cầu đi dây cho điện cực pH thậm chí còn khắt khe hơn đi dây thermocouple, đòi hỏi các mối nối rất sạch và khoảng cách dây ngắn (10 yard hoặc ít hơn, ngay cả với tiếp điểm mạ vàng (gold-plated) và cáp có vỏ chống nhiễu) để đo chính xác và tin cậy. Tuy nhiên, cũng như với thermocouple, nhược điểm của việc đo pH bằng điện cực được bù lại bằng các ưu điểm: độ chính xác tốt và tương đối đơn giản về kỹ thuật.

Ít công nghệ instrumentation nào gây ra sự kính nể và huyền bí như đo pH, vì nó bị hiểu sai quá rộng rãi và khó troubleshooting. Không đi sâu vào hoá học chính xác của việc đo pH, ở đây có thể đưa ra vài lời khuyên khôn ngoan về các hệ thống đo pH:

- Mọi điện cực pH đều có tuổi thọ hữu hạn, và tuổi thọ đó phụ thuộc rất nhiều vào loại và mức độ khắc nghiệt của điều kiện sử dụng. Trong một số ứng dụng, tuổi thọ điện cực pH một tháng có thể được coi là dài, còn trong các ứng dụng khác, cùng (các) điện cực đó có thể được kỳ vọng dùng được hơn một năm.
- Vì điện cực thuỷ tinh (đo) chịu trách nhiệm tạo ra điện áp tỷ lệ với pH (pH-proportional), nó là điện cực cần nghi ngờ nếu hệ thống đo không tạo ra đủ thay đổi điện áp cho một thay đổi pH nhất định (khoảng 59 millivolt trên mỗi đơn vị pH), hoặc không đáp ứng đủ nhanh với thay đổi nhanh của pH chất lỏng cần đo.
- Nếu một hệ thống đo pH bị ”trôi”, tạo ra sai số lệch, vấn đề nhiều khả năng nằm ở điện cực tham chiếu, vốn phải tạo ra kết nối có điện áp bằng không (zero-voltage) với dung dịch cần đo.
- Vì phép đo pH là sự biểu diễn logarit của nồng độ ion, có một dải điều kiện quá trình khổng lồ được biểu diễn trong thang pH 0-14 tưởng chừng đơn giản. Ngoài ra, do bản chất phi tuyến của thang logarit, thay đổi 1 pH ở đầu trên (chẳng hạn từ 12 lên 13 pH) không biểu thị cùng lượng thay đổi hoạt tính hoá học như thay đổi 1 pH ở đầu dưới (chẳng hạn từ 2 lên 3 pH). Các kỹ sư và kỹ thuật viên hệ thống điều khiển phải nhận thức được động thái này nếu muốn có hy vọng *điều khiển* pH quá trình ở một giá trị ổn định.
- Các điều kiện sau gây hại cho điện cực đo (thuỷ tinh): nhiệt độ cao, mức pH cực đoan (acid hoặc kiềm), nồng độ ion cao trong chất lỏng, mài mòn, acid hydrofluoric trong chất lỏng (acid HF hoà tan thuỷ tinh!), và bất kỳ loại vật liệu nào phủ lên bề mặt thuỷ tinh.
- Thay đổi nhiệt độ trong chất lỏng cần đo ảnh hưởng tới cả đáp ứng của điện cực đo với một mức pH nhất định (lý tưởng là 59 mV trên mỗi đơn vị pH), lẫn pH thực của chất lỏng. Có thể đưa các thiết bị đo nhiệt độ vào chất lỏng, và dùng tín hiệu từ các thiết bị đó để bù cho ảnh hưởng của nhiệt độ lên phép đo pH, nhưng việc này chỉ bù cho đáp ứng mV/pH của điện cực đo, chứ không bù cho thay đổi pH thực của chất lỏng quá trình!

Lĩnh vực đo pH vẫn đang có những tiến bộ, một số hứa hẹn rất nhiều trong việc khắc phục các hạn chế truyền thống của điện cực pH. Một công nghệ như vậy dùng một thiết bị gọi là *field-effect transistor* (transistor hiệu ứng trường) để đo bằng tĩnh điện điện áp do một màng thấm ion (ion-permeable) tạo ra thay vì đo điện áp bằng một mạch voltmeter thực sự. Dù công nghệ này có những hạn chế riêng, ít nhất nó là một khái niệm tiên phong, và có thể tỏ ra thực tế hơn vào một ngày sau này.

- **ÔN TẬP:**
- pH là sự biểu diễn hoạt tính ion hydro trong một chất lỏng. Nó là logarit âm của lượng ion hydro (tính bằng mol) trên mỗi lít chất lỏng. Như vậy: 10<sup>−11</sup> mol ion hydro trong 1 lít chất lỏng = 11 pH. 10<sup>−5.3</sup> mol ion hydro trong 1 lít chất lỏng = 5.3 pH.
- Thang pH cơ bản trải từ 0 (acid mạnh) tới 7 (trung tính, nước tinh khiết) tới 14 (kiềm mạnh). Có thể có các dung dịch hoá chất có mức pH dưới không và trên 14, nhưng hiếm.
- pH có thể được đo bằng cách đo điện áp tạo ra giữa hai điện cực đặc biệt nhúng trong dung dịch lỏng.
- Một điện cực, làm bằng thuỷ tinh đặc biệt, được gọi là điện cực *đo*. Nhiệm vụ của nó là tạo ra một điện áp nhỏ tỷ lệ với pH (lý tưởng là 59.16 mV trên mỗi đơn vị pH).
- Điện cực kia (gọi là điện cực *tham chiếu*) dùng một mối nối xốp giữa chất lỏng cần đo và một dung dịch đệm pH trung tính, ổn định (thường là kali clorua) để tạo ra một kết nối điện có điện áp bằng không (zero-voltage) với chất lỏng. Điều này tạo ra một điểm thông mạch cho một mạch hoàn chỉnh, để điện áp tạo ra qua bề dày thuỷ tinh trong điện cực đo có thể được đo bằng một voltmeter bên ngoài.
- Điện trở cực kỳ cao của màng thuỷ tinh của điện cực đo buộc phải dùng một voltmeter có điện trở trong cực kỳ cao, hoặc một voltmeter null-balance, để đo điện áp.

## 9.7 Strain gauge (cảm biến biến dạng)

Nếu một dải kim loại dẫn điện bị kéo giãn, nó sẽ trở nên mảnh hơn và dài hơn, cả hai thay đổi đều làm tăng điện trở giữa hai đầu (end-to-end). Ngược lại, nếu một dải kim loại dẫn điện chịu lực nén (mà không bị oằn), nó sẽ bè ra và ngắn lại. Nếu các ứng suất này được giữ trong giới hạn đàn hồi của dải kim loại (để dải không bị biến dạng vĩnh viễn), dải có thể được dùng làm phần tử đo lực vật lý, lượng lực tác dụng được suy ra từ việc đo điện trở của nó.

Thiết bị như vậy được gọi là *strain gauge*. Strain gauge thường được dùng trong nghiên cứu và phát triển kỹ thuật cơ khí để đo ứng suất do máy móc tạo ra. Thử nghiệm linh kiện máy bay là một lĩnh vực ứng dụng, các dải strain gauge (strain-gauge) nhỏ xíu được dán lên các thành phần kết cấu, khâu nối, và bất kỳ linh kiện quan trọng nào khác của khung máy bay để đo ứng suất. Phần lớn strain gauge nhỏ hơn một con tem bưu chính, và chúng trông đại loại như sau:

![](images/p331_1.png)

Conductor của strain gauge rất mảnh: nếu làm bằng dây tròn, đường kính khoảng 1/1000 inch. Hoặc, conductor của strain gauge có thể là các dải màng kim loại mỏng được phủ lên một vật liệu nền không dẫn điện gọi là *carrier* (lớp mang). Dạng strain gauge sau được biểu diễn trong hình minh hoạ trước. Tên ”bonded gauge” (gauge dán) được đặt cho các strain gauge được dán lên một kết cấu lớn hơn chịu ứng suất (gọi là *mẫu thử*, *test specimen*). Việc dán strain gauge lên mẫu thử có vẻ rất đơn giản, nhưng không phải vậy. ”Gauging” (dán gauge) là một nghề thủ công thực thụ, hoàn toàn thiết yếu để có được các phép đo biến dạng chính xác, ổn định. Cũng có thể dùng một dây gauge không gắn kết căng giữa hai điểm cơ khí để đo lực căng, nhưng kỹ thuật này có những hạn chế.

Điện trở strain gauge điển hình từ 30 Ω tới 3 kΩ (khi không chịu ứng suất). Điện trở này có thể chỉ thay đổi một phần nhỏ của một phần trăm trên toàn dải lực của gauge, do các giới hạn đàn hồi của vật liệu gauge và của mẫu thử áp đặt. Những lực đủ lớn để gây ra thay đổi điện trở lớn hơn sẽ làm biến dạng vĩnh viễn mẫu thử và/hoặc chính các conductor của gauge, do đó làm hỏng gauge như một thiết bị đo. Vì vậy, để dùng strain gauge như một thiết bị thực dụng, ta phải đo những thay đổi điện trở cực nhỏ với độ chính xác cao.

Độ chính xác khắt khe như vậy đòi hỏi một mạch đo cầu. Khác với Wheatstone bridge trình bày ở chương trước dùng null-balance detector và một người vận hành để duy trì trạng thái cân bằng, mạch cầu strain gauge chỉ thị biến dạng đo được bằng mức độ *mất cân bằng*, và dùng một voltmeter chính xác ở giữa cầu để đo chính xác mức mất cân bằng đó:

![](images/p332_1.png)

Thông thường, nhánh rheostat của cầu (R<sub>2</sub> trong sơ đồ) được đặt ở giá trị bằng điện trở strain gauge khi không có lực tác dụng. Hai nhánh tỷ số của cầu (R<sub>1</sub> và R<sub>3</sub>) được đặt bằng nhau. Như vậy, khi không có lực tác dụng lên strain gauge, cầu sẽ cân bằng đối xứng và voltmeter sẽ chỉ không volt, biểu thị lực bằng không trên strain gauge. Khi strain gauge bị nén hoặc bị kéo, điện trở của nó sẽ lần lượt giảm hoặc tăng, do đó làm mất cân bằng cầu và tạo ra chỉ thị trên voltmeter. Bố trí này, với một phần tử duy nhất của cầu thay đổi điện trở theo biến được đo (lực cơ học), được gọi là mạch *một phần tư cầu* (*quarter-bridge*).

Vì khoảng cách giữa strain gauge và ba điện trở còn lại trong mạch cầu có thể đáng kể, điện trở dây có ảnh hưởng đáng kể tới hoạt động của mạch. Để minh hoạ ảnh hưởng của điện trở dây, tôi sẽ cho thấy cùng sơ đồ mạch đó, nhưng thêm hai ký hiệu resistor nối tiếp với strain gauge để biểu diễn các dây:

![](images/p333_1.png)

Điện trở của strain gauge (R<sub>gauge</sub>) không phải là điện trở duy nhất được đo: các điện trở dây R<sub>wire1</sub> và R<sub>wire2</sub>, vì nối tiếp với R<sub>gauge</sub>, cũng góp vào điện trở của nửa dưới nhánh rheostat của cầu, và do đó góp vào chỉ thị của voltmeter. Tất nhiên, meter sẽ hiểu sai điều này là biến dạng vật lý trên gauge.

Dù không thể loại bỏ hoàn toàn ảnh hưởng này trong cấu hình này, nó có thể được giảm thiểu bằng cách thêm một dây thứ ba, nối phía phải của voltmeter trực tiếp tới dây trên của strain gauge:

![](images/p333_2.png)

Vì dây thứ ba gần như không mang dòng điện (do điện trở trong cực kỳ cao của voltmeter), điện trở của nó sẽ không làm rơi lượng điện áp đáng kể nào. Hãy để ý rằng điện trở của dây trên (R<sub>wire1</sub>) đã được ”đi vòng” vì giờ voltmeter nối trực tiếp tới cực trên của strain gauge, chỉ còn điện trở của dây dưới (R<sub>wire2</sub>) góp điện trở lạc nối tiếp với gauge. Tất nhiên không phải giải pháp hoàn hảo, nhưng tốt gấp đôi mạch trước!

Tuy nhiên, có một cách để giảm sai số do điện trở dây vượt xa phương pháp vừa mô tả, và cũng giúp giảm bớt một loại sai số đo khác do nhiệt độ. Một đặc tính không may của strain gauge là điện trở thay đổi theo thay đổi nhiệt độ. Đây là tính chất chung của mọi conductor, ở một số thì mạnh hơn số khác. Vì vậy, mạch một phần tư cầu (quarter-bridge) như trên (dù với hai hay ba dây nối gauge với cầu) hoạt động như một nhiệt kế không kém gì như một bộ chỉ thị biến dạng. Nếu tất cả những gì ta muốn là đo biến dạng, điều này không tốt. Tuy nhiên, ta có thể vượt qua vấn đề này bằng cách dùng một strain gauge ”giả” (”dummy”) thay cho R<sub>2</sub>, để *cả hai* phần tử của nhánh rheostat thay đổi điện trở theo cùng tỷ lệ khi nhiệt độ thay đổi, nhờ đó triệt tiêu ảnh hưởng của thay đổi nhiệt độ:

![](images/p334_1.png)

Resistor R<sub>1</sub> và R<sub>3</sub> có giá trị điện trở bằng nhau, và các strain gauge giống hệt nhau. Khi không có lực tác dụng, cầu sẽ ở trạng thái cân bằng hoàn hảo và voltmeter sẽ ghi nhận 0 volt. Cả hai gauge đều được dán lên cùng mẫu thử, nhưng chỉ một được đặt ở vị trí và hướng để chịu biến dạng vật lý (gauge *chủ động*, *active*). Gauge kia được cách ly khỏi mọi ứng suất cơ học, và chỉ đóng vai trò thiết bị bù nhiệt độ (gauge *”giả”*, *”dummy”*). Nếu nhiệt độ thay đổi, điện trở của cả hai gauge sẽ thay đổi cùng phần trăm, và trạng thái cân bằng của cầu sẽ không bị ảnh hưởng. Chỉ một điện trở vi sai (chênh lệch điện trở giữa hai strain gauge) do lực vật lý trên mẫu thử tạo ra mới có thể làm thay đổi sự cân bằng của cầu.

Điện trở dây không ảnh hưởng tới độ chính xác của mạch nhiều như trước, vì các dây nối cả hai strain gauge với cầu có chiều dài gần bằng nhau. Do đó, phần trên và phần dưới của nhánh rheostat của cầu chứa lượng điện trở lạc gần như nhau, và ảnh hưởng của chúng có xu hướng triệt tiêu:

![](images/p335_1.png)

Dù giờ có hai strain gauge trong mạch cầu, chỉ một cái đáp ứng với biến dạng cơ học, và do đó ta vẫn gọi bố trí này là *một phần tư cầu* (*quarter-bridge*). Tuy nhiên, nếu ta lấy strain gauge phía trên và đặt nó sao cho nó chịu lực ngược với gauge phía dưới (tức là khi gauge trên bị nén, gauge dưới sẽ bị kéo giãn, và ngược lại (vice versa)), ta sẽ có *cả hai* gauge đáp ứng với biến dạng, và cầu sẽ nhạy hơn với lực tác dụng. Cách dùng này được gọi là *nửa cầu* (*half-bridge*). Vì cả hai strain gauge sẽ cùng tăng hoặc giảm điện trở theo cùng tỷ lệ khi nhiệt độ thay đổi, ảnh hưởng của thay đổi nhiệt độ vẫn bị triệt tiêu và mạch sẽ chịu sai số đo do nhiệt độ gây ra (temperature-induced) tối thiểu:

![](images/p335_2.png)

Một ví dụ về cách một cặp strain gauge có thể được dán lên mẫu thử để có hiệu ứng này được minh hoạ ở đây:

![](images/p336_1.png)

Khi không có lực tác dụng lên mẫu thử, cả hai strain gauge có điện trở bằng nhau và mạch cầu cân bằng. Tuy nhiên, khi một lực hướng xuống tác dụng lên đầu tự do của mẫu thử, nó sẽ uốn cong xuống, đồng thời kéo giãn gauge #1 và nén gauge #2:

![](images/p336_2.png)

Trong các ứng dụng có thể dán những cặp strain gauge bổ sung nhau như vậy lên mẫu thử, có thể có lợi khi làm cả bốn phần tử của cầu đều ”chủ động” để độ nhạy còn cao hơn. Đây được gọi là mạch *toàn cầu* (*full-bridge*):

![](images/p337_1.png)

Cả cấu hình nửa cầu (half-bridge) và toàn cầu (full-bridge) đều cho độ nhạy cao hơn mạch một phần tư cầu (quarter-bridge), nhưng thường không thể dán các cặp strain gauge bổ sung nhau lên mẫu thử. Vì vậy, mạch một phần tư cầu (quarter-bridge) thường được dùng trong các hệ thống đo biến dạng.

Khi có thể, cấu hình toàn cầu (full-bridge) là tốt nhất để dùng. Điều này đúng không chỉ vì nó nhạy hơn các cấu hình khác, mà vì nó *tuyến tính* trong khi các cấu hình khác thì không. Mạch một phần tư cầu (Quarter-bridge) và nửa cầu (half-bridge) cho tín hiệu đầu ra (mất cân bằng) chỉ *gần đúng* tỷ lệ với lực tác dụng lên strain gauge. Độ tuyến tính, hay tính tỷ lệ, của các mạch cầu này tốt nhất khi lượng thay đổi điện trở do lực tác dụng rất nhỏ so với điện trở danh định của (các) gauge. Tuy nhiên, với toàn cầu (full-bridge), điện áp đầu ra tỷ lệ thuận với lực tác dụng, không có xấp xỉ nào (với điều kiện thay đổi điện trở do lực tác dụng gây ra bằng nhau cho cả bốn strain gauge!).

Khác với cầu Wheatstone và Kelvin, vốn cho phép đo ở trạng thái cân bằng hoàn hảo và do đó hoạt động không phụ thuộc vào điện áp nguồn, lượng điện áp nguồn (hay điện áp ”kích thích”, ”excitation”) là quan trọng trong một cầu không cân bằng như thế này. Do đó, cầu strain gauge được cho định mức theo millivolt mất cân bằng tạo ra *trên* mỗi volt kích thích, *trên* mỗi đơn vị đo lực. Một ví dụ điển hình cho strain gauge thuộc loại dùng để đo lực trong môi trường công nghiệp là 15 mV/V ở 1000 pound. Tức là, ở đúng 1000 pound lực tác dụng (nén hoặc kéo), cầu sẽ mất cân bằng 15 millivolt cho mỗi volt điện áp kích thích. Một lần nữa, con số như vậy là chính xác nếu mạch cầu là toàn phần chủ động (full-active) (bốn strain gauge chủ động, mỗi cái ở một nhánh cầu), nhưng chỉ gần đúng với các bố trí nửa cầu (half-bridge) và một phần tư cầu (quarter-bridge).

Có thể mua strain gauge dưới dạng thiết bị hoàn chỉnh, với cả phần tử strain gauge lẫn resistor cầu trong một vỏ, được bịt kín và đóng gói để bảo vệ khỏi tác động môi trường, và có các điểm kẹp cơ khí để gắn vào máy hay kết cấu. Một gói như vậy thường được gọi là *load cell* (cảm biến lực).

Như nhiều chủ đề khác trong chương này, các hệ thống strain gauge có thể trở nên khá phức tạp, và một luận văn đầy đủ về strain gauge sẽ nằm ngoài phạm vi cuốn sách này.

- **ÔN TẬP:**
- Strain gauge là một dải kim loại mỏng được thiết kế để đo tải cơ học bằng cách thay đổi điện trở khi chịu ứng suất (bị kéo giãn hoặc bị nén trong giới hạn đàn hồi của nó).
- Thay đổi điện trở của strain gauge thường được đo trong một mạch cầu, để cho phép đo chính xác những thay đổi điện trở nhỏ, và để bù cho các biến thiên điện trở do nhiệt độ.

## 9.8 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
