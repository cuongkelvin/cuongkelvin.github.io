# Chương 2: OHM’s LAW

*”Một microampere chạy qua một ohm gây ra sụt thế một microvolt.”* **Georg Simon Ohm**

## 2.1 Điện áp, dòng điện và điện trở liên hệ với nhau thế nào

Mạch điện được hình thành khi một đường dẫn điện được tạo ra để cho phép electron tự do di chuyển liên tục. Chuyển động liên tục này của electron tự do qua các conductor của mạch được gọi là *dòng điện* (current), và nó thường được mô tả bằng từ ”dòng chảy,” giống như dòng chất lỏng chảy qua một ống rỗng.

Lực thúc đẩy electron ”chảy” trong mạch được gọi là *điện áp* (voltage). Điện áp là một thước đo cụ thể của thế năng, luôn mang tính tương đối giữa hai điểm. Khi nói một lượng điện áp nhất định có mặt trong mạch, ta đang nói tới phép đo xem có bao nhiêu *thế* năng tồn tại để di chuyển electron từ một điểm cụ thể trong mạch tới một điểm cụ thể khác. Không có tham chiếu tới *hai* điểm cụ thể, thuật ngữ ”điện áp” không có ý nghĩa.

Electron tự do có xu hướng di chuyển qua conductor với một mức độ ma sát nào đó, hay sự cản trở chuyển động. Sự cản trở chuyển động này được gọi chính xác hơn là *điện trở* (resistance). Lượng dòng điện trong mạch phụ thuộc vào lượng điện áp có sẵn để thúc đẩy electron, và cả lượng điện trở trong mạch cản trở dòng electron. Giống như điện áp, điện trở là một đại lượng tương đối giữa hai điểm. Vì lý do này, các đại lượng điện áp và điện trở thường được nói là ”giữa” hay ”trên” hai điểm trong mạch.

Để có thể đưa ra những phát biểu có ý nghĩa về các đại lượng này trong mạch, ta cần mô tả được độ lớn của chúng giống như cách ta định lượng khối lượng, nhiệt độ, thể tích, chiều dài hay bất kỳ loại đại lượng vật lý nào khác. Với khối lượng, ta có thể dùng đơn vị ”kilogram” hay ”gram.” Với nhiệt độ, ta có thể dùng độ Fahrenheit hay độ Celsius. Đây là các đơn vị đo chuẩn cho dòng điện, điện áp và điện trở:

![](images/p046_1.png)

”Ký hiệu” cho mỗi đại lượng là chữ cái chuẩn dùng để biểu diễn đại lượng đó trong một phương trình đại số. Các chữ cái chuẩn hoá như vậy phổ biến trong các ngành vật lý và kỹ thuật, và được công nhận quốc tế. ”Ký hiệu viết tắt đơn vị” cho mỗi đại lượng là ký hiệu chữ cái dùng làm cách viết tắt cho đơn vị đo riêng của nó. Và đúng vậy, ký hiệu ”móng ngựa” trông kỳ lạ (strange-looking) đó là chữ cái Hy Lạp viết hoa Ω, chỉ là một ký tự trong một bảng chữ cái *nước ngoài* (xin lỗi các độc giả Hy Lạp nếu có).

Mỗi đơn vị đo được đặt theo tên một nhà thực nghiệm nổi tiếng về điện: *amp* theo tên người Pháp Andre M. Ampere, *volt* theo tên người Ý Alessandro Volta, và *ohm* theo tên người Đức Georg Simon Ohm.

Ký hiệu toán học cho mỗi đại lượng cũng có ý nghĩa. ”R” cho điện trở (resistance) và ”V” cho điện áp (voltage) đều tự giải thích được (self-explanatory), trong khi ”I” cho dòng điện có vẻ hơi lạ. ”I” được cho là nhằm biểu thị ”Intensity” (cường độ của dòng electron), còn ký hiệu kia của điện áp, ”E,” là viết tắt của ”Electromotive force” (sức điện động). Theo những gì tôi tìm hiểu được, có vẻ vẫn còn tranh cãi về ý nghĩa của ”I.” Phần lớn trường hợp, các ký hiệu ”E” và ”V” có thể thay thế cho nhau, mặc dù một số sách dành ”E” để biểu thị điện áp trên một nguồn (như pin hay máy phát điện) và ”V” để biểu thị điện áp trên mọi thứ khác.

Tất cả các ký hiệu này được viết bằng chữ hoa, trừ những trường hợp một đại lượng (đặc biệt là điện áp hoặc dòng điện) được mô tả trong một khoảng thời gian ngắn (gọi là giá trị ”tức thời”). Ví dụ, điện áp của một pin, ổn định trong một khoảng thời gian dài, sẽ được ký hiệu bằng chữ hoa ”E,” trong khi đỉnh điện áp của một tia sét ngay tại khoảnh khắc nó đánh vào đường dây điện rất có thể sẽ được ký hiệu bằng chữ thường (lower-case) ”e” (hoặc chữ thường (lower-case) ”v”) để chỉ giá trị đó là tại một thời điểm duy nhất. Quy ước chữ thường (lower-case) này cũng đúng với dòng điện, chữ thường (lower-case) ”i” biểu thị dòng điện tại một thời điểm nào đó. Tuy nhiên, phần lớn các phép đo dòng điện một chiều (direct-current, DC), vì ổn định theo thời gian, sẽ được ký hiệu bằng chữ hoa.

Một đơn vị nền tảng trong đo lường điện, thường được dạy ở phần đầu các khoá học điện tử nhưng ít được dùng về sau, là đơn vị *coulomb*, một thước đo điện tích tỷ lệ với số electron ở trạng thái mất cân bằng. Một coulomb điện tích bằng 6,250,000,000,000,000,000 electron. Ký hiệu cho lượng điện tích là chữ hoa ”Q,” với đơn vị coulomb viết tắt bằng chữ hoa ”C.” Tình cờ là đơn vị của dòng electron, amp, bằng 1 coulomb electron đi qua một điểm cho trước trong mạch trong 1 giây. Theo cách diễn đạt này, dòng điện là *tốc độ chuyển động của điện tích* qua một conductor.

Như đã nói, điện áp là thước đo *thế năng trên một đơn vị điện tích* có sẵn để thúc đẩy electron từ điểm này sang điểm khác. Trước khi có thể định nghĩa chính xác ”volt” là gì, ta phải hiểu cách đo đại lượng mà ta gọi là ”thế năng” này. Đơn vị hệ mét chung cho năng lượng thuộc mọi loại là *joule*, bằng lượng công do một lực 1 newton thực hiện qua một chuyển động 1 mét (cùng hướng). Theo đơn vị Anh, giá trị này hơi nhỏ hơn một lực 3/4 pound tác dụng qua quãng đường 1 foot. Nói theo cách thông thường, cần khoảng 1 joule năng lượng để nâng một vật nặng 3/4 pound lên cao 1 foot khỏi mặt đất, hoặc để kéo một vật đi quãng đường 1 foot bằng một lực kéo song song 3/4 pound. Được định nghĩa theo các thuật ngữ khoa học này, 1 volt bằng 1 joule thế năng điện trên (chia cho) 1 coulomb điện tích. Do đó, một pin 9 volt giải phóng 9 joule năng lượng cho mỗi coulomb electron di chuyển qua mạch.

Các đơn vị và ký hiệu này cho các đại lượng điện sẽ trở nên rất quan trọng khi ta bắt đầu tìm hiểu mối quan hệ giữa chúng trong mạch. Mối quan hệ đầu tiên, và có lẽ quan trọng nhất, giữa dòng điện, điện áp và điện trở được gọi là Ohm’s Law, do Georg Simon Ohm phát hiện và công bố trong bài báo năm 1827 của ông, *The Galvanic Circuit Investigated Mathematically*. Phát hiện chính của Ohm là lượng dòng điện qua một conductor kim loại trong mạch tỷ lệ thuận với điện áp đặt trên nó, ở bất kỳ nhiệt độ cho trước nào. Ohm biểu diễn phát hiện của mình dưới dạng một phương trình đơn giản, mô tả cách điện áp, dòng điện và điện trở liên hệ với nhau:

![](images/p047_1.png)

Trong biểu thức đại số này, điện áp (E) bằng dòng điện (I) nhân với điện trở (R). Dùng các kỹ thuật đại số, ta có thể biến đổi phương trình này thành hai dạng khác, lần lượt giải theo I và theo R:

![](images/p047_2.png)

Hãy xem các phương trình này có thể giúp ta phân tích các mạch đơn giản như thế nào:

![](images/p048_1.png)

Trong mạch trên, chỉ có một nguồn điện áp (pin, ở bên trái) và chỉ có một nguồn điện trở cản dòng điện (đèn, ở bên phải). Điều này khiến việc áp dụng Ohm’s Law rất dễ dàng. Nếu ta biết giá trị của hai trong ba đại lượng (điện áp, dòng điện và điện trở) trong mạch này, ta có thể dùng Ohm’s Law để xác định đại lượng thứ ba.

Trong ví dụ đầu tiên này, ta sẽ tính lượng dòng điện (I) trong một mạch, khi biết giá trị điện áp (E) và điện trở (R):

![](images/p048_2.png)

Lượng dòng điện (I) trong mạch này là bao nhiêu?

![](images/p048_3.png)

Trong ví dụ thứ hai này, ta sẽ tính lượng điện trở (R) trong một mạch, khi biết giá trị điện áp (E) và dòng điện (I):

![](images/p049_1.png)

Đèn có điện trở (R) là bao nhiêu?

![](images/p049_2.png)

Trong ví dụ cuối, ta sẽ tính lượng điện áp do pin cung cấp, khi biết giá trị dòng điện (I) và điện trở (R):

![](images/p049_3.png)

Pin cung cấp điện áp là bao nhiêu?

![](images/p049_4.png)

Ohm’s Law là một công cụ rất đơn giản và hữu ích để phân tích mạch điện. Nó được dùng thường xuyên trong việc học về điện và điện tử đến mức người học nghiêm túc cần ghi nhớ nó. Với những ai chưa quen với đại số, có một mẹo để nhớ cách giải tìm một đại lượng bất kỳ khi biết hai đại lượng kia. Trước tiên, sắp xếp các chữ E, I và R thành một tam giác như thế này:

![](images/p050_1.png)

Nếu bạn biết E và I, và muốn xác định R, chỉ cần loại R khỏi hình và xem phần còn lại:

![](images/p050_2.png)

Nếu bạn biết E và R, và muốn xác định I, hãy loại I và xem phần còn lại:

![](images/p050_3.png)

Cuối cùng, nếu bạn biết I và R, và muốn xác định E, hãy loại E và xem phần còn lại:

![](images/p050_4.png)

Rồi bạn sẽ phải quen với đại số để học nghiêm túc về điện và điện tử, nhưng mẹo này có thể giúp những phép tính đầu tiên của bạn dễ nhớ hơn một chút. Nếu bạn đã quen với đại số, tất cả những gì bạn cần làm là ghi nhớ E=IR và suy ra hai công thức kia từ nó khi cần!

- **ÔN TẬP:**
- Điện áp đo bằng *volt*, ký hiệu bằng chữ ”E” hoặc ”V”.
- Dòng điện đo bằng *amp*, ký hiệu bằng chữ ”I”.
- Điện trở đo bằng *ohm*, ký hiệu bằng chữ ”R”.
- Ohm’s Law: E = IR ; I = E/R ; R = E/I

## 2.2 Một phép so sánh cho Ohm’s Law

Ohm’s Law cũng hợp lý về mặt trực giác nếu bạn áp dụng nó vào phép so sánh nước và ống (water-and-pipe). Nếu ta có một máy bơm nước tạo áp suất (điện áp) để đẩy nước đi quanh một ”mạch” (dòng điện) qua một chỗ thắt (điện trở), ta có thể mô hình hoá cách ba biến này liên hệ với nhau. Nếu sức cản dòng nước giữ nguyên và áp suất máy bơm tăng, lưu lượng cũng phải tăng.

![](images/p051_1.png)

Nếu áp suất giữ nguyên và sức cản tăng (khiến nước khó chảy hơn), thì lưu lượng phải giảm:

![](images/p051_2.png)

Nếu lưu lượng giữ nguyên trong khi sức cản dòng chảy giảm, áp suất cần thiết từ máy bơm tất yếu sẽ giảm:

![](images/p051_3.png)

Dù có vẻ lạ, mối quan hệ toán học thực sự giữa áp suất, lưu lượng và sức cản đối với chất lưu như nước thực ra phức tạp hơn so với electron. Nếu bạn học sâu hơn về vật lý, bạn sẽ tự khám phá ra điều này. May mắn cho người học điện tử, toán học của Ohm’s Law rất rõ ràng, dễ hiểu và đơn giản.

- **ÔN TẬP:**
- Khi điện trở không đổi, dòng điện thay đổi theo điện áp (điện áp tăng nghĩa là dòng điện tăng, và ngược lại).
- Khi điện áp không đổi, dòng điện và điện trở thay đổi ngược chiều nhau (dòng điện tăng nghĩa là điện trở giảm, và ngược lại).
- Khi dòng điện không đổi, điện áp thay đổi theo điện trở (điện trở tăng nghĩa là điện áp tăng).

## 2.3 Power trong mạch điện

Ngoài điện áp và dòng điện, còn một thước đo khác cho hoạt động của electron tự do trong mạch: *power* (công suất). Trước tiên, ta cần hiểu power chính xác là gì trước khi phân tích nó trong mạch.

Power là thước đo lượng công có thể thực hiện trong một khoảng thời gian cho trước. *Công* (work) thường được định nghĩa theo việc nâng một vật nặng chống lại lực hút của trọng lực. Vật càng nặng và/hoặc được nâng càng cao thì công thực hiện càng lớn. *Power* là thước đo một lượng công chuẩn được thực hiện nhanh đến mức nào.

Với ô tô Mỹ, power của động cơ được định mức bằng một đơn vị gọi là ”mã lực” (”horsepower”), ban đầu được đặt ra như một cách để các nhà sản xuất động cơ hơi nước định lượng khả năng làm việc của máy móc của họ theo nguồn power phổ biến nhất thời đó: ngựa. Một mã lực được định nghĩa theo đơn vị Anh là 550 ft-lbs công mỗi giây. Power của động cơ ô tô không cho biết nó có thể leo một ngọn đồi cao bao nhiêu hay kéo được bao nhiêu trọng lượng, nhưng nó sẽ cho biết nó có thể leo một ngọn đồi cụ thể hay kéo một trọng lượng cụ thể *nhanh* đến mức nào.

Power của một động cơ cơ khí là hàm của cả tốc độ động cơ lẫn mô-men xoắn mà nó cung cấp tại trục ra. Tốc độ trục ra của động cơ được đo bằng số vòng quay mỗi phút, hay RPM. Mô-men xoắn là lượng lực vặn xoắn do động cơ tạo ra, và nó thường được đo bằng pound-feet, hay lb-ft (đừng nhầm với foot-pounds hay ft-lbs, là đơn vị của công). Riêng tốc độ hay riêng mô-men xoắn đều không phải là thước đo power của động cơ.

Một động cơ máy kéo diesel 100 mã lực sẽ quay tương đối chậm, nhưng tạo ra mô-men xoắn rất lớn. Một động cơ xe máy 100 mã lực sẽ quay rất nhanh, nhưng tạo ra mô-men xoắn tương đối nhỏ. Cả hai đều tạo ra 100 mã lực, nhưng ở tốc độ khác nhau và mô-men xoắn khác nhau. Phương trình cho mã lực trục rất đơn giản:

![](images/p052_1.png)

Hãy để ý rằng chỉ có hai số hạng biến đổi ở vế phải (right-hand) của phương trình, S và T. Tất cả các số hạng khác ở vế đó là hằng số: 2, pi và 33,000 đều là hằng số (chúng không thay đổi giá trị). Mã lực chỉ thay đổi theo sự thay đổi của tốc độ và mô-men xoắn, không gì khác. Ta có thể viết lại (re-write) phương trình để thể hiện mối quan hệ này:

![](images/p053_1.png)

Vì đơn vị ”mã lực” không trùng khớp chính xác với tốc độ tính bằng vòng/phút nhân với mô-men xoắn tính bằng pound-feet, ta không thể nói mã lực *bằng* ST. Tuy nhiên, chúng *tỷ lệ* với nhau. Khi tích toán học ST thay đổi, giá trị mã lực sẽ thay đổi theo cùng tỷ lệ.

Trong mạch điện, power là hàm của cả điện áp lẫn dòng điện. Không có gì ngạc nhiên, mối quan hệ này giống đến kinh ngạc với công thức mã lực ”tỷ lệ” ở trên:

![](images/p053_2.png)

Tuy nhiên, trong trường hợp này, power (P) đúng bằng dòng điện (I) nhân với điện áp (E), chứ không chỉ tỷ lệ với IE. Khi dùng công thức này, đơn vị đo power là *watt*, viết tắt bằng chữ ”W.”

Cần hiểu rằng riêng điện áp hay riêng dòng điện đều không tạo thành power. Đúng hơn, power là sự kết hợp của cả điện áp *và* dòng điện trong mạch. Hãy nhớ rằng điện áp là công riêng (hay thế năng) trên một đơn vị điện tích, còn dòng điện là tốc độ các điện tích di chuyển qua một conductor. Điện áp (công riêng) tương tự như công thực hiện khi nâng một vật nặng chống lại lực hút của trọng lực. Dòng điện (tốc độ) tương tự như tốc độ nâng vật nặng đó. Kết hợp lại thành một tích (phép nhân), điện áp (công) và dòng điện (tốc độ) tạo thành power.

Giống như trường hợp động cơ máy kéo diesel và động cơ xe máy, một mạch có điện áp cao và dòng điện thấp có thể đang tiêu tán cùng lượng power như một mạch có điện áp thấp và dòng điện cao. Riêng lượng điện áp hay riêng lượng dòng điện đều không cho biết lượng power trong một mạch điện.

Trong một mạch hở, khi có điện áp giữa các cực của nguồn và dòng điện bằng không, power tiêu tán bằng *không*, bất kể điện áp đó lớn đến đâu. Vì P=IE và I=0, và mọi thứ nhân với không đều bằng không, power tiêu tán trong mọi mạch hở phải bằng không. Tương tự, nếu ta có một ngắn mạch tạo bởi một vòng dây siêu dẫn (điện trở tuyệt đối bằng không), ta có thể có trạng thái có dòng điện trong vòng với điện áp bằng không, và cũng sẽ không có power nào bị tiêu tán. Vì P=IE và E=0, và mọi thứ nhân với không đều bằng không, power tiêu tán trong một vòng siêu dẫn phải bằng không. (Ta sẽ tìm hiểu chủ đề siêu dẫn trong một chương sau.)

Dù ta đo power bằng đơn vị ”mã lực” hay đơn vị ”watt,” ta vẫn đang nói về cùng một thứ: lượng công có thể thực hiện trong một khoảng thời gian cho trước. Hai đơn vị này không bằng nhau về số, nhưng chúng biểu thị cùng một loại đại lượng. Thực tế, các nhà sản xuất ô tô châu Âu thường quảng cáo power động cơ của họ bằng kilowatt (kW), tức hàng nghìn watt, thay vì mã lực! Hai đơn vị power này liên hệ với nhau bằng một công thức quy đổi đơn giản:

![](images/p053_3.png)

Vậy, các động cơ diesel và xe máy 100 mã lực của ta cũng có thể được định mức là động cơ ”74570 watt”, hay đúng hơn, là động cơ ”74.57 kilowatt”. Trong các đặc tả kỹ thuật ở châu Âu, cách định mức này mới là thông lệ chứ không phải ngoại lệ.

- **ÔN TẬP:**
- Power là thước đo lượng công có thể thực hiện trong một khoảng thời gian cho trước.
- Power cơ học thường được đo (ở Mỹ) bằng ”mã lực”.
- Power điện hầu như luôn được đo bằng ”watt”, và có thể tính bằng công thức P = IE.
- Power điện là tích của cả điện áp *và* dòng điện, không phải riêng một trong hai.
- Mã lực và watt chỉ là hai đơn vị khác nhau để mô tả cùng một loại phép đo vật lý, với 1 mã lực bằng 745.7 watt.

## 2.4 Tính power điện

Ta đã thấy công thức xác định power trong một mạch điện: nhân điện áp tính bằng ”volt” với dòng điện tính bằng ”amp”, ta được kết quả tính bằng ”watt.” Hãy áp dụng điều này vào một ví dụ mạch:

![](images/p054_1.png)

Trong mạch trên, ta biết pin có điện áp 18 volt và đèn có điện trở 3 Ω. Dùng Ohm’s Law để xác định dòng điện, ta được:

![](images/p054_2.png)

Giờ khi đã biết dòng điện, ta có thể lấy giá trị đó nhân với điện áp để xác định power:

![](images/p054_3.png)

Đáp số: đèn đang tiêu tán (giải phóng) 108 watt power, rất có thể dưới dạng cả ánh sáng lẫn nhiệt.

Hãy thử lấy chính mạch đó và tăng điện áp pin để xem điều gì xảy ra. Trực giác sẽ cho ta biết dòng điện trong mạch sẽ tăng khi điện áp tăng và điện trở đèn giữ nguyên. Tương tự, power cũng sẽ tăng:

![](images/p055_1.png)

Giờ đây, điện áp pin là 36 volt thay vì 18 volt. Đèn vẫn tạo ra 3 Ω điện trở cản dòng electron. Dòng điện bây giờ là:

![](images/p055_2.png)

Điều này hợp lý: nếu I = E/R, và ta tăng gấp đôi E trong khi R giữ nguyên, dòng điện phải tăng gấp đôi. Đúng là như vậy: giờ ta có 12 amp dòng điện thay vì 6. Vậy còn power thì sao?

![](images/p055_3.png)

Hãy để ý rằng power đã tăng đúng như ta có thể dự đoán, nhưng nó tăng nhiều hơn khá nhiều so với dòng điện. Tại sao vậy? Vì power là hàm của điện áp nhân với dòng điện, và *cả* điện áp lẫn dòng điện đều tăng gấp đôi so với giá trị trước, power sẽ tăng theo hệ số 2 x 2, tức 4. Bạn có thể kiểm tra điều này bằng cách chia 432 watt cho 108 watt và thấy tỷ số giữa chúng đúng là 4.

Lại dùng đại số để biến đổi các công thức, ta có thể lấy công thức power ban đầu và sửa đổi nó cho những trường hợp ta không biết cả điện áp lẫn dòng điện:

Nếu ta chỉ biết điện áp (E) và điện trở (R):

![](images/p055_4.png)

Nếu ta chỉ biết dòng điện (I) và điện trở (R):

![](images/p056_1.png)

Một ghi chú lịch sử: chính James Prescott Joule, chứ không phải Georg Simon Ohm, là người đầu tiên phát hiện ra mối quan hệ toán học giữa power tiêu tán và dòng điện qua một điện trở. Phát hiện này, công bố năm 1841, có dạng của phương trình cuối (P = I<sup>2</sup>R), và được gọi đúng là Joule’s Law. Tuy nhiên, các phương trình power này thường được gắn với các phương trình Ohm’s Law liên hệ điện áp, dòng điện và điện trở (E=IR ; I=E/R ; và R=E/I) đến mức chúng thường được ghi công cho Ohm.

![](images/p056_2.png)

- **ÔN TẬP:**
- Power đo bằng *watt*, ký hiệu bằng chữ ”W”.
- Joule’s Law: P = I<sup>2</sup>R ; P = IE ; P = E<sup>2</sup>/R

## 2.5 Resistor

Vì mối quan hệ giữa điện áp, dòng điện và điện trở trong mọi mạch rất đều đặn, ta có thể điều khiển một cách đáng tin cậy bất kỳ biến nào trong mạch chỉ bằng cách điều khiển hai biến kia. Có lẽ biến dễ điều khiển nhất trong mọi mạch là điện trở của nó. Điều này có thể thực hiện bằng cách thay đổi vật liệu, kích thước và hình dạng của các thành phần dẫn điện (bạn còn nhớ dây tóc kim loại mảnh của đèn tạo ra điện trở lớn hơn một sợi dây dày chứ?).

Các linh kiện đặc biệt gọi là *resistor* được chế tạo với mục đích rõ ràng là tạo ra một lượng điện trở chính xác để lắp vào mạch. Chúng thường được làm từ dây kim loại hoặc carbon, và được thiết kế để duy trì giá trị điện trở ổn định trong nhiều điều kiện môi trường khác nhau. Khác với đèn, chúng không phát sáng, nhưng chúng có sinh nhiệt khi power điện bị tiêu tán trên chúng trong một mạch đang hoạt động. Tuy nhiên, thông thường mục đích của resistor không phải là tạo ra nhiệt hữu ích, mà chỉ đơn giản là tạo ra một lượng điện trở chính xác.

Ký hiệu nguyên lý phổ biến nhất của resistor là một đường zig-zag:

![](images/p056_3.png)

Giá trị resistor tính bằng ohm thường được ghi bằng một con số bên cạnh, và nếu có nhiều resistor trong mạch, chúng sẽ được ghi nhãn bằng một số định danh riêng như R<sub>1</sub>, R<sub>2</sub>, R<sub>3</sub>, v.v. Như bạn thấy, ký hiệu resistor có thể vẽ theo chiều ngang hoặc chiều dọc:

![](images/p057_1.png)

Resistor thật trông chẳng giống ký hiệu zig-zag chút nào. Thay vào đó, chúng trông giống những ống hay hình trụ nhỏ có hai sợi dây nhô ra để nối vào mạch. Đây là một số mẫu resistor thuộc các loại và kích cỡ khác nhau:

![](images/p057_2.png)

Gần hơn với hình dạng vật lý của chúng, một ký hiệu nguyên lý thay thế cho resistor trông như một hộp chữ nhật nhỏ:

![](images/p057_3.png)

Resistor cũng có thể được thể hiện là có điện trở thay đổi chứ không cố định. Điều này có thể nhằm mô tả một thiết bị vật lý thực được thiết kế để cung cấp một điện trở điều chỉnh được, hoặc có thể để thể hiện một linh kiện nào đó tình cờ có điện trở không ổn định:

![](images/p057_4.png)

Thực tế, bất cứ khi nào bạn thấy một ký hiệu linh kiện được vẽ với một mũi tên chéo xuyên qua, linh kiện đó có giá trị thay đổi chứ không cố định. ”Bổ ngữ” ký hiệu này (mũi tên chéo) là quy ước ký hiệu điện tử chuẩn.

Resistor biến đổi phải có một phương tiện điều chỉnh vật lý nào đó, hoặc một trục xoay hoặc một cần gạt có thể di chuyển để thay đổi lượng điện trở. Đây là bức ảnh chụp một số thiết bị gọi là *potentiometer*, có thể được dùng làm resistor biến đổi:

![](images/p058_1.png)

Vì resistor tiêu tán nhiệt năng khi dòng điện qua chúng vượt qua ”ma sát” của điện trở, resistor còn được định mức theo lượng nhiệt năng chúng có thể tiêu tán mà không bị quá nhiệt và hư hỏng. Đương nhiên, định mức power này được ghi bằng đơn vị vật lý ”watt.” Phần lớn resistor trong các thiết bị điện tử nhỏ như radio cầm tay được định mức 1/4 (0.25) watt hoặc nhỏ hơn. Định mức power của mọi resistor tỷ lệ gần đúng với kích thước vật lý của nó. Hãy để ý trong bức ảnh resistor đầu tiên cách định mức power liên hệ với kích thước: resistor càng lớn, định mức tiêu tán power càng cao. Cũng hãy để ý rằng điện trở (tính bằng ohm) không liên quan gì tới kích thước!

Dù bây giờ có vẻ vô nghĩa khi có một thiết bị không làm gì ngoài việc cản dòng điện, resistor là những thiết bị cực kỳ hữu ích trong mạch. Vì chúng đơn giản và được dùng phổ biến trong khắp thế giới điện và điện tử, ta sẽ dành khá nhiều thời gian phân tích các mạch không có gì ngoài resistor và pin.

Để minh hoạ thực tế về sự hữu ích của resistor, hãy xem bức ảnh dưới đây. Đó là ảnh một *bảng mạch in* (printed circuit board), hay *PCB*: một cụm lắp ráp gồm các lớp kẹp xen kẽ bằng bảng sợi phenolic cách điện (fiber-board) và các dải đồng dẫn điện, mà các linh kiện có thể được cắm vào và cố định bằng một quá trình hàn nhiệt độ thấp (low-temperature) gọi là ”soldering” (hàn thiếc). Các linh kiện khác nhau trên bảng mạch này được nhận diện bằng nhãn in. Resistor được ký hiệu bằng mọi nhãn bắt đầu bằng chữ ”R”.

![](images/p059_1.png)

Bảng mạch cụ thể này là một phụ kiện máy tính gọi là ”modem,” cho phép truyền thông tin số qua đường dây điện thoại. Có ít nhất một tá resistor (tất cả được định mức tiêu tán power 1/4 watt) có thể thấy trên bảng mạch của modem này. Mỗi hình chữ nhật màu đen (gọi là ”mạch tích hợp” (”integrated circuits”) hay ”chip”) cũng chứa một mảng resistor riêng cho các chức năng bên trong của chúng.

Một ví dụ bảng mạch khác cho thấy resistor được đóng gói trong các khối còn nhỏ hơn, gọi là ”surface mount devices” (linh kiện dán bề mặt). Bảng mạch cụ thể này là mặt dưới của một ổ đĩa cứng máy tính cá nhân, và một lần nữa các resistor được hàn lên nó được ký hiệu bằng các nhãn bắt đầu bằng chữ ”R”:

![](images/p060_1.png)

Có hơn một trăm resistor surface-mount trên bảng mạch này, và con số này tất nhiên chưa tính các resistor bên trong các ”chip” màu đen. Hai bức ảnh này hẳn đủ để thuyết phục bất kỳ ai rằng resistor – những thiết bị ”chỉ” cản trở dòng electron – là những linh kiện rất quan trọng trong lĩnh vực điện tử!

Trong sơ đồ nguyên lý, ký hiệu resistor đôi khi được dùng để minh hoạ bất kỳ loại thiết bị chung nào trong mạch đang làm điều gì đó hữu ích với năng lượng điện. Mọi thiết bị điện không cụ thể (non-specific) nói chung được gọi là *load* (tải), nên nếu bạn thấy một sơ đồ nguyên lý có ký hiệu resistor ghi nhãn ”load,” đặc biệt trong một sơ đồ mạch hướng dẫn giải thích một khái niệm nào đó không liên quan tới việc dùng power điện thực tế, ký hiệu đó có thể chỉ là một cách biểu diễn viết tắt cho một thứ khác thực tế hơn một resistor.

Để tóm tắt những gì ta đã học trong bài này, hãy phân tích mạch sau, xác định mọi thứ ta có thể từ thông tin đã cho:

![](images/p061_1.png)

Tất cả những gì ta được cho ban đầu ở đây là điện áp pin (10 volt) và dòng điện trong mạch (2 amp). Ta không biết điện trở của resistor tính bằng ohm hay power tiêu tán trên nó tính bằng watt. Xem qua các phương trình Ohm’s Law, ta thấy hai phương trình cho ta đáp số từ các đại lượng đã biết là điện áp và dòng điện:

![](images/p061_2.png)

Thay các đại lượng đã biết là điện áp (E) và dòng điện (I) vào hai phương trình này, ta có thể xác định điện trở mạch (R) và power tiêu tán (P):

![](images/p061_3.png)

Với điều kiện mạch là 10 volt và 2 amp, điện trở của resistor phải là 5 Ω. Nếu ta thiết kế một mạch hoạt động ở các giá trị này, ta sẽ phải chọn một resistor có định mức power tối thiểu 20 watt, nếu không nó sẽ quá nhiệt và hỏng.

- **ÔN TẬP:**
- Các thiết bị gọi là *resistor* được chế tạo để tạo ra lượng điện trở chính xác trong mạch điện. Resistor được định mức theo cả điện trở (ohm) lẫn khả năng tiêu tán nhiệt năng (watt).
- Không thể xác định định mức điện trở của resistor từ kích thước vật lý của (các) resistor đang xét, mặc dù có thể xác định gần đúng định mức power. Resistor càng lớn, nó càng có thể tiêu tán an toàn nhiều power hơn mà không bị hư hỏng.
- Mọi thiết bị thực hiện một tác vụ hữu ích nào đó bằng power điện nói chung được gọi là *load* (tải). Đôi khi ký hiệu resistor được dùng trong sơ đồ nguyên lý để chỉ một load không cụ thể (non-specific), chứ không phải một resistor thực.

## 2.6 Dẫn điện phi tuyến

*”Tiến bộ đạt được nhờ trả lời các câu hỏi. Khám phá đạt được nhờ đặt câu hỏi cho các câu trả lời.”*

**Bernhard Haisch, nhà vật lý thiên văn**

Ohm’s Law là một công cụ toán học đơn giản và mạnh mẽ giúp ta phân tích mạch điện, nhưng nó có những giới hạn, và ta phải hiểu các giới hạn này để áp dụng đúng nó vào mạch thực. Với phần lớn conductor, điện trở là một tính chất khá ổn định, hầu như không bị ảnh hưởng bởi điện áp hay dòng điện. Vì lý do này, ta có thể coi điện trở của nhiều linh kiện trong mạch là hằng số, với điện áp và dòng điện liên hệ trực tiếp với nhau.

Ví dụ, trong ví dụ mạch trước với đèn 3 Ω, ta đã tính dòng điện qua mạch bằng cách chia điện áp cho điện trở (I=E/R). Với pin 18 volt, dòng điện trong mạch là 6 amp. Tăng gấp đôi điện áp pin lên 36 volt dẫn tới dòng điện tăng gấp đôi lên 12 amp. Tất nhiên, tất cả những điều này hợp lý chừng nào đèn còn tiếp tục tạo ra đúng cùng một lượng ma sát (điện trở) đối với dòng electron qua nó: 3 Ω.

![](images/p062_1.png)

Tuy nhiên, thực tế không phải lúc nào cũng đơn giản như vậy. Một trong những hiện tượng được tìm hiểu ở một chương sau là điện trở của conductor *thay đổi* theo nhiệt độ. Trong đèn sợi đốt (loại dùng nguyên lý dòng điện nung nóng một dây tóc mảnh tới mức nó phát sáng trắng nóng (white-hot)), điện trở của dây tóc sẽ tăng mạnh khi nó nóng lên từ nhiệt độ phòng tới nhiệt độ hoạt động. Nếu ta tăng điện áp nguồn trong một mạch đèn thực, dòng điện tăng theo sẽ làm dây tóc tăng nhiệt độ, điều này lại làm tăng điện trở của nó, do đó ngăn dòng điện tăng thêm nếu không tăng thêm điện áp pin. Do đó, điện áp và dòng điện không tuân theo phương trình đơn giản ”I=E/R” (với R được giả định bằng 3 Ω) vì điện trở dây tóc của đèn sợi đốt không giữ ổn định với các dòng điện khác nhau.

Hiện tượng điện trở thay đổi theo sự biến đổi nhiệt độ là hiện tượng chung của hầu hết kim loại, vật liệu làm nên phần lớn các loại dây. Với phần lớn ứng dụng, những thay đổi điện trở này đủ nhỏ để bỏ qua. Trong ứng dụng dây tóc đèn bằng kim loại, sự thay đổi tình cờ lại khá lớn.

Đây chỉ là một ví dụ về ”tính phi tuyến” trong mạch điện. Nó hoàn toàn không phải là ví dụ duy nhất. Một hàm ”tuyến tính” trong toán học là hàm đi theo một đường thẳng khi được vẽ trên đồ thị. Phiên bản đơn giản hoá của mạch đèn với điện trở dây tóc không đổi 3 Ω tạo ra một đồ thị như thế này:

![](images/p063_1.png)

Đồ thị dòng điện theo điện áp dạng đường thẳng (straight-line) cho thấy điện trở là một giá trị ổn định, không đổi trong một dải rộng điện áp và dòng điện của mạch. Trong một tình huống ”lý tưởng”, đúng là như vậy. Resistor, vốn được sản xuất để cung cấp một giá trị điện trở xác định, ổn định, có hành vi rất giống đồ thị giá trị ở trên. Một nhà toán học sẽ gọi hành vi của chúng là ”tuyến tính.”

Tuy nhiên, một phân tích thực tế hơn về mạch đèn, với nhiều giá trị điện áp pin khác nhau, sẽ tạo ra một đồ thị có dạng như sau:

![](images/p063_2.png)

Đồ thị không còn là một đường thẳng. Nó tăng dốc ở bên trái, khi điện áp tăng từ không lên một mức thấp. Khi đi dần sang phải, ta thấy đường cong dẹt dần, mạch đòi hỏi điện áp tăng ngày càng nhiều hơn để đạt được cùng mức tăng dòng điện.

Nếu ta cố áp dụng Ohm’s Law để tìm điện trở của mạch đèn này với các giá trị điện áp và dòng điện vẽ ở trên, ta sẽ được nhiều giá trị khác nhau. Ta có thể nói rằng điện trở ở đây là *phi tuyến* (nonlinear), tăng khi dòng điện và điện áp tăng. Tính phi tuyến này do tác động của nhiệt độ cao lên dây kim loại của dây tóc đèn.

Một ví dụ khác về dẫn dòng điện phi tuyến là dẫn qua chất khí như không khí. Ở nhiệt độ và áp suất tiêu chuẩn, không khí là một insulator hiệu quả. Tuy nhiên, nếu điện áp giữa hai conductor ngăn cách bởi một khe không khí được tăng đủ lớn, các phân tử không khí trong khe sẽ bị ”ion hoá”, bị lực của điện áp cao giữa các dây bứt mất electron. Một khi đã bị ion hoá, không khí (và các chất khí khác) trở thành conductor tốt, cho phép dòng electron chảy ở nơi trước khi ion hoá không thể có dòng nào. Nếu ta vẽ đồ thị dòng điện theo điện áp như đã làm với mạch đèn, tác động của sự ion hoá sẽ thấy rõ là phi tuyến:

![](images/p064_1.png)

Đồ thị trong hình là gần đúng cho một khe không khí nhỏ (nhỏ hơn một inch). Một khe không khí lớn hơn sẽ có thế ion hoá cao hơn, nhưng hình dạng của đường cong I/E sẽ rất giống: thực tế không có dòng điện cho tới khi đạt thế ion hoá, rồi dẫn điện đáng kể sau đó.

Nhân tiện, đây là lý do tia sét tồn tại dưới dạng những đợt xung tức thời chứ không phải dòng electron liên tục. Điện áp tích tụ giữa mặt đất và mây (hoặc giữa các đám mây khác nhau) phải tăng tới mức vượt qua thế ion hoá của khe không khí thì không khí mới ion hoá đủ để duy trì một dòng electron đáng kể. Một khi điều đó xảy ra, dòng điện sẽ tiếp tục dẫn qua không khí đã ion hoá cho tới khi điện tích tĩnh giữa hai điểm cạn kiệt. Một khi điện tích cạn đủ để điện áp giảm xuống dưới một ngưỡng khác, không khí khử ion (de-ionizes) và trở về trạng thái bình thường có điện trở cực cao.

Nhiều vật liệu cách điện rắn có tính chất điện trở tương tự: điện trở cực cao đối với dòng electron dưới một điện áp ngưỡng tới hạn nào đó, rồi điện trở thấp hơn nhiều ở các điện áp vượt ngưỡng đó. Một khi một vật liệu cách điện rắn đã bị hỏng do *đánh thủng* (breakdown) điện áp cao (high-voltage), như cách gọi của nó, nó thường không trở về trạng thái cách điện như trước, khác với phần lớn chất khí. Nó có thể cách điện trở lại ở điện áp thấp, nhưng điện áp ngưỡng đánh thủng của nó sẽ bị giảm xuống một mức thấp hơn, điều này có thể khiến sự đánh thủng dễ xảy ra hơn trong tương lai. Đây là một dạng hỏng hóc thường gặp trong hệ thống dây điện áp cao (high-voltage): hỏng lớp cách điện do đánh thủng. Những hỏng hóc như vậy có thể được phát hiện bằng các máy đo điện trở đặc biệt dùng điện áp cao (1000 volt hoặc hơn).

Có những linh kiện mạch được thiết kế riêng để tạo ra đường cong điện trở phi tuyến, một trong số đó là *varistor*. Thường được sản xuất từ các hợp chất như kẽm oxit hay silicon carbide, những thiết bị này duy trì điện trở cao giữa các cực của chúng cho tới khi đạt một điện áp ”kích” hay ”đánh thủng” nhất định (tương đương với ”thế ion hoá” của một khe không khí), lúc đó điện trở của chúng giảm mạnh. Khác với sự đánh thủng của một insulator, sự đánh thủng của varistor lặp lại được: nghĩa là nó được thiết kế để chịu được các lần đánh thủng lặp đi lặp lại mà không hỏng. Đây là ảnh một varistor:

![](images/p065_1.png)

Cũng có những ống chứa khí đặc biệt (gas-filled) được thiết kế để làm gần như cùng việc đó, tận dụng chính nguyên lý tác động trong sự ion hoá không khí bởi tia sét.

Các linh kiện điện khác có đường cong dòng điện/điện áp còn kỳ lạ hơn thế này. Một số thiết bị thực sự có dòng điện *giảm* khi điện áp đặt vào *tăng*. Vì độ dốc của đường dòng điện/điện áp trong hiện tượng này là âm (chúc xuống thay vì đi lên khi đi từ trái sang phải), nó được gọi là *điện trở âm* (negative resistance).

![](images/p066_1.png)

Đáng chú ý nhất, các đèn điện tử chân không cao (high-vacuum) gọi là *tetrode* và các diode semiconductor gọi là diode *Esaki* hay diode *tunnel* có điện trở âm trong một số dải điện áp đặt vào nhất định.

Ohm’s Law không hữu ích lắm để phân tích hành vi của những linh kiện như thế này, nơi điện trở thay đổi theo điện áp và dòng điện. Một số người thậm chí đã đề nghị rằng ”Ohm’s Law” nên bị hạ khỏi vị thế của một ”Định luật” vì nó không phổ quát. Có lẽ chính xác hơn khi gọi phương trình (R=E/I) là một *định nghĩa của điện trở*, phù hợp với một loại vật liệu nhất định trong một dải điều kiện hẹp.

Tuy nhiên, vì lợi ích của người học, ta sẽ giả định rằng các điện trở cho trong các mạch ví dụ *là* ổn định trong một dải điều kiện rộng, trừ khi có ghi khác. Tôi chỉ muốn cho bạn thấy một chút sự phức tạp của thế giới thực, kẻo tôi tạo cho bạn ấn tượng sai rằng toàn bộ các hiện tượng điện có thể tóm gọn trong một vài phương trình đơn giản.

- **ÔN TẬP:**
- Điện trở của phần lớn vật liệu dẫn điện ổn định trong một dải điều kiện rộng, nhưng điều này không đúng với mọi vật liệu.
- Mọi hàm có thể vẽ trên đồ thị thành một đường thẳng đều được gọi là hàm *tuyến tính* (linear). Với các mạch có điện trở ổn định, đồ thị dòng điện theo điện áp là tuyến tính (I=E/R).
- Trong các mạch có điện trở thay đổi theo sự thay đổi của điện áp hoặc dòng điện, đồ thị dòng điện theo điện áp sẽ là *phi tuyến* (nonlinear) (không phải một đường thẳng).
- *Varistor* là một linh kiện thay đổi điện trở theo lượng điện áp đặt trên nó. Khi điện áp trên nó nhỏ, điện trở của nó cao. Rồi tại một điện áp ”đánh thủng” hay ”kích” nhất định, điện trở của nó giảm mạnh.
- *Điện trở âm* (negative resistance) là khi dòng điện qua một linh kiện thực sự giảm khi điện áp đặt trên nó tăng. Một số đèn điện tử và diode semiconductor (đáng chú ý nhất lần lượt là đèn *tetrode* và diode *Esaki*, hay diode *tunnel*) có điện trở âm trong một dải điện áp nhất định.

## 2.7 Đi dây mạch

Cho tới giờ, ta đã phân tích các mạch một pin, một resistor (single-battery, single-resistor) mà không để ý tới dây nối giữa các linh kiện, miễn là tạo thành một mạch hoàn chỉnh. Chiều dài dây hay ”hình dạng” mạch có ảnh hưởng tới các phép tính của ta không? Hãy xem một vài cấu hình mạch để tìm hiểu:

![](images/p067_1.png)

Khi vẽ dây nối các điểm trong mạch, ta thường giả định các dây đó có điện trở không đáng kể. Do đó, chúng không góp phần đáng kể nào vào điện trở tổng của mạch, nên điện trở duy nhất ta phải tính tới là điện trở trong các linh kiện. Trong các mạch trên, điện trở duy nhất đến từ các resistor 5 Ω, nên đó là tất cả những gì ta sẽ xét trong các phép tính. Trong thực tế, dây kim loại thực sự *có* điện trở (và nguồn điện cũng vậy!), nhưng các điện trở đó thường nhỏ hơn nhiều so với điện trở có trong các linh kiện khác của mạch đến mức có thể bỏ qua một cách an toàn. Ngoại lệ của quy tắc này có trong hệ thống dây của hệ thống điện lực, nơi ngay cả một lượng điện trở conductor rất nhỏ cũng có thể tạo ra sụt áp đáng kể với mức dòng điện bình thường (cao).

Nếu điện trở dây nối rất nhỏ hoặc bằng không, ta có thể coi các điểm được nối với nhau trong mạch là *chung về điện* (electrically common). Nghĩa là, điểm 1 và 2 trong các mạch trên có thể được nối vật lý gần nhau hoặc xa nhau, và điều đó không quan trọng đối với bất kỳ phép đo điện áp hay điện trở nào tương đối với các điểm đó. Điểm 3 và 4 cũng vậy. Xét về các phép tính Ohm’s Law và phép đo điện áp, điều đó giống như hai đầu resistor được nối trực tiếp vào các cực của pin. Điều này hữu ích để biết, vì nó có nghĩa là bạn có thể vẽ lại (re-draw) sơ đồ mạch hoặc đi dây lại (re-wire) mạch, rút ngắn hay kéo dài dây tuỳ ý mà không ảnh hưởng đáng kể tới chức năng của mạch. Tất cả những gì quan trọng là các linh kiện nối với nhau theo cùng một trình tự.

Điều đó cũng có nghĩa là các phép đo điện áp giữa các cặp điểm ”chung về điện” sẽ như nhau. Nghĩa là, điện áp giữa điểm 1 và 4 (trực tiếp trên pin) sẽ bằng điện áp giữa điểm 2 và 3 (trực tiếp trên resistor). Hãy xem kỹ mạch sau, và thử xác định những điểm nào chung với nhau:

![](images/p068_1.png)

Ở đây, ta chỉ có 2 linh kiện không kể dây: pin và resistor. Dù dây nối đi theo một đường vòng vèo để tạo thành mạch hoàn chỉnh, vẫn có một số điểm chung về điện trên đường đi của electron. Điểm 1, 2 và 3 đều chung với nhau, vì chúng được nối trực tiếp với nhau bằng dây. Điểm 4, 5 và 6 cũng vậy.

Điện áp giữa điểm 1 và 6 là 10 volt, lấy trực tiếp từ pin. Tuy nhiên, vì điểm 5 và 4 chung với 6, và điểm 2 và 3 chung với 1, cũng chính 10 volt đó tồn tại giữa các cặp điểm khác này:

```
Between points 1 and 4 = 10 volts
Between points 2 and 4 = 10 volts
Between points 3 and 4 = 10 volts (directly across the resistor)
Between points 1 and 5 = 10 volts
Between points 2 and 5 = 10 volts
Between points 3 and 5 = 10 volts
Between points 1 and 6 = 10 volts (directly across the battery)
Between points 2 and 6 = 10 volts
Between points 3 and 6 = 10 volts
```

Vì các điểm chung về điện được nối với nhau bằng dây (điện trở bằng không), không có sụt áp đáng kể nào giữa chúng, bất kể lượng dòng điện dẫn từ điểm này sang điểm kia qua dây nối đó là bao nhiêu. Do đó, nếu ta đo điện áp giữa các điểm chung, ta sẽ thấy (thực tế) bằng không:

```
Between points 1 and 2 = 0 volts    Points 1, 2, and 3 are
Between points 2 and 3 = 0 volts     electrically common
Between points 1 and 3 = 0 volts
Between points 4 and 5 = 0 volts    Points 4, 5, and 6 are
Between points 5 and 6 = 0 volts     electrically common
Between points 4 and 6 = 0 volts
```

Điều này cũng hợp lý về mặt toán học. Với pin 10 volt và resistor 5 Ω, dòng điện trong mạch sẽ là 2 amp. Với điện trở dây bằng không, sụt áp trên bất kỳ đoạn dây liên tục nào có thể được xác định qua Ohm’s Law như sau:

![](images/p069_1.png)

Hẳn là hiển nhiên rằng sụt áp tính được trên bất kỳ đoạn dây không gián đoạn nào trong một mạch mà dây được giả định có điện trở bằng không sẽ luôn bằng không, bất kể độ lớn dòng điện là bao nhiêu, vì không nhân với bất cứ số nào cũng bằng không.

Vì các điểm chung trong mạch sẽ cho cùng kết quả đo điện áp và điện trở tương đối, các dây nối các điểm chung thường được ghi nhãn giống nhau. Điều này không có nghĩa là các điểm nối ở *cực* được ghi nhãn giống nhau, mà chỉ các dây nối. Hãy lấy mạch này làm ví dụ:

![](images/p069_2.png)

Điểm 1, 2 và 3 đều chung với nhau, nên dây nối điểm 1 với 2 được ghi nhãn giống (dây 2) như dây nối điểm 2 với 3 (dây 2). Trong một mạch thực, dây kéo từ điểm 1 tới 2 thậm chí có thể không cùng màu hay cùng cỡ với dây nối điểm 2 với 3, nhưng chúng phải mang đúng cùng một nhãn. Các dây nối điểm 6, 5 và 4 cũng vậy.

Biết rằng các điểm chung về điện có sụt áp bằng không giữa chúng là một nguyên tắc dò lỗi có giá trị. Nếu tôi đo điện áp giữa các điểm trong mạch lẽ ra phải chung với nhau, tôi phải đọc được không. Tuy nhiên, nếu tôi đọc được điện áp đáng kể giữa hai điểm đó, tôi biết chắc rằng chúng không thể được nối trực tiếp với nhau. Nếu các điểm đó *lẽ ra* phải chung về điện nhưng kết quả đo lại khác, tôi biết rằng có một ”lỗi hở mạch” (”open failure”) giữa các điểm đó.

Một lưu ý cuối: với phần lớn mục đích thực tế, conductor dây có thể được giả định có điện trở bằng không từ đầu này đến đầu kia. Tuy nhiên, trong thực tế, luôn có một lượng điện trở nhỏ nào đó dọc theo chiều dài của dây, trừ khi đó là dây siêu dẫn. Biết điều này, ta cần nhớ rằng các nguyên tắc học được ở đây về các điểm chung về điện đều đúng ở mức độ lớn, nhưng không đúng một cách *tuyệt đối*. Nghĩa là, quy tắc rằng các điểm chung về điện được đảm bảo có điện áp bằng không giữa chúng được phát biểu chính xác hơn như sau: các điểm chung về điện sẽ có *rất ít* điện áp rơi giữa chúng. Lượng điện trở nhỏ, gần như không thể tránh khỏi có trong bất kỳ đoạn dây nối nào chắc chắn sẽ tạo ra một điện áp nhỏ dọc chiều dài của nó khi có dòng điện chạy qua. Chừng nào bạn còn hiểu rằng các quy tắc này dựa trên điều kiện *lý tưởng*, bạn sẽ không bối rối khi gặp một tình huống nào đó có vẻ là ngoại lệ của quy tắc.

- **ÔN TẬP:**
- Dây nối trong mạch được giả định có điện trở bằng không trừ khi có ghi khác.
- Dây trong mạch có thể được rút ngắn hoặc kéo dài mà không ảnh hưởng tới chức năng của mạch – tất cả những gì quan trọng là các linh kiện nối với nhau theo cùng một trình tự.
- Các điểm được nối trực tiếp với nhau trong mạch bằng điện trở bằng không (dây) được coi là *chung về điện* (electrically common).
- Các điểm chung về điện, với điện trở bằng không giữa chúng, sẽ có điện áp rơi bằng không giữa chúng, bất kể độ lớn dòng điện (trong điều kiện lý tưởng).
- Các kết quả đo điện áp hay điện trở tham chiếu giữa các cặp điểm chung về điện sẽ như nhau.
- Các quy tắc này áp dụng cho điều kiện *lý tưởng*, khi dây nối được giả định có điện trở tuyệt đối bằng không. Trong thực tế, có lẽ sẽ không như vậy, nhưng điện trở dây phải đủ thấp để các nguyên tắc chung nêu ở đây vẫn đúng.

## 2.8 Cực tính của sụt áp

Ta có thể lần theo hướng electron sẽ chảy trong cùng mạch đó bằng cách bắt đầu tại cực âm (-) và theo tới cực dương (+) của pin, nguồn điện áp duy nhất trong mạch. Từ đó ta có thể thấy electron di chuyển ngược chiều kim đồng hồ (counter-clockwise), từ điểm 6 tới 5 tới 4 tới 3 tới 2 tới 1 rồi trở về 6.

Khi dòng điện gặp điện trở 5 Ω, điện áp rơi trên hai đầu resistor. Cực tính của sụt áp này là âm (-) tại điểm 4 so với dương (+) tại điểm 3. Ta có thể đánh dấu cực tính sụt áp của resistor bằng các ký hiệu âm và dương này, theo chiều dòng điện (đầu resistor nào dòng điện *đi vào* thì âm so với đầu resistor mà dòng điện *đi ra*:

![](images/p070_1.png)

Ta có thể làm bảng điện áp của mình đầy đủ hơn một chút bằng cách đánh dấu cực tính điện áp cho mỗi cặp điểm trong mạch này:

```
Between points 1 (+) and 4 (-) = 10 volts
Between points 2 (+) and 4 (-) = 10 volts
Between points 3 (+) and 4 (-) = 10 volts
Between points 1 (+) and 5 (-) = 10 volts
Between points 2 (+) and 5 (-) = 10 volts
Between points 3 (+) and 5 (-) = 10 volts
Between points 1 (+) and 6 (-) = 10 volts
Between points 2 (+) and 6 (-) = 10 volts
Between points 3 (+) and 6 (-) = 10 volts
```

Dù việc ghi lại cực tính sụt áp trong mạch này có vẻ hơi thừa, đây là một khái niệm quan trọng cần nắm vững. Nó sẽ cực kỳ quan trọng trong việc phân tích các mạch phức tạp hơn có nhiều resistor và/hoặc pin.

Cần hiểu rằng cực tính không liên quan gì tới Ohm’s Law: sẽ không bao giờ có điện áp, dòng điện hay điện trở âm được đưa vào bất kỳ phương trình Ohm’s Law nào! Có những nguyên lý toán học khác về điện có tính tới cực tính thông qua việc dùng dấu (+ hoặc -), nhưng Ohm’s Law thì không.

- **ÔN TẬP:**
- Cực tính của sụt áp trên bất kỳ linh kiện điện trở nào được xác định bởi chiều dòng electron qua nó: *âm* ở đầu vào, và *dương* ở đầu ra.

## 2.9 Mô phỏng mạch điện bằng máy tính

Máy tính có thể là công cụ mạnh mẽ nếu được dùng đúng cách, đặc biệt trong lĩnh vực khoa học và kỹ thuật. Có phần mềm để mô phỏng mạch điện bằng máy tính, và các chương trình này có thể rất hữu ích trong việc giúp người thiết kế mạch thử nghiệm ý tưởng trước khi thực sự lắp các mạch thật, tiết kiệm nhiều thời gian và tiền bạc.

Chính các chương trình này có thể là công cụ hỗ trợ tuyệt vời cho người mới học điện tử, cho phép khám phá ý tưởng nhanh chóng và dễ dàng mà không cần lắp mạch thật. Tất nhiên, không gì thay thế được việc thực sự lắp và thử nghiệm mạch thật, nhưng mô phỏng máy tính chắc chắn hỗ trợ quá trình học bằng cách cho phép người học thử nghiệm các thay đổi và xem tác động của chúng lên mạch. Xuyên suốt cuốn sách này, tôi sẽ thường xuyên đưa vào các bản in từ máy tính kết quả mô phỏng mạch để minh hoạ các khái niệm quan trọng. Bằng cách quan sát kết quả mô phỏng máy tính, người học có thể nắm bắt hành vi của mạch một cách trực giác mà không bị phân tích toán học trừu tượng làm nản lòng.

Để mô phỏng mạch trên máy tính, tôi dùng một chương trình cụ thể gọi là SPICE, chương trình này hoạt động bằng cách mô tả mạch cho máy tính thông qua một bản liệt kê văn bản. Về bản chất, bản liệt kê này tự nó là một loại chương trình máy tính, và phải tuân theo các quy tắc cú pháp của ngôn ngữ SPICE. Sau đó, máy tính được dùng để xử lý, hay ”chạy” (”run”), chương trình SPICE, chương trình này thông dịch bản liệt kê văn bản mô tả mạch và xuất ra kết quả phân tích toán học chi tiết, cũng ở dạng văn bản. Nhiều chi tiết về cách dùng SPICE được mô tả trong tập 5 (”Reference”) của bộ sách này cho những ai muốn biết thêm. Ở đây, tôi chỉ giới thiệu các khái niệm cơ bản rồi áp dụng SPICE vào việc phân tích các mạch đơn giản mà ta đã đọc tới.

Trước tiên, ta cần cài SPICE trên máy tính. Là một chương trình miễn phí, nó thường có sẵn trên internet để tải về, và ở các định dạng phù hợp với nhiều hệ điều hành khác nhau. Trong cuốn sách này, tôi dùng một trong những phiên bản SPICE đời đầu: phiên bản 2G6, vì nó đơn giản khi sử dụng.

Tiếp theo, ta cần một mạch để SPICE phân tích. Hãy thử một trong các mạch đã minh hoạ ở phần trước của chương. Đây là sơ đồ nguyên lý của nó:

![](images/p072_1.png)

Mạch đơn giản này gồm một pin và một resistor nối trực tiếp với nhau. Ta biết điện áp của pin (10 volt) và điện trở của resistor (5 Ω), nhưng không biết gì khác về mạch. Nếu ta mô tả mạch này cho SPICE, nó sẽ có thể cho ta biết (ít nhất là) có bao nhiêu dòng điện trong mạch bằng cách dùng Ohm’s Law (I=E/R).

SPICE không thể hiểu trực tiếp một sơ đồ nguyên lý hay bất kỳ dạng mô tả đồ hoạ nào khác. SPICE là một chương trình máy tính dựa trên văn bản (text-based), và đòi hỏi mạch phải được mô tả theo các linh kiện cấu thành và các điểm nối của nó. Mỗi điểm nối riêng biệt trong mạch được mô tả cho SPICE bằng một số ”node”. Các điểm chung về điện với nhau trong mạch cần mô phỏng được chỉ định như vậy bằng cách dùng chung cùng một số. Có thể hữu ích khi nghĩ về các số này như số ”dây” thay vì số ”node”, theo định nghĩa đưa ra ở mục trước. Đây là cách máy tính biết cái gì nối với cái gì: bằng cách dùng chung số dây, hay số node. Trong mạch ví dụ của ta, ta chỉ có hai ”node”, dây trên và dây dưới. SPICE đòi hỏi phải có một node 0 ở đâu đó trong mạch, nên ta sẽ ghi nhãn các dây là 0 và 1:

![](images/p072_2.png)

Trong hình minh hoạ trên, tôi đã ghi nhiều nhãn ”1” và ”0” quanh mỗi dây tương ứng để nhấn mạnh khái niệm các điểm chung dùng chung số node, nhưng đây vẫn là một hình ảnh đồ hoạ, không phải một mô tả văn bản. SPICE cần được cung cấp giá trị linh kiện và số node ở dạng văn bản thì mới có thể tiến hành bất kỳ phân tích nào.

Việc tạo một file văn bản trên máy tính đòi hỏi dùng một chương trình gọi là *text editor* (trình soạn thảo văn bản). Tương tự như một trình xử lý văn bản (word processor), text editor cho phép bạn gõ văn bản và lưu những gì đã gõ dưới dạng một file trên ổ đĩa cứng của máy tính. Text editor không có khả năng định dạng như word processor (không có ký tự *nghiêng*, **đậm** hay gạch chân), và đây là điều tốt, vì các chương trình như SPICE sẽ không biết làm gì với thông tin thừa này. Nếu ta muốn tạo một file văn bản thuần (plain-text), hoàn toàn không ghi gì ngoài các ký tự bàn phím ta chọn, text editor là công cụ nên dùng.

Nếu dùng hệ điều hành của Microsoft như DOS hay Windows, có sẵn một vài text editor đi kèm hệ thống. Trong DOS, có chương trình soạn thảo văn bản *Edit* cũ, có thể gọi bằng cách gõ `edit` tại dấu nhắc lệnh. Trong Windows (3.x/95/98/NT/Me/2k/XP), text editor *Notepad* là lựa chọn có sẵn. Có nhiều chương trình soạn thảo văn bản khác, và một số thậm chí miễn phí. Tôi tình cờ dùng một text editor miễn phí gọi là *Vim*, và chạy nó trên cả hai hệ điều hành Windows 95 và Linux. Bạn dùng editor nào không quan trọng lắm, nên đừng lo nếu ảnh chụp màn hình trong mục này trông không giống của bạn; thông tin quan trọng ở đây là *bạn gõ gì*, không phải *bạn tình cờ dùng editor nào*.

Để mô tả mạch đơn giản gồm hai linh kiện (two-component) này cho SPICE, tôi sẽ bắt đầu bằng cách mở chương trình text editor và gõ một dòng ”tiêu đề” cho mạch:

![](images/p073_1.png)

Ta có thể mô tả pin cho máy tính bằng cách gõ một dòng văn bản bắt đầu bằng chữ ”`v`” (cho ”Voltage source”, nguồn điện áp), chỉ rõ mỗi cực của pin nối với dây nào (các số node), và điện áp của pin, như thế này:

![](images/p074_1.png)

Dòng văn bản này cho SPICE biết ta có một nguồn điện áp nối giữa node 1 và 0, dòng điện một chiều (DC), 10 volt. Đó là tất cả những gì máy tính cần biết về pin. Giờ ta chuyển sang resistor: SPICE yêu cầu resistor được mô tả bằng chữ ”r,” số của hai node (điểm nối), và điện trở tính bằng ohm. Vì đây là mô phỏng máy tính, không cần chỉ định định mức power cho resistor. Đó là một điều hay của các linh kiện ”ảo”: chúng không thể bị hư hại do điện áp hay dòng điện quá mức!

![](images/p075_1.png)

Giờ đây, SPICE sẽ biết có một resistor nối giữa node 1 và 0 với giá trị 5 Ω. Dòng văn bản rất ngắn này cho máy tính biết ta có một resistor (”`r`”) nối giữa cùng hai node như pin (1 và 0), với giá trị điện trở 5 Ω.

Nếu ta thêm một câu lệnh `.end` vào tập lệnh SPICE này để chỉ kết thúc phần mô tả mạch, ta sẽ có tất cả thông tin SPICE cần, gom trong một file và sẵn sàng để xử lý. Phần mô tả mạch này, gồm các dòng văn bản trong một file máy tính, về mặt kỹ thuật được gọi là *netlist*, hay *deck*:

![](images/p076_1.png)

Một khi đã gõ xong tất cả các lệnh SPICE cần thiết, ta cần ”lưu” chúng vào một file trên ổ đĩa cứng của máy tính để SPICE có thứ để tham chiếu khi được gọi. Vì đây là netlist SPICE đầu tiên của tôi, tôi sẽ lưu nó với tên file ”`circuit1.cir`” (tên thực tế là tuỳ ý). Bạn có thể chọn đặt cho netlist SPICE đầu tiên của mình một cái tên hoàn toàn khác, miễn là không vi phạm quy tắc tên file của hệ điều hành, chẳng hạn trong DOS phải dùng không quá 8+3 ký tự (tám ký tự cho tên, và ba ký tự cho phần mở rộng: `12345678.123`).

Để gọi SPICE (bảo nó xử lý nội dung của file netlist `circuit1.cir`), ta phải thoát khỏi text editor và vào một dấu nhắc lệnh (”DOS prompt” đối với người dùng Microsoft), nơi ta có thể nhập các lệnh văn bản để hệ điều hành của máy tính thực hiện. Cách gọi chương trình ”thô sơ” này có thể có vẻ cổ lỗ với những người dùng máy tính quen với môi trường đồ hoạ ”trỏ và nhấp” (”point-and-click”), nhưng đó là một cách làm việc rất mạnh mẽ và linh hoạt. Hãy nhớ rằng, việc bạn đang làm ở đây khi dùng SPICE là một dạng lập trình máy tính đơn giản, và bạn càng quen với việc đưa cho máy tính các lệnh dạng văn bản (text-form) để thực hiện – thay vì chỉ nhấp vào các biểu tượng bằng chuột – bạn càng làm chủ máy tính của mình.

Khi đã ở dấu nhắc lệnh, hãy gõ lệnh này, rồi nhấn phím [Enter] (ví dụ này dùng tên file `circuit1.cir`; nếu bạn đã chọn tên file khác cho file netlist của mình, hãy thay vào):

```
spice < circuit1.cir
```

Đây là giao diện trên máy tính của tôi (chạy hệ điều hành Linux), ngay trước khi tôi nhấn phím [Enter]:

![](images/p077_1.png)

Ngay khi bạn nhấn phím [Enter] để ra lệnh này, văn bản output của SPICE sẽ cuộn qua trên màn hình máy tính. Đây là ảnh chụp màn hình cho thấy những gì SPICE xuất ra trên máy tính của tôi (tôi đã kéo dài cửa sổ ”terminal” để bạn thấy toàn bộ văn bản. Với một terminal cỡ bình thường (normal-size), văn bản dễ dàng vượt quá chiều dài một trang):

![](images/p078_1.png)

SPICE bắt đầu bằng việc lặp lại netlist, đầy đủ cả dòng tiêu đề và câu lệnh `.end`. Khoảng giữa quá trình mô phỏng, nó hiển thị điện áp tại mọi node so với node 0. Trong ví dụ này, ta chỉ có một node ngoài node 0, nên nó hiển thị điện áp tại đó: 10.0000 volt. Sau đó nó hiển thị dòng điện qua mỗi nguồn điện áp. Vì ta chỉ có một nguồn điện áp trong toàn mạch, nó chỉ hiển thị dòng điện qua nguồn đó. Trong trường hợp này, dòng điện nguồn là 2 amp. Do một đặc điểm kỳ quặc trong cách SPICE phân tích dòng điện, giá trị 2 amp được xuất ra thành âm (-) 2 amp.

Dòng văn bản cuối cùng trong báo cáo phân tích của máy tính là ”total power dissipation” (tổng power tiêu tán), trong trường hợp này được cho là ”2.00E+01” watt: 2.00 x 10<sup>1</sup>, tức 20 watt. SPICE xuất phần lớn các con số ở dạng ký hiệu khoa học thay vì ký hiệu thông thường (dấu chấm cố định, fixed-point). Dù thoạt đầu điều này có vẻ khó hiểu hơn, thực ra nó ít gây nhầm lẫn hơn khi liên quan tới các số rất lớn hoặc rất nhỏ. Chi tiết về ký hiệu khoa học sẽ được trình bày trong chương tiếp theo của cuốn sách này.

Một trong những lợi ích của việc dùng một chương trình dựa trên văn bản (text-based) ”thô sơ” như SPICE là các file văn bản phải xử lý cực kỳ nhỏ so với các định dạng file khác, đặc biệt là các định dạng đồ hoạ dùng trong các phần mềm mô phỏng mạch khác. Ngoài ra, việc output của SPICE là văn bản thuần nghĩa là bạn có thể chuyển hướng output của SPICE sang một file văn bản khác để xử lý tiếp. Để làm việc này, ta ra lại (re-issue) một lệnh cho hệ điều hành của máy tính để gọi SPICE, lần này chuyển hướng output sang một file mà tôi sẽ gọi là ”`output.txt`”:

![](images/p079_1.png)

Lần này SPICE sẽ chạy ”im lặng”, không có luồng văn bản output trên màn hình máy tính như trước. Một file mới, `output1.txt` *(ghi chú: đúng là `output.txt`)*, sẽ được tạo ra, bạn có thể mở và sửa nó bằng text editor hoặc word processor. Để minh hoạ, tôi sẽ dùng cùng text editor (*Vim*) để mở file này:

![](images/p080_1.png)

Giờ đây, tôi có thể tự do sửa file này, xoá mọi văn bản thừa (như các ”banner” hiển thị ngày giờ), chỉ giữ lại phần văn bản mà tôi thấy liên quan tới việc phân tích mạch của mình:

![](images/p081_1.png)

Sau khi đã sửa phù hợp và lưu lại (re-saved) với cùng tên file (`output.txt` trong ví dụ này), văn bản có thể được dán vào bất kỳ loại tài liệu nào, vì ”văn bản thuần” là định dạng file phổ quát cho hầu hết mọi hệ thống máy tính. Tôi thậm chí có thể đưa nó trực tiếp vào văn bản của cuốn sách này – thay vì dưới dạng một ảnh đồ hoạ ”chụp màn hình” – như thế này:

```
my first circuit
v 1 0 dc 10
r 1 0 5
.end

node   voltage
(  1)   10.0000

voltage source currents
name       current
v        -2.000E+00

total power dissipation   2.00E+01  watts
```

Nhân tiện, đây là định dạng ưu tiên cho văn bản output từ các mô phỏng SPICE trong bộ sách này: dưới dạng văn bản thật, không phải ảnh chụp màn hình đồ hoạ.

Để thay đổi giá trị một linh kiện trong mô phỏng, ta cần mở file netlist (`circuit1.cir`) và thực hiện các sửa đổi cần thiết trong phần mô tả văn bản của mạch, rồi lưu các thay đổi đó vào cùng tên file, và gọi lại (re-invoke) SPICE tại dấu nhắc lệnh. Quá trình sửa và xử lý một file văn bản này quen thuộc với mọi lập trình viên. Một trong những lý do tôi thích dạy SPICE là nó chuẩn bị cho người học tư duy và làm việc như một lập trình viên, điều này tốt vì lập trình máy tính là một lĩnh vực quan trọng của công việc điện tử nâng cao.

Trước đây, ta đã tìm hiểu hệ quả của việc thay đổi một trong ba biến của mạch điện (điện áp, dòng điện hoặc điện trở) bằng cách dùng Ohm’s Law để dự đoán bằng toán học điều sẽ xảy ra. Giờ hãy thử cùng việc đó bằng cách dùng SPICE để làm phép tính cho ta.

Nếu ta tăng gấp ba điện áp trong mạch ví dụ vừa rồi từ 10 lên 30 volt và giữ nguyên điện trở mạch, ta sẽ chờ đợi dòng điện cũng tăng gấp ba. Hãy thử điều này, đổi tên file netlist để không ghi đè (over-write) lên file đầu tiên. Bằng cách này, ta sẽ có *cả hai* phiên bản mô phỏng mạch được lưu trên ổ cứng của máy tính để dùng về sau. Bản liệt kê văn bản sau là output của SPICE cho netlist đã sửa này, được định dạng thành văn bản thuần thay vì một ảnh đồ hoạ màn hình máy tính của tôi:

```
second example circuit
v 1 0 dc 30
r 1 0 5
.end

node    voltage
(  1)   30.0000

voltage source currents
name       current
v        -6.000E+00
total power dissipation   1.80E+02  watts
```

Đúng như ta chờ đợi, dòng điện tăng gấp ba khi điện áp tăng. Dòng điện trước là 2 amp, nhưng giờ đã tăng lên 6 amp (-6.000 x 10<sup>0</sup>). Cũng hãy để ý tổng power tiêu tán trong mạch đã tăng như thế nào. Trước đây là 20 watt, nhưng giờ là 180 watt (1.8 x 10<sup>2</sup>). Nhớ lại rằng power liên hệ với bình phương điện áp (Joule’s Law: P=E<sup>2</sup>/R), điều này hợp lý. Nếu ta tăng gấp ba điện áp mạch, power phải tăng theo hệ số chín (3<sup>2</sup> = 9). Chín nhân 20 đúng là 180, nên output của SPICE quả thực khớp với những gì ta biết về power trong mạch điện.

Nếu ta muốn xem mạch đơn giản này phản ứng thế nào trong một dải điện áp pin rộng, ta có thể dùng một số tuỳ chọn nâng cao hơn trong SPICE. Ở đây, tôi sẽ dùng tuỳ chọn phân tích ”`.dc`” để thay đổi điện áp pin từ 0 tới 100 volt theo các bước 5 volt, in ra điện áp và dòng điện của mạch ở mỗi bước. Các dòng trong netlist SPICE bắt đầu bằng ký hiệu dấu sao (”`*`”) là *comment*. Nghĩa là, chúng không bảo máy tính làm bất cứ điều gì liên quan tới phân tích mạch, mà chỉ đóng vai trò ghi chú cho bất kỳ người nào đọc văn bản netlist.

```
third example circuit
v 1 0
r 1 0 5
*the ".dc" statement tells spice to sweep the "v" supply
*voltage from 0 to 100 volts in 5 volt steps.
.dc v 0 100 5
.print dc v(1) i(v)
.end
```

Lệnh `.print` trong netlist SPICE này chỉ thị SPICE in ra các cột số tương ứng với mỗi bước trong quá trình phân tích:

```
v             i(v)
0.000E+00     0.000E+00
5.000E+00    -1.000E+00
1.000E+01    -2.000E+00
1.500E+01    -3.000E+00
2.000E+01    -4.000E+00
2.500E+01    -5.000E+00
3.000E+01    -6.000E+00
3.500E+01    -7.000E+00
4.000E+01    -8.000E+00
4.500E+01    -9.000E+00
5.000E+01    -1.000E+01
5.500E+01    -1.100E+01
6.000E+01    -1.200E+01
6.500E+01    -1.300E+01
7.000E+01    -1.400E+01
7.500E+01    -1.500E+01
8.000E+01    -1.600E+01
8.500E+01    -1.700E+01
9.000E+01    -1.800E+01
9.500E+01    -1.900E+01
1.000E+02    -2.000E+01
```

Nếu tôi sửa lại (re-edit) file netlist, đổi lệnh `.print` thành lệnh `.plot`, SPICE sẽ xuất ra một đồ thị thô sơ tạo bằng các ký tự văn bản:

```
Legend:  + = v#branch
------------------------------------------------------------------------
sweep      v#branch-2.00e+01             -1.00e+01                 0.00e+00
---------------------|------------------------|------------------------|
0.000e+00  0.000e+00 .                        .                        +
5.000e+00 -1.000e+00 .                        .                     +  .
1.000e+01 -2.000e+00 .                        .                   +    .
1.500e+01 -3.000e+00 .                        .                +       .
2.000e+01 -4.000e+00 .                        .              +         .
2.500e+01 -5.000e+00 .                        .           +            .
3.000e+01 -6.000e+00 .                        .         +              .
3.500e+01 -7.000e+00 .                        .      +                 .
4.000e+01 -8.000e+00 .                        .    +                   .
4.500e+01 -9.000e+00 .                        . +                      .
5.000e+01 -1.000e+01 .                        +                        .
5.500e+01 -1.100e+01 .                     +  .                        .
6.000e+01 -1.200e+01 .                   +    .                        .
6.500e+01 -1.300e+01 .                +       .                        .
7.000e+01 -1.400e+01 .              +         .                        .
7.500e+01 -1.500e+01 .           +            .                        .
8.000e+01 -1.600e+01 .         +              .                        .
8.500e+01 -1.700e+01 .      +                 .                        .
9.000e+01 -1.800e+01 .    +                   .                        .
9.500e+01 -1.900e+01 . +                      .                        .
1.000e+02 -2.000e+01 +                        .                        .
---------------------|------------------------|------------------------|
sweep      v#branch-2.00e+01             -1.00e+01                 0.00e+00
```

Trong cả hai định dạng output, cột số bên trái (left-hand) biểu thị điện áp pin ở mỗi khoảng, khi nó tăng từ 0 volt lên 100 volt, mỗi lần 5 volt. Các số trong cột bên phải (right-hand) cho biết dòng điện của mạch ứng với mỗi điện áp đó. Hãy nhìn kỹ các số đó và bạn sẽ thấy mối quan hệ tỷ lệ giữa mỗi cặp: Ohm’s Law (I=E/R) đúng trong mọi trường hợp, mỗi giá trị dòng điện bằng 1/5 giá trị điện áp tương ứng, vì điện trở mạch đúng bằng 5 Ω. Một lần nữa, các số âm cho dòng điện trong phân tích SPICE này chủ yếu là một đặc điểm kỳ quặc. Chỉ cần để ý tới giá trị tuyệt đối của mỗi số trừ khi có ghi khác.

Thậm chí có một số chương trình máy tính có thể thông dịch và chuyển dữ liệu không phải đồ hoạ (non-graphical) do SPICE xuất ra thành đồ thị. Một trong các chương trình này tên là *Nutmeg*, và output của nó trông đại khái như thế này:

![](images/p086_1.png)

Hãy để ý cách Nutmeg vẽ điện áp resistor `v(1)` (điện áp giữa node 1 và điểm tham chiếu ngầm định là node 0) thành một đường có độ dốc dương (từ dưới-trái lên trên-phải, lower-left to upper-right).

Việc bạn có bao giờ thành thạo SPICE hay không chẳng liên quan tới việc nó được dùng trong cuốn sách này. Tất cả những gì quan trọng là bạn hiểu được các con số có ý nghĩa gì trong một báo cáo do SPICE tạo ra (SPICE-generated). Trong các ví dụ tiếp theo, tôi sẽ cố hết sức chú giải các kết quả số của SPICE để loại bỏ mọi nhầm lẫn, và khai mở sức mạnh của công cụ tuyệt vời này để giúp bạn hiểu hành vi của mạch điện.

## 2.10 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Larry Cramblett** (20 tháng 9 năm 2004): phát hiện lỗi in nghiêm trọng trong mục ”Nonlinear conduction” (Dẫn điện phi tuyến).

**James Boorn** (18 tháng 1 năm 2001): phát hiện lỗi cấu trúc câu và đề xuất sửa. Ngoài ra, phát hiện điểm khác biệt về yêu cầu cú pháp netlist giữa SPICE phiên bản 2g6 và phiên bản 3f5.

**Ben Crowell, Ph.D.** (13 tháng 1 năm 2001): góp ý cải thiện độ chính xác kỹ thuật của các định nghĩa *điện áp* và *điện tích*.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
