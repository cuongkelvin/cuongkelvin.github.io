# Chương 8: BỘ KHUẾCH ĐẠI THUẬT TOÁN (OPERATIONAL AMPLIFIERS)

## 8.1 Giới thiệu

Bộ khuếch đại thuật toán có thể nói là linh kiện đơn lẻ hữu ích nhất trong mạch điện tử analog. Chỉ với một ít linh kiện bên ngoài, nó có thể được dùng để thực hiện rất nhiều tác vụ xử lý tín hiệu analog. Nó cũng khá rẻ, hầu hết các bộ khuếch đại đa dụng (general-purpose) được bán với giá dưới một đô la mỗi chiếc. Các thiết kế hiện đại cũng đã được chế tạo với tính bền bỉ trong đầu: một số ”op-amp” (op-amps) được sản xuất có thể chịu ngắn mạch (short-circuits) trực tiếp ở đầu ra mà không bị hỏng.

Một chìa khoá cho tính hữu dụng của các mạch nhỏ này nằm ở nguyên lý kỹ thuật về hồi tiếp, đặc biệt là hồi tiếp *âm*, vốn là nền tảng của hầu hết mọi quá trình điều khiển tự động. Vì vậy, các nguyên lý trình bày ở đây trong mạch bộ khuếch đại thuật toán vượt xa phạm vi trực tiếp của điện tử học. Rất đáng để sinh viên điện tử bỏ thời gian học các nguyên lý này và học thật kỹ.

## 8.2 Bộ khuếch đại một đầu (Single-ended) và vi sai

Để dễ vẽ các sơ đồ mạch phức tạp, bộ khuếch đại điện tử thường được ký hiệu bằng một hình tam giác đơn giản, trong đó các linh kiện bên trong không được thể hiện riêng lẻ. Cách ký hiệu này rất tiện cho các trường hợp cấu tạo của bộ khuếch đại không liên quan tới chức năng lớn hơn của toàn mạch, và đáng để làm quen:

![](images/p363_1.png)

Các kết nối +V và -V lần lượt chỉ phía dương và phía âm của nguồn cấp DC. Các kết nối điện áp vào và ra được vẽ là dây dẫn đơn, vì giả định rằng mọi điện áp tín hiệu đều lấy mốc là một điểm nối chung trong mạch gọi là *đất* (ground). Thường thì (nhưng không phải luôn luôn!), một cực của nguồn cấp DC, dương hoặc âm, chính là điểm mốc đất đó. Một mạch khuếch đại thực tế (có vẽ nguồn điện áp vào, điện trở tải và nguồn cấp) có thể trông như thế này:

![](images/p363_2.png)

Không cần phân tích thiết kế transistor thực tế của bộ khuếch đại, bạn có thể dễ dàng nhận ra chức năng của toàn mạch: nhận một tín hiệu vào (V<sub>in</sub>), khuếch đại nó, và điều khiển một điện trở tải (R<sub>load</sub>). Để hoàn chỉnh sơ đồ trên, nên ghi rõ các độ lợi của bộ khuếch đại đó (A<sub>V</sub> , A<sub>I</sub> , A<sub>P</sub> ) và điểm Q (phân cực) cho bất kỳ phân tích toán học cần thiết nào.

Nếu bộ khuếch đại cần có khả năng xuất điện áp AC thực sự (đảo cực tính) ra tải, có thể dùng nguồn cấp DC *chia đôi* (split), trong đó điểm đất được ”đặt ở giữa” +V và -V về mặt điện. Đôi khi cấu hình nguồn cấp chia đôi được gọi là nguồn cấp *đôi* (dual).

![](images/p364_1.png)

Bộ khuếch đại vẫn được cấp tổng cộng 30 volt, nhưng với nguồn cấp DC điện áp chia đôi, điện áp ra trên resistor tải giờ có thể dao động từ cực đại lý thuyết +15 volt tới -15 volt, thay vì từ +30 volt tới 0 volt. Đây là một cách dễ để có đầu ra dòng điện xoay chiều (AC) thực sự từ bộ khuếch đại mà không phải dùng ghép điện dung hay ghép cảm ứng (biến áp) ở đầu ra. Biên độ đỉnh-đỉnh (peak-to-peak) của đầu ra bộ khuếch đại này giữa ngắt và bão hoà vẫn không đổi.

Bằng cách ký hiệu một bộ khuếch đại transistor trong một mạch lớn hơn bằng hình tam giác, ta làm việc nghiên cứu và phân tích các bộ khuếch đại và mạch phức tạp hơn trở nên dễ dàng hơn. Một trong các loại bộ khuếch đại phức tạp hơn này mà ta sẽ nghiên cứu được gọi là *bộ khuếch đại vi sai* (differential amplifier). Không như các bộ khuếch đại thông thường, vốn khuếch đại một tín hiệu vào duy nhất (thường gọi là bộ khuếch đại *một đầu* (single-ended)), bộ khuếch đại vi sai khuếch đại hiệu điện áp giữa hai tín hiệu vào. Dùng ký hiệu bộ khuếch đại tam giác đơn giản hoá, bộ khuếch đại vi sai trông như thế này:

![](images/p364_2.png)

Có thể thấy hai chân vào ở phía bên trái (left-hand) của ký hiệu bộ khuếch đại tam giác, chân ra ở phía bên phải (right-hand), và các chân nguồn cấp +V và -V ở trên và dưới. Như với ví dụ kia, mọi điện áp đều lấy mốc là điểm đất của mạch. Hãy để ý một chân vào được đánh dấu (-) còn chân kia được đánh dấu (+). Vì bộ khuếch đại vi sai khuếch đại hiệu điện áp giữa hai đầu vào, mỗi đầu vào tác động lên điện áp ra theo hai cách ngược nhau. Hãy xét bảng điện áp vào/ra sau cho một bộ khuếch đại vi sai có độ lợi điện áp bằng 4:

![](images/p365_1.png)

Điện áp ngày càng dương ở đầu vào (+) có xu hướng đẩy điện áp ra dương hơn, còn điện áp ngày càng dương ở đầu vào (-) có xu hướng đẩy điện áp ra âm hơn. Tương tự, điện áp ngày càng âm ở đầu vào (+) cũng có xu hướng đẩy đầu ra về âm, còn điện áp ngày càng âm ở đầu vào (-) thì làm điều ngược lại. Vì quan hệ này giữa các đầu vào và cực tính, đầu vào (-) thường được gọi là đầu vào *đảo* (inverting) còn đầu vào (+) là đầu vào *không đảo* (noninverting).

Có thể sẽ hữu ích khi hình dung bộ khuếch đại vi sai như một nguồn điện áp thay đổi được, điều khiển bởi một voltmeter nhạy, như thế này:

![](images/p365_2.png)

Hãy nhớ rằng hình minh hoạ trên chỉ là một *model* để giúp hiểu hành vi của bộ khuếch đại vi sai. Nó không phải là sơ đồ thực tế của thiết kế thật. Ký hiệu ”G” biểu diễn một galvanometer, một voltmeter movement nhạy. Chiết áp nối giữa +V và -V cung cấp một điện áp thay đổi được ở chân ra (so với một phía của nguồn cấp DC), điện áp thay đổi đó được đặt bởi số chỉ của galvanometer. Phải hiểu rằng bất kỳ tải nào được cấp nguồn bởi đầu ra của bộ khuếch đại vi sai đều lấy dòng điện từ nguồn power DC (pin), *không phải* từ tín hiệu vào. Tín hiệu vào (tới galvanometer) chỉ *điều khiển* đầu ra.

Khái niệm này thoạt đầu có thể gây bối rối cho sinh viên mới làm quen với bộ khuếch đại. Với tất cả các cực tính và dấu cực tính (- và +) xung quanh, rất dễ bị bối rối và không biết đầu ra của bộ khuếch đại vi sai sẽ là gì. Để giải quyết sự bối rối có thể có này, đây là một quy tắc đơn giản cần nhớ:

![](images/p366_1.png)

Khi cực tính của điện áp *vi sai* khớp với dấu của các đầu vào đảo và không đảo, đầu ra sẽ dương. Khi cực tính của điện áp vi sai ngược với dấu đầu vào, đầu ra sẽ âm. Điều này có phần giống với dấu toán học mà voltmeter số hiển thị dựa trên cực tính điện áp vào. Que đo đỏ của voltmeter (thường gọi là que ”dương” vì màu đỏ thường gắn với phía dương của nguồn cấp trong đi dây điện tử) dương hơn que đen thì meter sẽ hiển thị một con số điện áp dương, và ngược lại:

![](images/p366_2.png)

Cũng như voltmeter chỉ hiển thị điện áp *giữa* hai que đo của nó, một bộ khuếch đại vi sai lý tưởng chỉ khuếch đại hiệu điện thế giữa hai điểm nối vào của nó, chứ không phải điện áp giữa bất kỳ một điểm nối nào trong số đó với đất. Cực tính đầu ra của bộ khuếch đại vi sai, cũng như số chỉ có dấu của voltmeter số, phụ thuộc vào cực tính tương đối của điện áp vi sai giữa hai điểm nối vào.

Nếu các điện áp vào của bộ khuếch đại này biểu diễn các đại lượng toán học (như trường hợp trong mạch máy tính analog), hoặc các phép đo quá trình vật lý (như trường hợp trong mạch thiết bị đo lường điện tử analog), bạn có thể thấy một linh kiện như bộ khuếch đại vi sai có thể rất hữu ích. Ta có thể dùng nó để so sánh hai đại lượng xem đại lượng nào lớn hơn (dựa vào cực tính của điện áp ra), hoặc có lẽ ta có thể so sánh hiệu giữa hai đại lượng (như mức chất lỏng trong hai bồn) và bật cảnh báo (dựa vào giá trị tuyệt đối của đầu ra bộ khuếch đại) nếu hiệu đó trở nên quá lớn. Trong mạch điều khiển tự động cơ bản, đại lượng được điều khiển (gọi là *biến quá trình* (process variable)) được so sánh với một giá trị mục tiêu (gọi là *điểm đặt* (setpoint)), và các quyết định hành động được đưa ra dựa trên sự sai lệch giữa hai giá trị này. Bước đầu tiên để điều khiển điện tử một sơ đồ như vậy là khuếch đại hiệu giữa biến quá trình và điểm đặt bằng một bộ khuếch đại vi sai. Trong các thiết kế bộ điều khiển đơn giản, đầu ra của bộ khuếch đại vi sai này có thể được dùng trực tiếp để điều khiển phần tử điều khiển cuối (như một van) và giữ quá trình ở gần điểm đặt một cách hợp lý.

- **ÔN TẬP:**
- Một ký hiệu ”viết tắt” cho bộ khuếch đại điện tử là hình tam giác, đầu rộng biểu thị phía đầu vào còn đầu hẹp biểu thị đầu ra. Các đường nguồn cấp thường được lược bỏ trong hình vẽ cho đơn giản.
- Để có đầu ra AC thực sự từ bộ khuếch đại, ta có thể dùng cái gọi là nguồn cấp *chia đôi* (split) hay nguồn cấp *đôi* (dual), với hai nguồn điện áp DC nối tiếp và điểm giữa nối đất, cho một điện áp dương so với đất (+V) và một điện áp âm so với đất (-V). Các nguồn cấp chia đôi như thế này thường được dùng trong các mạch khuếch đại vi sai.
- Hầu hết các bộ khuếch đại có một đầu vào và một đầu ra. *Bộ khuếch đại vi sai* (Differential amplifiers) có hai đầu vào và một đầu ra, tín hiệu ra tỷ lệ với hiệu của các tín hiệu giữa hai đầu vào.
- Điện áp ra của bộ khuếch đại vi sai được xác định bởi phương trình sau: V<sub>out</sub> = A<sub>V</sub> (V<sub>noninv</sub> - V<sub>inv</sub>)

## 8.3 Bộ khuếch đại ”thuật toán”

Rất lâu trước khi có công nghệ điện tử số, máy tính đã được chế tạo để thực hiện các phép tính bằng điện tử, dùng điện áp và dòng điện để biểu diễn các đại lượng số. Điều này đặc biệt hữu ích cho việc mô phỏng các quá trình vật lý. Chẳng hạn, một điện áp thay đổi có thể biểu diễn vận tốc hoặc lực trong một hệ vật lý. Nhờ dùng các mạch chia áp điện trở và các bộ khuếch đại điện áp, các phép toán chia và nhân có thể được thực hiện dễ dàng trên các tín hiệu này.

Các tính chất điện kháng của tụ điện và cuộn cảm rất thích hợp để mô phỏng các biến có quan hệ với nhau qua các hàm giải tích. Hãy nhớ lại dòng điện qua tụ điện là hàm của tốc độ thay đổi điện áp, và tốc độ thay đổi đó trong giải tích được gọi là *đạo hàm*? Vậy, nếu điện áp trên một tụ điện được dùng để biểu diễn vận tốc của một vật, dòng điện qua tụ điện sẽ biểu diễn lực cần để tăng tốc hoặc giảm tốc vật đó, còn điện dung của tụ điện biểu diễn khối lượng của vật:

![](images/p367_1.png)

Phép tính điện tử analog của hàm đạo hàm này về mặt kỹ thuật được gọi là *phép vi phân* (differentiation), và nó là một chức năng tự nhiên của dòng điện qua tụ điện trong quan hệ với điện áp đặt lên nó. Lưu ý rằng mạch này không cần ”lập trình” để thực hiện chức năng toán học tương đối cao cấp này như một máy tính số.

Các mạch điện tử rất dễ và rẻ để tạo ra so với các hệ vật lý phức tạp, nên kiểu mô phỏng điện tử analog này được dùng rộng rãi trong nghiên cứu và phát triển các hệ cơ khí. Tuy nhiên, để mô phỏng sát thực tế, các máy tính đời đầu này cần các mạch khuếch đại có độ chính xác cao và dễ cấu hình.

Trong quá trình thiết kế máy tính analog, người ta thấy rằng các bộ khuếch đại vi sai có độ lợi điện áp cực cao đáp ứng các yêu cầu về độ chính xác và khả năng cấu hình này tốt hơn các bộ khuếch đại một đầu (single-ended) có độ lợi được thiết kế riêng (custom-designed). Dùng các linh kiện đơn giản nối với các đầu vào và đầu ra của bộ khuếch đại vi sai độ lợi cao (high-gain), hầu như có thể đạt được bất kỳ độ lợi và bất kỳ chức năng nào từ toàn mạch mà không phải chỉnh hay sửa mạch bên trong của bản thân bộ khuếch đại. Các bộ khuếch đại vi sai độ lợi cao (high-gain) này dần được gọi là *bộ khuếch đại thuật toán* (operational amplifiers), hay *op-amp* (op-amps), vì chúng được ứng dụng trong các *phép toán* (operations) của máy tính analog.

Các op-amp (op-amps) hiện đại, như model 741 phổ biến, là các mạch tích hợp hiệu năng cao (high-performance), rẻ tiền. Trở kháng vào của chúng khá cao, các đầu vào kéo dòng điện trong khoảng nửa microamp (tối đa) với 741, và ít hơn nhiều với các op-amp (op-amps) dùng transistor hiệu ứng trường (field-effect) ở đầu vào. Trở kháng ra thường khá thấp, khoảng 75 Ω với model 741, và nhiều model có bảo vệ ngắn mạch đầu ra tích hợp (built-in), nghĩa là đầu ra của chúng có thể bị nối tắt trực tiếp xuống đất mà không gây hại cho mạch bên trong. Nhờ ghép trực tiếp giữa các tầng transistor bên trong op-amp (op-amps), chúng có thể khuếch đại tín hiệu DC tốt như AC (tới một giới hạn thời gian tăng điện áp (voltage-risetime) tối đa nhất định). Sẽ tốn kém hơn nhiều về tiền bạc và thời gian để thiết kế một mạch khuếch đại transistor rời (discrete-transistor) tương đương để đạt được hiệu năng như vậy, trừ khi cần khả năng power cao. Vì những lý do này, op-amp (op-amps) gần như đã khiến các bộ khuếch đại tín hiệu transistor rời (discrete-transistor) lỗi thời trong nhiều ứng dụng.

Sơ đồ sau cho thấy các kết nối chân của op-amp (op-amps) đơn (kể cả 741) khi được đóng trong vỏ mạch tích hợp DIP 8 chân (8-pin) (**D**ual **I**nline **P**ackage, vỏ hai hàng chân thẳng):

![](images/p369_1.png)

Một số model op-amp có hai chiếc trong một vỏ, kể cả các model phổ biến TL082 và 1458. Chúng được gọi là loại ”đôi”, và thường cũng được đóng trong vỏ DIP 8 chân (8-pin), với các kết nối chân như sau:

![](images/p369_2.png)

Bộ khuếch đại thuật toán cũng có loại bốn chiếc trong một vỏ, thường trong bố trí DIP 14 chân (14-pin). Đáng tiếc là cách gán chân của các op-amp (op-amps) ”bốn” (quad) này không chuẩn hoá như loại ”đôi” hay loại đơn. Hãy tra (các) datasheet của nhà sản xuất để biết chi tiết.

Độ lợi điện áp của bộ khuếch đại thuật toán thực tế nằm trong khoảng 200,000 hoặc hơn, điều này khiến bản thân chúng gần như vô dụng khi làm một bộ khuếch đại vi sai analog. Với một op-amp có độ lợi điện áp (A<sub>V</sub> ) 200,000 và biên độ dao động điện áp ra tối đa +15V/-15V, chỉ cần một điện áp vào vi sai 75 µV (microvolt) là đủ đẩy nó vào bão hoà hoặc ngắt! Trước khi xem các linh kiện bên ngoài được dùng thế nào để hạ độ lợi xuống mức hợp lý, hãy khảo sát các ứng dụng của op-amp ”trần” đứng một mình.

Một ứng dụng được gọi là *bộ so sánh* (comparator). Với mọi mục đích thực tế, ta có thể nói rằng đầu ra của op-amp sẽ bão hoà hoàn toàn về dương nếu đầu vào (+) dương hơn đầu vào (-), và bão hoà hoàn toàn về âm nếu đầu vào (+) kém dương hơn đầu vào (-). Nói cách khác, độ lợi điện áp cực cao của op-amp khiến nó hữu ích như một linh kiện so sánh hai điện áp và đổi trạng thái điện áp ra khi một đầu vào vượt quá đầu vào kia về độ lớn.

![](images/p370_1.png)

Trong mạch trên, ta có một op-amp nối thành bộ so sánh, so sánh điện áp vào với một điện áp tham chiếu do chiết áp (R<sub>1</sub>) đặt. Nếu V<sub>in</sub> giảm xuống dưới điện áp do R<sub>1</sub> đặt, đầu ra của op-amp sẽ bão hoà tới +V, nhờ đó làm sáng LED. Ngược lại, nếu V<sub>in</sub> cao hơn điện áp tham chiếu, LED sẽ vẫn tắt. Nếu V<sub>in</sub> là một tín hiệu điện áp do một thiết bị đo tạo ra, mạch so sánh này có thể hoạt động như một cảnh báo ”thấp”, với điểm ngắt (trip-point) do R<sub>1</sub> đặt. Thay vì LED, đầu ra op-amp có thể điều khiển một relay, một transistor, một SCR, hay bất kỳ linh kiện nào khác có khả năng chuyển mạch power tới một tải như van điện từ, để hành động khi có cảnh báo thấp.

Một ứng dụng khác của mạch so sánh vừa vẽ là bộ chuyển sang sóng vuông (square-wave). Giả sử điện áp vào đặt vào đầu vào đảo (-) là một sóng sin AC thay vì một điện áp DC ổn định. Trong trường hợp đó, điện áp ra sẽ chuyển giữa hai trạng thái bão hoà đối nghịch mỗi khi điện áp vào bằng điện áp tham chiếu do chiết áp tạo ra. Kết quả sẽ là một sóng vuông:

![](images/p371_1.png)

Chỉnh vị trí chiết áp sẽ thay đổi điện áp tham chiếu đặt vào đầu vào không đảo (+), điều này sẽ thay đổi các điểm mà sóng sin cắt qua, làm thay đổi thời gian bật/tắt, hay *chu kỳ làm việc* (duty cycle) của sóng vuông:

![](images/p371_2.png)

Hẳn đã rõ rằng điện áp vào AC không nhất thiết phải là sóng sin thì mạch này mới thực hiện cùng chức năng. Điện áp vào có thể là sóng tam giác, sóng răng cưa, hay bất kỳ loại sóng nào khác dốc lên xuống trơn tru từ dương sang âm rồi lại sang dương. Kiểu mạch so sánh này rất hữu ích để tạo sóng vuông có chu kỳ làm việc thay đổi. Kỹ thuật này đôi khi được gọi là *điều chế độ rộng xung* (pulse-width modulation), hay PWM (thay đổi, hay *điều chế*, một dạng sóng theo một tín hiệu điều khiển, trong trường hợp này là tín hiệu do chiết áp tạo ra).

Một ứng dụng khác của bộ so sánh là mạch điều khiển bargraph. Nếu ta có vài op-amp (op-amps) nối thành bộ so sánh, mỗi chiếc có điện áp tham chiếu riêng nối với đầu vào đảo, nhưng mỗi chiếc giám sát cùng một tín hiệu điện áp ở đầu vào không đảo, ta có thể chế tạo một meter kiểu bargraph (bargraph-style) như thường thấy trên mặt các bộ dò đài stereo và bộ cân bằng đồ hoạ. Khi điện áp tín hiệu (biểu diễn cường độ tín hiệu vô tuyến hoặc mức âm thanh) tăng, mỗi bộ so sánh sẽ lần lượt ”bật” và cấp power cho LED tương ứng. Với mỗi bộ so sánh chuyển sang ”bật” ở một mức âm thanh khác nhau, số LED sáng sẽ cho biết tín hiệu mạnh tới đâu.

![](images/p372_1.png)

Trong mạch vẽ ở trên, LED<sub>1</sub> sẽ là chiếc sáng đầu tiên khi điện áp vào tăng theo chiều dương. Khi điện áp vào tiếp tục tăng, các LED khác sẽ lần lượt sáng, cho tới khi tất cả đều sáng.

Chính công nghệ này được dùng trong một số bộ chuyển đổi tín hiệu analog sang số (analog-to-digital), cụ thể là *bộ chuyển đổi flash* (flash converter), để chuyển một đại lượng tín hiệu analog thành một chuỗi điện áp bật/tắt biểu diễn một số digital.

- **ÔN TẬP:**
- Hình tam giác là ký hiệu chung cho mạch khuếch đại, đầu rộng biểu thị đầu vào còn đầu hẹp biểu thị đầu ra.
- Trừ khi có ghi khác, *mọi* điện áp trong mạch khuếch đại đều lấy mốc là một điểm *đất* (ground) chung, thường nối với một cực của nguồn cấp. Bằng cách này, ta có thể nói về một lượng điện áp nhất định ”trên” một dây duy nhất, trong khi vẫn nhận thức rằng điện áp *luôn* được đo giữa hai điểm.
- *Bộ khuếch đại vi sai* (differential amplifier) là bộ khuếch đại khuếch đại *hiệu* điện áp giữa hai đầu vào tín hiệu. Trong mạch như vậy, một đầu vào có xu hướng đẩy điện áp ra về cùng cực tính với tín hiệu vào, còn đầu vào kia làm điều ngược lại. Do đó, đầu vào thứ nhất được gọi là đầu vào *không đảo* (noninverting) (+) còn đầu vào thứ hai được gọi là đầu vào *đảo* (inverting) (-).
- *Bộ khuếch đại thuật toán* (operational amplifier) (hay gọi tắt là *op-amp*) là một bộ khuếch đại vi sai có độ lợi điện áp cực cao (A<sub>V</sub> = 200,000 hoặc hơn). Tên của nó bắt nguồn từ ứng dụng ban đầu trong mạch máy tính analog (thực hiện các *phép toán* (operations)).
- Op-amp (Op-amps) thường có trở kháng vào rất cao và trở kháng ra khá thấp.
- Đôi khi op-amp (op-amps) được dùng làm *bộ so sánh* (comparators) tín hiệu, hoạt động ở chế độ ngắt hoặc bão hoà hoàn toàn tuỳ theo đầu vào nào (đảo hay không đảo) có điện áp lớn nhất. Bộ so sánh hữu ích trong việc phát hiện các điều kiện tín hiệu ”lớn hơn” (greater-than) (so sánh cái này với cái kia).
- Một ứng dụng bộ so sánh được gọi là *bộ điều chế độ rộng xung* (pulse-width modulator), và được tạo ra bằng cách so sánh một tín hiệu AC dạng sóng sin (sine-wave) với một điện áp tham chiếu DC. Khi điện áp tham chiếu DC được chỉnh, đầu ra dạng sóng vuông (square-wave) của bộ so sánh thay đổi chu kỳ làm việc (thời gian dương so với âm). Vì vậy, điện áp tham chiếu DC điều khiển, hay *điều chế*, độ rộng xung của điện áp ra.

## 8.4 Hồi tiếp âm

Nếu ta nối đầu ra của op-amp với đầu vào đảo của nó và đặt một tín hiệu điện áp vào đầu vào không đảo, ta thấy điện áp ra của op-amp bám sát điện áp vào đó (tôi đã bỏ không vẽ nguồn cấp, các dây +V/-V và ký hiệu đất cho đơn giản):

![](images/p373_1.png)

Khi V<sub>in</sub> tăng, V<sub>out</sub> sẽ tăng theo độ lợi vi sai. Tuy nhiên, khi V<sub>out</sub> tăng, điện áp ra đó được hồi tiếp về đầu vào đảo, nhờ đó tác động làm giảm chênh lệch điện áp giữa các đầu vào, điều này tác động kéo đầu ra xuống. Điều sẽ xảy ra với bất kỳ điện áp vào nào là op-amp sẽ xuất một điện áp rất gần bằng V<sub>in</sub>, nhưng thấp hơn vừa đủ để còn lại đủ hiệu điện áp giữa V<sub>in</sub> và đầu vào (-) để được khuếch đại tạo ra điện áp ra.

Mạch sẽ nhanh chóng đạt một điểm ổn định (trong vật lý gọi là *cân bằng* (equilibrium)), nơi điện áp ra vừa đúng lượng để duy trì đúng lượng chênh lệch, và lượng chênh lệch đó lại tạo ra đúng lượng điện áp ra. Lấy điện áp ra của op-amp và ghép nó về đầu vào đảo là một kỹ thuật gọi là *hồi tiếp âm* (negative feedback), và đây là chìa khoá để có một hệ tự ổn định (self-stabilizing) (điều này không chỉ đúng với op-amp (op-amps), mà với bất kỳ hệ động nào nói chung). Sự ổn định này cho op-amp khả năng làm việc ở chế độ tuyến tính (tích cực), thay vì chỉ bão hoà hoàn toàn ở ”bật” hoặc ”tắt” như khi dùng làm bộ so sánh, không có hồi tiếp nào.

Vì độ lợi của op-amp rất cao, điện áp ở đầu vào đảo có thể được duy trì gần như bằng V<sub>in</sub>. Giả sử op-amp của ta có độ lợi điện áp vi sai 200,000. Nếu V<sub>in</sub> bằng 6 volt, điện áp ra sẽ là 5.999970000149999 volt. Điều này tạo ra vừa đủ điện áp vi sai (6 volt - 5.999970000149999 volt = 29.99985 µV) để làm xuất hiện 5.999970000149999 volt ở cực ra, và hệ giữ cân bằng ở đó. Như bạn thấy, 29.99985 µV không phải là nhiều chênh lệch, nên trong tính toán thực tế, ta có thể giả định rằng điện áp vi sai giữa hai dây vào được hồi tiếp âm giữ chính xác ở 0 volt.

![](images/p374_1.png)

Một lợi thế lớn của việc dùng op-amp có hồi tiếp âm là độ lợi điện áp thực của op-amp không quan trọng, miễn là nó rất lớn. Nếu độ lợi vi sai của op-amp là 250,000 thay vì 200,000, điều đó chỉ có nghĩa là điện áp ra sẽ giữ gần V<sub>in</sub> hơn một chút (cần ít điện áp vi sai giữa các đầu vào hơn để tạo đầu ra cần thiết). Trong mạch vừa minh hoạ, điện áp ra vẫn sẽ (với mọi mục đích thực tế) bằng điện áp vào không đảo (non-inverting). Vì vậy, độ lợi op-amp (Op-amp gains) không cần được nhà máy đặt chính xác để nhà thiết kế mạch chế tạo được một mạch khuếch đại có độ lợi chính xác. Hồi tiếp âm làm cho hệ tự sửa (self-correcting). Toàn bộ mạch trên đơn giản sẽ bám theo điện áp vào với độ lợi ổn định bằng 1.

Quay lại model bộ khuếch đại vi sai, ta có thể hình dung bộ khuếch đại thuật toán như một nguồn điện áp thay đổi được, điều khiển bởi một *bộ chỉ không* (null detector) cực nhạy, loại meter movement hay thiết bị đo nhạy khác dùng trong các mạch cầu để phát hiện trạng thái cân bằng (không volt). ”Chiết áp” bên trong op-amp tạo ra điện áp thay đổi sẽ di chuyển tới bất kỳ vị trí nào cần thiết để ”cân bằng” điện áp đầu vào đảo và không đảo, sao cho ”bộ chỉ không” có điện áp bằng không đặt lên nó:

![](images/p375_1.png)

Vì ”chiết áp” sẽ di chuyển để tạo điện áp ra cần thiết làm ”bộ chỉ không” thoả mãn ở ”số chỉ” không volt, điện áp ra trở nên bằng điện áp vào: trong trường hợp này là 6 volt. Nếu điện áp vào thay đổi chút nào, ”chiết áp” bên trong op-amp sẽ đổi vị trí để giữ ”bộ chỉ không” cân bằng (chỉ không volt), dẫn tới điện áp ra xấp xỉ bằng điện áp vào ở mọi thời điểm.

Điều này đúng trong dải điện áp mà op-amp có thể xuất ra. Với nguồn cấp +15V/-15V, và một bộ khuếch đại lý tưởng có thể đưa điện áp ra xa đúng bằng vậy, nó sẽ trung thành ”bám theo” điện áp vào giữa các giới hạn +15 volt và -15 volt. Vì lý do này, mạch trên được gọi là *mạch theo điện áp* (voltage follower). Giống như mạch tương ứng dùng một transistor (one-transistor), bộ khuếch đại collector chung (common-collector) (”theo emitter” (emitter-follower)), nó có độ lợi điện áp bằng 1, trở kháng vào cao, trở kháng ra thấp, và độ lợi dòng điện cao. Mạch theo điện áp còn được gọi là *bộ đệm điện áp* (voltage buffers), và được dùng để tăng khả năng cấp dòng (current-sourcing) của các tín hiệu điện áp quá yếu (trở kháng nguồn quá cao) để điều khiển trực tiếp một tải. Model op-amp vẽ trong hình minh hoạ trước cho thấy điện áp ra về bản chất được cách ly khỏi điện áp vào như thế nào, sao cho dòng điện ở chân ra hoàn toàn không được cấp bởi nguồn điện áp vào, mà từ nguồn cấp power cho op-amp.

Cần nhắc rằng nhiều op-amp (op-amps) không thể đưa điện áp ra chính xác tới điện áp đường nguồn (rail) +V/-V. Model 741 là một trong những loại không làm được: khi bão hoà, điện áp ra của nó đạt đỉnh trong khoảng một volt dưới điện áp nguồn +V và trong khoảng 2 volt trên điện áp nguồn -V. Vì vậy, với nguồn cấp chia đôi +15/-15 volt, đầu ra của op-amp 741 có thể lên cao tới +14 volt hoặc xuống thấp tới -13 volt (xấp xỉ), nhưng không xa hơn. Điều này là do thiết kế transistor lưỡng cực của nó. Hai giới hạn điện áp này lần lượt được gọi là *điện áp bão hoà dương* (positive saturation voltage) và *điện áp bão hoà âm* (negative saturation voltage). Các op-amp (op-amps) khác, như model 3130 với transistor hiệu ứng trường (field-effect) ở tầng ra cuối, có khả năng đưa điện áp ra tới cách điện áp *đường nguồn* (rail) này hoặc kia chỉ vài millivolt. Do đó, điện áp bão hoà dương và âm của chúng thực tế bằng điện áp nguồn.

- **ÔN TẬP:**
- Nối đầu ra của op-amp với đầu vào đảo (-) của nó được gọi là *hồi tiếp âm* (negative feedback). Thuật ngữ này có thể được áp dụng rộng rãi cho bất kỳ hệ động nào mà tín hiệu ra được ”hồi tiếp” về đầu vào theo cách nào đó để đạt một điểm cân bằng.
- Khi đầu ra của op-amp được nối *trực tiếp* với đầu vào đảo (-) của nó, ta tạo được một *mạch theo điện áp* (voltage follower). Bất kỳ điện áp tín hiệu nào đặt vào đầu vào không đảo (+) sẽ xuất hiện ở đầu ra.
- Một op-amp có hồi tiếp âm sẽ cố đẩy điện áp ra của nó tới bất kỳ mức nào cần thiết để điện áp vi sai giữa hai đầu vào thực tế bằng không. Độ lợi vi sai của op-amp càng cao, điện áp vi sai đó càng gần không.
- Một số op-amp (op-amps) không thể tạo điện áp ra bằng điện áp nguồn khi bão hoà. Model 741 là một trong số đó. Giới hạn trên và dưới của biên độ dao động điện áp ra của op-amp lần lượt được gọi là *điện áp bão hoà dương* (positive saturation voltage) và *điện áp bão hoà âm* (negative saturation voltage).

## 8.5 Hồi tiếp chia áp

Nếu ta thêm một mạch chia áp vào dây hồi tiếp âm sao cho chỉ một *phần* điện áp ra được hồi tiếp về đầu vào đảo thay vì toàn bộ, điện áp ra sẽ là một *bội số* của điện áp vào (xin nhớ rằng các kết nối nguồn cấp tới op-amp một lần nữa đã được lược bỏ cho đơn giản):

![](images/p376_1.png)

Nếu R<sub>1</sub> và R<sub>2</sub> bằng nhau và V<sub>in</sub> là 6 volt, op-amp sẽ xuất bất kỳ điện áp nào cần thiết để làm rơi 6 volt trên R<sub>1</sub> (để điện áp đầu vào đảo cũng bằng 6 volt, giữ hiệu điện áp giữa hai đầu vào bằng không). Với mạch chia áp 2:1 gồm R<sub>1</sub> và R<sub>2</sub>, việc này sẽ cần 12 volt ở đầu ra của op-amp.

Một cách khác để phân tích mạch này là bắt đầu bằng việc tính độ lớn và chiều dòng điện qua R<sub>1</sub>, khi biết điện áp ở mỗi phía (và do đó, bằng phép trừ, biết điện áp trên R<sub>1</sub>), và điện trở của R<sub>1</sub>. Vì phía bên trái (left-hand) của R<sub>1</sub> nối đất (0 volt) và phía bên phải (right-hand) ở điện thế 6 volt (do hồi tiếp âm giữ điểm đó bằng V<sub>in</sub>), ta thấy có 6 volt trên R<sub>1</sub>. Điều này cho ta dòng điện 6 mA qua R<sub>1</sub> từ trái sang phải. Vì ta biết cả hai đầu vào của op-amp có trở kháng cực cao, ta có thể yên tâm giả định chúng không thêm hay bớt dòng điện nào qua mạch chia. Nói cách khác, ta có thể coi R<sub>1</sub> và R<sub>2</sub> nối tiếp nhau: mọi electron chạy qua R<sub>1</sub> đều phải chạy qua R<sub>2</sub>. Biết dòng điện qua R<sub>2</sub> và điện trở của R<sub>2</sub>, ta có thể tính điện áp trên R<sub>2</sub> (6 volt), và cực tính của nó. Cộng dồn các điện áp từ đất (0 volt) tới phía bên phải (right-hand) của R<sub>2</sub>, ta được 12 volt ở đầu ra.

Khi xem xét hình minh hoạ trước, người ta có thể thắc mắc, ”6 mA dòng điện đó đi đâu?” Hình minh hoạ trước không vẽ toàn bộ đường dòng điện, nhưng trên thực tế nó đến từ phía âm của nguồn cấp DC, qua đất, qua R<sub>1</sub>, qua R<sub>2</sub>, qua chân ra của op-amp, rồi trở về phía dương của nguồn cấp DC qua (các) transistor ra của op-amp. Dùng model bộ chỉ không/chiết áp của op-amp, đường dòng điện trông như thế này:

![](images/p377_1.png)

Nguồn tín hiệu 6 volt không phải cấp dòng điện nào cho mạch: nó chỉ ra lệnh cho op-amp cân bằng điện áp giữa chân vào đảo (-) và chân vào không đảo (+), và khi làm vậy, tạo ra một điện áp ra gấp đôi đầu vào do tác dụng chia áp của hai resistor 1 kΩ.

Ta có thể thay đổi độ lợi điện áp tổng thể của mạch này chỉ bằng cách chỉnh giá trị của R<sub>1</sub> và R<sub>2</sub> (thay đổi tỷ lệ điện áp ra được hồi tiếp về đầu vào đảo). Độ lợi có thể được tính bằng công thức sau:

![](images/p378_1.png)

Lưu ý rằng độ lợi điện áp của kiểu thiết kế mạch khuếch đại này không bao giờ có thể nhỏ hơn 1. Nếu ta hạ R<sub>2</sub> xuống giá trị không ohm, mạch của ta về bản chất sẽ giống hệt mạch theo điện áp, với đầu ra nối trực tiếp với đầu vào đảo. Vì mạch theo điện áp có độ lợi bằng 1, điều này đặt giới hạn độ lợi dưới của bộ khuếch đại không đảo. Tuy nhiên, độ lợi có thể được tăng vượt xa 1, bằng cách tăng R<sub>2</sub> theo tỷ lệ với R<sub>1</sub>.

Cũng lưu ý rằng cực tính của đầu ra khớp với cực tính của đầu vào, giống như với mạch theo điện áp. Điện áp vào dương dẫn tới điện áp ra dương, và ngược lại (so với đất). Vì lý do này, mạch này được gọi là *bộ khuếch đại không đảo* (noninverting amplifier).

Giống như với mạch theo điện áp, ta thấy độ lợi vi sai của op-amp không quan trọng, miễn là nó rất cao. Các điện áp và dòng điện trong mạch này hầu như không thay đổi nếu độ lợi điện áp của op-amp là 250,000 thay vì 200,000. Điều này tương phản rõ rệt với các thiết kế mạch khuếch đại một transistor (single-transistor), nơi Beta của từng transistor ảnh hưởng lớn tới độ lợi tổng thể của bộ khuếch đại. Với hồi tiếp âm, ta có một hệ tự sửa (self-correcting) khuếch đại điện áp theo các tỷ số do các resistor hồi tiếp đặt ra, chứ không theo độ lợi bên trong op-amp.

Hãy xem điều gì xảy ra nếu ta giữ hồi tiếp âm qua mạch chia áp, nhưng đặt điện áp vào ở một vị trí khác:

![](images/p378_2.png)

Khi nối đất đầu vào không đảo, hồi tiếp âm từ đầu ra cũng tìm cách giữ điện áp đầu vào đảo ở 0 volt. Vì lý do này, đầu vào đảo trong mạch này được gọi là *đất ảo* (virtual ground), được hồi tiếp giữ ở điện thế đất (0 volt), nhưng không nối trực tiếp với (chung điện với) đất. Lần này điện áp vào được đặt vào đầu bên trái (left-hand) của mạch chia áp (lại là R<sub>1</sub> = R<sub>2</sub> = 1 kΩ), nên điện áp ra phải dao động tới -6 volt để cân bằng điểm giữa ở điện thế đất (0 volt). Dùng cùng các kỹ thuật như với bộ khuếch đại không đảo, ta có thể phân tích hoạt động của mạch này bằng cách xác định độ lớn và chiều các dòng điện, bắt đầu với R<sub>1</sub>, rồi tiếp tục xác định điện áp ra.

Ta có thể thay đổi độ lợi điện áp tổng thể của mạch này, nói chung, chỉ bằng cách chỉnh giá trị của R<sub>1</sub> và R<sub>2</sub> (thay đổi tỷ lệ điện áp ra được hồi tiếp về đầu vào đảo). Độ lợi có thể được tính bằng công thức sau:

![](images/p378_3.png)

Lưu ý rằng độ lợi điện áp của mạch này *có thể* nhỏ hơn 1, chỉ phụ thuộc vào tỷ số R<sub>2</sub> trên R<sub>1</sub>. Cũng lưu ý rằng điện áp ra luôn có cực tính ngược với điện áp vào. Điện áp vào dương dẫn tới điện áp ra âm, và ngược lại (so với đất). Vì lý do này, mạch này được gọi là *bộ khuếch đại đảo* (inverting amplifier). Đôi khi, công thức độ lợi có một dấu âm (trước phân số R<sub>2</sub>/R<sub>1</sub>) để phản ánh sự đảo cực tính này.

Hai mạch khuếch đại ta vừa khảo sát phục vụ mục đích nhân hoặc chia độ lớn của tín hiệu điện áp vào. Đây chính xác là cách các phép toán nhân và chia thường được thực hiện trong mạch máy tính analog.

- **ÔN TẬP:**
- Bằng cách nối đầu vào đảo (-) của op-amp trực tiếp với đầu ra, ta có hồi tiếp âm, cho ta mạch *theo điện áp* (voltage follower). Bằng cách đưa hồi tiếp âm đó qua một mạch chia áp điện trở (hồi tiếp một *phần* điện áp ra về đầu vào đảo), điện áp ra trở thành một *bội số* của điện áp vào.
- Một mạch op-amp hồi tiếp âm (negative-feedback) có tín hiệu vào đi vào đầu vào không đảo (+) được gọi là *bộ khuếch đại không đảo* (noninverting amplifier). Điện áp ra sẽ cùng cực tính với đầu vào. Độ lợi điện áp được cho bởi phương trình sau: A<sub>V</sub> = (R<sub>2</sub>/R<sub>1</sub>) + 1
- Một mạch op-amp hồi tiếp âm (negative-feedback) có tín hiệu vào đi vào ”đáy” của mạch chia áp điện trở, với đầu vào không đảo (+) nối đất, được gọi là *bộ khuếch đại đảo* (inverting amplifier). Điện áp ra của nó sẽ có cực tính ngược với đầu vào. Độ lợi điện áp được cho bởi phương trình sau: A<sub>V</sub> = -R<sub>2</sub>/R<sub>1</sub>

## 8.6 Một phép so sánh cho hồi tiếp chia áp

Một phép so sánh hữu ích để hiểu các mạch khuếch đại hồi tiếp chia áp là đòn bẩy cơ học, với chuyển động tương đối của hai đầu đòn bẩy biểu diễn sự thay đổi của điện áp vào và ra, còn điểm tựa (điểm xoay) biểu diễn vị trí của điểm đất, thật hoặc ảo.

Lấy ví dụ mạch op-amp không đảo sau. Từ mục trước, ta biết độ lợi điện áp của cấu hình khuếch đại không đảo không bao giờ có thể nhỏ hơn đơn vị (1). Nếu ta vẽ một sơ đồ đòn bẩy cạnh sơ đồ bộ khuếch đại, với khoảng cách giữa điểm tựa và các đầu đòn bẩy biểu diễn giá trị resistor, chuyển động của đòn bẩy sẽ biểu thị sự thay đổi điện áp ở cực vào và cực ra của bộ khuếch đại:

![](images/p380_1.png)

Các nhà vật lý gọi loại đòn bẩy này, với lực vào (lực tác dụng) đặt giữa điểm tựa và đầu ra (tải), là đòn bẩy *loại ba* (third-class). Đặc điểm của nó là độ dời (chuyển động) đầu ra ít nhất lớn bằng độ dời đầu vào – ”độ lợi” ít nhất bằng 1 – và cùng chiều. Đặt một điện áp vào dương vào mạch op-amp này tương tự như dời điểm ”đầu vào” trên đòn bẩy lên trên:

![](images/p381_1.png)

Do đặc tính khuếch đại độ dời (displacement-amplifying) của đòn bẩy, điểm ”đầu ra” sẽ di chuyển xa gấp đôi điểm ”đầu vào”, và cùng chiều. Trong mạch điện tử, điện áp ra sẽ bằng hai lần đầu vào, cùng cực tính. Đặt một điện áp vào âm tương tự như di chuyển đòn bẩy xuống dưới khỏi vị trí ”không” nằm ngang, dẫn tới độ dời đầu ra được khuếch đại cũng âm:

![](images/p381_2.png)

Nếu ta thay đổi tỷ số resistor R<sub>2</sub>/R<sub>1</sub>, ta thay đổi độ lợi của mạch op-amp. Theo cách nói về đòn bẩy, điều này có nghĩa là di chuyển điểm đầu vào so với điểm tựa và đầu đòn bẩy, điều này tương tự làm thay đổi ”độ lợi” độ dời của cơ cấu:

![](images/p382_1.png)

Giờ, bất kỳ tín hiệu vào nào cũng sẽ được khuếch đại bốn lần thay vì hai lần:

![](images/p383_1.png)

Các mạch op-amp đảo cũng có thể được mô hình hoá bằng phép so sánh đòn bẩy. Với cấu hình đảo, điểm đất của mạch chia áp hồi tiếp là đầu vào đảo của op-amp, với đầu vào ở bên trái và đầu ra ở bên phải. Về mặt cơ học, điều này tương đương với đòn bẩy *loại một* (first-class), nơi lực vào (lực tác dụng) nằm ở phía đối diện điểm tựa so với đầu ra (tải):

![](images/p383_2.png)

Với các resistor có giá trị bằng nhau (equal-value) (các đoạn đòn bẩy dài bằng nhau (equal-lengths) ở hai bên điểm tựa), điện áp ra (độ dời) sẽ bằng điện áp vào (độ dời) về độ lớn, nhưng ngược cực tính (chiều). Đầu vào dương dẫn tới đầu ra âm:

![](images/p384_1.png)

Thay đổi tỷ số resistor R<sub>2</sub>/R<sub>1</sub> thay đổi độ lợi của mạch khuếch đại, cũng như thay đổi vị trí điểm tựa trên đòn bẩy thay đổi ”độ lợi” độ dời cơ học của nó. Hãy xét ví dụ sau, trong đó R<sub>2</sub> được làm lớn gấp đôi R<sub>1</sub>:

![](images/p384_2.png)

Tuy nhiên, với cấu hình khuếch đại đảo, có thể có độ lợi nhỏ hơn 1, cũng như với đòn bẩy loại một (first-class). Đảo giá trị R<sub>2</sub> và R<sub>1</sub> tương tự như di chuyển điểm tựa tới vị trí bù của nó trên đòn bẩy: cách đầu ra một phần ba (one-third) chiều dài. Ở đó, độ dời đầu ra sẽ bằng một nửa (one-half) độ dời đầu vào:

![](images/p385_1.png)

## 8.7 Chuyển đổi tín hiệu điện áp sang dòng điện (Voltage-to-current)

Trong mạch thiết bị đo lường, tín hiệu DC thường được dùng làm biểu diễn analog của các phép đo vật lý như nhiệt độ, áp suất, lưu lượng, trọng lượng và chuyển động. Phổ biến nhất, tín hiệu *dòng điện DC* được ưa dùng hơn tín hiệu *điện áp DC*, vì tín hiệu dòng điện có độ lớn bằng nhau chính xác trên suốt vòng mạch nối tiếp mang dòng điện từ nguồn (thiết bị đo) tới tải (bộ chỉ thị, bộ ghi, hoặc bộ điều khiển), còn tín hiệu điện áp trong mạch song song có thể thay đổi từ đầu này sang đầu kia do tổn hao điện trở dây. Hơn nữa, các thiết bị cảm nhận dòng điện (current-sensing) thường có trở kháng thấp (còn các thiết bị cảm nhận điện áp (voltage-sensing) có trở kháng cao), điều này cho các thiết bị cảm nhận dòng điện (current-sensing) khả năng miễn nhiễm nhiễu điện tốt hơn.

Để dùng dòng điện làm biểu diễn analog của một đại lượng vật lý, ta phải có cách nào đó tạo ra một lượng dòng điện chính xác trong mạch tín hiệu. Nhưng làm sao tạo ra một tín hiệu dòng điện chính xác khi ta có thể không biết điện trở của vòng? Câu trả lời là dùng một bộ khuếch đại được thiết kế để giữ dòng điện ở một giá trị định trước, đặt bao nhiêu điện áp cũng được lên mạch tải để duy trì giá trị đó. Một bộ khuếch đại như vậy thực hiện chức năng của một *nguồn dòng* (current source). Một op-amp có hồi tiếp âm là ứng viên hoàn hảo cho nhiệm vụ này:

![](images/p386_1.png)

Điện áp vào của mạch này được giả định đến từ một bố trí cảm biến/bộ khuếch đại vật lý nào đó, được hiệu chuẩn để tạo 1 volt ở 0 phần trăm phép đo vật lý, và 5 volt ở 100 phần trăm phép đo vật lý. Dải tín hiệu dòng điện analog tiêu chuẩn là 4 mA tới 20 mA, lần lượt biểu thị 0% tới 100% dải đo. Ở đầu vào 5 volt, resistor 250 Ω (chính xác) sẽ có 5 volt đặt lên nó, dẫn tới dòng điện 20 mA trong mạch vòng lớn (có R<sub>load</sub>). Giá trị điện trở R<sub>load</sub> là bao nhiêu, hay điện trở dây trong vòng lớn đó là bao nhiêu, đều không quan trọng, miễn là op-amp có điện áp nguồn đủ cao để xuất điện áp cần thiết cho 20 mA chạy qua R<sub>load</sub>. Resistor 250 Ω thiết lập quan hệ giữa điện áp vào và dòng điện ra, trong trường hợp này tạo ra sự tương đương 1-5 V vào / 4-20 mA ra. Nếu ta chuyển tín hiệu vào 1-5 volt thành tín hiệu ra 10-50 mA (một chuẩn thiết bị đo lường công nghiệp cũ, đã lỗi thời), ta sẽ dùng resistor chính xác 100 Ω thay vào.

Một tên gọi khác của mạch này là *bộ khuếch đại độ dẫn truyền* (transconductance amplifier). Trong điện tử, độ dẫn truyền là tỷ số toán học của độ thay đổi dòng điện chia cho độ thay đổi điện áp (∆I / ∆ V), và được đo bằng đơn vị Siemens, cùng đơn vị dùng để biểu thị độ dẫn điện (nghịch đảo toán học của điện trở: dòng điện/điện áp). Trong mạch này, tỷ số độ dẫn truyền được cố định bởi giá trị của resistor 250 Ω, cho một quan hệ dòng điện ra/điện áp vào (current-out/voltage-in) tuyến tính.

- **ÔN TẬP:**
- Trong công nghiệp, tín hiệu dòng điện DC thường được ưa dùng hơn tín hiệu điện áp DC làm biểu diễn analog của các đại lượng vật lý. Dòng điện trong mạch nối tiếp bằng nhau tuyệt đối tại mọi điểm trong mạch đó bất kể điện trở dây, còn điện áp trong mạch nối song song (parallel-connected) có thể thay đổi từ đầu này sang đầu kia do điện trở dây, khiến việc truyền tín hiệu bằng dòng điện (current-signaling) chính xác hơn từ thiết bị ”phát” tới thiết bị ”nhận”.
- Tín hiệu điện áp tương đối dễ tạo ra trực tiếp từ các linh kiện cảm biến, còn tín hiệu dòng điện chính xác thì không. Op-amp (Op-amps) có thể được dùng để ”chuyển đổi” một tín hiệu điện áp thành tín hiệu dòng điện khá dễ dàng. Ở chế độ này, op-amp sẽ xuất bất kỳ điện áp nào cần thiết để duy trì dòng điện qua mạch tín hiệu ở giá trị đúng.

## 8.8 Mạch lấy trung bình và mạch cộng

Nếu ta lấy ba resistor bằng nhau và nối một đầu của mỗi chiếc vào một điểm chung, rồi đặt ba điện áp vào (mỗi điện áp vào một đầu tự do của các resistor), điện áp thấy ở điểm chung sẽ là *trung bình* toán học của ba điện áp đó.

![](images/p387_1.png)

Mạch này thực ra không gì hơn một ứng dụng thực tế của Định lý Millman:

![](images/p387_2.png)

Mạch này thường được gọi là *mạch lấy trung bình thụ động* (passive averager), vì nó tạo ra điện áp trung bình bằng các linh kiện không khuếch đại (non-amplifying). *Thụ động* (Passive) đơn giản có nghĩa đây là một mạch không khuếch đại. Phương trình lớn bên phải mạch lấy trung bình đến từ Định lý Millman, định lý mô tả điện áp tạo ra bởi nhiều nguồn điện áp nối với nhau qua các điện trở riêng. Vì ba resistor trong mạch lấy trung bình bằng nhau, ta có thể đơn giản hoá công thức Millman bằng cách viết R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> đơn giản là R (một điện trở bằng nhau thay vì ba điện trở riêng):

![](images/p388_1.png)

Nếu ta lấy một mạch lấy trung bình thụ động và dùng nó để nối ba điện áp vào một mạch khuếch đại op-amp có độ lợi bằng 3, ta có thể biến chức năng *lấy trung bình* này thành chức năng *cộng*. Kết quả được gọi là mạch *cộng không đảo* (noninverting summer):

![](images/p388_2.png)

Với một mạch chia áp gồm tổ hợp 2 kΩ / 1 kΩ, mạch khuếch đại không đảo sẽ có độ lợi điện áp bằng 3. Bằng cách lấy điện áp từ mạch lấy trung bình thụ động, vốn là tổng của V<sub>1</sub>, V<sub>2</sub> và V<sub>3</sub> chia cho 3, và nhân trung bình đó với 3, ta được một điện áp ra bằng *tổng* của V<sub>1</sub>, V<sub>2</sub> và V<sub>3</sub>:

![](images/p388_3.png)

Có thể làm gần như tương tự với một bộ khuếch đại op-amp đảo, dùng một mạch lấy trung bình thụ động làm một phần của mạch hồi tiếp chia áp. Kết quả được gọi là mạch *cộng đảo* (inverting summer):

![](images/p389_1.png)

Giờ, với phía bên phải (right-hand) của ba resistor lấy trung bình nối với điểm đất ảo của đầu vào đảo của op-amp, Định lý Millman không còn áp dụng trực tiếp như trước. Điện áp ở đất ảo giờ được hồi tiếp âm của op-amp giữ ở 0 volt, trong khi trước đó nó tự do thả nổi tới giá trị trung bình của V<sub>1</sub>, V<sub>2</sub> và V<sub>3</sub>. Tuy nhiên, với mọi giá trị resistor bằng nhau, dòng điện qua mỗi resistor trong ba resistor sẽ tỷ lệ với điện áp vào tương ứng. Vì ba dòng điện đó sẽ *cộng* lại tại nút đất ảo, tổng đại số của các dòng điện đó qua resistor hồi tiếp sẽ tạo ra một điện áp ở V<sub>out</sub> bằng V<sub>1</sub> + V<sub>2</sub> + V<sub>3</sub>, chỉ khác là ngược cực tính. Sự đảo cực tính chính là điều làm mạch này thành mạch cộng *đảo*:

![](images/p389_2.png)

Các mạch cộng (bộ cộng) khá hữu ích trong thiết kế máy tính analog, cũng như các mạch nhân và chia. Một lần nữa, chính độ lợi vi sai cực cao của op-amp cho phép ta chế tạo các mạch hữu ích này với số linh kiện tối thiểu.

- **ÔN TẬP:**
- Mạch *cộng* (summer) là mạch *cộng* (sums) nhiều tín hiệu điện áp analog lại với nhau. Có hai loại mạch cộng op-amp cơ bản: không đảo và đảo.

## 8.9 Chế tạo một bộ khuếch đại vi sai

Một op-amp không có hồi tiếp vốn đã là một bộ khuếch đại vi sai, khuếch đại hiệu điện áp giữa hai đầu vào. Tuy nhiên, độ lợi của nó không thể kiểm soát được, và nhìn chung quá cao để có ích trong thực tế. Cho tới giờ, việc ta áp dụng hồi tiếp âm cho op-amp (op-amps) đã dẫn tới việc thực tế mất đi một trong hai đầu vào, bộ khuếch đại thu được chỉ dùng được để khuếch đại một tín hiệu điện áp vào duy nhất. Tuy nhiên, với một chút khéo léo, ta có thể dựng một mạch op-amp giữ được cả hai đầu vào điện áp, mà vẫn có độ lợi được kiểm soát, đặt bởi các resistor bên ngoài.

![](images/p390_1.png)

Nếu mọi giá trị resistor bằng nhau, bộ khuếch đại này sẽ có độ lợi điện áp vi sai bằng 1. Việc phân tích mạch này về bản chất giống như phân tích bộ khuếch đại đảo, chỉ khác là đầu vào không đảo (+) của op-amp ở một điện áp bằng một phần của V<sub>2</sub>, thay vì nối trực tiếp xuống đất. Như lẽ đương nhiên, V<sub>2</sub> đóng vai trò đầu vào không đảo và V<sub>1</sub> đóng vai trò đầu vào đảo của mạch khuếch đại cuối cùng. Vì vậy:

![](images/p390_2.png)

Nếu muốn có độ lợi vi sai khác 1, ta sẽ phải chỉnh các điện trở trong *cả hai* mạch chia áp trên và dưới, đòi hỏi thay nhiều resistor và cân bằng giữa hai mạch chia để hoạt động đối xứng. Vì những lý do hiển nhiên, điều này không phải lúc nào cũng thực tế.

Một hạn chế khác của thiết kế bộ khuếch đại này là trở kháng vào của nó khá thấp so với một số cấu hình op-amp khác, đáng chú ý nhất là bộ khuếch đại không đảo (đầu vào một đầu (single-ended)). Mỗi nguồn điện áp vào phải đẩy dòng điện qua một điện trở, vốn có trở kháng nhỏ hơn nhiều so với đầu vào trần của riêng một op-amp. May thay, giải pháp cho vấn đề này khá đơn giản. Tất cả những gì ta cần làm là ”đệm” mỗi tín hiệu điện áp vào qua một mạch theo điện áp như thế này:

![](images/p390_3.png)

Giờ các đường vào V<sub>1</sub> và V<sub>2</sub> được nối thẳng vào đầu vào của hai op-amp theo điện áp (voltage-follower op-amps), cho trở kháng rất cao. Hai op-amp (op-amps) bên trái giờ đảm nhận việc đẩy dòng điện qua các resistor thay vì để các nguồn điện áp vào (dù chúng là gì) làm việc đó. Độ phức tạp tăng thêm cho mạch là tối thiểu so với lợi ích đáng kể.

## 8.10 Bộ khuếch đại thiết bị đo (instrumentation amplifier)

Như đã gợi ý trước đó, sẽ có lợi nếu có thể chỉnh độ lợi của mạch khuếch đại mà không phải thay giá trị của nhiều hơn một resistor, như điều cần thiết với thiết kế bộ khuếch đại vi sai trước. Cái gọi là (so-called) bộ khuếch đại *thiết bị đo* (instrumentation) được xây dựng dựa trên phiên bản cuối cùng của bộ khuếch đại vi sai để cho ta khả năng đó:

![](images/p391_1.png)

Mạch trông đáng sợ này được dựng từ một tầng khuếch đại vi sai có đệm với ba resistor mới nối hai mạch đệm với nhau. Hãy coi mọi resistor có giá trị bằng nhau trừ R<sub>gain</sub>. Hồi tiếp âm của op-amp phía trên bên trái (upper-left) làm điện áp ở điểm 1 (đỉnh của R<sub>gain</sub>) bằng V<sub>1</sub>. Tương tự, điện áp ở điểm 2 (đáy của R<sub>gain</sub>) được giữ ở giá trị bằng V<sub>2</sub>. Điều này thiết lập một sụt áp trên R<sub>gain</sub> bằng hiệu điện áp giữa V<sub>1</sub> và V<sub>2</sub>. Sụt áp đó tạo ra dòng điện qua R<sub>gain</sub>, và vì các vòng hồi tiếp của hai op-amp (op-amps) đầu vào không kéo dòng điện nào, cùng lượng dòng điện qua R<sub>gain</sub> đó phải đi qua hai resistor ”R” ở trên và dưới nó. Điều này tạo ra một sụt áp giữa điểm 3 và 4 bằng:

![](images/p391_2.png)

Bộ khuếch đại vi sai thông thường ở phía bên phải (right-hand) của mạch sau đó nhận sụt áp giữa điểm 3 và 4 này, và khuếch đại nó với độ lợi bằng 1 (lại giả định mọi resistor ”R” có giá trị bằng nhau). Dù đây có vẻ là một cách cồng kềnh để chế tạo bộ khuếch đại vi sai, nó có các lợi thế rõ rệt là có trở kháng vào cực cao ở các đầu vào V<sub>1</sub> và V<sub>2</sub> (vì chúng nối thẳng vào đầu vào không đảo của op-amp (op-amps) tương ứng), và độ lợi điều chỉnh được có thể đặt bằng một resistor duy nhất. Biến đổi công thức trên một chút, ta có biểu thức tổng quát cho độ lợi điện áp tổng thể của bộ khuếch đại thiết bị đo:

![](images/p391_3.png)

Dù có thể không thấy rõ khi nhìn sơ đồ, ta có thể thay đổi độ lợi vi sai của bộ khuếch đại thiết bị đo đơn giản bằng cách thay đổi giá trị của một resistor: R<sub>gain</sub>. Đúng vậy, ta vẫn có thể thay đổi độ lợi tổng thể bằng cách thay đổi giá trị một số resistor khác, nhưng việc này sẽ đòi hỏi thay đổi giá trị resistor một cách *cân bằng* để mạch giữ được tính đối xứng. Xin lưu ý rằng độ lợi thấp nhất có thể với mạch trên đạt được khi R<sub>gain</sub> hở hoàn toàn (điện trở vô hạn), và giá trị độ lợi đó là 1.

- **ÔN TẬP:**
- *Bộ khuếch đại thiết bị đo* (instrumentation amplifier) là một mạch op-amp vi sai cho trở kháng vào cao và dễ điều chỉnh độ lợi bằng cách thay đổi một resistor duy nhất.

## 8.11 Mạch vi phân và mạch tích phân

Bằng cách đưa điện kháng vào các vòng hồi tiếp của mạch khuếch đại op-amp, ta có thể làm đầu ra đáp ứng với sự thay đổi của điện áp vào theo *thời gian*. Lấy tên từ các hàm giải tích tương ứng, *mạch tích phân* (integrator) tạo ra điện áp ra tỷ lệ với tích (phép nhân) của điện áp vào và thời gian; còn *mạch vi phân* (differentiator) (đừng nhầm với *vi sai* (differential)) tạo ra điện áp ra tỷ lệ với tốc độ thay đổi của điện áp vào.

Điện dung có thể được định nghĩa là thước đo mức chống lại sự thay đổi điện áp của tụ điện. Điện dung càng lớn, mức chống lại càng nhiều. Tụ điện chống lại sự thay đổi điện áp bằng cách tạo ra dòng điện trong mạch: tức là chúng nạp hoặc xả để đáp ứng với sự thay đổi của điện áp đặt vào. Vậy, tụ điện có điện dung càng lớn thì dòng điện nạp hoặc xả của nó càng lớn ứng với bất kỳ tốc độ thay đổi điện áp nào trên nó. Phương trình cho điều này khá đơn giản:

![](images/p392_1.png)

Phân số *dv/dt* là một biểu thức giải tích biểu diễn tốc độ thay đổi điện áp theo thời gian. Nếu nguồn DC trong mạch trên được tăng đều từ điện áp 15 volt lên điện áp 16 volt trong khoảng thời gian 1 giờ, dòng điện qua tụ điện rất có thể sẽ *rất* nhỏ, vì tốc độ thay đổi điện áp rất thấp (dv/dt = 1 volt / 3600 giây). Tuy nhiên, nếu ta tăng đều nguồn DC từ 15 volt lên 16 volt trong khoảng thời gian ngắn hơn là 1 giây, tốc độ thay đổi điện áp sẽ cao hơn nhiều, và do đó dòng điện nạp sẽ cao hơn nhiều (chính xác là cao hơn 3600 lần). Cùng một lượng thay đổi điện áp, nhưng *tốc độ* thay đổi khác nhau rất nhiều, dẫn tới lượng dòng điện trong mạch khác nhau rất nhiều.

Để đưa vài con số cụ thể vào công thức này, nếu điện áp trên một tụ điện 47 µF thay đổi với tốc độ tuyến tính 3 volt mỗi giây, dòng điện ”qua” tụ điện sẽ là (47 µF)(3 V/s) = 141 µA.

Ta có thể dựng một mạch op-amp đo sự thay đổi điện áp bằng cách đo dòng điện qua tụ điện, và xuất một điện áp tỷ lệ với dòng điện đó:

![](images/p393_1.png)

Phía bên phải (right-hand) của tụ điện được giữ ở điện áp 0 volt, do hiệu ứng ”đất ảo”. Vì vậy, dòng điện ”qua” tụ điện chỉ do *sự thay đổi* của điện áp vào. Một điện áp vào ổn định sẽ không tạo ra dòng điện qua C, nhưng một điện áp vào *đang thay đổi* thì có.

Dòng điện tụ điện chạy qua resistor hồi tiếp, tạo ra một sụt áp trên nó, sụt áp này bằng điện áp ra. Tốc độ thay đổi điện áp vào tuyến tính, dương sẽ dẫn tới một điện áp âm ổn định ở đầu ra op-amp. Ngược lại, tốc độ thay đổi điện áp vào tuyến tính, âm sẽ dẫn tới một điện áp dương ổn định ở đầu ra op-amp. Sự đảo cực tính từ đầu vào sang đầu ra này là do tín hiệu vào (về bản chất) được đưa vào đầu vào đảo của op-amp, nên nó hoạt động như bộ khuếch đại đảo đã nhắc tới trước đó. Tốc độ thay đổi điện áp ở đầu vào càng nhanh (dương hoặc âm), điện áp ở đầu ra càng lớn.

Công thức xác định điện áp ra của mạch vi phân như sau:

![](images/p393_2.png)

Ngoài việc biểu diễn hàm đạo hàm giải tích bên trong máy tính analog, các ứng dụng của mạch này còn gồm các bộ chỉ thị tốc độ thay đổi (rate-of-change) cho thiết bị đo lường quá trình. Một ứng dụng tín hiệu tốc độ thay đổi (rate-of-change) như vậy có thể là giám sát (hoặc điều khiển) tốc độ thay đổi nhiệt độ trong lò nung, nơi tốc độ tăng nhiệt độ quá cao hoặc quá thấp có thể gây hại. Điện áp DC do mạch vi phân tạo ra có thể được dùng để điều khiển một bộ so sánh, bộ so sánh này sẽ phát cảnh báo hoặc kích hoạt một cơ cấu điều khiển nếu tốc độ thay đổi vượt quá một mức đặt trước (pre-set).

Trong điều khiển quá trình, hàm đạo hàm được dùng để đưa ra quyết định điều khiển nhằm duy trì quá trình ở điểm đặt, bằng cách giám sát tốc độ thay đổi của quá trình theo thời gian và hành động để ngăn tốc độ thay đổi quá mức, vốn có thể dẫn tới tình trạng mất ổn định. Các bộ điều khiển điện tử analog dùng các biến thể của mạch này để thực hiện hàm đạo hàm.

Mặt khác, có những ứng dụng mà ta cần chính xác chức năng ngược lại, trong giải tích gọi là *phép tích phân* (integration). Ở đây, mạch op-amp sẽ tạo ra một điện áp ra tỷ lệ với độ lớn và thời lượng mà một tín hiệu điện áp vào đã lệch khỏi 0 volt. Nói cách khác, một tín hiệu vào không đổi sẽ tạo ra một *tốc độ thay đổi* nhất định ở điện áp ra: phép vi phân theo chiều ngược lại. Để làm điều này, tất cả những gì ta phải làm là hoán đổi tụ điện và resistor trong mạch trước:

![](images/p394_1.png)

Như trước, hồi tiếp âm của op-amp bảo đảm đầu vào đảo sẽ được giữ ở 0 volt (đất ảo). Nếu điện áp vào chính xác bằng 0 volt, sẽ không có dòng điện qua resistor, do đó không nạp tụ điện, và do đó điện áp ra sẽ không thay đổi. Ta không thể bảo đảm điện áp ở đầu ra so với đất là bao nhiêu trong tình trạng này, nhưng ta có thể nói điện áp ra *sẽ không đổi*.

Tuy nhiên, nếu ta đặt một điện áp dương không đổi vào đầu vào, đầu ra op-amp sẽ giảm về âm với tốc độ tuyến tính, nhằm tạo ra điện áp thay đổi trên tụ điện cần thiết để duy trì dòng điện được thiết lập bởi hiệu điện áp trên resistor. Ngược lại, một điện áp âm không đổi ở đầu vào dẫn tới một điện áp tăng (dương) tuyến tính ở đầu ra. Tốc độ thay đổi (rate-of-change) của điện áp ra sẽ tỷ lệ với giá trị của điện áp vào.

Công thức xác định điện áp ra của mạch tích phân như sau:

![](images/p394_2.png)

Một ứng dụng của linh kiện này là giữ một ”tổng cộng dồn” mức phơi nhiễm phóng xạ, hay liều lượng, nếu điện áp vào là một tín hiệu tỷ lệ do một máy dò phóng xạ điện tử cung cấp. Bức xạ hạt nhân ở cường độ thấp trong thời gian dài có thể gây hại không kém ở cường độ cao trong thời gian ngắn. Một mạch tích phân sẽ tính tới cả cường độ (độ lớn điện áp vào) lẫn thời gian, tạo ra một điện áp ra biểu diễn tổng liều bức xạ.

Một ứng dụng khác là tích phân một tín hiệu biểu diễn lưu lượng nước, tạo ra một tín hiệu biểu diễn tổng lượng nước đã chảy qua lưu lượng kế. Ứng dụng này của mạch tích phân đôi khi được gọi là *bộ tổng* (totalizer) trong ngành thiết bị đo lường công nghiệp.

- **ÔN TẬP:**
- Mạch *vi phân* (differentiator) tạo ra một điện áp ra không đổi đối với một điện áp vào thay đổi đều.
- Mạch *tích phân* (integrator) tạo ra một điện áp ra thay đổi đều đối với một điện áp vào không đổi.
- Cả hai loại linh kiện đều dễ dựng, dùng các linh kiện điện kháng (thường là tụ điện thay vì cuộn cảm) trong phần hồi tiếp của mạch.

## 8.12 Hồi tiếp dương

Như ta đã thấy, hồi tiếp âm là một nguyên lý cực kỳ hữu ích khi áp dụng cho bộ khuếch đại thuật toán. Chính nó cho phép ta tạo ra tất cả các mạch thực tế này, có thể đặt chính xác độ lợi, tốc độ và các tham số quan trọng khác chỉ với vài thay đổi giá trị resistor. Hồi tiếp âm làm tất cả các mạch này ổn định và tự sửa (self-correcting).

Nguyên lý cơ bản của hồi tiếp âm là đầu ra có xu hướng chuyển theo hướng tạo ra trạng thái cân bằng. Trong một mạch op-amp không có hồi tiếp, không có cơ chế sửa sai nào, và điện áp ra sẽ bão hoà chỉ với lượng điện áp vi sai nhỏ nhất đặt giữa các đầu vào. Kết quả là một bộ so sánh:

Với hồi tiếp âm (điện áp ra được ”hồi tiếp” bằng cách nào đó về đầu vào đảo), mạch có xu hướng tự ngăn mình đẩy đầu ra tới bão hoà hoàn toàn. Thay vào đó, điện áp ra chỉ lên cao hoặc xuống thấp vừa đủ để cân bằng điện áp của hai đầu vào:

![](images/p395_1.png)

Dù đầu ra được hồi tiếp trực tiếp về đầu vào đảo (-) hay được ghép qua một bộ linh kiện, tác dụng đều như nhau: độ lợi điện áp vi sai cực cao của op-amp sẽ được ”thuần hoá” và mạch sẽ đáp ứng theo sự chi phối của ”vòng” hồi tiếp nối đầu ra với đầu vào đảo.

Một loại hồi tiếp khác, cụ thể là *hồi tiếp dương* (positive feedback), cũng được ứng dụng trong mạch op-amp. Không như hồi tiếp âm, nơi điện áp ra được ”hồi tiếp” về đầu vào đảo (-), với hồi tiếp dương, điện áp ra được đưa ngược về đầu vào không đảo (+) bằng cách nào đó. Ở dạng đơn giản nhất, ta có thể nối một đoạn dây thẳng từ đầu ra tới đầu vào không đảo và xem điều gì xảy ra:

![](images/p396_1.png)

Đầu vào đảo vẫn không nối với vòng hồi tiếp, và tự do nhận một điện áp bên ngoài. Hãy xem điều gì xảy ra nếu ta nối đất đầu vào đảo:

![](images/p396_2.png)

Khi đầu vào đảo được nối đất (giữ ở không volt), điện áp ra sẽ được quyết định bởi độ lớn và cực tính của điện áp ở đầu vào không đảo. Nếu điện áp đó tình cờ dương, op-amp cũng sẽ đẩy đầu ra về dương, hồi tiếp điện áp dương đó về đầu vào không đảo, điều này sẽ dẫn tới bão hoà dương hoàn toàn ở đầu ra. Mặt khác, nếu điện áp ở đầu vào không đảo tình cờ bắt đầu ở mức âm, đầu ra op-amp sẽ chuyển theo chiều âm, hồi tiếp về đầu vào không đảo và dẫn tới bão hoà âm hoàn toàn.

Điều ta có ở đây là một mạch có đầu ra *song ổn* (bistable): ổn định ở một trong hai trạng thái (bão hoà dương hoặc bão hoà âm). Một khi đã đạt một trong các trạng thái bão hoà đó, nó sẽ có xu hướng giữ nguyên ở trạng thái đó, không thay đổi. Điều cần để nó chuyển trạng thái là một điện áp đặt vào đầu vào đảo (-) có cùng cực tính, nhưng độ lớn lớn hơn một chút. Ví dụ, nếu mạch của ta bão hoà ở điện áp ra +12 volt, sẽ cần một điện áp vào ở đầu vào đảo ít nhất +12 volt để làm đầu ra thay đổi. Khi nó thay đổi, nó sẽ bão hoà âm hoàn toàn.

Vậy, op-amp có hồi tiếp dương có xu hướng giữ ở bất kỳ trạng thái đầu ra nào nó đang ở. Nó ”chốt” ở một trong hai trạng thái, bão hoà dương hoặc bão hoà âm. Về mặt kỹ thuật, điều này được gọi là *tính trễ* (hysteresis).

Tính trễ có thể là một tính chất hữu ích cho mạch so sánh. Như ta đã thấy, bộ so sánh có thể được dùng để tạo sóng vuông từ bất kỳ loại dạng sóng dốc nào ở đầu vào (sóng sin, sóng tam giác, sóng răng cưa, v.v.). Nếu dạng sóng AC đi vào không có nhiễu (noise-free) (tức là dạng sóng ”thuần”), một bộ so sánh đơn giản sẽ hoạt động tốt.

![](images/p397_1.png)

Tuy nhiên, nếu có bất kỳ bất thường nào trong dạng sóng như các hài hay ”gai” làm điện áp tăng và giảm đáng kể trong khoảng thời gian của một chu kỳ, đầu ra của bộ so sánh có thể chuyển trạng thái một cách bất ngờ:

![](images/p397_2.png)

Bất cứ khi nào có một lần chuyển qua mức điện áp tham chiếu, dù lần chuyển đó nhỏ tới đâu, đầu ra của bộ so sánh sẽ chuyển trạng thái, tạo ra một sóng vuông có các ”glitch”.

Nếu ta thêm một chút hồi tiếp dương vào mạch so sánh, ta sẽ đưa tính trễ vào đầu ra. Tính trễ này sẽ làm đầu ra giữ nguyên trạng thái hiện tại trừ khi điện áp vào AC trải qua một thay đổi *lớn* về độ lớn.

![](images/p398_1.png)

Điều mà resistor hồi tiếp này tạo ra là một tham chiếu kép (dual-reference) cho mạch so sánh. Điện áp đặt vào đầu vào không đảo (+) làm tham chiếu để so sánh với điện áp AC đi vào thay đổi tuỳ theo giá trị điện áp ra của op-amp. Khi đầu ra op-amp bão hoà dương, điện áp tham chiếu ở đầu vào không đảo sẽ dương hơn trước. Ngược lại, khi đầu ra op-amp bão hoà âm, điện áp tham chiếu ở đầu vào không đảo sẽ âm hơn trước. Kết quả dễ hiểu hơn trên đồ thị:

![](images/p398_2.png)

Khi đầu ra op-amp bão hoà dương, điện áp tham chiếu trên có hiệu lực, và đầu ra sẽ không giảm xuống mức bão hoà âm trừ khi đầu vào AC tăng *vượt trên* mức tham chiếu trên đó. Ngược lại, khi đầu ra op-amp bão hoà âm, điện áp tham chiếu dưới có hiệu lực, và đầu ra sẽ không tăng lên mức bão hoà dương trừ khi đầu vào AC giảm *xuống dưới* mức tham chiếu dưới đó. Kết quả lại là một đầu ra sóng vuông (square-wave) sạch, bất chấp lượng méo đáng kể trong tín hiệu vào AC. Để một ”glitch” làm bộ so sánh chuyển từ trạng thái này sang trạng thái khác, nó sẽ phải ít nhất lớn (cao) bằng hiệu giữa các mức điện áp tham chiếu trên và dưới, và ở đúng thời điểm để cắt qua cả hai mức đó.

Một ứng dụng khác của hồi tiếp dương trong mạch op-amp là trong việc dựng các mạch dao động. *Mạch dao động* (oscillator) là một linh kiện tạo ra điện áp ra xoay chiều (AC), hoặc ít nhất là dạng xung. Về mặt kỹ thuật, nó được gọi là linh kiện *phi ổn* (astable): không có trạng thái đầu ra ổn định nào (hoàn toàn không có cân bằng). Mạch dao động là những linh kiện rất hữu ích, và chúng dễ làm chỉ với một op-amp và vài linh kiện bên ngoài.

![](images/p399_1.png)

Khi đầu ra bão hoà dương, V<sub>ref</sub> sẽ dương, và tụ điện sẽ nạp theo chiều dương. Khi V<sub>ramp</sub> vượt V<sub>ref</sub> dù chỉ một chút nhỏ nhất, đầu ra sẽ bão hoà âm, và tụ điện sẽ nạp theo chiều (cực tính) ngược lại. Dao động xảy ra vì hồi tiếp dương diễn ra tức thời còn hồi tiếp âm bị trễ (nhờ một hằng số thời gian RC). Tần số của mạch dao động này có thể được chỉnh bằng cách thay đổi kích thước của bất kỳ linh kiện nào.

- **ÔN TẬP:**
- Hồi tiếp âm tạo ra trạng thái *cân bằng* (equilibrium). Hồi tiếp dương tạo ra trạng thái *trễ* (hysteresis) (xu hướng ”chốt” ở một trong hai trạng thái cực đoan).
- *Mạch dao động* (oscillator) là một linh kiện tạo ra điện áp ra xoay chiều hoặc dạng xung.

## 8.13 Các lưu ý thực tế

Các bộ khuếch đại thuật toán thực có một số khiếm khuyết so với model “lý tưởng”. Một linh kiện thực lệch khỏi một bộ khuếch đại hiệu hoàn hảo. Một trừ một có thể không bằng không. Nó có thể có độ lệch (offset) giống như một meter analog chưa được chỉnh về không. Các đầu vào có thể kéo dòng điện. Các đặc tính có thể trôi theo tuổi thọ và nhiệt độ. Độ lợi có thể giảm ở tần số cao, và pha có thể dịch từ đầu vào sang đầu ra. Các khiếm khuyết này có thể không gây sai số đáng kể nào trong một số ứng dụng, nhưng gây sai số không chấp nhận được trong các ứng dụng khác. Trong một số trường hợp, các sai số này có thể được bù. Đôi khi cần một linh kiện chất lượng cao hơn, giá cao hơn.

### 8.13.1 Độ lợi chế độ chung (Common-mode)

Như đã nói trước đó, một bộ khuếch đại vi sai lý tưởng chỉ khuếch đại *hiệu* điện áp giữa hai đầu vào của nó. Nếu hai đầu vào của một bộ khuếch đại vi sai bị nối tắt với nhau (nhờ đó bảo đảm hiệu điện thế giữa chúng bằng không), sẽ không có thay đổi nào ở điện áp ra với bất kỳ lượng điện áp nào đặt giữa hai đầu vào bị nối tắt đó và đất:

![](images/p400_1.png)

Điện áp chung giữa một trong hai đầu vào và đất, như ”V<sub>common−mode</sub>” trong trường hợp này, được gọi là *điện áp chế độ chung* (common-mode voltage). Khi ta thay đổi điện áp chung này, điện áp ra của bộ khuếch đại vi sai hoàn hảo phải giữ ổn định tuyệt đối (không thay đổi đầu ra với bất kỳ thay đổi tuỳ ý nào ở đầu vào chế độ chung (common-mode)). Điều này tương đương với *độ lợi điện áp chế độ chung* (common-mode voltage gain) bằng không.

![](images/p400_2.png)

Bộ khuếch đại thuật toán, là một bộ khuếch đại vi sai có độ lợi vi sai cao, lý tưởng cũng sẽ có độ lợi chế độ chung (common-mode) bằng không. Tuy nhiên, trong thực tế, điều này không dễ đạt được. Vì vậy, các điện áp chế độ chung (common-mode) chắc chắn sẽ có một số ảnh hưởng tới điện áp ra của op-amp.

Hiệu năng của op-amp thực về mặt này thường được đo nhất theo độ lợi điện áp vi sai của nó (nó khuếch đại hiệu giữa hai điện áp vào bao nhiêu) so với độ lợi điện áp chế độ chung (common-mode) (nó khuếch đại một điện áp chế độ chung (common-mode) bao nhiêu). Tỷ số của cái trước trên cái sau được gọi là *tỷ số triệt chế độ chung* (common-mode rejection ratio), viết tắt là CMRR:

![](images/p400_3.png)

Một op-amp lý tưởng, với độ lợi chế độ chung (common-mode) bằng không, sẽ có CMRR vô hạn. Các op-amp (op-amps) thực có CMRR cao, chiếc 741 phổ biến có khoảng 70 dB, tương ứng với hơn 3,000 một chút nếu tính theo tỷ số.

Vì tỷ số triệt chế độ chung trong một op-amp điển hình rất cao, độ lợi chế độ chung (common-mode) thường không phải là mối lo lớn trong các mạch mà op-amp được dùng với hồi tiếp âm. Nếu điện áp vào chế độ chung (common-mode) của một mạch khuếch đại đột ngột thay đổi, nhờ đó tạo ra một thay đổi tương ứng ở đầu ra do độ lợi chế độ chung (common-mode), thay đổi đó ở đầu ra sẽ nhanh chóng được sửa khi hồi tiếp âm và độ lợi vi sai (lớn hơn độ lợi chế độ chung (common-mode) *rất nhiều*) tác động đưa hệ trở lại cân bằng. Quả nhiên, có thể thấy một thay đổi ở đầu ra, nhưng nó sẽ nhỏ hơn nhiều so với điều bạn có thể nghĩ.

Tuy nhiên, một điều cần lưu ý là độ lợi chế độ chung (common-mode) trong các mạch op-amp vi sai như bộ khuếch đại thiết bị đo. Bên ngoài vỏ kín và độ lợi vi sai cực cao của op-amp, ta có thể gặp độ lợi chế độ chung (common-mode) do sự mất cân bằng giá trị resistor gây ra. Để minh hoạ điều này, ta sẽ chạy một phân tích SPICE trên một bộ khuếch đại thiết bị đo với các đầu vào nối tắt với nhau (không có điện áp vi sai), đặt vào một điện áp chế độ chung (common-mode) để xem điều gì xảy ra. Trước tiên, ta sẽ chạy phân tích cho thấy điện áp ra của một mạch cân bằng hoàn hảo. Ta sẽ kỳ vọng không thấy thay đổi nào ở điện áp ra khi điện áp chế độ chung (common-mode) thay đổi:

![](images/p401_1.png)

```
instrumentation amplifier
v1 1 0
rin1 1 0 9e12
rjump 1 4 1e-12
rin2 4 0 9e12
e1 3 0 1 2 999k
e2 6 0 4 5 999k
e3 9 0 8 7 999k
rload 9 0 10k
r1 2 3 10k
rgain 2 5 10k
r2 5 6 10k
r3 3 7 10k
r4 7 9 10k
r5 6 8 10k
r6 8 0 10k
.dc v1 0 10 1
.print dc v(9)
.end

v1            v(9)
0.000E+00     0.000E+00
1.000E+00     1.355E-16
2.000E+00     2.710E-16
3.000E+00     0.000E+00   As you can see, the output voltage v(9)
4.000E+00     5.421E-16   hardly changes at all for a common-mode
5.000E+00     0.000E+00   input voltage (v1) that sweeps from 0
6.000E+00     0.000E+00   to 10 volts.
7.000E+00     0.000E+00
8.000E+00     1.084E-15
9.000E+00    -1.084E-15
1.000E+01     0.000E+00
```

Ngoài những sai lệch rất nhỏ (thực ra do các điểm kỳ quặc của SPICE chứ không phải hành vi thực của mạch), đầu ra vẫn ổn định ở đúng chỗ của nó: ở 0 volt, với chênh lệch điện áp vào bằng không. Tuy nhiên, hãy đưa vào mạch một sự mất cân bằng resistor, tăng giá trị R<sub>5</sub> từ 10,000 Ω lên 10,500 Ω, và xem điều gì xảy ra (netlist đã được lược bỏ cho ngắn gọn – thứ duy nhất bị thay đổi là giá trị của R<sub>5</sub>):

```
v1           v(9)
0.000E+00     0.000E+00
1.000E+00    -2.439E-02
2.000E+00    -4.878E-02
3.000E+00    -7.317E-02   This time we see a significant variation
4.000E+00    -9.756E-02   (from 0 to 0.2439 volts) in output voltage
5.000E+00    -1.220E-01   as the common-mode input voltage sweeps
6.000E+00    -1.463E-01   from 0 to 10 volts as it did before.
7.000E+00    -1.707E-01
8.000E+00    -1.951E-01
9.000E+00    -2.195E-01
1.000E+01    -2.439E-01
```

Chênh lệch điện áp vào của ta vẫn bằng không volt, nhưng điện áp ra thay đổi đáng kể khi điện áp chế độ chung (common-mode) thay đổi. Điều này cho thấy có độ lợi chế độ chung (common-mode), thứ mà ta đang cố tránh. Hơn thế nữa, đó là độ lợi chế độ chung (common-mode) do chính ta tạo ra, không liên quan gì tới khiếm khuyết trong bản thân các op-amp (op-amps). Với độ lợi vi sai đã được hạ nhiều (much-tempered) (thực ra bằng 3 trong mạch cụ thể này) và không có hồi tiếp âm bên ngoài mạch, độ lợi chế độ chung (common-mode) này sẽ không được kiểm soát trong một ứng dụng tín hiệu thiết bị đo.

Chỉ có một cách để sửa độ lợi chế độ chung (common-mode) này, đó là cân bằng mọi giá trị resistor. Khi thiết kế bộ khuếch đại thiết bị đo từ linh kiện rời (thay vì mua một chiếc trong vỏ tích hợp), nên có phương tiện tinh chỉnh ít nhất một trong bốn resistor nối với op-amp cuối để có thể ”tinh chỉnh loại bỏ” mọi độ lợi chế độ chung (common-mode) như vậy. Việc có phương tiện ”tinh chỉnh” mạng resistor cũng có thêm các lợi ích khác. Giả sử mọi giá trị resistor đều chính xác như phải có, nhưng có độ lợi chế độ chung (common-mode) do khiếm khuyết ở một trong các op-amp (op-amps). Với khả năng điều chỉnh, điện trở có thể được tinh chỉnh để bù cho độ lợi không mong muốn này.

Một điểm kỳ quặc của một số model op-amp là hiện tượng *chốt* (latch-up) đầu ra, thường do điện áp vào chế độ chung (common-mode) vượt quá giới hạn cho phép. Nếu điện áp chế độ chung (common-mode) nằm ngoài giới hạn nhà sản xuất quy định, đầu ra có thể đột ngột ”chốt” ở mức cao (bão hoà ở điện áp ra tối đa). Trong các bộ khuếch đại thuật toán đầu vào JFET (JFET-input), hiện tượng chốt (latch-up) có thể xảy ra nếu điện áp vào chế độ chung (common-mode) tiến quá gần điện áp đường nguồn âm. Ví dụ, trên op-amp TL082, điều này xảy ra khi điện áp vào chế độ chung (common-mode) tới cách điện áp đường nguồn âm khoảng 0.7 volt. Tình huống như vậy dễ xảy ra trong một mạch nguồn đơn (single-supply), nơi đường nguồn âm là đất (0 volt), và tín hiệu vào tự do dao động tới 0 volt.

Hiện tượng chốt (Latch-up) cũng có thể bị kích bởi điện áp vào chế độ chung (common-mode) *vượt quá* điện áp đường nguồn, âm hoặc dương. Theo nguyên tắc, bạn không bao giờ nên để bất kỳ điện áp vào nào tăng cao hơn điện áp đường nguồn dương, hoặc tụt xuống thấp hơn điện áp đường nguồn âm, ngay cả khi op-amp đang xét được bảo vệ chống chốt (latch-up) (như các model op-amp 741 và 1458). Ít nhất thì hành vi của op-amp có thể trở nên khó đoán. Tệ nhất thì kiểu chốt (latch-up) bị kích bởi điện áp vào vượt quá điện áp nguồn có thể phá huỷ op-amp.

Dù vấn đề này có vẻ dễ tránh, khả năng xảy ra của nó cao hơn bạn có thể nghĩ. Hãy xét trường hợp một mạch bộ khuếch đại thuật toán trong lúc cấp nguồn (power-up). Nếu mạch nhận toàn bộ điện áp tín hiệu vào *trước khi* nguồn cấp của chính nó có đủ thời gian để nạp các tụ lọc, điện áp vào chế độ chung (common-mode) có thể dễ dàng vượt quá điện áp đường nguồn trong một thời gian ngắn. Nếu op-amp nhận điện áp tín hiệu từ một mạch được cấp bởi một nguồn power khác, và nguồn power của chính nó bị hỏng, (các) điện áp tín hiệu có thể vượt quá điện áp đường nguồn trong một khoảng thời gian không xác định!

### 8.13.2 Điện áp lệch (Offset voltage)

Một mối quan tâm thực tế khác về hiệu năng op-amp là *độ lệch điện áp* (voltage offset). Tức là, hiệu ứng điện áp ra khác không volt khi hai cực vào bị nối tắt với nhau. Hãy nhớ rằng trên hết, bộ khuếch đại thuật toán là bộ khuếch đại vi sai: chúng được thiết kế để khuếch đại hiệu điện áp giữa hai điểm nối vào và không gì khác. Khi hiệu điện áp vào đó chính xác bằng không volt, ta sẽ (lý tưởng) kỳ vọng có chính xác không volt ở đầu ra. Tuy nhiên, trong thực tế điều này hiếm khi xảy ra. Ngay cả khi op-amp đang xét có độ lợi chế độ chung (common-mode) bằng không (CMRR vô hạn), điện áp ra có thể không bằng không khi cả hai đầu vào bị nối tắt với nhau. Sự sai lệch khỏi không này được gọi là *độ lệch* (offset).

![](images/p404_1.png)

Một op-amp hoàn hảo sẽ xuất chính xác không volt khi cả hai đầu vào bị nối tắt với nhau và nối đất. Tuy nhiên, hầu hết op-amp (op-amps) mua sẵn sẽ đẩy đầu ra tới mức bão hoà, âm hoặc dương. Trong ví dụ vẽ ở trên, điện áp ra bão hoà ở giá trị dương 14.7 volt, chỉ thấp hơn +V (+15 volt) một chút do giới hạn bão hoà dương của op-amp cụ thể này. Vì độ lệch trong op-amp này đang đẩy đầu ra tới điểm bão hoà hoàn toàn, không có cách nào biết có bao nhiêu điện áp lệch ở đầu ra. Nếu nguồn cấp chia đôi +V/-V có điện áp đủ cao, ai biết được, có lẽ đầu ra sẽ lên tới vài trăm volt theo chiều này hay chiều kia do tác dụng của độ lệch!

Vì lý do này, điện áp lệch thường được biểu thị theo lượng chênh lệch điện áp *vào* tương đương gây ra hiệu ứng này. Nói cách khác, ta hình dung op-amp là hoàn hảo (hoàn toàn không có độ lệch), và có một điện áp nhỏ được đặt nối tiếp với một trong các đầu vào để đẩy điện áp ra theo chiều này hay chiều kia khỏi không. Vì độ lợi vi sai của op-amp rất cao, con số ”điện áp lệch đầu vào” không cần lớn mới giải thích được điều ta thấy khi các đầu vào bị nối tắt:

![](images/p404_2.png)

Điện áp lệch có xu hướng gây ra các sai số nhỏ trong bất kỳ mạch op-amp nào. Vậy làm sao ta bù cho nó? Không như độ lợi chế độ chung (common-mode), nhà sản xuất thường có sẵn phương tiện để tinh chỉnh độ lệch của một op-amp đóng gói. Thường thì hai cực thêm trên vỏ op-amp được dành để nối một chiết áp ”tinh chỉnh” bên ngoài. Các điểm nối này được ghi nhãn *offset null* (triệt lệch) và được dùng theo cách chung như sau:

![](images/p405_1.png)

Trên các op-amp (op-amps) đơn như 741 và 3130, các điểm nối offset null là chân 1 và 5 trên vỏ DIP 8 chân (8-pin). Các model op-amp khác có thể có các điểm nối offset null ở các chân khác, và/hoặc cần một cấu hình nối chiết áp tinh chỉnh hơi khác. Một số op-amp (op-amps) hoàn toàn không có chân offset null! Hãy tra thông số của nhà sản xuất để biết chi tiết.

### 8.13.3 Dòng điện phân cực (Bias current)

Các đầu vào trên op-amp có trở kháng vào cực cao. Tức là, dòng điện đi vào hoặc đi ra khỏi hai điểm nối tín hiệu vào của op-amp cực kỳ nhỏ. Với hầu hết mục đích phân tích mạch op-amp, ta coi như chúng hoàn toàn không tồn tại. Ta phân tích mạch như thể hoàn toàn không có dòng điện nào đi vào hoặc đi ra khỏi các điểm nối vào.

Tuy nhiên, bức tranh lý tưởng này không hoàn toàn đúng. Op-amp (Op-amps), đặc biệt là các op-amp (op-amps) có transistor lưỡng cực ở đầu vào, phải có một lượng dòng điện nào đó qua các điểm nối vào để mạch bên trong của chúng được phân cực đúng. Các dòng điện này, một cách hợp lý, được gọi là *dòng điện phân cực* (bias currents). Trong một số điều kiện, dòng điện phân cực của op-amp có thể gây vấn đề. Mạch sau minh hoạ một trong các điều kiện gây vấn đề đó:

![](images/p405_2.png)

Thoạt nhìn, ta không thấy vấn đề rõ ràng nào với mạch này. Một cặp nhiệt điện, tạo ra một điện áp nhỏ tỷ lệ với nhiệt độ (thực ra là một điện áp tỷ lệ với *hiệu* nhiệt độ giữa mối nối đo và mối nối ”tham chiếu” hình thành khi các dây hợp kim của cặp nhiệt điện nối với các dây đồng dẫn tới op-amp), đẩy op-amp về dương hoặc âm. Nói cách khác, đây là một kiểu mạch so sánh, so sánh nhiệt độ giữa mối nối cặp nhiệt điện ở đầu xa và mối nối tham chiếu (gần op-amp). Vấn đề là thế này: vòng dây do cặp nhiệt điện tạo thành không cung cấp đường đi cho cả hai dòng điện phân cực đầu vào, vì cả hai dòng điện phân cực đều cố đi cùng một chiều (hoặc vào op-amp hoặc ra khỏi nó).

![](images/p406_1.png)

Để mạch này hoạt động đúng, ta phải nối đất một trong các dây vào, nhờ đó tạo đường đi tới (hoặc từ) đất cho cả hai dòng điện:

![](images/p406_2.png)

Không hẳn là một vấn đề hiển nhiên, nhưng là một vấn đề rất thật!

Một cách khác mà dòng điện phân cực đầu vào có thể gây rắc rối là làm rơi các điện áp không mong muốn trên các điện trở trong mạch. Lấy mạch này làm ví dụ:

![](images/p406_3.png)

Ta kỳ vọng một mạch theo điện áp như mạch trên tái tạo chính xác điện áp vào ở đầu ra. Nhưng còn điện trở nối tiếp với nguồn điện áp vào thì sao? Nếu có bất kỳ dòng điện phân cực nào qua đầu vào không đảo (+), nó sẽ làm rơi một điện áp trên R<sub>in</sub>, nhờ đó làm điện áp ở đầu vào không đảo không bằng giá trị V<sub>in</sub> thực. Dòng điện phân cực thường ở mức microamp, nên sụt áp trên R<sub>in</sub> sẽ không nhiều, trừ khi R<sub>in</sub> rất lớn. Một ví dụ về ứng dụng mà điện trở vào (R<sub>in</sub>) *sẽ* rất lớn là các điện cực đầu dò pH, nơi một điện cực có một lớp chắn thuỷ tinh thấm ion (ion-permeable) (một chất dẫn điện rất kém, với điện trở hàng triệu Ω).

Nếu ta thực sự chế tạo một mạch op-amp để đo điện áp điện cực pH, có lẽ ta sẽ muốn dùng một op-amp đầu vào FET hoặc MOSFET (IGFET) thay vì loại chế tạo bằng transistor lưỡng cực (để dòng điện phân cực đầu vào nhỏ hơn). Nhưng ngay cả khi đó, các dòng điện phân cực nhỏ còn lại vẫn có thể gây sai số đo, nên ta phải tìm cách giảm thiểu chúng bằng thiết kế tốt.

Một cách làm điều đó dựa trên giả định rằng hai dòng điện phân cực đầu vào sẽ bằng nhau. Trong thực tế, chúng thường gần bằng nhau, hiệu giữa chúng được gọi là *dòng điện lệch đầu vào* (input offset current). Nếu chúng bằng nhau, ta có thể triệt tiêu tác dụng của sụt áp trên điện trở vào bằng cách chèn một lượng điện trở bằng như vậy nối tiếp với đầu vào kia, như thế này:

![](images/p407_1.png)

Với điện trở bổ sung được thêm vào mạch, điện áp ra sẽ gần V<sub>in</sub> hơn trước, ngay cả khi có độ lệch nào đó giữa hai dòng điện vào.

Với cả mạch khuếch đại đảo lẫn không đảo, resistor bù dòng điện phân cực được đặt nối tiếp với đầu vào không đảo (+) để bù cho các sụt áp do dòng điện phân cực trong mạng chia áp:

![](images/p407_2.png)

![](images/p408_1.png)

Trong cả hai trường hợp, giá trị resistor bù được xác định bằng cách tính giá trị điện trở song song của R<sub>1</sub> và R<sub>2</sub>. Tại sao giá trị lại bằng tương đương *song song* của R<sub>1</sub> và R<sub>2</sub>? Khi dùng Định lý Chồng chất để tính sụt áp do dòng điện phân cực của đầu vào đảo (-) tạo ra, ta coi dòng điện phân cực như thể nó đến từ một nguồn dòng bên trong op-amp và ngắn mạch (short-circuit) mọi nguồn điện áp (V<sub>in</sub> và V<sub>out</sub>). Điều này cho hai đường song song cho dòng điện phân cực (qua R<sub>1</sub> và qua R<sub>2</sub>, cả hai xuống đất). Ta muốn lặp lại tác dụng của dòng điện phân cực lên đầu vào không đảo (+), nên giá trị resistor ta chọn để chèn nối tiếp với đầu vào đó cần bằng R<sub>1</sub> song song với R<sub>2</sub>.

Một vấn đề liên quan, thỉnh thoảng gặp ở sinh viên mới học dựng mạch bộ khuếch đại thuật toán, là do thiếu kết nối đất chung tới nguồn cấp. Điều *bắt buộc* để op-amp hoạt động đúng là một cực nào đó của nguồn cấp DC phải chung với kết nối ”đất” của (các) tín hiệu vào. Điều này cung cấp một đường đi trọn vẹn cho các dòng điện phân cực, (các) dòng điện hồi tiếp, và cho dòng điện tải (đầu ra). Lấy ví dụ hình minh hoạ mạch này, cho thấy một nguồn cấp được nối đất đúng cách:

![](images/p408_2.png)

Ở đây, các mũi tên chỉ đường đi của dòng electron qua các pin của nguồn cấp, cả để cấp nguồn cho mạch bên trong của op-amp (cái ”chiết áp” bên trong nó điều khiển điện áp ra), lẫn để cấp nguồn cho vòng hồi tiếp gồm resistor R<sub>1</sub> và R<sub>2</sub>. Tuy nhiên, giả sử kết nối đất của nguồn cấp DC ”chia đôi” này bị bỏ đi. Tác dụng của việc này rất sâu sắc:

![](images/p409_1.png)

Không electron nào có thể chạy vào hoặc ra khỏi cực ra của op-amp, vì đường tới nguồn cấp là một ”ngõ cụt”. Vì vậy, không electron nào chạy qua kết nối đất bên trái R<sub>1</sub>, cũng không qua vòng hồi tiếp. Điều này thực chất làm op-amp vô dụng: nó không thể duy trì dòng điện qua vòng hồi tiếp, cũng không qua một tải nối đất, vì không có kết nối nào từ bất kỳ điểm nào của nguồn cấp xuống đất.

Các dòng điện phân cực cũng bị chặn, vì chúng phụ thuộc vào một đường đi tới nguồn cấp và trở về nguồn vào qua đất. Sơ đồ sau cho thấy các dòng điện phân cực (chỉ riêng chúng), khi chúng đi qua các cực vào của op-amp, qua các cực base của các transistor đầu vào, và cuối cùng qua (các) cực của nguồn cấp và trở về đất.

![](images/p410_1.png)

Không có mốc đất trên nguồn cấp, các dòng điện phân cực sẽ không có đường đi trọn vẹn thành mạch, và chúng sẽ dừng lại. Vì transistor lưỡng cực tiếp giáp là linh kiện điều khiển bằng dòng điện (current-controlled), điều này cũng làm tầng vào của op-amp vô dụng, vì cả hai transistor đầu vào sẽ bị buộc vào trạng thái ngắt do hoàn toàn thiếu dòng điện base.

- **ÔN TẬP:**
- Đầu vào op-amp (Op-amp) thường dẫn các dòng điện rất nhỏ, gọi là *dòng điện phân cực* (bias currents), cần để phân cực đúng tầng khuếch đại transistor đầu tiên bên trong mạch của op-amp (op-amps’). Dòng điện phân cực nhỏ (ở mức microamp), nhưng đủ lớn để gây vấn đề trong một số ứng dụng.
- Dòng điện phân cực ở cả hai đầu vào *phải* có đường đi để chạy tới một trong hai ”đường nguồn” (rails) hoặc tới đất. Chỉ có một đường dẫn điện từ đầu vào này sang đầu vào kia là không đủ.
- Để triệt tiêu mọi điện áp lệch do dòng điện phân cực chạy qua các điện trở, chỉ cần thêm một điện trở tương đương nối tiếp với đầu vào op-amp kia (gọi là *resistor bù* (compensating resistor)). Biện pháp sửa này dựa trên giả định rằng hai dòng điện phân cực đầu vào sẽ bằng nhau.
- Bất kỳ sự chênh lệch nào giữa các dòng điện phân cực trong op-amp tạo thành cái gọi là *dòng điện lệch đầu vào* (input offset current).
- Điều thiết yếu để op-amp hoạt động đúng là phải có mốc đất ở một cực nào đó của nguồn cấp, để tạo đường đi trọn vẹn cho các dòng điện phân cực, (các) dòng điện hồi tiếp, và dòng điện tải.

### 8.13.4 Trôi (Drift)

Là linh kiện semiconductor, op-amp (op-amps) chịu những thay đổi nhỏ về hành vi khi nhiệt độ làm việc thay đổi. Mọi thay đổi về hiệu năng op-amp theo nhiệt độ đều thuộc nhóm *trôi* (drift) của op-amp. Các tham số trôi có thể được quy định cho dòng điện phân cực, điện áp lệch, và những thứ tương tự. Hãy tra datasheet của nhà sản xuất để biết chi tiết về bất kỳ op-amp cụ thể nào.

Để giảm thiểu trôi op-amp, ta có thể chọn một op-amp được chế tạo để có độ trôi tối thiểu, và/hoặc ta có thể cố hết sức giữ nhiệt độ làm việc ổn định nhất có thể. Biện pháp sau có thể bao gồm việc cung cấp một hình thức điều khiển nhiệt độ nào đó cho bên trong thiết bị chứa (các) op-amp. Điều này không kỳ lạ như thoạt nghe. Ví dụ, các máy tạo điện áp tham chiếu chính xác chuẩn phòng thí nghiệm (Laboratory-standard) đôi khi được biết là dùng ”lò” để giữ các linh kiện nhạy (như diode zener) ở nhiệt độ không đổi. Nếu độ chính xác cực cao được mong muốn hơn các yếu tố thông thường là chi phí và tính linh hoạt, đây có thể là một lựa chọn đáng cân nhắc.

- **ÔN TẬP:**
- Op-amp (Op-amps), là linh kiện semiconductor, dễ bị ảnh hưởng bởi biến đổi nhiệt độ. Mọi biến đổi về hiệu năng bộ khuếch đại do thay đổi nhiệt độ được gọi là *trôi* (drift). Trôi được giảm thiểu tốt nhất bằng cách điều khiển nhiệt độ môi trường.

### 8.13.5 Đáp ứng tần số

Với độ lợi điện áp vi sai cao khủng khiếp, op-amp (op-amps) là ứng viên hàng đầu cho một hiện tượng gọi là *dao động hồi tiếp* (feedback oscillation). Hẳn bạn đã nghe hiệu ứng âm thanh tương đương khi âm lượng (độ lợi) của hệ thống loa phát thanh công cộng (public-address) hay hệ thống khuếch đại micro khác bị vặn quá to: tiếng rít the thé do dạng sóng âm thanh ”hồi tiếp” qua micro để được khuếch đại lại. Một mạch op-amp có thể biểu hiện cùng hiệu ứng này, với hồi tiếp xảy ra bằng điện thay vì bằng âm thanh.

Một ví dụ điển hình về điều này thấy ở op-amp 3130, nếu nó được nối thành mạch theo điện áp với số kết nối dây tối thiểu (hai đầu vào, đầu ra, và các kết nối nguồn cấp). Đầu ra của op-amp này sẽ tự dao động (self-oscillate) do độ lợi cao, bất kể điện áp vào là gì. Để chống lại điều này, phải nối một *tụ bù* (compensation capacitor) nhỏ vào hai cực được bố trí riêng (specially-provided) trên op-amp. Tụ điện tạo một đường trở kháng cao (high-impedance) để hồi tiếp âm diễn ra bên trong mạch của op-amp, nhờ đó giảm độ lợi AC và ngăn các dao động không mong muốn. Nếu op-amp được dùng để khuếch đại tín hiệu tần số cao (high-frequency), tụ bù này có thể không cần, nhưng nó hoàn toàn thiết yếu cho hoạt động với tín hiệu DC hoặc AC tần số thấp (low-frequency).

Một số op-amp (op-amps), như model 741, có tụ bù tích hợp sẵn để giảm thiểu nhu cầu linh kiện bên ngoài. Sự đơn giản được cải thiện này không phải không có cái giá: do tụ điện đó có mặt bên trong op-amp, hồi tiếp âm có xu hướng mạnh lên khi tần số làm việc tăng (điện kháng của tụ điện đó giảm ở tần số cao hơn). Kết quả là độ lợi điện áp vi sai của op-amp giảm khi tần số tăng: nó trở thành một bộ khuếch đại kém hiệu quả hơn ở tần số cao hơn.

Các nhà sản xuất op-amp (Op-amp) sẽ công bố các đường đáp ứng tần số cho sản phẩm của họ. Vì độ lợi vi sai đủ cao là hoàn toàn thiết yếu cho hoạt động hồi tiếp tốt trong mạch op-amp, đáp ứng độ lợi/tần số của op-amp thực chất giới hạn ”băng thông” hoạt động của nó. Nhà thiết kế mạch phải tính tới điều này nếu muốn duy trì hiệu năng tốt trên dải tần số tín hiệu yêu cầu.

- **ÔN TẬP:**
- Do các điện dung bên trong op-amp (op-amps), độ lợi điện áp vi sai của chúng có xu hướng giảm khi tần số vào tăng. Các đường đáp ứng tần số của op-amp (op-amps) có sẵn từ nhà sản xuất.

### 8.13.6 Dịch pha từ đầu vào tới đầu ra

Để minh hoạ sự dịch pha từ đầu vào tới đầu ra của một bộ khuếch đại thuật toán (op-amp), chiếc OPA227 đã được thử nghiệm trong phòng thí nghiệm của chúng tôi. OPA227 được lắp theo cấu hình không đảo (non-inverting) điển hình (Hình 8.1).

![](images/p412_1.png)

Hình 8.1: Tầng không đảo (Non-inverting) dùng OPA227

Cấu hình mạch yêu cầu độ lợi tín hiệu ∼=34 V/V hay ∼=50 dB. Kích thích đầu vào tại Vsrc được đặt ở 10 mVp, và ba tần số cần quan tâm: 2.2 kHz, 22 kHz, và 220 MHz *(ghi chú: đúng là 220 kHz)*. Đường độ lợi và pha vòng hở theo tần số của OPA227 được vẽ trong Hình 8.2.

![](images/p412_2.png)

Hình 8.2: Đồ thị A<sub>V</sub> và Φ theo Tần số

Để giúp dự đoán dịch pha vòng kín từ đầu vào tới đầu ra, ta có thể dùng đường độ lợi và pha vòng hở. Vì cấu hình mạch yêu cầu độ lợi vòng kín, hay 1/β, bằng ∼=50 dB, đường độ lợi vòng kín cắt đường độ lợi vòng hở ở khoảng 22 kHz. Sau giao điểm này, đường độ lợi vòng kín suy giảm với độ dốc điển hình 20 dB/decade của các bộ khuếch đại hồi tiếp điện áp, và bám theo đường độ lợi vòng hở.

Điều thực sự đang diễn ra ở đây là hồi tiếp âm từ vòng kín làm thay đổi đáp ứng vòng hở. Khép vòng bằng hồi tiếp âm thiết lập một cực vòng kín ở 22 kHz. Giống như cực trội trong đường pha vòng hở, ta sẽ kỳ vọng có dịch pha trong đáp ứng vòng kín. Ta sẽ thấy dịch pha bao nhiêu?

Vì cực mới giờ ở 22 kHz, đây cũng là điểm -3 dB khi cực bắt đầu làm suy giảm vòng kín lần nữa với 20 dB mỗi decade như đã nói trước đó. Như với bất kỳ cực nào trong lý thuyết điều khiển cơ bản, dịch pha bắt đầu xảy ra một decade tần số trước cực, và kết thúc ở 90<sup>o</sup> dịch pha một decade tần số sau cực. Vậy điều này dự đoán gì cho đáp ứng vòng kín trong mạch của ta?

Điều này sẽ dự đoán dịch pha bắt đầu ở 2.2 kHz, với 45<sup>o</sup> dịch pha ở điểm -3 dB 22 kHz, và cuối cùng kết thúc với 90<sup>o</sup> dịch pha ở 220 kHz. Ba Hình dưới đây là ảnh chụp máy hiện sóng ở các tần số cần quan tâm cho mạch OPA227 của ta. Hình 8.3 được đặt ở 2.2 kHz, và không có dịch pha đáng kể nào. Hình 8.4 được đặt ở 220 kHz *(ghi chú: đúng là 22 kHz)*, và ghi nhận được ∼=45<sup>o</sup> dịch pha. Cuối cùng, Hình 8.5 được đặt ở 220 MHz *(ghi chú: đúng là 220 kHz)*, và ghi nhận được ∼=90<sup>o</sup> dịch pha như dự kiến. Các đồ thị máy hiện sóng được chụp bằng LeCroy 44x Wavesurfer. Đồ thị máy hiện sóng cuối cùng dùng que đo x1 với chế độ kích đặt ở HF reject.

![](images/p413_1.png)

Hình 8.3: OPA227 Av=50dB @ 2.2 kHz

## 8.14 Các model bộ khuếch đại thuật toán

![](images/p414_1.png)

Hình 8.4: OPA227 Av=50dB @ 22 kHz

![](images/p414_2.png)

Hình 8.5: OPA227 Av=50dB @ 220 kHz

Dù nhắc tới bộ khuếch đại thuật toán thường gợi hình ảnh các linh kiện semiconductor được chế tạo dưới dạng mạch tích hợp trên một chip silicon nhỏ xíu, các op-amp (op-amps) đầu tiên thực ra là mạch đèn chân không. Bộ khuếch đại thuật toán đa dụng thương mại đầu tiên được George A. Philbrick Researches, Incorporated sản xuất năm 1952. Được ký hiệu là K2-W, nó được chế tạo quanh hai đèn triode đôi (twin-triode) lắp trong một cụm có đế octal (8 chân (8-pin)) để dễ lắp đặt và bảo dưỡng trong khung máy thiết bị điện tử thời đó. Cụm này trông giống thế này:

![](images/p415_1.png)

Sơ đồ mạch cho thấy hai đèn, cùng mười resistor và hai tụ điện, một thiết kế mạch khá đơn giản ngay cả theo tiêu chuẩn năm 1952:

![](images/p415_2.png)

Trong trường hợp bạn chưa quen với hoạt động của đèn chân không, chúng hoạt động tương tự transistor IGFET loại nghèo (depletion-type) kênh N (N-channel): tức là chúng dẫn nhiều dòng điện hơn khi lưới điều khiển (đường nét đứt) được làm dương hơn so với cathode (đường cong gần đáy ký hiệu đèn), và dẫn ít dòng điện hơn khi lưới điều khiển được làm kém dương hơn (hay âm hơn) so với cathode. Đèn triode đôi bên trái đóng vai trò một *cặp vi sai* (differential pair), chuyển các đầu vào vi sai (các tín hiệu điện áp vào đảo và không đảo) thành một tín hiệu điện áp duy nhất được khuếch đại, tín hiệu này sau đó được đưa tới lưới điều khiển của triode bên trái trong cặp triode thứ hai qua một mạch chia áp (1 MΩ −− 2.2 MΩ). Triode đó khuếch đại và đảo đầu ra của cặp vi sai để có độ lợi điện áp lớn hơn, rồi tín hiệu đã khuếch đại được ghép tới triode thứ hai của cùng đèn triode đôi (dual-triode) trong cấu hình khuếch đại không đảo để có độ lợi dòng điện lớn hơn. Hai ”đèn phát sáng” neon đóng vai trò bộ ổn áp, tương tự hành vi của diode zener semiconductor, để cung cấp điện áp phân cực trong phần ghép giữa hai triode khuếch đại một đầu (single-ended).

Với điện áp nguồn đôi (dual-supply) +300/-300 volt, op-amp này chỉ có thể đưa đầu ra dao động +/-50 volt, rất kém theo tiêu chuẩn ngày nay. Nó có độ lợi điện áp vòng hở (open-loop) 15,000 tới 20,000, tốc độ quét (slew rate) +/- 12 volt/µgiây, dòng điện ra tối đa 1 mA, mức tiêu thụ power tĩnh hơn 3 watt (chưa tính power cho sợi đốt của đèn!), và có giá khoảng $24 theo thời giá năm 1952. Có thể đạt hiệu năng tốt hơn bằng một thiết kế mạch tinh vi hơn, nhưng chỉ với cái giá là tiêu thụ power nhiều hơn, chi phí cao hơn và độ tin cậy giảm.

Với sự ra đời của transistor bán dẫn (solid-state), các op-amp (op-amps) có mức tiêu thụ power tĩnh thấp hơn nhiều và độ tin cậy cao hơn trở nên khả thi, nhưng nhiều tham số hiệu năng khác vẫn gần như cũ. Lấy ví dụ model P55A của Philbrick, một op-amp bán dẫn (solid-state) đa dụng (general-purpose) vào khoảng năm 1966. P55A có độ lợi vòng hở (open-loop) 40,000, tốc độ quét 1.5 volt/µgiây và biên độ dao động đầu ra +/- 11 volt (ở điện áp nguồn +/- 15 volt), dòng điện ra tối đa 2.2 mA, và giá $49 (hay khoảng $21 cho phiên bản ”cấp phổ thông”). P55A, cũng như các op-amp (op-amps) khác trong dòng sản phẩm của Philbrick thời đó, có cấu tạo bằng linh kiện rời (discrete-component), các transistor, resistor và tụ điện cấu thành nó được đặt trong một ”viên gạch” đặc trông giống một vỏ mạch tích hợp lớn.

Không khó lắm để chế tạo một bộ khuếch đại thuật toán thô sơ bằng linh kiện rời. Sơ đồ của một mạch như vậy được vẽ trong Hình 8.6.

Dù hiệu năng của nó khá tệ theo tiêu chuẩn hiện đại, nó cho thấy sự phức tạp không cần thiết để tạo ra một op-amp có chức năng tối thiểu. Transistor Q<sub>3</sub> và Q<sub>4</sub> tạo thành trái tim của một mạch cặp vi sai khác, phiên bản semiconductor tương đương của đèn triode thứ nhất trong sơ đồ K2-W. Như trong mạch đèn chân không, mục đích của cặp vi sai là khuếch đại và chuyển một điện áp vi sai giữa hai cực vào thành một điện áp ra một đầu (single-ended).

Với sự ra đời của công nghệ mạch tích hợp (integrated-circuit, IC), các thiết kế op-amp đã có bước tăng vượt bậc về hiệu năng, độ tin cậy, mật độ và tính kinh tế. Trong các năm 1964 đến 1968, tập đoàn Fairchild giới thiệu ba model op-amp (op-amps) IC: 702, 709, và chiếc 741 vẫn còn phổ biến (still-popular). Dù 741 giờ được coi là lỗi thời về hiệu năng, nó vẫn được người chơi điện tử ưa chuộng vì đơn giản và chịu lỗi tốt (chẳng hạn bảo vệ ngắn mạch (short-circuit) ở đầu ra). Kinh nghiệm cá nhân hành hạ nhiều op-amp (op-amps) 741 khiến tôi kết luận rằng đó là một con chip khó giết . . .

Sơ đồ mạch bên trong của op-amp model 741 được vẽ trong Hình 8.7.

Theo tiêu chuẩn mạch tích hợp, 741 là một linh kiện rất đơn giản: một ví dụ về công nghệ *tích hợp quy mô nhỏ* (small-scale integration), hay *SSI*. Dựng mạch này bằng linh kiện rời sẽ không phải chuyện nhỏ, nên bạn có thể thấy ưu điểm của ngay cả công nghệ mạch tích hợp thô sơ nhất so với linh kiện rời khi số linh kiện lớn.

Với người chơi điện tử, sinh viên, hay kỹ sư muốn có hiệu năng cao hơn, có tới hàng trăm model op-amp để chọn theo đúng nghĩa đen. Nhiều chiếc bán dưới một đô la mỗi chiếc, ngay cả giá bán lẻ! Các op-amp (op-amps) chuyên dụng (Special-purpose) cho thiết bị đo lường và tần số vô tuyến (radio-frequency, RF) có thể đắt hơn khá nhiều. Trong mục này, tôi sẽ giới thiệu vài op-amp (op-amps) phổ biến và giá phải chăng, so sánh và đối chiếu các thông số hiệu năng của chúng. Chiếc 741 lâu đời được đưa vào làm ”chuẩn đối chiếu” để so sánh, dù như tôi đã nói trước đó, nó được coi là một thiết kế lỗi thời.

![](images/p417_1.png)

Hình 8.6: Một bộ khuếch đại thuật toán đơn giản làm từ linh kiện rời.

![](images/p417_2.png)

Hình 8.7: Sơ đồ mạch của op-amp model 741.

Bảng 8.1: Các bộ khuếch đại thuật toán được dùng rộng rãi

| **Mã model** | **Số linh kiện/ vỏ (chiếc)** | **Nguồn cấp (V)** | **Băng thông (MHz)** | **Dòng điện phân cực (nA)** | **Tốc độ quét (V/µS)** | **Dòng điện ra (mA)** |
|---|---|---|---|---|---|---|
| TL082 | 2 | 12 / 36 | 4 | 8 | 13 | 17 |
| LM301A | 1 | 10 / 36 | 1 | 250 | 0.5 | 25 |
| LM318 | 1 | 10 / 40 | 15 | 500 | 70 | 20 |
| LM324 | 4 | 3 / 32 | 1 | 45 | 0.25 | 20 |
| LF353 | 2 | 12 / 36 | 4 | 8 | 13 | 20 |
| LF356 | 1 | 10 / 36 | 5 | 8 | 12 | 25 |
| LF411 | 1 | 10 / 36 | 4 | 20 | 15 | 25 |
| 741C | 1 | 10 / 36 | 1 | 500 | 0.5 | 25 |
| LM833 | 2 | 10 / 36 | 15 | 1050 | 7 | 40 |
| LM1458 | 2 | 6 / 36 | 1 | 800 | 10 | 45 |
| CA3130 | 1 | 5 / 16 | 15 | 0.05 | 10 | 20 |

Liệt kê trong Bảng 8.1 chỉ là vài model bộ khuếch đại thuật toán giá rẻ (low-cost) có sẵn rộng rãi từ các nhà cung cấp linh kiện điện tử. Hầu hết chúng đều có ở các cửa hàng bán lẻ như Radio Shack. Tất cả đều có giá dưới $1.00 khi mua trực tiếp từ nhà sản xuất (giá năm 2001). Như bạn thấy, có sự khác biệt đáng kể về hiệu năng giữa một số loại. Lấy ví dụ tham số dòng điện phân cực đầu vào: CA3130 đoạt giải thấp nhất, ở 0.05 nA (hay 50 pA), còn LM833 cao nhất, hơn 1 µA một chút. Model CA3130 đạt dòng điện phân cực thấp đáng kinh ngạc nhờ dùng transistor MOSFET ở tầng vào. Một nhà sản xuất quảng cáo trở kháng vào của 3130 là 1.5 tera-ohm (tera-ohms), hay 1.5 x 10<sup>12</sup> Ω! Các op-amp (op-amps) khác ở đây có con số dòng điện phân cực thấp dùng transistor đầu vào JFET, còn các model dòng điện phân cực cao dùng transistor đầu vào lưỡng cực.

Dù 741 được chỉ định trong nhiều sơ đồ dự án điện tử và được giới thiệu trong nhiều sách giáo khoa, hiệu năng của nó từ lâu đã bị các thiết kế khác vượt qua về mọi mặt. Ngay cả một số thiết kế ban đầu dựa trên 741 cũng đã được cải tiến qua nhiều năm để vượt xa thông số thiết kế ban đầu. Một ví dụ như vậy là model 1458, hai op-amp (op-amps) trong một vỏ DIP 8 chân (8-pin), từng có thông số hiệu năng giống hệt chiếc 741 đơn. Trong phiên bản mới nhất, nó có dải điện áp nguồn rộng hơn, tốc độ quét lớn gấp 50 lần, và khả năng dòng điện ra gần gấp đôi 741, mà vẫn giữ tính năng bảo vệ ngắn mạch (short-circuit) đầu ra của 741. Các op-amp (Op-amps) có transistor đầu vào JFET và MOSFET vượt *xa* hiệu năng của 741 về dòng điện phân cực, và nhìn chung cũng vượt 741 về băng thông và tốc độ quét.

Khuyến nghị cá nhân của tôi về op-amp (op-amps) như sau: khi dòng điện phân cực thấp là ưu tiên (như trong các mạch tích phân tốc độ thấp (low-speed)), hãy chọn 3130. Cho công việc khuếch đại DC đa dụng (general-purpose), 1458 cho hiệu năng tốt (và bạn có hai op-amp (op-amps) trong không gian của một vỏ). Để nâng cấp hiệu năng, hãy chọn model 353, vì nó là linh kiện thay thế tương thích chân (pin-compatible) cho 1458. 353 được thiết kế với mạch đầu vào JFET để có dòng điện phân cực rất thấp, và có băng thông lớn gấp 4 lần 1458, dù giới hạn dòng điện ra của nó thấp hơn (nhưng vẫn được bảo vệ ngắn mạch (short-circuit)). Nó có thể khó tìm hơn trên kệ cửa hàng linh kiện điện tử địa phương, nhưng giá cũng phải chăng như 1458.

Nếu yêu cầu điện áp nguồn thấp, tôi khuyến nghị model 324, vì nó hoạt động ở điện áp thấp tới 3 volt DC. Yêu cầu dòng điện phân cực đầu vào của nó cũng thấp, và nó cung cấp bốn op-amp (op-amps) trong một chip 14 chân (14-pin) duy nhất. Điểm yếu chính của nó là tốc độ, giới hạn ở băng thông 1 MHz và tốc độ quét đầu ra chỉ 0.25 volt mỗi µs. Cho các mạch khuếch đại AC tần số cao (high-frequency), 318 là một model ”đa dụng” rất tốt.

Có các op-amp (op-amps) chuyên dụng (Special-purpose) với giá vừa phải cho thông số hiệu năng tốt hơn. Nhiều chiếc trong số này được thiết kế riêng cho một loại lợi thế hiệu năng cụ thể, như băng thông tối đa hay dòng điện phân cực tối thiểu. Lấy ví dụ các op-amp (op-amps) trong Bảng 8.2, cả hai đều được thiết kế cho băng thông cao.

Bảng 8.2: Các bộ khuếch đại thuật toán băng thông cao

| **Mã model** | **Số linh kiện/ vỏ (chiếc)** | **Nguồn cấp (V)** | **Băng thông (MHz)** | **Dòng điện phân cực (nA)** | **Tốc độ quét (V/µS)** | **Dòng điện ra (mA)** |
|---|---|---|---|---|---|---|
| CLC404 | 1 | 10 / 14 | 232 | 44,000 | 2600 | 70 |
| CLC425 | 1 | 5 / 14 | 1900 | 40,000 | 350 | 90 |

CLC404 có giá niêm yết $21.80 (gần bằng op-amp thương mại đầu tiên của George Philbrick, dù chưa điều chỉnh theo lạm phát), còn CLC425 rẻ hơn khá nhiều, ở $3.23 mỗi chiếc. Trong cả hai trường hợp, tốc độ cao đạt được với cái giá là dòng điện phân cực cao và dải điện áp nguồn bị hạn chế. Một số op-amp (op-amps), được thiết kế cho đầu ra power cao, được liệt kê trong Bảng 8.3.

Bảng 8.3: Các bộ khuếch đại thuật toán dòng điện cao

| **Mã model** | **Số linh kiện/ vỏ (chiếc)** | **Nguồn cấp (V)** | **Băng thông (MHz)** | **Dòng điện phân cực (nA)** | **Tốc độ quét (V/µS)** | **Dòng điện ra (mA)** |
|---|---|---|---|---|---|---|
| LM12CL | 1 | 15 / 80 | 0.7 | 1000 | 9 | 13,000 |
| LM7171 | 1 | 5.5 / 36 | 200 | 12,000 | 4100 | 100 |

Đúng vậy, LM12CL thực sự có định mức dòng điện ra *13 ampere* (13,000 milliamp)! Nó có giá niêm yết $14.40, không phải nhiều tiền khi xét tới power thô của linh kiện. Mặt khác, LM7171 đánh đổi khả năng dòng điện ra cao lấy khả năng điện áp ra nhanh (tốc độ quét cao). Nó có giá niêm yết $1.19, thấp ngang một số op-amp (op-amps) ”đa dụng”.

Các vỏ bộ khuếch đại cũng có thể được mua dưới dạng mạch ứng dụng hoàn chỉnh thay vì bộ khuếch đại thuật toán trần. Ví dụ, các tập đoàn Burr-Brown và Analog Devices, cả hai từ lâu nổi tiếng với các dòng sản phẩm bộ khuếch đại chính xác, cung cấp bộ khuếch đại thiết bị đo trong các vỏ thiết kế sẵn (pre-designed) cũng như các linh kiện khuếch đại chuyên dụng khác. Trong các thiết kế mà độ chính xác cao và khả năng lặp lại sau sửa chữa là quan trọng, nhà thiết kế mạch có thể có lợi khi chọn một ”khối” khuếch đại thiết kế sẵn (pre-engineered) như vậy thay vì dựng mạch từ các op-amp (op-amps) riêng lẻ. Dĩ nhiên, các khối này thường đắt hơn khá nhiều so với các op-amp (op-amps) riêng lẻ.

## 8.15 Dữ liệu

Dữ liệu tham số cho mọi model op-amp semiconductor *ngoại trừ* CA3130 lấy từ tài nguyên trực tuyến của National Semiconductor, có tại website này: `(http://www.national.com)`. Dữ liệu cho CA3130 lấy từ datasheet CA3130/CA3130A của Harris Semiconductor (file number 817.4).

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Wayne Little** (Tháng 6 năm 2007): Tác giả, tiểu mục “Dịch pha từ đầu vào tới đầu ra” (Input to output phase shift), trong mục “Các lưu ý thực tế” (Practical considerations).
