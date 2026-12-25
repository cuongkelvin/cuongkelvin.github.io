# Thí nghiệm 23: Xúc xắc xinh

Các mạch điện tử mô phỏng việc tung một hoặc hai con xúc xắc đã có từ hàng thập kỷ, nhưng tôi có một động cơ khác để đưa một mạch như vậy vào đây: Nó tạo cơ hội để giải thích mã nhị phân (binary code), ngôn ngữ chung của mọi thiết bị tính toán số.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9V (ưu tiên AC adapter, vì mạch này lấy nhiều dòng điện hơn mức pin có thể cấp lâu dài).

- 555 timer (1).

- Chip 74HC08 quad 2-input AND (1).

- Chip 74HC27 triple 3-input NOR (1).

- Chip 74HC32 quad 2-input OR (1).

- Counter nhị phân 74HC393 (1).

- Tactile switch (2).

- Resistor: 470 ohm (6), 1K (4), 10K (2), 100K (1).

- Capacitor: 0.01µF (2), 0.1µF (2), 0.47µF (1), 10µF (1), 100µF (1).

- Voltage regulator LM7805 (1).

- LED đỏ thông dụng, ưu tiên 3mm (14).

## Một counter nhị phân

Trái tim của mọi mạch xúc xắc điện tử là một loại chip counter nào đó. Thường đó là một *decade counter* với mười chân output “đã giải mã” được cấp điện lần lượt từng chân một, theo thứ tự. Một con xúc xắc chỉ có sáu mặt, nhưng nếu bạn nối chân thứ bảy của counter ngược về reset pin của nó, counter sẽ tự khởi động lại mỗi lần nó cố đếm vượt quá sáu. (Nhân tiện, “dice” thực ra là một từ số nhiều chỉ nên dùng cho hai con xúc xắc trở lên, còn “die” là từ số ít, dù thường người ta có thể không dùng như vậy.)

Tôi luôn thích làm khác đi, và tôi muốn giải thích mã nhị phân, nên tôi sẽ dùng một counter nhị phân trong mạch này. Chiếc tôi chọn là 74HC393. Pinout được cho trong Hình 23-1, nơi bạn sẽ thấy chip thực ra chứa hai counter. Tôi đã dùng tiền tố `1:` để nhận diện các tính năng của counter thứ nhất và `2:` để nhận diện counter thứ hai, dù tôi sẽ không dùng counter thứ hai cho đến khi thêm con xúc xắc thứ hai vào mạch, gần cuối dự án này.

## Thử counter

Chip này có vài chức năng rất đơn giản, mà bạn có thể quan sát nếu thử nó trên bàn (bench-test). Hình 23-2 cho thấy bố trí breadboard cho mục đích này, và Hình 23-3 cho thấy schematic tương đương.

- Hãy nhớ, đây là chip logic 5V. Đừng bỏ voltage regulator.

Capacitor và các resistor mà tôi chỉ định cho timer sẽ chạy ở khoảng 0.5Hz, để bạn có thể thấy mẫu output do timer tạo ra. Nếu quan sát kỹ, bạn sẽ thấy *điểm kết thúc* xung dương trên LED nối với timer là *điểm bắt đầu* mỗi xung trên LED ở góc bottom-right. Đó là vì chip counter là loại *falling-edge triggered* (kích theo sườn xuống), nghĩa là nó phản hồi khi một xung input logic-high giảm xuống trạng thái low.

Hãy để ý rằng tôi đã thêm một capacitor 0.1µF giữa nguồn và negative ground, ở gần Chân 8 của timer. Việc này để chặn những xung nhọn điện áp nhỏ mà timer có xu hướng tạo ra, vượt quá giới hạn 5V của chip 74xx và có thể rút ngắn tuổi thọ của chúng.

Đặt capacitor ở output của 555 timer, nếu đó là nơi có các xung nhọn điện áp, chẳng phải hợp lý hơn sao? Đúng, nhưng nếu bạn thử vậy, counter sẽ hoạt động thất thường, vì capacitor cũng sẽ làm mượt điểm kết thúc của mỗi xung. Hãy nhớ, counter này cần một sườn xuống để kích nó—nhưng khi bạn thêm capacitor vào output timer, sườn xuống biến thành một dốc thoai thoải mà counter có thể không nhận ra đúng. Đặt capacitor trên chân power-supply của timer, và nó làm mượt đợt tăng vọt dòng điện mà timer cố lấy để tạo spike ở output.

Nếu các kết nối của bạn đúng, bốn LED sẽ chạy qua các bước đánh số từ 0 đến 15 trong Hình 23-4 ở trang sau nữa, nơi vòng tròn đen cho biết LED không sáng, và vòng tròn đỏ cho biết nó sáng. Các số 1 và 0 được thêm vào vì trạng thái high thường được gán giá trị 1 còn trạng thái low có giá trị 0 khi chip số làm số học. Các số 1 và 0 này được gọi đúng tên là *binary digit* (chữ số nhị phân) (đó là nguồn gốc của chữ viết tắt *bit*).

Giờ tôi sẽ kể thêm cho bạn về số học nhị phân và thập phân. Bạn có thực sự cần biết điều này không? Có, nó hữu ích. Các chip như decoder, encoder, multiplexer và shift register dùng số học nhị phân, và chiếc máy tính tôi đang dùng để viết văn bản này cũng vậy.

![](images/fig416.png)

*Hình 23-1. Pinout của chip 74HC393. Tiền tố 1: nhận diện chức năng của counter thứ nhất trong chip, còn 2: nhận diện counter thứ hai.*

![](images/fig417.png)

*Hình 23-2. Bố trí breadboard để quan sát output và chức năng reset của counter nhị phân 74HC393.*

![](images/fig418.png)

*Hình 23-3. Schematic cho mạch thử counter.*

![](images/fig419.png)

*Hình 23-4. Toàn bộ chuỗi output từ một counter nhị phân four-bit, đọc từ trên xuống dưới.*

## Mã nhị phân

Hãy theo các bước từ trên xuống dưới trong Hình 23-4, và xem bạn có tìm ra quy luật không. Lúc đầu, output A chuyển từ `0` sang `1`, nhưng khi counter cần đi qua một chu kỳ nữa, nó gặp vấn đề, vì không có số 2 trong ký hiệu nhị phân. Ta chỉ có hai trạng thái điện: Low và high, biểu diễn 0 và 1. Vậy, khi counter bước qua dòng 1 của sơ đồ, nó dời `1` sang cột kế bên trái, và trở về `0`.

Quá trình này lặp lại vô hạn, và mọi cột đều đếm theo cùng một cách. Quy tắc có thể được phát biểu như sau:

Bắt đầu với `0`.

Cộng `1` vào `0` được `1`.

Nếu bạn cộng thêm một `1` nữa, dời nó sang trái và quay về `0`. Trong số học nhị phân, `01 + 01 = 10`.

Bạn có thể so sánh điều này với cách ta đếm trong số học thập phân: Khi bạn đang đếm lên và đạt đến `9`, và muốn cộng `1`, không có chữ số nào cao hơn `9`, nên bạn đặt một `1` vào vị trí kế bên trái, và chữ số ngoài cùng bên phải quay về `0`. Nói cách khác, trong cách đếm cơ số mười, `09 + 01 = 10`. Giá mà máy tính có mười trạng thái khác nhau, chúng có thể đếm theo hàng chục như chúng ta; nhưng chúng không được thiết kế như vậy.

Mỗi hàng bốn chữ số trong Hình 23-4 biểu diễn một *số nhị phân* four-bit. Số thập phân tương đương được ghi bằng chữ màu đen ở bên trái.

Điều gì xảy ra sau khi 74HC393 đạt `1111` nhị phân? Nó là counter four-bit, nên nó tự động quay vòng về `0000` và bắt đầu lại từ đầu.

LED ngoài cùng bên phải ở mỗi dòng biểu diễn *bit có trọng số thấp nhất* (least significant bit) của một số nhị phân four-bit. LED ngoài cùng bên trái hiển thị *bit có trọng số cao nhất* (most significant bit).

## Sườn lên, sườn xuống

Tôi đã nhắc rằng counter là loại falling-edge triggered: Nó đếm sang số tiếp theo khi điện áp trên Clock Pin của nó giảm từ logic-high xuống logic-low. (Trong Thí nghiệm 18, bạn đã dùng một counter loại rising-edge triggered. Loại bạn dùng tuỳ vào ứng dụng, và vào counter nào có sẵn.

Counter 74HC393 cũng có Reset Pin (giống chip 4026B từ Thí nghiệm 18).

- Một số datasheet mô tả reset pin là chân “master reset”, có thể được viết tắt là MR.

- Một số nhà sản xuất gọi chân “reset” là chân “clear”, có thể được viết tắt là CLR trên datasheet.

Dù được gọi là gì, reset pin luôn có cùng kết quả cuối cùng. Nó buộc mọi output của counter xuống low—trong trường hợp này nghĩa là `0000` nhị phân.

Reset pin cần một xung riêng. Nhưng nó có phải falling-edge triggered, như Clock Pin không? Hãy cùng tìm hiểu.

Trong Hình 23-3 bạn có thể thấy Chân 2 của counter, là Reset Pin, được giữ ở trạng thái low qua một pulldown resistor 10K. Nhưng cũng có một tactile switch có thể nối reset pin trực tiếp với bus dương. Việc này lấn át resistor 10K, và buộc reset pin lên high.

Ngay khi bạn ấn tactile switch, mọi LED tắt, và chúng giữ tắt cho đến khi bạn thả tactile switch. Chức năng reset của 74HC393 được kích và giữ bởi một sườn lên dẫn đến trạng thái high.

## Modulus

Tắt nguồn, và tôi sẽ chỉ bạn cách làm 74HC393 đếm đến một số thấp hơn. Tôi có cảm giác rằng điều này sẽ hữu ích trong một chương trình mô phỏng xúc xắc.

Trước tiên, ngắt pullup resistor và tactile switch khỏi Reset Pin (là Chân 2 của counter).

Giờ thay bằng một dây như trong Hình 23-5, nơi jumper xanh lá nối chân 2 và 6 của counter. Hình 23-6 cho thấy cùng sửa đổi này trên schematic.

Chạy lại counter. Nó đếm từ `0000` lên `0111`, như trước. Output nhị phân ngay sau đó lẽ ra là `1000`, nhưng ngay khi chữ số thứ tư chuyển từ `0` sang `1`, trạng thái high được reset pin cảm nhận, buộc counter quay về `0000`.

Bạn có thấy LED ngoài cùng bên trái nháy lên trước khi counter reset không? Tôi nghi ngờ điều đó, vì counter phản hồi trong chưa đến một phần triệu giây.

Vì đếm từ `0000` đến `0111` nhị phân tương đương với đếm từ `0` đến `7` thập phân (tức là, qua tám bước), giờ ta có một counter *divide-by-eight* (chia tám). Trước đó, nó là counter *divide-by-16*. Hãy nhớ, counter bắt đầu từ `0`, nên nếu nó quay vòng sau khi đạt `7` thập phân, nó lặp lại sau mỗi 8 trạng thái.

![](images/fig420.png)

*Hình 23-5. Jumper xanh lá đã được thêm. Pulldown resistor và pushbutton đã được gỡ bỏ.*

Giả sử bạn dời đầu dưới của jumper reset từ chữ số thứ tư sang chữ số thứ ba. Giờ bạn sẽ có một counter *divide-by-4*.

- Bạn có thể dễ dàng đấu dây hầu như bất kỳ counter nhị phân four-bit nào để nó reset sau hai, bốn hoặc tám xung.

Số xung cao nhất mà một counter đạt được trước khi lặp lại được gọi là *modulus*, thường viết tắt là “mod.” Một counter mod-eight lặp lại sau tám xung.

## Chuyển sang Modulus 6

Đến đây vẫn ổn, nhưng cho một mô phỏng xúc xắc, chẳng phải counter này sẽ hữu ích hơn nếu nó đếm được đến sáu thay vì tám sao?

Đúng, chắc chắn rồi, nhưng tôi phải cho bạn thấy sửa đổi đơn giản trước khi có thể đến sửa đổi phức tạp hơn sẽ làm nó đếm đến sáu.

Trong mã nhị phân, sáu output đầu tiên sẽ trông như thế này: `000`, `001`, `010`, `011`, `100`, `101`. (Tôi có thể bỏ qua bit có trọng số cao nhất, ở cột D, vì tôi không cần nó cho chỉ sáu trạng thái.) Tôi cần làm counter reset sau output `5` thập phân, tức `101` nhị phân.

(Sẽ tiện hơn trong dự án này nếu counter bắt đầu từ `1` thay vì `0`, nhưng nó không làm vậy.)

![](images/fig421.png)

*Hình 23-6. Cùng sửa đổi đó được thể hiện trên schematic.*

Output tiếp theo sau `101` nhị phân là gì? Câu trả lời là `110` nhị phân.

Có điều gì đặc biệt ở `110`, điều chưa từng xuất hiện trước đó trong chuỗi đếm không? Xem Hình 23-4 và bạn sẽ thấy `0110` là số đầu tiên trong chuỗi mà Output C chứa `1` và Output B chứa `1`.

Làm sao ta có thể bảo counter, “Khi bạn có `1` từ Output C, và `1` từ Output B, hãy reset về `0000`?” Chữ “và” (and) trong câu vừa rồi hẳn đã gợi ý cho bạn. Cổng AND có output high khi, và chỉ khi, hai input của nó đều high. Đây chính là thứ tôi cần.

Tôi có thể thả ngay một chip AND vào không? Hoàn toàn được! Mọi thành viên của họ chip 74HCxx đều được thiết kế để giao tiếp với nhau. Đây là niềm vui lớn khi lắp mạch logic: Bạn không cần nhiều linh kiện khác.

Trong Hình 23-7 bạn sẽ thấy khái niệm thêm một cổng AND. Để làm việc này trên breadboard, bạn sẽ phải thêm một 74HC08, chip mà có thể bạn nhớ đã dùng trước đây. Nó chứa bốn cổng AND, trong đó chỉ cần một cổng— dù thực ra tôi sẽ dùng thêm một cổng nữa khi đến phần thêm con xúc xắc thứ hai vào dự án.

Trong khi đó, xin hãy nhớ thông điệp rút ra (take-home) này:

- Bạn có thể dùng (các) chip logic cùng với một counter để thay đổi modulus của counter bằng cách tìm một mẫu đặc biệt trong các trạng thái output, và hồi tiếp một tín hiệu về reset pin.

## Không phải màn hình 7-Segment

Cho phần hiển thị xúc xắc, tôi có thể chỉ dùng một chữ số 7-segment đếm từ `1` đến `6`—nhưng tôi không muốn làm vậy, vì nó không hấp dẫn về mặt thị giác. Tôi thích dùng bảy LED mô phỏng mẫu chấm trên một con xúc xắc thật, theo thứ tự như trong Hình 23-8.

Giờ đến câu hỏi lớn: Có cách nào dễ để chuyển output nhị phân từ counter thành việc làm sáng các LED theo những mẫu đó không?

Chà, tôi không biết chính xác nó dễ đến đâu, nhưng hẳn phải có một cách, dùng chip logic, và Hình 23-9 gợi ý một phần câu trả lời. Bên trái là chuỗi trạng thái trên các output A, B và C khi chip đếm lên từ `000` đến `101`. Bên phải là chuỗi mẫu chấm trên một con xúc xắc.

![](images/fig422.png)

*Hình 23-7. Một cổng AND ở vị trí này sẽ làm counter quay vòng qua sáu trạng thái output thay vì 16 như thường lệ.*

![](images/fig423.png)

*Hình 23-8. Chuỗi mẫu chấm cần được tái tạo bằng LED.*

![](images/fig424.png)

*Hình 23-9. Tìm cách chuyển output của counter thành các chấm trên xúc xắc.*

Điều đầu tiên có thể bạn để ý là nếu bạn điều khiển LED ở giữa từ Output A, chuỗi khớp chính xác.

Giờ hãy xem hai LED chéo. Nếu bạn điều khiển chúng từ Output B, mẫu đó cũng khớp—ngoại trừ `000`, đó là một vấn đề. Tôi sẽ nói đến điều đó ngay sau đây.

Giờ giả sử bạn có thể điều khiển hai LED đặt chéo còn lại từ Output C, và bạn có thể làm Output C điều khiển cả hai LED chéo đầu tiên. Việc đó giải quyết các mẫu chấm (spot-patterns) bốn và năm.

Còn mẫu chấm cho số sáu thì sao? Counter luôn bắt đầu từ `000`, nên tôi phải chuyển nó thành sáu LED bằng cách nào đó. Đó là một trường hợp đặc biệt sẽ cần logic đặc biệt. Điều này phiền, nhưng không có cách nào tránh được. Cuối cùng tôi sẽ dùng một cổng NOR 3-input để xử lý việc đó.

Hình 23-10 cho thấy sơ đồ logic hoàn chỉnh. Tôi sẽ đi qua nó từ trên xuống dưới.

Output A từ counter chỉ đơn giản được nối với chấm giữa của xúc xắc. Dễ.

Output B đi qua OR2 để làm sáng hai chấm chéo, và các LED đó được mắc nối tiếp. Thật sao? Bạn có thể mắc LED nối tiếp à? Có, nếu bạn điều chỉnh resistor cho chúng phù hợp. Thực ra, chúng hiệu quả hơn theo cách đó, vì một resistor có giá trị thấp hơn (lower-value) là đủ.

Nhưng tại sao lại có OR2 ở đó?

Vì hai chấm chéo được làm sáng bởi Output B OR bởi Output C.

Ừm—được—nhưng tại sao Output C lại nối qua một OR khác, tên OR1? Vì cả bốn chấm góc trên màn hình có thể được bật bởi Output C, OR, trong trường hợp đặc biệt, khi counter đang bắt đầu từ `000` và cần hiển thị sáu chấm.

Cổng NOR 3-input chặn output `000` từ counter, làm sáng hai LED ở giữa, và cũng bảo OR1 làm sáng hai LED chéo. Rồi OR1 bảo OR2 làm sáng cả hai LED chéo còn lại, nên tôi có mẫu cho sáu chấm.

Phòng khi điều này chưa hoàn toàn rõ ràng, tôi đã tạo một chuỗi ảnh chụp nhanh cho thấy các trạng thái high và low trong mạch khi counter tăng từ `000` đến `101`. Xem hình 23-11, 23-12 và 23-13.

![](images/fig425.png)

*Hình 23-10. Sơ đồ logic cho thấy cách output của counter có thể được chuyển thành mẫu chấm cho xúc xắc.*

![](images/fig426.png)

*Hình 23-11. Output 000 và 001 của counter được chuyển thành chấm.*

Khi người ta hỏi tôi cách tốt nhất để tìm ra một mẫu cổng logic giải quyết một bài toán, tôi chưa bao giờ biết chắc nên nói gì. Với tôi, có một phần thử và sai, và một vài phỏng đoán trực giác. Tôi thử một thứ, lần theo mọi trạng thái logic khác nhau, rồi thử thứ khác, và sớm muộn gì tôi cũng có thứ làm đúng điều tôi muốn.

Tôi biết có những phương pháp hình thức để tạo sơ đồ logic, nhưng theo kinh nghiệm của tôi, kết quả có xu hướng dùng nhiều cổng hơn và kém hiệu quả hơn. Do đó, tôi giữ cách tiếp cận trực giác của mình. Tôi rất tiếc không thể đưa ra lời khuyên tốt hơn trong lĩnh vực này.

## Con xúc xắc thứ hai

Tôi sẽ cung cấp một schematic để mô phỏng hai con xúc xắc, vì các chip tạo phần hiển thị cho một con xúc xắc chứa đủ cổng AND, OR và NOR dư để xử lý hai con— và như tôi đã nhắc, 74HC393 chứa hai counter. Tất cả những gì bạn cần cho con xúc xắc thứ hai là bảy LED bổ sung và nhiều hookup wire thêm. Mạch lắp trên breadboard được cho trong Hình 23-14, và schematic trong Hình 23-15, ở trang sau nữa.

Lưu ý rằng bạn không thể dùng đúng bố trí linh kiện như trong Hình 23-2; có hai pushbutton mới, các linh kiện định thời có giá trị khác, và các chân của 74HC393 được nối khác đi. Bạn nên lắp mạch trong Hình 23-14 từ đầu.

![](images/fig427.png)

*Hình 23-12. Output 002 và 003 của counter được chuyển thành chấm.*

Đây là mạch phức tạp nhất trong cuốn sách, một phần vì xếp 14 LED lên breadboard là một thử thách. Tôi đề nghị bạn dùng LED 3mm thay vì loại 5mm mà tôi đã minh họa trong hầu hết các dự án, nhưng ngay cả chúng cũng sẽ khá chật chội.

Bạn sẽ phải cực kỳ cẩn thận để đặt LED đúng. Hãy nhớ, ba cặp LED trong mỗi con xúc xắc được mắc nối tiếp, nên dòng điện phải đi theo một đường zig-zag ngang qua breadboard. Có thể bạn sẽ thấy làm việc theo schematic dễ hơn khi lắp mạch này. Dù thế nào, tôi rất khuyên bạn scan hoặc chụp ảnh các sơ đồ của tôi và in chúng ở cỡ lớn hơn, nếu có thể.

Lý tưởng nhất là dòng điện từ mỗi chân logic cấp cho LED không nên vượt quá 5mA, và bạn nên dùng meter để kiểm tra điều này. Giá trị tối ưu của các resistor nối tiếp có thể thay đổi tuỳ vào LED bạn dùng. Tôi thấy rằng với mỗi cặp LED mắc nối tiếp, một resistor 470-ohm giảm dòng điện xuống hơn 2mA một chút. Bạn có thể thử resistor 330-ohm để gần hơn với giá trị lý tưởng 5mA của tôi. Với LED ở giữa, không mắc nối tiếp với LED nào khác, một resistor 1K giữ dòng điện quanh mức 3mA. Dù đây là những giá trị thấp, tôi thấy các LED sáng ở mức chấp nhận được.

![](images/fig428.png)

*Hình 23-13. Output 004 và 005 của counter được chuyển thành chấm.*

Tôi đã ghi nhãn ba output nhị phân từ mỗi bên của 74HC393 là A, B và C để giúp bạn so sánh mạch với sơ đồ logic trong Hình 23-10.

## Tính ngẫu nhiên

Giờ, nó hoạt động thế nào?

Khía cạnh thiết yếu nhất của một mạch mô phỏng xúc xắc là nó phải tạo ra kết quả ngẫu nhiên. Phương pháp thông thường để đạt điều này là chạy một counter rất nhanh, và cho phép người chơi dừng việc đếm vào một thời điểm tuỳ ý. Đó chính xác là cách mạch này hoạt động.

Pushbutton right-hand khởi động timer, timer chạy rất nhanh. Bạn sẽ thấy các LED sáng mờ, vì chúng nháy nhanh hơn nhiều so với ngưỡng lưu ảnh. Khi bạn thả pushbutton, timer dừng và counter hiển thị một bộ giá trị xúc xắc sẽ ngẫu nhiên—miễn là mỗi tổ hợp trong 36 tổ hợp khả dĩ được tạo ra trong khoảng thời gian bằng nhau.

![](images/fig429.png)

*Hình 23-14 (phải). Bố trí breadboard hoàn chỉnh cho Xúc xắc xinh. Các LED có cỡ 3mm, để vừa không gian hạn chế ở dưới cùng của board. Giá trị resistor có thể được tinh chỉnh (fine-tuned) để cân bằng cường độ sáng của các LED ở giữa với các cặp mắc nối tiếp.*

Một cách để đạt điều này lẽ ra là thêm một timer thứ hai và chạy riêng hai counter trong counter 74HC393. Tôi chọn không làm vậy, vì hai lý do: Thứ nhất, tôi không có chỗ cho 555 timer thứ hai, và thứ hai, tôi lo rằng hai counter sẽ lệch pha qua lại, chọn một số tổ hợp xúc xắc thường xuyên hơn những tổ hợp khác.

Tôi chọn cho một counter kích counter kia. Đây là cách nó hoạt động:

Counter thứ nhất tạo một chuỗi sáu số nhị phân từ `000` đến `101`, dùng phương pháp tôi đã giải thích trước đây. Khi nó đạt `110`—chỉ trong một khoảnh khắc—Output B và Output C chia sẻ trạng thái high của chúng với Chân 1 và Chân 2 của chip 74HC08, chip chứa cổng AND. Khi Chân 1 AND Chân 2 ở mức high, 74HC08 cấp output high trên Chân 3. Bạn có thể thấy một jumper xanh lá trong sơ đồ breadboard nối chân đó ngược về Chân 2 của counter, là Reset Pin. Việc này làm counter quay từ `110` về `000`.

Sự chuyển trạng thái này khiến Output C của counter chuyển từ high xuống low, và output này được nối với Chân 13. Bạn có thể thấy nó là một jumper vàng chạy vòng quanh đỉnh chip trong Hình 23-14. Chân 13 là Clock Pin cho counter thứ hai, và bằng cách này, sự chuyển high-low trên Output C ở counter thứ nhất cấp xung clock cho counter thứ hai, làm nó tiến từ một số nhị phân sang số kế tiếp. Nói cách khác, mỗi khi counter thứ nhất hoàn tất chuỗi sáu giá trị xúc xắc, nó kích counter thứ hai tiến sang giá trị kế tiếp.

![](images/fig430.png)

*Hình 23-15 (trái). Schematic hoàn chỉnh cho trò chơi Xúc xắc xinh. LED được biểu diễn bằng vòng tròn đỏ để vừa không gian có sẵn.*

![](images/fig431.png)

*Hình 23-16 (trên). Danh sách linh kiện đầy đủ.*

Khi counter thứ hai đạt output `110`, điều này được cảm nhận ở một cổng AND khác, qua chân 12 và 13 của chip 74HC08. Output từ cổng AND đó đi từ Chân 11 của 74HC08 tới Chân 12 của 74HC393, reset counter thứ hai về `000`.

Bằng cách này, cặp counter chạy qua toàn bộ 36 tổ hợp xúc xắc, và hẳn sẽ dành thời gian bằng nhau cho mỗi tổ hợp.

Phòng khi có ai nghi ngờ hệ thống này, tôi đã nhét thêm một nút và một capacitor, ngay ở đầu mạch. Nếu bạn giữ nút này trong khi đồng thời giữ nút right-hand, bạn sẽ thấy các mẫu xúc xắc đếm với tốc độ khoảng một mẫu mỗi giây, để chuỗi trở nên rõ ràng. Nút thứ hai chỉ đơn giản thêm một capacitor 100µF vào mạch định thời của 555 timer. Khi bạn không ấn nút này, timer chạy ở khoảng 5kHz.

Nếu bạn thực sự muốn chắc chắn rằng mọi số đều có trọng số như nhau trong cách sắp xếp này, cách duy nhất để biết là dùng nó lặp đi lặp lại và ghi lại mỗi số xuất hiện bao nhiêu lần. Có thể bạn cần chạy nó khoảng 1,000 lần để có một kiểm chứng tử tế. Tất cả những gì tôi có thể nói là, kết quả thực sự *lẽ ra phải* ngẫu nhiên.

## Cải tiến

Mạch có thể đơn giản hơn không? Như tôi đã nhắc ở đầu, một decade counter sẽ cho phép logic đơn giản hơn counter nhị phân. Bạn sẽ không cần cổng AND để làm nó đếm với modulus sáu, vì chỉ cần nối chân output thứ bảy trên decade counter ngược về reset.

Tuy nhiên, nếu bạn muốn chạy hai con xúc xắc, bạn sẽ cần hai decade counter, và hai chip để xử lý logic cho hai phần hiển thị. Để thấy tại sao, hãy tìm trên mạng

```
electronic dice schematic
```

và tôi nghĩ bạn sẽ thấy rằng ngay khi có hai con xúc xắc, mạch của tôi không phức tạp hơn các mạch khác không dựa vào counter nhị phân.

Khỏi phải nói, tôi luôn sẵn lòng được chứng minh là sai, và nếu bạn nghĩ ra một mạch xúc xắc gọn gàng của riêng mình, tôi rất muốn được xem.

## Vấn đề chạy chậm dần

Trong ấn bản đầu tiên của *Make: Electronics*, tôi đã đưa vào một tính năng bổ sung trong mạch Xúc xắc xinh. Khi bạn nhấc ngón tay khỏi nút “run”, các mẫu xúc xắc dần chậm lại trước khi dừng. Điều này làm tăng sự hồi hộp khi chờ xem số cuối cùng sẽ là gì.

Tôi đã kích hoạt tính năng này bằng cách tách nguồn cho 555 timer. Timer “luôn bật” nhưng điện áp tới mạng RC của nó bị ngắt khi người chơi ngừng ấn nút “run”. Lúc đó, một capacitor lớn từ từ xả vào mạng RC, và timer chậm lại khi điện áp tới timing capacitor của nó giảm dần.

Một độc giả tên Jasmin Patry đã gửi email cho tôi một tin xấu. Anh ấy đã tìm ra cách chạy mạch lặp đi lặp lại trong khi tự động ghi lại kết quả, và hiệu năng không ngẫu nhiên. Giá trị `1` xuất hiện thường xuyên hơn nhiều so với các giá trị xúc xắc khác, và anh ấy nghi rằng điều này có liên quan đến tính năng làm chậm dần (slow-down).

Hoá ra Jasmin là một nhà thiết kế trò chơi điện tử hiểu về tính ngẫu nhiên hơn tôi nhiều. Anh ấy có phong cách lịch sự, kiên nhẫn của một người thực sự biết mình đang nói gì, và có vẻ quan tâm đến việc giúp sửa vấn đề mà anh đã phát hiện.

Sau khi anh ấy gửi cho tôi các đồ thị cho thấy tần suất tương đối của mỗi số trong mô phỏng, tôi phải đồng ý rằng vấn đề có tồn tại. Tôi đưa ra nhiều lời giải thích khả dĩ, tất cả đều hoá ra không đúng. Cuối cùng Jasmin đã chứng minh thành công rằng mức tiêu thụ điện thấp hơn của một LED đơn lẻ, so với mức tiêu thụ điện cao hơn của sáu LED, cho phép timer tiếp tục chạy lâu hơn một chút khi điện áp ở mức biên. Điều này khiến nó dễ dừng khi đang hiển thị mẫu xúc xắc `1` hơn là mẫu xúc xắc `6`.

Cuối cùng Jasmin gợi ý một mạch thay thế, trong đó thêm một 555 timer thứ hai và các output từ hai timer được gộp qua một cổng XOR. Anh ấy đã chứng minh thành công rằng cách này loại bỏ được sự thiên lệch về bất kỳ số nào. Tôi rất vui vì một độc giả của mình đã có thể cải tiến mạch tôi thiết kế, nhưng mạch của anh ấy không vừa trên một breadboard duy nhất, vốn là quy tắc của tôi cho mọi dự án trong sách. Thực ra, ngay cả hai breadboard có lẽ cũng không đủ. Vậy, trong Ấn bản thứ Hai, tôi chỉ đơn giản bỏ đi capacitor làm chậm gây ra rắc rối. Dù vậy, tôi chưa hoàn toàn từ bỏ nó.

## Các phương án làm chậm dần

Bạn sẽ nghĩ hẳn phải có một cách đơn giản để làm phần hiển thị chậm dần mà không ảnh hưởng đến tính ngẫu nhiên. Khi tìm trên mạng, tôi thấy có người đã dùng một transistor NPN với emitter nối vào Chân 7 của timer, và một capacitor giữa base và collector của nó, để khi nguồn bị ngắt, output transistor sẽ giảm dần. Nhiều người khác cũng đã làm điều tương tự trong mạch xúc xắc của họ, nhưng tôi nghi rằng cấu hình này cũng gặp những vấn đề mà Jasmin đã phát hiện.

Tôi đã lắp một mạch xúc xắc hoàn toàn khác dùng microcontroller, nơi dễ dàng triển khai tính năng làm chậm bằng cách tăng một biến trong code—nhưng phát hiện ra rằng cách này có vấn đề ngẫu nhiên riêng vì bộ tạo số ngẫu nhiên (random-number) tích hợp trong chip không hoàn hảo.

Tôi đã phát triển thêm một mạch xúc xắc nữa, dùng một microcontroller khác—nhưng ở đây một lần nữa, tôi phải phụ thuộc vào bộ tạo số ngẫu nhiên (random-number) tích hợp sẵn (built-in), và tôi hoài nghi rằng nó tạo ra một dải số phân bố đều.

Nhu cầu đơn giản về tính ngẫu nhiên thực sự không đơn giản chút nào. Tôi trở nên quan tâm đến nó đến mức sau những email trao đổi với Jasmin Patry, tôi đã khám phá nó kỹ lưỡng trong cuốn sách *Make: More Electronics*, và cũng viết một bài báo về nó trên tạp chí *Make* (số 45) cùng với Aaron Logue, người điều hành trang web nhỏ của riêng mình mô tả các dự án anh ấy lắp. Anh ấy giới thiệu cho tôi khái niệm dùng một transistor phân cực ngược (reverse-biased) để tạo nhiễu ngẫu nhiên, rồi được xử lý bằng một thuật toán thông minh được cho là của nhà khoa học máy tính vĩ đại John von Neumann. Tôi nghĩ đây là thứ gần nhất với một bộ tạo số ngẫu nhiên (random-number) hoàn hảo mà bạn có thể có—nhưng số lượng chip không hề nhỏ.

Cộng sự của tôi Fredrik Jansson gợi ý sửa mạch làm chậm đơn giản của tôi bằng cách dùng hai nguồn, một nguồn dành riêng cho các LED, để dòng điện tiêu hao do các mẫu chấm khác nhau gây ra sẽ không ảnh hưởng đến timer khi nó đang chậm lại do một capacitor đang xả. Tôi nghĩ cách đó sẽ hiệu quả, dù tôi chưa thử, vì tôi cảm thấy không thể mong độc giả mua thêm một bộ nguồn thứ hai chỉ cho tính năng này.

Một khả năng khác là dùng một Darlington array gồm các transistor để khuếch đại output từ các cổng logic, để mức tiêu hao do LED gây ra giảm xuống giá trị không đáng kể. Nhưng—liệu nó có thực sự không đáng kể?

![](images/fig432.png)

*Hình 23-17. Để cân bằng mức tiêu thụ điện mọi lúc, một LED ẩn bổ sung có thể hút dòng điện vào mỗi logic output.*

Cho ấn bản này của sách, tôi đã bị cám dỗ thử một thứ hoàn toàn khác: Dùng một rotational encoder (bộ mã hoá quay) thay cho 555 timer làm bộ tạo xung. Encoder chứa các switch nhỏ mở và đóng khi trục quay. Tôi hình dung điều khiển nó bằng một motor nhỏ, để khi motor tắt, nó sẽ dần quay chậm lại (nhất là nếu được gắn bánh đà), khiến các switch tạo xung chậm dần trước khi dừng. Tuy nhiên, tôi không muốn đưa vào một dự án đòi hỏi độc giả mua một motor và một encoder chỉ cho một dự án, và tôi cũng băn khoăn về tuổi thọ của encoder nếu các switch bên trong nó bị buộc đóng mở ở 1kHz hoặc hơn. Có thể mua rotational encoder quang học, nhưng sẽ đắt hơn.

Một độc giả khác, Assad Ebrahim, đã gợi ý dùng cảm biến rung kết hợp với microcontroller, để người chơi có thể lắc cả cụm như lắc xúc xắc trong cốc. Vài năm trước tôi đã nghĩ ra một ý tưởng tương tự, với các nam châm bi neodymium lắc lạch cạch trong các ống gắn cảm biến Hall effect—và tôi đã viết một bài ngắn về điều này như một “dự án thưởng” cho những người đăng ký địa chỉ email với tôi. Tuy nhiên, đó không hẳn là điều tôi muốn. Tôi chỉ muốn một mạch tự chạy ngẫu nhiên trong khi dần chậm lại cho đến khi dừng.

Thêm một độc giả nữa, Frederick Wilson (người cũng giúp tôi kiểm chứng dữ kiện (fact-checking) cuốn sách này), gợi ý chọn một số ngẫu nhiên trước khi quá trình làm chậm bắt đầu, và lưu nó tạm thời bằng cách nào đó. Phần hiển thị chậm dần khi đó sẽ chỉ mang tính trình diễn. Cuối cùng, số đã lưu sẽ được lấy ra và hiển thị, và người quan sát sẽ không bao giờ biết sự khác biệt. Ý tưởng này sẽ dễ thử với microcontroller, nhưng làm nó hoạt động bằng phần cứng sẽ cần nhiều linh kiện và kỹ thuật hơn mức tôi sẵn lòng thêm vào mạch.

![](images/fig433.png)

*Hình 23-18. Màn hình xúc xắc điện tử này có kích thước khoảng 3” x 6” và được điều khiển bằng microcontroller.*

Ngay trước khi ấn bản này của *Make: Electronics* sẵn sàng đi in, tôi nhận được một ý tưởng từ thêm một độc giả nữa, Jolie de Miranda, người đã nghĩ ra một cách tiếp cận rất mới lạ: Có thể thêm một LED bổ sung cho mỗi LED giữa trong mỗi phần hiển thị. LED bổ sung sẽ được giấu sau một mẩu băng dính, và chức năng duy nhất của nó là cân bằng mức tiêu thụ dòng điện với các mẫu chấm khác.

Tiếc là cách này không giải quyết được mức tiêu hao điện lớn hơn khi nhiều LED cùng sáng. Nhưng khi tôi nhắc khái niệm này với Fredrik Jansson, anh ấy gợi ý cân bằng mức tiêu thụ điện bằng cách thêm một bản sao ẩn của *mọi* LED (với resistor nối tiếp).

Một schematic đơn giản hoá của khái niệm này được gợi ý trong Hình 23-17. Mỗi LED ẩn bổ sung được nối giữa nguồn dương và một output logic-gate, để LED sẽ hút dòng điện vào chip mỗi khi output xuống low, trong khi LED hiển thị sẽ lấy dòng điện từ chip mỗi khi output lên high.

![](images/fig434.png)

*Hình 23-19. Xúc xắc điện tử được thiết kế và lắp khoảng năm 1975, trong một hộp làm bằng Lucite 1/8” và gỗ dán sơn đen (black-painted).*

Chip CMOS có output rất đối xứng: Chúng hút dòng điện khi ở trạng thái low, dễ dàng như khi chúng cấp dòng điện lúc ở trạng thái high, miễn là chúng không bị quá tải. Với phương án của Fredrik, mỗi logic output sẽ luôn cấp hoặc hút một lượng dòng điện bằng nhau, mọi lúc, và mức tiêu thụ điện của mỗi chip sẽ gần như không đổi. Dĩ nhiên đây là một giải pháp lãng phí cho vấn đề, nhưng có lẽ vài mA thêm là cái giá nhỏ để có được tính ngẫu nhiên.

Trong khi đó, tôi đưa vào vài bức ảnh các dự án xúc xắc điện tử (electronic-dice) đã hoàn thành. Chiếc trong Hình 23-18 được chế tạo từ polycarbonate dày nửa inch (half-inch), chà nhám để tạo hiệu ứng mờ đục, với các LED 10mm gắn chìm trong các hốc dưới nắp. Chiếc trong Hình 23-19 là một món đồ cổ mà tôi đã lắp bằng chip 74LSxx, sau khi biết về chúng nhờ đọc cuốn *TTL Cookbook* tuyệt vời của Don Lancaster. Gần 50 năm sau, các LED vẫn sáng ngẫu nhiên. (Ít nhất, tôi nghĩ chúng ngẫu nhiên.)
