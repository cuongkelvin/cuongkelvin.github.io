# Thí nghiệm 1: Nếm thử sức mạnh!

Bạn có thể nếm được điện không? Cảm giác như là có thể. Bằng một Bài thử Lưỡi (Tongue Test) chạy bằng pin (battery-energized), dự án này sẽ minh họa điện trở.

**Bạn sẽ cần:**

- Pin alkaline 9V (1).

- Multimeter (1).

Thế thôi!

## Cẩn thận: Không quá 9 Volt

Một viên pin alkaline 9V sẽ không làm hại bạn. Nhưng *đừng* thử thí nghiệm này với pin điện áp cao hơn (higher-voltage), và *đừng* dùng pin lớn hơn có thể cấp nhiều dòng điện hơn. Tuyệt đối, chắc chắn không được thử dùng ắc quy ô tô hay pin hệ thống báo động! Ngoài ra, nếu bạn đeo niềng răng kim loại, hãy cẩn thận đừng để pin chạm vào chúng.

## Thử lưỡi của bạn

Làm ẩm lưỡi và chạm đầu lưỡi vào các cực kim loại của pin 9V, như trong Hình 1-16. (Có lẽ lưỡi của bạn không to bằng cái lưỡi trong hình. Lưỡi tôi cũng vậy. Nhưng thí nghiệm này sẽ có tác dụng bất kể lưỡi bạn to hay nhỏ.)

Bạn có cảm thấy tê tê không? Giờ hãy để pin sang một bên, thè lưỡi ra và lau khô đầu lưỡi thật kỹ bằng khăn giấy. Chạm pin vào lưỡi lần nữa, và bạn sẽ cảm thấy ít tê hơn.

- Nếu bạn không cảm thấy gì thì sao? Một số rất ít người dường như có da dày bất thường, hoặc lưỡi khô, hoặc có lẽ cả hai. Qua nhiều năm, vài người đã email cho tôi kể rằng họ không hề cảm thấy tê chút nào. Nếu bạn gặp trường hợp này, hãy hoà một nhúm muối vào vài ounce nước và làm ẩm lưỡi bằng nước đó. Thế là được!

Chuyện gì đang xảy ra ở đây? Bạn có thể dùng meter để tìm hiểu.

![](images/fig016.png)

*Hình 1-16. Một Maker gan dạ kiểm tra đặc tính của một viên pin alkaline 9V.*

## Chuẩn bị meter

Nếu bạn có một multimeter mới, nó đã được lắp pin sẵn chưa? Chọn một chức năng bất kỳ bằng núm xoay, và chờ xem màn hình có hiện số không. Nếu màn hình trống, có thể bạn phải mở meter và lắp pin trước khi dùng được. Tôi không thể chỉ bạn cách làm việc này, hay bạn cần loại pin nào, vì yêu cầu của các meter rất khác nhau. Bạn sẽ phải xem hướng dẫn lẽ ra đã được cung cấp kèm theo.

Meter được cung cấp kèm hai lead, một đỏ và một đen. Tôi sẽ gọi chúng là *meter lead* để phân biệt với các test lead mà bạn cũng sẽ dùng. Thật ra, từ “lead” có thể chỉ hầu như bất kỳ đoạn dây nào nối với một thiết bị hay một linh kiện.

Mỗi meter lead có một phích cắm ở một đầu và một probe bằng thép ở đầu kia, như trong Hình 1-17. Bạn cắm phích vào meter, rồi chạm probe vào những vị trí mà bạn muốn biết chuyện gì đang diễn ra. Probe có thể đo dòng điện, hoặc có thể phát hiện điện áp. Các dự án trong cuốn sách này dùng điện áp và dòng điện thấp đến mức probe không thể làm hại bạn (trừ khi bạn tự chọc vào mình bằng đầu nhọn của chúng).

Bạn có thể mua các loại meter lead khác làm phụ kiện. Một số rất ngắn, một số kết thúc bằng kẹp cá sấu hoặc những móc có lò xo (spring-loaded) nhỏ gọi là *mini-grab-bers*. Bản thân tôi thích lead ngắn và mini-grabbers, nhưng mặc định meter được cung cấp kèm probe.

Giờ thì bạn nên cắm lead vào chỗ nào trên meter? Việc này không đơn giản như nghe có vẻ.

![](images/fig017.png)

*Hình 1-17. Meter lead điển hình. Các ô vuông lớn ở nền cách nhau 1 inch, chia thành các phần mười.*

Trước tiên tôi sẽ nói về lead đen, vì nó dễ. Phích của nó nên cắm vào ổ trên meter có nhãn **COM**, là ổ *chung* (common) cho mọi phép đo của bạn. Sau khi cắm lead đen, bạn sẽ không bao giờ phải rút nó ra nữa.

Một ổ khác sẽ có chữ **V** bên cạnh, và cả một ký hiệu Hy Lạp tên là *omega*, trông như mẫu trong Hình 1-18 và biểu thị điện trở. Ổ này có thể còn có vài ký hiệu khác bên cạnh, nhưng V và ký hiệu omega sẽ luôn có mặt, cho biết ổ này có thể đo điện trở hoặc điện áp. Cắm lead đỏ vào đó. Xem Hình 1-19 và 1-20.

![](images/fig018.png)

*Hình 1-18. Chữ cái Hy Lạp omega biểu thị đơn vị điện trở.*

Bạn có thể thấy một ổ thứ ba có nhãn **mA**, nghĩa là *milliamp*. Tôi sẽ nói đến nó sau. Bạn sẽ thấy một ổ thứ tư có nhãn 10A hoặc 20A, nghĩa là 10 amp hoặc 20 amp. Ổ này tôi cũng sẽ nói sau. Bây giờ đừng dùng các ổ này.

![](images/fig019.png)

*Hình 1-19. Chỗ cắm meter lead.*

![](images/fig020.png)

*Hình 1-20. Meter khác, vẫn những chỗ cắm lead đó.*

![](images/fig021.png)

*Hình 1-21. Bảng quy đổi các đơn vị điện trở.*

## Điện trở là gì?

Điện trở (electrical resistance) làm giảm dòng điện. Hầu như mọi chất trên thế giới đều có ít nhất một chút điện trở, kể cả lưỡi của bạn.

Chúng ta đo khoảng cách bằng dặm hoặc kilômét, đo nhiệt độ bằng độ Fahrenheit hoặc Celsius. Chúng ta đo điện trở bằng *ohm*, một đơn vị quốc tế được đặt theo tên Georg Ohm, một nhà tiên phong về điện.

Ký hiệu omega Hy Lạp mà tôi đã cho xem trong Hình 1-18 biểu thị ohm.

Với điện trở trên 999 ohm, người ta dùng chữ hoa `K`, nghĩa là *kilohm*, tương đương 1,000 ohm. Đôi khi sau K có in thêm ký hiệu omega, chỉ để cho thật rõ ràng; nhưng thường thì không. Ví dụ, điện trở 1,500 ohm thường được viết là 1.5K. Trên 999,999 ohm, người ta dùng chữ hoa M, nghĩa là *megohm*, tức một triệu ohm. Trong lời nói hằng ngày, megohm thường được gọi là “meg.” Nếu ai đó đang dùng một “two-point-two meg resistor,” giá trị của nó sẽ là 2.2M.

```
1K = 1,000 ohms
1M = 1,000K = 1,000,000 ohms
```

Một bảng cho thấy các giá trị trung gian có trong Hình 1-21.

Ở châu Âu, bạn có thể thấy một giá trị điện trở có chữ R, K hoặc M ở chỗ mà bạn nghĩ là dấu thập phân. Cách này giảm nguy cơ sai sót, vì đôi khi dấu chấm có thể biến mất khi in kém. Do đó, 5K6 trong sơ đồ mạch châu Âu nghĩa là 5.6K, 6M8 nghĩa là 6.8M, và 3R3 nghĩa là 3.3 ohm. Tôi sẽ không dùng kiểu châu Âu ở đây, nhưng bạn có thể gặp nó trong một số sơ đồ mạch ở nơi khác.

Vật liệu có điện trở rất cao được gọi là *chất cách điện* (insulator). Hầu hết (nhưng không phải tất cả) các loại nhựa, kể cả lớp vỏ màu quanh dây điện, là chất cách điện.

Vật liệu có điện trở rất thấp là *chất dẫn điện* (conductor). Các kim loại như đồng, nhôm, bạc và vàng là chất dẫn điện tuyệt vời.

Lưỡi của bạn là chất cách điện hay chất dẫn điện?

Hãy cùng tìm hiểu.

## Đánh giá cái lưỡi

Xem núm xoay ở mặt trước meter, bạn sẽ thấy một vị trí, hoặc một nhóm giá trị, được đánh dấu bằng ký hiệu omega. Trên meter auto-ranging, chỉ cần xoay núm chỉ vào ký hiệu đó như trong Hình 1-22. Rồi chạm hai probe vào lưỡi cách nhau khoảng một inch, và chờ meter tự chọn dải. Hãy để ý chữ **K** trên màn hình số.

Trên meter thủ công, bạn phải chọn dải. Cách làm là chọn giá trị *lớn nhất* mà bạn dự kiến. Meter sẽ đo điện trở tới giá trị đó, nhưng không đo được trên giá trị đó. Để đo lưỡi, đặt meter ở 200K hoặc 400K (200,000 ohm hoặc 400,000 ohm) là khá phù hợp. Xem ảnh cận cảnh các meter thủ công trong hình 1-23 và hình 1-24.

Nếu lưỡi bạn có điện trở cao hơn 200K thì sao? Meter thủ công sẽ hiện một thông báo lỗi, thường trông giống **OL**. Nó nghĩa là “open leads,” như thể các meter lead không nối với thứ gì cả. Bạn làm gì? Đơn giản là xoay núm meter sang giá trị cao kế tiếp, như 2M. Lưỡi bạn khó có điện trở cao hơn mức đó.

- Khi bạn thấy **OL**, hãy chọn một dải khác.

Dù bạn tìm được giá trị điện trở nào cho lưỡi của mình, hãy ghi nó vào sổ tay thí nghiệm. Tôi sẽ nhắc lại nó về sau.

Giờ hãy để probe sang một bên, thè lưỡi ra và dùng khăn giấy lau khô nó cẩn thận và kỹ lưỡng, như bạn đã làm trước đó. Không để lưỡi ẩm trở lại, hãy lặp lại phép thử, và số đo sẽ cao hơn.

Đây là hai kết luận từ các phép thử lưỡi của bạn.

- Khi bạn chạm lưỡi vào pin, độ ẩm nhiều hơn dường như cho phép nhiều điện chạy qua hơn, tạo ra cảm giác tê mạnh hơn.

- Khi bạn dùng meter, độ ẩm nhiều hơn dường như tạo ra điện trở thấp hơn.

Tôi dùng cụm từ “dường như”, vì chúng ta chưa chứng minh được gì. Tất cả những gì ta có đến giờ là một giả thuyết. Ngay cả khi điện trở thấp hơn đúng là cho phép nhiều dòng điện chạy qua hơn, tôi muốn biết là nhiều bao nhiêu. Và rốt cuộc “dòng điện” chính xác là gì? Trong vài thí nghiệm tới, bạn sẽ khám phá câu trả lời cho những câu hỏi này. Đến cuối Thí nghiệm 4, mọi bí ẩn sẽ được giải đáp.

Nếu bạn không đo được giá trị điện trở nào cho lưỡi mình, và chỉ thấy thông báo lỗi **OL** thì sao? Hãy thử làm sạch probe, trước tiên bằng chất tẩy rửa như nước rửa chén, rồi bằng thứ gì đó hơi mài mòn rất nhẹ, như kem đánh răng. Đừng dùng chất tẩy mài mòn mạnh, như chất tẩy rửa nhà tắm; nó sẽ làm hỏng lớp mạ trên probe. Rửa và lau khô probe sau khi làm sạch.

Nếu mọi cách đều thất bại, hãy thêm nước muối lên lưỡi, như tôi đã gợi ý khi bạn dùng pin.

![](images/fig022.png)

*Hình 1-22. Chọn đo điện trở trên meter auto-ranging.*

![](images/fig023.png)

*Hình 1-23. Meter thủ công đòi hỏi bạn chọn dải đo*

![](images/fig024.png)

*Hình 1-24. Meter khác, cùng tính năng.*

## Các điện trở khác

Một thí nghiệm thành công sẽ cho bạn cùng một kết quả mỗi lần, không có yếu tố ngẫu nhiên nào can thiệp.

Phép thử lưỡi đầy những yếu tố ngẫu nhiên, gọi đúng tên là *biến không kiểm soát* (uncontrolled variables). Độ ẩm trên lưỡi là một biến. Tôi ngờ rằng một biến khác là khoảng cách giữa hai probe, và chúng ta có thể khảo sát điều đó.

Cầm hai meter probe sao cho đầu của chúng chỉ cách nhau 1/4”. Chạm chúng vào lưỡi đang ẩm. Giờ tách hai probe cách nhau 1” và thử lại. Bạn đọc được những số nào?

- Khi điện đi qua một quãng ngắn hơn, nó gặp điện trở nhỏ hơn, nếu mọi yếu tố khác giữ nguyên.

Hãy thử một thí nghiệm tương tự trên cánh tay, như trong Hình 1-25. Nếu không đọc được số, hãy làm ẩm da. Bạn có thể thay đổi khoảng cách giữa hai probe theo từng bước cố định, như 1/4”, và ghi lại điện trở mà meter hiển thị. Bạn có nghĩ rằng tăng gấp đôi khoảng cách giữa hai probe sẽ làm điện trở tăng gấp đôi không?

![](images/fig025.png)

*Hình 1-25. Thay đổi khoảng cách giữa hai probe, và xem số đọc trên meter.*

Còn một biến nữa mà tôi chưa bàn, đó là lực ép giữa mỗi probe và da. Nếu bạn ấn mạnh hơn, tôi ngờ rằng điện trở sẽ giảm. Bạn có chứng minh được điều này không? Bạn nghĩ tại sao nó xảy ra? Bạn có thể thiết kế một thí nghiệm thế nào để loại bỏ biến này?

Nếu bạn chán đo điện trở da, bạn có thể thử nhúng probe vào một cốc nước. Rồi hoà ít muối vào nước, và thử lại. Hẳn bạn đã nghe nói nước dẫn điện, nhưng toàn bộ câu chuyện không đơn giản như vậy. Nước tinh khiết có điện trở tương đối cao, như bạn có thể tự tìm ra nếu kiếm được ít nước cất, thứ thường được bán rẻ ở siêu thị. Muối, hoặc một số tạp chất khác, sẽ làm giảm điện trở.

Để hiểu rõ hơn điều gì đang xảy ra trong các thí nghiệm này, bạn cần biết thêm về dòng chảy của điện, được gọi là *dòng điện* (current). (Đôi khi nó được gọi là *amperage*.) Tôi sẽ chỉ bạn cách đo nó trong Thí nghiệm 2.

## Người đã khám phá ra điện trở

Georg Simon Ohm, trong ảnh ở Hình 1-26, sinh ra ở Bavaria năm 1787 và làm việc trong âm thầm suốt phần lớn cuộc đời, nghiên cứu bản chất của điện bằng dây kim loại mà ông phải tự làm lấy (hồi đầu những năm 1800, bạn không thể lái xe xuống Home Depot mua 100 feet dây chuông cửa).

Dù nguồn lực hạn chế và khả năng toán học còn yếu, năm 1827 Ohm đã chứng minh được rằng điện trở của một chất dẫn như đồng thay đổi tỉ lệ nghịch với diện tích tiết diện (cross-section) của nó, và dòng điện chạy qua nó tỉ lệ với điện áp đặt vào nó, miễn là nhiệt độ được giữ không đổi. Mười bốn năm sau, Royal Society ở London cuối cùng cũng công nhận tầm quan trọng của đóng góp của ông và trao cho ông Huy chương Copley. Ngày nay, khám phá của ông được gọi là *Định luật Ohm* (Ohm’s Law). Khi đến Thí nghiệm 4, bạn sẽ có thể tự khám phá Định luật Ohm (mặc dù thực ra là bạn sẽ khám phá lại nó).

![](images/fig026.png)

*Hình 1-26. Georg Simon Ohm, sau khi được vinh danh vì công trình tiên phong, phần lớn công trình đó ông theo đuổi trong cảnh tương đối âm thầm.*

## Dọn dẹp và tái sử dụng

Viên pin của bạn sẽ gần như còn tốt như mới. Bạn có thể dùng lại nó.

Nhớ tắt meter trước khi cất đi. Hầu hết meter sẽ tự tắt sau một lúc, hoặc sẽ kêu bíp để nhắc bạn, nhưng bạn có thể kéo dài tuổi thọ pin nếu tắt meter sớm hơn.
