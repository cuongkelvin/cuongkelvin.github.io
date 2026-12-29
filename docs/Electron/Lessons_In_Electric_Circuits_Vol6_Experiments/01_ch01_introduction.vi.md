# Chương 1: GIỚI THIỆU (INTRODUCTION)

## 1.1 Điện tử học là một môn khoa học

Điện tử học là một môn khoa học, và hơn thế còn là một môn khoa học rất dễ tiếp cận. Với các lĩnh vực nghiên cứu khoa học khác, thông thường cần đến thiết bị đắt tiền để thực hiện bất kỳ thí nghiệm không tầm thường (non-trivial) nào. Điện tử học thì không như vậy. Nhiều khái niệm nâng cao có thể được khám phá bằng linh kiện và thiết bị tổng cộng chỉ dưới vài trăm đô la Mỹ. Điều này rất tốt, vì thí nghiệm thực hành (hands-on) là yếu tố sống còn để có được kiến thức khoa học về bất kỳ chủ đề nào.

Khi bắt đầu viết *Lessons In Electric Circuits*, ý định của tôi là tạo ra một cuốn giáo trình phù hợp để dùng ở bậc nhập môn đại học. Tuy nhiên, vì phần lớn tự học (self-taught) điện tử, tôi biết giá trị của một cuốn giáo trình tốt đối với những người chơi điện tử và những người thích thí nghiệm không theo học một khóa điện tử chính quy nào. Nhiều người đã quên mình dành thời gian và chuyên môn để giúp tôi học điện tử khi tôi còn trẻ, và ý định của tôi là tri ân sự giúp đỡ và tình thương của họ bằng cách trao lại cho thế giới những gì họ đã trao cho tôi.

Để một người tự học được một môn khoa học như điện tử, người đó phải tham gia thí nghiệm thực hành (hands-on). Kiến thức chỉ thu lượm từ sách vở có giá trị sử dụng hạn chế, nhất là trong các hoạt động khoa học. Nếu đóng góp của tôi cho xã hội muốn được trọn vẹn, tôi phải đưa vào một hướng dẫn thí nghiệm đi kèm (các) cuốn sách lý thuyết, để người tự học có một nguồn tài liệu dẫn đường cho những cuộc phiêu lưu thí nghiệm của mình.

Một khóa thí nghiệm chính quy cho việc học điện tử ở đại học đòi hỏi khối lượng công việc chuẩn bị khổng lồ, và thường phải được xây dựng quanh những linh kiện và thiết bị cụ thể để các thí nghiệm đủ chi tiết, với kết quả đủ chính xác để cho phép so sánh chặt chẽ giữa dữ liệu thí nghiệm và dữ liệu lý thuyết. Một quá trình đánh giá, được triển khai thông qua một giảng viên đủ năng lực, cũng là yếu tố sống còn để bảo đảm rằng một mức độ học tập nhất định đã đạt được. Đánh giá đồng cấp (so sánh kết quả thí nghiệm với công trình của người khác) là một thành phần quan trọng khác của việc học thí nghiệm ở bậc đại học (college-level), và giúp nâng cao chất lượng học tập. Vì tôi không thể đáp ứng các tiêu chí này qua phương tiện một cuốn sách, việc trình bày một khóa thí nghiệm hoàn chỉnh ở đây là không thực tế. Để giữ cho hướng dẫn thí nghiệm này có chi phí thấp (low-cost) ở mức hợp lý cho người làm theo, và thực tế khi phổ biến qua internet, tôi buộc phải thiết kế các thí nghiệm ở mức thấp hơn so với những gì người ta trông đợi ở một khóa thí nghiệm đại học.

Các thí nghiệm trong tập này bắt đầu ở mức phù hợp với người chưa có kiến thức điện tử nào, rồi tiến dần lên các mức cao hơn. Chúng chú trọng kiến thức định tính hơn kiến thức định lượng, mặc dù chúng có thể dùng làm khuôn mẫu cho các bài học chặt chẽ hơn. Nếu có phần nào của *Lessons In Electric Circuits* sẽ mãi ”chưa hoàn chỉnh,” thì đó chính là phần này: tôi hoàn toàn có ý định tiếp tục bổ sung thí nghiệm *ad infinitum* (mãi mãi) để cung cấp cho người thí nghiệm hay người chơi điện tử một kho ý tưởng phong phú để khám phá môn khoa học điện tử. Tập này của bộ sách cũng là tập dễ đóng góp nhất, dành cho những ai muốn giúp tôi cung cấp thông tin miễn phí cho những người đang học điện tử. Mô tả một hay hai thí nghiệm không đòi hỏi nỗ lực quá lớn, và tôi sẽ vui lòng đưa nó vào nếu bạn gửi email cho tôi, ghi nhận đầy đủ công sức của bạn. Xem Phụ lục 2 để biết chi tiết về việc đóng góp cho cuốn sách này.

Khi thực hiện các thí nghiệm này, cứ thoải mái khám phá bằng cách thử các cách lắp mạch và kỹ thuật đo khác nhau. Nếu có gì đó không hoạt động như sách mô tả, đừng bỏ cuộc! Nhiều khả năng đó là do một vấn đề đơn giản trong khâu lắp ráp (dây lỏng, sai giá trị linh kiện) hoặc khâu bố trí thiết bị đo. Tự mình vượt qua những vấn đề này có thể gây bực bội, nhưng kiến thức thu được khi tự ”troubleshooting” (dò lỗi) một mạch ít nhất cũng quan trọng ngang với kiến thức thu được từ một thí nghiệm chạy đúng. Đây là một trong những lý do quan trọng nhất khiến thí nghiệm là yếu tố sống còn trong việc học khoa học của bạn: những vấn đề thực tế mà bạn chắc chắn sẽ gặp khi thí nghiệm thách thức bạn phát triển kỹ năng giải quyết vấn đề (problem-solving) thực tiễn.

Trong nhiều thí nghiệm, tôi đưa ra mã linh kiện của hãng Radio Shack. Đây không phải là sự quảng bá cho Radio Shack, mà chỉ là một tham chiếu tiện lợi tới một công ty cung cấp linh kiện điện tử nổi tiếng (well-known) ở Bắc Mỹ. Nhiều khi, linh kiện chất lượng tốt hơn và giá thấp hơn có thể mua được qua các công ty đặt hàng qua thư (mail-order) và các nhà cung cấp khác ít tên tuổi hơn (lesser-known). Tôi đặc biệt khuyên người thí nghiệm nên có được một số linh kiện đắt tiền hơn như transformer (xem chương AC) bằng cách tháo lấy từ các thiết bị điện bị vứt bỏ, vì cả lý do kinh tế lẫn sinh thái.

Mọi thí nghiệm trong cuốn sách này đều được thiết kế với sự chú ý đến an toàn. Hầu như không thể bị điện giật hay tự làm mình bị thương bởi các thí nghiệm chạy bằng pin (battery-powered) hay các mạch điện áp thấp khác. Tuy nhiên, nguy hiểm *vẫn* tồn tại khi tự tay chế tạo bất cứ thứ gì. Ở chỗ nào một thí nghiệm có mức nguy hiểm cao hơn bình thường (greater-than-normal), tôi cố gắng hướng sự chú ý của người đọc vào đó. Tuy nhiên, thật không may là trong xã hội hay kiện tụng này, tôi cần phải khước từ mọi trách nhiệm pháp lý đối với kết quả của bất kỳ thí nghiệm nào được trình bày ở đây. Cả tôi lẫn bất kỳ người đóng góp nào đều không chịu trách nhiệm về thương tích do việc chế tạo hay sử dụng bất kỳ dự án nào trong số này, do người thí nghiệm xử lý sai (mis-handling) điện, hay do bất kỳ thao tác không an toàn nào khác dẫn đến thương tích. **Hãy tự chịu rủi ro khi thực hiện các thí nghiệm này!**

## 1.2 Bố trí một phòng thí nghiệm tại nhà

Để lắp các mạch được mô tả trong tập này, bạn sẽ cần một khu vực làm việc nhỏ, cùng với một vài dụng cụ và vật tư thiết yếu. Mục này mô tả cách bố trí một phòng thí nghiệm điện tử tại nhà.

### 1.2.1 Khu vực làm việc

Khu vực làm việc nên gồm một bàn thợ lớn, bàn làm việc hoặc cái bàn (tốt nhất là bằng gỗ) để lắp ráp mạch, với nguồn điện gia dụng (120 volt AC) sẵn sàng để cấp điện cho dụng cụ hàn, bộ nguồn và mọi thiết bị đo. Những chiếc bàn rẻ tiền dành cho máy tính dùng rất tốt cho mục đích này. Tránh dùng bàn có mặt kim loại (metal-surface), vì tính dẫn điện của mặt kim loại vừa tạo ra nguy cơ điện giật vừa gây khả năng rất rõ ràng xảy ra những ”ngắn mạch” ngoài ý muốn khi linh kiện của mạch chạm vào mặt bàn kim loại. Nên tránh mặt bàn bằng vinyl và nhựa vì chúng có khả năng sinh ra và tích trữ lượng lớn điện tích tĩnh điện (static-electric), có thể làm hỏng các linh kiện điện tử nhạy cảm. Ngoài ra, những vật liệu này dễ chảy khi tiếp xúc với mỏ hàn nóng và những giọt thiếc hàn nóng chảy.

Nếu không kiếm được bàn thợ có mặt gỗ (wooden-surface), bạn có thể biến bất kỳ loại bàn nào thành bàn thợ bằng cách đặt một tấm gỗ dán lên trên. Nếu khá thành thạo dụng cụ làm mộc, bạn có thể tự đóng bàn bằng gỗ dán và gỗ thanh 2x4.

Khu vực làm việc nên đủ sáng (well-lit) và thoải mái. Tôi đặt một chiếc radio nhỏ trên bàn thợ của mình để nghe nhạc hoặc tin tức khi thí nghiệm. Bàn thợ của tôi có một cụm ổ cắm và công tắc ”power strip” gắn ở mặt dưới, nơi tôi cắm mọi thiết bị 120 volt. Có một công tắc duy nhất để ngắt *toàn bộ* nguồn điện khi xảy ra ngắn mạch (short-circuit) ngoài ý muốn là rất tiện!

### 1.2.2 Dụng cụ

Công việc điện tử cơ bản cần một vài dụng cụ. Phần lớn các dụng cụ này rẻ và dễ kiếm. Nếu muốn giữ chi phí thấp nhất có thể, bạn có thể tìm chúng ở các cửa hàng đồ cũ và tiệm cầm đồ trước khi mua đồ mới. Như bạn có thể thấy qua các bức ảnh, một số dụng cụ của tôi khá cũ nhưng dù vậy vẫn hoạt động tốt.

Trước hết và quan trọng nhất trong bộ dụng cụ của bạn là một multimeter. Đây là một dụng cụ điện được thiết kế để đo điện áp, dòng điện, điện trở, và thường cả các đại lượng khác nữa. Multimeter được sản xuất ở cả dạng *digital* lẫn *analog*. Multimeter digital được ưa chuộng cho công việc đòi hỏi độ chính xác, nhưng meter analog cũng hữu ích để có được hiểu biết trực quan về độ nhạy và thang đo của dụng cụ.

Multimeter digital của tôi là một chiếc Fluke model 27, mua năm 1987:

**Multimeter digital**

![](images/p012_1.png)

Phần lớn multimeter analog bán hiện nay khá rẻ, và không nhất thiết là dụng cụ đo chính xác. Tôi khuyên nên có cả hai loại meter digital và analog trong bộ dụng cụ, chi càng ít tiền càng tốt cho multimeter analog và đầu tư vào một multimeter digital chất lượng tốt (good-quality) (tôi rất khuyên dùng hãng Fluke).

======================================

Một dụng cụ đo mà tôi thấy không thể thiếu trong công việc ở nhà là *bộ dò điện áp nhạy* (sensitive voltage detector), hay *bộ dò âm thanh nhạy* (sensitive audio detector), được mô tả trong hai thí nghiệm gần như giống hệt nhau ở hai chương của tập sách này. Nó chẳng qua chỉ là một bộ tai nghe âm thanh được làm nhạy hơn, có gắn một bộ suy giảm (núm chỉnh âm lượng) và các diode hạn chế để giới hạn cường độ âm thanh khi tín hiệu mạnh. Mục đích của nó là báo bằng âm thanh sự có mặt của các tín hiệu điện áp cường độ thấp (low-intensity), DC hoặc AC. Khi không có oscilloscope, đây là một dụng cụ vô cùng giá trị, vì nó cho phép bạn *nghe* một tín hiệu điện tử, và qua đó xác định phần nào bản chất của nó. Hiếm có dụng cụ nào mang lại sự thấu hiểu trực quan về tần số và biên độ như thế này! Tôi nêu cách dùng nó trong nhiều thí nghiệm của tập này, vì vậy tôi đặc biệt khuyến khích bạn tự làm một bộ. Chỉ đứng sau multimeter, nó là thiết bị đo hữu ích nhất trong bộ sưu tập của người thí nghiệm điện tử ít tiền.

**Bộ dò điện áp/âm thanh nhạy**

![](images/p012_2.png)

Như bạn có thể thấy, tôi làm bộ dò của mình bằng linh kiện phế liệu (hộp công tắc/ổ cắm điện gia dụng làm vỏ, một đoạn dây đèn màu nâu làm dây đo). Ngay cả một số linh kiện bên trong cũng được tận dụng từ phế liệu (transformer hạ áp (step-down) và jack tai nghe được tháo từ một chiếc radio cũ, mua ở tình trạng không hoạt động (non-working) từ một cửa hàng đồ cũ). Toàn bộ, kể cả bộ tai nghe mua lại đồ cũ (second-hand), tốn không quá $15 để làm. Tất nhiên, người ta có thể cẩn thận hơn nhiều khi chọn vật liệu chế tạo (hộp kim loại, cáp que đo có bọc chống nhiễu), nhưng điều đó có lẽ sẽ không cải thiện đáng kể hiệu năng của nó.

Linh kiện duy nhất có ảnh hưởng lớn nhất đến độ nhạy của bộ dò là bộ tai nghe: nói chung, chỉ số ”dB” của tai nghe càng cao thì chúng càng hoạt động tốt cho mục đích này. Vì tai nghe không cần sửa đổi để dùng trong mạch bộ dò, và có thể rút ra khỏi nó, bạn có thể biện minh cho việc mua một bộ tai nghe đắt hơn, chất lượng cao (high-quality) bằng cách dùng chúng như một phần của hệ thống giải trí gia đình (âm thanh/video).

======================================

Cũng thiết yếu là một *solderless breadboard* (breadboard không cần hàn), đôi khi được gọi là *prototyping board*, hay *protoboard*. Thiết bị này cho phép bạn nhanh chóng nối các linh kiện điện tử với nhau mà không phải hàn các chân linh kiện và dây dẫn lại với nhau.

**Solderless breadboard**

![](images/p013_1.png)

======================================

Khi làm việc với dây dẫn, bạn cần một dụng cụ để ”tuốt” lớp cách điện bằng nhựa ở hai đầu sao cho lộ ra kim loại đồng trần. Dụng cụ này được gọi là *kìm tuốt dây* (wire stripper), và nó là một dạng kìm đặc biệt có vài lỗ có cạnh sắc như dao (knife-edged) ở vùng hàm, với kích thước vừa đúng để cắt xuyên lớp cách điện bằng nhựa mà không cắt vào lõi đồng, cho nhiều cỡ dây khác nhau, hay *gauge*. Ở đây là hai cỡ kìm tuốt dây khác nhau:

**Kìm tuốt dây**

![](images/p014_1.png)

======================================

Để tạo các kết nối nhanh, tạm thời giữa một số linh kiện điện tử, bạn cần *dây jumper* có kẹp nhỏ hình ”hàm cá sấu” (alligator-jaw) ở mỗi đầu. Có thể mua loại làm sẵn, hoặc tự lắp từ kẹp và dây.

**Dây jumper (loại Radio Shack bán)**

![](images/p014_2.png)

**Dây jumper (tự làm (home-made))**

![](images/p014_3.png)

Dây jumper tự làm (home-made) với kẹp cá sấu lớn, không cách điện (kim loại trần) vẫn dùng được miễn là cẩn thận tránh mọi sự tiếp xúc ngoài ý muốn giữa các kẹp trần với bất kỳ dây hay linh kiện nào khác. Để dùng trong các mạch breadboard chật chội, dây jumper có kẹp cách điện bọc cao su (rubber-covered) như dây jumper của Radio Shack trong hình được ưa chuộng hơn nhiều.

======================================

*Kìm mũi nhọn (Needle-nose pliers)* được thiết kế để kẹp các vật nhỏ, và đặc biệt hữu ích để ấn dây vào các lỗ breadboard cứng.

**Kìm mũi nhọn (Needle-nose pliers)**

![](images/p015_1.png)

======================================

Không bộ dụng cụ nào là hoàn chỉnh nếu thiếu tua vít, và tôi khuyên nên có một cặp bổ sung cho nhau (dẹt 3/16 inch và Phillips số #2) làm điểm khởi đầu cho bộ sưu tập của bạn. Về sau bạn có thể thấy hữu ích khi đầu tư một bộ *tua vít thợ kim hoàn* (jeweler’s screwdrivers) để làm việc với các con vít rất nhỏ và các vít chỉnh có đầu vít (screw-head).

**Tua vít**

![](images/p015_2.png)

======================================

Với các dự án lắp ráp hay sửa chữa bo mạch in (printed-circuit), một mỏ hàn nhỏ và một cuộn thiếc hàn ”lõi nhựa thông” (rosin-core) là những dụng cụ thiết yếu. Tôi khuyên dùng mỏ hàn 25 watt, không lớn hơn khi làm bo mạch in, và loại thiếc hàn mảnh nhất mà bạn tìm được. *Không dùng thiếc hàn ”lõi axit” (acid-core)!* Thiếc hàn lõi axit (Acid-core) dành để hàn ống đồng (đường ống nước), nơi một lượng nhỏ axit giúp làm sạch tạp chất trên bề mặt đồng và tạo mối nối chắc hơn. Nếu dùng cho công việc điện, axit còn sót lại sẽ làm dây bị ăn mòn. Ngoài ra, bạn nên tránh thiếc hàn có chứa kim loại *chì*, thay vào đó hãy chọn thiếc hàn hợp kim bạc (silver-alloy). Nếu bạn chưa đeo kính, rất nên đeo một cặp kính bảo hộ khi hàn, để tránh những mẩu thiếc hàn nóng chảy vô tình bắn vào mắt nếu một sợi dây bật ra khỏi mối hàn trong lúc hàn và hất các mẩu thiếc về phía bạn.

**Mỏ hàn và thiếc hàn (”lõi nhựa thông”)**

![](images/p016_1.png)

======================================

Các dự án cần nối các dây lớn bằng cách hàn sẽ đòi hỏi một nguồn nhiệt mạnh hơn mỏ hàn 25 watt. *Súng* hàn là một lựa chọn thực tế.

**Súng hàn**

![](images/p016_2.png)

======================================

Dao, cũng như tua vít, là dụng cụ thiết yếu cho mọi loại công việc. Vì lý do an toàn, tôi khuyên dùng dao ”rọc giấy” (utility knife) có lưỡi rút vào được. Những con dao này cũng có ưu điểm là có thể thay lưỡi.

**Dao rọc giấy**

![](images/p017_1.png)

======================================

Các loại kìm khác ngoài loại mũi nhọn (needle-nose) hữu ích cho việc lắp và tháo khung vỏ thiết bị điện tử. Hai loại tôi khuyên dùng là kìm *khớp trượt* (slip-joint) và kìm *khớp điều chỉnh* (adjustable-joint) (”Channel-lock”).

**Kìm khớp trượt (Slip-joint pliers)**

![](images/p017_2.png)

**Kìm khớp điều chỉnh (Adjustable-joint pliers)**

![](images/p017_3.png)

======================================

Việc khoan có thể cần thiết khi lắp ráp các dự án lớn. Mặc dù máy khoan điện dùng tốt, tôi thấy rằng một chiếc khoan tay quay (hand-crank) đơn giản khoan xuyên nhựa, gỗ và hầu hết kim loại rất tốt. Nó chắc chắn an toàn hơn và êm hơn máy khoan điện, và rẻ hơn khá nhiều.

**Khoan tay**

![](images/p018_1.png)

Như độ mòn trên chiếc khoan cho thấy, đây là dụng cụ được dùng thường xuyên (often-used) trong nhà tôi!

======================================

Một số thí nghiệm sẽ cần một nguồn tín hiệu điện áp tần số âm thanh (audio-frequency). Thông thường, loại tín hiệu này được tạo ra trong phòng thí nghiệm điện tử bởi một thiết bị gọi là *signal generator* hay *function generator*. Dù việc tự chế tạo một thiết bị như vậy không phải là không thể (cũng chẳng khó!), nó thường cần dùng oscilloscope để tinh chỉnh (fine-tune), và oscilloscope thường vượt ngoài khả năng ngân sách của người thí nghiệm tại nhà. Một lựa chọn thay thế tương đối rẻ cho signal generator thương mại là một *bàn phím điện tử* (electronic keyboard) loại nhạc cụ. Bạn không cần là nhạc sĩ để vận hành nó cho mục đích tạo tín hiệu âm thanh (chỉ cần nhấn bất kỳ phím nào!), và có thể mua chúng khá dễ dàng ở các cửa hàng đồ cũ (second-hand) với giá thấp hơn đáng kể so với hàng mới. Tín hiệu điện tử do bàn phím tạo ra được dẫn tới mạch của bạn qua một cáp tai nghe cắm vào jack ”headphones”. Chi tiết hơn về việc dùng ”Bàn phím nhạc làm Signal Generator” có trong thí nghiệm cùng tên ở chương 4 (AC).

### 1.2.3 Vật tư

Dây dùng trên solderless breadboard phải là dây đồng lõi đặc cỡ 22 (22-gauge). Các cuộn dây này có bán ở cửa hàng linh kiện điện tử và một số cửa hàng kim khí, với nhiều màu vỏ cách điện khác nhau. Màu vỏ cách điện không ảnh hưởng đến hiệu năng của dây, nhưng các màu khác nhau đôi khi hữu ích để ”mã hóa màu” (color-coding) chức năng của dây trong một mạch phức tạp.

**Cuộn dây đồng lõi đặc cỡ 22 (22-gauge)**

![](images/p019_1.png)

Lưu ý rằng khoảng 1/4 inch cuối của sợi dây đồng thò ra khỏi cuộn đã được ”tuốt” lớp cách điện bằng nhựa.

======================================

Một lựa chọn thay thế cho việc lắp mạch trên solderless breadboard là *quấn dây (wire-wrap)*, trong đó dây đồng lõi đặc cỡ 30 (30-gauge) (rất mảnh!) được quấn chặt quanh chân các linh kiện cắm xuyên qua lỗ của một tấm bo sợi thủy tinh. Không cần hàn, và các mối nối tạo ra ít nhất cũng bền như mối hàn, có lẽ còn hơn. Việc quấn dây (Wire-wrapping) cần một cuộn dây rất mảnh này và một dụng cụ quấn đặc biệt, loại đơn giản nhất trông giống một cái tua vít (screw-driver) nhỏ.

**Dây quấn (Wire-wrap) và dụng cụ quấn**

![](images/p019_2.png)

======================================

Dây lớn (cỡ 14 và lớn hơn) có thể cần thiết để làm các mạch mang dòng điện đáng kể. Dù dây điện cỡ gần như bất kỳ đều có thể mua theo cuộn, tôi đã tìm được một nguồn dây đồng bện (mềm) rất rẻ, có bán ở mọi cửa hàng kim khí: dây nối dài rẻ tiền. Thường gồm ba dây màu trắng, đen và xanh lá, dây nối dài thường được bán với giá thấp hơn giá bán lẻ của riêng phần dây cấu thành. Điều này càng đúng nếu dây được mua khi giảm giá! Ngoài ra, một dây nối dài cung cấp cho bạn một cặp đầu nối 120 volt: đực (phích cắm) và cái (ổ cắm) có thể dùng cho các dự án chạy bằng 120 volt.

**Dây nối dài, còn trong bao bì**

![](images/p020_1.png)

Để lấy dây ra, hãy cẩn thận cắt bỏ lớp cách điện bằng nhựa bên ngoài bằng dao rọc giấy. Khi đã quen tay, bạn có thể thấy mình bóc được lớp cách điện bên ngoài bằng cách rạch một đường ngắn ở một đầu cáp, rồi một tay nắm các sợi dây, tay kia nắm lớp cách điện và kéo chúng tách ra. Tất nhiên cách này tốt hơn nhiều so với rạch dọc toàn bộ chiều dài lớp cách điện bằng dao, vì lý do an toàn lẫn để tránh làm rách lớp cách điện của từng sợi dây.

======================================

Trong quá trình lắp nhiều mạch, bạn sẽ tích lũy một lượng lớn linh kiện nhỏ. Một cách để giữ các linh kiện này ngăn nắp là cất chúng trong một hộp ”phân ngăn” bằng nhựa giống loại dùng đựng đồ câu cá.

**Hộp linh kiện**

![](images/p020_2.png)

Trong hình chụp một hộp linh kiện của tôi, bạn có thể thấy rất nhiều resistor 1/8 watt, transistor, diode, và thậm chí vài integrated circuit 8 chân (8-pin) (”chip”). Nhãn cho từng ngăn được viết bằng bút mực không phai.

## 1.3 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Michael Warner** (9 tháng 4 năm 2002): Gợi ý một mục mô tả việc bố trí phòng thí nghiệm tại nhà.
