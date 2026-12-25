# Thí nghiệm 2: Theo dòng chảy

Trong thí nghiệm này bạn sẽ lắp mạch đầu tiên của mình, qua đó bạn sẽ học về dòng điện bằng cách đẩy một LED tới giới hạn của nó—và vượt quá giới hạn.

**Bạn sẽ cần:**

- Pin 9V (1).

- Resistor, 15 ohm, brown-green-black (1).

- Resistor, 150 ohm, brown-green-brown (1).

- Resistor, 470 ohm, yellow-purple-brown (1).

- Resistor, 1.5K (1,500 ohm), brown-green-red (1).

- LED đỏ thông dụng (2).

- Test lead (1 đỏ, 1 đen, 1 màu khác).

- Multimeter (1).

## Xác định giá trị resistor

Chúng ta thường cần thêm điện trở vào một mạch, vì những lý do bạn sẽ sớm thấy. Việc này có thể làm rất dễ bằng các linh kiện gọi là (đoán xem) *resistor*, có giá trị đo bằng ohm.

Các resistor bạn mua cho các dự án trong sách này có thể có hoặc không có nhãn—nhưng không sao, vì bạn có thể tìm ra giá trị của chúng. Trước tiên tôi sẽ chỉ bạn cách đo giá trị, rồi tôi sẽ giải thích cách giải mã chúng.

Một số resistor có ghi rõ một con số bằng chữ in rất nhỏ mà bạn có thể đọc bằng kính lúp, như trong Hình 2-1, ở trang sau. Tiếc là hầu hết các nhà sản xuất không in số lên resistor. Họ dùng mã màu.

![](images/fig027.png)

*Hình 2-1. Một resistor hiếm gặp có in giá trị trên thân.*

Danh sách linh kiện tôi đưa cho thí nghiệm này có nêu màu các vạch in trên mỗi resistor. Bạn có thể thấy chúng trong Hình 2-2. Các sợi dây chìa ra từ chúng là *lead*, dù trông chúng không giống lead của meter hay test lead có kẹp cá sấu ở mỗi đầu. Các sợi dây chìa ra từ LED của bạn cũng là lead.

Resistor của bạn có thể có vạch màu bạc (silver) thay vì vạch nhũ vàng (gold) như tôi vẽ, nhưng không sao. Tôi sẽ giải thích sự khác biệt ngay sau đây.

Trước tiên, tôi muốn bạn kiểm tra giá trị các resistor. Hãy chắc rằng meter lead đỏ vẫn cắm ở ổ volts-ohms của meter, như trong Thí nghiệm 1. Resistor 15-ohm có giá trị thấp hơn nhiều so với lưỡi của bạn, nên bạn cần chọn một dải điện trở khác. Giá trị 200 ohm thường là mức thấp nhất có sẵn, nên hãy thử nó.

![](images/fig028.png)

*Hình 2-2. Các resistor bạn cần trong thí nghiệm này.*

Resistor lắp chiều nào cũng được; không có gì khác biệt. Đặt nó trên một bề mặt như gỗ hoặc nhựa, vốn không dẫn điện, và cầm probe ở tay cầm bằng nhựa. Nếu bạn chạm vào đầu kim loại của probe trong lúc đo resistor, bạn cũng sẽ đo cả điện trở của chính mình, mà đó không phải là điều bạn muốn. Xem Hình 2-3.

![](images/fig029.png)

*Hình 2-3. Kiểm tra giá trị của một resistor 15-ohm.*

Ấn mạnh để có tiếp xúc tốt. Nếu thấy khó thao tác, bạn có thể thử thêm vài test lead, như trong Hình 2-4. Giờ bạn có thể kiểm tra resistor rảnh tay (hands-free), và kết quả sẽ gần như y hệt.

Ghi giá trị điện trở đo được vào sổ tay. Tháo resistor 15-ohm ra, và thay bằng resistor 150-ohm. Sau khi đo xong, hãy thử resistor 470-ohm—tuy nhiên, bạn sẽ nhận thông báo lỗi OL cho đến khi đổi dải trên núm xoay meter từ 200 ohm sang 2K. Kết thúc bằng việc kiểm tra resistor 1.5K.

![](images/fig030.png)

*Hình 2-4. Dùng test lead để kẹp resistor.*

Tôi dám cá là các giá trị bạn đo sẽ không đúng chính xác như bạn mong đợi. Các giá trị tôi tìm được khi thử là 15.1 ohm, 148 ohm, 467 ohm và 1,520 ohm.

Bạn vừa gặp một sự thật cơ bản trong điện tử:

- Phép đo không bao giờ chính xác tuyệt đối.

Meter của bạn không chính xác tuyệt đối, và giá trị của các resistor cũng vậy. Các yếu tố khác có thể can thiệp, như nhiệt độ phòng, vốn ảnh hưởng đến điện trở. Cũng có một lượng điện trở rất nhỏ giữa probe của meter và lead của resistor. Mục tiêu của bạn là đo càng sát chính xác càng tốt, nhưng chính xác hoàn toàn là không thể. Mọi thứ là như vậy khi bạn làm việc với phần cứng điện tử.

## Giải mã resistor

Giờ bạn đã xác minh giá trị resistor của mình—ít nhiều—tôi sẽ giải thích cách mã hoá của chúng. Hệ thống được cho trong Hình 2-5, và quy trình như sau.

- Bỏ qua màu thân resistor.

- Nếu có vạch màu bạc (silver) hoặc nhũ vàng (gold), xoay resistor sao cho vạch đó nằm ở phía right-hand. Bạc nghĩa là giá trị resistor chính xác trong khoảng cộng trừ (plus-or-minus) 10%, còn nhũ vàng nghĩa là giá trị chính xác trong khoảng cộng trừ (plus-or-minus) 5%. Các tỉ lệ phần trăm này được gọi là *dung sai* (tolerance) của resistor. Một số resistor có dung sai 1%, hoặc còn tốt hơn—khi đó chúng sẽ không có vạch bạc hay nhũ vàng, mà dùng một màu khác. Dù là màu gì, bạn sẽ thấy một khoảng hở giữa nó và các vạch còn lại, khoảng hở này rộng hơn các khoảng hở giữa những vạch khác.

![](images/fig031.png)

*Hình 2-5. Hệ thống mã màu (color-coding) cho resistor.*

- Ở đầu bên trái của resistor sẽ có ba hoặc bốn vạch màu. Nếu nhóm gồm ba vạch, màu của hai vạch đầu cho bạn biết hai chữ số đầu trong giá trị resistor. Nếu nhóm gồm bốn vạch, màu của ba vạch đầu cho bạn biết ba chữ số đầu trong giá trị resistor.

- Vạch cuối cùng trong nhóm cho bạn biết có bao nhiêu số không theo sau các chữ số trong giá trị resistor.

Ví dụ, hãy nhìn resistor 1.5K của bạn. Các màu của nó là nâu (1), xanh lá (5) và đỏ (hai số không). Nói cách khác, 1500, tức 1.5K.

Resistor có nhóm bốn vạch màu có khả năng có dung sai tốt hơn 5%. Dung sai chính xác không quan trọng với các dự án trong cuốn sách này.

## Những con số bí ẩn

Nếu bạn kiểm tra vài resistor (hoặc tìm mua chúng trên mạng), bạn sẽ để ý thấy cùng những cặp chữ số cứ lặp đi lặp lại. Ở hàng trăm ohm, ta thường gặp 100, 150, 220, 330, 470 và 680. Ở hàng nghìn ohm, dãy điển hình là 1.0K, 1.5K, 2.2K, 3.3K, 4.7K và 6.8K. Ở hàng chục ohm, ta gặp 10, 15, 22, 33, 47 và 68. Tại sao vậy?

Từ lâu, sản xuất resistor chính xác là một thách thức, nên dung sai là 20%. Nói cách khác, giá trị thực có thể cao hơn hoặc thấp hơn giá trị lẽ ra phải có tới 20%. Với một resistor 15K, điện trở thực của nó có thể thấp tới 12K, vì:

```
15K - 20%  = 12K
```

Mặt khác, một resistor 10K có thể có giá trị cao hơn 20%, như thế này:

```
10K + 20% = 12K
```

Vậy là một resistor 15K và một resistor 10K có thể có cùng giá trị, và chẳng có lý do gì để sản xuất resistor có các giá trị trung gian.

Hình 2-6 minh họa điều này. Các chữ số màu trắng là *giá trị danh định* (nominal value) để tạo resistor, nghĩa là các giá trị mà nhà sản xuất cố gắng đạt được. Bạn có thể thấy chúng được chọn khéo léo thế nào để dải giá trị có thể có, trên và dưới 20%, hầu như không chồng lấn nhau.

Ngày nay resistor được sản xuất chính xác hơn nhiều, nhưng mọi người đã quen dùng dãy giá trị cũ, và đây vẫn là những giá trị bạn dễ gặp nhất. Ghi nhớ điều này, tôi đã dùng chúng trong suốt cuốn sách.

![](images/fig032.png)

*Hình 2-6. Dãy hệ số gốc cho giá trị resistor, và dải giá trị cộng trừ (plus-or-minus) 20%.*

## Mạch đầu tiên

Hãy nhìn một trong các LED đỏ của bạn. Bóng đèn kiểu cũ (Old-fashioned) lãng phí nhiều năng lượng do biến điện thành nhiệt, nhưng LED thông minh hơn: Chúng biến gần như toàn bộ năng lượng thành ánh sáng, và chúng bền gần như vô hạn—nếu bạn không ngược đãi chúng.

Nếu bạn ngược đãi chúng thì sao? Có lẽ đây là lúc để tìm hiểu.

Bắt đầu với resistor 1.5K. Đó là chiếc có các vạch màu browngreen-red. Kẹp nó bằng một test lead nối với cực âm của pin 9V. Resistor lắp chiều nào cũng được; nó không quan tâm.

Giờ dùng một test lead khác để kẹp LED, như trong Hình 2-7. Bạn *thực sự* cần cẩn thận nối LED đúng chiều, như trong hình.

- Khi cho dòng điện qua LED, lead dài hơn của nó phải luôn dương hơn lead ngắn hơn, như thể lead dài được cộng (+) thêm một đoạn.

Chạm hai đầu lead còn tự do của LED và resistor vào nhau. LED sáng lên! Thật tuyệt. Bạn đã có mạch đầu tiên.

![](images/fig033.png)

*Hình 2-7. Thử một LED.*

![](images/fig034.png)

*Hình 2-8. Phiên bản schematic của mạch LED.*

## Cực tính

Khi làm việc với một nguồn điện như pin, hãy nhớ:

- Ký hiệu “cộng” luôn có nghĩa là “dương”.

- Ký hiệu “trừ” luôn có nghĩa là “âm”.

- Sự phân biệt giữa dương và âm được gọi là *cực tính* (polarity).

Khi thông tin từ nhà sản xuất hoặc từ sách cho bạn biết một linh kiện như LED có cực tính, hãy chắc chắn nối nó đúng chiều.

Nếu bạn nối điện áp dương vào lead ngắn của LED thay vì lead dài, bạn đang đặt *cực tính ngược* (reverse polarity), và LED sẽ không hoạt động. Bạn cũng có thể làm giảm tuổi thọ của nó.

Nếu bạn cắt ngắn lead của LED để lắp vừa vào mạch đang làm, rồi không còn nhớ lead nào là lead dài thì sao? Không vấn đề gì! LED loại bạn đang dùng có một chỗ phẳng trên đế tròn, đánh dấu lead *ngắn hơn* (lead more-negative).

## Schematic

Hãy nhìn Hình 2-8 và để ý sự tương đồng với Hình 2-7. Mạch là một, nhưng tôi đã vẽ lại nó bằng ký hiệu. Cách vẽ này được gọi là *schematic*. Tôi sẽ dùng schematic trong suốt cuốn sách, vì chúng dễ hiểu và không chiếm quá nhiều chỗ. Bạn sẽ gặp thêm ví dụ về ký hiệu schematic khi đến Thí nghiệm 6.

Hãy để ý hai chỗ thể hiện cực tính trong Hình 2-8:

- Vạch dài trong ký hiệu pin chỉ cực dương của pin.

- Tam giác lớn bên trong ký hiệu LED luôn chỉ từ dương sang âm.

- Các mũi tên nhỏ chỉ để nhắc bạn rằng đây là một diode light-emitting. (Có các loại diode khác, không phát sáng.)

Ở châu Âu, ký hiệu resistor chỉ là một hình chữ nhật có ghi giá trị bên trong. Tôi dùng ký hiệu zigzag kiểu Mỹ ở đây, và một số người ở châu Âu cũng vẫn dùng nó.

## Làm quá tải LED

Giờ hãy tháo resistor 1.5K ra và thay bằng chiếc định mức 150 ohm: brown-green-brown. Chuyện gì xảy ra? LED sáng hơn nhiều.

Làm ẩm lưỡi làm giảm điện trở giữa hai probe của meter, nên khi bạn đặt pin 9V vào, bạn thấy tê hơn. Giảm điện trở trong mạch làm LED của bạn “tê” hơn.

Bạn có nghĩ mình có thể làm nó sáng hơn nữa không? Có thể bạn đoán được chuyện gì sẽ xảy ra—nhưng đoán thì chưa đủ. Tháo resistor 150-ohm ra, thay bằng resistor 15-ohm, nhưng chưa chạm các dây vào nhau.

Đến lúc này, bất kỳ ai biết chút ít về điện tử cũng sẽ nói: “Không, không, đừng làm thế!” Nhưng khi ai đó bảo tôi đừng làm gì, tôi luôn muốn xem chuyện gì sẽ xảy ra khi tôi làm điều đó.

Có điều này. Các sợi dây có thể hơi nóng nếu bạn giữ chúng chạm nhau lâu. Nếu muốn cực kỳ thận trọng (super-cautious), hãy đeo găng tay.

Khi lead của LED chạm vào lead của resistor 15ohm, trong một khoảnh khắc ngắn LED sáng rực. Nhưng—không, điều tốt đẹp ấy không kéo dài được. LED mờ dần cho đến khi chỉ còn ánh sáng le lói.

Một số LED hỏng một cách ngoạn mục hơn những chiếc khác. Tôi không chắc tại sao. Vài người đọc đã kể với tôi rằng LED của họ bị nứt làm đôi khi bị quá tải. Bản thân tôi chưa làm được như vậy, dù đã thử. Tôi biết chắc là LED 3mm tự huỷ (self-destruct) nhanh hơn LED 5mm.

Dù sao—giờ bạn thấy việc phá huỷ linh kiện điện tử dễ dàng thế nào. Hãy vứt LED đã bị quá tải đi, vì nó sẽ không bao giờ hoạt động đúng nữa. Nó đã hy sinh để mang lại cho bạn một trải nghiệm học tập. May mắn là dù LED là một thành tựu đáng kinh ngạc của điện tử, chúng không đắt.

Câu hỏi là, chính xác thì tại sao LED bị cháy? Bạn có thể đoán là có quá nhiều dòng điện chạy qua nó—nhưng một lần nữa, tôi không thích đoán. Tôi nghĩ bạn cần một cách đo dòng điện, và meter của bạn sẽ làm được. Nhưng trước hết, tôi sẽ cho bạn một định nghĩa.

## Định nghĩa dòng điện

Dòng điện (electric current) là lượng điện chạy qua mỗi giây, thường được đo bằng *ampere*, viết tắt là *amp*. Dòng chảy này gồm các *electron*, mỗi electron là một hạt rất nhỏ mang điện tích. Nếu giác quan con người của bạn đủ nhanh để đếm các electron khi chúng lao vút qua dây dẫn, bạn có thể đo được 1 amp là 6.25 quintillion electron mỗi giây, theo cách tính quintillion của Mỹ.

## Cơ bản về ampere

Ampere là một đơn vị quốc tế, viết tắt bằng chữ A. Một milliamp (thường viết mA) bằng 1/1,000 ampere. Một microamp (thường viết µA) bằng 1/1,000 milliamp.

```
1mA = 1,000µA
1A = 1,000 mA = 1,000,000µA
```

Trong Hình 2-9, bạn sẽ thấy một bảng cho các giá trị trung gian.

![](images/fig035.png)

*Hình 2-9. Bảng quy đổi các đơn vị dòng điện.*

## Đo dòng điện

Mọi meter tôi từng thấy đều có một ổ để đo dòng điện có nhãn **10A** hoặc **20A**, cho bạn biết số amp lớn nhất mà nó chịu được. Lúc này bạn sẽ không đo dòng điện lớn như vậy.

Meter của bạn cũng sẽ có một ổ nhãn **mA**, nghĩa là milliamp, để đo dòng điện nhỏ hơn. Mức tối đa cho ổ này thường được in bên cạnh nó. Thường là 200mA, nhưng đôi khi 400mA. Hãy nhìn kỹ meter của bạn và ghi nhớ nó chịu được bao nhiêu mA.

Ổ **mA** thường tách riêng khỏi tất cả các ổ khác—nhưng không phải luôn luôn! Một số meter gộp việc đo volt, ohm và mA vào cùng một ổ. Một ví dụ được cho trong Hình 2-10. Meter này khác thường ở chỗ đặt ổ **COM** ở giữa, nhưng nó vẫn hoạt động theo cùng cách, và ổ right-hand được ghi nhãn rõ ràng cho volt, ohm, microamp và milliamp.

![](images/fig036.png)

*Hình 2-10. Meter này cho phép bạn đo volt, ohm, µA và mA từ cùng một ổ.*

Đây là một tính năng hay, vì bạn có thể để lead đỏ cắm ở cùng một ổ gần như mọi lúc. Nhưng meter của bạn có thể có một ổ riêng cho mA, như nhiều meter khác. Các meter tôi cho xem trong Hình 1-19 và 1-20, ở thí nghiệm trước, có cách bố trí này.

Để đo dòng điện, nó phải chạy qua meter của bạn. Việc này cần chút thận trọng, vì dòng điện quá lớn có thể làm đứt fuse bên trong meter, khi đó bạn phải mở meter để tháo fuse, rồi bạn phải tìm mua trên mạng một fuse thay thế đúng chính xác loại, và trong lúc chờ nó gửi qua bưu điện, bạn không thể đo dòng điện bằng meter. Ở meter rẻ tiền, fuse có thể không lắp trên đế, khiến nó khó tháo, và—vâng, bạn hiểu rồi đấy, thật phiền phức! Vì vậy, đừng đẩy quá nhiều dòng điện qua meter. Nếu bạn chỉ cần thực hiện vài biện pháp phòng ngừa đơn giản, điều đó sẽ không xảy ra. Bản thân tôi đã khoảng năm năm rồi chưa làm đứt fuse trong meter, và hồi đó tôi đã mua vài fuse dự phòng, phòng khi tôi lại bất cẩn.

Với mạch bạn dùng trong thí nghiệm này, bạn có thể dùng ổ **mA** trên bất kỳ meter nào một cách an toàn, vì tôi tình cờ biết rằng bạn sẽ không đo quá 25mA. Xoay núm sang giá trị cao kế tiếp (next-highest) trong dải, thường là 200mA.

Nếu không có tôi cho biết bạn sẽ đo bao nhiêu dòng điện thì sao? Bạn có thể tính toán, cách mà tôi sẽ giải thích trong Chương 4, hoặc bạn có thể bắt đầu bằng ổ có nhãn **10A** (hoặc **20A**) rồi hạ dần xuống.

![](images/fig037.png)

*Hình 2-11. Đo dòng điện bằng meter.*

## Dòng điện trong mạch LED

Tôi muốn bạn lắp lại mạch với một LED mới. Lần này nhớ dùng resistor 1.5K—không phải resistor 150ohm, và chắc chắn không phải resistor 15-ohm. Bạn không muốn ngược đãi nhiều LED hơn mức cần thiết.

Đưa meter vào mạch, như trong Hình 2-11, và chắc chắn rằng lead đỏ cắm ở ổ **mA**, không phải ổ volts-ohms (giả sử meter của bạn có ổ riêng cho mA).

- Hãy nhớ, khi bạn đo dòng điện, meter được đưa vào trong mạch, và dòng điện chạy qua nó.

Từ cực dương của pin, dòng điện đi qua meter, qua LED, qua resistor, và trở về cực âm của pin.

Có thể bạn lo rằng lead đen của meter nối với lead dài của LED. Nhưng điều này hoàn toàn ổn. Lập luận như sau:

- Lead đỏ của meter phải dương hơn lead đen, nên nó nối với cực dương của pin.

- Lead đen của meter nối qua LED và resistor tới cực âm của pin.

Bạn thấy giá trị nào trên meter? Dù là gì, hãy ghi lại. Tôi đo được 5.1mA trong mạch của mình. Thực ra là 5.08, nhưng tôi làm tròn thành 5.1, vì loại phép đo này không chính xác lắm, vì những lý do tôi sẽ giải thích ngay sau đây. Ghi thêm chữ số thập phân khi phép đo không đủ cơ sở cho chúng không phải là cách làm tốt.

- Khi bỏ một chữ số thập phân, nếu chữ số bạn bỏ là 5, 6, 7, 8 hoặc 9, hãy cộng 1 vào giá trị đứng trước. Vậy 5.08 thành 5.1. Việc này được gọi là *làm tròn lên* (rounding up).

- Khi bạn bỏ 1, 2, 3 hoặc 4, bạn không phải thay đổi giá trị của chữ số đứng trước. Việc này được gọi là *làm tròn xuống* (rounding down).

Giờ hãy tháo meter khỏi phía trái của mạch, và đưa nó vào phía phải. Hai vị trí đặt meter được gợi ý trong Hình 2-12. Hãy chắc rằng lead đen của meter nối với cực âm của pin. Khi tôi làm vậy, số đọc trên meter y hệt như trước. Bạn có thấy như vậy trong mạch của mình không? Tôi hy vọng là có, vì trong một mạch đơn giản như thế này, dòng điện không còn chỗ nào khác để chạy. Do đó, nó phải như nhau trên suốt đường đi.

- Dòng điện như nhau tại mọi điểm trong một mạch đơn giản.

5.1mA có phải là dòng điện chấp nhận được cho LED không? Ừm—có vẻ ổn. LED không bị cháy. Nhưng liệu vẫn ổn không nếu bạn cho 5.1mA chạy qua nó một hai ngày? Ờ—tôi đoán là có.

![](images/fig038.png)

*Hình 2-12. Hai cách đo dòng điện qua một mạch.*

Hoặc, bạn có nghĩ có lẽ mình có thể lấy thêm chút ánh sáng từ LED mà không làm hỏng nó, nếu giảm điện trở đi một tí xíu? Có một cách dễ để khỏi phải phỏng đoán. Bạn hỏi nhà sản xuất.

## Lấy dữ liệu

Hầu như linh kiện nào cũng có datasheet được nhà sản xuất đăng trên mạng. Tìm nó thực sự rất dễ, miễn là bạn biết part number của linh kiện. Khi tự mua linh kiện, bạn sẽ thấy part number. Khi dùng linh kiện từ một bộ kit, nhà cung cấp thường sẽ ghi part number.

Giả sử LED đỏ của tôi là Cree C503B-RAN. Tôi chỉ cần vào công cụ tìm kiếm quen thuộc và gõ:

```
cree C503B-RAN datasheet
```

Một lát sau, mọi thông tin tôi có thể muốn đều hiện trên màn hình. Thực ra còn nhiều hơn mức tôi cần, và một phần khá chuyên sâu, nên tôi chỉ cắt các phần liên quan từ datasheet vào Hình 2-13.

Khi nhìn vào datasheet và thấy cụm “Absolute Maximum Ratings”, hãy coi nó như tấm biển báo chiều cao tĩnh không dưới một cây cầu thấp. Những con số đó là nghiêm túc! Chúng có ý như vậy thật! Nếu bạn vượt quá các giới hạn này, linh kiện sẽ bị hỏng. Luôn giữ ở mức *thấp hơn nhiều* so với mức tối đa.

Với LED này, bạn có thể thấy 50 mA là mức tối đa tuyệt đối, nên giá trị 5.1mA của tôi chỉ là một phần nhỏ của nó. Nhân tiện, *dòng điện thuận* (forward current) nghĩa là dòng điện đang chạy theo đúng chiều qua linh kiện. Còn dòng điện thuận *peak* (đỉnh) thì chỉ xảy ra trong một phần nhỏ của giây, nếu nguồn điện của bạn dao động vì lý do nào đó. Bình thường điều đó không nên xảy ra.

![](images/fig039.png)

*Hình 2-13. Các phần cắt từ datasheet của một LED.*

Giờ hãy xem phần “Typical Characteristics” trong datasheet. Từ “Typical” đôi khi được viết tắt là “Typ.” Đây là những giá trị thực tế mà bạn nên dùng thường ngày. Hãy để ý trong cột “Condition” có ghi “IF = 20mA.” Tôi sẽ giải thích thuật ngữ kỳ lạ “IF” đó sau, khi tôi bàn kỹ hơn về datasheet, nhưng ngay lúc này, 20mA là điều bạn cần biết. Đó là mức bạn thực sự nên dùng như mức “điển hình”.

Vậy là đặt resistor 1.5K vào mạch là một lựa chọn rất an toàn. Bạn có thể thử thay bằng các resistor trị số thấp hơn (lower-value) và đo dòng điện cho đến khi nó gần 20mA hơn, nhưng tôi sẽ cho bạn câu trả lời nhanh: 470 ohm sẽ là lựa chọn thận trọng với pin 9V, cho một LED đỏ thông dụng. Bạn có thể tự kiểm tra điều này.

Dĩ nhiên, nếu vì lý do nào đó bạn muốn LED mờ hơn—có lẽ để kéo dài tuổi thọ pin—không có gì ngăn bạn dùng resistor trị số cao hơn (higher-value).

Giờ bạn có một mạch có thể giữ cho LED “vui vẻ” vô thời hạn. Vậy bài học là: Luôn đọc datasheet của nhà sản xuất!

Tạm thời cứ giữ resistor 470-ohm trong mạch, nhưng tháo kẹp cá sấu khỏi pin để pin không bị cạn.

## Cha đẻ của điện từ học

Sinh năm 1775 ở Pháp, André-Marie Ampère (trong Hình 2-14) là một thần đồng toán học, về sau trở thành giáo viên khoa học, dù phần lớn là tự học (self-educated) trong thư viện của cha mình. Công trình nổi tiếng nhất (best-known) của ông là xây dựng lý thuyết điện từ năm 1820, mô tả cách một dòng điện tạo ra từ trường. Ông dùng nguyên lý này để thực hiện các phép đo đáng tin cậy đầu tiên cho đại lượng về sau được gọi là *amperage*.

![](images/fig040.png)

*Hình 2-14. André-Marie Ampère.*

Ông cũng chế tạo dụng cụ đầu tiên để đo dòng điện (nay gọi là *galvanometer*). Và, vì có vẻ ông còn chút thời gian rảnh, ông đã khám phá ra nguyên tố fluor. Thời đó người ta không bị phân tâm bởi tin nhắn và video mèo.

## Dòng điện một chiều và xoay chiều

Dòng điện bạn lấy từ pin được gọi là *dòng điện một chiều* (direct current), hay *DC*. Bạn có thể hình dung nó như một dòng electron đều đặn theo một hướng, giống dòng nước chảy từ vòi.

Dòng điện bạn lấy từ ổ cắm điện trong nhà là *dòng điện xoay chiều* (alternating current), viết tắt là *AC*. Phía *live* (dây nóng) của ổ cắm tường đổi từ dương sang âm, so với phía *neutral* (trung tính), với tốc độ 60 lần mỗi giây (ở nhiều nước khác, kể cả châu Âu, là 50 lần mỗi giây). Từ “live” được phát âm như trong “live music,” không như trong “the place where I live.” Phía live của ổ cắm đôi khi được gọi là phía “hot”.

AC hữu ích vì công ty điện lực dùng biến áp (transformer) để hạ điện áp cao trên đường dây điện xuống mức an toàn cho nhà bạn, và vì những lý do tôi sẽ nói sau, transformer chỉ hoạt động với dòng điện xoay chiều. AC cũng hữu ích trong motor và đồ gia dụng.

Các bộ phận của một ổ cắm điện được cho trong Hình 2-15. Kiểu ổ cắm này có ở Bắc Mỹ, Nam Mỹ, Nhật Bản và một số nước khác. Ổ cắm châu Âu trông khác, nhưng nguyên lý vẫn như vậy.

![](images/fig041.png)

*Hình 2-15. Các lỗ cắm trong một ổ cắm điện.*

Nếu một thiết bị gặp sự cố, như một sợi dây bên trong bị lỏng, nó sẽ bảo vệ bạn bằng cách dẫn điện áp xuống qua *lỗ ground* (ground socket). Ở Anh và một số nước khác, lỗ này có thể được gọi là *earth socket*.

Trong phần lớn cuốn sách này tôi sẽ không làm việc với AC, vì hai lý do: Hầu hết các mạch điện tử đơn giản được cấp nguồn bằng DC, và cách DC hoạt động dễ hiểu hơn nhiều.

## Dọn dẹp và tái sử dụng

Bạn sẽ tiếp tục dùng cùng mạch này trong thí nghiệm tiếp theo, nên không cần cất gì cả, và pin vẫn còn tốt.
