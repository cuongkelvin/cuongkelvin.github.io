# Chương 6: MẠCH CHIA VÀ KIRCHHOFF’S LAWS

## 6.1 Mạch chia điện áp

Hãy phân tích một mạch nối tiếp đơn giản, xác định sụt áp trên từng resistor:

![](images/p181_1.png)

![](images/p182_1.png)

Từ các giá trị điện trở riêng đã cho, ta có thể xác định điện trở tổng của mạch, biết rằng các điện trở cộng lại khi nối tiếp:

![](images/p182_2.png)

Từ đây, ta có thể dùng Ohm’s Law (I=E/R) để xác định dòng điện tổng, mà ta biết sẽ bằng dòng điện qua từng resistor, vì dòng điện bằng nhau ở mọi phần của mạch nối tiếp:

![](images/p182_3.png)

Giờ, biết dòng điện trong mạch là 2 mA, ta có thể dùng Ohm’s Law (E=IR) để tính điện áp trên từng resistor:

![](images/p182_4.png)

Hẳn đã thấy rõ sụt áp trên mỗi resistor tỷ lệ với điện trở của nó, khi dòng điện qua mọi resistor là như nhau. Hãy để ý rằng điện áp trên R<sub>2</sub> gấp đôi điện áp trên R<sub>1</sub>, cũng như điện trở của R<sub>2</sub> gấp đôi điện trở của R<sub>1</sub>.

Nếu ta thay đổi điện áp tổng, ta sẽ thấy tỷ lệ giữa các sụt áp này vẫn không đổi:

![](images/p182_5.png)

Điện áp trên R<sub>2</sub> vẫn đúng gấp đôi sụt áp của R<sub>1</sub>, dù điện áp nguồn đã thay đổi. Tỷ lệ giữa các sụt áp (tỷ số giữa cái này với cái kia) hoàn toàn là hàm của các giá trị điện trở.

Quan sát thêm một chút, sẽ thấy rõ sụt áp trên mỗi resistor cũng là một tỷ lệ cố định của điện áp nguồn cấp. Ví dụ, điện áp trên R<sub>1</sub> là 10 volt khi nguồn pin là 45 volt. Khi điện áp pin tăng lên 180 volt (gấp 4 lần), sụt áp trên R<sub>1</sub> cũng tăng 4 lần (từ 10 lên 40 volt). Tuy nhiên, *tỷ số* giữa sụt áp của R<sub>1</sub> và điện áp tổng không thay đổi:

![](images/p183_1.png)

Tương tự, không tỷ số sụt áp nào khác thay đổi khi điện áp nguồn cấp tăng:

![](images/p183_2.png)

Vì lý do này, mạch nối tiếp thường được gọi là *mạch chia điện áp* (*voltage divider*) vì khả năng phân chia – hay chia – điện áp tổng thành các phần nhỏ có tỷ số không đổi. Với một chút đại số, ta có thể suy ra một công thức để xác định sụt áp trên resistor nối tiếp khi chỉ biết điện áp tổng, điện trở riêng và điện trở tổng:

![](images/p183_3.png)

Trong mạch chia điện áp, tỷ số giữa điện trở riêng và điện trở tổng bằng tỷ số giữa sụt áp riêng và điện áp nguồn cấp tổng. Đây được gọi là *công thức chia điện áp* (*voltage divider formula*), và nó là một phương pháp tắt (short-cut) để xác định sụt áp trong mạch nối tiếp mà không cần qua (các) phép tính dòng điện bằng Ohm’s Law.

Dùng công thức này, ta có thể phân tích lại (re-analyze) sụt áp của mạch ví dụ với ít bước hơn:

![](images/p184_1.png)

Mạch chia điện áp được ứng dụng rộng rãi trong các mạch đồng hồ đo điện, nơi các tổ hợp resistor nối tiếp cụ thể được dùng để ”chia” một điện áp thành các tỷ lệ chính xác, như một phần của một thiết bị đo điện áp.

![](images/p184_2.png)

Một thiết bị thường được dùng làm linh kiện chia điện áp (voltage-dividing) là *potentiometer*, một resistor có phần tử di động được định vị bằng núm vặn hay cần gạt bằng tay. Phần tử di động, thường gọi là *wiper* (con trượt), tiếp xúc với một dải vật liệu điện trở (thường gọi là *slidewire* nếu làm bằng dây kim loại điện trở) tại bất kỳ điểm nào được chọn bằng bộ điều khiển bằng tay:

![](images/p185_1.png)

Tiếp điểm wiper là ký hiệu mũi tên hướng sang trái (left-facing) vẽ ở giữa phần tử resistor thẳng đứng. Khi nó di chuyển lên, nó tiếp xúc với dải điện trở ở gần cực 1 hơn và xa cực 2 hơn, làm giảm điện trở tới cực 1 và tăng điện trở tới cực 2. Khi nó di chuyển xuống, xảy ra tác động ngược lại. Điện trở đo giữa cực 1 và 2 không đổi với mọi vị trí wiper.

![](images/p185_2.png)

Dưới đây là hình minh hoạ bên trong của hai loại potentiometer, xoay (rotary) và thẳng (linear):

![](images/p185_3.png)

![](images/p186_1.png)

Một số potentiometer thẳng được điều khiển bằng chuyển động thẳng (straight-line) của một cần gạt hay nút trượt. Những cái khác, như cái trong hình minh hoạ trước, được điều khiển bằng một vít vặn (turn-screw) để có khả năng chỉnh tinh. Loại sau đôi khi được gọi là *trimpot*, vì chúng hoạt động tốt cho các ứng dụng cần ”tinh chỉnh” (”trimmed”) một điện trở biến đổi tới một giá trị chính xác nào đó. Cần lưu ý rằng không phải mọi potentiometer thẳng đều có cách bố trí cực giống như trong hình minh hoạ này. Với một số cái, cực wiper nằm ở giữa, giữa hai cực đầu mút.

Ảnh sau cho thấy một potentiometer xoay thực tế có wiper và slidewire để hở cho dễ xem. Trục di chuyển wiper đã được xoay gần hết theo chiều kim đồng hồ để wiper gần chạm đầu cực bên trái của slidewire:

![](images/p186_2.png)

Đây là cùng potentiometer đó với trục wiper được xoay gần tới vị trí hết cỡ ngược chiều kim đồng hồ (full-counterclockwise), để wiper ở gần đầu mút kia của hành trình:

![](images/p187_1.png)

Nếu một điện áp không đổi được đặt giữa hai cực ngoài (dọc theo chiều dài slidewire), vị trí wiper sẽ trích ra một phần của điện áp đặt vào, đo được giữa tiếp điểm wiper và một trong hai cực còn lại. Giá trị phân số này phụ thuộc hoàn toàn vào vị trí vật lý của wiper:

![](images/p187_2.png)

Cũng như mạch chia điện áp cố định, *tỷ số chia* điện áp của potentiometer hoàn toàn là hàm của điện trở chứ không phải của độ lớn điện áp đặt vào. Nói cách khác, nếu núm hay cần gạt của potentiometer được đưa tới vị trí 50 phần trăm (đúng chính giữa), điện áp rơi giữa wiper và một trong hai cực ngoài sẽ đúng bằng 1/2 điện áp đặt vào, bất kể điện áp đó là bao nhiêu, hay điện trở hai đầu (end-to-end) của potentiometer là bao nhiêu. Nói cách khác, potentiometer hoạt động như một mạch chia điện áp biến đổi, trong đó tỷ số chia điện áp được đặt bằng vị trí wiper.

Ứng dụng này của potentiometer là một cách rất hữu ích để có được một điện áp biến đổi từ một nguồn điện áp cố định (fixed-voltage) như pin. Nếu một mạch bạn đang lắp cần một lượng điện áp nhất định nhỏ hơn điện áp của pin có sẵn, bạn có thể nối hai cực ngoài của một potentiometer qua pin đó và ”vặn” ra bất kỳ điện áp nào bạn cần giữa wiper của potentiometer và một trong hai cực ngoài để dùng trong mạch:

![](images/p188_1.png)

Khi được dùng theo cách này, cái tên *potentiometer* hoàn toàn hợp lý: chúng *đo/điều khiển* (*meter*) *thế* (*potential*, điện áp) đặt lên chúng bằng cách tạo ra một tỷ số chia điện áp (voltage-divider) biến đổi. Cách dùng potentiometer ba cực (three-terminal) làm mạch chia điện áp biến đổi này rất phổ biến trong thiết kế mạch.

Dưới đây là một số potentiometer nhỏ thuộc loại thường dùng trong thiết bị điện tử tiêu dùng và được người chơi điện tử cũng như người học dùng để lắp mạch:

![](images/p188_2.png)

Các cái nhỏ hơn ở tận cùng bên trái và tận cùng bên phải được thiết kế để cắm vào solderless breadboard hoặc hàn vào bảng mạch in. Các cái ở giữa được thiết kế để gắn lên một mặt panel phẳng với dây được hàn vào từng cực trong ba cực.

Đây là ba potentiometer nữa, chuyên dụng hơn bộ vừa rồi:

![](images/p189_1.png)

Cái ”Helipot” lớn là một potentiometer phòng thí nghiệm được thiết kế để nối vào mạch nhanh và dễ dàng. Cái ở góc dưới bên trái (lower-left) của ảnh là cùng loại potentiometer đó, chỉ là không có vỏ hay mặt số đếm 10 vòng (10-turn). Cả hai potentiometer này đều là loại chính xác, dùng dải điện trở rãnh xoắn ốc (helical-track) nhiều vòng (multi-turn) và cơ cấu wiper để điều chỉnh nhỏ. Cái ở góc dưới bên phải (lower-right) là một potentiometer gắn panel (panel-mount), được thiết kế cho điều kiện sử dụng khắc nghiệt trong các ứng dụng công nghiệp.

- **ÔN TẬP:**
- Mạch nối tiếp phân chia, hay *chia*, điện áp nguồn cấp tổng thành các sụt áp riêng, các tỷ lệ hoàn toàn phụ thuộc vào điện trở: E<sub>Rn</sub> = E<sub>Total</sub> (R<sub>n</sub> / R<sub>Total</sub>)
- Potentiometer là một linh kiện điện trở biến đổi (variable-resistance) có ba điểm nối, thường được dùng làm mạch chia điện áp điều chỉnh được.

## 6.2 Kirchhoff’s Voltage Law (KVL)

Hãy xem lại mạch nối tiếp ví dụ, lần này đánh số các điểm trong mạch để tham chiếu điện áp:

![](images/p190_1.png)

Nếu ta nối một voltmeter giữa điểm 2 và 1, dây đo đỏ vào điểm 2 và dây đo đen vào điểm 1, meter sẽ ghi nhận +45 volt. Thông thường dấu ”+” không được hiển thị mà được ngầm hiểu đối với các giá trị dương trên màn hình meter digital. Tuy nhiên, với bài học này, cực tính của giá trị điện áp đọc được rất quan trọng nên tôi sẽ ghi rõ các số dương:

![](images/p190_2.png)

Khi một điện áp được ghi với chỉ số dưới kép (các ký tự ”2-1” trong ký hiệu ”E<sub>2−1</sub>”), nó có nghĩa là điện áp tại điểm thứ nhất (2) đo so với điểm thứ hai (1). Một điện áp ghi là ”E<sub>cg</sub>” sẽ có nghĩa là điện áp mà một meter digital chỉ khi dây đo đỏ ở điểm ”c” và dây đo đen ở điểm ”g”: điện áp tại ”c” so với ”g”.

![](images/p190_3.png)

Nếu ta lấy chính voltmeter đó và đo sụt áp trên từng resistor, đi vòng quanh mạch theo chiều kim đồng hồ với dây đo đỏ của meter ở điểm phía trước và dây đo đen ở điểm phía sau, ta sẽ có các giá trị đọc sau:

![](images/p191_1.png)

Ta hẳn đã quen với nguyên tắc chung của mạch nối tiếp nói rằng các sụt áp riêng cộng lại bằng điện áp tổng đặt vào, nhưng việc đo sụt áp theo cách này và chú ý tới cực tính (dấu toán học) của các giá trị đọc được cho thấy một khía cạnh khác của nguyên tắc này: các điện áp đo như vậy cộng lại đều bằng không:

![](images/p191_2.png)

Nguyên tắc này được gọi là *Kirchhoff’s Voltage Law* (được Gustav R. Kirchhoff, một nhà vật lý người Đức, phát hiện năm 1847), và có thể phát biểu như sau:

**”Tổng đại số của mọi điện áp trong một vòng phải bằng không”**

*Đại số* ở đây, ý tôi là có tính tới dấu (cực tính) cũng như độ lớn. *Vòng* ở đây, ý tôi là bất kỳ đường nào được vạch từ một điểm trong mạch đi vòng qua các điểm khác trong mạch đó, và cuối cùng trở về điểm ban đầu. Trong ví dụ trên, vòng được tạo bằng cách đi theo các điểm theo thứ tự này: 1-2-3-4-1. Không quan trọng ta bắt đầu ở điểm nào hay đi theo hướng nào khi vạch vòng; tổng điện áp vẫn sẽ bằng không. Để minh hoạ, ta có thể cộng các điện áp trong vòng 3-2-1-4-3 của cùng mạch đó:

![](images/p192_1.png)

Điều này có thể dễ hiểu hơn nếu ta vẽ lại (re-draw) mạch nối tiếp ví dụ sao cho mọi linh kiện được biểu diễn trên một đường thẳng:

![](images/p192_2.png)

Nó vẫn là cùng mạch nối tiếp đó, chỉ là các linh kiện được sắp xếp theo một dạng khác. Hãy để ý cực tính của sụt áp trên các resistor so với pin: điện áp của pin âm ở bên trái và dương ở bên phải, trong khi mọi sụt áp trên resistor đều theo hướng ngược lại: dương ở bên trái và âm ở bên phải. Đó là vì các resistor đang *cản trở* dòng electron được pin đẩy đi. Nói cách khác, ”lực đẩy” mà các resistor tác dụng *chống lại* dòng electron *phải* theo hướng ngược với nguồn sức điện động.

Ở đây ta thấy một voltmeter digital sẽ chỉ gì trên từng linh kiện trong mạch này, dây đen ở bên trái và dây đỏ ở bên phải, như được bố trí theo kiểu nằm ngang:

![](images/p192_3.png)

Nếu ta lấy chính voltmeter đó và đọc điện áp trên các tổ hợp linh kiện, bắt đầu chỉ với R<sub>1</sub> ở bên trái và tiến dần qua cả chuỗi linh kiện, ta sẽ thấy các điện áp cộng đại số (về không) thế nào:

![](images/p193_1.png)

Việc các điện áp nối tiếp cộng lại không có gì bí ẩn, nhưng ta để ý rằng *cực tính* của các điện áp này tạo ra khác biệt lớn trong cách các con số cộng lại. Khi đọc điện áp trên R<sub>1</sub>, R<sub>1</sub>−−R<sub>2</sub>, và R<sub>1</sub>−−R<sub>2</sub>−−R<sub>3</sub> (tôi dùng ký hiệu ”gạch kép” (”double-dash”) ”−−” để biểu thị kết nối *nối tiếp* giữa các resistor R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>), ta thấy các điện áp đo được có độ lớn tăng dần (dù là âm), vì cực tính của các sụt áp riêng có cùng hướng (dương bên trái, âm bên phải). Tổng các sụt áp trên R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> bằng 45 volt, bằng điện áp đầu ra của pin, chỉ khác là cực tính của pin ngược với cực tính sụt áp trên resistor (âm bên trái, dương bên phải), nên cuối cùng ta đo được 0 volt trên cả chuỗi linh kiện.

Việc cuối cùng ta có đúng 0 volt trên cả chuỗi cũng không có gì bí ẩn. Nhìn vào mạch, ta có thể thấy đầu tận cùng bên trái của chuỗi (phía trái của R<sub>1</sub>: điểm số 2) được nối trực tiếp với đầu tận cùng bên phải của chuỗi (phía phải của pin: điểm số 2), như cần thiết để hoàn thành mạch. Vì hai điểm này được nối trực tiếp, chúng *chung về điện* với nhau. Và như vậy, điện áp giữa hai điểm chung về điện đó *phải* bằng không.

Kirchhoff’s Voltage Law (đôi khi được ký hiệu tắt là *KVL*) sẽ đúng cho *bất kỳ* cấu hình mạch nào, không chỉ mạch nối tiếp đơn giản. Hãy để ý cách nó đúng cho mạch song song này:

![](images/p194_1.png)

Vì là mạch song song, điện áp trên mọi resistor bằng điện áp nguồn cấp: 6 volt. Cộng các điện áp quanh vòng 2-3-4-5-6-7-2, ta được:

![](images/p194_2.png)

Hãy để ý cách tôi ghi điện áp cuối cùng (tổng) là E<sub>2−2</sub>. Vì ta bắt đầu chuỗi bước đi vòng (loop-stepping) tại điểm 2 và kết thúc tại điểm 2, tổng đại số của các điện áp đó sẽ bằng điện áp đo giữa cùng một điểm (E<sub>2−2</sub>), mà tất nhiên phải bằng không.

Việc mạch này là song song thay vì nối tiếp không liên quan gì tới tính đúng đắn của Kirchhoff’s Voltage Law. Thậm chí, mạch có thể là một ”hộp đen” – cấu hình linh kiện của nó hoàn toàn bị che khuất khỏi tầm nhìn, chỉ có một bộ cực để hở cho ta đo điện áp giữa chúng – và KVL vẫn đúng:

![](images/p195_1.png)

Hãy thử bất kỳ thứ tự bước nào từ bất kỳ cực nào trong sơ đồ trên, đi vòng trở lại cực ban đầu, và bạn sẽ thấy tổng đại số của các điện áp *luôn luôn* bằng không.

Hơn nữa, ”vòng” ta vạch cho KVL thậm chí không cần là một đường dòng điện thực theo nghĩa mạch kín (closed-circuit) của từ này. Tất cả những gì ta phải làm để tuân theo KVL là bắt đầu và kết thúc tại cùng một điểm trong mạch, cộng dồn sụt áp và cực tính khi đi giữa điểm tiếp theo và điểm trước đó. Hãy xét ví dụ phi lý này, vạch ”vòng” 2-3-6-3-2 trong cùng mạch resistor song song đó:

![](images/p195_2.png)

KVL có thể được dùng để xác định một điện áp chưa biết trong một mạch phức tạp, khi mọi điện áp khác quanh một ”vòng” cụ thể đã biết. Lấy mạch phức tạp sau (thực ra là hai mạch nối tiếp được nối bằng một dây duy nhất ở dưới cùng) làm ví dụ:

![](images/p196_1.png)

Để bài toán đơn giản hơn, tôi đã bỏ qua các giá trị điện trở và chỉ cho sụt áp trên từng resistor. Hai mạch nối tiếp dùng chung một dây giữa chúng (dây 7-8-9-10), khiến có thể đo điện áp *giữa* hai mạch. Nếu muốn xác định điện áp giữa điểm 4 và 3, ta có thể lập một phương trình KVL với điện áp giữa hai điểm đó là ẩn số:

![](images/p196_2.png)

![](images/p197_1.png)

![](images/p198_1.png)

Đi vòng quanh vòng 3-4-9-8-3, ta ghi các con số sụt áp như một voltmeter digital sẽ ghi nhận, đo với dây đo đỏ ở điểm phía trước và dây đo đen ở điểm phía sau khi tiến quanh vòng. Do đó, điện áp từ điểm 9 tới điểm 4 là dương (+) 12 volt vì ”dây đỏ” ở điểm 9 và ”dây đen” ở điểm 4. Điện áp từ điểm 3 tới điểm 8 là dương (+) 20 volt vì ”dây đỏ” ở điểm 3 và ”dây đen” ở điểm 8. Tất nhiên, điện áp từ điểm 8 tới điểm 9 bằng không, vì hai điểm đó chung về điện.

Đáp số cuối cùng cho điện áp từ điểm 4 tới điểm 3 là âm (-) 32 volt, cho ta biết điểm 3 thực ra dương so với điểm 4, đúng như một voltmeter digital sẽ chỉ khi dây đỏ ở điểm 4 và dây đen ở điểm 3:

![](images/p199_1.png)

Nói cách khác, cách đặt ”dây đo” ban đầu trong bài toán KVL này bị ”ngược”. Nếu ta lập phương trình KVL bắt đầu với E<sub>3−4</sub> thay vì E<sub>4−3</sub>, đi quanh cùng vòng đó với hướng dây đo ngược lại, đáp số cuối cùng sẽ là E<sub>3−4</sub> = +32 volt:

![](images/p199_2.png)

Điều quan trọng cần nhận ra là không cách nào ”sai”. Trong cả hai trường hợp, ta đều đi tới đánh giá đúng về điện áp giữa hai điểm 3 và 4: điểm 3 dương so với điểm 4, và điện áp giữa chúng là 32 volt.

- **ÔN TẬP:**
- Kirchhoff’s Voltage Law (KVL): *”Tổng đại số của mọi điện áp trong một vòng phải bằng không”*

## 6.3 Mạch chia dòng điện

Hãy phân tích một mạch song song đơn giản, xác định dòng điện nhánh qua từng resistor:

![](images/p200_1.png)

Biết rằng điện áp trên mọi linh kiện trong mạch song song là như nhau, ta có thể điền bảng điện áp/dòng điện/điện trở với 6 volt trên hàng đầu:

![](images/p200_2.png)

Dùng Ohm’s Law (I=E/R), ta có thể tính từng dòng điện nhánh:

![](images/p200_3.png)

Biết rằng trong mạch song song, các dòng điện nhánh cộng lại bằng dòng điện tổng, ta có thể tìm dòng điện tổng bằng cách cộng 6 mA, 2 mA và 3 mA:

![](images/p200_4.png)

Tất nhiên, bước cuối cùng là tính điện trở tổng. Việc này có thể làm bằng Ohm’s Law (R=E/I) ở cột ”total”, hoặc bằng công thức điện trở song song từ các điện trở riêng. Dù cách nào, ta cũng được cùng một đáp số:

![](images/p200_5.png)

Một lần nữa, hẳn đã thấy rõ dòng điện qua mỗi resistor liên quan tới điện trở của nó, khi điện áp trên mọi resistor là như nhau. Thay vì tỷ lệ thuận, quan hệ ở đây là tỷ lệ nghịch. Ví dụ, dòng điện qua R<sub>1</sub> gấp đôi dòng điện qua R<sub>3</sub>, vốn có điện trở gấp đôi R<sub>1</sub>.

Nếu ta thay đổi điện áp nguồn cấp của mạch này, ta thấy (ngạc nhiên chưa!) các tỷ số tỷ lệ này không thay đổi:

![](images/p201_1.png)

Dòng điện qua R<sub>1</sub> vẫn đúng gấp đôi dòng điện qua R<sub>3</sub>, dù điện áp nguồn đã thay đổi. Tỷ lệ giữa các dòng điện nhánh khác nhau hoàn toàn là hàm của điện trở.

Cũng gợi nhớ tới mạch chia điện áp là việc các dòng điện nhánh là những tỷ lệ cố định của dòng điện tổng. Dù điện áp nguồn cấp tăng gấp bốn, tỷ số giữa bất kỳ dòng điện nhánh nào với dòng điện tổng vẫn không đổi:

![](images/p201_2.png)

Vì lý do này, mạch song song thường được gọi là *mạch chia dòng điện* (*current divider*) vì khả năng phân chia – hay chia – dòng điện tổng thành các phần nhỏ. Với một chút đại số, ta có thể suy ra một công thức để xác định dòng điện qua resistor song song khi chỉ biết dòng điện tổng, điện trở riêng và điện trở tổng:

![](images/p202_1.png)

Tỷ số giữa điện trở tổng và điện trở riêng bằng tỷ số giữa dòng điện riêng (nhánh) và dòng điện tổng. Đây được gọi là *công thức chia dòng điện* (*current divider formula*), và nó là một phương pháp tắt (short-cut) để xác định dòng điện nhánh trong mạch song song khi biết dòng điện tổng.

Lấy mạch song song ban đầu làm ví dụ, ta có thể tính lại (re-calculate) các dòng điện nhánh bằng công thức này, nếu ta bắt đầu với dòng điện tổng và điện trở tổng đã biết:

![](images/p202_2.png)

Nếu bạn dành thời gian so sánh hai công thức chia, bạn sẽ thấy chúng rất giống nhau. Tuy nhiên, hãy để ý rằng tỷ số trong công thức chia điện áp là R<sub>n</sub> (điện trở riêng) chia cho R<sub>Total</sub>, còn tỷ số trong công thức chia dòng điện là R<sub>Total</sub> chia cho R<sub>n</sub>:

![](images/p203_1.png)

Rất dễ nhầm lẫn hai phương trình này, đảo ngược các tỷ số điện trở. Một cách giúp nhớ dạng đúng là ghi nhớ rằng cả hai tỷ số trong phương trình chia điện áp và chia dòng điện đều phải nhỏ hơn một. Suy cho cùng đây là các phương trình *chia*, không phải phương trình *nhân*! Nếu phân số bị lộn ngược (upside-down), nó sẽ cho tỷ số lớn hơn một, là sai. Biết rằng điện trở tổng trong mạch nối tiếp (chia điện áp) luôn lớn hơn bất kỳ điện trở riêng nào, ta biết phân số cho công thức đó phải là R<sub>n</sub> trên R<sub>Total</sub>. Ngược lại, biết rằng điện trở tổng trong mạch song song (chia dòng điện) luôn nhỏ hơn bất kỳ điện trở riêng nào, ta biết phân số cho công thức đó phải là R<sub>Total</sub> trên R<sub>n</sub>.

Mạch chia dòng điện cũng được ứng dụng trong các mạch đồng hồ đo điện, nơi muốn dẫn một phần dòng điện cần đo qua một thiết bị phát hiện nhạy. Dùng công thức chia dòng điện, có thể chọn kích cỡ resistor shunt thích hợp để phân chia đúng lượng dòng điện cho thiết bị trong bất kỳ trường hợp nào:

![](images/p203_2.png)

- **ÔN TẬP:**
- Mạch song song phân chia, hay ”chia”, dòng điện tổng của mạch thành các dòng điện nhánh riêng, các tỷ lệ hoàn toàn phụ thuộc vào điện trở: I<sub>n</sub> = I<sub>Total</sub> (R<sub>Total</sub> / R<sub>n</sub>)

## 6.4 Kirchhoff’s Current Law (KCL)

Hãy xem kỹ hơn mạch song song ví dụ vừa rồi:

![](images/p204_1.png)

Giải mọi giá trị điện áp và dòng điện trong mạch này:

![](images/p204_2.png)

Tới đây, ta biết giá trị của từng dòng điện nhánh và của dòng điện tổng trong mạch. Ta biết dòng điện tổng trong mạch song song phải bằng tổng các dòng điện nhánh, nhưng trong mạch này còn nhiều điều diễn ra hơn thế. Nhìn vào các dòng điện tại mỗi điểm nối dây (node) trong mạch, ta hẳn có thể thấy một điều khác:

![](images/p204_3.png)

Tại mỗi node trên ”rail” (thanh dẫn) âm (dây 8-7-6-5), có dòng điện tách khỏi dòng chính để đi tới từng resistor nhánh kế tiếp. Tại mỗi node trên ”rail” dương (dây 1-2-3-4), có dòng điện nhập lại với nhau để tạo thành dòng chính từ từng resistor nhánh kế tiếp. Điều này hẳn khá hiển nhiên nếu bạn nghĩ tới phép so sánh mạch ống nước, với mỗi node nhánh đóng vai trò một khớp nối chữ ”T” (”tee”), dòng nước tách ra hoặc nhập vào đường ống chính khi nó đi từ đầu ra của máy bơm nước về bể chứa hồi hoặc hố thu.

Nếu ta xem kỹ hơn một node ”tee” cụ thể, như node 3, ta thấy dòng điện đi vào node bằng về độ lớn với dòng điện đi ra khỏi node:

![](images/p205_1.png)

Từ bên phải và từ phía dưới, có hai dòng điện đi vào mối nối dây được ghi là node 3. Về bên trái, có một dòng điện duy nhất đi ra khỏi node, có độ lớn bằng tổng hai dòng điện đi vào. Theo phép so sánh với hệ thống ống nước: chừng nào đường ống không bị rò rỉ, dòng nào đi vào khớp nối cũng phải đi ra khỏi khớp nối. Điều này đúng với bất kỳ node (”khớp nối”) nào, bất kể có bao nhiêu dòng đi vào hay đi ra. Về mặt toán học, ta có thể biểu diễn quan hệ chung này như sau:

![](images/p205_2.png)

Ông Kirchhoff quyết định biểu diễn nó ở một dạng hơi khác (dù tương đương về mặt toán học), gọi nó là *Kirchhoff’s Current Law* (KCL):

![](images/p205_3.png)

Tóm gọn trong một câu, Kirchhoff’s Current Law phát biểu như sau:

**”Tổng đại số của mọi dòng điện đi vào và đi ra khỏi một node phải bằng không”**

Tức là, nếu ta gán một dấu toán học (cực tính) cho mỗi dòng điện, biểu thị chúng đi vào (+) hay đi ra (-) khỏi một node, ta có thể cộng chúng lại và chắc chắn được tổng bằng không.

Lấy node ví dụ của ta (số 3), ta có thể xác định độ lớn của dòng điện đi ra ở bên trái bằng cách lập một phương trình KCL với dòng điện đó là giá trị chưa biết:

![](images/p205_4.png)

Dấu âm (-) trên giá trị 5 milliamp cho ta biết dòng điện đang *đi ra* khỏi node, trái với các dòng điện 2 milliamp và 3 milliamp, vốn đều dương (và do đó *đi vào* node). Việc dấu âm hay dương biểu thị dòng điện đi vào hay đi ra là hoàn toàn tuỳ ý, chừng nào chúng có dấu ngược nhau cho các hướng ngược nhau và ta giữ nhất quán trong cách ký hiệu, KCL sẽ đúng.

Cùng nhau, Kirchhoff’s Voltage Law và Current Law là một cặp công cụ đáng gờm, hữu ích cho việc phân tích mạch điện. Tính hữu ích của chúng sẽ càng rõ ở một chương sau (”Network Analysis”), nhưng chỉ cần nói rằng các Law này xứng đáng được người học điện tử ghi nhớ không kém gì Ohm’s Law.

- **ÔN TẬP:**
- Kirchhoff’s Current Law (KCL): *”Tổng đại số của mọi dòng điện đi vào và đi ra khỏi một node phải bằng không”*

## 6.5 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).

**Ron LaPlante** (tháng 10 năm 1998): đã giúp tạo ra phương pháp ”bảng” để phân tích mạch nối tiếp và song song.
