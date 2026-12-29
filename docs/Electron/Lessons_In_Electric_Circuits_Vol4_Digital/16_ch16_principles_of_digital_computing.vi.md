# Chương 16: NGUYÊN LÝ TÍNH TOÁN DIGITAL (PRINCIPLES OF DIGITAL COMPUTING)

## 16.1 Bộ cộng nhị phân

Giả sử ta muốn chế tạo một thiết bị có thể cộng hai bit nhị phân với nhau. Thiết bị như vậy được gọi là bộ bán cộng (half-adder), và mạch cổng của nó trông như thế này:

![](images/p478_1.png)

Ký hiệu Σ biểu diễn đầu ra ”tổng” của bộ bán cộng (half-adder), bit có trọng số nhỏ nhất (LSB) của tổng. C<sub>out</sub> biểu diễn đầu ra ”số nhớ” của bộ bán cộng (half-adder), bit có trọng số lớn nhất (MSB) của tổng.

Nếu ta triển khai cùng chức năng này bằng ladder logic (relay), nó sẽ trông như thế này:

![](images/p479_1.png)

Mạch nào cũng có khả năng cộng hai chữ số nhị phân với nhau. Các ”quy tắc” toán học về cách cộng các bit vốn nằm sẵn trong logic đi dây cứng (hard-wired) của các mạch. Nếu ta muốn thực hiện một phép toán số học khác với các bit nhị phân, như phép nhân, ta sẽ phải xây dựng một mạch khác. Các thiết kế mạch trên sẽ chỉ thực hiện một chức năng: cộng hai bit nhị phân với nhau. Muốn chúng làm việc khác sẽ phải đi dây lại (re-wiring), và có lẽ phải dùng linh kiện khác.

Theo nghĩa này, mạch số học digital không khác mấy so với mạch số học analog (bộ khuếch đại thuật toán): chúng làm đúng những gì chúng được đi dây để làm, không hơn không kém. Tuy nhiên, ta không bị bó buộc phải thiết kế mạch máy tính digital theo cách này. Có thể nhúng các ”quy tắc” toán học cho bất kỳ phép toán số học nào dưới dạng dữ liệu digital thay vì dưới dạng các kết nối đi dây cứng (hard-wired) giữa các cổng. Kết quả là sự linh hoạt chưa từng có trong hoạt động, làm nảy sinh một loại thiết bị digital hoàn toàn mới: *máy tính khả trình* (*programmable computer*).

Dù chương này không hề đầy đủ, nó cung cấp cái mà tôi tin là một cái nhìn độc đáo và thú vị về bản chất của các thiết bị máy tính khả trình, bắt đầu với hai thiết bị thường bị bỏ qua trong các sách giáo khoa nhập môn: *memory bảng tra* (*look-up table memories*) và *máy trạng thái hữu hạn* (*finite-state machines*).

## 16.2 Bảng tra (Look-up tables)

Sau khi đã học về các thiết bị memory digital ở chương trước, ta biết rằng có thể lưu dữ liệu nhị phân trong các thiết bị bán dẫn (solid-state). Các ”ô” lưu trữ đó trong các thiết bị memory bán dẫn (solid-state) dễ dàng được đánh địa chỉ bằng cách điều khiển các đường ”địa chỉ” của thiết bị bằng (các) giá trị nhị phân thích hợp. Giả sử ta có một mạch memory ROM được ghi, hay lập trình, với một số dữ liệu nhất định, sao cho các đường địa chỉ của ROM đóng vai trò đầu vào và các đường dữ liệu của ROM đóng vai trò đầu ra, tạo ra đáp ứng đặc trưng của một hàm logic cụ thể. Về lý thuyết, ta có thể lập trình chip ROM này để mô phỏng bất kỳ hàm logic nào ta muốn mà không phải thay đổi bất kỳ kết nối dây hay cổng nào.

Hãy xét ví dụ sau về một memory ROM 4 x 2 bit (một memory rất nhỏ!) được lập trình với chức năng của một bộ bán cộng:

![](images/p480_1.png)

Nếu ROM này đã được ghi dữ liệu trên (biểu diễn bảng chân trị của bộ bán cộng (half-adder’s)), việc điều khiển các đầu vào địa chỉ A và B sẽ làm các ô memory tương ứng trong chip ROM được cho phép, nhờ đó xuất ra dữ liệu tương ứng làm các bit Σ (tổng (Sum)) và C<sub>out</sub>. Khác với mạch bán cộng (half-adder) làm từ cổng hay relay, thiết bị này có thể được thiết lập để thực hiện bất kỳ hàm logic nào với hai đầu vào và hai đầu ra, không chỉ chức năng bán cộng (half-adder). Để thay đổi hàm logic, tất cả những gì ta cần làm là ghi một bảng dữ liệu khác vào một chip ROM khác. Ta thậm chí có thể dùng một chip EPROM có thể ghi lại (re-written) tuỳ ý, cho sự linh hoạt tối đa về chức năng.

Điều cực kỳ quan trọng là nhận ra ý nghĩa của nguyên lý này khi áp dụng vào mạch digital. Trong khi bộ bán cộng (half-adder) làm từ cổng hay relay *xử lý* các bit đầu vào để đi tới một đầu ra cụ thể, ROM chỉ đơn giản *ghi nhớ* các đầu ra phải là gì cho bất kỳ tổ hợp đầu vào cho trước nào. Điều này không khác mấy so với ”bảng cửu chương” học thuộc ở trường tiểu học: thay vì phải tính tích của 5 nhân 6 (5 + 5 + 5 + 5 + 5 + 5 = 30), học sinh (school-children) được dạy ghi nhớ rằng 5 x 6 = 30, rồi được chờ đợi nhớ lại tích này từ trí nhớ khi cần. Tương tự, thay vì hàm logic phụ thuộc vào cách bố trí chức năng của các cổng hay relay đi dây cứng (hard-wired) (phần cứng), nó chỉ phụ thuộc vào dữ liệu được ghi vào memory (phần mềm).

Một ứng dụng đơn giản như vậy, với đầu ra xác định cho mọi đầu vào, được gọi là *bảng tra* (*look-up table*), vì thiết bị memory chỉ đơn giản ”tra” (”looks up”) (các) đầu ra phải là gì cho bất kỳ tổ hợp trạng thái đầu vào cho trước nào.

Ứng dụng thiết bị memory để thực hiện các hàm logic này có ý nghĩa vì nhiều lý do:

- Phần mềm dễ thay đổi hơn nhiều so với phần cứng.
- Phần mềm có thể được lưu trữ trên nhiều loại phương tiện memory (đĩa, băng), nhờ đó cung cấp một cách dễ dàng để lập tài liệu và thao tác chức năng ở dạng ”ảo”; phần cứng chỉ có thể được ”lưu trữ” một cách trừu tượng dưới dạng một loại bản vẽ đồ hoạ nào đó.
- Phần mềm có thể được sao chép từ một thiết bị memory (như chip EPROM) sang thiết bị khác, cho phép một thiết bị ”học” chức năng của nó từ một thiết bị khác.
- Phần mềm như ví dụ hàm logic có thể được thiết kế để thực hiện các chức năng vốn cực kỳ khó mô phỏng bằng các cổng logic rời (hay relay!).

Tính hữu dụng của bảng tra (look-up) ngày càng rõ khi độ phức tạp của chức năng tăng lên. Giả sử ta muốn xây dựng một mạch cộng 4-bit bằng ROM. Ta sẽ cần một ROM có 8 đường địa chỉ (hai số 4-bit cần cộng với nhau), cộng với 4 đường dữ liệu (cho đầu ra có dấu):

![](images/p481_1.png)

Với 256 vị trí memory có thể đánh địa chỉ trong chip ROM này, ta sẽ có khá nhiều việc lập trình phải làm, bảo nó tạo đầu ra nhị phân nào cho mỗi và mọi tổ hợp đầu vào nhị phân. Ta cũng có nguy cơ mắc lỗi khi lập trình và làm nó xuất ra một tổng sai, nếu không cẩn thận. Tuy nhiên, sự linh hoạt của việc có thể cấu hình chức năng này (hay bất kỳ chức năng nào) chỉ bằng phần mềm nói chung vượt trội những cái giá đó.

Hãy xét một số chức năng nâng cao mà ta có thể triển khai với ”bộ cộng” trên. Ta biết rằng khi cộng hai bộ số ở ký hiệu có dấu bù 2, ta có nguy cơ kết quả bị tràn. Chẳng hạn, nếu ta cố cộng 0111 (thập phân 7) với 0110 (thập phân 6) chỉ với trường số 4-bit, kết quả ta nhận được là 1001 (thập phân -7) thay vì giá trị đúng, 13 (7 + 6), vốn không thể biểu diễn bằng 4 bit có dấu. Nếu muốn, ta có thể tránh các kết quả kỳ lạ trong điều kiện tràn bằng cách lập trình mạch bảng tra (look-up) này để xuất ra một thứ khác trong các điều kiện mà ta biết sẽ xảy ra tràn (tức là, trong bất kỳ trường hợp nào tổng thực sẽ vượt quá +7 hoặc -8). Một phương án có thể là lập trình ROM xuất ra giá trị 0111 (giá trị dương lớn nhất có thể biểu diễn bằng 4 bit có dấu), hoặc bất kỳ giá trị nào khác mà ta xác định là phù hợp với ứng dụng hơn so với giá trị ”lỗi” tràn điển hình mà một mạch cộng thông thường sẽ xuất ra. Tất cả tuỳ thuộc vào người lập trình quyết định họ muốn mạch này làm gì, vì ta không còn bị giới hạn bởi các ràng buộc của chức năng cổng logic.

Các khả năng cũng không dừng ở các hàm logic tuỳ biến. Bằng cách thêm đường địa chỉ vào chip ROM 256 x 4, ta có thể mở rộng bảng tra (look-up) để bao gồm nhiều chức năng:

![](images/p482_1.png)

Với thêm hai đường địa chỉ, chip ROM sẽ có số địa chỉ gấp 4 lần trước (1024 thay vì 256). ROM này có thể được lập trình sao cho khi A8 và A9 đều ở mức thấp, dữ liệu đầu ra biểu diễn *tổng* của hai số nhị phân 4-bit đưa vào trên các đường địa chỉ A0 tới A7, giống như ta đã có với mạch ROM 256 x 4 trước. Với các địa chỉ A8=1 và A9=0, nó có thể được lập trình để xuất ra *hiệu* (phép trừ) giữa số nhị phân 4-bit thứ nhất (A0 tới A3) và số nhị phân thứ hai (A4 tới A7). Với các địa chỉ A8=0 và A9=1, ta có thể lập trình ROM xuất ra hiệu (phép trừ) của hai số theo thứ tự ngược lại (thứ hai - thứ nhất thay vì thứ nhất - thứ hai), và cuối cùng, với các địa chỉ A8=1 và A9=1, ROM có thể được lập trình để so sánh hai đầu vào và xuất ra một chỉ báo bằng nhau hay không bằng nhau. Thứ ta sẽ có khi đó là một thiết bị có thể thực hiện bốn phép toán số học khác nhau trên các số nhị phân 4-bit, tất cả bằng cách ”tra” các đáp án đã được lập trình vào nó.

Nếu ta dùng một chip ROM có nhiều hơn hai đường địa chỉ bổ sung, ta có thể lập trình nó với nhiều loại chức năng hơn để thực hiện trên hai đầu vào 4-bit. Có một số phép toán đặc thù cho dữ liệu nhị phân (như kiểm tra chẵn lẻ hay phép Exclusive-OR các bit (Exclusive-ORing)) mà ta có thể thấy hữu ích nếu được lập trình trong một bảng tra (look-up) như vậy.

Các thiết bị như thế này, có thể thực hiện nhiều tác vụ số học theo một mã đầu vào nhị phân, được gọi là *Khối số học logic* (*Arithmetic Logic Units*, ALU), và chúng tạo thành một trong các thành phần thiết yếu của công nghệ máy tính. Dù các ALU hiện đại thường được xây dựng từ các mạch logic tổ hợp (cổng) rất phức tạp vì lý do tốc độ, thật dễ chịu khi biết rằng đúng chức năng đó có thể được sao chép bằng một chip ROM ”ngốc” được lập trình với (các) bảng tra (look-up) thích hợp. Thực tế, chính cách tiếp cận này đã được các kỹ sư IBM dùng năm 1959 khi phát triển các máy tính IBM 1401 và 1620, vốn dùng bảng tra (look-up) để thực hiện phép cộng thay vì mạch cộng nhị phân. Máy được gọi trìu mến là ”CADET,” viết tắt của ”**C**an’t **A**dd, **D**oesn’t **E**ven **T**ry” (Không cộng được, Thậm chí chẳng thèm thử).

Một ứng dụng rất phổ biến của ROM bảng tra (look-up) là trong các hệ thống điều khiển cần biểu diễn một hàm toán học tuỳ biến. Ứng dụng như vậy có trong các hệ thống phun nhiên liệu điều khiển bằng máy tính (computer-controlled) cho động cơ ô tô, nơi tỷ lệ hỗn hợp không khí/nhiên liệu thích hợp cho hoạt động hiệu quả và sạch thay đổi theo nhiều biến môi trường và vận hành. Các thử nghiệm thực hiện trên động cơ trong phòng thí nghiệm nghiên cứu xác định các tỷ lệ lý tưởng này là bao nhiêu với các điều kiện tải động cơ, nhiệt độ không khí môi trường và áp suất khí quyển khác nhau. Các biến được đo bằng các bộ chuyển đổi cảm biến, đầu ra analog của chúng được chuyển thành tín hiệu digital bằng mạch A/D, và các tín hiệu digital song song đó được dùng làm đầu vào địa chỉ cho một chip ROM dung lượng lớn (high-capacity) được lập trình để xuất ra giá trị digital tối ưu cho tỷ lệ không khí/nhiên liệu với bất kỳ điều kiện cho trước nào trong số này.

Đôi khi, ROM được dùng để cung cấp các chức năng bảng tra (look-up) một chiều (one-dimensional), để ”hiệu chỉnh” các giá trị tín hiệu đã số hoá sao cho chúng biểu diễn chính xác hơn ý nghĩa thực tế (real-world) của chúng. Một ví dụ về thiết bị như vậy là *bộ phát cặp nhiệt điện* (*thermocouple transmitter*), đo tín hiệu milivolt do một mối nối giữa các kim loại khác nhau tạo ra và xuất ra một tín hiệu được cho là tương ứng *trực tiếp* với nhiệt độ mối nối đó. Đáng tiếc, các mối nối cặp nhiệt điện không có đáp ứng nhiệt độ/điện áp tuyến tính hoàn hảo, nên tín hiệu điện áp thô không tỷ lệ hoàn hảo với nhiệt độ. Bằng cách số hoá tín hiệu điện áp (chuyển đổi A/D) và gửi giá trị digital đó tới địa chỉ của một ROM được lập trình với các giá trị hiệu chỉnh cần thiết, việc lập trình ROM có thể loại bỏ một phần tính phi tuyến trong quan hệ nhiệt độ-milivolt (temperature-to-millivoltage) của cặp nhiệt điện, để đầu ra cuối cùng của thiết bị chính xác hơn. Thuật ngữ đo lường phổ biến cho bảng tra (look-up) như vậy là *bộ đặc tính hoá* (*characterizer*) digital.

![](images/p483_1.png)

Một ứng dụng khác của bảng tra (look-up) là chuyển đổi mã đặc biệt. Chẳng hạn, một ROM 128 x 8 có thể được dùng để chuyển mã ASCII 7-bit sang mã EBCDIC 8-bit:

![](images/p483_2.png)

Một lần nữa, tất cả những gì cần là chip ROM được lập trình đúng với dữ liệu cần thiết để mỗi đầu vào ASCII hợp lệ sẽ tạo ra một mã đầu ra EBCDIC tương ứng.

## 16.3 Máy trạng thái hữu hạn (Finite-state)

Hồi tiếp là một nguyên lý kỹ thuật đầy hấp dẫn. Nó có thể biến một thiết bị hay quá trình khá đơn giản thành thứ phức tạp hơn đáng kể. Ta đã thấy tác dụng của hồi tiếp được cố ý tích hợp vào các thiết kế mạch với một số hiệu ứng khá đáng kinh ngạc:

- Bộ so sánh + hồi tiếp âm ———–> bộ khuếch đại có hệ số khuếch đại điều khiển được (controllable-gain)
- Bộ so sánh + hồi tiếp dương ———–> bộ so sánh có hiện tượng trễ
- Logic tổ hợp + hồi tiếp dương –> multivibrator

Trong lĩnh vực đo lường quá trình, hồi tiếp được dùng để biến một hệ thống đo đơn giản thành thứ có khả năng điều khiển:

- Hệ thống đo + hồi tiếp âm —> hệ thống điều khiển vòng kín (closed-loop)

Hồi tiếp, cả dương lẫn âm, có xu hướng thêm những động lực học hoàn toàn mới vào hoạt động của một thiết bị hay hệ thống. Đôi khi, những động lực học mới này có ứng dụng hữu ích, còn những lúc khác chúng chỉ đơn thuần thú vị. Với các bảng tra (look-up) được lập trình vào thiết bị memory, hồi tiếp từ các đầu ra dữ liệu về các đầu vào địa chỉ tạo ra một loại thiết bị hoàn toàn mới: *Máy trạng thái hữu hạn* (*Finite State Machine*), hay *FSM*:

![](images/p484_1.png)

Mạch trên minh hoạ ý tưởng cơ bản: dữ liệu lưu ở mỗi địa chỉ trở thành vị trí lưu trữ tiếp theo mà ROM được đánh địa chỉ tới. Kết quả là một dãy số nhị phân cụ thể (theo dãy được lập trình vào ROM) ở đầu ra, theo thời gian. Tuy nhiên, để tránh các vấn đề định thời tín hiệu, ta cần nối các đầu ra dữ liệu trở lại các đầu vào địa chỉ qua một flip-flop loại D (D-type) 4-bit, để dãy diễn ra từng bước theo nhịp của một xung clock được điều khiển:

![](images/p485_1.png)

Một hình ảnh tương tự cho hoạt động của thiết bị như vậy có thể là một dãy hộp thư bưu điện (post-office), mỗi hộp có một số nhận dạng trên cửa (địa chỉ), và mỗi hộp chứa một mẩu giấy có ghi địa chỉ của một hộp thư P.O. khác (dữ liệu). Một người, khi mở hộp thư P.O. đầu tiên, sẽ thấy trong đó địa chỉ của hộp thư P.O. tiếp theo cần mở. Bằng cách lưu một khuôn mẫu địa chỉ cụ thể trong các hộp thư P.O., ta có thể quy định trình tự mở từng hộp, và do đó trình tự đọc các mẩu giấy.

Có 16 vị trí memory đánh địa chỉ được trong ROM, Máy trạng thái hữu hạn này sẽ có 16 ”trạng thái” ổn định khác nhau mà nó có thể chốt vào. Ở mỗi trạng thái đó, danh tính của trạng thái kế tiếp sẽ được lập trình vào ROM, chờ tín hiệu của xung clock tiếp theo để được hồi tiếp về ROM làm địa chỉ. Một ứng dụng hữu ích của FSM như vậy là tạo ra một dãy đếm tuỳ ý, như Mã Gray:

```
Address  -----> Data          Gray Code count sequence:
0000   -------> 0001                 0   0000
0001   -------> 0011                 1   0001
0010   -------> 0110                 2   0011
0011   -------> 0010                 3   0010
0100   -------> 1100                 4   0110
0101   -------> 0100                 5   0111
0110   -------> 0111                 6   0101
0111   -------> 0101                 7   0100
1000   -------> 0000                 8   1100
1001   -------> 1000                 9   1101
1010   -------> 1011                10   1111
1011   -------> 1001                11   1110
1100   -------> 1101                12   1010
1101   -------> 1111                13   1011
1110   -------> 1010                14   1001
1111   -------> 1110                15   1000
```

Hãy thử theo dõi dãy đếm Mã Gray như FSM sẽ làm: bắt đầu ở 0000, đi theo dữ liệu lưu ở địa chỉ đó (0001) tới địa chỉ tiếp theo, và cứ thế (0011), và cứ thế (0010), và cứ thế (0110), v.v. Kết quả, với bảng chương trình trình bày, là dãy đánh địa chỉ nhảy quanh từ địa chỉ này sang địa chỉ khác theo kiểu trông có vẻ lộn xộn, nhưng khi bạn kiểm tra từng địa chỉ được truy cập, bạn sẽ thấy nó theo đúng thứ tự mã Gray 4-bit. Khi FSM tới trạng thái được lập trình cuối cùng (địa chỉ 1000), dữ liệu lưu ở đó là 0000, bắt đầu lại toàn bộ dãy ở địa chỉ 0000 theo nhịp xung clock tiếp theo.

Ta có thể mở rộng khả năng của mạch trên bằng cách dùng một ROM có nhiều đường địa chỉ hơn, và thêm dữ liệu lập trình:

![](images/p486_1.png)

Giờ đây, giống như mạch cộng bảng tra (look-up) mà ta đã biến thành Khối số học logic (Arithmetic Logic Unit) (các chức năng +, -, x, /) bằng cách dùng thêm đường địa chỉ làm đầu vào ”điều khiển chức năng”, bộ đếm FSM này có thể được dùng để tạo ra nhiều hơn một dãy đếm, một dãy khác nhau được lập trình cho bốn bit hồi tiếp (A0 tới A3) cho mỗi tổ hợp trong hai tổ hợp đầu vào đường điều khiển chức năng (A4 = 0 hoặc 1).

```
Address  -----> Data            Address  -----> Data
00000  -------> 0001            10000  -------> 0001
00001  -------> 0010            10001  -------> 0011
00010  -------> 0011            10010  -------> 0110
00011  -------> 0100            10011  -------> 0010
00100  -------> 0101            10100  -------> 1100
00101  -------> 0110            10101  -------> 0100
00110  -------> 0111            10110  -------> 0111
00111  -------> 1000            10111  -------> 0101
01000  -------> 1001            11000  -------> 0000
01001  -------> 1010            11001  -------> 1000
01010  -------> 1011            11010  -------> 1011
01011  -------> 1100            11011  -------> 1001
01100  -------> 1101            11100  -------> 1101
01101  -------> 1110            11101  -------> 1111
01110  -------> 1111            11110  -------> 1010
01111  -------> 0000            11111  -------> 1110
```

Nếu A4 là 0, FSM đếm nhị phân; nếu A4 là 1, FSM đếm theo Mã Gray. Trong cả hai trường hợp, dãy đếm là tuỳ ý: được quyết định theo ý thích của người lập trình. Thậm chí, dãy đếm cũng không cần có 16 bước, vì người lập trình có thể quyết định cho dãy quay về 0000 ở bất kỳ bước nào. Đây là một thiết bị đếm hoàn toàn linh hoạt, hành vi được quyết định hoàn toàn bởi phần mềm (lập trình) trong ROM.

Ta có thể mở rộng khả năng của FSM hơn nữa bằng cách dùng một chip ROM có thêm đường đầu vào địa chỉ và đường đầu ra dữ liệu. Lấy mạch sau làm ví dụ:

![](images/p487_1.png)

Ở đây, các đầu ra dữ liệu D0 tới D3 được dùng riêng cho hồi tiếp về các đường địa chỉ A0 tới A3. Các đường đầu ra dữ liệu D4 tới D7 có thể được lập trình để xuất ra một thứ khác với giá trị ”trạng thái” của FSM. Vì bốn bit đầu ra dữ liệu được hồi tiếp về bốn bit địa chỉ, đây vẫn là một thiết bị mười sáu trạng thái (16-state). Tuy nhiên, việc dữ liệu đầu ra đến từ các đường đầu ra dữ liệu khác cho người lập trình nhiều tự do hơn để cấu hình chức năng so với trước. Nói cách khác, thiết bị này có thể làm nhiều hơn nhiều so với chỉ đếm! Đầu ra được lập trình của FSM này không chỉ phụ thuộc vào trạng thái của các đường địa chỉ hồi tiếp (A0 tới A3), mà còn vào trạng thái của các đường đầu vào (A4 tới A7). Đầu vào tín hiệu clock của flip/flop loại D (D-type) cũng không nhất thiết phải đến từ một bộ tạo xung. Để thú vị hơn, flip/flop có thể được đi dây để clock theo một sự kiện bên ngoài nào đó, sao cho FSM chỉ chuyển sang trạng thái tiếp theo khi một tín hiệu đầu vào bảo nó làm vậy.

Giờ ta có một thiết bị đáp ứng tốt hơn ý nghĩa của từ ”khả trình” (”programmable”). Dữ liệu ghi vào ROM là một chương trình theo nghĩa đích thực nhất: các đầu ra theo một trình tự định sẵn (pre-established) dựa trên các đầu vào của thiết bị và ”bước” mà thiết bị đang ở trong dãy của nó. Điều này rất gần với thiết kế hoạt động của *Máy Turing* (*Turing Machine*), một thiết bị tính toán lý thuyết do Alan Turing phát minh, được chứng minh bằng toán học là có thể giải bất kỳ bài toán số học đã biết nào, nếu có đủ dung lượng memory.

## 16.4 Vi xử lý

Những nhà tiên phong khoa học máy tính đời đầu như Alan Turing và John Von Neumann đã cho rằng để một thiết bị tính toán thực sự hữu ích, nó không chỉ phải có khả năng tạo ra các đầu ra cụ thể theo các lệnh được lập trình, mà còn phải có khả năng ghi dữ liệu vào memory, và có khả năng xử lý dữ liệu đó sau này. Cả các bước chương trình lẫn dữ liệu đã xử lý đều nằm trong một ”vùng” memory chung, từ đó có tên gọi *máy tính lưu trữ chương trình* (*stored-program computer*). Máy lý thuyết của Turing dùng một băng truy cập tuần tự (sequential-access) lưu dữ liệu cho một mạch điều khiển đọc, mạch điều khiển này ghi lại (re-writing) dữ liệu lên băng và/hoặc dịch chuyển băng tới vị trí mới để đọc thêm dữ liệu. Máy tính hiện đại dùng các thiết bị memory truy cập ngẫu nhiên (random-access) thay cho băng truy cập tuần tự (sequential-access) để làm về cơ bản cùng một việc, chỉ với khả năng lớn hơn.

Một minh hoạ hữu ích là công nghệ điều khiển máy công cụ tự động đời đầu. Được gọi là *vòng hở* (*open-loop*), hay đôi khi chỉ là *NC* (numerical control, điều khiển số), các hệ thống điều khiển này điều khiển chuyển động của một máy công cụ như máy tiện hay máy phay bằng cách làm theo các lệnh được lập trình dưới dạng các lỗ trên băng giấy. Băng sẽ chạy theo một chiều qua một cơ cấu ”đọc”, và máy sẽ mù quáng làm theo các lệnh trên băng mà không quan tâm đến bất kỳ điều kiện nào khác. Dù các thiết bị này đã loại bỏ gánh nặng phải có một thợ máy người điều khiển mọi chuyển động của máy công cụ, nó bị hạn chế về tính hữu dụng. Vì máy mù trước thế giới thực, chỉ làm theo các lệnh ghi trên băng, nó không thể bù cho các điều kiện thay đổi như sự giãn nở của kim loại hay hao mòn của cơ cấu. Ngoài ra, người lập trình băng phải nắm cực kỳ rõ trình tự các lệnh trước đó trong chương trình của máy để tránh các tình huống rắc rối (như bảo máy công cụ di chuyển mũi khoan theo chiều ngang khi nó vẫn còn cắm trong một lỗ trên phôi), vì thiết bị không có memory nào khác ngoài chính cuộn băng, vốn là chỉ đọc (read-only). Nâng cấp từ một bộ đọc băng đơn giản lên thiết kế điều khiển Trạng thái hữu hạn đã cho thiết bị một kiểu memory có thể dùng để theo dõi những gì nó đã làm (thông qua hồi tiếp một số bit dữ liệu về các bit địa chỉ), nên ít ra người lập trình có thể quyết định cho mạch ghi nhớ các ”trạng thái” mà máy công cụ có thể ở (như ”đang bật chất làm mát,” hay vị trí dao). Tuy nhiên, vẫn còn chỗ để cải tiến.

Cách tiếp cận tối thượng là để chương trình đưa ra các lệnh bao gồm việc ghi dữ liệu mới vào một memory đọc/ghi (RAM), mà chương trình có thể dễ dàng gọi lại và xử lý. Bằng cách này, hệ thống điều khiển có thể ghi lại những gì nó đã làm, và mọi thay đổi quá trình có thể phát hiện bằng cảm biến (sensor-detectable), giống như cách một thợ máy người có thể ghi vội ghi chú hay số đo lên giấy nháp (scratch-pad) để tham khảo sau này trong công việc. Đây là cái được gọi là CNC, hay *Điều khiển số vòng kín* (*Closed-loop Numerical Control*).

Các kỹ sư và nhà khoa học máy tính mong chờ khả năng chế tạo các thiết bị digital có thể tự sửa đổi chương trình của chúng, giống như bộ não người điều chỉnh độ mạnh của các kết nối giữa các nơ-ron (inter-neural) tuỳ theo trải nghiệm môi trường (đó là lý do khả năng ghi nhớ cải thiện khi học lặp lại, và hành vi được điều chỉnh qua hồi tiếp từ hệ quả). Chỉ khi chương trình của máy tính được lưu trong cùng ”vùng” memory ghi được như dữ liệu thì điều này mới khả thi. Điều thú vị cần lưu ý là khái niệm chương trình tự sửa đổi (self-modifying) vẫn được coi là ở tuyến đầu của khoa học máy tính. Hầu hết việc lập trình máy tính dựa vào các chuỗi lệnh khá cố định, với một vùng dữ liệu riêng là thông tin duy nhất bị thay đổi.

Để hỗ trợ cách tiếp cận lưu trữ chương trình (stored-program), ta cần một thiết bị phức tạp hơn nhiều so với FSM đơn giản, dù nhiều nguyên lý giống nhau vẫn áp dụng. Thứ nhất, ta cần memory đọc/ghi có thể truy cập dễ dàng: việc này khá dễ. Các chip RAM tĩnh hay RAM động làm tốt việc này, và rẻ. Thứ hai, ta cần một dạng logic nào đó để xử lý dữ liệu lưu trong memory. Vì các hàm số học thông thường và số học Boole rất hữu ích, ta có thể dùng một Khối số học logic (Arithmetic Logic Unit, ALU) như ví dụ ROM bảng tra (look-up) đã tìm hiểu trước đó. Cuối cùng, ta cần một thiết bị điều khiển cách thức và nơi dữ liệu chảy giữa memory, ALU và thế giới bên ngoài. Cái gọi là (so-called) *Khối điều khiển* (*Control Unit*) này là mảnh bí ẩn nhất của câu đố cho đến nay, được tạo thành từ các buffer ba trạng thái (tri-state) (để dẫn dữ liệu tới và từ các bus) và logic giải mã diễn giải các mã nhị phân nhất định thành các lệnh cần thực hiện. Các lệnh mẫu có thể là: ”cộng số lưu ở địa chỉ memory 0010 với số lưu ở địa chỉ memory 1101,” hoặc ”xác định tính chẵn lẻ của dữ liệu ở địa chỉ memory 0111.” Việc chọn mã nhị phân nào biểu diễn lệnh nào để Khối điều khiển giải mã phần lớn là tuỳ ý, giống như việc chọn mã nhị phân nào để biểu diễn các chữ cái trong chuẩn ASCII phần lớn là tuỳ ý. Tuy nhiên, ASCII giờ là một chuẩn được quốc tế công nhận, trong khi các mã lệnh của khối điều khiển gần như luôn là riêng của từng nhà sản xuất (manufacturer-specific).

Ghép các thành phần này lại với nhau (memory đọc/ghi, ALU và khối điều khiển) cho ra một thiết bị digital thường được gọi là *bộ xử lý* (*processor*). Nếu dùng lượng memory tối thiểu, và mọi thành phần cần thiết đều nằm trên một mạch tích hợp duy nhất, nó được gọi là *vi xử lý* (*microprocessor*). Khi được kết hợp với mạch hỗ trợ điều khiển bus (bus-control) cần thiết, nó được gọi là *Khối xử lý trung tâm* (*Central Processing Unit*), hay CPU.

Hoạt động của CPU được tóm tắt trong cái gọi là (so-called) *chu trình nạp/thực thi* (*fetch/execute cycle*). *Nạp* (*Fetch*) nghĩa là đọc một lệnh từ memory để Khối điều khiển giải mã. Một bộ đếm nhị phân nhỏ trong CPU (gọi là *bộ đếm chương trình* (*program counter*), hay *con trỏ lệnh* (*instruction pointer*)) giữ giá trị địa chỉ nơi lệnh tiếp theo được lưu trong memory chính. Khối điều khiển gửi giá trị địa chỉ nhị phân này tới các đường địa chỉ của memory chính, và đầu ra dữ liệu của memory được Khối điều khiển đọc để gửi tới một thanh ghi tạm khác. Nếu lệnh được nạp đòi hỏi đọc thêm dữ liệu từ memory (chẳng hạn, khi cộng hai số với nhau, ta phải đọc cả hai số cần cộng từ memory chính hoặc từ một nguồn khác), Khối điều khiển đánh địa chỉ thích hợp tới vị trí dữ liệu được yêu cầu và dẫn đầu ra dữ liệu tới các thanh ghi ALU. Tiếp theo, Khối điều khiển sẽ thực thi lệnh bằng cách báo cho ALU làm bất cứ điều gì được yêu cầu với hai số đó, và dẫn kết quả tới một thanh ghi khác gọi là *thanh ghi tích luỹ* (*accumulator*). Lệnh giờ đã được ”nạp” và ”thực thi,” nên Khối điều khiển giờ tăng bộ đếm chương trình để bước tới lệnh tiếp theo, và chu trình lặp lại.

```
Microprocessor (CPU)
--------------------------------------
|      ** Program counter **        |
| (increments address value sent to |
| external memory chip(s) to fetch  |==========> Address bus
| the next instruction)             |          (to RAM memory)
--------------------------------------
|       ** Control Unit **          |< =========> Control Bus
| (decodes instructions read from   | (to all devices sharing
| program in memory, enables flow   | address and/or data busses;
| of data to and from ALU, internal | arbitrates all bus communi-
| registers, and external devices)  | cations)
--------------------------------------
| ** Arithmetic Logic Unit (ALU) ** |
|   (performs all mathematical      |
|    calculations and Boolean       |
|    functions)                     |
--------------------------------------
|         ** Registers **           |
|   (small read/write memories for  |< =========> Data Bus
|    holding instruction codes,     | (from RAM memory and other
|    error codes, ALU data, etc;    |  external devices)
|    includes the "accumulator")    |
--------------------------------------
```

Như người ta có thể đoán, thực hiện ngay cả các lệnh đơn giản cũng là một quá trình tẻ nhạt. Cần vài bước để Khối điều khiển hoàn thành thủ tục toán học đơn giản nhất. Điều này đặc biệt đúng với các thủ tục số học như lũy thừa, vốn bao gồm việc thực thi lặp lại (”lặp” (”iterations”)) các hàm đơn giản hơn. Hãy tưởng tượng khối lượng bước khổng lồ cần thiết bên trong CPU để cập nhật các bit thông tin cho màn hình đồ hoạ của một trò chơi mô phỏng bay! Điều duy nhất làm cho một quá trình tẻ nhạt như vậy trở nên thực tế là các mạch vi xử lý có thể lặp lại chu trình nạp/thực thi với tốc độ rất cao.

Trong một số thiết kế vi xử lý, có các chương trình tối thiểu được lưu trong một memory ROM đặc biệt bên trong thiết bị (gọi là *vi mã* (*microcode*)) xử lý mọi bước con (sub-steps) cần thiết để thực hiện các phép toán phức tạp hơn. Bằng cách này, chỉ cần đọc một lệnh duy nhất từ RAM chương trình để làm việc đó, và người lập trình không phải đối phó với việc cố bảo vi xử lý cách làm từng bước nhỏ. Về bản chất, đó là một bộ xử lý bên trong một bộ xử lý; một chương trình chạy bên trong một chương trình.

## 16.5 Lập trình vi xử lý

”Từ vựng” lệnh mà bất kỳ chip vi xử lý cụ thể nào có đều đặc thù cho model chip đó. Chẳng hạn, Intel 80386 dùng một bộ mã nhị phân hoàn toàn khác với Motorola 68020 để biểu thị các chức năng tương đương. Đáng tiếc, không có chuẩn nào cho các lệnh vi xử lý. Điều này làm cho việc lập trình ở mức thấp nhất rất rối rắm và chuyên biệt.

Khi một người lập trình phát triển một tập lệnh để trực tiếp bảo một vi xử lý cách làm một việc gì đó (như tự động điều khiển tốc độ phun nhiên liệu cho động cơ), họ đang lập trình bằng ”ngôn ngữ” riêng của CPU. Ngôn ngữ này, gồm chính các mã nhị phân mà Khối điều khiển bên trong chip CPU giải mã để thực hiện tác vụ, thường được gọi là *ngôn ngữ máy* (*machine language*). Dù phần mềm ngôn ngữ máy có thể được ”diễn đạt” bằng ký hiệu nhị phân, nó thường được viết ở dạng thập lục phân, vì con người làm việc với dạng đó dễ hơn. Ví dụ, tôi sẽ trình bày chỉ vài mã lệnh phổ biến của chip vi xử lý (micro-processor) Intel 8080:

```
Hexadecimal    Binary              Instruction description
-----------   --------   -----------------------------------------
|  7B        01111011   Move contents of register A to register E
|
|  87        10000111   Add contents of register A to register D
|
|  1C        00011100   Increment the contents of register E by 1
|
|  D3        11010011   Output byte of data to data bus
```

Ngay cả với ký hiệu thập lục phân, các lệnh này vẫn dễ bị nhầm lẫn và quên. Vì mục đích này, có một công cụ hỗ trợ khác cho người lập trình gọi là *hợp ngữ* (*assembly language*). Với hợp ngữ, các từ gợi nhớ (mnemonic) từ hai đến bốn chữ cái được dùng thay cho mã hex hay mã nhị phân thực tế để mô tả các bước chương trình. Ví dụ, lệnh `7B` của Intel 8080 sẽ là ”`MOV A,E`” trong hợp ngữ. Tất nhiên, các từ gợi nhớ là vô dụng với vi xử lý, vốn chỉ hiểu mã nhị phân, nhưng đó là một cách tiện lợi để người lập trình quản lý việc viết chương trình trên giấy hay trình soạn thảo văn bản (word processor). Thậm chí có các chương trình viết cho máy tính gọi là *trình hợp dịch* (*assemblers*) hiểu các từ gợi nhớ này, dịch chúng sang các mã nhị phân thích hợp cho một vi xử lý đích được chỉ định, để người lập trình có thể viết chương trình bằng ngôn ngữ gốc của máy tính mà không bao giờ phải đối phó với ký hiệu hex kỳ lạ hay mã nhị phân tẻ nhạt.

Một khi một chương trình đã được một người phát triển, nó phải được ghi vào memory trước khi vi xử lý có thể thực thi nó. Nếu chương trình được lưu trong ROM (một số chương trình là vậy), việc này có thể được làm bằng một máy đặc biệt gọi là *bộ lập trình ROM* (*ROM programmer*), hoặc (nếu bạn thích tự hành hạ), bằng cách cắm chip ROM vào một breadboard, cấp nguồn cho nó bằng các điện áp thích hợp, và ghi dữ liệu bằng cách tạo đúng các kết nối dây tới các đường địa chỉ và dữ liệu, từng lệnh một. Nếu chương trình được lưu trong memory khả biến, như memory RAM của máy tính đang hoạt động, có thể có cách gõ nó vào bằng tay qua bàn phím của máy tính đó (một số máy tính có một chương trình nhỏ (mini-program) lưu trong ROM bảo vi xử lý cách nhận phím bấm từ bàn phím và lưu chúng thành lệnh trong RAM), ngay cả khi máy quá ngốc để làm bất cứ việc gì khác. Nhiều bộ kit máy tính ”nghiệp dư” hoạt động như vậy. Nếu máy tính cần lập trình là một máy tính cá nhân đầy đủ chức năng (fully-functional) với hệ điều hành, ổ đĩa và mọi thứ, bạn có thể đơn giản ra lệnh cho trình hợp dịch lưu chương trình đã hoàn thành lên đĩa để lấy ra sau này. Để ”chạy” chương trình, bạn chỉ cần gõ tên tập tin chương trình tại dấu nhắc, nhấn phím Enter, và thanh ghi Bộ đếm chương trình của vi xử lý sẽ được đặt trỏ tới vị trí (”địa chỉ”) trên đĩa nơi lệnh đầu tiên được lưu, và chương trình của bạn sẽ chạy từ đó.

Dù lập trình bằng ngôn ngữ máy hay hợp ngữ cho ra các chương trình nhanh và rất hiệu quả, nó tốn rất nhiều thời gian và kỹ năng để làm với bất cứ việc gì trừ những tác vụ đơn giản nhất, vì mỗi lệnh ngôn ngữ máy quá thô sơ. Lời giải cho điều này là phát triển các cách để người lập trình viết bằng các ngôn ngữ ”bậc cao”, có thể diễn đạt suy nghĩ con người hiệu quả hơn. Thay vì gõ hàng chục mã hợp ngữ khó hiểu, một người lập trình viết bằng ngôn ngữ bậc cao (high-level) sẽ có thể viết một thứ như thế này . . .

```
Print "Hello, world!"
```

. . . và chờ đợi máy tính in ra ”Hello, world!” mà không cần thêm chỉ dẫn nào về cách làm điều đó. Đây là một ý tưởng tuyệt vời, nhưng làm thế nào một vi xử lý hiểu được kiểu suy nghĩ ”con người” như vậy khi từ vựng của nó quá hạn chế?

Lời giải có hai dạng khác nhau: *thông dịch* (*interpretation*), hoặc *biên dịch* (*compilation*). Giống như hai người nói hai ngôn ngữ khác nhau, phải có một cách nào đó vượt qua rào cản ngôn ngữ để họ trò chuyện được. Cần một người phiên dịch để dịch lời của mỗi người sang ngôn ngữ của người kia, mỗi lần một chiều. Với vi xử lý, điều này có nghĩa là một chương trình khác, do một người lập trình khác viết bằng ngôn ngữ máy, nhận ra các mẫu ký tự ASCII của các lệnh bậc cao (high-level) như Print (P-r-i-n-t) và có thể dịch chúng thành các bước nhỏ (bite-size) cần thiết mà vi xử lý có thể hiểu trực tiếp. Nếu việc dịch này được làm trong lúc thực thi chương trình, giống như một người phiên dịch đứng giữa hai người trong một cuộc trò chuyện trực tiếp, nó được gọi là ”thông dịch.” Mặt khác, nếu toàn bộ chương trình được dịch sang ngôn ngữ máy một lèo, giống như một người phiên dịch ghi một bài độc thoại lên giấy rồi dịch tất cả các từ trong một lần ngồi thành một văn bản viết bằng ngôn ngữ kia, quá trình đó được gọi là ”biên dịch.”

Thông dịch đơn giản, nhưng cho ra một chương trình chạy chậm (slow-running) vì vi xử lý phải liên tục dịch chương trình giữa các bước, và việc đó tốn thời gian. Biên dịch tốn thời gian ban đầu để dịch toàn bộ chương trình sang mã máy, nhưng mã máy kết quả không cần dịch nữa sau đó và nhờ vậy chạy nhanh hơn. Các ngôn ngữ lập trình như BASIC và FORTH được thông dịch. Các ngôn ngữ như C, C++, FORTRAN và PASCAL được biên dịch. Ngôn ngữ biên dịch nói chung được coi là ngôn ngữ được ưa chọn của các lập trình viên chuyên nghiệp, vì tính hiệu quả của sản phẩm cuối cùng.

Tất nhiên, vì từ vựng ngôn ngữ máy khác nhau rất nhiều giữa các vi xử lý, và vì các ngôn ngữ bậc cao (high-level) được thiết kế để phổ quát nhất có thể, các chương trình thông dịch và biên dịch cần cho việc dịch ngôn ngữ phải đặc thù cho từng vi xử lý (microprocessor-specific). Việc phát triển các trình thông dịch và trình biên dịch này là một kỳ công rất ấn tượng: những người làm ra các chương trình này chắc chắn xứng đáng với đồng lương của họ, nhất là khi bạn xét đến khối lượng công việc họ phải làm để giữ sản phẩm phần mềm của mình theo kịp các model vi xử lý thay đổi nhanh chóng (rapidly-changing) xuất hiện trên thị trường!

Để giảm bớt khó khăn này, các nhà sản xuất chip vi xử lý dẫn đầu xu hướng (trend-setting) (đáng chú ý nhất là Intel và Motorola) cố thiết kế các sản phẩm mới của họ *tương thích ngược* (*backwardly compatible*) với các sản phẩm cũ. Ví dụ, toàn bộ tập lệnh của chip Intel 80386 nằm trong các chip Pentium IV mới nhất, dù các chip Pentium có thêm các lệnh mà chip 80386 không có. Điều này có nghĩa là các chương trình ngôn ngữ máy (machine-language) (cả trình biên dịch nữa) viết cho máy tính 80386 sẽ chạy trên CPU Intel Pentium IV mới nhất và tốt nhất, nhưng các chương trình ngôn ngữ máy (machine-language) viết riêng để tận dụng tập lệnh lớn hơn của Pentium sẽ không chạy trên 80386, vì CPU cũ đơn giản là không có một số lệnh đó trong từ vựng của nó: Khối điều khiển bên trong 80386 không thể giải mã chúng.

Tiếp nối chủ đề này, hầu hết các trình biên dịch có các thiết lập cho phép người lập trình chọn loại CPU mà họ muốn biên dịch mã ngôn ngữ máy (machine-language) cho nó. Nếu họ chọn thiết lập 80386, trình biên dịch sẽ thực hiện việc dịch chỉ dùng các lệnh mà chip 80386 biết; nếu họ chọn thiết lập Pentium, trình biên dịch được tự do dùng mọi lệnh mà Pentium biết. Điều này tương tự như việc nói cho người phiên dịch biết trình độ đọc tối thiểu của độc giả họ sẽ là bao nhiêu: một văn bản dịch cho trẻ em sẽ dễ hiểu với người lớn, nhưng một văn bản dịch cho người lớn rất có thể là vô nghĩa với một đứa trẻ.
