# Thí nghiệm 24: Từ tính

Giờ tôi đã khảo sát các lựa chọn tương lai của bạn, hãy để tôi giải quyết một chủ đề rất quan trọng đã chờ ở hậu trường: Mối quan hệ giữa điện và từ. Chẳng mấy chốc điều này sẽ dẫn tôi đến tái tạo âm thanh và radio, và tôi sẽ mô tả những điều cơ bản về tự cảm (self-inductance), thuộc tính cơ bản thứ ba và cuối cùng của linh kiện thụ động (điện trở và điện dung là hai thuộc tính kia). Tôi để self-inductance đến cuối vì nó có ứng dụng hạn chế trong mạch DC; nhưng ngay khi bạn bắt đầu làm việc với tín hiệu analog dao động, nó trở thành nền tảng.

![](images/fig448.png)

*Hình 24-14. Nam châm điện cơ bản nhất này dùng một bu lông thép, vừa đủ mạnh để hút một chiếc kẹp giấy.*

**Bạn sẽ cần:**

- Tuốc nơ vít lớn hoặc bu lông thép (1).

- Dây 22-gauge (hoặc mảnh hơn), 25 feet.

- Pin 9V (1).

- Kẹp giấy (1).

## Quy trình

Việc này không thể đơn giản hơn. Quấn khoảng 25 feet dây 22-gauge quanh thân một chiếc tuốc nơ vít hoặc một vật bằng thép khác, như bu lông. Đừng dùng vật làm bằng thép không gỉ; nó có xu hướng không nhiễm từ.

Các vòng quấn nên gọn gàng, chặt và sát nhau, và bạn sẽ cần quấn ít nhất 100 vòng, trong khoảng chưa đến 2”. Để xếp vừa các vòng quấn trong khoảng này, bạn sẽ phải quấn thành nhiều lớp. Nếu vòng cuối cùng có xu hướng tự bung ra, hãy cố định nó bằng một mẩu băng dính.

Giờ đặt pin 9V vào. Coil sẽ lấy từ 1A đến 2A, nên bạn chỉ nên nối nó trong vài giây.

Một coil có số vòng như vậy chắc chắn sẽ tạo đủ lực hút từ để nhấc một chiếc kẹp giấy khỏi bàn.

Xin chúc mừng: bạn vừa làm một nam châm điện. Schematic cho mạch này được cho trong Hình 24-15.

## Một mối quan hệ hai chiều (Two-Way)

Điện có thể tạo ra từ: Khi dòng điện chạy qua một dây dẫn, điện tạo ra một từ trường quanh dây. Nguyên lý này được dùng trong hầu như mọi motor điện trên thế giới.

Ngược lại, từ có thể tạo ra điện: Khi một dây dẫn chuyển động trong từ trường, từ trường tạo ra sức điện động trong dây, khiến dòng điện chạy, giả sử dây tạo thành một mạch kín.

Nguyên lý này được dùng trong phát điện. Một động cơ diesel, hoặc một tuabin chạy bằng sức nước (water-powered), hoặc một tuabin gió, hoặc một nguồn năng lượng nào khác có thể làm các cuộn dây chuyển động trong một từ trường mạnh, từ trường này cảm ứng ra điện trong các cuộn dây.

Ngoại trừ tấm pin mặt trời và pin hoá học, mọi nguồn điện năng đều dùng nam châm và cuộn dây.

Trong Thí nghiệm 25, bạn sẽ có thể lắp một máy phát điện cầm tay có thể làm sáng một LED. Tuy nhiên, trước tiên, tôi phải cung cấp một chút lý thuyết.

## Điện cảm

Vì điện *cảm ứng* (induce) ra từ trường, hiệu ứng này được gọi là *điện cảm* (inductance), đại lượng đo khả năng của một vật dẫn cảm ứng ra từ trường.

Ngay cả một đoạn dây thẳng cũng có một từ trường rất yếu quanh nó, như minh họa trong Hình 24-16, nơi bạn phải hình dung dòng điện quy ước chạy từ trái sang phải.

Nếu bạn uốn dây thành vòng tròn, lực từ bắt đầu tích tụ, hướng xuyên qua tâm vòng tròn, như trong Hình 24-17. Nếu bạn thêm nhiều vòng dây để tạo thành một coil, lực còn tích tụ nhiều hơn. Và nếu bạn đặt một vật bằng thép hoặc sắt vào giữa coil, nó dẫn hướng từ trường, và hiệu quả còn tăng thêm.

![](images/fig449.png)

*Hình 24-15. Một schematic khó mà đơn giản hơn thế này.*

Trong Hình 24-18, ở trang sau, bạn có thể thấy điều này dưới dạng đồ thị, cùng với một công thức gọi là “xấp xỉ Wheeler,” công thức không thể chính xác vì nó phụ thuộc vào loại dây cụ thể được dùng. Dù vậy, nó cho phép bạn ước lượng điện cảm của một cuộn dây, giả sử bạn biết bán kính trong, bán kính ngoài, bề rộng và số vòng. (Các kích thước phải tính bằng inch, không phải hệ mét.) Đơn vị cơ bản của điện cảm là Henry, đặt theo tên một nhà tiên phong về điện người Mỹ tên Joseph Henry. Vì đây là một đơn vị lớn (như Farad), công thức trong Hình 24-18 biểu diễn điện cảm bằng microhenry. Như có lẽ bạn đoán được, có 1,000,000 microhenry trong một henry.

![](images/fig450.png)

*Hình 24-16. Khi dòng điện chạy từ trái sang phải dọc vật dẫn này, nó cảm ứng ra một lực từ được thể hiện bằng các mũi tên xanh lá.*

![](images/fig451.png)

*Hình 24-17. Khi vật dẫn được uốn thành vòng tròn, lực từ tích luỹ tác dụng xuyên qua tâm vòng tròn, như thể hiện bằng mũi tên lớn.*

![](images/fig452.png)

*Hình 24-18 Một biểu diễn đồ thị cho thấy kích thước và số vòng của một coil ảnh hưởng thế nào đến điện cảm của nó, tính xấp xỉ.*

Bạn sẽ thấy từ các đồ thị rằng nếu giữ kích thước cơ bản của coil như cũ, và tăng gấp đôi số vòng (có lẽ dùng dây mảnh hơn hoặc dây có lớp cách điện mỏng hơn), điện cảm của coil tăng lên bốn lần. Đó là vì công thức có thừa số `N` * `N` ở tử số. Đây là vài thông điệp rút ra (take-home):

- Điện cảm tăng theo đường kính của coil.

- Điện cảm tăng theo bình phương số vòng. (Nói cách khác, số vòng gấp ba tạo điện cảm gấp chín.)

- Nếu số vòng giữ nguyên, điện cảm thấp hơn nếu bạn quấn coil thon và dài, nhưng lớn hơn nếu bạn quấn nó béo và ngắn.

## Schematic và cơ bản về coil

Hãy xem các ký hiệu schematic cho coil trong Hình 24-19. Một trong hai ký hiệu trên cùng biểu diễn một coil có lõi không khí (ký hiệu thứ hai cũ hơn ký hiệu thứ nhất). Ký hiệu lower-left dành cho coil quấn quanh lõi sắt đặc, còn ký hiệu lower-right chỉ một lõi gồm các hạt sắt hoặc ferrite.

Giả sử bạn đặt nguồn DC dương vào một đầu coil và negative ground vào đầu kia, từ trường sẽ đảo chiều nếu bạn đảo cực tính của nguồn. Bạn sẽ không nhận thấy khác biệt gì nếu đang nhấc một chiếc kẹp giấy, vì từ trường thực ra hoạt động bằng cách cảm ứng ra một cực từ ngược lại trong vật.

Có lẽ ứng dụng rộng rãi nhất của coil là trong biến áp (transformer), nơi dòng điện xoay chiều trong một coil cảm ứng ra một từ trường xoay chiều, từ trường này lại cảm ứng ra dòng điện xoay chiều trong một coil khác. Nếu coil *sơ cấp* (primary, input) có số vòng bằng một nửa coil *thứ cấp* (secondary, output), điện áp sẽ tăng gấp đôi, với dòng điện giảm một nửa—giả định lý thuyết rằng biến áp hiệu suất 100%.

![](images/fig453.png)

*Hình 24-19. Các ký hiệu schematic biểu diễn coil. Xem chi tiết trong văn bản.*

## Joseph Henry

Sinh năm 1797, Joseph Henry là người đầu tiên phát triển và trình diễn nam châm điện mạnh. Ông cũng khởi xướng khái niệm “self-inductance” (tự cảm), nghĩa là một kiểu “quán tính điện” mà coil sở hữu, khi nó cản lại một xung dòng điện.

Henry khởi đầu là con trai của một người lao động làm thuê theo ngày ở Albany, New York. Ông làm việc trong một cửa hàng tạp hoá trước khi học việc ở chỗ một thợ đồng hồ, và từng muốn trở thành diễn viên. Bạn bè thuyết phục ông ghi danh vào Albany Academy, nơi hoá ra ông có năng khiếu khoa học.

Năm 1826, ông được bổ nhiệm làm Giáo sư Toán học và Triết học Tự nhiên tại Academy, dù ông không có bằng đại học và tự mô tả mình là “chủ yếu tự học” (principally self-educated). Michael Faraday đang làm công việc tương tự ở Anh, nhưng Henry không hề biết điều đó.

![](images/fig454.png)

*Hình 24-20. Joseph Henry là một nhà thực nghiệm người Mỹ đi tiên phong trong nghiên cứu điện từ học.*

Henry được bổ nhiệm về Princeton năm 1832, nơi ông nhận $1,000 mỗi năm và một căn nhà miễn phí. Khi Morse cố xin bằng sáng chế cho máy điện báo, Henry đã làm chứng rằng ông đã biết khái niệm của nó từ trước, và quả thực đã dựng một hệ thống theo nguyên lý tương tự để báo hiệu cho vợ ở nhà, khi ông đang làm việc trong phòng thí nghiệm tại Philosophical Hall.

Henry dạy hoá học, thiên văn học và kiến trúc, ngoài khoa học vật lý, và vì khoa học khi đó chưa được chia thành các chuyên ngành chặt chẽ như bây giờ, ông đã nghiên cứu các hiện tượng như lân quang, âm thanh, mao dẫn và đạn đạo học. Năm 1846, ông đứng đầu Viện Smithsonian mới thành lập với tư cách thư ký.
