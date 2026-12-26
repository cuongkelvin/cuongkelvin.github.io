# Chương 14: ĐƯỜNG DÂY TRUYỀN DẪN (TRANSMISSION LINES)

## 14.1 Một sợi cáp 50 ohm (50-ohm)?

Thuở mới khám phá về điện, tôi bắt gặp một đoạn *coaxial cable* (cáp đồng trục) có nhãn “50 ohms” in dọc theo vỏ ngoài. (Hình 14.1) Cáp đồng trục là một loại cáp hai conductor (two-conductor) gồm một conductor đơn được bao quanh bởi một lớp vỏ dây bện, với một vật liệu cách điện bằng nhựa ngăn cách hai thứ. Như vậy, conductor ngoài (bện) bao quanh hoàn toàn conductor trong (dây đơn), hai conductor được cách điện với nhau suốt chiều dài cáp. Loại cáp này thường được dùng để dẫn các tín hiệu điện áp yếu (biên độ thấp (low-amplitude)), nhờ khả năng tuyệt vời trong việc che chắn các tín hiệu như vậy khỏi nhiễu bên ngoài.

Tôi đã rất bối rối với nhãn “50 ohms” trên sợi cáp đồng trục này. Làm sao hai conductor, được cách điện với nhau bởi một lớp nhựa tương đối dày, lại có 50 ohm điện trở giữa chúng? Đo điện trở giữa conductor ngoài và conductor trong bằng ohmmeter, tôi thấy nó là vô cùng (hở mạch (open-circuit)), đúng như tôi mong đợi từ hai conductor cách điện. Đo điện trở của mỗi conductor trong hai conductor từ đầu này tới đầu kia của cáp cho thấy điện trở gần bằng không ohm: một lần nữa, đúng như tôi mong đợi từ các đoạn dây liên tục, không đứt. Không ở đâu tôi đo được 50 Ω điện trở trên sợi cáp này, bất kể nối ohmmeter giữa những điểm nào.

![](images/p499_1.png)

Hình 14.1: Cấu tạo cáp đồng trục.

Điều tôi chưa hiểu vào lúc đó là đáp ứng của cáp với các “xung” điện áp thời gian ngắn (short-duration) và các tín hiệu AC tần số cao (high-frequency). Dòng điện một chiều (DC) liên tục – như dòng điện mà ohmmeter của tôi dùng để kiểm tra điện trở của cáp – cho thấy hai conductor hoàn toàn cách điện với nhau, với điện trở gần như vô cùng giữa chúng. Tuy nhiên, do ảnh hưởng của điện dung và điện cảm phân bố dọc theo chiều dài cáp, đáp ứng của cáp với các điện áp thay đổi nhanh (rapidly-changing) là nó hoạt động như một trở kháng *hữu hạn*, tiêu thụ dòng điện tỷ lệ với điện áp đặt vào. Cái mà bình thường ta coi chỉ là một cặp dây trở thành một phần tử mạch quan trọng khi có các tín hiệu quá độ và AC tần số cao (high-frequency), với những tính chất đặc trưng riêng. Khi biểu thị các tính chất như vậy, ta gọi cặp dây là một *transmission line* (đường dây truyền dẫn).

Chương này khám phá hành vi của đường dây truyền dẫn. Nhiều hiệu ứng đường dây truyền dẫn không xuất hiện ở mức đáng kể trong các mạch AC tần số lưới power (50 hoặc 60 Hz), hay trong các mạch DC liên tục, nên ta chưa phải bận tâm tới chúng trong việc học mạch điện cho tới giờ. Tuy nhiên, trong các mạch có tần số cao và/hoặc chiều dài cáp cực lớn, các hiệu ứng là rất đáng kể. Các ứng dụng thực tế của hiệu ứng đường dây truyền dẫn có rất nhiều trong mạch truyền thông tần số vô tuyến (radio-frequency) (“RF”), kể cả mạng máy tính, và trong các mạch tần số thấp (low-frequency) chịu các quá độ điện áp (“xung đột biến” (surges)) như sét đánh vào đường dây power.

## 14.2 Mạch điện và tốc độ ánh sáng

Giả sử ta có một mạch đơn giản một pin, một đèn (one-battery, one-lamp) được điều khiển bằng một công tắc. Khi công tắc đóng, đèn sáng ngay lập tức. Khi công tắc mở, đèn tắt ngay lập tức: (Hình 14.2)

Thực ra, đèn sợi đốt cần một khoảng thời gian ngắn để dây tóc nóng lên và phát sáng sau khi nhận được một dòng điện có độ lớn đủ để cấp điện cho nó, nên hiệu ứng không

![](images/p500_1.png)

Hình 14.2: Đèn có vẻ đáp ứng ngay lập tức với công tắc.

tức thời. Tuy nhiên, điều tôi muốn tập trung vào là tính tức thời của chính dòng điện, không phải thời gian đáp ứng của dây tóc đèn. Về mọi mục đích thực tế, tác động của công tắc là tức thời tại vị trí của đèn. Dù electron di chuyển qua dây rất chậm, hiệu ứng tổng thể của các electron đẩy nhau diễn ra ở tốc độ ánh sáng (khoảng 186,000 dặm mỗi *giây*!).

Tuy nhiên, điều gì sẽ xảy ra nếu dây dẫn power tới đèn dài 186,000 dặm? Vì ta biết các hiệu ứng của điện có tốc độ hữu hạn (dù rất nhanh), một bộ dây rất dài sẽ đưa một độ trễ thời gian vào mạch, làm chậm tác động của công tắc lên đèn: (Hình 14.3)

![](images/p500_2.png)

Hình 14.3: Ở tốc độ ánh sáng, đèn đáp ứng sau 1 giây.

Giả sử dây tóc đèn không cần thời gian nóng lên (warm-up), và không có điện trở dọc theo chiều dài 372,000 dặm của cả hai dây, đèn sẽ sáng lên khoảng một giây sau khi công tắc đóng. Dù việc chế tạo và vận hành các dây siêu dẫn dài 372,000 dặm sẽ gây ra những vấn đề thực tế khổng lồ, về lý thuyết điều đó là khả thi, nên “thí nghiệm tưởng tượng” này là hợp lệ. Khi công tắc được mở lại, đèn sẽ tiếp tục nhận power trong một giây sau khi công tắc mở, rồi mới ngừng được cấp điện (de-energize).

Một cách hình dung điều này là tưởng tượng các electron trong một conductor như các toa tàu trong một đoàn tàu: liên kết với nhau với một chút “độ chùng” hay “độ rơ” ở các khớp nối. Khi một toa (electron) bắt đầu di chuyển, nó đẩy toa phía trước và kéo toa phía sau, nhưng chỉ sau khi độ chùng ở các khớp nối được giải phóng. Do đó, chuyển động được truyền từ toa này sang toa khác (từ electron này sang electron khác) với vận tốc cực đại bị giới hạn bởi độ chùng khớp nối, dẫn tới sự truyền chuyển động từ đầu trái của đoàn tàu (mạch) tới đầu phải nhanh hơn nhiều so với tốc độ thực tế của các toa (electron): (Hình 14.4)

![](images/p501_1.png)

Hình 14.4: Chuyển động được truyền lần lượt từ toa này sang toa kế tiếp.

Một phép so sánh khác, có lẽ phù hợp hơn với chủ đề đường dây truyền dẫn, là sóng trên mặt nước. Giả sử một vật phẳng hình bức tường (wall-shaped) đột ngột được di chuyển theo phương ngang dọc mặt nước, để tạo ra một con sóng phía trước nó. Con sóng sẽ lan truyền khi các phân tử nước va vào nhau, truyền chuyển động sóng dọc mặt nước nhanh hơn nhiều so với tốc độ di chuyển thực tế của chính các phân tử nước: (Hình 14.5)

Tương tự, sự “ghép nối” chuyển động electron lan truyền xấp xỉ ở tốc độ ánh sáng, dù bản thân các electron không di chuyển nhanh như vậy. Trong một mạch rất dài, tốc độ “ghép nối” này sẽ trở nên đáng chú ý với người quan sát dưới dạng một độ trễ thời gian ngắn giữa tác động của công tắc và tác động của đèn.

- **ÔN TẬP:**
- Trong một mạch điện, các hiệu ứng của chuyển động electron lan truyền xấp xỉ ở tốc độ ánh sáng, dù electron trong các conductor không di chuyển với vận tốc gần bằng như vậy.

## 14.3 Trở kháng đặc tính

Tuy nhiên, giả sử ta có một bộ dây song song có chiều dài *vô hạn*, không có đèn ở cuối. Điều gì sẽ xảy ra khi ta đóng công tắc? Vì không còn load ở cuối dây, mạch này hở. Liệu có hoàn toàn không có dòng điện? (Hình 14.6)

![](images/p502_1.png)

Hình 14.5: Chuyển động sóng trong nước.

![](images/p502_2.png)

Hình 14.6: Lái một đường dây truyền dẫn vô hạn.

Dù có thể tránh được điện trở dây nhờ dùng chất siêu dẫn trong “thí nghiệm tưởng tượng” này, ta không thể loại bỏ điện dung dọc theo chiều dài dây. *Bất kỳ* cặp conductor nào được ngăn cách bởi một môi trường cách điện đều tạo ra điện dung giữa các conductor đó: (Hình 14.7)

![](images/p503_1.png)

Hình 14.7: Mạch tương đương cho thấy điện dung ký sinh giữa các conductor.

Điện áp đặt giữa hai conductor tạo ra một điện trường giữa các conductor đó. Năng lượng được tích trữ trong điện trường này, và sự tích trữ năng lượng này dẫn tới sự chống lại thay đổi điện áp. Phản ứng của một điện dung chống lại thay đổi điện áp được mô tả bằng phương trình i = C(de/dt), cho ta biết dòng điện sẽ được tiêu thụ tỷ lệ với tốc độ thay đổi điện áp theo thời gian. Do đó, khi công tắc đóng, điện dung giữa các conductor sẽ phản ứng chống lại sự tăng điện áp đột ngột bằng cách nạp điện và tiêu thụ dòng điện từ nguồn. Theo phương trình, một sự tăng tức thời của điện áp đặt vào (như do đóng công tắc hoàn hảo tạo ra) sẽ sinh ra một dòng điện nạp vô hạn.

Tuy nhiên, dòng điện mà một cặp dây song song tiêu thụ sẽ không vô hạn, vì có trở kháng nối tiếp dọc theo dây do điện cảm. (Hình 14.8) Hãy nhớ rằng dòng điện qua *bất kỳ* conductor nào cũng tạo ra một từ trường có độ lớn tỷ lệ. Năng lượng được tích trữ trong từ trường này, (Hình 14.9) và sự tích trữ năng lượng này dẫn tới sự chống lại thay đổi dòng điện. Mỗi dây tạo ra một từ trường khi nó mang dòng điện nạp cho điện dung giữa các dây, và khi làm vậy nó gây sụt áp theo phương trình điện cảm e = L(di/dt). Sụt áp này giới hạn tốc độ thay đổi (rate-of-change) điện áp trên điện dung phân bố, khiến dòng điện không bao giờ đạt tới độ lớn vô hạn:

Vì các electron trong hai dây truyền chuyển động qua lại cho nhau ở tốc độ gần bằng tốc độ ánh sáng, “mặt sóng” (wave front) của thay đổi điện áp và dòng điện sẽ lan truyền dọc theo chiều dài dây với cùng vận tốc đó, dẫn tới việc điện dung và điện cảm phân bố lần lượt được nạp dần tới điện áp và dòng điện đầy đủ, như thế này: (Hình 14.10, 14.11, 14.12, 14.13)

Kết quả cuối cùng của các tương tác này là một dòng điện không đổi có độ lớn giới hạn qua nguồn pin. Vì dây dài vô hạn, điện dung phân bố của chúng sẽ không bao giờ được nạp đầy tới điện áp nguồn, và điện cảm phân bố của chúng sẽ không bao giờ cho phép dòng điện nạp không giới hạn. Nói cách khác, cặp dây này sẽ tiêu thụ dòng điện từ nguồn chừng nào công tắc còn đóng, hoạt động như một load không đổi. Các dây không còn đơn thuần là conductor dẫn dòng điện và mang điện áp, mà giờ tự chúng tạo thành một linh kiện mạch,

![](images/p504_1.png)

Hình 14.8: Mạch tương đương cho thấy điện dung và điện cảm ký sinh.

![](images/p504_2.png)

Hình 14.9: Điện áp nạp điện dung, dòng điện nạp điện cảm.

![](images/p504_3.png)

Hình 14.10: Đường dây truyền dẫn chưa được nạp.

![](images/p505_1.png)

Hình 14.11: Sóng bắt đầu lan truyền.

![](images/p505_2.png)

Hình 14.12: Sóng tiếp tục lan truyền.

![](images/p505_3.png)

Hình 14.13: Lan truyền ở tốc độ ánh sáng.

với những đặc tính riêng. Hai dây không còn đơn thuần là *một cặp conductor*, mà là một *đường dây truyền dẫn* (transmission line).

Là một load không đổi, đáp ứng của đường dây truyền dẫn với điện áp đặt vào mang tính điện trở chứ không phải điện kháng, dù chỉ gồm thuần điện cảm và điện dung (giả sử dây siêu dẫn có điện trở bằng không). Ta có thể nói vậy vì từ góc nhìn của pin, không có khác biệt nào giữa một resistor tiêu tán năng lượng mãi mãi và một đường dây truyền dẫn vô hạn hấp thụ năng lượng mãi mãi. Trở kháng (điện trở) của đường dây này tính bằng ohm được gọi là *characteristic impedance* (trở kháng đặc tính), và nó được xác định bởi hình học của hai conductor. Với đường dây hai dây song song (parallel-wire) cách điện bằng không khí, trở kháng đặc tính có thể được tính như sau:

![](images/p506_1.png)

Nếu đường dây truyền dẫn có cấu tạo đồng trục, trở kháng đặc tính tuân theo một phương trình khác:

![](images/p506_2.png)

Trong cả hai phương trình, phải dùng cùng đơn vị đo cho cả hai số hạng của phân số. Nếu vật liệu cách điện không phải không khí (hay chân không), cả trở kháng đặc tính lẫn vận tốc lan truyền sẽ bị ảnh hưởng. Tỷ số giữa vận tốc lan truyền thực của một đường dây truyền dẫn và tốc độ ánh sáng trong chân không được gọi là *velocity factor* (hệ số vận tốc) của đường dây đó.

Hệ số vận tốc chỉ phụ thuộc vào độ điện thẩm tương đối của vật liệu cách điện (còn được biết là *dielectric constant*, hằng số điện môi), được định nghĩa là tỷ số giữa độ điện thẩm điện trường của một vật liệu với độ điện thẩm của chân không tuyệt đối. Hệ số vận tốc của bất kỳ loại cáp nào – đồng trục hay loại khác – có thể được tính khá đơn giản bằng công thức sau:

![](images/p507_1.png)

Trở kháng đặc tính còn được biết là *natural impedance* (trở kháng tự nhiên), và nó chỉ điện trở tương đương của một đường dây truyền dẫn nếu nó dài vô hạn, do điện dung và điện cảm phân bố khi các “sóng” điện áp và dòng điện lan truyền dọc theo chiều dài của nó với vận tốc lan truyền bằng một phần lớn nào đó của tốc độ ánh sáng.

Có thể thấy ở cả hai phương trình đầu tiên rằng trở kháng đặc tính (Z<sub>0</sub>) của một đường dây truyền dẫn tăng khi khoảng cách giữa các conductor tăng. Nếu các conductor được dịch ra xa nhau, điện dung phân bố sẽ giảm (khoảng cách giữa các “bản” capacitor lớn hơn), và điện cảm phân bố sẽ tăng (hai từ trường đối nghịch triệt tiêu nhau ít hơn). Điện dung song song ít hơn và điện cảm nối tiếp nhiều hơn dẫn tới dòng điện nhỏ hơn được đường dây tiêu thụ với bất kỳ lượng điện áp đặt vào nào, theo định nghĩa là một trở kháng lớn hơn. Ngược lại, đưa hai conductor lại gần nhau hơn làm tăng điện dung song song và giảm điện cảm nối tiếp. Cả hai thay đổi đều dẫn tới dòng điện tiêu thụ lớn hơn với một điện áp đặt vào nhất định, tương đương với trở kháng nhỏ hơn.

Không tính các hiệu ứng tiêu tán như “rò” điện môi và điện trở conductor, trở kháng đặc tính của một đường dây truyền dẫn bằng căn bậc hai của tỷ số giữa điện cảm trên một đơn vị chiều dài của đường dây và điện dung trên một đơn vị chiều dài của đường dây:

![](images/p507_2.png)

- **ÔN TẬP:**
- *Transmission line* (đường dây truyền dẫn) là một cặp conductor song song thể hiện một số đặc tính nhất định do điện dung và điện cảm phân bố dọc theo chiều dài của nó.
- Khi một điện áp đột ngột được đặt vào một đầu của đường dây truyền dẫn, cả một “sóng” điện áp lẫn một “sóng” dòng điện lan truyền dọc theo đường dây ở tốc độ gần bằng tốc độ ánh sáng.
- Nếu một điện áp DC được đặt vào một đầu của một đường dây truyền dẫn dài vô hạn, đường dây sẽ tiêu thụ dòng điện từ nguồn DC như thể nó là một điện trở không đổi.
- *Characteristic impedance* (trở kháng đặc tính) (Z<sub>0</sub>) của một đường dây truyền dẫn là điện trở mà nó sẽ thể hiện nếu nó dài vô hạn. Điều này hoàn toàn khác với điện trở rò của chất điện môi ngăn cách hai conductor, và điện trở kim loại của chính các dây. Trở kháng đặc tính chỉ là hàm của điện dung và điện cảm phân bố dọc theo chiều dài đường dây, và sẽ tồn tại ngay cả khi chất điện môi hoàn hảo (điện trở song song vô hạn) và các dây siêu dẫn (điện trở nối tiếp bằng không).
- *Velocity factor* (hệ số vận tốc) là một giá trị phân số liên hệ tốc độ lan truyền của một đường dây truyền dẫn với tốc độ ánh sáng trong chân không. Các giá trị nằm trong khoảng 0.66 tới 0.80 với các đường dây hai dây (two-wire) và cáp đồng trục thông thường. Với bất kỳ loại cáp nào, nó bằng nghịch đảo (1/x) của căn bậc hai độ điện thẩm tương đối của lớp cách điện cáp.

## 14.4 Đường dây truyền dẫn có chiều dài hữu hạn (Finite-length)

Một đường dây truyền dẫn có chiều dài vô hạn là một khái niệm trừu tượng thú vị, nhưng không thể có về mặt vật lý. Mọi đường dây truyền dẫn đều có một chiều dài hữu hạn nào đó, và do đó không hoạt động chính xác giống như một đường dây vô hạn. Nếu đoạn cáp 50 Ω “RG-58/U” mà tôi đo bằng ohmmeter nhiều năm trước dài vô hạn, tôi thực sự đã có thể đo được 50 Ω điện trở giữa conductor trong và conductor ngoài. Nhưng nó không dài vô hạn, nên nó đo được là “hở” (điện trở vô cùng).

Dù vậy, định mức trở kháng đặc tính của một đường dây truyền dẫn vẫn quan trọng ngay cả khi làm việc với chiều dài có hạn. Một thuật ngữ cũ hơn cho trở kháng đặc tính, mà tôi thích vì tính mô tả của nó, là *surge impedance* (trở kháng xung). Nếu một điện áp quá độ (một “xung đột biến”) được đặt vào đầu của một đường dây truyền dẫn, đường dây sẽ tiêu thụ một dòng điện tỷ lệ với độ lớn điện áp xung chia cho trở kháng xung của đường dây (I=E/Z). Quan hệ định luật Ohm đơn giản này giữa dòng điện và điện áp sẽ đúng trong một khoảng thời gian có hạn, nhưng không mãi mãi.

Nếu đầu cuối của một đường dây truyền dẫn bị hở mạch (open-circuited) – tức là để không nối – “sóng” dòng điện lan truyền dọc theo chiều dài đường dây sẽ phải dừng lại ở đầu cuối, vì electron không thể chạy ở nơi không có đường đi tiếp. Sự ngừng đột ngột của dòng điện ở đầu cuối đường dây gây ra một sự “dồn ứ” (pile-up) dọc theo chiều dài đường dây truyền dẫn, khi các electron lần lượt không có chỗ để đi. Hãy tưởng tượng một đoàn tàu chạy trên đường ray với độ chùng giữa các khớp nối toa: nếu toa đầu đột ngột đâm vào một rào chắn không thể dịch chuyển, nó sẽ dừng lại, khiến toa phía sau dừng lại ngay khi độ chùng của khớp nối thứ nhất hết, điều này khiến toa kế tiếp dừng lại ngay khi độ chùng của khớp nối kế tiếp hết, và cứ thế cho tới khi toa cuối cùng dừng lại. Đoàn tàu không dừng lại cùng lúc, mà theo trình tự từ toa đầu tới toa cuối: (Hình 14.14)

![](images/p509_1.png)

Hình 14.14: Sóng phản xạ.

Một tín hiệu lan truyền từ đầu nguồn (source-end) của đường dây truyền dẫn tới đầu load (load-end) được gọi là *incident wave* (sóng tới). Sự lan truyền của một tín hiệu từ đầu load (load-end) về đầu nguồn (source-end) (như điều đã xảy ra trong ví dụ này khi dòng điện gặp đầu cuối của một đường dây truyền dẫn hở mạch (open-circuited)) được gọi là *reflected wave* (sóng phản xạ).

Khi sự “dồn ứ” (pile-up) electron này lan truyền ngược về pin, dòng điện tại pin ngừng, và đường dây hoạt động như một mạch hở đơn giản. Tất cả điều này diễn ra rất nhanh với các đường dây truyền dẫn có chiều dài hợp lý, nên phép đo bằng ohmmeter không bao giờ phát hiện được khoảng thời gian ngắn mà đường dây thực sự hoạt động như một resistor. Với một sợi cáp dài một dặm (mile-long) có hệ số vận tốc 0.66 (vận tốc lan truyền tín hiệu bằng 66% tốc độ ánh sáng, hay 122,760 dặm mỗi giây), chỉ mất 1/122,760 giây (8.146 micro giây) để tín hiệu đi từ đầu này tới đầu kia. Để tín hiệu dòng điện tới đầu cuối đường dây và “phản xạ” về nguồn, thời gian khứ hồi (round-trip) gấp đôi con số này, tức 16.292 µs.

Các thiết bị đo tốc độ cao (High-speed) có thể phát hiện thời gian truyền này từ nguồn tới đầu cuối đường dây (line-end) và trở về nguồn, và có thể được dùng để xác định chiều dài cáp. Kỹ thuật này cũng có thể được dùng để xác định sự có mặt *và* vị trí của một chỗ đứt trên một hoặc cả hai conductor của cáp, vì dòng điện sẽ “phản xạ” khỏi chỗ đứt dây giống như khỏi đầu cuối của một sợi cáp hở mạch (open-circuited). Các thiết bị thiết kế cho mục đích này được gọi là *time-domain reflectometers* (máy đo phản xạ miền thời gian) (TDR). Nguyên lý cơ bản giống hệt với đo khoảng cách bằng sonar (range-finding): phát ra một xung âm thanh và đo thời gian để tiếng vọng quay về.

Một hiện tượng tương tự diễn ra nếu đầu cuối của một đường dây truyền dẫn bị ngắn mạch (short-circuited): khi mặt sóng (wave-front) điện áp tới đầu cuối đường dây, nó bị phản xạ ngược về nguồn, vì điện áp không thể tồn tại giữa hai điểm chung về điện. Khi sóng phản xạ này tới nguồn, nguồn thấy toàn bộ đường dây truyền dẫn như một ngắn mạch (short-circuit). Một lần nữa, điều này diễn ra nhanh như tốc độ tín hiệu có thể lan truyền khứ hồi (round-trip) dọc đường dây truyền dẫn với bất kỳ vận tốc nào mà vật liệu điện môi giữa các conductor của đường dây cho phép.

Một thí nghiệm đơn giản minh hoạ hiện tượng phản xạ sóng trong đường dây truyền dẫn. Cầm một đoạn dây thừng ở một đầu và “quất” nó bằng một chuyển động lên-xuống (up-and-down) nhanh của cổ tay. Có thể thấy một con sóng chạy dọc theo chiều dài dây thừng cho tới khi nó tiêu tán hoàn toàn do ma sát: (Hình 14.15)

![](images/p510_1.png)

Hình 14.15: Đường dây truyền dẫn có tổn hao.

Điều này tương tự một đường dây truyền dẫn dài có tổn hao bên trong: tín hiệu yếu dần đều khi nó lan truyền dọc theo chiều dài đường dây, không bao giờ phản xạ về nguồn. Tuy nhiên, nếu đầu xa của dây thừng được buộc chặt vào một vật rắn tại một điểm trước khi sóng tới tiêu tán hoàn toàn, một con sóng thứ hai sẽ bị phản xạ về tay bạn: (Hình 14.16)

![](images/p511_1.png)

Hình 14.16: Sóng phản xạ.

Thông thường, mục đích của một đường dây truyền dẫn là truyền năng lượng điện từ điểm này tới điểm khác. Ngay cả khi các tín hiệu chỉ nhằm mang thông tin, và không để cấp power cho một thiết bị load đáng kể nào, tình huống lý tưởng là toàn bộ năng lượng tín hiệu ban đầu đi từ nguồn tới load, rồi được load hấp thụ hoặc tiêu tán hoàn toàn để có tỷ số tín hiệu trên nhiễu (signal-to-noise) cực đại. Do đó, “tổn hao” dọc theo chiều dài đường dây truyền dẫn là không mong muốn, sóng phản xạ cũng vậy, vì năng lượng phản xạ là năng lượng không được cấp tới thiết bị cuối.

Có thể loại bỏ phản xạ khỏi đường dây truyền dẫn nếu trở kháng của load bằng đúng trở kháng đặc tính (“xung”) của đường dây. Ví dụ, một cáp đồng trục 50 Ω bị hở mạch (open-circuited) hoặc ngắn mạch (short-circuited) sẽ phản xạ toàn bộ năng lượng tới về nguồn. Tuy nhiên, nếu một resistor 50 Ω được nối ở đầu cuối cáp, sẽ không có năng lượng phản xạ, toàn bộ năng lượng tín hiệu được resistor tiêu tán.

Điều này hoàn toàn hợp lý nếu ta quay lại ví dụ đường dây truyền dẫn giả định dài vô hạn (infinite-length). Một đường dây truyền dẫn có trở kháng đặc tính 50 Ω và dài vô hạn hoạt động giống hệt một điện trở 50 Ω khi đo từ một đầu. (Hình 14.17) Nếu ta cắt đường dây này thành một chiều dài hữu hạn nào đó, nó sẽ hoạt động như một resistor 50 Ω với một nguồn điện áp DC không đổi trong một thời gian ngắn, nhưng rồi hoạt động như một mạch hở (open-) hay ngắn mạch (short-circuit), tuỳ theo tình trạng ta để đầu bị cắt của đường dây: hở (Hình 14.18) hay ngắn mạch. (Hình 14.19) Tuy nhiên, nếu ta *terminate* (kết cuối) đường dây bằng một resistor 50 Ω, đường dây sẽ lại hoạt động như một resistor 50 Ω, mãi mãi: giống như thể nó lại dài vô hạn: (Hình 14.20)

![](images/p512_1.png)

Hình 14.17: Đường dây truyền dẫn vô hạn trông như resistor.

![](images/p512_2.png)

Hình 14.18: Đường truyền một dặm.

Về bản chất, một resistor kết cuối có giá trị bằng trở kháng tự nhiên của đường dây truyền dẫn làm cho đường dây “trông như” dài vô hạn từ góc nhìn của nguồn, vì resistor có khả năng tiêu tán năng lượng mãi mãi giống như một đường dây truyền dẫn dài vô hạn có thể hấp thụ năng lượng mãi mãi.

Sóng phản xạ cũng sẽ xuất hiện nếu điện trở kết cuối không bằng chính xác trở kháng đặc tính của đường dây truyền dẫn, chứ không chỉ khi đường dây để không nối (hở) hay bị nối tắt (ngắn mạch). Dù năng lượng phản xạ sẽ không toàn phần với một trở kháng kết cuối hơi lệch, nó sẽ là một phần. Điều này xảy ra bất kể điện trở kết cuối *lớn hơn* hay *nhỏ hơn* trở kháng đặc tính của đường dây.

![](images/p513_1.png)

Hình 14.19: Đường dây truyền dẫn bị ngắn mạch.

![](images/p513_2.png)

Hình 14.20: Đường dây được kết cuối bằng trở kháng đặc tính.

Phản xạ lại (Re-reflections) của một sóng phản xạ cũng có thể xảy ra tại *đầu nguồn* của một đường dây truyền dẫn, nếu trở kháng trong của nguồn (trở kháng tương đương Thevenin) không bằng chính xác trở kháng đặc tính của đường dây. Một sóng phản xạ quay về nguồn sẽ được tiêu tán hoàn toàn nếu trở kháng nguồn khớp với trở kháng đường dây, nhưng sẽ bị phản xạ ngược về phía đầu cuối đường dây như một sóng tới khác, ít nhất là một phần, nếu trở kháng nguồn không khớp với đường dây. Kiểu phản xạ này có thể đặc biệt gây rắc rối, vì nó làm cho trông như nguồn đã phát thêm một xung khác.

- **ÔN TẬP:**
- Trở kháng đặc tính còn được biết là *surge impedance* (trở kháng xung), do hành vi mang tính điện trở tạm thời của đường dây truyền dẫn ở bất kỳ chiều dài nào.
- Một đường dây truyền dẫn có chiều dài hữu hạn (finite-length) sẽ trông với một nguồn điện áp DC như một điện trở không đổi trong một thời gian ngắn, rồi như trở kháng kết cuối của đường dây, dù đó là trở kháng nào. Vì vậy, một sợi cáp hở đầu (open-ended) đơn giản đo được “hở” khi đo bằng ohmmeter, và “ngắn mạch” khi đầu cuối của nó bị ngắn mạch (short-circuited).
- Một tín hiệu quá độ (“xung đột biến”) đặt vào một đầu của đường dây truyền dẫn hở đầu (open-ended) hoặc ngắn mạch (short-circuited) sẽ “phản xạ” khỏi đầu xa của đường dây dưới dạng một sóng thứ cấp. Một tín hiệu đi trên đường dây truyền dẫn từ nguồn tới load được gọi là *incident wave* (sóng tới); một tín hiệu “dội” khỏi đầu cuối đường dây truyền dẫn, đi từ load về nguồn, được gọi là *reflected wave* (sóng phản xạ).
- Sóng phản xạ cũng sẽ xuất hiện trong các đường dây truyền dẫn được kết cuối bằng các resistor không khớp chính xác với trở kháng đặc tính.
- Một đường dây truyền dẫn có chiều dài hữu hạn (finite-length) có thể được làm cho trông như dài vô hạn nếu được kết cuối bằng một resistor có giá trị bằng trở kháng đặc tính của đường dây. Điều này loại bỏ mọi phản xạ tín hiệu.
- Một sóng phản xạ có thể bị phản xạ lại (re-reflected) khỏi đầu nguồn (source-end) của đường dây truyền dẫn nếu trở kháng trong của nguồn không khớp với trở kháng đặc tính của đường dây. Sóng phản xạ lại (re-reflected) này tất nhiên sẽ trông như một tín hiệu xung khác được phát từ nguồn.

## 14.5 Đường dây truyền dẫn “dài” và “ngắn”

Trong các mạch DC và AC tần số thấp (low-frequency), trở kháng đặc tính của các dây song song thường bị bỏ qua. Điều này bao gồm cả việc dùng cáp đồng trục trong các mạch thiết bị đo, thường được dùng để bảo vệ các tín hiệu điện áp yếu khỏi bị hỏng bởi “nhiễu” cảm ứng do điện trường và từ trường ký sinh gây ra. Đó là do khoảng thời gian tương đối ngắn mà phản xạ diễn ra trên đường dây, so với chu kỳ của các dạng sóng hay xung của các tín hiệu quan trọng trong mạch. Như ta đã thấy ở phần trước, nếu một đường dây truyền dẫn được nối với một nguồn điện áp DC, nó sẽ hoạt động như một resistor có giá trị bằng trở kháng đặc tính của đường dây chỉ trong khoảng thời gian để xung tới tới đầu cuối đường dây và quay trở lại dưới dạng xung phản xạ, về nguồn. Sau thời gian đó (chỉ 16.292 µs ngắn ngủi với sợi cáp đồng trục dài một dặm (mile-long) của ví dụ trước), nguồn chỉ “thấy” trở kháng kết cuối, bất kể nó là gì.

Nếu mạch đang xét xử lý power AC tần số thấp (low-frequency), những độ trễ thời gian ngắn như vậy mà đường dây truyền dẫn đưa vào giữa lúc nguồn AC xuất ra một đỉnh điện áp và lúc nguồn “thấy” đỉnh đó được trở kháng kết cuối đặt tải (thời gian khứ hồi (round-trip) để sóng tới tới đầu cuối đường dây và phản xạ về nguồn) ít có ý nghĩa. Dù ta biết rằng độ lớn tín hiệu dọc theo chiều dài đường dây không bằng nhau tại bất kỳ thời điểm nào do tín hiệu lan truyền ở (gần) tốc độ ánh sáng, độ lệch pha thực tế giữa tín hiệu đầu đường dây (start-of-line) và cuối đường dây (end-of-line) là không đáng kể, vì sự lan truyền theo chiều dài đường dây (line-length) diễn ra trong một phần rất nhỏ của chu kỳ dạng sóng AC. Về mọi mục đích thực tế, ta có thể nói rằng điện áp dọc theo mọi điểm tương ứng trên một đường dây hai conductor (two-conductor) tần số thấp (low-frequency) là bằng nhau và cùng pha (in-phase) với nhau tại bất kỳ thời điểm nào.

Trong những trường hợp này, ta có thể nói rằng các đường dây truyền dẫn đang xét là *ngắn về điện* (electrically short), vì các hiệu ứng lan truyền của chúng nhanh hơn nhiều so với chu kỳ của các tín hiệu được dẫn. Ngược lại, một đường dây *dài về điện* (electrically long) là đường dây mà thời gian lan truyền là một phần lớn hay thậm chí một bội số của chu kỳ tín hiệu. Một đường dây “dài” thường được coi là đường dây mà dạng sóng tín hiệu của nguồn hoàn thành ít nhất một phần tư chu kỳ (quarter-cycle) (90<sup>o</sup> “quay”) trước khi tín hiệu tới tới đầu cuối đường dây. Cho tới chương này trong bộ sách *Lessons In Electric Circuits*, mọi đường dây nối đều được giả định là ngắn về điện.

Để đặt điều này vào bối cảnh, ta cần biểu thị khoảng cách mà một tín hiệu điện áp hay dòng điện đi được dọc theo đường dây truyền dẫn trong quan hệ với tần số nguồn của nó. Một dạng sóng AC có tần số 60 Hz hoàn thành một chu kỳ trong 16.66 ms. Ở tốc độ ánh sáng (186,000 dặm/s), điều này tương đương với khoảng cách 3100 dặm mà một tín hiệu điện áp hay dòng điện sẽ lan truyền trong thời gian đó. Nếu hệ số vận tốc của đường dây truyền dẫn nhỏ hơn 1, vận tốc lan truyền sẽ nhỏ hơn 186,000 dặm mỗi giây, và khoảng cách giảm theo cùng hệ số. Nhưng ngay cả khi ta dùng hệ số vận tốc của cáp đồng trục ở ví dụ trước (0.66), khoảng cách vẫn rất dài, 2046 dặm! Khoảng cách nào ta tính được cho một tần số nhất định được gọi là *wavelength* (bước sóng) của tín hiệu.

Một công thức đơn giản để tính bước sóng như sau:

![](images/p515_1.png)

Chữ Hy Lạp viết thường (lower-case) “lambda” (λ) biểu diễn bước sóng, theo đơn vị chiều dài nào được dùng trong con số vận tốc (nếu là dặm mỗi giây, thì bước sóng tính bằng dặm; nếu là mét mỗi giây, thì bước sóng tính bằng mét). Vận tốc lan truyền thường là tốc độ ánh sáng khi tính bước sóng tín hiệu trong không khí hay chân không, nhưng sẽ nhỏ hơn nếu đường dây truyền dẫn có hệ số vận tốc nhỏ hơn 1.

Nếu một đường dây “dài” được coi là đường dây có chiều dài ít nhất 1/4 bước sóng, bạn có thể thấy vì sao mọi đường dây nối trong các mạch thảo luận cho tới giờ đều được giả định là “ngắn”. Với một hệ thống power AC 60 Hz, đường dây power sẽ phải dài quá 775 dặm thì hiệu ứng thời gian lan truyền mới trở nên đáng kể. Cáp nối một bộ khuếch đại âm thanh với loa sẽ phải dài trên 4.65 dặm thì phản xạ trên đường dây mới ảnh hưởng đáng kể tới một tín hiệu âm thanh 10 kHz!

Tuy nhiên, khi làm việc với các hệ thống tần số vô tuyến (radio-frequency), chiều dài đường dây truyền dẫn không hề nhỏ nhặt. Hãy xét một tín hiệu vô tuyến 100 MHz: bước sóng của nó chỉ 9.8202 feet, ngay cả ở vận tốc lan truyền đầy đủ của ánh sáng (186,000 dặm/s). Một đường dây truyền dẫn mang tín hiệu này không cần dài hơn khoảng 2-1/2 feet là đã được coi là “dài”! Với hệ số vận tốc cáp 0.66, chiều dài tới hạn này co lại còn 1.62 feet.

Khi một nguồn điện được nối với load qua một đường dây truyền dẫn “ngắn”, trở kháng của load chi phối mạch. Nghĩa là, khi đường dây ngắn, trở kháng đặc tính của chính nó ít ảnh hưởng tới hành vi của mạch. Ta thấy điều này khi kiểm tra cáp đồng trục bằng ohmmeter: cáp đo được “hở” từ conductor giữa tới conductor ngoài nếu đầu cáp để không kết cuối. Dù đường dây hoạt động như một resistor trong một khoảng thời gian rất ngắn sau khi nối meter (khoảng 50 Ω với cáp RG-58/U), ngay sau đó nó hoạt động như một “mạch hở” đơn giản: trở kháng của đầu hở của đường dây. Vì thời gian đáp ứng tổng hợp của ohmmeter và người dùng nó *vượt xa* thời gian lan truyền khứ hồi (round-trip) dọc cáp, cáp là “ngắn về điện” với ứng dụng này, và ta chỉ ghi nhận được trở kháng kết cuối (load). Chính tốc độ cực lớn của tín hiệu lan truyền khiến ta không thể phát hiện trở kháng quá độ 50 Ω của cáp bằng ohmmeter.

Nếu ta dùng cáp đồng trục để dẫn một điện áp hay dòng điện DC tới load, và không có linh kiện nào trong mạch có khả năng đo hay đáp ứng đủ nhanh để “nhận ra” một sóng phản xạ, cáp được coi là “ngắn về điện” và trở kháng của nó không liên quan tới chức năng mạch. Hãy để ý tính “ngắn” về điện của một sợi cáp là tương đối theo ứng dụng: trong một mạch DC nơi giá trị điện áp và dòng điện thay đổi chậm, gần như bất kỳ chiều dài vật lý nào của cáp cũng được coi là “ngắn” xét về trở kháng đặc tính và sóng phản xạ. Tuy nhiên, lấy cùng chiều dài cáp đó và dùng nó để dẫn một tín hiệu AC tần số cao (high-frequency) có thể dẫn tới một đánh giá rất khác về tính “ngắn” của sợi cáp đó!

Khi một nguồn được nối với load qua một đường dây truyền dẫn “dài”, trở kháng đặc tính của chính đường dây chi phối hơn trở kháng load trong việc xác định hành vi mạch. Nói cách khác, một đường dây “dài” về điện hoạt động như linh kiện chính trong mạch, các đặc tính của chính nó lấn át đặc tính của load. Với một nguồn nối vào một đầu cáp và một load nối vào đầu kia, dòng điện tiêu thụ từ nguồn chủ yếu là hàm của đường dây chứ không phải load. Điều này càng đúng khi đường dây truyền dẫn càng dài. Hãy xét sợi cáp 50 Ω giả định dài vô hạn của ta, chắc chắn là ví dụ tối thượng về một đường dây truyền dẫn “dài”: bất kể ta nối loại load nào vào một đầu của đường dây này, nguồn (nối vào đầu kia) sẽ chỉ thấy 50 Ω trở kháng, vì chiều dài vô hạn của đường dây khiến tín hiệu *không bao giờ tới được* đầu có nối load. Trong kịch bản này, trở kháng đường dây hoàn toàn quyết định hành vi mạch, khiến load hoàn toàn không liên quan.

Cách hiệu quả nhất để giảm thiểu ảnh hưởng của chiều dài đường dây truyền dẫn tới hành vi mạch là phối hợp trở kháng đặc tính của đường dây với trở kháng load. Nếu trở kháng load bằng trở kháng đường dây, thì *bất kỳ* nguồn tín hiệu nào nối vào đầu kia của đường dây cũng sẽ “thấy” cùng một trở kháng, và sẽ bị tiêu thụ cùng một lượng dòng điện, bất kể chiều dài đường dây. Trong điều kiện phối hợp trở kháng hoàn hảo này, chiều dài đường dây chỉ ảnh hưởng tới độ trễ thời gian từ lúc tín hiệu rời nguồn tới lúc tín hiệu tới load. Tuy nhiên, phối hợp hoàn hảo trở kháng đường dây và load không phải lúc nào cũng thực tế hay khả thi.

Phần tiếp theo thảo luận các hiệu ứng của đường dây truyền dẫn “dài”, đặc biệt khi chiều dài đường dây tình cờ khớp với các phân số hay bội số cụ thể của bước sóng tín hiệu.

- **ÔN TẬP:**
- Cáp đồng trục đôi khi được dùng trong các mạch DC và AC tần số thấp (low-frequency) cũng như trong các mạch tần số cao (high-frequency), nhờ khả năng miễn nhiễm tuyệt vời với “nhiễu” cảm ứng mà nó mang lại cho tín hiệu.
- Khi chu kỳ của một tín hiệu điện áp hay dòng điện được truyền vượt xa thời gian lan truyền của một đường dây truyền dẫn, đường dây được coi là *ngắn về điện* (electrically short). Ngược lại, khi thời gian lan truyền là một phần lớn hay bội số của chu kỳ tín hiệu, đường dây được coi là *dài về điện* (electrically long).
- *Wavelength* (bước sóng) của một tín hiệu là khoảng cách vật lý mà nó sẽ lan truyền trong khoảng thời gian một chu kỳ. Bước sóng được tính bằng công thức λ=v/f, trong đó “λ” là bước sóng, “v” là vận tốc lan truyền, và “f” là tần số tín hiệu.
- Một quy tắc kinh nghiệm (rule-of-thumb) cho tính “ngắn” của đường dây truyền dẫn là đường dây phải dài ít nhất 1/4 bước sóng thì mới được coi là “dài”.
- Trong một mạch có đường dây “ngắn”, trở kháng kết cuối (load) chi phối hành vi mạch. Nguồn về thực chất không thấy gì ngoài trở kháng của load, không tính các tổn hao điện trở trong đường dây truyền dẫn.
- Trong một mạch có đường dây “dài”, trở kháng đặc tính của chính đường dây chi phối hành vi mạch. Ví dụ tối thượng của điều này là một đường dây truyền dẫn dài vô hạn: vì tín hiệu sẽ *không bao giờ* tới được trở kháng load, nguồn chỉ “thấy” trở kháng đặc tính của cáp.
- Khi một đường dây truyền dẫn được kết cuối bằng một load khớp chính xác với trở kháng của nó, không có sóng phản xạ và do đó không có vấn đề gì với chiều dài đường dây.

## 14.6 Sóng đứng và cộng hưởng

Bất cứ khi nào có sự không khớp trở kháng giữa đường dây truyền dẫn và load, phản xạ sẽ xảy ra. Nếu tín hiệu tới là một dạng sóng AC liên tục, các phản xạ này sẽ trộn với phần dạng sóng tới đang đến để tạo ra các dạng sóng đứng yên gọi là *standing waves* (sóng đứng).

Hình minh hoạ sau cho thấy một dạng sóng tới hình tam giác (triangle-shaped) biến thành một phản xạ ảnh gương (mirror-image) khi tới đầu không kết cuối của đường dây. Đường dây truyền dẫn trong chuỗi minh hoạ này được vẽ là một đường đậm duy nhất thay vì một cặp dây, cho đơn giản. Sóng tới được vẽ đi từ trái sang phải, còn sóng phản xạ đi từ phải sang trái: (Hình 14.21)

Nếu ta cộng hai dạng sóng lại với nhau, ta thấy một dạng sóng thứ ba, đứng yên, được tạo ra dọc theo chiều dài đường dây: (Hình 14.22)

Thực tế, sóng “đứng” thứ ba này biểu diễn điện áp duy nhất dọc theo đường dây, là tổng đại diện của các sóng điện áp tới và phản xạ. Nó dao động về độ lớn tức thời, nhưng không lan truyền dọc chiều dài cáp như các dạng sóng tới hay phản xạ tạo ra nó. Hãy để ý các chấm dọc theo chiều dài đường dây đánh dấu các điểm “không” của sóng đứng

![](images/p518_1.png)

Hình 14.21: Sóng tới phản xạ khỏi đầu cuối của đường dây truyền dẫn không kết cuối.

![](images/p519_1.png)

Hình 14.22: Tổng của sóng tới và sóng phản xạ là một sóng đứng yên.

(nơi sóng tới và sóng phản xạ triệt tiêu nhau), và các điểm đó không bao giờ thay đổi vị trí: (Hình 14.23)

![](images/p520_1.png)

Hình 14.23: Sóng đứng không lan truyền dọc theo đường dây truyền dẫn.

Sóng đứng rất phổ biến trong thế giới vật lý. Hãy xét một sợi dây đàn hay dây thừng, bị rung ở một đầu, và được buộc chặt ở đầu kia (chỉ trình bày một nửa chu kỳ (half-cycle) chuyển động của tay, đang đi xuống): (Hình 14.24)

Cả các nút (điểm có ít hoặc không có dao động) lẫn các bụng (điểm dao động cực đại) đều giữ cố định dọc theo chiều dài sợi dây đàn hay dây thừng. Hiệu ứng rõ nhất khi đầu tự do được rung ở đúng tần số. Các dây đàn được gảy thể hiện cùng hành vi “sóng đứng”, với các “nút” dao động cực đại và cực tiểu dọc theo chiều dài của chúng. Khác biệt chính giữa dây đàn được gảy và dây được rung là dây đàn được gảy tự cung cấp tần số dao động “đúng” của nó để tối đa hoá hiệu ứng sóng đứng (standing-wave): (Hình 14.25)

Gió thổi qua một ống hở đầu (open-ended) cũng tạo ra sóng đứng; lần này, sóng là dao động của các phân tử không khí (âm thanh) trong ống chứ không phải dao động của một vật rắn. Sóng đứng kết thúc ở một nút (biên độ cực tiểu) hay một bụng (biên độ cực đại) tuỳ thuộc vào đầu kia của ống hở hay kín: (Hình 14.26)

Đầu ống kín phải là một nút sóng, còn đầu ống hở phải là một bụng. Tương tự, đầu được neo của một dây đang dao động phải là một nút, còn đầu tự do (nếu có) phải là một bụng.

Hãy để ý rằng có nhiều hơn một bước sóng phù hợp để tạo ra sóng đứng của

![](images/p521_1.png)

Hình 14.24: Sóng đứng trên dây thừng.

![](images/p521_2.png)

Hình 14.25: Sóng đứng trên dây đàn được gảy.

![](images/p522_1.png)

Hình 14.26: Sóng âm đứng trong các ống hở đầu.

không khí dao động trong ống, khớp chính xác với các điểm đầu của ống. Điều này đúng với mọi hệ sóng đứng (standing-wave): sóng đứng sẽ cộng hưởng với hệ ở bất kỳ tần số (bước sóng) nào tương ứng với các điểm nút/bụng của hệ. Một cách nói khác là có nhiều tần số cộng hưởng với bất kỳ hệ nào hỗ trợ sóng đứng.

Mọi tần số cao hơn đều là bội số nguyên (integer-multiples) của tần số thấp nhất (cơ bản) của hệ. Chuỗi tuần tự các hài từ tần số cộng hưởng này tới tần số kế tiếp xác định các tần số *overtone* (bội âm) của hệ: (Hình 14.27)

![](images/p523_1.png)

Hình 14.27: Các hài (bội âm) trong ống hở đầu

Các tần số thực tế (đo bằng Hertz) của bất kỳ hài hay bội âm nào trong số này phụ thuộc vào chiều dài vật lý của ống và vận tốc lan truyền của sóng, tức tốc độ âm thanh trong không khí.

Vì đường dây truyền dẫn hỗ trợ sóng đứng, và buộc các sóng này có nút và bụng tuỳ theo loại trở kháng kết cuối ở đầu load, chúng cũng thể hiện cộng hưởng ở các tần số được xác định bởi chiều dài vật lý và vận tốc lan truyền. Tuy nhiên, cộng hưởng đường dây truyền dẫn phức tạp hơn một chút so với cộng hưởng của dây đàn hay của không khí trong ống, vì ta phải xét cả sóng điện áp lẫn sóng dòng điện.

Sự phức tạp này được làm cho dễ hiểu hơn nhờ mô phỏng máy tính. Để bắt đầu, hãy xem xét một nguồn, đường dây truyền dẫn và load được phối hợp hoàn hảo. Mọi linh kiện đều có trở kháng 75 Ω: (Hình 14.28)

Dùng SPICE để mô phỏng mạch, ta sẽ khai báo đường dây truyền dẫn (`t1`) với trở kháng đặc tính 75 Ω (`z0=75`) và độ trễ lan truyền 1 micro giây (`td=1u`). Đây là một cách thuận tiện để biểu thị chiều dài vật lý của một đường dây truyền dẫn: khoảng thời gian để một sóng lan truyền hết chiều dài của nó. Nếu đây là một sợi cáp 75 Ω thực – có lẽ là cáp đồng trục loại “RG-59B/U”, loại thường dùng để phân phối truyền hình cáp – với hệ số vận tốc 0.66, nó sẽ dài khoảng 648 feet. Vì 1 µs là chu kỳ của một

![](images/p524_1.png)

Hình 14.28: Đường dây truyền dẫn được phối hợp hoàn hảo.

tín hiệu 1 MHz, tôi sẽ chọn quét tần số của nguồn AC từ (gần) không tới con số đó, để xem hệ phản ứng thế nào khi chịu các tín hiệu từ DC tới 1 bước sóng.

Đây là netlist SPICE cho mạch trình bày ở trên:

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=75 td=1u
rload 3 0 75
.ac lin 101 1m 1meg
* Using ‘‘Nutmeg’’ program to plot analysis
.end
```

Chạy mô phỏng này và vẽ sụt áp trên trở kháng nguồn (như một chỉ thị dòng điện), điện áp nguồn, điện áp ở đầu nguồn (source-end) của đường dây, và điện áp load, ta thấy điện áp nguồn – được trình bày là `vm(1)` (độ lớn điện áp giữa node 1 và điểm ground ngầm định là node 0) trên đồ thị – ghi một giá trị ổn định 1 volt, trong khi mọi điện áp khác ghi ổn định 0.5 volt: (Hình 14.29)

![](images/p524_2.png)

Hình 14.29: Không có cộng hưởng trên đường dây truyền dẫn được phối hợp.

Trong một hệ mà mọi trở kháng đều được phối hợp hoàn hảo, không thể có sóng đứng, và do đó không có “đỉnh” hay “đáy” cộng hưởng nào trong Bode plot.

Giờ hãy đổi trở kháng load thành 999 MΩ, để mô phỏng một đường dây truyền dẫn hở đầu (open-ended). (Hình 14.30) Giờ ta chắc chắn sẽ thấy một số phản xạ trên đường dây khi tần số được quét từ 1 mHz tới 1 MHz: (Hình 14.31)

![](images/p525_1.png)

Hình 14.30: Đường dây truyền dẫn hở đầu.

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=75 td=1u
rload 3 0 999meg
.ac lin 101 1m 1meg
* Using ‘‘Nutmeg’’ program to plot analysis
.end
```

![](images/p525_2.png)

Hình 14.31: Cộng hưởng trên đường dây truyền dẫn hở.

Ở đây, cả điện áp nguồn `vm(1)` lẫn điện áp ở đầu load (load-end) của đường dây `vm(3)` đều giữ ổn định ở 1 volt. Các điện áp khác lõm xuống và đạt đỉnh ở các tần số khác nhau trên dải quét từ 1 mHz tới 1 MHz. Có năm điểm đáng chú ý dọc trục ngang của phép phân tích: 0 Hz, 250 kHz, 500 kHz, 750 kHz và 1 MHz. Ta sẽ xem xét từng điểm về điện áp và dòng điện tại các điểm khác nhau của mạch.

Tại 0 Hz (thực ra là 1 mHz), tín hiệu thực tế là DC, và mạch hoạt động gần như khi có một nguồn pin DC 1 volt (1-volt). Không có dòng điện trong mạch, như chỉ thị bởi sụt áp bằng không trên trở kháng nguồn (Z<sub>source</sub>: `vm(1,2)`), và toàn bộ điện áp nguồn có mặt ở đầu nguồn (source-end) của đường dây truyền dẫn (điện áp đo giữa node 2 và node 0: `vm(2)`). (Hình 14.32)

![](images/p526_1.png)

Hình 14.32: Tại f=0: đầu vào: V=1, I=0; đầu cuối: V=1, I=0.

Tại 250 kHz, ta thấy điện áp bằng không và dòng điện cực đại ở đầu nguồn (source-end) của đường dây truyền dẫn, nhưng vẫn có điện áp đầy đủ ở đầu load (load-end): (Hình 14.33)

![](images/p526_2.png)

Hình 14.33: Tại f=250 KHz: đầu vào: V=0, I=13.33 mA; đầu cuối: V=1 I=0.

Có thể bạn đang thắc mắc, làm sao điều này có thể xảy ra? Làm sao ta có thể có toàn bộ điện áp nguồn ở đầu hở của đường dây trong khi điện áp ở lối vào của nó bằng không? Câu trả lời nằm ở nghịch lý của sóng đứng. Với tần số nguồn 250 kHz, chiều dài đường dây vừa đúng để 1/4 bước sóng nằm gọn từ đầu này tới đầu kia. Với đầu load của đường dây bị hở mạch (open-circuited), không thể có dòng điện, nhưng sẽ có điện áp. Vì vậy, đầu load (load-end) của một đường dây truyền dẫn hở mạch (open-circuited) là một nút dòng điện (điểm không) và một bụng điện áp (biên độ cực đại): (Hình 14.34)

Tại 500 kHz, đúng một nửa (one-half) sóng đứng nằm trên đường dây truyền dẫn, và ở đây ta thấy một điểm khác trong phép phân tích nơi dòng điện nguồn giảm về không và điện áp ở đầu nguồn (source-end) của đường dây truyền dẫn lại tăng lên điện áp đầy đủ: (Hình 14.35)

Tại 750 kHz, đồ thị trông rất giống ở 250 kHz: điện áp ở đầu nguồn (source-end) bằng không (`vm(2)`) và

![](images/p527_1.png)

Hình 14.34: Đầu hở của đường dây truyền dẫn cho thấy nút dòng điện, bụng điện áp tại đầu hở.

![](images/p527_2.png)

Hình 14.35: Sóng đứng trọn vẹn trên đường dây truyền dẫn hở nửa sóng.

dòng điện cực đại (`vm(1,2)`). Đó là do 3/4 sóng nằm dọc theo đường dây truyền dẫn, khiến nguồn “thấy” một ngắn mạch (short-circuit) tại chỗ nó nối với đường dây truyền dẫn, dù đầu kia của đường dây bị hở mạch (open-circuited): (Hình 14.36)

![](images/p528_1.png)

Hình 14.36: 1 1/2 sóng đứng trên đường dây truyền dẫn hở 3/4 sóng.

Khi tần số nguồn quét lên tới 1 MHz, một sóng đứng trọn vẹn tồn tại trên đường dây truyền dẫn. Tại điểm này, đầu nguồn (source-end) của đường dây có cùng biên độ điện áp và dòng điện như đầu load (load-end): điện áp đầy đủ và dòng điện bằng không. Về bản chất, nguồn “thấy” một mạch hở tại điểm nó nối với đường dây truyền dẫn. (Hình 14.37)

![](images/p528_2.png)

Hình 14.37: Sóng đứng kép trên đường dây truyền dẫn hở trọn sóng.

Tương tự, một đường dây truyền dẫn bị ngắn mạch (short-circuited) tạo ra sóng đứng, dù vị trí nút và bụng của điện áp và dòng điện bị đảo ngược: tại đầu bị ngắn mạch của đường dây, sẽ có điện áp bằng không (nút) và dòng điện cực đại (bụng). Sau đây là mô phỏng SPICE (mạch ở Hình 14.38 và các minh hoạ về điều xảy ra (Hình 14.39 tại các điểm cộng hưởng) ở mọi tần số đáng chú ý: 0 Hz (Hình 14.40) , 250 kHz (Hình 14.41), 500 kHz (Hình 14.42), 750 kHz (Hình 14.43), và 1 MHz (Hình 14.44). Dây nối tắt ngắn mạch (short-circuit) được mô phỏng bằng một trở kháng load 1 µΩ: (Hình 14.38)

![](images/p529_1.png)

Hình 14.38: Đường dây truyền dẫn bị ngắn mạch.

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=75 td=1u
rload 3 0 1u
.ac lin 101 1m 1meg
* Using ‘‘Nutmeg’’ program to plot analysis
.end
```

![](images/p529_2.png)

Hình 14.39: Cộng hưởng trên đường dây truyền dẫn bị ngắn mạch

Trong cả hai ví dụ mạch này, một đường dây hở mạch (open-circuited) và một đường dây ngắn mạch (short-circuited), phản xạ năng lượng là toàn phần: 100% sóng tới tới đầu cuối đường dây bị phản xạ ngược về phía nguồn. Tuy nhiên, nếu đường dây truyền dẫn được kết cuối bằng một trở kháng nào đó khác với hở hay ngắn mạch, các phản xạ sẽ yếu hơn, và chênh lệch giữa các giá trị cực tiểu và cực đại của điện áp và dòng điện dọc theo đường dây cũng vậy.

Giả sử ta kết cuối đường dây ví dụ bằng một resistor 100 Ω thay vì một resistor 75 Ω. (Hình 14.45) Hãy xem kết quả của phép phân tích SPICE tương ứng để thấy ảnh hưởng của sự không khớp trở kháng ở các tần số nguồn khác nhau: (Hình 14.46)

Nếu ta chạy một phép phân tích SPICE khác, lần này in kết quả bằng số thay vì vẽ đồ thị, ta có thể khám phá chính xác điều đang xảy ra ở mọi tần số đáng chú ý: (DC, Hình

![](images/p530_1.png)

Hình 14.40: Tại f=0 Hz: đầu vào: V=0, I=13.33 mA; đầu cuối: V=0, I=13.33 mA.

![](images/p530_2.png)

Hình 14.41: Dạng sóng đứng nửa sóng trên đường dây truyền dẫn ngắn mạch 1/4 sóng.

![](images/p530_3.png)

Hình 14.42: Dạng sóng đứng trọn sóng trên đường dây truyền dẫn ngắn mạch nửa sóng.

![](images/p531_1.png)

Hình 14.43: Dạng 1 1/2 sóng đứng trên đường dây truyền dẫn ngắn mạch 3/4 sóng.

![](images/p531_2.png)

Hình 14.44: Sóng đứng kép trên đường dây truyền dẫn ngắn mạch trọn sóng.

![](images/p531_3.png)

Hình 14.45: Đường dây truyền dẫn kết cuối không khớp

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=75 td=1u
rload 3 0 100
.ac lin 101 1m 1meg
* Using ‘‘Nutmeg’’ program to plot analysis
.end
```

![](images/p532_1.png)

Hình 14.46: Cộng hưởng yếu trên đường dây truyền dẫn không khớp

14.47; 250 kHz, Hình 14.47; 500 kHz, Hình 14.48; 750 kHz, Hình 14.49; và 1 MHz, Hình 14.50).

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=75 td=1u
rload 3 0 100
.ac lin 5 1m 1meg
.print ac v(1,2) v(1) v(2) v(3)
.end

freq          v(1,2)      v(1)        v(2)        v(3)
1.000E-03     4.286E-01   1.000E+00   5.714E-01   5.714E-01
2.500E+05     5.714E-01   1.000E+00   4.286E-01   5.714E-01
5.000E+05     4.286E-01   1.000E+00   5.714E-01   5.714E-01
7.500E+05     5.714E-01   1.000E+00   4.286E-01   5.714E-01
1.000E+06     4.286E-01   1.000E+00   5.714E-01   5.714E-01
```

Ở mọi tần số, điện áp nguồn, `v(1)`, giữ ổn định ở 1 volt, như lẽ ra phải vậy. Điện áp load, `v(3)`, cũng giữ ổn định, nhưng ở mức điện áp thấp hơn: 0.5714 volt. Tuy nhiên, cả điện áp đầu vào đường dây (`v(2)`) lẫn sụt áp trên trở kháng 75 Ω của nguồn (`v(1,2)`, chỉ thị dòng điện tiêu thụ từ nguồn) đều thay đổi theo tần số.

Tại các hài bậc lẻ của tần số cơ bản (250 kHz, Hình 14.48 và 750 kHz, Hình 14.50), ta thấy các mức điện áp khác nhau ở mỗi đầu đường dây truyền dẫn, vì ở các tần số đó, sóng đứng kết thúc ở một đầu bằng một nút và ở đầu kia bằng

![](images/p533_1.png)

Hình 14.47: Tại f=0 Hz: đầu vào: V=0.57.14 *(ghi chú: đúng là 0.5714)*, I=5.715 mA; đầu cuối: V=0.5714, I=5.715 mA.

![](images/p533_2.png)

Hình 14.48: Tại f=250 KHz: đầu vào: V=0.4286, I=7.619 mA; đầu cuối: V=0.5714, I=7.619 mA.

![](images/p533_3.png)

Hình 14.49: Tại f=500 KHz: đầu vào: V=0.5714, I=5.715 mA; đầu cuối: V=5.714 *(ghi chú: đúng là 0.5714)*, I=5.715 mA.

![](images/p533_4.png)

Hình 14.50: Tại f=750 KHz: đầu vào: V=0.4286, I=7.619 mA; đầu cuối: V=0.5714, I=7.619 mA.

![](images/p534_1.png)

Hình 14.51: Tại f=1 MHz: đầu vào: V=0.5714, I=5.715 mA; đầu cuối: V=0.5714, I=0.5715 mA *(ghi chú: đúng là 5.715 mA)*.

một bụng. Không giống các ví dụ đường dây truyền dẫn hở mạch (open-circuited) và ngắn mạch (short-circuited), các mức điện áp cực đại và cực tiểu dọc theo đường dây truyền dẫn này không đạt tới các giá trị cực trị 0% và 100% điện áp nguồn, nhưng ta vẫn có các điểm điện áp “cực tiểu” và “cực đại”. (Hình 14.46) Điều tương tự cũng đúng với dòng điện: nếu trở kháng kết cuối của đường dây không khớp với trở kháng đặc tính của đường dây, ta sẽ có các điểm dòng điện cực tiểu và cực đại tại một số vị trí cố định trên đường dây, lần lượt tương ứng với các nút và bụng của sóng dòng điện đứng.

Một cách biểu thị mức độ nghiêm trọng của sóng đứng là tỷ số giữa biên độ cực đại (bụng) và biên độ cực tiểu (nút), cho điện áp hoặc cho dòng điện. Khi một đường dây được kết cuối bằng hở hay ngắn mạch, *standing wave ratio* (tỷ số sóng đứng), hay *SWR*, có giá trị vô cùng, vì biên độ cực tiểu sẽ bằng không, và bất kỳ giá trị hữu hạn nào chia cho không đều cho một thương vô cùng (thực ra là “không xác định”). Trong ví dụ này, với một đường dây 75 Ω được kết cuối bằng một trở kháng 100 Ω, SWR sẽ hữu hạn: 1.333, tính bằng cách lấy điện áp đường dây cực đại ở 250 kHz hoặc 750 kHz (0.5714 volt) chia cho điện áp đường dây cực tiểu (0.4286 volt).

Tỷ số sóng đứng cũng có thể được tính bằng cách lấy trở kháng kết cuối của đường dây và trở kháng đặc tính của đường dây, rồi chia giá trị lớn hơn cho giá trị nhỏ hơn. Trong ví dụ này, trở kháng kết cuối 100 Ω chia cho trở kháng đặc tính 75 Ω cho thương đúng bằng 1.333, khớp rất sát với phép tính trước.

![](images/p534_2.png)

Một đường dây truyền dẫn được kết cuối hoàn hảo sẽ có SWR bằng 1, vì điện áp tại mọi vị trí dọc theo chiều dài đường dây sẽ như nhau, dòng điện cũng vậy. Một lần nữa, điều này thường được coi là lý tưởng, không chỉ vì sóng phản xạ là năng lượng không được cấp tới load, mà còn vì các giá trị điện áp và dòng điện cao do các bụng của sóng đứng tạo ra có thể gây quá ứng suất (over-stress) lần lượt cho lớp cách điện (điện áp cao) và conductor (dòng điện lớn) của đường dây truyền dẫn.

Ngoài ra, một đường dây truyền dẫn có SWR cao có xu hướng hoạt động như một antenna, bức xạ năng lượng điện từ ra khỏi đường dây, thay vì dẫn toàn bộ năng lượng tới load. Điều này thường không mong muốn, vì năng lượng bức xạ có thể “ghép” với các conductor gần đó, gây nhiễu tín hiệu. Một chú thích thú vị cho điểm này là các cấu trúc antenna – vốn thường giống các đường dây truyền dẫn hở mạch (open-) hay ngắn mạch (short-circuited) – thường được thiết kế để hoạt động ở tỷ số sóng đứng *cao*, chính vì lý do tối đa hoá việc bức xạ và thu tín hiệu.

Bức ảnh sau (Hình 14.52) cho thấy một bộ đường dây truyền dẫn tại một điểm nối trong một hệ thống máy phát vô tuyến. Các ống đồng lớn có nắp cách điện bằng gốm ở hai đầu là các đường dây truyền dẫn đồng trục cứng có trở kháng đặc tính 50 Ω. Các đường dây này mang power RF từ mạch máy phát vô tuyến tới một nhà che nhỏ bằng gỗ ở chân một cấu trúc antenna, và từ nhà che đó tới các nhà che khác có các cấu trúc antenna khác:

![](images/p535_1.png)

Hình 14.52: Cáp đồng trục mềm nối với các đường dây cứng.

Cáp đồng trục mềm nối với các đường dây cứng (cũng có trở kháng đặc tính 50 Ω) dẫn power RF tới các mạng “định pha” (phasing) điện dung và điện cảm bên trong nhà che. Ống nhựa màu trắng nối hai đường dây cứng với nhau mang khí “nạp” từ đường dây kín này sang đường dây kín kia. Các đường dây được nạp khí (gas-filled) để tránh tích tụ hơi ẩm bên trong, điều chắc chắn sẽ là vấn đề với một đường dây đồng trục. Hãy để ý các “dải” đồng dẹt dùng làm dây nối tắt (jumper) để nối các conductor của cáp đồng trục mềm với các conductor của đường dây cứng. Tại sao lại dùng dải đồng dẹt mà không dùng dây tròn? Vì hiệu ứng bề mặt (skin effect), khiến phần lớn diện tích tiết diện (cross-sectional) của một conductor tròn trở nên vô dụng ở tần số vô tuyến.

Giống như nhiều đường dây truyền dẫn khác, các đường dây này được vận hành ở điều kiện SWR thấp. Tuy nhiên, như ta sẽ thấy ở phần tiếp theo, hiện tượng sóng đứng trong đường dây truyền dẫn không phải lúc nào cũng không mong muốn, vì nó có thể được khai thác để thực hiện một chức năng hữu ích: biến đổi trở kháng.

- **ÔN TẬP:**
- *Standing waves* (sóng đứng) là các sóng điện áp và dòng điện không lan truyền (tức là chúng đứng yên), mà là kết quả của sự giao thoa giữa sóng tới và sóng phản xạ dọc theo đường dây truyền dẫn.
- *Node* (nút) là một điểm trên sóng đứng có biên độ *cực tiểu*.
- *Antinode* (bụng) là một điểm trên sóng đứng có biên độ *cực đại*.
- Sóng đứng chỉ có thể tồn tại trong đường dây truyền dẫn khi trở kháng kết cuối không khớp với trở kháng đặc tính của đường dây. Trong một đường dây được kết cuối hoàn hảo, không có sóng phản xạ, và do đó hoàn toàn không có sóng đứng.
- Ở một số tần số nhất định, các nút và bụng của sóng đứng sẽ trùng với các đầu của đường dây truyền dẫn, dẫn tới *resonance* (cộng hưởng).
- Điểm cộng hưởng có tần số thấp nhất (lowest-frequency) trên một đường dây truyền dẫn là khi đường dây dài một phần tư bước sóng (quarter-wavelength). Các điểm cộng hưởng tồn tại ở mọi tần số hài (bội số nguyên (integer-multiple)) của tần số cơ bản (một phần tư bước sóng (quarter-wavelength)).
- *Standing wave ratio* (tỷ số sóng đứng), hay *SWR*, là tỷ số giữa biên độ sóng đứng cực đại và biên độ sóng đứng cực tiểu. Nó cũng có thể được tính bằng cách chia trở kháng kết cuối cho trở kháng đặc tính, hoặc ngược lại, cách nào cho thương lớn hơn. Một đường dây không có sóng đứng (phối hợp hoàn hảo: Z<sub>load</sub> với Z<sub>0</sub>) có SWR bằng 1.
- Đường dây truyền dẫn có thể bị hỏng bởi biên độ cực đại cao của sóng đứng. Các bụng điện áp có thể đánh thủng lớp cách điện giữa các conductor, và các bụng dòng điện có thể làm quá nhiệt conductor.

## 14.7 Biến đổi trở kháng

Sóng đứng tại các điểm tần số cộng hưởng của một đường dây truyền dẫn hở mạch (open-) hay ngắn mạch (short-circuited) tạo ra những hiệu ứng khác thường. Khi tần số tín hiệu sao cho đúng 1/2 sóng hoặc một bội số của nó khớp với chiều dài đường dây, nguồn “thấy” trở kháng load đúng như nó vốn là. Cặp hình minh hoạ sau trình bày một đường dây hở mạch (open-circuited) hoạt động ở các tần số 1/2 (Hình 14.53) và 1 bước sóng (Hình 14.54):

![](images/p536_1.png)

Hình 14.53: Nguồn thấy hở mạch, giống như ở đầu cuối đường dây nửa bước sóng.

Trong cả hai trường hợp, đường dây có bụng điện áp ở cả hai đầu, và nút dòng điện ở cả hai đầu. Nghĩa là, có điện áp cực đại và dòng điện cực tiểu ở mỗi đầu đường dây, điều

![](images/p537_1.png)

Hình 14.54: Nguồn thấy hở mạch, giống như ở đầu cuối đường dây trọn bước sóng (2x đường dây nửa bước sóng).

tương ứng với điều kiện của một mạch hở. Việc điều kiện này tồn tại ở *cả hai* đầu đường dây cho ta biết rằng đường dây tái tạo trung thực trở kháng kết cuối của nó ở đầu nguồn, để nguồn “thấy” một mạch hở tại chỗ nó nối với đường dây truyền dẫn, giống như thể nó bị hở mạch (open-circuited) trực tiếp.

Điều tương tự cũng đúng nếu đường dây truyền dẫn được kết cuối bằng ngắn mạch: ở các tần số tín hiệu tương ứng với 1/2 bước sóng (Hình 14.55) hoặc một bội số (Hình 14.56) của nó, nguồn “thấy” một ngắn mạch, với điện áp cực tiểu và dòng điện cực đại có mặt tại các điểm nối giữa nguồn và đường dây truyền dẫn:

![](images/p537_2.png)

Hình 14.55: Nguồn thấy ngắn mạch, giống như ở đầu cuối đường dây nửa bước sóng.

Tuy nhiên, nếu tần số tín hiệu sao cho đường dây cộng hưởng ở *1/4* bước sóng hoặc một bội số của nó, nguồn sẽ “thấy” điều hoàn toàn ngược lại với trở kháng kết cuối. Nghĩa là, nếu đường dây bị hở mạch (open-circuited), nguồn sẽ “thấy” một ngắn mạch (short-circuit) tại điểm nó nối với đường dây; và nếu đường dây bị ngắn mạch (short-circuited), nguồn sẽ “thấy” một mạch hở: (Hình 14.57)

**Đường dây hở mạch (open-circuited); nguồn “thấy” ngắn mạch:** ở đường dây một phần tư bước sóng (Hình 14.57), ở đường dây ba phần tư bước sóng (three-quarter) (Hình 14.58)

![](images/p538_1.png)

Hình 14.56: Nguồn thấy ngắn mạch, giống như ở đầu cuối đường dây trọn bước sóng (2x nửa bước sóng).

![](images/p538_2.png)

Hình 14.57: Nguồn thấy ngắn mạch, phản xạ từ đầu hở ở cuối đường dây một phần tư bước sóng.

![](images/p538_3.png)

Hình 14.58: Nguồn thấy ngắn mạch, phản xạ từ đầu hở ở cuối đường dây ba phần tư bước sóng (three-quarter).

**Đường dây ngắn mạch (short-circuited); nguồn “thấy” mạch hở:** ở đường dây một phần tư bước sóng (Hình 14.59), ở đường dây ba phần tư bước sóng (three-quarter) (Hình 14.60)

![](images/p539_1.png)

Hình 14.59: Nguồn thấy mạch hở, phản xạ từ ngắn mạch ở cuối đường dây một phần tư bước sóng.

![](images/p539_2.png)

Hình 14.60: Nguồn thấy mạch hở, phản xạ từ ngắn mạch ở cuối đường dây ba phần tư bước sóng (three-quarter).

Ở các tần số này, đường dây truyền dẫn thực sự hoạt động như một *impedance transformer* (bộ biến đổi trở kháng), biến một trở kháng vô cùng thành trở kháng bằng không, hoặc ngược lại. Tất nhiên, điều này chỉ xảy ra tại các điểm cộng hưởng dẫn tới sóng đứng 1/4 chu kỳ (tần số cộng hưởng cơ bản của đường dây) hoặc một bội số lẻ (3/4, 5/4, 7/4, 9/4 . . .), nhưng nếu tần số tín hiệu đã biết và không đổi, hiện tượng này có thể được dùng để phối hợp các trở kháng vốn không khớp với nhau.

Lấy ví dụ mạch ở phần trước, nơi một nguồn 75 Ω nối với một đường dây truyền dẫn 75 Ω, kết cuối bằng một trở kháng load 100 Ω. Từ các con số có được qua SPICE, hãy xác định trở kháng mà nguồn “thấy” ở đầu của nó trên đường dây truyền dẫn tại các tần số cộng hưởng của đường dây: một phần tư bước sóng (Hình 14.61), nửa bước sóng (Hình 14.62), ba phần tư bước sóng (three-quarter) (Hình 14.63), trọn bước sóng (Hình 14.64)

![](images/p540_1.png)

Hình 14.61: Nguồn thấy 100 Ω *(ghi chú: đúng là 56.25 Ω)* phản xạ từ load 100 Ω ở cuối đường dây một phần tư bước sóng.

![](images/p540_2.png)

Hình 14.62: Nguồn thấy 100 Ω phản xạ từ load 100 Ω ở cuối đường dây nửa bước sóng.

![](images/p540_3.png)

Hình 14.63: Nguồn thấy 56.25 Ω phản xạ từ load 100 Ω ở cuối đường dây ba phần tư bước sóng (three-quarter) (giống như một phần tư bước sóng).

![](images/p541_1.png)

Hình 14.64: Nguồn thấy 56.25 Ω *(ghi chú: đúng là 100 Ω)* phản xạ từ load 100 Ω ở cuối đường dây trọn bước sóng (full-wavelength) (giống như nửa bước sóng (half-wavelength)).

Một phương trình đơn giản liên hệ trở kháng đường dây (Z<sub>0</sub>), trở kháng load (Z<sub>load</sub>) và trở kháng đầu vào (Z<sub>input</sub>) cho một đường dây truyền dẫn không khớp hoạt động ở một hài bậc lẻ của tần số cơ bản của nó:

![](images/p541_2.png)

Một ứng dụng thực tế của nguyên lý này là phối hợp một load 300 Ω với một nguồn tín hiệu 75 Ω ở tần số 50 MHz. Tất cả những gì ta cần làm là tính trở kháng đường dây truyền dẫn phù hợp (Z<sub>0</sub>), và chiều dài sao cho đúng 1/4 sóng sẽ “đứng” trên đường dây ở tần số 50 MHz.

Trước hết, tính trở kháng đường dây: lấy 75 Ω mà ta muốn nguồn “thấy” ở đầu nguồn (source-end) của đường dây truyền dẫn, nhân với điện trở load 300 Ω, ta được con số 22,500. Lấy căn bậc hai của 22,500 cho 150 Ω làm trở kháng đặc tính đường dây.

Giờ, để tính chiều dài đường dây cần thiết: giả sử cáp của ta có hệ số vận tốc 0.85, và dùng con số tốc độ ánh sáng (speed-of-light) là 186,000 dặm mỗi giây, vận tốc lan truyền sẽ là 158,100 dặm mỗi giây. Lấy vận tốc này chia cho tần số tín hiệu cho ta bước sóng 0.003162 dặm, hay 16.695 feet. Vì ta chỉ cần một phần tư (one-quarter) chiều dài này để cáp chứa một phần tư sóng (quarter-wave), chiều dài cáp cần thiết là 4.1738 feet.

Đây là sơ đồ nguyên lý của mạch, có ghi số node cho phép phân tích SPICE mà ta sắp chạy: (Hình 14.65)

Ta có thể khai báo chiều dài cáp trong SPICE theo độ trễ thời gian từ đầu tới cuối. Vì tần số là 50 MHz, chu kỳ tín hiệu sẽ là nghịch đảo của nó, tức 20 nano giây (20 ns). Một phần tư (One-quarter) thời gian đó (5 ns) sẽ là độ trễ thời gian của một đường dây truyền dẫn dài một phần tư (one-quarter) bước sóng:

Ở tần số 50 MHz, nguồn tín hiệu 1 volt (1-volt) của ta sụt một nửa điện áp trên trở kháng nối tiếp 75 Ω (`v(1,2)`) và nửa điện áp còn lại trên các cực đầu vào của đường dây truyền dẫn (`v(2)`). Điều này có nghĩa là nguồn “nghĩ” rằng nó đang cấp điện cho một load 75 Ω. Tuy nhiên, trở kháng load thực tế nhận được trọn 1 volt, như chỉ thị bởi con số 1.000 tại `v(3)`. Với 0.5 volt sụt trên 75 Ω, nguồn đang tiêu tán 3.333 mW power: bằng với mức tiêu

![](images/p542_1.png)

Hình 14.65: Đoạn một phần tư sóng của đường dây truyền dẫn 150 Ω phối hợp nguồn 75 Ω với load 300 Ω.

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 75
t1 2 0 3 0 z0=150 td=5n
rload 3 0 300
.ac lin 1 50meg 50meg
.print ac v(1,2) v(1) v(2) v(3)
.end

freq          v(1,2)      v(1)        v(2)        v(3)
5.000E+07     5.000E-01   1.000E+00   5.000E-01   1.000E+00
```

tán bởi 1 volt trên load 300 Ω, cho thấy sự phối hợp trở kháng hoàn hảo, theo Định lý truyền power cực đại. Đoạn đường dây truyền dẫn 1/4 bước sóng (1/4-wavelength), 150 Ω đã phối hợp thành công load 300 Ω với nguồn 75 Ω.

Tất nhiên, hãy nhớ rằng điều này chỉ hoạt động với 50 MHz và các hài bậc lẻ (odd-numbered) của nó. Để bất kỳ tần số tín hiệu nào khác có cùng lợi ích phối hợp trở kháng, đường dây 150 Ω sẽ phải được kéo dài hoặc rút ngắn tương ứng sao cho nó dài đúng 1/4 bước sóng.

Lạ thay, chính đường dây đó cũng có thể phối hợp một load 75 Ω với một nguồn 300 Ω, cho thấy hiện tượng biến đổi trở kháng này khác cơ bản về nguyên lý so với một transformer hai cuộn dây (two-winding) thông thường:

```
Transmission line
v1 1 0 ac 1 sin
rsource 1 2 300
t1 2 0 3 0 z0=150 td=5n
rload 3 0 75
.ac lin 1 50meg 50meg
.print ac v(1,2) v(1) v(2) v(3)
.end

freq          v(1,2)      v(1)        v(2)        v(3)
5.000E+07     5.000E-01   1.000E+00   5.000E-01   2.500E-01
```

Ở đây, ta thấy điện áp nguồn 1 volt (1-volt) được chia đều giữa trở kháng nguồn 300 Ω (`v(1,2)`) và đầu vào đường dây (`v(2)`), cho thấy load “hiện ra” như một trở kháng 300 Ω từ góc nhìn của nguồn tại chỗ nó nối với đường dây truyền dẫn. Sụt áp 0.5 volt này trên trở kháng trong 300 Ω của nguồn cho con số power 833.33 µW, bằng với 0.25 volt trên load 75 Ω, như chỉ thị bởi con số điện áp `v(3)`. Một lần nữa, các giá trị trở kháng của nguồn và load đã được đoạn đường dây truyền dẫn phối hợp.

Kỹ thuật phối hợp trở kháng này thường được dùng để phối hợp các giá trị trở kháng khác nhau của đường dây truyền dẫn và antenna trong các hệ thống máy phát vô tuyến, vì tần số của máy phát thường đã biết rõ (well-known) và không đổi. Việc dùng một “transformer” trở kháng dài 1/4 bước sóng cung cấp phối hợp trở kháng với chiều dài conductor ngắn nhất có thể. (Hình 14.66)

![](images/p543_1.png)

Hình 14.66: Đoạn đường dây truyền dẫn 150 Ω một phần tư sóng phối hợp đường dây 75 Ω với antenna 300 Ω.

- **ÔN TẬP:**
- Một đường dây truyền dẫn có sóng đứng có thể được dùng để phối hợp các giá trị trở kháng khác nhau nếu được vận hành ở (các) tần số đúng.
- Khi vận hành ở một tần số tương ứng với sóng đứng 1/4 bước sóng (1/4-wavelength) dọc theo đường dây truyền dẫn, trở kháng đặc tính của đường dây cần cho việc biến đổi trở kháng phải bằng căn bậc hai của tích trở kháng nguồn và trở kháng load.

## 14.8 Ống dẫn sóng (Waveguides)

*Waveguide* (ống dẫn sóng) là một dạng đặc biệt của đường dây truyền dẫn gồm một ống kim loại rỗng. Thành ống cung cấp điện cảm phân bố, còn khoảng trống giữa các thành ống cung cấp điện dung phân bố: Hình 14.67

![](images/p544_1.png)

Hình 14.67: Ống dẫn sóng dẫn năng lượng vi ba với tổn hao thấp hơn cáp đồng trục.

Ống dẫn sóng chỉ thực tế với các tín hiệu có tần số cực cao, nơi bước sóng tiến gần tới kích thước tiết diện (cross-sectional) của ống dẫn sóng. Dưới các tần số như vậy, ống dẫn sóng vô dụng với vai trò đường dây truyền dẫn điện.

Tuy nhiên, khi hoạt động như đường dây truyền dẫn, ống dẫn sóng đơn giản hơn đáng kể so với cáp hai conductor (two-conductor) – đặc biệt là cáp đồng trục – trong sản xuất và bảo trì. Chỉ với một conductor duy nhất (“vỏ” của ống dẫn sóng), không phải lo về khoảng cách giữa các conductor (conductor-to-conductor) cho đúng, hay về tính đồng nhất của vật liệu điện môi, vì chất điện môi duy nhất trong ống dẫn sóng là không khí. Hơi ẩm cũng không phải là vấn đề nghiêm trọng trong ống dẫn sóng như trong cáp đồng trục, nên ống dẫn sóng thường không cần “nạp” khí.

Ống dẫn sóng có thể được coi là các ống dẫn năng lượng điện từ, bản thân ống dẫn sóng hoạt động không khác gì một “bộ định hướng” năng lượng thay vì một conductor tín hiệu theo nghĩa thông thường. Theo một nghĩa nào đó, mọi đường dây truyền dẫn đều hoạt động như các ống dẫn năng lượng điện từ khi truyền xung hay sóng tần số cao (high-frequency), định hướng các sóng như bờ sông định hướng một con sóng triều. Tuy nhiên, vì ống dẫn sóng là phần tử một conductor (single-conductor), sự lan truyền năng lượng điện dọc ống dẫn sóng có bản chất rất khác so với sự lan truyền năng lượng điện dọc một đường dây truyền dẫn hai conductor (two-conductor).

Mọi sóng điện từ đều gồm điện trường và từ trường lan truyền theo cùng một hướng, nhưng vuông góc với nhau. Dọc theo chiều dài của một đường dây truyền dẫn thông thường, cả điện trường lẫn từ trường đều vuông góc (ngang) với hướng truyền sóng. Đây được biết là *principal mode* (mode chính), hay mode *TEM* (**T**ransverse **E**lectric and **M**agnetic, điện và từ ngang). Mode lan truyền sóng này chỉ có thể tồn tại khi có hai conductor, và nó là mode lan truyền sóng chủ đạo khi kích thước tiết diện (cross-sectional) của đường dây truyền dẫn nhỏ so với bước sóng của tín hiệu. (Hình 14.68)

![](images/p545_1.png)

Hình 14.68: Lan truyền trên đường dây truyền dẫn hai dây song song (twin lead): mode TEM.

Ở các tần số tín hiệu *microwave* (vi ba) (giữa 100 MHz và 300 GHz), các đường dây truyền dẫn hai conductor (two-conductor) có chiều dài đáng kể hoạt động ở mode TEM tiêu chuẩn trở nên không thực tế. Các đường dây đủ nhỏ về kích thước tiết diện (cross-sectional) để duy trì lan truyền tín hiệu mode TEM cho tín hiệu vi ba có xu hướng có định mức điện áp thấp, và chịu tổn hao power ký sinh lớn do hiệu ứng “bề mặt” (skin) của conductor và hiệu ứng điện môi. Tuy nhiên, may mắn là ở các bước sóng ngắn này có những mode lan truyền khác không “tổn hao” bằng, nếu dùng một ống dẫn điện thay vì hai conductor song song. Chính ở các tần số cao này mà ống dẫn sóng trở nên thực tế.

Khi một sóng điện từ lan truyền dọc một ống rỗng, chỉ một trong các trường – điện hoặc từ – thực sự vuông góc với hướng truyền sóng. Trường kia sẽ “vòng” theo chiều dọc so với hướng truyền, nhưng vẫn vuông góc với trường còn lại. Trường nào vẫn vuông góc với hướng truyền sẽ quyết định sóng lan truyền ở mode *TE* (**T**ransverse **E**lectric, điện ngang) hay mode *TM* (**T**ransverse **M**agnetic, từ ngang). (Hình 14.69)

Với một ống dẫn sóng nhất định có nhiều biến thể của mỗi mode, và một thảo luận đầy đủ về điều này là chủ đề vượt xa phạm vi của cuốn sách này.

Tín hiệu thường được đưa vào và lấy ra khỏi ống dẫn sóng bằng các thiết bị ghép nhỏ giống antenna (antenna-like) được đưa vào bên trong ống dẫn sóng. Đôi khi các phần tử ghép này có dạng một dipole (lưỡng cực), không gì khác ngoài hai đoạn dây hở đầu (open-ended) có chiều dài phù hợp. Những lúc khác, bộ ghép là một đoạn dây đơn (một nửa dipole (half-dipole), tương tự về nguyên lý với một antenna “cần” (whip), dài 1/4λ về vật lý), hoặc một vòng dây ngắn được kết cuối trên mặt trong của ống dẫn sóng: (Hình 14.70)

Trong một số trường hợp, như một loại thiết bị đèn chân không gọi là *inductive output tubes* (đèn đầu ra cảm ứng) (cái gọi là (so-called) đèn *klystron* thuộc loại này), một “hốc” làm bằng vật liệu dẫn điện có thể chặn bắt năng lượng điện từ từ một chùm electron đã được điều biến, mà không tiếp xúc với chính chùm tia: (Hình 14.71 dưới đây)

![](images/p546_1.png)

Hình 14.69: Các mode (TE) điện ngang và (TM) từ ngang trong ống dẫn sóng.

![](images/p546_2.png)

Hình 14.70: Ghép vào ống dẫn sóng bằng đoạn dây và vòng dây.

![](images/p547_1.png)

Hình 14.71: Đèn đầu ra cảm ứng klystron.

Cũng như đường dây truyền dẫn có thể hoạt động như các phần tử cộng hưởng trong mạch, đặc biệt khi được kết cuối bằng ngắn mạch (short-circuit) hoặc hở mạch (open-circuit), một ống dẫn sóng cụt đầu (dead-ended) cũng có thể cộng hưởng ở những tần số nhất định. Khi được dùng như vậy, thiết bị được gọi là *cavity resonator* (hốc cộng hưởng). Đèn đầu ra cảm ứng dùng các hốc cộng hưởng hình xuyến (toroid-shaped) để tối đa hoá hiệu suất truyền power giữa chùm electron và cáp đầu ra.

Tần số cộng hưởng của một hốc có thể được thay đổi bằng cách thay đổi kích thước vật lý của nó. Để làm vậy, các hốc có tấm di động, vít, và các phần tử cơ khí khác để dò chỉnh được sản xuất để cung cấp khả năng điều chỉnh thô tần số cộng hưởng.

Nếu một hốc cộng hưởng được làm hở ở một đầu, nó hoạt động như một antenna một hướng. Bức ảnh sau cho thấy một ống dẫn sóng tự chế (home-made) làm từ một lon thiếc, dùng làm antenna cho tín hiệu 2.4 GHz trong một mạng truyền thông máy tính “802.11b”. Phần tử ghép là một đoạn dây một phần tư sóng (quarter-wave): không gì khác ngoài một đoạn dây đồng đặc dài khoảng 1-1/4 inch nhô ra từ tâm của một đầu nối cáp đồng trục xuyên qua thành lon: (Hình 14.72)

Có thể thấy thêm vài antenna lon thiếc (tin-can) ở hậu cảnh, một trong số đó là một lon khoai tây chiên “Pringles”. Dù lon này làm bằng bìa cứng (giấy), lớp lót kim loại bên trong cung cấp độ dẫn điện cần thiết để hoạt động như một ống dẫn sóng. Một số lon ở hậu cảnh vẫn còn nắp nhựa. Nhựa, vốn không dẫn điện, không gây nhiễu tín hiệu RF, mà hoạt động như một rào chắn vật lý ngăn mưa, tuyết, bụi và các tạp chất vật lý khác vào ống dẫn sóng. Các antenna ống dẫn sóng “thật” dùng các rào chắn tương tự để bao kín ống về mặt vật lý, nhưng vẫn cho năng lượng điện từ đi qua không bị cản trở.

- **ÔN TẬP:**

![](images/p548_1.png)

Hình 14.72: Antenna lon (Can-tenna) minh hoạ việc ghép bằng đoạn dây vào ống dẫn sóng.

- *Waveguides* (ống dẫn sóng) là các ống kim loại hoạt động như những “ống dẫn” mang sóng điện từ. Chúng chỉ thực tế với các tín hiệu có tần số cực cao, nơi bước sóng tín hiệu tiến gần tới kích thước tiết diện (cross-sectional) của ống dẫn sóng.
- Sự lan truyền sóng qua ống dẫn sóng có thể được phân thành hai nhóm lớn: *TE* (Transverse Electric, điện ngang), hoặc *TM* (Transverse Magnetic, từ ngang), tuỳ theo trường nào (điện hay từ) vuông góc (ngang) với hướng truyền sóng. Sóng truyền dọc theo một đường dây truyền dẫn hai conductor (two-conductor) tiêu chuẩn thuộc mode *TEM* (Transverse Electric and Magnetic, điện và từ ngang), trong đó cả hai trường đều được định hướng vuông góc với hướng truyền. Mode TEM chỉ có thể có với hai conductor và không thể tồn tại trong ống dẫn sóng.
- Một ống dẫn sóng cụt đầu (dead-ended) đóng vai trò phần tử cộng hưởng trong mạch vi ba được gọi là *cavity resonator* (hốc cộng hưởng).
- Một hốc cộng hưởng có một đầu hở hoạt động như một antenna một hướng, phát hoặc thu năng lượng RF tới/từ hướng của đầu hở.
