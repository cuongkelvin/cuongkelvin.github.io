# Chương 8: MẠCH ĐO DC

## 8.1 Meter là gì?

*Meter* (đồng hồ đo) là bất kỳ thiết bị nào được chế tạo để phát hiện chính xác và hiển thị một đại lượng điện ở dạng con người đọc được. Thông thường ”dạng đọc được” này là thị giác: chuyển động của một kim chỉ trên thang đo, một dãy đèn sắp xếp thành ”bargraph” (biểu đồ thanh), hoặc một kiểu màn hình hiển thị nào đó gồm các con số. Trong phân tích và kiểm tra mạch, có những meter được thiết kế để đo chính xác các đại lượng cơ bản là điện áp, dòng điện và điện trở. Cũng có nhiều loại meter khác, nhưng chương này chủ yếu bàn về thiết kế và hoạt động của ba loại cơ bản.

Phần lớn meter hiện đại có thiết kế ”digital”, nghĩa là phần hiển thị đọc được của chúng ở dạng các chữ số. Các thiết kế meter cũ hơn mang tính cơ khí, dùng một loại kim chỉ nào đó để thể hiện đại lượng đo. Trong cả hai trường hợp, các nguyên tắc áp dụng để điều chỉnh một bộ hiển thị cho việc đo các đại lượng (tương đối) lớn về điện áp, dòng điện hay điện trở là như nhau.

Cơ cấu hiển thị của meter thường được gọi là *movement* (cơ cấu chỉ thị), mượn từ bản chất cơ khí của nó là *di chuyển* (*move*) một kim chỉ dọc theo thang đo để có thể đọc giá trị đo. Dù meter digital hiện đại không có bộ phận chuyển động nào, thuật ngữ ”movement” vẫn có thể được dùng cho cùng thiết bị cơ bản thực hiện chức năng hiển thị.

Thiết kế các ”movement” digital nằm ngoài phạm vi chương này, nhưng các thiết kế meter movement cơ khí thì rất dễ hiểu. Phần lớn movement cơ khí dựa trên nguyên lý điện từ: dòng điện qua một conductor tạo ra một từ trường vuông góc với trục dòng electron. Dòng điện càng lớn, từ trường tạo ra càng mạnh. Nếu từ trường do conductor tạo ra được cho tương tác với một từ trường khác, một lực vật lý sẽ sinh ra giữa hai nguồn từ trường. Nếu một trong hai nguồn này tự do di chuyển so với nguồn kia, nó sẽ di chuyển khi có dòng điện chạy qua dây, chuyển động này (thường chống lại lực cản của một lò xo) tỷ lệ với cường độ dòng điện.

Các meter movement đầu tiên được chế tạo được gọi là *galvanometer* (điện kế), và thường được thiết kế với mục tiêu độ nhạy tối đa. Một galvanometer rất đơn giản có thể được làm từ một kim nhiễm từ (như kim của la bàn từ) treo bằng một sợi dây, đặt bên trong một cuộn dây. Dòng điện qua cuộn dây sẽ tạo ra một từ trường làm lệch kim khỏi hướng chỉ theo từ trường trái đất. Một galvanometer sợi dây cổ được cho thấy trong ảnh sau:

![](images/p246_1.png)

Những thiết bị như vậy hữu ích vào thời của chúng, nhưng có ít chỗ đứng trong thế giới hiện đại ngoại trừ làm thiết bị chứng minh khái niệm (proof-of-concept) và thí nghiệm sơ cấp. Chúng rất nhạy với mọi loại chuyển động, và với mọi nhiễu loạn trong từ trường tự nhiên của trái đất. Giờ đây, thuật ngữ ”galvanometer” thường chỉ bất kỳ thiết kế meter movement điện từ nào được chế tạo để có độ nhạy đặc biệt, chứ không nhất thiết là một thiết bị thô sơ như trong ảnh. Ngày nay có thể làm các meter movement điện từ thực dụng trong đó một cuộn dây quay được treo trong một từ trường mạnh, được che chắn khỏi phần lớn các ảnh hưởng bên ngoài. Kiểu thiết kế thiết bị như vậy nói chung được gọi là movement *nam châm vĩnh cửu, cuộn dây động* (*permanent-magnet, moving coil*), hay *PMMC*:

![](images/p247_1.png)

Trong hình trên, ”kim” của meter movement được cho thấy đang chỉ vào khoảng 35 phần trăm của toàn thang (full-scale), số không nằm hết về bên trái của cung và toàn thang (full-scale) nằm hoàn toàn về bên phải của cung. Dòng điện đo tăng sẽ đẩy kim chỉ xa hơn về bên phải và dòng điện giảm sẽ khiến kim tụt trở lại về điểm nghỉ ở bên trái. Cung trên mặt hiển thị của meter được ghi các con số để chỉ giá trị của đại lượng đang đo, dù đại lượng đó là gì. Nói cách khác, nếu cần 50 microamp dòng điện để đẩy kim hết về bên phải (khiến đây là một ”movement toàn thang 50 µA” (”50 µA full-scale movement”)), thang đo sẽ có 0 µA ghi ở tận cùng bên trái và 50 µA ở tận cùng bên phải, 25 µA được đánh dấu ở giữa thang. Rất có thể thang đo sẽ được chia thành những vạch chia nhỏ hơn nhiều, có lẽ mỗi 5 hoặc 1 µA, để người xem movement có thể suy ra giá trị đọc chính xác hơn từ vị trí kim.

Meter movement sẽ có một cặp cực nối bằng kim loại ở phía sau để dòng điện đi vào và đi ra. Phần lớn meter movement nhạy cực tính (polarity-sensitive), dòng điện theo một chiều đẩy kim sang phải và chiều kia đẩy kim sang trái. Một số meter movement có kim được lò xo giữ ở giữa (spring-centered) hành trình quét của thang thay vì ở bên trái, nhờ đó cho phép đo cả hai cực tính:

![](images/p248_1.png)

Các movement nhạy cực tính (polarity-sensitive) phổ biến gồm các thiết kế D’Arsonval và Weston, đều là thiết bị kiểu PMMC (PMMC-type). Dòng điện theo một chiều qua dây sẽ tạo ra mô-men xoắn theo chiều kim đồng hồ lên cơ cấu kim, còn dòng điện theo chiều kia sẽ tạo ra mô-men xoắn ngược chiều kim đồng hồ.

Một số meter movement *không* nhạy cực tính (polarity-*in*sensitive), dựa vào lực hút một lá sắt di động không nhiễm từ về phía một dây cố định đang mang dòng điện (current-carrying) để làm lệch kim. Những meter như vậy rất thích hợp để đo dòng điện xoay chiều (AC). Một movement nhạy cực tính (polarity-sensitive) sẽ chỉ rung qua rung lại vô ích nếu nối vào một nguồn AC.

Dù phần lớn meter movement cơ khí dựa trên điện từ (dòng electron qua conductor tạo ra một từ trường vuông góc), một số ít dựa trên tĩnh điện: tức là lực hút hoặc đẩy do các điện tích tạo ra xuyên qua không gian. Đây cũng là hiện tượng thể hiện ở một số vật liệu (như sáp và len) khi cọ xát với nhau. Nếu một điện áp được đặt giữa hai bề mặt dẫn điện qua một khe không khí, sẽ có một lực vật lý hút hai bề mặt về phía nhau, có khả năng làm di chuyển một loại cơ cấu chỉ thị nào đó. Lực vật lý đó tỷ lệ thuận với điện áp đặt giữa hai bản và tỷ lệ nghịch với bình phương khoảng cách giữa hai bản. Lực này cũng không phụ thuộc cực tính, khiến đây là một loại meter movement không nhạy cực tính (polarity-insensitive):

![](images/p249_1.png)

Không may, lực do lực hút tĩnh điện tạo ra là *rất* nhỏ với các điện áp thông thường. Thực ra, nó nhỏ đến mức các thiết kế meter movement như vậy không thực tế để dùng trong các thiết bị đo đa dụng. Thông thường, meter movement tĩnh điện được dùng để đo điện áp rất cao (nhiều nghìn volt). Tuy nhiên, một ưu điểm lớn của meter movement tĩnh điện là nó có điện trở cực kỳ cao, trong khi các movement điện từ (vốn phụ thuộc vào dòng electron qua dây để tạo ra từ trường) có điện trở thấp hơn nhiều. Như ta sẽ thấy chi tiết hơn ở phần sau, điện trở lớn hơn (dẫn tới ít dòng điện bị lấy từ mạch cần đo hơn) tạo ra một voltmeter tốt hơn.

Một ứng dụng phổ biến hơn nhiều của việc đo điện áp bằng tĩnh điện được thấy trong một thiết bị gọi là *Cathode Ray Tube* (ống tia âm cực), hay *CRT*. Đây là những ống thuỷ tinh đặc biệt, rất giống các ống màn hình tivi. Trong ống tia âm cực, một chùm electron đi trong chân không bị lệch khỏi đường đi bởi điện áp giữa các cặp bản kim loại ở hai bên chùm. Vì electron mang điện tích âm, chúng có xu hướng bị bản âm đẩy và bị bản dương hút. Đảo cực tính điện áp trên hai bản sẽ làm chùm electron lệch theo hướng ngược lại, khiến loại ”movement” meter này nhạy cực tính (polarity-sensitive):

![](images/p249_2.png)

Electron, có khối lượng nhỏ hơn nhiều so với các bản kim loại, bị lực tĩnh điện này làm di chuyển rất nhanh và dễ dàng. Đường đi bị lệch của chúng có thể được lần theo khi electron va vào đầu thuỷ tinh của ống, nơi chúng đập vào một lớp phủ hoá chất phosphor, phát ra ánh sáng có thể thấy từ bên ngoài ống. Điện áp giữa các bản làm lệch càng lớn, chùm electron càng bị ”bẻ cong” xa khỏi đường thẳng của nó, và điểm sáng càng hiện ra xa tâm trên đầu ống.

Đây là ảnh chụp một CRT:

![](images/p250_1.png)

Trong một CRT thực, như trong ảnh trên, có hai cặp bản làm lệch chứ không chỉ một. Để có thể quét chùm electron khắp toàn bộ diện tích màn hình chứ không chỉ trên một đường thẳng, chùm phải được làm lệch theo nhiều hơn một chiều.

Dù các ống này có thể ghi nhận chính xác các điện áp nhỏ, chúng cồng kềnh và cần điện năng để hoạt động (khác với meter movement điện từ, vốn gọn hơn và được kích hoạt bằng năng lượng của chính dòng điện tín hiệu cần đo đi qua chúng). Chúng cũng mỏng manh hơn nhiều so với các loại thiết bị đo điện khác. Thông thường, ống tia âm cực được dùng kết hợp với các mạch ngoài chính xác để tạo thành một thiết bị đo lớn hơn gọi là *oscilloscope* (máy hiện sóng), có khả năng hiển thị đồ thị điện áp theo thời gian, một công cụ cực kỳ hữu ích cho một số loại mạch mà mức điện áp và/hoặc dòng điện thay đổi liên tục.

Dù là loại meter nào hay meter movement cỡ nào, cũng sẽ có một giá trị định mức điện áp hoặc dòng điện cần thiết để cho chỉ thị toàn thang (full-scale). Ở các movement điện từ, đây sẽ là ”dòng điện lệch toàn thang” (”full-scale deflection current”) cần thiết để xoay kim sao cho nó chỉ đúng vào đầu cuối của thang chỉ thị. Ở các movement tĩnh điện, định mức toàn thang (full-scale) sẽ được biểu diễn bằng giá trị điện áp làm kim (do các bản điều khiển) lệch tối đa, hoặc giá trị điện áp trong ống tia âm cực (cathode-ray) làm chùm electron lệch tới mép màn hình chỉ thị. Ở các ”movement” digital, đó là lượng điện áp dẫn tới chỉ thị ”đầy số” (”full-count”) trên màn hình số: khi các chữ số không thể hiển thị đại lượng lớn hơn nữa.

Nhiệm vụ của người thiết kế meter là lấy một meter movement cho trước và thiết kế mạch ngoài cần thiết để có chỉ thị toàn thang (full-scale) tại một lượng điện áp hoặc dòng điện xác định. Phần lớn meter movement (trừ movement tĩnh điện) khá nhạy, cho chỉ thị toàn thang (full-scale) chỉ ở một phần nhỏ của một volt hay một amp. Điều này không thực tế cho phần lớn công việc đo điện áp và dòng điện. Thứ kỹ thuật viên thường cần là một meter có khả năng đo điện áp và dòng điện cao.

Bằng cách đưa meter movement nhạy vào làm một phần của mạch chia điện áp hoặc chia dòng điện, dải đo hữu ích của movement có thể được mở rộng để đo những mức lớn hơn nhiều so với những gì chính movement có thể chỉ thị. Các resistor chính xác được dùng để tạo ra các mạch chia cần thiết để chia điện áp hoặc dòng điện một cách thích hợp. Một trong những bài học bạn sẽ học trong chương này là cách thiết kế các mạch chia đó.

- **ÔN TẬP:**
- ”*Movement*” là cơ cấu hiển thị của meter.
- Các movement điện từ hoạt động theo nguyên lý từ trường được tạo ra bởi dòng điện qua dây. Các ví dụ về meter movement điện từ gồm các thiết kế D’Arsonval, Weston và lá sắt (iron-vane).
- Các movement tĩnh điện hoạt động theo nguyên lý lực vật lý được tạo ra bởi điện trường giữa hai bản.
- *Cathode Ray Tube* (CRT’s) dùng một trường tĩnh điện để bẻ cong đường đi của chùm electron, chỉ thị vị trí của chùm bằng ánh sáng phát ra khi chùm đập vào đầu ống thuỷ tinh.

## 8.2 Thiết kế voltmeter

Như đã nói ở trên, phần lớn meter movement là thiết bị nhạy. Một số movement D’Arsonval có định mức dòng điện lệch toàn thang (full-scale) chỉ 50 µA, với điện trở dây (bên trong) dưới 1000 Ω. Điều này tạo ra một voltmeter có định mức toàn thang (full-scale) chỉ 50 millivolt (50 µA X 1000 Ω)! Để chế tạo voltmeter có thang đo thực dụng (điện áp cao hơn) từ những movement nhạy như vậy, ta cần tìm cách giảm đại lượng điện áp cần đo xuống một mức mà movement chịu được.

Hãy bắt đầu các bài toán ví dụ với một meter movement D’Arsonval có định mức lệch toàn thang (full-scale) 1 mA và điện trở cuộn dây 500 Ω:

![](images/p251_1.png)

Dùng Ohm’s Law (E=IR), ta có thể xác định bao nhiêu điện áp sẽ đẩy meter movement này trực tiếp tới toàn thang:

E = I R

E = (1 mA)(500 Ω)

E = 0.5 volt

Nếu tất cả những gì ta muốn là một meter có thể đo 1/2 volt, thì meter movement trần ta có ở đây là đủ. Nhưng để đo các mức điện áp lớn hơn, cần thêm thứ gì đó. Để có dải đo voltmeter hiệu dụng vượt quá 1/2 volt, ta sẽ cần thiết kế một mạch chỉ cho một tỷ lệ chính xác của điện áp cần đo rơi trên meter movement. Điều này sẽ mở rộng dải đo của meter movement lên các điện áp cao hơn. Tương ứng, ta sẽ cần ghi nhãn lại (re-label) thang đo trên mặt meter để chỉ dải đo mới của nó khi đã nối mạch phân chia này.

Nhưng làm sao ta tạo ra mạch phân chia cần thiết? À, nếu ý định của ta là cho meter movement này đo một *điện áp* lớn hơn hiện tại, thì thứ ta cần là một mạch *chia điện áp* để phân chia điện áp đo tổng thành một phần nhỏ hơn trên các điểm nối của meter movement. Biết rằng mạch chia điện áp được tạo từ các điện trở *nối tiếp*, ta sẽ nối một resistor nối tiếp với meter movement (dùng chính điện trở trong của movement làm điện trở thứ hai trong mạch chia):

![](images/p252_1.png)

Resistor nối tiếp được gọi là resistor ”multiplier” (nhân) vì nó *nhân* dải làm việc của meter movement khi nó chia tỷ lệ điện áp đo trên nó. Xác định giá trị điện trở multiplier cần thiết là việc dễ nếu bạn đã quen với phân tích mạch nối tiếp.

Ví dụ, hãy xác định giá trị multiplier cần thiết để làm movement 1 mA, 500 Ω này chỉ đúng toàn thang (full-scale) ở điện áp đặt vào 10 volt. Để làm việc này, trước tiên ta cần lập một bảng E/I/R cho hai linh kiện nối tiếp:

![](images/p252_2.png)

Biết rằng movement sẽ ở toàn thang (full-scale) khi có 1 mA dòng điện đi qua nó, và ta muốn điều này xảy ra ở điện áp đặt vào (của cả mạch nối tiếp) là 10 volt, ta có thể điền bảng như sau:

![](images/p252_3.png)

Có vài cách để xác định giá trị điện trở của multiplier. Một cách là xác định điện trở tổng của mạch bằng Ohm’s Law ở cột ”total” (R=E/I), rồi trừ đi 500 Ω của movement để có giá trị của multiplier:

![](images/p253_1.png)

Một cách khác để tính cùng giá trị điện trở đó là xác định sụt áp trên movement ở độ lệch toàn thang (full-scale) (E=IR), rồi lấy tổng trừ đi sụt áp đó để có điện áp trên resistor multiplier. Cuối cùng, có thể dùng lại Ohm’s Law để xác định điện trở (R=E/I) cho multiplier:

![](images/p253_2.png)

Cách nào cũng cho cùng đáp số (9.5 kΩ), và có thể dùng cách này để kiểm chứng cách kia, nhằm kiểm tra độ chính xác của bài làm.

![](images/p253_3.png)

Khi đặt đúng 10 volt giữa hai dây đo của meter (từ một pin hay nguồn cấp chính xác nào đó), sẽ có đúng 1 mA dòng điện qua meter movement, do resistor ”multiplier” và điện trở trong của chính movement giới hạn. Đúng 1/2 volt sẽ rơi trên điện trở của cuộn dây movement, và kim sẽ chỉ chính xác vào toàn thang (full-scale). Khi đã ghi nhãn lại (re-labeled) thang đo để đọc từ 0 tới 10 V (thay vì 0 tới 1 mA), bất kỳ ai nhìn thang đo sẽ hiểu chỉ thị của nó là mười volt. Xin lưu ý rằng người dùng meter hoàn toàn không cần biết rằng bản thân movement thực ra chỉ đang đo một phần nhỏ của mười volt từ nguồn bên ngoài đó. Tất cả những gì quan trọng với người dùng là toàn bộ mạch hoạt động để hiển thị chính xác điện áp tổng đặt vào.

Đây là cách các meter điện thực dụng được thiết kế và sử dụng: một meter movement nhạy được chế tạo để hoạt động với điện áp và dòng điện nhỏ nhất có thể để đạt độ nhạy tối đa, rồi nó bị ”đánh lừa” bởi một loại mạch chia nào đó làm từ các resistor chính xác sao cho nó chỉ toàn thang (full-scale) khi một điện áp hay dòng điện lớn hơn nhiều được đặt vào toàn bộ mạch. Ở đây ta đã xem xét thiết kế một voltmeter đơn giản. Ammeter cũng theo cùng quy tắc chung, chỉ khác là dùng các resistor ”shunt” nối song song (parallel-connected) để tạo ra mạch *chia dòng điện*, trái với các resistor ”multiplier” *chia điện áp* nối tiếp (series-connected) dùng cho thiết kế voltmeter.

Nói chung, việc có nhiều dải đo cho một meter điện cơ như thế này là hữu ích, cho phép nó đọc một dải điện áp rộng với chỉ một cơ cấu movement. Việc này được thực hiện bằng cách dùng một switch nhiều cực (multi-pole) và vài resistor multiplier, mỗi cái có giá trị phù hợp cho một dải điện áp cụ thể:

![](images/p254_1.png)

Switch năm vị trí (five-position) chỉ tiếp xúc với một resistor tại một thời điểm. Ở vị trí dưới cùng (hết cỡ theo chiều kim đồng hồ), nó không tiếp xúc với resistor nào cả, tạo ra nấc ”off”. Mỗi resistor được chọn giá trị để cho một dải toàn thang (full-scale) cụ thể cho voltmeter, tất cả dựa trên định mức cụ thể của meter movement (1 mA, 500 Ω). Kết quả cuối cùng là một voltmeter có bốn dải đo toàn thang (full-scale) khác nhau. Tất nhiên, để việc này có ý nghĩa, thang đo của meter movement phải có các nhãn phù hợp cho từng dải.

Với thiết kế meter như vậy, giá trị mỗi resistor được xác định bằng cùng kỹ thuật, dùng điện áp tổng đã biết, định mức lệch toàn thang (full-scale) của movement và điện trở của movement. Với một voltmeter có các dải 1 volt, 10 volt, 100 volt và 1000 volt, các điện trở multiplier sẽ như sau:

![](images/p255_1.png)

Hãy để ý các giá trị resistor multiplier dùng cho các dải này, chúng lẻ đến mức nào. Rất khó có khả năng tìm thấy một resistor chính xác 999.5 kΩ trong thùng linh kiện, nên người thiết kế voltmeter thường chọn một biến thể của thiết kế trên dùng các giá trị resistor thông dụng hơn:

![](images/p255_2.png)

Với mỗi dải điện áp cao hơn kế tiếp, switch chọn đưa thêm resistor multiplier vào hoạt động, khiến các điện trở nối tiếp của chúng cộng lại cho tổng cần thiết. Ví dụ, với switch chọn dải đặt ở vị trí 1000 volt, ta cần tổng giá trị điện trở multiplier là 999.5 kΩ. Với thiết kế meter này, đó chính xác là những gì ta có:

R<sub>Total</sub> = R<sub>4</sub> + R<sub>3</sub> + R<sub>2</sub> + R<sub>1</sub>

R<sub>Total</sub> = 900 kΩ + 90 kΩ + 9 kΩ + 500 Ω

R<sub>Total</sub> = 999.5 kΩ

Tất nhiên, ưu điểm là các giá trị resistor multiplier riêng thông dụng hơn (900k, 90k, 9k) so với một số giá trị lẻ trong thiết kế đầu (999.5k, 99.5k, 9.5k). Tuy nhiên, từ góc nhìn của người dùng meter, sẽ không có khác biệt nào nhận thấy được về chức năng.

- **ÔN TẬP:**
- Các dải voltmeter mở rộng được tạo ra cho meter movement nhạy bằng cách thêm các resistor ”multiplier” nối tiếp vào mạch movement, tạo ra một tỷ số chia điện áp chính xác.

## 8.3 Ảnh hưởng của voltmeter lên mạch được đo

Mọi meter đều ảnh hưởng tới mạch nó đang đo ở một mức độ nào đó, cũng như bất kỳ đồng hồ đo áp suất lốp (tire-pressure) nào cũng làm thay đổi một chút áp suất lốp được đo vì một ít không khí bị xả ra để vận hành đồng hồ. Dù một số ảnh hưởng là không thể tránh, nó có thể được giảm thiểu nhờ thiết kế meter tốt.

Vì voltmeter luôn được nối song song với linh kiện hoặc các linh kiện cần đo, bất kỳ dòng điện nào qua voltmeter cũng sẽ góp phần vào dòng điện tổng thể trong mạch được đo, có thể ảnh hưởng tới điện áp đang được đo. Một voltmeter hoàn hảo có điện trở vô cùng, để nó không lấy dòng điện nào từ mạch cần đo. Tuy nhiên, voltmeter hoàn hảo chỉ tồn tại trên trang sách giáo khoa, không có trong đời thực! Hãy lấy mạch chia điện áp sau làm ví dụ cực đoan về việc một voltmeter thực tế có thể ảnh hưởng tới mạch nó đang đo thế nào:

![](images/p256_1.png)

Khi không có voltmeter nối vào mạch, sẽ có đúng 12 volt trên mỗi resistor 250 MΩ trong mạch nối tiếp, hai resistor có giá trị bằng nhau (equal-value) chia điện áp tổng (24 volt) đúng làm đôi. Tuy nhiên, nếu voltmeter đang xét có điện trở giữa hai dây đo (lead-to-lead) là 10 MΩ (một giá trị thông dụng của voltmeter digital hiện đại), khi được nối vào, điện trở của nó sẽ tạo một mạch con song song với resistor phía dưới của mạch chia:

![](images/p257_1.png)

Điều này thực chất làm giảm điện trở phía dưới từ 250 MΩ xuống 9.615 MΩ (250 MΩ và 10 MΩ song song), làm thay đổi mạnh sụt áp trong mạch. Resistor phía dưới giờ sẽ có điện áp nhỏ hơn nhiều so với trước, còn resistor phía trên lớn hơn nhiều.

![](images/p257_2.png)

Một mạch chia điện áp có các giá trị điện trở 250 MΩ và 9.615 MΩ sẽ chia 24 volt thành các phần lần lượt là 23.1111 volt và 0.8889 volt. Vì voltmeter là một phần của điện trở 9.615 MΩ đó, đó là giá trị nó sẽ chỉ: 0.8889 volt.

Giờ, voltmeter chỉ có thể chỉ điện áp mà nó được nối qua. Nó không có cách nào ”biết” rằng đã có một thế 12 volt rơi trên resistor 250 MΩ phía dưới *trước khi* nó được nối qua resistor đó. Chính hành động nối voltmeter vào mạch khiến nó thành một phần của mạch, và điện trở của chính voltmeter làm thay đổi tỷ số điện trở của mạch chia điện áp, do đó ảnh hưởng tới điện áp đang được đo.

Hãy tưởng tượng dùng một đồng hồ đo áp suất lốp cần lượng không khí lớn đến mức để hoạt động, nó sẽ làm xẹp bất kỳ lốp nào nó được nối vào. Lượng không khí mà đồng hồ áp suất tiêu thụ trong hành động đo tương tự như dòng điện mà voltmeter movement lấy để làm di chuyển kim. Đồng hồ áp suất cần càng ít không khí để hoạt động, nó càng ít làm xẹp lốp đang đo. Voltmeter lấy càng ít dòng điện để làm di chuyển kim, nó càng ít gây tải cho mạch cần đo.

Hiệu ứng này được gọi là *loading* (gây tải), và nó hiện diện ở một mức độ nào đó trong mọi trường hợp dùng voltmeter. Tình huống trình bày ở đây là tình huống xấu nhất (worst-case), với điện trở voltmeter thấp hơn đáng kể so với điện trở của các resistor chia. Nhưng luôn có một mức độ loading nào đó, khiến meter chỉ thấp hơn điện áp thực khi không có meter nối vào. Hiển nhiên, điện trở voltmeter càng cao, mạch cần đo càng ít bị gây tải, và đó là lý do một voltmeter lý tưởng có điện trở trong vô cùng.

Voltmeter có movement điện cơ thường được cho định mức theo ”ohm mỗi volt” (”ohms per volt”) của dải đo để biểu thị mức ảnh hưởng lên mạch do dòng điện mà movement lấy. Vì những meter như vậy dựa vào các giá trị resistor multiplier khác nhau để cho các dải đo khác nhau, điện trở giữa hai dây đo (lead-to-lead) của chúng sẽ thay đổi tuỳ theo dải được đặt. Ngược lại, voltmeter digital thường có điện trở không đổi giữa hai dây đo bất kể dải được đặt (nhưng không phải luôn luôn!), và vì thế thường được cho định mức đơn giản bằng ohm điện trở vào, thay vì độ nhạy ”ohm mỗi volt” (”ohms per volt”).

”Ohm mỗi volt” (”Ohms per volt”) nghĩa là bao nhiêu ohm điện trở giữa hai dây đo (lead-to-lead) cho mỗi volt của *dải được đặt* trên switch chọn. Hãy lấy voltmeter ví dụ ở mục trước làm ví dụ:

![](images/p258_1.png)

Ở thang 1000 volt, điện trở tổng là 1 MΩ (999.5 kΩ + 500Ω), cho 1,000,000 Ω trên 1000 volt của dải đo, tức 1000 ohm mỗi volt (1 kΩ/V). Định mức ”độ nhạy” ohm mỗi volt (ohms-per-volt) này không đổi với mọi dải của meter này:

![](images/p258_2.png)

Người quan sát tinh ý sẽ để ý rằng định mức ohm mỗi volt (ohms-per-volt) của bất kỳ meter nào được xác định bởi một yếu tố duy nhất: dòng điện toàn thang (full-scale) của movement, trong trường hợp này là 1 mA. ”Ohm mỗi volt” (”Ohms per volt”) là số nghịch đảo toán học của ”volt mỗi ohm” (”volts per ohm”), mà theo Ohm’s Law được định nghĩa là dòng điện (I=E/R). Do đó, *dòng điện* toàn thang (full-scale) của movement quyết định độ nhạy Ω/volt của meter, bất kể người thiết kế trang bị cho nó những dải nào bằng các resistor multiplier. Trong trường hợp này, định mức dòng điện toàn thang (full-scale) 1 mA của meter movement cho nó độ nhạy voltmeter 1000 Ω/V bất kể ta chia dải cho nó bằng các resistor multiplier thế nào.

Để giảm thiểu loading của voltmeter lên bất kỳ mạch nào, người thiết kế phải tìm cách giảm thiểu dòng điện mà movement của nó lấy. Việc này có thể đạt được bằng cách thiết kế lại (re-designing) chính movement để có độ nhạy tối đa (cần ít dòng điện hơn cho độ lệch toàn thang (full-scale)), nhưng sự đánh đổi ở đây thường là độ bền: một movement nhạy hơn có xu hướng mỏng manh hơn.

Một cách tiếp cận khác là tăng cường bằng điện tử dòng điện gửi tới movement, để chỉ cần lấy rất ít dòng điện từ mạch cần đo. Mạch điện tử đặc biệt này được gọi là *amplifier* (bộ khuếch đại), và voltmeter được chế tạo như vậy là *amplified voltmeter* (voltmeter có khuếch đại).

![](images/p259_1.png)

Cơ chế hoạt động bên trong của amplifier quá phức tạp để bàn tới ở đây, nhưng chỉ cần nói rằng mạch cho phép điện áp cần đo *điều khiển* lượng dòng điện từ pin được gửi tới meter movement. Như vậy, nhu cầu dòng điện của movement được cung cấp bởi một pin bên trong voltmeter chứ không phải bởi mạch cần đo. Amplifier vẫn gây tải cho mạch cần đo ở một mức độ nào đó, nhưng nói chung ít hơn hàng trăm hay hàng nghìn lần so với khi chỉ có meter movement.

Trước khi có các semiconductor gọi là ”field-effect transistor” (transistor hiệu ứng trường), các đèn điện tử chân không được dùng làm thiết bị khuếch đại để thực hiện việc tăng cường này. Những *voltmeter đèn chân không* (*vacuum-tube voltmeter*), hay *(VTVM’s)*, từng là những thiết bị rất phổ biến để kiểm tra và đo lường điện tử. Đây là ảnh chụp một VTVM rất cũ, với đèn chân không để lộ ra!

![](images/p259_2.png)

Ngày nay, các mạch khuếch đại transistor bán dẫn (solid-state) thực hiện cùng nhiệm vụ trong các thiết kế meter digital. Dù cách tiếp cận này (dùng amplifier để tăng cường dòng điện tín hiệu cần đo) hoạt động tốt, nó làm thiết kế meter phức tạp lên rất nhiều, khiến người mới học điện tử gần như không thể hiểu được cơ chế hoạt động bên trong của nó.

Một giải pháp cuối cùng, và khéo léo, cho vấn đề loading của voltmeter là thiết bị *potentiometric* (kiểu điện thế kế) hay *null-balance* (cân bằng không). Nó không cần mạch (điện tử) tiên tiến hay các thiết bị nhạy như transistor hay đèn chân không, nhưng nó đòi hỏi kỹ thuật viên phải tham gia nhiều hơn và có kỹ năng hơn. Trong một thiết bị potentiometric, một nguồn điện áp điều chỉnh được chính xác được so sánh với điện áp cần đo, và một thiết bị nhạy gọi là *null detector* (bộ chỉ không) được dùng để chỉ khi nào hai điện áp bằng nhau. Trong một số thiết kế mạch, một *potentiometer* chính xác được dùng để cung cấp điện áp điều chỉnh được, do đó có tên *potentiometric*. Khi các điện áp bằng nhau, sẽ có dòng điện bằng không bị lấy từ mạch cần đo, và do đó điện áp cần đo sẽ không bị ảnh hưởng. Có thể dễ dàng cho thấy cách hoạt động này với ví dụ vừa rồi, mạch chia điện áp điện trở cao (high-resistance):

![](images/p260_1.png)

”Null detector” là một thiết bị nhạy có khả năng chỉ ra sự có mặt của các điện áp rất nhỏ. Nếu một meter movement điện cơ được dùng làm null detector, nó sẽ có một kim được lò xo giữ ở giữa (spring-centered) có thể lệch theo cả hai hướng để có thể dùng chỉ điện áp ở cả hai cực tính. Vì mục đích của null detector là chỉ chính xác trạng thái điện áp *bằng không*, chứ không phải chỉ một đại lượng cụ thể (khác không) nào như một voltmeter bình thường, thang đo của thiết bị dùng là không quan trọng. Null detector thường được thiết kế nhạy nhất có thể để chỉ chính xác hơn trạng thái ”null” hay ”balance” (điện áp bằng không).

Một loại null detector cực kỳ đơn giản là một bộ tai nghe âm thanh, các loa bên trong đóng vai trò như một kiểu meter movement. Khi một điện áp DC được đặt vào loa lần đầu, dòng điện kết quả qua nó sẽ làm di chuyển màng loa và tạo ra một tiếng ”tách” nghe được. Một tiếng ”tách” nữa sẽ được nghe thấy khi ngắt nguồn DC. Dựa trên nguyên lý này, có thể làm một null detector nhạy chỉ từ tai nghe và một switch tiếp xúc tạm thời:

![](images/p261_1.png)

Nếu dùng một bộ tai nghe ”8 ohm” cho mục đích này, độ nhạy của nó có thể được tăng lên rất nhiều bằng cách nối nó với một thiết bị gọi là *transformer* (biến áp). Transformer khai thác các nguyên lý điện từ để ”biến đổi” mức điện áp và dòng điện của các xung năng lượng điện. Trong trường hợp này, loại transformer dùng là transformer *hạ áp* (*step-down*), và nó chuyển các xung dòng điện thấp (low-current) (tạo ra bằng cách đóng và mở switch nút nhấn khi nối với một nguồn điện áp nhỏ) thành các xung dòng điện cao hơn (higher-current) để điều khiển hiệu quả hơn các màng loa bên trong tai nghe. Một transformer ”audio output” có tỷ số trở kháng 1000:8 là lý tưởng cho mục đích này. Transformer cũng làm tăng độ nhạy của bộ phát hiện bằng cách tích luỹ năng lượng của một tín hiệu dòng điện thấp (low-current) trong một từ trường để giải phóng đột ngột vào các loa tai nghe khi switch được mở. Do đó, nó sẽ tạo ra tiếng ”tách” to hơn để phát hiện các tín hiệu nhỏ hơn:

![](images/p261_2.png)

Khi nối vào mạch potentiometric làm null detector, bộ switch/transformer/tai nghe được dùng như sau:

![](images/p262_1.png)

Mục đích của bất kỳ null detector nào là hoạt động như một chiếc cân đĩa phòng thí nghiệm, chỉ ra khi nào hai điện áp bằng nhau (không có điện áp giữa điểm 1 và 2) và không gì hơn. Đòn cân của cân phòng thí nghiệm thực ra không cân gì cả; đúng hơn, nó chỉ đơn giản chỉ ra sự *bằng nhau* giữa khối lượng chưa biết và đống quả cân chuẩn (đã hiệu chuẩn).

![](images/p262_2.png)

Tương tự, null detector chỉ đơn giản chỉ ra khi nào điện áp giữa điểm 1 và 2 bằng nhau, điều mà (theo Kirchhoff’s Voltage Law) sẽ xảy ra khi nguồn điện áp điều chỉnh được (ký hiệu pin có mũi tên chéo xuyên qua) có điện áp đúng bằng sụt áp trên R<sub>2</sub>.

Để vận hành thiết bị này, kỹ thuật viên sẽ điều chỉnh bằng tay đầu ra của nguồn điện áp chính xác cho tới khi null detector chỉ đúng bằng không (nếu dùng tai nghe âm thanh làm null detector, kỹ thuật viên sẽ nhấn và nhả switch nút nhấn liên tục, lắng nghe sự im lặng để biết mạch đã ”cân bằng”), rồi ghi lại điện áp nguồn do một voltmeter nối qua nguồn điện áp chính xác chỉ, giá trị đó biểu thị điện áp trên resistor 250 MΩ phía dưới:

![](images/p263_1.png)

Voltmeter dùng để đo trực tiếp nguồn chính xác không cần có độ nhạy Ω/V cực cao, vì nguồn sẽ cung cấp mọi dòng điện nó cần để hoạt động. Chừng nào điện áp trên null detector bằng không, dòng điện giữa điểm 1 và 2 sẽ bằng không, tương đương với không gây tải cho mạch chia cần đo.

Điều đáng nhắc lại là phương pháp này, khi thực hiện đúng, đặt *gần như bằng không tải* lên mạch được đo. Lý tưởng nhất là nó hoàn toàn không đặt tải nào lên mạch được đo, nhưng để đạt mục tiêu lý tưởng này, null detector sẽ phải có *điện áp tuyệt đối bằng không trên nó*, điều sẽ đòi hỏi một null meter nhạy vô hạn và sự cân bằng điện áp hoàn hảo từ nguồn điện áp điều chỉnh được. Tuy nhiên, dù thực tế không thể đạt loading tuyệt đối bằng không, mạch potentiometric vẫn là một kỹ thuật tuyệt vời để đo điện áp trong các mạch điện trở cao (high-resistance). Và khác với giải pháp amplifier điện tử, vốn giải quyết vấn đề bằng công nghệ tiên tiến, phương pháp potentiometric đạt tới một giải pháp hoàn hảo về mặt giả thuyết bằng cách khai thác một định luật cơ bản của điện (KVL).

- **ÔN TẬP:**
- Một voltmeter lý tưởng có điện trở vô cùng.
- Điện trở trong của voltmeter quá thấp sẽ ảnh hưởng xấu tới mạch đang được đo.
- Voltmeter đèn chân không (VTVM’s), voltmeter transistor và mạch potentiometric đều là những cách giảm thiểu tải đặt lên mạch được đo. Trong các phương pháp này, kỹ thuật potentiometric (”null-balance”) là kỹ thuật duy nhất có khả năng đặt tải *bằng không* lên mạch.
- *Null detector* là một thiết bị được chế tạo để có độ nhạy tối đa với các điện áp hoặc dòng điện nhỏ. Nó được dùng trong các mạch voltmeter potentiometric để chỉ ra sự *vắng mặt* của điện áp giữa hai điểm, nhờ đó chỉ ra trạng thái cân bằng giữa một nguồn điện áp điều chỉnh được và điện áp đang được đo.

## 8.4 Thiết kế ammeter

Một meter được thiết kế để đo dòng điện thường được gọi là ”ammeter” vì đơn vị đo là ”amp”.

Trong thiết kế ammeter, các resistor bên ngoài thêm vào để mở rộng dải dùng được của movement được nối *song song* với movement chứ không nối tiếp như với voltmeter. Đó là vì ta muốn chia dòng điện cần đo, chứ không phải điện áp cần đo, đi tới movement, và vì mạch chia dòng điện luôn được tạo bởi các điện trở song song.

Lấy cùng meter movement như ví dụ voltmeter, ta có thể thấy nếu đứng riêng nó sẽ là một thiết bị rất hạn chế, độ lệch toàn thang (full-scale) xảy ra chỉ ở 1 mA:

Cũng như khi mở rộng khả năng đo điện áp (voltage-measuring) của meter movement, ta sẽ phải ghi nhãn lại (re-label) thang đo của movement tương ứng để nó đọc khác đi cho dải dòng điện mở rộng. Ví dụ, nếu ta muốn thiết kế một ammeter có dải toàn thang (full-scale) 5 amp dùng cùng meter movement như trước (vốn có dải toàn thang (full-scale) chỉ 1 mA), ta sẽ phải ghi nhãn lại (re-label) thang đo của movement để đọc 0 A ở tận cùng bên trái và 5 A ở tận cùng bên phải, thay vì 0 mA tới 1 mA như trước. Dù các resistor nối song song (parallel-connected) cung cấp dải mở rộng nào, ta cũng sẽ phải thể hiện nó bằng hình trên mặt meter movement.

![](images/p264_1.png)

Dùng 5 amp làm dải mở rộng cho movement mẫu của ta, hãy xác định lượng điện trở song song cần thiết để ”shunt” (rẽ nhánh), hay đi vòng, phần lớn dòng điện sao cho chỉ 1 mA đi qua movement khi dòng điện tổng là 5 A:

![](images/p264_2.png)

![](images/p265_1.png)

Từ các giá trị đã cho của dòng điện movement, điện trở movement và dòng điện tổng (cần đo) của mạch, ta có thể xác định điện áp trên meter movement (Ohm’s Law áp dụng cho cột giữa, E=IR):

![](images/p265_2.png)

Biết rằng mạch tạo bởi movement và shunt có cấu hình song song, ta biết điện áp trên movement, shunt và dây đo (tổng) phải như nhau:

![](images/p265_3.png)

Ta cũng biết dòng điện qua shunt phải là hiệu giữa dòng điện tổng (5 amp) và dòng điện qua movement (1 mA), vì các dòng điện nhánh cộng lại trong cấu hình song song:

![](images/p265_4.png)

Sau đó, dùng Ohm’s Law (R=E/I) ở cột bên phải, ta có thể xác định điện trở shunt cần thiết:

![](images/p265_5.png)

Tất nhiên, ta có thể đã tính cùng giá trị nhỉnh hơn 100 milli-ohms (100 mΩ) một chút cho shunt bằng cách tính điện trở tổng (R=E/I; 0.5 volt/5 amp = đúng 100 mΩ), rồi áp dụng ngược công thức điện trở song song, nhưng phép tính sẽ khó hơn:

![](images/p266_1.png)

Trong thực tế, resistor shunt của ammeter thường được bọc bên trong vỏ kim loại bảo vệ của meter, khuất khỏi tầm nhìn. Hãy để ý cấu tạo của ammeter trong ảnh sau:

![](images/p266_2.png)

Ammeter cụ thể này là một thiết bị dùng cho ô tô do Stewart-Warner sản xuất. Dù bản thân meter movement D’Arsonval có lẽ có định mức toàn thang trong khoảng milliamp, cả meter có dải +/- 60 amp. Resistor shunt tạo ra dải dòng điện cao này được bọc trong vỏ kim loại của meter. Cũng hãy để ý rằng với meter cụ thể này, kim nằm giữa ở không amp và có thể chỉ dòng điện ”dương” hoặc dòng điện ”âm”. Khi nối vào mạch sạc pin của ô tô, meter này có thể chỉ trạng thái sạc (electron chảy từ máy phát sang pin) hoặc trạng thái xả (electron chảy từ pin sang các load khác của xe).

Cũng như voltmeter nhiều dải (multiple-range), ammeter có thể có nhiều hơn một dải dùng được bằng cách dùng vài resistor shunt được chuyển mạch bằng một switch nhiều cực (multi-pole):

![](images/p267_1.png)

Hãy để ý rằng các resistor dải được nối qua switch sao cho song song với meter movement, thay vì nối tiếp như trong thiết kế voltmeter. Tất nhiên, switch năm vị trí (five-position) chỉ tiếp xúc với một resistor tại một thời điểm. Mỗi resistor được chọn giá trị tương ứng cho một dải toàn thang (full-scale) khác nhau, dựa trên định mức cụ thể của meter movement (1 mA, 500 Ω).

Với thiết kế meter như vậy, giá trị mỗi resistor được xác định bằng cùng kỹ thuật, dùng dòng điện tổng đã biết, định mức lệch toàn thang (full-scale) của movement và điện trở của movement. Với một ammeter có các dải 100 mA, 1 A, 10 A và 100 A, các điện trở shunt sẽ như sau:

![](images/p267_2.png)

Hãy để ý rằng các giá trị resistor shunt này rất thấp! 5.00005 mΩ là 5.00005 milli-ohms, tức 0.00500005 ohm! Để đạt được những điện trở thấp như vậy, resistor shunt của ammeter thường phải được làm theo yêu cầu (custom-made) từ dây có đường kính tương đối lớn (large-diameter) hoặc các khối kim loại đặc.

Một điều cần lưu ý khi chọn kích cỡ resistor shunt cho ammeter là yếu tố power tiêu tán. Khác với voltmeter, các resistor dải của ammeter phải mang lượng dòng điện lớn. Nếu các resistor shunt đó không được chọn kích cỡ tương ứng, chúng có thể quá nhiệt và bị hư hại, hoặc ít nhất là mất độ chính xác do quá nhiệt. Với meter ví dụ ở trên, power tiêu tán ở chỉ thị toàn thang (full-scale) là (các đường lượn sóng kép (double-squiggly) biểu thị ”xấp xỉ bằng” trong toán học):

![](images/p268_1.png)

Một resistor 1/8 watt sẽ dùng tốt cho R<sub>4</sub>, một resistor 1/2 watt sẽ đủ cho R<sub>3</sub> và một cái 5 watt cho R<sub>2</sub> (dù resistor có xu hướng duy trì độ chính xác dài hạn (long-term) tốt hơn nếu không hoạt động gần power tiêu tán định mức, nên có thể bạn sẽ muốn chọn định mức dư (over-rate) cho resistor R<sub>2</sub> và R<sub>3</sub>), nhưng resistor chính xác 50 watt thực sự là những linh kiện hiếm và đắt. Có thể phải chế tạo một resistor theo yêu cầu làm từ phôi kim loại hoặc dây dày cho R<sub>1</sub> để đáp ứng cả hai yêu cầu điện trở thấp và định mức power cao.

Đôi khi, resistor shunt được dùng kết hợp với voltmeter có điện trở vào cao để đo dòng điện. Trong những trường hợp này, dòng điện qua voltmeter movement đủ nhỏ để được coi là không đáng kể, và điện trở shunt có thể được chọn theo bao nhiêu volt hay millivolt sụt áp sẽ được tạo ra trên mỗi amp dòng điện:

![](images/p268_2.png)

Ví dụ, nếu resistor shunt trong mạch trên được chọn chính xác 1 Ω, sẽ có 1 volt rơi trên nó cho mỗi amp dòng điện qua nó. Khi đó chỉ thị của voltmeter có thể được coi là chỉ thị trực tiếp dòng điện qua shunt. Để đo các dòng điện rất nhỏ, có thể dùng các giá trị điện trở shunt cao hơn để tạo ra nhiều sụt áp hơn trên mỗi đơn vị dòng điện, nhờ đó mở rộng dải dùng được của (volt)meter xuống các lượng dòng điện thấp hơn. Việc dùng voltmeter kết hợp với các điện trở shunt giá trị thấp (low-value) để đo dòng điện là điều thường thấy trong các ứng dụng công nghiệp.

Việc dùng một resistor shunt cùng với voltmeter để đo dòng điện có thể là một mẹo hữu ích để đơn giản hoá việc đo dòng điện thường xuyên trong mạch. Thông thường, để đo dòng điện qua mạch bằng ammeter, mạch sẽ phải bị cắt (ngắt) và ammeter được chèn vào giữa hai đầu dây đã tách, như thế này:

![](images/p269_1.png)

Nếu ta có một mạch cần đo dòng điện thường xuyên, hoặc ta chỉ muốn việc đo dòng điện tiện lợi hơn, có thể đặt một resistor shunt giữa hai điểm đó và để nó ở đó vĩnh viễn, đọc dòng điện bằng voltmeter khi cần mà không làm gián đoạn sự thông mạch của mạch:

![](images/p269_2.png)

Tất nhiên, phải cẩn thận chọn resistor shunt đủ thấp để nó không ảnh hưởng xấu tới hoạt động bình thường của mạch, nhưng điều này nói chung không khó. Kỹ thuật này cũng có thể hữu ích trong phân tích mạch bằng máy tính, khi ta muốn máy tính hiển thị dòng điện qua mạch dưới dạng điện áp (với SPICE, điều này giúp ta tránh được đặc điểm kỳ quặc là đọc ra giá trị dòng điện âm):

![](images/p270_1.png)

```
shunt resistor example circuit
v1 1 0
rshunt 1 2 1
rload 2 0 15k
.dc v1 12 12 1
.print dc v(1,2)
.end

v1            v(1,2)
1.200E+01     7.999E-04
```

Ta sẽ hiểu giá trị điện áp đọc được trên resistor shunt (giữa node 1 và 2 của mạch trong mô phỏng SPICE) trực tiếp là amp, với 7.999E-04 là 0.7999 mA, hay 799.9 µA. Lý tưởng thì 12 volt đặt trực tiếp lên 15 kΩ sẽ cho ta đúng 0.8 mA, nhưng điện trở của shunt làm dòng điện đó giảm đi một chút xíu (như nó sẽ xảy ra trong thực tế). Tuy nhiên, sai số nhỏ xíu như vậy nói chung nằm trong giới hạn độ chính xác chấp nhận được cho cả mô phỏng lẫn mạch thực, nên resistor shunt có thể được dùng để đo dòng điện chính xác trong mọi ứng dụng trừ những ứng dụng khắt khe nhất.

- **ÔN TẬP:**
- Các dải ammeter được tạo ra bằng cách thêm các resistor ”shunt” song song vào mạch movement, tạo ra một phép chia dòng điện chính xác.
- Resistor shunt có thể có power tiêu tán cao, nên hãy cẩn thận khi chọn linh kiện cho những meter như vậy!
- Resistor shunt có thể được dùng kết hợp với voltmeter điện trở cao (high-resistance) cũng như với movement ammeter điện trở thấp (low-resistance), tạo ra sụt áp chính xác cho các lượng dòng điện cho trước. Resistor shunt nên được chọn có giá trị điện trở thấp nhất có thể để giảm thiểu ảnh hưởng của chúng lên mạch cần đo.

## 8.5 Ảnh hưởng của ammeter lên mạch được đo

Cũng như voltmeter, ammeter có xu hướng ảnh hưởng tới lượng dòng điện trong mạch mà chúng được nối vào. Tuy nhiên, khác với voltmeter lý tưởng, ammeter lý tưởng có điện trở trong bằng không, để làm rơi điện áp ít nhất có thể khi electron chảy qua nó. Hãy để ý rằng giá trị điện trở lý tưởng này hoàn toàn ngược với voltmeter. Với voltmeter, ta muốn lấy dòng điện ít nhất có thể từ mạch cần đo. Với ammeter, ta muốn điện áp rơi ít nhất có thể khi dẫn dòng điện.

Đây là một ví dụ cực đoan về ảnh hưởng của ammeter lên mạch:

![](images/p271_1.png)

Khi ammeter được tách khỏi mạch này, dòng điện qua resistor 3 Ω sẽ là 666.7 mA, và dòng điện qua resistor 1.5 Ω sẽ là 1.33 amp. Tuy nhiên, nếu ammeter có điện trở trong 1/2 Ω, và nó được chèn vào một trong các nhánh của mạch này, điện trở của nó sẽ ảnh hưởng nghiêm trọng tới dòng điện nhánh được đo:

![](images/p271_2.png)

Vì thực chất đã làm tăng điện trở nhánh trái từ 3 Ω lên 3.5 Ω, ammeter sẽ đọc 571.43 mA thay vì 666.7 mA. Đặt cùng ammeter đó vào nhánh phải sẽ ảnh hưởng tới dòng điện ở mức còn lớn hơn:

![](images/p272_1.png)

Giờ dòng điện nhánh phải là 1 amp thay vì 1.333 amp, do điện trở tăng thêm khi đưa ammeter vào đường dòng điện.

Khi dùng ammeter tiêu chuẩn nối tiếp với mạch được đo, có thể không thực tế hoặc không khả thi để thiết kế lại meter cho điện trở vào (giữa hai dây đo, lead-to-lead) thấp hơn. Tuy nhiên, nếu ta đang chọn giá trị resistor shunt để đặt vào mạch nhằm đo dòng điện dựa trên sụt áp, và ta được chọn trong một dải điện trở rộng, tốt nhất nên chọn điện trở thấp nhất có thể dùng được cho ứng dụng. Bất kỳ điện trở nào lớn hơn mức cần thiết thì shunt có thể ảnh hưởng xấu tới mạch do thêm điện trở quá mức vào đường dòng điện.

Một cách khéo léo để giảm ảnh hưởng của thiết bị đo dòng điện (current-measuring) lên mạch là dùng chính dây của mạch làm một phần của ammeter movement. Mọi dây mang dòng điện (current-carrying) đều tạo ra một từ trường, có cường độ tỷ lệ thuận với cường độ dòng điện. Bằng cách chế tạo một thiết bị đo cường độ của từ trường đó, có thể tạo ra một ammeter không tiếp xúc (no-contact). Meter như vậy có thể đo dòng điện qua một conductor mà thậm chí không cần tiếp xúc vật lý với mạch, nói gì đến việc cắt sự thông mạch hay chèn thêm điện trở.

![](images/p273_1.png)

Ammeter theo thiết kế này có được chế tạo, và được gọi là meter ”*clamp-on*” (kẹp) vì chúng có ”hàm kẹp” có thể mở ra rồi kẹp quanh một dây của mạch. Ammeter kẹp (Clamp-on) giúp đo dòng điện nhanh và an toàn, đặc biệt trên các mạch công nghiệp công suất cao (high-power). Vì meter clamp-on không chèn thêm điện trở nào vào mạch cần đo, không có sai số nào bị gây ra khi đo dòng điện.

![](images/p273_2.png)

Cơ cấu movement thực tế của ammeter clamp-on gần giống như của thiết bị lá sắt (iron-vane), chỉ khác là không có cuộn dây bên trong để tạo từ trường. Các thiết kế ammeter clamp-on hiện đại hơn dùng một thiết bị phát hiện từ trường nhỏ gọi là *Hall-effect sensor* (cảm biến hiệu ứng Hall) để xác định chính xác cường độ trường. Một số meter clamp-on có mạch khuếch đại điện tử để tạo ra một điện áp nhỏ tỷ lệ với dòng điện trong dây nằm giữa hai hàm kẹp, điện áp nhỏ đó được nối tới một voltmeter để kỹ thuật viên đọc tiện lợi. Như vậy, một bộ clamp-on có thể là một phụ kiện của voltmeter, dùng để đo dòng điện.

Một loại ammeter cảm nhận từ trường (magnetic-field-sensing) kém chính xác hơn kiểu clamp-on được cho thấy trong ảnh sau:

![](images/p274_1.png)

Nguyên lý hoạt động của ammeter này giống hệt kiểu meter clamp-on: từ trường hình tròn bao quanh một conductor mang dòng điện (current-carrying) làm lệch kim của meter, tạo ra chỉ thị trên thang đo. Hãy để ý rằng có hai thang dòng điện trên meter cụ thể này: +/- 75 amp và +/- 400 amp. Hai thang đo này tương ứng với hai bộ khấc ở mặt sau meter. Tuỳ theo conductor mang dòng điện (current-carrying) được đặt vào bộ khấc nào, một cường độ từ trường nhất định sẽ có mức tác động khác nhau lên kim. Thực chất, hai vị trí khác nhau của conductor so với movement đóng vai trò như hai resistor dải khác nhau trong một ammeter kiểu nối trực tiếp (direct-connection).

- **ÔN TẬP:**
- Một ammeter lý tưởng có điện trở bằng không.
- Ammeter ”clamp-on” đo dòng điện qua một dây bằng cách đo cường độ từ trường quanh nó thay vì trở thành một phần của mạch, khiến nó là một ammeter lý tưởng.
- Meter kẹp (Clamp-on) giúp đo dòng điện nhanh và an toàn, vì không có tiếp xúc dẫn điện nào giữa meter và mạch.

## 8.6 Thiết kế ohmmeter

Dù các thiết kế ohmmeter (meter đo điện trở) cơ khí ngày nay hiếm khi được dùng, vì phần lớn đã bị các thiết bị digital thay thế, hoạt động của chúng vẫn hấp dẫn và đáng nghiên cứu.

Tất nhiên, mục đích của ohmmeter là đo điện trở đặt giữa các dây đo của nó. Giá trị điện trở này được chỉ thị qua một meter movement cơ khí hoạt động bằng dòng điện. Vì vậy ohmmeter phải có một nguồn điện áp bên trong để tạo ra dòng điện cần thiết cho movement hoạt động, và cũng phải có các resistor chia dải thích hợp để cho phép đúng lượng dòng điện cần thiết qua movement ở bất kỳ điện trở nào.

Bắt đầu với một mạch movement và pin đơn giản, hãy xem nó sẽ hoạt động thế nào như một ohmmeter:

![](images/p275_1.png)

Khi điện trở là vô cùng (không thông mạch giữa hai dây đo), dòng điện qua meter movement bằng không, và kim chỉ về tận cùng bên trái của thang đo. Về điểm này, chỉ thị của ohmmeter bị ”ngược” vì chỉ thị cực đại (vô cùng) nằm ở bên trái thang đo, trong khi meter đo điện áp và dòng điện có số không ở bên trái thang của chúng.

Nếu hai dây đo của ohmmeter này được nối tắt trực tiếp với nhau (đo không Ω), meter movement sẽ có lượng dòng điện cực đại qua nó, chỉ bị giới hạn bởi điện áp pin và điện trở trong của movement:

![](images/p275_2.png)

Với thế 9 volt của pin và chỉ 500 Ω điện trở movement, dòng điện trong mạch sẽ là 18 mA, vượt xa định mức toàn thang (full-scale) của movement. Dòng điện quá mức như vậy nhiều khả năng sẽ làm hỏng meter.

Không chỉ vậy, tình trạng như thế còn hạn chế tính hữu dụng của thiết bị. Nếu tận cùng bên trái thang (left-of-scale) trên mặt meter biểu thị một lượng điện trở vô cùng, thì tận cùng bên phải thang (right-of-scale) phải biểu thị số không. Hiện tại, thiết kế của ta làm meter movement ”đập kim” mạnh sang phải khi nối điện trở bằng không giữa hai dây đo. Ta cần một cách để movement vừa đúng ghi nhận toàn thang (full-scale) khi hai dây đo được nối tắt với nhau. Việc này được thực hiện bằng cách thêm một điện trở nối tiếp vào mạch của meter:

![](images/p276_1.png)

Để xác định giá trị đúng cho R, ta tính điện trở tổng của mạch cần thiết để giới hạn dòng điện ở 1 mA (độ lệch toàn thang (full-scale) của movement) với thế 9 volt từ pin, rồi lấy con số đó trừ đi điện trở trong của movement:

![](images/p276_2.png)

Giờ giá trị đúng cho R đã được tính, ta vẫn còn vấn đề về dải đo của meter. Ở bên trái thang đo ta có ”vô cùng” và ở bên phải ta có số không. Ngoài việc bị ”ngược” so với thang đo của voltmeter và ammeter, thang này còn lạ vì nó đi từ không có gì tới tất cả, thay vì từ không có gì tới một giá trị hữu hạn (như 10 volt, 1 amp, v.v.). Người ta có thể dừng lại tự hỏi: ”giữa thang (middle-of-scale) biểu thị gì? Con số nào nằm đúng giữa không và vô cùng?” Vô cùng không chỉ là một lượng *rất lớn*: nó là một đại lượng không thể tính được, lớn hơn bất kỳ con số xác định nào. Nếu chỉ thị nửa thang (half-scale) trên bất kỳ loại meter nào khác biểu thị 1/2 giá trị dải toàn thang (full-scale), thì một nửa của vô cùng trên thang ohmmeter là gì?

Lời giải cho nghịch lý này là *thang logarit* (*logarithmic scale*). Nói đơn giản, thang đo của ohmmeter không tiến đều từ không tới vô cùng khi kim quét từ phải sang trái. Đúng hơn, thang bắt đầu ”giãn ra” ở phía bên phải (right-hand), với các giá trị điện trở kế tiếp ngày càng sát nhau hơn về phía bên trái thang:

![](images/p277_1.png)

Không thể tiến tới vô cùng theo kiểu tuyến tính (đều đặn), vì thang sẽ *không bao giờ* tới được đó! Với thang logarit, lượng điện trở trải ra trên một khoảng cách cho trước trên thang tăng dần khi thang tiến về vô cùng, khiến vô cùng trở thành một mục tiêu đạt được.

Tuy nhiên, ta vẫn còn câu hỏi về dải đo cho ohmmeter của mình. Giá trị điện trở nào giữa hai dây đo sẽ làm kim lệch đúng 1/2 thang? Nếu ta biết movement có định mức toàn thang (full-scale) 1 mA, thì 0.5 mA (500 µA) phải là giá trị cần cho độ lệch nửa thang (half-scale). Theo thiết kế của ta với pin 9 volt làm nguồn, ta có:

![](images/p277_2.png)

Với điện trở trong của movement 500 Ω và resistor dải nối tiếp 8.5 kΩ, còn lại 9 kΩ cho điện trở cần đo bên ngoài (giữa hai dây đo, lead-to-lead) ở 1/2 thang. Nói cách khác, điện trở cần đo cho độ lệch 1/2 thang trong ohmmeter có giá trị bằng tổng điện trở nối tiếp (bên trong) của mạch meter.

Dùng Ohm’s Law thêm vài lần nữa, ta cũng có thể xác định giá trị điện trở cần đo cho độ lệch 1/4 và 3/4 thang:

Độ lệch 1/4 thang (dòng điện meter 0.25 mA):

![](images/p278_1.png)

Độ lệch 3/4 thang (dòng điện meter 0.75 mA):

![](images/p278_2.png)

Vậy, thang đo của ohmmeter này trông đại loại như sau:

![](images/p278_3.png)

Một vấn đề lớn của thiết kế này là nó phụ thuộc vào điện áp pin ổn định để đọc điện trở chính xác. Nếu điện áp pin giảm (như mọi pin hoá học đều vậy theo thời gian và mức sử dụng), thang ohmmeter sẽ mất độ chính xác. Với resistor dải nối tiếp có giá trị không đổi 8.5 kΩ và điện áp pin giảm, meter sẽ không còn lệch toàn thang (full-scale) sang phải khi hai dây đo được nối tắt với nhau (0 Ω). Tương tự, một điện trở cần đo 9 kΩ sẽ không làm kim lệch đúng 1/2 thang với điện áp pin thấp hơn.

Có những kỹ thuật thiết kế dùng để bù cho điện áp pin thay đổi, nhưng chúng không giải quyết hoàn toàn vấn đề và cùng lắm chỉ được coi là gần đúng. Vì lý do này, và vì thang logarit, loại ohmmeter này không bao giờ được coi là thiết bị chính xác.

Một lưu ý cuối cùng cần nhắc về ohmmeter: chúng chỉ hoạt động đúng khi đo điện trở không được cấp điện bởi nguồn điện áp hay dòng điện nào. Nói cách khác, bạn không thể đo điện trở bằng ohmmeter trên một mạch ”có điện”! Lý do đơn giản: chỉ thị chính xác của ohmmeter phụ thuộc vào việc nguồn điện áp duy nhất là pin bên trong của nó. Sự có mặt của bất kỳ điện áp nào trên linh kiện cần đo sẽ gây nhiễu hoạt động của ohmmeter. Nếu điện áp đủ lớn, nó thậm chí có thể làm hỏng ohmmeter.

- **ÔN TẬP:**
- Ohmmeter chứa nguồn điện áp bên trong để cấp điện khi đo điện trở.
- Thang đo của ohmmeter analog bị ”ngược” so với thang của voltmeter hay ammeter, kim movement chỉ điện trở bằng không ở toàn thang (full-scale) và điện trở vô cùng khi ở trạng thái nghỉ.
- Ohmmeter analog cũng có thang logarit, ”giãn ra” ở đầu thấp của thang và ”nén lại” ở đầu cao để có thể trải từ không tới điện trở vô cùng.
- Ohmmeter analog không phải là thiết bị chính xác.
- Ohmmeter *không bao giờ* được nối vào một mạch đang có điện (tức là mạch có nguồn điện áp riêng). Bất kỳ điện áp nào đặt vào dây đo của ohmmeter sẽ làm giá trị đọc của nó mất hiệu lực.

## 8.7 Ohmmeter điện áp cao

Phần lớn ohmmeter theo thiết kế ở mục trước dùng một pin điện áp tương đối thấp, thường là chín volt hoặc ít hơn. Điều này hoàn toàn đủ để đo các điện trở dưới vài mega-ohms (MΩ), nhưng khi cần đo các điện trở cực cao, một pin 9 volt không đủ để tạo ra đủ dòng điện làm hoạt động một meter movement điện cơ.

Ngoài ra, như đã bàn ở một chương trước, điện trở không phải lúc nào cũng là một đại lượng ổn định (tuyến tính). Điều này đặc biệt đúng với các phi kim (non-metals). Hãy nhớ lại đồ thị dòng điện theo điện áp cho một khe không khí nhỏ (dưới một inch):

![](images/p280_1.png)

Dù đây là một ví dụ cực đoan về dẫn điện phi tuyến, các chất khác cũng thể hiện tính chất cách điện/dẫn điện tương tự khi chịu điện áp cao. Hiển nhiên, một ohmmeter dùng pin điện áp thấp (low-voltage) làm nguồn điện không thể đo điện trở ở thế ion hoá của một chất khí, hay ở điện áp đánh thủng của một insulator. Nếu cần đo những giá trị điện trở như vậy, chỉ có ohmmeter điện áp cao (high-voltage) mới đáp ứng được.

Phương pháp trực tiếp nhất để đo điện trở ở điện áp cao (high-voltage) chỉ đơn giản là thay một pin điện áp cao hơn vào cùng thiết kế ohmmeter cơ bản đã tìm hiểu trước đó:

![](images/p280_2.png)

Tuy nhiên, biết rằng điện trở của một số vật liệu có xu hướng thay đổi theo điện áp đặt vào, sẽ có lợi nếu có thể điều chỉnh điện áp của ohmmeter này để đo điện trở trong các điều kiện khác nhau:

![](images/p281_1.png)

Không may, điều này sẽ tạo ra vấn đề hiệu chuẩn cho meter. Nếu meter movement lệch toàn thang (full-scale) với một lượng dòng điện nhất định qua nó, dải toàn thang (full-scale) tính bằng ohm của meter sẽ thay đổi khi điện áp nguồn thay đổi. Hãy tưởng tượng nối một điện trở ổn định qua hai dây đo của ohmmeter này trong khi thay đổi điện áp nguồn: khi điện áp tăng, sẽ có nhiều dòng điện hơn qua meter movement, do đó độ lệch lớn hơn. Thứ ta thực sự cần là một meter movement cho độ lệch nhất quán, ổn định với bất kỳ giá trị điện trở ổn định nào được đo, bất kể điện áp đặt vào.

Để đạt mục tiêu thiết kế này cần một meter movement đặc biệt, loại riêng có ở *megohmmeter*, hay *megger*, như tên gọi của các thiết bị này.

![](images/p281_2.png)

Các khối chữ nhật được đánh số trong hình minh hoạ trên là các hình biểu diễn mặt cắt ngang (cross-sectional) của các cuộn dây. Cả ba cuộn dây này đều chuyển động cùng cơ cấu kim. Không có cơ cấu lò xo nào để đưa kim về một vị trí định sẵn. Khi movement không được cấp điện, kim sẽ ”trôi” ngẫu nhiên. Các cuộn dây được nối về điện như sau:

![](images/p282_1.png)

Khi có điện trở vô cùng giữa hai dây đo (hở mạch), sẽ không có dòng điện qua cuộn 1, chỉ qua cuộn 2 và 3. Khi được cấp điện, các cuộn này cố tự định tâm trong khe giữa hai cực nam châm, đẩy kim hết về bên phải thang nơi nó chỉ vào ”vô cùng”.

![](images/p282_2.png)

Bất kỳ dòng điện nào qua cuộn 1 (qua một điện trở cần đo nối giữa hai dây đo) đều có xu hướng đẩy kim về bên trái thang, trở về số không. Các giá trị resistor bên trong của meter movement được hiệu chuẩn sao cho khi hai dây đo được nối tắt với nhau, kim lệch đúng tới vị trí 0 Ω.

Vì mọi thay đổi điện áp pin sẽ ảnh hưởng tới mô-men xoắn do *cả hai* bộ cuộn dây tạo ra (cuộn 2 và 3, đẩy kim sang phải, và cuộn 1, đẩy kim sang trái), các thay đổi đó sẽ không ảnh hưởng gì tới việc hiệu chuẩn của movement. Nói cách khác, độ chính xác của movement ohmmeter này không bị ảnh hưởng bởi điện áp pin: một lượng điện trở cần đo nhất định sẽ tạo ra một độ lệch kim nhất định, bất kể điện áp pin nhiều hay ít.

Ảnh hưởng duy nhất mà sự thay đổi điện áp có thể gây ra lên chỉ thị của meter là mức độ điện trở cần đo thay đổi theo điện áp đặt vào. Vì vậy, nếu ta dùng megger để đo điện trở của một đèn phóng điện khí (gas-discharge), nó sẽ đọc điện trở rất cao (kim ở tận cùng bên phải thang) ở điện áp thấp và điện trở thấp (kim di chuyển về bên trái thang) ở điện áp cao. Đây chính xác là điều ta mong đợi ở một ohmmeter điện áp cao (high-voltage) tốt: cho chỉ thị chính xác về điện trở của đối tượng trong các hoàn cảnh khác nhau.

Để an toàn tối đa, phần lớn megger được trang bị máy phát quay tay (hand-crank) để tạo ra điện áp DC cao (tới 1000 volt). Nếu người vận hành meter bị giật bởi điện áp cao, tình trạng sẽ tự khắc phục (self-correcting), vì họ sẽ tự nhiên ngừng quay máy phát! Đôi khi một ”ly hợp trượt” (”slip clutch”) được dùng để ổn định tốc độ máy phát trong các điều kiện quay khác nhau, để tạo ra điện áp khá ổn định dù quay nhanh hay chậm. Có nhiều mức điện áp đầu ra từ máy phát, chọn bằng một switch chọn.

Một megger quay tay (hand-crank) đơn giản được cho thấy trong ảnh này:

![](images/p283_1.png)

Một số megger chạy pin (battery-powered) để có điện áp đầu ra chính xác hơn. Vì lý do an toàn, các megger này được kích hoạt bằng một switch nút nhấn tiếp xúc tạm thời (momentary-contact), để switch không thể bị để ở vị trí ”on” và gây nguy cơ điện giật đáng kể cho người vận hành meter.

Megger thực có ba cực nối, ghi là *Line*, *Earth* và *Guard*. Sơ đồ khá giống phiên bản đơn giản hoá đã trình bày trước đó:

![](images/p284_1.png)

Điện trở được đo giữa cực Line và Earth, nơi dòng điện sẽ đi qua cuộn 1. Cực ”Guard” được cung cấp cho các tình huống thử đặc biệt khi một điện trở phải được cách ly khỏi điện trở khác. Hãy lấy ví dụ tình huống này, khi cần thử điện trở cách điện trong một cáp hai dây (two-wire):

![](images/p284_2.png)

Để đo điện trở cách điện từ một conductor ra mặt ngoài của cáp, ta cần nối dây ”Line” của megger vào một trong các conductor và nối dây ”Earth” của megger vào một sợi dây quấn quanh vỏ bọc cáp:

![](images/p285_1.png)

Trong cấu hình này, megger lẽ ra sẽ đọc điện trở giữa một conductor và vỏ bọc ngoài. Có đúng vậy không? Nếu ta vẽ một sơ đồ mạch biểu diễn mọi điện trở cách điện bằng ký hiệu resistor, những gì ta có trông như sau:

![](images/p285_2.png)

Thay vì chỉ đo điện trở của conductor thứ hai với vỏ bọc (R<sub>c2−s</sub>), thứ ta thực sự đo là điện trở đó song song với tổ hợp nối tiếp của điện trở giữa hai conductor (conductor-to-conductor) (R<sub>c1−c2</sub>) và của conductor thứ nhất với vỏ bọc (R<sub>c1−s</sub>). Nếu ta không quan tâm tới điều này, ta có thể tiến hành thử với cấu hình như vậy. Nếu ta muốn đo *chỉ* điện trở giữa conductor thứ hai và vỏ bọc (R<sub>c2−s</sub>), thì ta cần dùng cực ”Guard” của megger:

![](images/p286_1.png)

Giờ sơ đồ mạch trông như sau:

![](images/p286_2.png)

Nối cực ”Guard” vào conductor thứ nhất đặt hai conductor ở thế gần như bằng nhau. Khi có rất ít hoặc không có điện áp giữa chúng, điện trở cách điện gần như vô cùng, và do đó sẽ không có dòng điện *giữa* hai conductor. Vì vậy, chỉ thị điện trở của megger sẽ hoàn toàn dựa trên dòng điện qua lớp cách điện của conductor thứ hai, qua vỏ bọc cáp, và tới sợi dây quấn quanh, chứ không phải dòng điện rò qua lớp cách điện của conductor thứ nhất.

Megger là thiết bị hiện trường: tức là chúng được thiết kế để mang theo được và được kỹ thuật viên vận hành tại công trường dễ dàng như một ohmmeter thông thường. Chúng rất hữu ích để kiểm tra các hỏng hóc ”chập” điện trở cao (high-resistance) giữa các dây do lớp cách điện bị ẩm hoặc xuống cấp. Vì dùng điện áp cao như vậy, chúng không bị ảnh hưởng nhiều bởi điện áp lạc (điện áp dưới 1 volt sinh ra do phản ứng điện hoá giữa các conductor, hoặc bị ”cảm ứng” bởi các từ trường lân cận) như các ohmmeter thông thường.

Để thử lớp cách điện của dây kỹ lưỡng hơn, người ta dùng một ohmmeter điện áp cao (high-voltage) khác thường được gọi là máy thử *hi-pot*. Các thiết bị chuyên dụng này tạo ra điện áp vượt quá 1 kV, và có thể được dùng để thử hiệu quả cách điện của dầu, sứ cách điện, và thậm chí tính toàn vẹn của các thiết bị điện áp cao (high-voltage) khác. Vì có khả năng tạo ra điện áp cao như vậy, chúng phải được vận hành hết sức cẩn thận, và chỉ bởi nhân viên được đào tạo.

Cần lưu ý rằng máy thử hi-pot và thậm chí megger (trong một số điều kiện nhất định) có khả năng *làm hỏng* lớp cách điện của dây nếu dùng sai. Một khi vật liệu cách điện đã bị *đánh thủng* do đặt điện áp quá mức, khả năng cách điện của nó sẽ bị suy giảm. Một lần nữa, các thiết bị này chỉ được dùng bởi nhân viên được đào tạo.

## 8.8 Multimeter

Vì một meter movement thông thường có thể được làm cho hoạt động như voltmeter, ammeter hay ohmmeter chỉ bằng cách nối nó với các mạng resistor bên ngoài khác nhau, hẳn là hợp lý khi một meter đa năng (multi-purpose) (”multimeter”) có thể được thiết kế trong một thiết bị với (các) switch và resistor thích hợp.

Với công việc điện tử nói chung, multimeter là thiết bị được ưa chuộng nhất. Không thiết bị nào khác có thể làm được nhiều như vậy với chi phí linh kiện ít như vậy và vận hành đơn giản tinh tế như vậy. Cũng như phần lớn mọi thứ trong thế giới điện tử, sự ra đời của các linh kiện bán dẫn (solid-state) như transistor đã cách mạng hoá cách làm mọi việc, và thiết kế multimeter cũng không ngoại lệ. Tuy nhiên, để giữ đúng trọng tâm của chương này vào công nghệ meter analog (”kiểu cũ”, ”old-fashioned”), tôi sẽ cho bạn xem vài meter thời tiền transistor (pre-transistor).

![](images/p287_1.png)

Thiết bị trên là một multimeter analog cầm tay điển hình, có các dải đo điện áp, dòng điện và điện trở. Hãy để ý nhiều thang trên mặt meter movement cho các dải và chức năng khác nhau chọn bằng switch xoay. Các dây để nối thiết bị này vào mạch (”dây đo”) được cắm vào hai jack đồng (lỗ cắm) ở giữa phía dưới (bottom-center) mặt meter có ghi ”- TEST +”, đen và đỏ.

![](images/p288_1.png)

Multimeter này (nhãn hiệu Barnett) có cách tiếp cận thiết kế hơi khác so với thiết bị trước. Hãy để ý rằng switch chọn xoay có ít vị trí hơn meter trước, nhưng cũng có nhiều jack hơn nhiều để cắm dây đo. Mỗi jack đó được ghi một con số chỉ dải toàn thang (full-scale) tương ứng của meter.

![](images/p288_2.png)

Cuối cùng, đây là ảnh một multimeter digital. Hãy để ý rằng meter movement quen thuộc đã được thay bằng một màn hình hiển thị trống màu xám (gray-colored). Khi được cấp điện, các chữ số xuất hiện trong vùng màn hình đó, hiển thị lượng điện áp, dòng điện hay điện trở đang được đo. Nhãn hiệu và model meter digital cụ thể này có một switch chọn xoay và bốn jack để cắm dây đo. Hai dây – một đỏ và một đen – được cho thấy đang cắm vào meter.

Xem kỹ meter này sẽ thấy một jack ”common” cho dây đo đen và ba jack khác cho dây đo đỏ. Jack mà dây đỏ đang cắm được ghi cho đo điện áp và điện trở, còn hai jack kia được ghi cho đo dòng điện (A, mA và µA). Đây là một đặc điểm thiết kế khôn ngoan của multimeter, buộc người dùng phải chuyển phích dây đo từ jack này sang jack khác để chuyển từ chức năng đo điện áp sang chức năng đo dòng điện. Sẽ là nguy hiểm nếu meter đặt ở chế độ đo dòng điện trong khi được nối qua một nguồn điện áp đáng kể vì điện trở vào thấp, và việc buộc phải chuyển phích dây đo thay vì chỉ gạt switch chọn sang vị trí khác giúp đảm bảo meter không bị vô tình đặt sang đo dòng điện.

Hãy để ý rằng switch chọn vẫn có các vị trí khác nhau cho đo điện áp và đo dòng điện, nên để chuyển giữa hai chế độ đo này, người dùng phải chuyển vị trí của dây đo đỏ *và* xoay switch chọn sang vị trí khác.

Cũng hãy để ý rằng cả switch chọn lẫn các jack đều không ghi dải đo. Nói cách khác, không có dải ”100 volt” hay ”10 volt” hay ”1 volt” (hay bất kỳ bậc dải tương đương nào) trên meter này. Đúng hơn, meter này là loại ”autoranging” (tự chọn dải), nghĩa là nó tự động chọn dải thích hợp cho đại lượng đang đo. Autoranging là tính năng chỉ có ở meter digital, nhưng không phải meter digital nào cũng có.

Không có hai model multimeter nào được thiết kế để hoạt động giống hệt nhau, ngay cả khi chúng do cùng một công ty sản xuất. Để hiểu đầy đủ hoạt động của bất kỳ multimeter nào, phải tham khảo sách hướng dẫn sử dụng.

Đây là sơ đồ của một volt/ammeter analog đơn giản:

![](images/p289_1.png)

Ở ba vị trí dưới (ngược chiều kim đồng hồ nhất, most counter-clockwise) của switch, meter movement được nối với các jack **Common** và **V** qua một trong ba resistor dải nối tiếp khác nhau (R<sub>multiplier1</sub> tới R<sub>multiplier3</sub>), và do đó hoạt động như voltmeter. Ở vị trí thứ tư, meter movement được nối song song với resistor shunt, và do đó hoạt động như ammeter cho bất kỳ dòng điện nào đi vào jack **common** và đi ra jack **A**. Ở vị trí cuối cùng (theo chiều kim đồng hồ xa nhất), meter movement được tách khỏi cả hai jack đỏ, nhưng bị nối tắt (short-circuited) qua switch. Việc nối tắt (short-circuiting) này tạo ra hiệu ứng hãm lên kim, bảo vệ khỏi hư hại do va đập cơ học khi meter được cầm và di chuyển.

Nếu muốn có chức năng ohmmeter trong thiết kế multimeter này, có thể thay nó vào một trong ba dải điện áp như sau:

![](images/p290_1.png)

Với cả ba chức năng cơ bản, multimeter này cũng có thể được gọi là *volt-ohm-milliammeter*.

Việc đọc giá trị từ một multimeter analog khi có rất nhiều dải mà chỉ có một meter movement có thể có vẻ đáng ngại với kỹ thuật viên mới. Trên một multimeter analog, meter movement được đánh dấu nhiều thang, mỗi thang dùng được cho ít nhất một nấc dải. Đây là ảnh chụp cận cảnh (close-up) thang đo của multimeter Barnett đã thấy trước đó trong mục này:

![](images/p291_1.png)

Hãy để ý rằng có ba loại thang trên mặt meter này: một thang màu xanh lá cho điện trở ở trên cùng, một bộ thang màu đen cho điện áp và dòng điện DC ở giữa, và một bộ thang màu xanh dương cho điện áp và dòng điện AC ở dưới cùng. Cả thang DC và AC đều có ba thang con (sub-scales), một thang từ 0 tới 2.5, một thang từ 0 tới 5, và một thang từ 0 tới 10. Người vận hành meter phải chọn thang nào khớp nhất với nấc switch dải và vị trí cắm phích để hiểu đúng chỉ thị của meter.

Multimeter cụ thể này có vài dải đo điện áp cơ bản: 2.5 volt, 10 volt, 50 volt, 250 volt, 500 volt và 1000 volt. Khi dùng bộ mở rộng dải điện áp ở trên đỉnh multimeter, có thể đo điện áp tới 5000 volt. Giả sử người vận hành meter chọn chuyển meter sang chức năng ”volt” và cắm dây đo đỏ vào jack 10 volt. Để hiểu vị trí kim, họ sẽ phải đọc thang kết thúc bằng số ”10”. Tuy nhiên, nếu họ chuyển phích đo đỏ sang jack 250 volt, họ sẽ đọc chỉ thị của meter trên thang kết thúc bằng ”2.5”, nhân chỉ thị trực tiếp với 100 để tìm điện áp đo được là bao nhiêu.

Nếu đo dòng điện bằng meter này, phích đỏ được cắm vào một jack khác và dải được chọn bằng switch xoay. Ảnh cận cảnh (close-up) này cho thấy switch đặt ở vị trí 2.5 mA:

![](images/p292_1.png)

Hãy để ý rằng mọi dải dòng điện đều là bội số luỹ thừa của mười (power-of-ten) của ba dải thang trên mặt meter: 2.5, 5 và 10. Ở một số nấc dải, như 2.5 mA chẳng hạn, chỉ thị của meter có thể đọc trực tiếp trên thang 0 tới 2.5. Với các nấc dải khác (250 µA, 50 mA, 100 mA và 500 mA), chỉ thị của meter phải được đọc trên thang thích hợp rồi nhân với 10 hoặc 100 để có con số thực. Dải dòng điện cao nhất có trên meter này đạt được khi switch xoay ở vị trí 2.5/10 amp. Việc phân biệt giữa 2.5 amp và 10 amp được thực hiện bằng vị trí phích đo đỏ: một jack ”10 amp” đặc biệt cạnh jack đo dòng điện (current-measuring) thông thường cung cấp một vị trí cắm thay thế để chọn dải cao hơn.

Tất nhiên, điện trở tính bằng ohm được đọc trên một thang logarit ở trên cùng mặt meter. Nó bị ”ngược”, giống như mọi ohmmeter analog chạy pin (battery-operated), với số không ở phía bên phải (right-hand) mặt meter và vô cùng ở phía bên trái (left-hand). Trên multimeter cụ thể này chỉ có một jack cho ”ohm”, nên các dải đo điện trở (resistance-measuring) khác nhau phải được chọn bằng switch xoay. Hãy để ý trên switch có năm nấc ”multiplier” khác nhau để đo điện trở: Rx1, Rx10, Rx100, Rx1000 và Rx10000. Đúng như bạn có thể đoán, chỉ thị của meter được tính bằng cách nhân vị trí kim bất kỳ hiện trên mặt meter với hệ số nhân luỹ thừa của mười (power-of-ten) đặt bằng switch xoay.

## 8.9 Đo điện trở Kelvin (4 dây, 4-wire)

Giả sử ta muốn đo điện trở của một linh kiện nằm cách ohmmeter một khoảng đáng kể. Tình huống như vậy sẽ có vấn đề, vì ohmmeter đo *mọi* điện trở trong vòng mạch, bao gồm điện trở của các dây (R<sub>wire</sub>) nối ohmmeter với linh kiện đang được đo (R<sub>subject</sub>):

![](images/p292_2.png)

Thông thường, điện trở dây rất nhỏ (chỉ vài ohm trên hàng trăm feet, chủ yếu tuỳ thuộc vào cỡ (kích thước) dây), nhưng nếu dây nối rất dài, và/hoặc linh kiện cần đo vốn có điện trở rất thấp, sai số đo do điện trở dây gây ra sẽ đáng kể.

Một phương pháp khéo léo để đo điện trở đối tượng trong tình huống như thế này là dùng cả ammeter và voltmeter. Ta biết từ Ohm’s Law rằng điện trở bằng điện áp chia cho dòng điện (R = E/I). Vì vậy, ta có thể xác định điện trở của linh kiện đối tượng nếu ta đo dòng điện đi qua nó và điện áp rơi trên nó:

![](images/p293_1.png)

Dòng điện như nhau tại mọi điểm trong mạch, vì nó là một vòng nối tiếp. Tuy nhiên, vì ta chỉ đo điện áp rơi trên điện trở đối tượng (chứ không phải điện trở của dây), điện trở tính được chỉ phản ánh riêng điện trở của linh kiện đối tượng (R<sub>subject</sub>).

Tuy nhiên, mục tiêu của ta là đo điện trở đối tượng này *từ xa*, nên voltmeter phải đặt ở đâu đó gần ammeter, nối qua điện trở đối tượng bằng một cặp dây khác có điện trở:

![](images/p293_2.png)

Thoạt nhìn có vẻ như ta đã mất hết lợi thế của cách đo điện trở này, vì giờ voltmeter phải đo điện áp qua một cặp dây dài (có điện trở), đưa điện trở lạc trở lại mạch đo. Tuy nhiên, khi xem xét kỹ hơn sẽ thấy chẳng mất gì cả, vì dây của voltmeter mang dòng điện cực nhỏ. Do đó, những đoạn dây dài nối voltmeter qua điện trở đối tượng sẽ làm rơi lượng điện áp không đáng kể, khiến chỉ thị của voltmeter gần như giống hệt khi nó được nối trực tiếp qua điện trở đối tượng:

![](images/p294_1.png)

Bất kỳ điện áp nào rơi trên các dây chính mang dòng điện (current-carrying) sẽ không được voltmeter đo, nên hoàn toàn không ảnh hưởng tới phép tính điện trở. Độ chính xác đo có thể được cải thiện hơn nữa nếu dòng điện của voltmeter được giữ ở mức tối thiểu, bằng cách dùng một movement chất lượng cao (high-quality) (dòng điện toàn thang (full-scale) thấp) và/hoặc một hệ thống potentiometric (null-balance).

Phương pháp đo tránh được sai số do điện trở dây này được gọi là phương pháp *Kelvin*, hay *4 dây* (*4-wire*). Các kẹp nối đặc biệt gọi là *Kelvin clip* được chế tạo để thuận tiện cho kiểu kết nối này qua một điện trở đối tượng:

![](images/p294_2.png)

Ở các kẹp kiểu ”alligator” thông thường, hai nửa hàm kẹp chung về điện với nhau, thường được nối tại điểm bản lề. Ở Kelvin clip, hai nửa hàm được cách điện với nhau tại điểm bản lề, chỉ tiếp xúc ở đầu mút nơi chúng kẹp vào dây hay cực của đối tượng đang được đo. Do đó, dòng điện qua các nửa hàm ”C” (”current”, dòng điện) không đi qua các nửa hàm ”P” (”potential”, hay *điện áp*), và sẽ không tạo ra sụt áp gây sai số (error-inducing) nào dọc theo chúng:

![](images/p295_1.png)

Cùng nguyên tắc dùng các điểm tiếp xúc khác nhau cho việc dẫn dòng điện và đo điện áp được dùng trong các resistor shunt chính xác để đo lượng dòng điện lớn. Như đã bàn trước đây, resistor shunt hoạt động như thiết bị đo dòng điện bằng cách làm rơi một lượng điện áp chính xác cho mỗi amp dòng điện qua chúng, sụt áp được đo bằng voltmeter. Theo nghĩa này, một resistor shunt chính xác ”chuyển đổi” một giá trị dòng điện thành một giá trị điện áp tỷ lệ. Do đó, có thể đo chính xác dòng điện bằng cách đo điện áp rơi trên shunt:

![](images/p295_2.png)

Đo dòng điện bằng resistor shunt và voltmeter đặc biệt phù hợp (well-suited) cho các ứng dụng có dòng điện có độ lớn đặc biệt lớn. Trong những ứng dụng như vậy, điện trở của resistor shunt nhiều khả năng ở cỡ milliohm hoặc microohm, để chỉ có một lượng điện áp vừa phải rơi trên nó ở dòng điện đầy đủ. Điện trở thấp như vậy tương đương với điện trở mối nối dây, nghĩa là việc đo điện áp trên một shunt như vậy phải được thực hiện theo cách tránh ghi nhận điện áp rơi trên các mối nối dây mang dòng điện (current-carrying), kẻo gây ra sai số đo rất lớn. Để voltmeter chỉ đo điện áp rơi trên chính điện trở shunt, không có điện áp lạc nào bắt nguồn từ điện trở dây hay mối nối, shunt thường được trang bị *bốn* cực nối:

![](images/p296_1.png)

Trong các ứng dụng đo lường học (*metrology = ”khoa học về đo lường”*), nơi độ chính xác là tối quan trọng, các resistor ”chuẩn” có độ chính xác cao cũng được trang bị bốn cực: hai cực để mang dòng điện đo, và hai cực để truyền sụt áp của resistor tới voltmeter. Bằng cách này, voltmeter chỉ đo điện áp rơi trên chính điện trở chính xác, không có điện áp lạc nào rơi trên các dây mang dòng điện (current-carrying) hay điện trở mối nối dây với cực (wire-to-terminal).

Ảnh sau cho thấy một resistor chuẩn chính xác có giá trị 1 Ω nhúng trong bể dầu được điều khiển nhiệt độ (temperature-controlled) cùng với vài resistor chuẩn khác. Hãy để ý hai cực lớn ở ngoài cho dòng điện, và hai cực nối nhỏ cho điện áp:

![](images/p296_2.png)

Đây là một resistor chuẩn khác, cũ hơn (thời tiền World War II, pre-World War II), do Đức sản xuất. Thiết bị này có điện trở 0.001 Ω, và một lần nữa có thể thấy bốn điểm nối cực là các núm màu đen (các tấm kim loại bên dưới mỗi núm để nối trực tiếp kim loại với kim loại (metal-to-metal) với dây), hai núm lớn để cố định các dây mang dòng điện (current-carrying), và hai núm nhỏ hơn để cố định các dây voltmeter (”potential”):

![](images/p297_1.png)

Xin gửi lời cảm ơn tới Fluke Corporation ở Everett, Washington vì đã cho phép tôi chụp ảnh những resistor chuẩn đắt tiền và khá hiếm này trong phòng thí nghiệm chuẩn sơ cấp của họ.

Cần lưu ý rằng việc đo điện trở dùng *cả* ammeter và voltmeter chịu sai số cộng dồn. Vì độ chính xác của cả hai thiết bị đều ảnh hưởng tới kết quả cuối cùng, độ chính xác đo tổng thể có thể kém hơn từng thiết bị xét riêng. Ví dụ, nếu ammeter chính xác tới +/- 1% và voltmeter cũng chính xác tới +/- 1%, bất kỳ phép đo nào phụ thuộc vào chỉ thị của cả hai thiết bị có thể sai tới +/- 2%.

Có thể đạt độ chính xác cao hơn bằng cách thay ammeter bằng một resistor chuẩn, dùng làm shunt đo dòng điện (current-measuring). Vẫn sẽ có sai số cộng dồn giữa resistor chuẩn và voltmeter dùng để đo sụt áp, nhưng sai số này sẽ nhỏ hơn so với bố trí voltmeter + ammeter vì độ chính xác điển hình của resistor chuẩn vượt xa độ chính xác điển hình của ammeter. Dùng Kelvin clip để nối với điện trở đối tượng, mạch trông đại loại như sau:

![](images/p298_1.png)

Mọi dây mang dòng điện (current-carrying) trong mạch trên được vẽ ”đậm”, để dễ phân biệt với các dây nối voltmeter qua cả hai điện trở (R<sub>subject</sub> và R<sub>standard</sub>). Lý tưởng nhất là dùng một voltmeter potentiometric để đảm bảo dòng điện qua các dây ”potential” ít nhất có thể.

## 8.10 Mạch cầu

Không tài liệu nào về đo điện có thể được gọi là đầy đủ nếu thiếu một mục về mạch cầu. Những mạch khéo léo này dùng một meter null-balance để so sánh hai điện áp, giống như cân đĩa phòng thí nghiệm so sánh hai khối lượng và chỉ ra khi nào chúng bằng nhau. Khác với mạch ”potentiometer” dùng để đơn giản là đo một điện áp chưa biết, mạch cầu có thể được dùng để đo đủ loại giá trị điện, trong đó không thể không kể tới điện trở.

Mạch cầu tiêu chuẩn, thường được gọi là *Wheatstone bridge* (cầu Wheatstone), trông đại loại như sau:

![](images/p298_2.png)

Khi điện áp giữa điểm 1 và phía âm của pin bằng điện áp giữa điểm 2 và phía âm của pin, null detector sẽ chỉ số không và cầu được nói là ”cân bằng”. Trạng thái cân bằng của cầu chỉ phụ thuộc vào các tỷ số R<sub>a</sub>/R<sub>b</sub> và R<sub>1</sub>/R<sub>2</sub>, và hoàn toàn không phụ thuộc vào điện áp nguồn cấp (pin). Để đo điện trở bằng Wheatstone bridge, một điện trở chưa biết được nối vào vị trí của R<sub>a</sub> hoặc R<sub>b</sub>, còn ba resistor kia là các linh kiện chính xác có giá trị đã biết. Bất kỳ resistor nào trong ba resistor kia cũng có thể được thay thế hoặc điều chỉnh cho tới khi cầu cân bằng, và khi đã đạt cân bằng, giá trị resistor chưa biết có thể được xác định từ các tỷ số của các điện trở đã biết.

Một yêu cầu để đây là một hệ thống đo là phải có một bộ resistor biến đổi có điện trở được biết chính xác, để làm chuẩn tham chiếu. Ví dụ, nếu ta nối một mạch cầu để đo một điện trở chưa biết R<sub>x</sub>, ta sẽ phải biết giá trị *chính xác* của ba resistor kia khi cân bằng để xác định giá trị của R<sub>x</sub>:

![](images/p299_1.png)

Mỗi điện trở trong bốn điện trở của mạch cầu được gọi là một *nhánh cầu* (*arm*). Resistor nối tiếp với điện trở chưa biết R<sub>x</sub> (đây sẽ là R<sub>a</sub> trong sơ đồ trên) thường được gọi là *rheostat* của cầu, còn hai resistor kia được gọi là các nhánh *tỷ số* (*ratio* arms) của cầu.

May mắn là các chuẩn điện trở chính xác và ổn định không khó chế tạo đến vậy. Thực ra, chúng là một trong những thiết bị ”chuẩn” điện đầu tiên được chế tạo cho mục đích khoa học. Đây là ảnh chụp một bộ chuẩn điện trở cổ:

![](images/p299_2.png)

Chuẩn điện trở trong ảnh này thay đổi được theo các bậc rời rạc: lượng điện trở giữa các cực nối có thể thay đổi theo số lượng và cách bố trí các chốt đồng tháo rời được cắm vào các ổ.

Wheatstone bridge được coi là phương tiện đo điện trở ưu việt hơn so với mạch meter pin-movement-resistor (battery-movement-resistor) nối tiếp đã bàn ở mục trước. Khác với mạch đó, với tất cả các tính phi tuyến (thang logarit) và những sai số kèm theo, mạch cầu là tuyến tính (phép toán mô tả hoạt động của nó dựa trên các tỷ số và tỷ lệ đơn giản) và khá chính xác.

Với các điện trở chuẩn đủ chính xác và một null detector đủ nhạy, có thể đạt độ chính xác đo điện trở ít nhất +/- 0.05% với Wheatstone bridge. Đây là phương pháp đo điện trở được ưa chuộng trong các phòng thí nghiệm hiệu chuẩn nhờ độ chính xác cao.

Có nhiều biến thể của mạch Wheatstone bridge cơ bản. Phần lớn cầu DC được dùng để đo điện trở, còn các cầu được cấp bằng dòng điện xoay chiều (AC) có thể được dùng để đo các đại lượng điện khác như điện cảm, điện dung và tần số.

Một biến thể thú vị của Wheatstone bridge là *Kelvin Double bridge* (cầu kép Kelvin), dùng để đo các điện trở rất thấp (thường dưới 1/10 ohm). Sơ đồ mạch của nó như sau:

![](images/p300_1.png)

Các resistor giá trị thấp (low-value) được biểu diễn bằng ký hiệu nét đậm (thick-line), và các dây nối chúng với nguồn điện áp (mang dòng điện cao) cũng được vẽ đậm trong sơ đồ. Cầu có cấu hình kỳ lạ (oddly-configured) này có lẽ dễ hiểu nhất nếu bắt đầu với một Wheatstone bridge tiêu chuẩn được thiết lập để đo điện trở thấp, rồi phát triển nó từng bước một (step-by-step) thành dạng cuối cùng nhằm khắc phục một số vấn đề gặp phải trong cấu hình Wheatstone tiêu chuẩn.

Nếu ta dùng một Wheatstone bridge tiêu chuẩn để đo điện trở thấp, nó sẽ trông đại loại như sau:

![](images/p301_1.png)

Khi null detector chỉ điện áp bằng không, ta biết cầu đã cân bằng và các tỷ số R<sub>a</sub> /R<sub>x</sub> và R<sub>M</sub> /R<sub>N</sub> bằng nhau về mặt toán học. Do đó, biết các giá trị R<sub>a</sub>, R<sub>M</sub> và R<sub>N</sub> cho ta dữ liệu cần thiết để giải R<sub>x</sub> . . . gần như vậy.

Ta có một vấn đề, đó là các mối nối và dây nối giữa R<sub>a</sub> và R<sub>x</sub> cũng có điện trở, và điện trở lạc này có thể đáng kể so với các điện trở thấp của R<sub>a</sub> và R<sub>x</sub>. Các điện trở lạc này sẽ làm rơi điện áp đáng kể, do dòng điện cao qua chúng, và do đó sẽ ảnh hưởng tới chỉ thị của null detector và từ đó ảnh hưởng tới sự cân bằng của cầu:

![](images/p302_1.png)

Vì ta không muốn đo các điện trở lạc của dây và mối nối này, mà chỉ đo R<sub>x</sub>, ta phải tìm cách nối null detector sao cho nó không bị ảnh hưởng bởi điện áp rơi trên chúng. Nếu ta nối null detector và các nhánh tỷ số R<sub>M</sub> /R<sub>N</sub> trực tiếp qua hai đầu của R<sub>a</sub> và R<sub>x</sub>, điều này đưa ta tới gần một giải pháp thực tế hơn:

![](images/p302_2.png)

Giờ hai sụt áp E<sub>wire</sub> phía trên không ảnh hưởng gì tới null detector, và không ảnh hưởng tới độ chính xác của phép đo điện trở R<sub>x</sub>. Tuy nhiên, hai sụt áp E<sub>wire</sub> còn lại sẽ gây ra vấn đề, vì dây nối đầu dưới của R<sub>a</sub> với đầu trên của R<sub>x</sub> giờ đang rẽ nhánh qua hai sụt áp đó, và sẽ dẫn dòng điện đáng kể, tạo thêm các sụt áp lạc dọc theo chính chiều dài của nó.

Biết rằng phía trái của null detector phải nối vào hai đầu gần nhau của R<sub>a</sub> và R<sub>x</sub> để tránh đưa các sụt áp E<sub>wire</sub> đó vào vòng của null detector, và rằng bất kỳ dây trực tiếp nào nối hai đầu đó của R<sub>a</sub> và R<sub>x</sub> cũng sẽ tự mang dòng điện đáng kể và tạo thêm sụt áp lạc, cách duy nhất để thoát khỏi tình thế khó khăn này là làm cho đường nối giữa đầu dưới của R<sub>a</sub> và đầu trên của R<sub>x</sub> có điện trở đáng kể:

![](images/p303_1.png)

Ta có thể kiểm soát các sụt áp lạc giữa R<sub>a</sub> và R<sub>x</sub> bằng cách chọn giá trị hai resistor mới sao cho tỷ số của chúng từ trên xuống dưới bằng tỷ số của hai nhánh tỷ số ở phía bên kia của null detector. Đây là lý do các resistor này được ghi là R<sub>m</sub> và R<sub>n</sub> trong sơ đồ Kelvin Double bridge ban đầu: để biểu thị sự tỷ lệ của chúng với R<sub>M</sub> và R<sub>N</sub> :

![](images/p304_1.png)

Với tỷ số R<sub>m</sub>/R<sub>n</sub> đặt bằng tỷ số R<sub>M</sub> /R<sub>N</sub> , resistor nhánh rheostat R<sub>a</sub> được điều chỉnh cho tới khi null detector chỉ cân bằng, và khi đó ta có thể nói R<sub>a</sub>/R<sub>x</sub> bằng R<sub>M</sub> /R<sub>N</sub> , hay đơn giản là tìm R<sub>x</sub> bằng phương trình sau:

![](images/p304_2.png)

Phương trình cân bằng thực tế của Kelvin Double bridge như sau (R<sub>wire</sub> là điện trở của dây nối dày giữa chuẩn điện trở thấp (low-resistance) R<sub>a</sub> và điện trở cần đo R<sub>x</sub>):

![](images/p304_3.png)

Chừng nào tỷ số giữa R<sub>M</sub> và R<sub>N</sub> bằng tỷ số giữa R<sub>m</sub> và R<sub>n</sub>, phương trình cân bằng không phức tạp hơn của một Wheatstone bridge thông thường, với R<sub>x</sub>/R<sub>a</sub> bằng R<sub>N</sub> /R<sub>M</sub> , vì số hạng cuối trong phương trình sẽ bằng không, triệt tiêu ảnh hưởng của mọi điện trở trừ R<sub>x</sub>, R<sub>a</sub>, R<sub>M</sub> và R<sub>N</sub> .

Trong nhiều mạch Kelvin Double bridge, R<sub>M</sub> =R<sub>m</sub> và R<sub>N</sub> =R<sub>n</sub>. Tuy nhiên, điện trở của R<sub>m</sub> và R<sub>n</sub> càng thấp, null detector càng nhạy, vì có ít điện trở nối tiếp với nó hơn. Độ nhạy của bộ phát hiện tăng là tốt, vì nó cho phép phát hiện những mất cân bằng nhỏ hơn, và do đó đạt được mức cân bằng cầu tinh hơn. Vì vậy, một số Kelvin Double bridge độ chính xác cao (high-precision) dùng giá trị R<sub>m</sub> và R<sub>n</sub> thấp tới 1/100 so với các nhánh tỷ số tương ứng (lần lượt là R<sub>M</sub> và R<sub>N</sub> ). Tuy nhiên, không may là giá trị R<sub>m</sub> và R<sub>n</sub> càng thấp, chúng càng mang nhiều dòng điện, điều này sẽ làm tăng ảnh hưởng của bất kỳ điện trở mối nối nào có mặt ở chỗ R<sub>m</sub> và R<sub>n</sub> nối vào hai đầu của R<sub>a</sub> và R<sub>x</sub>. Như bạn thấy, độ chính xác thiết bị cao đòi hỏi phải tính tới *mọi* yếu tố gây sai số (error-producing), và thường thì điều tốt nhất có thể đạt được là một sự thoả hiệp giảm thiểu hai hay nhiều loại sai số khác nhau.

- **ÔN TẬP:**
- Mạch cầu dựa vào các meter điện áp không (null-voltage) nhạy để so sánh hai điện áp xem có bằng nhau không.
- *Wheatstone bridge* có thể được dùng để đo điện trở bằng cách so sánh resistor chưa biết với các resistor chính xác có giá trị đã biết, giống như cân phòng thí nghiệm đo một khối lượng chưa biết bằng cách so sánh nó với các quả cân chuẩn đã biết.
- *Kelvin Double bridge* là một biến thể của Wheatstone bridge dùng để đo các điện trở rất thấp. Độ phức tạp thêm vào so với thiết kế Wheatstone cơ bản là cần thiết để tránh các sai số mà nếu không sẽ phát sinh do điện trở lạc dọc theo đường dòng điện giữa chuẩn điện trở thấp (low-resistance) và điện trở đang được đo.

## 8.11 Thiết kế wattmeter

Power trong mạch điện là tích (phép nhân) của điện áp *và* dòng điện, nên bất kỳ meter nào được thiết kế để đo power cũng phải tính tới *cả hai* biến này.

Một meter movement đặc biệt được thiết kế riêng để đo power được gọi là movement *dynamometer* (điện động), và giống movement D’Arsonval hay Weston ở chỗ một cuộn dây nhẹ được gắn vào cơ cấu kim. Tuy nhiên, khác với movement D’Arsonval hay Weston, một cuộn dây khác (đứng yên) được dùng thay cho nam châm vĩnh cửu để tạo ra từ trường cho cuộn dây động phản ứng lại. Cuộn dây động thường được cấp điện bởi điện áp trong mạch, còn cuộn dây đứng yên thường được cấp điện bởi dòng điện trong mạch. Một movement dynamometer nối vào mạch trông đại loại như sau:

![](images/p305_1.png)

Cuộn dây trên (nằm ngang) đo dòng điện load còn cuộn dây dưới (thẳng đứng) đo điện áp load. Cũng như các cuộn dây động nhẹ của movement voltmeter, cuộn điện áp (động) của dynamometer thường được nối tiếp với một resistor dải để toàn bộ điện áp load không đặt lên nó. Tương tự, cuộn dòng điện (đứng yên) của dynamometer có thể có các resistor shunt chính xác để chia dòng điện load đi vòng qua nó. Với các movement dynamometer chế tạo theo yêu cầu (custom-built), ít khả năng cần resistor shunt hơn vì cuộn dây đứng yên có thể được chế tạo bằng dây to tuỳ ý mà không ảnh hưởng tới đáp ứng của meter, khác với cuộn dây động phải được chế tạo bằng dây nhẹ để có quán tính tối thiểu.

![](images/p306_1.png)

- **ÔN TẬP:**
- Wattmeter thường được thiết kế dựa trên meter movement dynamometer, loại dùng cả cuộn điện áp và cuộn dòng điện để làm di chuyển kim.

## 8.12 Tạo điện trở hiệu chuẩn theo yêu cầu

Thường trong quá trình thiết kế và chế tạo các mạch meter điện, cần có các điện trở chính xác để có được (các) dải mong muốn. Thường thì các giá trị điện trở cần thiết không thể tìm thấy ở bất kỳ resistor sản xuất sẵn nào và do đó phải tự bạn làm.

Một giải pháp cho tình thế khó xử này là tự làm resistor từ một đoạn dây điện trở cao (high-resistance) đặc biệt. Thông thường, một ”bobbin” (ống quấn) nhỏ được dùng làm khung cho cuộn dây, và cuộn dây được quấn theo cách loại bỏ mọi hiệu ứng điện từ: đoạn dây có chiều dài mong muốn được gập đôi, và dây gập được quấn quanh bobbin sao cho dòng điện qua dây quấn theo chiều kim đồng hồ quanh bobbin trong một nửa chiều dài dây, rồi ngược chiều kim đồng hồ (counter-clockwise) trong nửa còn lại. Cách này được gọi là *quấn bifilar* (*bifilar winding*, quấn hai sợi song song). Nhờ đó mọi từ trường do dòng điện tạo ra đều bị triệt tiêu, và các từ trường bên ngoài không thể cảm ứng điện áp nào trong cuộn dây điện trở:

![](images/p307_1.png)

Như bạn có thể hình dung, đây có thể là một quá trình tốn nhiều công sức (labor-intensive), đặc biệt nếu phải làm nhiều hơn một resistor! Một giải pháp khác, dễ hơn, cho tình thế khó xử về điện trở theo yêu cầu là nối nhiều resistor giá trị cố định (fixed-value) với nhau theo kiểu nối tiếp-song song (series-parallel) để có giá trị điện trở mong muốn. Giải pháp này, dù có thể tốn thời gian (time-intensive) để chọn các giá trị resistor tốt nhất khi làm điện trở đầu tiên, có thể được lặp lại nhanh hơn nhiều khi tạo nhiều điện trở theo yêu cầu có cùng giá trị:

![](images/p307_2.png)

Tuy nhiên, một nhược điểm của cả hai kỹ thuật là chúng đều cho ra một giá trị điện trở *cố định*. Trong một thế giới hoàn hảo nơi meter movement không bao giờ mất từ tính của nam châm vĩnh cửu, nơi nhiệt độ và thời gian không ảnh hưởng gì tới điện trở linh kiện, và nơi các mối nối dây giữ điện trở bằng không mãi mãi, các resistor giá trị cố định (fixed-value) hoạt động khá tốt để thiết lập dải đo cho các thiết bị chính xác. Tuy nhiên, trong thế giới thực, sẽ có lợi nếu có khả năng *hiệu chuẩn*, hay điều chỉnh, thiết bị trong tương lai.

Vậy thì hợp lý khi dùng potentiometer (thường được nối như rheostat) làm điện trở biến đổi cho các resistor dải. Potentiometer có thể được gắn bên trong vỏ thiết bị để chỉ kỹ thuật viên bảo trì mới có thể thay đổi giá trị của nó, và trục có thể được khoá cố định bằng keo khoá ren (thread-fastening) (sơn móng tay thông thường dùng rất tốt cho việc này!) để nó không bị xê dịch khi chịu rung động.

Tuy nhiên, phần lớn potentiometer có dải điện trở quá lớn trên phạm vi chuyển động ngắn về cơ khí (mechanically-short) của chúng để cho phép điều chỉnh chính xác. Giả sử bạn muốn có điện trở 8.335 kΩ +/- 1 Ω, và muốn dùng một potentiometer 10 kΩ (rheostat) để có được nó. Độ chính xác 1 Ω trên dải 10 kΩ là 1 phần 10,000, hay 1/100 phần trăm! Ngay cả với potentiometer 10 vòng (10-turn), sẽ rất khó điều chỉnh nó tới bất kỳ giá trị nào tinh như vậy. Kỳ công như vậy sẽ gần như không thể khi dùng một potentiometer 3/4 vòng tiêu chuẩn. Vậy làm sao ta có được giá trị điện trở cần thiết mà vẫn còn chỗ để điều chỉnh?

Giải pháp cho vấn đề này là dùng potentiometer làm một phần của một mạng điện trở lớn hơn, mạng này sẽ tạo ra một dải điều chỉnh có giới hạn. Hãy quan sát ví dụ sau:

![](images/p308_1.png)

Ở đây, potentiometer 1 kΩ, nối như rheostat, tự nó cho dải 1 kΩ (phạm vi 0 Ω tới 1 kΩ). Khi nối tiếp với một resistor 8 kΩ, điều này dịch điện trở tổng lên 8,000 Ω, cho dải điều chỉnh từ 8 kΩ tới 9 kΩ. Giờ, độ chính xác +/- 1 Ω tương ứng 1 phần 1000, hay 1/10 phần trăm chuyển động trục potentiometer. Xét về độ nhạy điều chỉnh, điều này tốt gấp mười lần so với khi ta dùng potentiometer 10 kΩ.

Nếu ta muốn khả năng điều chỉnh còn chính xác hơn nữa – để có thể đặt điện trở ở 8.335 kΩ với độ chính xác còn cao hơn – ta có thể giảm dải của potentiometer bằng cách nối một resistor giá trị cố định (fixed-value) song song với nó:

![](images/p308_2.png)

Giờ, dải hiệu chuẩn của mạng điện trở chỉ còn 500 Ω, từ 8 kΩ tới 8.5 kΩ. Điều này khiến độ chính xác +/- 1 Ω bằng 1 phần 500, hay 0.2 phần trăm. Việc điều chỉnh giờ chỉ nhạy bằng một nửa so với trước khi thêm resistor song song, giúp hiệu chuẩn tới giá trị mục tiêu dễ dàng hơn nhiều. Không may là việc điều chỉnh sẽ không tuyến tính (vị trí nửa chừng của trục potentiometer sẽ *không* cho điện trở tổng 8.25 kΩ, mà là 8.333 kΩ). Dù vậy, đây là một cải tiến về độ nhạy, và là một giải pháp thực tế cho vấn đề chế tạo một điện trở điều chỉnh được cho thiết bị chính xác!

## 8.13 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
