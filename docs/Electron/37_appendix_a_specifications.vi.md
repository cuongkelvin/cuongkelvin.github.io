# Phụ lục A: Thông số kỹ thuật

Phụ lục này cung cấp thông số kỹ thuật chi tiết và mã linh kiện của nhà sản xuất, sẽ hữu ích nếu bạn quyết định tự đi mua dụng cụ, vật tư và linh kiện điện tử. Các bảng ở đây cho thấy số lượng linh kiện và vật tư tiêu hao khác cần để hoàn thành các thí nghiệm từ 1 đến 30 trong năm phần của cuốn sách.

Để biết các gợi ý về nguồn bán lẻ có khả năng có hàng, xem Phụ lục B.

Để xem ảnh và thông tin giới thiệu, xem phần đầu của mỗi phần trong cuốn sách này. Các món được liệt kê ở đây theo cùng thứ tự.

## Bạn phải có

**Những món này là thiết yếu trong suốt cuốn sách:**

Multimeter, sổ ghi chép, nguồn 9V (pin hoặc AC adapter), test lead kẹp cá sấu, và dụng cụ cơ bản.

Nếu bạn muốn hàn, như mô tả trong Phần Ba, bạn sẽ cần mỏ hàn, thiếc hàn, perforated board, và Helping Hands (hoặc một thiết bị khác để giữ vật đang làm). Nên có kính lúp, ống heat-shrink và heat gun.

Breadboard sẽ là thiết yếu từ Phần Hai của cuốn sách trở đi, cùng với hookup wire bốn màu (mỗi màu ít nhất 10 feet) để làm jumper.

## Thông số kỹ thuật cho Phần Một

**Multimeter**

Nên dùng loại chỉnh thang đo tay (Manual-ranging), có thể đo điện áp, dòng điện, điện trở và tần số, có kiểm tra thông mạch, kiểm tra transistor và kiểm tra diode. Khả năng đo điện dung là một điểm cộng. Để xem thảo luận đầy đủ về meter, xem từ trang 2 trở đi.

**Kính bảo hộ**

Nhà sản xuất bất kỳ, giá thấp nhất có thể vì rủi ro khi làm việc điện tử là tối thiểu. Số lượng: 1 chiếc.

**Test lead**

Mỗi lead phải có một kẹp cá sấu ở mỗi đầu. Ưu tiên lead ngắn.

Ví dụ: Adafruit Short Wire Alligator Test Lead (bộ 12), mã sản phẩm Adafruit 1592. Số lượng: tối thiểu 5, lý tưởng gồm 1 đỏ, 1 xanh dương hoặc đen, và 3 màu khác.

**Pin**

Pin alkaline 9V, nhãn hiệu bất kỳ. Số lượng: tối thiểu 2. Có thể cần thêm pin thay thế tuỳ cường độ và thời gian sử dụng.

**Đầu nối pin (tuỳ chọn)**

Với pin 9V, món này có thể được mô tả là *battery snap*. Một đầu của nó là các đầu nối vào cực của pin 9V, còn đầu kia kết thúc bằng các dây trần.

Ví dụ: Eagle Plastic Devices `121-0426/O-GR`, hoặc Keystone Electronics `232`. Số lượng: 1.

**Fuse**

Loại ống thuỷ tinh, cỡ 2AG (đường kính xấp xỉ 5mm), loại đứt nhanh (fast-blowing), giá trị 1A và 3A, định mức điện áp bất kỳ. Bạn có thể thay bằng fuse ô tô từ cửa hàng phụ tùng ô tô.

Ví dụ fuse thuỷ tinh: Littelfuse `0225001.MXP` hoặc `0225003.MXP`. Số lượng: Ít nhất 1 cho mỗi giá trị.

**Light-Emitting Diode: Đỏ thông dụng**

Nhà sản xuất bất kỳ. Cho phần một và hai của cuốn sách, nên dùng đường kính 5mm, vì dễ cầm nắm hơn (cũng được bán dưới cỡ `T1-3/4`). Cho phần ba, bốn và năm, nên dùng loại 3mm để vừa bố trí mạch. Ưu tiên màu đỏ vì bước sóng này cần điện áp thuận và dòng điện thấp hơn một số màu khác, đó là một thuộc tính hữu ích trong các mạch mà LED được điều khiển trực tiếp từ chip logic.

Hãy tìm LED có lượng ánh sáng phát ra cao, đo bằng *millicandela*, viết tắt *mcd*. Giá trị `400` mcd là tốt. LED *Diffuse* (tán xạ) có thể dễ nhìn hơn loại bọc nhựa *water-clear* (trong suốt). Ví dụ: Kingbright `WP710A10SRD/D` hoặc `/E` hoặc `/F` (3mm), Kingbright `WP7113SRD/D` hoặc `/E` hoặc `/F` (5mm), hoặc Lite-On `LTL-4263` (5mm).

**Resistor**

Một phần tư watt (One-quarter-watt) (250mW), ưu tiên dung sai 5%, chiều dài lead bất kỳ, các giá trị khác nhau. Xem các linh kiện liệt kê trong hình A-1, A-2, A-4, A-5 và A-6. Nhà sản xuất bất kỳ.

**Tấm nối hoặc ke góc kim loại**

Cỡ tối thiểu 1/2” x 1”, phải được mô tả là *galvanized* (mạ kẽm nhúng nóng) hoặc *zinc plated* (mạ kẽm) (không phải đồng thau, không phải thép không gỉ). Ví dụ: National Hardware 4-pack model `N226-761`. Số lượng: 4 tấm hoặc ke.

![](images/fig511.png)

*Hình A-1. Bảng này cho thấy số lượng linh kiện cho các thí nghiệm từ 1 đến 5 trong Phần Một của cuốn sách. Cột có tiêu đề “If re-used” giả định rằng bạn sẵn lòng tái sử dụng (re-use) các linh kiện từ mỗi thí nghiệm trước, chỉ trong Phần Một. Cột có tiêu đề “If not re-used” giả định rằng bạn sẽ không tái sử dụng (re-use) bất kỳ linh kiện nào từ bất kỳ dự án trước nào.*

**Đồng xu mạ đồng (Copper-Plated)**

Nếu nơi bạn sống không có đồng xu mạ đồng (copper-plated), bất kỳ vật bằng đồng nào khác cũng được, miễn là diện tích bề mặt của chúng xấp xỉ một đồng xu nhỏ. Ở cửa hàng đồ thủ công, bạn sẽ tìm thấy các đồ trang trí; ở cửa hàng kim khí, có thể bạn mua được một đoạn ống đồng ngắn và cưa nó thành từng khúc bằng cưa sắt; và ở cửa hàng phụ tùng ô tô, có thể bạn tìm thấy kẹp cá sấu mạ đồng (copper-plated). Hãy nhớ rằng đồng sẽ bị đổi màu do các phản ứng hoá học trong thí nghiệm này.

**Sổ ghi chép**

Sổ bất kỳ có ít nhất 50 trang trắng không kẻ dòng, đủ lớn để vẽ sơ đồ cũng như ghi chú.

## Thông số kỹ thuật cho Phần Hai

**Tuốc nơ vít mini**

Một bộ như mã Stanley `66-052` gồm lưỡi Phillips (bake) và lưỡi dẹt. Số lượng: 1.

**Kìm mũi dài nhỏ (Long-Nosed)**

Dài không quá 5 inch. Rẻ nhất có thể, nhà sản xuất bất kỳ. Số lượng: 1.

**Kìm cắt dây**

Dài không quá 5 inch. Rẻ nhất có thể, nhà sản xuất bất kỳ. Cân nhắc mua chúng theo bộ có cả kìm mũi dài (long-nosed). Số lượng: 1.

**Kìm cắt sát (Flush Cutters) (Tuỳ chọn)**

Rẻ nhất có thể, nhà sản xuất bất kỳ. Số lượng: 1.

**Kìm mũi nhọn (Sharp-Nosed) (tuỳ chọn)**

Thường dài 4 inch. Có thể có trong một bộ cùng kìm, kìm cắt dây và kìm cắt sát. Thường được bán để làm đồ trang sức.

Ví dụ: Sản phẩm Amazon `B07QVPGX7H`. Số lượng: 1.

**Kìm tuốt dây**

Phải tuốt được dây 22-gauge (còn gọi là dây 22 AWG).

Ví dụ: Dụng cụ tuốt dây Irwin, mã sản phẩm của nhà sản xuất `2078309`. Số lượng: 1.

**Breadboard**

Món này có thể được mô tả là *solderless breadboard*, *PCB board*, hoặc *prototyping board*. Phải là loại dual-bus, tối thiểu 800 lỗ (tie-points). Một sọc đỏ và một sọc xanh dương phải được in dọc mỗi bus để phân biệt chúng rõ ràng.

Ví dụ: Elegoo `MB-102` tại Amazon, hoặc `PRT-00112` tại Sparkfun, hoặc `2157706` tại Jameco. Số lượng: 1, dù có thêm sẽ hữu ích nếu bạn muốn giữ lại một mạch đã lắp thay vì tháo nó ra để có chỗ cho mạch tiếp theo.

![](images/fig512.png)

*Hình A-2. Bảng này cho thấy số lượng linh kiện cho các thí nghiệm từ 6 đến 11 trong Phần Hai của cuốn sách. Cột có tiêu đề “If re-used” giả định rằng bạn sẵn lòng tái sử dụng (re-use) các linh kiện từ mỗi thí nghiệm trước, chỉ trong Phần Hai. Cột có tiêu đề “If not re-used” giả định rằng bạn sẽ không tái sử dụng (re-use) bất kỳ linh kiện nào từ bất kỳ dự án trước nào.*

**Hookup wire**

Đôi khi được gọi là *bulk wire*. Nhà sản xuất bất kỳ, 22 gauge (còn gọi là 22 AWG), đồng hoặc đồng mạ thiếc, lõi đặc, định mức điện áp bất kỳ, tối thiểu mỗi màu đỏ, xanh dương, vàng và xanh lá 10 feet. Có thể thay bằng các màu khác nhưng sẽ không khớp với các sơ đồ trong sách.

Ví dụ: Adafruit Hook-up Wire Set, mã hàng `1311`.

**Dây nhiều sợi (Stranded Wire) (tuỳ chọn)**

Nhà sản xuất bất kỳ, 22 gauge (còn gọi là 22 AWG), đồng hoặc đồng mạ thiếc, định mức điện áp bất kỳ, tối thiểu 25 feet, màu bất kỳ.

**Jumper (tuỳ chọn)**

Bạn có thể mua jumper làm sẵn (pre-made) thay vì tự làm từ hookup wire, dù màu sắc sẽ không khớp với các sơ đồ trong sách này. Nếu bạn mua một hộp tổng hợp, một hộp là đủ. Nhà sản xuất bất kỳ. Dùng từ khoá tìm kiếm này, kể cả dấu ngoặc kép:

```
"jumper wire" assorted box
```

**Slide switch**

Cho Thí nghiệm 6, dùng với jumper kẹp cá sấu: Single pole, double throw (SPDT), ON-ON, định mức điện áp bất kỳ, định mức dòng điện bất kỳ, loại tiếp điểm bất kỳ, loại cực bất kỳ, **khoảng cách cực lý tưởng 5mm hoặc 0 .2” .**

Ví dụ: E-Switch `EG1201` hoặc `EG1201A`. Số lượng: 2.

Cho mọi thí nghiệm khác: Single pole, double throw (SPDT), ON-ON, định mức điện áp bất kỳ, định mức dòng điện bất kỳ, loại tiếp điểm bất kỳ, cực solder-pin hoặc through-hole với **khoảng cách 0 .1” hoặc 2 .5mm để vừa bread-**

**board. Số lượng: 3. Tactile switch**

Pushbutton tròn thu nhỏ có hai chân hàn cách nhau 0.2”. Điện áp bất kỳ, dòng điện bất kỳ.

Ví dụ: Alps `SKRGAED-010`, hoặc TE Connectivity `FSM2JART`, hoặc Panasonic `EVQ-PV205K`, hoặc Eagle/ Mountain Switch `TS7311T1601-EV`.

Bạn có thể thay bằng tactile switch hình chữ nhật (không phải vuông) có hai chân gấp khúc cách nhau 6mm hoặc 6.5mm nếu bạn sẵn lòng nắn thẳng chân bằng kìm, để cắm chúng vào breadboard.

Ví dụ: Panasonic `EVQ-PE605T` hoặc C&K `PTS635SH50LFS`. Những khác biệt nhỏ trong mã linh kiện có thể chỉ màu của switch hoặc các thuộc tính không quan trọng khác. Xem hình vẽ trong Hình 6-22. Số lượng: 10.

![](images/fig513.png)

*Hình A-3. Yêu cầu khoảng cách chân cho trimmer.*

**Relay**

DPDT, loại “2 Form C”, có coil định mức 9VDC, định mức tiếp điểm bất kỳ, dòng chuyển mạch bất kỳ, non-latching, có chân hàn.

Ví dụ: Omron `G5V-2-H1-DC9`, hoặc Omron `G5V-2-DC9`, hoặc Fujitsu `RY-9W-K`, hoặc Axicom

```
V23105-A5006-A201.
```

Nếu bạn thay bằng một relay khác, bạn có nguy cơ bố trí chân của nó không tương thích. Bạn sẽ cần đọc datasheet của relay và so sánh bố trí và chức năng được cho ở trang 63.

**Trimmer Potentiometer**

Đôi khi chúng được liệt kê là *trimpots*, dù đó thực ra là thương hiệu thuộc sở hữu của Bourns. Chúng cũng có thể được mô tả là *trimmer resistors* hoặc đơn giản là *trimmers*. Cho các thí nghiệm trong cuốn sách này, đây là các yêu cầu chính cho một trimmer vừa với không gian tôi đã dành trên breadboard:

Kích thước vật lý: Đường kính (nếu tròn) hoặc chiều dài cạnh (nếu vuông) phải từ 6mm đến 8mm. Nó cũng có thể được xếp loại 1/4”.

Một vòng (Single-turn), chỉnh ở mặt trên (top-adjusted) (không phải chỉnh ở cạnh bên (side-adjusted)).

Các bố trí chân chấp nhận được thể hiện bên trong footprint của một số trimmer trong Hình A-3. Một số trimmer có chân thẳng và tròn, trong khi số khác dẹt và gấp khúc (xem Hình 6-23). Chân thẳng trượt vào breadboard dễ hơn và có thể bám chắc hơn. Chân gấp khúc có thể chấp nhận được nếu bạn nắn bớt chỗ gấp bằng kìm.

Ví dụ gồm TT Electronics dòng `36F` hoặc `36PR`, Amphenol dòng `N-6L50`, Vishay dòng `T7`, và Bourns dòng `3306F, K, P, W`, hoặc Bourns dòng `3362F,` `H, P, R`. Các số và chữ bổ sung trong mã linh kiện sẽ thay đổi tuỳ giá trị điện trở và các yếu tố khác.

**Transistor**

Transistor lưỡng cực NPN `2N3904` được dùng trong suốt cuốn sách này. Các chữ thêm vào mã linh kiện có thể mô tả kiểu đóng gói, và có thể bỏ qua, miễn là bạn mua phiên bản through-hole, không phải surface-mount.

Ví dụ: On Semiconductor `2N3904BU`. Số lượng: 10.

**Capacitor**

Nên dùng ceramic capacitor cho các giá trị đến và bao gồm 1µF, electrolytic trên 1µF. Bạn có thể thay electrolytic bằng ceramic capacitor, nhưng tránh dùng electrolytic capacitor thay cho ceramic, trừ khi bạn chắc chắn chiều dòng điện sẽ không đảo ngược. Loại ceramic capacitor cụ thể không quan trọng, nhưng hãy tìm loại có điện áp làm việc 25VDC. Với electrolytic, hãy tìm điện áp làm việc 12VDC (định mức cao hơn cũng được, nhưng linh kiện sẽ to hơn và có thể đắt hơn). Xem hình A-1, A-2, A-4, A-5 và A6 về giá trị và số lượng.

**Loa**

Còn được mô tả là *speaker*. Nếu được hỏi chỉ định loại, hãy chọn loại điện từ. Cỡ đường kính 40mm đến 50mm (khoảng 2”), định mức 250mW (0.25W) trở lên, trở kháng 8 ohm, lý tưởng là kết thúc bằng dây lead.

Ví dụ: CUI Devices `GF0501`. Số lượng: 1.

## Thông số kỹ thuật cho Phần Ba

**AC adapter**

Có thể được mô tả là *AC-DC Adapter*, nhưng nếu không, hãy kiểm tra rằng nó có output DC, không phải AC. Tránh các adapter *universal* có nhiều output chọn được, có thể không được ổn áp tốt (well-regulated) bằng adapter một output (single-output). Output 9VDC, tối thiểu 300mA (0.3A). Dây output có thể kết thúc bằng phích bất kỳ, vì bạn sẽ cắt bỏ nó. Số lượng: 1.

**Mỏ hàn công suất thấp (Low-Wattage)**

Cho công việc điện tử, nên có định mức 15W. Hãy mua loại nhỏ nhất bạn tìm được. Bạn có thể tìm loại kèm giá đỡ, miễn là đó là giá đỡ thật, nặng, không chỉ là một miếng kim loại dập. Đầu mỏ hàn phải đủ nhỏ để hàn linh kiện trên perforated board có khoảng cách lỗ 0.1”.

Ví dụ: Weller `SP15NUS`. Số lượng: 1.

**Giá đỡ mỏ hàn**

Để giữ mỏ hàn an toàn. Món này có thể được tích hợp với Helping Hands (xem bên dưới).

Ví dụ: Weller `PH70`, dù các nhãn hiệu khác có thể rẻ hơn. Số lượng: 1.

**Thiếc hàn**

Phải là *electronic solder* (thiếc hàn điện tử) có *rosin core* (lõi nhựa thông). Độ dày có thể từ 0.02” đến 0.04” (0.5mm đến 1mm). Số lượng: Nếu bạn chỉ muốn hàn vài dự án, ba feet thiếc hàn là đủ.

**Mỏ hàn công suất trung bình (Medium-Wattage) (tuỳ chọn)**

Cho các linh kiện lớn hơn hấp thụ nhiều nhiệt. Ví dụ: Weller Therma-Boost `TB100`. Số lượng: 1.

**Kính lúp**

Kính lúp cầm tay bất kỳ đường kính khoảng 1”, để có thể cầm sát mắt. Kính lúp loupe của thợ kim hoàn cũng được.

![](images/fig514.png)

*Hình A-4. Bảng này cho thấy số lượng linh kiện cho các thí nghiệm từ 12 đến 14 trong Phần Ba của cuốn sách. Cột có tiêu đề “If re-used” giả định rằng bạn sẵn lòng tái sử dụng (re-use) các linh kiện từ mỗi thí nghiệm trước, chỉ trong Phần Ba. Cột có tiêu đề “If not re-used” giả định rằng bạn sẽ không tái sử dụng (re-use) bất kỳ linh kiện nào từ bất kỳ dự án trước nào.*

**Helping Hands (tuỳ chọn)**

Có nhiều biến thể. Để tránh các kết quả không liên quan, hãy dùng từ khoá tìm kiếm có dấu ngoặc kép, như

```
"helping hands" electronics
```

Chọn phiên bản nào bạn thấy ưng mắt. Đôi khi có kèm giá đỡ mỏ hàn, điều này hữu ích. Có thể có kèm kính lúp, nhưng không hữu ích lắm, vì nó không cầm tay (hand-held) được và phóng đại chưa tới x2.

**Gỗ dán (tuỳ chọn)**

Để bảo vệ mặt bàn làm việc khi hàn. Bất kỳ tấm gỗ dán hoặc ván ép tương tự nào, dày ít nhất 1/4”.

**Kẹp cá sấu bằng đồng (tuỳ chọn)**

Tìm ba từ này, đặt trong dấu ngoặc kép. Đồng tản nhiệt hiệu quả hơn thép, nhưng nếu bạn cắt một kẹp cá sấu từ một test lead thì nó cũng khá hiệu quả.

**Perforated board (không mạ)**

Chỉ cần trong Thí nghiệm 14. Đừng dùng board có mạ cho thí nghiệm này. Nếu tìm kiếm không hiệu quả, hãy thử:

```
unplated prototyping board
```

Nó cũng có thể được gọi là *phenolic board*. Board không mạ còn được gọi là *unclad* hoặc *untraced*. Vectorboard của Vector Electronics là một ví dụ, nhưng tương đối đắt. Số lượng: Một tấm khoảng 4” x 8” là đủ cho ba dự án nhỏ.

**Perforated board (có mạ)**

Loại board này được dùng cho phiên bản hoàn chỉnh của Thí nghiệm 18, nhưng bạn có thể dùng nó cho các dự án khác mà bạn muốn tạo một bản sao vĩnh viễn của một mạch đã lắp trên breadboard. Để tiện, hãy dùng loại có các đường đồng theo cùng mẫu với các kết nối bên trong breadboard.

Hãy thử BusBoard `SB830`, GC Electronics `22-508`, hoặc vào Adafruit và tìm *Perma-Proto*. Số lượng: 1 cho mỗi dự án bạn muốn làm vĩnh viễn.

**Ống Heat-Shrink**

Giá cả chênh lệch nhiều; eBay có thể là nguồn tốt nhất cho một bộ tổng hợp. Dùng ống 1/4” và 3/8” cho hầu hết các dự án nhỏ (nó co lại còn khoảng 50% đường kính khi nguội). Số lượng: Khoảng 24” mỗi cỡ (có thể được bán theo đoạn nhỏ). Màu bất kỳ.

**Heat gun (tuỳ chọn)**

Bạn có thể dùng máy sấy tóc để kích hoạt ống heat-shrink, nhất là nếu bạn thêm một vòi giấy hình nón (cone-shaped) để hướng luồng khí, nhưng heat-gun hoạt động tốt hơn. Hãy mua loại rẻ nhất, nhỏ nhất bạn tìm được, cho công việc điện tử. Tôi không khuyên dùng heat gun không dây, vì chúng nặng hơn và đắt hơn.

Ví dụ: NTE `HG-300D`, hoặc Wagner Furno `300`. Số lượng: 1.

**Que đo có móc (tuỳ chọn)**

Cho multimeter, mỗi que có một móc nhỏ xíu có lò xo (spring-loaded) ở một đầu và một phích cắm vào meter ở đầu kia. Hãy tìm *mini-grabbers* nhưng cẩn thận đừng mua test lead có móc ở cả hai đầu. Số lượng: 1 đen, 1 đỏ, thường được bán theo cặp.

**Vít máy (bu lông) (tuỳ chọn)**

Để gắn perforated board vào bên trong hộp dự án, dùng bu lông đầu bằng (flat-headed) cỡ #3 hoặc #4 dài 3/8” và 1/2”. Nguồn tôi ưa thích cho loại đồ kim khí này là McMaster-Carr. Mua số lượng tương đương đai ốc khoá có vòng nylon (nylon-insert).

**Hộp dự án (tuỳ chọn)**

Còn được gọi là *plastic enclosures* (vỏ nhựa). Để thu hẹp tìm kiếm, tôi gợi ý từ khoá này, kể cả dấu ngoặc kép:

```
"project box" electronics
```

Loại rẻ nhất và dễ dùng nhất làm bằng nhựa ABS. Số lượng: 1 cho mỗi dự án vĩnh viễn.

**Header (tuỳ chọn)**

Các dải phích và socket nhỏ xíu. Bẻ ra số lượng bạn cần.

Ví dụ: Mill-Max `800-10-064-10001000` và `801-93-050-10-001000` từ các nhà cung cấp điện tử lớn, hoặc 3M `929974-01-36RK` và `929834-01-36-` `RK`. Số lượng: 1 dải 64 phích, 1 dải 64 socket.

## Thông số kỹ thuật cho Phần Bốn

**Chip mạch tích hợp (Integrated Circuit)**

Xem các trang đầu của Phần Bốn để đọc phần thảo luận về chip. Dù mọi chip bạn cần được liệt kê trong Hình A-5, nên mua thêm một chip dự phòng cho mỗi loại, vì chúng có thể bị hỏng do điện áp sai, ngược cực tính, output quá tải, hoặc tĩnh điện.

Nhà sản xuất nào cũng được. *Package* của chip chỉ kích thước vật lý của nó, và cũng có thể được gọi là *form factor*. Thuộc tính này nên được kiểm tra kỹ khi đặt hàng, để tránh mua nhầm chip surface-mount. Mọi chip logic phải ở package *through-hole DIP* (nghĩa là dual-inline package với hai hàng chân có khoảng cách 0.1”). Nó cũng có thể được gọi là *PDIP* (nghĩa là plastic dual-inline package). Các ký hiệu DIP và PDIP có thể được thêm số chân phía sau, như DIP-14 hay PDIP-16.

Chip Surface-mount thường có ký hiệu package bắt đầu bằng S, như SOT hay SSOP. Đừng mua bất kỳ chip nào có package loại “S”.

Hai họ chip được dùng trong cuốn sách này: họ 4xxx và họ 74HCxx. Mã linh kiện sẽ có thêm chữ hoặc số do từng nhà sản xuất thêm vào làm tiền tố hoặc hậu tố, như `SN74HC00DBR` (một chip của Texas Instruments) hay `MC74HC00ADG` (của On Semiconductor). Các phiên bản này giống hệt nhau về chức năng. Nhìn kỹ, bạn sẽ thấy mã chung `74HC00` nằm trong các mã riêng này. Khi tìm trong catalog, hãy dùng mã linh kiện không có tiền tố và hậu tố viết tắt; ví dụ, `74HC08` thay vì `SN74HC08N`.

Các chip logic TTL cũ, như dòng `74LSxx`, có vấn đề tương thích. Chúng không được dùng hay khuyên dùng cho bất kỳ dự án nào trong cuốn sách này.

**555 Timer**

Hãy cẩn thận chọn phiên bản *TTL* (còn gọi là phiên bản *bipolar*), không phải phiên bản CMOS, cho các dự án trong cuốn sách này. Đây là một số hướng dẫn:

Phiên bản TTL thường ghi “TTL” hoặc “bipolar” trong datasheet, chỉ định nguồn tối thiểu không dưới 4.5V hoặc 5V, chỉ định dòng tiêu thụ khi không hoạt động ít nhất 3mA, và sẽ cấp hoặc hút 200mA. Mã linh kiện thường bắt đầu bằng `LM555`, `NA555`, `NE555`, `SA555`, hoặc `SE555`. Nếu bạn tìm theo giá, các phiên bản TTL của 555 timer thường có giá bằng một nửa phiên bản CMOS.

Nếu còn nghi ngờ, hãy xem datasheet. Phiên bản CMOS luôn ghi “CMOS” ở các trang đầu của datasheet, và trong hầu hết trường hợp chúng cho phép nguồn tối thiểu thấp hơn là 2V. Chúng công bố dòng tiêu thụ khi không hoạt động tính bằng microamp (không phải miliamp), và sẽ không cấp hoặc hút quá 100mA. Mã linh kiện gồm `TLC555`, `ICM7555`, và `ALD7555`.

**Màn hình Seven-Segment**

Màn hình dùng trong Thí nghiệm 18 phải là thiết bị LED, cao 0.56”, ưu tiên màu đỏ dòng thấp (low-current), common cathode, có thể hoạt động ở điện áp thuận 2.2V và dòng điện thuận 5mA.

Ví dụ gồm Broadcom/Avago `HDSP-` `513E`, hoặc Lite-On `LTS-547AHR`, hoặc Inolux `INND-TS56RCB`, hoặc Kingbright `SC56-` `21EWA`. Xem Hình 18-1 về kích thước và khoảng cách chân.

![](images/fig515.png)

*Hình A-5. Bảng này cho thấy số lượng linh kiện cho các thí nghiệm từ 15 đến 23 trong Phần Bốn của cuốn sách. Cột có tiêu đề “If re-used” giả định rằng bạn sẵn lòng tái sử dụng (re-use) các linh kiện từ mỗi thí nghiệm trước, chỉ trong Phần Bốn. Cột có tiêu đề “If not re-used” giả định rằng bạn sẽ không tái sử dụng (re-use) bất kỳ linh kiện nào từ bất kỳ dự án trước nào.*

![](images/fig516.png)

*Hình A-6. Bảng này cho thấy số lượng linh kiện cho các thí nghiệm từ 24 đến 30 trong Phần Năm của cuốn sách. Cột có tiêu đề “If re-used” giả định rằng bạn sẵn lòng tái sử dụng (re-use) các linh kiện từ mỗi thí nghiệm trước, chỉ trong Phần Năm. Cột có tiêu đề “If not re-used” giả định rằng bạn sẽ không tái sử dụng (re-use) bất kỳ linh kiện nào từ bất kỳ dự án trước nào.*

## Thông số kỹ thuật cho Phần Năm

**Nam châm neodymium**

Tôi gợi ý K&J Magnetics làm nguồn cung cấp, vì trang này có nhiều biến thể và duy trì một tài liệu nhập môn rất bổ ích về nam châm. Đường link:

```
www.kjmagnetics.com/neomaginfo.asp
```

**Dây 16-Gauge**

Chỉ cần cho ăng-ten trong Thí nghiệm 28. Nếu giá quá cao, hãy thử 50 hoặc 100 feet dây 22-gauge. Nếu bạn sống tương đối gần một đài radio AM, nó sẽ đủ dùng.

**Tai nghe High-Impedance**

Chỉ cần cho Thí nghiệm 28, nó phải là loại high-impedance và có thể đặt mua từ các nguồn như

```
www.scitoyscatalog.com
www.mikeselectronicparts.com
```

**Diode germanium**

Có sẵn từ cùng các nguồn với tai nghe high-impedance ở trên. Một số cũng có thể có từ các nhà cung cấp lớn Digikey, Mouser, hoặc Newark. Lý tưởng là nó sẽ được mô tả là “phù hợp cho máy thu radio tinh thể.”

**Board Arduino Uno hoặc board Arduino Nano**

Có sẵn rộng rãi từ các nguồn từ Mouser đến Amazon.
