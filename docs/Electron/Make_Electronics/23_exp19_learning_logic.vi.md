# Thí nghiệm 19: Học logic

Một counter như 4026B về mặt kỹ thuật là một *chip logic*. Nó chứa các *cổng logic* (logic gate) cho phép nó đếm. Mọi máy tính số đều dùng cổng logic cho các quá trình cơ bản của nó.

Vì logic nền tảng đến vậy, tôi sẽ đi sâu vào nó một cách chi tiết. Những từ thần kỳ AND, OR, NAND, NOR, XOR và XNOR sẽ mở ra cả một thế giới mới đầy hấp dẫn của kỹ thuật số.

Khi bạn làm việc với từng cổng logic riêng lẻ, chúng cực kỳ dễ hiểu. Khi bạn nối chuỗi chúng với nhau, chúng có thể gây bối rối. Với suy nghĩ đó, tôi sẽ bắt đầu bằng cách dùng từng cổng một. Nếu chúng có vẻ quá đơn giản, hãy kiên nhẫn: Tôi đảm bảo chúng sẽ trở nên phức tạp hơn.

Chương này chứa nhiều phần giải thích và tóm tắt dữ kiện. Tôi không mong bạn tiếp thu hết mọi chi tiết; ý tưởng là bạn quay lại đây bất cứ khi nào cần ôn lại. Bạn sẽ có thể lắp các dự án trong thí nghiệm 20 đến 23 mà không cần hiểu hoàn toàn về cổng logic, nhưng khi bạn muốn biết chúng hoạt động thế nào, hãy dùng chương này để tham khảo.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, test lead, multimeter.

- Nguồn 9VDC (pin hoặc AC adapter).

- Tactile switch (2).

- Chip 74HC32 quad 2-input OR (1).

- Chip 74HC08 quad 2-input AND (1).

- LED đỏ thông dụng (1).

- Voltage regulator LM7805 (1).

- Resistor: 1K (1), 10K (2).

- Capacitor: 0.1µF (1), 0.47µF (1).

## Regulator

Các chip số có part number bắt đầu bằng 74 đòi hỏi khắt khe hơn 555 timer hay counter 4026B mà bạn đã dùng đến giờ. Hầu hết cần đúng 5VDC, không có dao động hay “spike” nào trong dòng điện.

May mắn là việc này dễ và rẻ: Chỉ cần lắp breadboard với một voltage regulator LM7805. Khi bạn cấp cho nó một điện áp input từ 7.5VDC đến 12VDC, nó cho bạn output 5VDC hoàn toàn đáng tin cậy.

![](images/fig359.png)

*Hình 19-1. Voltage regulator LM7805.*

Regulator được cho trong Hình 19-1. Nó trông khá khác với các linh kiện khác bạn đã làm việc đến giờ, vì nó được thiết kế để chịu dòng điện tới 1.5A. Mặt lưng bằng nhôm của regulator hấp thụ nhiệt, và lỗ ở trên cho phép bạn bắt vít nó vào một heat sink lớn hơn. Với mục đích của chúng ta, điều này không quan trọng, vì các mạch logic mà tôi sẽ dùng regulator chỉ lấy rất ít dòng điện. Bạn có thể lắp nó đơn giản bằng cách ấn nó vào breadboard. Các chân dẹt hơi chặt, nhưng thuyết phục một chút, chúng sẽ vào.

Hình minh họa mà tôi sẽ dùng cho regulator trong sơ đồ breadboard được cho trong Hình 19- 2, phía trên một ký hiệu schematic. Trong các schematic bạn có thể thấy ở nơi khác, linh kiện này thường chỉ được biểu diễn là một hình chữ nhật có part number bên trong.

Tôi sẽ tiếp tục dùng nguồn 9VDC, để bạn không phải mua riêng bộ nguồn 5VDC. Do đó bạn nên đặt voltage regulator ở đầu breadboard, cùng với hai capacitor làm mượt bắt buộc. Output từ regulator khi đó sẽ đi tới các bus dương trên breadboard, như trong Hình 19-3. Một schematic minh họa cách sắp xếp này có trong Hình 19-4.

- Lưu ý rằng phía âm của nguồn 9V và chân âm của voltage regulator cùng dùng chung một bus âm.

Hãy cẩn thận không cấp 9V cho bất kỳ chip logic dòng 74xx nào bạn sẽ dùng. Chúng có thể không sống sót qua trải nghiệm này. Trong các sơ đồ breadboard, tôi sẽ vẽ voltage regulator ở bất cứ đâu cần đến. Trong schematic, tôi sẽ không vẽ regulator nhưng sẽ ghi nhãn bus với điện áp mà nó phải mang. Tôi cũng sẽ vẽ dây đỏ có chấm đen để nhắc bạn rằng chúng đang cấp 5V, không phải 9V.

![](images/fig360.png)

*Hình 19-2. Cách LM7805 sẽ được biểu diễn trong cuốn sách này.*

![](images/fig361.png)

*Hình 19-3. Cách đặt voltage regulator ở đầu breadboard. Đừng bỏ các capacitor làm mượt.*

- Trong schematic, dây đỏ có chấm đen đang cấp 5VDC.

## Cẩn thận: Input không phù hợp

**DC, không phải AC . Hãy nhớ rằng LM7805 là một bộ chuyển đổi DC-to-DC.**

Đừng nhầm nó với AC adapter, thiết bị dùng dòng điện xoay chiều từ ổ điện trong nhà. Đừng đặt AC vào input của voltage regulator.

**Dòng điện tối đa . LM7805 làm rất tốt việc**

giữ output ở một điện áp gần như không đổi, bất kể bạn lấy bao nhiêu dòng điện qua nó—miễn là bạn ở trong dải định mức của nó. Tôi đề nghị 1A là mức tối đa thực tế khi không có heat sink.

**Điện áp tối đa . Dù voltage regulator là một thiết bị**

solid-state, nó hoạt động hơi giống resistor ở chỗ nó toả nhiệt trong quá trình giảm điện áp. Bạn đặt điện áp càng cao vào regulator, và càng nhiều dòng điện đi qua nó, nó càng phải thải nhiều nhiệt. Đây là lý do tôi đề nghị input tối đa 12VDC.

**Điện áp tối thiểu . Như mọi thiết bị bán dẫn,**

regulator cấp một điện áp output thấp hơn điện áp input của nó. Đây là lý do tôi đề nghị điện áp input tối thiểu 7.5VDC.

Sau khi lắp voltage regulator, đặt meter đo volt DC và đo điện áp giữa các bus dương và âm trên breadboard, chỉ để chắc chắn. Lưu ý rằng hai capacitor làm mượt quan trọng để chặn dao động từ LM805 *(ghi chú: đúng là LM7805)*.

![](images/fig362.png)

*Hình 19-4. Phiên bản schematic của breadboard trong Hình 19-3. Dây đỏ có chấm đen nghĩa là “nguồn 5V.”*

![](images/fig363.png)

*Hình 19-5. Bản demo logic-chip đầu tiên của bạn.*

## Cổng logic đầu tiên của bạn

Giờ bạn đã có breadboard 5VDC sẵn sàng, hãy lấy vài tactile switch, hai resistor 10K, một LED và một resistor 1K, và đặt chúng quanh một chip logic 74HC08 như trong Hình 19-5.

Vì chip logic có khả năng cấp dòng điện hạn chế, tôi yêu cầu bạn dùng 1K làm giá trị resistor nối tiếp với LED, dù điện áp nguồn giờ chỉ 5VDC. LED sẽ mờ, nhưng bạn sẽ không gặp khó khăn gì để thấy nó. Trong Hình 19-6 cùng mạch đơn giản này được cho dưới dạng schematic.

Bạn có thể thấy nhiều chân của chip được nối trực tiếp với phía âm của nguồn. Đó là vì chúng là các chân input không dùng, vì những lý do tôi sẽ giải thích ngay sau đây.

Khi bạn nối nguồn, sẽ không có gì xảy ra. Ấn một trong các tactile switch, và—không có gì xảy ra. Ấn switch kia, và vẫn không có gì xảy ra. Giờ ấn cả hai switch cùng lúc, và LED sẽ sáng.

![](images/fig364.png)

*Hình 19-6. Phiên bản schematic của Hình 19-5.*

Chân 1 và 2 của 74HC08 là *logic input*. Các pulldown resistor 10K, ghi nhãn R1 và R2 trong schematic, giữ các chân logic ở trạng thái low cho đến khi các pushbutton đưa chúng lên trạng thái high, giống hệt như bạn đã quen với 555 timer. Tuy nhiên, trong trường hợp này, thuật ngữ hơi khác:

- Khi một input hoặc output gắn với chip logic 5V ở gần 0VDC, ta nói nó ở mức *logic-low*. Điều này có nghĩa là “dưới 1V,” ở thế hệ HC của chip 74xx.

- Khi một input hoặc output gắn với chip logic 5V ở gần 5VDC, ta nói nó ở mức *logic-high*. Điều này có nghĩa là “trên 3.5V,” ở thế hệ HC của chip 74xx.

Hai logic input đi tới một *cổng logic* bên trong 74HC08. Một cổng chỉ là một nhóm transistor xử lý input high hoặc low và cấp một output. Cổng cụ thể này là cổng AND, chỉ cấp output high qua Chân 3 khi Chân 1 AND Chân 2 ở mức high.

![](images/fig365.png)

*Hình 19-7. Một sơ đồ logic có một cổng AND.*

Gỡ 74HC08 ra khỏi board, cẩn thận đừng làm cong chân nào. Luồn một tuốc nơ vít mảnh xuống dưới nó trong rãnh ở giữa breadboard là một cách tốt để bẩy nó ra. Thay bằng một chip OR 74HC32, ở đúng vị trí mà 74HC08 đã đặt, với mọi linh kiện và jumper khác giữ nguyên. Giờ bạn sẽ thấy rằng nếu Chân 1 ở mức high, OR Chân 2 ở mức high, OR cả hai đều high, output sẽ high. 74HC32 chứa một cổng OR, như có lẽ bạn đã đoán.

Điều này có vẻ sơ đẳng, nhưng mọi phép toán tính toán số đều được thực hiện bằng cổng logic, và chỉ có bảy loại cổng. Bạn vừa quan sát hai loại hoạt động. Dù dĩ nhiên bạn có thể dùng các switch đơn giản, kiểu cũ (old-fashioned) để đạt cùng kết quả như trong thí nghiệm này, bạn sẽ thấy trong các thí nghiệm tiếp theo rằng cổng logic có thể làm được nhiều hơn thế.

## Ký hiệu logic

Cổng logic có thể được biểu diễn bằng các ký hiệu đặc biệt dùng trong một loại schematic gọi là *sơ đồ logic* (logic diagram). Sơ đồ logic cho mạch bạn vừa lắp, dùng cổng AND, được cho trong Hình 19-7.

Không có nguồn nào được vẽ cho cổng trong sơ đồ logic, nhưng thực ra chip chứa các cổng AND phải được cấp nguồn ở chân 7 (negative ground) và 14 (dương). Đây là cách mỗi logic output có thể cấp nhiều dòng điện hơn lượng mà các input của nó lấy vào.

![](images/fig366.png)

*Hình 19-8. Chức năng các chân của chip AND (trái) và chip OR (phải).*

- Bất cứ khi nào thấy ký hiệu một cổng logic, hãy nhớ rằng nó cần nguồn để hoạt động.

Chip 74HC08 chứa bốn cổng AND riêng biệt, mỗi cổng có hai input logic và một output. Nó được gọi là “quad 2-input AND chip.”

Các cổng AND được nối với các chân của chip như trong Hình 19-8, ở sơ đồ bên trái. Vì chỉ cần một cổng cho phép thử đơn giản bạn vừa làm, các chân input của các cổng không dùng đã được nối tắt với phía âm của nguồn, để ngăn chúng thả nổi. Input của loại chip này nhạy đến mức chúng có thể phản hồi với các trường điện từ lạc, và phải luôn được nối đất khi không dùng.

Hầu hết (không phải tất cả) các chip logic two-input trong dòng 74xx có pinout hoán đổi cho nhau được, như bạn vừa thấy.

Có lẽ bạn đang thắc mắc làm sao một thứ đơn giản như vậy lại hữu ích. Chà, chẳng bao lâu bạn sẽ thấy cổng logic có thể tạo một khoá số điện tử, hoặc một cặp xúc xắc điện tử, hoặc một phiên bản máy tính hoá của một chương trình đố vui trên TV nơi người chơi thi xem ai ấn nút trước. Nếu bạn tham vọng điên rồ, bạn có thể lắp cả một chiếc máy tính từ chip 74xx. Một người chơi nghiệp dư tên Bill Buzbee đã thực sự làm điều đó, như trong Hình 19-9.

Hoặc, nếu bạn đủ động lực, có lẽ bạn muốn lắp cả một trò chơi hai người (two-player) mô phỏng trận Antietam trong Nội chiến Mỹ. Một độc giả của tôi tên Jeff Palenik đã làm điều đó, và gửi cho tôi ảnh để chứng minh. Anh ấy dùng mười chín breadboard với nhiều chip logic và timer, và khá nhiều hookup wire, như bạn có thể thấy trong hình 19-10 và 19-11. Tôi đoán mạch có thể cần nhiều hơn một pin 9V.

![](images/fig367.png)

*Hình 19-9. Một bo mạch chủ máy tính tự lắp bằng tay (hand-built) từ chip 74xx. Nó hoạt động như trái tim của một web server.*

![](images/fig368.png)

*Hình 19-10. Mô phỏng Nội chiến của Jeff Palenik. Một bảng điều khiển khác ở phía đối diện, cho người chơi bên kia.*

## Nguồn gốc của logic

Khái niệm cổng logic bắt nguồn từ một số công trình lý thuyết của George Boole, một nhà toán học người Anh sinh năm 1815. Ông đã làm được điều mà ít người đủ may mắn hay đủ thông minh để làm: Ông phát minh ra một nhánh toán học hoàn toàn mới.

Thú vị là, nó không dựa trên con số. Boole có một trí óc logic không khoan nhượng, và ông muốn quy giản thế giới thành một chuỗi các mệnh đề đúng hoặc sai (true-or-false) có thể chồng lấn lên nhau theo những cách thú vị.

Biểu đồ Venn, do một người tên John Venn nghĩ ra khoảng năm 1880, có thể được dùng để minh họa một số quan hệ logic thuộc loại mà Boole đã mô tả. Hình 19-12 cho thấy một biểu đồ Venn đơn giản xác định thuộc tính của các sinh vật trên thế giới. Trong Hình 19-13 tôi đã thể hiện khái niệm này theo một cách khác, dùng thứ đôi khi được gọi là *bảng chân trị* (truth table), trong đó đỏ nghĩa là “đúng” và xanh dương nghĩa là “không đúng.” Bảng đặt hai câu hỏi: Sinh vật có sống trên cạn không, và nó có sống dưới nước không? Nếu câu trả lời cho cả hai câu hỏi là “đúng,” thì nó là loài lưỡng cư (phần chồng lấn của hai vòng tròn trong biểu đồ Venn thứ hai). Tôi gọi điều đó là A AND B.

Trong thí nghiệm bạn vừa làm với cổng AND, giả sử bạn ghi nhãn các switch là A và B. Output từ cổng AND sẽ giống hệt như trong bảng chân trị này.

Những ý tưởng đơn giản này có ảnh hưởng sâu rộng (far-reaching), nhưng trước tiên tôi phải kể nốt câu chuyện về George Boole. Chuyên luận của ông về logic được xuất bản năm 1854, rất lâu trước khi transistor hay thậm chí đèn chân không được phát minh. Thực ra, khi ông còn sống, công trình của ông dường như không có ứng dụng thực tế nào. Nhưng một người tên Claude Shannon đã phát hiện ra công trình này khi đang học tại MIT vào những năm 1930, và năm 1938 ông công bố một bài báo mô tả cách “phân tích Boolean” có thể được áp dụng cho các mạch dùng relay. Điều này có ứng dụng thực tế ngay lập tức, vì relay được dùng trong mạng điện thoại, vốn đang phát triển nhanh chóng.

![](images/fig369.png)

*Hình 19-11. Bên trong trò chơi mô phỏng. Vài breadboard hiện ra ở dưới cùng của bức ảnh.*

![](images/fig370.png)

*Hình 19-12. Hai lớp sinh vật chồng lấn nhau.*

Thời đó, hai khách hàng sống ở hai nhà riêng biệt ở vùng nông thôn có thể được yêu cầu dùng chung một đường dây điện thoại. Nếu người A muốn dùng đường dây, hoặc nếu người B muốn dùng nó, hoặc không ai muốn dùng, thì không sao. Nhưng nếu A AND B cùng muốn dùng nó, đó là một vấn đề. Một lần nữa bạn có thể thấy cùng mẫu logic, và khi các kỹ sư phải thiết kế các mạng xử lý hàng nghìn vấn đề kết nối, các mẫu này trở nên quan trọng.

Sau khi Shannon áp dụng logic Boolean vào hệ thống điện thoại, bước tiếp theo là nhận ra rằng nếu bạn dùng trạng thái “on” để biểu diễn chữ số 1 và trạng thái “off” để biểu diễn chữ số 0, bạn có thể xây dựng một hệ thống biết đếm. Và nếu nó biết đếm, nó có thể làm số học. Bảng chân trị trong Hình 19-14 cho thấy cách một phép AND có thể được dùng khi xử lý một phép cộng rất đơn giản.

Khi đèn chân không thay thế relay, những máy tính số thực dụng đầu tiên đã được chế tạo. Rồi transistor thay chỗ đèn chân không, và rồi chip mạch tích hợp thay thế transistor, dẫn đến những máy tính để bàn mà ngày nay chúng ta coi là đương nhiên. Nhưng sâu bên trong, ở những tầng thấp nhất của các thiết bị phức tạp đến khó tin này, chúng vẫn dùng logic Boolean.

![](images/fig371.png)

*Hình 19-13. Một bảng chân trị suy ra từ Hình 19-12.*

![](images/fig372.png)

*Hình 19-14. Một bảng chân trị có thể giúp cộng các số.*

## Cơ bản về cổng logic

Các thuật ngữ AND và OR mà bạn đã gặp đến giờ được gọi là *toán tử Boolean* (Boolean operator), và như tôi đã nhắc trước đây, có bảy toán tử quan trọng với chúng ta ở đây. Chúng là AND, OR, NAND, NOR, XOR, XNOR và NOT. Các ký hiệu logic biểu diễn chúng được cho trong Hình 19-15. Tên của chúng thường được viết bằng chữ in hoa.

![](images/fig373.png)

*Hình 19-15. Bảy toán tử logic dùng trong các thiết bị tính toán.*

Các cổng cơ bản có hai input và một output, ngoại trừ cổng NOT, chỉ có một input và một output, và thường được gọi là *inverter* (bộ đảo). Nếu nó có input high, nó cho output low, và nếu nó có input low, nó cho output high. Tôi sẽ không dùng nó ở đây.

Hãy để ý rằng các vòng tròn nhỏ ở dưới cùng của một số cổng đảo ngược output. (Các vòng tròn này được gọi là *bubble*.) Như vậy, output của cổng NAND là nghịch đảo của cổng AND.

“Nghịch đảo” nghĩa là gì? Điều này sẽ rõ ràng nếu bạn nhìn các bảng chân trị cho cổng logic mà tôi đã vẽ trong hình 19-16, 19-17 và 19-18. Trên mỗi dòng của mỗi bảng, hai input được cho ở bên trái, tiếp theo là một output ở bên phải, với đỏ nghĩa là trạng thái high-logic và xanh dương nghĩa là trạng thái low-logic. So sánh output của mỗi cặp cổng, và bạn sẽ thấy các output bị đảo ngược thế nào.

## TTL và CMOS

Hồi những năm 1960, các cổng logic đầu tiên được chế tạo bằng *Transistor-Transistor Logic*, viết tắt là *TTL*, nghĩa là chúng chứa các transistor bipolar nhỏ xíu. Có thể bạn còn nhớ rằng chip 555 là một thiết bị TTL.

Vì TTL tiêu thụ điện đáng kể, có động lực mạnh để dùng Complementary Metal Oxide Semiconductors thay thế, viết tắt là *CMOS.* Chúng dùng ít điện hơn nhiều—nhưng chậm hơn.

Trong một thời gian, mọi người phải chọn giữa hiệu năng cao và tiêu thụ điện cao của TTL, hoặc hiệu năng thấp hơn và tiêu thụ điện thấp của CMOS. Hai họ chip cạnh tranh trên cơ sở đó, và được nhận diện bằng part number bắt đầu bằng 74xx cho TTL và 4xxx cho CMOS.

![](images/fig374.png)

*Hình 19-16. Bảng chân trị cho các cổng logic AND và NAND.*

![](images/fig375.png)

*Hình 19-17. Bảng chân trị cho các cổng logic OR và NOR.*

![](images/fig376.png)

*Hình 19-18. Bảng chân trị cho các cổng logic XOR và XNOR.*

Cuối cùng, CMOS đã thắng cuộc. Khi các nâng cấp kỹ thuật cải thiện tốc độ của nó, các nhà sản xuất bắt đầu làm chip CMOS mô phỏng chip 74xx, và sao chép part number của chúng. Ngày nay, mọi chip trong họ 74xx đều có mạch CMOS bên trong.

Các phiên bản TTL nguyên bản nay đã lỗi thời, dù đôi khi bạn vẫn có thể tìm thấy một số chip 74LSxx được bán làm linh kiện thay thế (spare-part).

Các chip 4xxx cũ vẫn còn tồn tại, như 4026B mà bạn đã dùng trong Thí nghiệm 18. Trong một số ứng dụng, tốc độ tương đối chậm của chúng không quan trọng, và chúng có một ưu điểm độc đáo: Chúng có thể dùng dải điện áp rộng hơn nhiều so với chip 74xx. Trong cuốn sách này, tôi đã dùng một chip 4xxx vì nó có thể dùng chung nguồn 9VDC với vài 555 timer.

Đây là vài chi tiết cần nhớ:

- Họ 74xx đã trải qua nhiều thế hệ, nhưng các phiên bản HC là những phiên bản tôi chọn ở đây (như 74HC08 chứa các cổng AND) vì chúng rất phổ biến.

- Bạn vẫn có thể thấy các schematic chỉ định chip 74LSxx cũ. Bạn có thể dùng chip 74HCTxx để thay thế, vì chúng được thiết kế riêng để có cùng thông số kỹ thuật.

- Chip 4xxx vẫn còn, nhưng ở thời điểm này chúng đều có part number kết thúc bằng B. Các chip 4xxx khác nay đã lỗi thời và không nên được dùng.

- Ý nghĩa của “logic high” và “logic low” với chip 4xxx khác với chip 74xx, kể cả khi cả hai đều được cấp nguồn 5V. Thường thì đây không phải là một cân nhắc quan trọng.

Nếu bạn đi mua chip 74xx thế hệ HC, hãy thêm chữ HC khi tìm part number. Ví dụ, bạn sẽ tìm 74HC08, không phải 7408.

Tuy nhiên, có thể bạn để ý rằng trong các tài liệu tham khảo của tôi (như Hình 19-8), tôi đã liệt kê các số 74xx không có chữ cái nào, vì mọi thế hệ đều có cùng pinout.

Để biết thêm lời khuyên về ý nghĩa và cách hiểu part number 74xx, hãy lật lại Hình 15-3.

## Cổng ẩn, được tiết lộ

Để bạn tham khảo về sau, tôi đã chuẩn bị 14 sơ đồ cho thấy các cổng logic bên trong mọi chip logic through-hole phổ biến. Chúng được cho trong hình 19- 19 đến 19-25 ở các trang tiếp theo. Bạn chưa biết hầu hết các cổng này hoạt động thế nào, nhưng tôi quyết định đặt toàn bộ thông tin ở đây vào một chỗ.

Có thể bạn để ý rằng nhiều cổng logic có nhiều hơn hai input, dù các bảng chân trị tôi cho bạn xem trước đây là của cổng two-input. Bạn có thể hiểu điều này nếu quay lại hình 19-16 đến 19-18 và nghĩ về chúng như sau:

**Cổng AND: Output bình thường ở mức low.**

Nó chỉ lên high nếu *mọi* input đều high.

**Cổng NAND: Output bình thường ở mức high.**

Nó chỉ xuống low nếu *mọi* input đều high.

**Cổng OR: Output bình thường ở mức high.**

Nó chỉ xuống low nếu *mọi* input đều low.

**Cổng NOR: Output bình thường ở mức low.**

Nó chỉ lên high nếu *mọi* input đều low.

Trong các mô tả này, “mọi” nghĩa là “mọi input trong ví dụ cụ thể này của cổng.” Tối đa là tám.

Cổng XOR và XNOR thường không có loại nhiều hơn hai input, trừ khi được lập trình cho một ứng dụng cụ thể.

## Quy tắc nối chip logic

Chip logic 74xx dễ dùng đến kinh ngạc, vì bạn có thể nối chuỗi chúng với nhau mà không cần linh kiện bổ sung. Output từ một cổng AND có thể được đấu trực tiếp vào input của một cổng khác trong một chip 74xx khác, và mọi thứ sẽ cứ thế—hoạt động!

Dù vậy, có vài quy tắc cần nhớ.

**Được phép:**

- Bạn có thể nối bất kỳ input nào của bất kỳ cổng số nào trực tiếp với nguồn đã ổn áp, phía dương hoặc phía âm.

![](images/fig377.png)

*Hình 19-19. Cấu hình chuẩn hoá cho chip quad 2-input NAND và quad 2-input NOR trong họ 74xx.*

![](images/fig378.png)

*Hình 19-20. Cấu hình chuẩn hoá cho chip quad 2-input XOR và quad 2-input XNOR trong họ 74xx.*

![](images/fig379.png)

*Hình 19-21. Cấu hình chuẩn hoá cho chip triple 3-input AND và triple 3-input NAND trong họ 74xx.*

![](images/fig380.png)

*Hình 19-22. Cấu hình chuẩn hoá cho chip triple 3-input OR và triple 3-input NOR trong họ 74xx.*

![](images/fig381.png)

*Hình 19-23. Cấu hình chuẩn hoá cho chip dual 4-input AND và dual 4-input NAND trong họ 74xx.*

![](images/fig382.png)

*Hình 19-24. Cấu hình chuẩn hoá cho chip dual 4-input NOR và hex inverter trong họ 74xx.*

![](images/fig383.png)

*Hình 19-25. Cấu hình chuẩn hoá cho chip single 8-input NAND và single 8-input NOR/OR trong họ 74xx.*

- Output từ một cổng có thể được chia cho input của nhiều cổng khác (điều này được gọi là *fanout*). Tỉ lệ chính xác tuỳ thuộc chip, nhưng ở dòng 74HCxx, bạn luôn có thể cấp cho ít nhất mười input từ một logic output.

- Output từ chip logic có thể điều khiển Trigger Pin (Chân 2) của 555 timer, miễn là nguồn cho timer là 5VDC và dùng chung negative ground với chip logic.

- Các dải chấp nhận được cho input, và mức đảm bảo tối thiểu cho output, được cho trong Hình 19-26.

**Không được phép:**

- Không để input thả nổi! Trên chip logic CMOS, bạn phải luôn nối mọi chân input với một điện áp xác định. Các chân input của cổng không dùng trên chip nên được nối với negative ground.

- Mọi switch single-throw hoặc pushbutton nên được dùng với một pullup hoặc pull-down resistor, để khi các tiếp điểm mở, input vào chip không bị thả nổi.

- Đừng dùng nguồn chưa ổn áp, hoặc hơn năm volt, hoặc dưới năm volt, để cấp nguồn cho chip 74HCxx.

- Hãy cẩn thận khi dùng output từ chip logic 74HCxx để cấp nguồn cho LED. Nếu bạn lấy hơn 4mA từ chip, điều này có khả năng kéo điện áp output xuống. Do đó, nếu bạn cũng nối output với input của một chip thứ hai, điện áp có thể xuống dưới mức tối thiểu mà chip thứ hai cần để nhận biết nó là logic-high. Nói chung, cố đừng dùng một logic output để cấp nguồn cho LED *cùng lúc với* input của một chip logic khác. (Tôi đã vi phạm quy tắc này trong một mạch của cuốn sách này. Có lẽ bạn có thể tìm ra nó.)

![](images/fig384.png)

*Hình 19-26. Để tránh lỗi, hãy ở trong dải input khuyến nghị cho chip logic.*

- Một output logic-gate có thể source (cấp) dòng điện nếu nó ở logic-high, hoặc sink (hút) dòng điện nếu nó ở logic-low, nhưng chỉ khi bạn kiểm soát dòng điện. Đừng bao giờ nối output logic-gate trực tiếp với nguồn hoặc negative ground.

- Tránh nối chung output từ hai hay nhiều cổng logic với nhau.

Những điều nên và không nên làm là vậy. Giờ là lúc cho dự án logic-chip nghiêm túc đầu tiên của bạn.
