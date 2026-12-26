# Thí nghiệm 13: Nướng một LED

Trong Thí nghiệm 2, tôi đã chỉ bạn cách làm cháy một LED. Điều thực sự xảy ra trong chuyến phiêu lưu nhỏ đó là dòng điện quá mức chạy qua LED tạo ra nhiệt quá mức, và chính nhiệt đã giết linh kiện.

Nếu nhiệt do điện gây ra có thể phá huỷ một LED, bạn có nghĩ nhiệt từ mỏ hàn cũng có thể làm điều tương tự không? Nghe có vẻ hợp lý, nhưng chỉ có một cách để chắc chắn tuyệt đối.

**Bạn sẽ cần:**

- Pin 9V và connector, hoặc adapter AC-DC 9V.

- Kìm mũi dài (Long-nosed) hoặc mũi nhọn (sharp-nosed).

- Mỏ hàn 15-watt.

- Tuỳ chọn: Mỏ hàn 30-watt.

- LED, 3mm (1).

- Resistor 470-ohm (1).

- Helping Hands để giữ vật đang làm.

- Kẹp cá sấu đồng nguyên chất (Pure-copper) (1).

Tôi khuyên dùng LED 3mm cho thí nghiệm này, vì nó dễ bị hỏng do nhiệt hơn LED 5mm. Tôi chọn một chiếc màu vàng, vì nó dễ chụp ảnh hơn chiếc màu đỏ. Bạn có thể dùng bất kỳ màu nào bạn có.

Mục đích của bạn là nghiên cứu tác động của nhiệt, và điều này có nghĩa là bạn cần biết nhiệt đi đâu. Với suy nghĩ đó, bạn sẽ không dùng breadboard, vì các tiếp điểm bên trong board sẽ hấp thụ một lượng nhiệt không xác định. Tôi cũng không muốn bạn dùng test lead gần LED, vì chúng cũng sẽ hấp thụ nhiệt.

Thay vào đó, hãy dùng kìm mũi nhọn (sharp-nosed) để uốn một lead của LED thành một cái móc nhỏ, và làm tương tự với lead của một resistor 470-ohm.

Hình 13-1 cho thấy cách bố trí. Để giảm thiểu thất thoát nhiệt qua dẫn nhiệt, resistor treo lủng lẳng từ một lead của LED, và dây power-supply treo từ resistor. Trọng lực sẽ đủ để giữ mọi thứ với nhau.

Thân nhựa của LED được kẹp trong một kẹp cá sấu của Helping Hand. Nhựa không phải là chất dẫn nhiệt tốt, nên thấu kính của LED sẽ không mất nhiều nhiệt qua dẫn nhiệt.

Đặt 9V vào, và LED của bạn sẽ sáng rực. Chờ cho đến khi mỏ hàn 15W nóng hẳn, rồi giữ chặt đầu mỏ vào một lead của LED đang sáng.

![](images/fig268.png)

*Hình 13-1. Sẵn sàng đo khả năng chịu nhiệt của một LED vàng 3mm.*

Sau khoảng 15 giây, bạn sẽ thấy LED bắt đầu “chịu khổ”. Thêm 15 giây nữa, và nó mờ dần như một tàn than sắp tắt, như trong Hình 13-2.

LED của bạn đã hy sinh để thoả mãn nhu cầu tri thức. Đó là một cái chết vinh quang. Hãy để nó yên nghỉ trong thùng rác, và thay bằng một LED mới, chiếc mà chúng ta sẽ cố đối xử tử tế hơn. Nối nó như trước, nhưng lần này thêm một kẹp cá sấu bằng đồng cỡ đầy đủ (full-size) giữa đầu mỏ hàn và LED. Lần này, bạn sẽ có thể giữ mỏ hàn tại chỗ suốt hai phút mà không làm cháy LED.

## Nhiệt đi đâu

Hãy hình dung nhiệt chảy ra qua đầu mỏ hàn, vào sợi dây dẫn đến LED—chỉ có điều nhiệt gặp kẹp cá sấu trên đường đi, như trong Hình 13-3. Nhiệt ưu tiên chảy vào kẹp đồng, để LED không bị hại, vì đồng dẫn nhiệt tốt hơn nhiều so với vỏ nhựa của LED.

![](images/fig269.png)

*Hình 13-2. Sau khi cấp nhiệt 15 giây bằng mỏ hàn 15-watt.*

Ta có thể nói kẹp cá sấu đã hoạt động như một *heat sink* (tản nhiệt).

Kẹp cá sấu bằng đồng có thể hoạt động tốt hơn kẹp cá sấu thép mạ niken (nickel-plated) thông thường, vì đồng dẫn nhiệt rất tốt.

Vì làm cháy linh kiện có thể rất bực mình (nhất là nếu bạn không có linh kiện dự phòng), tôi chơi an toàn và dùng heat sink nếu phải đặt mỏ hàn 15-watt cực gần một chất bán dẫn trong 20 giây hoặc lâu hơn.

Nếu bạn dùng mỏ hàn 30-watt với linh kiện mỏng manh, heat sink là bắt buộc.

![](images/fig270.png)

*Hình 13-3. Cách một kẹp cá sấu bằng đồng dẫn nhiệt ra khỏi LED.*
