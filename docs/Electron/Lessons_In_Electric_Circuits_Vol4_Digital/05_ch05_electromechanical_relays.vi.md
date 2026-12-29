# Chương 5: RELAY CƠ ĐIỆN (ELECTROMECHANICAL RELAYS)

## 5.1 Cấu tạo relay

Dòng điện qua một dây dẫn sẽ tạo ra từ trường vuông góc với hướng dòng electron. Nếu dây dẫn đó được quấn thành hình cuộn dây, từ trường tạo ra sẽ hướng dọc theo chiều dài cuộn dây. Dòng điện càng lớn thì cường độ từ trường càng lớn, khi mọi yếu tố khác như nhau:

![](images/p128_1.png)

Inductor phản ứng chống lại sự thay đổi dòng điện do năng lượng tích trữ trong từ trường này. Khi ta chế tạo một biến áp từ hai cuộn inductor quấn quanh một lõi sắt chung, ta dùng trường này để truyền năng lượng từ cuộn dây này sang cuộn dây kia. Tuy nhiên, có những cách dùng trường điện từ đơn giản và trực tiếp hơn so với các ứng dụng ta đã thấy với inductor và biến áp. Từ trường tạo ra bởi một cuộn dây mang dòng điện (current-carrying) có thể được dùng để tác dụng lực cơ học lên bất kỳ vật có từ tính nào, giống như ta có thể dùng nam châm vĩnh cửu để hút các vật có từ tính, chỉ khác là nam châm này (tạo bởi cuộn dây) có thể được bật hoặc tắt bằng cách bật hoặc tắt dòng điện qua cuộn dây.

Nếu ta đặt một vật có từ tính gần một cuộn dây như vậy nhằm làm vật đó chuyển động khi ta cấp dòng điện cho cuộn dây, ta có cái được gọi là *solenoid*. Vật có từ tính di động được gọi là *phần ứng* (*armature*), và hầu hết phần ứng có thể chuyển động với dòng điện một chiều (DC) hoặc dòng điện xoay chiều (AC) cấp cho cuộn dây. Cực tính của từ trường không quan trọng đối với mục đích hút một phần ứng bằng sắt. Solenoid có thể được dùng để mở chốt cửa bằng điện, mở hoặc đóng van, di chuyển chi robot, và thậm chí tác động các cơ cấu switch điện. Tuy nhiên, nếu dùng solenoid để tác động một bộ tiếp điểm switch, ta có một thiết bị hữu ích đến mức nó xứng đáng có tên riêng: *relay*.

Relay cực kỳ hữu ích khi ta cần điều khiển một lượng lớn dòng điện và/hoặc điện áp bằng một tín hiệu điện nhỏ. Cuộn dây relay tạo ra từ trường có thể chỉ tiêu thụ một phần nhỏ của một watt power, trong khi các tiếp điểm được từ trường đó đóng hoặc mở có thể dẫn power gấp hàng trăm lần lượng đó tới tải. Thực chất, relay hoạt động như một bộ khuếch đại nhị phân (bật hoặc tắt).

Cũng như với transistor, khả năng của relay dùng một tín hiệu điện để điều khiển một tín hiệu khác được ứng dụng trong việc xây dựng các chức năng logic. Chủ đề này sẽ được trình bày chi tiết hơn trong một bài khác. Lúc này, ta sẽ tìm hiểu khả năng ”khuếch đại” của relay.

![](images/p129_1.png)

Trong sơ đồ mạch trên, cuộn dây relay được cấp điện bởi nguồn điện áp thấp (low-voltage) (12 VDC), trong khi tiếp điểm một cực, một ngả (single-pole, single-throw) (SPST) ngắt mạch điện áp cao (high-voltage) (480 VAC). Rất có thể dòng điện cần để cấp điện cho cuộn dây relay sẽ nhỏ hơn hàng trăm lần so với định mức dòng điện của tiếp điểm. Dòng điện cuộn dây relay điển hình thấp hơn hẳn 1 ampe, trong khi định mức tiếp điểm điển hình của relay công nghiệp ít nhất là 10 ampe.

Một cụm cuộn dây/phần ứng của relay có thể được dùng để tác động nhiều hơn một bộ tiếp điểm. Những tiếp điểm đó có thể là thường hở (normally-open), thường đóng (normally-closed), hoặc bất kỳ tổ hợp nào của cả hai. Cũng như với switch, trạng thái ”bình thường” của tiếp điểm relay là trạng thái khi cuộn dây không được cấp điện (de-energized), giống như khi bạn thấy relay nằm trên kệ, không nối vào mạch nào.

Tiếp điểm relay có thể là các miếng hợp kim kim loại hở ra không khí (open-air), ống thuỷ ngân, hoặc thậm chí lưỡi gà từ, giống như các loại switch khác. Việc chọn tiếp điểm trong relay phụ thuộc vào cùng các yếu tố quyết định việc chọn tiếp điểm ở các loại switch khác. Tiếp điểm hở ra không khí (Open-air) là tốt nhất cho các ứng dụng dòng điện cao (high-current), nhưng xu hướng bị ăn mòn và phát tia lửa của chúng có thể gây vấn đề trong một số môi trường công nghiệp. Tiếp điểm thuỷ ngân và lưỡi gà không phát tia lửa và không bị ăn mòn, nhưng chúng thường bị hạn chế về khả năng mang dòng điện (current-carrying).

Dưới đây là ba relay nhỏ (mỗi cái cao khoảng hai inch), được lắp trên một bảng điện như một phần của hệ thống điều khiển điện tại một nhà máy xử lý nước của thành phố:

![](images/p130_1.png)

Các relay được trình bày ở đây được gọi là loại ”đế octal” (”octal-base”), vì chúng cắm vào các đế cắm tương ứng, với các kết nối điện được bảo đảm qua tám chân kim loại ở đáy relay. Các cực nối bắt vít mà bạn thấy trong ảnh, nơi dây được nối vào relay, thực ra là một phần của cụm đế cắm, nơi mỗi relay được cắm vào. Kiểu cấu tạo này giúp dễ dàng tháo và thay (các) relay khi bị hỏng.

Ngoài khả năng cho phép một tín hiệu điện tương đối nhỏ chuyển mạch một tín hiệu điện tương đối lớn, relay còn mang lại sự cách ly điện giữa mạch cuộn dây và mạch tiếp điểm. Điều này có nghĩa là mạch cuộn dây và (các) mạch tiếp điểm được cách điện với nhau. Một mạch có thể là DC và mạch kia là AC (như trong mạch ví dụ trình bày trước đây), và/hoặc chúng có thể ở các mức điện áp hoàn toàn khác nhau, giữa các kết nối hoặc từ các kết nối xuống đất.

Mặc dù về bản chất relay là thiết bị nhị phân, hoặc bật hoàn toàn hoặc tắt hoàn toàn, có những điều kiện hoạt động mà trạng thái của chúng có thể không xác định, giống như với cổng logic bán dẫn. Để relay ”hút” (”pull in”) phần ứng một cách chắc chắn nhằm tác động (các) tiếp điểm, phải có một lượng dòng điện tối thiểu nhất định qua cuộn dây. Lượng tối thiểu này được gọi là dòng *hút* (*pull-in*), và nó tương tự như điện áp đầu vào tối thiểu mà một cổng logic cần để bảo đảm trạng thái ”cao” (thường là 2 Volt với TTL, 3.5 Volt với CMOS). Tuy nhiên, một khi phần ứng đã được hút lại gần tâm cuộn dây hơn, cần ít từ thông hơn (ít dòng điện cuộn dây hơn) để giữ nó ở đó. Vì vậy, dòng điện cuộn dây phải giảm xuống dưới một giá trị thấp hơn đáng kể so với dòng hút (pull-in) trước khi phần ứng ”nhả” (”drops out”) về vị trí được lò xo kéo (spring-loaded) và các tiếp điểm trở lại trạng thái bình thường. Mức dòng điện này được gọi là dòng *nhả* (*drop-out*), và nó tương tự như điện áp đầu vào tối đa mà đầu vào cổng logic cho phép để bảo đảm trạng thái ”thấp” (thường là 0.8 Volt với TTL, 1.5 Volt với CMOS).

Hiện tượng trễ, hay hiệu số giữa dòng hút (pull-in) và dòng nhả (drop-out), dẫn đến hoạt động tương tự như một cổng logic Schmitt trigger. Dòng (và điện áp) hút (Pull-in) và nhả (drop-out) thay đổi rất nhiều giữa các relay, và được nhà sản xuất quy định.

- **ÔN TẬP:**
- *Solenoid* là thiết bị tạo ra chuyển động cơ học từ việc cấp điện cho một cuộn dây nam châm điện. Phần di động của solenoid được gọi là *phần ứng* (*armature*).
- *Relay* là một solenoid được bố trí để tác động các tiếp điểm switch khi cuộn dây của nó được cấp điện.
- Dòng *hút* (*Pull-in*) là lượng dòng điện cuộn dây tối thiểu cần để tác động một solenoid hay relay từ vị trí ”bình thường” (không được cấp điện (de-energized)) của nó.
- Dòng *nhả* (*Drop-out*) là dòng điện cuộn dây tối đa mà dưới mức đó một relay đang được cấp điện sẽ trở về trạng thái ”bình thường”.

## 5.2 Contactor

Khi một relay được dùng để chuyển mạch một lượng lớn power điện qua tiếp điểm của nó, nó được gọi bằng một tên riêng: *contactor* (công tắc tơ). Contactor thường có nhiều tiếp điểm, và các tiếp điểm đó thường (nhưng không phải luôn luôn) là thường hở (normally-open), để power tới tải bị cắt khi cuộn dây không được cấp điện (de-energized). Có lẽ ứng dụng công nghiệp phổ biến nhất của contactor là điều khiển động cơ điện.

![](images/p131_1.png)

Ba tiếp điểm trên cùng chuyển mạch các pha tương ứng của nguồn power AC ba pha (3-phase) đi vào, thường ít nhất là 480 Volt với động cơ từ 1 mã lực trở lên. Tiếp điểm thấp nhất là tiếp điểm ”phụ”, có định mức dòng điện thấp hơn nhiều so với các tiếp điểm power động cơ lớn, nhưng được tác động bởi cùng phần ứng với các tiếp điểm power. Tiếp điểm phụ thường được dùng trong mạch logic relay, hoặc cho một phần khác của sơ đồ điều khiển động cơ, thường chuyển mạch power AC 120 Volt thay vì điện áp động cơ. Một contactor có thể có nhiều tiếp điểm phụ, thường hở (normally-open) hoặc thường đóng (normally-closed), nếu cần.

Ba thiết bị hình ”dấu hỏi ngược chiều nhau” (”opposed-question-mark”) mắc nối tiếp với mỗi pha đi tới động cơ được gọi là *phần tử nhiệt quá tải* (*overload heaters*). Mỗi phần tử ”nhiệt” là một dải kim loại điện trở thấp (low-resistance) được thiết kế để nóng lên khi động cơ lấy dòng điện. Nếu nhiệt độ của bất kỳ phần tử nhiệt nào đạt tới một điểm tới hạn (tương đương với việc động cơ bị quá tải vừa phải), một tiếp điểm switch thường đóng (normally-closed) (không vẽ trong sơ đồ) sẽ bật mở. Tiếp điểm thường đóng (normally-closed) này thường được mắc nối tiếp với cuộn dây relay, để khi nó mở, relay sẽ tự động mất điện (de-energize), nhờ đó cắt power tới động cơ. Ta sẽ thấy thêm về cách đi dây bảo vệ quá tải này trong chương sau. Phần tử nhiệt quá tải nhằm bảo vệ quá dòng cho các động cơ điện lớn, không như cầu dao và cầu chì có mục đích chính là bảo vệ quá dòng cho các dây dẫn power.

Chức năng của phần tử nhiệt quá tải thường bị hiểu lầm. Chúng không phải cầu chì; nghĩa là, chức năng của chúng không phải là cháy đứt và trực tiếp ngắt mạch như cầu chì được thiết kế để làm. Thay vào đó, phần tử nhiệt quá tải được thiết kế để mô phỏng về mặt nhiệt đặc tính phát nóng của chính động cơ điện cần được bảo vệ. Mọi động cơ đều có đặc tính nhiệt, bao gồm lượng năng lượng nhiệt sinh ra do tiêu tán trên điện trở (I<sup>2</sup>R), đặc tính truyền nhiệt của nhiệt được ”dẫn” tới môi chất làm mát qua khung kim loại của động cơ, khối lượng vật lý và nhiệt dung riêng của các vật liệu cấu thành động cơ, v.v. Những đặc tính này được phần tử nhiệt quá tải mô phỏng ở quy mô thu nhỏ: khi động cơ nóng dần tới nhiệt độ tới hạn của nó, phần tử nhiệt cũng sẽ nóng dần tới nhiệt độ tới hạn *của nó*, lý tưởng là với cùng tốc độ và đường cong tiệm cận. Như vậy, tiếp điểm quá tải, khi cảm nhận nhiệt độ phần tử nhiệt bằng một cơ cấu nhiệt-cơ, sẽ cảm nhận được một mô hình tương tự của động cơ thật. Nếu tiếp điểm quá tải nhảy do nhiệt độ phần tử nhiệt quá cao, đó sẽ là dấu hiệu cho thấy động cơ thật đã đạt tới nhiệt độ tới hạn *của nó* (hoặc sẽ đạt tới trong một thời gian ngắn nữa). Sau khi nhảy, các phần tử nhiệt lẽ ra phải nguội đi với cùng tốc độ và đường cong tiệm cận như động cơ thật, để chúng phản ánh chính xác tình trạng nhiệt của động cơ, và sẽ không cho phép cấp lại (re-applied) power cho đến khi động cơ thực sự sẵn sàng khởi động (start-up) lại.

Dưới đây là một contactor cho động cơ điện ba pha (three-phase), được lắp trên một bảng điện như một phần của hệ thống điều khiển điện tại một nhà máy xử lý nước của thành phố:

![](images/p132_1.png)

Power AC ba pha (Three-phase), 480 volt đi vào ba tiếp điểm thường hở (normally-open) ở phía trên contactor qua các cực bắt vít đánh nhãn ”L1”, ”L2” và ”L3” (cực ”L2” bị che sau một mạch ”snubber” hình vuông (square-shaped) nối qua các cực cuộn dây của contactor). Power tới động cơ đi ra khỏi cụm phần tử nhiệt quá tải ở phía dưới thiết bị này qua các cực bắt vít đánh nhãn ”T1”, ”T2” và ”T3”.

Bản thân các phần tử nhiệt quá tải là những khối màu đen, hình vuông (square-shaped) có nhãn ”W34”, cho biết một đặc tính đáp ứng nhiệt cụ thể ứng với một định mức mã lực và nhiệt độ nhất định của động cơ điện. Nếu thay động cơ đang chạy bằng một động cơ điện có định mức power và/hoặc nhiệt độ khác, các phần tử nhiệt quá tải sẽ phải được thay bằng loại có đáp ứng nhiệt phù hợp với động cơ mới. Nhà sản xuất động cơ có thể cung cấp thông tin về loại phần tử nhiệt phù hợp cần dùng.

Một nút nhấn màu trắng nằm giữa các phần tử nhiệt của đường dây ”T1” và ”T2” dùng để đặt lại (re-set) bằng tay tiếp điểm switch thường đóng (normally-closed) về trạng thái bình thường sau khi bị nhảy do nhiệt độ phần tử nhiệt quá cao. Có thể thấy các kết nối dây tới tiếp điểm switch ”quá tải” ở góc dưới bên phải (lower-right) của ảnh, gần một nhãn ghi ”NC” (thường đóng (normally-closed)). Trên bộ quá tải cụ thể này, một ”cửa sổ” nhỏ có nhãn ”Tripped” cho biết tình trạng đã nhảy bằng một lá cờ màu. Trong ảnh này, không có tình trạng ”đã nhảy”, và chỉ báo trông trong suốt.

Xin nói thêm, các phần tử nhiệt có thể được dùng như một resistor shunt dòng điện thô sơ để xác định động cơ có đang lấy dòng điện hay không khi contactor đóng. Có thể có lúc bạn làm việc trên một mạch điều khiển động cơ mà contactor đặt ở xa chính động cơ. Làm sao bạn biết động cơ có đang tiêu thụ power hay không khi cuộn dây contactor được cấp điện và phần ứng đã được hút vào? Nếu cuộn dây động cơ bị cháy đứt, bạn có thể vẫn đang đưa điện áp tới động cơ qua tiếp điểm contactor nhưng dòng điện vẫn bằng không, và do đó trục động cơ không chuyển động. Nếu không có ampe kế kẹp (clamp-on) để đo dòng điện dây, bạn có thể lấy đồng hồ vạn năng và đo điện áp cỡ milivolt trên mỗi phần tử nhiệt: nếu dòng điện bằng không, điện áp trên phần tử nhiệt sẽ bằng không (trừ khi bản thân phần tử nhiệt bị đứt, khi đó điện áp trên nó sẽ lớn); nếu có dòng điện tới động cơ qua pha đó của contactor, bạn sẽ đọc được một điện áp milivolt rõ ràng trên phần tử nhiệt đó:

![](images/p133_1.png)

Đây là một mẹo đặc biệt hữu ích khi xử lý sự cố động cơ AC ba pha (3-phase), để xem một cuộn dây pha có bị cháy đứt hay bị ngắt kết nối không, điều sẽ dẫn đến một tình trạng phá huỷ nhanh chóng được gọi là ”mất pha” (”single-phasing”). Nếu một trong các dây mang power tới động cơ bị hở, sẽ không có dòng điện nào qua nó (như được chỉ báo bằng số đọc 0.00 mV trên phần tử nhiệt của nó), dù hai dây kia vẫn có (như được chỉ báo bằng lượng điện áp nhỏ sụt trên các phần tử nhiệt tương ứng).

- **ÔN TẬP:**
- *Contactor* là một relay lớn, thường dùng để chuyển mạch dòng điện tới động cơ điện hoặc tải công suất cao (high-power) khác.
- Động cơ điện lớn có thể được bảo vệ khỏi hư hỏng do quá dòng nhờ dùng *phần tử nhiệt quá tải* (*overload heaters*) và *tiếp điểm quá tải* (*overload contacts*). Nếu các phần tử nhiệt mắc nối tiếp (series-connected) quá nóng do dòng điện quá lớn, tiếp điểm quá tải thường đóng (normally-closed) sẽ mở, làm mất điện (de-energizing) contactor đang cấp power cho động cơ.

## 5.3 Relay trễ thời gian (Time-delay relays)

Một số relay được chế tạo với một loại cơ cấu ”giảm xóc” gắn vào phần ứng, ngăn chuyển động tức thời, trọn vẹn khi cuộn dây được cấp điện hoặc mất điện (de-energized). Phần bổ sung này mang lại cho relay tính chất tác động *trễ thời gian* (*time-delay*). Relay trễ thời gian (Time-delay) có thể được chế tạo để làm trễ chuyển động phần ứng khi cuộn dây được cấp điện, khi mất điện (de-energization), hoặc cả hai.

Tiếp điểm relay trễ thời gian (Time-delay) phải được quy định không chỉ là thường hở (normally-open) hay thường đóng (normally-closed), mà còn là độ trễ tác động theo chiều đóng hay theo chiều mở. Sau đây là mô tả bốn loại tiếp điểm relay trễ thời gian (time-delay) cơ bản.

Đầu tiên là tiếp điểm thường hở, đóng có định thời (normally-open, timed-closed) (NOTC). Loại tiếp điểm này thường hở khi cuộn dây không có điện (de-energized). Tiếp điểm được đóng khi cấp power cho cuộn dây relay, nhưng chỉ sau khi cuộn dây đã được cấp điện liên tục trong khoảng thời gian quy định. Nói cách khác, *chiều* chuyển động của tiếp điểm (đóng hay mở) giống hệt một tiếp điểm NO thông thường, nhưng có độ trễ theo chiều *đóng*. Vì độ trễ xảy ra theo chiều cấp điện cho cuộn dây, loại tiếp điểm này còn được gọi là thường hở (normally-open), trễ khi *bật* (*on*-delay):

![](images/p134_1.png)

Sau đây là giản đồ thời gian hoạt động của tiếp điểm relay này:

![](images/p135_1.png)

Tiếp theo là tiếp điểm thường hở, mở có định thời (normally-open, timed-open) (NOTO). Cũng như tiếp điểm NOTC, loại tiếp điểm này thường hở khi cuộn dây không có điện (de-energized), và đóng khi cấp power cho cuộn dây relay. Tuy nhiên, không như tiếp điểm NOTC, tác động định thời xảy ra khi cuộn dây *mất điện* (*de-energization*) thay vì khi được cấp điện. Vì độ trễ xảy ra theo chiều cuộn dây mất điện (de-energization), loại tiếp điểm này còn được gọi là thường hở (normally-open), trễ khi *tắt* (*off* -delay):

![](images/p135_2.png)

Sau đây là giản đồ thời gian hoạt động của tiếp điểm relay này:

![](images/p136_1.png)

Tiếp theo là tiếp điểm thường đóng, mở có định thời (normally-closed, timed-open) (NCTO). Loại tiếp điểm này thường đóng khi cuộn dây không có điện (de-energized). Tiếp điểm được mở khi cấp power cho cuộn dây relay, nhưng chỉ sau khi cuộn dây đã được cấp điện liên tục trong khoảng thời gian quy định. Nói cách khác, *chiều* chuyển động của tiếp điểm (đóng hay mở) giống hệt một tiếp điểm NC thông thường, nhưng có độ trễ theo chiều *mở*. Vì độ trễ xảy ra theo chiều cấp điện cho cuộn dây, loại tiếp điểm này còn được gọi là thường đóng (normally-closed), trễ khi *bật* (*on*-delay):

![](images/p136_2.png)

Sau đây là giản đồ thời gian hoạt động của tiếp điểm relay này:

![](images/p137_1.png)

Cuối cùng là tiếp điểm thường đóng, đóng có định thời (normally-closed, timed-closed) (NCTC). Cũng như tiếp điểm NCTO, loại tiếp điểm này thường đóng khi cuộn dây không có điện (de-energized), và mở khi cấp power cho cuộn dây relay. Tuy nhiên, không như tiếp điểm NCTO, tác động định thời xảy ra khi cuộn dây *mất điện* (*de-energization*) thay vì khi được cấp điện. Vì độ trễ xảy ra theo chiều cuộn dây mất điện (de-energization), loại tiếp điểm này còn được gọi là thường đóng (normally-closed), trễ khi *tắt* (*off* -delay):

![](images/p137_2.png)

Sau đây là giản đồ thời gian hoạt động của tiếp điểm relay này:

![](images/p138_1.png)

Relay trễ thời gian (Time-delay) rất quan trọng trong các mạch logic điều khiển công nghiệp. Một số ví dụ về cách dùng chúng bao gồm:

- Điều khiển đèn nhấp nháy (thời gian bật, thời gian tắt): hai relay trễ thời gian (time-delay) được dùng kết hợp với nhau để tạo xung bật/tắt tiếp điểm với tần số không đổi (constant-frequency), nhằm cấp power gián đoạn cho một bóng đèn.
- Điều khiển tự khởi động động cơ (engine): Các động cơ dùng để chạy máy phát điện khẩn cấp thường được trang bị bộ điều khiển ”tự khởi động” (”autostart”) cho phép khởi động (start-up) tự động nếu nguồn điện chính bị mất. Để khởi động đúng cách một động cơ lớn, một số thiết bị phụ phải được khởi động trước và được cho một khoảng thời gian ngắn để ổn định (bơm nhiên liệu, bơm dầu bôi trơn trước (pre-lubrication)) trước khi motor khởi động của động cơ được cấp điện. Relay trễ thời gian (Time-delay) giúp sắp xếp trình tự các sự kiện này để động cơ khởi động (start-up) đúng cách.
- Điều khiển thổi gió an toàn cho lò đốt: Trước khi có thể đốt một lò đốt kiểu đốt cháy (combustion-type) một cách an toàn, quạt gió phải chạy trong một khoảng thời gian quy định để ”thổi sạch” buồng lò khỏi mọi hơi có khả năng gây cháy hoặc nổ. Một relay trễ thời gian (time-delay) cung cấp cho logic điều khiển lò yếu tố thời gian cần thiết này.
- Điều khiển trễ khởi động mềm (soft-start) động cơ: Thay vì khởi động các động cơ điện lớn bằng cách đóng toàn bộ power từ trạng thái đứng yên hoàn toàn, có thể đóng điện áp giảm để khởi động ”mềm hơn” và dòng khởi động thấp hơn. Sau một độ trễ thời gian quy định (do một relay trễ thời gian (time-delay) cung cấp), toàn bộ power được đưa vào.
- Trễ trình tự băng tải: khi nhiều băng tải được bố trí để vận chuyển vật liệu, các băng tải phải được khởi động theo trình tự ngược (cái cuối cùng trước và cái đầu tiên sau cùng) để vật liệu không bị dồn đống lên một băng tải đang dừng hoặc chạy chậm (slow-moving). Để đưa các băng tải lớn lên tốc độ tối đa, có thể cần một khoảng thời gian (đặc biệt nếu dùng bộ điều khiển động cơ khởi động mềm (soft-start)). Vì lý do này, thường có một mạch trễ thời gian (time-delay) được bố trí trên mỗi băng tải để cho nó đủ thời gian đạt tốc độ băng tối đa trước khi băng tải kế tiếp cấp vật liệu cho nó được khởi động.

Các relay trễ thời gian (time-delay) cơ khí đời cũ dùng bộ giảm chấn khí nén hoặc cụm piston/xi lanh chứa chất lỏng (fluid-filled) để tạo ra tác dụng ”giảm xóc” cần thiết nhằm làm trễ chuyển động của phần ứng. Các thiết kế relay trễ thời gian (time-delay) mới hơn dùng mạch điện tử với mạng resistor-capacitor (RC) để tạo độ trễ thời gian, rồi cấp điện cho một cuộn dây relay cơ điện thông thường (tức thời) bằng đầu ra của mạch điện tử. Relay định thời điện tử (electronic-timer) đa năng hơn các model cơ khí đời cũ, và ít hỏng hơn. Nhiều model cung cấp các tính năng định thời nâng cao như ”one-shot” (một xung đầu ra được đo thời gian cho mỗi lần đầu vào chuyển từ mất điện (de-energized) sang có điện), ”recycle” (các chu kỳ đầu ra bật/tắt lặp lại chừng nào kết nối đầu vào còn được cấp điện) và ”watchdog” (đổi trạng thái nếu tín hiệu đầu vào không liên tục bật tắt lặp đi lặp lại).

![](images/p139_1.png)

![](images/p140_1.png)

Bộ định thời ”watchdog” đặc biệt hữu ích để giám sát hệ thống máy tính. Nếu một máy tính được dùng để điều khiển một quy trình quan trọng, thường nên có một báo động tự động để phát hiện máy tính bị ”treo” (”lockup”) (chương trình ngừng thực thi bất thường do bất kỳ nguyên nhân nào). Một cách dễ dàng để lập hệ thống giám sát như vậy là cho máy tính thường xuyên cấp điện và ngắt điện (de-energize) cuộn dây của một relay định thời watchdog (tương tự như đầu ra của bộ định thời ”recycle”). Nếu máy tính ngừng thực thi vì bất kỳ lý do nào, tín hiệu nó xuất ra cuộn dây relay watchdog sẽ ngừng bật tắt và đứng yên ở trạng thái này hoặc trạng thái kia. Một thời gian ngắn sau đó, relay watchdog sẽ ”hết giờ” (”time out”) và báo có sự cố.

- **ÔN TẬP:**
- Relay trễ thời gian được chế tạo theo bốn chế độ hoạt động tiếp điểm cơ bản sau:
- 1: Thường hở, đóng có định thời (Normally-open, timed-closed). Viết tắt là ”NOTC”, các relay này mở ngay lập tức khi cuộn dây mất điện (de-energization) và chỉ đóng nếu cuộn dây được cấp điện liên tục trong suốt khoảng thời gian định trước. Còn được gọi là relay *thường hở, trễ khi bật* (*normally-open, on-delay*).
- 2: Thường hở, mở có định thời (Normally-open, timed-open). Viết tắt là ”NOTO”, các relay này đóng ngay lập tức khi cuộn dây được cấp điện và mở sau khi cuộn dây đã mất điện (de-energized) trong suốt khoảng thời gian định trước. Còn được gọi là relay *thường hở, trễ khi tắt* (*normally-open, off delay*).
- 3: Thường đóng, mở có định thời (Normally-closed, timed-open). Viết tắt là ”NCTO”, các relay này đóng ngay lập tức khi cuộn dây mất điện (de-energization) và chỉ mở nếu cuộn dây được cấp điện liên tục trong suốt khoảng thời gian định trước. Còn được gọi là relay *thường đóng, trễ khi bật* (*normally-closed, on-delay*).
- 4: Thường đóng, đóng có định thời (Normally-closed, timed-closed). Viết tắt là ”NCTC”, các relay này mở ngay lập tức khi cuộn dây được cấp điện và đóng sau khi cuộn dây đã mất điện (de-energized) trong suốt khoảng thời gian định trước. Còn được gọi là relay *thường đóng, trễ khi tắt* (*normally-closed, off delay*).
- Bộ định thời *One-shot* tạo một xung tiếp điểm duy nhất có độ dài quy định cho mỗi lần cuộn dây được cấp điện (chuyển từ cuộn dây *tắt* sang cuộn dây *bật*).
- Bộ định thời *Recycle* tạo một chuỗi xung tiếp điểm bật-tắt (on-off) lặp lại chừng nào cuộn dây còn được duy trì ở trạng thái có điện.
- Bộ định thời *Watchdog* chỉ tác động tiếp điểm của nó nếu cuộn dây không được bật tắt (cấp điện và mất điện (de-energized)) liên tục ở một tần số tối thiểu.

## 5.4 Relay bảo vệ

Một loại relay đặc biệt là loại giám sát dòng điện, điện áp, tần số, hay bất kỳ loại phép đo power điện nào khác, từ một nguồn phát hoặc tới một tải, nhằm kích hoạt cho cầu dao mở khi có tình trạng bất thường. Các relay này được gọi trong ngành điện lực là *relay bảo vệ* (*protective relays*).

Bản thân các cầu dao dùng để đóng cắt những lượng power điện lớn thực ra là relay cơ điện. Không như các cầu dao trong dân dụng và thương mại tự xác định khi nào nhảy (mở) nhờ một thanh lưỡng kim bên trong bị uốn cong khi quá nóng do quá dòng, các cầu dao công nghiệp lớn phải được một thiết bị bên ngoài ”báo” khi nào cần mở. Những cầu dao như vậy có hai cuộn dây điện từ bên trong: một để đóng tiếp điểm cầu dao và một để mở chúng. Cuộn ”cắt” (”trip”) có thể được cấp điện bởi một hoặc nhiều relay bảo vệ, cũng như bởi các switch tay, được nối để đóng cắt power DC 125 Volt. Power DC được dùng vì nó cho phép một dàn ắc quy cấp power đóng/cắt cho các mạch điều khiển cầu dao khi mất hoàn toàn nguồn điện (AC).

Relay bảo vệ có thể giám sát dòng điện AC lớn nhờ biến dòng (current transformers, CT’s), loại bao quanh các dây dẫn mang dòng điện (current-carrying) đi ra từ một cầu dao lớn, biến áp, máy phát hay thiết bị khác. Biến dòng hạ dòng điện được giám sát xuống dải thứ cấp (đầu ra) từ 0 đến 5 ampe AC để cấp cho relay bảo vệ. Relay dòng điện dùng tín hiệu 0-5 ampe này để cấp năng lượng cho cơ cấu bên trong, đóng một tiếp điểm để cấp power DC 125 Volt tới cuộn cắt của cầu dao nếu dòng điện được giám sát trở nên quá lớn.

Tương tự, relay điện áp (bảo vệ) có thể giám sát điện áp AC cao nhờ biến điện áp, hay biến thế đo lường (potential transformers, PT’s), loại hạ điện áp được giám sát xuống dải thứ cấp thường từ 0 đến 120 Volt AC. Cũng như relay dòng điện (bảo vệ), tín hiệu điện áp này cấp năng lượng cho cơ cấu bên trong của relay, đóng một tiếp điểm để cấp power DC 125 Volt tới cuộn cắt của cầu dao nếu điện áp được giám sát trở nên quá lớn.

Có nhiều loại relay bảo vệ, một số có chức năng rất chuyên biệt. Cũng không phải tất cả đều giám sát điện áp hay dòng điện. Tuy nhiên, tất cả đều có chung đặc điểm là xuất ra một tín hiệu đóng tiếp điểm có thể được dùng để cấp power cho cuộn cắt cầu dao, cuộn đóng, hoặc bảng báo động cho người vận hành. Hầu hết chức năng relay bảo vệ đã được phân loại thành một bộ mã số tiêu chuẩn ANSI. Dưới đây là vài ví dụ từ danh sách mã đó:

*Số hiệu chức năng relay bảo vệ theo ANSI*

```
12 = Overspeed
24 = Overexcitation
25 = Syncrocheck
27 = Bus/Line undervoltage
32 = Reverse power (anti-motoring)
38 = Stator overtemp (RTD)
39 = Bearing vibration
40 = Loss of excitation
46 = Negative sequence undercurrent (phase current imbalance)
47 = Negative sequence undervoltage (phase voltage imbalance)
49 = Bearing overtemp (RTD)
50 = Instantaneous overcurrent
51 = Time overcurrent
51V = Time overcurrent -- voltage restrained
55 = Power factor
59 = Bus overvoltage
60FL = Voltage transformer fuse failure
67 = Phase/Ground directional current
79 = Autoreclose
81 = Bus over/underfrequency
```

- **ÔN TẬP:**
- Các cầu dao điện lớn không tự chứa sẵn cơ cấu cần thiết để tự động nhảy (mở) khi có tình trạng quá dòng. Chúng phải được các thiết bị bên ngoài ”báo” để nhảy.
- *Relay bảo vệ* là các thiết bị được chế tạo để tự động kích hoạt cuộn tác động của các cầu dao điện lớn trong những điều kiện nhất định.

## 5.5 Relay bán dẫn (Solid-state relays)

Dù relay cơ điện có thể đa năng đến đâu, chúng vẫn chịu nhiều hạn chế. Chúng có thể đắt để chế tạo, có tuổi thọ chu kỳ tiếp điểm hạn chế, chiếm nhiều chỗ, và chuyển mạch chậm so với các linh kiện bán dẫn hiện đại. Những hạn chế này đặc biệt đúng với các relay contactor công suất lớn. Để khắc phục các hạn chế này, nhiều nhà sản xuất relay cung cấp relay ”bán dẫn” (”solid-state”), dùng đầu ra SCR, TRIAC hoặc transistor thay vì tiếp điểm cơ khí để chuyển mạch power được điều khiển. Linh kiện đầu ra (SCR, TRIAC hoặc transistor) được ghép quang (optically-coupled) với một nguồn sáng LED bên trong relay. Relay được bật bằng cách cấp điện cho LED này, thường bằng power DC điện áp thấp (low-voltage). Sự cách ly quang giữa đầu vào và đầu ra này sánh ngang với mức tốt nhất mà relay cơ điện có thể mang lại.

![](images/p142_1.png)

Là linh kiện bán dẫn (solid-state), chúng không có bộ phận chuyển động nào bị mòn, và có thể bật tắt nhanh hơn nhiều so với tốc độ di chuyển của bất kỳ phần ứng relay cơ khí nào. Không có tia lửa giữa các tiếp điểm, và không có vấn đề ăn mòn tiếp điểm. Tuy nhiên, relay bán dẫn (solid-state) vẫn còn quá đắt để chế tạo với định mức dòng điện rất cao, nên contactor cơ điện vẫn tiếp tục thống trị ứng dụng đó trong công nghiệp ngày nay.

Một ưu điểm đáng kể của relay SCR hoặc TRIAC bán dẫn (solid-state) so với thiết bị cơ điện là xu hướng tự nhiên chỉ mở mạch AC tại thời điểm dòng tải bằng không. Vì SCR và TRIAC là *thyristor*, hiện tượng trễ vốn có của chúng duy trì sự thông mạch sau khi LED mất điện (de-energized) cho đến khi dòng điện AC giảm xuống dưới một giá trị ngưỡng (*dòng duy trì* (*holding current*)). Về mặt thực tế, điều này có nghĩa là mạch sẽ không bao giờ bị ngắt giữa chừng một đỉnh sóng sin. Những lần ngắt không đúng lúc như vậy trong một mạch chứa điện cảm đáng kể thường sẽ tạo ra các xung điện áp lớn do từ trường quanh điện cảm sụp đổ đột ngột. Điều này sẽ không xảy ra trong một mạch được ngắt bởi SCR hay TRIAC. Tính năng này được gọi là *chuyển mạch tại điểm qua không* (*zero-crossover switching*).

Một nhược điểm của relay bán dẫn là xu hướng hỏng kiểu ”chập” ở đầu ra, trong khi tiếp điểm relay cơ điện có xu hướng hỏng kiểu ”hở”. Trong cả hai trường hợp, relay vẫn có thể hỏng theo kiểu kia, nhưng đây là những kiểu hỏng phổ biến nhất. Vì trạng thái ”hỏng-hở” (”fail-open”) thường được coi là an toàn hơn trạng thái ”hỏng-đóng” (”fail-closed”), relay cơ điện vẫn được ưa chuộng hơn các loại bán dẫn (solid-state) tương ứng trong nhiều ứng dụng.
