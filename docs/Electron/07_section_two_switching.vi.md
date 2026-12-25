# Phần Hai: Chuyển mạch

Dùng *switch* để điều khiển dòng điện có vẻ là một ý tưởng rất cơ bản, nhưng trong phần này tôi sẽ không chỉ nói về những switch mà bạn ấn bằng ngón tay. Một dòng điện có thể chuyển mạch một dòng điện khác, bằng *relay* hoặc *transistor*. Kiểu chuyển mạch này quan trọng đến mức mọi thiết bị số đều phụ thuộc vào nó.

Cũng trong phần này tôi sẽ bàn về *capacitance*, vì khái niệm này cơ bản không kém điện trở trong các mạch điện tử.

Như ở Phần Một, tôi sẽ bắt đầu bằng một danh mục các dụng cụ, vật tư và linh kiện được khuyên dùng, để bạn có thể dễ dàng nhận ra chúng. Có thể bạn đã có vài thứ trong số này, nhưng nếu chưa, hãy giở đến cuối sách để xem hướng dẫn mua chúng ở đâu và thế nào:

- Xem Phụ lục A để biết thông số bạn sẽ cần khi mua hàng.

- Xem Phụ lục B để biết các nguồn tôi khuyên dùng khi bạn mua sắm trên mạng hoặc tại cửa hàng thực.

## Tuốc nơ vít nhỏ

Bạn sẽ cần *tuốc nơ vít nhỏ* (miniature screwdriver) cho những con vít nhỏ có trên một số linh kiện điện tử. Tôi đề nghị một bộ như bộ trong Hình 6-1.

Một số bộ giá rẻ (low-cost) trông rất giống bộ trong hình, nhưng nếu trả thêm chút tiền cho hàng có thương hiệu, bạn có thể thấy chất lượng vật liệu và gia công tốt hơn.

![](images/fig074.png)

*Hình 6-1. Tuốc nơ vít nhỏ, bốn chiếc đầu dẹt, hai chiếc đầu Phillips.*

## Kìm mũi dài (Long-Nosed) nhỏ

Loại *kìm mũi dài (long-nosed)* bạn cần dài không quá năm inch từ đầu này đến đầu kia. Bạn sẽ dùng chúng để uốn dây chính xác, hoặc để gắp các chi tiết nhỏ ở những chỗ ngón tay cái và ngón trỏ của bạn quá to và vụng về. Chiếc kìm trong Hình 6-2 có tay cầm có lò xo (spring-loaded), dù một số người thích kìm không có tính năng này. Xem ảnh ở trang sau.

Vì bạn sẽ không dùng kìm này cho việc nặng, bạn có thể mua loại rẻ nhất mà bạn tìm được.

![](images/fig075.png)

*Hình 6-2. Kìm phù hợp cho công việc điện tử nên dài không quá 5”.*

## Kìm cắt dây

Kìm thường có lưỡi cắt gần khớp, nhưng để cắt dây ở chỗ khó với tới, bạn cần *kìm cắt dây* (wire cutters) như trong Hình 6-3. Chúng nên dài không quá năm inch. Chúng không cần chất lượng cao, vì bạn sẽ chủ yếu dùng chúng để cắt dây đồng mềm.

Cũng như kìm, kìm cắt dây có loại có hoặc không có tay cầm có lò xo (spring-loaded).

![](images/fig076.png)

*Hình 6-3. Kìm cắt dây nên dài không quá năm inch.*

## Kìm cắt sát (tuỳ chọn)

*Kìm cắt sát* (flush cutters), trong Hình 6-4, mảnh và nhỏ hơn kìm cắt dây, nhưng có thể kém chắc chắn hơn. Chọn chúng hay kìm cắt dây là tuỳ sở thích cá nhân. Cá nhân tôi thích kìm cắt dây.

![](images/fig077.png)

*Hình 6-4. Kìm cắt sát có thể với vào những chỗ hẹp hơn kìm cắt dây.*

## Kìm mũi nhọn (Sharp-Nosed) (tuỳ chọn)

Loại này tương tự kìm mũi dài (long-nosed), nhưng có hàm thon, chính xác, vuốt nhọn ở đầu. Tôi dùng chúng rất nhiều để với tới các linh kiện cắm sát nhau trên breadboard. Nguồn mua tốt nhất cho dụng cụ này là một trang web hoặc cửa hàng chuyên về đồ thủ công như xâu hạt cườm. Hãy chắc chắn mặt trong của hàm kìm phẳng, như trong Hình 6-5. Bạn không cần loại kìm xâu hạt có mặt tròn dùng để uốn vòng dây trang sức.

![](images/fig078.png)

*Hình 6-5. Kìm mũi nhọn (Sharp-nosed) cho phép làm việc rất chính xác ở quy mô nhỏ.*

## Kìm tuốt dây

Loại dây bạn sẽ dùng được bọc lớp cách điện bằng nhựa. Khi cần bóc bớt lớp cách điện này, *kìm tuốt dây* (wire strippers) như trong Hình 6-6 là dụng cụ tốt nhất cho việc đó.

Một số kìm tuốt dây có tay cầm vát góc, một số có tay cầm thẳng, và một số có tay cầm cong. Cá nhân tôi nghĩ điều này không quan trọng.

![](images/fig079.png)

*Hình 6-6. Kìm tuốt dây để bóc lớp cách điện khỏi dây.*

Bạn thực sự phải cẩn thận để kìm tuốt dây bạn mua phù hợp với cỡ dây bạn sẽ dùng. Hãy xem trên hàm kìm có dải cỡ chứa số 22, phù hợp với dây 22-gauge. Các dải phù hợp có thể là 14 đến 24 hoặc 20 đến 30. Số gauge được giải thích trong phần mô tả hookup wire, ở trang sau.

Bạn có thể gặp kìm tuốt dây *tự động* nếu mua sắm trên mạng. Người ta nói chúng cho phép tuốt lớp cách điện bằng một tay (one-handed), vì chúng kẹp dây, cắn vào nó và kéo lớp cách điện ra trong một thao tác. Tôi đã thử chúng một thời gian, nhưng thấy chúng thiếu chính xác và không thực sự hoạt động tốt.

Những maker nặng hormone nam (Testosterone-driven) có thể tuyên bố rằng họ chẳng cần dụng cụ gì để tuốt dây, nhưng tôi có hai góc bị mẻ ở mặt trong răng cửa để nhắc tôi rằng đây là một ý tồi. Xem Hình 6-7.

![](images/fig080.png)

*Hình 6-7. Đang vội? Không tìm thấy kìm tuốt dây? Hãy cưỡng lại cám dỗ. Chuyện này thực sự có thể xảy ra.*

## Breadboard

Trong điện tử, *breadboard* là một tấm nhựa nhỏ có khoan lỗ cách nhau 0.1”. Ẩn bên trong lớp nhựa là những kẹp lò xo nhỏ tạo kết nối giữa các dây và linh kiện mà bạn cắm vào lỗ. Đây là cách lắp mạch nhanh hơn nhiều so với dùng test lead kẹp cá sấu như ở Phần Một.

Bạn có thể thấy breadboard được mô tả là *solderless breadboard* hoặc *prototyping board*. Đây là những tên khác nhau cho cùng một thứ.

Một *mini-breadboard* được cho trong Hình 6-8. Thường được bán với lời giới thiệu “phù hợp cho Arduino”, nó không có đủ lỗ cho mục đích của chúng ta, nên bạn không cần mua loại này.

![](images/fig081.png)

*Hình 6-8. Một mini-board không đủ lớn cho hầu hết các dự án trong cuốn sách này.*

Một *single-bus breadboard* được cho trong Hình 6-9. Thuật ngữ *bus* chỉ mỗi cột lỗ song song với cạnh dài của board. Tôi đã viền chúng bằng màu đỏ trong hình.

![](images/fig082.png)

*Hình 6-9. Một single-bus breadboard. Mỗi bus được viền màu đỏ ở đây. Loại breadboard này không được khuyên dùng cho cuốn sách này.*

Một *dual-bus breadboard* được cho trong Hình 6-10. Loại này có hai hàng lỗ dài ở mỗi bên, đó là các bus kép. Các sọc đỏ và xanh dương được in trên board để làm chỉ dẫn.

Trong ấn bản đầu tiên của *Make: Electronics*, tôi dùng dual-bus breadboard vì cách bố trí của chúng giảm thiểu đường dây đến linh kiện. Tuy nhiên, tôi thấy một số người đọc đi dây sai vì hai bus ở mỗi bên dễ bị nhầm lẫn. Trong ấn bản thứ hai của cuốn sách, tôi đổi tất cả các mạch sang single-bus breadboard, cách này hoạt động tốt—nhưng board single-bus nay hiếm và khó tìm. Vì vậy, trong ấn bản thứ ba này, tôi phải quay lại dùng dual-bus breadboard.

![](images/fig083.png)

*Hình 6-10. Một dual-bus breadboard, được dùng trong suốt cuốn sách này.*

Loại trong Hình 6-10 là thứ bạn cần. Nhà sản xuất không quan trọng, nhưng khi bạn đọc mô tả board, nó phải nêu ít nhất 800 lỗ (thường được gọi là *tie point*).

Tôi từng nói rằng bạn chỉ cần một breadboard, vì chúng dùng lại được. Tuy nhiên, giá của chúng đã giảm tới mức bạn có thể cân nhắc mua hai hoặc ba cái. Điều này cho phép bạn thử nghiệm mạch mới mà không phải tháo mạch cũ.

## Hookup wire

Loại dây bạn dùng để tạo kết nối trên breadboard thường được gọi là *hookup wire*, dù đôi khi nó nằm trong danh mục chung là *bulk wire*. Nó thường được bán theo chiều dài 25-foot và 100-foot trên cuộn nhựa, như trong Hình 6-11.

![](images/fig084.png)

*Hình 6-11. Hookup wire có loại cuộn 100 feet và 25 feet, như trong hình.*

Khi bóc lớp cách điện, bạn sẽ thấy một lõi dẫn đặc, như trong Hình 6-12. Hãy so sánh với dây bện (stranded wire), trong Hình 6-13. Dây bện mềm dẻo hơn dây lõi đặc, nhưng nếu bạn cố cắm nó vào một lỗ trên breadboard, một số sợi sẽ không vào đúng chỗ, và việc này có thể rất bực mình. Bạn thực sự cần dây lõi đặc cho mục đích này.

*American wire gauge* (thường được gọi bằng từ viết tắt *AWG*) là một con số mô tả độ dày của lõi dẫn. Số càng lớn thì dây càng mảnh. Nếu bạn muốn đổi cỡ dây sang inch hoặc đơn vị hệ mét, bạn có thể dễ dàng tìm bảng hoặc công cụ tính trên mạng. Hãy dùng một cụm tìm kiếm như sau:

![](images/fig085.png)

*Hình 6-12. Hookup wire lõi đặc có một lõi dẫn duy nhất bên trong lớp cách điện.*

![](images/fig086.png)

*Hình 6-13. Ưu điểm của dây bện là nó mềm dẻo hơn dây lõi đặc.*

```
convert awg inches
convert awg metric
```

Với các dự án trong cuốn sách này, độ dày tối ưu là 22 gauge. Trong một ấn bản trước, tôi đã gợi ý dùng dây 20-gauge (dày hơn) vì nó có thể tạo kết nối đáng tin cậy hơn trên breadboard, nhưng tôi phát hiện ra rằng một số board có kẹp chặt hơn những board khác, và khó dùng với dây dày hơn. Do đó, dây 22-gauge hẳn là phương án dung hoà tốt nhất.

Một số dây đồng có lớp phủ màu bạc (silver-colored) lộ ra khi bạn bóc lớp cách điện. Loại dây này được gọi là *tinned* (mạ thiếc). Với các dự án trong cuốn sách này, bạn có thể dùng dây mạ thiếc hoặc dây đồng trần.

Tôi đề nghị bạn mua bốn cuộn mỗi cuộn 25 feet, màu đỏ, xanh dương, xanh lá và vàng. Màu sắc phân biệt giúp tránh mắc lỗi, hoặc giúp khi bạn đang cố tìm một kết nối sai trong mạch. Tôi dùng đỏ và xanh dương để nhận diện dây power-supply dương và âm trong mọi mạch của cuốn sách này, còn xanh lá và vàng dùng cho các kết nối trung gian. Có thể bạn sẽ thấy màu đen phổ biến hơn xanh dương khi tìm mua dây, và bạn có thể thay bằng màu đen nếu muốn.

## Dây bện (tuỳ chọn)

Khi lắp một mạch hoàn chỉnh vào hộp, dây bện tiện cho việc nối giữa các switch và bo mạch, vì nó mềm dẻo hơn. Nếu bạn quyết định mua dây bện cho mục đích này, tôi đề nghị loại 22-gauge. Nếu bạn dùng màu khác đỏ, xanh dương, xanh lá hoặc vàng, điều này sẽ phân biệt nó với hookup wire của bạn.

![](images/fig087.png)

*Hình 6-14. Jumper để tạo kết nối trên breadboard.*

## Jumper

Nếu bạn bóc khoảng 3/8" lớp cách điện ở mỗi đầu một đoạn dây ngắn, bẻ gập hai đầu xuống và cắm chúng vào các lỗ trên breadboard, bạn đã làm được một *jumper* loại như trong Hình 6-14. Nó tạo kết nối bằng cách nhảy qua vài hàng lỗ ở giữa, và nếu bạn cắt nó đúng chiều dài, bạn sẽ có một mạch gọn gàng mà lỗi dễ tìm.

Bóc lớp cách điện và bẻ gập vuông góc (right-angle) không tốn quá nhiều thời gian, nhưng một số người thấy sốt ruột với việc này. Vì vậy bạn có thể bị cám dỗ mua *jumper cắt sẵn* (precut jumpers) theo bộ như trong Hình 6-15.

Bản thân tôi từng dùng jumper cắt sẵn, nhưng tôi đã thôi vì màu cách điện gây nhầm lẫn. Mỗi màu cho biết *chiều dài* của jumper, nhưng trong các mạch của tôi, tôi muốn màu sắc liên quan đến *chức năng* của jumper. Chẳng hạn, tôi muốn dây đỏ được nối với phía dương của nguồn, bất kể chúng dài hay ngắn.

Bạn có thể dùng jumper cắt sẵn nếu muốn, nhưng ngoài việc màu sắc gây nhầm lẫn, chúng còn đắt hơn.

Thế còn những jumper wire mềm có phích cắm single-pin nhỏ ở hai đầu, như trong Hình 6-16, thì sao? Đây có thể là thứ đầu tiên bạn thấy nếu tìm jumper wire trên mạng. Vì chúng mềm, chúng không cần cắt theo kích thước, và có thể nối các lỗ cách nhau từ 0.1" đến 3". Một cỡ dùng cho mọi trường hợp! Có vẻ là một lựa chọn hấp dẫn.

![](images/fig088.png)

*Hình 6-15. Một bộ jumper cắt sẵn.*

Tiếc là loại jumper wire này chỉ tiện chừng nào bạn không đi dây sai—mà ngoài đời, ai cũng đi dây sai. Thời gian bạn tiết kiệm được nhờ tạo kết nối nhanh sẽ mất đi khi bạn vật lộn tìm kết nối sai giữa một mớ jumper rối.

Hình 6-17 cho thấy một mạch nhỏ lắp trên vài mini-boards dùng jumper mềm. Hình 6-18 cho thấy đúng mạch đó với các kết nối jumper cắt tay (hand-cut). Giờ thì, nếu đang cố tìm một lỗi, bạn muốn làm việc với mạch nào hơn?

![](images/fig089.png)

*Hình 6-16. Jumper wire mềm có phích cắm ở mỗi đầu.*

![](images/fig090.png)

*Hình 6-17. Một mạch trên hai mini-boards dùng jumper mềm.*

![](images/fig091.png)

*Hình 6-18. Cùng mạch như trong Hình 6-17, dùng jumper wire cắt tay (hand-cut).*

Nhân tiện, nếu mạch của bạn không chạy, và bạn gửi tôi một tấm ảnh hỏi lỗi ở đâu, tôi có thể giúp bạn nếu bạn dùng jumper wire cắt tay (hand-cut), nhưng có lẽ tôi sẽ không giúp được nếu bạn dùng jumper wire mềm.

Nếu tôi vẫn chưa thuyết phục được bạn về sự cần thiết của jumper wire cắt tay (hand-cut) đúng chiều dài, hãy nhớ rằng chân cắm trên jumper mềm đôi khi bị lỗi, và có thể có tiếp xúc lỏng dù trông chúng hoàn toàn ổn. Điều này có thể khiến việc dò lỗi (fault-tracing) khá bực mình. Chân cắm cũng hay bị gãy sau một thời gian sử dụng.

Dù vậy, nếu bạn thực sự, thực sự muốn dùng jumper mềm, tôi đề nghị bạn mua loại "premium" từ `adafruit.` `com`, loại này có vẻ có kết nối phích cắm đáng tin cậy hơn.

## Slide switch

Có hàng chục loại switch, nhưng cho các thí nghiệm trong cuốn sách này, bạn cần *slide switch* (công tắc gạt). Trong Thí nghiệm 6, sẽ có ích nếu có vài switch loại như trong Hình 6-19, với chân cách nhau 0.2", dễ kẹp bằng test lead kẹp cá sấu.

![](images/fig092.png)

*Hình 6-19. Một slide switch có chân cách nhau khoảng 0.2”.*

Với mọi thí nghiệm khác trong sách, bạn sẽ cần slide switch có chân cách nhau 0.1” để có thể cắm vào breadboard. Một slide switch loại này được cho trong Hình 6-20.

Nếu bạn đặt mua một bộ kit linh kiện cho cuốn sách này, nó sẽ có hai slide switch cỡ lớn hơn (larger-size). Nếu bạn không đặt kit, và khó tìm slide switch cỡ lớn, loại nhỏ hơn vẫn dùng được với test lead kẹp cá sấu nếu bạn bẻ các chân ra ngoài một chút (xem Hình 6-30).

Vì các thí nghiệm trong cuốn sách này chuyển mạch điện áp và dòng điện thấp, bạn không cần mua switch loại nặng (heavy-duty) hay đắt tiền.

![](images/fig093.png)

*Hình 6-20. Một slide switch toàn nhựa (all-plastic) có chân cách nhau 0.1”.*

## Tactile switch

Linh kiện này trông như một nút bấm nhỏ xíu, và nó hoạt động như một pushbutton, dù tên gọi đúng của nó là *tactile switch*. Nếu bạn cắm nó vào breadboard, nó cho bạn một cách tiện lợi để kích hoạt mạch bằng lực ấn ngón tay. Bốn loại phổ biến được cho trong Hình 6-21 ở trang sau.

Loại A là loại tôi thích, vì nó có chân trơn, thẳng, tròn, dễ trượt vào breadboard. Tiếc là loại này ít phổ biến hơn các loại khác.

Loại B chấp nhận được, nhưng các chân thường cách nhau 6.5mm. Khoảng này gần như, nhưng chưa hẳn, phù hợp với breadboard (nếu đổi từ hệ mét sang inch, 6.5mm khoảng 0.26”). Tuy nhiên, bạn có thể làm cho nó vừa. Nếu kẹp chặt từng chân bằng kìm, bạn có thể làm phẳng các chỗ gấp khúc. Uốn nhẹ các chân cho đến khi chúng cách nhau 0.2”, và các switch tôi đã thử sẽ nằm chắc trong lỗ của board.

Loại C có chân cách nhau 0.2” chấp nhận được, nhưng bố trí breadboard của tôi không chừa đủ chỗ cho thân vuông của switch này.

Loại D là tactile switch phổ biến nhất, nhưng bốn chân gấp khúc của nó không dễ trượt vào breadboard, và chúng hay bật ra. Ngoài ra, thân vuông hơi quá lớn một chút, và bố trí của tôi không chứa được bốn chân.

Part number và nguồn mua được liệt kê trong Phụ lục A và Phụ lục B, cùng với các linh kiện khác.

![](images/fig094.png)

*Hình 6-21. Bốn loại tactile switch.*

## Relay

Một *relay* chứa một switch được kích hoạt bằng điều khiển từ xa. Vì chức năng chân không được chuẩn hoá giữa các nhà sản xuất, bạn phải thận trọng khi thay thế linh kiện này lúc mua. Hình 6-22 cho thấy `Omron G5V-2-H1-DC9`, loại tôi khuyên dùng, nhưng hãy xem Phụ lục A nếu bạn muốn dùng relay khác.

![](images/fig095.png)

*Hình 6-22. Relay được khuyên dùng với cuốn sách này.*

## Trimmer potentiometer

Một *potentiometer* có ba điểm nối, và điện trở giữa chúng thay đổi khi bạn xoay núm hoặc trục. Một *trimmer potentiometer*, còn gọi là *trimmer resistor*, là một potentiometer thu nhỏ phù hợp để cắm vào breadboard, và hai ví dụ được cho trong Hình 6-23, được thiết kế để chỉnh bằng tuốc nơ vít nhỏ. Tôi sẽ dùng hai giá trị khác nhau mà bạn sẽ thấy trong các bảng linh kiện ở Phụ lục A.

Các mạch trong cuốn sách này sẽ cần trimmer không lớn hơn 0.3” mỗi cạnh. Trimmer lớn hơn sẽ không vừa chỗ trống có sẵn. Như rất nhiều linh kiện khác, trimmer không có bố trí chân chuẩn hoá; hãy xem Phụ lục A để được hướng dẫn nếu bạn tự mua.

![](images/fig096.png)

*Hình 6-23. Trimmer potentiometer.*

## Transistor

Chỉ một loại *transistor* được dùng trong suốt cuốn sách này. Part number của nó là `2N3904`, và nhà sản xuất nào cũng được. Một ví dụ về transistor này được cho dưới đây trong Hình 6-24.

![](images/fig097.png)

*Hình 6-24. Một transistor 2N3904.*

Trong ấn bản trước của Make: Electronics, tôi dùng transistor `2N2222`. Chúng còn phổ biến hơn `2N3904` và có định mức công suất cao hơn, nhưng Motorola quyết định làm phiên bản riêng với chức năng chân bị đảo ngược, gây ra rất nhiều nhầm lẫn. Đây là lý do tôi không dùng transistor `2N2222` nữa.

![](images/fig098.png)

*Hình 6-25. Một electrolytic capacitor, bên trái, và một ceramic capacitor, bên phải.*

## Capacitor

*Capacitor* không rẻ bằng resistor, nhưng vẫn đủ rẻ để bạn cân nhắc mua cả một bộ thay vì từng giá trị riêng lẻ. Bạn có thể tìm thông tin mua hàng trong Phụ lục A.

Với giá trị nhỏ, nên dùng capacitor *ceramic*. Chúng được bọc trong một khối vật liệu gốm. Với giá trị lớn hơn, *electrolytic* rẻ hơn. Mỗi loại một ví dụ được cho trong Hình 6-25. Màu sắc của chúng khác nhau, nhưng điều này không quan trọng.

Bạn sẽ tìm thấy nhiều thông tin hơn về capacitor ở trang 77.

![](images/fig099.png)

*Hình 6-26. Hai speaker, một chiếc đường kính 1.2”, chiếc kia đường kính 2”.*

## Speaker

Các thí nghiệm trong cuốn sách này sẽ cần một *loudspeaker* (thường được gọi là *speaker*) đường kính ít nhất 1”, dù loại đường kính 2” sẽ nghe hay hơn. Speaker đường kính 3” sẽ tái tạo tần số bass trung thực hơn, nhưng những tần số thấp đó có xu hướng tiêu tốn nhiều công suất hơn.

Chúng ta sẽ không làm việc với âm thanh độ trung thực cao (high-fidelity), nên bạn không cần chi nhiều cho linh kiện này. Vài mẫu được cho trong Hình 6-26. Tôi đề nghị bạn dùng speaker 2” rẻ nhất mà bạn tìm được, miễn là nó có trở kháng (impedance) 8 ohm.

## Resistor

Bạn sẽ cần resistor cho hầu hết các dự án trong cuốn sách này. Nếu bạn chưa mua một bộ resistor cho Phần 1, hãy xem các bảng trong Phụ lục A để biết bạn sẽ cần gì.

## Còn nữa không?

Có thể bạn đang nghĩ rằng tôi đã liệt kê khá nhiều dụng cụ và linh kiện. Hãy yên tâm rằng hầu hết các bộ phận tôi đã mô tả sẽ được dùng lại trong suốt cuốn sách. Tôi sẽ gợi ý thêm vài thứ ở đầu mỗi phần, và bạn cũng sẽ cần một số chip mạch tích hợp (integrated circuit), nhưng chúng không đắt lắm.
