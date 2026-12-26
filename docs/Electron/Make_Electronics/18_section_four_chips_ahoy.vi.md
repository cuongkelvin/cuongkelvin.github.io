# Phần Bốn: Chip, khởi hành!

Trước khi đi vào chủ đề hấp dẫn về chip mạch tích hợp (thường được gọi là *IC* hoặc đơn giản là *chip*), tôi phải nói rằng một số việc tôi yêu cầu bạn làm trong các thí nghiệm trước lẽ ra có thể làm nhanh hơn nếu bạn dùng chip.

Điều này có nghĩa là bạn đã phí thời gian sao? Không, hoàn toàn không, vì bạn vẫn cần biết resistor, capacitor và transistor tương tác với nhau thế nào. Những bộ phận cơ bản này, gọi đúng tên là *linh kiện rời* (discrete components), sẽ tiếp tục được dùng trong các mạch suốt phần còn lại của cuốn sách.

Tuy nhiên, chip có thể đơn giản hoá mạch, và có thể gây nghiện khi nghịch, dù có lẽ bạn sẽ không phấn khích đến mức như nhân vật trong Hình 15-1.

Các dụng cụ, thiết bị, linh kiện và vật tư mô tả dưới đây sẽ hữu ích trong các thí nghiệm 15 đến 24, ngoài các món tôi đã khuyên dùng trước đây.

## Chọn chip

Hình 15-2 cho thấy hai chip mạch tích hợp. Chiếc ở trên có chân cách nhau 0.1” để chúng cắm vừa qua lỗ trên breadboard hoặc perforated board, và vì lý do này nó thường được gọi là thiết kế *through-hole*. Tôi sẽ chỉ dùng dạng này, vì nó dễ cầm nắm. Chip nhỏ hơn là thiết kế *surface-mount*, loại tôi sẽ không dùng, vì nó không vừa breadboard hay perforated board và khó cầm nắm. (Nhiều chip surface-mount nay còn nhỏ hơn chiếc trong hình.)

Thân của chip được gọi là *package* (vỏ), và được làm bằng nhựa hoặc resin. Chip through-hole thường được bán dưới dạng *dual-inline package*, nghĩa là nó có một hàng chân dọc mỗi bên. Từ viết tắt của nó là *DIP* hoặc (khi làm bằng nhựa) *PDIP*.

![](images/fig281.png)

*Hình 15-1. Hình mẫu của tôi.*

Các package *Surface-mount* thường được nhận diện bằng từ viết tắt bắt đầu bằng chữ S, như *SOIC*, nghĩa là “small-outline integrated circuit.” Có rất nhiều biến thể surface-mount, nhưng tất cả đều nằm ngoài phạm vi cuốn sách này, và nếu tự mua linh kiện, bạn nên cẩn thận để không chọn nhầm chip surface-mount. Hướng dẫn cho bạn:

- Tránh mọi dạng chip bắt đầu bằng chữ S, như SMT hoặc SMD. Cũng tránh part number bắt đầu bằng SO, SOIC hoặc SSOP, và các tiền tố tương tự như TSSOP hoặc TVSOP. Đây đều là các dạng surface-mount đòi hỏi xử lý đặc biệt.

Ẩn bên trong package là một mạch được khắc trên một tấm silicon nhỏ xíu. Đây là nguồn gốc của thuật ngữ “chip” (mảnh), dù toàn bộ linh kiện nay thường được gọi là chip, và tôi sẽ theo quy ước đó ở đây. Những sợi dây nhỏ xíu bên trong package nối mạch với các hàng chân nhô ra ở hai bên.

Chip PDIP trong Hình 15-2 có bảy chân mỗi hàng, tổng cộng 14 chân. Các chip khác có thể có 4, 8, 16 hoặc nhiều chân hơn.

![](images/fig282.png)

*Hình 15-2. Một chip through-hole (trên) và một chip surface-mount (dưới).*

Hầu như chip nào cũng có in part number trên thân. Hãy để ý trong ảnh rằng dù hai chip trông khá khác nhau, cả hai đều có “74” trong part number. Đó là vì cả hai đều là chip logic được gán số từ 7400 trở lên khi chúng được giới thiệu cách đây vài thập kỷ. Chúng được gọi là thành viên của *họ 74xx*, và vẫn cực kỳ hữu ích.

Bạn cần hiểu part number, nên tôi đã đưa một bản tóm tắt nhanh trong Hình 15-3. Các chữ cái đầu cho biết nhà sản xuất—điều bạn có thể bỏ qua, vì nó không tạo khác biệt gì với mục đích của chúng ta. Rồi bạn đến 74, là “họ” (family), sau đó bạn thấy thêm hai chữ cái (đôi khi ba), là “thế hệ” (generation) của họ đó. Họ 7400 đã trải qua nhiều thế hệ, gồm 74L, 74LS, 74C, 74HC và 74AHC. Còn nhiều thế hệ nữa, nhưng tôi sẽ dùng thế hệ HC vì hầu như mọi chip 7400 đều có ở dạng này, chúng không quá đắt, và không dùng nhiều điện. Các thế hệ sau cho tốc độ cao hơn, nhưng với mục đích của chúng ta thì không cần thiết.

![](images/fig283.png)

*Hình 15-3. Hiểu part number của một chip trong họ 7400.*

Sau các chữ cái cho biết thế hệ, bạn sẽ thấy một dãy hai, ba, bốn hoặc (đôi khi) năm chữ số. Chúng cho biết mục đích và chức năng cụ thể của chip này. Nếu bạn có bao giờ muốn lướt qua danh sách đầy đủ, hãy tìm

```
list 7400 integrated circuits
```

và bạn có thể bắt đầu bằng việc nhấn vào kết quả là một mục Wikipedia.

Cuối cùng, part number sẽ kết thúc bằng một chữ cái khác, hoặc hai chữ cái, hoặc nhiều hơn. Chữ N có nghĩa là chip ở dạng DIP, thông tin quan trọng nếu bạn không thể xem ảnh của nó.

Mục đích của lời giải thích dài này là giúp bạn hiểu các danh mục catalog nếu bạn đi mua chip. Bạn có thể tìm “74HC00” và công cụ tìm kiếm trên các trang bán hàng trực tuyến thường đủ thông minh để cho bạn thấy các chip phù hợp từ nhiều nhà sản xuất, dù part number đầy đủ sẽ có chữ cái đứng trước và sau cụm tìm kiếm của bạn.

Mọi chip cần cho các thí nghiệm trong phần này của sách được liệt kê trong các bảng linh kiện ở Phụ lục A.

## Đế IC

Nếu bạn định “bất tử hoá” mạch nào bằng thiếc hàn, tôi đề nghị bạn tránh hàn trực tiếp chân chip, vì bạn sẽ rất khó gỡ hàn nhiều chân nếu đi dây sai. Bạn có thể loại bỏ rủi ro nếu mua vài *DIP socket* (đế DIP) như trong Hình 15-4.

![](images/fig284.png)

*Hình 15-4. Đế sẽ bảo vệ bạn khỏi rủi ro hàn chip sai.*

Trước tiên bạn hàn đế vào board, rồi cắm chip vào đế, và không cần hàn thêm gì. Cho các dự án trong cuốn sách này, bạn có thể dùng loại đế rẻ nhất tìm được (bạn không cần trả thêm tiền cho tiếp điểm gold-plated).

![](images/fig285.png)

*Hình 15-5. Một màn hình LED 7-segment.*

## Màn hình số

Một trong các dự án chip của tôi sẽ hiển thị output bằng *màn hình số* (numeric display) 7-segment—kiểu chữ số mà bạn vẫn thấy trên một số đồng hồ số và lò vi sóng. Một ví dụ về màn hình LED 7-segment được cho trong Hình 15-5. Để biết thông tin mua hàng, xem Phụ lục A.

## Voltage regulator

Vì nhiều chip logic cần 5VDC, bạn sẽ thêm một *voltage regulator* (bộ ổn áp) vào AC adapter hoặc pin. Regulator nhận bất kỳ điện áp input nào từ 7.5VDC đến 12VDC và cấp đúng 5VDC ở output.

![](images/fig286.png)

*Hình 15-6. Voltage regulator này cấp 5VDC khi được cấp bất kỳ điện áp nào từ 7.5VDC đến 12VDC.*

LM7805 không phải là regulator hiện đại nhất, nhưng nó bền và rẻ. Part number sẽ có một chữ viết tắt đứng trước hoặc sau, cho biết nhà sản xuất và kiểu package, mà bạn có thể bỏ qua, miễn là package trông giống chiếc trong Hình 15-6.

## Diode

Một linh kiện cơ bản chưa cần đến trong các thí nghiệm đến giờ là chiếc *diode* khiêm tốn. Giống LED (mà bạn còn nhớ là light-emitting diode), nó cho dòng điện đi theo một chiều nhưng chặn nó theo chiều ngược lại. Khác với LED, nó có thể được chế tạo rất bền: Một diode lớn có thể chịu dòng điện thuận đáng kể và có thể chịu reverse bias (phân cực ngược) đáng kể miễn là điện áp nằm trong thông số kỹ thuật của nó.

![](images/fig287.png)

*Hình 15-7. Một số loại diode.*

Đầu của diode cần âm hơn (more-negative) được gọi là *cathode* và được đánh dấu bằng một vạch, như trên các mẫu trong Hình 15-7. Dòng điện thuận đi vào qua đầu kia, được gọi là *anode*.

## LED công suất thấp (Low-Power)

Chip logic dòng HC không được thiết kế để cấp dòng điện vượt quá 4mA—theo datasheet của chúng. Trên thực tế, theo một người bạn trong ngành bán dẫn, chúng có thể source (cấp) gấp đôi lượng dòng điện đó, nhưng thông số kỹ thuật của chúng chưa bao giờ được cập nhật để cho thấy điều này.

Dựa trên kinh nghiệm của mình, tôi gần như chắc chắn rằng nếu bạn muốn điều khiển một LED từ chân output của một chip dòng 74HCxx, và resistor nối tiếp cho phép 10mA chạy qua, chip sẽ không sao. Điều tôi không biết là điện áp của chân output sẽ bị kéo xuống bao nhiêu bởi dòng điện quá mức đó.

Điều này quan trọng vì nếu bạn dùng output của một chip 74HCxx để điều khiển input của chip 74HCxx thứ hai, chip thứ hai sẽ cố xác định xem mức điện áp là “logic low” hay “logic high,” và nếu có linh kiện khác (như LED) dùng chung output và kéo điện áp xuống, có thể xảy ra hiểu lầm giữa các chip.

Do đó tôi đã đưa ra quyết định tuỳ ý sau cho các mạch trong cuốn sách này: Output từ chân logic của chip 74HCxx sẽ không vượt quá 5mA. Nếu bạn nhích con số này lên một chút vì muốn LED sáng hơn, mọi thứ có lẽ vẫn ổn, nhưng tôi không thể đảm bảo.

Có thể bạn tự nghĩ, “Chà, nếu dòng điện sẽ thấp, có lẽ tôi sẽ mua vài chiếc LED dòng thấp (low-current) đặc biệt mà tôi từng đọc qua.”

Cứ làm đi! Nhưng có thể bạn sẽ thất vọng. Tôi đã thử nhiều loại LED khác nhau, và dù những chiếc được mô tả là “low-current” quả thật hoạt động ở dòng điện thấp, ánh sáng phát ra của chúng thật thảm hại. Tôi thấy LED đỏ high-intensity thực ra hoạt động tốt hơn với dòng điện xuống khoảng 2mA. Cường độ sáng được đo bằng *millicandela* (viết tắt là *mcd*), và LED định mức 400 mcd trở lên sẽ cho ánh sáng tốt.

Dù thế nào, LED đỏ có xu hướng cần ít dòng điện hơn, ở điện áp thuận thấp hơn, so với LED xanh dương hay trắng tương đương. Tôi đề nghị bạn chỉ dùng LED đỏ khi muốn cấp nguồn cho chúng bằng chip logic.

Và, một cân nhắc cuối cùng: Một số mạch dùng chip (chip-based) trong phần còn lại của sách sẽ khá chật linh kiện, chỉ vừa đủ chỗ cho LED 5mm. Do đó, từ điểm này trở đi trong sách, tôi khuyên dùng LED 3mm trong các thí nghiệm.

## Lịch sử của chip

Trước khi gợi ý vài thí nghiệm thực hành (hands-on) với chip, tôi muốn kể cho bạn chúng từ đâu ra.

Khái niệm tích hợp các linh kiện solid-state vào một package nhỏ bắt nguồn từ nhà khoa học radar người Anh Geoffrey W. A. Dummer, người đã nói về nó nhiều năm trước khi thử chế tạo một chiếc năm 1956 nhưng không thành công. Mạch tích hợp thực sự đầu tiên mãi đến năm 1958 mới được chế tạo bởi Jack Kilby, làm việc tại Texas Instruments. Phiên bản của Kilby dùng germanium, vì nguyên tố này đã được dùng làm chất bán dẫn. Nhưng Robert Noyce, trong Hình 15-8, có một ý tưởng tốt hơn.

Sinh năm 1927 ở Iowa, Noyce chuyển đến California vào những năm 1950, nơi ông tìm được việc làm cho William Shockley. Đây là ngay sau khi Shockley lập một công ty dựa trên transistor, thứ mà ông là người đồng phát minh (co-invented) tại Bell Labs.

Noyce là một trong tám nhân viên trở nên bất mãn với cách quản lý của Shockley và đã rời đi để thành lập Fairchild Semiconductor. Khi đang là tổng giám đốc của Fairchild, Noyce đã phát minh mạch tích hợp dựa trên silicon (silicon-based) tránh được các vấn đề sản xuất gắn với germanium. Ông thường được ghi nhận là người đã làm cho mạch tích hợp trở nên khả thi.

Các ứng dụng ban đầu là cho mục đích quân sự, vì tên lửa Minuteman cần linh kiện nhỏ, nhẹ trong hệ thống dẫn đường. Những ứng dụng này tiêu thụ gần như toàn bộ chip được sản xuất từ 1960 đến 1963, trong thời gian đó đơn giá giảm từ khoảng $1,000 xuống $25 mỗi chiếc, theo giá đô la năm 1963.

![](images/fig288.png)

*Hình 15-8. Robert Noyce, người được cấp bằng sáng chế chip mạch tích hợp và đồng sáng lập Intel.*

Cuối những năm 1960, chip medium-scale integration xuất hiện, mỗi chip chứa hàng trăm transistor. Large-scale integration cho phép hàng chục nghìn transistor trên một chip vào khoảng giữa thập niên 1970 (mid-1970s), và một số chip ngày nay chứa 50 tỷ transistor (có lẽ nhiều hơn, vào lúc bạn đọc điều này).

Robert Noyce cuối cùng đồng sáng lập Intel cùng Gordon Moore, nhưng đột ngột qua đời vì đau tim năm 1990. Bạn có thể tìm hiểu thêm về những người tiên phong hấp dẫn trong thiết kế mạch tích hợp tại Silicon Valley Historical Society:

```
www.siliconvalleyhistorical.org
```
