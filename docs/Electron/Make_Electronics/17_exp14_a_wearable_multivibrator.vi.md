# Thí nghiệm 14: Một multivibrator đeo được

Một ưu điểm của việc gắn linh kiện lên perforated board là mạch có thể được thu nhỏ đáng kể. Nó thậm chí có thể trở thành thứ đeo được, nếu bạn tìm được chỗ đặt pin. Ví dụ, nếu bạn gắn mạch lên mặt trước một chiếc mũ lưỡi trai, bạn có thể giấu pin trong khoảng trống giữa đỉnh đầu và chóp mũ. Trong dự án nhỏ này, mạch astable multivibrator từ Thí nghiệm 11 được thu nhỏ để vừa trên một mảnh perforated board chỉ 0.6” x 1”.

**Bạn sẽ cần:**

- Pin 9V (hoặc AC adapter) để thử nghiệm.

- Hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Mỏ hàn 15-watt.

- Thiếc hàn, .05” (1.5mm) hoặc mảnh hơn.

- Perforated board trơn (không cần mạ đồng), bước lỗ 0.1”.

- Helping Hands hoặc dụng cụ tương tự.

- Resistor: 4.7K (2), 470K (2).

- Capacitor, ceramic: 1µF (2).

- Transistor, 2N3904 (2).

- LED đỏ 3mm (2).

## Chuyển mạch sang perforated board

Cách đơn giản nhất để lắp linh kiện lên perforated board là đi dây point-to-point. Cách làm như sau:

1. Vẽ phác bố trí các linh kiện, hình dung cách các lead của chúng có thể được nối với nhau.

![](images/fig271.png)

*Hình 14-1. Một bản kế hoạch đi dây point-to-point cho astable multivibrator trên perforated board.*

2. Đâm các lead qua lỗ trên board.

3. Uốn các lead sao cho chúng nối với nhau ở mặt dưới của board.

4. Hàn các mối nối.

5. Cắt bớt các lead.

Nghe có vẻ khá dễ, nhưng có vài vấn đề cần xử lý.

1. Các lead dưới board sẽ không được cách điện, nên bạn phải tránh để chúng bắt chéo nhau. Có thể thêm dây có cách điện ở mặt trên của board, nếu không tránh được chỗ bắt chéo.

![](images/fig272.png)

*Hình 14-2. Các kết nối bên dưới các linh kiện trong Hình 14-1.*

2. Nếu bạn muốn làm một mạch nhỏ gọn đẹp mắt, bạn sẽ làm việc ở quy mô rất nhỏ. Bạn sẽ cần tay vững, và bạn sẽ gặp khó khăn nếu mỏ hàn có đầu tương đối to.

Mạch astable multivibrator trong Hình 11-2 lý tưởng để lắp trên perforated board, vì các linh kiện không cần sắp xếp lại đáng kể cho bố trí perf-board. Hình 14-1 cho thấy bố trí mà tôi đã tính ra. Hãy nhớ rằng perforated board có bước lỗ 0.1”, nghĩa là các lỗ chỉ cách nhau 0.1”.

Tất cả các lead đâm qua lỗ và sẽ được nối bên dưới như trong Hình 14-2. Đây là một mạch đặc biệt dễ hình dung, vì nó đối xứng. Hầu hết các mạch không đối xứng, và bạn có thể khó hình dung chúng bị lật left-to-right khi bạn lật board lại. Đây là một lý do khác để vẽ cẩn thận trước, và nếu bạn có thể chụp ảnh bản vẽ rồi lật nó bằng phần mềm chỉnh sửa ảnh (image-editing), bạn sẽ thấy nó trông thế nào ở mặt sau của board.

![](images/fig273.png)

*Hình 14-3. Hàn các lead bên dưới perforated board.*

So sánh hình 14-1 và 14-2, và bạn sẽ có thể lần theo các kết nối để xác minh chúng giống với schematic trong Hình 11-1.

Giờ đến phần khó: Lắp nó.

## Quy trình

Hình 14-3 cho thấy công việc đang tiến hành. Hãy để ý rằng tôi đang lắp mạch ở góc của một mảnh board lớn hơn, để các kẹp cá sấu trên Helping Hands của tôi có thể dễ dàng kẹp board. Tôi sẽ không cắt board cho đến khi toàn bộ mạch hoàn tất và đã được thử.

Quy trình của tôi là đâm lead của bốn hoặc năm linh kiện qua lỗ trên board, và uốn các lead để linh kiện không rơi ra khi tôi lật board lại. Rồi tôi tham khảo các bản phác kết nối (như trong Hình 14-2). Tôi hàn vài cặp lead và cắt bớt chúng, rồi đâm thêm lead qua. Tôi thường dừng lại để xem xét mối hàn bằng kính lúp cận cảnh, vì rất dễ mắc lỗi. Hình 14-4 cho thấy mặt trên của board với mọi linh kiện đã được lắp. Hình 14-5 cho thấy mặt dưới của board sau khi tôi cắt nó về kích thước cuối cùng. Cảnh tượng này không đẹp đẽ gì, nhưng tôi chưa bao giờ tự nhận mình giỏi công việc tỉ mỉ. Tôi hy vọng việc cho thấy kết quả của mình sẽ khuyến khích bạn cảm thấy mình có thể làm tốt hơn.

![](images/fig274.png)

*Hình 14-4. Mọi linh kiện đã được lắp.*

Hình 14-6 cho thấy sản phẩm hoàn thành. Tôi tình cờ có một máy cưa vòng, lý tưởng để cắt perforated board, nhưng cưa sắt cũng gần dễ như vậy. Đương nhiên bạn nên kẹp phần không dùng của board vào ê tô, không phải phần có gắn linh kiện. Và, hãy thử mạch trước khi cắt board.

![](images/fig275.png)

*Hình 14-5. Việc hàn đã hoàn tất và board đã được cắt.*

![](images/fig276.png)

*Hình 14-6. Astable multivibrator hoàn chỉnh lắp trên perforated board.*

## Các phương án dễ hơn

Có thể bạn cảm thấy nối các dây với nhau quá phiền phức. Không có cách nào tốt hơn sao?

Có, bạn có thể mua perforated board có nhiều mẫu đường mạch đồng khác nhau, như bố trí mô phỏng breadboard (breadboard-emulation) trong Hình 12-17. Bạn hàn mỗi lead vào lỗ của nó, và đường mạch đồng tạo kết nối cho bạn tới lead kế tiếp. Một lead chỉ cần một mối hàn, thay vì hai hay nhiều lead dùng chung một mối nối. Cách này dễ xử lý hơn, và kết quả gọn gàng hơn nhiều—nhưng, như tôi đã lưu ý trước đây, nó sẽ không nhỏ gọn bằng.

Một lựa chọn khác là tự đặt làm một bo mạch in (printed circuit board) đặt làm riêng (custom-fabricated), nhưng việc đó vượt quá phạm vi cuốn sách này.

## Sửa lỗi đi dây

Tôi đã gặp may với việc đi dây point-to-point cho astable multivibrator: Tôi không mắc lỗi đi dây nào, và nó chạy ngay lần đầu. Nếu bạn mắc lỗi, làm sao bạn gỡ một mối hàn?

Lau sạch đầu mỏ hàn, và dùng nó để gỡ bỏ càng nhiều thiếc hàn càng tốt. Bạn cũng có thể thử dùng bơm hút thiếc bóp cao su (rubber-bulb) trong Hình 12-8, hoặc dây bện trong Hình 12-9, nhưng tôi đã bày tỏ sự hoài nghi về những dụng cụ này.

Có lẽ bạn sẽ phải dùng kìm kẹp một sợi dây trong khi làm chảy phần thiếc hàn còn lại. Rồi bạn có thể kéo sợi dây ra.

Lỗi đi dây không phải là yếu tố duy nhất có thể khiến mạch không hoạt động. Tôi đã nhắc đến các vấn đề do thiếu nhiệt hoặc thiếu thiếc hàn, nhưng quá nhiều thiếc hàn cũng có thể gây vấn đề riêng. Nếu nó đã tạo một cầu nối giữa các dây không nên được nối, hãy dùng dao rọc giấy rạch hai đường song song trên thiếc hàn, và cạo bỏ phần nhỏ ở giữa chúng.

Tất cả những việc này sẽ dễ hơn nếu bạn có ánh sáng tốt.

## Cẩn thận: Mẩu dây văng

Hàm kìm cắt dây tạo ra một lực mạnh tăng lên đỉnh rồi đột ngột được giải phóng khi chúng cắt đứt dây. Lực này có thể chuyển thành chuyển động đột ngột của mẩu dây bị cắt. Một số dây tương đối mềm, không gây rủi ro, nhưng transistor và LED có xu hướng có dây cứng hơn. Những mẩu nhỏ có thể văng theo các hướng không đoán trước với tốc độ cao, gây nguy hiểm cho mắt khi bạn làm việc ở cự ly gần (close-up).

Kính mắt thông thường có thể bảo vệ bạn khi cắt dây. Nếu bạn không đeo kính, kính bảo hộ bằng nhựa là một biện pháp phòng ngừa hợp lý.

## Phát điên vì đơn vị đo

Tôi sẽ đi lạc đề ở đây sang một chủ đề mà tôi đã né tránh đến giờ: Các đơn vị đo lường.

Vì tôi tình cờ sống ở Mỹ, tôi chủ yếu dùng đơn vị inch—nhưng tôi lại nói LED có đường kính 5mm hoặc 3mm. Đây không phải sự thiếu nhất quán của tôi; nó phản ánh tình trạng mâu thuẫn của ngành điện tử, nơi bạn sẽ thấy cả inch lẫn milimét được dùng hằng ngày, thường ngay trong cùng một datasheet. Ví dụ, khoảng cách chân của chip surface-mount thường được đo bằng milimét, nhưng chip DIP through-hole vẫn có chân cách nhau 0.1”, và có lẽ sẽ mãi như vậy.

Phức tạp hơn nữa, ở nơi dùng inch, hai hệ thống khác nhau cùng tồn tại ở Mỹ. Ví dụ, độ dày kim loại có thể được đo bằng hệ inch thập phân (decimal-inch), khiến một tấm thép được mô tả là dày .016”. Tuy nhiên, mũi khoan lại được đo bằng hệ mà tôi sẽ gọi là inch phân số (fractional-inch), với bước tăng 1/64”. Một đặc điểm của hệ này là khi có hai phần 64 thì đó là 1/32”, và khi có hai phần 32 thì đó là 1/16”—và cứ thế. Do đó, 6/64” được viết là 3/32” còn 8/64” sẽ là 1/8”.

Người dân ở hầu hết các nước khác đã chuyển sang hệ mét từ lâu, nhưng Mỹ có vẻ ngần ngại thay đổi, và do đó tôi đã tạo bốn bảng ở hai trang tiếp theo để giúp bạn chuyển đổi từ hệ này sang hệ khác.

Bảng trong Hình 14-7 cho bạn thấy các giá trị inch phân số (fractional-inch) tương đương với phần trăm inch.

Hình 14-8 cho thấy các giá trị inch thập phân (decimal-inch) tương đương với hệ inch phân số (fractional-inch), vì bạn rất có thể gặp một số đo như 0.375”, và nếu bạn biết rằng nó bằng 3/8”, kiến thức đó có thể hữu ích.

Nhiều datasheet cho số đo bằng cả milimét lẫn inch, nhưng một số nay chỉ dùng milimét. Hình 14-9 cho phép chuyển đổi giữa milimét, phần trăm inch và phân số inch. Từ bảng này bạn có thể thấy rằng nếu cần khoan lỗ cho LED 5mm, mũi khoan 3/16” là khá phù hợp (thực ra, nó cho độ khít chặt hơn so với khi bạn khoan một lỗ đúng 5mm).

Một phiên bản phóng to của bảng trước được cho trong Hình 14-10, dùng phần mười milimét và phần nghìn inch. Bảng này xác nhận rằng nếu bạn muốn một slide switch có chân cắm vừa breadboard, khoảng cách 2.5mm chỉ nhỏ hơn 0.1” một chút xíu.

![](images/fig277.png)

*Hình 14-7. Chuyển đổi giữa phân số inch và phần trăm inch.*

![](images/fig278.png)

*Hình 14-8. Chuyển đổi giữa hệ inch thập phân (decimal-inch) và phân số inch.*

![](images/fig279.png)

*Hình 14-9. Chuyển đổi giữa phần trăm inch, milimét và phân số inch.*

![](images/fig280.png)

*Hình 14-10. Chuyển đổi các kích thước nhỏ hơn dùng phần nghìn inch, phần mười milimét và phân số inch.*
