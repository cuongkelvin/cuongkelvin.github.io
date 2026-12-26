# Chương 1: LÝ THUYẾT AC CƠ BẢN (BASIC AC THEORY)

## 1.1 Dòng điện xoay chiều (AC) là gì?

Phần lớn người học về điện bắt đầu bằng thứ được gọi là *direct current* (DC, dòng điện một chiều), tức là điện chạy theo một chiều không đổi, và/hoặc có điện áp với cực tính không đổi. DC là loại điện do pin tạo ra (với cực dương và cực âm xác định), hoặc là loại điện tích sinh ra khi cọ xát một số loại vật liệu vào nhau.

Dù DC hữu ích và dễ hiểu đến đâu, nó không phải là “loại” điện duy nhất đang được dùng. Một số nguồn điện (đáng chú ý nhất là máy phát điện-cơ quay (electro-mechanical)) tự nhiên tạo ra điện áp đổi cực tính, đảo dương và âm theo thời gian. Dù là điện áp đổi cực tính hay dòng điện đổi chiều qua lại, “loại” điện này được gọi là Alternating Current (AC, dòng điện xoay chiều): Hình 1.1

Trong khi ký hiệu pin quen thuộc được dùng làm ký hiệu chung cho mọi nguồn điện áp DC, hình tròn có đường lượn sóng bên trong là ký hiệu chung cho mọi nguồn điện áp AC.

Người ta có thể thắc mắc tại sao lại phải bận tâm tới một thứ như AC. Đúng là trong một số trường hợp AC không có lợi thế thực tế nào so với DC. Trong các ứng dụng dùng điện để tiêu tán năng lượng dưới dạng nhiệt, cực tính hay chiều của dòng điện không quan trọng, miễn là có đủ điện áp và dòng điện tới load để tạo ra lượng nhiệt mong muốn (power tiêu tán). Tuy nhiên, với AC ta có thể chế tạo máy phát điện, motor và hệ thống phân phối

![](images/p011_1.png)

Hình 1.1: Dòng điện một chiều so với dòng điện xoay chiều

power hiệu quả hơn nhiều so với DC, và vì thế ta thấy AC được dùng chủ yếu trên khắp thế giới trong các ứng dụng công suất cao (high power). Để giải thích chi tiết vì sao lại như vậy, cần một chút kiến thức nền về AC.

Nếu chế tạo một cỗ máy quay một từ trường quanh một bộ cuộn dây đứng yên khi trục quay, điện áp AC sẽ được tạo ra trên các cuộn dây khi trục đó quay, theo Định luật Faraday về cảm ứng điện từ. Đây là nguyên lý hoạt động cơ bản của máy phát AC, còn gọi là *alternator* (máy phát xoay chiều): Hình 1.2

![](images/p011_2.png)

Hình 1.2: Hoạt động của alternator

Hãy để ý cực tính của điện áp trên các cuộn dây đảo ngược như thế nào khi các cực đối nhau của nam châm quay đi ngang qua. Khi nối với một load, cực tính điện áp đảo chiều này sẽ tạo ra dòng điện đảo chiều trong mạch. Trục của alternator quay càng nhanh thì nam châm quay càng nhanh, dẫn tới điện áp và dòng điện xoay chiều đổi chiều thường xuyên hơn trong một khoảng thời gian cho trước.

Dù máy phát DC hoạt động dựa trên cùng nguyên lý chung về cảm ứng điện từ, cấu tạo của chúng không đơn giản bằng các máy phát AC tương ứng. Với máy phát DC, cuộn dây được gắn trên trục, ở vị trí của nam châm trong alternator AC, và các kết nối điện tới cuộn dây đang quay này được thực hiện qua các “chổi than” (brushes) đứng yên tì vào các thanh đồng trên trục quay. Tất cả những thứ này là cần thiết để chuyển mạch cực tính đầu ra thay đổi của cuộn dây ra mạch ngoài, sao cho mạch ngoài thấy một cực tính không đổi: Hình 1.3

![](images/p012_1.png)

Hình 1.3: Hoạt động của máy phát DC

Máy phát vẽ ở trên sẽ tạo ra hai xung điện áp cho mỗi vòng quay của trục, cả hai xung cùng một chiều (cực tính). Để máy phát DC tạo ra điện áp *không đổi* thay vì các xung điện áp ngắn cứ mỗi 1/2 vòng quay, người ta dùng nhiều bộ cuộn dây tiếp xúc ngắt quãng với chổi than. Sơ đồ vẽ ở trên đơn giản hơn một chút so với thứ ta thấy trong thực tế.

Các vấn đề liên quan tới việc đóng và ngắt tiếp xúc điện với một cuộn dây đang chuyển động hẳn là rõ ràng (phát tia lửa và sinh nhiệt), nhất là khi trục máy phát quay ở tốc độ cao. Nếu không khí quanh máy có chứa hơi dễ cháy hoặc dễ nổ, các vấn đề thực tế của tiếp xúc chổi than phát tia lửa (spark-producing) còn lớn hơn nữa. Máy phát AC (alternator) không cần chổi than và cổ góp (commutator) để hoạt động, nên miễn nhiễm với những vấn đề mà máy phát DC gặp phải.

Lợi thế của AC so với DC về mặt thiết kế máy phát cũng thể hiện ở motor điện. Trong khi motor DC cần dùng chổi than để tiếp xúc điện với các cuộn dây chuyển động, motor AC thì không. Thực tế, thiết kế motor AC và DC rất giống với các máy phát tương ứng (giống hệt nhau, trong phạm vi bài này), trong đó motor AC dựa vào từ trường đảo chiều do dòng điện xoay chiều qua các cuộn dây đứng yên của nó tạo ra để làm nam châm quay trên trục của nó, còn motor DC dựa vào các tiếp xúc chổi than đóng và ngắt kết nối để đảo chiều dòng điện qua cuộn dây quay cứ mỗi 1/2 vòng (180 độ).

Vậy ta biết rằng máy phát AC và motor AC thường đơn giản hơn máy phát DC và motor DC. Sự đơn giản tương đối này chuyển thành độ tin cậy cao hơn và chi phí sản xuất thấp hơn. Nhưng AC còn tốt cho việc gì nữa? Chắc chắn nó phải có ích hơn chỉ là chi tiết thiết kế của máy phát và motor! Đúng vậy. Có một hiệu ứng của điện từ học gọi là *mutual induction* (hỗ cảm), theo đó hai hay nhiều cuộn dây được đặt sao cho từ trường biến thiên do một cuộn tạo ra sẽ cảm ứng một điện áp trong cuộn kia. Nếu có hai cuộn dây hỗ cảm với nhau và ta cấp điện AC cho một cuộn, ta sẽ tạo ra một điện áp AC trong cuộn kia. Khi được dùng như vậy, thiết bị này được gọi là *transformer* (biến áp): Hình 1.4

![](images/p013_1.png)

Hình 1.4: Transformer “biến đổi” điện áp và dòng điện AC.

Ý nghĩa cơ bản của transformer là khả năng tăng hoặc giảm điện áp từ cuộn được cấp điện sang cuộn không được cấp điện. Điện áp AC cảm ứng trong cuộn không được cấp điện (cuộn “thứ cấp”) bằng điện áp AC trên cuộn được cấp điện (cuộn “sơ cấp”) nhân với tỷ số giữa số vòng cuộn thứ cấp và số vòng cuộn sơ cấp. Nếu cuộn thứ cấp đang cấp điện cho một load, dòng điện qua cuộn thứ cấp thì ngược lại: dòng điện cuộn sơ cấp nhân với tỷ số giữa số vòng sơ cấp và số vòng thứ cấp. Mối quan hệ này có một phép tương tự cơ khí rất gần, dùng mô-men xoắn và tốc độ để biểu diễn lần lượt điện áp và dòng điện: Hình 1.5

Nếu đảo ngược tỷ số vòng dây sao cho cuộn sơ cấp có ít vòng hơn cuộn thứ cấp, transformer sẽ “tăng” điện áp từ mức của nguồn lên một mức cao hơn ở load: Hình 1.6

Khả năng tăng hoặc giảm điện áp AC dễ dàng của transformer mang lại cho AC một lợi thế mà DC không sánh được trong lĩnh vực phân phối power, như ở hình 1.7. Khi truyền tải power điện đi xa, sẽ hiệu quả hơn nhiều nếu dùng điện áp đã được tăng lên (stepped-up) và dòng điện đã được giảm xuống (stepped-down) (dây có đường kính nhỏ hơn (smaller-diameter) với tổn hao power do điện trở ít hơn), rồi hạ điện áp xuống và tăng dòng điện trở lại để dùng cho công nghiệp, kinh doanh hay tiêu dùng.

Công nghệ transformer đã làm cho việc phân phối power điện tầm xa (long-range) trở nên khả thi. Nếu không có

![](images/p014_1.png)

Hình 1.5: Bộ bánh răng nhân tốc độ làm giảm mô-men xoắn và tăng tốc độ. Transformer hạ áp (Step-down) làm giảm điện áp và tăng dòng điện.

![](images/p014_2.png)

Hình 1.6: Bộ bánh răng giảm tốc làm tăng mô-men xoắn và giảm tốc độ. Transformer tăng áp (Step-up) làm tăng điện áp và giảm dòng điện.

![](images/p014_3.png)

Hình 1.7: Transformer cho phép truyền tải năng lượng điện ở điện áp cao đi xa một cách hiệu quả.

khả năng tăng và hạ điện áp một cách hiệu quả, việc xây dựng hệ thống power cho bất cứ mục đích gì ngoài dùng ở cự ly gần (close-range) (trong phạm vi tối đa vài dặm) sẽ đắt đến mức không thể chấp nhận (cost-prohibitive).

Dù transformer hữu ích đến đâu, chúng chỉ hoạt động với AC chứ không với DC. Vì hiện tượng hỗ cảm dựa vào từ trường *biến thiên*, mà dòng điện một chiều (DC) chỉ tạo ra được từ trường ổn định, nên transformer đơn giản là không hoạt động với dòng điện một chiều. Tất nhiên, dòng điện một chiều có thể bị ngắt quãng (tạo xung) qua cuộn sơ cấp của transformer để tạo ra từ trường biến thiên (như cách làm trong hệ thống đánh lửa ô tô để tạo ra power điện áp cao (high-voltage) cho bugi từ một pin DC điện áp thấp (low-voltage)), nhưng DC dạng xung cũng không khác AC là mấy. Có lẽ hơn bất kỳ lý do nào khác, đây là lý do AC được ứng dụng rộng rãi đến vậy trong các hệ thống power.

- **ÔN TẬP:**
- DC là viết tắt của “Direct Current,” nghĩa là điện áp giữ cực tính không đổi, hoặc dòng điện giữ chiều không đổi, theo thời gian.
- AC là viết tắt của “Alternating Current,” nghĩa là điện áp đổi cực tính, hoặc dòng điện đổi chiều, theo thời gian.
- Máy phát điện cơ AC, được gọi là *alternator*, có cấu tạo đơn giản hơn máy phát điện cơ DC.
- Thiết kế motor AC và DC bám rất sát các nguyên lý thiết kế máy phát tương ứng.
- *Transformer* là một cặp cuộn dây hỗ cảm (mutually-inductive) dùng để truyền power AC từ cuộn này sang cuộn kia. Thường thì số vòng trong mỗi cuộn được chọn để tạo ra sự tăng hoặc giảm điện áp từ cuộn được cấp điện (sơ cấp) sang cuộn không được cấp điện (thứ cấp).
- Điện áp thứ cấp = Điện áp sơ cấp (số vòng thứ cấp / số vòng sơ cấp)
- Dòng điện thứ cấp = Dòng điện sơ cấp (số vòng sơ cấp / số vòng thứ cấp)

## 1.2 Dạng sóng AC

Khi một alternator tạo ra điện áp AC, điện áp đổi cực tính theo thời gian, nhưng theo một cách rất đặc biệt. Khi vẽ đồ thị theo thời gian, “sóng” do điện áp đổi cực tính này từ alternator vạch ra có một hình dạng riêng, được gọi là *sine wave* (sóng sin): Hình 1.8

Trong đồ thị điện áp từ một alternator điện cơ, sự chuyển từ cực tính này sang cực tính kia diễn ra trơn tru, mức điện áp thay đổi nhanh nhất ở điểm không (điểm “giao cắt” (crossover)) và chậm nhất ở đỉnh. Nếu ta vẽ đồ thị hàm lượng giác “sin” trên khoảng nằm ngang từ 0 tới 360 độ, ta sẽ thấy đúng dạng y hệt như trong Bảng 1.1.

Lý do alternator điện cơ cho ra AC dạng sóng sin (sine-wave) nằm ở vật lý hoạt động của nó. Điện áp do chuyển động của nam châm quay tạo ra trên các cuộn dây đứng yên tỷ lệ với tốc độ biến thiên của từ thông vuông góc với các cuộn dây (Định luật Faraday về cảm ứng điện từ). Tốc độ đó lớn nhất khi các cực nam châm ở gần cuộn dây nhất, và nhỏ nhất khi các cực nam châm ở xa cuộn dây nhất.

![](images/p016_1.png)

Hình 1.8: Đồ thị điện áp AC theo thời gian (sóng sin).

Bảng 1.1: Hàm lượng giác “sin”.

| **Góc (** <sup>o</sup> **)** | **sin(góc)** | **sóng** | **Góc (** <sup>o</sup> **)** | **sin(góc)** | **sóng** |
|---|---|---|---|---|---|
| 0 | 0.0000 | không | 180 | 0.0000 | không |
| 15 | 0.2588 | + | 195 | -0.2588 | - |
| 30 | 0.5000 | + | 210 | -0.5000 | - |
| 45 | 0.7071 | + | 225 | -0.7071 | - |
| 60 | 0.8660 | + | 240 | -0.8660 | - |
| 75 | 0.9659 | + | 255 | -0.9659 | - |
| 90 | 1.0000 | +đỉnh | 270 | -1.0000 | -đỉnh |
| 105 | 0.9659 | + | 285 | -0.9659 | - |
| 120 | 0.8660 | + | 300 | -0.8660 | - |
| 135 | 0.7071 | + | 315 | -0.7071 | - |
| 150 | 0.5000 | + | 330 | -0.5000 | - |
| 165 | 0.2588 | + | 345 | -0.2588 | - |
| 180 | 0.0000 | không | 360 | 0.0000 | không |

Về mặt toán học, tốc độ biến thiên từ thông do một nam châm quay tuân theo hàm sin, nên điện áp do các cuộn dây tạo ra cũng tuân theo chính hàm đó.

Nếu ta theo dõi điện áp biến thiên do một cuộn dây trong alternator tạo ra, từ một điểm bất kỳ trên đồ thị sóng sin cho tới điểm mà dạng sóng bắt đầu lặp lại, ta sẽ đánh dấu được đúng một *cycle* (chu kỳ) của sóng đó. Điều này dễ thấy nhất khi đo khoảng cách giữa hai đỉnh giống nhau, nhưng cũng có thể đo giữa bất kỳ cặp điểm tương ứng nào trên đồ thị. Các vạch độ trên trục ngang của đồ thị biểu diễn miền xác định của hàm lượng giác sin, đồng thời cũng là vị trí góc của trục alternator hai cực (two-pole) đơn giản của ta khi nó quay: Hình 1.9

![](images/p017_1.png)

Hình 1.9: Điện áp alternator theo vị trí trục (thời gian).

Vì trục ngang của đồ thị này có thể biểu thị thời gian trôi qua cũng như vị trí trục tính bằng độ, kích thước ứng với một chu kỳ thường được đo bằng đơn vị thời gian, thường nhất là giây hoặc phần của giây. Khi được biểu diễn như một số đo, nó thường được gọi là *period* (chu kỳ thời gian) của sóng. Chu kỳ của sóng tính bằng độ *luôn luôn* là 360, nhưng lượng thời gian mà một chu kỳ chiếm phụ thuộc vào tốc độ điện áp dao động qua lại.

Một đại lượng phổ biến hơn *period* để mô tả tốc độ xoay chiều của sóng điện áp hoặc dòng điện AC là tốc độ của dao động qua lại (back-and-forth) đó. Đại lượng này được gọi là *frequency* (tần số). Đơn vị hiện đại của tần số là Hertz (viết tắt Hz), biểu thị số chu kỳ sóng hoàn thành trong một giây. Ở Hoa Kỳ, tần số lưới điện (power-line) tiêu chuẩn là 60 Hz, nghĩa là điện áp AC dao động với tốc độ 60 chu kỳ qua lại (back-and-forth) trọn vẹn mỗi giây. Ở châu Âu, nơi tần số hệ thống power là 50 Hz, điện áp AC chỉ hoàn thành 50 chu kỳ mỗi giây. Một máy phát của đài phát thanh phát sóng ở tần số 100 MHz tạo ra điện áp AC dao động với tốc độ 100 *triệu* chu kỳ mỗi giây.

Trước khi đơn vị Hertz được chuẩn hoá, tần số được biểu diễn đơn giản là “chu kỳ mỗi giây.” Các meter và thiết bị điện tử cũ thường ghi đơn vị tần số là “CPS” (Cycles Per Second) thay vì Hz. Nhiều người cho rằng việc đổi từ các đơn vị tự giải thích (self-explanatory) như CPS sang Hertz là một bước lùi về độ rõ ràng. Một thay đổi tương tự đã xảy ra khi đơn vị “Celsius” thay cho “Centigrade” trong đo nhiệt độ hệ mét. Tên Centigrade dựa trên một thang (“-grade”) 100 vạch (100-count) (“Centi-”) biểu diễn lần lượt điểm nóng chảy và điểm sôi của H<sub>2</sub>O. Còn tên Celsius thì không gợi ý gì về nguồn gốc hay ý nghĩa của đơn vị.

Chu kỳ và tần số là nghịch đảo toán học của nhau. Nghĩa là, nếu một sóng có chu kỳ 10 giây thì tần số của nó sẽ là 0.1 Hz, tức 1/10 chu kỳ mỗi giây:

![](images/p018_1.png)

Một thiết bị đo gọi là *oscilloscope*, Hình 1.10, được dùng để hiển thị điện áp biến thiên theo thời gian trên màn hình đồ hoạ. Có thể bạn đã quen với hình dáng của máy *ECG* hay *EKG* (electrocardiograph, điện tâm đồ), được các bác sĩ dùng để vẽ đồ thị dao động của tim bệnh nhân theo thời gian. ECG là một oscilloscope chuyên dụng (special-purpose) được thiết kế riêng cho y tế. Các oscilloscope đa dụng (General-purpose) có khả năng hiển thị điện áp từ hầu như bất kỳ nguồn điện áp nào, vẽ thành đồ thị với thời gian là biến độc lập. Mối quan hệ giữa chu kỳ và tần số rất hữu ích khi hiển thị dạng sóng điện áp hoặc dòng điện AC trên màn hình oscilloscope. Bằng cách đo chu kỳ của sóng trên trục ngang của màn hình oscilloscope rồi lấy nghịch đảo giá trị thời gian đó (tính bằng giây), bạn có thể xác định tần số tính bằng Hertz.

![](images/p018_2.png)

Hình 1.10: Chu kỳ thời gian của sóng sin hiển thị trên oscilloscope.

Điện áp và dòng điện hoàn toàn không phải là những biến vật lý duy nhất biến đổi theo thời gian. Phổ biến hơn nhiều trong trải nghiệm hằng ngày của ta là *âm thanh*, vốn chẳng là gì khác ngoài sự nén và giãn xen kẽ (sóng áp suất) của các phân tử không khí, được tai ta cảm nhận như một cảm giác vật lý. Vì dòng điện xoay chiều là một hiện tượng sóng, nó có chung nhiều tính chất với các hiện tượng sóng khác, như âm thanh. Vì lý do này, âm thanh (nhất là âm nhạc có cấu trúc) là một phép tương tự tuyệt vời để liên hệ các khái niệm AC.

Theo thuật ngữ âm nhạc, tần số tương đương với *cao độ* (pitch). Các nốt cao độ thấp (Low-pitch) như các nốt do kèn tuba hay kèn bassoon tạo ra gồm các dao động phân tử không khí tương đối chậm (tần số thấp). Các nốt cao độ cao (High-pitch) như các nốt do sáo hay còi tạo ra gồm cùng loại dao động trong không khí, chỉ có điều dao động với tốc độ nhanh hơn nhiều (tần số cao hơn). Hình 1.11 là một bảng cho thấy tần số thực của một loạt nốt nhạc thông dụng.

![](images/p019_1.png)

Hình 1.11: Tần số tính bằng Hertz (Hz) của các nốt nhạc khác nhau.

Người quan sát tinh ý sẽ để ý rằng mọi nốt trong bảng có cùng chữ cái ký hiệu đều liên hệ với nhau theo tỷ số tần số 2:1. Ví dụ, tần số đầu tiên (ký hiệu bằng chữ “A”) là 220 Hz. Nốt “A” cao kế tiếp có tần số 440 Hz – gấp đúng hai lần số chu kỳ sóng âm mỗi giây. Cùng tỷ số 2:1 đó cũng đúng với nốt A thăng đầu tiên (233.08 Hz) và nốt A thăng kế tiếp (466.16 Hz), và với mọi cặp nốt trong bảng.

Khi nghe, hai nốt có tần số gấp đôi nhau nghe giống nhau đến kinh ngạc. Sự giống nhau về âm thanh này được công nhận trong âm nhạc, khoảng ngắn nhất trên thang âm phân cách những cặp nốt như vậy được gọi là một *octave* (quãng tám). Theo quy tắc này, nốt “A” cao kế tiếp (cao hơn 440 Hz một octave) sẽ là 880 Hz, nốt “A” thấp kế tiếp (thấp hơn 220 Hz một octave) sẽ là 110 Hz. Nhìn vào bàn phím piano sẽ giúp hình dung thang âm này: Hình 1.12

Như bạn thấy, một octave bằng khoảng cách của *bảy* phím trắng trên bàn phím piano. Câu nhớ âm nhạc quen thuộc (doe-ray-mee-fah-so-lah-tee, đô-rê-mi-fa-son-la-si) – đúng vậy, chính chuỗi nốt đã thành bất hủ trong bài hát vui nhộn của Rodgers và Hammerstein trong phim The Sound of Music – trải đúng một octave từ C tới C.

Dù alternator điện cơ và nhiều hiện tượng vật lý khác tự nhiên tạo ra sóng sin, đây không phải là loại sóng xoay chiều duy nhất tồn tại. Các “dạng sóng” (waveforms) AC khác thường được tạo ra trong mạch điện tử. Dưới đây chỉ là vài dạng sóng mẫu và tên gọi thông dụng của chúng, ở hình 1.13

![](images/p020_1.png)

Hình 1.12: Một octave trên bàn phím nhạc.

![](images/p020_2.png)

Hình 1.13: Một số hình dạng sóng (dạng sóng) thông dụng.

Những dạng sóng này hoàn toàn không phải là những loại dạng sóng duy nhất tồn tại. Chúng chỉ là vài dạng đủ phổ biến để được đặt tên riêng. Ngay cả trong các mạch được cho là tạo ra dạng sóng điện áp/dòng điện sin, vuông, tam giác hay răng cưa “thuần”, kết quả thực tế (real-life) thường là một phiên bản bị méo của dạng sóng dự định. Một số dạng sóng phức tạp đến mức không thể xếp vào một “loại” cụ thể nào (kể cả các dạng sóng gắn với nhiều loại nhạc cụ). Nói chung, bất kỳ dạng sóng nào rất giống một sóng sin hoàn hảo đều được gọi là *sinusoidal* (dạng sin), còn mọi dạng khác được gọi là *non-sinusoidal* (không sin). Vì dạng sóng của điện áp hoặc dòng điện AC có vai trò quyết định tới tác động của nó trong mạch, ta cần biết rằng sóng AC có nhiều hình dạng khác nhau.

- **ÔN TẬP:**
- AC do alternator điện cơ tạo ra có hình dạng đồ thị của sóng sin.
- Một *cycle* (chu kỳ) của sóng là một lần biến đổi trọn vẹn hình dạng của nó cho tới điểm mà nó sẵn sàng lặp lại.
- *Period* (chu kỳ thời gian) của sóng là lượng thời gian cần để hoàn thành một chu kỳ.
- *Frequency* (tần số) là số chu kỳ trọn vẹn mà một sóng hoàn thành trong một khoảng thời gian cho trước. Thường đo bằng Hertz (Hz), 1 Hz bằng một chu kỳ sóng trọn vẹn mỗi giây.
- Tần số = 1/(chu kỳ tính bằng giây)

## 1.3 Đo độ lớn AC

Tới đây ta biết rằng điện áp AC đổi cực tính và dòng điện AC đổi chiều. Ta cũng biết rằng AC có thể xoay chiều theo nhiều cách khác nhau, và bằng cách lần theo sự xoay chiều theo thời gian, ta có thể vẽ nó thành một “dạng sóng.” Ta có thể đo tốc độ xoay chiều bằng cách đo thời gian cần để một sóng biến đổi trước khi lặp lại (“chu kỳ”), và biểu diễn nó thành số chu kỳ trên một đơn vị thời gian, hay “tần số.” Trong âm nhạc, tần số chính là *cao độ*, tính chất cốt yếu phân biệt nốt này với nốt khác.

Tuy nhiên, ta gặp một vấn đề về đo lường nếu cố biểu diễn một đại lượng AC lớn hay nhỏ đến đâu. Với DC, nơi các đại lượng điện áp và dòng điện nhìn chung ổn định, ta không mấy khó khăn để biểu diễn có bao nhiêu điện áp hay dòng điện ở bất kỳ phần nào của mạch. Nhưng làm thế nào để gán một số đo độ lớn duy nhất cho một thứ liên tục thay đổi?

Một cách biểu diễn cường độ, hay độ lớn (còn gọi là *amplitude*, biên độ), của một đại lượng AC là đo chiều cao đỉnh của nó trên đồ thị dạng sóng. Giá trị này được gọi là giá trị *peak* (đỉnh) hay *crest* (đỉnh sóng) của dạng sóng AC: Hình 1.14

Một cách khác là đo tổng chiều cao giữa hai đỉnh đối nhau. Giá trị này được gọi là giá trị *đỉnh-đỉnh (peak-to-peak)* (P-P) của dạng sóng AC: Hình 1.15

Đáng tiếc là cả hai cách biểu diễn biên độ dạng sóng này đều có thể gây hiểu lầm khi so sánh hai loại sóng khác nhau. Ví dụ, một sóng vuông có đỉnh 10 volt rõ ràng là một lượng điện áp lớn hơn trong khoảng thời gian dài hơn so với một sóng tam giác

![](images/p022_1.png)

Hình 1.14: Điện áp đỉnh của một dạng sóng.

![](images/p022_2.png)

Hình 1.15: Điện áp đỉnh-đỉnh (Peak-to-peak) của một dạng sóng.

![](images/p022_3.png)

Hình 1.16: Sóng vuông tạo ra hiệu ứng nhiệt lớn hơn sóng tam giác có cùng điện áp đỉnh.

có đỉnh 10 volt. Tác dụng của hai điện áp AC này khi cấp điện cho một load sẽ khá khác nhau: Hình 1.16

Một cách biểu diễn biên độ của các dạng sóng khác nhau theo kiểu tương đương hơn là lấy trung bình toán học giá trị của mọi điểm trên đồ thị dạng sóng thành một con số tổng hợp duy nhất. Số đo biên độ này được gọi đơn giản là giá trị *average* (trung bình) của dạng sóng. Nếu ta lấy trung bình đại số mọi điểm trên dạng sóng (tức là có xét tới *dấu* của chúng, dương hay âm), giá trị trung bình của hầu hết dạng sóng về mặt kỹ thuật là bằng không, vì mọi điểm dương triệt tiêu mọi điểm âm trong cả một chu kỳ: Hình 1.17

![](images/p023_1.png)

Hình 1.17: Giá trị trung bình của sóng sin bằng không.

Tất nhiên, điều này đúng với mọi dạng sóng có phần diện tích bằng nhau (equal-area) ở trên và dưới đường “không” của đồ thị. Tuy nhiên, để làm một số đo *thực tế* cho giá trị tổng hợp của dạng sóng, “trung bình” thường được định nghĩa là trung bình cộng toán học của *giá trị tuyệt đối* của mọi điểm trong một chu kỳ. Nói cách khác, ta tính giá trị trung bình thực tế của dạng sóng bằng cách coi mọi điểm trên sóng là đại lượng dương, như thể dạng sóng trông như thế này: Hình 1.18

![](images/p023_2.png)

Hình 1.18: Dạng sóng mà meter AC “đáp ứng theo trung bình” nhìn thấy.

Các cơ cấu meter cơ khí không phân biệt cực tính (Polarity-insensitive) (meter được thiết kế để đáp ứng như nhau với các nửa chu kỳ (half-cycles) dương và âm của điện áp hoặc dòng điện xoay chiều) chỉ thị tỷ lệ với giá trị trung bình (thực tế) của dạng sóng, vì quán tính của kim chống lại lực căng của lò xo tự nhiên lấy trung bình lực do các giá trị điện áp/dòng điện biến đổi tạo ra theo thời gian. Ngược lại, các cơ cấu meter phân biệt cực tính (polarity-sensitive) rung vô ích nếu chịu điện áp hoặc dòng điện AC, kim của chúng dao động nhanh quanh vạch không, chỉ thị giá trị trung bình thực (đại số) bằng không của một dạng sóng đối xứng. Khi giá trị “trung bình” của một dạng sóng được nhắc tới trong sách này, sẽ được hiểu là theo định nghĩa trung bình “thực tế” trừ khi có nói khác.

Một phương pháp khác để rút ra một giá trị tổng hợp cho biên độ dạng sóng dựa trên khả năng của dạng sóng sinh công có ích khi đặt lên một điện trở load. Đáng tiếc là một số đo AC dựa trên công do dạng sóng thực hiện không giống với giá trị “trung bình” của dạng sóng đó, vì *power* tiêu tán bởi một load cho trước (công thực hiện trên một đơn vị thời gian) không tỷ lệ thuận với độ lớn của điện áp hay dòng điện đặt lên nó. Thay vào đó, power tỷ lệ với *bình phương* điện áp hoặc dòng điện đặt lên một điện trở (P = E<sup>2</sup>/R, và P = I<sup>2</sup>R). Dù toán học của một số đo biên độ như vậy có thể không đơn giản, công dụng của nó thì rõ ràng.

Hãy xét một máy cưa vòng và một máy cưa lọng, hai thiết bị chế biến gỗ hiện đại. Cả hai loại cưa đều cắt gỗ bằng một lưỡi kim loại mỏng có răng chạy bằng motor (motor-powered). Nhưng trong khi máy cưa vòng dùng chuyển động liên tục của lưỡi để cắt, máy cưa lọng dùng chuyển động qua lại (back-and-forth). Việc so sánh dòng điện xoay chiều (AC) với dòng điện một chiều (DC) có thể ví như so sánh hai loại cưa này: Hình 1.19

![](images/p024_1.png)

Hình 1.19: Phép tương tự cưa vòng-cưa lọng (Bandsaw-jigsaw) cho DC và AC.

Vấn đề khi cố mô tả các đại lượng thay đổi của điện áp hoặc dòng điện AC bằng một số đo tổng hợp duy nhất cũng có mặt trong phép tương tự cái cưa này: làm sao ta có thể biểu diễn tốc độ của lưỡi cưa lọng? Lưỡi cưa vòng chuyển động với tốc độ không đổi, giống như cách điện áp DC đẩy hay dòng điện DC chạy với độ lớn không đổi. Còn lưỡi cưa lọng thì chuyển động qua lại, tốc độ lưỡi liên tục thay đổi. Hơn nữa, chuyển động qua lại (back-and-forth) của hai máy cưa lọng bất kỳ có thể không cùng kiểu, tuỳ thuộc vào thiết kế cơ khí của máy cưa. Một máy cưa lọng có thể chuyển động lưỡi theo kiểu sóng sin (sine-wave), trong khi máy khác theo kiểu sóng tam giác (triangle-wave). Đánh giá một máy cưa lọng dựa trên tốc độ lưỡi *đỉnh* sẽ khá sai lệch khi so sánh máy cưa lọng này với máy khác (hoặc một máy cưa lọng với một máy cưa vòng!). Dù các loại cưa khác nhau này chuyển động lưỡi theo những cách khác nhau, chúng giống nhau ở một điểm: tất cả đều cắt gỗ, và một phép so sánh định lượng chức năng chung này có thể dùng làm cơ sở chung để đánh giá tốc độ lưỡi.

Hãy hình dung một máy cưa lọng và một máy cưa vòng đặt cạnh nhau (side-by-side), lắp lưỡi giống hệt nhau (cùng bước răng, góc, v.v.), có khả năng như nhau trong việc cắt cùng độ dày của cùng loại gỗ với cùng tốc độ. Ta có thể nói rằng hai máy cưa tương đương hay bằng nhau về khả năng cắt. Liệu phép so sánh này có thể dùng để gán một tốc độ lưỡi “tương đương cưa vòng” cho chuyển động qua lại (back-and-forth) của lưỡi cưa lọng; để liên hệ hiệu quả cắt gỗ (wood-cutting) của máy này với máy kia? Đây là ý tưởng chung được dùng để gán một số đo “tương đương DC” cho bất kỳ điện áp hoặc dòng điện AC nào: tức là độ lớn điện áp hoặc dòng điện DC nào sẽ tạo ra cùng lượng năng lượng nhiệt tiêu tán qua một điện trở bằng nhau: Hình 1.20

![](images/p025_1.png)

Hình 1.20: Điện áp RMS tạo ra cùng hiệu ứng nhiệt như cùng điện áp DC

Trong hai mạch trên, ta có cùng một điện trở load (2 Ω) tiêu tán cùng một lượng power dưới dạng nhiệt (50 watt), một mạch được cấp bởi AC và mạch kia bởi DC. Vì nguồn điện áp AC vẽ ở trên tương đương (xét về power cấp cho load) với một pin DC 10 volt, ta sẽ gọi đây là nguồn AC “10 volt.” Cụ thể hơn, ta sẽ ghi giá trị điện áp của nó là 10 volt *RMS*. Từ định tính “RMS” là viết tắt của *Root Mean Square* (căn bậc hai của trung bình bình phương), thuật toán dùng để rút ra giá trị tương đương DC từ các điểm trên đồ thị (về cơ bản, quy trình gồm bình phương mọi điểm dương và âm trên đồ thị dạng sóng, lấy trung bình các giá trị bình phương đó, rồi lấy căn bậc hai của trung bình đó để có kết quả cuối cùng). Đôi khi các thuật ngữ thay thế *equivalent* (tương đương) hay *DC equivalent* (tương đương DC) được dùng thay cho “RMS,” nhưng đại lượng và nguyên lý đều như nhau.

Đo biên độ RMS là cách tốt nhất để liên hệ các đại lượng AC với các đại lượng DC, hoặc với các đại lượng AC khác có dạng sóng khác, khi làm việc với các số đo power điện. Với những mục đích khác, số đo đỉnh hoặc đỉnh-đỉnh (peak-to-peak) có thể là tốt nhất. Chẳng hạn, khi xác định cỡ dây phù hợp (ampacity, khả năng tải dòng) để dẫn power điện từ nguồn tới load, số đo dòng điện RMS là tốt nhất, vì mối lo chính về dòng điện là dây bị quá nhiệt, vốn là hàm của power tiêu tán do dòng điện chạy qua điện trở của dây. Tuy nhiên, khi định mức insulator cho các ứng dụng AC điện áp cao (high-voltage), số đo điện áp đỉnh là phù hợp nhất, vì mối lo chính ở đây là hiện tượng “phóng điện bề mặt” (flashover) của insulator do các xung điện áp ngắn gây ra, bất kể thời gian.

Số đo đỉnh và đỉnh-đỉnh (peak-to-peak) tốt nhất là đo bằng oscilloscope, vốn có thể bắt được các đỉnh của dạng sóng với độ chính xác cao nhờ phản ứng nhanh của ống tia âm cực (cathode-ray-tube) đối với thay đổi điện áp. Với số đo RMS, các cơ cấu meter analog (D’Arsonval, Weston, iron vane, electrodynamometer) sẽ dùng được miễn là chúng đã được hiệu chuẩn theo giá trị RMS. Vì quán tính cơ khí và hiệu ứng giảm chấn của cơ cấu meter điện cơ làm độ lệch của kim tự nhiên tỷ lệ với giá trị *trung bình* của AC chứ không phải giá trị RMS thực, các meter analog phải được hiệu chuẩn riêng (hay hiệu chuẩn lệch (mis-calibrated), tuỳ cách nhìn) để chỉ thị điện áp hoặc dòng điện theo đơn vị RMS. Độ chính xác của sự hiệu chuẩn này phụ thuộc vào một dạng sóng giả định, thường là sóng sin.

Các meter điện tử được thiết kế riêng để đo RMS là tốt nhất cho việc này. Một số nhà sản xuất thiết bị đo đã thiết kế những phương pháp khéo léo để xác định giá trị RMS của bất kỳ dạng sóng nào. Một nhà sản xuất như vậy làm ra các meter “RMS thực (True-RMS)” với một phần tử đốt nóng điện trở nhỏ xíu được cấp bởi một điện áp tỷ lệ với điện áp đang đo. Hiệu ứng nhiệt của phần tử điện trở đó được đo bằng nhiệt để cho ra giá trị RMS thực mà không cần bất kỳ phép tính toán học nào, chỉ có các định luật vật lý tác động đúng theo định nghĩa của RMS. Độ chính xác của kiểu đo RMS này không phụ thuộc vào dạng sóng.

Với các dạng sóng “thuần”, tồn tại các hệ số quy đổi đơn giản để quy đổi qua lại các số đo Đỉnh, Đỉnh-Đỉnh (Peak-to-Peak), Trung bình (thực tế, không phải đại số) và RMS: Hình 1.21

![](images/p026_1.png)

Hình 1.21: Hệ số quy đổi cho các dạng sóng thông dụng.

Ngoài các số đo RMS, trung bình, đỉnh (crest) và đỉnh-đỉnh (peak-to-peak) của dạng sóng AC, còn có các tỷ số biểu thị quan hệ tỷ lệ giữa một số số đo cơ bản này. Ví dụ, *crest factor* (hệ số đỉnh) của dạng sóng AC là tỷ số giữa giá trị đỉnh (crest) và giá trị RMS của nó. *Form factor* (hệ số dạng) của dạng sóng AC là tỷ số giữa giá trị RMS và giá trị trung bình của nó. Các dạng sóng vuông (Square-shaped) luôn có hệ số đỉnh và hệ số dạng bằng 1, vì giá trị đỉnh bằng giá trị RMS và giá trị trung bình. Dạng sóng sin có giá trị RMS bằng 0.707 (nghịch đảo của căn bậc hai của 2) và hệ số dạng bằng 1.11 (0.707/0.636). Các dạng sóng tam giác và răng cưa (Triangle- và sawtooth-shaped) có giá trị RMS bằng 0.577 (nghịch đảo của căn bậc hai của 3) và hệ số dạng bằng 1.15 (0.577/0.5).

Hãy nhớ rằng các hằng số quy đổi cho biên độ đỉnh, RMS và trung bình của sóng sin, sóng vuông và sóng tam giác nêu ở đây chỉ đúng với dạng *thuần* của các dạng sóng này. Giá trị RMS và trung bình của các dạng sóng bị méo không liên hệ với nhau theo cùng các tỷ số đó: Hình 1.22

![](images/p026_2.png)

Hình 1.22: Các dạng sóng bất kỳ không có cách quy đổi đơn giản.

Đây là một khái niệm rất quan trọng cần hiểu khi dùng cơ cấu meter D’Arsonval analog để đo điện áp hoặc dòng điện AC. Một cơ cấu D’Arsonval analog được hiệu chuẩn để chỉ thị biên độ RMS của sóng sin (sine-wave) sẽ chỉ chính xác khi đo sóng sin thuần. Nếu dạng sóng của điện áp hoặc dòng điện đang đo là bất cứ thứ gì khác ngoài sóng sin thuần, số chỉ của meter sẽ không phải là giá trị RMS thực của dạng sóng, vì độ lệch kim trong cơ cấu meter D’Arsonval analog tỷ lệ với giá trị *trung bình* của dạng sóng chứ không phải RMS. Việc hiệu chuẩn meter theo RMS có được nhờ “kéo lệch” thang đo của meter sao cho nó hiển thị một bội số nhỏ của giá trị trung bình, bội số này sẽ bằng giá trị RMS đối với một dạng sóng cụ thể và *chỉ một dạng sóng cụ thể đó mà thôi*.

Vì dạng sóng sin (sine-wave) phổ biến nhất trong đo lường điện, nó là dạng sóng được giả định khi hiệu chuẩn meter analog, và bội số nhỏ dùng khi hiệu chuẩn meter là 1.1107 (hệ số dạng: 0.707/0.636: tỷ số giữa RMS và trung bình của dạng sóng sin). Bất kỳ dạng sóng nào khác sóng sin thuần sẽ có tỷ số giữa giá trị RMS và trung bình khác, và do đó một meter được hiệu chuẩn cho điện áp hoặc dòng điện sóng sin (sine-wave) sẽ không chỉ RMS thực khi đọc một sóng không sin (non-sinusoidal). Hãy nhớ rằng giới hạn này chỉ áp dụng cho các meter AC analog đơn giản không dùng công nghệ “RMS thực (True-RMS)”.

- **ÔN TẬP:**
- *Amplitude* (biên độ) của dạng sóng AC là chiều cao của nó khi vẽ trên đồ thị theo thời gian. Số đo biên độ có thể ở dạng đại lượng đỉnh, đỉnh-đỉnh (peak-to-peak), trung bình hoặc RMS.
- Biên độ *đỉnh* (Peak) là chiều cao của dạng sóng AC đo từ vạch không tới điểm dương cao nhất hoặc điểm âm thấp nhất trên đồ thị. Còn gọi là biên độ *crest* (đỉnh sóng) của sóng.
- Biên độ *đỉnh-đỉnh (Peak-to-peak)* là tổng chiều cao của dạng sóng AC đo từ đỉnh dương cực đại tới đỉnh âm cực đại trên đồ thị. Thường viết tắt là “P-P”.
- Biên độ *trung bình* (Average) là “trung bình cộng” toán học của mọi điểm của dạng sóng trong một chu kỳ. Về mặt kỹ thuật, biên độ trung bình của mọi dạng sóng có phần diện tích bằng nhau (equal-area) ở trên và dưới đường “không” trên đồ thị đều bằng không. Tuy nhiên, để làm một số đo biên độ thực tế, giá trị trung bình của dạng sóng thường được tính là trung bình cộng toán học của *giá trị tuyệt đối* của mọi điểm (lấy mọi giá trị âm và coi chúng là dương). Với sóng sin, giá trị trung bình tính theo cách đó xấp xỉ bằng 0.637 giá trị đỉnh.
- “RMS” là viết tắt của *Root Mean Square* (căn bậc hai của trung bình bình phương), và là một cách biểu diễn đại lượng điện áp hoặc dòng điện AC theo các giá trị tương đương về chức năng với DC. Ví dụ, 10 volt AC RMS là lượng điện áp sẽ tạo ra cùng lượng nhiệt tiêu tán trên một resistor có giá trị cho trước như một nguồn power DC 10 volt. Còn gọi là giá trị “tương đương” hay “tương đương DC” của điện áp hoặc dòng điện AC. Với sóng sin, giá trị RMS xấp xỉ bằng 0.707 giá trị đỉnh.
- *Crest factor* (hệ số đỉnh) của dạng sóng AC là tỷ số giữa giá trị đỉnh (crest) và giá trị RMS của nó.
- *Form factor* (hệ số dạng) của dạng sóng AC là tỷ số giữa giá trị RMS và giá trị trung bình của nó.
- Các cơ cấu meter điện cơ analog đáp ứng tỷ lệ với giá trị *trung bình* của điện áp hoặc dòng điện AC. Khi muốn chỉ thị RMS, việc hiệu chuẩn meter phải được “kéo lệch” tương ứng. Điều này có nghĩa là độ chính xác của chỉ thị RMS của meter điện cơ phụ thuộc vào độ thuần của dạng sóng: nó có đúng là cùng dạng sóng với dạng sóng dùng khi hiệu chuẩn hay không.

## 1.4 Tính toán mạch AC đơn giản

Qua vài chương tới, bạn sẽ thấy rằng việc đo và tính toán mạch AC có thể trở nên rất phức tạp do bản chất phức tạp của dòng điện xoay chiều trong các mạch có điện cảm và điện dung. Tuy nhiên, với các mạch đơn giản (hình 1.23) không có gì khác ngoài một nguồn power AC và điện trở, các định luật và quy tắc của DC áp dụng một cách đơn giản và trực tiếp.

![](images/p028_1.png)

Hình 1.23: Tính toán mạch AC cho mạch thuần điện trở giống như cho DC.

![](images/p028_2.png)

Điện trở nối tiếp vẫn cộng lại, điện trở song song vẫn giảm đi, và các định luật Kirchhoff và Ohm vẫn đúng. Thực ra, như ta sẽ thấy sau này, các quy tắc và định luật này *luôn luôn* đúng, chỉ là ta phải biểu diễn các đại lượng điện áp, dòng điện và sự cản trở dòng điện bằng các dạng toán học nâng cao hơn. Tuy nhiên, với các mạch thuần điện trở, những phức tạp này của AC không có ảnh hưởng thực tế nào, nên ta có thể xử lý các con số như thể đang làm việc với các đại lượng DC đơn giản.

Vì mọi quan hệ toán học này vẫn đúng, ta có thể dùng phương pháp “bảng” quen thuộc để sắp xếp các giá trị trong mạch giống như với DC:

![](images/p029_1.png)

Ở đây cần lưu ý một điều quan trọng: mọi số đo điện áp và dòng điện AC phải được biểu diễn theo cùng một kiểu (đỉnh, đỉnh-đỉnh (peak-to-peak), trung bình hoặc RMS). Nếu điện áp nguồn được cho theo volt AC đỉnh, thì mọi dòng điện và điện áp tính ra sau đó đều theo đơn vị đỉnh. Nếu điện áp nguồn được cho theo volt AC RMS, thì mọi dòng điện và điện áp tính ra cũng theo đơn vị AC RMS. Điều này đúng với *bất kỳ* phép tính nào dựa trên Định luật Ohm, Định luật Kirchhoff, v.v. Trừ khi có nói khác, mọi giá trị điện áp và dòng điện trong mạch AC nhìn chung được hiểu là RMS chứ không phải đỉnh, trung bình hay đỉnh-đỉnh (peak-to-peak). Trong một số lĩnh vực điện tử, người ta mặc định là số đo đỉnh, nhưng trong hầu hết ứng dụng (nhất là điện tử công nghiệp) mặc định là RMS.

- **ÔN TẬP:**
- Mọi quy tắc và định luật cũ của DC (Định luật Kirchhoff về Điện áp và Dòng điện, Định luật Ohm) vẫn đúng với AC. Tuy nhiên, với các mạch phức tạp hơn, ta có thể cần biểu diễn các đại lượng AC ở dạng phức tạp hơn. Chuyện này sẽ nói sau, tôi hứa đấy!
- Phương pháp “bảng” để sắp xếp các giá trị trong mạch vẫn là một công cụ phân tích hợp lệ cho mạch AC.

## 1.5 Pha AC

Mọi thứ bắt đầu phức tạp khi ta cần liên hệ hai hay nhiều điện áp hoặc dòng điện AC lệch bước với nhau. “Lệch bước” ở đây có nghĩa là hai dạng sóng không đồng bộ: các đỉnh và các điểm không của chúng không trùng nhau tại cùng các thời điểm. Đồ thị ở hình 1.24 minh hoạ một ví dụ về điều này.

![](images/p029_2.png)

Hình 1.24: Các dạng sóng lệch pha

Hai sóng vẽ ở trên (A so với B) có cùng biên độ và tần số, nhưng lệch bước với nhau. Theo thuật ngữ kỹ thuật, điều này được gọi là *phase shift* (độ lệch pha). Trước đây ta đã thấy cách vẽ một “sóng sin” bằng cách tính hàm lượng giác sin cho các góc từ 0 tới 360 độ, một vòng tròn trọn vẹn. Điểm bắt đầu của sóng sin là biên độ bằng không tại không độ, tăng dần tới biên độ dương cực đại tại 90 độ, bằng không tại 180 độ, âm cực đại tại 270 độ, và trở về điểm xuất phát bằng không tại 360 độ. Ta có thể dùng thang góc này dọc theo trục ngang của đồ thị dạng sóng để biểu diễn chính xác một sóng lệch bước với sóng khác bao nhiêu: Hình 1.25

![](images/p030_1.png)

Hình 1.25: Sóng A sớm pha hơn sóng B 45<sup>o</sup>

Độ lệch giữa hai dạng sóng này khoảng 45 độ, sóng “A” đi trước sóng “B”. Một số độ lệch pha khác nhau được cho trong các đồ thị sau để minh hoạ rõ hơn khái niệm này: Hình 1.26

Vì các dạng sóng trong các ví dụ trên có cùng tần số, chúng sẽ lệch bước một lượng góc như nhau tại mọi thời điểm. Vì lý do này, ta có thể biểu diễn độ lệch pha của hai hay nhiều dạng sóng cùng tần số như một đại lượng không đổi cho cả sóng, chứ không chỉ là độ lệch giữa hai điểm cụ thể nào đó dọc theo các sóng. Nghĩa là, có thể nói một cách chắc chắn kiểu như “điện áp ’A’ lệch pha 45 độ so với điện áp ’B’.” Dạng sóng nào đi trước trong quá trình biến đổi được gọi là *leading* (sớm pha) và dạng sóng đi sau được gọi là *lagging* (trễ pha).

Độ lệch pha, cũng như điện áp, luôn là một số đo tương đối giữa hai thứ. Thực sự không có dạng sóng nào có số đo pha *tuyệt đối*, vì không có mốc chuẩn chung nào được biết cho pha. Thông thường khi phân tích mạch AC, dạng sóng điện áp của nguồn power được dùng làm mốc chuẩn cho pha, điện áp đó được ghi là “xxx volt tại 0 độ.” Mọi điện áp hoặc dòng điện AC khác trong mạch đó sẽ có độ lệch pha được biểu diễn tương đối so với điện áp nguồn đó.

Đây là điều làm cho việc tính toán mạch AC phức tạp hơn DC. Khi áp dụng Định luật Ohm và Định luật Kirchhoff, các đại lượng điện áp và dòng điện AC phải phản ánh cả độ lệch pha lẫn biên độ. Các phép toán cộng, trừ, nhân và chia phải tác động lên cả độ lệch pha lẫn biên độ của các đại lượng này. May mắn thay,

![](images/p031_1.png)

Hình 1.26: Ví dụ về độ lệch pha.

có một hệ thống đại lượng toán học gọi là *complex numbers* (số phức) rất phù hợp cho việc biểu diễn biên độ và pha này.

Vì chủ đề số phức rất thiết yếu để hiểu mạch AC, chương tiếp theo sẽ dành riêng cho chủ đề đó.

- **ÔN TẬP:**
- *Phase shift* (độ lệch pha) là khi hai hay nhiều dạng sóng lệch bước với nhau.
- Lượng lệch pha giữa hai sóng có thể được biểu diễn bằng độ, theo định nghĩa của các đơn vị độ trên trục ngang của đồ thị dạng sóng dùng để vẽ hàm lượng giác sin.
- Dạng sóng *leading* (sớm pha) được định nghĩa là dạng sóng đi trước dạng sóng khác trong quá trình biến đổi. Dạng sóng *lagging* (trễ pha) là dạng sóng đi sau dạng sóng khác. Ví dụ:
- ![](images/p032_1.png)
- Các phép tính phân tích mạch AC phải xét tới cả biên độ lẫn độ lệch pha của dạng sóng điện áp và dòng điện thì mới hoàn toàn chính xác. Điều này đòi hỏi dùng một hệ thống toán học gọi là *complex numbers* (số phức).

## 1.6 Nguyên lý vô tuyến

Một trong những ứng dụng hấp dẫn hơn cả của điện là tạo ra những gợn năng lượng vô hình gọi là *radio waves* (sóng vô tuyến). Phạm vi hạn chế của bài học về dòng điện xoay chiều này không cho phép khám phá trọn vẹn khái niệm này, nhưng một số nguyên lý cơ bản sẽ được trình bày.

Với phát hiện tình cờ của Oersted về điện từ học, người ta nhận ra rằng điện và từ có liên hệ với nhau. Khi cho dòng điện chạy qua một conductor, một từ trường được sinh ra vuông góc với trục dòng chảy. Tương tự, nếu một conductor chịu một sự thay đổi từ thông vuông góc với nó, một điện áp sẽ xuất hiện dọc theo chiều dài conductor đó. Cho tới lúc đó, các nhà khoa học biết rằng điện và từ dường như luôn tác động lên nhau theo góc vuông. Tuy nhiên, một phát hiện lớn nằm ẩn ngay bên dưới khái niệm tưởng chừng đơn giản về sự vuông góc tương quan này, và việc hé lộ nó là một trong những khoảnh khắc then chốt của khoa học hiện đại.

Khó mà nói quá tầm quan trọng của bước đột phá này trong vật lý. Người đứng sau cuộc cách mạng khái niệm này là nhà vật lý người Scotland James Clerk Maxwell (1831-1879), người đã “thống nhất” việc nghiên cứu điện và từ trong bốn phương trình tương đối gọn gàng. Về bản chất, điều ông phát hiện ra là điện *trường* và từ *trường* liên hệ nội tại với nhau, dù có hay không có đường dẫn cho electron chạy. Phát biểu chính thức hơn, phát hiện của Maxwell là:

**Điện trường biến thiên tạo ra một từ trường vuông góc**, và **Từ trường biến thiên tạo ra một điện trường vuông góc**.

Tất cả những điều này có thể xảy ra trong không gian trống, điện trường và từ trường xoay chiều nâng đỡ lẫn nhau khi chúng truyền qua không gian với tốc độ ánh sáng. Cấu trúc động gồm điện trường và từ trường lan truyền qua không gian này được biết đến nhiều hơn với tên *electromagnetic wave* (sóng điện từ).

Có nhiều loại năng lượng bức xạ tự nhiên gồm sóng điện từ. Ngay cả ánh sáng cũng có bản chất điện từ. Tia X (X-rays) và bức xạ tia “gamma” cũng vậy. Khác biệt duy nhất giữa các loại bức xạ điện từ này là tần số dao động của chúng (sự đổi cực tính qua lại của điện trường và từ trường). Bằng cách dùng một nguồn điện áp AC và một thiết bị đặc biệt gọi là *antenna*, ta có thể dễ dàng tạo ra sóng điện từ (có tần số thấp hơn nhiều so với ánh sáng).

Antenna chẳng là gì khác ngoài một thiết bị được chế tạo để tạo ra một điện trường hoặc từ trường lan toả. Hai loại antenna cơ bản là *dipole* (lưỡng cực) và *loop* (vòng): Hình 1.27

![](images/p033_1.png)

Hình 1.27: Antenna dipole và antenna loop

Dù dipole trông chẳng khác gì một mạch hở, còn loop thì như một chỗ ngắn mạch, những đoạn dây này là những bộ bức xạ trường điện từ hiệu quả khi được nối với nguồn AC có tần số phù hợp. Hai sợi dây hở của dipole hoạt động như một kiểu capacitor (hai conductor ngăn cách bởi một chất điện môi), với điện trường mở ra để lan toả thay vì bị tập trung giữa hai bản đặt sát nhau (closely-spaced). Đường dây khép kín của antenna loop hoạt động như một inductor có lõi không khí lớn, cũng tạo nhiều cơ hội để trường lan toả ra xa antenna thay vì bị tập trung và giam giữ như trong một inductor thông thường.

Khi dipole được cấp điện bức xạ điện trường biến thiên của nó vào không gian, một từ trường biến thiên được tạo ra theo góc vuông, nhờ đó duy trì điện trường đi xa hơn vào không gian, và cứ thế khi sóng lan truyền với tốc độ ánh sáng. Khi antenna loop được cấp điện bức xạ từ trường biến thiên của nó vào không gian, một điện trường biến thiên được tạo ra theo góc vuông, với cùng kết quả cuối cùng (end-result) là một sóng điện từ liên tục được phát ra khỏi antenna. Antenna nào cũng hoàn thành cùng một nhiệm vụ cơ bản: tạo ra trường điện từ một cách có kiểm soát.

Khi được nối với một nguồn power AC tần số cao (high-frequency), antenna hoạt động như một thiết bị *phát*, biến đổi điện áp và dòng điện AC thành năng lượng sóng điện từ. Antenna cũng có khả năng thu nhận sóng điện từ và biến đổi năng lượng của chúng thành điện áp và dòng điện AC. Ở chế độ này, antenna hoạt động như một thiết bị *thu*: Hình 1.28

![](images/p034_1.png)

Hình 1.28: Máy phát và máy thu vô tuyến cơ bản

Dù còn *rất nhiều* điều có thể nói về công nghệ antenna, phần giới thiệu ngắn này đủ để bạn có ý niệm chung về những gì đang diễn ra (và có lẽ đủ thông tin để khơi gợi vài thí nghiệm).

- **ÔN TẬP:**
- James Maxwell phát hiện ra rằng điện trường biến thiên tạo ra từ trường vuông góc, và ngược lại, ngay cả trong không gian trống.
- Một cặp điện trường và từ trường, dao động vuông góc với nhau và truyền đi với tốc độ ánh sáng, tạo thành một *electromagnetic wave* (sóng điện từ).
- *Antenna* là một thiết bị làm bằng dây, được thiết kế để bức xạ một điện trường biến thiên hoặc từ trường biến thiên khi được cấp điện bởi một nguồn AC tần số cao (high-frequency), hoặc để thu nhận một trường điện từ và biến đổi nó thành điện áp hoặc dòng điện AC.
- Antenna *dipole* gồm hai đoạn dây (không chạm nhau), khi được cấp điện thì chủ yếu tạo ra điện trường, và thứ yếu tạo ra từ trường trong không gian.
- Antenna *loop* gồm một vòng dây, khi được cấp điện thì chủ yếu tạo ra từ trường, và thứ yếu tạo ra điện trường trong không gian.

## 1.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Harvey Lew** (7 tháng 2 năm 2004): Sửa lỗi đánh máy: “circuit” lẽ ra phải là “circle”.

**Duane Damiano** (25 tháng 2 năm 2003): Chỉ ra lỗi cực tính từ trong hình minh hoạ máy phát DC.

**Mark D. Zarella** (28 tháng 4 năm 2002): Đề xuất cải thiện phần giải thích biên độ dạng sóng “trung bình”.

**John Symonds** (28 tháng 3 năm 2002): Đề xuất cải thiện phần giải thích đơn vị “Hertz.” **Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
