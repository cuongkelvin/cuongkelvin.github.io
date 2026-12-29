# Chương 4: SWITCH (SWITCHES)

## 4.1 Các loại switch

Switch điện là bất kỳ thiết bị nào dùng để ngắt dòng electron trong mạch. Về bản chất, switch là thiết bị nhị phân: chúng hoặc bật hoàn toàn (”đóng”) hoặc tắt hoàn toàn (”hở”). Có nhiều loại switch khác nhau, và ta sẽ tìm hiểu một số loại trong chương này.

Dù có vẻ lạ khi đề cập chủ đề điện cơ bản này ở giai đoạn muộn như vậy trong bộ sách, tôi làm thế vì các chương tiếp theo tìm hiểu một lĩnh vực công nghệ digital cũ hơn dựa trên các tiếp điểm switch cơ khí thay vì mạch cổng bán dẫn (solid-state), và cần hiểu kỹ các loại switch để làm việc đó. Học chức năng của các mạch dùng switch (switch-based) cùng lúc với học về cổng logic bán dẫn (solid-state) làm cho cả hai chủ đề dễ nắm hơn, và tạo tiền đề cho trải nghiệm học tốt hơn về đại số Boole, phần toán học đằng sau mạch logic digital.

Loại switch đơn giản nhất là loại trong đó hai dây dẫn điện được đưa tới tiếp xúc với nhau nhờ chuyển động của một cơ cấu tác động. Các switch khác phức tạp hơn, chứa mạch điện tử có thể bật hoặc tắt tuỳ theo một kích thích vật lý nào đó (như ánh sáng hay từ trường) được cảm nhận. Trong mọi trường hợp, đầu ra cuối cùng của bất kỳ switch nào sẽ là (ít nhất) một cặp cực nối dây (wire-connection), hoặc được nối với nhau bởi cơ cấu tiếp điểm bên trong switch (”đóng”), hoặc không được nối với nhau (”hở”).

Bất kỳ switch nào được thiết kế để con người thao tác đều thường được gọi là *switch tay* (*hand switch*), và chúng được sản xuất với nhiều loại:

![](images/p113_1.png)

Switch gạt (toggle switch) được tác động bằng một cần gạt nghiêng ở một trong hai hay nhiều vị trí. Công tắc đèn thông dụng dùng trong hệ thống điện gia đình là một ví dụ về switch gạt. Hầu hết switch gạt sẽ đứng yên ở bất kỳ vị trí nào của cần gạt, trong khi số khác có cơ cấu lò xo bên trong đưa cần gạt về một vị trí *bình thường* (*normal*) nhất định, cho phép cái gọi là hoạt động ”nhấn nhả” (”momentary”).

![](images/p113_2.png)

Switch nút nhấn (pushbutton switch) là thiết bị hai vị trí (two-position) được tác động bằng một nút được nhấn và nhả. Hầu hết switch nút nhấn có cơ cấu lò xo bên trong đưa nút về vị trí ”ra”, hay ”không nhấn”, cho hoạt động nhấn nhả. Một số switch nút nhấn sẽ chốt luân phiên bật hoặc tắt sau mỗi lần nhấn nút. Các switch nút nhấn khác sẽ ở vị trí ”vào”, hay ”đã nhấn”, cho đến khi nút được kéo ra. Loại switch nút nhấn sau cùng này thường có nút hình nấm (mushroom-shaped) để dễ thao tác đẩy-kéo (push-pull).

![](images/p113_3.png)

Switch chọn (selector switch) được tác động bằng một núm xoay hoặc một loại cần gạt nào đó để chọn một trong hai hay nhiều vị trí. Cũng như switch gạt, switch chọn có thể đứng yên ở bất kỳ vị trí nào hoặc có cơ cấu lò xo hồi vị (spring-return) cho hoạt động nhấn nhả.

![](images/p113_4.png)

Switch joystick được tác động bằng một cần gạt có thể di chuyển tự do theo nhiều trục chuyển động. Một hoặc nhiều trong số vài cơ cấu tiếp điểm switch được tác động tuỳ theo cần gạt được đẩy về hướng nào, và đôi khi tuỳ theo nó được đẩy *xa* bao nhiêu. Ký hiệu vòng tròn và chấm (circle-and-dot) trên ký hiệu switch biểu thị hướng chuyển động của cần joystick cần thiết để tác động tiếp điểm. Switch tay joystick thường được dùng để điều khiển cần cẩu và robot.

Một số switch được thiết kế riêng để vận hành bằng chuyển động của máy móc thay vì bằng tay người vận hành. Các switch vận hành bằng chuyển động (motion-operated) này thường được gọi là *switch hành trình* (*limit switches*), vì chúng thường được dùng để giới hạn chuyển động của máy bằng cách cắt power tác động tới một bộ phận nếu nó di chuyển quá xa. Cũng như switch tay, switch hành trình có nhiều loại:

![](images/p114_1.png)

Các switch hành trình này rất giống switch tay gạt hoặc switch chọn chắc chắn, được gắn một cần gạt do bộ phận máy đẩy. Thường thì đầu cần gạt được gắn một ổ lăn con lăn nhỏ, để cần gạt không bị mòn do tiếp xúc lặp đi lặp lại với bộ phận máy.

![](images/p114_2.png)

Switch tiệm cận (proximity switch) cảm nhận sự tiến lại gần của một bộ phận máy bằng kim loại nhờ từ trường hoặc trường điện từ tần số cao (high-frequency). Switch tiệm cận đơn giản dùng một nam châm vĩnh cửu để tác động một cơ cấu switch kín bất cứ khi nào bộ phận máy tới gần (thường từ 1 inch trở xuống). Switch tiệm cận phức tạp hơn hoạt động như máy dò kim loại, cấp cho một cuộn dây dòng điện tần số cao (high-frequency) và theo dõi bằng điện tử độ lớn của dòng điện đó. Nếu một bộ phận kim loại (không nhất thiết có từ tính) tới đủ gần cuộn dây, dòng điện sẽ tăng và kích hoạt mạch theo dõi. Ký hiệu switch tiệm cận được trình bày ở đây thuộc loại điện tử, như được biểu thị bởi hộp hình thoi (diamond-shaped) bao quanh switch. Một switch tiệm cận không điện tử (non-electronic) sẽ dùng cùng ký hiệu với switch hành trình tác động bằng cần gạt (lever-actuated).

Một dạng switch tiệm cận khác là switch quang, gồm một nguồn sáng và một tế bào quang điện. Vị trí của máy được phát hiện nhờ chùm sáng bị chặn hoặc bị phản xạ. Switch quang cũng hữu ích trong các ứng dụng an toàn, nơi chùm sáng có thể được dùng để phát hiện người đi vào khu vực nguy hiểm.

Trong nhiều quy trình công nghiệp, cần theo dõi các đại lượng vật lý khác nhau bằng switch. Những switch như vậy có thể được dùng để phát báo động, cho biết một biến quy trình đã vượt quá thông số bình thường, hoặc có thể được dùng để dừng quy trình hay thiết bị nếu các biến đó đạt đến mức nguy hiểm hay phá huỷ. Có nhiều loại switch quy trình (process switch) khác nhau:

![](images/p114_3.png)

Các switch này cảm nhận tốc độ quay của một trục, hoặc bằng cơ cấu quả văng ly tâm gắn trên trục, hoặc bằng một kiểu phát hiện chuyển động trục không tiếp xúc (non-contact) nào đó như quang học hay từ tính.

![](images/p114_4.png)

Áp suất khí hoặc chất lỏng có thể được dùng để tác động một cơ cấu switch nếu áp suất đó được đặt lên một piston, màng ngăn hay ống xếp, những thứ biến đổi áp suất thành lực cơ học.

![](images/p115_1.png)

Một cơ cấu cảm biến nhiệt độ (temperature-sensing) rẻ tiền là ”thanh lưỡng kim” (”bimetallic strip”): một dải mỏng gồm hai kim loại ghép sát lưng nhau (back-to-back), mỗi kim loại có hệ số giãn nở nhiệt khác nhau. Khi thanh nóng lên hoặc nguội đi, sự khác biệt về tốc độ giãn nở nhiệt giữa hai kim loại làm nó bị uốn cong. Sự uốn cong của thanh khi đó có thể được dùng để tác động một cơ cấu tiếp điểm switch. Các switch nhiệt độ khác dùng một bầu đồng thau chứa chất lỏng hoặc khí, với một ống nhỏ nối bầu tới một switch cảm biến áp suất (pressure-sensing). Khi bầu được làm nóng, khí hoặc chất lỏng giãn nở, tạo ra sự tăng áp suất rồi tác động cơ cấu switch.

![](images/p115_2.png)

Một vật nổi có thể được dùng để tác động một cơ cấu switch khi mức chất lỏng trong bồn dâng qua một điểm nhất định. Nếu chất lỏng dẫn điện, bản thân chất lỏng có thể được dùng làm dây dẫn để bắc cầu giữa hai que dò kim loại cắm vào bồn ở độ sâu yêu cầu. Kỹ thuật dẫn điện này thường được triển khai với một relay có thiết kế đặc biệt, được kích bởi một lượng dòng điện nhỏ qua chất lỏng dẫn điện. Trong hầu hết các trường hợp, chuyển mạch toàn bộ dòng tải của mạch qua chất lỏng là không thực tế và nguy hiểm.

Switch mức cũng có thể được thiết kế để phát hiện mức vật liệu rắn như dăm gỗ, ngũ cốc, than hay thức ăn gia súc trong silo, thùng chứa hay phễu chứa. Một thiết kế phổ biến cho ứng dụng này là một bánh xe cánh gạt nhỏ, đặt vào thùng ở độ cao mong muốn, được một động cơ điện nhỏ quay chậm. Khi vật liệu rắn lấp đầy thùng tới độ cao đó, vật liệu ngăn bánh xe cánh gạt quay. Phản ứng mô-men xoắn của động cơ nhỏ khi đó kích hoạt cơ cấu switch. Một thiết kế khác dùng một chạc kim loại hình ”âm thoa” (”tuning fork”), cắm vào thùng từ bên ngoài ở độ cao mong muốn. Chạc được làm rung ở tần số cộng hưởng của nó bởi một mạch điện tử và cụm cuộn dây nam châm/nam châm điện. Khi thùng đầy tới độ cao đó, vật liệu rắn làm tắt dần rung động của chạc, và sự thay đổi biên độ và/hoặc tần số rung động được mạch điện tử phát hiện.

![](images/p115_3.png)

Được lắp vào đường ống, switch lưu lượng sẽ phát hiện mọi lưu lượng khí hoặc chất lỏng vượt quá một ngưỡng nhất định, thường nhờ một cánh gạt hoặc lá cánh nhỏ bị dòng chảy đẩy. Các switch lưu lượng khác được chế tạo như switch chênh áp, đo độ sụt áp qua một chỗ thắt được làm sẵn trong đường ống.

Một loại switch mức khác, thích hợp để phát hiện chất lỏng hoặc vật liệu rắn, là switch hạt nhân. Gồm một vật liệu nguồn phóng xạ và một đầu dò bức xạ, cả hai được gắn hai bên đường kính của một bồn chứa vật liệu rắn hoặc lỏng. Bất kỳ độ cao vật liệu nào vượt quá mức của bố trí nguồn/đầu dò sẽ làm suy giảm cường độ bức xạ tới đầu dò. Sự giảm bức xạ ở đầu dò này có thể được dùng để kích một cơ cấu relay nhằm tạo một tiếp điểm switch cho việc đo, điểm báo động, hoặc thậm chí điều khiển mức bồn.

![](images/p116_1.png)

Cả nguồn lẫn đầu dò đều nằm bên ngoài bồn, hoàn toàn không xâm nhập gì ngoại trừ chính thông lượng bức xạ. Các nguồn phóng xạ được dùng khá yếu và không gây mối đe doạ sức khoẻ trước mắt cho nhân viên vận hành hay bảo trì.

Như thường lệ, thường có nhiều hơn một cách triển khai switch để theo dõi một quy trình vật lý hay làm bộ điều khiển cho người vận hành. Thường không có một switch ”hoàn hảo” duy nhất cho bất kỳ ứng dụng nào, dù rõ ràng một số switch có những ưu điểm nhất định so với số khác. Switch phải được chọn khớp một cách thông minh với nhiệm vụ để hoạt động hiệu quả và tin cậy.

- **ÔN TẬP:**
- *Switch* là một thiết bị điện, thường là cơ điện, dùng để điều khiển sự thông mạch giữa hai điểm.
- Switch *tay* (*Hand*) được tác động bằng tay người.
- Switch *hành trình* (*Limit*) được tác động bằng chuyển động của máy.
- Switch *quy trình* (*Process*) được tác động bởi những thay đổi trong một quy trình vật lý nào đó (nhiệt độ, mức, lưu lượng, v.v.).

## 4.2 Thiết kế tiếp điểm switch

Một switch có thể được chế tạo với bất kỳ cơ cấu nào đưa hai dây dẫn tới tiếp xúc với nhau theo cách có kiểm soát. Việc này có thể đơn giản như để hai sợi dây đồng chạm vào nhau nhờ chuyển động của một cần gạt, hoặc đẩy trực tiếp hai dải kim loại tiếp xúc nhau. Tuy nhiên, một thiết kế switch tốt phải chắc chắn và tin cậy, và tránh để người vận hành có nguy cơ bị điện giật. Vì vậy, thiết kế switch công nghiệp hiếm khi thô sơ như vậy.

Các bộ phận dẫn điện trong switch dùng để đóng và ngắt kết nối điện được gọi là *tiếp điểm* (*contacts*). Tiếp điểm thường được làm bằng bạc hoặc hợp kim bạc-cadmium (silver-cadmium), có tính dẫn điện không bị suy giảm đáng kể bởi ăn mòn hay oxy hoá bề mặt. Tiếp điểm vàng có khả năng chống ăn mòn tốt nhất, nhưng bị hạn chế về khả năng mang dòng điện (current-carrying) và có thể bị ”hàn nguội” nếu được ép vào nhau với lực cơ học lớn. Dù chọn kim loại nào, tiếp điểm switch cũng được dẫn hướng bởi một cơ cấu bảo đảm tiếp xúc vuông góc và đều, để có độ tin cậy tối đa và điện trở tối thiểu.

Những tiếp điểm như thế này có thể được chế tạo để chịu lượng dòng điện cực lớn, lên tới hàng nghìn ampe trong một số trường hợp. Các yếu tố giới hạn khả năng chịu dòng của tiếp điểm switch như sau:

- Nhiệt sinh ra bởi dòng điện qua tiếp điểm kim loại (khi đóng).
- Tia lửa phát sinh khi tiếp điểm mở ra hoặc đóng lại.
- Điện áp trên tiếp điểm switch đang hở (khả năng dòng điện nhảy qua khe hở).

Một nhược điểm lớn của tiếp điểm switch chuẩn là tiếp điểm bị phơi ra không khí xung quanh. Trong môi trường phòng điều khiển sạch sẽ, gọn gàng (control-room), điều này nói chung không phải là vấn đề. Tuy nhiên, hầu hết các môi trường công nghiệp không lành tính như vậy. Sự có mặt của hoá chất ăn mòn trong không khí có thể làm tiếp điểm xuống cấp và hỏng sớm. Còn rắc rối hơn nữa là khả năng tia lửa thường xuyên ở tiếp điểm làm bắt cháy các hoá chất dễ cháy hoặc dễ nổ.

Khi tồn tại những mối lo ngại về môi trường như vậy, có thể xem xét các loại tiếp điểm khác cho các switch nhỏ. Những loại tiếp điểm khác này được bịt kín, không tiếp xúc với không khí bên ngoài, nên không gặp các vấn đề phơi nhiễm như tiếp điểm chuẩn.

Một loại switch tiếp điểm kín (sealed-contact) phổ biến là switch thuỷ ngân. Thuỷ ngân là một nguyên tố kim loại, ở thể lỏng ở nhiệt độ phòng. Là kim loại, nó có tính dẫn điện tuyệt vời. Là chất lỏng, nó có thể được đưa tới tiếp xúc với các que kim loại (để đóng mạch) bên trong một buồng kín chỉ bằng cách nghiêng buồng sao cho các que nằm ở đáy. Nhiều switch công nghiệp dùng các ống thuỷ tinh nhỏ chứa thuỷ ngân, nghiêng về một phía để đóng tiếp điểm và nghiêng về phía kia để mở. Ngoài các vấn đề vỡ ống và tràn thuỷ ngân (là chất độc), và dễ bị ảnh hưởng bởi rung động, các thiết bị này là một lựa chọn thay thế tuyệt vời cho tiếp điểm switch hở ra không khí (open-air) ở bất cứ nơi nào lo ngại vấn đề phơi nhiễm môi trường.

Ở đây, một switch thuỷ ngân (thường được gọi là switch *nghiêng* (*tilt* switch)) được trình bày ở vị trí hở, khi thuỷ ngân không tiếp xúc với hai tiếp điểm kim loại ở đầu kia của bầu thuỷ tinh:

![](images/p118_1.png)

Ở đây, cùng switch đó được trình bày ở vị trí đóng. Trọng lực giờ giữ thuỷ ngân lỏng tiếp xúc với hai tiếp điểm kim loại, tạo sự thông mạch điện từ tiếp điểm này sang tiếp điểm kia:

![](images/p118_2.png)

Tiếp điểm switch thuỷ ngân không thực tế để chế tạo kích thước lớn, nên bạn thường sẽ thấy những tiếp điểm như vậy có định mức không quá vài ampe và không quá 120 volt. Tất nhiên có những ngoại lệ, nhưng đây là các giới hạn phổ biến.

Một loại switch tiếp điểm kín (sealed-contact) khác là switch lưỡi gà từ (magnetic reed switch). Cũng như switch thuỷ ngân, tiếp điểm của switch lưỡi gà nằm bên trong một ống kín. Không như switch thuỷ ngân dùng kim loại lỏng làm môi trường tiếp xúc, switch lưỡi gà đơn giản là một cặp dải kim loại có từ tính rất mỏng (do đó có tên ”lưỡi gà” (”reed”)) được đưa tới tiếp xúc với nhau bằng cách đặt một từ trường mạnh bên ngoài ống kín. Nguồn từ trường trong loại switch này thường là một nam châm vĩnh cửu, được cơ cấu tác động đưa lại gần hoặc ra xa ống. Do kích thước nhỏ của các lưỡi gà, loại tiếp điểm này thường có định mức dòng điện và điện áp thấp hơn switch thuỷ ngân trung bình. Tuy nhiên, switch lưỡi gà thường chịu rung động tốt hơn tiếp điểm thuỷ ngân, vì không có chất lỏng nào bên trong ống để văng tung toé.

Thường thấy định mức điện áp và dòng điện của tiếp điểm switch đa dụng (general-purpose) lớn hơn trên bất kỳ switch hay relay nào nếu power điện được chuyển mạch là AC thay vì DC. Lý do là xu hướng tự dập tắt (self-extinguishing) của hồ quang dòng điện xoay chiều (alternating-current) qua khe không khí. Vì dòng điện lưới 60 Hz thực ra dừng lại và đảo chiều 120 lần mỗi giây, nên có nhiều cơ hội để không khí bị ion hoá của hồ quang mất đủ nhiệt để ngừng dẫn dòng điện, tới mức hồ quang sẽ không bắt lại (re-start) ở đỉnh điện áp tiếp theo. Ngược lại, DC là một dòng electron liên tục, không gián đoạn, có xu hướng duy trì hồ quang qua khe không khí tốt hơn nhiều. Vì vậy, tiếp điểm switch thuộc bất kỳ loại nào cũng bị mòn nhiều hơn khi chuyển mạch một giá trị dòng điện một chiều nhất định so với cùng giá trị dòng điện xoay chiều. Vấn đề chuyển mạch DC trở nên nghiêm trọng hơn khi tải có lượng điện cảm đáng kể, vì sẽ có điện áp rất cao sinh ra trên tiếp điểm switch khi mạch bị mở (inductor cố hết sức duy trì dòng điện trong mạch ở cùng độ lớn như khi switch đóng).

Với cả AC lẫn DC, hồ quang ở tiếp điểm có thể được giảm thiểu bằng cách thêm một mạch ”snubber” (một capacitor và một resistor mắc nối tiếp) song song với tiếp điểm, như thế này:

![](images/p119_1.png)

Sự tăng đột ngột điện áp trên tiếp điểm switch do tiếp điểm mở ra sẽ được làm dịu bởi tác động nạp điện của capacitor (capacitor chống lại sự tăng điện áp bằng cách lấy dòng điện). Resistor giới hạn lượng dòng điện mà capacitor sẽ xả qua tiếp điểm khi nó đóng lại. Nếu không có resistor, capacitor thực ra có thể làm hồ quang khi tiếp điểm đóng còn tệ hơn hồ quang khi tiếp điểm mở mà không có capacitor! Mặc dù phần bổ sung này cho mạch giúp giảm hồ quang tiếp điểm, nó không phải không có nhược điểm: một cân nhắc hàng đầu là khả năng tổ hợp capacitor/resistor bị hỏng (ngắn mạch) tạo đường cho electron chạy qua mạch mọi lúc, kể cả khi tiếp điểm hở và không muốn có dòng điện. Rủi ro của hỏng hóc này, và mức độ nghiêm trọng của hậu quả kéo theo, phải được cân nhắc so với sự mòn tiếp điểm tăng lên (và hỏng tiếp điểm không tránh khỏi) khi không có mạch snubber.

Việc dùng snubber trong mạch switch DC chẳng có gì mới: các nhà sản xuất ô tô đã làm điều này nhiều năm trên hệ thống đánh lửa động cơ, giảm thiểu hồ quang qua các ”vít” tiếp điểm switch (”points”) trong bộ chia điện bằng một capacitor nhỏ gọi là *condenser* (tụ). Như bất kỳ thợ máy nào cũng có thể nói với bạn, tuổi thọ của ”vít” bộ chia điện liên quan trực tiếp đến việc condenser hoạt động tốt đến đâu.

Với tất cả những thảo luận về việc giảm hồ quang tiếp điểm switch này, người ta có thể nghĩ rằng ít dòng điện hơn luôn tốt hơn cho switch cơ khí. Tuy nhiên, điều này không nhất thiết đúng. Người ta đã thấy rằng một lượng nhỏ hồ quang định kỳ thực ra có thể tốt cho tiếp điểm switch, vì nó giữ cho bề mặt tiếp điểm sạch khỏi những lượng nhỏ bụi bẩn và ăn mòn. Nếu một tiếp điểm switch cơ khí hoạt động với quá ít dòng điện, tiếp điểm sẽ có xu hướng tích tụ điện trở quá mức và có thể hỏng sớm! Lượng dòng điện tối thiểu cần thiết để giữ cho tiếp điểm switch cơ khí ở tình trạng tốt này được gọi là *dòng làm ướt* (*wetting current*).

Thông thường, định mức dòng làm ướt của switch thấp hơn nhiều so với định mức dòng điện tối đa của nó, và thấp hơn hẳn dòng tải hoạt động bình thường trong một hệ thống được thiết kế đúng. Tuy nhiên, có những ứng dụng mà tiếp điểm switch cơ khí có thể phải thường xuyên xử lý dòng điện dưới giới hạn dòng làm ướt bình thường (chẳng hạn, nếu một switch chọn cơ khí cần mở hoặc đóng một mạch logic digital hay mạch điện tử analog mà giá trị dòng điện cực nhỏ). Trong những ứng dụng này, rất nên chỉ định tiếp điểm switch mạ vàng (gold-plated). Vàng là kim loại ”quý” và không bị ăn mòn như các kim loại khác. Nhờ đó, những tiếp điểm như vậy có yêu cầu dòng làm ướt cực thấp. Tiếp điểm hợp kim bạc hoặc đồng thông thường sẽ không hoạt động tin cậy nếu dùng trong chế độ dòng thấp (low-current) như vậy!

- **ÔN TẬP:**
- Các bộ phận của switch chịu trách nhiệm đóng và ngắt sự thông mạch điện được gọi là ”tiếp điểm”. Thường được làm bằng hợp kim kim loại chống ăn mòn (corrosion-resistant), các tiếp điểm được đưa chạm vào nhau bởi một cơ cấu giúp duy trì sự thẳng hàng và khoảng cách phù hợp.
- Switch thuỷ ngân dùng một khối kim loại thuỷ ngân lỏng làm tiếp điểm di động. Được bịt kín trong ống thuỷ tinh, tia lửa của tiếp điểm thuỷ ngân được cách ly khỏi môi trường bên ngoài, làm cho loại switch này lý tưởng cho các môi trường có thể chứa hơi dễ nổ.
- Switch lưỡi gà là một loại thiết bị tiếp điểm kín (sealed-contact) khác, tiếp xúc được tạo bởi hai ”lưỡi gà” kim loại mỏng bên trong một ống thuỷ tinh, được kéo lại với nhau dưới tác động của một từ trường bên ngoài.
- Tiếp điểm switch chịu áp lực lớn hơn khi chuyển mạch DC so với AC. Điều này chủ yếu do bản chất tự dập tắt (self-extinguishing) của hồ quang AC.
- Một mạng resistor-capacitor gọi là ”snubber” có thể được mắc song song với tiếp điểm switch để giảm hồ quang tiếp điểm.
- *Dòng làm ướt* là lượng dòng điện tối thiểu mà tiếp điểm switch cần mang để có thể tự làm sạch (self-cleaning). Thông thường giá trị này thấp hơn nhiều so với định mức dòng điện tối đa của switch.

## 4.3 Trạng thái ”bình thường” của tiếp điểm và trình tự đóng/ngắt

Bất kỳ loại tiếp điểm switch nào cũng có thể được thiết kế sao cho tiếp điểm ”đóng” (thiết lập sự thông mạch) khi được tác động, hoặc ”mở” (ngắt sự thông mạch) khi được tác động. Với các switch có cơ cấu lò xo hồi vị (spring-return) bên trong, vị trí mà lò xo đưa nó về khi không có lực tác dụng được gọi là vị trí *bình thường* (*normal*). Vì vậy, tiếp điểm hở ở vị trí này được gọi là *thường hở* (*normally open*), và tiếp điểm đóng ở vị trí này được gọi là *thường đóng* (*normally closed*).

Với switch quy trình, vị trí hay trạng thái bình thường là trạng thái của switch khi không có tác động nào của quy trình lên nó. Một cách dễ để xác định trạng thái bình thường của một switch quy trình là xét trạng thái của switch khi nó nằm trên kệ kho, chưa lắp đặt. Dưới đây là một số ví dụ về trạng thái ”bình thường” của switch quy trình:

- **Switch tốc độ**: Trục không quay
- **Switch áp suất**: Áp suất tác dụng bằng không
- **Switch nhiệt độ**: Nhiệt độ môi trường (nhiệt độ phòng)
- **Switch mức**: Bồn hoặc thùng rỗng
- **Switch lưu lượng**: Lưu lượng chất lỏng bằng không

Điều quan trọng là phân biệt giữa trạng thái ”bình thường” của switch và cách dùng ”bình thường” của nó trong một quy trình đang vận hành. Hãy xét ví dụ một switch lưu lượng chất lỏng dùng làm báo động lưu lượng thấp (low-flow) trong một hệ thống nước làm mát. Trạng thái bình thường, hay vận hành đúng (properly-operating), của hệ thống nước làm mát là có dòng chất làm mát khá ổn định chảy qua đường ống này. Nếu ta muốn tiếp điểm của switch lưu lượng *đóng* khi mất dòng chất làm mát (để hoàn thành một mạch điện kích hoạt còi báo động, chẳng hạn), ta sẽ muốn dùng một switch lưu lượng có tiếp điểm *thường đóng* (*normally-closed*) thay vì thường hở (normally-open). Khi có đủ lưu lượng qua đường ống, tiếp điểm của switch bị đẩy mở; khi lưu lượng giảm xuống mức thấp bất thường, tiếp điểm trở về trạng thái bình thường (đóng). Điều này dễ gây nhầm lẫn nếu bạn nghĩ ”bình thường” là trạng thái thường ngày của quy trình, nên hãy luôn nghĩ về trạng thái ”bình thường” của switch là trạng thái của nó khi nằm trên kệ.

Ký hiệu sơ đồ mạch cho switch thay đổi theo mục đích và cách tác động của switch. Tiếp điểm switch thường hở (normally-open) được vẽ sao cho biểu thị một kết nối hở, sẵn sàng đóng khi được tác động. Ngược lại, switch thường đóng (normally-closed) được vẽ như một kết nối đóng sẽ bị mở khi được tác động. Hãy xem các ký hiệu sau:

![](images/p121_1.png)

Cũng có một ký hiệu chung cho bất kỳ tiếp điểm switch nào, dùng một cặp đường thẳng đứng để biểu diễn các điểm tiếp xúc trong switch. Tiếp điểm thường hở (Normally-open) được biểu thị bằng hai đường không chạm nhau, còn tiếp điểm thường đóng (normally-closed) được biểu thị bằng một đường chéo bắc cầu giữa hai đường. Hãy so sánh hai ký hiệu:

![](images/p121_2.png)

Switch bên trái sẽ đóng khi được tác động, và sẽ hở khi ở vị trí ”bình thường” (không bị tác động). Switch bên phải sẽ mở khi được tác động, và đóng ở vị trí ”bình thường” (không bị tác động). Nếu switch được biểu thị bằng các ký hiệu chung này, loại switch thường sẽ được ghi chú bằng chữ ngay cạnh ký hiệu. Xin lưu ý rằng *không* được nhầm ký hiệu bên trái với ký hiệu capacitor. Nếu cần biểu diễn một capacitor trong sơ đồ logic điều khiển, nó sẽ được vẽ như thế này:

![](images/p122_1.png)

Trong ký hiệu điện tử chuẩn, hình vẽ trên được dành cho capacitor có cực tính (polarity-sensitive). Trong ký hiệu logic điều khiển, ký hiệu capacitor này được dùng cho *bất kỳ* loại capacitor nào, kể cả khi capacitor không có cực tính, để phân biệt rõ ràng với tiếp điểm switch thường hở (normally-open).

Với switch chọn nhiều vị trí (multiple-position), phải xem xét thêm một yếu tố thiết kế khác: đó là trình tự ngắt các kết nối cũ và đóng các kết nối mới khi switch được chuyển từ vị trí này sang vị trí khác, với tiếp điểm di động chạm vào nhiều tiếp điểm cố định theo trình tự.

![](images/p122_2.png)

Switch chọn ở trên chuyển một cần tiếp điểm chung tới một trong năm vị trí khác nhau, để tiếp xúc với các dây được đánh số từ 1 đến 5. Cấu hình phổ biến nhất của một switch nhiều vị trí như thế này là cấu hình mà tiếp xúc với một vị trí bị ngắt *trước khi* tiếp xúc với vị trí kế tiếp được đóng. Cấu hình này được gọi là *ngắt-trước-đóng* (*break-before-make*). Lấy ví dụ, nếu switch được đặt ở vị trí số 3 và xoay chậm theo chiều kim đồng hồ, cần tiếp điểm sẽ rời vị trí số 3, mở mạch đó, di chuyển tới một vị trí giữa số 3 và số 4 (cả hai đường mạch đều hở), rồi chạm vào vị trí số 4, đóng mạch đó.

Có những ứng dụng không thể chấp nhận việc mạch nối với dây ”chung” bị hở hoàn toàn vào bất kỳ thời điểm nào. Với ứng dụng như vậy, có thể chế tạo một thiết kế switch *đóng-trước-ngắt* (*make-before-break*), trong đó cần tiếp điểm di động thực sự bắc cầu giữa hai vị trí tiếp xúc (giữa số 3 và số 4, trong tình huống trên) khi nó di chuyển giữa các vị trí. Sự đánh đổi ở đây là mạch phải chịu được việc switch đóng giữa các tiếp điểm ở vị trí kề nhau (1 và 2, 2 và 3, 3 và 4, 4 và 5) khi núm chọn được xoay từ vị trí này sang vị trí khác. Một switch như vậy được trình bày ở đây:

![](images/p122_3.png)

Khi (các) tiếp điểm di động có thể được đưa tới một trong nhiều vị trí có tiếp điểm cố định, các vị trí đó đôi khi được gọi là *ngả* (*throws*). Số tiếp điểm di động đôi khi được gọi là *cực* (*poles*). Cả hai switch chọn ở trên, với một tiếp điểm di động và năm tiếp điểm cố định, đều được gọi là switch ”một cực, năm ngả” (”single-pole, five-throw”).

Nếu hai switch một cực, năm ngả (single-pole, five-throw) giống hệt nhau được ghép cơ khí với nhau để chúng được tác động bởi cùng một cơ cấu, toàn bộ cụm sẽ được gọi là switch ”hai cực, năm ngả” (”double-pole, five-throw”):

![](images/p123_1.png)

Dưới đây là một vài cấu hình switch phổ biến và ký hiệu viết tắt của chúng:

![](images/p123_2.png)

![](images/p124_1.png)

- **ÔN TẬP:**
- Trạng thái *bình thường* của switch là trạng thái khi nó không bị tác động. Với switch quy trình, đây là trạng thái của nó khi nằm trên kệ, chưa lắp đặt.
- Switch hở khi không bị tác động được gọi là *thường hở* (*normally-open*). Switch đóng khi không bị tác động được gọi là *thường đóng* (*normally-closed*). Đôi khi các thuật ngữ ”normally-open” và ”normally-closed” lần lượt được viết tắt là N.O. và N.C.
- Ký hiệu chung cho tiếp điểm switch N.O. và N.C. như sau:
- ![](images/p124_2.png)
- Switch nhiều vị trí có thể là ngắt-trước-đóng (break-before-make) (phổ biến nhất) hoặc đóng-trước-ngắt (make-before-break).
- ”Cực” (”poles”) của switch chỉ số tiếp điểm di động, còn ”ngả” (”throws”) của switch chỉ số tiếp điểm cố định trên mỗi tiếp điểm di động.

## 4.4 Hiện tượng ”nảy” tiếp điểm

Khi một switch được tác động và các tiếp điểm chạm vào nhau dưới lực tác động, lẽ ra chúng phải thiết lập sự thông mạch trong một khoảnh khắc duy nhất, dứt khoát. Tuy nhiên, tiếc là switch không đạt được chính xác mục tiêu này. Do khối lượng của tiếp điểm di động và mọi độ đàn hồi vốn có trong cơ cấu và/hoặc vật liệu tiếp điểm, tiếp điểm sẽ ”nảy” khi đóng trong một khoảng vài mili giây trước khi dừng hẳn và tạo tiếp xúc không gián đoạn. Trong nhiều ứng dụng, hiện tượng nảy switch không gây hậu quả gì: chẳng quan trọng mấy nếu một switch điều khiển đèn sợi đốt ”nảy” vài chu kỳ mỗi lần được tác động. Vì thời gian khởi động nóng (warm-up) của đèn lớn hơn nhiều so với khoảng thời gian nảy, sẽ không có bất thường nào trong hoạt động của đèn.

Tuy nhiên, nếu switch được dùng để gửi tín hiệu tới một bộ khuếch đại điện tử hay một mạch nào khác có thời gian đáp ứng nhanh, hiện tượng nảy tiếp điểm có thể tạo ra những hiệu ứng rất dễ nhận thấy và không mong muốn:

![](images/p125_1.png)

Nhìn kỹ hơn màn hình oscilloscope cho thấy một loạt đóng ngắt khá xấu xí khi switch được tác động một lần duy nhất:

![](images/p125_2.png)

Ví dụ, nếu switch này được dùng để cung cấp tín hiệu ”clock” cho một mạch bộ đếm digital, sao cho mỗi lần tác động switch nút nhấn lẽ ra sẽ tăng bộ đếm lên 1 đơn vị, thì điều sẽ xảy ra thay vào đó là bộ đếm sẽ tăng vài đơn vị mỗi lần switch được tác động. Vì switch cơ khí thường giao tiếp với mạch điện tử digital trong các hệ thống hiện đại, hiện tượng nảy tiếp điểm switch là một cân nhắc thiết kế thường gặp. Bằng cách nào đó, tiếng ”lách cách” (”chattering”) do tiếp điểm nảy tạo ra phải được loại bỏ để mạch nhận thấy một chuyển đổi tắt/bật sạch sẽ, dứt khoát:

![](images/p126_1.png)

Tiếp điểm switch có thể được *chống nảy* (*debounced*) theo nhiều cách khác nhau. Cách trực tiếp nhất là xử lý vấn đề tại gốc: chính switch. Dưới đây là một số gợi ý để thiết kế cơ cấu switch có độ nảy tối thiểu:

- Giảm động năng của tiếp điểm di động. Điều này sẽ giảm lực va chạm khi nó dừng lại trên tiếp điểm cố định, nhờ đó giảm thiểu hiện tượng nảy.
- Dùng ”lò xo đệm” trên (các) tiếp điểm cố định để chúng có thể tự do giật lùi và hấp thụ nhẹ nhàng lực va chạm từ tiếp điểm di động.
- Thiết kế switch cho tiếp xúc ”quét” hoặc ”trượt” thay vì va chạm trực tiếp. Các thiết kế switch ”dao” (”Knife”) dùng tiếp điểm trượt.
- Giảm chấn chuyển động của cơ cấu switch bằng một cơ cấu ”giảm xóc” khí hoặc dầu.
- Dùng các bộ tiếp điểm mắc song song với nhau, mỗi bộ hơi khác nhau về khối lượng hoặc khe hở tiếp điểm, để khi một bộ đang nảy khỏi tiếp điểm cố định thì ít nhất một trong các bộ khác vẫn tiếp xúc chắc chắn.
- ”Làm ướt” tiếp điểm bằng thuỷ ngân lỏng trong môi trường kín. Sau khi tiếp xúc ban đầu được tạo ra, sức căng bề mặt của thuỷ ngân sẽ duy trì sự thông mạch dù tiếp điểm di động có thể nảy khỏi tiếp điểm cố định vài lần.

Mỗi gợi ý này đều hy sinh một khía cạnh nào đó về hiệu năng của switch để hạn chế hiện tượng nảy, nên không thực tế khi thiết kế *tất cả* các switch với mục tiêu hạn chế nảy tiếp điểm. Các thay đổi để giảm động năng của tiếp điểm có thể dẫn đến khe hở tiếp điểm khi mở (open-contact) nhỏ hoặc tiếp điểm di chuyển chậm (slow-moving), điều này giới hạn lượng điện áp mà switch có thể chịu và lượng dòng điện mà nó có thể ngắt. Tiếp điểm trượt, dù không nảy (non-bouncing), vẫn tạo ra ”nhiễu” (dòng điện bất thường do điện trở tiếp xúc bất thường khi di chuyển), và bị mòn cơ học nhiều hơn tiếp điểm bình thường.

Nhiều tiếp điểm song song cho ít nảy hơn, nhưng phải trả giá bằng độ phức tạp và chi phí switch lớn hơn. Dùng thuỷ ngân để ”làm ướt” tiếp điểm là một cách rất hiệu quả để giảm nảy, nhưng tiếc là chỉ giới hạn ở tiếp điểm switch có khả năng chịu dòng thấp. Ngoài ra, tiếp điểm làm ướt bằng thuỷ ngân (mercury-wetted) thường bị giới hạn về vị trí lắp đặt, vì trọng lực có thể làm tiếp điểm ”bắc cầu” ngoài ý muốn nếu đặt sai hướng.

Nếu không thể thiết kế lại (re-designing) cơ cấu switch, tiếp điểm switch cơ khí có thể được chống nảy từ bên ngoài, dùng các linh kiện mạch khác để điều hoà tín hiệu. Ví dụ, một mạch lọc thông thấp (low-pass) nối vào đầu ra của switch sẽ giảm các dao động điện áp/dòng điện do hiện tượng nảy tiếp điểm sinh ra:

![](images/p127_1.png)

Tiếp điểm switch có thể được chống nảy bằng điện tử, dùng các mạch transistor có trễ (hysteretic) (các mạch ”chốt” ở trạng thái cao hoặc thấp) có độ trễ thời gian tích hợp sẵn (built-in) (gọi là mạch ”one-shot”, một trạng thái bền), hoặc có hai đầu vào được điều khiển bởi một switch hai ngả (double-throw). Các mạch có trễ này, được gọi là *mạch đa hài* (*multivibrators*), được bàn chi tiết trong một chương sau.
