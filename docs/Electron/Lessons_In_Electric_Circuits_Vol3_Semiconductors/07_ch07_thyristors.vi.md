# Chương 7: THYRISTOR (THYRISTORS)

## 7.1 Tính trễ (Hysteresis)

Thyristor là một nhóm linh kiện semiconductor thể hiện *tính trễ* (hysteresis), tính chất mà theo đó một hệ thống không trở về trạng thái ban đầu sau khi nguyên nhân gây thay đổi trạng thái đã bị loại bỏ. Một ví dụ rất đơn giản về tính trễ là hoạt động cơ khí của công tắc gạt: khi cần gạt được đẩy, nó lật sang một trong hai trạng thái (vị trí) cực đoan và sẽ giữ nguyên ở đó ngay cả khi nguồn chuyển động đã bị loại bỏ (sau khi bạn bỏ tay khỏi cần gạt công tắc). Để minh hoạ sự vắng mặt của tính trễ, hãy xét hoạt động của một công tắc nút nhấn ”nhấn nhả” (momentary), vốn trở về trạng thái ban đầu khi nút không còn bị nhấn: khi tác nhân kích thích bị loại bỏ (tay bạn), hệ thống (công tắc) lập tức trở về hoàn toàn trạng thái trước đó mà không có hành vi ”chốt” (latching) nào.

Transistor lưỡng cực, transistor hiệu ứng trường tiếp giáp (junction field-effect) và transistor hiệu ứng trường (field-effect) cổng cách điện đều là linh kiện không có tính trễ (non-hysteric). Tức là, chúng vốn không ”chốt” vào một trạng thái sau khi bị kích thích bởi một tín hiệu điện áp hoặc dòng điện. Với bất kỳ tín hiệu vào nào tại bất kỳ thời điểm nào, transistor sẽ cho một đáp ứng đầu ra dự đoán được, như được xác định bởi đường đặc tính của nó. Ngược lại, thyristor là các linh kiện semiconductor có xu hướng giữ ”bật” một khi đã bật, và giữ ”tắt” một khi đã tắt. Một sự kiện thoáng qua có thể lật các linh kiện này sang trạng thái bật hoặc tắt, nơi chúng tự giữ nguyên như vậy, ngay cả sau khi nguyên nhân thay đổi trạng thái đã bị loại bỏ. Vì vậy, chúng chỉ hữu ích làm linh kiện chuyển mạch bật/tắt – giống như công tắc gạt – và không thể dùng làm bộ khuếch đại tín hiệu analog.

Thyristor được chế tạo bằng cùng công nghệ với transistor lưỡng cực tiếp giáp, và thực ra có thể được phân tích như các mạch gồm các cặp transistor. Vậy thì làm sao một linh kiện có tính trễ (thyristor) lại có thể được tạo ra từ các linh kiện không có tính trễ (non-hysteric) (transistor)? Câu trả lời là *hồi tiếp dương*, còn gọi là *hồi tiếp tái sinh* (regenerative feedback). Như bạn hẳn còn nhớ, hồi tiếp là tình trạng một phần trăm tín hiệu đầu ra được ”đưa ngược” về đầu vào của một linh kiện khuếch đại. Hồi tiếp âm, hay suy biến, làm giảm độ lợi điện áp đồng thời tăng độ ổn định, độ tuyến tính và băng thông. Ngược lại, hồi tiếp dương dẫn tới một kiểu mất ổn định trong đó đầu ra của bộ khuếch đại có xu hướng ”bão hoà”. Trong trường hợp thyristor, xu hướng bão hoà này đồng nghĩa với việc linh kiện ”muốn” giữ bật một khi đã bật, và giữ tắt một khi đã tắt.

Trong chương này, ta sẽ khảo sát vài loại thyristor khác nhau, hầu hết đều bắt nguồn từ một mạch lõi hai transistor (two-transistor) cơ bản duy nhất. Tuy nhiên, trước khi làm điều đó, sẽ có ích khi nghiên cứu tiền thân công nghệ của thyristor: đèn phóng điện khí.

## 7.2 Đèn phóng điện khí

Nếu bạn từng chứng kiến một cơn giông có sét, bạn đã thấy tính trễ điện đang hoạt động (và có lẽ không nhận ra mình đang thấy gì). Tác động của gió mạnh và mưa tích tụ những điện tích tĩnh điện khổng lồ giữa mây và mặt đất, và cả giữa các đám mây. Sự mất cân bằng điện tích biểu hiện thành điện áp cao, và khi điện trở của không khí không còn kìm giữ được các điện áp cao này, những xung dòng điện khổng lồ chạy giữa các cực điện tích đối nghịch, thứ mà ta gọi là ”sét”.

Sự tích tụ điện áp cao do gió và mưa là một quá trình khá liên tục, tốc độ tích tụ điện tích tăng lên trong điều kiện khí quyển thích hợp. Tuy nhiên, tia sét thì hoàn toàn không liên tục: chúng tồn tại dưới dạng các xung tương đối ngắn chứ không phải phóng điện liên tục. Tại sao vậy? Tại sao ta không thấy các *hồ quang* sét phát sáng dịu thay vì các *tia* sét ngắn và dữ dội? Câu trả lời nằm ở điện trở phi tuyến (và có tính trễ) của không khí.

Trong điều kiện bình thường, không khí có điện trở cực cao. Thực ra cao tới mức ta thường coi điện trở của nó là vô hạn và sự dẫn điện qua không khí là không đáng kể. Sự có mặt của nước và bụi trong không khí làm giảm điện trở của nó phần nào, nhưng với hầu hết mục đích thực tế nó vẫn là chất cách điện. Tuy nhiên, khi đặt đủ điện áp cao lên một khoảng không khí, các tính chất điện của nó thay đổi: electron bị ”tước” khỏi vị trí bình thường quanh các nguyên tử tương ứng và được giải phóng để tạo thành dòng điện. Ở trạng thái này, không khí được coi là bị *ion hoá* và được gọi là *plasma* thay vì *khí*. Cách dùng từ ”plasma” này không nên nhầm với thuật ngữ y học (nghĩa là phần lỏng của máu), mà là trạng thái thứ tư của vật chất, ba trạng thái kia là rắn, lỏng và hơi (khí). Plasma là chất dẫn điện tương đối tốt, điện trở suất của nó thấp hơn nhiều so với cùng chất đó ở trạng thái khí.

Khi dòng điện chạy qua plasma, có năng lượng bị tiêu tán trong plasma dưới dạng nhiệt, giống như dòng điện qua một resistor rắn tiêu tán năng lượng dưới dạng nhiệt. Trong trường hợp sét, nhiệt độ liên quan cực kỳ cao. Nhiệt độ cao cũng đủ để biến không khí thể khí thành plasma hoặc duy trì plasma ở trạng thái đó mà không cần điện áp cao. Khi điện áp giữa mây và mặt đất, hoặc giữa mây và mây, giảm xuống do sự mất cân bằng điện tích được trung hoà bởi dòng điện của tia sét, nhiệt do tia sét tiêu tán duy trì đường không khí ở trạng thái plasma, giữ điện trở của nó thấp. Tia sét vẫn là plasma cho tới khi điện áp giảm xuống quá thấp để duy trì đủ dòng điện tiêu tán đủ nhiệt. Cuối cùng, không khí trở về trạng thái khí và ngừng dẫn dòng điện, nhờ đó cho phép điện áp tích tụ trở lại.

Hãy để ý rằng trong suốt chu trình này, không khí thể hiện tính trễ. Khi không dẫn điện, nó có xu hướng *giữ là chất cách điện* cho tới khi điện áp tích tụ vượt quá một điểm ngưỡng tới hạn. Rồi, một khi đã đổi trạng thái và trở thành plasma, nó có xu hướng *giữ là chất dẫn điện* cho tới khi điện áp giảm xuống dưới một điểm ngưỡng tới hạn thấp hơn. Một khi đã ”bật” nó có xu hướng giữ ”bật”, và một khi đã ”tắt” nó có xu hướng giữ ”tắt”. Tính trễ này, kết hợp với sự tích tụ điện áp đều đặn do các hiệu ứng tĩnh điện của gió và mưa, giải thích vì sao sét hoạt động thành những đợt bùng phát ngắn.

Theo thuật ngữ điện tử, điều ta có ở đây trong hoạt động của sét là một *mạch dao động hồi phục* (relaxation oscillator) đơn giản. Mạch dao động là các mạch điện tử tạo ra điện áp dao động (AC) từ một nguồn power DC ổn định. Mạch dao động hồi phục là mạch hoạt động theo nguyên lý một tụ điện đang nạp bị xả đột ngột mỗi khi điện áp của nó đạt một giá trị ngưỡng tới hạn. Một trong những mạch dao động hồi phục đơn giản nhất gồm ba linh kiện (không tính nguồn cấp DC): một resistor, một tụ điện và một bóng đèn neon như trong Hình 7.1.

![](images/p326_1.png)

Hình 7.1: Mạch dao động hồi phục đơn giản

Bóng đèn neon không gì hơn hai điện cực kim loại bên trong một bóng thuỷ tinh kín, ngăn cách bởi khí neon bên trong. Ở nhiệt độ phòng và khi không có điện áp đặt vào, bóng đèn có điện trở gần như vô hạn. Tuy nhiên, một khi vượt quá một điện áp ngưỡng nhất định (điện áp này phụ thuộc vào áp suất khí và hình dạng của bóng đèn), khí neon sẽ bị ion hoá (biến thành plasma) và điện trở của nó giảm mạnh. Thực chất, bóng đèn neon thể hiện các đặc tính giống không khí trong cơn giông, kể cả việc phát sáng do phóng điện, dù ở quy mô nhỏ hơn nhiều.

Tụ điện trong mạch dao động hồi phục vẽ ở trên nạp theo tốc độ hàm mũ ngược do kích thước của resistor quyết định. Khi điện áp của nó đạt điện áp ngưỡng của bóng đèn, bóng đèn đột ngột ”bật” và nhanh chóng xả tụ điện xuống một giá trị điện áp thấp. Một khi đã xả, bóng đèn ”tắt” và cho phép tụ điện tích điện trở lại. Kết quả là một chuỗi chớp sáng ngắn từ bóng đèn, với tốc độ do điện áp pin, điện trở của resistor, điện dung của tụ điện và điện áp ngưỡng của bóng đèn quyết định.

Dù đèn phóng điện khí (gas-discharge) thường được dùng làm nguồn chiếu sáng hơn, các tính chất trễ của chúng đã được tận dụng trong các biến thể tinh vi hơn một chút gọi là *đèn thyratron* (thyratron tubes). Về bản chất là một đèn triode chứa khí (gas-filled) (triode là một đèn điện tử chân không ba điện cực (three-element) thực hiện chức năng khá giống IGFET kênh N (N-channel), loại D (D-type)), đèn thyratron có thể được bật bằng một điện áp điều khiển nhỏ đặt giữa lưới và cathode, và tắt bằng cách giảm điện áp tấm cực-cathode (plate-to-cathode).

![](images/p327_1.png)

Hình 7.2: Mạch điều khiển thyratron đơn giản

Về bản chất, đèn thyratron là các phiên bản *có điều khiển* của bóng đèn neon, được chế tạo riêng để chuyển mạch dòng điện tới tải. Dấu chấm bên trong vòng tròn của ký hiệu sơ đồ biểu thị có nạp khí, khác với chân không cao thường thấy trong các thiết kế đèn điện tử khác. Trong mạch vẽ ở trên trong Hình 7.2. đèn thyratron cho dòng điện qua tải theo một chiều (lưu ý cực tính trên resistor tải) khi được kích bởi điện áp điều khiển DC nhỏ nối giữa lưới và cathode. Lưu ý rằng nguồn power của tải là AC, điều này cho ta manh mối về cách thyratron tắt sau khi đã được kích bật: vì điện áp AC định kỳ đi qua trạng thái 0 volt giữa các nửa chu kỳ (half-cycles), dòng điện qua một tải cấp nguồn AC (AC-powered) cũng phải định kỳ ngừng lại. Khoảng ngừng ngắn của dòng điện giữa các nửa chu kỳ (half-cycles) này cho khí trong đèn thời gian để nguội, để nó trở về trạng thái ”tắt” bình thường. Sự dẫn điện chỉ có thể tiếp tục nếu nguồn power AC đặt vào đủ điện áp (vào một thời điểm khác trong chu kỳ sóng) *và* nếu điện áp điều khiển DC cho phép.

Màn hình máy hiện sóng hiển thị điện áp tải trong một mạch như vậy sẽ trông giống Hình 7.3.

Khi điện áp nguồn AC tăng từ không volt lên đỉnh đầu tiên, điện áp tải vẫn bằng không (không có dòng điện tải) cho tới khi đạt điện áp ngưỡng. Tại điểm đó, đèn chuyển sang ”bật” và bắt đầu dẫn, điện áp tải giờ bám theo điện áp AC trong phần còn lại của nửa chu kỳ (half cycle). Điện áp tải (và do đó dòng điện tải) vẫn tồn tại ngay cả khi dạng sóng điện áp AC đã giảm xuống dưới giá trị ngưỡng của đèn. Đây là tính trễ đang hoạt động: đèn giữ ở chế độ dẫn quá điểm mà nó bật lần đầu, tiếp tục dẫn cho tới khi điện áp nguồn giảm xuống gần không volt. Vì đèn thyratron là linh kiện một chiều (one-way) (diode), không có điện áp nào xuất hiện trên tải trong nửa chu kỳ (half-cycle) âm của AC. Trong các mạch thyratron thực tế, nhiều đèn được bố trí theo một dạng mạch chỉnh lưu toàn sóng (full-wave) nào đó để cấp power DC toàn sóng (full-wave) cho tải.

![](images/p328_1.png)

Hình 7.3: Dạng sóng thyratron

Đèn thyratron đã được ứng dụng trong một mạch dao động hồi phục. [1] Tần số được điều khiển bằng một điện áp DC nhỏ giữa lưới và cathode. (Xem Hình 7.4) Mạch dao động điều khiển bằng điện áp (voltage-controlled) này được gọi là *VCO*. Mạch dao động hồi phục tạo ra đầu ra rất không sin (non-sinusoidal), và chúng tồn tại chủ yếu dưới dạng mạch trình diễn (như trường hợp ở đây) hoặc trong các ứng dụng cần dạng sóng giàu hài. [2]

![](images/p328_2.png)

Hình 7.4: Mạch dao động hồi phục thyratron điều khiển bằng điện áp

Tôi nói về đèn thyratron ở thì quá khứ là có lý do: các linh kiện semiconductor hiện đại đã khiến công nghệ đèn thyratron lỗi thời cho mọi ứng dụng trừ vài ứng dụng rất đặc biệt. Không phải ngẫu nhiên mà từ *thyristor* lại giống từ *thyratron* đến vậy, vì nhóm linh kiện semiconductor này làm việc gần như tương tự: chuyển mạch bật và tắt dòng điện theo kiểu trễ (use *hy*ste*r*etically). Chính các linh kiện hiện đại này là thứ mà giờ ta chuyển sự chú ý sang.

- **ÔN TẬP:**
- *Tính trễ* (hysteresis) điện, xu hướng của một linh kiện giữ ”bật” (dẫn) sau khi bắt đầu dẫn và giữ ”tắt” (không dẫn) sau khi ngừng dẫn, giúp giải thích vì sao tia sét tồn tại dưới dạng các xung dòng điện thoáng qua chứ không phải phóng điện liên tục qua không khí.
- Các đèn phóng điện khí (gas-discharge) đơn giản như bóng đèn neon thể hiện tính trễ điện.
- Các đèn phóng điện khí (gas-discharge) tiên tiến hơn đã được chế tạo với các phần tử điều khiển để điện áp ”bật” (turn-on) của chúng có thể được chỉnh bằng một tín hiệu bên ngoài. Loại đèn phổ biến nhất trong số này được gọi là *thyratron*.
- Các mạch dao động đơn giản gọi là *mạch dao động hồi phục* (relaxation oscillators) có thể được tạo ra chỉ với một mạng nạp resistor-tụ điện (resistor-capacitor) và một linh kiện có tính trễ nối song song với tụ điện.

## 7.3 Diode Shockley

Phần khảo sát thyristor của ta bắt đầu với một linh kiện gọi là *diode bốn lớp* (four-layer diode), còn được gọi là *diode PNPN*, hay *diode Shockley* theo tên người phát minh, William Shockley. Không nên nhầm nó với *diode Schottky*, linh kiện kim loại-semiconductor (metal-semiconductor) hai lớp (two-layer) nổi tiếng với tốc độ chuyển mạch cao. Một hình minh hoạ thô sơ về diode Shockley, thường thấy trong sách giáo khoa, là một khối kẹp bốn lớp (four-layer) gồm vật liệu semiconductor P-N-P-N, Hình 7.5.

![](images/p329_1.png)

Hình 7.5: Diode Shockley hay diode 4 lớp (4-layer)

Đáng tiếc là hình minh hoạ đơn giản này chẳng giúp người xem hiểu nó hoạt động như thế nào hay tại sao. Hãy xét một cách vẽ khác về cấu tạo của linh kiện trong Hình 7.6.

![](images/p329_2.png)

Hình 7.6: Mạch transistor tương đương của diode Shockley

Vẽ như thế này, nó trông như một bộ gồm các transistor lưỡng cực nối với nhau, một PNP và một NPN. Vẽ bằng các ký hiệu sơ đồ tiêu chuẩn, và tôn trọng nồng độ pha tạp các lớp không thể hiện trong hình trước, diode Shockley trông như thế này (Hình 7.7)

![](images/p330_1.png)

Hình 7.7: Diode Shockley: sơ đồ vật lý, sơ đồ mạch tương đương, và ký hiệu sơ đồ.

Hãy nối một linh kiện như vậy với một nguồn điện áp thay đổi được và xem điều gì xảy ra: (Hình 7.8)

![](images/p330_2.png)

Hình 7.8: Mạch tương đương diode Shockley được cấp nguồn.

Khi không có điện áp đặt vào, dĩ nhiên sẽ không có dòng điện. Khi điện áp mới bắt đầu tăng, vẫn chưa có dòng điện vì không transistor nào bật được: cả hai đều ở chế độ ngắt. Để hiểu tại sao, hãy xét điều cần để bật một transistor lưỡng cực tiếp giáp: dòng điện qua tiếp giáp base-emitter. Như bạn thấy trong sơ đồ, dòng điện base qua transistor dưới được điều khiển bởi transistor trên, và dòng điện base qua transistor trên được điều khiển bởi transistor dưới. Nói cách khác, không transistor nào bật được cho tới khi transistor *kia* bật. Điều ta có ở đây, theo cách nói thông tục, gọi là một Catch-22.

Vậy làm sao diode Shockley có thể dẫn dòng điện, nếu các transistor cấu thành nó cứ khăng khăng giữ mình ở trạng thái ngắt? Câu trả lời nằm ở hành vi của transistor *thực* khác với transistor *lý tưởng*. Một transistor lưỡng cực lý tưởng sẽ không bao giờ dẫn dòng điện collector nếu không có dòng điện base, bất kể ta đặt điện áp nhiều hay ít giữa collector và emitter. Ngược lại, transistor thực có giới hạn rõ ràng về lượng điện áp collector-emitter mà mỗi chiếc chịu được trước khi một chiếc bị đánh thủng và dẫn. Nếu hai transistor thực được nối theo cách này để tạo thành diode Shockley, mỗi chiếc sẽ dẫn nếu pin đặt đủ điện áp giữa anode và cathode để làm một trong hai bị đánh thủng. Một khi một transistor bị đánh thủng và bắt đầu dẫn, nó sẽ cho dòng điện base qua transistor kia, làm transistor kia bật theo cách bình thường, rồi transistor kia lại cho dòng điện base qua transistor thứ nhất. Kết quả cuối cùng là cả hai transistor đều bão hoà, giờ giữ nhau ở trạng thái bật thay vì tắt.

Vậy, ta có thể buộc diode Shockley bật bằng cách đặt đủ điện áp giữa anode và cathode. Như ta đã thấy, điều này chắc chắn sẽ làm một trong hai transistor bật, rồi transistor đó bật transistor kia, cuối cùng ”chốt” cả hai transistor ở trạng thái bật, nơi mỗi chiếc sẽ có xu hướng giữ nguyên. Nhưng giờ làm sao để hai transistor tắt trở lại? Ngay cả khi điện áp đặt vào được giảm xuống một điểm thấp hơn hẳn mức cần để diode Shockley bắt đầu dẫn, nó vẫn sẽ tiếp tục dẫn vì cả hai transistor giờ đều có dòng điện base để duy trì sự dẫn điện bình thường, có điều khiển. Câu trả lời là giảm điện áp đặt vào xuống một điểm thấp hơn nhiều, nơi có quá ít dòng điện chạy để duy trì phân cực transistor, tại điểm đó một trong hai transistor sẽ ngắt, rồi làm ngừng dòng điện base qua transistor kia, khoá cả hai transistor ở trạng thái ”tắt” như mỗi chiếc đã ở trước khi có bất kỳ điện áp nào được đặt vào.

Nếu ta vẽ chuỗi sự kiện này và biểu diễn kết quả trên một đồ thị I/V, tính trễ sẽ hiện rõ. Trước tiên, ta sẽ quan sát mạch khi nguồn điện áp DC (pin) được đặt ở điện áp bằng không: (Hình 7.9)

![](images/p331_1.png)

Hình 7.9: Điện áp đặt vào bằng không; dòng điện bằng không

Tiếp theo, ta sẽ tăng đều điện áp DC. Dòng điện qua mạch bằng hoặc gần bằng không, vì chưa transistor nào đạt giới hạn đánh thủng: (Hình 7.10)

Khi đạt giới hạn đánh thủng điện áp của một transistor, nó sẽ bắt đầu dẫn dòng điện collector dù chưa có dòng điện base nào đi qua nó. Bình thường, cách đối xử này sẽ phá huỷ một transistor lưỡng cực tiếp giáp, nhưng các tiếp giáp PNP cấu thành diode Shockley được chế tạo để chịu kiểu lạm dụng này, tương tự cách diode Zener được chế tạo để chịu đánh thủng ngược mà không bị hư hại. Để minh hoạ, tôi sẽ giả sử transistor dưới bị đánh thủng trước, đưa dòng điện qua base của transistor trên: (Hình 7.11)

Khi transistor trên nhận dòng điện base, nó bật như mong đợi. Tác động này cho phép transistor dưới dẫn bình thường, hai transistor ”khoá” mình ở trạng thái ”bật”. Toàn bộ dòng điện nhanh chóng xuất hiện trong mạch: (Hình 7.12)

![](images/p332_1.png)

Hình 7.10: Có điện áp đặt vào; vẫn chưa có dòng điện

![](images/p332_2.png)

Hình 7.11: Đặt thêm điện áp; transistor dưới bị đánh thủng

![](images/p332_3.png)

Hình 7.12: Các transistor giờ dẫn hoàn toàn.

Hồi tiếp dương đã nhắc tới ở đầu chương này thể hiện rõ ở đây. Khi một transistor bị đánh thủng, nó cho dòng điện qua cấu trúc linh kiện. Dòng điện này có thể được xem là tín hiệu ”đầu ra” của linh kiện. Một khi dòng điện ra đã được thiết lập, nó tác động giữ cả hai transistor ở trạng thái bão hoà, nhờ đó bảo đảm dòng điện ra đáng kể được duy trì. Nói cách khác, dòng điện ra ”hồi tiếp” dương về đầu vào (dòng điện base của transistor) để giữ cả hai transistor ở trạng thái ”bật”, nhờ đó tự củng cố (hay *tái sinh*) chính nó.

Khi cả hai transistor được duy trì ở trạng thái bão hoà nhờ có dòng điện base dồi dào, mỗi chiếc sẽ tiếp tục dẫn ngay cả khi điện áp đặt vào giảm nhiều so với mức đánh thủng. Tác dụng của hồi tiếp dương là giữ cả hai transistor ở trạng thái bão hoà dù mất tác nhân kích thích đầu vào (điện áp cao ban đầu cần để đánh thủng một transistor và tạo dòng điện base qua transistor kia): (Hình 7.13)

![](images/p333_1.png)

Hình 7.13: Dòng điện được duy trì ngay cả khi điện áp giảm

Tuy nhiên, nếu nguồn điện áp DC bị vặn xuống quá thấp, mạch cuối cùng sẽ tới một điểm không còn đủ dòng điện để duy trì cả hai transistor ở trạng thái bão hoà. Khi một transistor cho ngày càng ít dòng điện collector đi qua, nó làm giảm dòng điện base của transistor kia, nhờ đó làm giảm dòng điện base của transistor thứ nhất. Vòng luẩn quẩn tiếp diễn nhanh chóng cho tới khi cả hai transistor rơi vào trạng thái ngắt: (Hình 7.14)

![](images/p333_2.png)

Hình 7.14: Nếu điện áp giảm quá thấp, cả hai transistor tắt.

Ở đây, hồi tiếp dương lại đang hoạt động: việc chu trình nhân/quả giữa hai transistor là ”luẩn quẩn” (dòng điện qua một chiếc giảm làm giảm dòng điện qua chiếc kia, lại làm giảm thêm dòng điện qua transistor thứ nhất) cho thấy một quan hệ dương giữa đầu ra (dòng điện được điều khiển) và đầu vào (dòng điện điều khiển qua base của các transistor).

Đường cong thu được trên đồ thị là một đường trễ điển hình: khi tín hiệu vào (điện áp) tăng rồi giảm, đầu ra (dòng điện) không đi theo cùng đường khi đi xuống như khi đi lên: (Hình 7.15)

![](images/p334_1.png)

Hình 7.15: Đường cong trễ

Nói đơn giản, diode Shockley có xu hướng giữ bật một khi đã bật, và giữ tắt một khi đã tắt. Không có chế độ ”ở giữa” (in-between) hay chế độ ”tích cực” nào trong hoạt động của nó: nó là một linh kiện thuần bật hoặc tắt, như mọi thyristor.

Vài thuật ngữ đặc biệt áp dụng cho diode Shockley và mọi linh kiện thyristor khác được xây dựng trên nền tảng diode Shockley. Đầu tiên là thuật ngữ dùng để mô tả trạng thái ”bật” của nó: *chốt* (latched). Từ ”chốt” (latch) gợi nhớ tới cơ cấu khoá cửa, vốn có xu hướng giữ cửa đóng một khi nó đã được đẩy đóng. Thuật ngữ *kích* (firing) chỉ việc khởi phát trạng thái chốt. Để diode Shockley chốt, điện áp đặt vào phải được tăng cho tới khi đạt *điểm vượt ngưỡng* (breakover). Dù tác động này được mô tả đúng nhất là sự đánh thủng (break*down*) transistor, thuật ngữ vượt ngưỡng (break*over*) được dùng thay vào vì kết quả là một cặp transistor cùng bão hoà lẫn nhau chứ không phải transistor bị phá huỷ. Một diode Shockley đang chốt được đặt lại (re-set) về trạng thái không dẫn bằng cách giảm dòng điện qua nó cho tới khi xảy ra *nhả do dòng thấp* (low-current dropout).

Lưu ý rằng diode Shockley có thể được kích theo cách khác ngoài vượt ngưỡng: *tốc độ tăng điện áp* (voltage rise) quá mức, hay *dv/dt*. Nếu điện áp đặt lên diode tăng với tốc độ thay đổi cao, nó có thể bị kích. Điều này có thể gây chốt (bật) diode do các điện dung tiếp giáp vốn có bên trong các transistor. Như bạn có thể nhớ, tụ điện chống lại *sự thay đổi* điện áp bằng cách kéo hoặc cấp dòng điện. Nếu điện áp đặt lên diode Shockley tăng quá nhanh, các điện dung nhỏ xíu đó sẽ kéo đủ dòng điện trong khoảng thời gian đó để kích hoạt cặp transistor, làm cả hai bật. Thường thì kiểu chốt này là không mong muốn, và có thể được giảm thiểu bằng cách lọc tần số cao (high-frequency) (tăng điện áp nhanh) khỏi diode bằng các cuộn cảm nối tiếp và các mạng resistor-tụ điện (resistor-capacitor) song song gọi là *mạch dập* (snubbers): (Hình 7.16)

Giới hạn tốc độ tăng điện áp của diode Shockley được gọi là *tốc độ tăng điện áp tới hạn* (critical rate of voltage rise). Nhà sản xuất thường cung cấp thông số này cho các linh kiện họ bán.

- **ÔN TẬP:**
- Diode Shockley là linh kiện semiconductor PNPN bốn lớp (four-layer). Chúng hoạt động như một cặp transistor PNP và NPN nối với nhau.

![](images/p335_1.png)

Hình 7.16: Cả cuộn cảm nối tiếp lẫn mạch “dập” (snubber) resistor-tụ điện (resistor-capacitor) song song đều giúp giảm thiểu việc diode Shockley chịu điện áp tăng quá nhanh.

- Như mọi thyristor, diode Shockley có xu hướng giữ bật một khi đã bật (*chốt* (latched)), và giữ tắt một khi đã tắt.
- Để chốt diode Shockley, hãy vượt quá điện áp *vượt ngưỡng* (breakover) anode-cathode (anode-to-cathode), hoặc vượt quá *tốc độ tăng điện áp tới hạn* (critical rate of voltage rise) anode-cathode (anode-to-cathode).
- Để diode Shockley ngừng dẫn, hãy giảm dòng điện qua nó xuống dưới ngưỡng *nhả do dòng thấp* (low-current dropout).

## 7.4 DIAC

Như mọi diode, diode Shockley là linh kiện một chiều; tức là chúng chỉ dẫn dòng điện theo một chiều. Nếu muốn hoạt động hai chiều (AC), có thể ghép hai diode Shockley song song quay về hai hướng khác nhau để tạo thành một loại thyristor mới, *DIAC*: (Hình 7.17)

![](images/p335_2.png)

Hình 7.17: DIAC

DIAC hoạt động với điện áp DC đặt lên nó thì hành xử y hệt diode Shockley. Tuy nhiên, với AC, hành vi khác với điều người ta có thể nghĩ. Vì dòng điện xoay chiều liên tục đảo chiều, DIAC sẽ không giữ chốt lâu hơn một nửa chu kỳ (one-half cycle). Nếu DIAC bị chốt, nó sẽ tiếp tục dẫn dòng điện chỉ chừng nào còn điện áp để đẩy đủ dòng điện theo chiều đó. Khi cực tính AC đảo, như nó phải xảy ra hai lần mỗi chu kỳ, DIAC sẽ nhả do không đủ dòng điện, cần một lần vượt ngưỡng nữa trước khi nó dẫn lại. Kết quả là dạng sóng dòng điện trong Hình 7.18.

![](images/p336_1.png)

Hình 7.18: Dạng sóng DIAC

DIAC hầu như không bao giờ được dùng một mình, mà kết hợp với các linh kiện thyristor khác.

## 7.5 Bộ chỉnh lưu điều khiển bằng silicon (Silicon-Controlled Rectifier, SCR)

Diode Shockley là những linh kiện thú vị, nhưng khá hạn chế về ứng dụng. Tuy nhiên, có thể mở rộng tính hữu dụng của chúng bằng cách trang bị cho chúng một phương tiện chốt khác. Khi làm vậy, mỗi chiếc trở thành một linh kiện khuếch đại thực thụ (dù chỉ ở chế độ bật/tắt), và ta gọi chúng là *bộ chỉnh lưu điều khiển bằng silicon* (silicon-controlled rectifiers), hay *SCR*.

Bước tiến từ diode Shockley lên SCR đạt được bằng một bổ sung nhỏ, thực ra chẳng gì hơn một dây nối thứ ba vào cấu trúc PNPN sẵn có: (Hình 7.19)

![](images/p336_2.png)

Hình 7.19: Bộ chỉnh lưu điều khiển bằng silicon (Silicon-Controlled Rectifier, SCR)

Nếu gate của SCR để *thả nổi* (floating) (không nối), nó hành xử y hệt diode Shockley. Nó có thể được chốt bằng điện áp vượt ngưỡng hoặc bằng cách vượt quá tốc độ tăng điện áp tới hạn giữa anode và cathode, giống như với diode Shockley. Việc nhả được thực hiện bằng cách giảm dòng điện cho tới khi một hoặc cả hai transistor bên trong rơi vào chế độ ngắt, cũng giống diode Shockley. Tuy nhiên, vì cực gate nối trực tiếp với base của transistor dưới, nó có thể được dùng làm phương tiện khác để chốt SCR. Bằng cách đặt một điện áp nhỏ giữa gate và cathode, transistor dưới sẽ bị buộc *bật* nhờ dòng điện base sinh ra, điều này sẽ làm transistor trên dẫn, rồi transistor trên cấp dòng điện cho base của transistor dưới để nó không còn cần được kích hoạt bằng điện áp gate nữa. Dĩ nhiên, dòng điện gate cần để khởi phát việc chốt (latch-up) sẽ thấp hơn nhiều so với dòng điện qua SCR từ cathode tới anode, nên SCR quả thực đạt được một mức khuếch đại.

Phương pháp làm SCR dẫn này được gọi là *kích* (triggering), và đây là cách phổ biến nhất, hơn hẳn các cách khác, để chốt SCR trong thực tế. Thực ra, SCR thường được chọn sao cho điện áp vượt ngưỡng của nó cao hơn hẳn điện áp lớn nhất dự kiến từ nguồn power, để nó *chỉ* có thể được bật bằng một xung điện áp có chủ ý đặt vào gate.

Cần nhắc rằng SCR *đôi khi* có thể được tắt bằng cách nối tắt trực tiếp cực gate và cực cathode với nhau, hoặc bằng cách ”kích ngược” (reverse-triggering) gate bằng một điện áp âm (so với cathode), để transistor dưới bị buộc vào trạng thái ngắt. Tôi nói điều này ”đôi khi” khả thi vì nó đòi hỏi rẽ toàn bộ dòng điện collector của transistor trên đi vòng qua base của transistor dưới. Dòng điện này có thể đáng kể, khiến việc tắt (shut-off) SCR bằng kích trở nên khó khăn, ở mức tốt nhất. Một biến thể của SCR, gọi là thyristor *tắt bằng gate* (Gate-Turn-Off), hay *GTO*, làm việc này dễ hơn. Nhưng ngay cả với GTO, dòng điện gate cần để tắt nó có thể lên tới 20% dòng điện anode (tải)! Ký hiệu sơ đồ của GTO được vẽ trong hình minh hoạ sau: (Hình 7.20)

![](images/p337_1.png)

Hình 7.20: Thyristor tắt bằng gate (Gate Turn-Off thyristor, GTO)

SCR và GTO có cùng sơ đồ tương đương (hai transistor nối theo kiểu hồi tiếp dương (positive-feedback)), khác biệt duy nhất là các chi tiết cấu tạo được thiết kế để transistor NPN có β lớn hơn transistor PNP. Điều này cho phép một dòng điện gate nhỏ hơn (thuận hoặc ngược) có mức kiểm soát lớn hơn đối với sự dẫn điện từ cathode tới anode, với trạng thái chốt của transistor PNP phụ thuộc vào trạng thái của transistor NPN nhiều hơn là ngược lại. Thyristor tắt bằng gate (Gate-Turn-Off) còn được gọi là *Công tắc điều khiển bằng gate* (Gate-Controlled Switch), hay *GCS*.

Có thể thực hiện một phép thử sơ bộ chức năng của SCR, hoặc ít nhất là nhận dạng các cực, bằng ohmmeter. Vì kết nối bên trong giữa gate và cathode là một tiếp giáp PN duy nhất, meter phải chỉ thông mạch giữa hai cực này khi que đo đỏ ở gate và que đo đen ở cathode như thế này: (Hình 7.21)

Mọi phép đo thông mạch khác thực hiện trên SCR sẽ cho kết quả ”hở” (”OL” trên một số màn hình multimeter số). Phải hiểu rằng phép thử này rất thô sơ và *không* phải là một đánh giá toàn diện về SCR. SCR có thể cho chỉ số ohmmeter tốt mà vẫn bị hỏng. Rốt cuộc, cách duy nhất để kiểm tra SCR là cho nó chịu dòng điện tải.

![](images/p338_1.png)

Hình 7.21: Phép thử sơ bộ SCR

Nếu bạn dùng multimeter có chức năng ”kiểm tra diode”, số chỉ điện áp tiếp giáp gate-cathode (gate-to-cathode) bạn nhận được có thể khớp hoặc không khớp với giá trị kỳ vọng của một tiếp giáp PN silicon (khoảng 0.7 volt). Trong một số trường hợp, bạn sẽ đọc được điện áp tiếp giáp thấp hơn nhiều: chỉ vài phần trăm volt. Điều này là do một resistor bên trong nối giữa gate và cathode được tích hợp trong một số SCR. Resistor này được thêm vào để SCR ít bị kích nhầm bởi các gai điện áp ngẫu nhiên, từ ”nhiễu” mạch hoặc từ phóng tĩnh điện. Nói cách khác, có một resistor nối qua tiếp giáp gate-cathode đòi hỏi phải đặt một tín hiệu kích *mạnh* (dòng điện đáng kể) để chốt SCR. Đặc điểm này thường thấy ở các SCR lớn hơn, không có ở các SCR nhỏ. Hãy nhớ rằng SCR có resistor bên trong nối giữa gate và cathode sẽ chỉ thông mạch *theo cả hai chiều* giữa hai cực đó: (Hình 7.22)

![](images/p338_2.png)

Hình 7.22: SCR lớn hơn có resistor nối gate với cathode.

Các SCR ”bình thường”, không có resistor bên trong này, đôi khi được gọi là SCR *gate nhạy* (sensitive gate) vì có khả năng bị kích bởi tín hiệu gate dương nhỏ nhất.

Mạch thử SCR vừa thực dụng như một công cụ chẩn đoán để kiểm tra các SCR bị nghi ngờ, vừa là một trợ giúp tuyệt vời để hiểu hoạt động cơ bản của SCR. Một nguồn điện áp DC được dùng để cấp nguồn cho mạch, và hai công tắc nút nhấn lần lượt được dùng để chốt và nhả chốt SCR: (Hình 7.23)

![](images/p339_1.png)

Hình 7.23: Mạch thử SCR

Nhấn công tắc nút nhấn ”bật” thường hở (normally-open) sẽ nối gate với anode, cho dòng điện từ cực âm của pin, qua tiếp giáp PN cathode-gate, qua công tắc, qua resistor tải, và trở về pin. Dòng điện gate này sẽ buộc SCR chốt bật, cho dòng điện đi thẳng từ cathode tới anode mà không cần kích thêm qua gate. Khi nút nhấn ”bật” được nhả ra, tải vẫn phải còn được cấp điện.

Nhấn công tắc nút nhấn ”tắt” thường đóng (normally-closed) sẽ ngắt mạch, buộc dòng điện qua SCR ngừng lại, nhờ đó buộc nó tắt (nhả do dòng thấp (low-current dropout)).

Nếu SCR không chốt được, vấn đề có thể nằm ở tải chứ không phải SCR. Cần một lượng dòng điện tải tối thiểu nhất định để giữ SCR chốt ở trạng thái ”bật”. Mức dòng điện tối thiểu này được gọi là *dòng điện duy trì* (holding current). Một tải có giá trị điện trở quá lớn có thể không kéo đủ dòng điện để giữ SCR chốt khi dòng điện gate ngừng, nhờ đó gây ấn tượng sai rằng SCR bị hỏng (không chốt được) trong mạch thử. Giá trị dòng điện duy trì của các SCR khác nhau thường có từ nhà sản xuất. Giá trị dòng điện duy trì điển hình nằm trong khoảng từ 1 milliamp tới 50 milliamp hoặc hơn đối với các loại lớn hơn.

Để phép thử thật sự toàn diện, cần thử nhiều hơn chỉ tác động kích. Giới hạn điện áp vượt ngưỡng thuận của SCR có thể được thử bằng cách tăng nguồn điện áp DC (không nhấn nút nào) cho tới khi SCR tự chốt. Hãy cẩn thận rằng phép thử vượt ngưỡng có thể cần điện áp rất cao: nhiều SCR power có định mức điện áp vượt ngưỡng 600 volt hoặc hơn! Ngoài ra, nếu có sẵn máy phát xung điện áp, tốc độ tăng điện áp tới hạn của SCR có thể được thử theo cùng cách: cho nó chịu các điện áp nguồn dạng xung với các tốc độ V/thời gian khác nhau, không nhấn công tắc nút nhấn nào, và xem khi nào nó chốt.

Ở dạng đơn giản này, mạch thử SCR có thể đủ dùng làm mạch điều khiển khởi động/dừng cho một động cơ DC, bóng đèn, hoặc tải thực tế khác: (Hình 7.24)

Một ứng dụng thực tế khác của SCR trong mạch DC là làm linh kiện *crowbar* (xà beng) để bảo vệ quá áp. Một mạch ”crowbar” gồm một SCR đặt song song với đầu ra của nguồn cấp DC, để tạo một ngắn mạch (short-circuit) trực tiếp ở đầu ra của nguồn cấp đó nhằm ngăn điện áp quá mức tới tải. Hư hại cho SCR và nguồn cấp được ngăn bằng cách đặt khéo léo một cầu chì hoặc một điện trở nối tiếp đáng kể phía trước SCR để giới hạn dòng điện ngắn mạch (short-circuit): (Hình 7.25)

![](images/p340_1.png)

Hình 7.24: Mạch điều khiển khởi động/dừng động cơ DC

![](images/p340_2.png)

Hình 7.25: Mạch crowbar dùng trong nguồn cấp DC

Một linh kiện hay mạch nào đó cảm nhận điện áp ra sẽ được nối với gate của SCR, để khi xảy ra tình trạng quá áp, điện áp sẽ được đặt giữa gate và cathode, kích SCR và buộc cầu chì đứt. Tác dụng sẽ gần giống như thả một thanh xà beng thép đặc nằm ngang qua các cực đầu ra của nguồn cấp, do đó có tên mạch.

Phần lớn ứng dụng của SCR là để điều khiển power AC, dù thực tế SCR vốn là linh kiện DC (một chiều). Nếu cần dòng điện mạch hai chiều, có thể dùng nhiều SCR, với một hoặc nhiều chiếc quay về mỗi chiều để chịu dòng điện qua cả hai nửa chu kỳ (half-cycles) của sóng AC. Lý do chính khiến SCR được dùng cho các ứng dụng điều khiển power AC là đáp ứng độc đáo của thyristor đối với dòng điện xoay chiều. Như ta đã thấy, đèn thyratron (phiên bản đèn điện tử của SCR) và DIAC, một linh kiện có tính trễ được kích bật trong một phần của nửa chu kỳ (half-cycle) AC sẽ chốt và giữ bật suốt phần còn lại của nửa chu kỳ (half-cycle) cho tới khi dòng điện AC giảm về không, như nó phải xảy ra để bắt đầu nửa chu kỳ (half-cycle) tiếp theo. Ngay trước điểm qua không (zero-crossover) của dạng sóng dòng điện, thyristor sẽ tắt do không đủ dòng điện (hành vi này còn được gọi là *chuyển mạch tự nhiên* (natural commutation)) và phải được kích lại trong chu kỳ tiếp theo. Kết quả là một dòng điện mạch tương đương với một sóng sin bị ”cắt vụn” (chopped up). Để ôn lại, đây là đồ thị đáp ứng của DIAC với một điện áp AC có đỉnh vượt quá điện áp vượt ngưỡng của DIAC: (Hình 7.26)

![](images/p341_1.png)

Hình 7.26: Đáp ứng hai chiều của DIAC

Với DIAC, giới hạn điện áp vượt ngưỡng đó là một đại lượng cố định. Với SCR, ta kiểm soát được chính xác khi nào linh kiện chốt bằng cách kích gate tại bất kỳ thời điểm nào dọc theo dạng sóng. Bằng cách nối một mạch điều khiển thích hợp vào gate của SCR, ta có thể ”cắt” sóng sin tại bất kỳ điểm nào để điều khiển power tới tải theo tỷ lệ thời gian (time-proportioned).

Lấy mạch trong Hình 7.27 làm ví dụ. Ở đây, một SCR được đặt trong mạch để điều khiển power tới tải từ một nguồn AC.

![](images/p341_2.png)

Hình 7.27: SCR điều khiển power AC

Là một linh kiện một chiều (one-way), nhiều nhất ta chỉ có thể cấp power nửa sóng (half-wave) cho tải, trong nửa chu kỳ (half-cycle) AC mà cực tính điện áp nguồn là dương ở trên và âm ở dưới. Tuy nhiên, để minh hoạ khái niệm cơ bản về điều khiển theo tỷ lệ thời gian (time-proportional), mạch đơn giản này tốt hơn một mạch điều khiển power toàn sóng (full-wave) (vốn cần hai SCR).

Khi không kích gate, và điện áp nguồn AC thấp hơn hẳn định mức điện áp vượt ngưỡng của SCR, SCR sẽ không bao giờ bật. Nối gate của SCR với anode qua một diode chỉnh lưu thông thường (để ngăn dòng điện ngược qua gate trong trường hợp SCR có resistor gate-cathode tích hợp (built-in)), sẽ cho phép SCR được kích gần như ngay lập tức ở đầu mỗi nửa chu kỳ (half-cycle) dương: (Hình 7.28)

Tuy nhiên, ta có thể làm trễ việc kích SCR bằng cách chèn một điện trở vào mạch gate, nhờ đó tăng lượng sụt áp cần có trước khi đủ dòng điện gate để kích SCR. Nói cách khác, nếu ta làm cho electron khó chạy qua gate hơn bằng cách thêm một điện trở, điện áp AC sẽ phải đạt một điểm cao hơn trong chu kỳ của nó trước khi có đủ dòng điện gate để bật SCR. Kết quả như trong Hình 7.29.

![](images/p342_1.png)

Hình 7.28: Gate nối trực tiếp với anode qua một diode; dòng điện nửa sóng (half-wave) gần như trọn vẹn qua tải.

![](images/p342_2.png)

Hình 7.29: Điện trở được chèn vào mạch gate; dòng điện qua tải ít hơn nửa sóng (half-wave).

Khi nửa sóng sin (half-sine) bị cắt nhiều hơn do kích SCR trễ, tải nhận ít power trung bình hơn (power được cấp trong ít thời gian hơn trong một chu kỳ). Bằng cách làm resistor gate nối tiếp thay đổi được, ta có thể điều chỉnh power theo tỷ lệ thời gian (time-proportioned): (Hình 7.30)

Đáng tiếc là sơ đồ điều khiển này có một hạn chế đáng kể. Khi dùng dạng sóng nguồn AC làm tín hiệu kích SCR, ta giới hạn việc điều khiển trong nửa đầu của nửa chu kỳ (half-cycle) của dạng sóng. Nói cách khác, ta không thể đợi tới *sau* đỉnh sóng mới kích SCR. Điều này có nghĩa là ta chỉ có thể giảm power tới mức SCR bật ngay tại đỉnh sóng: (Hình 7.31)

![](images/p343_1.png)

Hình 7.30: Tăng điện trở làm nâng mức ngưỡng, khiến ít power được cấp tới tải hơn. Giảm điện trở làm hạ mức ngưỡng, khiến nhiều power được cấp tới tải hơn.

![](images/p343_2.png)

Hình 7.31: Mạch ở mức đặt power tối thiểu

Nâng ngưỡng kích thêm nữa sẽ khiến mạch hoàn toàn không kích, vì ngay cả đỉnh của điện áp power AC cũng không đủ để kích SCR. Kết quả là tải không nhận được power nào.

Một giải pháp tài tình cho tình thế khó khăn trong điều khiển này là thêm một tụ dịch pha (phase-shifting) vào mạch: (Hình 7.32)

![](images/p344_1.png)

Hình 7.32: Thêm một tụ dịch pha (phase-shifting) vào mạch

Dạng sóng nhỏ hơn vẽ trên đồ thị là điện áp trên tụ điện. Để minh hoạ sự dịch pha, tôi giả sử tình trạng điện trở điều khiển cực đại, khi SCR hoàn toàn không kích và không có dòng điện tải, ngoại trừ chút dòng điện nhỏ đi qua resistor điều khiển và tụ điện. Điện áp tụ điện này sẽ bị dịch pha (phase-shifted) từ 0<sup>o</sup> tới 90<sup>o</sup> trễ sau dạng sóng AC của nguồn power. Khi điện áp bị dịch pha (phase-shifted) này đạt mức đủ cao, SCR sẽ được kích.

Khi có đủ điện áp trên tụ điện để định kỳ kích SCR, dạng sóng dòng điện tải thu được sẽ trông giống Hình 7.33)

Vì dạng sóng tụ điện vẫn đang *tăng* sau khi dạng sóng power AC chính đã đạt đỉnh, có thể kích SCR ở một mức ngưỡng vượt quá đỉnh đó, nhờ đó cắt sóng dòng điện tải nhiều hơn so với khả năng của mạch đơn giản hơn. Trên thực tế, dạng sóng điện áp tụ điện phức tạp hơn một chút so với những gì vẽ ở đây, hình dạng sin của nó bị méo mỗi lần SCR chốt bật. Tuy nhiên, điều tôi đang cố minh hoạ ở đây là tác động kích trễ có được nhờ mạng RC dịch pha (phase-shifting); vì vậy, một dạng sóng đơn giản hoá, không méo là đủ cho mục đích này.

SCR cũng có thể được kích, hay ”phát hoả”, bằng các mạch phức tạp hơn. Trong khi mạch trình bày trước đó đủ cho một ứng dụng đơn giản như điều khiển bóng đèn, các bộ điều khiển động cơ công nghiệp lớn thường dựa vào các phương pháp kích tinh vi hơn. Đôi khi, biến áp xung được dùng để ghép mạch kích với gate và cathode của SCR nhằm cách ly điện giữa mạch kích và mạch power: (Hình 7.34)

Khi dùng nhiều SCR để điều khiển power, các cathode của chúng thường *không* chung điện, gây khó khăn khi nối một mạch kích duy nhất tới mọi SCR như nhau. Một ví dụ là *bộ chỉnh lưu cầu có điều khiển* (controlled bridge rectifier) vẽ trong Hình 7.35.

![](images/p345_1.png)

Hình 7.33: Tín hiệu bị dịch pha (Phase-shifted) kích SCR dẫn.

![](images/p345_2.png)

Hình 7.34: Ghép tín hiệu kích bằng biến áp tạo sự cách ly.

![](images/p345_3.png)

Hình 7.35: Bộ chỉnh lưu cầu có điều khiển

Trong bất kỳ mạch chỉnh lưu cầu nào, các diode chỉnh lưu (trong ví dụ này là các SCR chỉnh lưu) phải dẫn theo các cặp đối nhau. SCR<sub>1</sub> và SCR<sub>3</sub> phải được kích đồng thời, và SCR<sub>2</sub> và SCR<sub>4</sub> phải được kích cùng nhau thành một cặp. Tuy nhiên, như bạn sẽ để ý, các cặp SCR này không có chung các kết nối cathode, nghĩa là sẽ không được nếu chỉ đơn giản mắc song song các kết nối gate tương ứng và nối một nguồn điện áp duy nhất để kích cả hai: (Hình 7.36)

![](images/p346_1.png)

Hình 7.36: Cách này sẽ không kích được SCR<sub>2</sub> và SCR<sub>4</sub> thành một cặp.

Dù nguồn điện áp kích vẽ ở đây sẽ kích SCR<sub>4</sub>, nó sẽ không kích đúng SCR<sub>2</sub> vì hai thyristor không có chung kết nối cathode để làm mốc cho điện áp kích đó. Tuy nhiên, các biến áp xung nối gate của hai thyristor với một nguồn điện áp kích chung *sẽ* hoạt động: (Hình 7.37)

![](images/p346_2.png)

Hình 7.37: Ghép các gate bằng biến áp cho phép kích SCR<sub>2</sub> và SCR<sub>4</sub> .

Hãy nhớ rằng mạch này chỉ thể hiện kết nối gate cho hai trong bốn SCR. Các biến áp xung và nguồn kích cho SCR<sub>1</sub> và SCR<sub>3</sub>, cũng như chi tiết của bản thân các nguồn xung, đã được lược bỏ cho đơn giản.

Bộ chỉnh lưu cầu có điều khiển không chỉ giới hạn ở các thiết kế một pha (single-phase). Trong hầu hết các hệ thống điều khiển công nghiệp, power AC có sẵn ở dạng ba pha (three-phase) để đạt hiệu suất tối đa, và các mạch điều khiển bán dẫn (solid-state) được chế tạo để tận dụng điều đó. Một mạch chỉnh lưu có điều khiển ba pha (three-phase) chế tạo bằng SCR, không vẽ biến áp xung hay mạch kích, sẽ trông như Hình 7.38.

![](images/p347_1.png)

Hình 7.38: Điều khiển tải bằng cầu SCR ba pha (Three-phase)

- **ÔN TẬP:**
- *Bộ chỉnh lưu điều khiển bằng silicon* (Silicon-Controlled Rectifier), hay *SCR*, về bản chất là một diode Shockley có thêm một cực. Cực thêm này được gọi là *gate*, và nó được dùng để *kích* (trigger) linh kiện vào trạng thái dẫn (chốt nó) bằng cách đặt một điện áp nhỏ.
- Để kích, hay *phát hoả* (fire), một SCR, phải đặt điện áp giữa gate và cathode, dương ở gate và âm ở cathode. Khi kiểm tra SCR, một kết nối thoáng qua giữa gate và anode là đủ về cực tính, cường độ và thời lượng để kích nó.
- SCR có thể được kích bằng việc kích có chủ ý cực gate, điện áp quá mức (đánh thủng) giữa anode và cathode, hoặc tốc độ tăng điện áp quá mức giữa anode và cathode. SCR có thể được tắt khi dòng điện anode giảm xuống dưới *giá trị dòng điện duy trì* (holding current value) (nhả do dòng thấp (low-current dropout)), hoặc bằng cách ”kích ngược” (reverse-firing) gate (đặt một điện áp âm vào gate). Kích ngược (Reverse-firing) chỉ đôi khi hiệu quả, và luôn đòi hỏi dòng điện gate cao.
- Một biến thể của SCR, gọi là thyristor tắt bằng gate (Gate-Turn-Off thyristor, GTO), được thiết kế riêng để tắt bằng kích ngược. Ngay cả khi đó, kích ngược vẫn cần dòng điện khá cao: thường là 20% dòng điện anode.
- Có thể nhận dạng các cực của SCR bằng meter đo thông mạch: chỉ có hai cực cho thấy có thông mạch giữa chúng là gate và cathode. Cực gate và cực cathode nối với một tiếp giáp PN bên trong SCR, nên meter đo thông mạch phải cho số đo giống diode (diode-like) giữa hai cực này khi que đỏ (+) ở gate và que đen (-) ở cathode. Tuy nhiên, hãy cẩn thận rằng một số SCR lớn có resistor bên trong nối giữa gate và cathode, điều này sẽ ảnh hưởng tới mọi số đo thông mạch mà meter đo được.
- SCR là những *bộ chỉnh lưu* thực thụ: chúng chỉ cho dòng điện qua theo một chiều. Điều này có nghĩa là chúng không thể dùng một mình để điều khiển power AC toàn sóng (full-wave).
- Nếu các diode trong một mạch chỉnh lưu được thay bằng SCR, bạn có nền tảng của một mạch chỉnh lưu *có điều khiển*, nhờ đó power DC tới tải có thể được phân bổ theo tỷ lệ thời gian (time-proportioned) bằng cách kích các SCR tại các điểm khác nhau dọc dạng sóng power AC.

## 7.6 TRIAC

SCR là linh kiện dòng điện một chiều (one-way), khiến chúng chỉ hữu ích để điều khiển DC. Nếu hai SCR được ghép song song ngược chiều (back-to-back) giống như hai diode Shockley được ghép để tạo thành DIAC, ta có một linh kiện mới gọi là *TRIAC*: (Hình 7.39)

![](images/p348_1.png)

Hình 7.39: Mạch SCR tương đương của TRIAC và, ký hiệu sơ đồ TRIAC

Vì các SCR riêng lẻ dùng linh hoạt hơn trong các hệ thống điều khiển tiên tiến, chúng thường thấy hơn trong các mạch như bộ truyền động động cơ; TRIAC thường thấy trong các ứng dụng đơn giản, power thấp (low-power) như công tắc dimmer gia dụng. Một mạch dimmer bóng đèn đơn giản được vẽ trong Hình 7.40, có kèm mạng resistor-tụ điện (resistor-capacitor) dịch pha (phase-shifting) cần thiết để kích sau đỉnh (after-peak).

![](images/p348_2.png)

Hình 7.40: TRIAC điều khiển power theo pha (phase-control)

TRIAC nổi tiếng là kích không *đối xứng*. Điều này có nghĩa là chúng thường không kích ở cùng chính xác một mức điện áp gate cho cực tính này như cho cực tính kia. Nói chung, điều này không mong muốn, vì kích không đối xứng tạo ra dạng sóng dòng điện có nhiều tần số hài đa dạng hơn. Các dạng sóng đối xứng trên và dưới đường trung tâm trung bình của chúng chỉ gồm các hài bậc lẻ (odd-numbered). Ngược lại, các dạng sóng không đối xứng chứa các hài bậc chẵn (even-numbered) (có thể kèm hoặc không kèm cả các hài bậc lẻ (odd-numbered)).

Vì mục tiêu giảm tổng thành phần hài trong hệ thống power, hài càng ít và càng ít đa dạng thì càng tốt – thêm một lý do khiến các SCR riêng lẻ được ưa dùng hơn TRIAC cho các mạch điều khiển công suất cao (high-power) phức tạp. Một cách để làm dạng sóng dòng điện của TRIAC đối xứng hơn là dùng một linh kiện bên ngoài TRIAC để định thời xung kích. Một DIAC đặt nối tiếp với gate làm việc này khá tốt: (Hình 7.41)

![](images/p349_1.png)

Hình 7.41: DIAC cải thiện tính đối xứng của việc điều khiển

Điện áp vượt ngưỡng của DIAC có xu hướng đối xứng hơn nhiều (giống nhau ở cực tính này như cực tính kia) so với ngưỡng điện áp kích của TRIAC. Vì DIAC ngăn mọi dòng điện gate cho tới khi điện áp kích đạt một mức nhất định, lặp lại được, theo cả hai chiều, điểm kích của TRIAC từ nửa chu kỳ (half-cycle) này sang nửa chu kỳ tiếp theo có xu hướng nhất quán hơn, và dạng sóng đối xứng hơn trên và dưới đường trung tâm của nó.

Thực tế mọi đặc tính và định mức của SCR đều áp dụng như nhau cho TRIAC, ngoại trừ việc TRIAC dĩ nhiên là hai chiều (có thể chịu dòng điện theo cả hai chiều). Không cần nói thêm nhiều về linh kiện này ngoại trừ một lưu ý quan trọng liên quan tới tên gọi các cực của nó.

Từ sơ đồ mạch tương đương vẽ trước đó, người ta có thể nghĩ rằng cực chính 1 và 2 hoán đổi được cho nhau. Không phải vậy! Dù hình dung TRIAC gồm hai SCR ghép với nhau là hữu ích, thực ra nó được chế tạo từ một mẩu vật liệu semiconductor duy nhất, được pha tạp và phân lớp thích hợp. Các đặc tính hoạt động thực tế có thể hơi khác so với model tương đương.

Điều này thể hiện rõ nhất khi so sánh hai thiết kế mạch đơn giản, một mạch hoạt động và một mạch không. Hai mạch sau là một biến thể của mạch dimmer bóng đèn vẽ trước đó, đã bỏ tụ dịch pha (phase-shifting) và DIAC cho đơn giản. Dù mạch thu được thiếu khả năng điều khiển tinh của phiên bản phức tạp hơn (có tụ điện và DIAC), nó *vẫn* hoạt động: (Hình 7.42)

Giả sử ta hoán đổi hai cực chính của TRIAC. Theo sơ đồ mạch tương đương vẽ ở phần trước của mục này, việc hoán đổi lẽ ra không tạo ra khác biệt gì. Mạch lẽ ra vẫn hoạt động: (Hình 7.43)

![](images/p350_1.png)

Hình 7.42: Mạch này với gate nối về MT<sub>2</sub> có hoạt động.

![](images/p350_2.png)

Hình 7.43: Khi gate bị đổi sang MT<sub>1</sub>, mạch này không hoạt động.

Tuy nhiên, nếu lắp mạch này, sẽ thấy nó không hoạt động! Tải sẽ không nhận được power nào, TRIAC hoàn toàn không chịu kích, bất kể resistor điều khiển được đặt ở giá trị điện trở thấp hay cao tới đâu. Mấu chốt để kích TRIAC thành công là bảo đảm gate nhận dòng điện kích từ phía *cực chính 2* của mạch (cực chính nằm ở phía đối diện với cực gate trên ký hiệu TRIAC). Việc nhận dạng các cực MT<sub>1</sub> và MT<sub>2</sub> phải được thực hiện qua mã linh kiện của TRIAC, có đối chiếu với datasheet hoặc sách tra cứu.

- **ÔN TẬP:**
- *TRIAC* hoạt động khá giống hai SCR nối song song ngược chiều (back-to-back) để hoạt động hai chiều (AC).
- Bộ điều khiển TRIAC thường thấy trong các mạch đơn giản, power thấp (low-power) hơn là trong các mạch phức tạp, công suất cao (high-power). Trong các mạch điều khiển power lớn, nhiều SCR có xu hướng được ưa dùng hơn.
- Khi được dùng để điều khiển power AC tới tải, TRIAC thường đi kèm DIAC nối nối tiếp với cực gate. DIAC giúp TRIAC kích đối xứng hơn (nhất quán hơn từ cực tính này sang cực tính kia).
- Cực chính 1 và 2 trên TRIAC *không* hoán đổi được cho nhau.
- Để kích TRIAC thành công, dòng điện gate phải đến từ phía *cực chính 2* (MT<sub>2</sub>) của mạch!

## 7.7 Optothyristor

Giống transistor lưỡng cực, SCR và TRIAC cũng được sản xuất dưới dạng linh kiện nhạy sáng (light-sensitive), tác động của ánh sáng chiếu vào thay thế chức năng của điện áp kích.

SCR điều khiển bằng quang (Optically-controlled) thường được biết đến bằng từ viết tắt *LASCR*, hay **L**ight **A**ctivated **SCR** (SCR kích hoạt bằng ánh sáng). Ký hiệu của nó, không có gì ngạc nhiên, trông như Hình 7.44.

![](images/p351_1.png)

Hình 7.44: SCR kích hoạt bằng ánh sáng

TRIAC điều khiển bằng quang (Optically-controlled) không được vinh dự có từ viết tắt riêng, mà thay vào đó được gọi một cách khiêm tốn là opto-TRIAC (opto-TRIACs). Ký hiệu sơ đồ của chúng được vẽ trong Hình 7.45.

![](images/p351_2.png)

Hình 7.45: Opto-TRIAC

Optothyristor (thuật ngữ chung chỉ LASCR hoặc opto-TRIAC) thường được tìm thấy bên trong các module ”optoisolator” kín.

## 7.8 Transistor đơn tiếp giáp (Unijunction Transistor, UJT)

**Transistor đơn tiếp giáp:** Dù transistor đơn tiếp giáp không phải là thyristor, linh kiện này có thể kích các thyristor lớn hơn bằng một xung ở base B1. *Transistor đơn tiếp giáp* (unijunction transistor) gồm một thanh silicon loại N (N-type) có một điểm nối loại P (P-type) ở giữa. Xem Hình 7.46(a). Các điểm nối ở hai đầu thanh được gọi là base B1 và B2; điểm giữa (mid-point) loại P (P-type) là emitter. Khi emitter bị ngắt, tổng điện trở R<sub>BBO</sub>, một mục trên datasheet, là tổng của R<sub>B1</sub> và R<sub>B2</sub> như trong Hình 7.46(b). R<sub>BBO</sub> nằm trong khoảng 4-12kΩ tuỳ loại linh kiện. Tỷ số đứng nội (intrinsic standoff ratio) η là tỷ số của R<sub>B1</sub> trên R<sub>BBO</sub>. Nó thay đổi từ 0.4 tới 0.8 tuỳ linh kiện. Ký hiệu sơ đồ là Hình 7.46(c)

Đường đặc tính dòng điện theo điện áp của emitter đơn tiếp giáp (Hình 7.47(a) ) cho thấy khi V<sub>E</sub> tăng, dòng điện I<sub>E</sub> tăng lên tới I<sub>P</sub> tại điểm đỉnh. Vượt quá điểm đỉnh, dòng điện tăng khi điện áp giảm, trong vùng điện trở âm. Điện áp đạt cực tiểu tại điểm thung lũng. Điện trở của R<sub>B1</sub>, điện trở bão hoà, thấp nhất tại điểm thung lũng.

![](images/p352_1.png)

Hình 7.46: Transistor đơn tiếp giáp: (a) Cấu tạo, (b) Model, (c) Ký hiệu

I<sub>P</sub> và I<sub>V</sub> , là các tham số trên datasheet; Với 2n2647, I<sub>P</sub> và I<sub>V</sub> lần lượt là 2µA và 4mA. [5] V<sub>P</sub> là sụt áp trên R<sub>B1</sub> cộng với sụt áp diode 0.7V; xem Hình 7.47(b). V<sub>V</sub> được ước lượng xấp xỉ 10% của V<sub>BB</sub>.

![](images/p352_2.png)

Hình 7.47: Transistor đơn tiếp giáp: (a) đường đặc tính emitter, (b) model cho V<sub>P.</sub>

Mạch dao động hồi phục trong Hình 7.48 là một ứng dụng của mạch dao động đơn tiếp giáp. R<sub>E</sub> nạp C<sub>E</sub> cho tới điểm đỉnh. Cực emitter đơn tiếp giáp không có tác dụng gì lên tụ điện cho tới khi đạt điểm này. Một khi điện áp tụ điện, V<sub>E</sub>, đạt điểm điện áp đỉnh V<sub>P</sub> , điện trở emitter-base1 E-B1 giảm xuống sẽ xả nhanh tụ điện. Một khi tụ điện xả xuống dưới điểm thung lũng V<sub>V</sub> , điện trở E-RB1 trở lại điện trở cao, và tụ điện lại tự do nạp.

Trong lúc tụ điện xả qua điện trở bão hoà E-B1, có thể thấy một xung trên các resistor tải bên ngoài B1 và B2, Hình 7.48. Resistor tải ở B1 cần nhỏ để không ảnh hưởng tới thời gian xả. Resistor bên ngoài ở B2 là tuỳ chọn. Có thể thay nó bằng một đoạn ngắn mạch. Tần số gần đúng được cho bởi 1/f = T = RC. Một biểu thức chính xác hơn cho tần số được cho trong Hình 7.48.

![](images/p353_1.png)

Hình 7.48: Mạch dao động hồi phục dùng transistor đơn tiếp giáp và các dạng sóng. Mạch dao động điều khiển SCR.

Resistor nạp R<sub>E</sub> phải nằm trong các giới hạn nhất định. Nó phải đủ nhỏ để cho I<sub>P</sub> chạy, dựa trên nguồn V<sub>BB</sub> trừ V<sub>P</sub> . Nó phải đủ lớn để cấp I<sub>V</sub> dựa trên nguồn V<sub>BB</sub> trừ V<sub>V</sub> . [6] Các phương trình và một ví dụ cho 2n2647:

![](images/p353_2.png)

**Transistor đơn tiếp giáp lập trình được (Programmable Unijunction Transistor, PUT):** Dù transistor đơn tiếp giáp được liệt kê là lỗi thời (hiểu là đắt, nếu còn mua được), transistor đơn tiếp giáp lập trình được vẫn sống khoẻ. Nó rẻ và vẫn đang được sản xuất. Dù có chức năng tương tự transistor đơn tiếp giáp, PUT là một thyristor ba cực. PUT có cấu trúc bốn lớp (four-layer) điển hình của thyristor như trong Hình 7.49. Lưu ý rằng gate, một lớp loại N (N-type) gần anode, được gọi là “gate anode” (anode gate). Hơn nữa, chân gate trên ký hiệu sơ đồ được gắn vào đầu anode của ký hiệu.

Đường đặc tính của transistor đơn tiếp giáp lập trình được trong Hình 7.49 tương tự đường đặc tính của transistor đơn tiếp giáp. Đây là đồ thị dòng điện anode I<sub>A</sub> theo điện áp anode V<sub>A</sub>. Điện áp chân gate đặt, tức lập trình, điện áp anode đỉnh V<sub>P</sub> . Khi dòng điện anode tăng, điện áp tăng lên tới điểm đỉnh. Sau đó, dòng điện tăng dẫn tới điện áp giảm, xuống tới điểm thung lũng.

Mạch PUT tương đương của transistor đơn tiếp giáp được vẽ trong Hình 7.50. Các resistor PUT bên ngoài R1 và R2 lần lượt thay thế các resistor bên trong R<sub>B1</sub> và R<sub>B2</sub> của transistor đơn tiếp giáp. Các resistor này cho phép tính tỷ số đứng nội η.

![](images/p354_1.png)

Hình 7.49: Transistor đơn tiếp giáp lập trình được: Đường đặc tính, cấu tạo bên trong, ký hiệu sơ đồ.

![](images/p354_2.png)

Hình 7.50: Mạch PUT tương đương của transistor đơn tiếp giáp

Hình 7.51 cho thấy phiên bản PUT của mạch dao động hồi phục đơn tiếp giáp ở Hình 7.48. Resistor R nạp tụ điện cho tới điểm đỉnh, Hình 7.49, rồi sự dẫn mạnh đưa điểm làm việc xuống theo sườn điện trở âm tới điểm thung lũng. Một gai dòng điện chạy qua cathode trong lúc tụ điện xả, tạo ra một gai điện áp trên các resistor cathode. Sau khi tụ điện xả, điểm làm việc đặt lại về sườn đi lên tới điểm đỉnh.

![](images/p355_1.png)

Hình 7.51: Mạch dao động hồi phục dùng PUT

**Bài toán:** Dải giá trị thích hợp cho R trong Hình 7.51, một mạch dao động hồi phục, là bao nhiêu? Resistor nạp phải đủ nhỏ để cấp đủ dòng điện nâng anode lên V<sub>P</sub>, điểm đỉnh (Hình 7.49), trong khi nạp tụ điện. Một khi đạt V<sub>P</sub>, điện áp anode giảm khi dòng điện tăng (điện trở âm), điều này đưa điểm làm việc tới thung lũng. Nhiệm vụ của tụ điện là cấp dòng điện thung lũng I<sub>V</sub> . Một khi nó đã xả, điểm làm việc đặt lại về sườn đi lên tới điểm đỉnh. Resistor phải đủ lớn để nó không bao giờ cấp dòng điện thung lũng cao I<sub>P</sub> *(ghi chú: đúng là I<sub>V</sub>)* . Nếu resistor nạp có thể cấp nhiều dòng điện đến thế, resistor sẽ cấp dòng điện thung lũng sau khi tụ điện đã xả và điểm làm việc sẽ không bao giờ đặt lại về trạng thái điện trở cao ở bên trái điểm đỉnh.

Ta chọn cùng V<sub>BB</sub>=10V đã dùng cho ví dụ transistor đơn tiếp giáp. Ta chọn các giá trị R1 và R2 sao cho η vào khoảng 2/3. Ta tính η và V<sub>S</sub> . Tương đương song song của R1, R2 là R<sub>G</sub>, chỉ được dùng để chọn giá trị từ Bảng 7.1. Cùng với V<sub>S</sub> =10, giá trị gần nhất với 6.3 của ta, ta tìm được V<sub>T</sub> =0.6V, trong Bảng 7.1 và tính V<sub>P</sub> .

![](images/p356_1.png)

Ta cũng tìm I<sub>P</sub> và I<sub>V</sub> , lần lượt là dòng điện đỉnh và dòng điện thung lũng, trong Bảng 7.1. Ta vẫn cần V<sub>V</sub> , điện áp thung lũng. Ta đã dùng 10% của V<sub>BB</sub>= 1V, trong ví dụ đơn tiếp giáp trước. Tra datasheet, ta tìm được điện áp thuận V<sub>F</sub> =0.8V tại I<sub>F</sub> =50mA. Dòng điện thung lũng I<sub>V</sub> =70µA nhỏ hơn nhiều so với I<sub>F</sub> =50mA. Vì vậy, V<sub>V</sub> phải nhỏ hơn V<sub>F</sub> =0.8V. Nhỏ hơn bao nhiêu? Để an toàn, ta đặt V<sub>V</sub> =0V. Điều này sẽ nâng giới hạn dưới của dải resistor lên một chút.

![](images/p356_2.png)

Chọn R > 143k bảo đảm điểm làm việc có thể đặt lại từ điểm thung lũng sau khi tụ điện xả. R < 755k cho phép nạp lên tới V<sub>P</sub> tại điểm đỉnh.

Bảng 7.1: Một số tham số chọn lọc của PUT 2n6027, phỏng theo datasheet 2n6027. [4]

| **Tham số** | **Điều kiện** | **min** | **điển hình** | **max** | **đơn vị** |
|---|---|---|---|---|---|
| V <sub>T</sub> |  |  |  | V |  |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =1Meg | 0.2 | 0.7 | 1.6 |  |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =10k | 0.2 | 0.35 | 0.6 |  |
| I <sub>P</sub> |  |  |  |  | µ A |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =1Meg | - | 1.25 | 2.0 |  |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =10k | - | 4.0 | 5.0 |  |
| I <sub>V</sub> |  |  |  |  | µ A |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =1Meg | - | 18 | 50 |  |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =10k | 70 | 150 | - |  |
|  | V <sub>S</sub> =10V, R <sub>G</sub> =200 Ω | 1500 | - | - |  |
| V <sub>F</sub> | I <sub>F</sub> =50mA | - | 0.8 | 1.5 | V |

Hình 7.52 cho thấy mạch dao động hồi phục dùng PUT với các giá trị resistor cuối cùng. Một ứng dụng thực tế của PUT kích một SCR cũng được vẽ. Mạch này cần một nguồn V<sub>BB</sub> không lọc (không vẽ) được chia xuống từ bộ chỉnh lưu cầu để đặt lại mạch dao động hồi phục sau mỗi lần power qua không. Biến trở nên có một resistor tối thiểu nối tiếp với nó để ngăn việc mạch bị treo ở điểm thung lũng khi chiết áp được đặt thấp.

![](images/p357_1.png)

Hình 7.52: Mạch dao động hồi phục dùng PUT với giá trị linh kiện. PUT điều khiển mạch dimmer bóng đèn dùng SCR.

Các mạch định thời PUT được cho là dùng được tới 10kHz. Nếu cần một đường dốc tuyến tính thay vì đường dốc hàm mũ, hãy thay resistor nạp bằng một nguồn dòng không đổi như diode dòng điện không đổi dựa trên FET. Có thể tự làm một PUT thay thế từ một transistor silicon PNP và một NPN như được vẽ cho mạch tương đương của SCS trong Hình 7.53, bằng cách bỏ gate cathode và dùng gate anode.

- **ÔN TẬP:**
- Transistor đơn tiếp giáp gồm hai base (B1, B2) gắn vào một thanh silicon có điện trở, và một emitter ở giữa. Tiếp giáp E-B1 có tính chất điện trở âm; nó có thể chuyển giữa điện trở cao và thấp.
- PUT (transistor đơn tiếp giáp lập trình được) là một thyristor 4 lớp (4-layer) 3 cực (3-terminal) hoạt động như một transistor đơn tiếp giáp. Một mạng resistor bên ngoài “lập trình” η.
- Tỷ số đứng nội là η=R1/(R1+R2) đối với PUT; đối với transistor đơn tiếp giáp, thay lần lượt bằng R<sub>B1</sub> và R<sub>B2</sub>. Điện áp kích được quyết định bởi η.
- Transistor đơn tiếp giáp và transistor đơn tiếp giáp lập trình được được ứng dụng trong mạch dao động, mạch định thời và kích thyristor.

## 7.9 Công tắc điều khiển bằng silicon (Silicon-Controlled Switch, SCS)

Nếu ta lấy mạch tương đương của SCR và thêm một cực bên ngoài khác, nối với base của transistor trên và collector của transistor dưới, ta có một linh kiện gọi là *công tắc điều khiển bằng silicon* (silicon-controlled-switch), hay *SCS*: (Hình 7.53)

Cực thêm này cho phép kiểm soát linh kiện nhiều hơn, đặc biệt ở chế độ *chuyển mạch cưỡng bức* (forced commutation), trong đó một tín hiệu bên ngoài buộc nó tắt khi dòng điện chính qua linh kiện chưa giảm xuống dưới giá trị dòng điện duy trì. Lưu ý rằng động cơ nằm trong mạch gate anode ở Hình 7.54. Điều này là đúng, dù trông có vẻ không đúng. Chân anode là cần thiết để tắt SCS. Vì vậy, động cơ không thể nối tiếp với anode.

![](images/p358_1.png)

Hình 7.53: Công tắc điều khiển bằng silicon (Silicon-Controlled Switch, SCS)

![](images/p358_2.png)

Hình 7.54: SCS: Mạch khởi động/dừng động cơ, mạch tương đương với hai transistor.

Khi công tắc nút nhấn ”bật” được nhấn, điện áp đặt giữa gate cathode và cathode phân cực thuận (forward-biases) tiếp giáp base-emitter của transistor dưới, và bật nó. Transistor trên của SCS sẵn sàng dẫn, vì đã được cấp một đường dòng điện từ cực emitter của nó (cực anode của SCS) qua resistor R<sub>2</sub> tới phía dương của nguồn cấp. Như trong trường hợp SCR, cả hai transistor bật và duy trì nhau ở chế độ ”bật”. Khi transistor dưới bật, nó dẫn dòng điện tải của động cơ, và động cơ khởi động và chạy.

Có thể dừng động cơ bằng cách ngắt nguồn cấp, như với SCR, và điều này được gọi là *chuyển mạch tự nhiên* (natural commutation). Tuy nhiên, SCS cho ta một phương tiện tắt khác: *chuyển mạch cưỡng bức* (forced commutation) bằng cách nối tắt cực anode với cathode. [3] Nếu làm vậy (bằng cách nhấn công tắc nút nhấn ”tắt”), transistor trên bên trong SCS sẽ mất dòng điện emitter, nhờ đó làm ngừng dòng điện qua base của transistor dưới. Khi transistor dưới tắt, nó ngắt mạch dòng điện base qua transistor trên (giữ chắc trạng thái ”tắt” của nó), và ngắt mạch động cơ (làm động cơ dừng). SCS sẽ giữ ở trạng thái tắt cho tới khi công tắc nút nhấn ”bật” được nhấn lại (re-actuated).

- **ÔN TẬP:**
- *Công tắc điều khiển bằng silicon* (silicon-controlled switch), hay *SCS*, về bản chất là một SCR có thêm một cực gate.
- Thông thường, dòng điện tải qua SCS được dẫn qua cực *gate anode* và cực *cathode*, còn cực *gate cathode* và cực *anode* đóng vai trò các chân điều khiển.
- SCS được bật bằng cách đặt một điện áp dương giữa cực *gate cathode* và cực *cathode*. Nó có thể được tắt (chuyển mạch cưỡng bức) bằng cách đặt một điện áp âm giữa cực *anode* và cực *cathode*, hoặc đơn giản bằng cách nối tắt hai cực đó với nhau. Cực *anode* phải được giữ dương so với cathode để SCS chốt được.

## 7.10 Thyristor điều khiển bằng hiệu ứng trường (Field-effect-controlled)

Hai công nghệ tương đối gần đây được thiết kế để giảm yêu cầu ”điều khiển” (dòng điện kích gate) của các linh kiện thyristor cổ điển là *thyristor cổng MOS* (MOS-gated thyristor) và *Thyristor điều khiển bằng MOS* (MOS Controlled Thyristor), hay *MCT*.

Thyristor cổng MOS (MOS-gated) dùng một MOSFET để khởi phát sự dẫn qua transistor trên (PNP) của một cấu trúc thyristor tiêu chuẩn, nhờ đó kích linh kiện. Vì MOSFET cần dòng điện không đáng kể để ”điều khiển” (làm nó bão hoà), điều này làm cho toàn bộ thyristor rất dễ kích: (Hình 7.55)

![](images/p359_1.png)

Hình 7.55: Mạch tương đương của thyristor cổng MOS (MOS-gated)

Xét thực tế là bản thân SCR thông thường đã khá dễ ”điều khiển”, lợi ích thực tế của việc dùng một linh kiện còn nhạy hơn (MOSFET) để khởi phát việc kích là điều còn bàn cãi. Ngoài ra, đặt một MOSFET ở đầu vào gate của thyristor giờ làm cho việc tắt nó bằng tín hiệu kích ngược (reverse-triggering) trở nên *không thể*. Chỉ có nhả do dòng thấp (low-current dropout) mới có thể làm linh kiện này ngừng dẫn sau khi nó đã chốt.

Một linh kiện được cho là có giá trị hơn sẽ là một thyristor điều khiển hoàn toàn (fully-controllable), nhờ đó một tín hiệu gate nhỏ có thể vừa kích thyristor vừa buộc nó tắt. Một linh kiện như vậy có tồn tại, và nó được gọi là *Thyristor điều khiển bằng MOS* (MOS Controlled Thyristor), hay *MCT*. Nó dùng một cặp MOSFET nối với một cực gate chung, một chiếc để kích thyristor và chiếc kia để ”bỏ kích” nó: (Hình 7.56)

![](images/p360_1.png)

Hình 7.56: Mạch tương đương của thyristor điều khiển bằng MOS (MOS-controlled thyristor, MCT)

Điện áp gate dương (so với cathode) bật MOSFET trên (kênh N (N-channel)), cho dòng điện base qua transistor trên (PNP), điều này chốt cặp transistor ở trạng thái ”bật”. Một khi cả hai transistor đã chốt hoàn toàn, sẽ có ít điện áp rơi giữa anode và cathode, và thyristor sẽ giữ chốt chừng nào dòng điện được điều khiển còn vượt quá giá trị dòng điện tối thiểu (duy trì). Tuy nhiên, nếu đặt một điện áp gate âm (so với anode, vốn có điện áp gần bằng cathode ở trạng thái chốt), MOSFET dưới sẽ bật và ”nối tắt” giữa cực base và cực emitter của transistor dưới (NPN), nhờ đó buộc nó vào trạng thái ngắt. Một khi transistor NPN ngắt, transistor PNP sẽ ra khỏi trạng thái dẫn, và toàn bộ thyristor tắt. Điện áp gate có toàn quyền kiểm soát sự dẫn qua MCT: để bật nó và để tắt nó.

Tuy vậy, linh kiện này vẫn là một thyristor. Nếu điện áp giữa gate và cathode bằng không, không MOSFET nào bật. Do đó, cặp transistor lưỡng cực sẽ giữ nguyên ở bất kỳ trạng thái nào nó đã ở trước đó (tính trễ). Vậy, một xung dương ngắn vào gate bật MCT, một xung âm ngắn buộc nó tắt, và khi không có điện áp gate thì nó giữ nguyên ở bất kỳ trạng thái nào đang có. Về bản chất, MCT là một phiên bản có chốt của IGBT (Insulated Gate Bipolar Transistor, transistor lưỡng cực cổng cách điện).

- **ÔN TẬP:**
- *Thyristor cổng MOS* (MOS-gated thyristor) dùng một MOSFET kênh N (N-channel) để kích thyristor, dẫn tới yêu cầu dòng điện gate cực thấp.
- *Thyristor điều khiển bằng MOS* (MOS Controlled Thyristor), hay *MCT*, dùng hai MOSFET để kiểm soát hoàn toàn thyristor. Điện áp gate dương kích linh kiện; điện áp gate âm buộc nó tắt. Điện áp gate bằng không cho phép thyristor giữ nguyên ở bất kỳ trạng thái nào nó đã ở trước đó (tắt, hoặc chốt bật).

## Tài liệu tham khảo

[1] “Phattytron PT-1 Vacuum Tube Synthesizer”, The Audio Playground Synthesizer Museum at `http://www.keyboardmuseum.com/ar/m/meta/pt1.html`

[2] “At last, a pitch source with tube power”, METASONIX, PMB 109, 881 11th Street, Lakeport CA 95453 USA at `http://www.metasonix.com/index.php?option=com_content&task=view&id=14&Itemid=31`

[3] “Silicon Contolled Switches”, GE Transistor Manual, The General Electric Company, 1964, Figure 16.19(M).

[4] “2N6027, 2N6028 Programmable Unijunction Transistor ”, datasheet at `http://www.onsemi.com/pub_link/Collateral/2N6027-D.PDF`

[5] “Unijunction Transistor ”, American Microsemiconductor, at `http://www.americanmicrosemi.com/tutorials/unijunction.htm`

[6] Matthew H. Williams, “Unijunction Transistor ”, at `http://baec.tripod.com/DEC90/uni_tran.htm` Unijunction Transistor by http://baec.tripod.com/DEC90/uni_tran.htm
