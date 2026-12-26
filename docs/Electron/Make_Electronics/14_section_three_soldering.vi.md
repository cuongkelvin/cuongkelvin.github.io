# Phần Ba: Hàn

Sau khi lắp một mạch trên breadboard, bạn có muốn có lựa chọn làm một phiên bản cố định không? Việc này có nghĩa là di dời các linh kiện và nối các lead của chúng với nhau bằng những giọt hợp kim kim loại nóng nhỏ gọi là *thiếc hàn* (solder). Quá trình này được gọi là *hàn* (soldering), dễ hơn nhiều so với nghe có vẻ, vì dù thiếc hàn khá nóng, nó có thể được dùng an toàn với lượng rất nhỏ.

Tôi sẽ đưa bạn qua từng bước của quá trình hàn, và sẽ chỉ bạn cách làm một phiên bản cố định của mạch nhấp nháy mà tôi đã mô tả trong Thí nghiệm 11. Tôi cũng sẽ gợi ý một nguồn điện mà bạn có thể dùng để khỏi cần pin trong suốt phần còn lại của cuốn sách. Điều này sẽ hữu ích cho một số mạch dùng nhiều dòng điện hơn những mạch bạn đã lắp đến giờ.

- Xem Phụ lục A để biết thông tin mua linh kiện, dụng cụ và vật tư.

- Xem Phụ lục B để biết các nguồn tôi khuyên dùng khi bạn mua sắm trên mạng hoặc tại cửa hàng thực.

## Mỏ hàn

Mỏ hàn có dạng hình bút chì (pencil-shaped) và dài 8” đến 10”, với một đầu nhọn nóng đủ để làm chảy thiếc hàn. Nó không cần là món đắt tiền (high-cost); ngay cả loại rẻ nhất cũng đủ cho những chuyến phiêu lưu ban đầu của bạn. Câu hỏi là, nó nên mạnh đến mức nào?

Mỏ hàn công suất thấp (low-wattage), thường 15W, lý tưởng cho các linh kiện nhỏ và mỏng manh như transistor và LED, vốn có thể bị hỏng do nhiệt quá mức. Mỏ hàn công suất trung bình (medium-wattage), thường 30W, dễ dùng hơn vì thiếc hàn chảy và bám dễ hơn khi có nhiều nhiệt hơn—nhưng nó dễ làm hỏng linh kiện hơn. Lý tưởng nhất là bạn mua một mỏ hàn 30W để luyện tập, và một mỏ hàn 15W để thực sự lắp mạch; nhưng nếu phải chọn chỉ một, bạn cần phiên bản 15W.

Thỉnh thoảng tôi đã thấy mỏ hàn hai mức công suất (dual-wattage), nhưng chúng quá to cho công việc tỉ mỉ.

![](images/fig218.png)

*Hình 12-1. Một mỏ hàn thu nhỏ phù hợp cho công việc chính xác với linh kiện nhạy nhiệt (heat-sensitive).*

Loại mỏ hàn tôi thích được cho trong Hình 12-1, và đôi khi được gọi là “thu nhỏ” (miniature). Khi bạn tạo các kết nối cách nhau 0.1”, bạn có thể thấy loại này dễ dùng hơn các mẫu cỡ vừa (medium-sized).

Nếu bạn quyết định mua mỏ hàn 30W, chiếc tôi thích là Weller Therma-Boost, trong Hình 12-2. Khi bạn bóp cò, nó “boost” (tăng) nhiệt tạm thời, điều hữu ích nếu bạn có bao giờ phải nối những dây đồng dày hút nhiệt khỏi mối nối. Một số người thích kiểu tay cầm báng súng (pistol-grip); số khác thấy nó khó dùng hơn; nhưng tôi không có ý kiến mạnh mẽ về bên nào.

Một lựa chọn khác nữa là mỏ hàn điều nhiệt (thermostatically-controlled), có thể là một dụng cụ khép kín (self-contained) với hai nút nhỏ để đặt nhiệt độ, hoặc một “trạm hàn” (soldering station) gồm một bộ nguồn điều chỉnh được trong một chiếc hộp đặt trên bàn làm việc. Cá nhân tôi không nghĩ mỏ hàn điều khiển nhiệt độ là cần thiết khi bạn đang học hàn.

Bạn có thể quyết định mình thích loại đầu mỏ hàn nào. Đầu hình nón vuốt nhọn thì chính xác, nhưng có thể không truyền nhiệt nhanh bằng. Đầu dẹt (spade tip), trông như lưỡi tuốc nơ vít dẹt, là một phương án phổ biến khác. Một số mỏ hàn được bán kèm nhiều đầu, để bạn có thể tự tìm ra mình thích loại nào.

![](images/fig219.png)

*Hình 12-02. Weller Therma-Boost hữu ích để luyện hàn và để tạo kết nối với những dây đồng dày có xu hướng hút nhiệt.*

## Thiếc hàn

Nó trông như dây trần, nhưng thực ra nó chảy quanh các dây mà bạn muốn nối. Vài mẫu được cho trong Hình 12-3. Thiếc hàn mảnh, đường kính 0.02” đến 0.04” (0.5mm đến 1mm), dễ dùng nhất với linh kiện nhỏ. Cho các dự án trong cuốn sách này, một lượng thiếc hàn tối thiểu (nửa ounce, hoặc có lẽ ba feet) là đủ.

Tránh mua thiếc hàn dành cho thợ ống nước, hoặc cho mục đích thủ công như làm trang sức. Nó có thể chứa axit, không thể chấp nhận được khi dùng với linh kiện điện tử. Từ “electronics” nên xuất hiện trong mô tả của nhà sản xuất về mục đích phù hợp của thiếc hàn, và nó phải có *lõi nhựa thông* (rosin core).

Có một số tranh cãi về việc dùng thiếc hàn chứa chì. Một số người cảm thấy loại thiếc hàn cũ này tạo mối hàn tốt hơn, dễ hơn ở nhiệt độ thấp hơn một chút, và không gây rủi ro sức khoẻ nào. Tôi cũng biết một kỹ sư điện tử từng làm việc trong Hải quân Mỹ, và anh ta nói với tôi rằng mọi thiếc hàn anh ta dùng đều chứa chì. Cá nhân tôi thiếu kiến thức chuyên môn để đưa ra phán xét, nhưng tôi biết rằng nếu bạn sống ở Liên minh châu Âu, bạn không được phép dùng thiếc hàn có chì, vì lý do môi trường.

![](images/fig220.png)

*Hình 12-3. Các độ dày của thiếc hàn.*

## Thuật ngữ và phụ kiện

Mỏ hàn có thể có từ *welding* trong mô tả sản phẩm. Bạn có thể bỏ qua điều này, vì mỏ hàn không thực hiện welding (hàn nóng chảy kim loại) theo nghĩa thông thường. Tôi không biết tại sao thuật ngữ này lại được dùng.

Nhiều mỏ hàn được mô tả là *pencil type*, nhưng thuật ngữ này không cung cấp nhiều thông tin, vì nó có thể áp dụng cho mỏ hàn 15W hoặc 30W, nếu nó có kích thước vật lý từ nhỏ đến trung bình.

Mỏ hàn thường được bán kèm một bộ phụ kiện, như nhiều đầu mỏ, một cuộn thiếc hàn, một giá đỡ mỏ hàn, hoặc một dụng cụ “helping hand” để giữ chi tiết nhỏ trong khi bạn làm việc. Tôi đề nghị bạn đọc phần còn lại của mục này để quyết định có cần những phụ kiện đó không, rồi tìm trên mạng xem có bộ kit nào gồm các món bạn muốn không. Bạn có thể tiết kiệm được ít tiền theo cách này.

![](images/fig221.png)

*Hình 12-4. Phiên bản “helping hand” này có một vòng xoắn dây để gác mỏ hàn, một miếng bọt biển để lau đầu mỏ, và một kính lúp lớn.*

## Helping Hands

Đôi khi được gọi là bàn tay thứ ba, dụng cụ này có hai kẹp cá sấu có thể giữ linh kiện hoặc đoạn dây chính xác tại chỗ trong khi bạn nối chúng bằng thiếc hàn. Một số phiên bản Helping Hands còn có kính lúp và một vòng xoắn dây để bạn gác mỏ hàn, như trong Hình 12-4.

![](images/fig222.png)

*Hình 12-5. Quad hands.*

Có nhiều dụng cụ khác để giữ dây và linh kiện trong khi bạn hàn chúng, và chúng tinh vi hơn “helping hands” cũ dùng khớp cầu siết bằng ốc tai hồng. Tôi thích Quad Hands trong Hình 12-5, nhưng món này tương đối đắt. Hãy tìm trên mạng

```
soldering third hand
```

để xem nhiều lựa chọn. Chắc chắn bạn sẽ cần *một cách nào đó* để giữ vật đang làm.

![](images/fig223.png)

*Hình 12-6. Một giá đỡ mỏ hàn kiểu truyền thống (traditional-style). Miếng bọt biển vàng để lau đầu mỏ.*

## Giá đỡ mỏ hàn

Nếu bạn chỉ muốn loại giá đỡ mỏ hàn lò xo dây (wire-spiral) truyền thống, nó được cho trong Hình 12-6. Dĩ nhiên, bạn không nhất thiết phải sở hữu một chiếc. Bạn có thể ứng biến một thứ thay thế, hoặc bạn có thể gác mỏ hàn lên mép bàn làm việc, và tự hứa sẽ *rất, rất cẩn thận* để không làm nó xê dịch. Khi—chứ không phải nếu—mỏ hàn rơi xuống sàn, nó sẽ làm chảy thảm tổng hợp hoặc gạch lát sàn bằng nhựa. Biết điều này, bạn có thể cố chụp lấy nó khi thấy nó rơi. Nếu bạn chụp vào đầu nóng, bạn sẽ buông nó ra rất nhanh, nên tốt nhất cứ để nó rơi xuống sàn mà không cần bước trung gian là tự làm bỏng mình.

Có lẽ một giá đỡ mỏ hàn thực sự là ý hay hơn.

![](images/fig224.png)

*Hình 12-7. Kẹp cá sấu bằng đồng.*

## Kẹp cá sấu bằng đồng

Khi bạn hàn lead của một linh kiện nhạy cảm, nhiệt có xu hướng truyền ngược lên lead vào linh kiện, và có thể làm hỏng nó. Tôi sẽ chỉ bạn cách kiểm chứng điều này bằng cách nướng một LED trong Thí nghiệm 13.

Nếu bạn là người có tính thận trọng, bạn có thể muốn kẹp một kẹp cá sấu ngay phía trên vị trí mỏ hàn, để hấp thụ bớt nhiệt.

*Kẹp cá sấu bằng đồng* dẫn nhiệt hiệu quả hơn kẹp cá sấu mạ crôm (chrome-plated) trên test lead của bạn, nhưng nó có thực sự cần thiết không? Cá nhân tôi thích dùng chúng, vì tôi là một trong những người có tính thận trọng. Nếu bạn quyết định mua vài kẹp cá sấu bằng đồng, hãy chắc chắn chúng bằng đồng nguyên khối, không chỉ mạ đồng (copper-plated).

![](images/fig225.png)

*Hình 12-8. Một bóng bóp hút thiếc hàn nóng chảy.*

## Dụng cụ gỡ hàn

Khi bạn hàn sai, không có lựa chọn “undo”—nhưng bạn có thể thử dùng một *bóng bóp* (squeeze bulb) được thiết kế để hút thiếc hàn trong khi bạn làm chảy nó bằng mỏ hàn cầm ở tay kia. Tôi gặp khó khăn với kỹ thuật này, nhưng tôi biết có người dùng nó. Xem Hình 12-8.

Một lựa chọn khác là *dây bện đồng* (copper braid), được cho là hút được ít nhất một phần thiếc hàn khỏi mối hàn. Xem Hình 12-9. Tôi nhắc đến những dụng cụ này vì mọi mô tả về hàn sẽ không đầy đủ nếu thiếu chúng. Cá nhân tôi không nghĩ chúng hoạt động tốt lắm.

Tôi biết một người dùng dây bện, nhưng anh ta kể rằng để nó hoạt động, bạn phải cấp nhiều nhiệt hơn mức mỏ hàn 15W có thể cung cấp.

![](images/fig226.png)

*Hình 12-9. Dây bện đồng để gom thiếc hàn khỏi một mối hàn làm sai.*

## Kính lúp

Dù mắt bạn tốt đến đâu, một kính lúp cầm tay nhỏ, mạnh là thiết yếu khi bạn kiểm tra mối hàn.

Bộ ba thấu kính (three-lens) trong Hình 12-10 được thiết kế để cầm sát mắt và mạnh hơn kính đường kính lớn (large-diameter) trên Helping Hand, loại mà tôi không thấy hữu ích lắm. Kính nhựa hoàn toàn chấp nhận được nếu bạn nhẹ tay với chúng.

Đừng quên bạn cũng có thể đặt camera điện thoại ở chế độ macro, và dùng nó như một kính hiển vi cầm tay.

![](images/fig227.png)

*Hình 12-10. Ba kính này giống hệt nhau, nhưng nếu bạn chồng hai hoặc ba chiếc lại với nhau, bạn nhân tổng độ phóng đại lên.*

Tôi cũng thích dùng kính lúp đeo đầu (head-mounted) loại như trong Hình 12-11. Nó để tay bạn rảnh, di chuyển theo bạn, và vì nó có một thấu kính cho mỗi mắt, bạn giữ được lợi ích của cảm nhận chiều sâu. Bạn có thể chi rất nhiều tiền cho kính lúp đeo đầu (head-mounted) loại mà chuyên viên vệ sinh răng miệng dùng, nhưng với mục đích của chúng ta, một phiên bản rẻ hơn là đủ dùng.

![](images/fig228.png)

*Hình 12-11. Một kính lúp đeo đầu (head-mounted) giá rẻ (low-cost).*

## Ống Heat-Shrink

Khi đã nối hai dây bằng cách hàn chúng, bạn thường muốn bọc cách điện quanh mối nối, và cách tốt nhất để làm việc này là dùng *ống heat-shrink* (heat-shrink tubing). Bạn luồn ống qua các dây đã nối, rồi thổi luồng khí nóng vào cho đến khi ống ôm chặt mối nối. Hầu hết ống heat-shrink có thể co lại còn một nửa đường kính ban đầu.

![](images/fig229.png)

*Hình 12-12. Vài cỡ và màu ống heat-shrink.*

Một túi hoặc hộp chứa một bộ gồm ba hoặc bốn cỡ đường kính nhỏ sẽ đủ cho các dự án và bài tập trong cuốn sách này. Màu sắc chỉ mang tính thẩm mỹ. Xem hình 12-12.

Bất lợi duy nhất là để làm việc này, nên có một heat gun.

![](images/fig230.png)

*Hình 12-13. Một heat gun cỡ đầy đủ (full-size).*

![](images/fig231.png)

*Hình 12-14. Một heat gun nhỏ, phù hợp cho công việc điện tử khi làm co ống heat-shrink.*

## Heat gun

Công dụng chính của dụng cụ này với bạn là làm co ống heat-shrink. Một phiên bản cỡ đầy đủ (full-size) được cho trong Hình 12-13, nhưng thực ra quá mức bạn cần cho ống. Phiên bản thu nhỏ trong Hình 12-14 là đủ, và luồng khí nóng hẹp hơn của nó dễ giới hạn vào mối nối bạn đang làm hơn.

![](images/fig232.png)

*Hình 12-15. Đầu nối wire nut được đánh mã màu (color-coded). Bạn cần loại nhỏ nhất, màu xám.*

## Các phương án rẻ hơn (Lower-Cost)

Nếu bạn không muốn hàn—vì bất kỳ lý do gì— và bạn muốn tránh chi phí cho ống heat-shrink và heat gun, bạn vẫn có thể cần một cách nối dây với nhau và cách điện chúng, nhất là khi bạn cải biến bộ nguồn mà tôi sẽ mô tả ngay sau đây.

Cửa hàng kim khí gần nhà sẽ bán *wire nut*, loại thường được dùng ở Mỹ cho các kết nối trong hệ thống điện nhà ở. Với dây low-voltage, bạn sẽ cần cỡ nhỏ nhất, được đánh mã màu (color-coded) xám và được thiết kế để nối các cặp dây từ 22 đến 16 gauge. Xem Hình 12-15. Một gói nhỏ là đủ.

Các nước khác dùng những loại đầu nối dây riêng, nhưng loại nào thực ra không quan trọng, miễn là nó dùng được với dây 22-gauge.

Một lựa chọn khác là dùng *screw-terminal block* như trong Hình 12-16. Loại trong hình gồm nhiều đầu nối xếp thành hàng, cho phép bạn cắt ra bao nhiêu tuỳ ý.

Vì bạn sẽ chỉ tạo các kết nối low-voltage, bạn có thể chỉ cần xoắn các dây lại với nhau và dùng băng keo điện để cách điện, nhưng nó có thể bị bong ra theo thời gian.

![](images/fig233.png)

*Hình 12-16. Một screw-terminal block.*

## Perforated board

Khi bạn sẵn sàng lắp một bản sao cố định của mạch, bạn sẽ cần một thứ để gắn linh kiện lên trước khi hàn chúng, và thứ này thường là một mảnh *perforated board* (bo mạch đục lỗ). Nó còn được gọi là *perf board*, *prototyping board* hoặc *proto board*.

Loại dễ dùng nhất được mạ các dải đồng theo đúng mẫu của các dây dẫn ẩn bên trong breadboard. Điều này giúp bạn giảm thiểu sai sót bằng cách giữ nguyên bố trí linh kiện khi chuyển chúng sang perforated board. Một phiên bản khá cầu kỳ do Adafruit bán được cho trong Hình 12-17 ở trang sau. Họ gọi nó là board *perma-proto*.

![](images/fig234.png)

*Hình 12-17. Perforated board này có mẫu đường mạch đồng giống hệt mẫu dây dẫn bên trong breadboard.*

Nhược điểm của loại board này là nó không tiết kiệm chỗ (space-efficient) lắm và do đó có thể không vừa với hộp dự án. Để nén một mạch xuống kích thước tối thiểu, bạn có thể thử *point-to-point wiring* (đi dây điểm-nối-điểm) trên một perforated board trơn loại như trong Hình 12-18. Bạn có thể mua một tấm board khoảng 6” x 8” và cắt ra bao nhiêu tuỳ cần bằng cưa sắt. (Sợi thuỷ tinh trong perforated board thông thường sẽ có xu hướng làm cùn cưa gỗ.) Tôi sẽ chỉ bạn cách dùng board này trong Thí nghiệm 14.

![](images/fig235.png)

*Hình 12-18. Perforated board trơn (không có đường mạch đồng) để đi dây point-to-point.*

Perforated board cũng có loại với nhiều mẫu đường mạch đồng khác nhau, mà một số người ưa thích. Ví dụ *Cut-board* có các đường mạch song song mà bạn có thể cắt bằng dao ở chỗ muốn ngắt kết nối.

Ai hàn nhiều cũng có vẻ có một kiểu cấu hình board ưa thích, nhưng tôi nghĩ bạn sẽ cần làm quen với quá trình hàn trước khi bắt đầu khám phá các lựa chọn này.

## Hộp dự án

Đây chỉ là một chiếc hộp nhỏ (thường bằng nhựa, nhưng đôi khi bằng nhôm) có nắp tháo rời được. Như tên gọi cho thấy, mục đích của nó là chứa một trong các dự án điện tử của bạn. Bạn gắn switch, trimmer và LED vào các lỗ khoan trên nắp, và gắn mạch trên một perforated board đặt bên trong hộp. Bạn cũng có thể dùng hộp dự án để chứa một speaker nhỏ. Một hộp nhỏ được cho trong Hình 12-19.

![](images/fig236.png)

*Hình 12-19. Một hộp dự án nhỏ. Có kèm vít để cố định nắp.*

Bạn có thể tìm hàng chục ví dụ về hộp dự án bằng cách tìm trên mạng

```
"project box" electronics
```

Cho dự án báo động đột nhập mà tôi sẽ mô tả trong Thí nghiệm 17, bạn có thể dùng một hộp kích thước xấp xỉ dài 6", rộng 3" và cao 2".

## Mini-Grabbers

Trong các thí nghiệm trước, tôi đã gợi ý rằng bạn có thể kẹp một meter probe bằng kẹp cá sấu trên test lead, và dùng kẹp cá sấu ở đầu kia của lead để kẹp một sợi dây hoặc một linh kiện.

Một phương án gọn gàng hơn, nếu bạn muốn đo rảnh tay (hands-free), là mua một cặp *mini-grabbers* có những kẹp có lò xo (spring-loaded) nhỏ ở đầu, như trong Hình 12-20.

![](images/fig237.png)

*Hình 12-20. Meter lead kết thúc bằng “minigrabbers.”*

Cũng có meter lead kết thúc bằng kẹp cá sấu nhỏ, như những chiếc trong Hình 12-21. Hoặc, bạn có thể tiếp tục dùng test lead theo cách tôi đã gợi ý trước đây. Hãy nhớ rằng meter lead ngắn tiện cho công việc trên breadboard.

![](images/fig238.png)

*Hình 12-21. Meter lead kết thúc bằng kẹp cá sấu.*

## Nguồn điện

Tôi để món quan trọng nhất đến cuối. Một *AC adapter* cắm vào ổ điện và cấp DC (dòng điện một chiều) qua một sợi dây mà bạn có thể đưa tới breadboard. Hình 12-22 cho thấy một adapter 9V.

Nếu bạn định tiếp tục lắp mạch, mua một adapter về lâu dài sẽ tiết kiệm tiền so với chi phí dùng pin. Hơn nữa, hầu như mọi adapter 9V đều có thể cấp nhiều dòng điện hơn pin 9V.

Bạn có thể mua adapter cấp một điện áp cố định duy nhất, hoặc một *universal adapter* có switch chọn (selector-switch) cho phép bạn chọn trong một dải điện áp. Nghe thì hay—nhưng nó đắt hơn một chút, và có thể không cung cấp output ổn áp tốt (well-regulated) bằng.

![](images/fig239.png)

*Hình 12-22. Một AC adapter điển hình.*

“Well-regulated” có nghĩa là điện áp DC từ adapter nên cố định bất kể bạn đang tiêu thụ bao nhiêu dòng điện, và nên mượt và ổn định. Điều này quan trọng, vì ở Phần 4 các mạch sẽ dùng chip logic nhạy với xung nhọn điện áp. Do đó tôi đề nghị một adapter chỉ cấp 9VDC, và có thể bạn nên mua từ một nhà cung cấp chuyên về linh kiện điện tử. Ở Mỹ, đó sẽ là một nguồn trên mạng như All Electronics, Electronics Goldmine, Jameco Electronics hoặc protechtrader.com.

Hình 12-23 cho thấy điện áp tôi đo được từ một adapter tốt. Bạn có thể thấy những gợn nhỏ trên đường vẽ, nhưng chúng chỉ trong khoảng 0.02V. Điện áp trung bình gần 8.6V hơn là 9.0V, nhưng đường vẽ được ghi khi adapter này đang cấp 300mA qua 25 ohm, và tôi nghĩ 8.6V là thoả đáng cho các dự án trong cuốn sách này.

![](images/fig240.png)

*Hình 12-23. Output chấp nhận được từ một AC adapter.*

Hình 12-24 cho thấy hiệu năng của một adapter tệ hại. Output trong đồ thị dưới cho thấy có cải thiện nhờ thêm một capacitor làm mượt 47µF, nhưng vẫn không chấp nhận được. Tôi đề nghị khi bạn mua AC adapter, đây là một trường hợp bạn nên cân nhắc kỹ trước khi mua món rẻ nhất (lowest-priced) tìm được trên eBay.

![](images/fig241.png)

*Hình 12-24. Output này từ một AC adapter là không chấp nhận được. Đường vẽ dưới được ghi khi thêm một capacitor làm mượt 47µF.*

Vài điều khác cần ghi nhớ khi mua AC adapter:

- Adapter rẻ tiền có thể không chịu được quá tải nếu bạn vô tình short-circuit nó.

- Hãy chắc chắn output là DC, không phải AC. Hầu như mọi adapter đều cho output DC, nhưng có vài ngoại lệ.

- Tìm adapter định mức ít nhất 300mA (có thể viết là 0.3A).

- Loại phích cắm ở đầu dây power-output không quan trọng, vì có lẽ bạn sẽ cắt nó đi khi cải biến output để vừa với breadboard. (Tôi sẽ chỉ bạn cách làm việc này.)

- Một cách gọi đùa cho AC adapter là *wall wart* (mụn cóc trên tường), và đôi khi bạn có thể thấy từ này trong mô tả sản phẩm.

Đến đây hoàn tất danh sách các món liên quan đến việc làm mạch cố định. Giờ là lúc khám phá quá trình hàn.
