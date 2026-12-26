# Chương 10: MẠCH AC NHIỀU PHA (POLYPHASE AC CIRCUITS)

## 10.1 Hệ thống power một pha (Single-phase)

![](images/p298_1.png)

Hình 10.1: Sơ đồ nguyên lý hệ thống power một pha cho thấy rất ít về cách đi dây của một mạch power thực tế.

Mô tả ở trên (Hình 10.1) là một mạch AC rất đơn giản. Nếu power tiêu tán của resistor load là đáng kể, ta có thể gọi đây là một “mạch power” hay “hệ thống power” thay vì coi nó chỉ là một mạch thông thường. Sự phân biệt giữa một “mạch power” và một “mạch thông thường” có vẻ tuỳ ý, nhưng những mối quan tâm thực tế thì chắc chắn không.

Một mối quan tâm như vậy là kích thước và chi phí dây dẫn cần để đưa power từ nguồn AC tới load. Bình thường, ta không suy nghĩ nhiều về loại mối quan tâm này nếu chỉ đang phân tích một mạch để học về các định luật của điện. Tuy nhiên, trong thế giới thực, đó có thể là một mối quan tâm lớn. Nếu ta gán cho nguồn trong mạch trên một giá trị điện áp và cũng gán giá trị power tiêu tán cho hai resistor load, ta có thể xác định nhu cầu dây dẫn cho mạch cụ thể này: (Hình 10.2)

![](images/p299_1.png)

Hình 10.2: Trên thực tế, dây dẫn cho các load 20 kW ở 120 Vac khá lớn (167 A).

![](images/p299_2.png)

83.33 amp cho mỗi resistor load ở Hình 10.2 cộng lại thành tổng dòng điện mạch 166.66 amp. Đây không phải lượng dòng điện nhỏ, và sẽ đòi hỏi conductor dây đồng cỡ ít nhất 1/0. Dây như vậy có đường kính hơn hẳn 1/4 inch (6 mm), nặng hơn 300 pound mỗi nghìn feet. Hãy nhớ rằng đồng cũng không rẻ! Sẽ có lợi nhất cho ta nếu tìm được cách giảm thiểu những chi phí như vậy khi thiết kế một hệ thống power có conductor dài.

Một cách để làm điều này là tăng điện áp của nguồn power và dùng các load được chế tạo để mỗi cái tiêu tán 10 kW ở điện áp cao hơn này. Tất nhiên, các load sẽ phải có giá trị điện trở lớn hơn để tiêu tán cùng power như trước (mỗi cái 10 kW) ở một điện áp lớn hơn trước. Ưu điểm sẽ là cần ít dòng điện hơn, cho phép dùng dây nhỏ hơn, nhẹ hơn và rẻ hơn: (Hình 10.3)

![](images/p300_1.png)

Hình 10.3: Cùng các load 10 kW ở 240 Vac cần dây dẫn nhỏ hơn so với ở 120 Vac (83 A).

![](images/p300_2.png)

Giờ *tổng* dòng điện mạch của ta là 83.33 amp, bằng một nửa trước đây. Giờ ta có thể dùng dây cỡ số 4, nặng chưa bằng một nửa dây cỡ 1/0 trên mỗi đơn vị chiều dài. Đây là mức giảm đáng kể chi phí hệ thống mà không giảm hiệu năng. Đây là lý do người thiết kế hệ thống phân phối power chọn truyền tải power điện bằng điện áp rất cao (nhiều nghìn volt): để tận dụng mức tiết kiệm có được nhờ dùng dây nhỏ hơn, nhẹ hơn, rẻ hơn.

Tuy nhiên, giải pháp này không phải không có nhược điểm. Một mối quan tâm thực tế khác với mạch power là nguy cơ điện giật từ điện áp cao. Một lần nữa, đây thường không phải là thứ ta tập trung vào khi học về các định luật của điện, nhưng nó là một mối quan tâm rất xác đáng trong thế giới thực, đặc biệt khi xử lý lượng power lớn. Mức tăng hiệu suất có được nhờ tăng điện áp mạch đặt ta trước nguy cơ điện giật tăng lên. Các công ty phân phối power giải quyết vấn đề này bằng cách giăng đường dây power dọc theo các cột hoặc tháp cao, và cách điện đường dây khỏi các kết cấu đỡ bằng những vật cách điện sứ lớn.

Tại điểm sử dụng (khách hàng dùng power điện), vẫn còn vấn đề dùng điện áp nào để cấp điện cho load. Điện áp cao cho hiệu suất hệ thống lớn hơn nhờ giảm dòng điện conductor, nhưng không phải lúc nào cũng thực tế để giữ dây power ngoài tầm với tại điểm sử dụng như cách người ta treo cao dây ngoài tầm với trong hệ thống phân phối. Người thiết kế hệ thống power châu Âu đã quyết định chấp nhận rủi ro trong sự đánh đổi giữa hiệu suất và nguy hiểm này: mọi hộ gia đình và thiết bị gia dụng của họ hoạt động ở điện áp danh định 240 volt thay vì 120 volt như ở Bắc Mỹ. Đó là lý do du khách từ Mỹ tới châu Âu phải mang theo các transformer hạ áp (step-down) nhỏ cho thiết bị cầm tay của họ, để hạ power 240 VAC (volt AC) xuống mức 120 VAC phù hợp hơn.

Có cách nào đạt được cả ưu điểm tăng hiệu suất lẫn giảm nguy cơ an toàn cùng lúc không? Một giải pháp là lắp transformer hạ áp (step-down) tại điểm cuối (end-point) sử dụng power, giống như du khách Mỹ phải làm khi ở châu Âu. Tuy nhiên, điều này sẽ tốn kém và bất tiện cho mọi thứ trừ load rất nhỏ (nơi transformer có thể chế tạo rẻ) hoặc load rất lớn (nơi chi phí dây đồng dày sẽ vượt quá chi phí một transformer).

Một giải pháp thay thế là dùng một nguồn điện áp cao hơn để cấp power cho hai load điện áp thấp hơn mắc nối tiếp. Cách tiếp cận này kết hợp hiệu suất của một hệ thống điện áp cao (high-voltage) với sự an toàn của một hệ thống điện áp thấp (low-voltage): (Hình 10.4)

![](images/p301_1.png)

Hình 10.4: Các load 120 Vac mắc nối tiếp, được cấp bởi nguồn 240 Vac với tổng dòng điện 83.3 A.

Hãy để ý các ký hiệu cực tính (+ và -) cho mỗi điện áp được cho, cũng như các mũi tên một chiều cho dòng điện. Phần lớn, tôi đã tránh ghi nhãn “cực tính” trong các mạch AC ta đang phân tích, dù ký hiệu này là hợp lệ để cung cấp một hệ quy chiếu cho pha. Trong các mục sau của chương này, quan hệ pha sẽ trở nên rất quan trọng, nên tôi giới thiệu ký hiệu này sớm trong chương để bạn làm quen.

Dòng điện qua mỗi load giống như trong mạch 120 volt đơn giản, nhưng các dòng điện không cộng lại vì các load mắc nối tiếp chứ không song song. Điện áp trên mỗi load chỉ là 120 volt, không phải 240, nên hệ số an toàn tốt hơn. Xin lưu ý, ta vẫn có trọn 240 volt trên các dây của hệ thống power, nhưng *mỗi load* hoạt động ở điện áp đã giảm. Nếu có ai bị điện giật, nhiều khả năng là do chạm vào các conductor của một load cụ thể hơn là do chạm qua các dây chính của hệ thống power.

Thiết kế này chỉ có một nhược điểm: hậu quả khi một load bị hỏng hở mạch, hoặc bị tắt (giả định mỗi load có một công tắc bật/tắt (on/off) nối tiếp để ngắt dòng điện) là không tốt. Vì là mạch nối tiếp, nếu một trong hai load bị hở, dòng điện cũng sẽ ngừng ở load kia. Vì lý do này, ta cần sửa thiết kế một chút: (Hình 10.5)

![](images/p302_1.png)

Hình 10.5: Thêm conductor trung tính (neutral) cho phép cấp điện cho từng load riêng.

![](images/p302_2.png)

Thay vì một nguồn power 240 volt duy nhất, ta dùng hai nguồn 120 volt (cùng pha với nhau!) mắc nối tiếp để tạo ra 240 volt, rồi chạy một dây thứ ba tới điểm nối giữa các load để xử lý trường hợp một load bị hở. Đây được gọi là hệ thống power *pha chia đôi (split-phase)*. Ba dây nhỏ hơn vẫn rẻ hơn hai dây cần cho thiết kế song song đơn giản, nên ta vẫn có lợi về hiệu suất. Người quan sát tinh ý sẽ để ý rằng dây trung tính chỉ phải mang *hiệu* dòng điện giữa hai load về nguồn. Trong trường hợp trên, với các load “cân bằng” hoàn hảo tiêu thụ lượng power bằng nhau, dây trung tính mang dòng điện bằng không.

Hãy để ý dây trung tính được nối với đất (earth ground) ở phía nguồn power. Đây là đặc điểm phổ biến trong các hệ thống power có dây “trung tính” (neutral), vì nối đất dây trung tính bảo đảm điện áp nhỏ nhất có thể vào bất kỳ lúc nào giữa bất kỳ dây “nóng” (hot) nào và đất.

Một thành phần thiết yếu của hệ thống power pha chia đôi (split-phase) là nguồn điện áp AC kép. May mắn là thiết kế và chế tạo một nguồn như vậy không khó. Vì hầu hết các hệ thống AC vốn đã nhận power từ một transformer hạ áp (step-down) (hạ điện áp từ mức phân phối cao xuống điện áp mức người dùng (user-level) như 120 hoặc 240), transformer đó có thể được chế tạo với một cuộn thứ cấp có điểm ra ở giữa (center-tapped): (Hình 10.6)

Nếu power AC đến trực tiếp từ một máy phát (alternator), các cuộn dây có thể tương tự được lấy điểm ra ở giữa (center-tapped) để có cùng hiệu ứng. Chi phí thêm để có một đầu nối điểm ra ở giữa (center-tap) trong

![](images/p303_1.png)

Hình 10.6: Power 120/240 Vac của Mỹ được lấy từ một transformer có điểm ra ở giữa của công ty điện lực.

một cuộn dây transformer hay alternator là tối thiểu.

Đây là lúc các ký hiệu cực tính (+) và (-) thực sự trở nên quan trọng. Ký hiệu này thường được dùng để tham chiếu sự định pha của *nhiều* nguồn điện áp AC, để rõ ràng chúng hỗ trợ (“boosting”, tăng áp) hay chống lại (“bucking”, giảm áp) nhau. Nếu không có các ký hiệu cực tính này, quan hệ pha giữa nhiều nguồn AC có thể rất khó hiểu. Hãy để ý rằng các nguồn pha chia đôi (split-phase) trong sơ đồ (mỗi nguồn 120 volt ∠0<sup>o</sup>), với ký hiệu cực tính (+) nối (-) giống như các pin nối tiếp cộng (series-aiding), có thể được biểu diễn theo cách khác như sau: (Hình 10.7)

![](images/p303_2.png)

Hình 10.7: Nguồn pha chia đôi 120/240 Vac tương đương với hai nguồn 120 Vac nối tiếp cộng.

Để tính toán điện áp giữa các dây “nóng”, ta phải *trừ* các điện áp, vì ký hiệu cực tính của chúng cho thấy chúng chống lại nhau:

![](images/p303_3.png)

Nếu ta đánh dấu điểm nối chung của hai nguồn (dây trung tính) bằng cùng ký hiệu cực tính (-), ta phải biểu diễn độ lệch pha tương đối của chúng là cách nhau 180<sup>o</sup>. Nếu không, ta sẽ biểu thị hai nguồn điện áp chống lại trực tiếp nhau, điều sẽ cho 0 volt giữa hai conductor “nóng”. Tại sao tôi lại dành thời gian giải thích kỹ về ký hiệu cực tính và góc pha? Điều đó sẽ dễ hiểu hơn ở mục tiếp theo!

Hệ thống power trong các hộ gia đình và công nghiệp nhẹ ở Mỹ thường thuộc loại pha chia đôi (split-phase), cung cấp cái gọi là (so-called) power 120/240 VAC. Thuật ngữ “pha chia đôi (split-phase)” chỉ đơn thuần ám chỉ nguồn cấp điện áp chia đôi (split-voltage) trong một hệ thống như vậy. Theo nghĩa chung hơn, loại nguồn power AC này được gọi là *single phase* (một pha) vì cả hai dạng sóng điện áp đều cùng pha, hay đồng bước, với nhau.

Thuật ngữ “một pha” (single phase) là đối trọng với một loại hệ thống power khác gọi là “nhiều pha” (polyphase) mà ta sắp tìm hiểu chi tiết. Xin lỗi vì phần dẫn nhập dài trước khi tới chủ đề chính (title-topic) của chương này. Ưu điểm của hệ thống power nhiều pha sẽ rõ hơn nếu trước hết ta hiểu tốt các hệ thống một pha.

- **ÔN TẬP:**
- Hệ thống power *single phase* (một pha) được định nghĩa là có một nguồn AC chỉ với một dạng sóng điện áp.
- Hệ thống power *pha chia đôi (split-phase)* là hệ thống có nhiều nguồn điện áp AC (cùng pha (in-phase)) mắc nối tiếp, cấp power cho load ở nhiều hơn một điện áp, với nhiều hơn hai dây. Chúng được dùng chủ yếu để đạt được sự cân bằng giữa hiệu suất hệ thống (dòng điện conductor thấp) và an toàn (điện áp load thấp).
- Có thể dễ dàng tạo ra nguồn AC pha chia đôi (Split-phase) bằng cách lấy điểm ra ở giữa (center-tapping) cuộn dây của transformer hoặc alternator.

## 10.2 Hệ thống power ba pha (Three-phase)

Hệ thống power pha chia đôi (Split-phase) đạt được hiệu suất conductor cao *và* rủi ro an toàn thấp bằng cách chia tổng điện áp thành những phần nhỏ hơn và cấp điện cho nhiều load ở các điện áp nhỏ hơn đó, đồng thời hút dòng điện ở mức điển hình của một hệ thống điện áp đầy đủ (full-voltage). Nhân tiện, kỹ thuật này hoạt động tốt với hệ thống power DC cũng như với hệ thống AC một pha (single-phase). Những hệ thống như vậy thường được gọi là hệ thống *ba dây (three-wire)* thay vì *pha chia đôi (split-phase)* vì “pha” là một khái niệm chỉ giới hạn ở AC.

Nhưng từ kinh nghiệm với vector và số phức, ta biết rằng điện áp AC không phải lúc nào cũng cộng lại như ta nghĩ nếu chúng lệch pha với nhau. Nguyên lý này, áp dụng cho hệ thống power, có thể được dùng để tạo ra những hệ thống power có hiệu suất conductor còn cao hơn và nguy cơ điện giật thấp hơn so với pha chia đôi (split-phase).

Giả sử ta có hai nguồn điện áp AC mắc nối tiếp giống như hệ thống pha chia đôi (split-phase) đã thấy trước đây, chỉ khác là mỗi nguồn điện áp lệch pha 120<sup>o</sup> so với nguồn kia: (Hình 10.8)

Vì mỗi nguồn điện áp là 120 volt, và mỗi resistor load được nối trực tiếp song song với nguồn tương ứng, điện áp trên mỗi load cũng *phải* là 120 volt. Với dòng điện load 83.33 amp, mỗi load vẫn phải đang tiêu tán 10 kilowatt power. Tuy nhiên, điện áp giữa hai dây “nóng” không phải là 240 volt (120 ∠0<sup>o</sup> - 120 ∠180<sup>o</sup>) vì độ lệch pha giữa hai nguồn không phải là 180<sup>o</sup>. Thay vào đó, điện áp là:

![](images/p304_1.png)

![](images/p305_1.png)

Hình 10.8: Cặp nguồn 120 Vac lệch pha 120<sup>o</sup>, tương tự pha chia đôi (split-phase).

Theo danh định, ta nói điện áp giữa các conductor “nóng” là 208 volt (làm tròn lên), và do đó điện áp hệ thống power được ký hiệu là 120/208.

Nếu ta tính dòng điện qua conductor “trung tính”, ta thấy nó *không* bằng không, ngay cả với các điện trở load cân bằng. Định luật Kirchhoff về dòng điện cho ta biết rằng tổng các dòng điện đi vào và đi ra node giữa hai load phải bằng không: (Hình 10.9)

![](images/p305_2.png)

Hình 10.9: Dây trung tính mang dòng điện trong trường hợp một cặp nguồn lệch pha 120<sup>o</sup>.

![](images/p305_3.png)

Vậy ta thấy dây “trung tính” đang mang trọn 83.33 amp, giống như mỗi dây “nóng”. Hãy để ý rằng ta vẫn đang truyền tổng cộng 20 kW power tới hai load, với dây “nóng” của mỗi load mang 83.33 amp như trước. Với cùng lượng dòng điện qua mỗi dây “nóng”, ta phải dùng conductor đồng cùng cỡ, nên ta chưa giảm được chi phí hệ thống so với hệ thống pha chia đôi (split-phase) 120/240. Tuy nhiên, ta đã đạt được lợi ích về an toàn, vì điện áp tổng giữa hai conductor “nóng” thấp hơn 32 volt so với trong hệ thống pha chia đôi (split-phase) (208 volt thay vì 240 volt).

Việc dây trung tính đang mang 83.33 amp dòng điện gợi ra một khả năng thú vị: vì dù sao nó cũng đang mang dòng điện, sao không dùng dây thứ ba đó làm một conductor “nóng” khác, cấp điện cho một resistor load khác bằng một nguồn 120 volt thứ ba có góc pha 240<sup>o</sup>? Bằng cách đó, ta có thể truyền *nhiều* power hơn (thêm 10 kW) mà không phải thêm conductor nào. Hãy xem điều này có thể trông thế nào: (Hình 10.10)

![](images/p306_1.png)

Hình 10.10: Với load thứ ba lệch pha 120<sup>o</sup> so với hai load kia, các dòng điện giống như với hai load.

Một phân tích toán học đầy đủ mọi điện áp và dòng điện trong mạch này sẽ đòi hỏi dùng một định lý mạng, dễ nhất là Định lý chồng chất. Tôi sẽ miễn cho bạn những phép tính dài dòng (drawn-out) vì bạn hẳn có thể hiểu một cách trực giác rằng ba nguồn điện áp ở ba góc pha khác nhau sẽ cấp mỗi nguồn 120 volt cho một bộ ba resistor load cân bằng. Để chứng minh điều này, ta có thể dùng SPICE làm phần toán cho ta: (Hình 10.11, listing SPICE: hệ thống power nhiều pha 120/208)

Quả nhiên, ta có 120 volt trên mỗi resistor load, với (xấp xỉ) 208 volt giữa hai conductor “nóng” bất kỳ và dòng điện conductor bằng 83.33 amp. (Hình 10.12) Ở dòng điện và điện áp đó, mỗi load sẽ đang tiêu tán 10 kW power. Hãy để ý rằng mạch này không có conductor “trung tính” để bảo đảm điện áp ổn định cho mọi load nếu một load bị hở. Thứ ta có ở đây là một tình huống tương tự mạch power pha chia đôi (split-phase) không có conductor “trung tính”: nếu một load tình cờ bị hỏng hở mạch, sụt áp trên (các) load còn lại sẽ thay đổi. Để bảo đảm điện áp load ổn định trong trường hợp một load khác bị hở, ta cần một dây trung tính để nối node nguồn và node load với nhau:

Miễn là các load vẫn cân bằng (điện trở bằng nhau, dòng điện bằng nhau), dây trung tính sẽ hoàn toàn không phải mang dòng điện nào. Nó có ở đó chỉ phòng khi một hoặc nhiều resistor load bị hỏng hở mạch (hoặc bị ngắt qua một công tắc cách ly).

Mạch ta đang phân tích với ba nguồn điện áp này được gọi là mạch *polyphase* (nhiều pha).

![](images/p307_1.png)

Hình 10.11: Mạch SPICE: ba load 3-Φ lệch pha 120<sup>o</sup>.

```
120/208 polyphase power system
v1 1 0 ac 120 0 sin
v2 2 0 ac 120 120 sin
v3 3 0 ac 120 240 sin
r1 1 4 1.44
r2 2 4 1.44
r3 3 4 1.44
.ac lin 1 60 60
.print ac v(1,4) v(2,4) v(3,4)
.print ac v(1,2) v(2,3) v(3,1)
.print ac i(v1) i(v2) i(v3)
.end
```

```
VOLTAGE ACROSS EACH LOAD
freq        v(1,4)      v(2,4)      v(3,4)
6.000E+01   1.200E+02   1.200E+02   1.200E+02
VOLTAGE BETWEEN ‘‘HOT’’ CONDUCTORS
freq        v(1,2)      v(2,3)      v(3,1)
6.000E+01   2.078E+02   2.078E+02   2.078E+02
CURRENT THROUGH EACH VOLTAGE SOURCE
freq        i(v1)       i(v2)       i(v3)
6.000E+01   8.333E+01   8.333E+01   8.333E+01
```

![](images/p308_1.png)

Hình 10.12: Mạch SPICE có chú thích kết quả mô phỏng: ba load 3-Φ lệch pha 120<sup>o</sup>.

Tiền tố “poly” đơn giản có nghĩa là “nhiều hơn một”, như trong “*poly*theism” (đa thần giáo, niềm tin vào nhiều hơn một vị thần), “*poly*gon” (đa giác, một hình hình học làm từ nhiều đoạn thẳng: ví dụ *pentagon* (ngũ giác) và *hexagon* (lục giác)), và “*poly*atomic” (đa nguyên tử, một chất gồm nhiều loại nguyên tử). Vì các nguồn điện áp đều ở các góc pha khác nhau (trong trường hợp này là ba góc pha khác nhau), đây là một mạch “*poly*phase” (nhiều pha). Cụ thể hơn, nó là một *three-phase circuit* (mạch ba pha), loại được dùng chủ yếu trong các hệ thống phân phối power lớn.

Hãy điểm qua các ưu điểm của hệ thống power ba pha (three-phase) so với một hệ thống một pha (single-phase) có điện áp load và khả năng chịu power tương đương. Một hệ thống một pha (single-phase) với ba load nối trực tiếp song song sẽ có tổng dòng điện rất cao (83.33 nhân 3, tức 250 amp. (Hình 10.13)

![](images/p308_2.png)

Hình 10.13: Để so sánh, ba load 10 Kw trên hệ thống 120 Vac hút 250 A.

Điều này sẽ đòi hỏi dây đồng cỡ 3/0 (*rất* lớn!), nặng khoảng 510 pound mỗi nghìn feet, và đi kèm một mức giá đáng kể. Nếu khoảng cách từ nguồn tới load là 1000 feet, ta sẽ cần hơn nửa tấn (half-ton) dây đồng để làm việc này. Mặt khác, ta có thể xây dựng một hệ thống pha chia đôi (split-phase) với hai load 15 kW, 120 volt. (Hình 10.14)

Dòng điện của ta bằng một nửa so với mạch song song đơn giản, một cải thiện lớn. Ta có thể xoay xở với dây đồng cỡ số 2 với tổng khối lượng khoảng 600

![](images/p309_1.png)

Hình 10.14: Hệ thống pha chia đôi (Split phase) hút một nửa dòng điện, 125 A ở 240 Vac so với hệ thống 120 Vac.

pound, tính khoảng 200 pound mỗi nghìn feet với ba đường dây dài mỗi đường 1000 feet giữa nguồn và load. Tuy nhiên, ta cũng phải xét tới nguy cơ an toàn tăng lên do có 240 volt trong hệ thống, dù mỗi load chỉ nhận 120 volt. Nhìn chung, khả năng xảy ra điện giật nguy hiểm cao hơn.

Khi đối chiếu hai ví dụ này với hệ thống ba pha (three-phase) của ta (Hình 10.12), ưu điểm khá rõ ràng. Trước hết, dòng điện conductor nhỏ hơn khá nhiều (83.33 amp so với 125 hoặc 250 amp), cho phép dùng dây mảnh hơn và nhẹ hơn nhiều. Ta có thể dùng dây cỡ số 4 nặng khoảng 125 pound mỗi nghìn feet, tổng cộng sẽ là 500 pound (bốn đường dây dài mỗi đường 1000 feet) cho mạch ví dụ của ta. Đây là mức tiết kiệm chi phí đáng kể so với hệ thống pha chia đôi (split-phase), với lợi ích bổ sung là điện áp cực đại trong hệ thống thấp hơn (208 so với 240).

Còn một câu hỏi cần trả lời: làm thế quái nào để có ba nguồn điện áp AC có góc pha cách nhau đúng 120<sup>o</sup>? Hiển nhiên ta không thể lấy điểm ra ở giữa (center-tap) cuộn dây transformer hay alternator như đã làm trong hệ thống pha chia đôi (split-phase), vì cách đó chỉ có thể cho ta các dạng sóng điện áp cùng pha hoặc lệch pha 180<sup>o</sup>. Có lẽ ta có thể tìm ra cách nào đó dùng capacitor và inductor để tạo độ lệch pha 120<sup>o</sup>, nhưng khi đó các độ lệch pha đó cũng sẽ phụ thuộc vào góc pha của trở kháng load (thay load điện trở bằng load điện dung hoặc điện cảm sẽ thay đổi mọi thứ!).

Cách tốt nhất để có các độ lệch pha ta đang tìm là tạo ra nó ngay tại nguồn: chế tạo máy phát AC (alternator) cung cấp power theo cách sao cho từ trường quay đi qua ba bộ cuộn dây, mỗi bộ đặt cách nhau 120<sup>o</sup> quanh chu vi máy như ở Hình 10.15.

Sáu cuộn dây “cực” của một alternator ba pha (three-phase) được nối với nhau để tạo thành ba cặp cuộn dây, mỗi cặp tạo ra điện áp AC có góc pha lệch 120<sup>o</sup> so với mỗi cặp kia. Các kết nối giữa các cặp cuộn dây (như trình bày cho alternator một pha (single-phase): dây nối tắt giữa cuộn 1a và 1b) đã được lược bỏ khỏi hình vẽ alternator ba pha (three-phase) cho đơn giản.

Trong mạch ví dụ, ta đã trình bày ba nguồn điện áp nối với nhau theo cấu hình “Y” (đôi khi gọi là cấu hình “sao” (star)), với một đầu của mỗi nguồn nối vào

![](images/p310_1.png)

Hình 10.15: (a) Alternator một pha (Single-phase), (b) Alternator ba pha (Three-phase).

một điểm chung (node mà ta gắn conductor “trung tính”). Cách thông thường để biểu diễn sơ đồ đấu nối này là vẽ các cuộn dây theo hình chữ “Y” như Hình 10.16.

![](images/p310_2.png)

Hình 10.16: Cấu hình ”Y” của alternator.

Cấu hình “Y” không phải là lựa chọn duy nhất cho ta, nhưng có lẽ là dễ hiểu nhất lúc đầu. Sẽ còn nói thêm về chủ đề này ở phần sau của chương.

- **ÔN TẬP:**
- Hệ thống power *một pha (single-phase)* là hệ thống chỉ có một nguồn điện áp AC (một dạng sóng điện áp nguồn).
- Hệ thống power *pha chia đôi (split-phase)* là hệ thống có hai nguồn điện áp, lệch pha (phase-shifted) 180<sup>o</sup> với nhau, cấp điện cho hai load mắc nối tiếp (series-connected). Ưu điểm của điều này là khả năng có dòng điện conductor thấp hơn trong khi vẫn duy trì điện áp load thấp vì lý do an toàn.
- Hệ thống power *polyphase* (nhiều pha) dùng nhiều nguồn điện áp ở các góc pha khác nhau (nhiều “pha” dạng sóng điện áp cùng hoạt động). Hệ thống power nhiều pha có thể cấp nhiều power hơn ở điện áp thấp hơn với conductor cỡ nhỏ hơn (smaller-gage) so với các hệ thống một pha hay pha chia đôi (single- or split-phase).
- Các nguồn điện áp lệch pha (phase-shifted) cần cho một hệ thống power nhiều pha được tạo ra trong các alternator có nhiều bộ cuộn dây. Các bộ cuộn dây này được đặt quanh chu vi vòng quay của rotor ở (các) góc mong muốn.

## 10.3 Thứ tự pha (Phase rotation)

Hãy lấy thiết kế alternator ba pha (three-phase) đã trình bày trước đó (Hình 10.17) và quan sát điều gì xảy ra khi nam châm quay.

![](images/p311_1.png)

Hình 10.17: Alternator ba pha (Three-phase)

Độ lệch góc pha 120<sup>o</sup> là hàm của độ lệch góc quay thực tế của ba cặp cuộn dây (Hình 10.18). Nếu nam châm quay theo chiều kim đồng hồ, cuộn 3 sẽ sinh ra điện áp tức thời đỉnh đúng 120<sup>o</sup> (góc quay trục alternator) sau cuộn 2, cuộn này đạt đỉnh 120<sup>o</sup> sau cuộn 1. Nam châm đi qua mỗi cặp cực tại các vị trí khác nhau trong chuyển động quay của trục. Nơi ta quyết định đặt các cuộn dây sẽ quyết định lượng lệch pha giữa các dạng sóng điện áp AC của các cuộn dây. Nếu ta lấy cuộn 1 làm nguồn điện áp “tham chiếu” cho góc pha (0<sup>o</sup>), thì cuộn 2 sẽ có góc pha -120<sup>o</sup> (trễ pha 120<sup>o</sup>, hay sớm pha 240<sup>o</sup>) và cuộn 3 có góc -240<sup>o</sup> (hay sớm pha 120<sup>o</sup>).

Chuỗi độ lệch pha này có một thứ tự xác định. Với trục quay theo chiều kim đồng hồ, thứ tự là 1-2-3 (cuộn 1 đạt đỉnh trước, rồi cuộn 2, rồi cuộn 3). Thứ tự này cứ lặp lại chừng nào ta còn tiếp tục quay trục alternator. (Hình 10.18)

Tuy nhiên, nếu ta *đảo* chiều quay trục alternator (quay ngược chiều kim đồng hồ (counter-clockwise)), nam châm sẽ đi qua các cặp cực theo thứ tự ngược lại. Thay vì 1-2-3, ta sẽ có 3-2-1. Giờ dạng sóng của cuộn 2 sẽ *sớm pha* 120<sup>o</sup> trước cuộn 1 thay vì trễ pha, và cuộn 3 sẽ sớm thêm 120<sup>o</sup> trước cuộn 2. (Hình 10.19)

Thứ tự các chuỗi dạng sóng điện áp trong một hệ thống nhiều pha được gọi là *phase rotation* hay *phase sequence* (thứ tự pha). Nếu ta đang dùng một nguồn điện áp nhiều pha để cấp điện cho load điện trở, thứ tự pha sẽ hoàn toàn không tạo ra khác biệt gì. Dù là 1-2-3 hay 3-2-1, độ lớn điện áp và dòng điện đều như nhau. Có một số ứng dụng của power ba pha (three-phase), như ta sẽ thấy ngay sau đây, phụ thuộc vào việc thứ tự pha theo chiều này hay chiều kia. Vì voltmeter và ammeter sẽ vô dụng trong việc cho ta biết thứ tự pha của một hệ thống power đang hoạt động là gì, ta

![](images/p312_1.png)

Hình 10.18: Thứ tự pha khi quay theo chiều kim đồng hồ: 1-2-3.

![](images/p312_2.png)

Hình 10.19: Thứ tự pha khi quay ngược chiều kim đồng hồ: 3-2-1.

cần có một loại thiết bị đo khác có khả năng làm việc này.

Một thiết kế mạch khéo léo dùng một capacitor để tạo ra độ lệch pha giữa điện áp và dòng điện, độ lệch này sau đó được dùng để phát hiện thứ tự bằng cách so sánh độ sáng của hai đèn chỉ thị ở Hình 10.20.

![](images/p313_1.png)

Hình 10.20: Bộ phát hiện thứ tự pha so sánh độ sáng của hai đèn.

Hai đèn có cùng điện trở sợi đốt và cùng số watt. Capacitor được chọn kích thước để có điện kháng ở tần số hệ thống xấp xỉ bằng điện trở của mỗi đèn. Nếu capacitor được thay bằng một resistor có giá trị bằng điện trở của đèn, hai đèn sẽ sáng như nhau, mạch ở trạng thái cân bằng. Tuy nhiên, capacitor tạo ra một độ lệch pha giữa điện áp và dòng điện ở nhánh thứ ba của mạch bằng 90<sup>o</sup>. Độ lệch pha này, lớn hơn 0<sup>o</sup> nhưng nhỏ hơn 120<sup>o</sup>, làm lệch các giá trị điện áp và dòng điện trên hai đèn theo độ lệch pha của chúng so với pha 3. Phân tích SPICE sau minh hoạ điều sẽ xảy ra: (Hình 10.21), ”phase rotation detector – sequence = v1-v2-v3”

![](images/p313_2.png)

Hình 10.21: Mạch SPICE cho bộ phát hiện thứ tự pha.

Độ lệch pha do capacitor gây ra làm điện áp trên đèn pha 1 (giữa node 1 và 4) giảm xuống 48.1 volt và điện áp trên đèn pha 2 (giữa node

```
phase rotation detector -- sequence = v1-v2-v3
v1 1 0 ac 120 0 sin
v2 2 0 ac 120 120 sin
v3 3 0 ac 120 240 sin
r1 1 4 2650
r2 2 4 2650
c1 3 4 1u
.ac lin 1 60 60
.print ac v(1,4) v(2,4) v(3,4)
.end
freq          v(1,4)      v(2,4)      v(3,4)
6.000E+01     4.810E+01   1.795E+02   1.610E+02
```

2 và 4) tăng lên 179.5 volt, khiến đèn thứ nhất mờ còn đèn thứ hai sáng. Điều hoàn toàn ngược lại sẽ xảy ra nếu thứ tự pha bị đảo: ”phase rotation detector – sequence = v3-v2-v1 ”

```
phase rotation detector -- sequence = v3-v2-v1
v1 1 0 ac 120 240 sin
v2 2 0 ac 120 120 sin
v3 3 0 ac 120 0 sin
r1 1 4 2650
r2 2 4 2650
c1 3 4 1u
.ac lin 1 60 60
.print ac v(1,4) v(2,4) v(3,4)
.end
freq          v(1,4)      v(2,4)      v(3,4)
6.000E+01     1.795E+02   4.810E+01   1.610E+02
```

Ở đây,(”phase rotation detector – sequence = v3-v2-v1”) đèn thứ nhất nhận 179.5 volt còn đèn thứ hai chỉ nhận 48.1 volt.

Ta đã tìm hiểu thứ tự pha được tạo ra như thế nào (thứ tự các cặp cực được nam châm quay của alternator đi qua) và nó có thể được thay đổi ra sao bằng cách đảo chiều quay trục alternator. Tuy nhiên, đảo chiều quay trục alternator thường không phải là lựa chọn dành cho người dùng cuối (end-user) power điện được cấp bởi lưới điện quốc gia (“chiếc” alternator thực ra là tổng hợp tất cả các alternator trong mọi nhà máy điện cấp vào lưới). Có một cách *dễ hơn nhiều* để đảo thứ tự pha so với đảo chiều quay alternator: chỉ cần đổi chỗ hai trong ba dây “nóng” bất kỳ đi tới một load ba pha (three-phase).

Mẹo này sẽ dễ hiểu hơn nếu ta xem lại một chuỗi pha đang chạy của một nguồn điện áp ba pha (three-phase):

```
1-2-3 rotation:  1-2-3-1-2-3-1-2-3-1-2-3-1-2-3 . . .
3-2-1 rotation:  3-2-1-3-2-1-3-2-1-3-2-1-3-2-1 . . .
```

Thứ thường được ký hiệu là thứ tự pha “1-2-3” cũng có thể được gọi là “2-3-1” hoặc “3-1-2”, đi từ trái sang phải trong chuỗi số ở trên. Tương tự, thứ tự ngược lại (3-2-1) cũng có thể dễ dàng được gọi là “2-1-3” hoặc “1-3-2”.

Bắt đầu với thứ tự pha 3-2-1, ta có thể thử mọi khả năng đổi chỗ hai dây bất kỳ mỗi lần và xem điều gì xảy ra với thứ tự thu được ở Hình 10.22.

![](images/p315_1.png)

Hình 10.22: Mọi khả năng đổi chỗ hai dây bất kỳ.

Bất kể ta chọn đổi chỗ cặp dây “nóng” nào trong ba dây, thứ tự pha cuối cùng đều bị đảo (1-2-3 bị đổi thành 2-1-3, 1-3-2 hoặc 3-2-1, đều tương đương).

- **ÔN TẬP:**
- *Phase rotation* hay *phase sequence* (thứ tự pha) là thứ tự mà các dạng sóng điện áp của một nguồn AC nhiều pha đạt tới đỉnh tương ứng của chúng. Với một hệ thống ba pha (three-phase), chỉ có hai thứ tự pha khả dĩ: 1-2-3 và 3-2-1, tương ứng với hai chiều quay khả dĩ của alternator.
- Thứ tự pha không ảnh hưởng tới load điện trở, nhưng sẽ ảnh hưởng tới load điện kháng không cân bằng, như thấy trong hoạt động của mạch phát hiện thứ tự pha.
- Có thể đảo thứ tự pha bằng cách đổi chỗ hai trong ba dây “nóng” bất kỳ cấp power ba pha (three-phase) cho một load ba pha (three-phase).

## 10.4 Thiết kế motor nhiều pha

Có lẽ lợi ích quan trọng nhất của power AC nhiều pha so với một pha (single-phase) là ở thiết kế và hoạt động của motor AC. Như ta đã học ở chương đầu của cuốn sách này, một số loại motor AC gần như giống hệt về cấu tạo với alternator (máy phát) tương ứng của chúng, gồm các cuộn dây đứng yên và một cụm nam châm quay. (Các thiết kế motor AC khác không hẳn đơn giản như vậy, nhưng ta sẽ để những chi tiết đó cho một bài khác).

![](images/p316_1.png)

Hình 10.23: Motor AC hoạt động theo chiều kim đồng hồ.

Nếu nam châm quay có thể theo kịp tần số của dòng điện xoay chiều cấp cho các cuộn dây nam châm điện, nó sẽ tiếp tục bị kéo quay theo chiều kim đồng hồ. (Hình 10.23) Tuy nhiên, chiều kim đồng hồ không phải là chiều quay hợp lệ duy nhất cho trục của motor này. Nó cũng có thể dễ dàng được cấp điện để quay ngược chiều kim đồng hồ (counter-clockwise) bởi cùng dạng sóng điện áp AC như ở Hình 10.24.

![](images/p316_2.png)

Hình 10.24: Motor AC hoạt động ngược chiều kim đồng hồ.

Hãy để ý rằng với cùng chính xác một chuỗi chu kỳ cực tính (điện áp, dòng điện và các cực từ do cuộn dây tạo ra), rotor từ có thể quay theo cả hai chiều. Đây là đặc điểm chung của mọi motor AC “cảm ứng” (induction) và “đồng bộ” (synchronous) một pha (single-phase): chúng không có chiều quay bình thường hay “đúng”. Tới đây câu hỏi tự nhiên sẽ nảy ra: làm sao motor có thể khởi động theo chiều mong muốn nếu nó có thể chạy theo chiều nào cũng tốt như nhau? Câu trả lời là những motor này cần một chút trợ giúp để khởi động. Một khi đã được giúp quay theo một chiều cụ thể, chúng sẽ tiếp tục quay theo chiều đó chừng nào power AC còn được duy trì cho các cuộn dây.

Nguồn “trợ giúp” đó để một motor AC một pha (single-phase) bắt đầu chạy theo một chiều có thể khác nhau. Thông thường, nó đến từ một bộ cuộn dây bổ sung đặt khác vị trí với bộ chính, và được cấp một điện áp AC lệch pha với power chính. (Hình 10.25)

![](images/p317_1.png)

Hình 10.25: Motor AC hai pha (two-phase) khởi động một chiều (Unidirectional-starting).

Các cuộn dây bổ sung này thường được nối nối tiếp với một capacitor để tạo ra độ lệch pha dòng điện giữa hai bộ cuộn dây. (Hình 10.26)

Độ lệch pha đó tạo ra các từ trường từ cuộn 2a và 2b lệch bước đều với các từ trường từ cuộn 1a và 1b. Kết quả là một bộ từ trường có thứ tự pha xác định. Chính thứ tự pha này kéo nam châm quay theo một chiều xác định.

Motor AC nhiều pha không cần mẹo như vậy để quay theo một chiều xác định. Vì các dạng sóng điện áp nguồn của chúng vốn đã có thứ tự quay xác định, các từ trường tương ứng do các cuộn dây đứng yên của motor tạo ra cũng vậy. Thực tế, sự kết hợp của cả ba bộ cuộn dây pha cùng hoạt động tạo ra cái thường được gọi là *rotating magnetic field* (từ trường quay). Chính khái niệm từ trường quay này đã truyền cảm hứng cho Nikola Tesla thiết kế các hệ thống điện nhiều pha đầu tiên trên thế giới (chỉ đơn giản để chế tạo những motor đơn giản hơn, hiệu quả hơn). Các ưu điểm về dòng điện đường dây và an toàn của power nhiều pha so với power một pha được phát hiện sau này.

Một khái niệm có thể gây bối rối sẽ trở nên rõ ràng hơn nhiều qua phép so sánh. Bạn đã bao giờ thấy một dãy bóng đèn nhấp nháy như loại dùng để trang trí Giáng sinh chưa? Một số dây đèn có vẻ “chuyển động” theo một chiều xác định khi các bóng đèn lần lượt sáng và tối theo thứ tự. Những dây khác chỉ nhấp nháy bật tắt mà không có chuyển động rõ ràng nào. Điều gì tạo ra khác biệt giữa hai loại dây đèn này? Câu trả lời: độ lệch pha!

Hãy xem một dây đèn trong đó cứ cách một bóng thì có một bóng sáng tại bất kỳ thời điểm nào như ở (Hình 10.27)

![](images/p318_1.png)

Hình 10.26: Độ lệch pha do capacitor thêm vào pha thứ hai.

![](images/p318_2.png)

Hình 10.27: Thứ tự pha 1-2-1-2: các đèn có vẻ chuyển động.

Khi mọi bóng “1” sáng, các bóng “2” tối, và ngược lại. Với chuỗi nhấp nháy này, ánh sáng của các bóng không có “chuyển động” xác định nào. Mắt bạn có thể dõi theo một “chuyển động” từ trái sang phải cũng dễ như từ phải sang trái. Về mặt kỹ thuật, các chuỗi nhấp nháy của bóng “1” và “2” lệch pha 180<sup>o</sup> (hoàn toàn ngược nhau). Điều này tương tự như motor AC một pha (single-phase), có thể chạy theo chiều nào cũng dễ như nhau, nhưng không thể tự khởi động vì sự đổi chiều từ trường của nó thiếu một “chiều quay” xác định.

Giờ hãy xem một dây đèn trong đó có ba bộ bóng được xếp thứ tự thay vì chỉ hai, và ba bộ này lệch pha đều nhau ở Hình 10.28.

![](images/p319_1.png)

Hình 10.28: Thứ tự pha: 1-2-3: các bóng có vẻ chuyển động từ trái sang phải.

Nếu thứ tự chiếu sáng là 1-2-3 (thứ tự cho ở (Hình 10.28)), các bóng sẽ có vẻ “chuyển động” từ trái sang phải. Giờ hãy tưởng tượng dây bóng nhấp nháy này được xếp thành một vòng tròn như ở Hình 10.29.

Giờ các đèn ở Hình 10.29 có vẻ đang “chuyển động” theo chiều kim đồng hồ vì chúng được xếp quanh một vòng tròn thay vì một đường thẳng. Hẳn chẳng có gì ngạc nhiên khi vẻ chuyển động sẽ đảo chiều nếu thứ tự pha của các bóng bị đảo.

Kiểu nhấp nháy sẽ có vẻ chuyển động theo chiều kim đồng hồ hoặc ngược chiều kim đồng hồ (counter-clockwise) tuỳ theo thứ tự pha. Điều này tương tự như một motor AC ba pha (three-phase) với ba bộ cuộn dây được cấp bởi các nguồn điện áp có ba độ lệch pha khác nhau ở Hình 10.30.

Với độ lệch pha nhỏ hơn 180<sup>o</sup>, ta có từ trường quay thực sự. Với motor một pha (single-phase), từ trường quay cần để tự khởi động (self-starting) phải được tạo ra bằng độ lệch pha điện dung. Với motor nhiều pha, các độ lệch pha cần thiết đã có sẵn. Thêm vào đó, chiều quay trục của motor nhiều pha rất dễ đảo: chỉ cần đổi chỗ hai dây “nóng” bất kỳ đi tới motor, và nó sẽ chạy theo chiều ngược lại!

- **ÔN TẬP:**

![](images/p320_1.png)

Hình 10.29: Xếp thành vòng tròn; các bóng có vẻ quay theo chiều kim đồng hồ.

![](images/p320_2.png)

Hình 10.30: Motor AC ba pha (Three-phase): thứ tự pha 1-2-3 làm nam châm quay theo chiều kim đồng hồ, 3-2-1 làm nam châm quay ngược chiều kim đồng hồ.

- Motor AC “cảm ứng” (induction) và “đồng bộ” (synchronous) hoạt động bằng cách cho một nam châm quay đi theo các từ trường xoay chiều do các cuộn dây đứng yên tạo ra.
- Motor AC một pha (Single-phase) loại này cần trợ giúp để bắt đầu quay theo một chiều cụ thể.
- Bằng cách tạo ra một độ lệch pha nhỏ hơn 180<sup>o</sup> cho các từ trường trong một motor như vậy, có thể thiết lập một chiều quay trục xác định.
- Motor cảm ứng một pha (Single-phase) thường dùng một cuộn dây phụ nối nối tiếp với một capacitor để tạo ra độ lệch pha cần thiết.
- Motor nhiều pha không cần những biện pháp như vậy; chiều quay của chúng được cố định bởi thứ tự pha của điện áp cấp cho chúng.
- Đổi chỗ hai dây “nóng” bất kỳ trên một motor AC nhiều pha sẽ đảo thứ tự pha của nó, do đó đảo chiều quay trục của nó.

## 10.5 Cấu hình Y và Delta ba pha (Three-phase)

Ban đầu ta đã tìm hiểu ý tưởng về hệ thống power ba pha (three-phase) bằng cách nối ba nguồn điện áp với nhau theo cách thường được biết là cấu hình “Y” (hay “sao” (star)). Cấu hình nguồn điện áp này có đặc điểm là một điểm nối chung kết nối một phía của mỗi nguồn. (Hình 10.31)

![](images/p321_1.png)

Hình 10.31: Kết nối “Y” ba pha (Three-phase) có ba nguồn điện áp nối vào một điểm chung.

Nếu ta vẽ một mạch biểu diễn mỗi nguồn điện áp là một cuộn dây (cuộn dây alternator hoặc transformer) và sắp xếp lại một chút, cấu hình “Y” trở nên rõ ràng hơn ở Hình 10.32.

Ba conductor dẫn ra từ các nguồn điện áp (cuộn dây) về phía load thường được gọi là *lines* (dây pha), còn bản thân các cuộn dây thường được gọi là *phases* (pha). Trong một hệ thống đấu Y (Y-connected), có thể có hoặc không có (Hình 10.33) một dây trung tính gắn tại điểm nối ở giữa, dù nó chắc chắn giúp giảm nhẹ các vấn đề tiềm tàng nếu một phần tử của load ba pha (three-phase) bị hỏng hở mạch, như đã thảo luận trước đó.

![](images/p322_1.png)

Hình 10.32: Kết nối “Y” ba pha, bốn dây (Three-phase, four-wire) dùng một dây thứ tư ”chung”.

![](images/p322_2.png)

Hình 10.33: Kết nối “Y” ba pha, ba dây (Three-phase, three-wire) không dùng dây trung tính.

Khi đo điện áp và dòng điện trong hệ thống ba pha (three-phase), ta cần nói rõ đang đo *ở đâu*. *Line voltage* (điện áp dây) là lượng điện áp đo giữa hai conductor dây bất kỳ trong một hệ thống ba pha (three-phase) cân bằng. Với mạch trên, điện áp dây xấp xỉ 208 volt. *Phase voltage* (điện áp pha) là điện áp đo trên một linh kiện bất kỳ (cuộn dây nguồn hoặc trở kháng load) trong một nguồn hoặc load ba pha (three-phase) cân bằng. Với mạch trình bày ở trên, điện áp pha là 120 volt. Các thuật ngữ *line current* (dòng điện dây) và *phase current* (dòng điện pha) theo cùng logic: thuật ngữ thứ nhất chỉ dòng điện qua một conductor dây bất kỳ, còn thuật ngữ thứ hai chỉ dòng điện qua một linh kiện bất kỳ.

Nguồn và load đấu Y (Y-connected) luôn có điện áp dây lớn hơn điện áp pha, và dòng điện dây bằng dòng điện pha. Nếu nguồn hoặc load đấu Y (Y-connected) cân bằng, điện áp dây sẽ bằng điện áp pha nhân căn bậc hai của 3:

![](images/p323_1.png)

Tuy nhiên, cấu hình “Y” không phải là cấu hình hợp lệ duy nhất để nối các phần tử nguồn điện áp hay load ba pha (three-phase) với nhau. Một cấu hình khác được biết với tên “Delta” (tam giác), do hình dạng hình học giống chữ cái Hy Lạp cùng tên (∆). Hãy để ý kỹ cực tính của mỗi cuộn dây ở Hình 10.34.

![](images/p323_2.png)

Hình 10.34: Kết nối ∆ ba pha, ba dây (Three-phase, three-wire) không có điểm chung.

Thoạt nhìn có vẻ như ba nguồn điện áp như thế này sẽ tạo ra ngắn mạch (short-circuit), electron chạy vòng quanh tam giác mà không có gì cản lại ngoài trở kháng trong của các cuộn dây. Tuy nhiên, do góc pha của ba nguồn điện áp này, điều đó không xảy ra.

Một cách kiểm tra nhanh điều này là dùng Định luật Kirchhoff về điện áp để xem ba điện áp quanh vòng có cộng lại bằng không hay không. Nếu có, sẽ không có điện áp nào để đẩy dòng điện chạy vòng quanh vòng đó, và do đó sẽ không có dòng điện tuần hoàn. Bắt đầu với cuộn trên cùng và đi ngược chiều kim đồng hồ (counter-clockwise), biểu thức KVL của ta trông đại loại như thế này:

![](images/p324_1.png)

Quả thật, nếu cộng ba đại lượng vector này với nhau, chúng cộng lại bằng không. Một cách khác để xác minh rằng ba nguồn điện áp này có thể nối với nhau thành vòng mà không gây ra dòng điện tuần hoàn là mở vòng tại một điểm nối và tính điện áp qua chỗ hở: (Hình 10.35)

![](images/p324_2.png)

Hình 10.35: Điện áp qua ∆ hở phải bằng không.

Bắt đầu với cuộn bên phải (120 V ∠120<sup>o</sup>) và đi ngược chiều kim đồng hồ (counter-clockwise), phương trình KVL của ta trông như thế này:

![](images/p324_3.png)

Quả nhiên, điện áp qua chỗ hở sẽ bằng không, cho ta biết rằng sẽ không có dòng điện nào tuần hoàn trong vòng tam giác các cuộn dây khi kết nối đó được khép kín.

Sau khi đã xác lập rằng một nguồn điện áp ba pha (three-phase) đấu ∆ (∆-connected) sẽ không tự cháy rụi do dòng điện tuần hoàn, ta chuyển sang công dụng thực tế của nó như một nguồn power trong mạch ba pha (three-phase). Vì mỗi cặp conductor dây được nối trực tiếp qua một cuộn dây duy nhất trong mạch ∆, điện áp dây sẽ bằng điện áp pha. Ngược lại, vì mỗi conductor dây gắn tại một node giữa hai cuộn dây, dòng điện dây sẽ là tổng vector của hai dòng điện pha hợp vào. Chẳng có gì ngạc nhiên, các phương trình thu được cho cấu hình ∆ như sau:

![](images/p325_1.png)

Hãy xem điều này hoạt động thế nào trong một mạch ví dụ: (Hình 10.36)

![](images/p325_2.png)

Hình 10.36: Load trên nguồn ∆ được đấu theo ∆.

Với mỗi điện trở load nhận 120 volt từ cuộn pha tương ứng ở nguồn, dòng điện trong mỗi pha của mạch này sẽ là 83.33 amp:

![](images/p325_3.png)

Vậy mỗi dòng điện dây trong hệ thống power ba pha (three-phase) này bằng 144.34 amp, lớn hơn đáng kể so với dòng điện dây trong hệ thống đấu Y (Y-connected) ta đã xem trước đó. Người ta có thể tự hỏi liệu ta có đánh mất mọi ưu điểm của power ba pha (three-phase) ở đây không, khi dòng điện conductor lớn hơn như vậy, đòi hỏi dây dày hơn, đắt hơn. Câu trả lời là không. Dù mạch này sẽ cần ba conductor đồng cỡ số 1 (với khoảng cách 1000 feet giữa nguồn và load, điều này tương đương hơn 750 pound đồng một chút cho toàn hệ thống), nó vẫn ít hơn 1000+ pound đồng cần cho một hệ thống một pha (single-phase) cấp cùng power (30 kW) ở cùng điện áp (120 volt giữa hai conductor (conductor-to-conductor)).

Một ưu điểm rõ rệt của hệ thống đấu ∆ (∆-connected) là không có dây trung tính. Với hệ thống đấu Y (Y-connected), cần dây trung tính phòng khi một trong các load pha bị hỏng hở mạch (hoặc bị tắt), để giữ cho điện áp pha tại load không thay đổi. Điều này không cần thiết (thậm chí không khả thi!) trong mạch đấu ∆ (∆-connected). Với mỗi phần tử pha của load được nối trực tiếp qua một cuộn pha nguồn tương ứng, điện áp pha sẽ không đổi bất kể có hỏng hở mạch ở các phần tử load.

Có lẽ ưu điểm lớn nhất của nguồn đấu ∆ (∆-connected) là khả năng chịu lỗi. Một trong các cuộn dây trong nguồn ba pha (three-phase) đấu ∆ (∆-connected) có thể bị hỏng hở mạch (Hình 10.37) mà không ảnh hưởng tới điện áp hay dòng điện load!

![](images/p326_1.png)

Hình 10.37: Ngay cả khi một cuộn dây nguồn bị hỏng, điện áp dây vẫn là 120 V, và điện áp pha của load vẫn là 120 V. Khác biệt duy nhất là dòng điện tăng thêm trong các cuộn dây nguồn còn hoạt động.

Hệ quả duy nhất khi một cuộn dây nguồn bị hỏng hở mạch đối với nguồn đấu ∆ (∆-connected) là dòng điện pha tăng trong các cuộn dây còn lại. Hãy so sánh khả năng chịu lỗi này với một hệ thống đấu Y (Y-connected) bị hở một cuộn dây nguồn ở Hình 10.38.

![](images/p326_2.png)

Hình 10.38: Cuộn dây nguồn “Y” bị hở làm giảm một nửa điện áp trên hai load của một load đấu ∆.

Với load đấu ∆ (∆-connected), hai trong các điện trở bị giảm điện áp còn một vẫn ở điện áp dây ban đầu, 208. Load đấu Y (Y-connected) còn chịu số phận tệ hơn (Hình 10.39) với cùng lỗi cuộn dây trong một nguồn đấu Y (Y-connected)

Trong trường hợp này, hai điện trở load bị giảm điện áp còn điện trở thứ ba mất hoàn toàn điện áp cấp! Vì lý do này, nguồn đấu ∆ (∆-connected) được ưa chuộng vì độ tin cậy. Tuy nhiên, nếu cần điện áp kép (vd 120/208) hoặc muốn có dòng điện dây thấp hơn, hệ thống đấu Y (Y-connected) là

![](images/p327_1.png)

Hình 10.39: Cuộn dây nguồn bị hở của một hệ thống ”Y-Y” làm giảm một nửa điện áp trên hai load, và mất hoàn toàn một load.

cấu hình được chọn.

- **ÔN TẬP:**
- Các conductor nối với ba điểm của một nguồn hoặc load ba pha (three-phase) được gọi là *lines* (dây pha).
- Ba linh kiện tạo nên một nguồn hoặc load ba pha (three-phase) được gọi là *phases* (pha).
- *Line voltage* (điện áp dây) là điện áp đo giữa hai dây bất kỳ trong một mạch ba pha (three-phase).
- *Phase voltage* (điện áp pha) là điện áp đo trên một linh kiện đơn lẻ trong một nguồn hoặc load ba pha (three-phase).
- *Line current* (dòng điện dây) là dòng điện qua một dây bất kỳ giữa một nguồn và load ba pha (three-phase).
- *Phase current* (dòng điện pha) là dòng điện qua một linh kiện bất kỳ tạo nên một nguồn hoặc load ba pha (three-phase).
- Trong mạch “Y” cân bằng, điện áp dây bằng điện áp pha nhân căn bậc hai của 3, còn dòng điện dây bằng dòng điện pha.
- ![](images/p327_2.png)
- Trong mạch ∆ cân bằng, điện áp dây bằng điện áp pha, còn dòng điện dây bằng dòng điện pha nhân căn bậc hai của 3.
- ![](images/p327_3.png)
- Nguồn điện áp ba pha (three-phase) đấu ∆ (∆-connected) cho độ tin cậy cao hơn khi có hỏng cuộn dây so với nguồn đấu Y (Y-connected). Tuy nhiên, nguồn đấu Y (Y-connected) có thể cấp cùng lượng power với dòng điện dây thấp hơn so với nguồn đấu ∆ (∆-connected).

## 10.6 Mạch transformer ba pha (Three-phase)

Vì ba pha (three-phase) được dùng rất thường xuyên cho hệ thống phân phối power, hợp lý khi ta cần transformer ba pha (three-phase) để có thể tăng hoặc hạ điện áp. Điều này chỉ đúng một phần, vì các transformer một pha (single-phase) thông thường có thể được ghép lại với nhau để biến đổi power giữa hai hệ thống ba pha (three-phase) theo nhiều cấu hình khác nhau, loại bỏ yêu cầu phải có một transformer ba pha (three-phase) đặc biệt. Tuy nhiên, các transformer ba pha (three-phase) đặc biệt được chế tạo cho những nhiệm vụ đó, và có thể thực hiện với yêu cầu vật liệu ít hơn, kích thước nhỏ hơn và trọng lượng nhẹ hơn so với các đối tác dạng mô-đun của chúng.

Một transformer ba pha (three-phase) được làm từ ba bộ cuộn sơ cấp và thứ cấp, mỗi bộ quấn quanh một trụ của một cụm lõi sắt. Về cơ bản, nó trông như ba transformer một pha (single-phase) dùng chung một lõi nối liền như ở Hình 10.40.

![](images/p328_1.png)

Hình 10.40: Lõi transformer ba pha có ba bộ cuộn dây.

Các bộ cuộn sơ cấp và thứ cấp đó sẽ được nối theo cấu hình ∆ hoặc Y để tạo thành một thiết bị hoàn chỉnh. Các tổ hợp cách nối các cuộn dây này với nhau sẽ là trọng tâm của mục này.

Dù các bộ cuộn dây dùng chung một cụm lõi hay mỗi cặp cuộn dây là một transformer riêng, các lựa chọn đấu nối cuộn dây đều như nhau:

- **Sơ cấp - Thứ cấp**
- Y - Y
- Y - ∆
- ∆ - Y
- ∆ - ∆

Lý do chọn cấu hình Y hay ∆ cho các kết nối cuộn dây transformer cũng giống như với bất kỳ ứng dụng ba pha (three-phase) nào khác: kết nối Y cho phép có nhiều điện áp, còn kết nối ∆ có độ tin cậy cao hơn (nếu một cuộn dây bị hỏng hở mạch, hai cuộn kia vẫn có thể duy trì trọn điện áp dây cho load).

Có lẽ khía cạnh quan trọng nhất khi nối ba bộ cuộn sơ cấp và thứ cấp với nhau để tạo thành một dàn transformer ba pha (three-phase) là chú ý định pha cuộn dây đúng (các dấu chấm dùng để biểu thị “cực tính” của cuộn dây). Hãy nhớ quan hệ pha đúng giữa các cuộn pha của ∆ và Y: (Hình 10.41)

![](images/p329_1.png)

Hình 10.41: (Y) Điểm giữa của “Y” phải nối tất cả các đầu cuộn dây “-” hoặc tất cả các đầu “+” với nhau. (∆) Cực tính các cuộn dây phải nối tiếp nhau theo cách bổ sung cho nhau ( + với -).

Định pha đúng khi các cuộn dây không được vẽ theo cấu hình Y hay ∆ thông thường có thể khá khó. Để tôi minh hoạ, bắt đầu với Hình 10.42.

![](images/p329_2.png)

Hình 10.42: Các đầu vào A<sub>1</sub>, B<sub>1</sub>, C<sub>1</sub> có thể được đấu “∆” hoặc “Y”, các đầu ra A<sub>2</sub>, B<sub>2</sub>, C<sub>2</sub> cũng vậy.

Ba transformer riêng lẻ sẽ được nối với nhau để biến đổi power từ một hệ thống ba pha (three-phase) sang hệ thống khác. Trước hết, tôi sẽ trình bày các kết nối dây cho cấu hình Y-Y: Hình 10.43

Hãy để ý ở Hình 10.43 tất cả các đầu cuộn dây có đánh dấu chấm được nối với các pha tương ứng A, B và C, còn các đầu không có dấu chấm (non-dot) được nối với nhau để tạo thành tâm của mỗi “Y”. Có cả bộ cuộn sơ cấp lẫn thứ cấp nối theo dạng “Y” cho phép dùng conductor trung tính (N<sub>1</sub> và N<sub>2</sub>) trong mỗi hệ thống power.

Giờ ta sẽ xem cấu hình Y-∆: (Hình 10.44) Hãy để ý các cuộn thứ cấp (bộ dưới, Hình 10.44) được nối thành chuỗi, phía “có chấm” của một cuộn nối với phía “không chấm” (non-dot) của cuộn kế tiếp, tạo thành vòng ∆. Tại

![](images/p330_1.png)

Hình 10.43: Đấu dây pha cho transformer “Y-Y”.

![](images/p330_2.png)

Hình 10.44: Đấu dây pha cho transformer “Y-∆”.

mỗi điểm nối giữa các cặp cuộn dây, có một kết nối tới một dây của hệ thống power thứ hai (A, B và C).

Giờ hãy khảo sát một hệ thống ∆-Y ở Hình 10.45.

![](images/p331_1.png)

Hình 10.45: Đấu dây pha cho transformer “∆-Y”.

Một cấu hình như vậy (Hình 10.45) sẽ cho phép cung cấp nhiều điện áp (dây-dây (line-to-line) hoặc dây-trung tính (line-to-neutral)) trong hệ thống power thứ hai, từ một hệ thống power nguồn không có trung tính.

Và cuối cùng, ta chuyển sang cấu hình ∆-∆: (Hình 10.46) Khi không cần conductor trung tính trong hệ thống power thứ cấp, các sơ đồ đấu nối ∆-∆ (Hình 10.46) được ưa chuộng vì độ tin cậy vốn có của cấu hình ∆.

Xét rằng cấu hình ∆ có thể hoạt động thoả đáng khi thiếu một cuộn dây, một số người thiết kế hệ thống power chọn tạo một dàn transformer ba pha (three-phase) chỉ với hai transformer, biểu diễn một cấu hình ∆-∆ bị thiếu một cuộn dây ở cả phía sơ cấp lẫn thứ cấp: (Hình 10.47)

Cấu hình này được gọi là “V” hay “∆ hở (Open-∆)”. Tất nhiên, mỗi transformer trong hai transformer phải có kích thước lớn hơn để chịu cùng lượng power như ba transformer trong một cấu hình ∆ tiêu chuẩn, nhưng các ưu điểm về kích thước, trọng lượng và chi phí tổng thể thường đáng giá. Tuy nhiên, hãy nhớ rằng với một bộ cuộn dây bị thiếu khỏi hình ∆, hệ thống này không còn cung cấp khả năng chịu lỗi của một hệ thống ∆-∆ thông thường. Nếu một trong hai transformer bị hỏng, điện áp và dòng điện load chắc chắn sẽ bị ảnh hưởng.

Bức ảnh sau (Hình 10.48) cho thấy một dàn transformer tăng áp (step-up) tại đập thuỷ điện Grand Coulee ở bang Washington. Có thể thấy nhiều transformer (màu xanh lục) từ điểm nhìn này, và chúng được nhóm theo bộ ba: ba transformer cho mỗi máy phát thuỷ điện, đấu với nhau theo một dạng cấu hình ba pha (three-phase) nào đó. Bức ảnh không cho thấy các kết nối cuộn sơ cấp, nhưng có vẻ như các cuộn thứ cấp được nối theo cấu hình Y, bởi chỉ có một sứ cách điện cao áp (high-voltage) lớn nhô ra từ

![](images/p332_1.png)

Hình 10.46: Đấu dây pha cho transformer “∆-∆”.

![](images/p332_2.png)

Hình 10.47: “V” hay “∆ hở (open-∆)” cung cấp power 2-φ *(ghi chú: đúng là 3-φ)* chỉ với hai transformer.

mỗi transformer. Điều này gợi ý rằng phía bên kia cuộn thứ cấp của mỗi transformer ở tại hoặc gần điện thế đất, điều chỉ có thể đúng trong một hệ thống Y. Toà nhà bên trái là nhà máy, nơi đặt các máy phát và turbine. Bên phải, bức tường bê tông dốc là mặt hạ lưu của đập:

![](images/p333_1.png)

Hình 10.48: Dàn transformer tăng áp (Step-up) tại đập thuỷ điện Grand Coulee, bang Washington, Hoa Kỳ.

## 10.7 Hài trong hệ thống power nhiều pha

Trong chương về tín hiệu nhiều tần số (mixed-frequency), ta đã tìm hiểu khái niệm *harmonics* (hài) trong hệ thống AC: các tần số là bội số nguyên của tần số nguồn cơ bản. Với các hệ thống power AC mà dạng sóng điện áp nguồn đến từ một máy phát AC (alternator) lẽ ra là một sóng sin một tần số (single-frequency), không méo, thì không nên có thành phần hài nào . . . về lý tưởng.

Điều này sẽ đúng nếu không có *nonlinear components* (linh kiện phi tuyến). Linh kiện phi tuyến hút dòng điện không tương xứng với điện áp nguồn, gây ra dạng sóng dòng điện không sin (non-sinusoidal). Ví dụ về linh kiện phi tuyến gồm đèn phóng điện khí (gas-discharge), linh kiện điều khiển power (power-control) bán dẫn (diode, transistor, SCR, TRIAC), transformer (dòng điện từ hoá cuộn sơ cấp thường không sin (non-sinusoidal) do đường cong bão hoà B/H của lõi), và motor điện (một lần nữa, khi từ trường trong lõi motor hoạt động gần mức bão hoà). Ngay cả đèn sợi đốt cũng tạo ra dòng điện hơi không sin, vì điện trở sợi đốt thay đổi suốt chu kỳ do nhiệt độ dao động nhanh. Như đã học trong chương nhiều tần số (mixed-frequency), *bất kỳ* sự méo nào của một dạng sóng vốn có hình sin (sine-wave shaped) đều có nghĩa là có các tần số hài.

Khi dạng sóng không sin đang xét đối xứng ở trên và dưới đường tâm trung bình của nó, các tần số hài sẽ chỉ là bội số nguyên lẻ của tần số nguồn cơ bản, không có bội số nguyên chẵn. (Hình 10.49) Hầu hết các load phi tuyến tạo ra dạng sóng dòng điện như thế này, nên các hài bậc chẵn (even-numbered) (bậc 2, 4, 6, 8, 10, 12, v.v.) không có hoặc chỉ có rất ít trong hầu hết các hệ thống power AC.

![](images/p334_1.png)

Hình 10.49: Ví dụ về các dạng sóng đối xứng – chỉ có hài bậc lẻ.

Ví dụ về các dạng sóng bất đối xứng có hài bậc chẵn được cho ở Hình 10.50 để tham khảo.

![](images/p334_2.png)

Hình 10.50: Ví dụ về các dạng sóng bất đối xứng – có hài bậc chẵn.

Dù một nửa số tần số hài khả dĩ bị loại bỏ nhờ sự méo thường là đối xứng của load phi tuyến, các hài bậc lẻ vẫn có thể gây ra vấn đề. Một số vấn đề này là chung cho mọi hệ thống power, một pha (single-phase) hay không. Ví dụ, quá nhiệt transformer do tổn hao dòng điện xoáy có thể xảy ra trong *bất kỳ* hệ thống power AC nào có thành phần hài đáng kể. Tuy nhiên, có một số vấn đề do dòng điện hài gây ra là riêng của hệ thống power nhiều pha, và mục này dành riêng cho chính những vấn đề đó.

Sẽ hữu ích nếu có thể mô phỏng load phi tuyến trong SPICE để tránh nhiều phép toán phức tạp và có được sự hiểu biết trực giác hơn về các hiệu ứng hài. Trước hết, ta sẽ bắt đầu mô phỏng với một mạch AC rất đơn giản: một nguồn điện áp sóng sin (sine-wave) duy nhất với một load thuần tuyến tính và mọi điện trở liên quan: (Hình 10.51)

![](images/p334_3.png)

Hình 10.51: Mạch SPICE với một nguồn sóng sin (sine-wave) duy nhất.

Các điện trở R<sub>source</sub> và R<sub>line</sub> trong mạch này không chỉ mô phỏng thế giới thực: chúng còn đóng vai trò điện trở shunt tiện lợi để đo dòng điện trong mô phỏng SPICE: bằng cách đọc điện áp trên một điện trở 1 Ω, bạn có được chỉ thị trực tiếp dòng điện qua nó, vì E = IR.

Một mô phỏng SPICE của mạch này (listing SPICE: “linear load simulation”) với phân tích Fourier trên điện áp đo được trên R<sub>line</sub> sẽ cho ta thấy thành phần hài của dòng điện dây của mạch này. Vì hoàn toàn tuyến tính về bản chất, ta không nên chờ đợi hài nào ngoài hài bậc 1 (cơ bản) 60 Hz, giả định nguồn 60 Hz. Xem đầu ra SPICE “Fourier components of transient response v(2,3)” và Hình 10.52.

```
linear load simulation
vsource 1 0 sin(0 120 60 0 0)
rsource 1 2 1
rline 2 3 1
rload 3 0 1k
.options itl5=0
.tran 0.5m 30m 0 1u
.plot tran v(2,3)
.four 60 v(2,3)
.end

Fourier components of transient response v(2,3)
dc component =   4.028E-12
harmonic frequency   Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000   -72.000       0.000
2      1.200E+02   5.793E-12     0.000000    51.122     123.122
3      1.800E+02   7.407E-12     0.000000   -34.624      37.376
4      2.400E+02   9.056E-12     0.000000     4.267      76.267
5      3.000E+02   1.651E-11     0.000000   -83.461     -11.461
6      3.600E+02   3.931E-11     0.000000    36.399     108.399
7      4.200E+02   2.338E-11     0.000000   -41.343      30.657
8      4.800E+02   4.716E-11     0.000000    53.324     125.324
9      5.400E+02   3.453E-11     0.000000    21.691      93.691
total harmonic distortion =      0.000000  percent
```

Một lệnh `.plot` xuất hiện trong netlist SPICE, và bình thường điều này sẽ tạo ra một đồ thị sóng sin ở đầu ra. Tuy nhiên, trong trường hợp này, tôi đã cố ý bỏ phần hiển thị dạng sóng cho ngắn gọn – lệnh `.plot` có trong netlist chỉ để thoả mãn một điểm “khó chiều” của hàm biến đổi Fourier của SPICE.

Không có phép biến đổi Fourier rời rạc nào hoàn hảo, nên ta thấy các dòng điện hài rất nhỏ được chỉ ra (trong dải pico-amp!) cho mọi tần số tới hài bậc 9 (trong bảng ), đó là giới hạn mà SPICE thực hiện phân tích Fourier. Ta thấy 0.1198 amp (1.198E-01) cho “thành phần Fourier” của hài bậc 1, hay tần số cơ bản, chính là dòng điện load ta chờ đợi: khoảng 120 mA, với điện áp nguồn 120 volt và điện trở load 1 kΩ.

![](images/p336_1.png)

Hình 10.52: Đồ thị miền tần số của thành phần một tần số. Xem listing SPICE: “linear load simulation”.

Tiếp theo, tôi muốn mô phỏng một load phi tuyến để tạo ra dòng điện hài. Có thể làm điều này theo hai cách về cơ bản khác nhau. Một cách là thiết kế một load dùng linh kiện phi tuyến như diode hoặc các linh kiện bán dẫn khác dễ mô phỏng bằng SPICE. Cách khác là thêm vài nguồn dòng điện AC song song với resistor load. Các kỹ sư thường ưa chuộng cách thứ hai để mô phỏng hài, vì các nguồn dòng điện có giá trị đã biết thuận tiện hơn cho phân tích mạng bằng toán học so với các linh kiện có đặc tính đáp ứng rất phức tạp. Vì ta để SPICE làm mọi phần toán, độ phức tạp của một linh kiện bán dẫn sẽ không gây rắc rối gì cho ta, nhưng vì nguồn dòng điện có thể được tinh chỉnh (fine-tuned) để tạo ra bất kỳ lượng dòng điện tuỳ ý nào (một tính năng tiện lợi), tôi sẽ chọn cách thứ hai như trình bày ở Hình 10.53 và listing SPICE: “Nonlinear load simulation”.

![](images/p336_2.png)

Hình 10.53: Mạch SPICE: nguồn 60 Hz có thêm hài bậc 3.

Trong mạch này, ta có một nguồn dòng điện độ lớn 50 mA và tần số 180 Hz,

```
Nonlinear load simulation
vsource 1 0 sin(0 120 60 0 0)
rsource 1 2 1
rline 2 3 1
rload 3 0 1k
i3har 3 0 sin(0 50m 180 0 0)
.options itl5=0
.tran 0.5m 30m 0 1u
.plot tran v(2,3)
.four 60 v(2,3)
.end
```

gấp ba lần tần số nguồn 60 Hz. Nối song song với resistor load 1 kΩ, dòng điện của nó sẽ cộng với dòng điện của resistor để tạo thành tổng dòng điện dây không sin. Tôi sẽ cho thấy đồ thị dạng sóng ở Hình 10.54 chỉ để bạn thấy ảnh hưởng của dòng điện hài bậc 3 (3rd-harmonic) này tới tổng dòng điện, vốn bình thường sẽ là một sóng sin thuần.

![](images/p337_1.png)

Hình 10.54: Đồ thị miền thời gian (time-domain) SPICE cho thấy tổng của nguồn 60 Hz và hài bậc 3 180 Hz.

Trong phân tích Fourier, (Xem Hình 10.55 và “Fourier components of transient response v(2,3)”) các tần số trộn lẫn được tách ra và trình bày riêng. Ở đây ta thấy cùng 0.1198 amp dòng điện 60 Hz (cơ bản) như trong mô phỏng đầu tiên, nhưng xuất hiện ở hàng hài bậc 3 ta thấy 49.9 mA: nguồn dòng điện 50 mA, 180 Hz của ta đang hoạt động. Tại sao ta không thấy trọn 50 mA qua dây? Vì nguồn dòng điện đó được nối qua resistor load 1 kΩ, nên một phần dòng điện của nó bị rẽ qua load và không bao giờ đi qua

```
Fourier components of transient response v(2,3)
dc component =   1.349E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000   -72.000       0.000
2      1.200E+02   1.609E-11     0.000000    67.570     139.570
3      1.800E+02   4.990E-02     0.416667   144.000     216.000
4      2.400E+02   1.074E-10     0.000000  -169.546     -97.546
5      3.000E+02   3.871E-11     0.000000   169.582     241.582
6      3.600E+02   5.736E-11     0.000000   140.845     212.845
7      4.200E+02   8.407E-11     0.000000   177.071     249.071
8      4.800E+02   1.329E-10     0.000000   156.772     228.772
9      5.400E+02   2.619E-10     0.000000   160.498     232.498
total harmonic distortion =     41.666663  percent
```

![](images/p338_1.png)

Hình 10.55: Đồ thị Fourier SPICE cho thấy nguồn 60 Hz và hài bậc 3 180 Hz.

dây trở về nguồn. Đó là hệ quả tất yếu của kiểu mô phỏng này, trong đó một phần load là “bình thường” (một resistor) còn phần kia được mô phỏng bằng một nguồn dòng điện.

Nếu ta thêm nhiều nguồn dòng điện hơn vào “load”, ta sẽ thấy dạng sóng dòng điện dây bị méo thêm so với hình sóng sin (sine-wave) lý tưởng, và mỗi dòng điện hài đó sẽ xuất hiện trong bảng phân tích Fourier. Xem Hình 10.56 và listing SPICE: “Nonlinear load simulation”.

![](images/p339_1.png)

Hình 10.56: Load phi tuyến: có các hài bậc 1, 3, 5, 7 và 9.

```
Nonlinear load simulation
vsource 1 0 sin(0 120 60 0 0)
rsource 1 2 1
rline 2 3 1
rload 3 0 1k
i3har 3 0 sin(0 50m 180 0 0)
i5har 3 0 sin(0 50m 300 0 0)
i7har 3 0 sin(0 50m 420 0 0)
i9har 3 0 sin(0 50m 540 0 0)
.options itl5=0
.tran 0.5m 30m 0 1u
.plot tran v(2,3)
.four 60 v(2,3)
.end
```

Như bạn thấy từ phân tích Fourier, (Hình 10.57) mỗi nguồn dòng điện hài đều được thể hiện như nhau trong dòng điện dây, mỗi nguồn 49.9 mA. Cho tới giờ, đây mới chỉ là mô phỏng một hệ thống power một pha (single-phase). Mọi thứ trở nên thú vị hơn khi ta biến nó thành một mô phỏng ba pha (three-phase). Sẽ thực hiện hai phân tích Fourier: một cho điện áp trên một resistor dây, và một cho điện áp trên resistor trung tính. Như trước, đọc điện áp trên các điện trở cố định 1 Ω cho chỉ thị trực tiếp dòng điện qua các resistor đó. Xem Hình 10.58 và listing SPICE “Y-Y source/load 4-wire system with harmonics”.

**Phân tích Fourier dòng điện dây: Phân tích Fourier dòng điện trung tính:**

```
Fourier components of transient response v(2,3)
dc component =   6.299E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000   -72.000       0.000
2      1.200E+02   1.900E-09     0.000000   -93.908     -21.908
3      1.800E+02   4.990E-02     0.416667   144.000     216.000
4      2.400E+02   5.469E-09     0.000000  -116.873     -44.873
5      3.000E+02   4.990E-02     0.416667     0.000      72.000
6      3.600E+02   6.271E-09     0.000000    85.062     157.062
7      4.200E+02   4.990E-02     0.416666  -144.000     -72.000
8      4.800E+02   2.742E-09     0.000000   -38.781      33.219
9      5.400E+02   4.990E-02     0.416666    72.000     144.000
total harmonic distortion =     83.333296  percent
```

![](images/p340_1.png)

Hình 10.57: Phân tích Fourier: “Fourier components of transient response v(2,3)”.

![](images/p341_1.png)

Hình 10.58: Mạch SPICE: phân tích “dòng điện dây” và “dòng điện trung tính”, hệ thống nguồn/load Y-Y 4 dây (4-wire) có hài.

![](images/p341_2.png)

Hình 10.59: Phân tích Fourier dòng điện dây trong hệ thống Y-Y cân bằng

```
Y-Y source/load 4-wire system with harmonics
*
* phase1 voltage source and r (120 v /_ 0 deg)
vsource1 1 0 sin(0 120 60 0 0)
rsource1 1 2 1
*
* phase2 voltage source and r (120 v /_ 120 deg)
vsource2 3 0 sin(0 120 60 5.55555m 0)
rsource2 3 4 1
*
* phase3 voltage source and r (120 v /_ 240 deg)
vsource3 5 0 sin(0 120 60 11.1111m 0)
rsource3 5 6 1
*
* line and neutral wire resistances
rline1 2 8 1
rline2 4 9 1
rline3 6 10 1
rneutral 0 7 1
*
* phase 1 of load
rload1 8 7 1k
i3har1 8 7 sin(0 50m 180 0 0)
i5har1 8 7 sin(0 50m 300 0 0)
i7har1 8 7 sin(0 50m 420 0 0)
i9har1 8 7 sin(0 50m 540 0 0)
*
* phase 2 of load
rload2 9 7 1k
i3har2 9 7 sin(0 50m 180 5.55555m 0)
i5har2 9 7 sin(0 50m 300 5.55555m 0)
i7har2 9 7 sin(0 50m 420 5.55555m 0)
i9har2 9 7 sin(0 50m 540 5.55555m 0)
*
* phase 3 of load
rload3 10 7 1k
i3har3 10 7 sin(0 50m 180 11.1111m 0)
i5har3 10 7 sin(0 50m 300 11.1111m 0)
i7har3 10 7 sin(0 50m 420 11.1111m 0)
i9har3 10 7 sin(0 50m 540 11.1111m 0)
*
* analysis stuff
.options itl5=0
.tran 0.5m 100m 12m 1u
.plot tran v(2,8)
.four 60 v(2,8)
.plot tran v(0,7)
.four 60 v(0,7)
.end
Fourier components of transient response v(2,8)
dc component =  -6.404E-12
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000     0.000       0.000
2      1.200E+02   2.218E-10     0.000000   172.985     172.985
3      1.800E+02   4.975E-02     0.415423     0.000       0.000
4      2.400E+02   4.236E-10     0.000000   166.990     166.990
5      3.000E+02   4.990E-02     0.416667     0.000       0.000
6      3.600E+02   1.877E-10     0.000000  -147.146    -147.146
7      4.200E+02   4.990E-02     0.416666     0.000       0.000
8      4.800E+02   2.784E-10     0.000000  -148.811    -148.811
9      5.400E+02   4.975E-02     0.415422     0.000       0.000
total harmonic distortion =     83.209009  percent
Fourier components of transient response v(0,7)
dc component =   1.819E-10
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   4.337E-07     1.000000    60.018       0.000
2      1.200E+02   1.869E-10     0.000431    91.206      31.188
3      1.800E+02   1.493E-01  344147.7638  -180.000    -240.018
4      2.400E+02   1.257E-09     0.002898   -21.103     -81.121
5      3.000E+02   9.023E-07     2.080596   119.981      59.963
6      3.600E+02   3.396E-10     0.000783    15.882     -44.136
7      4.200E+02   1.264E-06     2.913955    59.993      -0.025
8      4.800E+02   5.975E-10     0.001378    35.584     -24.434
9      5.400E+02   1.493E-01  344147.4889  -179.999    -240.017
```

![](images/p343_1.png)

Hình 10.60: Phân tích Fourier dòng điện trung tính cho thấy không phải là không có hài! So sánh với dòng điện dây ở Hình 10.59

Đây là một hệ thống power Y-Y cân bằng, mỗi pha giống hệt hệ thống AC một pha (single-phase) đã mô phỏng trước đó. Do đó, chẳng có gì ngạc nhiên khi phân tích Fourier cho dòng điện dây ở một pha của hệ thống 3 pha (3-phase) gần như giống hệt phân tích Fourier cho dòng điện dây trong hệ thống một pha (single-phase): dòng điện dây cơ bản (60 Hz) 0.1198 amp, và các dòng điện hài lẻ mỗi dòng khoảng 50 mA. Xem Hình 10.59 và phân tích Fourier: “Fourier components of transient response v(2,8)”

Điều đáng ngạc nhiên ở đây là phân tích cho dòng điện của conductor trung tính, được xác định bằng sụt áp trên resistor R<sub>neutral</sub> giữa các node SPICE 0 và 7. (Hình 10.60) Trong một load Y 3 pha (3-phase) cân bằng, ta chờ đợi dòng điện trung tính bằng không. Mỗi dòng điện pha – thứ mà tự nó sẽ đi qua dây trung tính trở về pha cấp tương ứng trên Y của nguồn – lẽ ra phải triệt tiêu lẫn nhau đối với conductor trung tính vì chúng đều cùng độ lớn và đều lệch nhau 120<sup>o</sup>. Trong một hệ thống không có dòng điện hài, đây *chính là* điều xảy ra, để lại dòng điện bằng không qua conductor trung tính. Tuy nhiên, ta không thể nói như vậy về các dòng điện *hài* trong cùng hệ thống.

Hãy để ý rằng dòng điện tần số cơ bản (60 Hz, hay hài bậc 1) gần như vắng mặt trong conductor trung tính. Phân tích Fourier của ta chỉ cho thấy 0.4337 µA hài bậc 1 khi đọc điện áp trên R<sub>neutral</sub>. Có thể nói điều tương tự về các hài bậc 5 và 7, cả hai dòng điện đó đều có độ lớn không đáng kể. Ngược lại, các hài bậc 3 và 9 có mặt mạnh trong conductor trung tính, mỗi hài 149.3 mA (1.493E-01 volt trên 1 Ω)! Con số này rất gần 150 mA, tức gấp ba giá trị của từng nguồn dòng điện riêng lẻ. Với ba nguồn cho mỗi tần số hài trong load, có vẻ như các dòng điện hài bậc 3 và 9 ở mỗi pha đang *cộng lại* để tạo thành dòng điện trung tính. Xem phân tích Fourier: “Fourier components of transient response v(0,7) ”

Đây chính xác là điều đang xảy ra, dù có thể chưa rõ tại sao lại như vậy. Chìa khoá để hiểu điều này được làm rõ trong một đồ thị miền thời gian (time-domain) của các dòng điện pha. Hãy xem đồ thị này của các dòng điện pha cân bằng theo thời gian, với thứ tự pha 1-2-3. (Hình 10.61)

![](images/p344_1.png)

Hình 10.61: Thứ tự pha 1-2-3-1-2-3-1-2-3 của các sóng cách đều nhau.

Với ba dạng sóng cơ bản lệch đều nhau dọc theo trục thời gian của đồ thị, dễ thấy chúng sẽ triệt tiêu lẫn nhau như thế nào để cho dòng điện tổng bằng không trong conductor trung tính. Tuy nhiên, hãy xét xem một dạng sóng hài bậc 3 của pha 1 sẽ trông thế nào khi chồng lên đồ thị ở Hình 10.62.

Hãy quan sát dạng sóng hài này có cùng quan hệ pha với các dạng sóng cơ bản thứ 2 và thứ 3

![](images/p345_1.png)

Hình 10.62: Dạng sóng hài bậc ba của pha 1 (phase-1) chồng lên các dạng sóng cơ bản ba pha (three-phase).

như với dạng sóng thứ 1: trong mỗi nửa chu kỳ (half-cycle) dương của *bất kỳ* dạng sóng cơ bản nào, bạn sẽ thấy đúng hai nửa chu kỳ (half-cycles) dương và một nửa chu kỳ (half-cycle) âm của dạng sóng hài. Điều này có nghĩa là các dạng sóng hài bậc 3 (3rd-harmonic) của ba dạng sóng tần số cơ bản (fundamental-frequency) lệch pha (phase-shifted) 120<sup>o</sup> thực ra *cùng pha* với nhau. Con số độ lệch pha 120<sup>o</sup> thường được giả định trong hệ thống AC ba pha (three-phase) chỉ áp dụng cho tần số cơ bản, không áp dụng cho các bội số hài của chúng!

Nếu vẽ cả ba dạng sóng hài bậc 3 (3rd-harmonic) trên cùng một đồ thị, ta sẽ thấy chúng chồng khít lên nhau và hiện ra như một dạng sóng duy nhất, hợp nhất (vẽ đậm ở (Hình 10.63)

![](images/p345_2.png)

Hình 10.63: Các hài bậc ba của pha 1, 2, 3 đều trùng nhau khi chồng lên các dạng sóng cơ bản ba pha (three-phase).

Với những ai thiên về toán hơn, nguyên lý này có thể được biểu diễn bằng ký hiệu. Giả sử **A** biểu diễn một dạng sóng và **B** một dạng sóng khác, cả hai cùng tần số, nhưng lệch nhau 120<sup>o</sup> về pha. Hãy gọi hài bậc 3 của mỗi dạng sóng lần lượt là **A’** và **B’**. Độ lệch pha giữa **A’** và **B’** không phải là 120<sup>o</sup> (đó là độ lệch pha giữa **A** và **B**), mà gấp 3 lần như vậy, vì các dạng sóng **A’** và **B’** đổi chiều nhanh gấp ba lần **A** và **B**. Độ lệch giữa các dạng sóng chỉ được biểu diễn chính xác theo *góc pha* khi giả định cùng vận tốc góc. Khi liên hệ các dạng sóng có tần số khác nhau, cách chính xác nhất để biểu diễn độ lệch pha là theo *thời gian*; và *độ lệch thời gian* (time-shift) giữa **A’** và **B’** tương đương 120<sup>o</sup> ở tần số thấp hơn ba lần, hay 360<sup>o</sup> ở tần số của **A’** và **B’**. Độ lệch pha 360<sup>o</sup> giống như độ lệch pha 0<sup>o</sup>, tức là hoàn toàn không lệch pha. Do đó, **A’** và **B’** phải cùng pha với nhau:

![](images/p346_1.png)

Đặc tính này của hài bậc 3 trong hệ thống ba pha (three-phase) cũng đúng với mọi bội số nguyên của hài bậc 3. Vậy không chỉ các dạng sóng hài bậc 3 của mỗi dạng sóng cơ bản cùng pha với nhau, mà các hài bậc 6, bậc 9, bậc 12, bậc 15, bậc 18, bậc 21, và cứ thế, cũng vậy. Vì chỉ có hài bậc lẻ xuất hiện trong các hệ thống mà méo dạng sóng đối xứng qua đường tâm – và hầu hết load phi tuyến tạo ra méo đối xứng – các bội số chẵn (even-numbered) của hài bậc 3 (bậc 6, 12, 18, v.v.) nhìn chung không đáng kể, chỉ còn các bội số lẻ (odd-numbered) (bậc 3, 9, 15, 21, v.v.) đóng góp đáng kể vào dòng điện trung tính.

Trong các hệ thống power nhiều pha có số pha khác ba, hiệu ứng này xảy ra với các hài có cùng bội số. Ví dụ, các dòng điện hài cộng lại trong conductor trung tính của một hệ thống 4 pha (4-phase) đấu sao (star-connected), nơi độ lệch pha giữa các dạng sóng cơ bản là 90<sup>o</sup>, sẽ là các hài bậc 4, 8, 12, 16, 20, và cứ thế.

Do sự phổ biến và tầm quan trọng của chúng trong hệ thống power ba pha (three-phase), hài bậc 3 và các bội số của nó có tên gọi đặc biệt riêng: *triplen harmonics* (hài bội ba). Mọi hài bội ba cộng lại với nhau trong conductor trung tính của một load đấu Y (Y-connected) 4 dây (4-wire). Trong các hệ thống power có nhiều load phi tuyến, các dòng điện hài bội ba có thể có độ lớn đủ để làm conductor trung tính quá nhiệt. Điều này rất có vấn đề, vì các mối quan tâm an toàn khác cấm conductor trung tính có bảo vệ quá dòng, và do đó không có biện pháp nào tự động ngắt các dòng điện lớn này.

Hình minh hoạ sau cho thấy các dòng điện hài bội ba tạo ra tại load cộng lại như thế nào trong conductor trung tính. Ký hiệu “ω” được dùng để biểu diễn vận tốc góc, và về mặt toán học tương đương với 2πf. Vậy “ω” biểu diễn tần số cơ bản, “3ω ” biểu diễn hài bậc 3, “5ω” biểu diễn hài bậc 5, và cứ thế: (Hình 10.64)

Trong nỗ lực giảm nhẹ các dòng điện bội ba cộng dồn này, người ta có thể bị cám dỗ bỏ hẳn dây trung tính. Nếu không có dây trung tính để các dòng điện bội ba có thể chạy cùng nhau, thì chúng sẽ không chạy, đúng không? Đáng tiếc là làm vậy chỉ gây ra một vấn đề khác: điểm giữa (center-point) “Y” của load sẽ không còn ở cùng điện thế với điểm giữa của nguồn, nghĩa là mỗi pha của load sẽ nhận một điện áp khác với điện áp do nguồn tạo ra. Ta sẽ chạy lại (re-run) mô phỏng SPICE vừa rồi mà không có resistor R<sub>neutral</sub> 1 Ω và xem điều gì xảy ra:

**Phân tích Fourier dòng điện dây: Phân tích Fourier điện áp giữa hai điểm giữa (center-points) “Y”: Phân tích Fourier điện áp pha của load:** Quả thật những điều kỳ lạ đang xảy ra. Trước hết, ta thấy các dòng điện hài bội ba (bậc 3 và 9) gần như biến mất trong các dây nối load với nguồn. Các dòng điện hài bậc 5 và 7 có mặt ở mức bình thường của chúng (khoảng 50 mA), nhưng các dòng điện hài bậc 3 và 9

```
Y-Y source/load (no neutral) with harmonics
*
* phase1 voltage source and r (120 v /_ 0 deg)
vsource1 1 0 sin(0 120 60 0 0)
rsource1 1 2 1
*
* phase2 voltage source and r (120 v /_ 120 deg)
vsource2 3 0 sin(0 120 60 5.55555m 0)
rsource2 3 4 1
*
* phase3 voltage source and r (120 v /_ 240 deg)
vsource3 5 0 sin(0 120 60 11.1111m 0)
rsource3 5 6 1
*
* line resistances
rline1 2 8 1
rline2 4 9 1
rline3 6 10 1
*
* phase 1 of load
rload1 8 7 1k
i3har1 8 7 sin(0 50m 180 0 0)
i5har1 8 7 sin(0 50m 300 0 0)
i7har1 8 7 sin(0 50m 420 0 0)
i9har1 8 7 sin(0 50m 540 0 0)
*
* phase 2 of load
rload2 9 7 1k
i3har2 9 7 sin(0 50m 180 5.55555m 0)
i5har2 9 7 sin(0 50m 300 5.55555m 0)
i7har2 9 7 sin(0 50m 420 5.55555m 0)
i9har2 9 7 sin(0 50m 540 5.55555m 0)
*
* phase 3 of load
rload3 10 7 1k
i3har3 10 7 sin(0 50m 180 11.1111m 0)
i5har3 10 7 sin(0 50m 300 11.1111m 0)
i7har3 10 7 sin(0 50m 420 11.1111m 0)
i9har3 10 7 sin(0 50m 540 11.1111m 0)
*
* analysis stuff
.options itl5=0
.tran 0.5m 100m 12m 1u
.plot tran v(2,8)
.four 60 v(2,8)
.plot tran v(0,7)
.four 60 v(0,7)
.plot tran v(8,7)
.four 60 v(8,7)
.end
```

![](images/p348_1.png)

Hình 10.64: Nguồn/load bội ba “Y-Y”: các dòng điện hài cộng lại trong conductor trung tính.

```
Fourier components of transient response v(2,8)
dc component =   5.423E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000     0.000       0.000
2      1.200E+02   2.388E-10     0.000000   158.016     158.016
3      1.800E+02   3.136E-07     0.000003   -90.009     -90.009
4      2.400E+02   5.963E-11     0.000000  -111.510    -111.510
5      3.000E+02   4.990E-02     0.416665     0.000       0.000
6      3.600E+02   8.606E-11     0.000000  -124.565    -124.565
7      4.200E+02   4.990E-02     0.416668     0.000       0.000
8      4.800E+02   8.126E-11     0.000000  -159.638    -159.638
9      5.400E+02   9.406E-07     0.000008   -90.005     -90.005
total harmonic distortion =     58.925539  percent

Fourier components of transient response v(0,7)
dc component =   6.093E-08
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.453E-04     1.000000    60.018       0.000
2      1.200E+02   6.263E-08     0.000431    91.206      31.188
3      1.800E+02   5.000E+01  344147.7879  -180.000    -240.018
4      2.400E+02   4.210E-07     0.002898   -21.103     -81.121
5      3.000E+02   3.023E-04     2.080596   119.981      59.963
6      3.600E+02   1.138E-07     0.000783    15.882     -44.136
7      4.200E+02   4.234E-04     2.913955    59.993      -0.025
8      4.800E+02   2.001E-07     0.001378    35.584     -24.434
9      5.400E+02   5.000E+01  344147.4728  -179.999    -240.017
total harmonic distortion =  ************  percent
Fourier components of transient response v(8,7)
dc component =   6.070E-08
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E+02     1.000000     0.000       0.000
2      1.200E+02   6.231E-08     0.000000    90.473      90.473
3      1.800E+02   5.000E+01     0.417500  -180.000    -180.000
4      2.400E+02   4.278E-07     0.000000   -19.747     -19.747
5      3.000E+02   9.995E-02     0.000835   179.850     179.850
6      3.600E+02   1.023E-07     0.000000    13.485      13.485
7      4.200E+02   9.959E-02     0.000832   179.790     179.789
8      4.800E+02   1.991E-07     0.000000    35.462      35.462
9      5.400E+02   5.000E+01     0.417499  -179.999    -179.999
total harmonic distortion =     59.043467  percent
```

có độ lớn không đáng kể. Thứ hai, ta thấy có điện áp hài đáng kể giữa hai điểm giữa (center-points) “Y”, giữa hai điểm mà conductor trung tính từng nối. Theo SPICE, có 50 volt của cả tần số hài bậc 3 lẫn bậc 9 giữa hai điểm này, điều chắc chắn không bình thường trong một hệ thống Y cân bằng, tuyến tính (không có hài). Cuối cùng, điện áp đo trên một pha của load (giữa node 8 và 7 trong phân tích SPICE) cũng tương tự cho thấy các điện áp hài bội ba mạnh, mỗi điện áp 50 volt.

Hình 10.65 là một bản tóm tắt bằng đồ hoạ các hiệu ứng nói trên.

![](images/p349_1.png)

Hình 10.65: Hệ thống “Y-Y” ba dây (Three-wire) (không có trung tính): điện áp bội ba xuất hiện giữa các tâm “Y”. Điện áp bội ba xuất hiện trên các pha của load. Dòng điện không bội ba (Non-triplen) xuất hiện trong các conductor dây.

Tóm lại, bỏ conductor trung tính dẫn tới một điểm giữa (center-point) “nóng” trên “Y” của load, và cũng dẫn tới các điện áp pha của load có hài với độ lớn bằng nhau, đều gồm các tần số bội ba. Trong mô phỏng trước, nơi ta có một hệ thống đấu Y (Y-connected) 4 dây (4-wire), hiệu ứng không mong muốn từ hài là *dòng điện* trung tính quá mức, nhưng ít nhất mỗi pha của load nhận được điện áp gần như không có hài.

Vì bỏ dây trung tính có vẻ không giải quyết được các vấn đề do hài gây ra, có lẽ chuyển sang cấu hình ∆ sẽ được. Hãy thử một nguồn ∆ thay vì Y, giữ load ở cấu hình Y hiện tại, và xem điều gì xảy ra. Các thông số được đo sẽ là dòng điện dây (điện áp trên R<sub>line</sub>, node 0 và 8), điện áp pha của load (node 8 và 7), và dòng điện pha của nguồn (điện áp trên R<sub>source</sub>, node 1 và 2). (Hình 10.66)

![](images/p350_1.png)

Hình 10.66: Nguồn/load Delta-Y có hài

*Lưu ý: đoạn sau dành cho những độc giả tò mò theo dõi mọi chi tiết trong các netlist SPICE của tôi. Nếu bạn chỉ muốn biết điều gì xảy ra trong mạch, hãy bỏ qua đoạn này!* Khi mô phỏng các mạch có nguồn AC khác tần số và khác pha, cách duy nhất để làm trong SPICE là thiết lập các nguồn với một *delay time* (thời gian trễ) hay *phase offset* (độ lệch pha) được chỉ định bằng giây. Do đó, nguồn 0<sup>o</sup> có năm con số chỉ định này: “(0 207.846 60 0 0)”, nghĩa là độ lệch DC (DC offset) 0 volt, biên độ đỉnh 207.846 volt (120 nhân căn bậc hai của ba, để bảo đảm điện áp pha của load vẫn mỗi pha 120 volt), 60 Hz, thời gian trễ 0, và hệ số tắt dần 0. Nguồn lệch pha (phase-shifted) 120<sup>o</sup> có các con số này: “(0 207.846 60 5.55555m 0)”, giống hệt nguồn thứ nhất trừ hệ số thời gian trễ 5.55555 mili giây, tức 1/3 trọn chu kỳ 16.6667 mili giây của một dạng sóng 60 Hz. Nguồn 240<sup>o</sup> phải được làm trễ (time-delayed) gấp đôi lượng đó, tương đương với tỷ lệ 240/360 của 16.6667 mili giây, tức 11.1111 mili giây. Đó là cho nguồn đấu ∆ (∆-connected). Còn load đấu Y (Y-connected) cần một bộ con số thời gian trễ (time-delay) khác cho các nguồn dòng điện hài của nó, vì điện áp pha trong một load Y không cùng pha với điện áp pha của một nguồn ∆. Nếu các điện áp nguồn ∆ V<sub>AC</sub>, V<sub>BA</sub> và V<sub>CB</sub> lần lượt được tham chiếu ở 0<sup>o</sup>, 120<sup>o</sup> và 240<sup>o</sup>, thì các điện áp load “Y” V<sub>A</sub>, V<sub>B</sub> và V<sub>C</sub> sẽ lần lượt có góc pha -30<sup>o</sup>, 90<sup>o</sup> và 210<sup>o</sup>. Đây là một tính chất nội tại của mọi mạch ∆-Y chứ không phải một điểm “khó chiều” của SPICE. Do đó, khi chỉ định thời gian trễ cho các nguồn hài, tôi phải đặt chúng ở 15.2777 mili giây (-30<sup>o</sup>, hay +330<sup>o</sup>), 4.16666 mili giây (90<sup>o</sup>) và 9.72222 mili giây (210<sup>o</sup>). Một lưu ý cuối: khi làm trễ các nguồn AC trong SPICE, chúng không “bật” cho tới khi hết thời gian trễ, nghĩa là mọi

```
Delta-Y source/load with harmonics
*
* phase1 voltage source and r (120 v /_ 0 deg)
vsource1 1 0 sin(0 207.846 60 0 0)
rsource1 1 2 1
*
* phase2 voltage source and r (120 v /_ 120 deg)
vsource2 3 2 sin(0 207.846 60 5.55555m 0)
rsource2 3 4 1
*
* phase3 voltage source and r (120 v /_ 240 deg)
vsource3 5 4 sin(0 207.846 60 11.1111m 0)
rsource3 5 0 1
*
* line resistances
rline1 0 8 1
rline2 2 9 1
rline3 4 10 1
*
* phase 1 of load
rload1 8 7 1k
i3har1 8 7 sin(0 50m 180 9.72222m 0)
i5har1 8 7 sin(0 50m 300 9.72222m 0)
i7har1 8 7 sin(0 50m 420 9.72222m 0)
i9har1 8 7 sin(0 50m 540 9.72222m 0)
*
* phase 2 of load
rload2 9 7 1k
i3har2 9 7 sin(0 50m 180 15.2777m 0)
i5har2 9 7 sin(0 50m 300 15.2777m 0)
i7har2 9 7 sin(0 50m 420 15.2777m 0)
i9har2 9 7 sin(0 50m 540 15.2777m 0)
*
* phase 3 of load
rload3 10 7 1k
i3har3 10 7 sin(0 50m 180 4.16666m 0)
i5har3 10 7 sin(0 50m 300 4.16666m 0)
i7har3 10 7 sin(0 50m 420 4.16666m 0)
i9har3 10 7 sin(0 50m 540 4.16666m 0)
*
* analysis stuff
.options itl5=0
.tran 0.5m 100m 16m 1u
.plot tran v(0,8) v(8,7) v(1,2)
.four 60 v(0,8) v(8,7) v(1,2)
.end
```

phân tích toán học tới thời điểm đó sẽ bị sai. Do đó, tôi đặt dòng phân tích quá độ `.tran` để hoãn phân tích tới 16 mili giây sau khi bắt đầu, cho mọi nguồn trong netlist thời gian để hoạt động trước khi có bất kỳ phân tích nào diễn ra.

Kết quả của phân tích này gần như đáng thất vọng như lần trước. (Hình 10.67) Dòng điện dây không đổi (thành phần hài đáng kể duy nhất là hài bậc 5 và 7), và điện áp pha của load cũng không đổi, với trọn 50 volt tần số hài bội ba (bậc 3 và 9) trên mỗi linh kiện load. Dòng điện pha của nguồn là một phần của dòng điện dây, điều chẳng có gì ngạc nhiên. Cả hài bậc 5 lẫn 7 đều có mặt ở đó, với các hài bội ba không đáng kể:

**Phân tích Fourier dòng điện dây:**

```
Fourier components of transient response v(0,8)
dc component =  -6.850E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E-01     1.000000   150.000       0.000
2      1.200E+02   2.491E-11     0.000000   159.723       9.722
3      1.800E+02   1.506E-06     0.000013     0.005    -149.996
4      2.400E+02   2.033E-11     0.000000    52.772     -97.228
5      3.000E+02   4.994E-02     0.416682    30.002    -119.998
6      3.600E+02   1.234E-11     0.000000    57.802     -92.198
7      4.200E+02   4.993E-02     0.416644   -29.998    -179.998
8      4.800E+02   8.024E-11     0.000000  -174.200    -324.200
9      5.400E+02   4.518E-06     0.000038  -179.995    -329.995
total harmonic distortion =     58.925038  percent
```

**Phân tích Fourier điện áp pha của load:**

```
Fourier components of transient response v(8,7)
dc component =   1.259E-08
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.198E+02     1.000000   150.000       0.000
2      1.200E+02   1.941E-07     0.000000    49.693    -100.307
3      1.800E+02   5.000E+01     0.417222   -89.998    -239.998
4      2.400E+02   1.519E-07     0.000000    66.397     -83.603
5      3.000E+02   6.466E-02     0.000540  -151.112    -301.112
6      3.600E+02   2.433E-07     0.000000    68.162     -81.838
7      4.200E+02   6.931E-02     0.000578   148.548      -1.453
8      4.800E+02   2.398E-07     0.000000  -174.897    -324.897
9      5.400E+02   5.000E+01     0.417221    90.006     -59.995
total harmonic distortion =     59.004109  percent
```

**Phân tích Fourier dòng điện pha của nguồn:** Thực sự, ưu điểm duy nhất của cấu hình ∆-Y xét về mặt hài là không còn điểm giữa (center-point) tại load gây nguy cơ điện giật. Ngoài ra, các linh kiện

```
Fourier components of transient response v(1,2)
dc component =   3.564E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   6.906E-02     1.000000    -0.181       0.000
2      1.200E+02   1.525E-11     0.000000  -156.674    -156.493
3      1.800E+02   1.422E-06     0.000021  -179.996    -179.815
4      2.400E+02   2.949E-11     0.000000  -110.570    -110.390
5      3.000E+02   2.883E-02     0.417440  -179.996    -179.815
6      3.600E+02   2.324E-11     0.000000   -91.926     -91.745
7      4.200E+02   2.883E-02     0.417398  -179.994    -179.813
8      4.800E+02   4.140E-11     0.000000   -39.875     -39.694
9      5.400E+02   4.267E-06     0.000062     0.006       0.186
total harmonic distortion =     59.031969  percent
```

![](images/p353_1.png)

Hình 10.67: Nguồn/load “∆-Y”: điện áp bội ba xuất hiện trên các pha của load. Dòng điện không bội ba (Non-triplen) xuất hiện trong các conductor dây và trong các cuộn pha của nguồn.

load nhận cùng điện áp giàu hài (harmonically-rich) và các dây chịu cùng dòng điện như trong một hệ thống Y ba dây (three-wire).

Nếu ta cấu hình lại hệ thống thành dạng ∆-∆, (Hình 10.68) điều đó hẳn sẽ bảo đảm mỗi linh kiện load nhận điện áp không có hài (non-harmonic), vì mỗi pha của load sẽ được nối trực tiếp song song với mỗi pha của nguồn. Việc hoàn toàn không có dây trung tính hay “điểm giữa” nào trong một hệ thống ∆-∆ ngăn các điện áp kỳ lạ hay dòng điện cộng dồn xảy ra. Có vẻ đây là giải pháp lý tưởng. Hãy mô phỏng và quan sát, phân tích dòng điện dây, điện áp pha của load và dòng điện pha của nguồn. Xem listing SPICE: “Delta-Delta source/load with harmonics”, “Fourier analysis: Fourier components of transient response v(0,6)”, và “Fourier components of transient response v(2,1)”.

![](images/p354_1.png)

Hình 10.68: Nguồn/load Delta-Delta có hài.

**Phân tích Fourier dòng điện dây: Phân tích Fourier điện áp pha của load: Phân tích Fourier dòng điện pha của nguồn:** Như đã dự đoán trước đó, điện áp pha của load gần như là một sóng sin (sine-wave) thuần, với thành phần hài không đáng kể, nhờ kết nối trực tiếp với các pha của nguồn trong hệ thống ∆-∆. Nhưng điều gì đã xảy ra với các hài bội ba? Các tần số hài bậc 3 và 9 không xuất hiện với lượng đáng kể nào trong dòng điện dây, trong điện áp pha của load, cũng như trong dòng điện pha của nguồn! Ta biết các dòng điện bội ba có tồn tại, vì các nguồn dòng điện hài bậc 3 và 9 được cố ý đặt trong các pha của load, nhưng các dòng điện đó đã đi đâu?

Hãy nhớ rằng các hài bội ba của các tần số cơ bản lệch pha (phase-shifted) 120<sup>o</sup> cùng pha với nhau. Hãy để ý chiều mà các mũi tên của nguồn dòng điện trong các pha của load đang chỉ, và nghĩ xem điều gì sẽ xảy ra nếu các nguồn hài bậc 3 và 9 là nguồn DC. Thứ ta có sẽ là dòng điện *tuần hoàn trong vòng tạo bởi các pha đấu ∆ (∆-connected)*. Đây là nơi các dòng điện hài bội ba đã đi: chúng

```
Delta-Delta source/load with harmonics
*
* phase1 voltage source and r (120 v /_ 0 deg)
vsource1 1 0 sin(0 120 60 0 0)
rsource1 1 2 1
*
* phase2 voltage source and r (120 v /_ 120 deg)
vsource2 3 2 sin(0 120 60 5.55555m 0)
rsource2 3 4 1
*
* phase3 voltage source and r (120 v /_ 240 deg)
vsource3 5 4 sin(0 120 60 11.1111m 0)
rsource3 5 0 1
*
* line resistances
rline1 0 6 1
rline2 2 7 1
rline3 4 8 1
*
* phase 1 of load
rload1 7 6 1k
i3har1 7 6 sin(0 50m 180 0 0)
i5har1 7 6 sin(0 50m 300 0 0)
i7har1 7 6 sin(0 50m 420 0 0)
i9har1 7 6 sin(0 50m 540 0 0)
*
* phase 2 of load
rload2 8 7 1k
i3har2 8 7 sin(0 50m 180 5.55555m 0)
i5har2 8 7 sin(0 50m 300 5.55555m 0)
i7har2 8 7 sin(0 50m 420 5.55555m 0)
i9har2 8 7 sin(0 50m 540 5.55555m 0)
*
* phase 3 of load
rload3 6 8 1k
i3har3 6 8 sin(0 50m 180 11.1111m 0)
i5har3 6 8 sin(0 50m 300 11.1111m 0)
i7har3 6 8 sin(0 50m 420 11.1111m 0)
i9har3 6 8 sin(0 50m 540 11.1111m 0)
*
* analysis stuff
.options itl5=0
.tran 0.5m 100m 16m 1u
.plot tran v(0,6) v(7,6) v(2,1) i(3har1)
.four 60 v(0,6) v(7,6) v(2,1)
.end
Fourier components of transient response v(0,6)
dc component =  -6.007E-11
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   2.070E-01     1.000000   150.000       0.000
2      1.200E+02   5.480E-11     0.000000   156.666       6.666
3      1.800E+02   6.257E-07     0.000003    89.990     -60.010
4      2.400E+02   4.911E-11     0.000000     8.187    -141.813
5      3.000E+02   8.626E-02     0.416664  -149.999    -300.000
6      3.600E+02   1.089E-10     0.000000   -31.997    -181.997
7      4.200E+02   8.626E-02     0.416669   150.001       0.001
8      4.800E+02   1.578E-10     0.000000   -63.940    -213.940
9      5.400E+02   1.877E-06     0.000009    89.987     -60.013
total harmonic distortion =     58.925538  percent

Fourier components of transient response v(7,6)
dc component =  -5.680E-10
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.195E+02     1.000000     0.000       0.000
2      1.200E+02   1.039E-09     0.000000   144.749     144.749
3      1.800E+02   1.251E-06     0.000000    89.974      89.974
4      2.400E+02   4.215E-10     0.000000    36.127      36.127
5      3.000E+02   1.992E-01     0.001667  -180.000    -180.000
6      3.600E+02   2.499E-09     0.000000    -4.760      -4.760
7      4.200E+02   1.992E-01     0.001667  -180.000    -180.000
8      4.800E+02   2.951E-09     0.000000  -151.385    -151.385
9      5.400E+02   3.752E-06     0.000000    89.905      89.905
total harmonic distortion =      0.235702  percent

Fourier components of transient response v(2,1)
dc component =  -1.923E-12
harmonic  frequency  Fourier    normalized    phase    normalized
no         (hz)     component    component    (deg)    phase (deg)
1      6.000E+01   1.194E-01     1.000000   179.940       0.000
2      1.200E+02   2.569E-11     0.000000   133.491     -46.449
3      1.800E+02   3.129E-07     0.000003    89.985     -89.955
4      2.400E+02   2.657E-11     0.000000    23.368    -156.571
5      3.000E+02   4.980E-02     0.416918  -180.000    -359.939
6      3.600E+02   4.595E-11     0.000000   -22.475    -202.415
7      4.200E+02   4.980E-02     0.416921  -180.000    -359.939
8      4.800E+02   7.385E-11     0.000000   -63.759    -243.699
9      5.400E+02   9.385E-07     0.000008    89.991     -89.949
total harmonic distortion =     58.961298  percent
```

ở lại trong ∆ của load, không bao giờ tới các conductor dây hay các cuộn dây của nguồn. Các kết quả này có thể được tóm tắt bằng đồ hoạ như ở Hình 10.69.

![](images/p357_1.png)

Hình 10.69: Nguồn/load ∆-∆: các pha của load nhận điện áp sóng sin không méo. Các dòng điện bội ba bị giới hạn tuần hoàn trong các pha của load. Dòng điện không bội ba (Non-triplen) xuất hiện trong các conductor dây và trong các cuộn pha của nguồn.

Đây là một lợi ích lớn của cấu hình hệ thống ∆-∆: các dòng điện hài bội ba vẫn bị giới hạn trong bất kỳ bộ linh kiện nào tạo ra chúng, và không “lan” sang các phần khác của hệ thống.

- **ÔN TẬP:**
- Linh kiện *nonlinear* (phi tuyến) là những linh kiện hút dạng sóng dòng điện không sin (non-sinusoidal) (không phải sóng sin (non-sine-wave)) khi được cấp bởi một điện áp dạng sin (sóng sin (sine-wave)). Vì bất kỳ sự méo nào của một sóng sin (sine-wave) vốn thuần đều tạo ra các tần số hài, ta có thể nói linh kiện phi tuyến sinh ra dòng điện hài.
- Khi méo sóng sin (sine-wave) đối xứng ở trên và dưới đường tâm trung bình của dạng sóng, các hài duy nhất có mặt sẽ là hài *bậc lẻ (odd-numbered)*, không phải bậc chẵn (even-numbered).
- Hài bậc 3 và các bội số nguyên của nó (bậc 6, 9, 12, 15) được biết là hài *triplen* (bội ba). Chúng cùng pha với nhau, mặc dù các dạng sóng cơ bản tương ứng của chúng lệch pha 120<sup>o</sup> với nhau.
- Trong một hệ thống Y-Y 4 dây (4-wire), các dòng điện hài bội ba cộng lại trong conductor trung tính.
- Các dòng điện hài bội ba trong một bộ linh kiện đấu ∆ (∆-connected) tuần hoàn trong vòng tạo bởi ∆.

## 10.8 Thứ tự pha của hài

Ở mục trước, ta đã thấy hài bậc 3 và mọi bội số nguyên của nó (gọi chung là hài *triplen* (bội ba)) do các dạng sóng cơ bản lệch pha (phase-shifted) 120<sup>o</sup> sinh ra thực ra cùng pha với nhau. Trong một hệ thống power ba pha (three-phase) 60 Hz, nơi các pha **A**, **B** và **C** lệch nhau 120<sup>o</sup>, các bội số hài bậc ba (third-harmonic) của các tần số đó (180 Hz) hoàn toàn cùng pha với nhau. Điều này có thể được hình dung bằng đồ hoạ, (Hình 10.70) và/hoặc bằng toán học:

![](images/p358_1.png)

Hình 10.70: Các dòng điện hài của pha A, B, C đều trùng nhau, tức là không có chiều quay.

![](images/p358_2.png)

Nếu mở rộng bảng toán học để bao gồm các hài bậc lẻ (odd-numbered) cao hơn, ta sẽ để ý thấy một quy luật thú vị hình thành về chiều quay hay thứ tự của các tần số hài:

![](images/p359_1.png)

Các hài như hài bậc 7, “quay” cùng thứ tự với tần số cơ bản, được gọi là *positive sequence* (thứ tự thuận). Các hài như hài bậc 5, “quay” theo thứ tự ngược với tần số cơ bản, được gọi là *negative sequence* (thứ tự nghịch). Các hài bội ba (bậc 3 và 9 cho trong bảng này) hoàn toàn không “quay” vì chúng cùng pha với nhau, được gọi là *zero sequence* (thứ tự không).

Quy luật thuận-không-nghịch-thuận (positive-zero-negative-positive) này tiếp tục mãi cho mọi hài bậc lẻ (odd-numbered), có thể biểu diễn trong một bảng như thế này:

![](images/p359_2.png)

Thứ tự đặc biệt quan trọng khi ta làm việc với motor AC, vì chuyển động quay cơ học của rotor phụ thuộc vào mô-men xoắn do “chiều quay” tuần tự của power 3 pha (3-phase) đặt vào tạo ra. Các tần số thứ tự thuận (Positive-sequence) tác động đẩy rotor theo đúng chiều, còn các tần số thứ tự nghịch (negative-sequence) thực ra tác động *ngược* chiều quay của rotor. Các tần số thứ tự không (Zero-sequence) không góp phần vào cũng không làm giảm mô-men xoắn của rotor. Thừa hài thứ tự nghịch (negative-sequence) (bậc 5, 11, 17, và/hoặc 23) trong power cấp cho một motor AC ba pha (three-phase) sẽ dẫn tới suy giảm hiệu năng và có thể quá nhiệt. Vì các hài bậc cao (higher-order) có xu hướng bị suy giảm nhiều hơn bởi điện cảm hệ thống và tổn hao lõi từ, và nói chung vốn đã phát sinh với biên độ nhỏ hơn, hài chính cần quan tâm là hài bậc 5, tức 300 Hz trong hệ thống power 60 Hz và 250 Hz trong hệ thống power 50 Hz.

## 10.9 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Ed Beroset** (6 tháng 5 năm 2002): Gợi ý những cách tốt hơn để minh hoạ ý nghĩa của tiền tố “poly-”.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
