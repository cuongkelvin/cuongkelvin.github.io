# Thí nghiệm 9: Thời gian và capacitor

Thí nghiệm này sẽ minh họa mối quan hệ thú vị giữa capacitor và thời gian. Tôi cũng sẽ nói về cách capacitor có thể được dùng để làm phẳng dòng điện, và bạn sẽ thấy hiện tượng bí ẩn *capacitive coupling* (ghép điện dung).

**Bạn sẽ cần:**

- Pin 9V, phải tương đối mới (điện áp thực tế ít nhất 9.1V).

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, test lead và multimeter—như trước.

- Tactile switch (2).

- LED đỏ thông dụng (1).

- Resistor: 100 ohm (2), 470 ohm (1), 1K (2), 10K (2).

- Capacitor: 100µF, 1,000µF (mỗi loại 1).

## Bên trong capacitor

Trước tiên hãy đặt meter đo volt, kiểm tra điện áp của pin 9V, và ghi lại, vì tôi sẽ nhờ bạn tham chiếu lại nó sau. Với thí nghiệm này, điện áp pin của bạn phải từ 9.1V trở lên. Nếu không, bạn sẽ cần thay bằng một viên pin mới hơn.

Mạch trong Hình 8-15 cho bạn làm quen nhanh với hành vi của RC network, nhưng giờ tôi muốn bạn tìm hiểu chính xác cách capacitor nạp và xả. Việc này có nghĩa là dùng meter thay cho LED, nên bước đầu tiên là tháo LED và resistor mắc nối tiếp với nó ra. Mạch mới của bạn sẽ trông như Hình 9-1. Hãy để ý các điểm mới:

![](images/fig165.png)

*Hình 9-1. Một mạch để thấy việc nạp và xả của capacitor.*

- Nguồn điện áp dương phải từ 9.1V trở lên.

- Đã thêm một tactile switch thứ hai.

- Hai jumper vàng có đầu dưới được bẻ ra ngoài và để hở, để bạn có thể chạm meter probe vào chúng nhằm biết có bao nhiêu điện áp trên các bản cực của capacitor.

Tôi đã đặt nhãn cho các tactile switch là A và B và các resistor là R1 và R2, để có thể dễ dàng nhắc đến chúng. Đây là vài quy tắc chung về sơ đồ breadboard trong phần còn lại của cuốn sách:

- Bất cứ khi nào bạn thấy chữ trắng trong một hình oval tối, đây là nhãn mà tôi sẽ dùng để giải thích tôi đang nói đến linh kiện nào. Nhãn không liên quan gì đến giá trị của linh kiện (như resistor có bao nhiêu ohm).

- Giá trị của linh kiện sẽ luôn được thể hiện bằng chữ đen trên nền xanh nhạt, để phân biệt với nhãn. Ở phần sau của sách, khi có nhiều linh kiện hơn trên breadboard, tôi sẽ tóm tắt tất cả linh kiện ở cuối sơ đồ.

- Trong schematic, vốn đơn giản hơn về mặt hình ảnh, tôi sẽ dùng chữ thường cho nhãn và giá trị linh kiện.

Sẵn sàng thử chưa? Trước tiên hãy chạm hai đầu tự do của hai jumper vàng vào nhau để đảm bảo capacitor đã xả hoàn toàn. Rồi tách chúng ra và gắn meter probe vào chúng, dùng test lead kẹp cá sấu nếu có. Meter sẽ hiện 0V.

Bạn sẽ cần bấm giờ quá trình nạp, dùng một ứng dụng điện thoại hoặc đồng hồ có hiển thị giây. Bắt đầu bấm giờ khi bạn giữ Nút A. Capacitor mất bao lâu để đạt 9V?

Khi tôi làm thí nghiệm này, meter hiện 9V sau khoảng 3 giây.

Thay R1 bằng một resistor 10K. Xả capacitor bằng các jumper vàng, và lặp lại thí nghiệm.

- Capacitor có mất thời gian lâu gấp mười lần để đạt 9V khi bạn dùng resistor 10K thay cho resistor 1K không?

- Điện áp trên capacitor tăng với tốc độ đều, hay tăng nhanh ở đầu hơn so với về cuối?

- Nếu bạn chờ đủ lâu, capacitor có bao giờ đạt đúng điện áp pin thực tế mà bạn đã đo không?

- Khi bạn thả Nút A nhưng vẫn tiếp tục đo điện áp trên capacitor bằng meter, điện áp có giảm rất chậm không?

- Thay R2 bằng một resistor 10K. Khi bạn giữ Nút B, capacitor có xả với tốc độ giống như khi bạn nạp nó không?

Tôi sẽ chỉ bạn cách khảo sát tất cả những câu hỏi này.

## Điện áp, điện trở và capacitance

Hãy hình dung R1 như một vòi nước hạn chế dòng nước, và capacitor như một quả bóng bay mà bạn đang cố bơm đầy, như trong Hình 9-2. Nếu bạn vặn nhỏ vòi cho đến khi chỉ còn một dòng nhỏ chảy qua, việc này tương tự tăng điện trở trong mạch, và quả bóng sẽ mất nhiều thời gian hơn để đầy.

Ban đầu, áp suất trong ống lớn hơn áp suất bên trong quả bóng. Do đó, nước chảy vào quả bóng rất nhanh—nhưng khi quá trình này tiếp diễn, cao su của quả bóng giãn ra và áp suất bên trong nó tăng lên. Áp suất ngược (back-pressure) làm chậm dòng chảy từ vòi, và nước ngừng chảy khi áp suất bên trong bằng áp suất trong ống—miễn là quả bóng không nổ.

Tình hình bên trong capacitor cũng tương tự. Ban đầu, các electron ùa vào, nhưng khi điện áp tăng, những electron mới đến mất nhiều thời gian hơn để tìm chỗ nghỉ. Quá trình nạp ngày càng chậm, chậm hơn nữa. Thực ra, về lý thuyết, điện tích trên capacitor không bao giờ đạt hẳn đến điện áp đặt vào nó.

![](images/fig166.png)

*Hình 9-2. Nước chảy vào quả bóng bay có thể được so sánh với dòng điện chảy vào capacitor.*

## Hằng số thời gian

Tốc độ nạp của capacitor được đo bằng một con số gọi là *hằng số thời gian* (time constant). Định nghĩa rất đơn giản. Giả sử bạn có một capacitor F farad, được nạp qua một resistor R ohm. Khi đó hằng số thời gian, TC, được tính như sau:

```
TC = R * F
```

Mạch trong Hình 9-1 nạp một capacitor 1,000µF qua một resistor 1K. Tôi có thể đưa các giá trị này vào công thức time-constant—nhưng chỉ khi đổi đơn vị sang ohm và farad. Vâng, 1K là 1,000 ohm, và 1,000µF là 0.001 farad, nên khá dễ:

```
TC = 1,000 * 0.001 = 1
```

Đúng vậy, đơn giản như thế: Với resistor và capacitor bạn đã dùng, TC = 1.

![](images/fig167.png)

*Hình 9-3. Một người sành ăn đang đói nạp đầy bụng như thể nó là một capacitor.*

Nhưng điều này chính xác có nghĩa là gì? Có phải capacitor sẽ được nạp đầy trong 1 giây không? Không, như vậy thì quá dễ, và thí nghiệm của bạn đã cho thấy nó không diễn ra nhanh như vậy. Đây là định nghĩa của TC, hằng số thời gian:

- TC là số giây cần để capacitor đạt 63% điện áp được cấp cho nó (giả sử nó bắt đầu từ không volt).

Tại sao lại là 63%? Tại sao không phải 62%, hay 64%, hay 50%? Câu trả lời chi tiết cho câu hỏi đó hơi chuyên sâu. Tôi sẽ chỉ bạn nó hoạt động thế nào, nhưng nếu bạn muốn biết tại sao nó hoạt động như vậy, hãy tìm trên mạng

```
capacitor time constant
```

![](images/fig168.png)

*Hình 9-4. Hình dung capacitor như một bình trụ chứa chất lỏng.*

Hình 9-3 và 9-4 gợi ý hai cách hình dung điều này. Trong Hình 9-3, gã tham ăn đang định nhồi đầy bụng bằng bánh giống như một capacitor muốn tự nạp đầy electron.

Lúc đầu gã đói cồn cào, nên chuyển 63% chiếc bánh vào bụng trong 1 giây, đó là hằng số thời gian ăn bánh của gã. Ở miếng thứ hai, gã chậm lại một chút, vì giờ gã không còn đói lắm. Gã ăn 63% phần bánh còn lại, mất thêm 1 giây. Ở miếng thứ ba, gã lấy 63% phần vẫn còn lại, và vẫn nuốt trong một giây. Và cứ thế. Gã đang dần nhồi đầy bụng bằng bánh, nhưng gã không bao giờ ăn hết hẳn chiếc bánh, vì gã chỉ lấy 63% phần còn lại.

Trong Hình 9-4 tôi đã thể hiện capacitor theo cách khác, như thể nó là một bình trụ đang được đổ đầy chất lỏng màu hồng. Chiều cao của chất lỏng biểu diễn điện áp. Sau mỗi hằng số thời gian (bạn sẽ nhớ là 1 giây nếu ta có capacitor 1,000µF và resistor 1K), capacitor tích thêm 63% phần chênh lệch giữa điện tích nó đã có và điện áp được đặt vào.

Dù về lý thuyết quá trình nạp của capacitor có thể kéo dài mãi mãi, trong thế giới thực có một quy tắc kinh nghiệm chung:

- Sau 5 hằng số thời gian, điện tích gần 100 phần trăm đến mức ta có thể coi quá trình đã hoàn tất.

Nếu bạn thích xem nó dưới dạng đồ thị, Hình 9-5 cho thấy điện áp trên capacitor tăng theo thời gian. Tôi đã tính các điểm trên đồ thị bằng công thức TC.

![](images/fig169.png)

*Hình 9-5. Vẽ đồ thị điện tích trên capacitor dùng hằng số thời gian của nó.*

Tôi không mong ai nhớ chính xác capacitor có thể có bao nhiêu điện áp trên các bản cực khi đang nạp, nhưng bạn cần ghi nhớ những điểm sau:

- Nếu bạn giảm giá trị resistor hoặc kích thước capacitor, quá trình nạp nhanh hơn.

- Nếu bạn tăng giá trị resistor hoặc kích thước capacitor, quá trình nạp chậm hơn.

## Kiểm chứng hằng số thời gian

Bạn có thể tự kiểm tra xem các con số của tôi có đúng không. Đây luôn là một ý hay, và rất dễ.

Quay lại Hình 9-1. Dùng hai resistor 10K cho R1 và R2, để bạn có thời gian ghi chép trong quá trình nạp và xả.

Xả capacitor bằng cách chạm hai jumper vàng vào nhau, rồi bắt đầu bấm giờ quá trình nạp trong khi giữ Nút A. Ghi lại điện áp mỗi 10 giây cho đến khi hết 1 phút. Bạn sẽ làm dễ hơn nếu có một người bạn bấm giờ và báo cho bạn khi nào ghi từng giá trị.

Hãy nhớ, TC bằng giá trị capacitor nhân với giá trị resistor, tính bằng farad và ohm. Giờ bạn đang dùng resistor 10K thay cho resistor 1K, nên TC giờ lớn gấp 10 lần. Tuy nhiên, bạn chỉ ghi điện áp mỗi 10 giây, nên chuỗi số đọc của bạn vẫn sẽ trông giống chuỗi điện áp mà tôi đã vẽ đồ thị theo khoảng 1-second.

Bạn cũng có thể đo thời gian capacitor xả qua R2 trong khi bạn giữ Nút B. Nó sẽ bằng thời gian capacitor nạp qua Nút A.

Dĩ nhiên, không có gì trong điện tử là chính xác tuyệt đối, và đây là vài yếu tố khiến số đọc của bạn khác của tôi:

- Pin, resistor và capacitor của bạn có thể khác của tôi.

- Meter của bạn không chính xác tuyệt đối, và bạn sẽ mất vài micro giây để đọc nó.

- Capacitor bị rò rỉ, nên bạn mất một ít điện tích ngay cả khi đang nạp thêm điện tích.

- Meter của bạn có điện trở trong rất cao, nhưng vẫn lấy mất một chút điện tích từ capacitor. Đây là lý do số đọc của nó sẽ giảm rất chậm nếu bạn giữ nó nối với các jumper vàng trong khi không chạm vào nút nào.

Đến đây, tôi nghĩ bạn sẽ đồng ý với quy tắc chung này:

- Quá trình đo một giá trị luôn có xu hướng làm thay đổi chính giá trị bạn đang cố đo.

## Bạn có thể làm một timer không?

Đây là một ý tưởng: Thay vì dùng đồng hồ để biết thời gian nạp một capacitor, bạn có thể nạp một capacitor để đo thời gian. Khi capacitor đạt một điện áp nhất định, nó có thể bật một LED, bằng cách nào đó, và mạch sẽ hoạt động như một đồng hồ bấm giờ.

Bạn có nghĩ ra cách làm không? Bạn có thể cần thêm một linh kiện, mà tôi sẽ giới thiệu trong Thí nghiệm 10. Ở cuối thí nghiệm đó, tôi sẽ chỉ bạn một timer rất đơn giản.

Trong lúc đó, còn vài điều nữa bạn cần biết về capacitor. Chúng linh hoạt đến mức có thể làm thêm hai nhiệm vụ: Làm phẳng (smoothing) và ghép (coupling).

![](images/fig170.png)

*Hình 9-6. Minh họa việc làm phẳng.*

## Làm phẳng

Capacitor có thể được dùng để làm phẳng một tín hiệu, và mạch trong Hình 9-6 sẽ cho bạn một bản demo nhanh và đơn giản. Nguyên lý của nó tương tự mạch trong Hình 8-15, chỉ khác là resistor 1K bên trái đã được thay bằng một jumper xanh lá, capacitor giờ là 100µF thay vì 1,000µF, và hai jumper vàng đã được bỏ đi.

Gõ nút nhanh nhất có thể, và quan sát LED. Giờ hãy tháo capacitor ra, và lặp lại phép thử. Hãy để ý rằng khi có capacitor, nó làm mượt các chuyển đổi on-off của LED.

Schematic trong Hình 9-7 có thể làm rõ cách capacitor được dùng để thực hiện nhiệm vụ làm phẳng. Giả sử nguồn của bạn không phải 9V ổn định. Nó dao động thất thường, và “các linh kiện khác” trong schematic không thích điều đó. Nếu bạn thêm capacitor, nó hấp thụ từng đợt tăng vọt nhỏ, mà ta có thể gọi là *spike* (gai nhọn) trong nguồn. Rồi capacitor trả nó lại trước khi spike tiếp theo đến.

Các xung nhọn điện áp (voltage spike) cũng có thể được mô tả là *transient* (quá độ), vì chúng không kéo dài lâu.

Nếu bạn thay bằng một capacitor nhỏ hơn, nó sẽ có tác dụng làm phẳng ít hơn nhưng sẽ tích điện tích nhanh hơn. Có một nguyên lý cơ bản ở đây:

- Capacitor nhỏ hơn vẫn có thể làm phẳng những dao động dòng điện nhỏ hơn xảy ra ngắn hơn và nhanh hơn.

![](images/fig171.png)

*Hình 9-7. Cấu hình cơ bản cho một capacitor làm phẳng.*

Khả năng này có thể hữu ích nếu có nhiễu điện mà bạn muốn loại bỏ. Ví dụ, có thể bạn đang dùng một AC adapter, đôi khi gọi là “wall wart,” cắm vào ổ cắm AC trong nhà, để tạo điện áp DC cho một thiết bị như đèn bàn LED. Adapter có thể tạo ra dòng DC lộn xộn có spike. Như vậy đủ tốt cho một chiếc đèn, nhưng nếu bạn muốn dùng nó để cấp nguồn cho một mạch dùng chip silicon, bạn có thể thêm một capacitor làm phẳng để làm phẳng dòng điện.

Đây là một ứng dụng khác: Bằng cách chọn kích thước capacitor, bạn có thể làm nó nhạy với những tần số nhất định.

Điều này có thể hữu ích trong các mạch âm thanh. Hình 9-8, ở trang sau, cho thấy một sóng âm tưởng tượng trước và sau khi được một capacitor tưởng tượng làm sạch.

![](images/fig172.png)

*Hình 9-8. Trên: Một sóng âm tưởng tượng trước khi được capacitor làm phẳng. Dưới: Sau khi làm phẳng.*

## Capacitive coupling

Giờ tôi sẽ chỉ bạn một điều đặc biệt kỳ lạ mà capacitor có thể làm. Đó là một hiện tượng thường bị hiểu sai.

Tôi đã nói trong Thí nghiệm 8 rằng capacitor sẽ chặn dòng DC (giả sử bạn dùng nó đúng chiều, nếu nó có cực tính). Nhưng khả năng chặn này chỉ có tác dụng nếu điện áp ổn định. Những thay đổi đột ngột về điện áp sẽ tạo ấn tượng rằng dòng điện đang vụt thẳng qua.

Làm sao điều này có thể xảy ra? Lẽ ra phải là không thể. Rốt cuộc thì các bản cực bên trong capacitor không chạm nhau.

Tôi sẽ bàn câu hỏi “làm sao” ngay sau đây. Bước đầu tiên, như mọi khi, là tự mình xem chuyện gì xảy ra.

Hãy nhìn các linh kiện trên breadboard trong Hình 9-9. Lưu ý rằng tôi đã quay lại dùng capacitor 1,000µF. Nút dưới vẫn được dùng để xả capacitor, và nút trên nạp capacitor. Các resistor 100-ohm chỉ có mặt để bảo vệ pushbutton khỏi dòng điện quá lớn.

Đặc điểm quan trọng của mạch này là LED và resistor 1K mắc nối tiếp với nó đã được dời xuống để nối với bản cực dưới của capacitor, bản cực này không còn nối ground nữa. Hình 9-10 cho thấy mạch mới này dưới dạng schematic.

Bắt đầu bằng việc ấn nút dưới để đảm bảo cả hai bản cực của capacitor có cùng điện thế. Giờ thả nút dưới, và giữ nút trên. Bạn sẽ thấy LED loé sáng rồi từ từ mờ đi, trong khi bạn vẫn giữ ngón tay trên nút.

Thả nút trên ra và ấn lại. Lần này, không có gì xảy ra. Có vẻ capacitor phải bắt đầu với các bản cực ở mức không thì thí nghiệm mới hoạt động. Ấn nút dưới một lần nữa để xả capacitor, rồi ấn lại nút trên, và LED lại loé sáng.

![](images/fig173.png)

*Hình 9-9. Một mạch minh họa capacitive coupling.*

Dòng điện làm LED loé sáng đến từ đâu? Chỉ có một chỗ. Nó phải đi qua nút trên, và xuống qua capacitor—bằng cách nào đó.

Tôi đã thử việc này trong khi theo dõi bản cực trên và dưới của capacitor bằng một oscilloscope, thiết bị có thể hiển thị những thay đổi điện áp rất nhanh. Các đường cong trông giống những đường trong Hình 9-11. Tôi giữ ngón tay trên nút trên của mạch trong vài giây. Bản cực trên nạp rất nhanh, vì chỉ có một resistor 100-ohm điều tiết quá trình này. Nhưng một điện áp cũng xuất hiện trên bản cực dưới, gần như đồng thời, trước khi thoát dần qua LED.

![](images/fig174.png)

*Hình 9-10. Phiên bản schematic của mạch trong Hình 9-9.*

![](images/fig175.png)

*Hình 9-11. Điện tích tăng vọt khi một xung đi qua capacitor rồi tiêu tán qua một tải xuống negative ground.*

Trong hầu hết các tài liệu giáo dục, bạn sẽ thấy một câu kiểu như sau:

- Capacitor chặn DC nhưng cho AC (dòng điện xoay chiều) đi qua.

Mọi người đều đồng ý rằng điều này xảy ra, và bản demo nhỏ của tôi chứng minh rằng một xung nhanh quả thật đi qua được. Nếu bạn tạo ra một chuỗi xung nhanh, như trong một nguồn AC, tất cả chúng đều sẽ đi qua. Thực ra, nguyên lý này được dùng trong hàng tỉ, hoặc có lẽ hàng nghìn tỉ, thiết bị điện tử.

Vấn đề là, biết rằng nó xảy ra không giúp tôi hiểu nó xảy ra như thế nào.

Một nhà thực nghiệm nổi tiếng thời kỳ đầu tên là James Maxwell cảm thấy hiện tượng này lẽ ra không nên xảy ra, nhưng ông thấy rằng nó có xảy ra, nên ông đưa ra một lý thuyết để giải thích tại sao nó có thể xảy ra. Ông gọi xung đi qua capacitor là *dòng điện dịch* (displacement current). Nói cách khác, dòng điện được dịch chuyển từ phía này sang phía kia của capacitor.

Nếu bạn tìm đọc về dòng điện dịch, bạn có thể thấy những câu như sau:

“Ít chủ đề nào trong vật lý hiện đại gây ra nhiều nhầm lẫn và hiểu lầm như dòng điện dịch. Điều này một phần là do Maxwell đã dùng một biển các xoáy phân tử (molecular vortices) trong phép suy diễn của mình, trong khi sách giáo khoa hiện đại lại dựa trên cơ sở rằng dòng điện dịch có thể tồn tại trong không gian tự do.”

*Xoáy phân tử?*

Điều này hơi vượt quá giới hạn thông thường của một cuốn hướng dẫn điện tử nhập môn (intro-level), nhưng cuộc thảo luận nhanh chóng trở nên thách thức hơn nữa, đi vào những phương trình nghiêm túc. Có lẽ đây là lý do hầu hết các tác giả có xu hướng tránh khái niệm này. Nó hoàn toàn không đơn giản.

Tuy nhiên, tất cả những gì bạn thực sự cần biết có thể tóm tắt rất đơn giản. Dòng điện dịch có tồn tại! Một thay đổi đột ngột về điện áp trên một bản cực của capacitor cảm ứng ra một thay đổi điện áp bằng như vậy trên bản cực kia, như thể nó phản ứng theo vì đồng cảm.

Tiếp theo tôi sẽ gợi ý vài cách mà hiệu ứng này hữu ích.

## Coupling trong thực tế

Capacitive coupling có thể biến một xung dài thành một xung ngắn khi ai đó ấn một nút. Trong Hình 9-12, có một thiết bị cần được kích hoạt trong thời gian ngắn. Resistor 10K bên phải được gọi là *pulldown resistor*, giữ input của thiết bị ở khoảng 0V. Rồi ai đó giữ nút, và một xung dòng điện nhanh đi qua capacitor. Kết nối trực tiếp này nâng điện áp trên input của thiết bị lên trong một lúc, lấn át tác dụng của resistor 10K cho đến khi điện tích trên capacitor tắt dần và mạch trở về trạng thái ban đầu. Hãy để ý rằng người ấn nút có thể tiếp tục giữ nó, nhưng capacitor chỉ cho xung đầu tiên đó đi qua.

![](images/fig176.png)

*Hình 9-12. Dùng một coupling capacitor với một pulldown resistor để tạo input sạch.*

Độ dài của xung sẽ phụ thuộc vào kích thước capacitor bạn dùng. Một capacitor 0.1µF sẽ dùng được trong ứng dụng này. Resistor 10K bên trái, trong schematic, đảm bảo capacitor bắt đầu với điện tích bằng nhau trên các bản cực.

Khi bạn dùng capacitor theo cách này, nó được gọi là coupling capacitor, vì nó ghép (couple) một phần của mạch với một phần khác.

Có thể thiết bị cần input được thiết kế để nhận một xung âm thay vì xung dương. Trong trường hợp đó, bạn có thể đảo ngược nguồn. Pulldown resistor sẽ trở thành pullup resistor, và mạch sẽ lấn át điện áp dương trên input của thiết bị bằng một xung âm. Bạn sẽ thấy tôi dùng kỹ thuật này trong một số dự án của cuốn sách.

Đây là một ứng dụng phổ biến khác của coupling capacitor: Nó có thể nối một nguồn âm thanh với một amplifier. Trong hình 9-13, nguồn âm thanh dao động giữa 8V và 9V, và khoảng giữa 8V và 0V được gọi là *offset* trên 0V. Bạn muốn khuếch đại tín hiệu, nhưng nếu nối nó trực tiếp vào amplifier, bạn sẽ khuếch đại cả offset lẫn tín hiệu. Nếu amplifier của bạn nhân điện áp lên 10 lần, bạn sẽ có dải từ 80 đến 90 volt, không hữu ích gì.

![](images/fig177.png)

*Hình 9-13. Loại bỏ offset khỏi một tín hiệu âm thanh.*

Về nguyên lý, nếu bạn cho tín hiệu đi qua một capacitor có kích thước phù hợp, nó chặn offset và chỉ cho các biến thiên đi qua. Giờ nếu bạn khuếch đại chúng, và thêm vài linh kiện nữa, bạn có dải có lẽ từ 0 đến 9 volt.

## Tiếp theo: Linh kiện chủ động

Tôi đã đi vào rất nhiều chi tiết về capacitor, vì chúng rất quan trọng và linh hoạt. Tôi không mong bạn nhớ hết, nhưng bạn có thể quay lại phần này khi tôi bắt đầu áp dụng các khái niệm về sau.

Resistor và capacitor được gọi là *linh kiện thụ động* (passive components). Chúng không bật tắt thứ gì, không khuếch đại thứ gì, và hoạt động mà không cần nguồn riêng. Chúng chỉ biến đổi điện áp và dòng điện đi qua một mạch.

Giờ tôi sẽ giới thiệu *linh kiện chủ động* (active components), linh kiện đầu tiên và quan trọng nhất là transistor.
