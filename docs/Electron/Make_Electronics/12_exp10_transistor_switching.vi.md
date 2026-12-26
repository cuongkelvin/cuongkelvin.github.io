# Thí nghiệm 10: Chuyển mạch bằng transistor

Ở thời điểm này của lịch sử loài người, transistor đã trở nên không thể thiếu trong cuộc sống hằng ngày của chúng ta. Chúng đã mở ra vô số khả năng.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter, như trước.

- Pin 9V và connector tuỳ chọn (1).

- Transistor, 2N3904 (1).

- Resistor: 100 ohm (1), 470 ohm (2), 1K (1), 33K (1), 100K (1), 330K (1).

- Capacitor: 1µF.

- LED đỏ thông dụng (1).

- Tactile switch (2).

- Slide switch SPDT (1).

- Relay 9VDC (như trước).

- Trimmer: 10K (1).

## Một switch Solid-State

Hình 10-1 cho thấy hai transistor, cả hai được in xấp xỉ đúng kích thước thật (actual-size). Chiếc ở top-left là một linh kiện surface-mount cỡ khoảng 1.5mm x 3mm, to cỡ một hạt gạo. Nó được phóng to trong vòng tròn xanh, để bạn có thể thấy nó trông thế nào. Transistor này bán với giá vài xu và được thiết kế để hoạt động với nguồn 3.3V. Chiếc bên dưới dài gấp khoảng 25 lần và được định mức tới 100A ở 600V.

Khi transistor được phát triển lần đầu năm 1948, tôi ngờ rằng có ai đó có thể tưởng tượng chúng sẽ đảm nhận những mục đích đa dạng đến vậy. Thế giới ngày nay không thể vận hành nếu không có chúng.

![](images/fig178.png)

*Hình 10-1. Một transistor surface-mount, trên bên trái, và một power transistor, dưới, được in xấp xỉ kích thước thật (trong vòng tròn trắng, transistor surface-mount được phóng to 10 lần).*

Trong suốt cuốn sách này tôi sẽ dùng loại transistor trong Hình 10-2. Nó được dùng rộng rãi trong các mạch low-voltage nhỏ, được định mức tới 40V, và có thể cho đi qua tới 200mA. Part number của nó là 2N3904, và vỏ nhựa đen, tròn ở mặt sau và phẳng ở mặt trước, có kích thước xấp xỉ 0.25” (6mm) mỗi chiều.

![](images/fig179.png)

*Hình 10-2. Một transistor 2N3904.*

Bạn sẽ cần biết tên ba lead của transistor này, như trong Hình 10-3. Phiên bản đóng trong vỏ nhôm thu nhỏ hiện không phổ biến lắm, nhưng tôi đã đưa vào phòng khi bạn gặp nó từ một nhà cung cấp linh kiện tồn kho. Nếu bạn xoay vỏ sao cho cái tai nhỏ của nó chìa ra như trong hình, các lead có chức năng giống phiên bản nhựa đen khi mặt phẳng của nó hướng sang phải.

![](images/fig180.png)

*Hình 10-3. Nhận diện các lead của transistor 2N3904.*

- Transistor nhạy với cực tính. Bạn có thể làm hỏng nó vĩnh viễn nếu dùng nó ngược chiều.

Ở một số khía cạnh, transistor có thể hoạt động như relay, và cách tốt nhất để hiểu điều này là thử nó. Lắp mạch trong Hình 10-4, cẩn thận phân biệt hai resistor, một chiếc 100K (brown-black-yellow) còn chiếc kia 100 ohm (brown-black-brown). Nếu bạn lo rằng resistor 100ohm không đủ lớn để bảo vệ LED, đừng lo—transistor sẽ không cho đủ dòng điện để làm hỏng nó.

![](images/fig181.png)

*Hình 10-4. Thử transistor, phần 1.*

Nút A nối trực tiếp với collector của transistor, qua jumper vàng và các dải bên trong breadboard. Nút B nối qua resistor 100K tới base của transistor. Jumper xanh lá nối emitter của transistor qua LED và resistor 100-ohm tới negative ground.

Ấn Nút B, và bạn sẽ thấy LED sáng le lói. Thả nút đó ra và ấn nút A, và bạn không thấy gì cả.

Tiếp tục giữ Nút A. Đồng thời, ấn và thả Nút B. Bạn sẽ thấy Nút B đang điều khiển dòng điện đi vào collector của transistor và đi ra qua emitter. Trong Hình 10-5 tôi đã minh họa khái niệm cơ bản này.

![](images/fig182.png)

*Hình 10-5. Cách một transistor NPN điều khiển dòng điện.*

Phép thử này dẫn đến một kết luận quan trọng:

- Vì resistor 100K có giá trị rất cao, bạn có thể chắc chắn rằng rất ít dòng điện đi vào transistor qua lead giữa của nó.

- Do đó, một dòng điện rất nhỏ đang chuyển mạch một dòng điện lớn hơn nhiều đi vào qua lead trên.

Trong Hình 10-6 tôi đã vẽ vài biến thể của ký hiệu schematic cho transistor này, loại được gọi là NPN, vì những lý do tôi sẽ giải thích ngay sau đây. Khi 2N3904 được đặt với mặt phẳng hướng sang phải (nhìn từ trên xuống), nó khớp với ký hiệu schematic như tôi đã vẽ. Trong schematic bạn có thể thấy transistor có hoặc không có vòng tròn quanh chúng, và chúng có thể được đặt theo bất kỳ hướng nào, tuỳ sự thuận tiện của người vẽ mạch. Luôn cẩn thận để ý mũi tên trong ký hiệu transistor NPN chỉ theo hướng nào, để không nhầm collector với emitter.

![](images/fig183.png)

*Hình 10-6. Vài ký hiệu schematic cho transistor NPN.*

- Mũi tên chỉ hướng của dòng điện quy ước (positive-to-negative) qua transistor NPN.

Trong Hình 10-7 tôi đã vẽ phiên bản schematic của mạch bạn vừa thử.

![](images/fig184.png)

*Hình 10-7. Phiên bản schematic của mạch trong Hình 10-4.*

## Nó hoạt động thế nào

Bên trong 2N3904 là một chiếc bánh kẹp gồm hai loại silicon có cực tính ngược nhau. Một loại, gọi là *lớp P* (P layer), thừa *hạt mang điện dương* (positive charge carriers)—thực ra có nghĩa là thiếu electron, chừa chỗ cho các electron mới đến trú ngụ. Nó được kẹp giữa hai *lớp N* (N layers) thừa electron. Điều này được minh họa trong Hình 10-8. Điện áp đặt vào base (lớp giữa), so với emitter, được gọi là *bias* (phân cực).

![](images/fig185.png)

*Hình 10-8. Bên trong một transistor NPN.*

Electron không thể đi vào qua lớp N dưới cho đến khi chúng bị hút bởi bias dương đặt vào lớp P. Bias này dụ chúng vào, và khi đã được tiếp năng lượng, chúng tiếp tục đi qua lớp N trên, lớp có điện áp dương đặt từ bên ngoài. Hãy nhớ, dòng điện quy ước chạy ngược chiều với electron, đó là lý do lớp trên được gọi là collector và lớp dưới là emitter, và là lý do ký hiệu transistor NPN có mũi tên chỉ ra ngoài.

- Trong mọi ký hiệu schematic, mũi tên chỉ dòng chảy của dòng điện quy ước. (Hai mũi tên thêm vào ký hiệu LED biểu thị ánh sáng, không phải điện.)

Transistor PNP hoạt động ngược với transistor NPN, vì chúng có hai lớp P với một lớp N ở giữa. Các biến thể ký hiệu được cho trong Hình 10-9 ở trang sau.

![](images/fig186.png)

*Hình 10-9. Ký hiệu schematic cho transistor PNP.*

PNP hơi gây khó hiểu (ít nhất là tôi thấy khó hiểu) vì nó giống như một phiên bản ngược của NPN. Emitter giờ có mũi tên chỉ vào trong. Mũi tên vẫn chỉ hướng của dòng điện quy ước, nhưng giờ transistor bật khi điện áp trên base thấp so với emitter, thay vì cao so với emitter.

- Transistor NPN: Tăng điện áp base thúc đẩy dòng điện từ collector sang emitter.

- Transistor PNP: Giảm điện áp base thúc đẩy dòng điện từ emitter sang collector.

Rất dễ nhầm lẫn ký hiệu NPN và PNP, nhưng có một cách đơn giản để nhớ cái nào là cái nào:

- Mũi tên trong ký hiệu NPN là “Never Pointing iN” (không bao giờ chỉ vào trong).

Vì mọi khía cạnh của transistor PNP đều ngược với transistor NPN, bạn không nên ngạc nhiên rằng dòng điện chạy qua nó như trong Hình 10-10.

Mọi transistor NPN và PNP đều là *bipolar junction transistor* (đôi khi viết tắt là *BJT*) vì chúng đều chứa hai mối nối (junction) giữa ba lớp. Còn nhiều loại transistor khác, mà tôi sẽ không có đủ chỗ để mô tả trong cuốn sách này.

- Các sơ đồ của tôi đã cho thấy tên các chân của transistor 2N3904 và 2N3906, so với mặt phẳng của mỗi chiếc. Các transistor khác có chân được sắp xếp khác. Hãy xem datasheet để biết chi tiết.

![](images/fig187.png)

*Hình 10-10. Cách một transistor PNP điều khiển dòng điện.*

Có thể bạn thắc mắc, tại sao lại cần hai loại transistor ngược nhau? Vì trong một số mạch, transistor PNP tiện lợi. Tuy nhiên, transistor NPN được dùng phổ biến hơn, và không dự án nào trong cuốn sách này dùng PNP.

Thí nghiệm của bạn đã cho bạn thấy một điện áp dương trên base của transistor bipolar NPN có thể điều khiển dòng điện như thế nào. Nhưng chuyện gì xảy ra nếu điện áp base thay đổi chỉ một chút? Đã đến lúc cho một phép thử khác, trong đó bạn sẽ thấy transistor có thể *khuếch đại* (amplify) những biến thiên của dòng điện đi vào qua base của nó.

## Khuếch đại

Trước tiên hãy đặt meter đo mA, và cắm lead đỏ vào ổ phù hợp trên meter, nếu cần. Nếu bạn có meter manual-ranging, hãy chọn dải thấp nhất cho mA.

Để biết bao nhiêu dòng điện đang chạy vào qua collector của transistor 2N3904, hãy bố trí mạch như trong Hình 10-11. Rút một đầu của jumper đỏ ra khỏi board, và một đầu của jumper vàng, và nối meter giữa chúng. Giờ hãy thử ba resistor khác nhau, lần lượt từng chiếc, cho “resistor bí ẩn” ký hiệu R1. Bạn sẽ cần một resistor 33K, một chiếc 100K và một chiếc 330K. Cắm chúng lần lượt từng chiếc (one-at-a-time), mỗi lần ấn Nút B, và ghi lại dòng điện bạn đo được. (Bạn không cần ấn Nút A, vì bạn đang nối tắt qua nó bằng meter.)

![](images/fig188.png)

*Hình 10-11. Đo dòng điện chạy vào qua collector của transistor.*

Giờ tôi muốn bạn tìm xem bao nhiêu dòng điện chạy vào qua base của transistor trong mỗi trường hợp. Để làm việc này, cắm lại (re-insert) các jumper đỏ và vàng, và đặt meter giữa jumper đỏ kia và resistor, như trong Hình 10-12. Lần lượt thử từng resistor (33K, 100K và 330K), và ấn Nút A với mỗi chiếc, để dòng điện chạy vào qua collector của transistor. (Giờ bạn không cần ấn Nút B, vì bạn đang nối tắt qua nó bằng meter.)

Bạn có thể rút ra điều gì từ dữ liệu thu thập được? Bạn có thể lập một bảng giống bảng trong Hình 10-13.

Nếu bạn thắc mắc về cột thứ ba, có nhãn “beta,” tôi đã tạo nó bằng máy tính. Tôi chia dòng collector cho dòng base trong mỗi trường hợp, và tôi sẽ nhờ bạn làm tương tự với các giá trị của mình.

- *Giá trị beta* = dòng collector / dòng base

- Giá trị beta là hệ số *khuếch đại* (amplification) của transistor.

Với mỗi resistor, giá trị beta có vẻ khoảng 190. Bài học quan trọng ở đây là hệ số khuếch đại này giữ gần như không đổi bất kể có bao nhiêu dòng điện chạy vào base—ít nhất là trong phạm vi ba giá trị bạn đã dùng. Ta có thể nói transistor có *đáp ứng tuyến tính* (linear response), điều quan trọng cho các ứng dụng như khuếch đại âm nhạc.

![](images/fig189.png)

*Hình 10-12. Đo dòng điện chạy vào base của transistor.*

Dòng collector lớn nhất bạn đã thử là khoảng 20mA khi dùng base resistor 33K. Nếu bạn giảm giá trị base resistor để transistor cho đi qua nhiều dòng điện hơn, bạn sẽ thấy giá trị beta giữ gần như không đổi cho đến giới hạn của transistor, là 200mA—nhưng điều đó sẽ giết chết LED của bạn, và cấp 200mA sẽ là một thách thức đối với pin 9V.

![](images/fig190.png)

*Hình 10-13. Các giá trị thực nghiệm từ phép thử transistor của bạn.*

Giờ đến phần vui. Đơn giản hoá mạch như trong Hình 10-14, ở trang sau, và ấn ngón tay vào các đầu hở của jumper đỏ và vàng trong khi quan sát LED. Nếu không có gì xảy ra, hãy làm ẩm ngón tay và thử lại. Bạn ấn càng mạnh, LED càng sáng. Transistor đang khuếch đại lượng dòng điện rất nhỏ chạy qua ngón tay bạn. (Cẩn thận đừng để jumper đỏ và vàng chạm trực tiếp vào nhau. Transistor có thể không vui về điều đó.)

Bản demo chuyển mạch bằng đầu ngón tay này an toàn nếu điện *chỉ đi qua ngón tay bạn.* Bạn sẽ không cảm thấy nó, vì đó là 9 volt DC từ một viên pin nhỏ. Xin đừng bao giờ dùng điện áp cao hơn trong thí nghiệm này, và đừng đặt điện giữa hai tay, vì như vậy sẽ cho dòng điện đi qua cơ thể bạn. Không có khả năng tự làm hại mình trong mạch này, vì dòng điện rất nhỏ, nhưng bạn đừng bao giờ tập thói quen để điện chạy qua người từ tay này sang tay kia. Ngoài ra, khi chạm vào dây, đừng để chúng đâm vào da.

![](images/fig191.png)

*Hình 10-14. Phép thử ngón tay.*

Vài sự thật cơ bản về khuếch đại:

Transistor bipolar có một *điện trở hiệu dụng* (effective resistance) đối với dòng điện chạy qua nó. Từ “hiệu dụng” nghĩa là nó không giống một điện trở đơn giản luôn giữ nguyên. Nó thay đổi, tuỳ vào bias. Khi bias thấp, điện trở hiệu dụng cao đến mức ngăn gần như mọi dòng điện chạy giữa collector và emitter. Điện trở hiệu dụng giảm xuống khi transistor bắt đầu khuếch đại dòng base. Cuối cùng, transistor được gọi là *bão hoà* (saturated), vì điện trở hiệu dụng của nó đã xuống thấp nhất có thể, và transistor đã đạt giới hạn trên về khả năng cho dòng điện đi qua.

- Khi transistor đang cho đi qua nhiều dòng điện nhất có thể, nó được gọi là bão hoà.

- Điện áp tại emitter sẽ luôn thấp hơn bất kỳ điện áp nào bạn đặt vào collector. Hãy coi phần chênh lệch đó là khoản phí bạn phải trả cho transistor vì dịch vụ khuếch đại của nó.

- Vì điện áp ra nhỏ hơn điện áp vào, bipolar junction transistor không khuếch đại điện áp. Nó khuếch đại dòng điện.

- Base phải “dương hơn” emitter ít nhất 0.7V thì dòng điện mới đi qua được.

## Những sự thật quan trọng

Trước khi dùng một transistor bạn chưa gặp bao giờ, hãy lên mạng xem datasheet của nó. Hãy nhớ rằng nhiều transistor không có cùng thứ tự lead emitter, collector và base như 2N3904. Cũng hãy xem datasheet để biết dòng điện tối đa mà transistor chịu được.

- Nếu bạn nối transistor ngược chiều, nó sẽ có vẻ hoạt động, dù không tốt lắm. Rồi nó có khả năng ngừng hoạt động gần như hoàn toàn, và hư hỏng có thể là vĩnh viễn. (Đoán xem làm sao tôi biết điều này.)

- Đừng bao giờ đặt nguồn trực tiếp giữa hai chân bất kỳ của transistor. Bạn có thể làm cháy nó theo cách đó. Luôn hạn chế dòng điện chạy qua transistor bằng một linh kiện khác như resistor, giống như cách bạn bảo vệ LED.

Để biết transistor còn hoạt động không, hãy tháo nó ra khỏi breadboard và cắm các lead vào những lỗ nhỏ trên meter được làm cho mục đích này, có nhãn C, E và B, nghĩa là Collector, Emitter và Base. Xoay núm meter đến vị trí kiểm tra, thường có nhãn *hFE*. Đây là viết tắt của hybrid parameter forward current gain, common emitter, nhưng bạn không phải nhớ điều đó. Chỉ cần nhớ hFE.

Ấn chặt transistor vào, và bạn sẽ thấy một con số trên màn hình meter, đó là giá trị beta. Nếu bạn đang thử transistor ngược chiều, hoặc nếu nó bị hỏng, số đọc trên meter sẽ không ổn định, hoặc trống, hoặc bằng không, hoặc thấp hơn nhiều so với lẽ ra (hầu như luôn dưới 50, và thường dưới 5).

Còn nhiều loại transistor khác—đặc biệt là *MOS-* *FET* (metal-oxide semiconductor field-effect transistor), hiệu quả hơn transistor bipolar—nhưng họ bipolar là lâu đời nhất. Nó cũng ít bị tổn thương nhất trước các sự cố như điện áp quá cao hoặc phóng tĩnh điện, dù bạn vẫn có thể làm hỏng nó nếu bất cẩn.

## Transistor hay relay?

Tôi sẽ kết thúc phần giới thiệu này bằng việc so sánh transistor với relay. Relay không thể khuếch đại một dải dòng điện như transistor, nhưng nó có thể chuyển mạch dòng điện, vậy khi có một ứng dụng chuyển mạch, bạn nên dùng cái nào? Điều đó phụ thuộc vào hoàn cảnh, được tóm tắt trong Hình 10-15.

![](images/fig192.png)

*Hình 10-15. So sánh đặc tính của transistor và relay.*

Một hạn chế của transistor NPN và PNP là chúng lấy bớt một ít công suất để cung cấp dịch vụ. Khi relay ở vị trí “off”, nó không dùng chút dòng điện nào, và khi nó “on”, dòng điện đi ra từ nó bằng dòng điện đi vào nó. Nếu bạn dùng relay latching, nó không lấy dòng điện nào ở cả hai vị trí; nó chỉ cần một xung để gạt nó từ vị trí này sang vị trí kia.

Relay cho nhiều lựa chọn chuyển mạch hơn. Các phiên bản khác nhau có thể là normally-open, normally-closed hoặc latching. Relay có thể chứa switch double-throw, cho bạn chọn một trong hai vị trí “on”, và có thể là double-pole, cho phép hai mạch riêng biệt. Các thiết bị chỉ một transistor (Single-transistor) không thể có sự linh hoạt như vậy, dù bạn có thể dùng nhiều transistor để mô phỏng hành vi này.

## Nguồn gốc của transistor

Dù một số nhà sử học truy nguồn gốc transistor về phát minh diode (cho điện chạy theo một chiều trong khi ngăn nó chạy theo chiều ngược lại), transistor thực tế và hoạt động đầy đủ đầu tiên được phát triển tại Bell Laboratories năm 1948 bởi John Bardeen, William Shockley và Walter Brattain, trong Hình 10-16.

Shockley là trưởng nhóm, người có tầm nhìn xa để thấy một switch solid-state có thể quan trọng đến mức nào. Bardeen là nhà lý thuyết, còn Brattain là người thực sự làm cho nó hoạt động. Đây là một sự hợp tác cực kỳ hiệu quả—cho đến khi nó thành công. Đến lúc đó, Shockley bắt đầu xoay xở để transistor được cấp bằng sáng chế độc quyền dưới tên riêng của ông. Khi ông thông báo cho các cộng sự, họ không vui về điều này.

![](images/fig193.png)

*Hình 10-16. Phía trước, William Shockley. Phía sau, John Bardeen. Bên phải, Walter Brattain. Vì sự hợp tác phát triển transistor hoạt động đầu tiên trên thế giới năm 1948, họ cùng nhận giải Nobel năm 1956.*

![](images/fig194.png)

*Hình 10-17. Một mạch timer cơ bản.*

Tấm ảnh quảng bá được lưu hành rộng rãi cũng không giúp gì, vì nó cho thấy Shockley ngồi ở giữa trước một chiếc kính hiển vi, như thể ông đã làm công việc thực hành (hands-on), trong khi hai người kia đứng phía sau. Một bản của bức ảnh này xuất hiện trên bìa tạp chí *Electronics*. Thực tế, Shockley hiếm khi có mặt trong phòng thí nghiệm nơi công việc thực sự được thực hiện.

Sự hợp tác hiệu quả ấy nhanh chóng tan rã. Brattain xin chuyển sang một phòng thí nghiệm khác ở AT&T. Bardeen chuyển đến University of Illinois để theo đuổi vật lý lý thuyết. Cuối cùng Shockley rời Bell Labs và thành lập Shockley Semiconductor ở nơi về sau trở thành Silicon Valley, nhưng tham vọng của ông vượt quá khả năng của công nghệ thời đó. Công ty của ông chưa bao giờ sản xuất được một sản phẩm có lãi.

Tám đồng nghiệp của Shockley trong công ty cuối cùng đã rời đi và lập doanh nghiệp riêng, Fairchild Semiconductor, công ty đã trở nên cực kỳ thành công với tư cách nhà sản xuất transistor và (về sau) chip mạch tích hợp.

Năm 2016, Fairchild được On Semiconductor mua lại với giá 2.4 tỉ đô la.

![](images/fig195.png)

*Hình 10-18. Phiên bản schematic của Hình 10-17.*

## Timer đơn giản nhất

Tôi đã hứa đưa vào một mạch timer chỉ dùng các linh kiện bạn đã học đến giờ, và giờ thì đây. Phiên bản lắp trên breadboard được cho trong Hình 10-17. Đặt các linh kiện cẩn thận, vì vài chiếc nằm rất sát nhau. Bắt đầu với switch hai vị trí (two-position) có actuator gạt về phía đáy board, rồi gạt nó lên. Sau khoảng một giây, LED sáng lên.

Chỉ một giây? Như vậy thì chẳng ra timer gì!

Đúng, nhưng tôi sẽ chỉ bạn cách làm cho nó điều chỉnh được. Trước tiên hãy xem nó hoạt động thế nào, và schematic trong Hình 10-18 là cách dễ nhất để tìm hiểu.

Cùng relay bạn đã dùng trong Thí nghiệm 7 được đấu sao cho nó bật một LED khi nhận nguồn qua coil. Vậy, để mạch này hoạt động, tôi chỉ cần một capacitor nạp dần lên từ 0VDC, và khi capacitor đạt điện áp đủ cao, nó kích hoạt relay. Đơn giản, phải không?

Ừm, không hẳn. Nếu tôi đấu capacitor trực tiếp với relay, capacitor sẽ tự xả qua coil relay cùng lúc nó đang nạp qua resistor, và nó sẽ không bao giờ đạt điện áp đủ cao để kích hoạt relay. Hãy nhớ, coil bên trong relay dẫn điện ngay cả trước khi nó di chuyển các tiếp điểm.

![](images/fig196.png)

*Hình 10-19. Các chân bên dưới trimmer của bạn phải nằm ở các vị trí đánh dấu bằng vòng tròn đỏ, hoặc các chân có nhãn B, hoặc các chân có nhãn C. Ba schematic biểu diễn mọi loại trimmer được cho ở bên phải, với giá trị điện trở tuỳ ý.*

Tôi không thể lấy nhiều dòng điện ra khỏi capacitor trong khi nó đang nạp. Vậy—có lẽ tôi cần một bộ khuếch đại dòng điện. Đó sẽ là transistor, phải không?

Khi switch bên trái trong Hình 10-18 được gạt lên, nó cấp điện cho capacitor qua resistor 1K. Capacitor cũng được đấu với base của transistor, nên base có cùng điện áp với capacitor.

Nguồn từ switch cũng được đặt vào collector của transistor, và dòng điện đi ra qua emitter tới coil relay. Transistor sẽ không bị quá tải, vì coil có một ít điện trở.

Capacitor nạp, transistor khuếch đại, output đi tới coil—và khi output từ transistor đạt khoảng 6V, relay bật LED. Với các giá trị tôi đã chọn, độ trễ tình cờ là khoảng 1 giây.

Giờ thì làm sao để mạch này hữu ích hơn? Tôi cần một linh kiện có điện trở thay đổi được, để điều chỉnh thời gian capacitor cần để đạt điện áp cần thiết. Đó sẽ là một *potentiometer*, và loại tôi cần sẽ cắm vào breadboard. Đó sẽ là một *trimmer*.

![](images/fig197.png)

*Hình 10-20. Bên trong mọi loại potentiometer. Tổng điện trở là R1 + R2.*

## Dùng trimmer

Nếu bạn lật ngược lại tận Hình 6-23, bạn sẽ thấy vài trimmer. Trong Hình 10-19 bạn sẽ thấy sơ đồ một trimmer nhìn từ trên xuống, với các vòng tròn hồng cho biết vị trí các chân bên dưới. Sẽ có ba chân, nhưng vị trí của chúng có thể khác nhau. Bạn có thể dùng trimmer có Chân A và hai chân có nhãn B, hoặc trimmer có Chân A và hai chân có nhãn C.

Khoảng cách giữa các chân là quan trọng, để trimmer cắm được vào breadboard. Có nhiều loại trimmer khác, nhưng nếu bạn tự mua, hãy xem thông số chính xác trong Phụ lục A.

Cũng trong Hình 10-19, tôi đã đưa vào ba phiên bản của ký hiệu schematic được dùng cho mọi loại trimmer hoặc potentiometer.

Hãy nhớ, trimmer là một potentiometer thu nhỏ. Tôi không đưa potentiometer cỡ đầy đủ (full-sized) nào vào ấn bản này của *Make: Electronics*, vì chúng không còn được dùng nhiều. Bạn có thể tra cứu chúng trên mạng nếu quan tâm.

Bên trong mọi potentiometer là một *track* (rãnh) tròn bằng hợp chất điện trở, và một *wiper* (con trượt) chạm vào nó, như trong Hình 10-20. Wiper có thể xoay quanh track, và khi nó xoay, điện trở giữa wiper và hai đầu track sẽ thay đổi. Nếu R1 là điện trở giữa wiper và đầu trái của track, và R2 là điện trở giữa wiper và đầu phải của track, potentiometer sẽ được bán với định mức R1 + R2.

![](images/fig198.png)

*Hình 10-21. Mạch timer có thêm một trimmer, nên giờ nó điều chỉnh được.*

Cho thí nghiệm timer, tôi đề nghị một trimmer 10K để bạn có thể đo bất kỳ khoảng thời gian nào tới 11 giây. Trimmer 25K có dùng được không nếu bạn muốn đo khoảng thời gian dài hơn? Có lẽ là được, nhưng khi capacitor nạp lâu hơn, nó cũng có nhiều thời gian hơn để dòng điện rò rỉ bên trong, và nó trở nên kém chính xác hơn.

Hình 10-21 cho thấy trimmer được thêm vào breadboard. Tôi đề nghị một trimmer có cặp chân ở vị trí C trong Hình 10-19, nhưng trimmer có chân ở vị trí B cũng dùng tốt như vậy, vì chúng vẫn nối với cùng các dải bên trong breadboard—miễn là Chân A được đặt như trong hình.

![](images/fig199.png)

*Hình 10-22. Schematic của mạch timer điều chỉnh được từ Hình 10-21.*

Hình 10-22 cho thấy phiên bản schematic của mạch. Bạn sẽ thấy tôi đã thêm trimmer vào resistor 1K, nên giờ điện trở giữa nguồn dương và base của transistor có thể thay đổi từ 1K đến 11K.

Nếu bạn muốn làm một phiên bản cố định của timer, tôi đề nghị bạn mua một potentiometer cỡ đầy đủ (full-size) và gắn nó vào một chiếc hộp nhỏ. Chạy nó bằng một AC adapter có output 9VDC, và thử nó với nhiều vị trí khác nhau của núm vặn mà bạn gắn trên trục potentiometer. Làm một mặt số bằng giấy hình bán nguyệt, và dùng đồng hồ hoặc ứng dụng chính xác để bấm giờ mỗi lần chạy. Cuối cùng bạn sẽ có một mặt số đánh dấu từ 1 đến 10 giây, hoặc có lẽ 1 đến 20 giây, hoặc—tôi không biết bạn có thể mở rộng dải đến đâu.
