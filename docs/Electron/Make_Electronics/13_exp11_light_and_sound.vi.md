# Thí nghiệm 11: Ánh sáng và âm thanh

Hầu như mọi cuốn sách nhập môn về điện tử đều có một mạch nhấp nháy (flasher). Làm cho LED nhấp nháy không đặc biệt hấp dẫn, nhưng thực ra có những lý do chính đáng để đưa nó vào: Output có ngay lập tức, và một mạch nhấp nháy khiêm tốn có thể dẫn đến những thứ lớn hơn.

Chính xác là những thứ gì? Trong thí nghiệm này, bạn sẽ đi từ LED nhấp nháy đến một output âm thanh nghe như còi báo động ô tô. Và sau đó, bạn có tin rằng mình có thể chỉnh nó để mô phỏng tiếng chim hót không?

Khi viết ấn bản thứ ba này của *Make: Electronics*, câu hỏi duy nhất của tôi là nên đưa vào *loại* mạch nhấp nháy nào. Tôi muốn một mạch dễ lắp và dễ hiểu nhất có thể, nhưng khi tìm hiểu sâu hơn nhiều mạch khác nhau, tôi thấy một số mạch thất thường và không phải lúc nào cũng bắt đầu nhấp nháy, trong khi số khác dùng inductor, thứ mà tôi chưa muốn giải thích cho đến Phần Năm. Vài mạch dùng programmable unijunction transistor, loại gần như lỗi thời và có tương lai bấp bênh, và nhiều mạch dùng chip mà tôi chưa muốn bàn cho đến Phần Bốn.

![](images/fig200.png)

*Hình 11-1. Một mạch astable multivibrator phổ biến, trông đơn giản nhưng thường bị hiểu sai.*

Cuối cùng tôi quay lại đúng mạch đã dùng trong Ấn bản thứ Hai, vì nó đáng tin cậy và linh hoạt. Một số người đọc thấy nó khó hiểu, nên lần này tôi đã thêm nhiều giải thích hơn.

**Bạn sẽ cần:**

- Breadboard, hookup wire, kìm cắt dây, kìm tuốt dây, multimeter, như trước.

- Transistor: 2N3904 (6).

- Pin 9V và connector tuỳ chọn (1).

- Resistor: 100 ohm (1), 470 ohm (1), 1K (1), 4.7K (4), 10K (1), 47K (2), 470K (2).

- Capacitor: 10nF (3), 1µF (2, nên dùng ceramic), 47µF (2, tuỳ chọn).

- LED thông dụng (2).

- Tactile switch (2).

- Speaker nhỏ, 8-ohm (1).

## Multivibrator bị hiểu sai

Mạch nhấp nháy đôi khi được gọi là *oscillator* (bộ dao động), dù gọi vậy không hoàn toàn chính xác, vì output của một oscillator lẽ ra phải thay đổi mượt mà theo một đường cong gọi là *sóng sin* (sine wave).

Mạch nhấp nháy có output bật tắt được gọi đúng tên là *astable multivibrator*. Tên dài dòng thật, nhưng bạn có thể thấy nó hợp lý: Output không ổn định (not stable), và nó dao động (vibrate).

Hãy thử dùng cụm tìm kiếm này trên mạng:

```
transistor astable multivibrator
```

Lướt qua các hình ảnh, và bạn sẽ thấy hơn 100 phiên bản của mạch trong Hình 11-1. Đi kèm các schematic trên mạng, bạn sẽ thấy mô tả cách mạch hoạt động—nhưng có một điều kỳ lạ. Ít người nhắc đến dòng điện dịch, vốn là điều cơ bản, như bạn sẽ sớm thấy. (May mắn là bạn đã có cơ hội quan sát nó trong Thí nghiệm 9.)

![](images/fig201.png)

*Hình 11-2. Bố trí breadboard cho một astable multivibrator dùng LED làm output.*

Trước tiên, bạn cần đảm bảo mạch multivibrator hoạt động. Trong Hình 11-1 tôi đã đặt nhãn cho các linh kiện để có thể dễ dàng nhắc đến chúng. Trong Hình 11-2 tôi đã cho thấy cách đặt chúng trên breadboard, và trong Hình 11-3 bạn sẽ thấy hình nhìn xuyên thấu x-ray có ghi giá trị linh kiện.

Hãy đặc biệt cẩn thận đặt chúng chính xác, và đếm lỗ trên breadboard để mọi thứ đúng y như vậy.

So sánh bố trí breadboard với schematic trong Hình 11-1, và bạn sẽ thấy các kết nối là như nhau. Tôi đã dùng ceramic capacitor, nhưng bạn có thể dùng electrolytic capacitor miễn là đặt chúng đúng chiều như trong Hình 11-1. Tôi sẽ giải thích thêm về việc dùng electrolytic trong mạch này ở phần sau.

Trong Hình 11-3, hãy để ý rằng các linh kiện ở bên trái board có cùng giá trị với các linh kiện bên phải, chỉ khác là chúng được sắp xếp theo kiểu đối xứng gương (mirror-image). Trong Hình 11-1 tôi dùng chữ r viết thường (lower-case) cho r1 và r2 để nhắc bạn rằng các resistor này có giá trị tương đối thấp 4.7K trong khi R1 và R2 mỗi chiếc 470K. Đừng nhầm lẫn chúng!

![](images/fig202.png)

*Hình 11-3. Phiên bản x-ray của hình nhìn breadboard từ phiên bản trong Hình 11-2.*

Nhân tiện, khi dùng nhãn, người ta thường đánh dấu LED bằng chữ D, vì chúng là một loại diode. Transistor được đánh dấu bằng chữ Q, có lẽ vì các transistor đời đầu đóng trong vỏ nhôm nhỏ có một cái tai chìa ra khiến chúng trông giống chữ Q.

Khi bạn giữ nút, các LED sẽ thay phiên nhấp nháy, lặp lại với tốc độ nhanh hơn một lần mỗi giây một chút.

Vì mạch này tinh tế hơn một chút so với các mạch khác bạn đã lắp, tôi sẽ dừng lại một lát để đưa vài lời khuyên về cách xử lý tình huống bực mình khi các linh kiện cứ nằm im không làm gì. Điều này thỉnh thoảng xảy ra với tất cả chúng ta, nhưng có những chiến lược đối phó đã được kiểm chứng (well-established).

## Làm gì khi mạch không chạy

**1 . Hãy cố kiên nhẫn. Bạn càng bực bội và nản lòng**

thì càng ít có khả năng nhận ra vấn đề. Đừng coi mạch là kẻ thù đang cố phá hỏng cuộc đời bạn. Hãy coi nó là một người bạn chỉ cần được hướng dẫn một chút.

**2. Đừng chỉ ngồi nhìn chằm chằm vào nó. Hãy xem xét các**

linh kiện từ mọi góc độ. Nhấc breadboard lên, đưa sát mắt, và nhìn dọc theo từng hàng lỗ để kiểm tra chính xác chỗ cắm của mọi lead.

**3. Dùng một loại kính lúp nào đó. Cá nhân tôi giữ**

thêm một cặp kính cho công việc cực cận cảnh, và tôi cũng có một kính lúp đeo đầu (head-mounted) loại như trong Hình 12-11. Một lựa chọn khác có thể hữu ích là đặt camera điện thoại ở chế độ chụp cận cảnh, và dùng màn hình như màn hình kính hiển vi.

**4. Luôn dùng đèn bàn. Thực ra, tốt hơn nữa, dùng hai chiếc,**

chiếu từ hai hướng ngược nhau để các chi tiết không bị mất trong bóng tối.

**5. Scan hoặc chụp ảnh sơ đồ breadboard trong cuốn**

sách này, và in một bản lớn hơn. Nếu bạn in phiên bản phóng to của riêng mình, bạn có thể đánh dấu bằng bút để kiểm tra từng linh kiện bạn lắp.

**6. Xác minh mọi giá trị. Nếu bạn nhầm vàng với nâu khi**

nheo mắt nhìn các vạch trên resistor, bạn có thể dùng phải một giá trị cao hơn, hoặc thấp hơn, 1,000 lần so với giá trị yêu cầu. Lý tưởng nhất là bạn nên kiểm tra giá trị từng linh kiện bằng meter ngay trước khi cắm nó vào board. Làm vậy nhanh hơn là rút linh kiện ra để kiểm tra sau.

Đọc kỹ số nhận diện trên transistor, và cũng dùng meter để kiểm tra chúng. Có thể bạn đã làm hỏng một transistor mà không nhận ra.

**7. Kiểm tra mức tiêu thụ dòng điện. Đặt meter**

đo mA và mắc nó giữa phía dương của pin và bus dương trên breadboard. Nếu một lỗi đi dây đã tạo ra ngắn mạch, bạn sẽ thấy số đọc cao trên meter. Mạch này nên dùng dưới 50mA.

**8. Kiểm tra điện áp quanh board. Kẹp cố định lead**

đen của meter vào phía âm của nguồn, bằng một test lead kẹp cá sấu. Rồi đặt meter đo điện áp DC và chạm probe đỏ khắp board trong khi mạch đang được cấp nguồn. Bất kỳ vị trí nào có điện áp gần bằng không (near-zero) đều có thể cho thấy một kết nối kém. Khi dùng pin, nhớ kiểm tra xem nó còn tốt không.

**9. Đừng nhất thiết tin breadboard của bạn. Một chiếc rẻ tiền**

có thể có các kẹp bên trong không đáng tin cậy, nhất là nếu trước đó bạn đã ấn dây đường kính lớn (large-diameter) vào chúng.

**10. Nếu vẫn không tìm ra lỗi, hãy đứng dậy và đi chỗ khác.**

Rất thường xuyên, nếu bạn nghỉ một lát rồi quay lại, bạn sẽ nhận ra lỗi ngay lập tức.

Có lẽ tất cả những lời khuyên này có vẻ hơi hiển nhiên—nhưng hầu như ai cũng có lúc quên làm những điều hiển nhiên.

## Bên trong các dây dẫn

Để bắt đầu tìm hiểu điều gì đang xảy ra trong mạch này, hãy quay lại schematic trong Hình 11-1 và bắt đầu bằng việc tự hỏi, trong hoàn cảnh nào thì D1 sẽ sáng? Dòng điện phải chạy qua nó rồi tìm đường xuống negative ground. Nó sẽ đi qua D1, rồi resistor r1, và rồi phải đi qua transistor Q1.

Trong hoàn cảnh nào thì Q1 sẽ dẫn dòng điện? Khi base của nó lên cao hơn 0.7V so với emitter, vốn được nối với negative ground.

Base của Q1 lấy điện áp từ đâu? Nó được cấp qua R2, nhưng có một vướng mắc: Đầu dưới của R2 cũng được nối với C2, và khi bạn mới bật nguồn, C2 chưa có điện tích nào. Vậy, dòng điện sẽ ùa vào C2 trước, cho đến khi điện áp tăng lên 0.7V, mức mà base của Q1 cần. Rồi Q1 sẽ bắt đầu dẫn, và D1 sẽ sáng.

Giờ, vì đây là một mạch đối xứng, điều tương tự cũng đang xảy ra ở phía bên kia. Vì các linh kiện ở hai bên mạch có giá trị giống hệt nhau, tại sao cả hai LED không sáng cùng lúc?

Và—còn một câu hỏi khác. Cái gì làm chúng tắt?

Điều này đòi hỏi xem xét chi tiết hơn, nên tôi sẽ minh họa hoạt động qua năm bước đơn giản hoá, bắt đầu với Bước 0 ở trang sau. Tôi gọi nó là Bước 0 vì đây là cách tôi hình dung mạch ở khoảnh khắc sau khi bạn cấp nguồn nhưng trước khi nó thực sự bắt đầu nhấp nháy các LED luân phiên.

Tôi đã dùng màu sắc để biểu thị điện áp theo một cách không theo quy ước, vì tôi hy vọng điều này sẽ làm rõ tình hình. Ngoài ra tôi tô màu xanh lá cho mỗi transistor khi nó đang cho dòng điện đi qua, để trong suốt (màu nền) khi nó ở trạng thái “off”.

Tôi đã đặt nhãn cho các bản cực bên trong capacitor vì tôi sẽ cần nhắc đến chúng. C1L là bản cực trái trong capacitor C1, C1R là bản cực phải bên trong C1, v.v.

![](images/fig203.png)

*Hình 11-4. Trạng thái của mạch khi được bật.*

Ở Bước 0, C1R và C2L đã có một lát để bắt đầu nạp qua R1 và R2, nên điện áp trên chúng gần bằng nhau—khoảng 0.7V. Nhưng, vì những sai khác nhỏ trong quá trình sản xuất, không có hai linh kiện nào giống hệt nhau. Một resistor sẽ có giá trị thấp hơn chiếc kia một chút xíu, một capacitor sẽ nạp nhanh hơn chiếc kia một chút xíu, và lần này tôi hình dung rằng C2L đã đạt mức ổn định 0.7V sớm hơn C1R một khoảnh khắc. Đây là lý do kết nối với C2L giờ “ổn định” trong khi điện áp của C1R đang “tăng”. Kết quả là Q1 đã bắt đầu cho dòng điện đi qua trong khi Q2 vẫn đang chặn dòng điện. Giờ bạn thấy tại sao một LED bật trước LED kia.

Vì Q1 đang dẫn, điện áp trên collector của nó gần thấp bằng điện áp trên emitter. Do đó mọi điện áp trên C1L đã thoát qua Q1. D1 đang sáng vì dòng điện đi qua nó và r1, xuống qua Q1 tới negative ground. Đây là một tình huống ổn định.

Ở nửa right-hand của mạch, Q2 chưa bắt đầu dẫn. Vì điện áp ở hai phía của D2 xấp xỉ bằng nhau, diode vẫn tối.

Phần chuẩn bị là vậy. Giờ hãy nhìn Bước 1 trong Hình 11- 5. Điện áp trên base của Q2 cuối cùng đã đạt 0.7V, nên transistor này bắt đầu dẫn. Do đó D2 giờ đang sáng, nhưng toàn bộ điện áp trên C2R đã bị đổ qua Q2. Khi bạn thay đổi điện áp rất nhanh ở một phía của capacitor, phía kia thay đổi một lượng gần bằng như vậy—do dòng điện dịch. Điều này đúng dù điện áp tăng đột ngột (như bạn đã thấy trong Thí nghiệm 9) hay khi nó giảm đột ngột. Ở đây, C2R giảm từ khoảng 9V xuống gần 0V. Điều này khiến C2L giảm một lượng bằng như vậy, từ khoảng 0.7V xuống *âm* 8V.

Nhưng—làm sao ta có thể có điện áp dưới không?

Dễ thôi! Trong pin của bạn, 9V là *hiệu* giữa hai phía, bị giới hạn bởi các phản ứng hoá học. Gọi phía dương là 9V và phía âm là 0V cho tiện, nhưng điều này chỉ có nghĩa là có nhiều electron hơn ở phía 0V. Đó là một *hiệu điện thế*. Nó không có nghĩa phía 0V của pin là “âm nhất” mà nó có thể có.

Vì C2L được đấu với base của Q1, điện áp thấp đột ngột trên C2L ảnh hưởng đến transistor, và tắt nó. Điện áp dương nhanh chóng tích tụ trên C1L, vì giờ nó không còn chỗ nào khác để đi. Khi quá trình đó hoàn tất, D1 có điện áp dương ở cả hai lead, nên nó tối.

Đến đây hoàn tất Bước 1 của chuỗi.

Ở Bước 2, khoảng một phần tư giây (quarter-second) sau, mọi thứ vẫn như cũ ở phía trái của mạch, nhưng ở phía phải, C2 đang hồi phục sau trải nghiệm điện áp âm (negative voltage) đau thương. Dòng điện đã chạy vào C2L qua R2, nên C2L đã tăng từ khoảng -8V lên khoảng 0V, và điện áp này vẫn đang tăng, dù chưa đủ cao để bật Q1.

Ở Bước 3, C2L cuối cùng đã leo trở lại 0.7V, và việc này bật Q1. Việc này đổ toàn bộ điện tích dương từ C1L xuống ground, nên giờ đến lượt C1 chịu sự sụt giảm điện áp nghiêm trọng. Điều này ép C1R xuống khoảng -8V, làm tắt Q2, và bạn có thể thấy tình huống ở Bước 3 là hình ảnh phản chiếu của Bước 1.

Ở Bước 4, C1R hồi phục và tăng lên 0V, chưa đủ cao để kích hoạt lại Q2, nhưng chẳng bao lâu nó sẽ đạt 0.7V—và toàn bộ chuỗi sẽ quay vòng lại Bước 1.

![](images/fig204.png)

*Hình 11-5, 11-6, 11-7 và 11-8.*

![](images/fig205.png)

*Hình 11-9. Ảnh chụp màn hình oscilloscope trong lúc mạch nhấp nháy hoạt động.*

Bạn có thể thấy khái niệm dòng điện dịch là thiết yếu ở đây. Vì hầu hết các lời giải thích không nhắc đến nó, đó là lý do tôi coi đây là Mạch Bị Hiểu Sai Nhiều Nhất.

Tôi chỉ nên thêm một lưu ý. Tôi đã đơn giản hoá tình huống khi mô tả cách mạch bắt đầu nhấp nháy. Trước lần nhấp nháy đầu tiên nhìn thấy được, oscilloscope cho thấy có những dao động rất nhỏ xảy ra quá nhanh để bạn thấy trên các LED. Các capacitor thay phiên nhau cho đến khi cuối cùng một chiếc đạt 9V. Dù vậy, nguyên lý cơ bản của mạch là như tôi đã mô tả.

## Các con số

Hiểu điện tử sẽ dễ hơn biết bao nếu dây dẫn trong suốt và electron hiện ra như những chấm xanh nhỏ chạy khắp nơi. Tiếc là điều này không thể xảy ra, nhưng oscilloscope giúp tiết lộ điều gì đang diễn ra. Multimeter của bạn mất khoảng một giây để lấy mẫu và hiển thị một điện áp, nhưng oscilloscope cho thấy điều gì đang xảy ra bằng cách lấy mẫu mạch hàng nghìn lần mỗi giây (hoặc hơn).

Chiếc tôi dùng chỉ có hai probe, nhưng tôi kẹp cố định một probe vào C1L rồi di chuyển probe kia sang C1R, rồi C2L, rồi C2R, lưu một loạt ảnh chụp màn hình. Tôi xếp chồng các ảnh trong Photoshop để tạo Hình 11-9.

Mỗi đường cong trong hình này cho thấy điện áp trên một bản cực của capacitor, và bạn có thể thấy các bước tôi đánh số 1 đến 4 ở trang trước khớp với các mũi tên đánh số và đường nét đứt tôi đã thêm vào ảnh chụp oscilloscope trong Hình 11-9.

Ở Bước 3, hãy để ý cách sự sụt đột ngột từ gần 9V xuống gần 0V trên đường cong xanh dương ép điện áp trên C1R xuống minus-8V, đúng như tôi đã mô tả. Điều tương tự xảy ra giữa C2R và C2L.

Những điện áp âm này dẫn đến vài hệ quả thú vị.

Thứ nhất, bạn có thể thắc mắc làm sao electrolytic capacitor có thể được dùng—nhưng hãy nhớ, capacitor có cực tính chỉ đòi hỏi điện áp trên một bản cực cao hơn *tương đối* so với bản cực kia. Trong các đường vẽ của scope, bạn có thể thấy đường cong xanh dương hầu như luôn ở điện áp cao hơn so với đường cong vàng, ngoại trừ một chỗ chồng lấn nhỏ khoảng 0.7V kéo dài một phần nhỏ của giây. Electrolytic capacitor sẽ chịu được điều này, miễn là sự đảo ngược không kéo dài lâu và dòng điện thấp. Nói chung, tôi cố tránh ngược đãi bất kỳ capacitor có cực tính nào, nhưng trong mạch này, tôi nghĩ là ổn.

Cũng có một lập luận thực tế: Mạch này phổ biến đến vậy, và đã tồn tại lâu đến vậy, nếu nó làm hỏng capacitor thì chúng ta đã thấy người ta phàn nàn. Người ta quả thật hay phàn nàn trên mạng khi chuyện như vậy xảy ra!

Vậy là bạn đã có mạch nhấp nháy. Giờ, làm sao bạn biến output thành âm thanh nghe được?

## Tần số

Bước đầu tiên để tạo ra âm thanh là lắp thêm một bản sao mạch nhấp nháy, chạy nhanh hơn.

Bạn có thể chỉ cần đổi vài giá trị linh kiện trong mạch đã lắp, nhưng tôi không muốn làm vậy, vì tôi có kế hoạch dùng lại nó. Vì vậy, tôi muốn bạn lắp phiên bản mới bên dưới phiên bản cũ, như trong Hình 11-10. Phiên bản mới được in màu, còn tôi đã làm mờ xám các linh kiện bạn đã đặt trước đó.

Hãy cẩn thận chừa một khoảng trống giữa hai mạch trên breadboard, đúng như trong sơ đồ của tôi, vì ở giai đoạn tiếp theo của dự án này tôi muốn lắp thêm vài linh kiện ở đó. Cũng lưu ý rằng mạch giờ kéo dài xuống nửa dưới của breadboard, nên nhớ thêm jumper trên các bus nếu mỗi bus có chỗ hở ở khoảng giữa.

Bố trí của mạch âm thanh mới về cơ bản giống phiên bản gốc, bỏ đi các LED. Các resistor trị số cao hơn (higher-value) gần giữa breadboard giờ là 47K thay vì 470K, còn các capacitor là 10nF thay vì 1µF.

Vật tròn ở dưới cùng của board là một *speaker*, như một trong hai chiếc tôi đã cho xem ở Hình 6-26. Speaker của bạn có thể lớn hơn chiếc trong sơ đồ breadboard, nhưng miễn là nó có giá trị 8 ohm, đường kính vật lý không quan trọng lắm trong mạch này.

Hầu hết speaker không có cực tính, nên bạn có thể nối nó theo chiều nào cũng được. Nếu một dây từ speaker màu đỏ và dây kia màu đen, điều này thường không quan trọng. Nếu speaker của bạn chỉ có tai hàn, bạn có thể dùng test lead kẹp cá sấu để nối nó với jumper trên breadboard.

![](images/fig206.png)

*Hình 11-10. Một phiên bản phát âm thanh (sound-generating) của mạch astable multivibrator đã được lắp bên dưới mạch nhấp nháy.*

Ấn nút, và bạn sẽ nghe một âm thanh rít mỏng từ speaker. Nghe không thú vị lắm, nhưng tôi hứa sẽ làm nó thú vị hơn sớm nhất có thể.

Vì speaker có điện trở hiệu dụng rất thấp, tôi đã mắc nó nối tiếp với một resistor 100-ohm. Nó vẫn cần nhiều công suất hơn LED nhiều, nên tôi đã thêm một transistor nữa ở cuối mạch để điều khiển nó. Collector của transistor này được nối với nguồn cấp qua một jumper vàng dài uốn lượn xuống từ pushbutton, còn base của transistor được nối qua một resistor 10K, qua một jumper xanh lá, tới lead trái của capacitor 10nF. Vậy, Q5 lấy một chút dòng điện từ capacitor, khuếch đại các xung, và chuyển chúng tới speaker.

Một amplifier âm thanh thực thụ sẽ phức tạp hơn nhiều, nhưng trong ứng dụng này transistor chỉ phải khuếch đại một chuỗi xung mà không cần quan tâm chính xác chúng nghe thế nào. Tôi đã dùng oscilloscope để kiểm tra rằng transistor không cần thêm resistor để hạn chế dòng điện hay điều chỉnh mức điện áp.

Speaker chứa một nam châm và một coil làm *màng loa* (diaphragm) rung. Việc này phát ra các sóng áp suất không khí mà tai bạn hiểu là âm thanh. Các rung động sẽ nhanh đến mức nào? Trong mạch nhấp nháy, C1 và C2 là 1µF còn R1 và R2 là 470K. Các lần nhấp nháy khi đó lặp lại sau mỗi khoảng chỉ ngắn hơn một giây một chút. Trong phiên bản âm thanh của mạch, tôi dùng resistor 47K thay vì 470K, và capacitor 10nF thay vì capacitor 1µF. Do đó các resistor bằng 1/10 giá trị trước, còn các capacitor bằng 1/100. Vì 10 x 100 = 1,000, mạch giờ dao động nhanh hơn khoảng 1,000 lần. Meter của tôi đo được 1,700 xung mỗi giây, tạo ra tiếng rè rè qua speaker của bạn.

Vì speaker cần nhiều công suất hơn LED nhiều, pin 9V của bạn sẽ cạn nếu bạn dùng mạch này lâu. Trong phần tiếp theo của sách, tôi sẽ gợi ý một AC adapter cắm vào ổ tường và cấp 9VDC; trong lúc đó, pin là đủ cho mục đích thử nghiệm.

## Hertz

Số xung mỗi giây được gọi đúng tên là *tần số* (frequency), đo bằng *hertz.* Đơn vị điện tử quốc tế này được đặt theo tên Heinrich Hertz, thêm một nhà tiên phong về điện nữa. Nếu bạn có một xung mỗi giây, đó là 1Hz, còn 1,000 xung mỗi giây là 1 kilohertz (viết là 1kHz) và 1,000,000 xung mỗi giây sẽ là 1 megahertz (viết là 1MHz). Chữ **H** viết hoa vì đơn vị bắt nguồn từ tên người, còn chữ **M** viết hoa vì nếu là chữ **m** thường, nó sẽ có nghĩa là “milli” thay vì “mega.”

LED không thể đáp ứng đủ nhanh để hiển thị 1.7kHz, và ngay cả nếu có thể, mắt bạn cũng không thấy được các lần nhấp nháy. Do *hiện tượng lưu ảnh* (persistence of vision), các lần nhấp nháy xảy ra nhanh hơn khoảng 30Hz có xu hướng nhoè vào nhau.

Tai người thì khác. Nó nghe thấy các xung như âm thanh khi chúng có tần số giữa khoảng 40Hz và 15kHz (dù ở người lớn tuổi, 10kHz có thể là giới hạn trên, nhất là với những người hồi trẻ đi nhiều buổi hoà nhạc rock ồn ào).

![](images/fig207.png)

*Hình 11-11. Thêm một ống giấy để speaker nghe to hơn. Các mũi tên chỉ rung động của nón loa.*

## Lắp speaker

Màng loa của speaker đôi khi còn được gọi là *nón loa* (cone). Mặt trước được thiết kế để phát âm thanh, nhưng mặt sau cũng tạo ra sóng áp suất, và vì hai nhóm sóng ngược pha nhau, chúng có xu hướng triệt tiêu lẫn nhau.

Output cảm nhận được từ speaker có thể tăng đáng kể nếu bạn thêm một ống để tách output từ mặt trước với output từ mặt sau. Với speaker thu nhỏ, bạn có thể uốn và dán băng dính một mảnh giấy quanh nó như trong Hình 11-11.

Tốt hơn nữa, hãy gắn nó vào một chiếc hộp, để hộp hấp thụ âm thanh từ phía sau speaker. Với mục đích của những thí nghiệm đơn giản này, tôi sẽ không đi vào chi tiết về *vented enclosure* và *bass-reflex enclosure,* nhưng bạn có thể tìm các thuật ngữ đó trên mạng. Bạn cũng có thể mua speaker nhỏ đã được lắp sẵn trong hộp, và bạn sẽ thấy âm thanh khác biệt đáng kinh ngạc so với tiếng ồn do một speaker trần trên bàn làm việc tạo ra.

![](images/fig208.png)

*Hình 11-12. Nối hai phần của mạch.*

## Làm mượt và líu lo

Tôi đã hứa cho bạn một âm thanh như còi báo động ô tô, vậy hãy làm điều đó ngay bây giờ. Trong Hình 11-12, bạn sẽ thấy tôi yêu cầu bạn thêm hai jumper xanh lá, một jumper vàng, và một transistor nữa để nối mạch ở nửa trên board với mạch ở nửa dưới.

Ấn nút dưới—không thay đổi gì. Ấn nút trên—không thay đổi gì. Giữ cả hai nút cùng lúc—thật bất ngờ!

Jumper vàng bạn đã thêm cấp nguồn cho transistor mới, và base của nó được cấp qua jumper xanh lá mới, dây mà bạn có thể lần theo ngược về một capacitor 1µF. Tín hiệu trên dây này tăng dần lên khoảng 0.7V rồi giảm đột ngột xuống minus-8V do dòng điện dịch. Vậy, transistor mới đang được điều khiển bởi dao động điện áp kỳ lạ này, nhưng emitter của nó nối với một capacitor 10nF đang trải qua một chu trình tương tự, chỉ nhanh hơn 1,000 lần. Xem trên scope của tôi, theo những gì tôi thấy, transistor nối nửa trên của mạch với nửa dưới có vẻ không phải chịu hình phạt tàn nhẫn và bất thường nào.

Mục đích của nó là *điều chế* (modulate) tần số 1.7kHz của mạch âm thanh. Điều này có nghĩa là nó chồng một tần số chậm lên tần số cao.

Có thể bạn thắc mắc tại sao tôi không thể nối nửa trên của mạch với nửa dưới chỉ bằng một đoạn dây đơn giản. Ồ—tôi đã thử rồi! Tôi không nghĩ nó sẽ có tác dụng nhiều, và đúng là không, vì nửa dưới của mạch cố làm chậm nửa trên, còn nửa trên cố làm nhanh nửa dưới, và tôi chỉ nhận được một tần số ở đâu đó giữa hai tần số. Tôi cần một transistor để lấy mẫu các dao động trong mạch nhấp nháy và cộng chúng vào các dao động của mạch âm thanh.

![](images/fig209.png)

*Hình 11-13. Hai capacitor làm mượt 47µF, chiếc bên phải được nối qua một jumper xanh lá và một jumper xanh dương.*

Đây là một việc khác bạn có thể làm, mà tôi coi là phần thêm tuỳ chọn: Thêm capacitor làm mượt vào mạch nhấp nháy, để nó sáng dần và tắt dần. Hình 11-13 cho thấy cách làm. Bên trái, một capacitor 47µF đã được thêm vào ngang qua một transistor output. Một capacitor 47µF khác đóng vai trò tương tự ở bên phải, chỉ khác là tôi không có chỗ đặt nó gần transistor, nên tôi phải kéo jumper xanh lá ra tới nó.

Giờ khi bạn cấp nguồn cho mạch nhấp nháy (tạm để phần âm thanh tắt), bạn sẽ thấy các LED sáng dần và tắt dần thay vì nhấp nháy đột ngột.

Cấp nguồn thêm cho phần âm thanh, và bạn sẽ thấy âm thanh cũng đã thay đổi.

Hình 11-14 cho thấy một sửa đổi cuối cùng, thêm một capacitor 10nF để mạch của bạn kêu líu lo như chim.

Mạch hoàn chỉnh trên breadboard được cho trong Hình 11-15, và schematic ở Hình 11-16. Hình 11- 17 cho thấy một sơ đồ chỉ có linh kiện (components-only), bỏ đi mọi dây và dùng nền nhạt, để bạn có thể thấy các linh kiện và giá trị của chúng rõ hơn, với danh sách linh kiện thêm ở dưới cùng.

Bạn có thể tự thử nghiệm thêm, thay đổi các resistor và capacitor khác nhau. Chỉ cần đảm bảo tỉ lệ giá trị giữa các resistor ghi nhãn R và các resistor ghi nhãn r nằm đâu đó giữa 10:1 và 100:1. Mạch sẽ không hoạt động ổn định nếu tỉ lệ quá cao, vì nó phải giữ dưới giá trị beta của các transistor 2N3904, khoảng 200:1.

![](images/fig210.png)

*Hình 11-14. Thêm một capacitor 10nF.*

## Các phương án lấy output

Trước khi rời chủ đề transistor, tôi phải mô tả hai cách cơ bản để lấy output từ chúng. Một cách được gọi là cấu hình *common-collector*, còn cách kia là cấu hình *common-emitter*.

Trong mạch đến giờ, tôi đã dùng phương án common-collector. Nguồn được cấp trực tiếp vào collector, và base cùng emitter dùng chung collector, nên chúng có collector là điểm chung (common). Ít nhất đó là cách tôi nghĩ về nó. Nhảy lên phía trước, bạn có thể thấy điều này trong Hình 11-19, nhưng trước khi nghiên cứu chi tiết, bạn nên nghe sự khác biệt.

![](images/fig211.png)

*Hình 11-15. Astable multivibrator hoàn chỉnh trên breadboard với mọi linh kiện tuỳ chọn.*

![](images/fig212.png)

*Hình 11-16. Phiên bản schematic của astable multivibrator hoàn chỉnh.*

![](images/fig213.png)

*Hình 11-17. Hình nhìn chỉ có linh kiện (components-only) này sẽ giúp bạn chọn và đặt các linh kiện trước khi đi dây nối chúng.*

Hãy thử sửa mạch để trông như Hình 11-18. Giờ dòng điện chạy qua resistor 100-ohm, rồi qua speaker, để tới collector của transistor, còn emitter được nối trực tiếp với negative ground. Base và collector dùng chung emitter, nên giờ chúng có emitter là điểm chung, và đây trở thành mạch *common-emitter*.

Điều bạn sẽ để ý khi thử là âm thanh to gấp đôi. Chà, chuyện gì đã xảy ra?

Hình 11-19 đơn giản hoá mạch. Transistor và tải mắc nối tiếp, trong cả hai trường hợp, nhưng trong cấu hình common-emitter, điện áp điều khiển đi thẳng qua transistor xuống negative ground, còn trong cấu hình common-collector, điện áp điều khiển bị tải ngăn cách với ground. Điều này tạo ra khác biệt đáng kể.

![](images/fig214.png)

*Hình 11-18. Đi dây lại mạch ở chế độ common-emitter.*

![](images/fig215.png)

*Hình 11-19. So sánh mạch khuếch đại transistor common-collector và common-emitter.*

Trong Hình 11-20 bạn có thể thấy các giá trị tôi thực sự đo được trong hai phiên bản của mạch multivibrator. Trong cấu hình common-collector, hiệu điện thế dao động trên speaker (và resistor mắc nối tiếp với nó) nằm trong khoảng 0V đến 5.6V. Trong phiên bản common-emitter, nếu bạn trừ output speaker khỏi input thì dải là 0V đến 7.7V. Hèn gì nó to hơn!

![](images/fig216.png)

*Hình 11-20. Số đo hiệu điện thế trên speaker và resistor trong mạch multivibrator.*

Đo các điện áp này rất khó, vì chúng dao động hơn 1,000 lần mỗi giây. Tuy nhiên, dễ dàng bố trí một mạch có điện áp không đổi, như trong Hình 11-21.

Trong mạch này một điện áp 9VDC ổn định được đặt vào transistor, giờ chỉ dùng một resistor 100-ohm làm tải, vì cho DC chạy qua speaker không phải là ý hay.

![](images/fig217.png)

*Hình 11-21. Một mạch thử đo điện áp DC ở hai cấu hình.*

Dù các điện trở như nhau trong mỗi trường hợp, hiệu điện thế trên tải là 5.9V trong mạch common-collector nhưng 7.8V trong mạch common-emitter, mạch này cũng dùng công suất nhiều hơn khoảng 50%.

Dòng điện đi qua cùng các linh kiện trong mỗi trường hợp. Chúng chỉ được sắp theo thứ tự khác. Tại sao điều đó lại tạo ra khác biệt lớn như vậy?

Tôi có thể bàn rất nhiều về điều này, nhưng cốt lõi của vấn đề là hành vi của chất bán dẫn thay đổi nhiều tuỳ vào điện áp đặt vào chúng. Điện trở hiệu dụng của một transistor bipolar NPN thay đổi rất mạnh tuỳ vào hiệu điện thế giữa base và emitter.

Có thể tôi đang đi vào những lĩnh vực chuyên sâu hơn mức bạn muốn lúc này, nhưng thông điệp rút ra (take-home) là quan trọng.

- Bạn thường có thể lấy nhiều công suất hơn từ transistor nếu đi dây mạch ở chế độ common-emitter.

Vậy tại sao ban đầu tôi lại dùng chế độ common-collector trong mạch multivibrator?

- Tôi nghĩ cấu hình common-collector rõ ràng hơn về mặt trực quan. Treo tải lên output từ transistor hợp lý theo trực giác.

- Âm thanh không to bằng, nhưng mức tiêu thụ điện thấp hơn nhiều, điều mà tôi cho là quan trọng trong một mạch chạy pin (battery-powered).

- Bố trí breadboard tiện hơn.

## Tiếp theo

Đến đây hoàn tất phần giới thiệu chung của tôi về chuyển mạch, điện trở, capacitor và transistor. Giờ bạn có hầu hết kiến thức cơ bản để lắp đủ loại mạch—như một mạch báo động đột nhập, sẽ là dự án tiếp theo.

Trước khi đến đó, tôi sẽ chỉ bạn cách làm mạch bền hơn bằng cách hàn linh kiện lên perforated board. Rồi tôi sẽ dùng chip timer tạo ra đủ loại khả năng bất ngờ, và tôi sẽ dùng chip logic có thể đếm và ra quyết định.
