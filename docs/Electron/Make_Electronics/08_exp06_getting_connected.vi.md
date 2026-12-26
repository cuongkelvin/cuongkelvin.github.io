# Thí nghiệm 6: Kết nối

Khái niệm switch có vẻ khá đơn giản. Rốt cuộc thì nhà bạn đầy những switch. Bạn có công tắc đèn trên tường, và công tắc nguồn trên các thiết bị gia dụng—nhưng switch trở nên thú vị hơn khi chúng có nhiều vị trí hoặc khi hai hay nhiều switch được đấu với nhau.

**Bạn sẽ cần:**

- Multimeter

- Pin 9V (1)

- Slide switch SPDT với ba chân cách nhau 0.2” (bạn có thể dùng switch nhỏ hơn nếu có thể làm cẩn thận và chính xác.) (2)

- Test lead (1 đỏ, 1 đen, 3 chiếc khác).

- LED đỏ thông dụng (1).

- Resistor, 470 ohm (1).

## Chuyển mạch rất đơn giản

Hình 6-27 cho thấy loại switch thô sơ nhất, được bán cho trường học để dạy các lớp về điện. Nó được gọi là *knife switch* (cầu dao). Tôi không đề nghị bạn mua một cái; tôi cho xem nó ở đây vì nó giúp tôi giải thích các đặc điểm có ở hầu hết mọi switch.

Trục xoay của cần gạt được nối với núm đỏ và được gọi là *cực* (pole) của switch. Khi bạn gạt cần, việc đó được gọi là *gạt* (throwing) switch. Vậy bạn sẽ không ngạc nhiên khi tôi nói rằng đây là một switch *single-pole*, *double-throw*, viết tắt là `SPDT`. (Đôi khi từ viết tắt này được viết là `1P2T`.)

Các kẹp kim loại ở mỗi đầu đế switch được gọi là *tiếp điểm* (contact), và vì bạn có thể tạo kết nối với bất kỳ tiếp điểm nào trong hai cái, đây là một switch *ON-ON*. Thuật ngữ vẫn giữ nguyên ngay cả khi bạn dùng switch hiện đại.

![](images/fig100.png)

*Hình 6-27. Một knife switch bán cho mục đích giáo dục. Trong switch hiện đại, các bộ phận vẫn có tên gọi và chức năng như vậy.*

Nếu bạn thích phim kinh dị cũ, hẳn bạn đã từng thấy một nhà khoa học điên dùng một phiên bản cổ của knife switch trong hang ổ dưới tầng hầm—đại loại như nhân vật trong Hình 6-28.

Các switch trong Hình 6-19 và Hình 6-20 nhỏ hơn, rẻ hơn và thiết thực hơn. Chúng được gọi là *slide switch* vì bạn điều khiển chúng bằng cách gạt một nút nhỏ ở phía trên, gọi là *actuator*. Nó tạo kết nối bên trong switch bằng một cơ cấu thường trông giống hình vẽ cắt lớp trong Hình 6-29.

Mỗi slide switch bạn cần cho thí nghiệm này có ba chân. Nếu bạn đoán rằng các chân này hoạt động như ba núm trên knife switch mà tôi cho xem trong Hình 6-27, có lẽ bạn đúng. Tôi sẽ nhờ bạn kiểm chứng điều đó ngay sau đây.

Trong những thập kỷ qua, các slide switch phổ biến đã dần nhỏ đi. Điều này tiện khi bạn muốn nhét một mạch vào chỗ nhỏ, nhưng nếu bạn đang cố gắn kẹp cá sấu vào chân của switch thì không tiện lắm. Cho thí nghiệm dùng test lead này, lý tưởng nhất là bạn có vài slide switch có chân cách nhau 0.2”.

![](images/fig101.png)

*Hình 6-28. Nhà khoa học điên này đã trang bị cho phòng thí nghiệm của mình một knife switch single-pole, double-throw.*

Nếu bạn đặt mua kit đi kèm cuốn sách này, bạn sẽ thấy hai slide switch cỡ này. Nếu bạn tự mua linh kiện, có thể bạn sẽ khó tìm được loại đủ lớn—nhưng nếu kiên nhẫn và tay vững, bạn có thể dùng switch như chiếc trong Hình 6-20 với chân chỉ cách nhau 0.1”. Chỉ cần bẻ các chân ra hai bên một chút để chừa chỗ cho test lead như trong Hình 6-30 ở trang sau.

![](images/fig102.png)

*Hình 6-29. Cơ cấu bên trong một slide switch.*

![](images/fig103.png)

*Hình 6-30. Bẻ các chân của một switch nhỏ ra ngoài, và bạn có thể vừa đủ gắn kẹp cá sấu của test lead vào.*

## Kiểm tra thông mạch

Đặt meter để kiểm tra thông mạch bằng cách xoay núm đến ký hiệu trong hình 6-31 và 6-32. Chạm hai probe vào nhau, và bạn sẽ nghe meter kêu bíp. Bạn đang xác minh rằng mạch liền mạch (continuous), đó là lý do việc này được gọi là *kiểm tra thông mạch* (continuity testing). Nếu bạn bị khiếm thính, bạn sẽ thấy meter cũng hiện một thông báo trên màn hình.

Giờ hãy gắn một test lead kẹp cá sấu vào mỗi meter probe, và kẹp đầu kia của các lead vào slide switch như trong Hình 6-33. Gạt actuator của switch sang một phía, rồi sang phía kia, và nghe meter kêu bíp rồi ngừng kêu. Nếu bạn có tính tò mò, có thể bạn đang tự hỏi chuyện gì xảy ra nếu chỉ thử hai chân ngoài cùng của switch, và dĩ nhiên bạn có thể kiểm tra điều đó.

Hình 6-34 cho thấy phiên bản *schematic* của phép thử switch, trong đó ký hiệu của switch khá giống với hình dạng thực bên trong nó.

Giờ bạn đã thấy việc này dễ thế nào, tôi muốn bạn thử một thứ thú vị hơn. Ghép hai switch với nhau, đấu như trong Hình 6-35, và tham khảo schematic trong Hình 6-36. Hãy để ý rằng trong schematic, tôi đã đặt tên các switch là `A` và `B`. Tôi có thể chọn những cái tên thú vị hơn, nhưng `A` và `B` được dùng thường xuyên hơn những tên như “Mike” hay “Sheila” khi làm việc với schematic. Hai vị trí của mỗi switch được đánh dấu là `1` và `2`.

![](images/fig104.png)

*Hình 6-31. Ký hiệu thông mạch trên một meter.*

![](images/fig105.png)

*Hình 6-32. Ký hiệu thông mạch trên một meter khác.*

Có bao nhiêu tổ hợp vị trí switch trong phép thử này? Switch A có hai vị trí, và với mỗi vị trí đó, Switch B có hai vị trí. Tôi chắc bạn đồng ý rằng `2 * 2 = 4`, và do đó tổng số tổ hợp là bốn. Bạn có thể vẽ một bảng nhỏ trong sổ tay, giống bảng trong Hình 6-37 ở hai trang sau, cho thấy tổ hợp vị trí chân nào làm meter kêu bíp. Bảng này có vẻ quá hiển nhiên để hữu ích, nhưng bạn sẽ gặp nhiều bảng loại này hơn nữa khi tôi bàn về digital logic ở phần sau của sách, nên tôi muốn giới thiệu khái niệm này ngay bây giờ.

Các switch trong Hình 6-36 mắc *nối tiếp*, nghĩa là điện phải đi qua switch này trước khi tới switch kia, và chỉ có một tổ hợp vị trí switch làm meter kêu bíp. Tôi đã tô màu đỏ cho nó trong bảng.

![](images/fig106.png)

*Hình 6-33. Khảo sát slide switch.*

![](images/fig107.png)

*Hình 6-34. Phiên bản schematic của Hình 6-33.*

![](images/fig108.png)

*Hình 6-35. Thêm một switch mắc nối tiếp.*

![](images/fig109.png)

*Hình 6-36. Phiên bản schematic của Hình 6-35.*

![](images/fig110.png)

*Hình 6-37. Bảng các tổ hợp switch và thông mạch.*

![](images/fig111.png)

*Hình 6-38. Một mạch nối tiếp-song song (series-parallel).*

![](images/fig112.png)

*Hình 6-39. Bảng thông mạch cho mạch trong Hình 6-38.*

Giờ hãy thêm một test lead nữa, để mạch trông như Hình 6-38. Tôi nghĩ bạn có thể tự tìm ra cách thêm lead, mà không cần tôi đưa thêm một sơ đồ hình ảnh (picture-diagram).

Tôi sẽ gọi đây là mạch “series parallel”, vì giờ có hai kết nối nối tiếp, nhưng chúng được nối bằng các dây song song. Nếu bạn vẽ một bảng mới, như trong Hình 6-39, bạn sẽ thấy A-1 và B-2 làm meter kêu bíp, *hoặc* A-2 và B-1, còn các tổ hợp khác không làm gì cả.

Điều thú vị là, nếu meter đang không kêu, bạn có thể gạt actuator của một trong hai switch để làm nó kêu. Nếu meter đang kêu, bạn có thể gạt actuator của một trong hai switch để làm nó ngừng. Điều này có ứng dụng cho công tắc đèn trong nhà bạn, mà tôi sẽ giải thích dưới đây. Có lẽ bạn đoán được tôi đang nói đến điều gì.

## Chuyển mạch Three-Way

Đến giờ, tôi đã dùng một ký hiệu schematic dành riêng cho slider switch. Có một ký hiệu khác có thể biểu diễn hầu như mọi loại switch. Tôi sẽ gọi nó là ký hiệu phổ quát. (Có bao nhiêu loại switch? Hàng trăm! Chỉ cần tìm ảnh trên mạng với từ khoá

```
types of switch
```

để hiểu ý tôi.)

Ký hiệu switch phổ quát phổ biến hơn ký hiệu slide-switch. Tôi đã dùng nó trong Hình 6-40, để thể hiện cùng mạch như trong Hình 6-38. Mạch vẫn hoạt động như cũ, vì các kết nối vẫn như cũ. Hai dây chạy ngang mắc song song, nhưng dòng điện từ meter đi qua các switch theo kiểu nối tiếp.

Nếu nhà bạn có cầu thang, rất có thể bạn sẽ thấy ít nhất một bóng đèn được đấu theo cách này. Bạn dùng một switch ở chân cầu thang để bật đèn nếu nó đang tắt, hoặc tắt nếu nó đang bật—và bạn có thể dùng switch ở đầu cầu thang theo cùng cách. Hình 6-41 cho thấy ý tôi. Một thợ điện sẽ nói rằng bạn có *chuyển mạch three-way*, vì mỗi switch có ba chân. Thực tế, bạn đã thấy rằng thực ra có bốn tổ hợp vị trí switch, nhưng khi tôi thử bàn vấn đề này với một thợ điện, anh ta không mấy quan tâm.

![](images/fig113.png)

*Hình 6-40. Ký hiệu phổ quát cho switch single-pole, double-throw được dùng trong phiên bản này của mạch đã xuất hiện ở Hình 6-38.*

![](images/fig114.png)

*Hình 6-41. Cái gọi là (So-called) chuyển mạch three-way trong hệ thống điện nhà ở.*

Nếu bạn muốn xem một bản demo thu nhỏ của hệ thống điện nhà ở three-way, bạn có thể sửa mạch trong Hình 6-40 bằng cách bỏ meter ra và thay bằng một LED với một resistor tải và một viên pin, như trong hình 6-42.

Và chỉ để cho bạn thấy rằng tôi thực sự lắp các mạch mà tôi viết, phiên bản lắp trên mặt bàn của tôi được cho trong Hình 6-43.

![](images/fig115.png)

*Hình 6-42. Một bản demo low-voltage của chuyển mạch three-way.*

![](images/fig116.png)

*Hình 6-43. Mạch trong Hình 6-42 được lắp từ linh kiện thật.*

## Thêm về switch

Đôi khi bạn chỉ cần một switch *single-pole*, *single-throw* (có thể viết tắt là SPST hoặc 1P1T). Công tắc on-off là một ví dụ phổ biến: Chỉ một vị trí tạo kết nối. Ký hiệu schematic được cho trong Hình 6-44 theo nhiều kiểu khác nhau, tất cả đều có cùng ý nghĩa. Trong cuốn sách này, tôi vẽ một hình chữ nhật trắng quanh mỗi switch cho rõ ràng.

Nhiều kiểu tương tự cũng có thể biểu diễn switch double-throw.

![](images/fig117.png)

*Hình 6-44. Nhiều kiểu biểu diễn switch SPST trong schematic.*

Một số switch có hai cực hoàn toàn tách biệt được điều khiển bởi một actuator, nên bạn có thể tạo hai kết nối riêng biệt cùng lúc. Chúng được gọi là switch *double-pole*, viết tắt `DP` (hoặc đôi khi `2P`). Switch double-pole có thể là single-throw hoặc double-throw, tuỳ vào bạn muốn dùng nó cho việc gì. Hai ký hiệu cho switch DPDT được cho trong Hình 6-45. Đường nét đứt trong mỗi ký hiệu cho bạn biết rằng khi bạn gạt switch, cả hai tiếp điểm được đóng cùng lúc, dù chúng không có kết nối điện với nhau.

![](images/fig118.png)

*Hình 6-45. Các ký hiệu có thể biểu diễn switch DPDT.*

Tại sao bạn lại cần hai cực riêng biệt? Giả sử bạn có một dàn âm thanh stereo và muốn chuyển output của nó từ hai speaker ở phòng khách sang hai speaker ở phòng ăn. Bạn chỉ muốn một switch làm việc này, nhưng hai kênh âm thanh phải giữ tách biệt, nên bạn dùng switch DPDT, với output từ dàn stereo nối vào các tiếp điểm cực của nó.

Bảng trong Hình 6-46 tóm tắt các khái niệm tôi đã giới thiệu đến giờ. Switch có loại một, hai, ba hoặc nhiều cực hơn, và mỗi switch có thể chỉ tạo một tiếp điểm (single-throw) hoặc chọn một trong hai tiếp điểm (double-throw).

Có thể bạn không nghĩ rằng có nhiều điều để học về switch, nhưng còn nhiều nữa. Một số switch là loại bật về bằng lò xo (spring-loaded), nên chúng bật về vị trí mặc định khi bạn thôi ấn. Chúng được gọi là *momentary switch*, và một pushbutton đơn giản là một ví dụ. Có thể bạn đang giả định rằng khi bạn ấn nút, một cặp tiếp điểm sẽ đóng lại bên trong switch—và điều này thường đúng, khi đó các tiếp điểm là *normally open* (thường mở), viết tắt NO. Nhưng một số switch bật về bằng lò xo (spring-loaded) lại mở tiếp điểm khi bạn ấn nút, và chúng được gọi là *normally closed* (thường đóng), viết tắt NC.

![](images/fig119.png)

*Hình 6-46. Các loại switch.*

Một momentary switch single-pole, single-throw có tiếp điểm NO cũng có thể được mô tả là (ON)-OFF, và dấu ngoặc đơn cho bạn biết trạng thái nào là trạng thái bạn phải giữ nút. Nếu nó có tiếp điểm NC, nó là switch ON- (OFF).

Bạn có thể tìm thấy momentary switch double-throw. Nói cách khác, chúng chuyển giữa hai vị trí “on”, nhưng một trong hai vị trí là bật về bằng lò xo (spring-loaded). Đó sẽ là một momentary switch SPDT ON-(ON).

Cuối cùng có những switch double-throw có actuator với thêm một vị trí ở giữa, là vị trí tắt. Chúng cũng có thể là loại bật về bằng lò xo (spring-loaded).

Bạn sẽ không cần switch đặc biệt nào cho các thí nghiệm trong cuốn sách này, nhưng bạn có thể gặp chúng sau này, nên tôi tóm tắt chúng ở đây để tra cứu. Trong Hình 6-47, thuật ngữ “alternate action” nghĩa là switch không phải loại bật về bằng lò xo (spring-loaded) và sẽ giữ nguyên ở mỗi vị trí luân phiên. “Momentary switch” nghĩa là bạn phải ấn và giữ nó để duy trì vị trí đó.

![](images/fig120.png)

*Hình 6-47. Các cấu hình switch.*

Bạn cần nhớ rằng có một loại momentary switch có ký hiệu riêng: Pushbutton. Ba ký hiệu minh họa nó được cho trong Hình 6-48. Tôi sẽ dùng kiểu bên phải để biểu diễn mọi loại pushbutton, kể cả tactile switch.

![](images/fig121.png)

*Hình 6-48. Ba cách thể hiện pushbutton, loại momentary switch đơn giản nhất.*

Còn nhiều loại switch nữa mà tôi chưa nhắc đến—như rotary switch, có thể có năm hoặc thậm chí mười vị trí, và nhiều cực. Tôi sẽ không đưa chúng vào cuốn sách này, vì chúng không còn được dùng phổ biến lắm.

## Đánh lửa

Khi bạn tạo một kết nối điện, nó có xu hướng tạo ra tia lửa vì dòng điện nhảy qua giữa các tiếp điểm ngay trước khi chúng đóng. Khi bạn ngắt một kết nối, một tia lửa khác có xu hướng xảy ra, và điều này không tốt cho switch. Đánh lửa ăn mòn tiếp điểm cho đến khi chúng không còn tạo được kết nối đáng tin cậy nữa.

Vấn đề này ít nghiêm trọng hơn khi bạn chỉ lấy một lượng dòng điện nhỏ ở điện áp thấp, như trong các mạch của cuốn sách này. Tuy nhiên, nếu bạn bật tắt một motor, bạn phải cẩn thận dùng switch đủ lớn, vì motor hút một dòng khởi động ban đầu ít nhất gấp đôi lượng nó dùng khi đã ổn định và chạy liên tục. Do đó, nếu bạn có motor 2A, có lẽ bạn nên dùng switch định mức 4A để bật tắt nó.

Ngay cả trong hệ thống điện nhà ở, định mức cũng có thể quan trọng. Tôi có hệ thống đèn trần rất mạnh trong xưởng, tiêu thụ khoảng 8A, và các đèn hút một dòng khởi động ban đầu còn cao hơn. Người thợ điện đi dây chỗ đó không nhận ra rằng tôi sẽ dùng đèn mạnh như vậy, nên anh ta chỉ lắp cho tôi một công tắc đèn thông dụng bình thường. Khi thấy vậy, tôi tự nghĩ: “Không biết nó sẽ dùng được bao lâu.” Khoảng ba năm sau, các tiếp điểm cuối cùng bị cháy do đánh lửa, nên tôi thay bằng một switch định mức 15A.

Bạn có thể bị cám dỗ dùng một switch có định mức thấp hơn ứng dụng bạn đang nghĩ đến, vì— này, nó vẫn chạy đủ tốt mà! Tuy nhiên, về lâu dài, nó có khả năng sẽ hỏng.

## Các hệ thống chuyển mạch thời kỳ đầu

Switch có vẻ là một đặc điểm cơ bản của thế giới chúng ta, và khái niệm của chúng đơn giản đến mức ta dễ quên rằng chúng đã trải qua một quá trình tiến hoá dần dần. Knife switch thô sơ là đủ cho những nhà tiên phong về điện chỉ muốn nối và ngắt một thiết bị nào đó trong phòng thí nghiệm, nhưng cần một cách tiếp cận tinh vi hơn khi các hệ thống điện thoại bắt đầu phát triển rộng. Thông thường, một nhân viên trực ở “tổng đài” (switchboard) cần nối bất kỳ cặp nào trong số hàng trăm đường dây trên bảng. Làm sao có thể làm được?

Năm 1878, Charles E. Scribner (trong Hình 6-49) đã phát triển “jack-knife switch”, được gọi như vậy vì phần mà nhân viên trực cầm trông giống cán của một con dao gấp (jack knife). Chìa ra từ nó là một phích cắm đường kính 1/4”, và khi phích được cắm vào một ổ, nó tạo tiếp xúc bên trong ổ. Thực ra chính ổ cắm chứa các tiếp điểm switch.

Các connector âm thanh trên đàn guitar và amplifier vẫn dùng đúng hệ thống đó. Khi chúng ta gọi chúng là “jack”, thuật ngữ đó bắt nguồn từ phát minh của Scribner.

![](images/fig122.png)

*Hình 6-49. Charles E. Scribner phát minh ra “jack-knife switch” để đáp ứng nhu cầu chuyển mạch của hệ thống điện thoại cuối những năm 1800.*

## Các ký hiệu thay thế

Tôi đã cho bạn xem nhiều ký hiệu được dùng để biểu diễn switch single-throw. Giờ tôi sẽ cho xem vài phương án thay thế cho các ký hiệu bạn đã gặp, như pin. Bạn cần thấy các phương án này phòng khi gặp một trong số chúng trong một schematic nào đó.

Hình 6-50 cho thấy nhiều cách biểu thị nguồn điện trong mạch. Dọc theo hàng trên cùng là ba phương án biểu diễn pin. Theo truyền thống, một cặp vạch đơn biểu diễn một viên pin 1.5-volt, còn hai cặp biểu thị hai viên pin cộng lại thành 3V, v.v. Nhưng khi các mạch dùng điện áp cao hơn, người vẽ schematic thường vẽ một đường nét đứt giữa các viên pin thay vì vẽ hàng chục viên liền nhau. Có lẽ hầu hết mọi người không còn buồn vẽ nhiều viên pin nữa, nhưng nếu bạn tình cờ thấy chúng, các ký hiệu có nghĩa như vậy.

Làm sao bạn biết tổng điện áp của pin khi thấy một đường nét đứt? Bạn không biết được, nhưng người vẽ schematic có lẽ cũng đã ghi điện áp bằng số.

Ký hiệu pin không còn được dùng thường xuyên nữa. Thay vào đó, bạn có thể thấy một từ viết tắt như `Vcc`, `V+`, `+V`, hoặc `V` kèm theo một con số. Ký hiệu này cho biết nơi đặt nguồn dương trong mạch. Ban đầu thuật ngữ `Vc` chỉ điện áp tại collector của transistor, còn `Vcc` nghĩa là điện áp cấp cho mọi collector—nhưng giờ `Vcc` được dùng ngay cả khi mạch không có transistor nào. Nhiều người nói “vee cee cee” mà không biết nó bắt nguồn từ đâu.

![](images/fig123.png)

*Hình 6-50. Các cách khác nhau để biểu diễn nguồn điện trong schematic.*

Trong cuốn sách này, tôi dùng ký hiệu dấu cộng trong vòng tròn đỏ để biểu thị đầu vào nguồn dương, nên sẽ không có hiểu lầm.

Phía âm của nguồn có thể được thể hiện bằng bất kỳ ký hiệu nào ở hàng dưới cùng của Hình 6-50, và có thể được gọi là *negative ground* hoặc đơn giản là *ground*. Vì nhiều phần của mạch có thể được nối ground, nhiều ký hiệu ground có thể rải rác khắp schematic. Khi thực sự lắp mạch, bạn sẽ cần nối tất cả các điểm ground với nhau bằng cách nào đó. Bạn có thể dùng dây, hoặc các kết nối bên trong breadboard—hoặc có lẽ bạn có thể học cách đặt làm bo mạch in (printed circuit board) của riêng mình, có các đường mạch đồng trên đó.

Tôi chọn dùng dấu trừ trong vòng tròn xanh dương vì nó rõ ràng một cách trực quan. Bạn sẽ thấy các ký hiệu negative-ground khác trong schematic do người khác vẽ. Tất cả đều có cùng ý nghĩa, trong một mạch dùng nguồn DC: Không volt so với nguồn dương.

Trong một thiết bị dùng *dòng điện xoay chiều* từ ổ cắm tường, tình hình phức tạp hơn, vì ổ cắm có ba lỗ cho các kết nối *live, neutral* và *ground*.

Một schematic dùng điện từ ổ cắm tường thường thể hiện nguồn AC bằng một hình chữ `S` nằm nghiêng, như trong Hình 6-51. Thường giá trị của nguồn được ghi kèm, và ở Mỹ nó thường là 110, 115 hoặc 120 volt. Ở chỗ khác trong mạch, các ký hiệu ở phía right-hand của Hình 6-51 chỉ khung kim loại (chassis) của thiết bị chứa mạch điện tử. Chassis sau đó được nối với chân ground của ổ cắm điện, nếu dùng dây nguồn three-conductor.

![](images/fig124.png)

*Hình 6-51. Nguồn điện và ground trong một mạch AC.*

Lưu ý rằng chân ground trong ổ cắm điện AC trong nhà thực sự nối với mặt đất bên ngoài toà nhà. Khi tôi thu xếp kéo điện đến một mảnh đất ở vùng hoang dã, công ty điện lực yêu cầu tôi đóng một cọc mạ đồng (copper-plated) dài 8-foot xuống đất, để nối đất cho ngôi nhà tôi đang xây. Hành tinh Trái Đất có khả năng chứa electron khổng lồ.

Ở Anh, một thiết bị được nối ground đôi khi được gọi là *earthed*.

Giờ hãy để tôi quay lại các ký hiệu cho standard through-hole LED. Chúng có thể được biểu diễn theo nhiều kiểu, tất cả đều có cùng ý nghĩa. Tôi đã đưa vào một số kiểu trong Hình 6-52. Đầu mũi tên (arrow-head) lớn bên trong ký hiệu cho biết dòng điện quy ước phải chạy qua nó theo hướng này, còn các mũi tên nhỏ cho biết linh kiện phát sáng. Tại sao ký hiệu này có nhiều phiên bản? Đó là một bí ẩn. Cá nhân tôi tiếp tục dùng viền trắng để phân biệt linh kiện với phần còn lại của mạch.

![](images/fig125.png)

*Hình 6-52. Bốn cách thể hiện LED trong schematic.*

Lưu ý rằng ký hiệu LED có thể được đặt theo bất kỳ hướng nào, tuỳ vào điều gì thuận tiện cho người vẽ schematic, và cặp mũi tên có thể nghiêng sang trái hoặc sang phải. Tất cả đều có cùng ý nghĩa.

Ngay cả resistor khiêm tốn cũng có thể được thể hiện theo nhiều kiểu. Trong Hình 6-53 tôi đã cho thấy ký hiệu zig-zag phổ biến ở Mỹ, còn kiểu bên phải được dùng ở châu Âu. Hai resistor này tình cờ có giá trị 4.7K, nhưng bạn có thể thấy bất kỳ giá trị nào khác. Hãy nhớ tôi đã nói rằng trong cách ghi châu Âu, chữ `R`, `K` hoặc `M` được đặt thay cho dấu thập phân để cho bạn biết giá trị điện trở tính bằng ohm, kilohm hay megohm.

![](images/fig126.png)

*Hình 6-53. Một resistor 4.7K thể hiện theo kiểu Mỹ (trái) và kiểu châu Âu (phải).*

## Bố trí schematic

Nhiều người thích lên mạng và dùng phần mềm vẽ mạch (circuit-drawing) khi muốn tạo schematic. Bạn có thể tìm các trang cho phép làm việc này nếu dùng một cụm tìm kiếm như:

```
online circuit simulator
```

Việc này có vẻ dễ, vì bạn chỉ cần kéo các linh kiện quanh màn hình và kéo dài các đường nối giữa chúng để biểu thị kết nối, rồi trình mô phỏng sẽ cho bạn thấy chuyện gì xảy ra khi mạch được cấp điện.

Hình 6-54 cho thấy một schematic điển hình loại này. Nó có vài ký hiệu bạn chưa gặp, nhưng bạn vẫn có thể thấy nguồn dương ở trên cùng và ký hiệu ground ở dưới cùng (nhãn `GND`), và bạn có thể nhận ra các LED (không có vòng tròn quanh chúng) và resistor (theo kiểu châu Âu, dù vì lý do nào đó các giá trị thập phân lại ghi theo kiểu Mỹ).

![](images/fig127.png)

*Hình 6-54. Một schematic do phần mềm vẽ mạch (circuit-drawing) tạo ra.*

Mỗi linh kiện được đánh dấu bằng một mã như D1 hoặc R1 để bạn có thể dễ dàng nhắc đến chúng nếu viết gì đó giải thích mạch. Các LED được vẽ với mũi tên light-emitting chỉ xuống thay vì chỉ lên, điều mà tôi thấy kỳ cục, nhưng đó chỉ là cách phần mềm vẽ mạch (circuit-drawing) tình cờ đặt chúng. Tóm lại, mọi thông tin đều có đủ, dù mạch trông không đẹp lắm.

Người ta thường đặt nguồn dương ở trên cùng của schematic và negative ground ở dưới cùng, vì bạn có thể hình dung dòng điện quy ước chảy xuống qua các linh kiện như nước. Nhược điểm của cách bố trí này là nếu bạn muốn lắp mạch trên breadboard, dòng điện sẽ di chuyển theo chiều ngang giữa các bus dọc. Sách điện tử thường giả định rằng bạn sẽ thực hiện một mẹo tưởng tượng nào đó để chuyển bố trí schematic sang bố trí breadboard, nhưng việc này không dễ lắm, và có thể dẫn đến sai sót. Vì vậy, hầu hết các schematic trong cuốn sách này được sắp xếp để trông giống breadboard nhất có thể.

## Chỗ dây bắt chéo

Khi mạch trở nên phức tạp hơn, chúng ta thường phải thể hiện các dây chạy chéo qua nhau mà không tạo kết nối điện. Nửa trên của Hình 6-55 minh họa ba cách làm việc này. Tôi đưa vào vài kiểu đã lỗi thời, phòng khi bạn gặp chúng.

“Kiểu rất cũ” có một ưu điểm lớn: Không ai có thể hiểu sai nó. Tuy nhiên, phần mềm vẽ mạch (circuit-drawing) không còn hỗ trợ kiểu này nữa.

“Kiểu cũ” được dùng trong những năm 1960, nhưng nó gây nhầm lẫn, và nó cũng đã nhìn chung lỗi thời, dù bạn có thể thấy nó nếu lật xem sách cũ.

Kiểu thứ ba giờ gần như phổ quát, và tôi đã dùng nó trong suốt ấn bản này. Quy tắc rất đơn giản:

- Trong schematic, không có chấm nghĩa là không có kết nối.

Ngược lại, nếu có chấm thì luôn có kết nối, như trong phần dưới của Hình 6-55. Đôi khi bạn sẽ thấy schematic dùng chấm nhỏ, đòi hỏi bạn phải xem xét chúng rất kỹ—và nếu ai đó scan hoặc photocopy mạch, các chấm có thể bị mất. Cá nhân tôi luôn dùng chấm to.

![](images/fig128.png)

*Hình 6-55. Nhiều kiểu thể hiện các dây có hoặc không nối với nhau.*

Còn một điểm nữa tôi phải nói thêm: Kết nối “ngã tư” ở cuối Hình 6-55, nơi bốn dây được nối với nhau, khá phổ biến nhưng dễ bị hiểu sai, vì nó trông giống một chỗ bắt chéo không có kết nối, nhất là khi chấm bị in kém. Cách bố trí ngay phía trên nó là một phương án tốt hơn nhiều.

## Kết nối theo mã màu (Color-Coded)

Vì tôi không bao giờ muốn bạn nhầm lẫn giữa phía dương và phía âm của nguồn, tôi sẽ tô màu đỏ cho mọi dây dẫn dương trong schematic, còn phía âm/ground sẽ là màu xanh dương. Có thể bạn đã để ý rằng tôi đã dùng kiểu này trong Hình 6-42.

Tôi biết một số người bị mù màu (color-blind), nhưng mù màu đỏ-xanh dương (red-blue) có vẻ tương đối hiếm.
