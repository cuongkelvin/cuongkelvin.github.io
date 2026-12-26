# Thí nghiệm 25: Phát điện trên mặt bàn

Trong Thí nghiệm 24, bạn đã dùng điện để tạo ra từ trường. Giờ là lúc xem từ có thể tạo ra điện thế nào.

**Bạn sẽ cần:**

- Kìm cắt dây, kìm tuốt dây, test lead, multimeter.

- Nam châm neodymium hình trụ, đường kính 3/16”, dài 1.5”, từ hoá theo trục (1).

- Hookup wire, 26-gauge, 24-gauge hoặc 22-gauge, tổng cộng 200 feet.

- LED (1).

- Capacitor, 1,000µF (1).

- Signal diode nhỏ, 1N4148 hoặc tương tự (1).

**Các món thêm tuỳ chọn:**

- Nam châm neodymium hình trụ, đường kính 3/4”, dài 1”, từ hoá theo trục (1).

- Que gỗ tròn đường kính nửa inch (Half-inch), dài 6” (tối thiểu).

- Vít thép, cỡ #6, đầu dẹt

- Ống nước PVC, đường kính trong 3/4”, dài 6” (tối thiểu).

- Hai tấm gỗ dán 1/4”, mỗi tấm khoảng 4” x 4”. Bạn sẽ cần một mũi khoét lỗ 1” hoặc mũi Forstner để khoan lỗ xuyên qua gỗ dán. Bìa các tông gợn sóng có thể đủ chắc để thay thế; xem chi tiết trong văn bản.

- Cuộn dây điện từ (magnet wire), loại một phần tư pound (quarter-pound), 26 gauge, ít nhất 350 feet (1).

## Quy trình

Trước tiên, bạn cần một nam châm. Nam châm neodymium là loại mạnh nhất hiện có, và không quá đắt nếu bạn chọn chiếc nhỏ được chỉ định trong danh sách linh kiện. Quấn chặt khoảng 10 vòng dây 22-gauge quanh nó, như trong Hình 25-1. Giờ hãy nới dây ra một chút, để nam châm có thể trượt qua các vòng dây.

Đặt meter đo milivolt AC (không phải DC, vì bạn sẽ làm việc với các xung điện xoay chiều). Tuốt một chút lớp cách điện ở mỗi đầu coil, và dùng test lead kẹp cá sấu để nối meter. Kẹp nam châm giữa ngón trỏ và ngón cái, và đẩy nó qua lại thật nhanh bên trong coil. Tôi đoán bạn sẽ thấy giá trị 3mV đến 5mV trên meter. Đúng vậy, chiếc nam châm nhỏ này, và mười vòng dây, có thể tạo ra vài milivolt.

Nếu bạn thắc mắc liệu nam châm có mất bớt sức mạnh do tạo ra điện không—không, không có. Bạn đang cấp một ít năng lượng vào nam châm, bằng cách di chuyển nó. Nam châm chuyển năng lượng sang dây dẫn và meter.

Hãy thử quấn một coil lớn hơn, với các lớp chồng lên nhau, như trong Hình 25-2. Di chuyển nam châm nhanh lần nữa. Bạn sẽ thấy mình đang tạo ra nhiều điện áp hơn.

- Trong thí nghiệm trước, tôi đã đưa ra một công thức cho thấy việc cho điện đi qua nhiều vòng dây hơn sẽ cảm ứng ra từ trường mạnh hơn thế nào. Nó đúng theo cả hai chiều:

- Nhiều vòng dây hơn nói chung sẽ cảm ứng ra điện áp cao hơn, khi một nam châm chuyển động qua các vòng dây.

Điều này khiến tôi tự hỏi—nếu ta có một nam châm to hơn, mạnh hơn và *rất nhiều* vòng dây, ta có thể tạo đủ điện để cấp nguồn cho thứ gì đó, như, có lẽ, một LED không? Tôi mô tả phần tiếp theo của thí nghiệm này là “tuỳ chọn”, vì nó sẽ cần thêm vật tư.

## Cấp nguồn cho một LED

Nói chung, coil mạnh hơn khi nó chứa nhiều vòng dây hơn trong không gian có sẵn. Một sản phẩm gọi là *magnet wire* (dây điện từ) được tối ưu cho mục đích này, được phủ lớp cách điện bằng nhựa hoặc shellac siêu mỏng (ultra-thin), để các vòng quấn trong coil có thể xếp khít nhau nhất có thể.

![](images/fig455.png)

*Hình 25-1. Chỉ mười vòng dây có thể đủ để tạo một điện thế nhỏ khi nam châm chuyển động qua chúng.*

![](images/fig456.png)

*Hình 25-2. Thêm vòng dây sẽ làm tăng điện áp đo được khi nam châm chuyển động qua chúng.*

![](images/fig457.png)

*Hình 25-3. Hai trăm vòng dây 22-gauge trên một ống quấn tự làm, với một nam châm hút vào một con vít trên que gỗ.*

Magnet wire sẽ lý tưởng cho thí nghiệm này, nhưng tôi đoán có thể bạn không muốn mua 500 feet dây mà bạn sẽ không bao giờ dùng lại.

Do đó, tôi sẽ bắt đầu bằng dây 22-gauge, vì bạn luôn có thể dùng lại nó sau để làm jumper cho breadboard. Loại dây này có thể tạo một coil phát đủ điện để làm sáng một LED, nhưng chỉ vừa đủ. Bạn phải làm đúng chính xác theo hướng dẫn.

Bạn sẽ thấy từ thông số kỹ thuật cho thí nghiệm này, bạn cần 200 feet hookup wire 22-gauge. Bạn có thể mua dây này dưới dạng hai cuộn mỗi cuộn 100 feet, và nối chúng lại thành 200 feet trong khi quấn một ống như chiếc trong Hình 25-3. Việc nối đoạn dây này với đoạn tiếp theo có thể làm chỉ bằng cách tuốt các đầu và xoắn chặt chúng với nhau. Bạn không cần thiếc hàn.

- Khi bạn muốn tạo từ trường bằng một cuộn dây, mọi vòng phải quấn cùng chiều.

Để làm một LED nháy, bạn sẽ cần một nam châm mạnh hơn. Chiếc dùng được với tôi có hình trụ, dài 1” và đường kính 3/4”, và từ hoá theo trục, nghĩa là cực bắc và cực nam ở hai đầu đối diện của trục. (Trục là một đường tưởng tượng chạy qua tâm hình trụ. Bạn có thể hình dung hình trụ như một trục quay quanh trục của nó.)

Bạn sẽ cần một ống quấn có ống ở giữa vừa đủ lớn để nam châm trượt qua. Ở cửa hàng kim khí gần nhà, bạn có thể tìm ống nước PVC 3/4” có đường kính trong thực ra lớn hơn 3/4” một chút. Điều này sẽ cho phép nam châm di chuyển tự do, nhưng ống không được sản xuất với dung sai chính xác. Hãy mang nam châm theo đến cửa hàng để kiểm tra. Nếu một đoạn ống hơi chặt, hãy thử đoạn khác. Lưu ý rằng ống luồn dây điện màu xám thường hẹp hơn ống nước PVC màu trắng một chút.

Tôi dùng gỗ dán dày một phần tư inch (quarter-inch) để làm các đĩa cho ống quấn, nhưng bất kỳ vật liệu không nhiễm từ nào khác cũng được. Nếu bạn dùng bìa các tông gợn sóng, nó phải dày và cứng.

Kích thước của coil rất quan trọng. Các đĩa phải có đường kính ít nhất 4”, và khoảng cách giữa chúng phải lớn hơn 1” một chút. Dây bạn quấn giữa các đĩa sẽ có xu hướng đẩy ra ngoài khi tích tụ, nên các đĩa phải được gắn chắc vào ống. Bạn không thể dùng vít hay bu lông kim loại cho mục đích này, vì chúng sẽ tương tác với nam châm. Tôi dùng keo epoxy để gắn các đĩa với ống.

![](images/fig458.png)

*Hình 25-4. Cách bố trí để tạo ra vừa đủ điện làm sáng một LED.*

Khi bạn sẵn sàng bắt đầu quấn coil, nhớ khoan một lỗ xuyên qua một đĩa gần ống, để bạn có thể luồn đầu dây qua đó và tiếp cận nó sau này. Giữ chặt ống quấn trong khi quấn coil, và cố quấn các vòng dây gọn gàng, để chúng nằm sát nhau với chỗ trống lãng phí tối thiểu.

Ống phải dài ít nhất 4”, để nam châm có thể trượt qua nó theo ba giai đoạn:

**1 . Khi nam châm ở một đầu ống, nó**

nằm hoàn toàn ngoài coil.

**2 . Nam châm đi qua coil, coil dày khoảng**

bằng chiều dài của nam châm.

**3 . Ở đầu kia của ống, nam châm lại**

nằm hoàn toàn ngoài coil.

Để di chuyển nam châm thuận tiện, tôi khoan một lỗ ở một đầu của một que gỗ tròn 1/2”, và vặn vào một con vít đầu dẹt (flat-headed) mảnh dài 1”. Khi đó tôi có thể cầm que gỗ như một tay cầm, trong khi nam châm tự hút vào con vít. Tuy nhiên, bạn có thể dùng đầu tuốc nơ vít để di chuyển nam châm, và thép trong tuốc nơ vít sẽ không ảnh hưởng đáng kể đến thí nghiệm. Hoặc, bạn có thể cầm cả cụm coil lên và lắc nó để nam châm chạy qua chạy lại trong ống.

![](images/fig459.png)

*Hình 25-5. Một cuộn magnet wire với đầu bên trong có thể tiếp cận được, khoanh tròn màu đỏ.*

Dùng vài test lead kẹp cá sấu để nối hai đầu coil với các probe của meter, và đặt meter đo volt AC, như bạn đã làm trước đây. Tuy nhiên, lần này, đặt nó đo tới 2V. Khi bạn lắc nam châm nhanh nhất có thể, bạn sẽ thấy điện áp 0.5V đến 0.7V.

Bạn đã chịu khó đến vậy, mà chỉ được chưa tới một volt?

À, nhưng meter của bạn đang *lấy trung bình* dòng điện. Mỗi xung có lẽ đạt đỉnh ở điện áp cao hơn.

Ngắt meter và dùng test lead để nối một LED vào các dây từ coil. LED đỏ sẽ cho bạn cơ hội thấy được gì đó tốt hơn LED trắng hay xanh dương, vốn cần điện áp thuận cao hơn. Giờ khi bạn di chuyển nam châm mạnh mẽ, bạn sẽ thấy LED nháy.

Nếu nó không hoạt động, vấn đề gần như chắc chắn là nam châm di chuyển không đủ nhanh. Hãy thử thế này: Nắm chặt ống quấn, ngón tay bịt một đầu ống và ngón cái bịt đầu kia, và vung tay mạnh như thể đang ném bóng chày. Vẫn không có gì? Đảo chiều nối LED, vì có thể bạn vung tay theo một hướng nhanh hơn hướng kia, và nam châm có cực tính.

![](images/fig460.png)

*Hình 25-6. Sẵn sàng phát điện, ở quy mô khá nhỏ.*

## Các cải tiến tuỳ chọn

Nếu bạn sẵn lòng chi thêm chút tiền, bạn có thể có kết quả ấn tượng hơn.

Thứ nhất, dùng nam châm to hơn. Tôi có kết quả xuất sắc với một chiếc dài 2” và đường kính 5/8”. Dĩ nhiên, bạn sẽ cần một đoạn ống PVC đường kính lớn hơn (larger-diameter) để chứa nam châm.

Thứ hai, có phương án dây điện từ (magnet-wire). Tôi đã dùng khoảng 500 feet dây 26-gauge. Nó dễ tìm trên mạng; có hàng chục nhà cung cấp.

Nếu may mắn, magnet wire của bạn sẽ được cung cấp trên một ống cuộn nhựa có lỗ ở giữa chỉ lớn hơn đường kính nam châm một chút. Và, tốt hơn nữa, ống cuộn sẽ cho phép bạn tiếp cận “đuôi” của magnet wire thò ra ở giữa ống cuộn, như được khoanh tròn màu đỏ trong Hình 25-5.

Để bóc lớp màng cách điện mỏng khỏi hai đầu magnet wire, bạn có thể chà chúng bằng giấy nhám mịn, hoặc v-e-e-r-y (c-ự-c kỳ) cẩn thận cạo chúng bằng lưỡi dao rọc giấy. Kiểm tra bằng kính lúp để chắc chắn đã bóc được một phần lớp cách điện. Bạn có thể dùng meter để kiểm tra điện trở của cả cuộn dây, giá trị này phải nhỏ hơn 100 ohm.

Giờ bạn có thể nối một LED vào hai đầu magnet wire trên ống cuộn, và tạo điện áp bằng cách đẩy nam châm vào và ra khỏi lòng ống cuộn, như trong Hình 25-6. LED sẽ nháy rất dễ dàng.

![](images/fig461.png)

*Hình 25-7. Thiết bị phát điện (power-generation) trình diễn có khả năng cho kết quả chói loá.*

Nếu ống cuộn sai cỡ, hoặc nếu không tiếp cận được đuôi dây, bạn sẽ phải quấn lại dây sang một ống cuộn khác. Giả sử bạn có 500 feet; việc đó đòi hỏi quấn lại khoảng 2,000 vòng. Nếu bạn quấn được bốn vòng mỗi giây, bạn sẽ cần 500 giây—hơi ít hơn 10 phút. Làm được.

Hình 25-7 cho thấy một thiết bị cỡ lớn hơn (larger-scale) mà tôi đã làm cho mục đích trình diễn. Cuộn magnet wire được phủ keo epoxy, để nó không bị bung, và tôi gắn ống vào một khối nhựa giữ nó chắc chắn. Nam châm neodymium của tôi hút vào một mẩu thép được đóng vào đầu một thanh nhôm, cũng thấy được trong ảnh.

Tôi thêm hai LED high-intensity vào coil, với cực tính ngược chiều nhau. Khi nam châm chạy lên xuống, các LED làm sáng cả căn phòng. Hơn nữa, vì các LED được mắc song song nhưng ngược cực tính, chúng cho thấy điện áp chạy qua coil theo một chiều khi đẩy lên (up-stroke), và theo chiều kia khi kéo xuống (down-stroke). Xem Hình 25-8.

![](images/fig462.png)

*Hình 25-8. Máy phát LED đang hoạt động.*

## Cẩn thận: Phồng máu và hỏng thiết bị lưu trữ

**Nam châm neodymium dễ vỡ . Chúng giòn**

và có thể vỡ vụn nếu va mạnh vào một mẩu kim loại nhiễm từ (hoặc một nam châm khác). Vì lý do này, nhiều nhà sản xuất khuyên bạn đeo kính bảo hộ.

**Nam châm neodymium có thể gây đau . Vì nam châm hút**

với lực tăng dần khi khoảng cách giữa nó và vật khác nhỏ lại, nó khép khoảng cách cuối cùng rất đột ngột và mạnh. Bạn có thể dễ dàng bị kẹp da và bị phồng máu (hoặc tệ hơn). Úi!

![](images/fig463.png)

*Hình 25-9. Một diode cho phép bạn tích điện áp từ coil vào một capacitor.*

**Nam châm không bao giờ ngủ . Trong thế giới điện tử, chúng ta**

có xu hướng cho rằng nếu thứ gì đó đã tắt, ta không phải lo về nó. Nam châm không hoạt động như vậy. Chúng luôn cảm nhận thế giới xung quanh, và nếu chúng nhận thấy một vật nhiễm từ, chúng muốn nó, *ngay lập tức*. Kết quả có thể khó chịu, nhất là nếu vật có cạnh sắc và tay bạn đang chắn đường.

Khi dùng nam châm, hãy dọn một khoảng trống trên bề mặt không nhiễm từ, và coi chừng các vật nhiễm từ bên dưới bề mặt. Ví dụ, nam châm của tôi đã cảm nhận được một con vít thép chìm ở mặt dưới mặt bàn bếp, và bất ngờ lao vào dính chặt lên mặt bàn.

Khó mà coi trọng điều này cho đến khi nó xảy ra với bạn. Nhưng nam châm neodymium đầy bất ngờ, và chúng không đùa đâu. Hãy làm việc thận trọng.

![](images/fig464.png)

*Hình 25-10. Cho các ứng dụng thực tế (real-world) nghiêm túc, bốn diode có thể chuyển AC thành DC.*

Ngoài ra, hãy nhớ rằng *nam châm tạo ra nam châm.* Khi một từ trường đi ngang qua một vật bằng sắt hoặc thép, vật đó có thể bị nhiễm một phần từ tính. Nếu bạn đeo đồng hồ, hãy cẩn thận đừng làm nó nhiễm từ. Nếu bạn dùng điện thoại thông minh, hãy để nó xa nam châm.

Tương tự, bất kỳ máy tính, ổ đĩa hay màn hình nào cũng dễ bị tổn hại bởi từ trường mạnh của nam châm neodymium.

Cuối cùng nhưng không kém phần quan trọng, nam châm mạnh có thể cản trở hoạt động bình thường của máy tạo nhịp tim.

## Nạp một capacitor

Đây là một việc khác để thử. Ngắt LED khỏi cuộn dây bạn đã tạo, và nối một electrolytic capacitor 1,000µF nối tiếp với một signal diode, như trong Hình 25-9. Gắn meter, đo volt DC (lần này không phải AC), ngang qua capacitor.

Nếu meter của bạn có chế độ chọn dải thủ công, hãy đặt nó ít nhất 2VDC. Hãy chắc chắn phía dương (không đánh dấu) của diode được nối với phía âm (có đánh dấu) của capacitor, để điện áp dương sẽ tích tụ ở một phía của capacitor trong khi electron có thể đến phía kia, qua diode.

Giờ di chuyển nam châm mạnh lên xuống trong coil. Meter sẽ cho thấy capacitor đang tích điện. Khi bạn ngừng di chuyển nam châm, số đọc điện áp có thể giảm rất chậm, chủ yếu vì capacitor tự xả qua điện trở trong của meter.

Thí nghiệm này quan trọng hơn vẻ bề ngoài. Hãy nhớ rằng khi bạn đẩy nam châm vào coil, nó cảm ứng dòng điện theo một chiều, và khi bạn kéo nó ra lại, nó cảm ứng dòng điện theo chiều ngược lại. Bạn thực sự đang tạo ra dòng điện xoay chiều.

Diode chỉ cho dòng điện chạy theo một chiều qua mạch. Nó chặn dòng chảy ngược lại, đó là cách capacitor tích điện. Nếu bạn vội kết luận rằng diode có thể được dùng để chuyển dòng điện xoay chiều thành dòng điện một chiều, bạn hoàn toàn đúng, và quá trình này được gọi là *chỉnh lưu* (rectifying) dòng điện xoay chiều.

Một diode chỉ hoạt động như một *half-wave rectifier* (chỉnh lưu nửa sóng), vì nó chỉ cho một nửa AC đi qua, trong khi chặn nửa kia. Bạn có thể dùng bốn diode để làm một *fullwave rectifier* (chỉnh lưu toàn sóng), như trong Hình 25-10. Cho các ứng dụng thực tế, output phải được làm mượt, và thường thêm capacitor cho mục đích đó.

## Tiếp theo: Âm thanh

Thí nghiệm 24 đã cho thấy điện áp có thể tạo ra một nam châm. Thí nghiệm 25 đã cho thấy nam châm có thể tạo ra điện áp. Giờ ta đã sẵn sàng áp dụng các khái niệm này vào việc thu và tái tạo âm thanh.
