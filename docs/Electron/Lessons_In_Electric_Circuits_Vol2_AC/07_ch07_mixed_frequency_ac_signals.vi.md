# Chương 7: TÍN HIỆU AC NHIỀU TẦN SỐ (MIXED-FREQUENCY AC SIGNALS)

## 7.1 Giới thiệu

Trong phần học về mạch AC cho tới giờ, ta đã tìm hiểu các mạch được cấp điện bởi dạng sóng điện áp sin một tần số (single-frequency). Tuy nhiên, trong nhiều ứng dụng điện tử, tín hiệu một tần số (single-frequency) là ngoại lệ chứ không phải quy luật. Rất thường gặp các mạch mà trong đó nhiều tần số điện áp cùng tồn tại đồng thời. Ngoài ra, dạng sóng trong mạch có thể có hình dạng khác sóng sin (sine-wave), khi đó ta gọi chúng là *non-sinusoidal waveforms* (dạng sóng không sin).

Ngoài ra, ta có thể gặp các tình huống DC trộn lẫn với AC: khi một dạng sóng được chồng lên một tín hiệu ổn định (DC). Kết quả của sự trộn lẫn như vậy là một tín hiệu thay đổi cường độ, nhưng không bao giờ đổi cực tính, hoặc đổi cực tính một cách bất đối xứng (ví dụ ở phía dương lâu hơn phía âm). Vì DC không xoay chiều như AC, “tần số” của nó được nói là bằng không, và bất kỳ tín hiệu nào chứa DC cùng với một tín hiệu thay đổi cường độ (AC) đều cũng có thể được gọi đúng là tín hiệu nhiều tần số (mixed-frequency). Trong bất kỳ trường hợp nào như vậy, khi có sự trộn lẫn tần số trong cùng một mạch, việc phân tích phức tạp hơn những gì ta đã thấy cho tới giờ.

Đôi khi tín hiệu điện áp và dòng điện nhiều tần số (mixed-frequency) được tạo ra một cách tình cờ. Đây có thể là kết quả của những kết nối không chủ ý giữa các mạch – gọi là *coupling* (ghép) – do điện dung và/hoặc điện cảm ký sinh giữa các conductor của các mạch đó gây ra. Một ví dụ kinh điển của hiện tượng ghép thường thấy trong công nghiệp là khi dây tín hiệu DC được đặt sát gần dây power AC. Sự có mặt gần đó của điện áp và dòng điện AC cao có thể làm các điện áp “lạ” in lên suốt chiều dài dây tín hiệu. Điện dung ký sinh hình thành bởi lớp cách điện ngăn cách các conductor power với các conductor tín hiệu có thể làm điện áp (so với ground đất) từ các conductor power in lên các conductor tín hiệu, còn điện cảm ký sinh hình thành bởi các đoạn dây chạy song song trong ống luồn dây có thể làm dòng điện từ các conductor power cảm ứng điện từ ra điện áp dọc các conductor tín hiệu. Kết quả là sự trộn lẫn DC và AC tại load tín hiệu. Sơ đồ sau cho thấy một nguồn “nhiễu” AC có thể “ghép” vào một mạch DC như thế nào qua hỗ cảm (M<sub>stray</sub>) và điện dung (C<sub>stray</sub>) dọc chiều dài các conductor. (Hình 7.1)

![](images/p163_1.png)

Hình 7.1: Điện cảm và điện dung ký sinh ghép AC lạc vào tín hiệu DC mong muốn.

Khi điện áp AC lạc từ một nguồn “nhiễu” trộn lẫn với tín hiệu DC dẫn dọc theo dây tín hiệu, kết quả thường là không mong muốn. Vì lý do này, dây power và dây tín hiệu mức thấp (low-level) phải *luôn luôn* được đi trong các ống luồn kim loại riêng biệt, chuyên dụng, và tín hiệu nên được dẫn qua cáp “xoắn đôi” (twisted pair) 2 conductor (2-conductor) thay vì qua một dây đơn và kết nối ground: (Hình 7.2)

Lớp chống nhiễu (shield) của cáp được nối ground – một lớp lưới dây bện hoặc lá kim loại quấn quanh hai conductor đã cách điện – cách ly cả hai conductor khỏi sự ghép tĩnh điện (điện dung) bằng cách chặn mọi điện trường bên ngoài, còn việc hai conductor nằm song song sát nhau triệt tiêu hiệu quả mọi sự ghép điện từ (hỗ cảm), vì bất kỳ điện áp nhiễu cảm ứng nào cũng sẽ xấp xỉ bằng nhau về độ lớn và ngược pha dọc hai conductor, triệt tiêu nhau ở đầu nhận, cho ra điện áp nhiễu ròng (vi sai) gần như bằng không. Các ký hiệu cực tính đặt gần mỗi đoạn điện cảm của conductor tín hiệu cho thấy các điện áp cảm ứng có pha sao cho triệt tiêu lẫn nhau.

Sự ghép cũng có thể xảy ra giữa hai bộ conductor mang tín hiệu AC, khi đó cả hai tín hiệu có thể bị “trộn lẫn” với nhau: (Hình 7.3)

![](images/p164_1.png)

Hình 7.2: Cáp xoắn đôi có chống nhiễu giảm thiểu nhiễu.

![](images/p164_2.png)

Hình 7.3: Ghép tín hiệu AC giữa các conductor song song.

Sự ghép chỉ là một ví dụ về cách các tín hiệu khác tần số có thể bị trộn lẫn. Dù là AC trộn với DC, hay hai tín hiệu AC trộn với nhau, sự ghép tín hiệu qua điện cảm và điện dung ký sinh thường là tình cờ và không mong muốn. Trong những trường hợp khác, tín hiệu nhiều tần số (mixed-frequency) là kết quả của thiết kế có chủ ý hoặc có thể là một đặc tính nội tại của tín hiệu. Nhìn chung, tạo ra nguồn tín hiệu nhiều tần số (mixed-frequency) khá dễ. Có lẽ cách dễ nhất là chỉ cần nối các nguồn điện áp nối tiếp nhau: (Hình 7.4)

![](images/p165_1.png)

Hình 7.4: Nối tiếp các nguồn điện áp làm trộn các tín hiệu.

Một số mạng truyền thông máy tính hoạt động theo nguyên lý chồng tín hiệu điện áp tần số cao (high-frequency) lên các conductor lưới điện (power-line) 60 Hz, để truyền dữ liệu máy tính dọc theo các đoạn cáp power có sẵn. Kỹ thuật này đã được dùng nhiều năm trong các mạng phân phối power điện để truyền dữ liệu về load dọc các đường dây power điện áp cao (high-voltage). Chắc chắn đây là những ví dụ về điện áp AC nhiều tần số (mixed-frequency), trong những điều kiện được thiết lập có chủ ý.

Trong một số trường hợp, tín hiệu nhiều tần số (mixed-frequency) có thể được tạo ra bởi một nguồn điện áp duy nhất. Đó là trường hợp của microphone, thiết bị biến đổi sóng áp suất không khí tần số âm thanh (audio-frequency) thành các dạng sóng điện áp tương ứng. Sự pha trộn tần số cụ thể trong tín hiệu điện áp do microphone xuất ra phụ thuộc vào âm thanh đang được tái tạo. Nếu sóng âm gồm một nốt hay âm đơn, thuần, dạng sóng điện áp cũng sẽ là một sóng sin ở một tần số duy nhất. Nếu sóng âm là một hợp âm hay một hoà âm khác gồm nhiều nốt, dạng sóng điện áp do microphone tạo ra sẽ gồm các tần số đó trộn lẫn với nhau. Rất ít âm thanh tự nhiên gồm các dao động sóng sin đơn, thuần; chúng thường là sự pha trộn của các dao động khác tần số ở các biên độ khác nhau.

Các *hợp âm* (chords) trong âm nhạc được tạo ra bằng cách pha trộn một tần số với các tần số khác là những bội số phân số nhất định của tần số đầu tiên. Tuy nhiên, tìm hiểu thêm một chút, ta thấy rằng ngay cả một nốt piano đơn (do một dây đàn được gảy tạo ra) cũng gồm một tần số chủ đạo trộn với một số tần số khác, mỗi tần số là một bội số nguyên (whole-number) của tần số đầu tiên (gọi là *harmonics* (hài), còn tần số đầu tiên được gọi là *fundamental* (tần số cơ bản)). Minh hoạ các thuật ngữ này được cho trong Bảng 7.1 với tần số cơ bản 1000 Hz (một con số tuỳ ý được chọn cho ví dụ này).

Đôi khi thuật ngữ “overtone” (bội âm) được dùng để mô tả tần số hài do một nhạc cụ tạo ra. Overtone “thứ nhất” là tần số hài đầu tiên *lớn hơn* tần số cơ bản. Nếu ta có một nhạc cụ tạo ra toàn bộ dải tần số hài trong bảng trên, overtone thứ nhất sẽ là 2000 Hz (hài bậc 2), còn overtone thứ hai sẽ là 3000 Hz (hài bậc 3), v.v. Tuy nhiên, cách dùng thuật ngữ “overtone” này là riêng cho từng loại nhạc cụ cụ thể.

Bảng 7.1: Với tần số “gốc” 1000 Hz:

| **Tần số (Hz)** | **Thuật ngữ** |
|---|---|
| 1000 | hài bậc 1, hay tần số cơ bản |
| 2000 | hài bậc 2 |
| 3000 | hài bậc 3 |
| 4000 | hài bậc 4 |
| 5000 | hài bậc 5 |
| 6000 | hài bậc 6 |
| 7000 | hài bậc 7 |

Tình cờ là một số nhạc cụ không có khả năng tạo ra một số loại tần số hài nhất định. Ví dụ, một nhạc cụ làm từ một ống hở một đầu và kín đầu kia (như cái chai, phát ra âm thanh khi thổi không khí ngang qua miệng chai) không thể tạo ra các hài bậc chẵn (even-numbered). Một nhạc cụ như vậy được chỉnh để tạo ra tần số cơ bản 1000 Hz cũng sẽ tạo ra các tần số 3000 Hz, 5000 Hz, 7000 Hz, v.v., nhưng sẽ *không* tạo ra 2000 Hz, 4000 Hz, 6000 Hz, hay bất kỳ tần số bội chẵn (even-multiple) nào khác của tần số cơ bản. Như vậy, ta sẽ nói rằng overtone thứ nhất (tần số đầu tiên lớn hơn tần số cơ bản) ở nhạc cụ như vậy sẽ là 3000 Hz (hài bậc 3), còn overtone thứ hai sẽ là 5000 Hz (hài bậc 5), và cứ thế.

Một sóng sin thuần (một tần số duy nhất), hoàn toàn không có hài nào, nghe rất “phẳng” và “không có đặc điểm gì” đối với tai người. Hầu hết nhạc cụ không có khả năng tạo ra âm thanh đơn giản như vậy. Điều mang lại cho mỗi nhạc cụ âm sắc riêng của nó cũng chính là hiện tượng mang lại cho mỗi người một giọng nói riêng: sự pha trộn độc nhất của các dạng sóng hài với mỗi nốt cơ bản, được mô tả bởi vật lý chuyển động của từng vật thể độc nhất tạo ra âm thanh.

Nhạc cụ đồng không có cùng “thành phần hài” như nhạc cụ gỗ, và cả hai đều không tạo ra cùng thành phần hài như nhạc cụ dây. Một sự pha trộn tần số riêng biệt là thứ mang lại cho nhạc cụ âm sắc đặc trưng của nó. Như bất kỳ ai từng chơi guitar đều có thể nói với bạn, dây thép có âm thanh khác dây nylon. Ngoài ra, âm do một dây guitar tạo ra thay đổi tuỳ theo vị trí gảy dọc theo chiều dài của dây. Những khác biệt về âm này cũng là kết quả của thành phần hài khác nhau do khác biệt trong dao động cơ học của các bộ phận nhạc cụ tạo ra. Tất cả các nhạc cụ này đều tạo ra tần số hài (bội số nguyên (whole-number) của tần số cơ bản) khi chơi một nốt đơn, nhưng biên độ tương đối của các tần số hài đó khác nhau ở các nhạc cụ khác nhau. Theo thuật ngữ âm nhạc, số đo thành phần hài của một âm được gọi là *timbre* (âm sắc) hay *color* (màu âm).

Các âm trong âm nhạc càng trở nên phức tạp hơn khi phần tử cộng hưởng của nhạc cụ là một bề mặt hai chiều (two-dimensional) thay vì một sợi dây một chiều (one-dimensional). Các nhạc cụ dựa trên dao động của một sợi dây (guitar, piano, banjo, lute, dulcimer, v.v.) hoặc của một cột không khí trong ống (trumpet, sáo, clarinet, tuba, đàn ống, v.v.) thường tạo ra âm thanh gồm một tần số duy nhất (tần số “cơ bản”) và một hỗn hợp các hài. Tuy nhiên, các nhạc cụ dựa trên dao động của một tấm phẳng (trống thép, và một số loại chuông) tạo ra một dải tần số rộng hơn nhiều, không giới hạn ở các bội số nguyên (whole-number) của tần số cơ bản. Kết quả là một âm riêng biệt mà một số người thấy khó nghe.

Như bạn thấy, âm nhạc mang lại một lĩnh vực nghiên cứu phong phú về các tần số trộn lẫn và hiệu ứng của chúng. Các mục sau của chương này sẽ nói tới nhạc cụ như những nguồn dạng sóng để phân tích chi tiết hơn.

- **ÔN TẬP:**
- Dạng sóng *sinusoidal* (dạng sin) là dạng sóng có hình dạng giống hệt sóng sin.
- Dạng sóng *non-sinusoidal* (không sin) có thể là bất cứ thứ gì, từ một hình dạng sóng sin (sine-wave) bị méo tới một thứ hoàn toàn khác như sóng vuông.
- Dạng sóng nhiều tần số (Mixed-frequency) có thể được tạo ra một cách tình cờ, có chủ ý, hoặc đơn giản là tồn tại do tất yếu. Ví dụ, hầu hết các âm trong âm nhạc không gồm một sóng sin (sine-wave) một tần số duy nhất, mà là những pha trộn phong phú của các tần số khác nhau.
- Khi nhiều dạng sóng sin được trộn với nhau (như thường thấy trong âm nhạc), sóng sin (sine-wave) có tần số thấp nhất được gọi là *fundamental* (tần số cơ bản), còn các sóng sin (sine-waves) khác có tần số là bội số nguyên (whole-number) của sóng cơ bản được gọi là *harmonics* (hài).
- *Overtone* (bội âm) là một hài do một thiết bị cụ thể tạo ra. Overtone “thứ nhất” là tần số đầu tiên lớn hơn tần số cơ bản, còn overtone “thứ hai” là tần số lớn hơn kế tiếp được tạo ra. Các overtone liên tiếp có thể tương ứng hoặc không tương ứng với các hài tăng dần, tuỳ thuộc vào thiết bị tạo ra các tần số trộn lẫn. Một số thiết bị và hệ thống không cho phép hình thành một số hài nhất định, nên các overtone của chúng chỉ gồm một số (không phải tất cả) tần số hài.

## 7.2 Tín hiệu sóng vuông

Người ta đã thấy rằng *bất kỳ* dạng sóng không sin (non-sinusoidal) lặp lại nào cũng có thể được quy về một tổ hợp của điện áp DC, sóng sin và/hoặc sóng cosin (sóng sin lệch pha 90 độ) ở các biên độ và tần số khác nhau. Điều này đúng bất kể dạng sóng đang xét kỳ lạ hay phức tạp đến đâu. Miễn là nó lặp lại đều đặn theo thời gian, nó có thể quy về chuỗi sóng sin này. Cụ thể, người ta đã thấy rằng sóng vuông về mặt toán học tương đương với tổng của một sóng sin ở cùng tần số đó, cộng với một chuỗi vô hạn các sóng sin có tần số bội lẻ (odd-multiple) với biên độ giảm dần:

![](images/p168_1.png)

Sự thật này về dạng sóng thoạt đầu có thể có vẻ quá lạ để tin. Tuy nhiên, nếu sóng vuông thực sự là một chuỗi vô hạn các hài sóng sin cộng lại với nhau, thì hợp lý là ta có thể chứng minh điều này bằng cách cộng một số hài sóng sin để tạo ra một xấp xỉ gần đúng của sóng vuông. Lập luận này không chỉ đúng đắn mà còn dễ dàng minh hoạ bằng SPICE.

Mạch ta sẽ mô phỏng chẳng là gì khác ngoài một số nguồn điện áp AC sóng sin có biên độ và tần số phù hợp nối nối tiếp với nhau. Ta sẽ dùng SPICE để vẽ dạng sóng điện áp trên các tổ hợp nguồn điện áp được cộng thêm dần, như thế này: (Hình 7.5)

![](images/p168_2.png)

Hình 7.5: Sóng vuông được xấp xỉ bằng tổng các hài.

Trong mô phỏng SPICE cụ thể này, tôi đã cộng các nguồn điện áp hài bậc 1, 3, 5, 7 và 9 nối tiếp, tổng cộng năm nguồn điện áp AC. Tần số cơ bản là 50 Hz và mỗi hài, tất nhiên, là một bội số nguyên của tần số đó. Các con số biên độ (điện áp) không phải là số ngẫu nhiên; chúng được tính ra từ các phương trình trong chuỗi tần số (phân số 4/π nhân với 1, 1/3, 1/5, 1/7, v.v. cho mỗi hài lẻ tăng dần).

```
building a squarewave
v1 1 0 sin (0 1.27324 50 0 0)       1st harmonic (50 Hz)
v3 2 1 sin (0 424.413m 150 0 0)     3rd harmonic
v5 3 2 sin (0 254.648m 250 0 0)     5th harmonic
v7 4 3 sin (0 181.891m 350 0 0)     7th harmonic
v9 5 4 sin (0 141.471m 450 0 0)     9th harmonic
r1 5 0 10k
.tran 1m 20m
.plot tran v(1,0)    Plot 1st harmonic
.plot tran v(2,0)    Plot 1st + 3rd harmonics
.plot tran v(3,0)    Plot 1st + 3rd + 5th harmonics
.plot tran v(4,0)    Plot 1st + 3rd + 5th + 7th harmonics
.plot tran v(5,0)    Plot 1st + . . . + 9th harmonics
.end
```

Tôi sẽ thuật lại phân tích từng bước từ đây, giải thích điều ta đang nhìn thấy. Trong đồ thị đầu tiên này, ta thấy riêng sóng sin (sine-wave) tần số cơ bản (fundamental-frequency) 50 Hz. Nó chẳng là gì khác ngoài một hình sin thuần, không có thành phần hài thêm nào. Đây là loại dạng sóng do một nguồn power AC lý tưởng tạo ra: (Hình 7.6)

![](images/p169_1.png)

Hình 7.6: Sóng sin 50 Hz thuần.

Tiếp theo, ta thấy điều gì xảy ra khi dạng sóng sạch và đơn giản này được kết hợp với hài bậc ba (ba lần 50 Hz, tức 150 Hz). Đột nhiên, nó không còn trông như một sóng sin sạch nữa: (Hình 7.7)

![](images/p170_1.png)

Hình 7.7: Tổng của hài bậc 1 (50 Hz) và bậc 3 (150 Hz) xấp xỉ một sóng vuông 50 Hz.

Thời gian lên và xuống giữa các chu kỳ dương và âm giờ dốc hơn nhiều, và các đỉnh của sóng gần trở nên phẳng như sóng vuông hơn. Hãy xem điều gì xảy ra khi ta thêm tần số hài lẻ kế tiếp: (Hình 7.8)

Thay đổi dễ thấy nhất ở đây là các đỉnh của sóng còn phẳng hơn nữa. Có thêm vài chỗ lõm và nhô ở mỗi đầu của sóng, nhưng các chỗ lõm và nhô đó có biên độ nhỏ hơn trước. Hãy xem tiếp khi ta thêm dạng sóng hài lẻ kế tiếp vào hỗn hợp: (Hình 7.9)

Ở đây ta có thể thấy sóng trở nên phẳng hơn ở mỗi đỉnh. Cuối cùng, thêm hài bậc 9, nguồn điện áp sóng sin thứ năm trong mạch, ta có kết quả này: (Hình 7.10)

Kết quả cuối cùng của việc cộng năm dạng sóng hài lẻ đầu tiên với nhau (tất nhiên tất cả đều ở biên độ phù hợp) là một xấp xỉ gần đúng của sóng vuông. Mục đích của việc làm này là minh hoạ cách ta có thể dựng một sóng vuông từ nhiều sóng sin ở các tần số khác nhau, để chứng minh rằng một sóng vuông thuần thực sự tương đương với một *chuỗi* sóng sin. Khi một điện áp AC sóng vuông được đặt vào một mạch có linh kiện điện kháng (capacitor và inductor), các linh kiện đó phản ứng như thể chúng đang chịu nhiều điện áp sóng sin có tần số khác nhau, và thực tế đúng là như vậy.

Việc các sóng không sin (non-sinusoidal) lặp lại tương đương với một chuỗi xác định gồm điện áp DC, sóng sin và/hoặc sóng cosin cộng lại là hệ quả của cách sóng hoạt động: một tính chất cơ bản của mọi hiện tượng liên quan tới sóng (wave-related), dù là điện hay không. Quá trình toán học quy một sóng không sin (non-sinusoidal) về các tần số thành phần này được gọi là *Fourier analysis* (phân tích Fourier), mà chi tiết của nó vượt xa phạm vi cuốn sách này. Tuy nhiên, các thuật toán máy tính đã

![](images/p171_1.png)

Hình 7.8: Tổng của hài bậc 1, 3 và 5 xấp xỉ sóng vuông.

![](images/p171_2.png)

Hình 7.9: Tổng của hài bậc 1, 3, 5 và 7 xấp xỉ sóng vuông.

![](images/p172_1.png)

Hình 7.10: Tổng của hài bậc 1, 3, 5, 7 và 9 xấp xỉ sóng vuông.

được tạo ra để thực hiện phân tích này ở tốc độ cao trên các dạng sóng thực, và ứng dụng của nó trong chất lượng power AC và phân tích tín hiệu rất phổ biến.

SPICE có khả năng lấy mẫu một dạng sóng và quy nó về các hài sóng sin thành phần bằng một thuật toán *Fourier Transform* (biến đổi Fourier), xuất kết quả phân tích tần số thành một bảng số. Hãy thử điều này với một sóng vuông, thứ mà ta đã biết là gồm các sóng sin hài lẻ (odd-harmonic):

```
squarewave analysis netlist
v1 1 0 pulse (-1 1 0 .1m .1m 10m 20m)
r1 1 0 10k
.tran 1m 40m
.plot tran v(1,0)
.four 50 v(1,0)
.end
```

Tuỳ chọn *pulse* trong dòng netlist mô tả nguồn điện áp `v1` chỉ thị cho SPICE mô phỏng một dạng sóng “xung” hình vuông (square-shaped), trong trường hợp này là xung đối xứng (thời gian bằng nhau cho mỗi nửa chu kỳ (half-cycle)) và có biên độ đỉnh 1 volt. Trước hết ta sẽ vẽ sóng vuông cần phân tích: (Hình 7.11)

Tiếp theo, ta sẽ in kết quả phân tích Fourier do SPICE tạo ra cho sóng vuông này: Ở đây, (Hình 7.12) SPICE đã phân tách dạng sóng thành một phổ các tần số sin cho tới hài bậc chín, cộng với một điện áp DC nhỏ có nhãn `DC component`. Tôi đã phải cho SPICE biết tần số cơ bản (với sóng vuông có chu kỳ 20 millisecond, tần số này là 50 Hz), để nó biết cách phân loại các hài. Hãy để ý các

![](images/p173_1.png)

Hình 7.11: Sóng vuông cho phân tích Fourier bằng SPICE

```
fourier components of transient response v(1)
dc component =  -2.439E-02
harmonic  frequency   fourier     normalized   phase   normalized
no          (hz)     component    component    (deg)   phase (deg)
1         5.000E+01   1.274E+00     1.000000    -2.195       0.000
2         1.000E+02   4.892E-02     0.038415   -94.390     -92.195
3         1.500E+02   4.253E-01     0.333987    -6.585      -4.390
4         2.000E+02   4.936E-02     0.038757   -98.780     -96.585
5         2.500E+02   2.562E-01     0.201179   -10.976      -8.780
6         3.000E+02   5.010E-02     0.039337  -103.171    -100.976
7         3.500E+02   1.841E-01     0.144549   -15.366     -13.171
8         4.000E+02   5.116E-02     0.040175  -107.561    -105.366
9         4.500E+02   1.443E-01     0.113316   -19.756     -17.561
total harmonic distortion =     43.805747  percent
```

![](images/p174_1.png)

Hình 7.12: Đồ thị kết quả phân tích Fourier.

con số của mọi hài bậc chẵn (2, 4, 6, 8) nhỏ đến mức nào, và biên độ của các hài bậc lẻ giảm dần ra sao (bậc 1 lớn nhất, bậc 9 nhỏ nhất).

Chính kỹ thuật “biến đổi Fourier” này thường được dùng trong các thiết bị đo power bằng máy tính, lấy mẫu (các) dạng sóng AC và xác định thành phần hài của chúng. Một thuật toán máy tính thông dụng (chuỗi các bước chương trình để thực hiện một nhiệm vụ) cho việc này là hàm *Fast Fourier Transform* hay *FFT* (biến đổi Fourier nhanh). Bạn không cần quan tâm chính xác các chương trình máy tính này hoạt động như thế nào, nhưng hãy biết về sự tồn tại và ứng dụng của chúng.

Chính kỹ thuật toán học dùng trong SPICE để phân tích thành phần hài của sóng này có thể được áp dụng để phân tích kỹ thuật âm nhạc: phân tách bất kỳ âm thanh cụ thể nào thành các tần số sóng sin (sine-wave) thành phần. Thực tế, có thể bạn đã từng thấy một thiết bị được thiết kế để làm đúng việc đó mà không nhận ra nó là gì! *Graphic equalizer* (bộ chỉnh âm đồ hoạ) là một thiết bị âm thanh stereo trung thực cao (high-fidelity) dùng để điều chỉnh (và đôi khi hiển thị) bản chất thành phần hài của âm nhạc. Được trang bị nhiều núm vặn hoặc cần trượt, equalizer có khả năng làm suy giảm (giảm) có chọn lọc biên độ của những tần số nhất định có trong âm nhạc, để “tuỳ biến” âm thanh cho người nghe. Thường sẽ có một màn hình “đồ thị thanh” (bar graph) cạnh mỗi cần điều chỉnh, hiển thị biên độ của từng tần số cụ thể. (Hình 7.13)

Một thiết bị được chế tạo chỉ để hiển thị – chứ không điều chỉnh – biên độ của từng dải tần số cho một tín hiệu nhiều tần số (mixed-frequency) thường được gọi là *spectrum analyzer* (máy phân tích phổ). Thiết kế của máy phân tích phổ có thể đơn giản như một bộ mạch “lọc” (xem chương sau để biết chi tiết) được thiết kế để tách các tần số khác nhau ra khỏi nhau, hoặc phức tạp như một máy tính số chuyên dụng (special-purpose) chạy thuật toán FFT để tách tín hiệu về mặt toán học thành các thành phần hài. Máy phân tích phổ thường được thiết kế để phân tích các tín hiệu tần số cực cao (high-frequency), như tín hiệu do máy phát vô tuyến và phần cứng mạng máy tính tạo ra. Ở dạng đó, chúng thường có hình dáng giống một oscilloscope: (Hình 7.14)

Giống như oscilloscope, máy phân tích phổ dùng một CRT (hoặc một màn hình máy tính mô phỏng CRT) để hiển thị đồ thị của tín hiệu. Không giống oscilloscope, đồ thị này là biên độ theo *tần số* thay vì biên độ theo *thời gian*. Về bản chất, máy phân tích tần số cho người vận hành một Bode

![](images/p175_1.png)

Hình 7.13: Bộ chỉnh âm đồ hoạ âm thanh Hi-Fi.

![](images/p175_2.png)

Hình 7.14: Máy phân tích phổ hiển thị biên độ theo hàm của tần số.

plot của tín hiệu: thứ mà kỹ sư có thể gọi là phân tích *miền tần số (frequency-domain)* thay vì phân tích *miền thời gian (time-domain)*.

Thuật ngữ “miền” (domain) là thuật ngữ toán học: một từ tinh tế để mô tả trục ngang của đồ thị. Do đó, đồ thị biên độ (dọc) theo thời gian (ngang) của oscilloscope là một phân tích “miền thời gian (time-domain)”, còn đồ thị biên độ (dọc) theo tần số (ngang) của máy phân tích phổ là một phân tích “miền tần số (frequency-domain)”. Khi ta dùng SPICE để vẽ biên độ tín hiệu (biên độ điện áp hoặc dòng điện) trên một dải tần số, ta đang thực hiện phân tích *miền tần số (frequency-domain)*.

Xin để ý rằng phân tích Fourier từ mô phỏng SPICE vừa rồi không “hoàn hảo”. Lý tưởng thì biên độ của mọi hài bậc chẵn phải hoàn toàn bằng không, và thành phần DC cũng vậy. Một lần nữa, đây không hẳn là một điểm “khó chiều” của SPICE mà là một tính chất của dạng sóng nói chung. Một dạng sóng có thời lượng vô hạn (số chu kỳ vô hạn) có thể được phân tích với độ chính xác tuyệt đối, nhưng máy tính có càng ít chu kỳ để phân tích thì kết quả phân tích càng kém chính xác. Chỉ khi ta có một phương trình mô tả trọn vẹn một dạng sóng thì phân tích Fourier mới có thể quy nó về một chuỗi xác định các dạng sóng sin. Một sóng lặp lại càng ít lần thì tần số của nó càng kém chắc chắn. Đẩy khái niệm này tới cực điểm logic của nó, một xung ngắn – một dạng sóng thậm chí không hoàn thành một chu kỳ – thực ra *không có tần số*, mà hoạt động như một dải tần số vô hạn. Nguyên lý này chung cho *mọi* hiện tượng dựa trên sóng (wave-based), không chỉ điện áp và dòng điện AC.

Chỉ cần nói rằng số chu kỳ và độ chắc chắn của (các) thành phần tần số của một dạng sóng liên hệ trực tiếp với nhau. Ta có thể cải thiện độ chính xác của phân tích ở đây bằng cách để sóng dao động liên tục qua nhiều chu kỳ, và kết quả sẽ là một phân tích phổ phù hợp hơn với lý tưởng. Trong phân tích sau, tôi đã bỏ đồ thị dạng sóng cho ngắn gọn – nó chỉ là một sóng vuông rất dài:

```
squarewave
v1 1 0 pulse (-1 1 0 .1m .1m 10m 20m)
r1 1 0 10k
.option limpts=1001
.tran 1m 1
.plot tran v(1,0)
.four 50 v(1,0)
.end
```

Hãy để ý rằng phân tích này (Hình 7.15) cho thấy điện áp thành phần DC ít hơn và biên độ thấp hơn cho mỗi sóng sin tần số hài bậc chẵn, tất cả là nhờ ta để máy tính lấy mẫu nhiều chu kỳ của sóng hơn. Một lần nữa, sự thiếu chính xác của phân tích thứ nhất không hẳn là một khiếm khuyết của SPICE mà là một tính chất cơ bản của sóng và của phân tích tín hiệu.

- **ÔN TẬP:**
- Sóng vuông tương đương với một sóng sin ở cùng tần số (cơ bản) cộng với một chuỗi vô hạn các hài sóng sin (sine-wave) bội lẻ (odd-multiple) với biên độ giảm dần.
- Có những thuật toán máy tính có khả năng lấy mẫu dạng sóng và xác định các thành phần sin cấu thành của chúng. Thuật toán *Fourier Transform* (biến đổi Fourier) (đặc biệt là *Fast Fourier Transform*, hay *FFT*) thường được dùng trong các chương trình mô phỏng mạch trên máy tính như SPICE và trong thiết bị đo điện tử để xác định chất lượng power.

```
fourier components of transient response v(1)
dc component =   9.999E-03
harmonic  frequency    fourier    normalized   phase   normalized
no           (hz)     component   component    (deg)   phase (deg)
1         5.000E+01   1.273E+00     1.000000    -1.800       0.000
2         1.000E+02   1.999E-02     0.015704    86.382      88.182
3         1.500E+02   4.238E-01     0.332897    -5.400      -3.600
4         2.000E+02   1.997E-02     0.015688    82.764      84.564
5         2.500E+02   2.536E-01     0.199215    -9.000      -7.200
6         3.000E+02   1.994E-02     0.015663    79.146      80.946
7         3.500E+02   1.804E-01     0.141737   -12.600     -10.800
8         4.000E+02   1.989E-02     0.015627    75.529      77.329
9         4.500E+02   1.396E-01     0.109662   -16.199     -14.399
```

![](images/p177_1.png)

Hình 7.15: Phân tích Fourier được cải thiện.

## 7.3 Các dạng sóng khác

Dù có vẻ lạ, *bất kỳ* dạng sóng không sin (non-sinusoidal) lặp lại nào thực ra cũng tương đương với một chuỗi các dạng sóng sin có biên độ và tần số khác nhau cộng lại với nhau. Sóng vuông là một trường hợp rất phổ biến và được hiểu rõ (well-understood), nhưng không phải trường hợp duy nhất.

Các thiết bị điều khiển power điện tử như transistor và silicon-controlled rectifier (*SCR*, chỉnh lưu điều khiển bằng silicon) thường tạo ra dạng sóng điện áp và dòng điện về cơ bản là những phiên bản bị cắt vụn (chopped-up) của AC sóng sin (sine-wave) vốn “sạch” (thuần) từ nguồn power. Các thiết bị này có khả năng *thay đổi* điện trở của chúng một cách đột ngột khi có điện áp hoặc dòng điện tín hiệu điều khiển đặt vào, nhờ đó “bật” hoặc “tắt” gần như tức thời, tạo ra dạng sóng dòng điện chẳng mấy giống dạng sóng điện áp nguồn cấp cho mạch. Các dạng sóng dòng điện này sau đó tạo ra thay đổi trong dạng sóng điện áp tới các linh kiện khác trong mạch, do sụt áp mà dòng điện không sin (non-sinusoidal) tạo ra qua các trở kháng trong mạch.

Các linh kiện trong mạch làm méo hình dạng sóng sin (sine-wave) bình thường của điện áp hoặc dòng điện AC được gọi là *nonlinear* (phi tuyến). Các linh kiện phi tuyến như SCR được dùng phổ biến trong điện tử công suất (power electronics) nhờ khả năng điều chỉnh lượng power điện lớn mà không tiêu tán nhiều nhiệt. Dù đây là một lợi thế về mặt hiệu suất năng lượng, sự méo dạng sóng mà chúng gây ra có thể gây ra vấn đề.

Các dạng sóng không sin (non-sinusoidal) này, bất kể hình dạng thực của chúng, đều tương đương với một chuỗi các dạng sóng sin có tần số cao hơn (hài). Nếu người thiết kế mạch không tính tới, các dạng sóng hài do linh kiện chuyển mạch điện tử tạo ra có thể gây ra hoạt động thất thường của mạch. Trong ngành power điện ngày càng thường thấy hiện tượng transformer và motor bị quá nhiệt do méo hình dạng sóng sin của điện áp lưới power AC bắt nguồn từ các load “chuyển mạch” như máy tính và đèn hiệu suất cao (high-efficiency). Đây không phải là bài tập lý thuyết: nó rất thực tế và có thể rất phiền toái.

Trong mục này, tôi sẽ khảo sát vài dạng sóng phổ biến hơn cả và cho thấy các thành phần hài của chúng bằng phân tích Fourier dùng SPICE.

Một cách rất phổ biến tạo ra hài trong hệ thống power AC là khi AC được chuyển đổi, hay “chỉnh lưu” (rectified) thành DC. Việc này thường được làm bằng các linh kiện gọi là *diodes*, chỉ cho dòng điện đi qua theo một chiều. Kiểu chỉnh lưu AC/DC đơn giản nhất là *nửa sóng (half-wave)*, trong đó một diode duy nhất chặn một nửa dòng điện AC (theo thời gian) không cho đi qua load. (Hình 7.16) Kỳ lạ thay, ký hiệu sơ đồ diode theo quy ước được vẽ sao cho electron chạy *ngược* chiều đầu mũi tên của ký hiệu:

Trước hết, ta sẽ xem SPICE phân tích dạng sóng nguồn, một điện áp sóng sin thuần, như thế nào: (Hình 7.18)

Tuy nhiên, hãy để ý các thành phần hài và DC cực nhỏ của dạng sóng sin này trong bảng trên, quá nhỏ để hiện trên đồ thị hài ở trên. Lý tưởng thì chỉ có tần số cơ bản hiện ra (vì là một sóng sin hoàn hảo), nhưng các con số phân tích Fourier của ta không hoàn hảo vì SPICE không có điều kiện lấy mẫu một dạng sóng có thời lượng vô hạn. Tiếp theo, ta sẽ so sánh điều này với phân tích Fourier của điện áp nửa sóng (half-wave)

![](images/p179_1.png)

Hình 7.16: Bộ chỉnh lưu nửa sóng (Half-wave).

```
halfwave rectifier
v1 1 0 sin(0 15 60 0 0)
rload 2 0 10k
d1 1 2 mod1
.model mod1 d
.tran .5m 17m
.plot tran v(1,0) v(2,0)
.four 60 v(1,0) v(2,0)
.end
halfwave rectifier
```

```
fourier components of transient response v(1)
dc component =   8.016E-04
harmonic   frequency  fourier    normalized   phase   normalized
no         (hz)      component   component    (deg)   phase (deg)
1        6.000E+01   1.482E+01     1.000000    -0.005       0.000
2        1.200E+02   2.492E-03     0.000168  -104.347    -104.342
3        1.800E+02   6.465E-04     0.000044   -86.663     -86.658
4        2.400E+02   1.132E-03     0.000076   -61.324     -61.319
5        3.000E+02   1.185E-03     0.000080   -70.091     -70.086
6        3.600E+02   1.092E-03     0.000074   -63.607     -63.602
7        4.200E+02   1.220E-03     0.000082   -56.288     -56.283
8        4.800E+02   1.354E-03     0.000091   -54.669     -54.664
9        5.400E+02   1.467E-03     0.000099   -52.660     -52.655
```

![](images/p180_1.png)

Hình 7.17: Các dạng sóng của bộ chỉnh lưu nửa sóng (Half-wave). V(1)+0.4 dịch sóng sin đầu vào V(1) lên cho dễ nhìn. Đây không phải là một phần của mô phỏng.

![](images/p180_2.png)

Hình 7.18: Phân tích Fourier của sóng sin đầu vào.

đã được “chỉnh lưu” trên resistor load: (Hình 7.19)

```
fourier components of transient response v(2)
dc component =   4.456E+00
harmonic  frequency   fourier    normalized   phase    normalized
no         (hz)      component   component    (deg)    phase (deg)
1        6.000E+01   7.000E+00     1.000000    -0.195       0.000
2        1.200E+02   3.016E+00     0.430849   -89.765     -89.570
3        1.800E+02   1.206E-01     0.017223  -168.005    -167.810
4        2.400E+02   5.149E-01     0.073556   -87.295     -87.100
5        3.000E+02   6.382E-02     0.009117  -152.790    -152.595
6        3.600E+02   1.727E-01     0.024676   -79.362     -79.167
7        4.200E+02   4.492E-02     0.006417  -132.420    -132.224
8        4.800E+02   7.493E-02     0.010703   -61.479     -61.284
9        5.400E+02   4.051E-02     0.005787  -115.085    -114.889
```

![](images/p181_1.png)

Hình 7.19: Phân tích Fourier của đầu ra nửa sóng (half-wave).

Hãy để ý các hài bội chẵn (even-multiple) tương đối lớn trong phân tích này. Khi cắt bỏ một nửa sóng AC, ta đã đưa vào mạch tương đương của nhiều dạng sóng sin (thực ra là cosin) tần số cao hơn (higher-frequency) so với sóng sin (sine-wave) thuần ban đầu. Cũng hãy để ý thành phần DC lớn: 4.456 volt. Vì dạng sóng điện áp AC của ta đã được “chỉnh lưu” (chỉ được đẩy theo một chiều qua load thay vì qua lại (back-and-forth)), nó hoạt động giống DC hơn nhiều.

Một phương pháp chuyển đổi AC/DC khác được gọi là *toàn sóng (full-wave)* (Hình 7.20), như bạn có thể đã đoán, nó tận dụng trọn chu kỳ power AC từ nguồn, đảo cực tính của một nửa chu kỳ AC để electron luôn chạy qua load theo cùng một chiều. Tôi sẽ không làm bạn chán với chi tiết chính xác việc này được thực hiện ra sao, nhưng ta có thể khảo sát dạng sóng (Hình 7.21) và phân tích hài của nó bằng SPICE: (Hình 7.22)

![](images/p182_1.png)

Hình 7.20: Mạch chỉnh lưu toàn sóng (Full-wave).

```
fullwave bridge rectifier
v1 1 0 sin(0 15 60 0 0)
rload 2 3 10k
d1 1 2 mod1
d2 0 2 mod1
d3 3 1 mod1
d4 3 0 mod1
.model mod1 d
.tran .5m 17m
.plot tran v(1,0) v(2,3)
.four 60 v(2,3)
.end
```

![](images/p182_2.png)

Hình 7.21: Các dạng sóng của bộ chỉnh lưu toàn sóng (full-wave)

```
fourier components of transient response v(2,3)
dc component =   8.273E+00
harmonic   frequency  fourier    normalized   phase   normalized
no         (hz)      component   component    (deg)   phase (deg)
1        6.000E+01   7.000E-02     1.000000   -93.519       0.000
2        1.200E+02   5.997E+00    85.669415   -90.230       3.289
3        1.800E+02   7.241E-02     1.034465   -93.787      -0.267
4        2.400E+02   1.013E+00    14.465161   -92.492       1.027
5        3.000E+02   7.364E-02     1.052023   -95.026      -1.507
6        3.600E+02   3.337E-01     4.767350  -100.271      -6.752
7        4.200E+02   7.496E-02     1.070827   -94.023      -0.504
8        4.800E+02   1.404E-01     2.006043  -118.839     -25.319
9        5.400E+02   7.457E-02     1.065240   -90.907       2.612
```

![](images/p183_1.png)

Hình 7.22: Phân tích Fourier của đầu ra bộ chỉnh lưu toàn sóng (full-wave).

Khác biệt lớn làm sao! Theo biến đổi Fourier của SPICE, dạng sóng này có một thành phần hài bậc 2 với biên độ lớn hơn 85 lần so với tần số nguồn AC ban đầu! Thành phần DC của sóng này hiện ra là 8.273 volt (gần gấp đôi so với mạch chỉnh lưu nửa sóng (half-wave)) trong khi hài bậc hai có biên độ gần 6 volt. Hãy để ý tất cả các hài khác ở phía dưới bảng. Các hài lẻ thực ra mạnh hơn ở một số tần số cao hơn so với ở các tần số thấp hơn, điều này khá thú vị.

Như bạn thấy, thứ có thể bắt đầu là một sóng sin (sine-wave) AC gọn gàng, đơn giản có thể kết thúc thành một mớ hỗn độn phức tạp gồm các hài sau khi đi qua chỉ vài linh kiện điện tử. Dù người mới học mạch điện không cần hiểu phần toán phức tạp đằng sau toàn bộ phép biến đổi Fourier này, điều cực kỳ quan trọng là nhận ra các nguyên lý đang tác động và nắm được các hiệu ứng thực tế mà tín hiệu hài có thể gây ra cho mạch. Các hiệu ứng thực tế của tần số hài trong mạch sẽ được tìm hiểu trong mục cuối của chương này, nhưng trước đó ta sẽ xem kỹ hơn các dạng sóng và các hài tương ứng của chúng.

- **ÔN TẬP:**
- *Bất kỳ* dạng sóng nào, miễn là nó lặp lại, đều có thể quy về một chuỗi các dạng sóng sin cộng lại với nhau. Các dạng sóng khác nhau gồm các pha trộn khác nhau của các hài sóng sin (sine-wave).
- Chỉnh lưu AC thành DC là một nguồn hài rất phổ biến trong các hệ thống power công nghiệp.

## 7.4 Thêm về phân tích phổ

Phân tích Fourier bằng máy tính, đặc biệt ở dạng thuật toán *FFT*, là một công cụ mạnh mẽ để hiểu sâu thêm về dạng sóng và các thành phần phổ liên quan của chúng. Chính chương trình toán học được lập trình vào trình mô phỏng SPICE dưới dạng tuỳ chọn `.fourier` này cũng được lập trình vào nhiều thiết bị đo kiểm điện tử để thực hiện phân tích Fourier thời gian thực (real-time) trên các tín hiệu đo được. Mục này dành cho việc dùng những công cụ như vậy và phân tích vài dạng sóng khác nhau.

Trước hết ta có một sóng sin đơn giản ở tần số 523.25 Hz. Giá trị tần số cụ thể này là cao độ “C” trên bàn phím piano, cao hơn “C giữa” (middle C) một octave. Thực ra, tín hiệu đo cho phần minh hoạ này được tạo ra bởi một đàn phím điện tử đặt để tạo âm của sáo panflute, “giọng” nhạc cụ gần nhất tôi tìm được giống một sóng sin hoàn hảo. Đồ thị dưới đây được lấy từ màn hình oscilloscope, cho thấy biên độ tín hiệu (điện áp) theo thời gian: (Hình 7.23)

Xem bằng oscilloscope, sóng sin trông như một đường cong lượn sóng vạch theo chiều ngang trên màn hình. Trục ngang của màn hình oscilloscope này được ghi chữ “Time” và một mũi tên chỉ theo chiều thời gian trôi. Tất nhiên, chính đường cong biểu diễn sự tăng và giảm tuần hoàn của điện áp theo thời gian.

Quan sát kỹ sẽ thấy những điểm không hoàn hảo trong hình dạng sóng sin (sine-wave). Đáng tiếc là đây là kết quả của chính thiết bị dùng để phân tích dạng sóng. Những đặc điểm như thế này do điểm “khó chiều” của thiết bị đo gây ra về mặt kỹ thuật được gọi là *artifacts* (giả tượng): những hiện tượng tồn tại chỉ vì một đặc điểm riêng của thiết bị dùng để thực hiện thí nghiệm.

![](images/p185_1.png)

Hình 7.23: Màn hình oscilloscope: điện áp theo thời gian.

Nếu ta xem cùng điện áp AC này trên một máy phân tích phổ, kết quả khá khác: (Hình 7.24)

Như bạn thấy, trục ngang của màn hình được ghi chữ “Frequency,” chỉ miền của phép đo này. Đỉnh duy nhất trên đường cong biểu diễn sự chiếm ưu thế của một tần số duy nhất trong dải tần số mà bề rộng màn hình bao phủ. Nếu thang đo của máy phân tích này có ghi số, bạn sẽ thấy đỉnh này nằm ở 523.25 Hz. Chiều cao của đỉnh biểu diễn biên độ tín hiệu (điện áp).

Nếu ta trộn ba âm sóng sin (sine-wave) khác nhau trên đàn phím điện tử (C-E-G, hợp âm Đô trưởng (C-major)) và đo kết quả, cả màn hình oscilloscope lẫn màn hình máy phân tích phổ đều phản ánh độ phức tạp tăng lên này: (Hình 7.25)

Màn hình oscilloscope (miền thời gian (time-domain)) cho thấy một dạng sóng có nhiều đỉnh và đáy hơn trước nhiều, kết quả trực tiếp của sự trộn ba tần số này. Như bạn sẽ để ý, một số đỉnh cao hơn các đỉnh của dạng sóng một cao độ (single-pitch) ban đầu, còn một số khác thấp hơn. Đây là kết quả của ba dạng sóng khác nhau lần lượt tăng cường và triệt tiêu lẫn nhau khi độ lệch pha tương ứng của chúng thay đổi theo thời gian.

Màn hình phổ (miền tần số (frequency-domain)) dễ diễn giải hơn nhiều: mỗi cao độ được biểu diễn bằng một đỉnh riêng trên đường cong. (Hình 7.26) Sự chênh lệch chiều cao giữa ba đỉnh này là một giả tượng khác của thiết bị đo: hệ quả của những hạn chế trong thiết bị dùng để tạo và phân tích các dạng sóng này, chứ không phải một đặc tính tất yếu của chính hợp âm.

Như đã nói trước đây, thiết bị dùng để tạo các dạng sóng này là một đàn phím điện tử: một nhạc cụ được thiết kế để mô phỏng âm của nhiều nhạc cụ khác nhau. “Giọng” panflute

![](images/p186_1.png)

Hình 7.24: Màn hình máy phân tích phổ: điện áp theo tần số.

![](images/p186_2.png)

Hình 7.25: Màn hình oscilloscope: ba âm.

![](images/p187_1.png)

Hình 7.26: Màn hình máy phân tích phổ: ba âm.

được chọn cho các phần minh hoạ đầu tiên vì nó giống một sóng sin thuần nhất (một tần số duy nhất trên màn hình máy phân tích phổ). Tuy nhiên, các “giọng” nhạc cụ khác không đơn giản như giọng này. Thực tế, âm độc nhất do *bất kỳ* nhạc cụ nào tạo ra là hàm của dạng sóng của nó (hay phổ tần số của nó). Ví dụ, hãy xem tín hiệu của một âm trumpet: (Hình 7.27)

Tần số cơ bản của âm này giống như trong ví dụ panflute đầu tiên: 523.25 Hz, cao hơn “C giữa” (middle C) một octave. Bản thân dạng sóng còn lâu mới là một dạng sóng sin thuần và đơn giản. Biết rằng bất kỳ dạng sóng không sin (non-sinusoidal) lặp lại nào cũng tương đương với một chuỗi các dạng sóng sin ở các biên độ và tần số khác nhau, ta nên chờ đợi thấy nhiều đỉnh trên màn hình máy phân tích phổ: (Hình 7.28)

Quả thật vậy! Thành phần tần số cơ bản 523.25 Hz được biểu diễn bằng đỉnh ngoài cùng bên trái (left-most), với mỗi hài kế tiếp được biểu diễn bằng một đỉnh riêng dọc theo bề rộng màn hình máy phân tích. Hài bậc hai có tần số gấp đôi tần số cơ bản (1046.5 Hz), hài bậc ba gấp ba tần số cơ bản (1569.75 Hz), và cứ thế. Màn hình này chỉ hiển thị sáu hài đầu tiên, nhưng còn nhiều hài nữa tạo nên âm phức tạp này.

Thử một giọng nhạc cụ khác (accordion) trên đàn phím, ta có một đồ thị oscilloscope (miền thời gian (time-domain)) (Hình 7.29) và màn hình máy phân tích phổ (miền tần số (frequency-domain)) phức tạp tương tự: (Hình 7.30)

Hãy để ý sự khác biệt về biên độ hài tương đối (chiều cao các đỉnh) trên màn hình phổ của trumpet và accordion. Cả hai âm nhạc cụ đều chứa các hài từ bậc 1 (cơ bản) tới bậc 6 (và hơn nữa!), nhưng tỷ lệ không giống nhau. Mỗi nhạc cụ có một “chữ ký” hài độc nhất trong âm của nó. Hãy nhớ rằng toàn bộ độ phức tạp này là của *một nốt đơn* chơi bằng hai “giọng” nhạc cụ này. Nhiều nốt chơi trên một

![](images/p188_1.png)

Hình 7.27: Màn hình oscilloscope: dạng sóng của một âm trumpet.

![](images/p188_2.png)

Hình 7.28: Phổ của một âm trumpet.

![](images/p189_1.png)

Hình 7.29: Màn hình oscilloscope: dạng sóng của âm accordion.

![](images/p189_2.png)

Hình 7.30: Phổ của âm accordion.

cây accordion, chẳng hạn, sẽ tạo ra một hỗn hợp tần số phức tạp hơn nhiều so với những gì thấy ở đây.

Khả năng phân tích của oscilloscope và máy phân tích phổ cho phép ta rút ra các quy tắc chung về dạng sóng và phổ hài của chúng từ các ví dụ dạng sóng thực. Ta đã biết rằng bất kỳ sai lệch nào so với một sóng sin (sine-wave) thuần đều tương đương với một hỗn hợp của nhiều dạng sóng sin (sine-wave) ở các biên độ và tần số khác nhau. Tuy nhiên, quan sát kỹ cho phép ta nói cụ thể hơn thế. Ví dụ, hãy để ý các đồ thị miền thời gian (time-) (Hình 7.31) và miền tần số (frequency-domain) (Hình 7.32) của một dạng sóng xấp xỉ sóng vuông:

![](images/p190_1.png)

Hình 7.31: Màn hình oscilloscope miền thời gian (time-domain) của một sóng vuông

Theo phân tích phổ, dạng sóng này *không* chứa hài bậc chẵn nào, chỉ có hài bậc lẻ. Dù màn hình này không hiển thị các tần số vượt quá hài bậc sáu, quy luật chỉ có hài lẻ (odd-only) với biên độ giảm dần tiếp tục mãi. Điều này chẳng có gì ngạc nhiên, vì ta đã thấy với SPICE rằng sóng vuông gồm vô số hài lẻ. Tuy nhiên, các âm trumpet và accordion chứa *cả* hài chẵn lẫn hài lẻ. Sự khác biệt về thành phần hài này đáng chú ý. Hãy tiếp tục khảo sát với phân tích một sóng tam giác: (Hình 7.33)

Trong dạng sóng này thực tế không có hài bậc chẵn nào: (Hình 7.34) các đỉnh tần số đáng kể duy nhất trên màn hình máy phân tích phổ thuộc về các bội số lẻ (odd-numbered) của tần số cơ bản. Có thể thấy những đỉnh nhỏ xíu ở hài bậc hai, bốn và sáu, nhưng đó là do những điểm không hoàn hảo trong dạng sóng tam giác cụ thể này (một lần nữa, là giả tượng của thiết bị đo dùng trong phân tích này). Một dạng sóng tam giác hoàn hảo không tạo ra hài bậc chẵn nào, cũng như một sóng vuông hoàn hảo. Quan sát là thấy rõ phổ hài của sóng tam giác không giống hệt phổ của sóng vuông: các đỉnh hài tương ứng có chiều cao khác nhau. Tuy nhiên, hai dạng sóng khác nhau này

![](images/p191_1.png)

Hình 7.32: Phổ (miền tần số (frequency-domain)) của một sóng vuông.

![](images/p191_2.png)

Hình 7.33: Màn hình oscilloscope miền thời gian (time-domain) của một sóng tam giác.

![](images/p192_1.png)

Hình 7.34: Phổ của một sóng tam giác.

giống nhau ở chỗ không có hài bậc chẵn.

Hãy khảo sát một dạng sóng khác, dạng sóng này rất giống sóng tam giác, chỉ khác là thời gian lên (rise-time) của nó không bằng thời gian xuống (fall-time). Được gọi là *sawtooth wave* (sóng răng cưa), đồ thị oscilloscope của nó cho thấy cái tên này rất xứng: (Hình 7.35)

Khi vẽ phân tích phổ của dạng sóng này, ta thấy một kết quả khá khác với kết quả của sóng tam giác thông thường, vì phân tích này cho thấy sự có mặt mạnh mẽ của các hài bậc chẵn (even-numbered) (bậc hai và bậc bốn): (Hình 7.36)

Sự phân biệt giữa một dạng sóng có hài bậc chẵn và không có hài bậc chẵn nằm ở khác biệt giữa dạng sóng tam giác và dạng sóng răng cưa. Khác biệt đó là tính *đối xứng* ở trên và dưới đường tâm nằm ngang của sóng. Một dạng sóng đối xứng ở trên và dưới đường tâm của nó (hình dạng ở hai phía là ảnh gương chính xác của nhau) sẽ *không* chứa hài bậc chẵn (even-numbered) nào. (Hình 7.37)

Sóng vuông, sóng tam giác và sóng sin thuần đều thể hiện tính đối xứng này, và đều không có hài bậc chẵn. Các dạng sóng như âm trumpet, âm accordion và sóng răng cưa không đối xứng quanh đường tâm của chúng và do đó *có* chứa hài bậc chẵn. (Hình 7.38)

Không nên nhầm nguyên lý đối xứng qua đường tâm này với đối xứng quanh đường *không*. Trong các ví dụ đã cho, đường tâm nằm ngang của dạng sóng tình cờ là không volt trên đồ thị miền thời gian (time-domain), nhưng điều này không liên quan gì tới thành phần hài. Quy tắc về thành phần hài này (hài bậc chẵn chỉ có ở các dạng sóng không đối xứng) áp dụng dù dạng sóng có bị dịch lên trên hay xuống dưới không volt bởi một “thành phần DC” hay không. Để làm rõ thêm, tôi sẽ cho thấy cùng các bộ dạng sóng đó, bị dịch bởi điện áp DC, và lưu ý rằng thành phần hài của chúng không thay đổi. (Hình 7.39)

![](images/p193_1.png)

Hình 7.35: Màn hình miền thời gian (Time-domain) của một sóng răng cưa.

![](images/p193_2.png)

Hình 7.36: Màn hình miền tần số (Frequency-domain) của một sóng răng cưa.

![](images/p194_1.png)

Hình 7.37: Các dạng sóng đối xứng qua đường tâm trục x (x-axis) chỉ chứa hài bậc lẻ.

![](images/p194_2.png)

Hình 7.38: Các dạng sóng bất đối xứng chứa hài bậc chẵn.

![](images/p194_3.png)

Hình 7.39: Các dạng sóng này chỉ gồm toàn hài bậc lẻ.

Một lần nữa, lượng điện áp DC có trong một dạng sóng không liên quan gì tới thành phần tần số hài của dạng sóng đó. (Hình 7.40)

![](images/p195_1.png)

Hình 7.40: Các dạng sóng này chứa hài bậc chẵn.

Tại sao quy tắc kinh nghiệm (rule-of-thumb) về hài này là một quy tắc quan trọng cần biết? Nó có thể giúp ta hiểu mối quan hệ giữa các hài trong mạch AC và các linh kiện cụ thể trong mạch. Vì hầu hết các nguồn gây méo sóng sin (sine-wave) trong mạch power AC có xu hướng đối xứng, hài bậc chẵn (even-numbered) hiếm khi thấy trong các ứng dụng đó. Điều này đáng biết nếu bạn là người thiết kế hệ thống power và đang lập kế hoạch giảm hài: bạn chỉ cần lo giảm nhẹ các tần số hài lẻ, vì hài chẵn thực tế gần như không tồn tại. Ngoài ra, nếu bạn tình cờ đo được hài bậc chẵn trong một mạch AC bằng máy phân tích phổ hoặc meter tần số, bạn biết rằng có thứ gì đó trong mạch đó phải đang làm méo *bất đối xứng* điện áp hoặc dòng điện sóng sin (sine-wave), và manh mối đó có thể giúp định vị nguồn gốc vấn đề (hãy tìm các linh kiện hoặc điều kiện có nhiều khả năng làm méo một nửa chu kỳ (half-cycle) của dạng sóng AC nhiều hơn nửa kia).

Giờ ta đã có quy tắc này để định hướng việc diễn giải các dạng sóng không sin, càng hợp lý khi một dạng sóng như dạng sóng do mạch chỉnh lưu tạo ra lại chứa hài bậc chẵn mạnh như vậy, vì hoàn toàn không có tính đối xứng nào ở trên và dưới đường tâm.

- **ÔN TẬP:**
- Các dạng sóng đối xứng ở trên và dưới đường tâm nằm ngang của chúng không chứa hài bậc chẵn (even-numbered) nào.
- Lượng điện áp “phân cực” (bias) DC có mặt (“thành phần DC” của dạng sóng) không ảnh hưởng gì tới thành phần tần số hài của sóng đó.

## 7.5 Hiệu ứng trong mạch

Nguyên lý các dạng sóng không sin (non-sinusoidal) lặp lại tương đương với một chuỗi sóng sin ở các tần số khác nhau là một tính chất cơ bản của sóng nói chung và có ý nghĩa thực tế lớn khi học mạch AC. Nó có nghĩa là bất cứ khi nào ta có một dạng sóng không hoàn toàn có hình sin (sine-wave-shaped), mạch đang xét sẽ phản ứng như thể nó đang chịu cùng lúc một loạt điện áp có tần số khác nhau.

Khi một mạch AC chịu một điện áp nguồn gồm một hỗn hợp tần số, các linh kiện trong mạch đó đáp ứng với mỗi tần số thành phần theo một cách khác nhau. Bất kỳ linh kiện điện kháng nào như capacitor hay inductor đều sẽ đồng thời tạo ra một lượng trở kháng riêng đối với từng tần số có mặt trong mạch. May mắn là việc phân tích những mạch như vậy trở nên tương đối dễ nhờ áp dụng *Superposition Theorem* (Định lý chồng chất), coi nguồn nhiều tần số (multiple-frequency) là một bộ các nguồn điện áp một tần số (single-frequency) nối nối tiếp, và phân tích mạch cho từng nguồn một, rồi cộng các kết quả lại ở cuối để xác định tổng chung:

![](images/p196_1.png)

Hình 7.41: Mạch được kích bởi một tổ hợp tần số: 60 Hz và 90 Hz.

Phân tích mạch chỉ với riêng nguồn 60 Hz:

![](images/p196_2.png)

Hình 7.42: Mạch để giải cho 60 Hz.

![](images/p196_3.png)

Phân tích mạch chỉ với riêng nguồn 90 Hz:

![](images/p197_1.png)

Hình 7.43: Mạch để giải cho 90 Hz.

![](images/p197_2.png)

Chồng chất các sụt áp trên R và C, ta có:

![](images/p197_3.png)

Vì hai điện áp trên mỗi linh kiện ở các tần số khác nhau, ta không thể gộp chúng thành một con số điện áp duy nhất như khi cộng hai điện áp có biên độ và/hoặc góc pha khác nhau ở cùng một tần số. Ký hiệu số phức cho ta khả năng biểu diễn biên độ dạng sóng (độ lớn dạng cực) và góc pha (góc dạng cực), nhưng không biểu diễn được tần số.

Điều ta có thể rút ra từ việc áp dụng định lý chồng chất này là sẽ có điện áp 60 Hz sụt trên capacitor lớn hơn điện áp 90 Hz. Điều ngược lại đúng với sụt áp trên resistor. Điều này đáng lưu ý, nhất là khi xét tới việc hai điện áp nguồn bằng nhau. Chính kiểu đáp ứng không đều của mạch đối với các tín hiệu có tần số khác nhau này sẽ là trọng tâm cụ thể của ta trong chương tiếp theo.

Ta cũng có thể áp dụng định lý chồng chất để phân tích một mạch được cấp bởi điện áp không sin, như sóng vuông. Nếu ta biết chuỗi Fourier (tương đương nhiều sóng sin/cosin) của sóng đó, ta có thể coi nó như bắt nguồn từ một chuỗi nối tiếp (series-connected) gồm nhiều nguồn điện áp sin với biên độ, tần số và độ lệch pha phù hợp. Khỏi phải nói, đây có thể là một việc vất vả với một số dạng sóng (một chuỗi Fourier sóng vuông chính xác được coi là phải tính tới hài bậc chín, tức tổng cộng năm sóng sin!), nhưng nó khả thi. Tôi nhắc tới điều này không phải để làm bạn sợ, mà để cho bạn biết độ phức tạp tiềm ẩn đằng sau những dạng sóng tưởng chừng đơn giản. Một mạch thực tế (real-life) sẽ đáp ứng y hệt khi được cấp bởi một sóng vuông như khi được cấp bởi một chuỗi *vô hạn* các sóng sin có tần số bội lẻ (odd-multiple) và biên độ giảm dần. Điều này đã được biết là dẫn tới những cộng hưởng mạch bất ngờ, quá nhiệt lõi transformer và inductor do dòng điện xoáy, nhiễu điện từ trên những dải rộng của phổ tần số, và những thứ tương tự. Kỹ thuật viên và kỹ sư cần được biết về các hiệu ứng tiềm tàng của dạng sóng không sin (non-sinusoidal) trong mạch điện kháng.

Hài cũng được biết là thể hiện hiệu ứng của chúng dưới dạng bức xạ điện từ. Đã có những nghiên cứu về các mối nguy tiềm tàng của việc dùng máy tính xách tay trên máy bay chở khách, dẫn chứng thực tế là các tín hiệu điện áp “clock” sóng vuông (square-wave) tần số cao của máy tính có khả năng tạo ra sóng vô tuyến có thể gây nhiễu hoạt động của thiết bị dẫn đường điện tử của máy bay. Việc tần số tín hiệu clock của bộ vi xử lý thông thường nằm trong dải các băng tần vô tuyến của máy bay đã là tệ, nhưng tệ hơn nữa là các bội số hài của những tần số cơ bản đó trải trên một dải còn rộng hơn, do điện áp tín hiệu clock có hình sóng vuông (square-wave) chứ không phải sóng sin (sine-wave).

“Phát xạ” điện từ kiểu này cũng có thể là vấn đề trong các ứng dụng công nghiệp, với hài có mặt với lượng rất lớn do điều khiển điện tử (phi tuyến) power của motor và lò điện. Tần số lưới power cơ bản có thể chỉ là 60 Hz, nhưng các bội số tần số hài đó về lý thuyết kéo dài tới những dải tần số cao vô hạn. Điện áp và dòng điện lưới power tần số thấp không bức xạ tốt vào không gian dưới dạng năng lượng điện từ, nhưng tần số cao thì có.

Ngoài ra, sự “ghép” điện dung và điện cảm do các conductor đặt sát nhau (close-proximity) thường nghiêm trọng hơn ở tần số cao. Dây tín hiệu gần dây power sẽ có xu hướng “nhiễm” nhiễu hài từ dây power ở mức lớn hơn nhiều so với nhiễu sóng sin (sine-wave) thuần. Vấn đề này có thể xuất hiện trong công nghiệp khi các bộ điều khiển motor cũ được thay bằng các bộ điều khiển motor điện tử bán dẫn (solid-state) mới mang lại hiệu suất năng lượng cao hơn. Đột nhiên có thể có nhiễu điện kỳ lạ in lên dây tín hiệu mà trước đây chưa từng có, vì các bộ điều khiển cũ không bao giờ tạo ra hài, và các điện áp và dòng điện hài tần số cao (high-frequency) đó có xu hướng “ghép” điện cảm và điện dung sang các conductor gần đó tốt hơn bất kỳ tín hiệu 60 Hz nào từ các bộ điều khiển cũ.

- **ÔN TẬP:**
- Bất kỳ dạng sóng không sin (non-sinusoidal) đều đặn (lặp lại) nào cũng tương đương với một chuỗi cụ thể các sóng sin/cosin có tần số, pha và biên độ khác nhau, cộng thêm một điện áp lệch DC (DC offset) nếu cần. Quá trình toán học để xác định dạng sóng sin tương đương của bất kỳ dạng sóng nào được gọi là *Fourier analysis* (phân tích Fourier).
- Nguồn điện áp nhiều tần số (Multiple-frequency) có thể được mô phỏng để phân tích bằng cách nối nhiều nguồn điện áp một tần số (single-frequency) nối tiếp nhau. Việc phân tích điện áp và dòng điện được thực hiện bằng định lý chồng chất. LƯU Ý: các điện áp và dòng điện chồng chất có tần số khác nhau *không thể* cộng lại với nhau ở dạng số phức, vì số phức chỉ tính tới biên độ và độ lệch pha, không tính tới tần số!
- Hài có thể gây ra vấn đề bằng cách in các tín hiệu điện áp không mong muốn (“nhiễu”) lên các mạch gần đó. Các tín hiệu không mong muốn này có thể tới qua ghép điện dung, ghép điện cảm, bức xạ điện từ, hoặc một tổ hợp của chúng.

## 7.6 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
