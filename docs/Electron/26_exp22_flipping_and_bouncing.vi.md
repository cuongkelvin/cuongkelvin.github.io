# Thí nghiệm 22: Lật và nảy

Trong ba thí nghiệm, đến giờ, tôi đã dùng 555 timer ở chế độ bistable. Đã đến lúc làm việc với flip-flops “thực thụ”, kèm giải thích chúng hoạt động thế nào. Tôi cũng sẽ cho thấy cách chúng có thể xử lý hiện tượng mà tôi đã nhắc qua ở thí nghiệm trước: *contact bounce*.

Khi một switch được gạt từ vị trí này sang vị trí khác, các tiếp điểm của nó rung rất ngắn. Đây là hiện tượng “bounce” (nảy) mà tôi nói đến, và nó có thể là vấn đề trong các mạch mà linh kiện số phản hồi nhanh đến mức chúng hiểu mỗi rung động nhỏ xíu là một input riêng biệt. Ví dụ, nếu bạn nối một pushbutton vào input của chip counter, counter có thể ghi nhận mười xung input trở lên chỉ từ một lần ấn nút. Một mẫu switch bounce thực tế được cho trong Hình 22-1.

Có nhiều kỹ thuật để chống nảy (debounce) cho switch, nhưng dùng flip-flop có lẽ là cách nền tảng nhất.

![](images/fig409.png)

*Hình 22-1. Dao động do tiếp điểm rung tạo ra khi một switch đóng. (Lấy từ một datasheet của tập đoàn Maxim Integrated.)*

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9V (pin hoặc AC adapter).

- Chip 74HC02 quad 2-input NOR (1).

- Tuỳ chọn chip NAND quad 2-input 74HC00 (1).

- Slide switch SPDT (1).

- LED đỏ thông dụng (2).

- Resistor: 1K (2), 10K (2).

- Capacitor: 0.1µF (1), 0.47µF (1).

- Voltage regulator LM7805 (1).

Lắp các linh kiện trên breadboard, như trong Hình 22-2. 74HC02 là chip quad 2-input NOR, và nếu nhìn lại Hình 19-19, bạn sẽ thấy các cổng NOR bên trong nó bị lộn ngược (upside-down) so với các chip AND và OR bạn đã dùng. Bạn phải cẩn thận điều đó khi đi dây. Trong Hình 22-3, tôi đã vẽ chúng trong hình nhìn xuyên thấu x-ray của chip.

Khi bạn cấp nguồn, một trong các LED ở dưới cùng sẽ sáng. Khi bạn gạt switch double-throw sang vị trí ngược lại, LED kia sẽ sáng.

Điều này có vẻ không thú vị lắm, nhưng giờ hãy thử một điều có thể làm bạn ngạc nhiên. Rút switch ra khỏi board—và LED nào đang sáng vẫn giữ sáng. Cắm switch lại vào board, gạt nó sang vị trí ngược lại để làm sáng LED kia, và rút switch ra khỏi board lần nữa—và LED đó vẫn giữ sáng.

Đây là thông điệp rút ra (take-home):

- Một flip-flop chỉ cần một xung input ban đầu—ví dụ, từ một switch.

- Sau đó, nó tự chạy cho đến khi nhận một input khác.

## Chống nảy bằng NOR

Schematic ở dạng breadboard rất phức tạp khi bạn đang cố hiểu mạch này, nên tôi đã tạo một chuỗi bốn bước (four-step) đơn giản hoá trong hình 22-4 để cho thấy các NOR ảnh hưởng lẫn nhau thế nào. Để bạn ôn lại, tôi đã thêm một bảng chân trị trong Hình 22-5 cho thấy output logic từ một cổng NOR với mỗi tổ hợp input.

Trong Hình 22-4, Bước 1, switch đang cấp dòng điện dương vào phía left-hand của mạch, lấn át nguồn âm từ pulldown resistor, nên ta có thể chắc chắn rằng cổng NOR bên trái có một input logic dương. Vì bất kỳ input logic-high nào cũng sẽ làm NOR cho output logic-low (như trong bảng chân trị ở Hình 22-5), output âm vắt chéo sang NOR right-hand, để giờ nó có hai input âm, khiến nó cho output dương. Output này vắt chéo ngược lại cổng NOR left-hand. Vậy, trong cấu hình này mọi thứ đều ổn định.

![](images/fig410.png)

*Hình 22-2. Mạch flip-flop dùng cổng NOR lắp trên breadboard.*

Giờ đến phần thông minh. Ở Bước 2, giả sử bạn gạt switch sao cho nó không chạm vào tiếp điểm nào. Hoặc giả sử các tiếp điểm switch đang nảy, và không tiếp xúc tốt. Hoặc giả sử bạn ngắt hẳn switch. Không có nguồn dương từ switch, input left-hand của cổng NOR trái chuyển từ dương sang âm, do pulldown resistor. Nhưng input right-hand của cổng này vẫn dương, và chỉ một input dương là đủ để NOR giữ output âm, nên không có gì thay đổi. Nói cách khác, mạch đã “flop” (nằm yên) ở trạng thái này, bất kể switch có bị ngắt hay không.

(Dòng điện dương đến từ đâu, ở Bước 2? Từ nguồn bên ngoài cấp cho chip. Hãy nhớ, cổng logic luôn cần nguồn.)

![](images/fig411.png)

*Hình 22-3. Schematic của mạch flip-flop.*

![](images/fig412.png)

*Hình 22-4. Dùng hai NOR để làm một flip-flop.*

![](images/fig413.png)

*Hình 22-5. Nhắc lại bảng chân trị cho cổng NOR.*

Xét Bước 3 trong Hình 22-4, nếu switch gạt hẳn sang phải và cấp nguồn dương vào chân right-hand của cổng NOR phải, NOR đó nhận ra giờ nó có một input logic dương, nên nó đổi output logic thành âm. Output này đi sang cổng NOR kia, giờ có hai input âm, nên output của nó lên dương, và chạy ngược về NOR phải.

Bằng cách này, trạng thái output của hai cổng NOR đổi chỗ cho nhau. Chúng lật (flip), rồi nằm yên (flop) ở đó.

Điều gì sẽ xảy ra nếu bạn đặt input dương vào cả hai NOR cùng lúc? Cả hai output của chúng sẽ xuống low, điều này sẽ ngăn flip-flop thực hiện mục đích của nó, là lưu một output high.

Đây là lý do tôi vẽ mạch được kích bởi một switch double-throw. Ban đầu, một phía của mạch phải có trạng thái logic-high, còn phía kia phải logic-low.

Các cuốn sách nhập môn mà tôi từng thấy không nhấn mạnh việc cần switch double-throw. Khi tôi mới bắt đầu học điện tử, tôi phát điên khi cố hiểu làm sao hai NOR có thể chống nảy cho một pushbutton SPST đơn giản—cho đến khi cuối cùng tôi nhận ra rằng chúng không thể.

## Chống nảy bằng NAND

Các hình vẽ trong Hình 22-6 cho thấy một chuỗi sự kiện tương tự nhưng ngược lại nếu bạn dùng một switch cấp nguồn âm với hai cổng NAND. Để bạn ôn lại hành vi của NAND, tôi đưa bảng chân trị của nó vào Hình 22-7.

Nếu bạn muốn kiểm chứng chức năng của mạch NAND, bạn có thể dùng chip 74HC00, mà tôi đã đưa vào làm tuỳ chọn trong danh sách linh kiện cho thí nghiệm này. Tuy nhiên, hãy cẩn thận: các cổng bên trong chip NAND không cùng chiều như trong chip NOR. Hai chip không hoán đổi cho nhau được, nên bạn sẽ phải di chuyển vài dây trên breadboard.

![](images/fig414.png)

*Hình 22-6. Hai cổng NAND có thể được dùng làm flip-flop.*

![](images/fig415.png)

*Hình 22-7. Nhắc lại bảng chân trị cho cổng NAND.*

## Jamming và Clocking

Mạch NOR và mạch NAND là ví dụ về flip-flop *jam-type* (kiểu ép), được gọi như vậy vì vị trí của switch buộc nó phản hồi ngay lập tức, và ép nó vào trạng thái đó. Bạn có thể dùng mạch này bất cứ khi nào cần chống nảy cho một switch (miễn là switch double-throw).

Một phiên bản tinh vi hơn là *clocked flip-flop* (flip-flop có xung clock), đòi hỏi bạn đặt trạng thái của mỗi input trước rồi cấp một xung clock để flip-flop phản hồi. Xung phải sạch và chính xác, nghĩa là nếu bạn cấp nó từ một switch, switch phải được chống nảy—có lẽ bằng một flip-flop jam-type khác! Những cân nhắc kiểu này khiến tôi ngần ngại dùng clocked flip-flops trong cuốn sách này. Chúng thêm một tầng phức tạp mà tôi muốn tránh trong một tài liệu nhập môn. Nếu bạn muốn biết thêm về flip-flops, tôi khám phá chúng chi tiết hơn trong *Make: More Electronics*. Đó không phải là một chủ đề đơn giản.

Nếu bạn muốn chống nảy cho một nút hoặc switch single-throw thì sao? Chà, bạn gặp vấn đề rồi! Một giải pháp là mua một chip chuyên dụng (special-purpose) như 4490 “bounce eliminator” (bộ loại bỏ nảy), chứa mạch trễ số. Một part number cụ thể là MC14490 của On Semiconductor. Chip này chứa sáu mạch cho sáu input riêng biệt, mỗi mạch có một pull-up resistor bên trong. Tuy nhiên, nó tương đối đắt—hơn 10 lần giá của một 74HC02 chứa cổng NOR.

Dĩ nhiên, bạn luôn có thể dùng một 555 timer đấu dây ở chế độ flip-flop. Cách này chống nảy cho mọi loại input (từ pushbutton hay switch) vì bạn có thể bố trí nó với một pullup resistor trên Chân 2, và một điện áp âm do switch cấp. Con 555 phản hồi ngay xung nhọn điện áp đầu tiên, và bỏ qua mọi lần nảy có thể theo sau.

Giờ bạn có thể thấy tại sao tôi thích phương án này. Nó quá dễ.
