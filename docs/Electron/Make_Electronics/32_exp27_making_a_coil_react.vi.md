# Thí nghiệm 27: Làm cho coil phản ứng

Bạn đã thấy rằng khi cho dòng điện qua một coil, dòng điện tạo ra một từ trường. Khi bạn ngắt dòng điện, điều gì xảy ra với từ trường nó đã tạo ra?

Một phần năng lượng trong từ trường được chuyển ngược lại thành một xung điện ngắn. Ta nói điều này xảy ra khi từ trường *sụp đổ* (collapses).

Thí nghiệm này sẽ giúp bạn tự mình thấy điều đó.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- LED đỏ thông dụng (2).

- Hookup wire, 22 gauge (24 hoặc 26 gauge cũng được), ít nhất 25 feet (ưu tiên 100 feet).

- Resistor, 47 ohm (2).

- Capacitor, 1,000µF hoặc lớn hơn (1).

- Tactile switch (2).

## Quy trình

Hãy nhìn schematic trong Hình 27-1, và phiên bản lắp trên breadboard trong Hình 27-2. Cho coil, bạn có thể dùng càng nhiều vòng hookup wire càng tốt, quấn quanh một tuốc nơ vít hoặc vật bằng thép khác. Nếu bạn đã làm coil lớn trong Thí nghiệm 25, nó sẽ dùng tốt.

Khi nhìn vào schematic, nó có vẻ không hợp lý lắm. Resistor 47-ohm có vẻ quá nhỏ để bảo vệ LED—nhưng tại sao LED lại sáng được chứ, khi điện có thể đi vòng qua nó qua coil?

Giờ hãy thử mạch, và tôi nghĩ bạn sẽ ngạc nhiên. Mỗi lần bạn ấn nút, LED nháy lên trong chốc lát. Bạn có thể hình dung tại sao lại như vậy không?

![](images/fig474.png)

*Hình 27-1. Một mạch đơn giản để minh họa self-inductance của coil.*

![](images/fig475.png)

*Hình 27-2. Phiên bản lắp trên breadboard của thí nghiệm self-inductance.*

Hãy thử thêm một LED thứ hai, nhưng cẩn thận quay ngược nó lại, như trong hình 27-3 và 27-4. Thêm resistor 47-ohm thứ hai, ấn nút lần nữa, và LED thứ nhất nháy, như trước. Nhưng giờ khi bạn thả nút, LED thứ hai nháy. Các LED không sáng lắm, nhưng chắc chắn chúng đang nháy đáp lại một dòng điện nào đó đi qua—trước theo một chiều, rồi theo chiều kia, dù bạn chỉ dùng nguồn DC.

Quan trọng: Đừng ấn nút quá vài giây. Bạn sẽ nướng chín mấy resistor 47-ohm nhỏ đó, và nếu bạn dùng pin 9V, bạn sẽ làm cạn nó.

![](images/fig476.png)

*Hình 27-3. Một LED nháy khi từ trường được tạo ra; LED kia nháy khi từ trường sụp đổ.*

![](images/fig477.png)

*Hình 27-4. Phiên bản lắp trên breadboard của mạch minh họa hai LED (two-LED).*

## Từ trường sụp đổ

Khi bạn đặt điện áp vào một coil, ban đầu coil không muốn cho dòng điện chạy qua nó. Thái độ bất hợp tác này được gọi là *self-inductance* (tự cảm). Trong khi coil đang cản dòng điện, dòng điện đi vòng qua nó và chạy qua LED trong chốc lát. Rồi coil đầu hàng và bắt đầu cho dòng điện đi qua, chuyển hướng dòng điện đi vòng qua LED, và LED tắt.

Đôi khi người ta dùng thuật ngữ *inductive reactance* (cảm kháng), hoặc chỉ *reactance* (điện kháng), để mô tả hành vi của coil.

Trong khi điện đang chạy qua coil, nó tạo ra một từ trường, việc này cần một ít năng lượng. Khi bạn ngắt nguồn, từ trường sụp đổ, và năng lượng được chuyển ngược lại thành dòng điện. Điều này gây ra xung nhỏ mà bạn thấy ở LED thứ hai khi thả nút.

Có lẽ bạn còn nhớ rằng trong Thí nghiệm 20, tôi đã yêu cầu bạn thêm một *freewheeling diode* song song với coil relay, để hấp thụ xung mà coil sẽ tạo ra khi relay bị ngắt. Đó chính xác là cùng hiện tượng mà bạn đang thấy ở đây với một light-emitting diode. Khi nguồn bị ngắt và từ trường do coil tạo ra sụp đổ, bạn có *back EMF* (sức phản điện động), trong đó “EMF” là từ viết tắt của *electromotive force* (sức điện động). Giờ bạn đã tự mình thấy nó tồn tại.

Đương nhiên, các coil có kích cỡ khác nhau tích trữ và giải phóng lượng năng lượng khác nhau.

## Resistor, capacitor và coil

Ba loại linh kiện thụ động chính trong điện tử là resistor, capacitor và coil. Giờ tôi có thể liệt kê và so sánh các thuộc tính của chúng:

Một *resistor* hạn chế dòng điện, và làm sụt điện áp.

Một *capacitor* ban đầu cho một xung dòng điện chạy qua, nhưng chặn nguồn DC liên tục.

Một *coil* (thường được gọi là *inductor*) ban đầu chặn dòng điện DC, nhưng cho nguồn DC liên tục đi qua.

Trong mạch tôi vừa cho bạn xem, tôi không dùng resistor giá trị cao hơn (higher-value) vì tôi biết coil sẽ chỉ cho một xung rất ngắn đi qua. Các LED nháy sẽ khó thấy hơn nếu tôi dùng resistor 330-ohm hay 470-ohm thông thường hơn.

Đừng thử chạy mạch trong Hình 27-4 mà không có cuộn dây. Bạn sẽ nhanh chóng làm cháy một hoặc cả hai LED. Coil có thể trông như chẳng làm gì, nhưng thực ra có.

Đây là một biến thể cuối cùng của thí nghiệm này, để kiểm tra trí nhớ và sự hiểu biết của bạn về các nguyên lý điện cơ bản. Lắp một mạch mới trong hình 27-5 và 27-6, dùng một capacitor 1,000µF thay cho coil (cẩn thận lắp đúng cực tính, với lead dương ở trên.) Ngoài ra, dùng resistor 470-ohm, vì giờ không còn coil để chuyển hướng dòng điện nữa.

![](images/fig478.png)

*Hình 27-5. Theo nhiều cách, hành vi của capacitor ngược với hành vi của coil.*

![](images/fig479.png)

*Hình 27-6. Phiên bản lắp trên breadboard của mạch minh họa điện dung.*

Trước tiên giữ nút B trong một giây để chắc chắn capacitor đã xả. Giờ, bạn sẽ thấy gì khi ấn nút A? Có lẽ bạn đoán được. Hãy nhớ, capacitor sẽ cho một xung điện ban đầu đi qua, gọi là dòng điện dịch. Do đó, LED dưới sáng lên—rồi dần tắt khi capacitor tích điện tích dương trên bản cực trên và điện tích âm trên bản cực dưới. Khi điều này diễn ra, điện thế ngang qua LED dưới giảm dần về không.

Capacitor giờ đã được nạp. Ấn Nút B, và capacitor xả qua LED trên. Bạn có thể xem đây là phiên bản ngược lại của thí nghiệm trong Hình 27-1, dùng capacitor thay cho coil.

Capacitor và inductor đều tích trữ năng lượng. Bạn có thể thấy điều này rõ ràng hơn với capacitor, vì một capacitor giá trị cao (high-value) nhỏ hơn nhiều so với một coil trị số cao (high-value).

## Các khái niệm dòng điện xoay chiều

Đây là một thí nghiệm tưởng tượng đơn giản. Giả sử bạn bố trí một 555 timer để gửi một chuỗi xung qua một coil. Đây sẽ là một dạng dòng điện xoay chiều.

Liệu self-inductance của coil có cản trở chuỗi xung không? Điều đó sẽ phụ thuộc vào mỗi xung dài bao lâu, chúng dao động nhanh đến mức nào, và coil có bao nhiêu điện cảm. Nếu tần số xung vừa đúng, self-inductance của coil sẽ đạt đỉnh với mỗi xung, có xu hướng chặn nó. Rồi coil sẽ hồi phục kịp để chặn xung tiếp theo. Bằng cách này, ta có thể “điều chỉnh” (tune) một coil để triệt một số tần số trong khi cho các tần số khác đi qua.

Nếu bạn có một dàn stereo với loa tốt, mỗi thùng loa có lẽ chứa hai driver: Một cái nhỏ cho âm thanh tần số cao (high-frequency), và một cái lớn cho tần số thấp. Gần như chắc chắn có một coil và capacitor bên trong thùng loa để ngăn các tần số cao hơn đến loa lớn hơn. Đây được gọi là *crossover network* (mạch phân tần).

Tôi không có chỗ trong cuốn sách này để đi sâu vào dòng điện xoay chiều. Đó là một lĩnh vực rộng lớn và phức tạp, nơi điện hành xử theo những cách kỳ lạ và tuyệt vời, và toán học mô tả nó có thể trở nên khá thử thách. Tuy nhiên, tôi sẽ cho bạn thấy khái niệm dòng điện xoay chiều cho phép truyền và thu tín hiệu radio thế nào.
