# Chương 2: CÁC KHÁI NIỆM CƠ BẢN VÀ THIẾT BỊ ĐO (BASIC CONCEPTS AND TEST EQUIPMENT)

## 2.1 Sử dụng voltmeter

**LINH KIỆN VÀ VẬT LIỆU**

- Multimeter, digital hoặc analog
- Các loại pin khác nhau
- Một diode phát quang (light-emitting diode) (Radio Shack catalog # 276-026 hoặc tương đương)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)
- Hai dây jumper có đầu ”kẹp cá sấu” (Radio Shack catalog # 278-1156, 278-1157, hoặc tương đương)

*Multimeter* là một dụng cụ điện có khả năng đo điện áp, dòng điện và điện trở. Multimeter *digital* có màn hình hiển thị số, giống đồng hồ số, để cho biết giá trị của điện áp, dòng điện hoặc điện trở. Multimeter *analog* cho biết các đại lượng này bằng một kim chỉ di chuyển trên một thang chia được in sẵn.

Multimeter analog thường rẻ hơn multimeter digital, và có ích hơn như một công cụ học tập cho người lần đầu (first-time) học về điện. Tôi đặc biệt khuyên nên mua một multimeter analog trước khi mua multimeter digital, nhưng cuối cùng nên có cả hai trong bộ dụng cụ cho các thí nghiệm này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**

*Lessons In Electric Circuits*, Tập 1, chương 1: ”Các khái niệm cơ bản về điện (Basic Concepts of Electricity)”

*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Cách đo điện áp
- Đặc điểm của điện áp: tồn tại *giữa hai điểm*
- Chọn thang đo thích hợp của meter

**HÌNH MINH HỌA**

![](images/p025_1.png)

**HƯỚNG DẪN**

Trong mọi thí nghiệm của cuốn sách này, bạn sẽ dùng một loại thiết bị đo nào đó để đo những khía cạnh của điện mà bạn không thể trực tiếp nhìn, cảm nhận, nghe, nếm hay ngửi thấy. Điện – ít nhất là ở lượng nhỏ, an toàn – không thể cảm nhận được bằng cơ thể con người. ”Đôi mắt” cơ bản nhất của bạn trong thế giới điện và điện tử sẽ là một thiết bị gọi là *multimeter*. Multimeter cho biết sự có mặt và đo giá trị của các đại lượng điện như *điện áp*, *dòng điện* và *điện trở*. Trong thí nghiệm này, bạn sẽ làm quen với việc đo điện áp.

Điện áp là thước đo ”lực đẩy” điện sẵn sàng thúc đẩy electron di chuyển qua một conductor. Theo thuật ngữ khoa học, nó là năng lượng riêng trên một đơn vị điện tích, được định nghĩa về mặt toán học là joule trên coulomb. Nó tương tự như *áp suất* trong một hệ chất lỏng: lực đẩy chất lỏng chảy qua đường ống, và được đo bằng đơn vị Volt (V).

Multimeter của bạn hẳn có kèm một số hướng dẫn cơ bản. Hãy đọc kỹ! Nếu multimeter của bạn là loại digital, nó sẽ cần một viên pin nhỏ để hoạt động. Nếu là loại analog, nó không cần pin để đo điện áp.

Một số multimeter digital là loại *autoranging* (tự chọn thang đo). Meter autoranging chỉ có vài vị trí công tắc chọn (núm xoay). Meter chọn thang bằng tay (Manual-ranging) có nhiều vị trí chọn khác nhau cho mỗi đại lượng cơ bản: vài vị trí cho điện áp, vài vị trí cho dòng điện, và vài vị trí cho điện trở. Autoranging thường chỉ có trên những meter digital đắt tiền hơn, và nó so với chọn thang bằng tay giống như hộp số tự động so với hộp số tay trên xe hơi. Một meter autoranging tự động ”sang số” để tìm thang đo tốt nhất nhằm hiển thị đại lượng cụ thể đang được đo.

Đặt công tắc chọn của multimeter về vị trí ”DC volt” có giá trị cao nhất (highest-value) hiện có. Multimeter autoranging có thể chỉ có một vị trí duy nhất cho điện áp DC, khi đó bạn cần đặt công tắc vào đúng vị trí đó. Chạm que đo màu đỏ vào cực dương (+) của một viên pin, và que đo màu đen vào cực âm (-) của cùng viên pin đó. Lúc này meter sẽ cho bạn một chỉ thị nào đó. Đảo ngược cách nối que đo vào pin nếu chỉ thị của meter là âm (trên meter analog, giá trị âm được thể hiện bằng việc kim lệch sang trái thay vì sang phải).

Nếu meter của bạn là loại chọn thang bằng tay (manual-range), và công tắc chọn đã đặt ở vị trí thang cao (high-range), chỉ thị sẽ nhỏ. Chuyển công tắc chọn sang thang điện áp DC thấp hơn kế tiếp và nối lại vào pin. Lúc này chỉ thị sẽ mạnh hơn, thể hiện qua độ lệch lớn hơn của kim meter analog (*needle*), hoặc nhiều chữ số hiển thị hơn trên màn hình meter digital. Để có kết quả tốt nhất, hãy chuyển công tắc chọn về thang thấp nhất (lowest-range) mà không làm meter bị ”vượt thang” (over-range). Một meter analog bị vượt thang (over-ranged) được gọi là bị ”kịch kim” (pegged), vì kim sẽ bị đẩy hết cỡ sang phía bên phải (right-hand) của thang chia, vượt quá giá trị toàn thang (full-range). Một meter digital bị vượt thang (over-ranged) đôi khi hiển thị chữ ”OL”, hoặc một dãy gạch ngang. Chỉ thị này tùy thuộc nhà sản xuất (manufacturer-specific).

Điều gì xảy ra nếu bạn chỉ chạm một que đo của meter vào một đầu của viên pin? Meter phải được nối vào pin như thế nào để cho ra chỉ thị? Điều này cho ta biết gì về cách dùng voltmeter và bản chất của điện áp? Có tồn tại thứ gọi là điện áp ”tại” một điểm duy nhất không?

Hãy nhớ đo nhiều cỡ pin khác nhau, và học cách chọn thang điện áp tốt nhất trên multimeter để có chỉ thị lớn nhất mà không bị vượt thang (over-ranging).

Bây giờ hãy chuyển multimeter về thang điện áp DC thấp nhất hiện có, và chạm các que đo của meter vào các chân (dây dẫn) của diode phát quang (light-emitting) (LED). LED được thiết kế để phát sáng khi được cấp một lượng điện nhỏ, nhưng LED cũng tình cờ *sinh ra* điện áp DC khi được chiếu sáng, phần nào giống một pin mặt trời. Hướng LED về phía một nguồn sáng mạnh trong khi multimeter đang nối với nó, và ghi nhận chỉ thị của meter:

![](images/p027_1.png)

Pin tạo ra điện áp thông qua các phản ứng hóa học. Khi một viên pin ”chết,” nó đã dùng cạn kho ”nhiên liệu” hóa học ban đầu. Tuy nhiên, LED không dựa vào ”nhiên liệu” bên trong để sinh ra điện áp; thay vào đó, nó *chuyển đổi* năng lượng quang thành năng lượng điện. Chừng nào còn có ánh sáng chiếu vào LED, nó sẽ còn tạo ra điện áp.

Một nguồn điện áp khác thông qua chuyển đổi năng lượng là *máy phát điện* (generator). Motor điện nhỏ được nêu trong danh sách ”Linh kiện và vật liệu” hoạt động như một máy phát điện nếu trục của nó được quay bởi một lực cơ học. Nối voltmeter của bạn (chính là multimeter, đặt ở chức năng ”volt”) vào các cực của motor giống như bạn đã nối nó vào các chân của LED, rồi dùng ngón tay xoay trục. Meter sẽ chỉ thị điện áp bằng độ lệch kim (analog) hoặc số hiển thị (digital).

Nếu bạn thấy khó giữ cả hai que đo của meter tiếp xúc với các cực của motor trong khi đồng thời xoay trục bằng ngón tay, bạn có thể dùng các dây ”jumper” có *kẹp cá sấu* như thế này:

![](images/p027_2.png)

Hãy xác định mối quan hệ giữa điện áp và tốc độ trục máy phát? Đảo chiều quay của máy phát và ghi nhận sự thay đổi chỉ thị của meter. Khi đảo chiều quay của trục, bạn thay đổi *cực tính* của điện áp do máy phát tạo ra. Voltmeter cho biết cực tính bằng *chiều* lệch của kim (analog) hoặc *dấu* của chỉ thị số (digital). Khi dây đo đỏ là dương (+) và dây đo đen là âm (-), meter sẽ ghi nhận điện áp theo chiều bình thường. Nếu điện áp đặt vào có cực tính ngược lại (âm ở dây đỏ và dương ở dây đen), meter sẽ chỉ thị ”ngược.”

## 2.2 Sử dụng ohmmeter

**LINH KIỆN VÀ VẬT LIỆU**

- Multimeter, digital hoặc analog
- Các loại resistor khác nhau (Radio Shack catalog # 271-312 là một bộ 500 chiếc (500-piece) các loại)
- Diode chỉnh lưu (1N4001 hoặc tương đương; Radio Shack catalog # 276-1101)
- Photocell Cadmium Sulphide (Radio Shack catalog # 276-1657)
- Breadboard (Radio Shack catalog # 276-174 hoặc tương đương)
- Dây jumper
- Giấy
- Bút chì
- Cốc nước
- Muối ăn

Thí nghiệm này mô tả cách đo điện trở của một số vật. Bạn không cần có *tất cả* những thứ liệt kê ở trên mới học hiệu quả về điện trở. Ngược lại, bạn cũng không cần giới hạn thí nghiệm của mình ở những thứ này. Tuy nhiên, hãy nhớ **không bao giờ** đo điện trở của bất kỳ vật hay mạch nào đang ”có điện”. Nói cách khác, đừng cố đo điện trở của một viên pin hay bất kỳ nguồn điện áp đáng kể nào khác bằng multimeter đặt ở chức năng điện trở (”ohms”). Không tuân theo cảnh báo này nhiều khả năng sẽ làm hỏng meter và thậm chí gây thương tích cho bản thân.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 1: ”Các khái niệm cơ bản về điện (Basic Concepts of Electricity)”<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Xác định và hiểu ”tính liên tục về điện” (electrical continuity)
- Xác định và hiểu ”các điểm chung về điện” (electrically common points)
- Cách đo điện trở
- Đặc điểm của điện trở: tồn tại *giữa hai điểm*
- Chọn thang đo thích hợp của meter
- Độ dẫn điện tương đối của các linh kiện và vật liệu khác nhau

**HÌNH MINH HỌA**

![](images/p030_1.png)

**HƯỚNG DẪN**

Điện trở là thước đo ”ma sát” điện khi electron di chuyển qua một conductor. Nó được đo bằng đơn vị ”Ohm,” đơn vị này được ký hiệu bằng chữ cái Hy Lạp omega viết hoa (Ω).

Đặt multimeter của bạn ở thang điện trở cao nhất hiện có. Chức năng điện trở thường được ký hiệu bằng ký hiệu đơn vị của điện trở: chữ cái Hy Lạp omega (Ω), hoặc đôi khi bằng chữ ”ohms.” Chạm hai que đo của meter vào nhau. Khi đó, meter sẽ ghi nhận điện trở 0 ohm. Nếu bạn dùng meter analog, bạn sẽ thấy kim lệch hết thang (full-scale) khi hai que chạm nhau, và trở về vị trí nghỉ khi hai que tách ra. Thang điện trở trên multimeter analog được in ngược (reverse-printed) so với các thang khác: điện trở bằng không được chỉ ở tận cùng phía bên phải (right-hand) của thang chia, còn điện trở vô cùng được chỉ ở tận cùng phía bên trái (left-hand). Trên multimeter analog cũng phải có một núm hay ”bánh xe” chỉnh nhỏ để hiệu chuẩn nó về ”không” ohm. Chạm hai que đo vào nhau và vặn núm chỉnh này cho đến khi kim chỉ đúng vào số không ở đầu bên phải (right-hand) của thang chia.

Mặc dù multimeter có khả năng cho giá trị định lượng của điện trở đo được, nó cũng hữu ích cho các phép thử *định tính* về *tính liên tục* (continuity): liệu có hay không một kết nối điện liên tục từ điểm này sang điểm khác. Chẳng hạn, bạn có thể thử tính liên tục của một đoạn dây bằng cách nối hai que đo của meter vào hai đầu đối diện của đoạn dây và xem kim có lệch hết thang (full-scale) hay không. Ta sẽ nói gì về một đoạn dây nếu kim của ohmmeter hoàn toàn không nhúc nhích khi các que đo được nối vào hai đầu đối diện?

Multimeter digital đặt ở chế độ ”điện trở” thể hiện sự không liên tục (non-continuity) bằng cách hiển thị một chỉ thị không phải số (non-numerical) nào đó trên màn hình. Một số model hiển thị ”OL” (Open-Loop), số khác hiển thị các gạch ngang.

Hãy dùng meter để xác định tính liên tục giữa các lỗ trên một *breadboard*: một thiết bị dùng để lắp mạch tạm thời, trong đó chân linh kiện được cắm vào các lỗ trên một lưới nhựa, các kẹp lò xo kim loại bên dưới mỗi lỗ nối một số lỗ với những lỗ khác. Hãy dùng những đoạn dây đồng lõi đặc cỡ 22 (22-gauge) ngắn, cắm vào các lỗ của breadboard, để nối meter với các kẹp lò xo này sao cho bạn có thể thử tính liên tục:

![](images/p031_1.png)

![](images/p032_1.png)

Một khái niệm quan trọng trong điện, liên quan chặt chẽ với tính liên tục về điện, là khái niệm các điểm *chung về điện* (electrically common) với nhau. Các điểm chung về điện là những điểm tiếp xúc trên một thiết bị hoặc trong một mạch có điện trở giữa chúng không đáng kể (cực kỳ nhỏ). Như vậy, ta có thể nói rằng các điểm trong một cột của breadboard (thẳng đứng trong các hình minh họa) là *chung về điện* với nhau, vì giữa chúng có *tính liên tục* về điện. Ngược lại, các điểm breadboard trong một hàng (nằm ngang trong các hình minh họa) không chung về điện, vì giữa chúng không có tính liên tục. *Tính liên tục* mô tả những gì nằm giữa các điểm tiếp xúc, còn *tính chung* (commonality) mô tả cách bản thân các điểm đó liên hệ với nhau.

Cũng như tính liên tục, tính chung là một đánh giá định tính, dựa trên sự so sánh tương đối điện trở giữa các điểm khác trong mạch. Đây là một khái niệm quan trọng cần nắm vững, vì có những sự thật nhất định về điện áp liên quan đến các điểm chung về điện rất có giá trị trong phân tích mạch và troubleshooting (dò lỗi), điều đầu tiên là sẽ không bao giờ có điện áp đáng kể bị sụt giữa các điểm chung về điện với nhau.

Hãy chọn một resistor 10,000 ohm (10 kΩ) trong bộ linh kiện của bạn. Giá trị điện trở này được thể hiện bằng một chuỗi vạch màu: Nâu, Đen, Cam, rồi một màu khác thể hiện độ chính xác của resistor, Vàng kim (+/- 5%) hoặc Bạc (+/- 10%). Một số resistor không có màu cho độ chính xác, điều đó đánh dấu chúng là +/- 20%. Các resistor khác dùng năm vạch màu để biểu thị giá trị và độ chính xác, khi đó các màu của một resistor 10 kΩ sẽ là Nâu, Đen, Đen, Đỏ, và màu thứ năm cho độ chính xác.

Nối các que đo của meter qua hai đầu resistor như thế này, và ghi nhận chỉ thị của nó trên thang điện trở:

![](images/p033_1.png)

Nếu kim chỉ rất gần số không, bạn cần chọn một thang điện trở thấp hơn trên meter, giống như bạn đã cần chọn thang điện áp thích hợp khi đọc điện áp của một viên pin.

Nếu bạn dùng multimeter digital, bạn sẽ thấy một con số gần 10 hiển thị trên màn hình, với một ký hiệu ”k” nhỏ ở phía bên phải (right-hand) biểu thị tiền tố metric ”kilo” (nghìn). Một số meter digital là loại chọn thang bằng tay (manually-ranged), và đòi hỏi chọn thang thích hợp giống như meter analog. Nếu meter của bạn như vậy, hãy thử các vị trí công tắc chọn thang khác nhau và xem vị trí nào cho bạn chỉ thị tốt nhất.

Hãy thử đảo ngược cách nối que đo trên resistor. Điều này có làm thay đổi chỉ thị của meter chút nào không? Điều này cho ta biết gì về điện trở của một resistor? Điều gì xảy ra khi bạn chỉ chạm một que đo vào resistor? Điều này cho ta biết gì về bản chất của điện trở, và cách nó được đo? Điều này so sánh thế nào với phép đo điện áp, và điều gì đã xảy ra khi ta thử đo điện áp pin bằng cách chỉ chạm một que đo vào pin?

Khi chạm que đo của meter vào các chân resistor, cố gắng đừng để cả hai đầu que chạm vào ngón tay. Nếu vậy, bạn sẽ đo tổ hợp song song của resistor và chính cơ thể bạn, điều này có xu hướng làm chỉ thị của meter thấp hơn giá trị đúng! Khi đo một resistor 10 kΩ, sai số này sẽ rất nhỏ, nhưng nó có thể nghiêm trọng hơn khi đo các giá trị resistor khác.

Bạn có thể đo điện trở của chính cơ thể mình một cách an toàn bằng cách dùng ngón tay của một bàn tay giữ một đầu que đo, và ngón tay của bàn tay kia giữ đầu que đo còn lại. **Lưu ý:** hãy rất cẩn thận với các que đo, vì chúng thường được vót nhọn như mũi kim (needle-point). Hãy cầm các que đo dọc theo thân que, đừng cầm ngay ở mũi nhọn! Bạn có thể phải chỉnh lại thang đo của meter sau khi đo resistor 10 kΩ, vì điện trở cơ thể bạn đo từ tay sang tay (hand-to-hand) thường lớn hơn 10,000 ohm. Hãy thử làm ướt ngón tay bằng nước và đo lại (re-measuring) điện trở bằng meter. Điều này ảnh hưởng thế nào đến chỉ thị? Hãy thử làm ướt ngón tay bằng nước *muối* pha từ cốc nước và muối ăn, và đo lại (re-measuring) điện trở. Điều này ảnh hưởng thế nào đến điện trở cơ thể bạn như meter đo được?

Điện trở là thước đo sự ma sát đối với dòng electron chạy qua một vật. Điện trở giữa hai điểm càng nhỏ thì electron càng dễ di chuyển (chảy) giữa hai điểm đó. Biết rằng điện giật là do một dòng electron lớn chạy qua cơ thể người, và điện trở cơ thể tăng lên đóng vai trò bảo vệ bằng cách làm electron khó chạy qua ta hơn, ta có thể rút ra điều gì về an toàn điện từ các số đo điện trở có được khi ngón tay ướt? Nước làm tăng hay giảm nguy cơ điện giật đối với con người?

Hãy đo điện trở của một diode chỉnh lưu bằng meter analog. Thử đảo ngược cách nối que đo vào diode và đo lại (re-measure) điện trở. Điều gì khiến bạn thấy đáng chú ý ở diode, nhất là khi so sánh với resistor?

Lấy một tờ giấy và dùng bút chì (không phải bút mực!) vẽ một vệt đen thật đậm lên đó. Đo điện trở trên vệt đen bằng meter, đặt các đầu que đo ở hai đầu của vệt như thế này:

![](images/p034_1.png)

Di chuyển các đầu que đo lại gần nhau hơn trên vệt đen và ghi nhận sự thay đổi giá trị điện trở. Nó tăng hay giảm khi khoảng cách giữa hai que giảm? Nếu kết quả không nhất quán, bạn cần vẽ lại vệt bằng nhiều nét bút chì đậm hơn, sao cho mật độ của nó đồng đều. Điều này dạy bạn gì về điện trở theo chiều dài của một vật liệu dẫn điện?

Nối meter của bạn vào các chân của một photocell cadmium sulphide (cadmium-sulphide) (CdS) và đo sự thay đổi điện trở do các mức chiếu sáng khác nhau gây ra. Cũng như với diode phát quang (light-emitting) (LED) ở thí nghiệm voltmeter, bạn có thể muốn dùng dây jumper kẹp cá sấu (alligator-clip) để nối với linh kiện, để hai tay rảnh mà đưa photocell về phía nguồn sáng và/hoặc đổi thang đo của meter:

![](images/p035_1.png)

Hãy thử nghiệm đo điện trở của nhiều loại vật liệu khác nhau, chỉ cần nhớ đừng thử đo bất cứ thứ gì sinh ra điện áp đáng kể, như một viên pin. Gợi ý các vật liệu để đo là: vải, nhựa, gỗ, kim loại, nước sạch, nước bẩn, nước muối, thủy tinh, kim cương (trên một chiếc nhẫn kim cương hay món trang sức khác), giấy, cao su và dầu.

## 2.3 Một mạch rất đơn giản

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6-volt
- Bóng đèn sợi đốt 6-volt
- Dây jumper
- Breadboard
- Terminal strip (thanh đấu dây)

Từ thí nghiệm này trở đi, multimeter được coi là cần thiết và sẽ không được đưa vào danh sách linh kiện và vật liệu cần có. Trong mọi hình minh họa tiếp theo, một multimeter digital sẽ được vẽ thay cho meter analog trừ khi có lý do cụ thể nào đó để dùng meter analog. Bạn được khuyến khích dùng *cả hai* loại meter để làm quen với cách vận hành của từng loại trong các thí nghiệm này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 1: ”Các khái niệm cơ bản về điện (Basic Concepts of Electricity)”

**MỤC TIÊU HỌC TẬP**

- Cấu hình thiết yếu cần có để tạo thành một mạch
- Các điện áp sụt bình thường trong một mạch đang hoạt động
- Tầm quan trọng của tính liên tục đối với một mạch
- Định nghĩa thực dụng về mạch ”hở” và mạch ”ngắn”
- Cách dùng breadboard
- Cách dùng terminal strip

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p036_1.png)

**HÌNH MINH HỌA**

![](images/p037_1.png)

**HƯỚNG DẪN**

Đây là mạch hoàn chỉnh đơn giản nhất trong bộ sưu tập thí nghiệm này: một viên pin và một bóng đèn sợi đốt. Nối bóng đèn vào pin như trong hình minh họa, và bóng đèn sẽ sáng, giả sử pin và bóng đèn đều ở tình trạng tốt và chúng phù hợp với nhau về điện áp.

Nếu có một chỗ ”đứt” (mất liên tục) ở bất kỳ đâu trong mạch, bóng đèn sẽ không sáng. Chỗ đứt đó xảy ra ở đâu *không* quan trọng! Nhiều học viên cho rằng vì electron rời cực âm (-) của pin và đi tiếp qua mạch về cực dương (+), nên dây nối cực âm của pin với bóng đèn quan trọng đối với hoạt động của mạch hơn so với dây còn lại vốn tạo đường trở về cho electron quay lại pin. Điều này không đúng!

![](images/p037_2.png)

![](images/p038_1.png)

Dùng multimeter đặt ở thang ”DC volt” thích hợp, hãy đo điện áp trên pin, trên bóng đèn và trên từng dây jumper. Hãy làm quen với các điện áp bình thường trong một mạch đang hoạt động.

Bây giờ, hãy ”ngắt” mạch tại một điểm và đo lại (re-measure) điện áp giữa cùng các cặp điểm đó, đồng thời đo thêm điện áp trên chỗ ngắt như thế này:

![](images/p039_1.png)

Những điện áp nào đo được vẫn như trước? Những điện áp nào khác đi kể từ khi tạo ra chỗ ngắt? Có bao nhiêu điện áp xuất hiện, hay bị *sụt* trên chỗ ngắt? *Cực tính* của điện áp sụt trên chỗ ngắt là gì, theo chỉ thị của meter?

Nối lại (Re-connect) dây jumper vào bóng đèn, và ngắt mạch ở chỗ khác. Đo lại mọi điện áp ”sụt”, để làm quen với các điện áp của một mạch ”hở”.

Hãy lắp cùng mạch đó trên breadboard, chú ý cắm bóng đèn và dây vào breadboard sao cho tính liên tục được duy trì. Ví dụ được trình bày ở đây chỉ là như vậy: một ví dụ, không phải cách *duy nhất* để lắp một mạch trên breadboard:

![](images/p040_1.png)

Hãy thử các cấu hình khác nhau trên breadboard, cắm bóng đèn vào các lỗ khác nhau. Nếu bạn gặp tình huống bóng đèn không chịu sáng và các dây nối đang nóng lên, nhiều khả năng bạn đang gặp tình huống gọi là *ngắn mạch* (short circuit), trong đó một đường có điện trở thấp hơn (lower-resistance) bóng đèn làm dòng điện đi vòng qua bóng đèn, ngăn không cho đủ điện áp sụt trên bóng đèn để làm nó sáng. Đây là một ví dụ về ngắn mạch tạo ra trên breadboard:

![](images/p041_1.png)

Đây là một ví dụ về ngắn mạch *vô tình* thuộc loại mà các học viên chưa quen dùng breadboard hay mắc phải:

![](images/p041_2.png)

Ở đây không có dây ”nối tắt” nào trên breadboard, nhưng *vẫn* có ngắn mạch, và bóng đèn không chịu sáng. Dựa vào hiểu biết của bạn về các kết nối lỗ trên breadboard, bạn có xác định được chỗ ”ngắn” nằm ở đâu trong mạch này không?

Nói chung nên tránh ngắn mạch, vì chúng gây ra tốc độ dòng electron rất cao, làm dây nóng lên và làm cạn nguồn pin. Nếu nguồn đủ mạnh, ngắn mạch có thể sinh ra nhiệt ở mức gây nổ, làm hỏng thiết bị và gây nguy hiểm cho những người ở gần. Đây là điều xảy ra khi một cành cây ”làm ngắn mạch” qua các dây của đường dây điện: cành cây – vốn là gỗ ướt – đóng vai trò một đường có điện trở thấp (low-resistance) đối với dòng điện, gây ra nhiệt và tia lửa.

Bạn cũng có thể lắp mạch pin/bóng đèn trên terminal strip: một thanh vật liệu cách điện có các thanh kim loại và vít để gắn dây và chân linh kiện vào. Đây là một ví dụ về cách mạch này có thể được lắp trên terminal strip:

![](images/p042_1.png)

## 2.4 Sử dụng ammeter

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6-volt
- Bóng đèn sợi đốt 6-volt

Các linh kiện lắp mạch cơ bản như breadboard, terminal strip và dây jumper cũng được coi là có sẵn từ đây trở đi, chỉ để lại những linh kiện và vật liệu riêng của từng dự án được liệt kê trong mục ”Linh kiện và vật liệu.”

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 1: ”Các khái niệm cơ bản về điện (Basic Concepts of Electricity)”<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Cách đo dòng điện bằng multimeter
- Cách kiểm tra cầu chì bên trong multimeter
- Chọn thang đo thích hợp của meter

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p043_1.png)

**HÌNH MINH HỌA**

![](images/p044_1.png)

**HƯỚNG DẪN**

Dòng điện là thước đo tốc độ ”chảy” của electron trong một mạch. Nó được đo bằng đơn vị Ampere, gọi đơn giản là ”Amp,” (A).

Cách phổ biến nhất để đo dòng điện trong một mạch là ngắt hở mạch và chèn một ”ammeter” *nối tiếp* (in-line) với mạch sao cho mọi electron chạy qua mạch cũng phải đi qua meter. Vì đo dòng điện theo cách này đòi hỏi meter phải trở thành một phần của mạch, đây là loại phép đo khó thực hiện hơn so với đo điện áp hay điện trở.

Một số meter digital, như chiếc trong hình minh họa, có một jack riêng để cắm phích dây đo màu đỏ khi đo dòng điện. Các meter khác, như hầu hết các meter analog rẻ tiền, dùng chung các jack cho việc đo điện áp, điện trở và dòng điện. Hãy tra sổ tay hướng dẫn của model meter cụ thể mà bạn có để biết chi tiết về cách đo dòng điện.

Khi một ammeter được đặt nối tiếp với một mạch, lý tưởng là nó không làm sụt điện áp khi dòng điện đi qua nó. Nói cách khác, nó hoạt động rất giống một đoạn dây, với điện trở rất nhỏ từ que đo này sang que đo kia. Do đó, một ammeter sẽ hoạt động như một ngắn mạch nếu được đặt song song với (qua hai cực của) một nguồn điện áp đáng kể. Nếu làm vậy, sẽ có một xung dòng điện tăng vọt, có thể làm hỏng meter:

![](images/p045_1.png)

Ammeter nói chung được bảo vệ khỏi dòng điện quá lớn bằng một *cầu chì* nhỏ đặt bên trong vỏ meter. Nếu ammeter vô tình được nối qua một nguồn điện áp đáng kể, xung dòng điện tăng vọt sẽ làm ”đứt” cầu chì và khiến meter không thể đo dòng điện cho đến khi cầu chì được thay. **Hãy hết sức cẩn thận để tránh tình huống này!**

Bạn có thể kiểm tra tình trạng cầu chì của multimeter bằng cách chuyển nó sang chế độ điện trở và đo tính liên tục qua các dây đo (và qua cầu chì). Trên meter dùng cùng các jack dây đo cho cả việc đo điện trở và dòng điện, chỉ cần để nguyên phích dây đo ở vị trí cũ và chạm hai que đo vào nhau. Trên meter dùng các jack khác nhau, đây là cách cắm phích dây đo để kiểm tra cầu chì:

![](images/p046_1.png)

Hãy lắp mạch một pin, một bóng đèn (one-battery, one-lamp) dùng dây jumper để nối pin với bóng đèn, và xác nhận bóng đèn sáng trước khi nối meter nối tiếp với nó. Sau đó, ngắt hở mạch tại một điểm bất kỳ và nối các que đo của meter vào hai điểm của chỗ ngắt để đo dòng điện. Như thường lệ, nếu meter của bạn là loại chọn thang bằng tay (manually-ranged), hãy bắt đầu bằng cách chọn thang dòng điện cao nhất, rồi chuyển công tắc chọn về các vị trí thang thấp hơn cho đến khi có được chỉ thị mạnh nhất trên màn hình meter mà không làm nó vượt thang (over-ranging). Nếu chỉ thị của meter bị ”ngược,” (kim analog lệch trái, hoặc số đọc âm trên màn hình digital), hãy đảo cách nối que đo và thử lại. Khi ammeter chỉ một số đọc bình thường (không ”ngược”), electron đang đi vào dây đo đen và đi ra ở dây đỏ. Đây là cách bạn xác định chiều dòng điện bằng meter.

Với một pin 6-volt và một bóng đèn nhỏ, dòng điện của mạch sẽ nằm trong khoảng *phần nghìn* ampe, hay *milliamp*. Meter digital thường hiển thị một chữ ”m” nhỏ ở phía bên phải (right-hand) màn hình để biểu thị tiền tố metric này.

Hãy thử ngắt mạch tại một điểm khác và chèn meter vào đó. Bạn nhận thấy gì về lượng dòng điện đo được? Theo bạn tại sao lại như vậy?

Hãy lắp lại (Re-construct) mạch trên breadboard như thế này:

![](images/p047_1.png)

Học viên thường bối rối khi nối ammeter vào một mạch trên breadboard. Làm sao nối meter để chặn được toàn bộ dòng điện của mạch mà không tạo ra ngắn mạch? Một phương pháp dễ, bảo đảm thành công là như sau:

- Xác định dây hoặc chân linh kiện mà bạn muốn đo dòng điện đi qua.
- Rút dây hoặc chân đó ra khỏi lỗ breadboard. Để nó treo lơ lửng (mid-air).
- Cắm một đoạn dây dự phòng vào cái lỗ mà bạn vừa rút dây hoặc chân kia ra. Để đầu còn lại của dây này treo lơ lửng (mid-air).
- Nối ammeter giữa hai đầu dây chưa được nối (hai đầu đang treo lơ lửng (mid-air)). Giờ đây bạn *chắc chắn* đang đo dòng điện qua đúng dây hoặc chân đã xác định ban đầu.

![](images/p048_1.png)

Một lần nữa, hãy đo dòng điện qua các dây khác nhau trong mạch này, theo đúng quy trình nối đã nêu ở trên. Bạn nhận thấy gì về các phép đo dòng điện này? Kết quả ở mạch trên breadboard phải giống với kết quả ở mạch lắp tự do (free-form) (không có breadboard).

Lắp cùng mạch đó trên terminal strip cũng sẽ cho kết quả tương tự:

![](images/p049_1.png)

Con số dòng điện 24.70 milliamp (24.70 mA) trong các hình minh họa là một giá trị tùy ý, hợp lý đối với một bóng đèn sợi đốt nhỏ. Nếu dòng điện trong mạch của bạn có giá trị khác thì cũng không sao, miễn là bóng đèn vẫn hoạt động khi meter được nối vào. Nếu bóng đèn không chịu sáng khi meter được nối vào mạch, và meter ghi nhận một số đọc lớn hơn nhiều, nhiều khả năng bạn đang có tình trạng ngắn mạch (short-circuit) qua meter. Nếu bóng đèn không chịu sáng khi meter được nối trong mạch, và meter ghi nhận dòng điện bằng không, nhiều khả năng bạn đã làm đứt cầu chì bên trong meter. Hãy kiểm tra tình trạng cầu chì của meter như đã mô tả trước đây trong mục này và thay cầu chì nếu cần.

## 2.5 Định luật Ohm

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính bỏ túi (hoặc bút chì và giấy để làm tính)
- Pin 6-volt
- Bộ resistor các loại có giá trị trong khoảng từ 1 KΩ đến 100 kΩ

Tôi cố ý giới hạn giá trị điện trở trong khoảng từ 1 kΩ đến 100 kΩ để có được số đọc điện áp và dòng điện chính xác với meter của bạn. Với giá trị điện trở rất thấp, điện trở trong của ammeter ảnh hưởng đáng kể đến độ chính xác của phép đo. Giá trị điện trở rất cao có thể gây vấn đề cho phép đo điện áp, vì điện trở trong của voltmeter làm thay đổi đáng kể điện trở của mạch khi nó được nối song song với một resistor giá trị cao (high-value).

Ở các giá trị điện trở được khuyến nghị, vẫn sẽ có một lượng nhỏ sai số đo do ”tác động” của meter, nhưng không đủ để gây ra sự sai lệch nghiêm trọng so với các giá trị tính toán.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 2: ”Định luật Ohm (Ohm’s Law)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ammeter
- Cách dùng ohmmeter
- Áp dụng Định luật Ohm

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p050_1.png)

**HÌNH MINH HỌA**

![](images/p051_1.png)

**HƯỚNG DẪN**

Hãy chọn một resistor trong bộ linh kiện, và đo điện trở của nó bằng multimeter đặt ở thang điện trở thích hợp. Nhớ đừng cầm vào các chân resistor khi đo điện trở, nếu không điện trở cơ thể từ tay sang tay (hand-to-hand) của bạn sẽ ảnh hưởng đến phép đo! Ghi lại giá trị điện trở này để dùng về sau.

Hãy lắp một mạch một pin, một resistor (one-battery, one-resistor). Hình minh họa vẽ một terminal strip, nhưng bất kỳ hình thức lắp mạch nào cũng được. Đặt multimeter ở thang điện áp thích hợp và đo điện áp trên resistor khi nó đang được pin cấp điện. Ghi lại giá trị điện áp này cùng với giá trị điện trở đã đo trước đó.

Đặt multimeter ở thang dòng điện cao nhất hiện có. Ngắt mạch và nối ammeter vào chỗ ngắt đó, để nó trở thành một phần của mạch, nối tiếp với pin và resistor. Chọn thang dòng điện tốt nhất: thang nào cho chỉ thị mạnh nhất trên meter mà không làm meter vượt thang (over-ranging). Tất nhiên, nếu multimeter của bạn là loại autoranging, bạn không cần bận tâm chọn thang. Ghi lại giá trị dòng điện này cùng với các giá trị điện trở và điện áp đã ghi trước đó.

Lấy các số đo điện áp và điện trở, hãy dùng phương trình Định luật Ohm để tính dòng điện của mạch. So sánh con số tính được này với số đo dòng điện của mạch:

![](images/p052_1.png)

Lấy các số đo điện áp và dòng điện, hãy dùng phương trình Định luật Ohm để tính điện trở của mạch. So sánh con số tính được này với số đo điện trở của mạch:

![](images/p052_2.png)

Cuối cùng, lấy các số đo điện trở và dòng điện, hãy dùng phương trình Định luật Ohm để tính điện áp của mạch. So sánh con số tính được này với số đo điện áp của mạch:

![](images/p052_3.png)

Mọi con số đo được và mọi con số tính được phải khớp sát nhau. Mọi sai khác về các đại lượng điện áp, dòng điện hay điện trở tương ứng nhiều khả năng là do meter không chính xác. Những sai khác này phải khá nhỏ, không quá vài phần trăm. Tất nhiên, có những meter chính xác hơn những meter khác!

Hãy thay các resistor khác vào mạch và đo lại (re-take) tất cả các giá trị điện trở, điện áp và dòng điện. Tính lại (Re-calculate) các con số này và kiểm tra xem chúng có khớp với dữ liệu thí nghiệm (các đại lượng đo được) không. Cũng hãy chú ý mối quan hệ toán học đơn giản giữa sự thay đổi giá trị resistor và sự thay đổi dòng điện của mạch. Điện áp phải giữ gần như không đổi với bất kỳ cỡ resistor nào được chèn vào mạch, vì bản chất của pin là duy trì điện áp ở một mức không đổi.

## 2.6 Điện trở phi tuyến

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính bỏ túi (hoặc bút chì và giấy để làm tính)
- Pin 6-volt
- Bóng đèn sợi đốt điện áp thấp (Low-voltage) (Radio Shack catalog # 272-1130 hoặc tương đương)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 2: ”Định luật Ohm (Ohm’s Law)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ammeter
- Cách dùng ohmmeter
- Áp dụng Định luật Ohm
- Nhận ra rằng một số điện trở không ổn định!
- Phương pháp khoa học

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p053_1.png)

**HÌNH MINH HỌA**

![](images/p054_1.png)

**HƯỚNG DẪN**

Hãy đo điện trở của bóng đèn bằng multimeter. Con số điện trở này là do ”sợi tóc” kim loại mảnh bên trong bóng đèn. Nó có điện trở lớn hơn đáng kể so với một dây jumper, nhưng nhỏ hơn bất kỳ resistor nào ở thí nghiệm trước. Ghi lại giá trị điện trở này để dùng về sau.

Hãy lắp một mạch một pin, một bóng đèn (one-battery, one-lamp). Đặt multimeter ở thang điện áp thích hợp và đo điện áp trên bóng đèn khi nó đang được cấp điện (đang sáng). Ghi lại giá trị điện áp này cùng với giá trị điện trở đã đo trước đó.

Đặt multimeter ở thang dòng điện cao nhất hiện có. Ngắt mạch và nối ammeter vào chỗ ngắt đó, để nó trở thành một phần của mạch, nối tiếp với pin và bóng đèn. Chọn thang dòng điện tốt nhất: thang nào cho chỉ thị mạnh nhất trên meter mà không làm meter vượt thang (over-ranging). Tất nhiên, nếu multimeter của bạn là loại autoranging, bạn không cần bận tâm chọn thang. Ghi lại giá trị dòng điện này cùng với các giá trị điện trở và điện áp đã ghi trước đó.

Lấy các số đo điện áp và điện trở, hãy dùng phương trình Định luật Ohm để tính dòng điện của mạch. So sánh con số tính được này với số đo dòng điện của mạch:

![](images/p055_1.png)

Điều bạn sẽ thấy là một sự khác biệt rõ rệt giữa dòng điện đo được và dòng điện tính được: con số tính được lớn hơn *nhiều*. Tại sao lại như vậy?

Để mọi chuyện thú vị hơn, hãy thử đo lại điện trở của bóng đèn, lần này dùng một model meter khác. Bạn sẽ cần tháo bóng đèn ra khỏi mạch pin để lấy được số đọc điện trở, vì các điện áp bên ngoài meter gây nhiễu cho phép đo điện trở. Đây là một quy tắc chung cần ghi nhớ: chỉ đo điện trở trên linh kiện *không được cấp điện*!

Khi dùng một ohmmeter khác, bóng đèn nhiều khả năng sẽ cho một giá trị điện trở khác. Thường thì meter analog cho số đọc điện trở bóng đèn cao hơn meter digital.

Hành vi này rất khác với hành vi của các resistor ở thí nghiệm trước. Tại sao? (Những) yếu tố nào có thể ảnh hưởng đến điện trở của sợi tóc bóng đèn, và những yếu tố đó có thể khác nhau ra sao giữa điều kiện sáng và không sáng, hoặc giữa các phép đo điện trở bằng những loại meter khác nhau?

Vấn đề này là một trường hợp thử tốt cho việc áp dụng phương pháp khoa học. Một khi đã nghĩ ra một lý do khả dĩ khiến điện trở của bóng đèn thay đổi giữa điều kiện sáng và không sáng, hãy thử tái tạo nguyên nhân đó bằng một cách khác. Ví dụ, nếu bạn cho rằng điện trở bóng đèn có thể thay đổi khi nó được chiếu sáng (bởi chính ánh sáng của nó, khi đang sáng), và điều này giải thích sự khác biệt giữa dòng điện đo được và dòng điện tính được của mạch, hãy thử chiếu một nguồn sáng bên ngoài vào bóng đèn trong khi đo điện trở của nó. Nếu bạn đo được sự thay đổi điện trở đáng kể do bị chiếu sáng, thì giả thuyết của bạn có một số bằng chứng ủng hộ. Nếu không, giả thuyết của bạn đã bị bác bỏ, và phải có một nguyên nhân khác gây ra sự thay đổi dòng điện của mạch.

## 2.7 Công suất tiêu tán

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính bỏ túi (hoặc bút chì và giấy để làm tính)
- Pin 6 volt
- Hai resistor 1/4 watt: 10 Ω và 330 Ω.
- Nhiệt kế nhỏ

Giá trị resistor không cần chính xác tuyệt đối, nhưng phải nằm trong khoảng năm phần trăm so với các giá trị đã nêu (+/- 0.5 Ω với resistor 10 Ω; +/- 16.5 Ω với resistor 330 Ω). Mã màu của các resistor 10 Ω và 330 Ω dung sai 5% như sau: Nâu, Đen, Đen, Vàng kim (10, +/- 5%), và Cam, Cam, Nâu, Vàng kim (330, +/- 5%).

Không dùng pin cỡ nào khác ngoài 6 volt cho thí nghiệm này.

Nhiệt kế nên càng nhỏ càng tốt, để dễ phát hiện nhanh nhiệt do resistor sinh ra. Tôi khuyên dùng nhiệt kế y tế, loại dùng để đo thân nhiệt.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 2: ”Định luật Ohm (Ohm’s Law)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ammeter
- Cách dùng ohmmeter
- Áp dụng Định luật Joule
- Tầm quan trọng của công suất định mức của linh kiện
- Ý nghĩa của các điểm chung về điện

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p056_1.png)

**HÌNH MINH HỌA**

![](images/p057_1.png)

**HƯỚNG DẪN**

Đo điện trở của từng resistor bằng ohmmeter, ghi lại các giá trị chính xác lên một tờ giấy để tham khảo về sau.

Nối resistor 330 Ω vào pin 6 volt bằng một cặp dây jumper như trong hình minh họa. Nối các dây jumper vào chân resistor *trước* khi nối các đầu còn lại vào pin. Điều này bảo đảm ngón tay bạn không chạm vào resistor khi có điện từ pin.

Có thể bạn đang thắc mắc vì sao tôi khuyên không để cơ thể tiếp xúc với resistor đang có điện. Đó là vì nó sẽ nóng lên khi được pin cấp điện. Bạn sẽ dùng nhiệt kế để đo nhiệt độ của từng resistor khi có điện.

Khi resistor 330 Ω đã được nối vào pin, hãy đo điện áp bằng voltmeter. Khi đo điện áp, có nhiều hơn một cách để có số đọc đúng. Điện áp có thể được đo trực tiếp trên pin, hoặc trực tiếp trên resistor. Trong mạch này, điện áp pin bằng điện áp resistor, vì hai linh kiện đó có chung một tập các điểm chung về điện: một đầu resistor được nối trực tiếp với một cực của pin, và đầu kia của resistor được nối trực tiếp với cực kia của pin.

![](images/p058_1.png)

Mọi điểm tiếp xúc dọc theo dây phía trên trong hình minh họa (tô màu đỏ) đều chung về điện với nhau. Mọi điểm tiếp xúc dọc theo dây phía dưới (tô màu đen) cũng chung về điện với nhau như vậy. Điện áp đo giữa một điểm bất kỳ trên dây phía trên và một điểm bất kỳ trên dây phía dưới phải như nhau. Tuy nhiên, điện áp đo *giữa hai điểm chung bất kỳ* phải bằng không.

Dùng ammeter, hãy đo dòng điện qua mạch. Một lần nữa, không có cách ”đúng” duy nhất để đo dòng điện, miễn là ammeter được đặt *trong đường chảy (flow-path)* của electron qua resistor chứ không phải qua một nguồn điện áp. Để làm vậy, hãy tạo một chỗ ngắt trong mạch, và đặt ammeter *trong* chỗ ngắt đó: nối hai que đo vào hai đầu dây hoặc chân linh kiện bị hở do chỗ ngắt. Một phương án khả thi được trình bày trong hình minh họa sau:

![](images/p059_1.png)

Giờ bạn đã đo và ghi lại điện trở của resistor, điện áp của mạch và dòng điện của mạch, bạn đã sẵn sàng tính *công suất* tiêu tán. Trong khi điện áp là thước đo ”lực đẩy” điện thúc đẩy electron di chuyển qua mạch, và dòng điện là thước đo tốc độ dòng electron, thì công suất là thước đo *tốc độ thực hiện công* (work-rate): công đang được thực hiện trong mạch nhanh đến mức nào. Cần một lượng công nhất định để đẩy electron qua một điện trở, và công suất là sự mô tả công đó đang diễn ra *nhanh* đến đâu. Trong các phương trình toán học, công suất được ký hiệu bằng chữ ”P” và đo bằng đơn vị Watt (W).

Công suất có thể được tính bằng một trong ba phương trình – gọi chung là Định luật Joule – khi biết hai trong ba đại lượng điện áp, dòng điện và điện trở:

![](images/p059_2.png)

Hãy thử tính công suất trong mạch này, dùng ba giá trị đo được của điện áp, dòng điện và điện trở. Dù bạn tính theo cách nào, con số công suất tiêu tán cũng phải xấp xỉ như nhau. Giả sử pin có 6.000 volt và resistor đúng 330 Ω, công suất tiêu tán sẽ là 0.1090909 watt, hay 109.0909 milli-watt (milli-watts) (mW), nếu dùng tiền tố metric. Vì resistor có công suất định mức 1/4 watt (0.25 watt, hay 250 mW), nó thừa sức chịu được mức công suất tiêu tán này. Vì mức công suất thực tế gần bằng một nửa công suất định mức, resistor sẽ ấm lên thấy rõ nhưng không bị *quá* nhiệt. Chạm đầu nhiệt kế vào giữa resistor và xem nó ấm đến mức nào.

Công suất định mức của bất kỳ linh kiện điện nào không cho ta biết nó *sẽ* tiêu tán bao nhiêu công suất, mà chỉ cho biết nó *có thể* tiêu tán bao nhiêu công suất mà không bị hư hại. Nếu lượng công suất tiêu tán thực tế vượt quá công suất định mức của một linh kiện, linh kiện đó sẽ tăng nhiệt độ đến mức hư hại.

Để minh họa, hãy tháo resistor 330 Ω và thay bằng resistor 10 Ω. Một lần nữa, tránh chạm vào resistor khi mạch đã khép kín, vì nó sẽ nóng lên rất nhanh. Cách an toàn nhất để làm việc này là tháo một dây jumper khỏi một cực pin, rồi tháo resistor 330 Ω khỏi hai kẹp cá sấu, rồi nối resistor 10 Ω giữa hai kẹp, và cuối cùng nối lại dây jumper vào cực pin.

**Thận trọng: giữ resistor 10 Ω tránh xa mọi vật liệu dễ cháy khi nó đang được pin cấp điện!**

Bạn có thể không có đủ thời gian để đo điện áp và dòng điện trước khi resistor bắt đầu bốc khói. Ngay khi có dấu hiệu bất ổn đầu tiên, hãy tháo một trong các dây jumper khỏi một cực pin để ngắt dòng điện của mạch, và để resistor nguội đi một lát. Trong khi nguồn vẫn đang ngắt, đo điện trở của resistor bằng ohmmeter và ghi nhận mọi sai lệch đáng kể so với giá trị ban đầu của nó. Nếu resistor vẫn đo được trong khoảng +/- 5% so với giá trị ghi trên nó (từ 9.5 đến 10.5 Ω), hãy nối lại (re-connect) dây jumper và để nó bốc khói thêm một chút.

Bạn nhận thấy xu hướng gì ở giá trị của resistor khi nó bị hư hại ngày càng nhiều do quá công suất? Resistor thường hỏng theo kiểu có điện trở lớn hơn bình thường (greater-than-normal) khi bị quá nhiệt. Đây thường là một kiểu hỏng tự bảo vệ (self-protective), vì điện trở tăng lên dẫn đến dòng điện nhỏ hơn và (nói chung) công suất tiêu tán nhỏ hơn, làm nó nguội lại. Tuy nhiên, giá trị điện trở bình thường của resistor sẽ không trở lại nếu nó đã bị hư hại đủ nặng.

Thực hiện lại vài phép tính Định luật Joule cho công suất của resistor, ta thấy một resistor 10 Ω nối vào pin 6 volt tiêu tán khoảng 3.6 watt công suất, khoảng 14.4 *lần* công suất tiêu tán định mức của nó. Chẳng trách nó bốc khói nhanh như vậy sau khi nối vào pin!

## 2.8 Mạch có công tắc

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6-volt
- Bóng đèn sợi đốt điện áp thấp (Low-voltage) (Radio Shack catalog # 272-1130 hoặc tương đương)
- Những đoạn dây dài, cỡ 22 (22-gauge) hoặc lớn hơn
- Công tắc đèn gia dụng (loại này có sẵn ở mọi cửa hàng kim khí)

Công tắc đèn gia dụng là món hời cho người học điện cơ bản. Chúng có sẵn, rất rẻ, và gần như không thể bị hỏng bởi nguồn pin. Đừng mua công tắc ”dimmer” (chỉnh độ sáng), chỉ cần loại công tắc ”gạt” bật-tắt (on-off) đơn giản dùng để điều khiển đèn gắn tường (wall-mounted) thông thường trong nhà.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 1: ”Các khái niệm cơ bản về điện (Basic Concepts of Electricity)”

**MỤC TIÊU HỌC TẬP**

- Hành vi của công tắc
- Dùng ohmmeter để kiểm tra hoạt động của công tắc

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p061_1.png)

**HÌNH MINH HỌA**

![](images/p062_1.png)

**HƯỚNG DẪN**

Hãy lắp một mạch một pin, một công tắc, một bóng đèn (one-battery, one-switch, one-lamp) như trong sơ đồ nguyên lý và trong hình minh họa. Mạch này ấn tượng nhất khi các dây *dài*, vì nó cho thấy công tắc có thể điều khiển dòng điện của mạch bất kể mạch lớn đến đâu về mặt vật lý.

Hãy đo điện áp trên pin, trên công tắc (đo từ cọc vít này sang cọc vít kia bằng voltmeter), và trên bóng đèn với công tắc ở cả hai vị trí. Khi công tắc được tắt, nó được gọi là *hở* (open), và bóng đèn sẽ tắt y như khi một sợi dây bị rút lỏng khỏi một cực. Như trước, bất kỳ chỗ ngắt nào trong mạch *ở bất kỳ vị trí nào* đều khiến bóng đèn lập tức mất điện (de-energize) (tối đi).

## 2.9 Điện từ học

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6-volt
- La bàn
- Nam châm vĩnh cửu nhỏ
- Cuộn dây điện từ (magnet wire) cỡ 28 (28-gauge)
- Bu lông lớn, đinh, hoặc thanh thép
- Băng keo điện

*Magnet wire* (dây điện từ) là tên gọi dây đồng cỡ mảnh (thin-gauge) có lớp cách điện bằng men thay vì cách điện bằng cao su hay nhựa. Kích thước nhỏ và lớp cách điện rất mỏng của nó cho phép quấn được nhiều ”vòng” trong một cuộn dây gọn. Bạn sẽ cần đủ dây điện từ để quấn hàng trăm vòng quanh bu lông, đinh hoặc lõi thép hình thanh (rod-shaped) khác.

Hãy nhớ chọn bu lông, đinh hoặc thanh có *từ tính*. Chẳng hạn, thép không gỉ là loại không từ tính (non-magnetic) và sẽ không dùng được cho mục đích làm cuộn nam châm điện! Vật liệu lý tưởng cho thí nghiệm này là *sắt non*, nhưng bất kỳ loại thép thông dụng nào cũng đủ dùng.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 14: ”Từ học và điện từ học (Magnetism and Electromagnetism)”

**MỤC TIÊU HỌC TẬP**

- Áp dụng quy tắc bàn tay trái (left-hand)
- Chế tạo nam châm điện

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p063_1.png)

**HÌNH MINH HỌA**

![](images/p064_1.png)

**HƯỚNG DẪN**

Quấn một lớp băng keo điện quanh thanh thép (hoặc bu lông, hoặc đinh) để bảo vệ dây khỏi bị trầy xước. Tiếp tục quấn vài trăm vòng dây quanh thanh thép, làm cho cuộn dây đều nhất có thể. Dây chồng lên nhau cũng được, và quấn theo kiểu ống câu cá quấn dây câu quanh cuộn cũng được. Quy tắc duy nhất bạn *phải* tuân theo là mọi vòng dây phải được quấn quanh thanh theo cùng một chiều (không đảo từ chiều kim đồng hồ sang ngược chiều kim đồng hồ (counter-clockwise)!). Tôi thấy rằng một máy khoan bàn là dụng cụ tuyệt vời để quấn cuộn dây: kẹp thanh vào đầu kẹp của máy khoan như thể nó là một mũi khoan, rồi bật motor máy khoan ở tốc độ chậm và để nó quấn giúp bạn! Cách này cho phép bạn đưa dây vào thanh một cách rất ổn định, đều đặn.

Sau khi đã quấn vài trăm vòng dây quanh thanh, hãy quấn một hai lớp băng keo điện bên ngoài cuộn dây để giữ dây cố định. Cạo lớp men cách điện ở hai đầu dây của cuộn để nối với dây jumper, rồi nối cuộn dây vào một viên pin.

Khi dòng điện chạy qua cuộn dây, nó sẽ tạo ra một từ trường mạnh: mỗi đầu thanh có một ”cực”. Hiện tượng này được gọi là *điện từ* (electromagnetism). La bàn được dùng để xác định cực ”Bắc” và cực ”Nam” của nam châm điện.

Khi nam châm điện đang có điện (nối với pin), hãy đặt một nam châm vĩnh cửu gần một cực và ghi nhận xem có lực hút hay lực đẩy. Đảo hướng của nam châm vĩnh cửu và ghi nhận sự khác biệt về lực.

Điện từ có nhiều ứng dụng, bao gồm relay, motor điện, solenoid, chuông cửa, còi buzzer, cơ cấu máy in máy tính, và các đầu ”ghi” của phương tiện từ tính (máy ghi băng, ổ đĩa).

Bạn có thể thấy một tia lửa đáng kể mỗi khi tháo pin khỏi cuộn nam châm điện: lớn hơn nhiều so với tia lửa sinh ra nếu pin chỉ đơn giản bị nối tắt (short-circuited). Tia lửa này là kết quả của một xung điện áp cao (high-voltage) được tạo ra mỗi khi dòng điện qua cuộn dây bị ngắt đột ngột. Hiệu ứng này được gọi là *”kickback” cảm ứng* (inductive ”kickback”) và có khả năng gây ra một cú điện giật nhỏ nhưng vô hại! Để tránh bị giật, đừng để cơ thể bắc qua chỗ ngắt trong mạch khi ngắt điện (de-energizing)! Hãy chỉ dùng một tay mỗi lần khi ngắt điện (un-powering) cuộn dây và bạn sẽ hoàn toàn an toàn. Hiện tượng này sẽ được khám phá chi tiết hơn ở chương sau (Mạch DC).

## 2.10 Cảm ứng điện từ

**LINH KIỆN VÀ VẬT LIỆU**

- Nam châm điện từ thí nghiệm trước
- Nam châm vĩnh cửu

Xem thí nghiệm trước để biết hướng dẫn chế tạo nam châm điện.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 14: ”Từ học và điện từ học (Magnetism and Electromagnetism)”

**MỤC TIÊU HỌC TẬP**

- Mối quan hệ giữa cường độ từ trường và điện áp cảm ứng

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p065_1.png)

**HÌNH MINH HỌA**

![](images/p065_2.png)

**HƯỚNG DẪN**

Cảm ứng điện từ là hiện tượng bổ sung cho điện từ. Thay vì tạo ra từ trường từ điện, ta tạo ra điện từ một từ trường. Tuy nhiên, có một khác biệt quan trọng: trong khi điện từ tạo ra một từ trường ổn định từ một dòng điện ổn định, cảm ứng điện từ đòi hỏi phải có *chuyển động* giữa nam châm và cuộn dây mới tạo ra điện áp.

Nối multimeter vào cuộn dây, và đặt nó ở thang điện áp DC nhạy nhất hiện có. Di chuyển nam châm *từ từ* lại gần và ra xa một đầu của nam châm điện, ghi nhận cực tính và độ lớn của điện áp cảm ứng. Hãy thử nghiệm với việc di chuyển nam châm, và tự khám phá (những) yếu tố nào quyết định lượng điện áp được cảm ứng. Thử với đầu kia của cuộn dây và so sánh kết quả. Thử với đầu kia của nam châm vĩnh cửu và so sánh.

Nếu dùng multimeter analog, hãy nhớ dùng dây jumper dài và đặt meter xa cuộn dây, vì từ trường của nam châm vĩnh cửu có thể ảnh hưởng đến hoạt động của meter và gây ra số đọc sai. Meter digital không bị ảnh hưởng bởi từ trường.
