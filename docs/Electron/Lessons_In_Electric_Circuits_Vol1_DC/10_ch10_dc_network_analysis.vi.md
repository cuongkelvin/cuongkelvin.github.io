# Chương 10: PHÂN TÍCH MẠNG DC (DC NETWORK ANALYSIS)

## 10.1 Phân tích mạng là gì?

Nói chung, *phân tích mạng* (*network analysis*) là bất kỳ kỹ thuật có cấu trúc nào dùng để phân tích bằng toán học một mạch (một “mạng” các linh kiện nối với nhau). Khá thường xuyên, kỹ thuật viên hay kỹ sư sẽ gặp các mạch chứa nhiều nguồn điện hoặc cấu hình linh kiện không thể đơn giản hoá bằng các kỹ thuật phân tích nối tiếp/song song. Trong những trường hợp đó, họ sẽ buộc phải dùng các phương tiện khác. Chương này trình bày một vài kỹ thuật hữu ích để phân tích những mạch phức tạp như vậy.

Để minh hoạ việc ngay cả một mạch đơn giản cũng có thể không phân tích được bằng cách tách thành các phần nối tiếp và song song, hãy bắt đầu với mạch nối tiếp-song song (series-parallel) này:

![](images/p340_1.png)

Để phân tích mạch trên, trước tiên người ta sẽ tìm tương đương của R<sub>2</sub> và R<sub>3</sub> song song, rồi cộng R<sub>1</sub> nối tiếp để có điện trở tổng. Sau đó, lấy điện áp của pin B<sub>1</sub> cùng với điện trở tổng của mạch đó, có thể tính dòng điện tổng bằng Ohm’s Law (I=E/R), rồi dùng con số dòng điện đó để tính sụt áp trong mạch. Nói chung, một quy trình khá đơn giản.

Tuy nhiên, chỉ cần thêm một pin nữa là có thể thay đổi tất cả:

![](images/p340_2.png)

Resistor R<sub>2</sub> và R<sub>3</sub> không còn song song với nhau nữa, vì B<sub>2</sub> đã được chèn vào nhánh của R<sub>3</sub> trong mạch. Xem xét kỹ hơn, có vẻ như *không* có hai resistor nào trong mạch này trực tiếp nối tiếp hay song song với nhau. Đây là mấu chốt của vấn đề: trong phân tích nối tiếp-song song (series-parallel), ta bắt đầu bằng việc xác định các bộ resistor *đã* trực tiếp nối tiếp hay song song với nhau, rút gọn chúng thành các điện trở tương đương đơn. Nếu không có resistor nào ở cấu hình nối tiếp hay song song đơn giản với nhau, thì ta có thể làm gì?

Hẳn đã rõ rằng mạch tưởng chừng đơn giản này, chỉ với ba resistor, không thể rút gọn thành tổ hợp các phần nối tiếp đơn giản và song song đơn giản: nó là một thứ hoàn toàn khác. Tuy nhiên, đây không phải là loại mạch duy nhất không phân tích được bằng nối tiếp/song song:

![](images/p341_1.png)

Ở đây ta có một mạch cầu, và để làm ví dụ ta sẽ giả sử nó *không* cân bằng (tỷ số R<sub>1</sub>/R<sub>4</sub> không bằng tỷ số R<sub>2</sub>/R<sub>5</sub>). Nếu nó cân bằng, sẽ có dòng điện bằng không qua R<sub>3</sub>, và có thể tiếp cận nó như một mạch tổ hợp nối tiếp/song song (R<sub>1</sub>−−R<sub>4</sub> // R<sub>2</sub>−−R<sub>5</sub>). Tuy nhiên, bất kỳ dòng điện nào qua R<sub>3</sub> cũng khiến phân tích nối tiếp/song song là không thể. R<sub>1</sub> không nối tiếp với R<sub>4</sub> vì có một đường khác cho electron chảy qua R<sub>3</sub>. R<sub>2</sub> cũng không nối tiếp với R<sub>5</sub> vì cùng lý do. Tương tự, R<sub>1</sub> không song song với R<sub>2</sub> vì R<sub>3</sub> đang ngăn cách hai chân dưới của chúng. R<sub>4</sub> cũng không song song với R<sub>5</sub>. Aaarrggghhhh!

Dù có thể chưa rõ ở thời điểm này, mấu chốt của vấn đề là sự tồn tại của nhiều đại lượng chưa biết. Ít nhất trong một mạch tổ hợp nối tiếp/song song, có cách để tìm điện trở tổng và điện áp tổng, chỉ để lại dòng điện tổng là một giá trị chưa biết duy nhất cần tính (rồi dòng điện đó được dùng để tìm các biến chưa biết trước đó trong quá trình rút gọn cho tới khi phân tích được toàn bộ mạch). Với những bài toán này, có nhiều hơn một thông số (biến) chưa biết ở mức đơn giản hoá mạch cơ bản nhất.

Với mạch hai pin (two-battery), không có cách nào để có giá trị “điện trở tổng”, vì có *hai* nguồn điện cung cấp điện áp và dòng điện (ta sẽ cần *hai* điện trở “tổng” để tiến hành bất kỳ phép tính Ohm’s Law nào). Với mạch cầu không cân bằng, có khái niệm điện trở tổng trên một pin (mở đường cho việc tính dòng điện tổng), nhưng dòng điện tổng đó lập tức chia thành các tỷ lệ chưa biết ở mỗi đầu của cầu, nên không thể thực hiện thêm phép tính Ohm’s Law nào cho điện áp (E=IR).

Vậy ta có thể làm gì khi đối mặt với nhiều ẩn số trong một mạch? Câu trả lời ban đầu nằm ở một quá trình toán học gọi là *hệ phương trình* (*simultaneous equations* hay *systems of equations*), trong đó nhiều biến chưa biết được giải bằng cách liên hệ chúng với nhau trong nhiều phương trình. Trong tình huống chỉ có một ẩn số (như mọi phương trình Ohm’s Law ta đã xử lý tới giờ), chỉ cần một phương trình duy nhất để giải ẩn số duy nhất đó:

![](images/p342_1.png)

Tuy nhiên, khi giải nhiều giá trị chưa biết, ta cần có số phương trình bằng số ẩn số thì mới có lời giải. Có nhiều phương pháp giải hệ phương trình, tất cả đều khá đáng sợ và quá phức tạp để giải thích trong chương này. Tuy nhiên, nhiều máy tính khoa học và máy tính lập trình được có thể giải nhiều ẩn số đồng thời, nên khuyến nghị dùng một máy tính như vậy khi mới học cách phân tích những mạch này.

*Điều này không đáng sợ như thoạt nhìn*. Tin tôi đi! Về sau ta sẽ thấy một số người thông minh đã tìm ra mẹo để tránh phải dùng hệ phương trình cho các loại mạch này. Ta gọi các mẹo này là *định lý mạng* (*network theorems*), và ta sẽ khám phá một vài định lý ở phần sau của chương này.

- **ÔN TẬP:**
- Một số cấu hình mạch (“mạng”) không thể giải bằng cách rút gọn theo quy tắc mạch nối tiếp/song song, do có nhiều giá trị chưa biết.
- Các kỹ thuật toán học để giải nhiều ẩn số (gọi là “hệ phương trình”, “simultaneous equations” hay “systems”) có thể được áp dụng cho các Law cơ bản của mạch để giải các mạng.

## 10.2 Phương pháp dòng điện nhánh

Kỹ thuật phân tích mạng đầu tiên và đơn giản nhất được gọi là *Branch Current Method* (phương pháp dòng điện nhánh). Trong phương pháp này, ta giả định chiều các dòng điện trong mạng, rồi viết các phương trình mô tả quan hệ giữa chúng qua Kirchhoff’s Laws và Ohm’s Law. Khi đã có một phương trình cho mỗi dòng điện chưa biết, ta có thể giải hệ phương trình và xác định mọi dòng điện, và do đó mọi sụt áp trong mạng.

Hãy dùng mạch này để minh hoạ phương pháp:

![](images/p343_1.png)

Bước đầu tiên là chọn một node (điểm nối dây) trong mạch để làm điểm tham chiếu cho các dòng điện chưa biết. Tôi sẽ chọn node nối phía phải của R<sub>1</sub>, đỉnh của R<sub>2</sub>, và phía trái của R<sub>3</sub>.

![](images/p343_2.png)

Tại node này, hãy đoán chiều dòng điện của ba dây, ghi ba dòng điện lần lượt là I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>. Hãy nhớ rằng các chiều dòng điện này lúc này chỉ là phỏng đoán. May mắn là nếu hoá ra có phỏng đoán nào sai, ta sẽ biết khi giải toán tìm các dòng điện (mọi chiều dòng điện “sai” sẽ hiện ra là số âm trong lời giải).

![](images/p343_3.png)

Kirchhoff’s Current Law (KCL) cho ta biết tổng đại số các dòng điện đi vào và đi ra khỏi một node phải bằng không, nên ta có thể liên hệ ba dòng điện này (I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>) với nhau trong một phương trình duy nhất. Theo quy ước, tôi sẽ ký hiệu mọi dòng điện *đi vào* node mang dấu dương, và mọi dòng điện *đi ra* khỏi node mang dấu âm:

![](images/p344_1.png)

Bước tiếp theo là ghi cực tính sụt áp trên mọi resistor theo chiều dòng điện đã giả định. Hãy nhớ rằng đầu “thượng nguồn” của resistor sẽ luôn âm, và đầu “hạ nguồn” của resistor dương so với nhau, vì electron mang điện tích âm:

![](images/p344_2.png)

Tất nhiên, cực tính pin vẫn giữ nguyên theo ký hiệu của chúng (đầu ngắn âm, đầu dài dương). Không sao nếu cực tính sụt áp của một resistor không khớp với cực tính của pin gần nhất, miễn là cực tính điện áp resistor đúng dựa trên chiều dòng điện giả định qua nó. Trong một số trường hợp ta có thể phát hiện rằng dòng điện sẽ bị buộc đi *ngược* qua một pin, gây ra chính hiệu ứng này. Điều quan trọng cần nhớ ở đây là đặt mọi cực tính resistor và các phép tính sau đó dựa trên (các) chiều dòng điện đã giả định ban đầu. Như đã nói, nếu giả định của bạn tình cờ sai, điều đó sẽ rõ khi các phương trình đã được giải (qua một lời giải âm). Tuy nhiên, độ lớn của lời giải vẫn sẽ đúng.

Kirchhoff’s Voltage Law (KVL) cho ta biết tổng đại số mọi điện áp trong một vòng phải bằng không, nên ta có thể tạo thêm các phương trình với các số hạng dòng điện (I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>) cho hệ phương trình. Để có một phương trình KVL, ta phải cộng dồn các sụt áp trong một vòng của mạch, như thể đang đo bằng một voltmeter thực. Tôi sẽ chọn lần theo vòng trái của mạch này trước, bắt đầu từ góc trên bên trái (upper-left) và đi ngược chiều kim đồng hồ (counter-clockwise) (việc chọn điểm bắt đầu và hướng đi là tuỳ ý). Kết quả sẽ trông như sau:

![](images/p345_1.png)

![](images/p346_1.png)

Sau khi lần hết vòng trái, ta cộng các chỉ thị điện áp này với nhau được tổng bằng không:

![](images/p346_2.png)

Tất nhiên, ta chưa biết điện áp trên R<sub>1</sub> hay R<sub>2</sub> là bao nhiêu, nên lúc này ta chưa thể điền các giá trị đó vào phương trình dưới dạng con số. Tuy nhiên, ta *có* biết rằng cả ba điện áp phải cộng đại số bằng không, nên phương trình là đúng. Ta có thể tiến thêm một bước và biểu diễn các điện áp chưa biết thành tích của các dòng điện chưa biết tương ứng (I<sub>1</sub> và I<sub>2</sub>) với các resistor tương ứng, theo Ohm’s Law (E=IR), cũng như loại bỏ số hạng 0:

![](images/p346_3.png)

Vì ta biết giá trị ohm của mọi resistor, ta chỉ cần thay các con số đó vào phương trình để đơn giản hoá đi một chút:

![](images/p346_4.png)

Có thể bạn đang thắc mắc tại sao ta lại mất công biến đổi phương trình này từ dạng ban đầu (-28 + E<sub>R2</sub> + E<sub>R1</sub>). Suy cho cùng, hai số hạng cuối vẫn chưa biết, vậy biểu diễn chúng theo điện áp chưa biết hay theo dòng điện chưa biết (nhân với điện trở) thì có lợi gì? Mục đích của việc này là để phương trình KVL được biểu diễn bằng *cùng các biến chưa biết* như phương trình KCL, vì đây là một yêu cầu bắt buộc đối với bất kỳ phương pháp giải hệ phương trình nào. Để giải ba dòng điện chưa biết (I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>), ta phải có ba phương trình liên hệ ba *dòng điện* này (không phải *điện áp*!) với nhau.

Áp dụng cùng các bước cho vòng phải của mạch (bắt đầu tại node đã chọn và đi ngược chiều kim đồng hồ (counter-clockwise)), ta được một phương trình KVL khác:

![](images/p347_1.png)

![](images/p348_1.png)

Giờ biết rằng điện áp trên mỗi resistor có thể và *nên* được biểu diễn thành tích của dòng điện tương ứng và điện trở (đã biết) của mỗi resistor, ta có thể viết lại (re-write) phương trình như sau:

![](images/p348_2.png)

Giờ ta có một hệ toán học gồm ba phương trình (một phương trình KCL và hai phương trình KVL) và ba ẩn số:

![](images/p348_3.png)

Với một số phương pháp giải (đặc biệt là bất kỳ phương pháp nào dùng máy tính), sẽ hữu ích nếu biểu diễn mọi số hạng chưa biết trong mỗi phương trình, với mọi giá trị hằng số ở bên phải dấu bằng, và với mọi số hạng “đơn vị” được biểu diễn với hệ số 1 rõ ràng. Viết lại (Re-writing) các phương trình một lần nữa, ta có:

![](images/p348_4.png)

Dùng bất kỳ kỹ thuật giải nào có sẵn, ta sẽ có lời giải cho ba giá trị dòng điện chưa biết:

![](images/p349_1.png)

Vậy, I<sub>1</sub> là 5 amp, I<sub>2</sub> là 4 amp, và I<sub>3</sub> là âm 1 amp. Nhưng dòng điện “âm” nghĩa là gì? Trong trường hợp này, nó có nghĩa là chiều *giả định* của I<sub>3</sub> ngược với chiều *thực* của nó. Quay lại mạch ban đầu, ta có thể vẽ lại (re-draw) mũi tên dòng điện cho I<sub>3</sub> (và vẽ lại (re-draw) cực tính sụt áp của R<sub>3</sub> cho khớp):

![](images/p349_2.png)

Hãy để ý rằng dòng điện đang bị đẩy ngược qua pin 2 (electron chảy “lên”) do điện áp cao hơn của pin 1 (có dòng điện chỉ “xuống” như bình thường)! Dù cực tính của pin B<sub>2</sub> đang cố đẩy electron xuống trong nhánh đó của mạch, electron vẫn bị buộc đi ngược qua nó do điện áp vượt trội của pin B<sub>1</sub>. Điều này có nghĩa là pin mạnh hơn sẽ luôn “thắng” và pin yếu hơn luôn bị dòng điện buộc đi ngược qua nó không? Không! Thực ra nó phụ thuộc cả vào điện áp tương đối của các pin *lẫn* giá trị các resistor trong mạch. Cách chắc chắn duy nhất để xác định điều đang xảy ra là dành thời gian phân tích mạng bằng toán học.

Giờ ta đã biết độ lớn của mọi dòng điện trong mạch này, ta có thể tính sụt áp trên mọi resistor bằng Ohm’s Law (E=IR):

![](images/p349_3.png)

Giờ hãy phân tích mạng này bằng SPICE để kiểm chứng các con số điện áp.[2] Ta cũng có thể phân tích dòng điện bằng SPICE, nhưng vì việc đó đòi hỏi chèn thêm linh kiện vào mạch, và vì ta biết rằng nếu mọi điện áp như nhau và mọi điện trở như nhau, thì mọi dòng điện *phải* như nhau, tôi sẽ chọn phân tích ít phức tạp hơn. Đây là bản vẽ lại (re-drawing) mạch, kèm đầy đủ số node để SPICE tham chiếu:

![](images/p350_1.png)

```
network analysis example
v1 1 0
v2 3 0 dc 7
r1 1 2 4
r2 2 0 2
r3 2 3 1
.dc v1 28 28 1
.print dc v(1,2) v(2,0) v(2,3)
.end

v1            v(1,2)      v(2)        v(2,3)
2.800E+01     2.000E+01   8.000E+00   1.000E+00
```

Quả nhiên, các con số điện áp đều giống nhau: 20 volt trên R<sub>1</sub> (node 1 và 2), 8 volt trên R<sub>2</sub> (node 2 và 0), và 1 volt trên R<sub>3</sub> (node 2 và 3). Hãy để ý dấu của mọi con số điện áp này: chúng đều là giá trị dương! SPICE đặt cực tính theo thứ tự liệt kê các node, node thứ nhất dương và node thứ hai âm. Ví dụ, con số dương (+) 20 volt giữa node 1 và 2 có nghĩa là node 1 dương so với node 2. Nếu con số ra âm trong phân tích SPICE, ta sẽ biết cực tính thực tế của ta bị “ngược” (node 1 âm so với node 2). Kiểm tra thứ tự node trong listing SPICE, ta có thể thấy mọi cực tính đều khớp với những gì ta đã xác định qua phương pháp phân tích Branch Current.

- **ÔN TẬP:**
- Các bước thực hiện phương pháp phân tích “Branch Current”:
- (1) Chọn một node và giả định chiều các dòng điện.
- (2) Viết một phương trình KCL liên hệ các dòng điện tại node.
- (3) Ghi cực tính sụt áp trên resistor dựa trên các dòng điện giả định.
- (4) Viết các phương trình KVL cho mỗi vòng của mạch, thay tích IR cho E trong mỗi số hạng resistor của các phương trình.
- (5) Giải các dòng điện nhánh chưa biết (hệ phương trình).
- (6) Nếu lời giải nào âm, thì chiều dòng điện giả định cho lời giải đó là sai!
- (7) Giải sụt áp trên mọi resistor (E=IR).

## 10.3 Phương pháp dòng điện mắt lưới

*Mesh Current Method* (phương pháp dòng điện mắt lưới), còn được gọi là *Loop Current Method* (phương pháp dòng điện vòng), khá giống phương pháp Branch Current ở chỗ nó dùng hệ phương trình, Kirchhoff’s Voltage Law và Ohm’s Law để xác định các dòng điện chưa biết trong một mạng. Nó khác phương pháp Branch Current ở chỗ nó *không* dùng Kirchhoff’s Current Law, và thường có thể giải một mạch với ít biến chưa biết hơn và ít phương trình hơn, điều đặc biệt tốt nếu bạn buộc phải giải mà không có máy tính.

### 10.3.1 Mesh Current, phương pháp thông thường

Hãy xem phương pháp này hoạt động thế nào trên cùng bài toán ví dụ:

![](images/p351_1.png)

Bước đầu tiên trong phương pháp Mesh Current là xác định các “vòng” trong mạch bao trùm mọi linh kiện. Trong mạch ví dụ, vòng tạo bởi B<sub>1</sub>, R<sub>1</sub> và R<sub>2</sub> sẽ là vòng thứ nhất, còn vòng tạo bởi B<sub>2</sub>, R<sub>2</sub> và R<sub>3</sub> sẽ là vòng thứ hai. Phần kỳ lạ nhất của phương pháp Mesh Current là hình dung các dòng điện chạy vòng trong mỗi vòng. Thực ra, phương pháp này có tên từ ý tưởng các dòng điện này ăn khớp (mesh) với nhau giữa các vòng như những bộ bánh răng đang quay:

![](images/p351_2.png)

Việc chọn chiều của mỗi dòng điện là hoàn toàn tuỳ ý, giống như trong phương pháp Branch Current, nhưng các phương trình kết quả dễ giải hơn nếu các dòng điện đi cùng chiều qua các linh kiện giao nhau (để ý cách dòng điện I<sub>1</sub> và I<sub>2</sub> đều đi “lên” qua resistor R<sub>2</sub>, nơi chúng “ăn khớp”, hay giao nhau). Nếu chiều giả định của một dòng điện mắt lưới sai, đáp số cho dòng điện đó sẽ có giá trị âm.

Bước tiếp theo là ghi cực tính sụt áp trên mọi resistor theo chiều giả định của các dòng điện mắt lưới. Hãy nhớ rằng đầu “thượng nguồn” của resistor sẽ luôn âm, và đầu “hạ nguồn” của resistor dương so với nhau, vì electron mang điện tích âm. Tất nhiên, cực tính pin được quyết định bởi hướng ký hiệu của chúng trong sơ đồ, và có thể “khớp” hoặc không với cực tính resistor (chiều dòng điện giả định):

![](images/p352_1.png)

Dùng Kirchhoff’s Voltage Law, giờ ta có thể đi vòng quanh mỗi vòng này, tạo ra các phương trình biểu diễn sụt áp và cực tính của linh kiện. Cũng như với phương pháp Branch Current, ta sẽ ký hiệu sụt áp của resistor là tích của điện trở (tính bằng ohm) và dòng điện mắt lưới tương ứng của nó (đại lượng đó lúc này chưa biết). Ở chỗ hai dòng điện ăn khớp với nhau, ta sẽ viết số hạng đó trong phương trình với dòng điện resistor là *tổng* của hai dòng điện ăn khớp.

Lần theo vòng trái của mạch, bắt đầu từ góc trên bên trái (upper-left) và đi ngược chiều kim đồng hồ (việc chọn điểm bắt đầu và hướng đi rốt cuộc là không quan trọng), tính cực tính như thể ta có voltmeter trong tay, dây đo đỏ ở điểm phía trước và dây đo đen ở điểm phía sau, ta được phương trình này:

![](images/p352_2.png)

Hãy để ý rằng số hạng giữa của phương trình dùng tổng của các dòng điện mắt lưới I<sub>1</sub> và I<sub>2</sub> làm dòng điện qua resistor R<sub>2</sub>. Đó là vì dòng điện mắt lưới I<sub>1</sub> và I<sub>2</sub> đi cùng chiều qua R<sub>2</sub>, và do đó bổ sung cho nhau. Phân phối hệ số 2 cho các số hạng I<sub>1</sub> và I<sub>2</sub>, rồi gộp các số hạng I<sub>1</sub> trong phương trình, ta có thể đơn giản hoá như sau:

![](images/p353_1.png)

Lúc này ta có một phương trình với hai ẩn số. Để có thể giải hai dòng điện mắt lưới chưa biết, ta phải có hai phương trình. Nếu ta lần theo vòng còn lại của mạch, ta có thể có thêm một phương trình KVL và đủ dữ liệu để giải hai dòng điện. Là người quen thói, tôi sẽ bắt đầu ở góc trên bên trái (upper-left) của vòng phải và lần ngược chiều kim đồng hồ:

![](images/p353_2.png)

Đơn giản hoá phương trình như trước, ta được:

![](images/p353_3.png)

Giờ, với hai phương trình, ta có thể dùng một trong nhiều phương pháp để giải toán tìm các dòng điện chưa biết I<sub>1</sub> và I<sub>2</sub>:

![](images/p353_4.png)

Biết rằng các lời giải này là giá trị của dòng điện *mắt lưới*, không phải dòng điện *nhánh*, ta phải quay lại sơ đồ để xem chúng khớp với nhau thế nào để cho ra dòng điện qua mọi linh kiện:

![](images/p354_1.png)

Lời giải -1 amp cho I<sub>2</sub> có nghĩa là chiều dòng điện giả định ban đầu của ta không đúng. Thực tế, I<sub>2</sub> đang chảy theo chiều ngược chiều kim đồng hồ (counter-clockwise) với giá trị (dương) 1 amp:

![](images/p354_2.png)

Sự thay đổi chiều dòng điện so với giả định ban đầu này sẽ làm thay đổi cực tính sụt áp trên R<sub>2</sub> và R<sub>3</sub> do dòng điện I<sub>2</sub>. Từ đây, ta có thể nói dòng điện qua R<sub>1</sub> là 5 amp, với sụt áp trên R<sub>1</sub> là tích của dòng điện và điện trở (E=IR), 20 volt (dương ở bên trái và âm ở bên phải). Ngoài ra, ta có thể yên tâm nói dòng điện qua R<sub>3</sub> là 1 amp, với sụt áp 1 volt (E=IR), dương ở bên trái và âm ở bên phải. Nhưng điều gì đang xảy ra ở R<sub>2</sub>?

Dòng điện mắt lưới I<sub>1</sub> đang đi “lên” qua R<sub>2</sub>, trong khi dòng điện mắt lưới I<sub>2</sub> đang đi “xuống” qua R<sub>2</sub>. Để xác định dòng điện thực qua R<sub>2</sub>, ta phải xem các dòng điện mắt lưới I<sub>1</sub> và I<sub>2</sub> tương tác thế nào (trong trường hợp này chúng ngược nhau), và cộng đại số chúng để có giá trị cuối cùng. Vì I<sub>1</sub> đang đi “lên” với 5 amp, và I<sub>2</sub> đang đi “xuống” với 1 amp, dòng điện *thực* qua R<sub>2</sub> phải có giá trị 4 amp, đi “lên”:

![](images/p354_3.png)

Dòng điện 4 amp qua điện trở 2 Ω của R<sub>2</sub> cho ta sụt áp 8 volt (E=IR), dương ở trên và âm ở dưới.

Ưu điểm chính của phân tích Mesh Current là nó thường cho phép giải một mạng lớn với ít giá trị chưa biết hơn và ít phương trình hơn. Bài toán ví dụ của ta cần ba phương trình để giải bằng phương pháp Branch Current và chỉ hai phương trình khi dùng phương pháp Mesh Current. Ưu điểm này lớn hơn nhiều khi các mạng tăng độ phức tạp:

![](images/p355_1.png)

Để giải mạng này bằng Branch Current, ta sẽ phải đặt năm biến để tính tới từng dòng điện riêng biệt trong mạch (I<sub>1</sub> tới I<sub>5</sub>). Việc này sẽ đòi hỏi năm phương trình để giải, dưới dạng hai phương trình KCL và ba phương trình KVL (hai phương trình KCL tại các node, và ba phương trình KVL ở mỗi vòng):

![](images/p355_2.png)

Tôi đoán nếu bạn không có việc gì tốt hơn để làm với thời gian của mình ngoài việc giải năm biến chưa biết với năm phương trình, có lẽ bạn sẽ không ngại dùng phương pháp phân tích Branch Current cho mạch này. Với những người trong chúng ta *có* việc tốt hơn để làm với thời gian của mình, phương pháp Mesh Current dễ hơn rất nhiều, chỉ đòi hỏi ba ẩn số và ba phương trình để giải:

![](images/p356_1.png)

Ít phương trình phải xử lý hơn là một ưu điểm rõ rệt, đặc biệt khi giải hệ phương trình bằng tay (không có máy tính).

Một loại mạch khác rất hợp với Mesh Current là Wheatstone Bridge không cân bằng. Lấy mạch này làm ví dụ:

![](images/p356_2.png)

Vì các tỷ số R<sub>1</sub>/R<sub>4</sub> và R<sub>2</sub>/R<sub>5</sub> không bằng nhau, ta biết rằng sẽ có điện áp trên resistor R<sub>3</sub>, và một lượng dòng điện nào đó qua nó. Như đã bàn ở đầu chương này, loại mạch này không thể rút gọn bằng phân tích nối tiếp-song song (series-parallel) thông thường, và chỉ có thể được phân tích bằng phương pháp khác.

Ta có thể áp dụng phương pháp Branch Current cho mạch này, nhưng nó sẽ đòi hỏi *sáu* dòng điện (I<sub>1</sub> tới I<sub>6</sub>), dẫn tới một hệ phương trình rất lớn phải giải. Tuy nhiên, dùng phương pháp Mesh Current, ta có thể giải mọi dòng điện và điện áp với ít biến hơn nhiều.

Bước đầu tiên trong phương pháp Mesh Current là vẽ vừa đủ dòng điện mắt lưới để tính tới mọi linh kiện trong mạch. Nhìn vào mạch cầu của ta, hẳn đã rõ nên đặt hai trong số các dòng điện này ở đâu:

![](images/p357_1.png)

Tất nhiên, chiều của các dòng điện mắt lưới này là tuỳ ý. Tuy nhiên, hai dòng điện mắt lưới là không đủ trong mạch này, vì cả I<sub>1</sub> lẫn I<sub>2</sub> đều không đi qua pin. Vì vậy, ta phải thêm một dòng điện mắt lưới thứ ba, I<sub>3</sub>:

![](images/p357_2.png)

Ở đây, tôi đã chọn cho I<sub>3</sub> chạy vòng từ phía dưới của pin, qua R<sub>4</sub>, qua R<sub>1</sub>, và trở lại phía trên của pin. Đây không phải đường duy nhất tôi có thể chọn cho I<sub>3</sub>, nhưng có vẻ là đơn giản nhất.

Giờ ta phải ghi cực tính sụt áp trên resistor, theo chiều của từng dòng điện giả định:

![](images/p358_1.png)

Hãy để ý một điều rất quan trọng ở đây: tại resistor R<sub>4</sub>, cực tính của các dòng điện mắt lưới tương ứng không khớp nhau. Đó là vì các dòng điện mắt lưới đó (I<sub>2</sub> và I<sub>3</sub>) đi qua R<sub>4</sub> theo hai chiều khác nhau. Điều này không ngăn việc dùng phương pháp phân tích Mesh Current, nhưng nó làm phức tạp đi một chút. Dù vậy, ở phần sau, ta sẽ chỉ ra cách tránh xung đột dòng điện ở R<sub>4</sub>. (Xem Ví dụ bên dưới)

Tạo một phương trình KVL cho vòng trên của cầu, bắt đầu từ node trên cùng và lần theo chiều kim đồng hồ:

![](images/p358_2.png)

Trong phương trình này, ta biểu diễn các dòng điện cùng chiều bằng *tổng* của chúng qua các resistor chung. Ví dụ, resistor R<sub>3</sub>, với giá trị 100 Ω, có sụt áp được biểu diễn trong phương trình KVL trên bằng biểu thức 100(I<sub>1</sub> + I<sub>2</sub>), vì cả hai dòng điện I<sub>1</sub> và I<sub>2</sub> đều đi qua R<sub>3</sub> từ phải sang trái. Điều tương tự có thể nói với resistor R<sub>1</sub>, với biểu thức sụt áp là 150(I<sub>1</sub> + I<sub>3</sub>), vì cả I<sub>1</sub> và I<sub>3</sub> đều đi từ dưới lên trên qua resistor đó, và do đó *cùng nhau* tạo ra sụt áp của nó.

Tạo phương trình KVL cho vòng dưới của cầu sẽ không dễ như vậy, vì ta có hai dòng điện đi ngược nhau qua resistor R<sub>4</sub>. Đây là cách tôi làm (bắt đầu ở node bên phải (right-hand), và lần ngược chiều kim đồng hồ (counter-clockwise)):

![](images/p359_1.png)

Hãy để ý rằng số hạng thứ hai trong dạng ban đầu của phương trình có giá trị 300 Ω của resistor R<sub>4</sub> nhân với *hiệu* giữa I<sub>2</sub> và I<sub>3</sub> (I<sub>2</sub> - I<sub>3</sub>). Đây là cách ta biểu diễn tác dụng kết hợp của hai dòng điện mắt lưới đi ngược chiều nhau qua cùng một linh kiện. Việc chọn dấu toán học thích hợp ở đây rất quan trọng: 300(I<sub>2</sub> - I<sub>3</sub>) không có cùng nghĩa với 300(I<sub>3</sub> - I<sub>2</sub>). Tôi chọn viết 300(I<sub>2</sub> - I<sub>3</sub>) vì tôi nghĩ trước tiên tới tác dụng của I<sub>2</sub> (tạo ra sụt áp dương, đo bằng một voltmeter tưởng tượng trên R<sub>4</sub>, dây đo đỏ ở dưới và dây đo đen ở trên), và thứ hai là tác dụng của I<sub>3</sub> (tạo ra sụt áp âm, dây đo đỏ ở dưới và dây đo đen ở trên). Nếu tôi nghĩ theo tác dụng của I<sub>3</sub> trước và tác dụng của I<sub>2</sub> sau, giữ các dây đo voltmeter tưởng tượng ở cùng vị trí (đỏ ở dưới và đen ở trên), biểu thức sẽ là -300(I<sub>3</sub> - I<sub>2</sub>). Hãy để ý rằng biểu thức này *tương đương* về toán học với biểu thức thứ nhất: +300(I<sub>2</sub> - I<sub>3</sub>).

Vậy là xong hai phương trình, nhưng tôi vẫn cần một phương trình thứ ba để hoàn thành hệ phương trình ba biến, ba phương trình. Phương trình thứ ba này cũng phải bao gồm điện áp của pin, thứ mà tới giờ chưa xuất hiện trong cả hai phương trình KVL trước. Để tạo phương trình này, tôi sẽ lại lần theo một vòng với voltmeter tưởng tượng bắt đầu từ cực dưới (âm) của pin, đi theo chiều kim đồng hồ (một lần nữa, hướng tôi đi là tuỳ ý, và không cần giống chiều của dòng điện mắt lưới trong vòng đó):

![](images/p359_2.png)

Giải I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> bằng bất kỳ phương pháp giải hệ phương trình nào ta thích:

![](images/p360_1.png)

**Ví dụ:**

Dùng Octave để tìm lời giải cho I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> từ dạng đơn giản hoá của các phương trình ở trên. [4]

**Lời giải:**

Trong Octave, một bản sao Matlab® mã nguồn mở, nhập các hệ số vào ma trận A giữa cặp ngoặc vuông với các phần tử cột cách nhau bằng dấu phẩy, và các hàng cách nhau bằng dấu chấm phẩy.[4] Nhập các điện áp vào vector cột: b. Các dòng điện chưa biết: I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> được tính bằng lệnh: x=A\b. Chúng nằm trong vector cột x.

```
octave:1>A = [300,100,150;100,650,-300;-150,300,-450]
A =
  300  100  150
  100  650  -300
  -150 300  -450

octave:2> b = [0;0;-24]
b =
  0
  0
  -24

octave:3> x = A\b
x =
  -0.093793
   0.077241
   0.136092
```

Giá trị âm có được cho I<sub>1</sub> cho ta biết chiều giả định của dòng điện mắt lưới đó là không đúng. Như vậy, các giá trị dòng điện thực qua mỗi resistor như sau:

![](images/p361_1.png)

Tính sụt áp trên mỗi resistor:

![](images/p361_2.png)

Một mô phỏng SPICE xác nhận độ chính xác của các phép tính điện áp:[2]

![](images/p362_1.png)

```
unbalanced wheatstone bridge
v1 1 0
r1 1 2 150
r2 1 3 50
r3 2 3 100
r4 2 0 300
r5 3 0 250
.dc v1 24 24 1
.print dc v(1,2) v(1,3) v(3,2) v(2,0) v(3,0)
.end
```

```
v1            v(1,2)      v(1,3)      v(3,2)      v(2)        v(3)
2.400E+01     6.345E+00   4.690E+00   1.655E+00   1.766E+01   1.931E+01
```

**Ví dụ:**

(a) Tìm một đường mới cho dòng điện I<sub>3</sub> không tạo ra cực tính xung đột trên bất kỳ resistor nào so với I<sub>1</sub> hay I<sub>2</sub>. R<sub>4</sub> là linh kiện gây ra vấn đề. (b) Tìm giá trị của I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>. (c) Tìm năm dòng điện resistor và so sánh với các giá trị trước.

**Lời giải:** [3]

(a) Cho I<sub>3</sub> đi qua R<sub>5</sub>, R<sub>3</sub> và R<sub>1</sub> như hình:

![](images/p363_1.png)

Hãy để ý rằng cực tính xung đột trên R<sub>4</sub> đã bị loại bỏ. Hơn nữa, không resistor nào khác có cực tính xung đột.

(b) Octave, một bản sao matlab mã nguồn mở (miễn phí), cho ra vector dòng điện mắt lưới tại “x”:[4]

```
octave:1> A = [300,100,250;100,650,350;-250,-350,-500]
A =
  300  100  250
  100  650  350
  -250  -350  -500
octave:2> b = [0;0;-24]
b =
  0
  0
-24
octave:3> x = A\b
x =
  -0.093793
  -0.058851
   0.136092
```

Không phải mọi dòng điện I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> đều giống (I<sub>2</sub>) như ở cầu trước do các đường vòng khác nhau. Tuy nhiên, các dòng điện resistor khớp với các giá trị trước:

I<sub>R1</sub> = I<sub>1</sub> + I<sub>3</sub> = -93.793 ma + 136.092 ma = 42.299 ma

I<sub>R2</sub> = I<sub>1</sub> = -93.793 ma

I<sub>R3</sub> = I<sub>1</sub> + I<sub>2</sub> + I<sub>3</sub> = -93.793 ma -58.851 ma + 136.092 ma = -16.552 ma

I<sub>R4</sub> = I<sub>2</sub> = -58.851 ma

I<sub>R5</sub> = I<sub>2</sub> + I<sub>3</sub> = -58.851 ma + 136.092 ma = 77.241 ma

Vì các dòng điện resistor giống các giá trị trước, điện áp resistor sẽ giống hệt và không cần tính lại.

- **ÔN TẬP:**
- Các bước thực hiện phương pháp phân tích “Mesh Current”:
- (1) Vẽ các dòng điện mắt lưới trong các vòng của mạch, đủ để tính tới mọi linh kiện.
- (2) Ghi cực tính sụt áp trên resistor dựa trên chiều giả định của các dòng điện mắt lưới.
- (3) Viết các phương trình KVL cho mỗi vòng của mạch, thay tích IR cho E trong mỗi số hạng resistor của phương trình. Ở chỗ hai dòng điện mắt lưới giao nhau qua một linh kiện, biểu diễn dòng điện là tổng đại số của hai dòng điện mắt lưới đó (tức là I<sub>1</sub> + I<sub>2</sub>) nếu các dòng điện đi cùng chiều qua linh kiện đó. Nếu không, biểu diễn dòng điện là hiệu (tức là I<sub>1</sub> - I<sub>2</sub>).
- (4) Giải các dòng điện mắt lưới chưa biết (hệ phương trình).
- (5) Nếu lời giải nào âm, thì chiều dòng điện giả định là sai!
- (6) Cộng đại số các dòng điện mắt lưới để tìm dòng điện trong các linh kiện có chung nhiều dòng điện mắt lưới.
- (7) Giải sụt áp trên mọi resistor (E=IR).

### 10.3.2 Dòng điện mắt lưới bằng quan sát

Ta xem lại “phương pháp dòng điện mắt lưới” với mọi dòng điện chạy ngược chiều kim đồng hồ (ccw). Động cơ là để đơn giản hoá việc viết các phương trình mắt lưới bằng cách bỏ qua cực tính sụt áp trên resistor. Tuy nhiên, ta phải chú ý tới cực tính của các nguồn điện áp so với chiều dòng điện giả định. Dấu của các sụt áp trên resistor sẽ theo một khuôn mẫu cố định.

Nếu ta viết một bộ phương trình dòng điện mắt lưới thông thường cho mạch bên dưới, trong đó ta có chú ý tới dấu của sụt áp trên các resistor, ta có thể sắp xếp lại các hệ số thành một khuôn mẫu cố định:

![](images/p364_1.png)

Sau khi sắp xếp lại, ta có thể viết các phương trình bằng quan sát. Dấu của các hệ số theo một khuôn mẫu cố định trong cặp phương trình ở trên, hoặc bộ ba phương trình trong các quy tắc bên dưới.

- **Quy tắc dòng điện mắt lưới:**
- Phương pháp này giả định nguồn điện áp theo dòng electron (không phải dòng điện quy ước). Thay mọi nguồn dòng điện song song với một resistor bằng một nguồn điện áp tương đương nối tiếp với một điện trở tương đương.
- Bỏ qua chiều dòng điện hay cực tính điện áp trên resistor, vẽ các vòng dòng điện ngược chiều kim đồng hồ đi qua mọi linh kiện. Tránh các vòng lồng nhau.
- Viết các phương trình định luật điện áp (voltage-law) theo các dòng điện chưa biết: I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub>. Hệ số 1 của phương trình 1, hệ số 2 của phương trình 2, và hệ số 3 của phương trình 3 là tổng dương của các resistor quanh các vòng tương ứng.
- Mọi hệ số khác đều âm, biểu thị điện trở chung của một cặp vòng. Hệ số 2 của phương trình 1 là resistor chung của vòng 1 và 2, hệ số 3 là resistor chung của vòng 1 và 3. Lặp lại cho các phương trình và hệ số khác.

+(tổng các R vòng 1)I<sub>1</sub> - (R chung vòng 1-2)I<sub>2</sub> - (R chung vòng 1-3)I<sub>3</sub>

= E<sub>1</sub>

-(R chung vòng 1-2)I<sub>1</sub> + (tổng các R vòng 2)I<sub>2</sub> - (R chung vòng 2-3)I<sub>3</sub>

= E<sub>2</sub>

-(R chung vòng 1-3)I<sub>1</sub> - (R chung vòng 2-3)I<sub>2</sub> + (tổng các R vòng 3)I<sub>3</sub>

= E<sub>3</sub>

- Vế phải của các phương trình bằng bất kỳ nguồn điện áp theo dòng electron nào. Một mức tăng điện áp so với dòng điện giả định ngược chiều kim đồng hồ là dương, và bằng 0 khi không có nguồn điện áp.
- Giải các phương trình tìm dòng điện mắt lưới: I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> . Giải dòng điện qua từng resistor bằng KCL. Giải điện áp bằng Ohm’s Law và KVL.

Dù các quy tắc trên là riêng cho mạch ba mắt lưới, các quy tắc có thể được mở rộng cho mắt lưới nhỏ hơn hoặc lớn hơn. Hình bên dưới minh hoạ việc áp dụng các quy tắc. Ba dòng điện đều được vẽ cùng chiều, ngược chiều kim đồng hồ. Mỗi vòng trong ba vòng được viết một phương trình KVL. Hãy để ý rằng không có cực tính nào được vẽ trên các resistor. Ta không cần nó để xác định dấu của các hệ số. Tuy nhiên ta cần chú ý tới cực tính của nguồn điện áp so với chiều dòng điện. Dòng điện I<sub>3</sub> ngược chiều kim đồng hồ đi qua nguồn 24V từ (+) tới (-). Đây là mức tăng điện áp đối với dòng electron. Do đó, vế phải của phương trình thứ ba là +24V.

![](images/p365_1.png)

Trong Octave, nhập các hệ số vào ma trận A với các phần tử cột cách nhau bằng dấu phẩy, và các hàng cách nhau bằng dấu chấm phẩy. Nhập các điện áp vào vector cột b. Giải các dòng điện chưa biết: I<sub>1</sub>, I<sub>2</sub> và I<sub>3</sub> bằng lệnh: x=A\b. Các dòng điện này nằm trong vector cột x. Các giá trị dương cho thấy cả ba dòng điện mắt lưới đều chảy theo chiều ngược chiều kim đồng hồ đã giả định.

```
octave:2> A=[300,-100,-150;-100,650,-300;-150,-300,450]
A =
  300  -100  -150
  -100  650  -300
  -150  -300  450
octave:3> b=[0;0;24]
b =
   0
   0
  24
octave:4> x=A\b
x =
  0.093793
  0.077241
  0.136092
```

Các dòng điện mắt lưới khớp với lời giải trước bằng một phương pháp dòng điện mắt lưới khác. Việc tính điện áp và dòng điện resistor sẽ giống hệt lời giải trước. Không cần lặp lại ở đây.

Hãy để ý rằng các sách kỹ thuật điện dựa trên dòng điện quy ước. Phương pháp dòng điện vòng (loop-current), dòng điện mắt lưới (mesh-current) trong các sách đó sẽ cho các dòng điện mắt lưới giả định chạy **theo chiều kim đồng hồ**.[1] Dòng điện quy ước chảy ra từ cực (+) của pin qua mạch, trở về cực (-). Một mức tăng điện áp theo dòng điện quy ước tương ứng với việc lần theo dòng điện giả định từ (-) tới (+) qua bất kỳ nguồn điện áp nào.

Tiếp theo là một ví dụ nữa về một mạch trước đó. Điện trở quanh vòng 1 là 6 Ω, quanh vòng 2: 3 Ω. Điện trở chung của cả hai vòng là 2 Ω. Hãy để ý các hệ số của I<sub>1</sub> và I<sub>2</sub> trong cặp phương trình. Lần theo dòng điện vòng 1 giả định ngược chiều kim đồng hồ qua B<sub>1</sub> từ (+) tới (-) tương ứng với một mức tăng điện áp theo dòng electron. Do đó, dấu của 28 V là dương. Dòng điện giả định ngược chiều kim đồng hồ của vòng 2 đi từ (-) tới (+) qua B<sub>2</sub>, một sụt áp. Do đó, dấu của B<sub>2</sub> là âm, -7 trong phương trình mắt lưới thứ 2. Một lần nữa, không có dấu cực tính nào trên các resistor. Chúng cũng không có vai trò gì trong các phương trình.

![](images/p366_1.png)

Các dòng điện I<sub>1</sub> = 5 A và I<sub>2</sub> = 1 A đều dương. Cả hai đều chảy theo chiều của các vòng ngược chiều kim đồng hồ. Điều này khớp với các kết quả trước.

- **Tóm tắt:**
- Phương pháp dòng điện mắt lưới (mesh-current) cải biên tránh được việc phải xác định dấu của các hệ số phương trình bằng cách vẽ mọi dòng điện mắt lưới ngược chiều kim đồng hồ đối với dòng electron.
- Tuy nhiên, ta cần xác định dấu của mọi nguồn điện áp trong vòng. Nguồn điện áp là dương nếu dòng điện ccw giả định chảy cùng chiều với pin (nguồn). Dấu là âm nếu dòng điện ccw giả định chảy ngược với pin.
- Xem các quy tắc ở trên để biết chi tiết.

## 10.4 Phương pháp điện áp node

Phương pháp phân tích điện áp node giải các điện áp chưa biết tại các node của mạch theo một hệ phương trình KCL. Phân tích này trông lạ vì nó liên quan tới việc thay các nguồn điện áp bằng các nguồn dòng điện tương đương. Ngoài ra, giá trị resistor tính bằng ohm được thay bằng điện dẫn (conductance) tương đương tính bằng siemens, G = 1/R. Siemens (S) là đơn vị của điện dẫn, đã thay thế đơn vị mho. Dù sao thì S = Ω<sup>−1</sup>. Và S = mho (lỗi thời).

Ta bắt đầu với một mạch có các nguồn điện áp thông thường. Một node chung E<sub>0</sub> được chọn làm điểm tham chiếu. Các điện áp node E<sub>1</sub> và E<sub>2</sub> được tính so với điểm này.

![](images/p367_1.png)

Một nguồn điện áp nối tiếp với một điện trở phải được thay bằng một nguồn dòng điện tương đương song song với điện trở đó. Ta sẽ viết các phương trình KCL cho mỗi node. Vế phải của phương trình là giá trị của nguồn dòng điện cấp vào node.

![](images/p367_2.png)

Thay các nguồn điện áp và resistor nối tiếp đi kèm bằng các nguồn dòng điện tương đương và resistor song song cho ra mạch đã cải biên. Thay điện dẫn của resistor tính bằng siemens cho điện trở tính bằng ohm.

I<sub>1</sub> = E<sub>1</sub>/R<sub>1</sub> = 10/2 = 5 A

I<sub>2</sub> = E<sub>2</sub>/R<sub>5</sub> = 4/1 = 4 A

G<sub>1</sub> = 1/R<sub>1</sub> = 1/2 Ω = 0.5 S

G<sub>2</sub> = 1/R<sub>2</sub> = 1/4 Ω = 0.25 S

G<sub>3</sub> = 1/R<sub>3</sub> = 1/2.5 Ω = 0.4 S

G<sub>4</sub> = 1/R<sub>4</sub> = 1/5 Ω = 0.2 S

G<sub>5</sub> = 1/R<sub>5</sub> = 1/1 Ω = 1.0 S

![](images/p368_1.png)

Các điện dẫn (resistor) song song có thể được gộp bằng cách cộng các điện dẫn. Tuy nhiên, ta sẽ không vẽ lại mạch. Mạch đã sẵn sàng để áp dụng phương pháp điện áp node.

G<sub>A</sub> = G<sub>1</sub> + G<sub>2</sub> = 0.5 S + 0.25 S = 0.75 S

G<sub>B</sub> = G<sub>4</sub> + G<sub>5</sub> = 0.2 S + 1 S = 1.2 S

Để rút ra một phương pháp điện áp node tổng quát, lần này ta viết một cặp phương trình KCL theo các điện áp node chưa biết V<sub>1</sub> và V<sub>2</sub>. Ta làm vậy để minh hoạ một khuôn mẫu viết phương trình bằng quan sát.

G<sub>A</sub>E<sub>1</sub> + G<sub>3</sub>(E<sub>1</sub> - E<sub>2</sub>) = I<sub>1</sub> (1)

G<sub>B</sub>E<sub>2</sub> - G<sub>3</sub>(E<sub>1</sub> - E<sub>2</sub>) = I<sub>2</sub> (2)

(G<sub>A</sub> + G<sub>3</sub> )E<sub>1</sub> -G<sub>3</sub>E<sub>2</sub> = I<sub>1</sub> (1)

-G<sub>3</sub>E<sub>1</sub> + (G<sub>B</sub> + G<sub>3</sub>)E<sub>2</sub> = I<sub>2</sub> (2)

Các hệ số của cặp phương trình cuối ở trên đã được sắp xếp lại để cho thấy một khuôn mẫu. Tổng các điện dẫn nối vào node thứ nhất là hệ số dương của điện áp thứ nhất trong phương trình (1). Tổng các điện dẫn nối vào node thứ hai là hệ số dương của điện áp thứ hai trong phương trình (2). Các hệ số khác là âm, biểu thị điện dẫn giữa các node. Với cả hai phương trình, vế phải bằng nguồn dòng điện tương ứng nối vào node. Khuôn mẫu này cho phép ta nhanh chóng viết các phương trình bằng quan sát. Điều này dẫn tới một bộ quy tắc cho phương pháp phân tích điện áp node.

- **Quy tắc điện áp node:**
- Chuyển các nguồn điện áp nối tiếp với một resistor thành một nguồn dòng điện tương đương có resistor song song.
- Đổi giá trị resistor thành điện dẫn.
- Chọn một node tham chiếu (E<sub>0</sub>)
- Gán các điện áp chưa biết (E<sub>1</sub>)(E<sub>2</sub>) ... (E<sub>N</sub> ) cho các node còn lại.
- Viết một phương trình KCL cho mỗi node 1,2, ... N. Hệ số dương của điện áp thứ nhất trong phương trình thứ nhất là tổng các điện dẫn nối vào node đó. Hệ số của điện áp thứ hai trong phương trình thứ hai là tổng các điện dẫn nối vào node đó. Lặp lại cho hệ số của điện áp thứ ba, phương trình thứ ba, và các phương trình khác. Các hệ số này nằm trên một đường chéo.
- Mọi hệ số khác cho mọi phương trình đều âm, biểu thị điện dẫn giữa các node. Ở phương trình thứ nhất, hệ số thứ hai là điện dẫn từ node 1 tới node 2, hệ số thứ ba là điện dẫn từ node 1 tới node 3. Điền các hệ số âm cho các phương trình khác.
- Vế phải của các phương trình là nguồn dòng điện nối vào các node tương ứng.
- Giải hệ phương trình tìm các điện áp node chưa biết.

**Ví dụ:** Lập các phương trình và giải tìm các điện áp node bằng các giá trị số trong hình trên.

**Lời giải:**

(0.5+0.25+0.4)E<sub>1</sub> -(0.4)E<sub>2</sub>= 5

-(0.4)E<sub>1</sub> +(0.4+0.2+1.0)E<sub>2</sub> = -4

(1.15)E<sub>1</sub> -(0.4)E<sub>2</sub>= 5

-(0.4)E<sub>1</sub> +(1.6)E<sub>2</sub> = -4

E<sub>1</sub> = 3.8095

E<sub>2</sub> = -1.5476

Lời giải của hai phương trình có thể thực hiện bằng máy tính, hoặc bằng octave (không trình bày).[4] Lời giải được kiểm chứng bằng SPICE dựa trên sơ đồ mạch ban đầu với các nguồn điện áp. [2] Tuy nhiên, cũng có thể mô phỏng mạch với các nguồn dòng điện.

```
V1 11 0 DC 10
V2 22 0 DC -4
r1 11 1 2
r2 1 0 4
r3 1 2 2.5
r4 2 0 5
r5 2 22 1
.DC V1 10 10 1 V2 -4 -4 1
.print DC V(1) V(2)
.end
     v(1)            v(2)
 3.809524e+00    -1.547619e+00
```

Thêm một ví dụ nữa. Ví dụ này có ba node. Ta không ghi các điện dẫn trên sơ đồ mạch. Tuy nhiên, G<sub>1</sub> = 1/R<sub>1</sub>, v.v.

![](images/p370_1.png)

Có ba node cần viết phương trình bằng quan sát. Hãy để ý rằng các hệ số dương ở phương trình (1) E<sub>1</sub>, phương trình (2) E<sub>2</sub>, và phương trình (3) E<sub>3</sub>. Đây là tổng của mọi điện dẫn nối vào các node. Mọi hệ số khác đều âm, biểu thị một điện dẫn giữa các node. Vế phải của các phương trình là nguồn dòng điện liên quan, 0.136092 A cho nguồn dòng điện duy nhất tại node 1. Các phương trình khác có vế phải bằng không vì không có nguồn dòng điện. Ta quá lười để tính điện dẫn cho các resistor trên sơ đồ. Vì vậy, các G có chỉ số dưới chính là các hệ số.

(G<sub>1</sub> + G<sub>2</sub>)E<sub>1</sub> -G<sub>1</sub>E<sub>2</sub> -G<sub>2</sub>E<sub>3</sub> = 0.136092

-G<sub>1</sub>E<sub>1</sub> +(G<sub>1</sub> + G<sub>3</sub> + G<sub>4</sub>)E<sub>2</sub> -G<sub>3</sub>E<sub>3</sub> = 0

-G<sub>2</sub>E<sub>1</sub> -G<sub>3</sub>E<sub>2</sub> +(G<sub>2</sub> + G<sub>3</sub> + G<sub>5</sub>)E<sub>3</sub> = 0

Ta lười tới mức nhập luôn nghịch đảo điện trở và tổng các nghịch đảo điện trở vào ma trận “A” của octave, để octave tính ma trận điện dẫn sau “A=”.[4] Dòng nhập ban đầu dài tới mức được tách thành ba hàng. Điều này khác với các ví dụ trước. Ma trận “A” được nhập được giới hạn bởi cặp ngoặc vuông mở và đóng. Các phần tử cột cách nhau bằng dấu cách. Các hàng cách nhau bằng “xuống dòng”. Không cần dấu phẩy và dấu chấm phẩy làm dấu phân cách. Tuy nhiên, vector dòng điện tại “b” được phân cách bằng dấu chấm phẩy để cho ra một vector cột các dòng điện.

```
octave:12> A = [1/150+1/50 -1/150 -1/50
> -1/150 1/150+1/100+1/300 -1/100
> -1/50 -1/100 1/50+1/100+1/250]
A =
   0.0266667  -0.0066667  -0.0200000
  -0.0066667   0.0200000  -0.0100000
  -0.0200000  -0.0100000   0.0340000
octave:13> b = [0.136092;0;0]
b =
   0.13609
   0.00000
   0.00000
octave:14> x=A\b
x =
   24.000
   17.655
   19.310
```

Hãy để ý rằng các hệ số trên đường chéo của ma trận “A” là dương, còn mọi hệ số khác đều âm.

Lời giải dưới dạng một vector điện áp nằm ở “x”. E<sub>1</sub> = 24.000 V, E<sub>2</sub> = 17.655 V, E<sub>3</sub> = 19.310 V. Ba điện áp này khớp với các lời giải dòng điện mắt lưới và SPICE trước đó cho bài toán cầu không cân bằng. Đây không phải là trùng hợp, vì nguồn dòng điện 0.13609 A được cố ý chọn để cho ra 24 V được dùng làm nguồn điện áp trong bài toán đó.

- Tóm tắt
- Cho một mạng gồm các điện dẫn và nguồn dòng điện, phương pháp phân tích mạch điện áp node giải các điện áp node chưa biết từ các phương trình KCL.
- Xem các quy tắc ở trên để biết chi tiết về cách viết phương trình bằng quan sát.
- Đơn vị của điện dẫn G là siemens S. Điện dẫn là nghịch đảo của điện trở: G = 1/R

## 10.5 Giới thiệu các định lý mạng

Bất kỳ ai đã học hình học đều quen với khái niệm *định lý* (*theorem*): một quy tắc tương đối đơn giản dùng để giải một bài toán, được rút ra từ một phân tích kỹ lưỡng hơn dùng các quy tắc cơ bản của toán học. Ít nhất về mặt giả thuyết, bất kỳ bài toán nào cũng có thể giải chỉ bằng các quy tắc số học đơn giản (thực ra, đây là cách các máy tính digital hiện đại thực hiện những phép tính toán học phức tạp nhất: bằng cách lặp lại nhiều chu kỳ cộng và trừ!), nhưng con người không nhất quán hay nhanh bằng máy tính digital. Ta cần các phương pháp “đi tắt” để tránh lỗi quy trình.

Trong phân tích mạng điện, các quy tắc cơ bản là Ohm’s Law và Kirchhoff’s Laws. Dù những định luật khiêm tốn này có thể được áp dụng để phân tích gần như mọi cấu hình mạch (ngay cả khi ta phải dùng tới đại số phức tạp để xử lý nhiều ẩn số), vẫn có một số phương pháp phân tích “đi tắt” để làm cho phần toán dễ hơn với người bình thường.

Như mọi định lý hình học hay đại số, các định lý mạng này được rút ra từ các quy tắc cơ bản. Trong chương này, tôi sẽ không đi sâu vào chứng minh hình thức của định lý nào. Nếu bạn nghi ngờ tính đúng đắn của chúng, bạn luôn có thể kiểm tra chúng bằng thực nghiệm bằng cách dựng các mạch ví dụ và tính giá trị bằng các phương pháp “cũ” (hệ phương trình) so với các định lý “mới”, để xem các đáp số có trùng nhau không. Chúng luôn phải trùng!

## 10.6 Millman’s Theorem

Trong Millman’s Theorem, mạch được vẽ lại (re-drawn) thành một mạng song song gồm các nhánh, mỗi nhánh chứa một resistor hoặc tổ hợp pin/resistor nối tiếp. Millman’s Theorem chỉ áp dụng được cho những mạch có thể được vẽ lại (re-drawn) theo cách đó. Đây lại là mạch ví dụ của ta đã dùng cho hai phương pháp phân tích trước:

![](images/p372_1.png)

Và đây là chính mạch đó, được vẽ lại (re-drawn) để áp dụng Millman’s Theorem:

![](images/p372_2.png)

Bằng cách xét điện áp nguồn trong mỗi nhánh và điện trở trong mỗi nhánh, Millman’s Theorem sẽ cho ta biết điện áp trên mọi nhánh. Xin lưu ý rằng tôi đã ghi pin ở nhánh ngoài cùng bên phải là “B<sub>3</sub>” để chỉ rõ nó nằm ở nhánh thứ ba, dù trong mạch không có “B<sub>2</sub>”!

Millman’s Theorem chẳng qua chỉ là một phương trình dài, áp dụng cho bất kỳ mạch nào được vẽ thành một bộ các nhánh nối song song (parallel-connected), mỗi nhánh có nguồn điện áp và điện trở nối tiếp riêng:

![](images/p372_3.png)

Thay các con số điện áp và điện trở thực tế từ mạch ví dụ của ta cho các số hạng biến của phương trình này, ta được biểu thức sau:

![](images/p372_4.png)

Đáp số cuối cùng 8 volt là điện áp thấy được trên mọi nhánh song song, như sau:

![](images/p373_1.png)

Cực tính của mọi điện áp trong Millman’s Theorem đều được tham chiếu tới cùng một điểm. Trong mạch ví dụ trên, tôi dùng dây dưới của mạch song song làm điểm tham chiếu, và vì vậy các điện áp trong mỗi nhánh (28 cho nhánh R<sub>1</sub>, 0 cho nhánh R<sub>2</sub>, và 7 cho nhánh R<sub>3</sub>) được điền vào phương trình dưới dạng số dương. Tương tự, khi đáp số ra 8 volt (dương), điều này có nghĩa là dây trên của mạch dương so với dây dưới (điểm tham chiếu ban đầu). Nếu cả hai pin đều được nối ngược (đầu âm hướng lên và đầu dương hướng xuống), điện áp cho nhánh 1 sẽ được điền vào phương trình là -28 volt, điện áp cho nhánh 3 là -7 volt, và đáp số kết quả -8 volt sẽ cho ta biết dây trên âm so với dây dưới (điểm tham chiếu ban đầu của ta).

Để giải sụt áp trên resistor, điện áp Millman (trên mạng song song) phải được so với nguồn điện áp trong mỗi nhánh, dùng nguyên tắc các điện áp cộng lại khi nối tiếp để xác định độ lớn và cực tính của điện áp trên mỗi resistor:

![](images/p373_2.png)

Để giải dòng điện nhánh, mỗi sụt áp trên resistor có thể được chia cho điện trở tương ứng của nó (I=E/R):

![](images/p373_3.png)

Chiều dòng điện qua mỗi resistor được xác định bởi cực tính trên mỗi resistor, *không phải* bởi cực tính trên mỗi pin, vì dòng điện có thể bị buộc đi ngược qua một pin, như trường hợp của B<sub>3</sub> trong mạch ví dụ. Điều này quan trọng cần ghi nhớ, vì Millman’s Theorem không chỉ ra chiều dòng điện “sai” một cách trực tiếp như các phương pháp Branch Current hay Mesh Current. Bạn phải chú ý kỹ tới cực tính sụt áp trên resistor theo Kirchhoff’s Voltage Law, và từ đó xác định chiều dòng điện.

![](images/p374_1.png)

Millman’s Theorem rất tiện để xác định điện áp trên một bộ các nhánh song song, khi có đủ nguồn điện áp để không thể giải bằng phương pháp rút gọn nối tiếp-song song (series-parallel) thông thường. Nó cũng dễ theo nghĩa là không đòi hỏi dùng hệ phương trình. Tuy nhiên, nó bị giới hạn ở chỗ chỉ áp dụng được cho các mạch có thể được vẽ lại (re-drawn) cho khớp dạng này. Chẳng hạn, nó không thể được dùng để giải một mạch cầu không cân bằng. Và, ngay cả trong những trường hợp có thể áp dụng Millman’s Theorem, việc giải sụt áp trên từng resistor có thể hơi đáng ngại với một số người, vì phương trình Millman’s Theorem chỉ cho một con số duy nhất cho điện áp nhánh.

Như bạn sẽ thấy, mỗi phương pháp phân tích mạng có ưu điểm và nhược điểm riêng. Mỗi phương pháp là một công cụ, và không có công cụ nào hoàn hảo cho mọi việc. Tuy nhiên, người kỹ thuật viên lành nghề mang các phương pháp này trong đầu giống như người thợ máy mang một bộ dụng cụ trong hộp đồ nghề. Bạn trang bị cho mình càng nhiều công cụ, bạn sẽ càng sẵn sàng cho mọi tình huống.

- **ÔN TẬP:**
- Millman’s Theorem coi mạch là một bộ song song gồm các nhánh linh kiện nối tiếp (series-component).
- Mọi điện áp được điền vào và giải ra trong Millman’s Theorem đều được tham chiếu cực tính (polarity-referenced) tại cùng một điểm trong mạch (thường là dây dưới của mạng song song).

## 10.7 Superposition Theorem (định lý xếp chồng)

Superposition theorem là một trong những nét thiên tài lấy một chủ đề phức tạp và đơn giản hoá nó theo cách hoàn toàn hợp lý. Một định lý như của Millman chắc chắn hoạt động tốt, nhưng không thật hiển nhiên *tại sao* nó hoạt động tốt như vậy. Trái lại, Superposition thì hiển nhiên.

Chiến lược dùng trong Superposition Theorem là mỗi lần loại bỏ mọi nguồn điện trong mạng trừ một nguồn, dùng phân tích nối tiếp/song song để xác định sụt áp (và/hoặc dòng điện) trong mạng đã cải biên cho riêng từng nguồn điện. Sau đó, khi đã xác định được sụt áp và/hoặc dòng điện cho từng nguồn điện hoạt động riêng rẽ, các giá trị đều được “xếp chồng” lên nhau (cộng đại số) để tìm sụt áp/dòng điện thực khi mọi nguồn cùng hoạt động. Hãy xem lại mạch ví dụ của ta và áp dụng Superposition Theorem cho nó:

![](images/p375_1.png)

Vì có hai nguồn điện trong mạch này, ta sẽ phải tính hai bộ giá trị sụt áp và/hoặc dòng điện, một bộ cho mạch chỉ có pin 28 volt hoạt động. . .

![](images/p375_2.png)

. . . và một bộ cho mạch chỉ có pin 7 volt hoạt động:

![](images/p375_3.png)

Khi vẽ lại (re-drawing) mạch để phân tích nối tiếp/song song với một nguồn, mọi nguồn điện áp khác được thay bằng dây (ngắn mạch), và mọi nguồn dòng điện được thay bằng mạch hở (chỗ đứt). Vì trong mạch ví dụ ta chỉ có nguồn điện áp (pin), ta sẽ thay mọi nguồn không hoạt động bằng một dây khi phân tích.

Phân tích mạch chỉ với pin 28 volt, ta có các giá trị điện áp và dòng điện sau:

![](images/p376_1.png)

Phân tích mạch chỉ với pin 7 volt, ta có một bộ giá trị điện áp và dòng điện khác:

![](images/p376_2.png)

Khi xếp chồng các giá trị điện áp và dòng điện này, ta phải rất cẩn thận xét tới cực tính (sụt áp) và chiều (dòng electron), vì các giá trị phải được cộng *đại số*.

![](images/p377_1.png)

Áp dụng các con số điện áp đã xếp chồng này vào mạch, kết quả cuối cùng trông đại loại như sau:

![](images/p377_2.png)

Dòng điện cũng cộng đại số, và có thể được xếp chồng như đã làm với sụt áp trên resistor, hoặc đơn giản là tính từ sụt áp cuối cùng và điện trở tương ứng (I=E/R). Cách nào thì đáp số cũng như nhau. Ở đây tôi sẽ cho thấy phương pháp xếp chồng áp dụng cho dòng điện:

![](images/p378_1.png)

Một lần nữa áp dụng các con số đã xếp chồng này vào mạch:

![](images/p378_2.png)

Khá đơn giản và thanh lịch, bạn có nghĩ vậy không? Tuy nhiên, cần lưu ý rằng Superposition Theorem chỉ hoạt động với các mạch có thể rút gọn thành tổ hợp nối tiếp/song song với mỗi lần một nguồn điện (do đó, định lý này vô dụng để phân tích một mạch cầu không cân bằng), và nó chỉ hoạt động khi các phương trình nền tảng là tuyến tính (không có luỹ thừa hay căn). Yêu cầu tuyến tính có nghĩa là Superposition Theorem chỉ áp dụng được để xác định điện áp và dòng điện, *không phải power!!!* Power tiêu tán, là hàm phi tuyến, không cộng đại số thành một tổng chính xác khi chỉ xét mỗi lần một nguồn. Nhu cầu tuyến tính cũng có nghĩa là Định lý này không thể áp dụng trong các mạch mà điện trở của một linh kiện thay đổi theo điện áp hay dòng điện. Do đó, các mạng chứa linh kiện như đèn (sợi đốt hay phóng điện khí (gas-discharge)) hay varistor sẽ không thể phân tích được.

Một điều kiện tiên quyết khác cho Superposition Theorem là mọi linh kiện phải “song hướng” (“bilateral”), nghĩa là chúng hoạt động như nhau khi electron chảy qua chúng theo chiều nào cũng vậy. Resistor không có hành vi phụ thuộc cực tính (polarity-specific), và vì vậy các mạch ta đã học tới giờ đều đáp ứng tiêu chí này.

Superposition Theorem được dùng trong việc nghiên cứu mạch dòng điện xoay chiều (AC), và mạch semiconductor (khuếch đại), nơi đôi khi AC thường được trộn (xếp chồng) với DC. Vì các phương trình điện áp và dòng điện AC (Ohm’s Law) tuyến tính giống như DC, ta có thể dùng Superposition để phân tích mạch chỉ với nguồn điện DC, rồi chỉ với nguồn điện AC, kết hợp các kết quả để biết điều gì sẽ xảy ra khi cả nguồn AC và DC cùng hoạt động. Tuy nhiên, tạm thời, Superposition là đủ như một sự thoát khỏi việc phải giải hệ phương trình để phân tích một mạch.

- **ÔN TẬP:**
- Superposition Theorem phát biểu rằng một mạch có thể được phân tích với mỗi lần chỉ một nguồn điện, các điện áp và dòng điện linh kiện tương ứng được cộng đại số để tìm ra chúng sẽ thế nào khi mọi nguồn điện cùng hoạt động.
- Để vô hiệu hoá mọi nguồn điện trừ một nguồn khi phân tích, hãy thay mọi nguồn điện áp (pin) bằng một dây; thay mọi nguồn dòng điện bằng mạch hở (chỗ đứt).

## 10.8 Thevenin’s Theorem

Thevenin’s Theorem phát biểu rằng có thể đơn giản hoá bất kỳ mạch tuyến tính nào, dù phức tạp đến đâu, thành một mạch tương đương chỉ với một nguồn điện áp duy nhất và điện trở nối tiếp nối với một load. Điều kiện “tuyến tính” giống hệt điều kiện trong Superposition Theorem, nơi mọi phương trình nền tảng phải tuyến tính (không có số mũ hay căn). Nếu ta đang xử lý linh kiện thụ động (như resistor, và sau này là inductor và capacitor), điều này đúng. Tuy nhiên, có một số linh kiện (đặc biệt là một số linh kiện phóng điện khí (gas-discharge) và semiconductor) là phi tuyến: tức là sự cản trở dòng điện của chúng *thay đổi* theo điện áp và/hoặc dòng điện. Vì vậy, ta sẽ gọi các mạch chứa những loại linh kiện này là *mạch phi tuyến* (*nonlinear circuits*).

Thevenin’s Theorem đặc biệt hữu ích trong việc phân tích hệ thống điện và các mạch khác nơi một resistor cụ thể trong mạch (gọi là resistor “load”) có thể thay đổi, và cần tính lại (re-calculation) mạch với mỗi giá trị thử của điện trở load, để xác định điện áp trên nó và dòng điện qua nó. Hãy xem lại mạch ví dụ của ta:

![](images/p379_1.png)

Giả sử ta quyết định chọn R<sub>2</sub> làm resistor “load” trong mạch này. Ta đã có sẵn bốn phương pháp phân tích (Branch Current, Mesh Current, Millman’s Theorem và Superposition Theorem) để xác định điện áp trên R<sub>2</sub> và dòng điện qua R<sub>2</sub>, nhưng mỗi phương pháp này đều tốn thời gian (time-consuming). Hãy hình dung việc lặp lại bất kỳ phương pháp nào trong số này hết lần này tới lần khác để tìm điều gì sẽ xảy ra nếu điện trở load thay đổi (điện trở load thay đổi là *rất* phổ biến trong hệ thống điện, vì nhiều load được bật và tắt khi cần. Điện trở tổng của các kết nối song song của chúng thay đổi tuỳ theo có bao nhiêu load được nối cùng lúc). Việc này có thể sẽ tốn *rất nhiều* công sức!

Thevenin’s Theorem làm việc này trở nên dễ dàng bằng cách tạm thời gỡ điện trở load khỏi mạch ban đầu và rút gọn phần còn lại thành một mạch tương đương gồm một nguồn điện áp duy nhất và điện trở nối tiếp. Sau đó điện trở load có thể được nối lại (re-connected) vào “mạch tương đương Thevenin” này và thực hiện các phép tính như thể toàn bộ mạng chẳng qua là một mạch nối tiếp đơn giản:

![](images/p380_1.png)

. . . sau khi chuyển đổi Thevenin . . .

![](images/p380_2.png)

“Mạch tương đương Thevenin” là tương đương về điện của B<sub>1</sub>, R<sub>1</sub>, R<sub>3</sub> và B<sub>2</sub> khi nhìn từ hai điểm nơi resistor load (R<sub>2</sub>) của ta nối vào.

Mạch tương đương Thevenin, nếu được rút ra đúng, sẽ hoạt động giống hệt mạch ban đầu tạo bởi B<sub>1</sub>, R<sub>1</sub>, R<sub>3</sub> và B<sub>2</sub>. Nói cách khác, điện áp và dòng điện của resistor load (R<sub>2</sub>) phải giống hệt nhau với cùng giá trị điện trở load trong hai mạch. Resistor load R<sub>2</sub> không thể “phân biệt” giữa mạng ban đầu gồm B<sub>1</sub>, R<sub>1</sub>, R<sub>3</sub> và B<sub>2</sub>, với mạch tương đương Thevenin gồm E<sub>Thevenin</sub> và R<sub>Thevenin</sub>, với điều kiện giá trị E<sub>Thevenin</sub> và R<sub>Thevenin</sub> đã được tính đúng.

Tất nhiên, ưu điểm của việc thực hiện “chuyển đổi Thevenin” sang mạch đơn giản hơn là nó làm cho điện áp load và dòng điện load dễ giải hơn nhiều so với trong mạng ban đầu. Tính điện áp nguồn Thevenin tương đương và điện trở nối tiếp thực ra khá dễ. Trước tiên, resistor load đã chọn được gỡ khỏi mạch ban đầu, thay bằng một chỗ đứt (mạch hở):

![](images/p381_1.png)

Tiếp theo, xác định điện áp giữa hai điểm nơi resistor load từng được gắn vào. Hãy dùng bất kỳ phương pháp phân tích nào bạn có để làm việc này. Trong trường hợp này, mạch ban đầu khi đã gỡ resistor load chẳng qua chỉ là một mạch nối tiếp đơn giản với các pin đối nhau, nên ta có thể xác định điện áp trên các cực load đang hở bằng cách áp dụng các quy tắc của mạch nối tiếp, Ohm’s Law và Kirchhoff’s Voltage Law:

![](images/p381_2.png)

Điện áp giữa hai điểm nối load có thể được tính từ điện áp của một pin và sụt áp trên một resistor, và ra 11.2 volt. Đây là “điện áp Thevenin” (E<sub>Thevenin</sub>) trong mạch tương đương của ta:

![](images/p382_1.png)

Để tìm điện trở nối tiếp Thevenin cho mạch tương đương, ta cần lấy mạch ban đầu (vẫn gỡ resistor load), gỡ các nguồn điện (theo cùng kiểu như đã làm với Superposition Theorem: nguồn điện áp thay bằng dây và nguồn dòng điện thay bằng chỗ đứt), và tính điện trở từ cực load này tới cực load kia:

![](images/p382_2.png)

Khi gỡ hai pin, điện trở tổng đo tại vị trí này bằng R<sub>1</sub> và R<sub>3</sub> song song: 0.8 Ω. Đây là “điện trở Thevenin” (R<sub>Thevenin</sub>) cho mạch tương đương của ta:

![](images/p382_3.png)

Với resistor load (2 Ω) gắn giữa các điểm nối, ta có thể xác định điện áp trên nó và dòng điện qua nó như thể toàn bộ mạng chẳng qua là một mạch nối tiếp đơn giản:

![](images/p383_1.png)

Hãy để ý rằng các con số điện áp và dòng điện cho R<sub>2</sub> (8 volt, 4 amp) giống hệt những con số tìm được bằng các phương pháp phân tích khác. Cũng hãy để ý rằng các con số điện áp và dòng điện cho điện trở nối tiếp Thevenin và nguồn Thevenin (*tổng*) không áp dụng cho linh kiện nào trong mạch phức tạp ban đầu. Thevenin’s Theorem chỉ hữu ích để xác định điều xảy ra với *một* resistor trong mạng: load.

Tất nhiên, ưu điểm là bạn có thể nhanh chóng xác định điều gì sẽ xảy ra với resistor đó nếu nó có giá trị khác 2 Ω mà không phải trải qua nhiều phân tích lại. Chỉ cần điền giá trị khác đó cho resistor load vào mạch tương đương Thevenin và một chút tính toán mạch nối tiếp sẽ cho bạn kết quả.

- **ÔN TẬP:**
- Thevenin’s Theorem là một cách để rút gọn một mạng thành một mạch tương đương gồm một nguồn điện áp duy nhất, điện trở nối tiếp và load nối tiếp.
- Các bước thực hiện Thevenin’s Theorem:
- (1) Tìm điện áp nguồn Thevenin bằng cách gỡ resistor load khỏi mạch ban đầu và tính điện áp trên các điểm nối đang hở nơi resistor load từng ở đó.
- (2) Tìm điện trở Thevenin bằng cách gỡ mọi nguồn điện trong mạch ban đầu (nguồn điện áp nối tắt và nguồn dòng điện để hở) và tính điện trở tổng giữa các điểm nối đang hở.
- (3) Vẽ mạch tương đương Thevenin, với nguồn điện áp Thevenin nối tiếp với điện trở Thevenin. Resistor load được gắn lại (re-attaches) giữa hai điểm hở của mạch tương đương.
- (4) Phân tích điện áp và dòng điện cho resistor load theo các quy tắc của mạch nối tiếp.

## 10.9 Norton’s Theorem

Norton’s Theorem phát biểu rằng có thể đơn giản hoá bất kỳ mạch tuyến tính nào, dù phức tạp đến đâu, thành một mạch tương đương chỉ với một nguồn dòng điện duy nhất và điện trở song song nối với một load. Cũng như với Thevenin’s Theorem, điều kiện “tuyến tính” giống hệt điều kiện trong Superposition Theorem: mọi phương trình nền tảng phải tuyến tính (không có số mũ hay căn).

So sánh mạch ví dụ ban đầu của ta với tương đương Norton: nó trông đại loại như sau:

![](images/p384_1.png)

. . . sau khi chuyển đổi Norton . . .

![](images/p384_2.png)

Hãy nhớ rằng *nguồn dòng điện* là một linh kiện có nhiệm vụ cung cấp một lượng dòng điện không đổi, xuất ra bao nhiêu điện áp cần thiết để duy trì dòng điện không đổi đó.

Cũng như với Thevenin’s Theorem, mọi thứ trong mạch ban đầu trừ điện trở load đã được rút gọn thành một mạch tương đương đơn giản hơn để phân tích. Cũng tương tự Thevenin’s Theorem là các bước dùng trong Norton’s Theorem để tính dòng điện nguồn Norton (I<sub>Norton</sub>) và điện trở Norton (R<sub>Norton</sub>).

Như trước, bước đầu tiên là xác định điện trở load và gỡ nó khỏi mạch ban đầu:

![](images/p384_3.png)

Sau đó, để tìm dòng điện Norton (cho nguồn dòng điện trong mạch tương đương Norton), đặt một dây nối trực tiếp (ngắn mạch) giữa các điểm load và xác định dòng điện kết quả. Hãy để ý rằng bước này hoàn toàn ngược với bước tương ứng trong Thevenin’s Theorem, nơi ta thay resistor load bằng một chỗ đứt (mạch hở):

![](images/p385_1.png)

Với điện áp rơi giữa các điểm nối resistor load bằng không, dòng điện qua R<sub>1</sub> hoàn toàn là hàm của điện áp B<sub>1</sub> và điện trở R<sub>1</sub>: 7 amp (I=E/R). Tương tự, dòng điện qua R<sub>3</sub> giờ hoàn toàn là hàm của điện áp B<sub>2</sub> và điện trở R<sub>3</sub>: 7 amp (I=E/R). Dòng điện tổng qua chỗ ngắn mạch giữa các điểm nối load là tổng của hai dòng điện này: 7 amp + 7 amp = 14 amp. Con số 14 amp này trở thành dòng điện nguồn Norton (I<sub>Norton</sub>) trong mạch tương đương của ta:

![](images/p385_2.png)

Hãy nhớ rằng ký hiệu mũi tên của nguồn dòng điện chỉ theo chiều *ngược* với dòng electron. Một lần nữa, xin lỗi vì sự nhầm lẫn. Dù tốt hay xấu, đây là ký hiệu điện tử tiêu chuẩn. Lại đổ lỗi cho ông Franklin!

Để tính điện trở Norton (R<sub>Norton</sub>), ta làm đúng như khi tính điện trở Thevenin (R<sub>Thevenin</sub>): lấy mạch ban đầu (vẫn gỡ resistor load), gỡ các nguồn điện (theo cùng kiểu như đã làm với Superposition Theorem: nguồn điện áp thay bằng dây và nguồn dòng điện thay bằng chỗ đứt), và tính điện trở tổng từ điểm nối load này tới điểm nối load kia:

![](images/p386_1.png)

Giờ mạch tương đương Norton của ta trông như sau:

![](images/p386_2.png)

Nếu ta nối lại (re-connect) điện trở load ban đầu 2 Ω, ta có thể phân tích mạch Norton như một bố trí song song đơn giản:

![](images/p386_3.png)

Cũng như với mạch tương đương Thevenin, thông tin hữu ích duy nhất từ phân tích này là giá trị điện áp và dòng điện cho R<sub>2</sub>; phần thông tin còn lại không liên quan tới mạch ban đầu. Tuy nhiên, các ưu điểm thấy ở Thevenin’s Theorem cũng áp dụng cho Norton: nếu ta muốn phân tích điện áp và dòng điện resistor load qua nhiều giá trị điện trở load khác nhau, ta có thể dùng mạch tương đương Norton hết lần này tới lần khác, không áp dụng gì phức tạp hơn phân tích mạch song song đơn giản để xác định điều đang xảy ra với mỗi load thử.

- **ÔN TẬP:**
- Norton’s Theorem là một cách để rút gọn một mạng thành một mạch tương đương gồm một nguồn dòng điện duy nhất, điện trở song song và load song song.
- Các bước thực hiện Norton’s Theorem:
- (1) Tìm dòng điện nguồn Norton bằng cách gỡ resistor load khỏi mạch ban đầu và tính dòng điện qua một chỗ ngắn mạch (dây) nối tắt qua các điểm nối đang hở nơi resistor load từng ở đó.
- (2) Tìm điện trở Norton bằng cách gỡ mọi nguồn điện trong mạch ban đầu (nguồn điện áp nối tắt và nguồn dòng điện để hở) và tính điện trở tổng giữa các điểm nối đang hở.
- (3) Vẽ mạch tương đương Norton, với nguồn dòng điện Norton song song với điện trở Norton. Resistor load được gắn lại (re-attaches) giữa hai điểm hở của mạch tương đương.
- (4) Phân tích điện áp và dòng điện cho resistor load theo các quy tắc của mạch song song.

## 10.10 Tương đương Thevenin-Norton

Vì Thevenin’s Theorem và Norton’s Theorem là hai phương pháp có giá trị như nhau để rút gọn một mạng phức tạp thành thứ gì đó đơn giản hơn để phân tích, hẳn phải có cách nào đó để chuyển một mạch tương đương Thevenin thành một mạch tương đương Norton, và ngược lại (vice versa) (đúng thứ bạn đang nóng lòng muốn biết, phải không?). Thật ra, quy trình rất đơn giản.

Có thể bạn đã để ý rằng quy trình tính điện trở Thevenin giống hệt quy trình tính điện trở Norton: gỡ mọi nguồn điện và xác định điện trở giữa các điểm nối load đang hở. Do đó, điện trở Thevenin và Norton cho cùng một mạng ban đầu phải bằng nhau. Dùng các mạch ví dụ từ hai phần trước, ta có thể thấy hai điện trở quả thực bằng nhau:

![](images/p387_1.png)

![](images/p388_1.png)

Xét thực tế là cả hai mạch tương đương Thevenin và Norton đều nhằm hoạt động giống mạng ban đầu trong việc cấp điện áp và dòng điện cho resistor load (khi nhìn từ góc độ các điểm nối load), hai mạch tương đương này, vì được rút ra từ cùng một mạng ban đầu, phải hoạt động giống hệt nhau.

Điều này có nghĩa là cả hai mạch tương đương Thevenin và Norton phải tạo ra cùng điện áp trên các cực load khi không gắn resistor load. Với tương đương Thevenin, điện áp khi hở mạch (open-circuited) sẽ bằng điện áp nguồn Thevenin (không có dòng điện trong mạch để làm rơi điện áp trên resistor nối tiếp), trong trường hợp này là 11.2 volt. Với mạch tương đương Norton, toàn bộ 14 amp từ nguồn dòng điện Norton sẽ phải chảy qua điện trở Norton 0.8 Ω, tạo ra đúng cùng điện áp đó, 11.2 volt (E=IR). Như vậy, ta có thể nói điện áp Thevenin bằng dòng điện Norton nhân với điện trở Norton:

![](images/p388_2.png)

Vậy, nếu ta muốn chuyển một mạch tương đương Norton thành một mạch tương đương Thevenin, ta có thể dùng cùng điện trở và tính điện áp Thevenin bằng Ohm’s Law.

Ngược lại, cả hai mạch tương đương Thevenin và Norton phải tạo ra cùng lượng dòng điện qua một chỗ ngắn mạch trên các cực load. Với tương đương Norton, dòng điện ngắn mạch (short-circuit) sẽ đúng bằng dòng điện nguồn Norton, trong trường hợp này là 14 amp. Với tương đương Thevenin, toàn bộ 11.2 volt sẽ được đặt lên điện trở Thevenin 0.8 Ω, tạo ra đúng cùng dòng điện qua chỗ ngắn mạch, 14 amp (I=E/R). Như vậy, ta có thể nói dòng điện Norton bằng điện áp Thevenin chia cho điện trở Thevenin:

![](images/p388_3.png)

Sự tương đương này giữa mạch Thevenin và Norton tự nó có thể là một công cụ hữu ích, như ta sẽ thấy trong phần tiếp theo.

- **ÔN TẬP:**
- Điện trở Thevenin và Norton bằng nhau.
- Điện áp Thevenin bằng dòng điện Norton nhân với điện trở Norton.
- Dòng điện Norton bằng điện áp Thevenin chia cho điện trở Thevenin.

## 10.11 Xem lại Millman’s Theorem

Có thể bạn đã thắc mắc ta lấy đâu ra phương trình kỳ lạ đó để xác định “điện áp Millman” trên các nhánh song song của một mạch mà mỗi nhánh chứa một điện trở nối tiếp và một nguồn điện áp:

![](images/p389_1.png)

Một số phần của phương trình này có vẻ quen thuộc với các phương trình ta đã thấy trước đây. Chẳng hạn, mẫu số của phân số lớn trông rõ ràng giống mẫu số của phương trình điện trở song song. Và, tất nhiên, các số hạng E/R ở tử số của phân số lớn phải cho ra con số dòng điện, vì Ohm’s Law là như vậy (I=E/R).

Giờ ta đã học về các tương đương nguồn Thevenin và Norton, ta có các công cụ cần thiết để hiểu phương trình Millman. Điều mà phương trình Millman thực sự làm là coi mỗi nhánh (với nguồn điện áp và điện trở nối tiếp của nó) là một mạch tương đương Thevenin rồi chuyển mỗi nhánh thành mạch tương đương Norton.

![](images/p389_2.png)

Như vậy, trong mạch trên, pin B<sub>1</sub> và resistor R<sub>1</sub> được coi là một nguồn Thevenin cần chuyển thành một nguồn Norton 7 amp (28 volt / 4 Ω) song song với một resistor 4 Ω. Nhánh ngoài cùng bên phải sẽ được chuyển thành một nguồn dòng điện 7 amp (7 volt / 1 Ω) và resistor 1 Ω song song. Nhánh giữa, không chứa nguồn điện áp nào, sẽ được chuyển thành một nguồn Norton 0 amp song song với một resistor 2 Ω:

![](images/p390_1.png)

Vì các nguồn dòng điện cộng trực tiếp dòng điện tương ứng của chúng khi song song, dòng điện tổng của mạch sẽ là 7 + 0 + 7, tức 14 amp. Phép cộng các dòng điện nguồn Norton này chính là thứ được biểu diễn ở tử số của phương trình Millman:

![](images/p390_2.png)

Mọi điện trở Norton cũng song song với nhau trong mạch tương đương, nên chúng giảm đi để tạo thành một điện trở tổng. Sự giảm đi này của các điện trở nguồn chính là thứ được biểu diễn ở mẫu số của phương trình Millman:

![](images/p390_3.png)

Trong trường hợp này, điện trở tổng sẽ bằng 571.43 milliohm (571.43 mΩ). Giờ ta có thể vẽ lại (re-draw) mạch tương đương thành mạch có một nguồn dòng điện Norton duy nhất và điện trở Norton:

![](images/p390_4.png)

Giờ Ohm’s Law có thể cho ta biết điện áp trên hai linh kiện này (E=IR):

![](images/p390_5.png)

![](images/p391_1.png)

Hãy tóm tắt những gì ta biết về mạch cho tới giờ. Ta biết rằng dòng điện tổng trong mạch này được cho bởi tổng của mọi điện áp nhánh chia cho điện trở tương ứng của chúng. Ta cũng biết rằng điện trở tổng được tìm bằng cách lấy nghịch đảo của tổng mọi nghịch đảo điện trở nhánh. Hơn nữa, ta hẳn đã biết rõ rằng điện áp tổng trên mọi nhánh có thể được tìm bằng cách nhân dòng điện tổng với điện trở tổng (E=IR). Tất cả những gì ta cần làm là ghép hai phương trình đã có trước đó cho dòng điện tổng của mạch và điện trở tổng, nhân chúng với nhau để tìm điện áp tổng:

![](images/p391_2.png)

Phương trình Millman chẳng qua là một phép chuyển đổi Thevenin sang Norton (Thevenin-to-Norton) ghép với công thức điện trở song song để tìm điện áp tổng trên mọi nhánh của mạch. Vậy, hy vọng giờ một phần bí ẩn đã biến mất!

## 10.12 Maximum Power Transfer Theorem (định lý truyền công suất cực đại)

Maximum Power Transfer Theorem không hẳn là một phương tiện phân tích mà là một trợ giúp cho thiết kế hệ thống. Nói đơn giản, lượng power lớn nhất sẽ được tiêu tán bởi một điện trở load khi điện trở load đó bằng điện trở Thevenin/Norton của mạng cấp power. Nếu điện trở load thấp hơn hoặc cao hơn điện trở Thevenin/Norton của mạng nguồn, power tiêu tán của nó sẽ nhỏ hơn mức cực đại.

Về cơ bản, đây là điều được nhắm tới trong thiết kế hệ thống stereo, nơi “impedance” (trở kháng) của loa được phối hợp với “impedance” của bộ khuếch đại để có power âm thanh đầu ra cực đại. Impedance, sự cản trở tổng thể đối với dòng điện AC và DC, rất giống điện trở, và phải bằng nhau giữa nguồn và load để lượng power lớn nhất được truyền tới load. Impedance load quá cao sẽ dẫn tới power đầu ra thấp. Impedance load quá thấp không chỉ dẫn tới power đầu ra thấp, mà có thể làm bộ khuếch đại quá nhiệt do power tiêu tán trong impedance nội (Thevenin hay Norton) của nó.

Lấy mạch ví dụ tương đương Thevenin của ta, Maximum Power Transfer Theorem cho ta biết điện trở load dẫn tới power tiêu tán lớn nhất có giá trị bằng điện trở Thevenin (trong trường hợp này là 0.8 Ω):

![](images/p392_1.png)

Với giá trị điện trở load này, power tiêu tán sẽ là 39.2 watt:

![](images/p392_2.png)

Nếu ta thử một giá trị thấp hơn cho điện trở load (chẳng hạn 0.5 Ω thay vì 0.8 Ω), power tiêu tán bởi điện trở load sẽ giảm:

![](images/p392_3.png)

Power tiêu tán tăng cho cả điện trở Thevenin lẫn toàn mạch, nhưng giảm cho resistor load. Tương tự, nếu ta tăng điện trở load (chẳng hạn 1.1 Ω thay vì 0.8 Ω), power tiêu tán cũng sẽ nhỏ hơn so với khi ở đúng 0.8 Ω:

![](images/p393_1.png)

Nếu bạn đang thiết kế một mạch để có power tiêu tán cực đại tại điện trở load, định lý này sẽ rất hữu ích. Sau khi đã rút gọn một mạng thành điện áp và điện trở Thevenin (hoặc dòng điện và điện trở Norton), bạn chỉ cần đặt điện trở load bằng tương đương Thevenin hay Norton đó (hoặc ngược lại (vice versa)) để đảm bảo power tiêu tán cực đại tại load. Các ứng dụng thực tế của điều này có thể gồm thiết kế bộ khuếch đại stereo (tìm cách tối đa hoá power cấp cho loa) hay thiết kế xe điện (tìm cách tối đa hoá power cấp cho motor truyền động).

- **ÔN TẬP:**
- *Maximum Power Transfer Theorem* phát biểu rằng lượng power lớn nhất sẽ được tiêu tán bởi một điện trở load nếu nó bằng điện trở Thevenin hay Norton của mạng cấp power.

## 10.13 Chuyển đổi ∆-Y và Y-∆

Trong nhiều ứng dụng mạch, ta gặp các linh kiện được nối với nhau theo một trong hai cách để tạo thành một mạng ba cực (three-terminal): cấu hình “Delta”, hay ∆ (còn gọi là “Pi”, hay π), và cấu hình “Y” (còn gọi là “T”).

![](images/p394_1.png)

Có thể tính các giá trị resistor thích hợp cần thiết để tạo thành một loại mạng (∆ hay Y) hoạt động giống hệt loại kia, khi phân tích chỉ từ các cực nối. Tức là, nếu ta có hai mạng resistor riêng biệt, một ∆ và một Y, mỗi mạng có các resistor bị che khuất, chỉ để lộ ba cực (A, B và C) để thử, các resistor có thể được chọn giá trị cho hai mạng sao cho không có cách nào phân biệt về điện mạng này với mạng kia. Nói cách khác, các mạng ∆ và Y tương đương hoạt động giống hệt nhau.

Có một số phương trình dùng để chuyển mạng này thành mạng kia:

![](images/p394_2.png)

Mạng ∆ và Y thường gặp trong các hệ thống điện AC 3 pha (3-phase) (một chủ đề được trình bày ở tập II của bộ sách này), nhưng ngay cả khi đó chúng thường là mạng cân bằng (mọi resistor bằng nhau về giá trị) và việc chuyển từ mạng này sang mạng kia không cần đến những phép tính phức tạp như vậy. Khi nào thì một kỹ thuật viên bình thường cần dùng các phương trình này?

Một ứng dụng hàng đầu của chuyển đổi ∆-Y là giải các mạch cầu không cân bằng, như mạch bên dưới:

![](images/p395_1.png)

Giải mạch này bằng phân tích Branch Current hay Mesh Current khá rắc rối, và cả định lý Millman lẫn Superposition đều không giúp được gì, vì chỉ có một nguồn điện. Ta có thể dùng Thevenin’s Theorem hay Norton’s Theorem, coi R<sub>3</sub> là load, nhưng như vậy thì còn gì vui?

Nếu ta coi các resistor R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> là được nối theo cấu hình ∆ (lần lượt là R<sub>ab</sub>, R<sub>ac</sub> và R<sub>bc</sub>) và tạo một mạng Y tương đương để thay chúng, ta có thể biến mạch cầu này thành một mạch tổ hợp nối tiếp/song song (đơn giản hơn):

![](images/p395_2.png)

Sau khi chuyển đổi ∆-Y . . .

![](images/p396_1.png)

Nếu ta thực hiện các phép tính đúng, điện áp giữa các điểm A, B và C trong mạch đã chuyển đổi sẽ giống như trong mạch ban đầu, và ta có thể chuyển các giá trị đó trở lại cấu hình cầu ban đầu.

![](images/p396_2.png)

Tất nhiên, resistor R<sub>4</sub> và R<sub>5</sub> giữ nguyên lần lượt ở 18 Ω và 12 Ω. Giờ phân tích mạch như một tổ hợp nối tiếp/song song, ta có các con số sau:

![](images/p397_1.png)

Ta phải dùng các con số sụt áp từ bảng trên để xác định điện áp giữa các điểm A, B và C, xem chúng cộng lại thế nào (hoặc trừ đi, như trường hợp điện áp giữa điểm B và C):

![](images/p397_2.png)

Giờ ta đã biết các điện áp này, ta có thể chuyển chúng sang cùng các điểm A, B và C trong mạch cầu ban đầu:

![](images/p398_1.png)

Tất nhiên, sụt áp trên R<sub>4</sub> và R<sub>5</sub> giống hệt như trong mạch đã chuyển đổi.

Tới đây, ta có thể lấy các điện áp này và xác định dòng điện resistor bằng cách dùng lặp lại Ohm’s Law (I=E/R):

![](images/p398_2.png)

Một mô phỏng nhanh bằng SPICE sẽ giúp kiểm chứng công việc của ta:[2]

![](images/p398_3.png)

```
unbalanced bridge circuit
v1 1 0
r1 1 2 12
r2 1 3 18
r3 2 3 6
r4 2 0 18
r5 3 0 12
.dc v1 10 10 1
.print dc v(1,2) v(1,3) v(2,3) v(2,0) v(3,0)
.end

v1            v(1,2)      v(1,3)      v(2,3)      v(2)        v(3)
1.000E+01     4.706E+00   5.294E+00   5.882E-01   5.294E+00   4.706E+00
```

Các con số điện áp, đọc từ trái sang phải, biểu thị sụt áp trên năm resistor tương ứng, R<sub>1</sub> tới R<sub>5</sub>. Tôi cũng có thể cho thấy dòng điện, nhưng vì việc đó sẽ đòi hỏi chèn các nguồn điện áp “giả” (“dummy”) vào netlist SPICE, và vì ta chủ yếu quan tâm tới việc kiểm chứng các phương trình chuyển đổi ∆-Y chứ không phải Ohm’s Law, như vậy là đủ.

- **ÔN TẬP:**
- Mạng “Delta” (∆) còn được gọi là mạng “Pi” (π).
- Mạng “Y” còn được gọi là mạng “T”.
- Mạng ∆ và Y có thể được chuyển thành dạng tương đương của nhau bằng các phương trình điện trở thích hợp. Khi nói “tương đương”, ý tôi là hai mạng sẽ giống hệt nhau về điện khi đo từ ba cực (A, B và C).
- Một mạch cầu có thể được đơn giản hoá thành một mạch nối tiếp/song song bằng cách chuyển một nửa của nó từ mạng ∆ sang mạng Y. Sau khi đã giải được sụt áp giữa ba điểm nối ban đầu (A, B và C), các điện áp đó có thể được chuyển trở lại mạch cầu ban đầu, trên chính các điểm tương đương đó.

## 10.14 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Dejan Budimir** (tháng 1 năm 2003): Đề xuất các chỗ làm rõ cho phần giải thích phương pháp phân tích mạch Mesh Current.

**Bill Heath** (tháng 12 năm 2002): Chỉ ra một số lỗi đánh máy. **Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, giúp có được ấn bản thứ hai trông đẹp hơn nhiều (better-looking).

**Davy Van Nieuwenborgh** (tháng 4 năm 2004): Chỉ ra lỗi trong phần Mesh current, cung cấp tài liệu biên tập, cuối phần.

## Tài liệu tham khảo

[1] A.E. Fitzergerald, David E. Higginbotham, Arvin Grabel, *Basic Electrical Engineering*, (McGraw-Hill, 1975).

[2] Tony Kuphaldt,*Using the Spice Circuit Simulation Program*, trong“Lessons in Electricity, Reference”, Volume 5, Chapter 7, tại `http://www.ibiblio.org/obp/electricCircuits/Ref/`

[3] Davy Van Nieuwenborgh, *trao đổi riêng*, Theoretical Computer Science laboratory, Department of Computer Science, Vrije Universiteit Brussel (4/7/2004).

[4] *Octave*, chương trình máy tính ma trận mã nguồn mở cho Linux hoặc MS Windows, tại `http://www.gnu.org/software/octave/`
