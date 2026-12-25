# Thí nghiệm 28: Một chiếc radio, không thiếc hàn, không nguồn điện

Dự án này mô tả một mạch thu tín hiệu radio AM mà không cần nguồn điện. Một thiết bị loại này từng được gọi là *radio tinh thể* (crystal radio), vì nó dùng một tinh thể khoáng chất như galena hoạt động như một diode khi đầu một sợi dây mảnh được ấn vào nó. Khái niệm này ra đời từ buổi bình minh của viễn thông, nhưng nếu bạn chưa bao giờ thử, bạn đã bỏ lỡ một trải nghiệm kỳ diệu.

**Bạn sẽ cần:**

- Vật hình trụ bằng thuỷ tinh hoặc nhựa có thành nhẵn (Smooth-sided), đường kính khoảng ba inch, như lọ vitamin hoặc chai nước (1).

- Hookup wire, 22 gauge, tối thiểu 60 feet.

- Dây to hơn, ưu tiên 16 gauge, 50 đến 100 feet.

- Dây thừng polypropylene (“poly rope”) hoặc dây thừng nylon, 10 feet.

- Diode germanium (1).

- Tai nghe High-impedance (1).

- Test lead kẹp cá sấu (1).

- Kẹp cá sấu bổ sung (3) hoặc dùng thêm test lead.

**Tuỳ chọn:**

- Nguồn chín volt (Nine-volt) (pin hoặc AC adapter).

- Amplifier single-chip LM386.

- Electrolytic capacitor, 10μF (1).

- Speaker nhỏ (2” cũng được).

Diode phải là germanium, không phải loại silicon diode bạn đã dùng trước đây. Tai nghe phải là high-impedance, ít nhất 2,000 ohm, không phải loại tai nghe hiện đại bạn đeo với điện thoại hay máy nghe nhạc MP3. Để biết thêm chi tiết, xem Phụ lục A.

## Bước 1: Coil

Bạn cần tạo một coil sẽ cộng hưởng với các sóng radio phát trong băng sóng AM. Coil sẽ gồm 65 vòng dây, có thể là hookup wire 22-gauge, nếu bạn có ít nhất 60 feet.

Bạn có thể quấn dây quanh bất kỳ hộp thuỷ tinh hay nhựa rỗng nào có thành nhẵn, song song, đường kính không đổi gần 3”. Một chai nước cũng được, nếu nó làm bằng nhựa đủ dày để không dễ bị bóp méo khi chịu lực.

Tôi tình cờ có một lọ vitamin vừa đúng cỡ. Trong ảnh, bạn sẽ để ý rằng nó không có nhãn. Tôi làm mềm keo dính của nó bằng heat gun (nhẹ thôi, để tránh làm chảy lọ) rồi bóc nó ra. Một ít keo còn sót lại được tẩy bằng chút xylene.

![](images/fig480.png)

*Hình 28-1. Một chiếc lọ phù hợp cho coil. Các lỗ sẽ được dùng để neo dây.*

![](images/fig481.png)

*Hình 28-2. Neo một đầu dây vào một cặp lỗ.*

Sau khi chuẩn bị một chiếc lọ sạch, cứng, dùng một vật nhọn như dùi hoặc đinh để đục hai cặp lỗ trên nó, như trong Hình 28-1. Các lỗ sẽ được dùng để neo hai đầu coil.

Tuốt một ít lớp cách điện ở đầu hookup wire và neo nó vào một cặp lỗ, như trong Hình 28- 2. Giờ quấn năm vòng dây quanh lọ, và giữ nó khỏi tự bung bằng một mẩu băng dính nhỏ, tạm thời. Băng keo vải (duct tape) là lý tưởng, hoặc băng keo Scotch thường cũng được. Băng keo “Magic” không đủ chắc và sẽ khó gỡ.

Giờ bạn cần mở một chỗ hở trên lớp cách điện tại vị trí trên dây ngay sau năm vòng bạn đã quấn quanh lọ. Bạn có thể làm việc này bằng cách dùng kìm tuốt dây cắn vào lớp cách điện rồi đẩy nó sang hai bên vết cắt, như trong Hình 28-3.

Bước tiếp theo là xoắn phần dây hở thành một vòng, để dễ tiếp cận và ngăn lớp cách điện khép lại. Xem Hình 28-4.

Bạn vừa tạo một điểm tiếp cận vào coil. Điểm này được gọi là *tap* (điểm rẽ nhánh). Gỡ mẩu băng dính bạn đã dùng để giữ tạm năm vòng đầu tiên, và quấn thêm năm vòng nữa quanh lọ. Giờ tạo một tap khác. Bạn sẽ cần tổng cộng mười hai tap. Không sao nếu chúng không thẳng hàng chính xác với nhau. Khi đã làm xong tap cuối cùng, quấn thêm năm vòng nữa quanh lọ rồi cắt dây. Uốn đầu dây thành hình chữ U đường kính khoảng 1/2”, để bạn có thể móc nó qua cặp lỗ đã khoan ở đầu kia của lọ. Kéo dây qua, rồi vòng nó lại lần nữa để tạo một điểm neo chắc chắn.

![](images/fig482.png)

*Hình 28-3. Dùng kìm tuốt dây và móng tay cái để kéo lùi khoảng nửa inch (half-an-inch) lớp cách điện.*

Coil tôi quấn quanh một lọ vitamin được cho trong Hình 28-5.

Bước tiếp theo của bạn là dựng một ăng-ten, sẽ là một đoạn dây càng to và càng dài càng tốt. Nếu bạn sống trong một ngôi nhà có sân bên ngoài, việc này dễ: Chỉ cần mở cửa sổ, ném ra ngoài một cuộn dây 16-gauge trong khi giữ đầu tự do, rồi ra ngoài và giăng ăng-ten bằng dây thừng polypropylene (“poly rope”) hoặc dây thừng nylon, có ở bất kỳ cửa hàng kim khí nào, để treo dây từ bất kỳ cây, máng xối hay cột nào có sẵn. Tổng chiều dài dây nên từ 50 đến 100 feet. Ở chỗ dây đi vào qua cửa sổ, treo nó bằng một đoạn poly rope khác. Ý tưởng là dây thừng là chất cách điện giữ dây ăng-ten càng xa mặt đất hoặc mọi vật nối đất càng tốt.

Nếu bạn không có sân để dùng, bạn có thể giăng ăng-ten trong nhà, treo nó bằng poly rope hoặc dây thừng nylon từ rèm cửa, tay nắm cửa, hoặc bất cứ thứ gì giữ nó khỏi sàn. Ăng-ten không cần thẳng hàng; thực ra bạn có thể giăng nó quanh khắp căn phòng.

![](images/fig483.png)

*Hình 28-4. Tạo một vòng ở đoạn dây bạn đã làm hở.*

## Cẩn thận: Điện áp cao!

Thế giới quanh ta đầy điện. Bình thường ta không nhận ra, nhưng một cơn giông là lời nhắc đột ngột rằng có một điện thế khổng lồ giữa mặt đất bên dưới và những đám mây bên trên.

Nếu bạn dựng ăng-ten ngoài trời, đừng dùng nó nếu có bất kỳ khả năng sét đánh nào. Điều này có thể cực kỳ nguy hiểm. Nếu một cơn giông có vẻ sắp tới, hãy ngắt đầu trong nhà của ăng-ten và thả nó ra ngoài.

## Ăng-ten và nối đất

Dùng một test lead kẹp cá sấu để nối đầu dây ăng-ten với đầu trên của coil bạn đã làm.

Giờ bạn cần thiết lập một dây nối đất. Dây này theo nghĩa đen phải nối với mặt đất. Một ống nước lạnh (cold-water) thường được gợi ý cho mục đích này, vì rốt cuộc nó đi vào đất ở đâu đó, nhưng (dĩ nhiên rồi!) cách này chỉ hiệu quả nếu ống làm bằng kim loại. Vì ngày nay nhiều hệ thống ống nước làm bằng nhựa, hãy kiểm tra dưới bồn rửa xem bạn có ống đồng không trước khi thử dùng vòi nước làm đất.

Một lựa chọn khác là gắn dây vào con vít trên tấm che của ổ cắm điện, vì hệ thống điện trong nhà bạn rốt cuộc được nối đất. Hãy chắc chắn neo dây chắc chắn, để hoàn toàn không có nguy cơ nó chạm vào các lỗ cắm trong ổ.

![](images/fig484.png)

*Hình 28-5. Coil hoàn chỉnh, quấn quanh lọ.*

Cách chắc ăn (sure-fire) để có kết nối đất tốt là ra ngoài và đóng một cọc nối đất bọc đồng (copper-clad) vào đất tương đối ẩm. Bất kỳ đại lý bán sỉ thiết bị điện nào cũng có thể bán cho bạn một cọc. Chúng thường được dùng để nối đất thiết bị hàn điện. Nhưng hãy thử các lựa chọn dễ hơn trước.

Cuối cùng bạn cần vài món hơi khó tìm (hard-to-find): một diode germanium, hoạt động như diode dựa trên silicon (silicon-based) nhưng phù hợp hơn với điện áp và dòng điện nhỏ xíu mà bạn sẽ làm việc, và một tai nghe high-impedance. Loại tai nghe hay ear bud bạn dùng với máy nghe nhạc sẽ không dùng được ở đây; nó phải là một món kiểu cũ (old-school), như chiếc trong Hình 28-6. Nếu nó có phích cắm ở đầu, bạn sẽ phải cắt bỏ nó rồi cẩn thận tuốt lớp cách điện ở đầu mỗi dây.

![](images/fig485.png)

*Hình 28-6. Đây là loại tai nghe bạn cần cho chiếc radio không nguồn (no-power) của mình. Nếu kiểm tra bằng meter, bạn sẽ thấy điện trở khoảng 2K.*

![](images/fig486.png)

*Hình 28-7. Các linh kiện đã lắp ráp.*

Các linh kiện được lắp ráp bằng test lead và kẹp cá sấu, như trong Hình 28-7. Phiên bản thực tế (real-world) mà tôi lắp không gọn như sơ đồ, nhưng các kết nối vẫn như nhau, như trong Hình 28-8. Lưu ý rằng test lead bên phải có thể kẹp vào bất kỳ tap nào trên coil. Đây là cách bạn sẽ dò đài radio.

Nếu bạn làm theo hướng dẫn, và sống trong vòng hai mươi hay ba mươi dặm từ một đài radio AM, và thính lực của bạn khá tốt, bạn sẽ có thể nghe những âm thanh radio yếu ớt trên tai nghe—dù bạn không cấp bất kỳ nguồn điện nào cho mạch đã lắp. Dự án này đã hơn một thế kỷ tuổi, nhưng vẫn có thể là nguồn của sự ngạc nhiên và kỳ diệu, theo kiểu Hình 28-9.

Nếu bạn sống quá xa đài radio, hoặc không thể dựng một ăng-ten rất dài, hoặc kết nối đất của bạn không tốt lắm, có thể bạn sẽ không nghe thấy gì. Đừng bỏ cuộc; hãy chờ đến hoàng hôn. Việc thu sóng radio AM thay đổi triệt để khi mặt trời không còn kích thích bầu khí quyển bằng bức xạ của nó.

![](images/fig487.png)

*Hình 28-8. Phiên bản thực tế (real-world).*

Để chọn giữa các đài radio, di chuyển kẹp cá sấu ở đầu test lead từ tap này sang tap khác trên coil. Tuỳ nơi bạn sống, bạn có thể bắt được chỉ một đài, hoặc vài đài, phát riêng lẻ hoặc đồng thời.

Có vẻ như bạn đang được thứ gì đó mà không mất gì ở đây, nhưng thực ra bạn đang lấy năng lượng từ máy phát đặt ở đài radio. Máy phát bơm năng lượng vào một tháp phát sóng, điều chế một tần số cố định. Khi tổ hợp coil và ăng-ten của bạn cộng hưởng với tần số đó, bạn đang hút vào vừa đủ điện áp và dòng điện để cấp năng lượng cho một tai nghe high-impedance.

Lý do bạn phải tạo một kết nối đất tốt là mặt đất phối hợp với ăng-ten để tạo điện dung khi thu tín hiệu radio. Máy phát cũng có kết nối đất. Xem Hình 28-10.

![](images/fig488.png)

*Hình 28-9. Niềm vui bắt được tín hiệu radio với các linh kiện cực kỳ đơn giản (ultra-simple) và không cần thêm nguồn điện.*

## Cải tiến

Nếu bạn khó nghe thấy gì qua tai nghe, hãy thử thay bằng một *piezoelectric transducer* loại như trong Hình 28-11. Cẩn thận chọn đúng thứ: Nó phải là một piezo speaker hay audio alert *thụ động* (passive). Nếu nó được mô tả là “beeper” hay “buzzer” thì có thể nó chứa một mạch tạo tiếng bíp khi bạn cấp điện. Từ “passive” có nghĩa là nó chỉ tái tạo bất kỳ dao động điện áp nào bạn đưa vào.

Ấn chặt nó vào tai, và có thể bạn sẽ thấy nó hoạt động tốt ngang tai nghe, hoặc tốt hơn.

Bạn cũng có thể thử khuếch đại tín hiệu. Lý tưởng nhất là bạn nên dùng một op-amp cho tầng đầu tiên, vì nó có trở kháng rất cao. Tuy nhiên, tôi quyết định đưa op-amps vào *Make: More Electronics*, nơi tôi có chỗ để khám phá chủ đề kỹ lưỡng hơn. Thay vào đó, bạn có thể đưa tín hiệu trực tiếp vào một amplifier single-chip LM386. Output từ chip giá rẻ (low-cost) này có thể được phát qua một speaker thông thường.

![](images/fig489.png)

*Hình 28-10. Chiếc radio không nguồn (no-power) của bạn lấy vừa đủ năng lượng từ một máy phát ở xa để tạo ra âm thanh vừa đủ nghe trong tai nghe. Hành tinh Trái Đất khép kín mạch.*

![](images/fig490.png)

*Hình 28-11. Một piezo speaker hay audio alert thụ động có giá ngang chiếc speaker 2-inch bạn đã dùng trong các thí nghiệm trước, nhưng có điện trở trong hiệu dụng phù hợp hơn với radio tinh thể của bạn.*

![](images/fig491.png)

*Hình 28-12. Một amplifier single-chip LM386 có thể giúp radio tinh thể (crystal-set) của bạn nghe được qua loa.*

Hình 28-12 cho thấy amplifier được thêm vào phiên bản radio bạn đã lắp. Diode germanium có thể nối trực tiếp với input của LM386, vì tôi không nghĩ bạn cần núm chỉnh âm lượng. Hãy chắc chắn có capacitor 10µF giữa chân 1 và 8, vì nó phối hợp với amplifier để tăng output. Tôi sống cách Phoenix, Arizona khoảng 120 dặm, nhưng vẫn bắt được một đài phát từ khu vực Phoenix.

Một lựa chọn khác là cải thiện độ chọn lọc của radio bằng cách thêm một variable capacitor (tụ xoay) để điều chỉnh cộng hưởng của mạch chính xác hơn. Variable capacitor ngày nay không được dùng rộng rãi, nhưng có sẵn trên eBay. Hãy xem bạn có tìm được một chiếc định mức 100pF hoặc 200pF không. Bạn có thể mua đồ cũ (second-hand); chúng không bị mòn. Trong hình 28-13, variable capacitor được cho ở giữa mạch.

![](images/fig492.png)

*Hình 28-13. Khi thêm một variable capacitor vào mạch trước, nó giúp phân biệt tốt hơn giữa các tín hiệu khác nhau.*

## Radio hoạt động thế nào

Bức xạ điện từ tần số cao (High-frequency) có thể đi xa nhiều dặm. Để làm một máy phát radio, tôi có thể dùng một chip 555 timer chạy ở, chẳng hạn, 850 kHz (850,000 chu kỳ mỗi giây), và đưa chuỗi xung này qua một amplifier cực mạnh tới một tháp phát—hoặc có lẽ chỉ là một sợi dây dài. Nếu bạn có cách nào đó chặn mọi hoạt động điện từ khác trong không khí, bạn có thể phát hiện tín hiệu của tôi và khuếch đại nó.

Đây ít nhiều là điều Guglielmo Marconi đã làm khi thực hiện một thí nghiệm mang tính đột phá năm 1901, chỉ khác là ông phải dùng một spark gap (khe phóng tia lửa) thô sơ, thay vì 555 timer, để tạo dao động. Các lần phát của ông không hữu ích lắm, vì chúng chỉ có hai trạng thái: bật hoặc tắt. Bạn có thể gửi tin nhắn mã Morse, và chỉ vậy thôi. Marconi được minh họa trong Hình 28-14.

Năm năm sau, tín hiệu âm thanh thực sự đầu tiên được phát. Vì tín hiệu ở tần số âm thanh không đủ năng lượng để đi xa khỏi máy phát, sóng âm thanh phải được cộng vào một *sóng mang* (carrier wave) tần số cao (high-frequency).

![](images/fig493.png)

*Hình 28-14. Guglielmo Marconi, nhà tiên phong vĩ đại của radio (ảnh từ Wikimedia Commons).*

Năng lượng của sóng mang thay đổi theo các đỉnh và đáy của âm thanh, như trong Hình 28-15. Cách mô tả đúng là nói rằng tín hiệu âm thanh *điều chế* (modulates) *biên độ* (amplitude, độ lớn) của sóng mang. Các chữ AM trong “AM radio” là viết tắt của *amplitude modulation* (điều chế biên độ).

Ở đầu thu, một tổ hợp rất đơn giản gồm một capacitor và một coil có thể phát hiện tần số sóng mang giữa các nhiễu khác trong phổ điện từ. Giá trị của capacitor và coil phải được chọn sao cho mạch của chúng cộng hưởng ở cùng tần số với sóng mang.

Tai nghe không thể nào theo kịp tần số của sóng mang. Nó sẽ cứ lưỡng lự ở điểm giữa các đỉnh cao và đáy thấp, không tạo ra âm thanh nào cả. Một diode giải quyết vấn đề này bằng cách loại bỏ nửa dưới của tín hiệu, chỉ để lại các biến thiên điện áp dương. Dù chúng vẫn rất nhỏ và nhanh, giờ chúng đều đẩy cùng một hướng, nên tai nghe lấy trung bình chúng, tái tạo xấp xỉ sóng âm gốc.

![](images/fig494.png)

*Hình 28-15. Dùng một sóng mang tần số cố định để truyền tín hiệu âm thanh. Trong thực tế, sóng mang có tần số cao hơn nhiều so với minh họa ở đây, tương đối so với tín hiệu âm thanh; nhưng nguyên lý là như nhau.*

Mỗi xung đến của sóng mang từ máy phát radio ban đầu bị chặn bởi self-inductance của coil, nên năng lượng của xung nạp vào capacitor. Nếu một xung âm bằng như vậy được nhận sau một khoảng thời gian được đồng bộ đúng với giá trị của coil và capacitor, nó sẽ trùng với lúc capacitor xả và coil dẫn điện. Trên cơ sở này, tần số sóng mang đúng làm mạch cộng hưởng. Đồng thời, các dao động tần số âm thanh (audio-frequency) trong cường độ tín hiệu được chuyển thành các dao động điện áp trong mạch.

Nếu bạn thắc mắc điều gì xảy ra với các tần số khác mà ăng-ten thu vào, các tần số cao hơn bị coil chặn, còn các tần số thấp hơn đi qua coil xuống đất. Chúng chỉ đơn giản bị “vứt đi.”

Băng sóng được phân bổ cho phát sóng AM thương mại ở Hoa Kỳ nằm trong giới hạn từ 525kHz đến 1710kHz, với khoảng cách tối thiểu 10kHz giữa đài này và đài kế tiếp. Dải tần số này được gọi là *băng sóng trung* (medium waveband).

Nhiều tần số radio ngoài dải đó được phân bổ cho các mục đích đặc biệt, như radio nghiệp dư (ham radio). Thi lấy chứng chỉ ham radio không khó lắm, và với thiết bị phù hợp cùng một ăng-ten đặt ở vị trí tốt (well-situated), bạn có thể liên lạc với mọi người khắp thế giới—theo thời gian thực, thay vì chờ email.
