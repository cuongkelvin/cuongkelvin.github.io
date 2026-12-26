# Thí nghiệm 16: Đặt âm điệu của bạn

Giờ bạn đã quen với 555 timer ở chế độ monostable và chế độ bistable, tôi muốn bạn làm quen với nó ở *chế độ astable*—trong đó nó sẽ làm điều mà astable multivibrator của bạn đã làm trong Thí nghiệm 11, chỉ có điều đơn giản hơn nhiều, đa năng hơn và nhỏ gọn hơn.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter.

- Nguồn 9VDC (pin hoặc AC adapter).

- Chip 555 timer (2).

- Speaker nhỏ (1).

- Resistor: 100 ohm (1), 1K (3), 10K (3), 470K (1)

- Capacitor: 0.01µF (2), 0.47µF (1), 10µF (1), 100µF (1)

- Diode 1N4148 (1).

- Trimmer, 10K (2), 500K (1).

## Thử Astable

Trong Hình 16-1, timer được đấu dây ở chế độ astable, để tạo ra một chuỗi xung. So sánh với schematic trong Hình 15-12, nơi timer được đấu dây để tạo một xung duy nhất khi bị kích. Bạn để ý thấy những khác biệt nào?

Thứ nhất, schematic mới không có nút nào để tạo input. Đó là vì giờ timer không cần input; nó tự chạy.

Thứ hai, nó dùng hai timing resistor ghi nhãn R1 và R2. Bạn nên biết rằng mọi tài liệu tham khảo về 555 timer, kể cả datasheet của nhà sản xuất, đều gọi các resistor này là R1 và R2, và cùng các nhãn đó được dùng trong một công thức nổi tiếng (well-known) để tính tần số của timer.

![](images/fig302.png)

*Hình 16-1. Schematic đa dụng (General-purpose) cho thấy một 555 timer đấu dây ở chế độ astable.*

Hãy để ý rằng dây nối Chân 6 và Chân 7 trong mạch monostable giờ không còn. Tuy nhiên, một dây đã được thêm nối Chân 6 với Chân 2. Khi lắp mạch, bạn có thể chạy jumper vòng quanh timer, hoặc vắt qua phía trên nó, tuỳ ý. Nhưng bạn nghĩ kết nối mới này, nối Threshold Pin với Trigger Pin, để làm gì? Nếu bạn đoán nó liên quan đến việc timer có thể tự kích chính nó, bạn đã đúng.

Hãy để ý rằng C2 vẫn còn đó, để cách ly Chân 5 khỏi nhiễu lạc không mong muốn.

“Output Device” mà tôi vẽ nối với Chân 3 có thể là một LED, nếu timer chạy chậm, hoặc một speaker, nếu timer chạy ở tần số nghe được. Timer không cần transistor bên ngoài nào hỗ trợ để điều khiển speaker.

Giờ tôi đề nghị thay vì chỉ lắp mạch cơ bản trơn, bạn nên thêm một trimmer vào R2, để bạn có thể vui vẻ làm cho output âm thanh rít lên hoặc rên rỉ. Schematic được cho trong Hình 16-2, và giá trị các linh kiện có trong sơ đồ breadboard ở Hình 16-3. Hãy để ý rằng tôi đã phải dời trimmer lên trên breadboard, để tìm chỗ cho nó. Nhưng nếu bạn lần theo các kết nối và so sánh với schematic, chúng giống nhau.

![](images/fig303.png)

*Hình 16-2. Mạch thử cho 555 ở chế độ astable multivibrator.*

- Trong mạch astable này, cũng như mạch monostable bạn đã lắp trước đây, resistor giữa Chân 7 và điện áp nguồn dương phải là 10K hoặc cao hơn. Nó không bao giờ được bằng không, vì điều này có thể làm cháy chip.

Tôi đã đặt C3, một electrolytic capacitor 100µF, nối tiếp với speaker. Đây là một *coupling capacitor* (capacitor ghép), mà có thể bạn nhớ tôi đã nhắc đến trong Thí nghiệm 9. Các xung từ timer sẽ có vẻ lao thẳng qua dưới dạng dòng điện dịch, nhưng capacitor cách ly speaker khỏi thành phần DC của output 555. Điều này không thiết yếu, nhưng nó cắt giảm 50 phần trăm mức tiêu thụ điện của mạch.

Một resistor 100-ohm được đặt vào để ngăn speaker 8-ohm làm quá tải timer.

![](images/fig304.png)

*Hình 16-3. Phiên bản lắp trên breadboard của mạch thử astable.*

Lắp nó lại, và bạn sẽ thấy trimmer có thể chỉnh tần số output âm thanh từ thấp đến rất cao— gần ở ngưỡng cao của thính giác con người. Giờ, nó hoạt động thế nào?

## Chu kỳ nạp-xả (Charge-Discharge)

Hình 16-4 cho thấy cận cảnh các chân liên quan trên timer. Xin xem lại Hình 15-16 nếu bạn cần ôn lại hoạt động bên trong của timer.

Khi bạn vừa cấp nguồn, Comparator A bên trong timer đưa flip-flop bên trong timer về vị trí trái, bắt đầu một xung dương từ Chân 3, Output Pin, giống hệt như khi timer chạy ở chế độ monostable. Tương tự, Comparator A cách ly Chân 7, discharge pin. Vậy, chân này chưa thể xả capacitor, và capacitor bắt đầu tích điện áp do dòng điện chạy vào nó qua R1 + R2. Giá trị tổng của chúng quyết định độ dài xung từ timer, được gọi là *chu kỳ nạp* (charge cycle).

Comparator B, bên trong chip, theo dõi điện áp trên capacitor qua Threshold Pin, giống như khi timer ở chế độ monostable. Khi C1 đạt hai phần ba (two-thirds) điện áp nguồn, Comparator B kéo flip-flop, và việc này tắt xung output từ Chân 3. Con flip-flop cũng nối đất Chân 7, nên capacitor bắt đầu mất điện tích qua R2, vào chân đó. Giá trị của R2 quyết định độ dài của *chu kỳ xả* (discharge cycle).

![](images/fig305.png)

*Hình 16-4. Cận cảnh ba chân trên 555 timer.*

Giờ, làm sao chip tự bảo mình bắt đầu một xung mới? Vì Chân 2, Trigger Pin, được nối qua một dây bên ngoài với Chân 6, Chân 2 biết khi nào điện áp trên C1 giảm xuống một phần ba (one-third) nguồn. Lúc đó, Chân 2 làm điều nó luôn làm: Nó đưa flip-flop bên trong timer về vị trí trái, bắt đầu một xung dương từ Chân 3, Output Pin. Con flip-flop cũng cách ly Chân 7, discharge pin. Vậy, giờ C1 có thể bắt đầu nạp lại, và toàn bộ quá trình lặp lại.

Timer đã trở thành tự kích (self-triggering).

Người ta thường bối rối về việc cần hai resistor. Tại sao capacitor phải nạp qua R1 + R2 rồi chỉ xả qua R2?

À, R2 phải có mặt, vì nếu không, khi capacitor xả, nó sẽ đổ toàn bộ điện tích ngay lập tức vào Chân 7 khi chân đó được nối đất, và chu kỳ xả sẽ kết thúc nhanh như khi nó bắt đầu. Do đó, khoảng trống giữa các xung sẽ giảm gần về không.

![](images/fig306.png)

*Hình 16-5. Bảng tần số của timer theo giá trị C1 và R2, giả định R1 giữ cố định ở 10K.*

Được rồi, vậy tại sao ta cần R1? Vì khi Chân 7 được nối đất, R1 ngăn nó bị nối trực tiếp với điện áp nguồn dương, điều sẽ gây ngắn mạch.

Các timer khác đã được phát triển dùng những cấu hình linh kiện khác nhau, nhưng đây là cách 555 timer được tổ chức, và thay đổi nó không phải là lựa chọn vào lúc này. Các khái niệm sẽ rõ ràng hơn khi bạn bắt đầu thực sự dùng nó.

## Tính tần số

Bảng trong Hình 16-5 sẽ hướng dẫn bạn nếu bạn muốn chọn linh kiện để 555 timer tạo ra một tần số cụ thể. Xem lại Hình 16-1 để biết vị trí của R1, R2 và C1, và giờ hãy nhớ rằng bảng cho giá trị C1 ở bên trái, giá trị R2 dọc phía trên, và nó giả định R1 cố định ở 10K.

- Hãy nhớ, bảng giả định R1 luôn cố định ở 10K.

Các con số trong bảng là tần số tính bằng Hz và kilohertz (chỉ ghi là K, để tiết kiệm chỗ). Giá trị cao nhất vượt xa giới hạn nghe được.

Nếu bạn muốn biết độ dài mỗi chu kỳ, thay vì tần số thì sao? Trước tiên, hãy nhớ rằng một chu kỳ hoàn chỉnh là độ dài của một xung *cộng* khoảng trống giữa nó và xung kế tiếp. Để tìm giá trị này, chỉ cần lấy 1 chia cho bất kỳ số nào trong bảng. (Đây được gọi là *nghịch đảo* (reciprocal) của số đó). Ví dụ, dùng số 0.015 ở góc top-right của bảng:

```
1 / 0.015 = 66.7 seconds, approximately.
```

Nếu bạn dùng capacitor có giá trị cao hơn 47µF, bạn có thể định thời các xung dài hơn nhiều, nhưng như tôi đã lưu ý trước đây, rò rỉ điện áp trong capacitor lớn sẽ bắt đầu ảnh hưởng đến độ chính xác định thời.

Nếu bạn muốn một tần số không có trong bảng thì sao? Bạn có thể dùng một công thức để tính giá trị cho R1 và R2. Có nhiều phiên bản của công thức này, nhưng trong phiên bản của tôi dưới đây, tần số tính bằng hertz, còn R1 và R2 tính bằng *kilohm* và C1 tính bằng *microfarad*:

```
frequency = 1,440 / ( ( R1 + ( 2 * R2 ) ) * C1 )
```

Dấu ngoặc cho bạn biết thứ tự thực hiện các phép tính. Trước tiên nhân đôi R2, rồi cộng R1, rồi nhân với C1, rồi lấy 1,440 chia cho kết quả.

Nếu bạn không thích ý tưởng làm phép tính này thì sao? Không vấn đề gì! Hãy tìm trên mạng

```
555 frequency calculator
```

Bạn sẽ thấy vài trang web sẽ tính giúp bạn. Chỉ cần nhập tần số bạn muốn và 10,000 làm giá trị tính bằng ohm cho R1, và trang web sẽ cho bạn thấy các giá trị khả dĩ cho C1 và R2.

Hãy nhớ rằng trong mỗi chu kỳ, độ dài của mỗi xung “on” sẽ luôn vượt quá độ dài khoảng trống theo sau nó. Đó là vì độ dài xung “on” được quyết định khi capacitor nạp qua R1 + R2, còn độ dài khoảng trống được quyết định khi capacitor xả chỉ qua R2. Hình 16-6 minh họa điều này.

Nếu bạn thực sự khó tính, và muốn xung ngắn và khoảng trống dài thì sao? Tôi có thể hình dung nhu cầu này— ví dụ, nếu bạn muốn kích một relay trong chốc lát cứ mỗi phút một lần. Chà, có một cách để làm. Bạn chỉ cần thêm một diode.

![](images/fig307.png)

*Hình 16-6. Các xung và khoảng trống giữa chúng, khi một 555 timer đấu dây theo cách thông thường chạy ở chế độ astable.*

## Thêm một diode

Diode là một thiết bị rất đơn giản. Nó cho phép dòng điện chạy theo một chiều, nhưng chặn dòng chảy theo chiều kia. *Signal diode* (diode tín hiệu) được dùng cho dòng điện thuận tới 200mA, còn *rectifier diode* (diode chỉnh lưu) có thể chịu dòng điện lớn hơn nhiều. Cho nhiều ứng dụng trong cuốn sách này, một signal diode nhỏ rất cơ bản gọi là 1N4148 là phù hợp.

![](images/fig308.png)

*Hình 16-7. Có thể dùng một trong hai ký hiệu này trong schematic để biểu diễn diode.*

- Hai đầu của diode được gọi là *anode* và *cathode*. Dòng điện thuận (quy ước) chạy vào anode và ra khỏi cathode, đầu được đánh dấu bằng một vạch bạc hoặc đen. Xem Hình 15-7.

Hai ký hiệu schematic cho diode được cho trong Hình 16-7. Mũi tên lớn chỉ theo chiều dòng điện quy ước, nhưng vì signal diode không phát sáng, cặp mũi tên nhỏ trong ký hiệu LED bị bỏ đi. Ngoài ra, trong khi ký hiệu LED thường có một vòng tròn bao quanh, ký hiệu diode thì không. Tôi không chắc tại sao, nhưng vì ai cũng bỏ vòng tròn, tôi cũng sẽ làm như vậy.

Giờ, làm sao có thể dùng nó trong mạch 555 astable để làm xung ngắn hơn và khoảng trống giữa chúng dài hơn?

![](images/fig309.png)

*Hình 16-8. Thêm một diode để đi tắt qua R2.*

Hình 16-8 cho thấy nguyên lý. Khi capacitor nạp, phần lớn dòng điện đi tắt qua R2 nhờ diode, nên R1 điều khiển tốc độ nạp, thay vì R1 + R2. Khi capacitor xả, diode chặn dòng điện, nên nó phải đi qua R2, điều khiển tốc độ xả.

Trong Hình 16-9 tôi đã vẽ lại schematic (mà bạn thấy lần đầu trong Hình 16-1) có thêm diode. Bạn có thể thấy nó gần chính giữa, đi tắt qua R2. So sánh với phiên bản lắp trên breadboard, bên dưới, tương tự Hình 16-3, chỉ khác là tôi đã phải đi lại đường jumper xanh lá và bỏ trimmer để có chỗ.

![](images/fig310.png)

*Hình 16-9. Trong phiên bản hoàn chỉnh này của Hình 16-8, diode đi tắt qua trimmer và resistor 10K.*

![](images/fig311.png)

*Hình 16-10. Nhét một diode vào breadboard.*

Giờ R1 điều khiển việc nạp của C1, còn R2 điều khiển việc xả của C1. Bạn có thể đặt độ dài xung bằng R1 và độ dài khoảng trống bằng R2—ít nhiều là vậy.

Khoan—“ít nhiều” là sao? À, hãy để ý rằng tôi đã nói “phần lớn dòng điện” đi vòng qua R2 qua diode. Bạn đã biết từ lần khảo sát LED đầu tiên rằng diode có một điện trở hiệu dụng. Ta không biết chính xác nó sẽ là bao nhiêu, vì nó thay đổi theo điện áp, nhưng ta biết sẽ có một điện trở nào đó. Do đó, dù phần lớn dòng điện sẽ chạy qua diode trong Hình 16-8, một ít dòng điện vẫn sẽ chạy qua R2—dù không nhiều lắm. Lượng chính xác sẽ tuỳ thuộc vào giá trị R2 và điện áp power-supply.

Một trong những tính năng tuyệt vời của 555 timer là nếu bạn dùng nó đúng như Hans Camenzind dự định, hiệu năng của nó gần như như nhau khi bạn chạy nó từ nguồn 16VDC cũng như khi dùng với 5VDC. Nhưng nếu bạn thêm diode đi tắt, công thức tần số sẽ không còn đúng nữa, và bạn không thể tra số trong bảng ở Hình 16-5. Bạn sẽ phải thử và sai, để tìm được kết quả mình muốn.

## Control Pin

Tôi đã bỏ qua Control Pin, vì nó không được dùng thường xuyên lắm. Tuy nhiên, trong một số hoàn cảnh, nó có thể rất thú vị. Nguyên lý là khi bạn đặt một điện áp vào Chân 5 của một timer đang chạy ở chế độ astable, điện áp đó sẽ chỉnh tần số lên xuống. Điều này mở ra khả năng là nếu bạn có hai timer, và bạn nối output của Timer #2 với Control Pin của Timer #1, Timer #2 sẽ điều chế tần số của Timer #1.

Điều này có thể nhắc bạn nhớ lúc tôi nối hai astable multivibrator trong Thí nghiệm 11. Khác biệt là 555 cho bạn dải điều chỉnh rộng hơn nhiều, với kết quả có thể điều khiển chính xác hơn.

Trước tiên bạn nên học cách Control Pin hoạt động chỉ với một timer. Trong Hình 16-11, ở dưới cùng của schematic, các resistor R4 và R5 mỗi chiếc 1K, còn P2 là 10K. Con chạy của trimmer khi đó được nối với Control Pin của timer, còn C2, trước đây nối với Chân 5, đã bị bỏ đi. Xem lại Hình 16-2 để thấy khác biệt.

![](images/fig312.png)

*Hình 16-11. Hai resistor và một trimmer, thêm ở dưới cùng của schematic, sẽ cho phép bạn đặt một điện áp thay đổi được vào Control Pin của 555 timer.*

Hình 16-12 cho thấy phiên bản lắp trên breadboard. Tôi muốn bạn lắp mạch này, vì tôi sẽ mở rộng nó để hoàn tất thí nghiệm với vài khả năng synth cơ bản mà tôi nghĩ bạn sẽ thấy thú vị. Nếu bạn đã lắp phiên bản trong Hình 16-3, bạn có thể mở rộng nó với các linh kiện mới ở dưới cùng, đồng thời bỏ C2, capacitor 0.01µF trước đây nối với Chân 5 của timer.

Đây là một lưu ý ngắn về Control Pin:

- Điện áp điều khiển trên Chân 5 phải nằm trong khoảng xấp xỉ 20% đến 90% nguồn. Ngoài dải đó, timer sẽ ngừng tự kích và im lặng để phản đối (dù nó sẽ không bị hỏng).

Nhưng làm sao tôi biết các linh kiện mình đã thêm sẽ cấp dải điện áp mình muốn? Tôi đã làm một phép tính đơn giản. Nó dựa trên hiểu biết chung của tôi về *voltage divider* (mạch chia áp), thứ nền tảng trong điện tử. Tôi sẽ đi lạc đề sang chủ đề đó ở đây.

![](images/fig313.png)

*Hình 16-12. Phiên bản lắp trên breadboard của Hình 16-11.*

## Voltage divider

Nếu bạn lật lại Hình 15-16, hình tiết lộ hoạt động bên trong của timer, bạn có thể thấy chữ “Voltage Divider” ngay ở đầu sơ đồ, phía trên ba điện trở 5K mắc nối tiếp. Lúc đó tôi không dừng lại để giải thích, vì tôi không muốn làm gián đoạn các giải thích khác, nhưng nếu bạn có ba điện trở bằng nhau mắc nối tiếp giữa nguồn dương và negative ground, định luật Ohm cho bạn biết mỗi chiếc sẽ tạo ra một độ sụt điện áp bằng nhau, như trong Hình 16-13. Bạn có thể dùng bất kỳ điện trở nào—không chỉ 5K—và bạn sẽ được cùng kết quả, miễn là các điện trở đều bằng nhau.

Giờ giả sử tôi gộp hai resistor 5K lại thành một resistor 10K, như trong phần thứ hai của Hình 16-13. Một resistor 10K hẳn phải giống hai resistor 5K mắc nối tiếp—đúng không? Vậy bạn vẫn sẽ được điện áp 3V như trong hình.

Và rồi nếu bạn lật ngược các resistor, như trong phần thứ ba của Hình 16-13, bạn sẽ được 6V.

![](images/fig314.png)

*Hình 16-13. Các khái niệm cơ bản về chia áp.*

Tôi thấy rằng hẳn mình có thể tính điện áp tại điểm giữa hai resistor bằng một công thức nào đó—và quả thật, điều này làm được. Hình 16-14 cho thấy cách làm, dùng hai resistor bất kỳ đấu giữa nguồn dương và negative ground. Tôi đặt tên các resistor là RA và RB thay vì R1 và R2, vì tôi đã dùng R1 và R2 cho các resistor trong mạch định thời của 555 timer. Vcc là điện áp nguồn, và V là điện áp giữa các resistor.

Nếu viết công thức ở đây bằng văn bản thường, nó trông như thế này:

```
V = Vcc * ( RB / ( RA + RB ) )
```

![](images/fig315.png)

*Hình 16-14. Công thức cho điện áp trong một voltage divider.*

![](images/fig316.png)

*Hình 16-15. Áp dụng công thức cho một voltage divider được nối với Control Pin của 555 timer.*

Giờ tôi sẽ cho thấy cách áp dụng điều này vào mạch 555. Hình 16-15 cho thấy hai resistor 1K và trimmer 10K mà tôi đã ghép lại để cung cấp điện áp điều khiển, nhưng ở nửa trên của hình, tôi đã chỉnh trimmer sao cho con chạy nằm hẳn ở đầu trái của thang. Phép tính trong hình cho thấy điện áp tại con chạy giờ là

```
9 * ( 11 / 12 )
```

mà máy tính bỏ túi của tôi cho biết là 8.25V. Nửa dưới của hình cho thấy khi con chạy của trimmer ở đầu kia của thang, điện áp trên nó là

```
9 * ( 1 / 12 )
```

tức khoảng 0.75V.

![](images/fig317.png)

*Hình 16-16: Breadboard cuối cùng của mạch dual-555.*

Đầu thấp hơi quá thấp—nhưng khoan, khi bạn thực sự nối voltage divider vào Control Pin, điện áp trong Control Pin ảnh hưởng đến voltage divider, và đẩy điện áp lên một chút. Như thường lệ, trong điện tử, mọi thứ có xu hướng ảnh hưởng đến mọi thứ khác.

Đây là vài thông điệp rút ra (take-home) chung về voltage divider:

- Công thức cho kết quả đúng, cho đến khi bạn gắn các linh kiện khác vào điểm giữa của mạch chia, những linh kiện sẽ ảnh hưởng đến nó.

- Khi bạn quả thật gắn một linh kiện vào điểm giữa các resistor trong voltage divider, điện trở giữa linh kiện đó và ground nên càng cao càng tốt so với giá trị các resistor trong mạch chia.

![](images/fig318.png)

*Hình 16-17: Bố trí chỉ có linh kiện (Components-only) của mạch dual-555.*

Đó là một cách khác để nói rằng giá trị các resistor trong mạch chia nên tương đối nhỏ—nhưng dĩ nhiên nếu bạn làm chúng quá nhỏ, chúng sẽ lãng phí dòng điện, vì chúng nằm giữa nguồn dương và negative ground. Do đó, chọn giá trị lý tưởng là một sự thoả hiệp. Cho mạch timer của mình, tôi quyết định hai resistor 1K và một trimmer 10K là mức thấp nhất tôi sẵn lòng xuống.

![](images/fig319.png)

*Hình 16-18: Schematic của mạch dual-555.*

## Điều khiển một chip bằng chip khác

Giờ tôi sẽ quay lại kịch bản mà tôi đã nhắc: Output của một timer thứ hai nối với Control Pin của timer thứ nhất.

Mạch astable của bạn từ Hình 16-12 hẳn đang hoạt động, đúng không? Giờ bạn sẽ thêm một mạch mới, thấp hơn trên board, để điều khiển nó. Hình 16-16 cho thấy breadboard hoàn chỉnh. Hình 16-17 là phiên bản chỉ có linh kiện (components-only), để bạn có thể thấy mình sẽ cần gì. Hình 16-18 là phiên bản schematic, và nếu so sánh với Hình 16-11, bạn sẽ thấy chỉ có vài khác biệt: C2 đã quay trở lại, dù giờ nó là electrolytic capacitor 10µF, vì những lý do tôi sẽ giải thích. Trong khi đó R4 đã bị xoá, vì phía trái của P2 giờ được nối trực tiếp với Chân 3, Output Pin, của 555 timer thêm vào; và điện áp trên chân đó sẽ không bao giờ cao hơn 8V.

Trong hình nhìn breadboard, speaker không còn được vẽ, vì không có chỗ để đưa nó vào; nhưng bạn có thể thấy các dây dẫn đến và đi từ nó.

Toàn bộ mạch nằm gọn trong nửa trên của breadboard, nên không cần jumper nối nửa trên của mỗi bus với nửa dưới, kể cả nếu board của bạn có bus bị chia đôi.

Nếu bạn cấp nguồn cho mạch, trước tiên hãy thử rút ra rồi cắm lại (re-inserting) capacitor C2. Bạn sẽ thấy nó tạo ra một kiểu âm thanh chao đảo, vì nó đang hoạt động như một capacitor làm mượt trên Control Pin của Timer #1. Bạn cũng có thể thử nghiệm thay các capacitor khác có giá trị khác.

P2 chỉnh mức điều chế trên Control Pin của Timer #1. R6 và R7 là timing resistor cho Timer #2, còn C4 là timing capacitor. Tôi chọn giá trị của chúng để tạo tần số khoảng ba nhịp mỗi giây, nhưng có thể chỉnh nó bằng một voltage divider mới mà tôi thêm ở dưới cùng của mạch, gồm R8 và R9 nối tiếp với P3. Hai resistor là 1K còn P3 là 10K, giống voltage divider bạn đã lắp trước đây.

Tôi nghĩ bạn sẽ thấy nghịch mạch này rất vui. P1 vẫn điều khiển cao độ của âm do Timer #1 tạo ra. P3 điều khiển tốc độ điều chế do IC2 tạo ra, còn P2 chỉnh cường độ điều chế. Nếu bạn vặn nhỏ P2, bạn sẽ được thứ gì đó giống tiếng rung giọng (vibrato) của ca sĩ opera. Nếu vặn to lên, nó sẽ nghe giống còi báo động ô tô hơn.

Một ca sĩ opera và một còi báo động ô tô trong một mạch nhỏ gồm hai chip timer? Tuyệt!

Có một ý tưởng. Có lẽ bạn có thể ghi âm âm thanh ưa thích từ mạch này, và dùng nó làm nhạc chuông điện thoại.

Vấn đề duy nhất tôi lường trước là bất kỳ ai sống chung nhà với bạn có thể thấy các âm thanh này kém thú vị hơn bạn thấy. Hãy chuẩn bị cho phản hồi bằng lời kiểu như, “Tắt cái thứ chết tiệt đó đi!”

Giờ, có thể sửa đổi thêm gì không?

Dĩ nhiên! Luôn luôn có thể sửa đổi thêm.

Bạn nghĩ điều gì sẽ xảy ra nếu bạn thêm timer thứ ba, với output nối vào Control Pin của Timer #2? Chỉ cần bỏ R8 và gắn output từ timer thứ ba vào jumper vàng ở dưới cùng của board, đưa vào P3. Điều đó đáng thử. Nếu timer thứ ba chạy rất chậm, nó có thể tạo hiệu ứng còi hú lên xuống, như còi báo động ô tô được dùng làm còi cảnh sát. Hai âm thanh cực kỳ khó chịu trong một!

Còn nếu bạn muốn hiệu ứng tremolo, thay vì hiệu ứng vibrato thì sao? Tremolo điều chế cường độ âm thanh, còn vibrato điều chế tần số âm thanh. Output âm thanh từ mạch này phụ thuộc vào điện áp nguồn, nên bạn có thể chỉnh điện áp nguồn cho Timer #1. Chỉ cần ngắt nguồn của nó (gỡ jumper đỏ ở góc top-right) và thay vào đó, cấp nguồn cho nó bằng output xung từ Timer #2. Chạy một dây khá dài từ Chân 3 của Timer #2 tới Chân 8 của Timer #1, và đó là tất cả những gì bạn cần. Tôi đã thử điều này, và nó hoạt động, nhưng chuyển tiếp on-off hơi đột ngột. Có lẽ một capacitor làm mượt lớn sẽ giúp được. Hoặc có lẽ một pullup resistor trên Chân 8 của Timer #1. Hãy thử, và xem điều gì xảy ra.

Miễn là bạn không cấp nguồn cho các timer ngược chiều, tôi không nghĩ bạn có khả năng làm gì đó làm hỏng chúng. Và miễn là bạn giữ R3 và C3 nối tiếp với speaker, chúng sẽ bảo vệ nó khỏi mọi xung kỳ quặc bạn gửi tới.

Tôi nghĩ mạch âm thanh luôn rất vui để nghịch, nhưng thí nghiệm tiếp theo có mục tiêu nghiêm túc hơn: Tạo mạch báo động đột nhập mà tôi đã nhắc trước đây. Giờ bạn đã có mọi kiến thức cần thiết để làm việc này.
