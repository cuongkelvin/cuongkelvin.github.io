# Chương 3: CỔNG LOGIC (LOGIC GATES)

## 3.1 Tín hiệu digital và cổng

Mặc dù hệ đếm nhị phân là một khái niệm trừu tượng toán học thú vị, ta vẫn chưa thấy ứng dụng thực tế của nó trong điện tử. Chương này dành riêng cho chính việc đó: áp dụng thực tế khái niệm bit nhị phân vào mạch điện. Điều làm cho hệ đếm nhị phân quan trọng như vậy đối với ứng dụng của điện tử digital là sự dễ dàng biểu diễn các bit dưới dạng vật lý. Vì một bit nhị phân chỉ có thể có một trong hai giá trị khác nhau, 0 hoặc 1, bất kỳ phương tiện vật lý nào có khả năng chuyển giữa hai trạng thái bão hoà đều có thể được dùng để biểu diễn một bit. Do đó, bất kỳ hệ vật lý nào có khả năng biểu diễn các bit nhị phân đều có thể biểu diễn các đại lượng số, và có tiềm năng thao tác với những con số đó. Đây là khái niệm cơ bản làm nền tảng cho tính toán digital.

Mạch điện tử là những hệ vật lý rất thích hợp để biểu diễn số nhị phân. Transistor, khi hoạt động ở giới hạn phân cực, có thể ở một trong hai trạng thái khác nhau: hoặc ngắt (không có dòng điện được điều khiển) hoặc bão hoà (dòng điện được điều khiển cực đại). Nếu một mạch transistor được thiết kế để tối đa hoá khả năng rơi vào một trong hai trạng thái này (và không hoạt động ở chế độ tuyến tính, hay chế độ *tích cực*), nó có thể làm biểu diễn vật lý cho một bit nhị phân. Một tín hiệu điện áp đo ở đầu ra của mạch như vậy cũng có thể làm biểu diễn cho một bit, với điện áp thấp biểu diễn ”0” nhị phân và điện áp (tương đối) cao biểu diễn ”1” nhị phân. Hãy xem mạch transistor sau:

![](images/p039_1.png)

Trong mạch này, transistor ở trạng thái bão hoà nhờ điện áp đầu vào được đặt vào (5 volt) qua switch hai vị trí (two-position). Vì nó bão hoà, transistor sụt rất ít điện áp giữa collector và emitter, dẫn đến điện áp đầu ra (hầu như) bằng 0 volt. Nếu ta dùng mạch này để biểu diễn bit nhị phân, ta sẽ nói rằng tín hiệu đầu vào là ”1” nhị phân và tín hiệu đầu ra là ”0” nhị phân. Bất kỳ điện áp nào gần với điện áp nguồn đầy đủ (tất nhiên là đo so với đất) được coi là ”1”, và không có điện áp được coi là ”0”. Các tên gọi khác cho các mức điện áp này là *cao* (high, giống ”1” nhị phân) và *thấp* (low, giống ”0” nhị phân). Thuật ngữ chung cho việc biểu diễn một bit nhị phân bằng điện áp trong mạch là *mức logic* (*logic level*).

Gạt switch sang vị trí kia, ta đặt ”0” nhị phân vào đầu vào và nhận được ”1” nhị phân ở đầu ra:

![](images/p040_1.png)

Thứ mà ta vừa tạo ra ở đây với một transistor duy nhất là một mạch thường được gọi là *cổng logic* (*logic gate*), hay đơn giản là *cổng* (*gate*). Cổng là một loại mạch khuếch đại đặc biệt được thiết kế để nhận và tạo ra các tín hiệu điện áp tương ứng với các số 1 và 0 nhị phân. Vì vậy, cổng không được dùng để khuếch đại tín hiệu analog (tín hiệu điện áp *nằm giữa* 0 và điện áp đầy đủ). Khi dùng cùng nhau, nhiều cổng có thể được áp dụng cho việc lưu trữ số nhị phân (mạch memory) hoặc thao tác với chúng (mạch tính toán), với đầu ra của mỗi cổng biểu diễn một bit của một số nhị phân nhiều bit (multi-bit). Việc này được thực hiện chính xác ra sao là chủ đề của một chương sau. Lúc này, điều quan trọng là tập trung vào hoạt động của từng cổng riêng lẻ.

Cổng được trình bày ở đây với một transistor duy nhất được gọi là *bộ đảo* (*inverter*), hay cổng NOT, vì nó xuất ra tín hiệu digital hoàn toàn ngược với tín hiệu đầu vào. Để tiện, các mạch cổng thường được biểu diễn bằng ký hiệu riêng của chúng thay vì bằng các transistor và resistor cấu thành. Sau đây là ký hiệu của bộ đảo:

![](images/p040_2.png)

Một ký hiệu khác cho bộ đảo được trình bày ở đây:

![](images/p040_3.png)

Hãy để ý hình tam giác của ký hiệu cổng, rất giống ký hiệu của bộ khuếch đại thuật toán. Như đã nói trước đây, mạch cổng thực sự là bộ khuếch đại. Vòng tròn nhỏ, hay ”bong bóng” (”bubble”), vẽ ở đầu vào hoặc đầu ra là ký hiệu chuẩn để biểu diễn chức năng đảo. Như bạn có thể đoán, nếu ta bỏ bong bóng khỏi ký hiệu cổng, chỉ để lại hình tam giác, ký hiệu thu được sẽ không còn biểu thị phép đảo nữa, mà chỉ là khuếch đại trực tiếp. Một ký hiệu như vậy và một cổng như vậy thực sự tồn tại, và nó được gọi là *buffer* (cổng đệm), chủ đề của mục tiếp theo.

Cũng như ký hiệu bộ khuếch đại thuật toán, các kết nối đầu vào và đầu ra được vẽ là một dây đơn, với điểm tham chiếu ngầm định cho mỗi tín hiệu điện áp là ”đất” (ground). Trong mạch cổng digital, đất hầu như luôn là cực âm của một nguồn điện áp đơn (nguồn cấp điện). Nguồn cấp điện đôi, hay nguồn ”phân đôi” (”split”), hiếm khi được dùng trong mạch cổng. Vì mạch cổng là bộ khuếch đại, chúng cần một nguồn power để hoạt động. Cũng như bộ khuếch đại thuật toán, các kết nối nguồn cấp cho cổng digital thường được lược khỏi ký hiệu cho đơn giản. Nếu ta vẽ *tất cả* các kết nối cần thiết để vận hành cổng này, sơ đồ mạch sẽ trông giống như thế này:

![](images/p041_1.png)

Các dây dẫn nguồn cấp điện hiếm khi được vẽ trong sơ đồ mạch cổng, ngay cả khi các kết nối nguồn ở mỗi cổng có được vẽ. Giảm bớt đường vẽ trong sơ đồ, ta được hình này:

![](images/p041_2.png)

”V<sub>cc</sub>” là ký hiệu cho điện áp không đổi cấp cho collector của một mạch transistor lưỡng cực tiếp giáp, so với đất. Những điểm trong mạch cổng được đánh nhãn ”V<sub>cc</sub>” đều được nối vào cùng một điểm, và điểm đó là cực dương của một nguồn điện áp DC, thường là 5 volt.

Như ta sẽ thấy ở các mục khác của chương này, có khá nhiều loại cổng logic khác nhau, hầu hết có nhiều đầu vào để nhận nhiều hơn một tín hiệu. Đầu ra của bất kỳ cổng nào cũng phụ thuộc vào trạng thái (các) đầu vào của nó và chức năng logic của nó.

Một cách phổ biến để biểu thị chức năng cụ thể của một mạch cổng được gọi là *bảng chân trị* (*truth table*). Bảng chân trị trình bày mọi tổ hợp điều kiện đầu vào dưới dạng trạng thái mức logic (hoặc ”cao” hoặc ”thấp”, ”1” hoặc ”0”, cho mỗi đầu vào của cổng), cùng với mức logic đầu ra tương ứng, hoặc ”cao” hoặc ”thấp”. Với mạch bộ đảo, hay mạch NOT, vừa minh hoạ, bảng chân trị thật sự rất đơn giản:

![](images/p042_1.png)

Bảng chân trị của các cổng phức tạp hơn tất nhiên lớn hơn bảng của cổng NOT. Bảng chân trị của một cổng phải có số hàng bằng số khả năng tổ hợp đầu vào khác nhau. Với cổng một đầu vào (single-input) như cổng NOT, chỉ có hai khả năng, 0 và 1. Với cổng hai đầu vào, có *bốn* khả năng (00, 01, 10 và 11), và do đó bảng chân trị tương ứng có bốn hàng. Với cổng ba đầu vào (three-input), có *tám* khả năng (000, 001, 010, 011, 100, 101, 110 và 111), và do đó cần một bảng chân trị tám hàng. Những người có đầu óc toán học sẽ nhận ra rằng số hàng bảng chân trị cần cho một cổng bằng 2 lũy thừa số đầu vào.

- **ÔN TẬP:**
- Trong mạch digital, các giá trị bit nhị phân 0 và 1 được biểu diễn bằng các tín hiệu điện áp đo so với một điểm chung của mạch gọi là *đất* (*ground*). Không có điện áp biểu diễn ”0” nhị phân và có đủ điện áp nguồn DC biểu diễn ”1” nhị phân.
- *Cổng logic*, hay đơn giản là *cổng*, là một dạng mạch khuếch đại đặc biệt được thiết kế để nhận vào và xuất ra các điện áp *mức logic* (điện áp dùng để biểu diễn bit nhị phân). Mạch cổng thường được biểu diễn trong sơ đồ mạch bằng ký hiệu riêng của chúng thay vì bằng các transistor và resistor cấu thành.
- Cũng như với bộ khuếch đại thuật toán, các kết nối nguồn cấp cho cổng thường được lược khỏi sơ đồ mạch cho đơn giản.
- *Bảng chân trị* là cách chuẩn để biểu diễn quan hệ đầu vào/đầu ra của một mạch cổng, liệt kê mọi tổ hợp mức logic đầu vào có thể có cùng với các mức logic đầu ra tương ứng.

## 3.2 Cổng NOT

Mạch bộ đảo một transistor (single-transistor) minh hoạ trước đây thực ra quá thô sơ để dùng được trong thực tế làm một cổng. Các mạch bộ đảo thực tế chứa nhiều hơn một transistor để tối đa hoá độ lợi điện áp (nhằm bảo đảm transistor đầu ra cuối cùng ở trạng thái ngắt hoàn toàn hoặc bão hoà hoàn toàn), và các linh kiện khác được thiết kế để giảm khả năng hư hỏng do sự cố.

Dưới đây là sơ đồ mạch của một mạch bộ đảo thực tế, đầy đủ mọi linh kiện cần thiết để hoạt động hiệu quả và tin cậy:

![](images/p043_1.png)

Mạch này chỉ gồm resistor, diode và transistor lưỡng cực. Hãy nhớ rằng các thiết kế mạch khác cũng có thể thực hiện chức năng cổng NOT, kể cả các thiết kế dùng transistor hiệu ứng trường (field-effect) thay cho transistor lưỡng cực (sẽ bàn ở phần sau của chương này).

Hãy phân tích mạch này cho trường hợp đầu vào ở mức ”cao”, tức trạng thái ”1” nhị phân. Ta có thể mô phỏng điều này bằng cách vẽ đầu vào được nối tới V<sub>cc</sub> qua một switch:

![](images/p043_2.png)

Trong trường hợp này, diode D<sub>1</sub> sẽ bị phân cực ngược (reverse-biased), và do đó không dẫn dòng điện nào. Thực ra, mục đích duy nhất của D<sub>1</sub> trong mạch là ngăn hư hỏng transistor trong trường hợp có điện áp *âm* đặt vào đầu vào (một điện áp âm, thay vì dương, so với đất). Không có điện áp giữa base và emitter của transistor Q<sub>1</sub>, ta cũng sẽ chờ đợi là không có dòng điện qua nó. Tuy nhiên, dù có vẻ lạ, transistor Q<sub>1</sub> không được dùng theo cách thông thường của một transistor. Thực tế, Q<sub>1</sub> được dùng trong mạch này chẳng khác gì một cặp diode mắc ngược chiều nhau (back-to-back). Sơ đồ mạch sau đây cho thấy chức năng thực sự của Q<sub>1</sub>:

![](images/p044_1.png)

Mục đích của các diode này là ”lái” (”steer”) dòng điện tới hoặc ra khỏi base của transistor Q<sub>2</sub>, tuỳ theo mức logic của đầu vào. Hai diode này ”lái” dòng điện chính xác như thế nào thì thoạt nhìn không rõ ràng lắm, nên có thể cần một ví dụ ngắn để hiểu. Giả sử ta có mạch diode/resistor sau, biểu diễn các tiếp giáp base-emitter của transistor Q<sub>2</sub> và Q<sub>4</sub> bằng các diode đơn, lược bỏ mọi phần khác của mạch để ta có thể tập trung vào dòng điện được ”lái” qua hai diode mắc ngược chiều (back-to-back):

![](images/p045_1.png)

Với switch đầu vào ở vị trí ”lên” (nối tới V<sub>cc</sub>), rõ ràng sẽ không có dòng điện qua diode lái bên trái của Q<sub>1</sub>, vì không có điện áp nào trong vòng switch-diode-R<sub>1</sub>-switch để thúc đẩy electron chạy. Tuy nhiên, *sẽ* có dòng điện qua diode lái bên phải của Q<sub>1</sub>, cũng như qua tiếp giáp diode base-emitter của Q<sub>2</sub> và tiếp giáp diode base-emitter của Q<sub>4</sub>:

![](images/p045_2.png)

Điều này cho ta biết rằng trong mạch cổng thực, transistor Q<sub>2</sub> và Q<sub>4</sub> sẽ có dòng base, làm chúng bật lên để dẫn dòng collector. Tổng điện áp sụt giữa base của Q<sub>1</sub> (node nối hai diode lái mắc ngược chiều (back-to-back)) và đất sẽ vào khoảng 2.1 volt, bằng tổng sụt áp của ba tiếp giáp PN: diode lái bên phải, diode base-emitter của Q<sub>2</sub>, và diode base-emitter của Q<sub>4</sub>.

Bây giờ, hãy gạt switch đầu vào sang vị trí ”xuống” và xem điều gì xảy ra:

![](images/p046_1.png)

Nếu đo dòng điện trong mạch này, ta sẽ thấy *toàn bộ* dòng điện đi qua diode lái bên trái của Q<sub>1</sub> và *không có chút nào* qua diode bên phải. Tại sao vậy? Có vẻ như vẫn có một đường dẫn hoàn chỉnh cho dòng điện qua diode của Q<sub>4</sub>, diode của Q<sub>2</sub>, diode bên phải của cặp, và R<sub>1</sub>, vậy tại sao sẽ không có dòng điện qua đường đó?

Hãy nhớ rằng diode tiếp giáp PN là linh kiện rất phi tuyến: chúng thậm chí không bắt đầu dẫn dòng điện cho đến khi điện áp thuận đặt lên chúng đạt một giá trị tối thiểu nhất định, khoảng 0.7 volt với silicon và 0.3 volt với germanium. Và khi đã bắt đầu dẫn dòng điện, chúng sẽ không sụt nhiều hơn 0.7 volt đáng kể. Khi switch trong mạch này ở vị trí ”xuống”, diode bên trái của cặp diode lái dẫn hoàn toàn, nên nó sụt khoảng 0.7 volt và không hơn.

![](images/p046_2.png)

Hãy nhớ lại rằng với switch ở vị trí ”lên” (transistor Q<sub>2</sub> và Q<sub>4</sub> dẫn), có khoảng 2.1 volt sụt giữa chính hai điểm đó (base của Q<sub>1</sub> và đất), cũng chính là điện áp *tối thiểu* cần để phân cực thuận (forward-bias) ba tiếp giáp PN silicon mắc nối tiếp (series-connected) vào trạng thái dẫn. 0.7 volt do sụt áp thuận của diode bên trái cung cấp đơn giản là không đủ để cho bất kỳ dòng electron nào chạy qua chuỗi nối tiếp gồm diode bên phải, diode của Q<sub>2</sub>, và mạch con song song diode R<sub>3</sub>//Q<sub>4</sub>, nên không có electron nào chạy qua đường đó. Không có dòng điện qua base của transistor Q<sub>2</sub> hay Q<sub>4</sub>, không cái nào có thể dẫn dòng collector: transistor Q<sub>2</sub> và Q<sub>4</sub> đều sẽ ở trạng thái ngắt.

Do đó, cấu hình mạch này cho phép chuyển mạch 100 phần trăm dòng base của Q<sub>2</sub> (và do đó điều khiển phần còn lại của mạch cổng, kể cả điện áp ở đầu ra) bằng cách rẽ dòng điện qua diode lái bên trái.

Trong trường hợp mạch cổng ví dụ của ta, đầu vào được switch giữ ở mức ”cao” (nối tới V<sub>cc</sub>), làm cho diode lái bên trái không dẫn (không có điện áp sụt trên nó). Tuy nhiên, diode lái bên phải đang dẫn dòng điện qua base của Q<sub>2</sub>, qua resistor R<sub>1</sub>:

![](images/p047_1.png)

Khi có dòng base, transistor Q<sub>2</sub> sẽ được bật ”lên”. Cụ thể hơn, nó sẽ *bão hoà* nhờ dòng điện dư dả (more-than-adequate) mà R<sub>1</sub> cho qua base. Với Q<sub>2</sub> bão hoà, resistor R<sub>3</sub> sẽ sụt đủ điện áp để phân cực thuận (forward-bias) tiếp giáp base-emitter của transistor Q<sub>4</sub>, làm nó cũng bão hoà:

![](images/p048_1.png)

Với Q<sub>4</sub> bão hoà, đầu ra sẽ gần như bị nối tắt trực tiếp xuống đất, để đầu ra ở điện áp (so với đất) gần 0 volt, tức mức logic ”0” nhị phân (”thấp”). Do có diode D<sub>2</sub>, sẽ không có đủ điện áp giữa base và emitter của Q<sub>3</sub> để bật nó, nên nó vẫn ở trạng thái ngắt.

Bây giờ hãy xem điều gì xảy ra nếu ta đảo mức logic của đầu vào thành ”0” nhị phân bằng cách tác động lên switch đầu vào:

![](images/p048_2.png)

Lúc này sẽ có dòng điện qua diode lái bên trái của Q<sub>1</sub> và không có dòng điện qua diode lái bên phải. Điều này làm mất dòng điện qua base của Q<sub>2</sub>, do đó tắt nó. Khi Q<sub>2</sub> tắt, không còn đường dẫn cho dòng base của Q<sub>4</sub>, nên Q<sub>4</sub> cũng chuyển sang ngắt. Ngược lại, Q<sub>3</sub> bây giờ có đủ điện áp sụt giữa base và đất để phân cực thuận (forward-bias) tiếp giáp base-emitter và làm nó bão hoà, nhờ đó nâng điện áp đầu ra lên trạng thái ”cao”. Thực tế, điện áp đầu ra sẽ vào khoảng 4 volt tuỳ theo mức độ bão hoà và dòng tải, nhưng vẫn đủ cao để được coi là mức logic ”cao” (1).

Như vậy, phần mô phỏng mạch bộ đảo của ta đã hoàn tất: ”1” vào cho ”0” ra, và ngược lại.

Người quan sát tinh ý sẽ để ý rằng đầu vào của mạch bộ đảo này sẽ nhận trạng thái ”cao” nếu để hở (không nối với V<sub>cc</sub> hay đất). Khi đầu vào để không nối, sẽ không có dòng điện qua diode lái bên trái của Q<sub>1</sub>, để toàn bộ dòng điện của R<sub>1</sub> đi qua base của Q<sub>2</sub>, nhờ đó làm Q<sub>2</sub> bão hoà và đưa đầu ra của mạch về trạng thái ”thấp”:

![](images/p049_1.png)

Xu hướng của một mạch như vậy nhận trạng thái đầu vào cao khi để hở là đặc điểm chung của mọi mạch cổng dựa trên kiểu thiết kế này, được gọi là **T**ransistor-to-**T**ransistor **L**ogic (logic transistor-transistor), hay *TTL*. Đặc tính này có thể được tận dụng để đơn giản hoá thiết kế mạch *đầu ra* của cổng, vì biết rằng đầu ra của cổng thường điều khiển đầu vào của các cổng khác. Nếu đầu vào của một mạch cổng TTL nhận trạng thái cao khi để hở, thì đầu ra của bất kỳ cổng nào điều khiển một đầu vào TTL chỉ cần tạo đường dẫn xuống đất cho trạng thái thấp và để hở cho trạng thái cao. Khái niệm này có thể cần giải thích thêm để hiểu đầy đủ, nên tôi sẽ tìm hiểu chi tiết ở đây.

Một mạch cổng như ta vừa phân tích có khả năng xử lý dòng điện đầu ra theo hai chiều: vào và ra. Về mặt kỹ thuật, điều này lần lượt được gọi là *cấp* (*sourcing*) và *hút* (*sinking*) dòng điện. Khi đầu ra của cổng ở mức cao, có sự thông mạch từ đầu ra tới V<sub>cc</sub> qua transistor đầu ra phía trên (Q<sub>3</sub>), cho phép electron chạy từ đất, qua tải, vào đầu ra của cổng, qua emitter của Q<sub>3</sub>, và cuối cùng lên cực nguồn V<sub>cc</sub> (cực dương của nguồn cấp điện DC):

![](images/p050_1.png)

Để đơn giản hoá khái niệm này, ta có thể vẽ đầu ra của một mạch cổng như một switch hai ngả (double-throw), có thể nối đầu ra hoặc tới V<sub>cc</sub> hoặc tới đất, tuỳ theo trạng thái của nó. Với một cổng đang xuất ra mức logic ”cao”, tổ hợp Q<sub>3</sub> bão hoà và Q<sub>4</sub> ngắt tương tự như một switch hai ngả (double-throw) ở vị trí ”V<sub>cc</sub>”, tạo đường dẫn cho dòng điện qua một tải nối đất:

![](images/p050_2.png)

Xin lưu ý rằng switch hai vị trí (two-position) vẽ bên trong ký hiệu cổng này đại diện cho transistor Q<sub>3</sub> và Q<sub>4</sub> luân phiên nối đầu ra tới V<sub>cc</sub> hoặc đất, *không phải* switch được vẽ trước đây để gửi tín hiệu đầu vào tới cổng!

Ngược lại, khi một mạch cổng xuất ra mức logic ”thấp” cho tải, nó tương tự như switch hai ngả (double-throw) đặt ở vị trí ”đất”. Khi đó dòng điện sẽ đi theo chiều ngược lại nếu điện trở tải nối tới V<sub>cc</sub>: từ đất, qua emitter của Q<sub>4</sub>, ra khỏi đầu ra, qua điện trở tải, và trở về V<sub>cc</sub>. Trong tình trạng này, cổng được gọi là đang *hút* dòng điện:

![](images/p051_1.png)

Tổ hợp Q<sub>3</sub> và Q<sub>4</sub> làm việc như một cặp transistor ”đẩy-kéo” (”push-pull”) (còn được gọi là *đầu ra totem pole*) có khả năng hoặc cấp dòng điện (hút dòng điện vào V<sub>cc</sub>) hoặc hút dòng điện (xuất dòng điện từ đất) cho tải. Tuy nhiên, *đầu vào* của một cổng TTL chuẩn không bao giờ cần được cấp dòng điện, mà chỉ cần được hút dòng. Nghĩa là, vì đầu vào cổng TTL tự nhiên nhận trạng thái cao khi để hở, bất kỳ đầu ra cổng nào điều khiển một đầu vào TTL chỉ cần hút dòng điện để tạo đầu vào ”0” hay ”thấp”, và không cần cấp dòng điện để tạo mức logic ”1” hay ”cao” ở đầu vào của cổng nhận:

![](images/p052_1.png)

Điều này có nghĩa là ta có thể chọn đơn giản hoá tầng đầu ra của mạch cổng để bỏ hẳn Q<sub>3</sub>. Kết quả được gọi là *đầu ra open-collector* (*open-collector output*):

![](images/p053_1.png)

Để chỉ mạch đầu ra open-collector trong ký hiệu cổng chuẩn, người ta dùng một dấu đặc biệt. Đây là ký hiệu của một cổng đảo có đầu ra open-collector:

![](images/p053_2.png)

Xin nhớ rằng trạng thái mặc định ”cao” của một đầu vào cổng để hở chỉ đúng với mạch TTL, và không nhất thiết đúng với các loại khác, đặc biệt là các cổng logic được chế tạo từ transistor hiệu ứng trường (field-effect).

- **ÔN TẬP:**
- Bộ đảo, hay cổng NOT, là cổng xuất ra trạng thái ngược với đầu vào. Nghĩa là, đầu vào ”thấp” (0) cho đầu ra ”cao” (1), và ngược lại.
- Các mạch cổng được chế tạo từ resistor, diode và transistor lưỡng cực như minh hoạ trong mục này được gọi là *TTL*. TTL là từ viết tắt của *Transistor-to-Transistor Logic*. Có các phương pháp thiết kế khác được dùng trong mạch cổng, một số dùng transistor hiệu ứng trường (field-effect) thay vì transistor lưỡng cực.
- Một cổng được gọi là đang *cấp* dòng điện khi nó tạo đường dẫn cho dòng điện giữa đầu ra và cực dương của nguồn cấp điện DC (V<sub>cc</sub>). Nói cách khác, nó đang nối đầu ra tới *nguồn power* (+V).
- Một cổng được gọi là đang *hút* dòng điện khi nó tạo đường dẫn cho dòng điện giữa đầu ra và đất. Nói cách khác, nó đang nối đầu ra xuống đất (hút dòng).
- Các mạch cổng có tầng đầu ra *totem pole* có thể vừa *cấp* vừa *hút* dòng điện. Các mạch cổng có tầng đầu ra *open-collector* chỉ có thể hút dòng điện, không cấp được dòng điện. Cổng open-collector (Open-collector gates) thích hợp khi dùng để điều khiển đầu vào cổng TTL vì đầu vào TTL không cần được cấp dòng điện.

## 3.3 Cổng ”buffer”

Nếu ta nối hai cổng đảo với nhau sao cho đầu ra của cổng này đưa vào đầu vào của cổng kia, hai chức năng đảo sẽ ”triệt tiêu” lẫn nhau, nên từ đầu vào tới đầu ra cuối cùng sẽ không có phép đảo nào:

![](images/p054_1.png)

Mặc dù việc này có vẻ vô nghĩa, nó lại có ứng dụng thực tế. Hãy nhớ rằng mạch cổng là *bộ khuếch đại* tín hiệu, bất kể chúng thực hiện chức năng logic nào. Một nguồn tín hiệu yếu (không có khả năng cấp hay hút nhiều dòng điện cho tải) có thể được tăng cường bằng hai bộ đảo như cặp trong hình minh hoạ trước. Mức logic không đổi, nhưng toàn bộ khả năng cấp dòng (current-sourcing) hoặc hút dòng (-sinking) của bộ đảo cuối cùng có thể được dùng để điều khiển một điện trở tải nếu cần.

Vì mục đích này, người ta sản xuất một cổng logic đặc biệt gọi là *buffer* để thực hiện cùng chức năng như hai bộ đảo. Ký hiệu của nó đơn giản là một hình tam giác, không có ”bong bóng” đảo ở đầu ra:

![](images/p054_2.png)

Sơ đồ mạch bên trong của một buffer open-collector điển hình không khác mấy so với một bộ đảo đơn giản: chỉ thêm một tầng transistor emitter chung (common-emitter) để đảo lại (re-invert) tín hiệu đầu ra.

![](images/p055_1.png)

Hãy phân tích mạch này cho hai trường hợp: mức logic đầu vào ”1” và mức logic đầu vào ”0”. Trước hết, đầu vào ”cao” (1):

![](images/p055_2.png)

Cũng như trước đây với mạch bộ đảo, đầu vào ”cao” không gây dẫn điện qua diode lái bên trái của Q<sub>1</sub> (tiếp giáp PN emitter-base (emitter-to-base)). Toàn bộ dòng điện của R<sub>1</sub> đi qua base của transistor Q<sub>2</sub>, làm nó bão hoà:

![](images/p056_1.png)

Q<sub>2</sub> bão hoà làm Q<sub>3</sub> cũng bão hoà, dẫn đến rất ít điện áp sụt giữa base và emitter của transistor đầu ra cuối cùng Q<sub>4</sub>. Do đó, Q<sub>4</sub> sẽ ở chế độ ngắt, không dẫn dòng điện. Đầu ra sẽ để hở (không nối với đất cũng không nối với V<sub>cc</sub>), và điều này tương đương với trạng thái ”cao” ở đầu vào của cổng TTL kế tiếp mà cổng này đưa tín hiệu vào. Như vậy, đầu vào ”cao” cho đầu ra ”cao”.

Với tín hiệu đầu vào ”thấp” (đầu vào nối đất), phần phân tích trông giống như thế này:

![](images/p056_2.png)

Toàn bộ dòng điện của R<sub>1</sub> bây giờ được rẽ qua switch đầu vào, nhờ đó loại bỏ dòng base qua Q<sub>2</sub>. Điều này buộc transistor Q<sub>2</sub> vào trạng thái ngắt, nên cũng không có dòng base nào qua Q<sub>3</sub>. Khi Q<sub>3</sub> cũng ngắt, Q<sub>4</sub> sẽ bão hoà nhờ dòng điện qua resistor R<sub>4</sub>, nhờ đó nối đầu ra xuống đất, làm nó ở mức logic ”thấp”. Như vậy, đầu vào ”thấp” cho đầu ra ”thấp”.

Sơ đồ mạch của một mạch buffer có transistor đầu ra totem pole phức tạp hơn một chút, nhưng các nguyên lý cơ bản, và chắc chắn cả bảng chân trị, đều giống như mạch open-collector:

![](images/p057_1.png)

- **ÔN TẬP:**
- Hai cổng đảo, hay cổng NOT, mắc ”nối tiếp” để đảo rồi đảo lại (re-invert) một bit nhị phân, thực hiện chức năng của một buffer. Cổng buffer chỉ phục vụ mục đích khuếch đại tín hiệu: lấy một nguồn tín hiệu ”yếu”, không có khả năng cấp hay hút nhiều dòng điện, và tăng khả năng dòng điện của tín hiệu để có thể điều khiển một tải.
- Mạch buffer được ký hiệu bằng một hình tam giác không có ”bong bóng” đảo.
- Buffer, cũng như bộ đảo, có thể được chế tạo ở dạng đầu ra open-collector hoặc đầu ra totem pole.

## 3.4 Cổng nhiều đầu vào (Multiple-input gates)

Bộ đảo và buffer đã vét hết các khả năng cho mạch cổng một đầu vào (single-input). Với một tín hiệu logic duy nhất thì còn làm được gì ngoài việc đệm hoặc đảo nó? Để khám phá thêm các khả năng của cổng logic, ta phải thêm đầu vào cho (các) mạch.

Thêm đầu vào cho một cổng logic làm tăng số khả năng trạng thái đầu vào. Với một cổng một đầu vào (single-input) như bộ đảo hay buffer, chỉ có thể có hai trạng thái đầu vào: hoặc đầu vào ”cao” (1) hoặc ”thấp” (0). Như đã đề cập trước đây trong chương này, một cổng hai đầu vào có *bốn* khả năng (00, 01, 10 và 11). Một cổng ba đầu vào (three-input) có *tám* khả năng (000, 001, 010, 011, 100, 101, 110 và 111) cho trạng thái đầu vào. Số trạng thái đầu vào có thể có bằng hai lũy thừa số đầu vào:

![](images/p058_1.png)

Sự gia tăng số trạng thái đầu vào có thể có này hiển nhiên cho phép hành vi cổng phức tạp hơn. Giờ đây, thay vì chỉ đảo hoặc khuếch đại (đệm) một mức logic ”cao” hoặc ”thấp” duy nhất, đầu ra của cổng sẽ được xác định bởi bất kỳ *tổ hợp* số 1 và 0 nào có mặt ở các đầu vào.

Vì có rất nhiều tổ hợp chỉ với vài đầu vào, nên có nhiều loại cổng nhiều đầu vào (multiple-input) khác nhau, không như cổng một đầu vào (single-input) chỉ có thể là bộ đảo hoặc buffer. Mỗi loại cổng cơ bản sẽ được trình bày trong mục này, kèm ký hiệu chuẩn, bảng chân trị và hoạt động thực tế. Mạch TTL thực tế của các cổng khác nhau này sẽ được tìm hiểu ở các mục tiếp theo.

### 3.4.1 Cổng AND

Một trong những cổng nhiều đầu vào (multiple-input) dễ hiểu nhất là cổng AND, gọi như vậy (so-called) vì đầu ra của cổng này sẽ ”cao” (1) khi và chỉ khi *tất cả* các đầu vào (đầu vào thứ nhất *và* (*and*) đầu vào thứ hai *và* . . .) đều ”cao” (1). Nếu (các) đầu vào bất kỳ ”thấp” (0), đầu ra chắc chắn cũng ở trạng thái ”thấp”.

![](images/p058_2.png)

Trong trường hợp bạn đang thắc mắc, cổng AND có được chế tạo với nhiều hơn ba đầu vào, nhưng loại này ít phổ biến hơn loại hai đầu vào (two-input) đơn giản.

Bảng chân trị của cổng AND hai đầu vào (two-input) trông như thế này:

![](images/p059_1.png)

Ý nghĩa thực tế của bảng chân trị này được trình bày trong loạt hình minh hoạ sau, với cổng AND hai đầu vào (2-input) chịu mọi khả năng mức logic đầu vào. Một LED (Light-Emitting Diode, diode phát quang) cho chỉ báo trực quan về mức logic đầu ra:

![](images/p059_2.png)

![](images/p060_1.png)

Chỉ khi tất cả các đầu vào được nâng lên mức logic ”cao” thì đầu ra của cổng AND mới lên ”cao”, nhờ đó cấp điện cho LED chỉ ở một trong bốn trạng thái tổ hợp đầu vào.

### 3.4.2 Cổng NAND

Một biến thể của ý tưởng cổng AND được gọi là cổng NAND. Từ ”NAND” là dạng rút gọn khi nói của hai từ NOT và AND. Về bản chất, cổng NAND hoạt động giống như một cổng AND có cổng NOT (bộ đảo) nối vào đầu ra. Để ký hiệu sự đảo tín hiệu đầu ra này, ký hiệu cổng NAND có một bong bóng trên đường ra. Bảng chân trị của cổng NAND đúng như người ta có thể đoán, hoàn toàn ngược với bảng của cổng AND:

![](images/p061_1.png)

Cũng như cổng AND, cổng NAND có được chế tạo với nhiều hơn hai đầu vào. Trong những trường hợp như vậy, cùng một nguyên lý chung được áp dụng: đầu ra sẽ ”thấp” (0) khi và chỉ khi tất cả các đầu vào đều ”cao” (1). Nếu đầu vào bất kỳ ”thấp” (0), đầu ra sẽ lên ”cao” (1).

### 3.4.3 Cổng OR

Cổng tiếp theo cần tìm hiểu là cổng OR, gọi như vậy (so-called) vì đầu ra của cổng này sẽ ”cao” (1) nếu *bất kỳ* đầu vào nào (đầu vào thứ nhất *hoặc* (*or*) đầu vào thứ hai *hoặc* . . .) ”cao” (1). Đầu ra của cổng OR xuống ”thấp” (0) khi và chỉ khi tất cả các đầu vào đều ”thấp” (0).

![](images/p061_2.png)

Bảng chân trị của cổng OR hai đầu vào (two-input) trông như thế này:

![](images/p062_1.png)

Loạt hình minh hoạ sau đây cho thấy chức năng của cổng OR, với hai đầu vào (2-inputs) trải qua mọi mức logic có thể có. Một LED (Light-Emitting Diode) cho chỉ báo trực quan về mức logic đầu ra của cổng:

![](images/p062_2.png)

![](images/p063_1.png)

Chỉ cần bất kỳ đầu vào nào được nâng lên mức logic ”cao” là đầu ra của cổng OR lên ”cao”, nhờ đó cấp điện cho LED ở ba trong bốn trạng thái tổ hợp đầu vào.

### 3.4.4 Cổng NOR

Như bạn có thể đã đoán, cổng NOR là một cổng OR có đầu ra bị đảo, giống như cổng NAND là một cổng AND có đầu ra bị đảo.

![](images/p064_1.png)

Cổng NOR, cũng như mọi cổng nhiều đầu vào (multiple-input) khác đã thấy đến giờ, có thể được chế tạo với nhiều hơn hai đầu vào. Tuy vậy, cùng một nguyên lý logic được áp dụng: đầu ra xuống ”thấp” (0) nếu bất kỳ đầu vào nào được đặt ”cao” (1). Đầu ra ”cao” (1) chỉ khi tất cả các đầu vào đều ”thấp” (0).

### 3.4.5 Cổng Negative-AND

Cổng Negative-AND hoạt động giống như một cổng AND có tất cả các đầu vào bị đảo (nối qua các cổng NOT). Theo quy ước ký hiệu cổng chuẩn, các đầu vào bị đảo này được biểu thị bằng bong bóng. Trái với bản năng đầu tiên của hầu hết mọi người, hành vi logic của cổng Negative-AND *không* giống cổng NAND. Thực ra, bảng chân trị của nó giống hệt cổng NOR:

![](images/p065_1.png)

### 3.4.6 Cổng Negative-OR

Theo cùng khuôn mẫu, cổng Negative-OR hoạt động giống như một cổng OR có tất cả các đầu vào bị đảo. Theo quy ước ký hiệu cổng chuẩn, các đầu vào bị đảo này được biểu thị bằng bong bóng. Hành vi và bảng chân trị của cổng Negative-OR giống như của cổng NAND:

![](images/p066_1.png)

### 3.4.7 Cổng Exclusive-OR

Sáu loại cổng vừa rồi đều là những biến thể khá trực tiếp của ba chức năng cơ bản: AND, OR và NOT. Tuy nhiên, cổng Exclusive-OR là một thứ khá khác biệt.

Cổng Exclusive-OR xuất ra mức logic ”cao” (1) nếu các đầu vào ở các mức logic *khác nhau*, hoặc 0 và 1 hoặc 1 và 0. Ngược lại, chúng xuất ra mức logic ”thấp” (0) nếu các đầu vào ở *cùng* mức logic. Cổng Exclusive-OR (đôi khi gọi là XOR) có cả ký hiệu lẫn khuôn mẫu bảng chân trị độc đáo:

![](images/p067_1.png)

Có những mạch tương đương cho cổng Exclusive-OR được tạo từ các cổng AND, OR và NOT, giống như đã có cho NAND, NOR và các cổng đầu vào âm (negative-input). Một cách khá trực tiếp để mô phỏng cổng Exclusive-OR là bắt đầu với một cổng OR thông thường, rồi thêm các cổng khác để ngăn đầu ra lên ”cao” (1) khi cả hai đầu vào đều ”cao” (1):

![](images/p067_2.png)

Trong mạch này, cổng AND cuối cùng đóng vai trò buffer cho đầu ra của cổng OR bất cứ khi nào đầu ra của cổng NAND ở mức cao, điều xảy ra với ba tổ hợp trạng thái đầu vào đầu tiên (00, 01 và 10). Tuy nhiên, khi cả hai đầu vào đều ”cao” (1), cổng NAND xuất ra mức logic ”thấp” (0), buộc cổng AND cuối cùng tạo ra đầu ra ”thấp” (0).

Một mạch tương đương khác cho cổng Exclusive-OR dùng chiến lược hai cổng AND với các bộ đảo, được bố trí để tạo đầu ra ”cao” (1) cho các điều kiện đầu vào 01 và 10. Sau đó một cổng OR cuối cùng cho phép đầu ra ”cao” của một trong hai cổng AND tạo ra đầu ra ”cao” cuối cùng:

![](images/p068_1.png)

Cổng Exclusive-OR rất hữu ích cho các mạch cần so sánh từng bit (bit-for-bit) hai hay nhiều số nhị phân, và cũng cho phát hiện lỗi (kiểm tra chẵn lẻ (parity check)) và chuyển đổi mã (nhị phân sang Grey và ngược lại).

### 3.4.8 Cổng Exclusive-NOR

Cuối cùng, cổng sau chót cần phân tích là cổng Exclusive-NOR, còn được gọi là cổng XNOR. Nó tương đương với một cổng Exclusive-OR có đầu ra bị đảo. Bảng chân trị của cổng này hoàn toàn ngược với bảng của cổng Exclusive-OR:

![](images/p069_1.png)

Như bảng chân trị cho thấy, mục đích của cổng Exclusive-NOR là xuất ra mức logic ”cao” (1) bất cứ khi nào cả hai đầu vào ở cùng mức logic (hoặc 00 hoặc 11).

- **ÔN TẬP:**
- Quy tắc cho cổng AND: đầu ra ”cao” chỉ khi đầu vào thứ nhất *và* đầu vào thứ hai đều ”cao”.
- Quy tắc cho cổng OR: đầu ra ”cao” nếu đầu vào A *hoặc* đầu vào B ”cao”.
- Quy tắc cho cổng NAND: đầu ra *không* ”cao” nếu cả đầu vào thứ nhất *và* đầu vào thứ hai đều ”cao”.
- Quy tắc cho cổng NOR: đầu ra *không* ”cao” nếu đầu vào thứ nhất *hoặc* đầu vào thứ hai ”cao”.
- Cổng Negative-AND hoạt động như một cổng NOR.
- Cổng Negative-OR hoạt động như một cổng NAND.
- Quy tắc cho cổng Exclusive-OR: đầu ra ”cao” nếu các mức logic đầu vào *khác nhau*.
- Quy tắc cho cổng Exclusive-NOR: đầu ra ”cao” nếu các mức logic đầu vào *giống nhau*.

## 3.5 Cổng NAND và AND TTL

Giả sử ta sửa mạch bộ đảo open-collector cơ bản, thêm một đầu vào thứ hai giống hệt đầu vào thứ nhất:

![](images/p070_1.png)

Sơ đồ mạch này minh hoạ một mạch thực, nhưng nó không được gọi là ”bộ đảo hai đầu vào” (”two-input inverter”). Qua phân tích, ta sẽ khám phá chức năng logic của mạch này là gì và theo đó nên gọi nó là gì.

Cũng như trong trường hợp bộ đảo và buffer, cụm diode ”lái” được đánh dấu ”Q<sub>1</sub>” thực ra được tạo thành như một transistor, dù nó không được dùng để khuếch đại. Tiếc là một cấu trúc transistor NPN đơn giản không đủ để mô phỏng *ba* tiếp giáp PN cần có trong mạng diode này, nên cần một transistor (và ký hiệu) khác. Transistor này có một collector, một base và *hai* emitter, và trong mạch nó trông như thế này:

![](images/p070_2.png)

Trong mạch một đầu vào (single-input) (bộ đảo), nối đầu vào xuống đất làm đầu ra nhận trạng thái ”cao” (1). Trong trường hợp cấu hình đầu ra open-collector, trạng thái ”cao” này đơn giản là ”để hở”. Để đầu vào hở (hoặc nối tới V<sub>cc</sub>) làm đầu ra bị nối xuống đất, tức trạng thái ”thấp” hay 0. Như vậy, 1 vào cho 0 ra, và ngược lại.

Vì mạch này rất giống mạch bộ đảo đơn giản, chỉ khác là có thêm đầu vào thứ hai được nối theo cùng cách vào base của transistor Q<sub>2</sub>, ta có thể nói rằng mỗi đầu vào sẽ có cùng tác động lên đầu ra. Cụ thể, nếu một trong hai đầu vào được nối đất, transistor Q<sub>2</sub> sẽ bị buộc vào trạng thái ngắt, nhờ đó tắt Q<sub>3</sub> và để hở đầu ra (đầu ra lên ”cao”). Loạt hình minh hoạ sau đây cho thấy điều này với ba trạng thái đầu vào (00, 01 và 10):

![](images/p071_1.png)

![](images/p072_1.png)

Trong bất kỳ trường hợp nào có một đầu vào nối đất (”thấp”), đầu ra chắc chắn để hở (”cao”). Ngược lại, lần duy nhất đầu ra xuống ”thấp” là khi transistor Q<sub>3</sub> bật, nghĩa là transistor Q<sub>2</sub> phải bật (bão hoà), nghĩa là không đầu vào nào được rẽ dòng điện của R<sub>1</sub> ra khỏi base của Q<sub>2</sub>. Điều kiện duy nhất thoả mãn yêu cầu này là khi cả hai đầu vào đều ”cao” (1):

![](images/p072_2.png)

Thu thập và lập bảng các kết quả này thành bảng chân trị, ta thấy khuôn mẫu khớp với khuôn mẫu của cổng NAND:

![](images/p073_1.png)

Trong mục trước về cổng NAND, loại cổng này được tạo ra bằng cách lấy một cổng AND và tăng độ phức tạp bằng cách thêm một bộ đảo (cổng NOT) vào đầu ra. Tuy nhiên, khi xem xét mạch này, ta thấy chức năng NAND thực ra là chế độ hoạt động đơn giản nhất, tự nhiên nhất của thiết kế TTL này. Để tạo chức năng AND bằng mạch TTL, ta cần *tăng* độ phức tạp của mạch này bằng cách thêm một tầng đảo vào đầu ra, giống như ta đã phải thêm một tầng transistor vào mạch bộ đảo TTL để biến nó thành buffer:

![](images/p073_2.png)

Bảng chân trị và mạch cổng tương đương (một cổng NAND có đầu ra bị đảo (inverted-output)) được trình bày ở đây:

![](images/p074_1.png)

Tất nhiên, cả mạch cổng NAND lẫn AND đều có thể được thiết kế với tầng đầu ra totem-pole thay vì open-collector. Tôi chọn trình bày các phiên bản open-collector cho đơn giản.

- **ÔN TẬP:**
- Một cổng NAND TTL có thể được tạo bằng cách lấy một mạch bộ đảo TTL và thêm một đầu vào khác.
- Một cổng AND có thể được tạo bằng cách thêm một tầng đảo vào đầu ra của mạch cổng NAND.

## 3.6 Cổng NOR và OR TTL

Hãy xem xét mạch TTL sau và phân tích hoạt động của nó:

![](images/p075_1.png)

Cả hai transistor Q<sub>1</sub> và Q<sub>2</sub> đều được bố trí theo cùng cách mà ta đã thấy với transistor Q<sub>1</sub> trong mọi mạch TTL khác. Thay vì hoạt động như bộ khuếch đại, Q<sub>1</sub> và Q<sub>2</sub> đều được dùng như các mạng ”lái” hai diode (two-diode). Ta có thể thay Q<sub>1</sub> và Q<sub>2</sub> bằng các bộ diode để dễ minh hoạ:

![](images/p075_2.png)

Nếu đầu vào A để hở (hoặc nối tới V<sub>cc</sub>), dòng điện sẽ đi qua base của transistor Q<sub>3</sub>, làm nó bão hoà. Nếu đầu vào A nối đất, dòng điện đó bị rẽ khỏi base của Q<sub>3</sub> qua diode lái bên trái của ”Q<sub>1</sub>”, nhờ đó buộc Q<sub>3</sub> vào trạng thái ngắt. Điều tương tự cũng đúng với đầu vào B và transistor Q<sub>4</sub>: mức logic của đầu vào B quyết định sự dẫn của Q<sub>4</sub>: hoặc bão hoà hoặc ngắt.

Hãy để ý cách transistor Q<sub>3</sub> và Q<sub>4</sub> được mắc song song ở cực collector và emitter. Về bản chất, hai transistor này hoạt động như các switch mắc song song, cho dòng điện qua resistor R<sub>3</sub> và R<sub>4</sub> theo mức logic của đầu vào A và B. Nếu *bất kỳ* đầu vào nào ở mức ”cao” (1), thì ít nhất một trong hai transistor (Q<sub>3</sub> và/hoặc Q<sub>4</sub>) sẽ bão hoà, cho dòng điện qua resistor R<sub>3</sub> và R<sub>4</sub>, và bật transistor đầu ra cuối cùng Q<sub>5</sub> để xuất ra mức logic ”thấp” (0). Cách duy nhất để đầu ra của mạch này có thể nhận trạng thái ”cao” (1) là khi *cả hai* Q<sub>3</sub> và Q<sub>4</sub> đều ngắt, nghĩa là *cả hai* đầu vào phải được nối đất, tức ”thấp” (0).

Vậy bảng chân trị của mạch này tương đương với bảng của cổng NOR:

![](images/p076_1.png)

Để biến mạch cổng NOR này thành cổng OR, ta sẽ phải đảo mức logic đầu ra bằng một tầng transistor khác, giống như đã làm với ví dụ cổng NAND sang AND (NAND-to-AND):

![](images/p076_2.png)

Bảng chân trị và mạch cổng tương đương (một cổng NOR có đầu ra bị đảo (inverted-output)) được trình bày ở đây:

![](images/p077_1.png)

Tất nhiên, tầng đầu ra totem-pole cũng có thể dùng trong cả mạch logic TTL NOR lẫn OR.

- **ÔN TẬP:**
- Một cổng OR có thể được tạo bằng cách thêm một tầng đảo vào đầu ra của mạch cổng NOR.

## 3.7 Mạch cổng CMOS

Cho đến lúc này, phần phân tích mạch logic transistor của ta mới giới hạn ở khuôn mẫu thiết kế *TTL*, trong đó dùng transistor lưỡng cực, và giữ chiến lược chung là đầu vào để hở tương đương với đầu vào ”cao” (nối tới V<sub>cc</sub>) – và tương ứng là cho phép dùng tầng đầu ra ”open-collector”. Tuy nhiên, đây không phải cách duy nhất để xây dựng cổng logic.

Transistor hiệu ứng trường (Field-effect), đặc biệt là loại cổng cách điện (insulated-gate), có thể được dùng trong thiết kế mạch cổng. Là linh kiện điều khiển bằng điện áp (voltage-controlled) thay vì điều khiển bằng dòng điện (current-controlled), IGFET thường cho phép thiết kế mạch rất đơn giản. Chẳng hạn, hãy xem mạch bộ đảo sau, được xây dựng bằng IGFET kênh P và kênh N (N-channel):

![](images/p078_1.png)

Hãy để ý nhãn ”V<sub>dd</sub>” ở cực dương của nguồn cấp điện. Nhãn này theo cùng quy ước như ”V<sub>cc</sub>” trong mạch TTL: nó là ký hiệu cho điện áp không đổi đặt vào drain của một transistor hiệu ứng trường, so với đất.

Hãy nối mạch cổng này với một nguồn power và một switch đầu vào, rồi xem xét hoạt động của nó. Xin lưu ý rằng các transistor IGFET này thuộc loại E (E-type), tức chế độ tăng cường (Enhancement-mode), nên là linh kiện *thường tắt* (*normally-off*). Cần đặt một điện áp đúng cực tính giữa gate và drain (thực ra là giữa gate và substrate) để phân cực cho chúng *bật*.

![](images/p078_2.png)

Transistor phía trên là IGFET kênh P (P-channel). Khi kênh (substrate) được làm dương hơn gate (gate âm so với substrate), kênh được tăng cường và dòng điện được phép chạy giữa source và drain. Vì vậy, trong hình minh hoạ trên, transistor phía trên được bật.

Transistor phía dưới, có điện áp bằng không giữa gate và substrate (source), ở chế độ bình thường của nó: *tắt*. Như vậy, tác động của hai transistor này là làm cho đầu ra của mạch cổng có kết nối chắc chắn tới V<sub>dd</sub> và kết nối điện trở rất cao xuống đất. Điều này làm đầu ra ”cao” (1) khi đầu vào ở trạng thái ”thấp” (0).

Tiếp theo, ta sẽ gạt switch đầu vào sang vị trí kia và xem điều gì xảy ra:

![](images/p079_1.png)

Lúc này transistor phía dưới (kênh N (N-channel)) bão hoà vì nó có đủ điện áp đúng cực tính đặt giữa gate và substrate (kênh) để bật nó (dương ở gate, âm ở kênh). Transistor phía trên, có điện áp bằng không đặt giữa gate và substrate, ở chế độ bình thường của nó: *tắt*. Như vậy, đầu ra của mạch cổng này bây giờ ”thấp” (0). Rõ ràng, mạch này thể hiện hành vi của một bộ đảo, hay cổng NOT.

Dùng transistor hiệu ứng trường (field-effect) thay vì transistor lưỡng cực đã đơn giản hoá rất nhiều thiết kế của cổng đảo. Lưu ý rằng đầu ra của cổng này không bao giờ để hở như trường hợp mạch TTL đơn giản nhất: nó có cấu hình ”totem-pole” tự nhiên, có khả năng vừa cấp vừa hút dòng tải. Điểm mấu chốt cho thiết kế tinh tế của mạch cổng này là việc dùng *bù nhau* (*complementary*) cả IGFET kênh P lẫn kênh N (N-channel). Vì IGFET thường được biết đến nhiều hơn với tên MOSFET (**M**etal-**O**xide-**S**emiconductor **F**ield **E**ffect **T**ransistor, transistor hiệu ứng trường kim loại-oxit-bán dẫn), và mạch này dùng cả transistor kênh P lẫn kênh N (N-channel) cùng nhau, nên các mạch cổng như thế này được xếp chung vào loại *CMOS*: **C**omplementary **M**etal **O**xide **S**emiconductor (kim loại-oxit-bán dẫn bù).

Mạch CMOS không bị ảnh hưởng bởi tính phi tuyến vốn có của transistor hiệu ứng trường (field-effect), vì là mạch digital, transistor của chúng luôn hoạt động ở chế độ *bão hoà* hoặc *ngắt* và không bao giờ ở chế độ *tích cực*. Tuy nhiên, đầu vào của chúng nhạy với điện áp cao sinh ra từ các nguồn tĩnh điện, và thậm chí có thể bị kích về trạng thái ”cao” (1) hoặc ”thấp” (0) bởi các nguồn điện áp ngẫu nhiên nếu để hở. Vì lý do này, không nên để đầu vào cổng logic CMOS hở trong bất kỳ hoàn cảnh nào. Xin lưu ý rằng điều này rất khác với hành vi của cổng TTL, nơi một đầu vào để hở được diễn giải an toàn là mức logic ”cao” (1).

Điều này có thể gây ra vấn đề nếu đầu vào của một cổng logic CMOS được điều khiển bởi một switch một ngả (single-throw), trong đó một trạng thái nối đầu vào chắc chắn tới V<sub>dd</sub> hoặc đất và trạng thái kia để đầu vào hở (không nối với gì cả):

![](images/p080_1.png)

Ngoài ra, vấn đề này cũng nảy sinh nếu đầu vào cổng CMOS được điều khiển bởi một cổng TTL *open-collector*. Vì đầu ra của cổng TTL như vậy để hở khi lên ”cao” (1), đầu vào cổng CMOS sẽ bị để ở trạng thái không xác định:

![](images/p080_2.png)

May thay, có một giải pháp dễ dàng cho tình thế khó xử này, một giải pháp được dùng thường xuyên trong mạch logic CMOS. Bất cứ khi nào một switch một ngả (single-throw) (hay bất kỳ loại đầu ra cổng nào khác không có khả năng *vừa* cấp *vừa* hút dòng điện) được dùng để điều khiển một đầu vào CMOS, có thể dùng một resistor nối tới V<sub>dd</sub> hoặc đất để tạo mức logic ổn định cho trạng thái mà đầu ra của thiết bị điều khiển để hở. Giá trị của resistor này không quan trọng: 10 kΩ thường là đủ. Khi được dùng để tạo mức logic ”cao” (1) trong trường hợp nguồn tín hiệu để hở, resistor này được gọi là *resistor pullup* (*pullup resistor*):

![](images/p081_1.png)

Khi một resistor như vậy được dùng để tạo mức logic ”thấp” (0) trong trường hợp nguồn tín hiệu để hở, nó được gọi là *resistor pulldown* (*pulldown resistor*). Một lần nữa, giá trị của resistor pulldown không quan trọng:

![](images/p081_2.png)

Vì đầu ra TTL open-collector luôn hút, không bao giờ cấp, dòng điện, nên cần có resistor pull*up* khi giao tiếp một đầu ra như vậy với đầu vào cổng CMOS:

![](images/p081_3.png)

Mặc dù các cổng CMOS dùng trong các ví dụ trên đều là bộ đảo (một đầu vào (single-input)), cùng nguyên lý resistor pullup và pulldown cũng áp dụng cho cổng CMOS nhiều đầu vào (multiple-input). Tất nhiên, mỗi đầu vào cổng sẽ cần một resistor pullup hoặc pulldown riêng:

![](images/p082_1.png)

Điều này đưa ta đến câu hỏi tiếp theo: làm sao thiết kế các cổng CMOS nhiều đầu vào (multiple-input) như AND, NAND, OR và NOR? Không có gì ngạc nhiên, (các) câu trả lời cho câu hỏi này cho thấy một thiết kế đơn giản, giống như sự đơn giản của bộ đảo CMOS so với mạch TTL tương đương.

Ví dụ, đây là sơ đồ mạch của một cổng NAND CMOS:

![](images/p082_2.png)

Hãy để ý cách transistor Q<sub>1</sub> và Q<sub>3</sub> giống cặp bù mắc nối tiếp (series-connected) trong mạch bộ đảo. Cả hai được điều khiển bởi cùng một tín hiệu đầu vào (đầu vào A), transistor phía trên tắt và transistor phía dưới bật khi đầu vào ”cao” (1), và ngược lại. Hãy để ý thêm cách transistor Q<sub>2</sub> và Q<sub>4</sub> được điều khiển tương tự bởi cùng một tín hiệu đầu vào (đầu vào B), và chúng cũng sẽ thể hiện cùng hành vi bật/tắt với cùng mức logic đầu vào. Các transistor phía trên của cả hai cặp (Q<sub>1</sub> và Q<sub>2</sub>) có cực source và drain mắc song song, trong khi các transistor phía dưới (Q<sub>3</sub> và Q<sub>4</sub>) mắc nối tiếp (series-connected). Điều này có nghĩa là đầu ra sẽ lên ”cao” (1) nếu *một trong hai* transistor phía trên bão hoà, và sẽ xuống ”thấp” (0) chỉ khi *cả hai* transistor phía dưới bão hoà. Loạt hình minh hoạ sau đây cho thấy hành vi của cổng NAND này với cả bốn khả năng mức logic đầu vào (00, 01, 10 và 11):

![](images/p083_1.png)

![](images/p084_1.png)

Cũng như cổng NAND TTL, mạch cổng NAND CMOS có thể được dùng làm điểm khởi đầu để tạo cổng AND. Tất cả những gì cần thêm là một tầng transistor nữa để đảo tín hiệu đầu ra:

![](images/p084_2.png)

Một mạch cổng NOR CMOS dùng bốn MOSFET giống như cổng NAND, chỉ khác là các transistor được bố trí khác đi. Thay vì hai transistor *cấp* dòng (phía trên) mắc song song nối tới V<sub>dd</sub> và hai transistor *hút* dòng (phía dưới) mắc nối tiếp (series-connected) nối xuống đất, cổng NOR dùng hai transistor cấp dòng mắc nối tiếp (series-connected) và hai transistor hút dòng mắc song song (parallel-connected) như thế này:

![](images/p085_1.png)

Cũng như với cổng NAND, transistor Q<sub>1</sub> và Q<sub>3</sub> làm việc như một cặp bù, transistor Q<sub>2</sub> và Q<sub>4</sub> cũng vậy. Mỗi cặp được điều khiển bởi một tín hiệu đầu vào duy nhất. Nếu đầu vào A *hoặc* đầu vào B ”cao” (1), ít nhất một trong các transistor phía dưới (Q<sub>3</sub> hoặc Q<sub>4</sub>) sẽ bão hoà, nhờ đó làm đầu ra ”thấp” (0). Chỉ trong trường hợp *cả hai* đầu vào đều ”thấp” (0) thì cả hai transistor phía dưới mới ở chế độ ngắt và cả hai transistor phía trên mới bão hoà, là điều kiện cần để đầu ra lên ”cao” (1). Tất nhiên, hành vi này định nghĩa chức năng logic NOR.

Chức năng OR có thể được xây dựng từ cổng NOR cơ bản bằng cách thêm một tầng đảo ở đầu ra:

![](images/p086_1.png)

Vì có vẻ như bất kỳ cổng nào xây dựng được bằng công nghệ TTL cũng đều có thể được tái tạo bằng CMOS, tại sao hai ”họ” thiết kế logic này vẫn cùng tồn tại? Câu trả lời là cả TTL lẫn CMOS đều có những ưu điểm riêng.

Đứng đầu danh sách so sánh giữa TTL và CMOS là vấn đề tiêu thụ power. Trong thước đo hiệu năng này, CMOS là kẻ chiến thắng không có đối thủ. Vì các cặp MOSFET bù kênh P và kênh N (N-channel) của một mạch cổng CMOS (về lý tưởng) không bao giờ dẫn cùng lúc, nên mạch lấy rất ít hoặc không lấy dòng điện nào từ nguồn cấp điện V<sub>dd</sub>, ngoại trừ dòng điện cần thiết để cấp dòng cho tải. Ngược lại, TTL không thể hoạt động nếu không luôn lấy một lượng dòng điện nào đó, do yêu cầu phân cực của các transistor lưỡng cực tạo nên nó.

Tuy nhiên, ưu điểm này có một điều cần lưu ý. Trong khi power tiêu tán của cổng TTL khá ổn định bất kể (các) trạng thái hoạt động của nó, cổng CMOS tiêu tán nhiều power hơn khi tần số của (các) tín hiệu đầu vào tăng lên. Nếu một cổng CMOS hoạt động ở điều kiện tĩnh (không thay đổi), nó tiêu tán power bằng không (về lý tưởng). Tuy nhiên, mạch cổng CMOS lấy dòng điện quá độ trong mỗi lần chuyển trạng thái đầu ra từ ”thấp” lên ”cao” và ngược lại. Vì vậy, cổng CMOS chuyển chế độ càng thường xuyên thì càng thường xuyên lấy dòng điện từ nguồn V<sub>dd</sub>, do đó power tiêu tán càng lớn ở tần số càng cao.

Cổng CMOS cũng lấy dòng điện từ đầu ra cổng điều khiển ít hơn nhiều so với cổng TTL vì MOSFET là linh kiện điều khiển bằng điện áp (voltage-controlled), không phải điều khiển bằng dòng điện (current-controlled). Điều này có nghĩa là một cổng có thể điều khiển nhiều đầu vào CMOS hơn nhiều so với đầu vào TTL. Thước đo số đầu vào cổng mà một đầu ra cổng duy nhất có thể điều khiển được gọi là *fanout* (hệ số tải ra).

Một ưu điểm khác mà thiết kế cổng CMOS có được so với TTL là dải điện áp nguồn cấp cho phép rộng hơn nhiều. Trong khi cổng TTL bị giới hạn ở điện áp nguồn cấp (V<sub>cc</sub>) từ 4.75 đến 5.25 volt, cổng CMOS thường có thể hoạt động ở bất kỳ điện áp nào từ 3 đến 15 volt! Lý do đằng sau sự chênh lệch điện áp nguồn cấp này là yêu cầu phân cực tương ứng của MOSFET so với transistor lưỡng cực tiếp giáp. MOSFET được điều khiển hoàn toàn bằng điện áp gate (so với substrate), trong khi BJT là linh kiện *điều khiển bằng dòng điện* (*current-controlled*). Điện trở trong mạch cổng TTL được tính toán chính xác cho dòng phân cực phù hợp với giả định nguồn cấp ổn áp 5 volt. Bất kỳ biến động đáng kể nào của điện áp nguồn cấp đó đều sẽ làm dòng phân cực transistor sai, từ đó dẫn đến hoạt động không tin cậy (không đoán trước được). Tác động duy nhất mà biến động điện áp nguồn cấp gây ra cho cổng CMOS là định nghĩa điện áp của trạng thái ”cao” (1). Với một cổng CMOS hoạt động ở điện áp nguồn cấp (V<sub>dd</sub>) 15 volt, tín hiệu đầu vào phải gần 15 volt mới được coi là ”cao” (1). Ngưỡng điện áp cho tín hiệu ”thấp” (0) vẫn như cũ: gần 0 volt.

Một nhược điểm rõ ràng của CMOS là tốc độ chậm so với TTL. Điện dung đầu vào của cổng CMOS lớn hơn rất, rất nhiều so với cổng TTL tương đương – do dùng MOSFET thay vì BJT – nên cổng CMOS sẽ phản ứng với một chuyển đổi tín hiệu (từ thấp lên cao (low-to-high) hoặc ngược lại) chậm hơn cổng TTL, khi mọi yếu tố khác như nhau. Hằng số thời gian RC tạo bởi điện trở trong mạch và điện dung đầu vào của cổng có xu hướng cản trở thời gian lên và xuống (rise- and fall-times) nhanh của một mức logic digital, nhờ đó làm giảm hiệu năng ở tần số cao (high-frequency).

Một chiến lược để giảm thiểu nhược điểm vốn có này của mạch cổng CMOS là ”đệm” (”buffer”) tín hiệu đầu ra bằng các tầng transistor bổ sung, để tăng độ lợi điện áp tổng thể của linh kiện. Điều này tạo ra điện áp đầu ra chuyển đổi nhanh hơn (faster-transitioning) (từ cao xuống thấp (high-to-low) hoặc từ thấp lên cao (low-to-high)) với một điện áp đầu vào thay đổi chậm từ trạng thái logic này sang trạng thái khác. Hãy xét ví dụ sau, một cổng NOR ”không đệm” (”unbuffered”) so với một cổng NOR ”có đệm” (”buffered”), hay *dòng B* (*B-series*):

![](images/p088_1.png)

Về bản chất, cải tiến thiết kế dòng B (B-series) thêm hai bộ đảo vào đầu ra của một mạch NOR đơn giản. Điều này không có tác dụng gì về mặt logic digital, vì hai bộ đảo mắc nối tầng đơn giản triệt tiêu nhau:

![](images/p089_1.png)

Tuy nhiên, việc thêm các tầng đảo này vào mạch có tác dụng làm tăng độ lợi điện áp tổng thể, làm cho đầu ra nhạy hơn với thay đổi trạng thái đầu vào, giúp khắc phục sự chậm chạp vốn có do điện dung đầu vào của cổng CMOS gây ra.

- **ÔN TẬP:**
- Cổng logic CMOS được làm từ transistor IGFET (MOSFET) thay vì transistor lưỡng cực tiếp giáp.
- Đầu vào cổng CMOS nhạy với tĩnh điện. Chúng có thể bị hỏng bởi điện áp cao, và có thể nhận mức logic bất kỳ nếu để hở.
- Các resistor *pullup* và *pulldown* được dùng để ngăn đầu vào cổng CMOS bị để hở khi được điều khiển bởi một nguồn tín hiệu chỉ có khả năng cấp hoặc hút dòng điện.
- Cổng CMOS tiêu tán power ít hơn nhiều so với cổng TTL tương đương, nhưng power tiêu tán của chúng tăng theo tần số tín hiệu, trong khi power tiêu tán của cổng TTL xấp xỉ không đổi trong một dải điều kiện hoạt động rộng.
- Đầu vào cổng CMOS lấy dòng điện ít hơn nhiều so với đầu vào TTL, vì MOSFET là linh kiện điều khiển bằng điện áp (voltage-controlled), không phải điều khiển bằng dòng điện (current-controlled).
- Cổng CMOS có thể hoạt động với dải điện áp nguồn cấp rộng hơn nhiều so với TTL: thường từ 3 đến 15 volt so với 4.75 đến 5.25 volt của TTL.
- Cổng CMOS thường có tần số hoạt động tối đa thấp hơn nhiều so với cổng TTL do điện dung đầu vào gây ra bởi gate của MOSFET.
- Cổng CMOS *dòng B* (*B-series*) có đầu ra ”có đệm” để tăng độ lợi điện áp từ đầu vào tới đầu ra, giúp đầu ra phản ứng nhanh hơn với thay đổi tín hiệu đầu vào. Điều này giúp khắc phục sự chậm chạp vốn có của cổng CMOS do điện dung đầu vào của MOSFET và hằng số thời gian RC mà nó sinh ra.

## 3.8 Cổng có đầu ra đặc biệt (Special-output gates)

Đôi khi ta muốn có một cổng logic cung cấp cả đầu ra đảo lẫn không đảo (non-inverted). Ví dụ, một cổng một đầu vào (single-input) vừa là buffer vừa là bộ đảo, với một đầu ra riêng cho mỗi chức năng. Hoặc một cổng hai đầu vào (two-input) cung cấp cả chức năng AND lẫn NAND trong một mạch duy nhất. Những cổng như vậy có tồn tại và được gọi là cổng *đầu ra bù* (*complementary output*).

Ký hiệu chung cho một cổng như vậy là hình cổng cơ bản với một vạch và hai đường ra nhô ra từ đó. Một loạt ký hiệu cổng bù được trình bày trong hình minh hoạ sau:

![](images/p090_1.png)

Cổng bù đặc biệt hữu ích trong các mạch ”chật chội”, nơi có thể không đủ chỗ để gắn thêm các chip mạch tích hợp cần thiết để cung cấp cả đầu ra đảo lẫn không đảo bằng cổng chuẩn và bộ đảo bổ sung. Chúng cũng hữu ích trong các ứng dụng cần đầu ra bù từ một cổng, nhưng việc thêm một bộ đảo sẽ gây ra độ trễ thời gian không mong muốn ở đầu ra đảo so với đầu ra không đảo. Mạch bên trong của cổng bù được thiết kế sao cho cả đầu ra đảo lẫn không đảo đổi trạng thái gần như chính xác cùng lúc:

![](images/p091_1.png)

Một loại đầu ra cổng đặc biệt khác được gọi là *ba trạng thái* (*tristate*), vì nó có khả năng cung cấp ba chế độ đầu ra khác nhau: hút dòng điện (mức logic ”thấp”), cấp dòng điện (”cao”), và để hở (”high-Z”, hay *trở kháng cao* (*high-impedance*)). Đầu ra ba trạng thái thường gặp như một tính năng tuỳ chọn trên cổng buffer. Những cổng như vậy cần thêm một đầu vào để điều khiển chế độ ”high-Z”, và đầu vào này thường được gọi là *enable* (cho phép).

![](images/p091_2.png)

Khi đầu vào enable được giữ ”cao” (1), buffer hoạt động như một buffer thông thường có tầng đầu ra totem pole: nó có khả năng vừa cấp vừa hút dòng điện. Tuy nhiên, đầu ra sẽ để hở (chuyển sang chế độ ”high-Z”) bất cứ khi nào đầu vào enable bị nối đất (”thấp”), bất kể mức logic của tín hiệu dữ liệu. Nói cách khác, đặt đầu vào enable ở mức ”thấp” (0) thực chất *ngắt kết nối* cổng khỏi bất cứ thứ gì đầu ra của nó được nối tới, để nó không còn có tác động nào nữa.

Buffer ba trạng thái được đánh dấu trong sơ đồ mạch bằng một ký tự tam giác bên trong ký hiệu cổng như thế này:

![](images/p092_1.png)

Buffer ba trạng thái cũng được chế tạo với đầu vào enable đảo. Một cổng như vậy hoạt động bình thường khi đầu vào enable ”thấp” (0) và chuyển sang chế độ đầu ra high-Z khi đầu vào enable ”cao” (1):

![](images/p092_2.png)

Một loại cổng đặc biệt được gọi là *switch song hướng* (*bilateral switch*) dùng transistor MOSFET điều khiển bằng gate (gate-controlled) hoạt động như các switch bật/tắt để chuyển mạch tín hiệu điện, analog hoặc digital. Điện trở khi ”bật” của một switch như vậy nằm trong khoảng vài trăm ohm, còn điện trở khi ”tắt” nằm trong khoảng vài trăm *mega-*ohm.

Switch song hướng xuất hiện trong sơ đồ mạch dưới dạng switch SPST (Single-Pole, Single-Throw, một cực một ngả) bên trong các hộp chữ nhật, với một đầu điều khiển ở một cạnh dài của hộp:

![](images/p093_1.png)

Có lẽ tốt nhất nên hình dung switch song hướng như một phiên bản bán dẫn (solid-state) của relay cơ điện: một tiếp điểm switch được tác động bằng tín hiệu (signal-actuated), có thể dùng để dẫn hầu như bất kỳ loại tín hiệu điện nào. Tất nhiên, vì là linh kiện bán dẫn (solid-state), switch song hướng không có đặc tính không mong muốn nào của relay cơ điện, như tiếp điểm ”nảy” (”bouncing”), phóng hồ quang, tốc độ chậm, hay dễ bị ảnh hưởng bởi rung động cơ học. Tuy nhiên, ngược lại, khả năng mang dòng điện (current-carrying) của chúng khá hạn chế. Ngoài ra, tín hiệu được dẫn qua ”tiếp điểm” không được vượt quá điện áp các ”rail” nguồn cấp cho mạch switch song hướng.

Bốn switch song hướng được đóng gói bên trong mạch tích hợp model ”4066” phổ biến:

![](images/p093_2.png)

- **ÔN TẬP:**
- Cổng *bù* (*Complementary*) cung cấp cả tín hiệu đầu ra đảo lẫn không đảo, theo cách để không tín hiệu nào bị trễ so với tín hiệu kia.
- Cổng *ba trạng thái* (*Tristate*) cung cấp ba trạng thái đầu ra khác nhau: cao, thấp và để hở (High-Z). Những cổng như vậy được lệnh chuyển sang chế độ đầu ra trở kháng cao (high-impedance) bởi một đầu vào riêng gọi là *enable*.
- *Switch song hướng* (*Bilateral switches*) là các mạch MOSFET cung cấp chức năng chuyển mạch bật/tắt cho nhiều loại tín hiệu điện (analog và digital), được điều khiển bằng các tín hiệu điện áp mức logic. Về bản chất, chúng là relay bán dẫn (solid-state) có khả năng chịu dòng điện (current-handling) rất thấp.

## 3.9 Tính phổ dụng của cổng

Cổng NAND và NOR có một tính chất đặc biệt: chúng là cổng phổ dụng (universal). Nghĩa là, với đủ số cổng, mỗi loại cổng này đều có thể mô phỏng hoạt động của *bất kỳ* loại cổng nào khác. Ví dụ, có thể xây dựng một mạch thể hiện chức năng OR bằng ba cổng NAND nối với nhau. Khả năng một loại cổng duy nhất có thể mô phỏng bất kỳ loại cổng nào khác là điều chỉ có ở NAND và NOR. Thực tế, đã có những hệ thống điều khiển digital được thiết kế chỉ dựa trên cổng NAND hoặc chỉ dựa trên cổng NOR, với mọi chức năng logic cần thiết được dẫn xuất từ tập hợp các cổng NAND hoặc NOR nối với nhau.

Để chứng minh tính chất này, mục này sẽ được chia thành các mục con cho thấy cách tạo mọi loại cổng cơ bản chỉ bằng NAND hoặc chỉ bằng NOR.

### 3.9.1 Xây dựng chức năng NOT

![](images/p094_1.png)

Như bạn thấy, có hai cách dùng cổng NAND làm bộ đảo, và hai cách dùng cổng NOR làm bộ đảo. Cách nào cũng được, mặc dù nối các đầu vào TTL với nhau làm tăng lượng dòng tải lên cổng điều khiển. Với cổng CMOS, các đầu vào nối chung làm giảm tốc độ chuyển mạch của cổng do điện dung đầu vào tăng.

Bộ đảo là công cụ cơ bản để biến đổi một loại chức năng logic thành loại khác, nên sẽ có nhiều bộ đảo được vẽ trong các hình minh hoạ tiếp theo. Trong các sơ đồ đó, tôi sẽ chỉ vẽ một cách đảo, là cách đầu vào không dùng của cổng NAND được nối tới +V (V<sub>cc</sub> hoặc V<sub>dd</sub>, tuỳ mạch là TTL hay CMOS) và đầu vào không dùng của cổng NOR được nối xuống đất. Hãy nhớ rằng cách đảo kia (nối cả hai đầu vào NAND hoặc NOR với nhau) cũng hoạt động tốt như vậy xét từ góc độ logic (các số 1 và 0), nhưng không được ưa chuộng xét từ góc độ thực tế vì làm tăng dòng tải với TTL và tăng điện dung đầu vào với CMOS.

### 3.9.2 Xây dựng chức năng ”buffer”

Vì khá dễ dùng cổng NAND và NOR để thực hiện chức năng bộ đảo (NOT), hợp lý là hai tầng cổng như vậy sẽ cho ra chức năng buffer, trong đó đầu ra có cùng trạng thái logic với đầu vào.

![](images/p095_1.png)

### 3.9.3 Xây dựng chức năng AND

Để tạo chức năng AND từ cổng NAND, tất cả những gì cần là một tầng đảo (NOT) ở đầu ra của cổng NAND. Phép đảo thêm này ”triệt tiêu” chữ *N* đầu tiên trong *NAND*, để lại chức năng AND. Cần tốn công hơn một chút để có được cùng chức năng đó từ cổng NOR, nhưng có thể làm được bằng cách đảo (”NOT”) tất cả các đầu vào của một cổng NOR.

![](images/p096_1.png)

### 3.9.4 Xây dựng chức năng NAND

Sẽ thật vô nghĩa nếu chỉ cho bạn cách ”xây dựng” chức năng NAND bằng một cổng NAND, vì chẳng có gì phải làm. Để một cổng NOR thực hiện chức năng NAND, ta phải đảo tất cả các đầu vào của cổng NOR cũng như đầu ra của cổng NOR. Với một cổng hai đầu vào (two-input), việc này cần thêm ba cổng NOR mắc làm bộ đảo.

![](images/p097_1.png)

### 3.9.5 Xây dựng chức năng OR

Đảo đầu ra của một cổng NOR (bằng một cổng NOR khác mắc làm bộ đảo) cho ra chức năng OR. Ngược lại, cổng NAND cần đảo tất cả các đầu vào để mô phỏng chức năng OR, giống như ta đã cần đảo tất cả các đầu vào của cổng NOR để có chức năng AND. Hãy nhớ rằng đảo tất cả các đầu vào của một cổng sẽ đổi chức năng cốt lõi của cổng đó từ AND sang OR (hoặc ngược lại), cộng với một đầu ra bị đảo. Như vậy, với tất cả các đầu vào bị đảo, NAND hoạt động như OR, NOR hoạt động như AND, AND hoạt động như NOR, và OR hoạt động như NAND. Trong đại số Boole, phép biến đổi này được gọi là *Định lý DeMorgan* (*DeMorgan’s Theorem*), được trình bày chi tiết hơn trong một chương sau của cuốn sách này.

![](images/p098_1.png)

### 3.9.6 Xây dựng chức năng NOR

Gần giống như quy trình làm cho một cổng NOR hoạt động như NAND, ta phải đảo tất cả các đầu vào và đầu ra để làm cho một cổng NAND hoạt động như NOR.

![](images/p099_1.png)

- **ÔN TẬP:**
- Cổng NAND và NOR là cổng phổ dụng: nghĩa là chúng có khả năng mô phỏng bất kỳ loại cổng nào, nếu được nối với nhau với số lượng đủ.

## 3.10 Mức điện áp của tín hiệu logic

Mạch cổng logic được thiết kế để nhận vào và xuất ra chỉ hai loại tín hiệu: ”cao” (1) và ”thấp” (0), được biểu diễn bằng một điện áp thay đổi: điện áp nguồn cấp đầy đủ cho trạng thái ”cao” và điện áp bằng không cho trạng thái ”thấp”. Trong một thế giới hoàn hảo, mọi tín hiệu của mạch logic sẽ nằm ở đúng các giới hạn điện áp cực trị này, và không bao giờ lệch khỏi chúng (tức là thấp hơn điện áp đầy đủ cho ”cao”, hoặc cao hơn không cho ”thấp”). Tuy nhiên, trên thực tế, mức điện áp tín hiệu logic hiếm khi đạt được các giới hạn hoàn hảo này do các sụt áp ký sinh trong mạch transistor, nên ta phải hiểu giới hạn mức tín hiệu của mạch cổng khi chúng cố diễn giải các điện áp tín hiệu nằm đâu đó *giữa* điện áp nguồn đầy đủ và không.

Cổng TTL hoạt động với điện áp nguồn cấp danh định 5 volt, +/- 0.25 volt. Lý tưởng thì tín hiệu ”cao” của TTL sẽ đúng 5.00 volt, và tín hiệu ”thấp” của TTL đúng 0.00 volt. Tuy nhiên, mạch cổng TTL thực tế không thể xuất ra các mức điện áp hoàn hảo như vậy, và được thiết kế để chấp nhận các tín hiệu ”cao” và ”thấp” lệch đáng kể so với các giá trị lý tưởng này. Điện áp tín hiệu đầu vào ”chấp nhận được” nằm trong khoảng từ 0 volt đến 0.8 volt cho trạng thái logic ”thấp”, và từ 2 volt đến 5 volt cho trạng thái logic ”cao”. Điện áp tín hiệu đầu ra ”chấp nhận được” (các mức điện áp được nhà sản xuất cổng bảo đảm trong một dải điều kiện tải xác định) nằm trong khoảng từ 0 volt đến 0.5 volt cho trạng thái logic ”thấp”, và từ 2.7 volt đến 5 volt cho trạng thái logic ”cao”:

![](images/p100_1.png)

Nếu một tín hiệu điện áp nằm trong khoảng từ 0.8 volt đến 2 volt được đưa vào đầu vào của một cổng TTL, sẽ không có phản ứng chắc chắn nào từ cổng. Một tín hiệu như vậy được coi là *không xác định*, và không nhà sản xuất cổng logic nào bảo đảm mạch cổng của họ sẽ diễn giải một tín hiệu như vậy thế nào.

Như bạn thấy, khoảng chấp nhận được của mức tín hiệu đầu ra hẹp hơn của mức tín hiệu đầu vào, để bảo đảm rằng bất kỳ cổng TTL nào xuất tín hiệu digital vào đầu vào của một cổng TTL khác cũng sẽ truyền các điện áp mà cổng nhận chấp nhận được. Hiệu số giữa khoảng chấp nhận được ở đầu ra và ở đầu vào được gọi là *lề nhiễu* (*noise margin*) của cổng. Với cổng TTL, lề nhiễu mức thấp (low-level) là hiệu số giữa 0.8 volt và 0.5 volt (0.3 volt), còn lề nhiễu mức cao (high-level) là hiệu số giữa 2.7 volt và 2 volt (0.7 volt). Nói đơn giản, lề nhiễu là lượng điện áp ngẫu nhiên hay điện áp ”nhiễu” đỉnh có thể chồng lên tín hiệu điện áp đầu ra yếu của một cổng trước khi cổng nhận có thể diễn giải sai:

![](images/p100_2.png)

Mạch cổng CMOS có thông số kỹ thuật tín hiệu đầu vào và đầu ra khá khác so với TTL. Với một cổng CMOS hoạt động ở điện áp nguồn cấp 5 volt, điện áp tín hiệu đầu vào chấp nhận được nằm trong khoảng từ 0 volt đến 1.5 volt cho trạng thái logic ”thấp”, và từ 3.5 volt đến 5 volt cho trạng thái logic ”cao”. Điện áp tín hiệu đầu ra ”chấp nhận được” (các mức điện áp được nhà sản xuất cổng bảo đảm trong một dải điều kiện tải xác định) nằm trong khoảng từ 0 volt đến 0.05 volt cho trạng thái logic ”thấp”, và từ 4.95 volt đến 5 volt cho trạng thái logic ”cao”:

![](images/p101_1.png)

Từ các con số này, rõ ràng mạch cổng CMOS có lề nhiễu lớn hơn nhiều so với TTL: 1.45 volt cho cả lề mức thấp (low-level) lẫn mức cao (high-level) của CMOS, so với tối đa 0.7 volt của TTL. Nói cách khác, mạch CMOS có thể chịu được lượng điện áp ”nhiễu” chồng lên đường vào gấp hơn hai lần trước khi xảy ra lỗi diễn giải tín hiệu.

Lề nhiễu CMOS còn rộng hơn nữa khi điện áp hoạt động cao hơn. Không như TTL bị giới hạn ở điện áp nguồn cấp 5 volt, CMOS có thể được cấp nguồn với điện áp cao tới 15 volt (một số mạch CMOS cao tới 18 volt). Dưới đây là các trạng thái ”cao” và ”thấp” chấp nhận được, cho cả đầu vào lẫn đầu ra, của mạch tích hợp CMOS hoạt động lần lượt ở 10 volt và 15 volt:

![](images/p101_2.png)

![](images/p102_1.png)

Lề cho tín hiệu ”cao” và ”thấp” chấp nhận được có thể lớn hơn những gì được trình bày trong các hình minh hoạ trên. Những gì được trình bày thể hiện hiệu năng tín hiệu đầu vào ”trường hợp xấu nhất” (”worst-case”), dựa trên thông số kỹ thuật của nhà sản xuất. Trong thực tế, có thể thấy một mạch cổng chịu được tín hiệu ”cao” có điện áp thấp hơn đáng kể và tín hiệu ”thấp” có điện áp cao hơn đáng kể so với những giá trị nêu ở đây.

Ngược lại, các lề đầu ra cực nhỏ được trình bày – bảo đảm trạng thái đầu ra cho tín hiệu ”cao” và ”thấp” nằm trong phạm vi 0.05 volt so với các ”rail” nguồn cấp – là lạc quan. Các mức điện áp đầu ra ”chắc chắn” như vậy chỉ đúng với điều kiện tải tối thiểu. Nếu cổng đang cấp hoặc hút dòng điện đáng kể cho tải, điện áp đầu ra sẽ không thể duy trì các mức tối ưu này, do điện trở kênh bên trong của các MOSFET đầu ra cuối cùng của cổng.

Trong khoảng ”không xác định” của bất kỳ đầu vào cổng nào, sẽ có một điểm phân ranh giới chia khoảng tín hiệu đầu vào ”thấp” thực tế của cổng với khoảng tín hiệu đầu vào ”cao” thực tế của nó. Nghĩa là, ở đâu đó giữa mức điện áp tín hiệu ”cao” thấp nhất và mức điện áp tín hiệu ”thấp” cao nhất được nhà sản xuất cổng bảo đảm, có một điện áp ngưỡng mà tại đó cổng sẽ *thực sự* chuyển cách diễn giải tín hiệu từ ”thấp” sang ”cao” hoặc ngược lại. Với hầu hết các mạch cổng, điện áp không được quy định này là một điểm duy nhất:

![](images/p103_1.png)

Khi có điện áp ”nhiễu” AC chồng lên tín hiệu đầu vào DC, một điểm ngưỡng duy nhất mà tại đó cổng thay đổi cách diễn giải mức logic sẽ dẫn đến đầu ra thất thường:

![](images/p103_2.png)

Nếu tình huống này trông quen thuộc với bạn, đó là vì bạn còn nhớ một vấn đề tương tự với các mạch op-amp so sánh điện áp (analog). Với một điểm ngưỡng duy nhất mà tại đó đầu vào làm đầu ra chuyển giữa trạng thái ”cao” và ”thấp”, sự có mặt của nhiễu đáng kể sẽ gây ra các thay đổi thất thường ở đầu ra:

![](images/p104_1.png)

Giải pháp cho vấn đề này là đưa một chút *hồi tiếp dương* vào mạch khuếch đại. Với op-amp, việc này được thực hiện bằng cách nối đầu ra vòng ngược về đầu vào không đảo (+) qua một resistor. Trong một mạch cổng, việc này đòi hỏi thiết kế lại mạch bên trong cổng, tạo hồi tiếp bên trong vỏ cổng thay vì qua kết nối bên ngoài. Một cổng được thiết kế như vậy được gọi là *Schmitt trigger*. Schmitt trigger diễn giải điện áp đầu vào thay đổi theo *hai* điện áp ngưỡng: một ngưỡng *đi lên* (*positive-going*) (V<sub>T +</sub>), và một ngưỡng *đi xuống* (*negative-going*) (V<sub>T−</sub> ):

![](images/p104_2.png)

Cổng Schmitt trigger được phân biệt trong sơ đồ mạch bằng ký hiệu ”trễ” (”hysteresis”) nhỏ vẽ bên trong, gợi nhớ đường cong B-H của một vật liệu sắt từ. Hiện tượng trễ do hồi tiếp dương bên trong mạch cổng sinh ra bổ sung thêm một mức miễn nhiễm nhiễu cho hoạt động của cổng. Cổng Schmitt trigger thường được dùng trong các ứng dụng mà dự kiến có nhiễu trên (các) đường tín hiệu đầu vào, và/hoặc nơi một đầu ra thất thường sẽ rất có hại cho hoạt động của hệ thống.

Yêu cầu mức điện áp khác nhau của công nghệ TTL và CMOS gây ra vấn đề khi hai loại cổng được dùng trong cùng một hệ thống. Mặc dù cho cổng CMOS hoạt động với cùng điện áp nguồn cấp 5.00 volt mà cổng TTL yêu cầu là không có vấn đề gì, mức điện áp đầu ra của TTL sẽ không tương thích với yêu cầu điện áp đầu vào của CMOS.

Chẳng hạn, hãy lấy một cổng NAND TTL xuất tín hiệu vào đầu vào của một cổng đảo CMOS. Cả hai cổng được cấp nguồn từ cùng nguồn 5.00 volt (V<sub>cc</sub>). Nếu cổng TTL xuất ra tín hiệu ”thấp” (được bảo đảm nằm giữa 0 volt và 0.5 volt), nó sẽ được đầu vào của cổng CMOS diễn giải đúng là ”thấp” (vì đầu vào đó chờ một điện áp giữa 0 volt và 1.5 volt):

![](images/p105_1.png)

Tuy nhiên, nếu cổng TTL xuất ra tín hiệu ”cao” (được bảo đảm nằm giữa 5 volt và 2.7 volt), nó *có thể không* được đầu vào của cổng CMOS diễn giải đúng là ”cao” (vì đầu vào đó chờ một điện áp giữa 5 volt và *3.5* volt):

![](images/p106_1.png)

Với sự không khớp này, hoàn toàn có thể xảy ra trường hợp cổng TTL xuất ra một tín hiệu ”cao” hợp lệ (hợp lệ theo tiêu chuẩn của TTL) nhưng nằm trong khoảng ”không xác định” của đầu vào CMOS, và có thể bị cổng nhận diễn giải (sai) là ”thấp”. Một cách ”sửa” dễ dàng cho vấn đề này là nâng mức điện áp tín hiệu ”cao” của cổng TTL bằng một resistor pullup:

![](images/p106_2.png)

Tuy nhiên, cần nhiều hơn thế để giao tiếp một đầu ra TTL với một đầu vào CMOS nếu cổng CMOS nhận được cấp nguồn bằng điện áp nguồn cấp lớn hơn:

![](images/p107_1.png)

Tất nhiên, sẽ không có vấn đề gì khi cổng CMOS diễn giải đầu ra ”thấp” của cổng TTL, nhưng tín hiệu ”cao” từ cổng TTL lại là chuyện hoàn toàn khác. Khoảng điện áp đầu ra được bảo đảm từ 2.7 volt đến 5 volt của đầu ra cổng TTL còn cách rất xa khoảng chấp nhận được từ 7 volt đến 10 volt của cổng CMOS cho tín hiệu ”cao”. Tuy nhiên, nếu ta dùng một cổng TTL *open-collector* thay vì cổng có đầu ra totem-pole, một resistor pullup nối tới rail nguồn V<sub>dd</sub> 10 volt sẽ nâng điện áp đầu ra ”cao” của cổng TTL lên bằng điện áp nguồn cấp đầy đủ cấp cho cổng CMOS. Vì cổng open-collector chỉ có thể hút dòng điện, không cấp được dòng điện, mức điện áp trạng thái ”cao” được quyết định hoàn toàn bởi nguồn cấp mà resistor pullup được nối tới, nhờ đó giải quyết gọn gàng vấn đề không khớp:

![](images/p108_1.png)

Nhờ đặc tính điện áp đầu ra tuyệt vời của cổng CMOS, thường không có vấn đề gì khi nối một đầu ra CMOS với một đầu vào TTL. Vấn đề đáng kể duy nhất là dòng tải do các đầu vào TTL tạo ra, vì đầu ra CMOS phải hút dòng điện cho mỗi đầu vào TTL khi ở trạng thái ”thấp”.

Tuy nhiên, khi cổng CMOS đang xét được cấp nguồn bằng một nguồn điện áp vượt quá 5 volt (V<sub>cc</sub>), sẽ nảy sinh vấn đề. Trạng thái đầu ra ”cao” của cổng CMOS, lớn hơn 5 volt, sẽ vượt quá giới hạn đầu vào chấp nhận được của cổng TTL cho tín hiệu ”cao”. Một giải pháp cho vấn đề này là tạo một mạch đảo ”open-collector” bằng một transistor NPN rời, và dùng nó để giao tiếp hai cổng với nhau:

![](images/p108_2.png)

Resistor ”R<sub>pullup</sub>” là tuỳ chọn, vì đầu vào TTL tự động nhận trạng thái ”cao” khi để hở, chính là điều sẽ xảy ra khi đầu ra cổng CMOS ”thấp” và transistor ngắt. Tất nhiên, một hệ quả rất quan trọng của việc triển khai giải pháp này là phép đảo logic do transistor tạo ra: khi cổng CMOS xuất tín hiệu ”thấp”, cổng TTL thấy đầu vào ”cao”; và khi cổng CMOS xuất tín hiệu ”cao”, transistor bão hoà và cổng TTL thấy đầu vào ”thấp”. Chừng nào phép đảo này được tính đến trong sơ đồ logic của hệ thống, mọi thứ sẽ ổn.

## 3.11 Đóng gói cổng dạng DIP

Mạch cổng logic digital được sản xuất dưới dạng mạch tích hợp: mọi transistor và resistor cấu thành được xây dựng trên một miếng vật liệu bán dẫn duy nhất. Kỹ sư, kỹ thuật viên hay người chơi điện tử dùng ít cổng nhiều khả năng sẽ tìm thấy thứ mình cần trong một vỏ DIP (**D**ual **I**nline **P**ackage, vỏ hai hàng chân). Mạch tích hợp vỏ DIP (DIP-enclosed) có số chân chẵn, đặt cách nhau 0.100 inch để tương thích với bố trí bảng mạch chuẩn. Số chân 8, 14, 16, 18 và 24 là phổ biến với các ”chip” DIP.

Mã linh kiện của các vỏ DIP này cho biết loại cổng nào được đóng gói bên trong, và bao nhiêu cổng. Các mã linh kiện này là tiêu chuẩn công nghiệp, nghĩa là một ”74LS02” do Motorola sản xuất sẽ giống hệt về chức năng với một ”74LS02” do Fairchild hay bất kỳ nhà sản xuất nào khác sản xuất. Các mã chữ cái đặt trước mã linh kiện là riêng của nhà sản xuất, và không phải mã tiêu chuẩn công nghiệp (industry-standard). Chẳng hạn, SN74LS02 là bốn cổng NOR TTL hai đầu vào (2-input) do Motorola sản xuất, còn DM74LS02 là chính mạch đó do Fairchild sản xuất.

Mã linh kiện mạch logic bắt đầu bằng ”74” là TTL cấp thương mại (commercial-grade). Nếu mã linh kiện bắt đầu bằng số ”54”, chip là loại cấp quân sự (military-grade): có dải nhiệt độ hoạt động rộng hơn, và thường bền bỉ hơn về mức điện áp nguồn cấp và điện áp tín hiệu cho phép. Các chữ cái ”LS” ngay sau tiền tố 74/54 cho biết mạch ”Low-power Schottky” (Schottky công suất thấp), dùng diode và transistor rào Schottky (Schottky-barrier) ở khắp nơi, để giảm power tiêu tán. Mạch cổng không dùng Schottky (Non-Schottky) tiêu thụ nhiều power hơn, nhưng có thể hoạt động ở tần số cao hơn nhờ thời gian chuyển mạch nhanh hơn.

Một vài vỏ mạch ”DIP” TTL phổ biến hơn được trình bày ở đây để tham khảo:

![](images/p110_1.png)

![](images/p111_1.png)

## 3.12 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jan-Willem Rensman** (2 tháng 5, 2002): Đề xuất đưa Schmitt trigger và hiện tượng trễ của cổng vào chương này.
