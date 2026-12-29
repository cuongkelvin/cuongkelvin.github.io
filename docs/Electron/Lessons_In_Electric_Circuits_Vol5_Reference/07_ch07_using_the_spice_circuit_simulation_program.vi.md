# Chương 7: SỬ DỤNG CHƯƠNG TRÌNH MÔ PHỎNG MẠCH SPICE (USING THE SPICE CIRCUIT SIMULATION PROGRAM)

## 7.1 Giới thiệu

*”Với Electronics Workbench, bạn có thể tạo các sơ đồ mạch trông y hệt những sơ đồ bạn đã quen thuộc trên giấy – hơn nữa bạn có thể bật công tắc nguồn để sơ đồ hoạt động như một mạch thật. Với các trình mô phỏng điện tử khác, có thể bạn phải gõ danh sách nút SPICE dưới dạng file văn bản – một cách biểu diễn trừu tượng của mạch, vượt quá khả năng của tất cả mọi người trừ các kỹ sư điện tử trình độ cao.”*

**(Electronics Workbench User’s guide – version 4, trang 7)**

Lời giới thiệu này lấy từ sách hướng dẫn vận hành của một chương trình mô phỏng mạch tên là *Electronics Workbench*. Dùng giao diện đồ họa, nó cho phép người dùng vẽ sơ đồ mạch rồi để máy tính phân tích mạch đó, hiển thị kết quả dưới dạng đồ họa. Đây là một công cụ phân tích rất có giá trị, nhưng nó có những nhược điểm. Thứ nhất, nó và các chương trình đồ họa tương tự có xu hướng thiếu tin cậy khi phân tích các mạch phức tạp, vì việc chuyển từ hình vẽ sang code máy tính chưa (hẳn) là một môn khoa học chính xác như ta mong muốn. Thứ hai, do yêu cầu về đồ họa, nó thường cần một lượng ”mã lực” tính toán đáng kể để chạy, và một hệ điều hành hỗ trợ đồ họa. Thứ ba, các chương trình đồ họa này có thể đắt tiền.

Tuy nhiên, bên dưới lớp vỏ đồ họa của *Electronics Workbench* là một chương trình mạnh mẽ (và miễn phí!) tên là SPICE, chương trình phân tích mạch dựa trên một mô tả dạng file văn bản (text-file) về các linh kiện và các kết nối của mạch. Thứ mà người dùng trả tiền khi mua *Electronics Workbench* và các chương trình phân tích mạch đồ họa khác là giao diện ”point and click” tiện lợi, còn SPICE mới là thứ thực hiện việc phân tích toán học thực sự.

Bản thân SPICE không cần giao diện đồ họa và đòi hỏi rất ít tài nguyên hệ thống. Nó cũng rất đáng tin cậy. Những người làm ra Electronic Workbench muốn bạn nghĩ rằng dùng SPICE ở chế độ văn bản nguyên bản của nó là việc chỉ dành cho các nhà khoa học tên lửa, nhưng tôi viết phần này để chứng minh họ sai. SPICE khá dễ dùng cho các mạch đơn giản, và giao diện không đồ họa (non-graphic) của nó thực ra còn thích hợp cho việc phân tích những mạch khó vẽ. Tôi nghĩ chính chuyên gia lập trình Donald Knuth đã từng châm biếm rằng ”What you see is all you get” (”Bạn thấy gì thì chỉ được có vậy”) khi nói về các ứng dụng máy tính. Đồ họa có thể trông hấp dẫn hơn, nhưng các giao diện trừu tượng (văn bản) thực ra hiệu quả hơn.

Tài liệu này không nhằm là một hướng dẫn đầy đủ về cách dùng SPICE. Tôi chỉ đang cố chỉ cho người dùng quan tâm cách áp dụng nó vào việc phân tích các mạch đơn giản, như một lựa chọn thay thế cho các chương trình độc quyền ($$$) và nhiều lỗi. Khi bạn đã học được những điều cơ bản, có những hướng dẫn khác phù hợp hơn để đưa bạn đi xa hơn. Dùng SPICE – một chương trình vốn được tạo ra để phát triển mạch tích hợp – để phân tích một vài mạch thật sự đơn giản được trình bày ở đây có vẻ hơi giống dùng cưa máy để cắt bơ, nhưng nó hiệu quả!

Mọi tùy chọn và ví dụ đều đã được thử trên SPICE phiên bản 2g6 trên cả hai hệ điều hành MS-DOS và Linux. Theo tôi biết, tôi không dùng tính năng nào riêng cho phiên bản 2g6, nên những chức năng đơn giản này hẳn sẽ chạy được trên hầu hết các phiên bản SPICE.

## 7.2 Lịch sử của SPICE

SPICE là một chương trình máy tính được thiết kế để mô phỏng các mạch điện tử analog. Mục đích ban đầu của nó là phục vụ việc phát triển mạch tích hợp, từ đó nó có tên gọi: **S**imulation **P**rogram with **I**ntegrated **C**ircuit **E**mphasis (Chương trình mô phỏng chú trọng vào mạch tích hợp).

Nguồn gốc của SPICE bắt nguồn từ một chương trình mô phỏng mạch khác tên là CANCER. Được giáo sư Ronald Rohrer của U.C. Berkeley cùng một số sinh viên của ông phát triển vào cuối thập niên 1960, CANCER tiếp tục được cải tiến cho đến đầu thập niên 1970. Khi Rohrer rời Berkeley, CANCER được viết lại (re-written) và đổi tên (re-named) thành SPICE, phát hành dưới dạng phiên bản 1 vào public domain vào tháng 5 năm 1972. Phiên bản 2 của SPICE được phát hành năm 1975 (phiên bản 2g6 – phiên bản được dùng trong sách này – là một bản sửa đổi nhỏ của bản phát hành năm 1975 này). Người có vai trò then chốt trong quyết định phát hành SPICE như một chương trình máy tính thuộc phạm vi công cộng (public-domain) là giáo sư Donald Pederson của Berkeley, người tin rằng mọi tiến bộ kỹ thuật quan trọng đều xảy ra khi thông tin được chia sẻ tự do. Riêng tôi xin cảm ơn ông vì tầm nhìn đó.

Một cải tiến lớn ra đời vào tháng 3 năm 1985 với phiên bản 3 của SPICE (cũng được phát hành vào public domain). Được viết bằng ngôn ngữ C thay vì FORTRAN, phiên bản 3 bổ sung thêm các loại transistor (ví dụ MESFET) và các phần tử switch. Phiên bản 3 cũng cho phép dùng nhãn nút bằng chữ cái thay vì chỉ bằng số. Tuy vậy, các lệnh viết cho phiên bản 2 của SPICE vẫn chạy được trên phiên bản 3.

Bất chấp sức mạnh bổ sung của phiên bản 3, tôi chọn dùng phiên bản 2g6 xuyên suốt cuốn sách này vì nó có vẻ là phiên bản dễ kiếm và dễ chạy nhất trên các hệ máy tính khác nhau.

## 7.3 Những điều cơ bản về lập trình SPICE

Lập trình một mô phỏng mạch bằng SPICE rất giống với lập trình bằng bất kỳ ngôn ngữ máy tính nào khác: bạn phải gõ các lệnh dưới dạng văn bản trong một file, lưu file đó vào ổ cứng của máy tính, rồi xử lý nội dung file đó bằng một chương trình (compiler hoặc interpreter) hiểu được các lệnh như vậy.

Trong một ngôn ngữ máy tính thông dịch, máy tính giữ một chương trình đặc biệt gọi là *interpreter* (trình thông dịch), chương trình này dịch chương trình bạn viết (cái gọi là (so-called) *source file*) sang ngôn ngữ riêng của máy tính, ngay tức thì, trong lúc nó đang được thực thi:

![](images/p070_1.png)

Trong một ngôn ngữ máy tính biên dịch, chương trình bạn viết được dịch một lần toàn bộ sang ngôn ngữ riêng của máy tính bởi một chương trình đặc biệt gọi là *compiler*. Sau khi chương trình bạn viết đã được ”compile,” file *executable* thu được không cần dịch thêm nữa để máy tính hiểu trực tiếp. Giờ nó có thể được ”chạy” trên một máy tính dù phần mềm compiler có được cài trên máy tính đó hay không:

![](images/p070_2.png)

SPICE là một ngôn ngữ thông dịch. Để một máy tính có thể hiểu các lệnh SPICE bạn gõ, nó phải được cài chương trình SPICE (interpreter):

![](images/p070_3.png)

Các source file của SPICE thường được gọi là ”netlist,” dù đôi khi chúng còn được gọi là ”deck” (”bộ bài”) với mỗi dòng trong file được gọi là một ”card” (”lá bài”). Dễ thương nhỉ? Netlist được tạo ra bởi một người như bạn, gõ các lệnh từng dòng một (line-by-line) bằng một trình xử lý văn bản hoặc trình soạn thảo văn bản. Trình soạn thảo văn bản được ưa chuộng hơn nhiều so với trình xử lý văn bản cho bất kỳ loại lập trình máy tính nào, vì chúng tạo ra văn bản ASCII thuần, không có code đặc biệt nhúng vào để làm nổi bật (high-lighting) văn bản (như font *nghiêng* hay **đậm**), những thứ mà phần mềm interpreter và compiler không thể hiểu được.

Cũng như trong lập trình nói chung, source file bạn tạo cho SPICE phải tuân theo một số quy ước lập trình nhất định. Bản thân nó là một ngôn ngữ máy tính, dù là một ngôn ngữ đơn giản. Đã từng lập trình bằng BASIC và C/C++, và có chút kinh nghiệm đọc chương trình PASCAL và FORTRAN, tôi cho rằng ngôn ngữ của SPICE đơn giản hơn nhiều so với bất kỳ ngôn ngữ nào trong số này. Nó có độ phức tạp tương đương một markup language như HTML, có lẽ còn kém hơn.

Có một chu trình các bước cần tuân theo khi dùng SPICE để phân tích một mạch. Chu trình bắt đầu khi bạn mở chương trình soạn thảo văn bản lần đầu và viết bản nháp đầu tiên của netlist. Bước tiếp theo là chạy SPICE trên netlist mới đó và xem kết quả ra sao. Nếu bạn là người mới dùng SPICE, những lần đầu bạn cố tạo một netlist tốt sẽ đầy những lỗi cú pháp nhỏ. Đừng lo – như mọi lập trình viên máy tính đều biết, sự thành thạo đến từ việc luyện tập nhiều. Nếu lần chạy thử của bạn sinh ra thông báo lỗi hoặc kết quả rõ ràng là sai, bạn cần mở lại (re-invoke) chương trình soạn thảo văn bản và sửa netlist. Sau khi sửa netlist, bạn cần chạy lại SPICE và kiểm tra kết quả. Vậy trình tự trông đại khái như sau:

- Soạn một netlist mới bằng một chương trình soạn thảo văn bản. Lưu netlist đó vào một file với tên do bạn chọn.
- Chạy SPICE trên netlist đó và quan sát kết quả.
- Nếu kết quả có lỗi, mở lại chương trình soạn thảo văn bản và sửa netlist.
- Chạy lại SPICE và quan sát kết quả mới.
- Nếu đầu ra của SPICE vẫn còn lỗi, sửa lại (re-edit) netlist một lần nữa bằng chương trình soạn thảo văn bản. Lặp lại chu trình sửa/chạy này bao nhiêu lần tùy cần cho đến khi bạn nhận được kết quả mong muốn.
- Khi bạn đã ”debug” netlist và nhận được kết quả tốt, chạy SPICE lần nữa, chỉ có điều lần này chuyển hướng đầu ra vào một file mới thay vì chỉ xem nó trên màn hình máy tính.
- Mở một chương trình soạn thảo văn bản *hoặc* một chương trình xử lý văn bản và mở file đầu ra SPICE bạn vừa tạo. Sửa file đó cho phù hợp với nhu cầu định dạng của bạn rồi lưu các thay đổi đó vào đĩa và/hoặc in chúng ra giấy.

Để ”chạy” một ”chương trình” SPICE, bạn cần gõ một lệnh tại giao diện dấu nhắc terminal, chẳng hạn như trong MS-DOS, UNIX, hoặc tùy chọn dấu nhắc DOS của MS-Windows:

```
spice < example.cir
```

Chữ ”spice” gọi chương trình thông dịch SPICE (với điều kiện phần mềm SPICE đã được cài trên máy tính!), ký hiệu ”<” chuyển hướng nội dung của source file đến interpreter SPICE, và `example.cir` là tên source file của ví dụ mạch này. Phần mở rộng file ”`.cir`” không bắt buộc; tôi đã thấy ”`.inp`” (cho ”input”) và cả ”`.txt`” đơn thuần cũng chạy tốt. Nó thậm chí vẫn chạy khi file netlist không có phần mở rộng. SPICE không quan tâm bạn đặt tên gì, miễn là tên đó tương thích với hệ thống file của máy tính (ví dụ với các máy MS-DOS cũ, tên file phải dài không quá 8 ký tự, với phần mở rộng 3 ký tự, và không có khoảng trắng hay các ký tự không phải chữ hay số (non-alphanumerical) khác).

Khi lệnh này được gõ vào, SPICE sẽ đọc nội dung của file `example.cir`, phân tích mạch được mô tả trong file đó, và gửi một báo cáo văn bản đến đầu ra chuẩn của terminal máy tính (thường là màn hình, nơi bạn có thể thấy nó cuộn qua). Một đầu ra SPICE điển hình dài vài màn hình thông tin, nên bạn có thể muốn xem qua nó bằng một chút sửa đổi của lệnh:

```
spice < example.cir | more
```

Cách thay thế này ”pipe” đầu ra văn bản của SPICE đến tiện ích ”more”, tiện ích chỉ cho phép hiển thị một trang mỗi lần. Điều này có nghĩa (nói nôm na) là đầu ra văn bản của SPICE dừng lại sau một màn hình đầy (screen-full), và chờ cho đến khi người dùng nhấn một phím để hiển thị màn hình văn bản tiếp theo (screen-full). Nếu bạn chỉ đang thử file mạch ví dụ và muốn kiểm tra xem có lỗi nào không, đây là một cách tốt để làm.

```
spice < example.cir >  example.txt
```

Cách thay thế thứ hai này (ở trên) chuyển hướng đầu ra văn bản của SPICE đến một file khác, tên là `example.txt`, nơi nó có thể được xem hoặc in ra. Tùy chọn này ứng với bước cuối cùng trong chu trình phát triển đã liệt kê ở trên. Tác giả khuyên bạn chỉ dùng kỹ thuật ”chuyển hướng” sang file văn bản này sau khi đã chứng minh netlist mạch ví dụ của bạn chạy tốt, để bạn không mất thời gian mở trình soạn thảo văn bản chỉ để xem đầu ra trong các giai đoạn ”debug”.

Khi bạn đã có một đầu ra SPICE được lưu trong một file `.txt`, bạn có thể dùng một trình soạn thảo văn bản hoặc (tốt hơn nữa!) một trình xử lý văn bản để sửa đầu ra, xóa mọi banner và thông báo không cần thiết, thậm chí chỉ định các font khác để làm nổi bật các tiêu đề và/hoặc dữ liệu cho bản trình bày được chau chuốt hơn. Sau đó, tất nhiên, bạn có thể in đầu ra ra giấy nếu muốn. Vì đầu ra trực tiếp của SPICE là văn bản ASCII thuần, một file như vậy sẽ đọc được trên mọi máy tính dù có cài SPICE hay không. Ngoài ra, định dạng văn bản thuần bảo đảm rằng file sẽ rất nhỏ so với các file ảnh chụp màn hình (screen-shot) đồ họa do các trình mô phỏng ”point-and-click” tạo ra.

Định dạng file netlist mà SPICE yêu cầu khá đơn giản. Một file netlist chẳng qua là một file văn bản ASCII thuần chứa nhiều dòng văn bản, mỗi dòng mô tả hoặc một linh kiện của mạch, hoặc một lệnh SPICE đặc biệt. Cấu trúc mạch được xác định bằng cách gán số cho các điểm kết nối của từng linh kiện trong mỗi dòng, các kết nối giữa linh kiện được chỉ định bằng các số chung. Hãy xem ví dụ sơ đồ mạch sau và file SPICE tương ứng của nó. Hãy nhớ rằng sơ đồ mạch chỉ tồn tại để giúp con người dễ hiểu mô phỏng hơn. SPICE chỉ hiểu netlist:

![](images/p073_1.png)

```
Example netlist
v1 1 0 dc 15
r1 1 0 2.2k
r2 1 2 3.3k
r3 2 0 150
.end
```

Từng dòng của source file ở trên được giải thích như sau:

- `v1` biểu diễn pin (nguồn điện áp 1), cực dương đánh số 1, cực âm đánh số 0, với điện áp đầu ra DC 15 volt.
- `r1` biểu diễn điện trở R<sub>1</sub> trong sơ đồ, nối giữa các điểm 1 và 0, với giá trị 2.2 kΩ.
- `r2` biểu diễn điện trở R<sub>2</sub> trong sơ đồ, nối giữa các điểm 1 và 2, với giá trị 3.3 kΩ.
- `r3` biểu diễn điện trở R<sub>3</sub> trong sơ đồ, nối giữa các điểm 2 và 0, với giá trị 150 kΩ.

Các điểm chung về điện (hay ”nút”) trong một mô tả mạch SPICE dùng chung số, cũng giống như các dây nối các điểm chung trong một mạch lớn thường dùng chung nhãn dây.

Để mô phỏng mạch này, người dùng sẽ gõ sáu dòng văn bản đó vào một trình soạn thảo văn bản và lưu chúng thành một file với một tên riêng (chẳng hạn `example.cir`). Khi netlist đã được soạn và lưu vào file, người dùng xử lý file đó bằng một trong các câu lệnh command-line đã trình bày ở trên (`spice` < `example.cir`), và sẽ nhận được đầu ra văn bản này trên màn hình máy tính:

```
1*******10/10/99 ******** spice 2g.6 3/15/83 ********07:32:42*****
0example netlist
0****   input listing                 temperature =   27.000 deg c
v1 1 0 dc 15
r1 1 0 2.2k
r2 1 2 3.3k
r3 2 0 150
.end
*****10/10/99 *********  spice 2g.6  3/15/83 ******07:32:42******
0example netlist
0****   small signal bias solution     temperature =   27.000 deg c
node   voltage     node   voltage
(  1)   15.0000    (  2)    0.6522
voltage source currents
name       current
v1       -1.117E-02
total power dissipation   1.67E-01  watts
job concluded
0         total job time            0.02
1*******10/10/99 ********  spice 2g.6  3/15/83 ******07:32:42*****
0****   input listing                 temperature =   27.000 deg c
```

SPICE bắt đầu bằng việc in thời gian, ngày tháng và phiên bản được dùng ở đầu đầu ra. Sau đó nó liệt kê các tham số đầu vào (các dòng của source file), tiếp theo là phần hiển thị các số đo điện áp DC từ mỗi nút (số tham chiếu) xuống đất (luôn là số tham chiếu 0). Tiếp theo là danh sách các số đo dòng điện qua mỗi nguồn điện áp (trong trường hợp này chỉ có một, v1). Cuối cùng, tổng công suất tiêu tán và thời gian tính toán tính bằng giây được in ra.

Mọi giá trị đầu ra do SPICE cung cấp đều được hiển thị theo ký hiệu khoa học.

Danh sách đầu ra SPICE ở trên hơi dài dòng so với khẩu vị của hầu hết mọi người. Để trình bày bản cuối cùng, có thể nên cắt bỏ mọi văn bản không cần thiết và chỉ giữ lại những gì quan trọng. Đây là một mẫu của cùng đầu ra đó, được chuyển hướng sang một file văn bản (`spice` < `example.cir` > `example.txt`), rồi được cắt gọn một cách cân nhắc bằng trình soạn thảo văn bản để trình bày bản cuối và in ra:

```
example netlist
v1 1 0 dc 15
r1 1 0 2.2k
r2 1 2 3.3k
r3 2 0 150
.end

node    voltage    node     voltage
(  1)   15.0000    (  2)    0.6522

voltage source currents
name       current
v1       -1.117E-02

total power dissipation   1.67E-01  watts
```

Một trong những điều rất hay của SPICE là cả định dạng đầu vào lẫn đầu ra đều là văn bản thuần (plain-text), định dạng điện tử phổ biến nhất và dễ sửa (easy-to-edit) nhất hiện có. Thực tế, *bất kỳ* máy tính nào cũng có thể sửa và hiển thị định dạng này, kể cả khi bản thân chương trình SPICE không có trên máy tính đó. Nếu muốn, người dùng hoàn toàn có thể dùng các khả năng nâng cao của các chương trình xử lý văn bản để làm cho đầu ra trông đẹp hơn. Thậm chí có thể chèn chú thích giữa các dòng của đầu ra để người đọc dễ hiểu hơn.

## 7.4 Giao diện command-line

Nếu trước đây bạn đã dùng hệ điều hành DOS hoặc UNIX trong môi trường command-line shell, có thể bạn thắc mắc vì sao ta phải dùng ký hiệu ”<” giữa chữ ”spice” và tên file netlist cần thông dịch. Tại sao không nhập tên file làm đối số đầu tiên cho lệnh ”spice” như khi ta gọi trình soạn thảo văn bản? Câu trả lời là SPICE có tùy chọn chế độ *tương tác* (*interactive*), trong đó mỗi dòng của netlist có thể được thông dịch ngay khi nó được nhập qua Standard Input (stdin) của máy tính. Nếu bạn chỉ gõ ”spice” tại dấu nhắc và nhấn **[Enter]**, SPICE sẽ bắt đầu thông dịch bất cứ thứ gì bạn gõ vào (trực tiếp).

Với hầu hết các ứng dụng, sẽ tốt hơn nếu lưu công việc netlist vào một file riêng rồi để SPICE thông dịch file đó khi bạn sẵn sàng. Đây là cách tôi khuyến khích dùng SPICE, và vì vậy đây là cách nó được trình bày trong bài học này. Để dùng SPICE theo cách này trong môi trường command-line, ta cần dùng ký hiệu chuyển hướng ”<” để đưa nội dung file netlist của bạn vào Standard Input (stdin), để SPICE sau đó có thể xử lý.

## 7.5 Các linh kiện của mạch

Hãy nhớ rằng hướng dẫn này hoàn toàn không đầy đủ, và mọi mô tả về các phần tử trong ngôn ngữ SPICE ở đây đều được ghi ở dạng cô đọng. SPICE là một phần mềm rất mạnh với rất nhiều tùy chọn, và tôi chỉ ghi lại một vài trong số đó.

*Mọi* linh kiện trong một source file SPICE trước hết được nhận diện bằng chữ cái đầu tiên của dòng tương ứng. Các ký tự theo sau chữ cái nhận diện được dùng để phân biệt một linh kiện thuộc một loại nhất định với một linh kiện khác cùng loại (r1, r2, r3, rload, rpullup, v.v.), và không cần theo một quy ước đặt tên cụ thể nào, miễn là tổng số ký tự của cả chữ cái nhận diện linh kiện lẫn tên phân biệt không quá tám.

Ví dụ, giả sử bạn đang mô phỏng một mạch digital có các điện trở ”pullup” và ”pulldown”. Tên `rpullup` sẽ hợp lệ vì nó dài bảy ký tự. Tuy nhiên, tên `rpulldown` dài chín ký tự. Điều này có thể gây ra vấn đề khi SPICE thông dịch netlist.

Thực ra bạn vẫn có thể dùng tên linh kiện dài hơn tám ký tự tổng cộng mà không sao, nếu trong source file không có linh kiện nào khác có tên tương tự (similarly-named). SPICE chỉ để ý đến tám ký tự đầu tiên của trường đầu tiên trong mỗi dòng, nên `rpulldown` thực ra được thông dịch thành `rpulldow`, với chữ ”n” ở cuối bị bỏ qua. Do đó, bất kỳ điện trở nào khác có cùng tám ký tự đầu trong trường đầu tiên sẽ bị SPICE coi là cùng một điện trở, được định nghĩa hai lần, và điều này sẽ gây lỗi (ví dụ, `rpulldown1` và `rpulldown2` sẽ được thông dịch thành cùng một tên, `rpulldow`).

Cũng cần lưu ý rằng SPICE không phân biệt chữ hoa chữ thường, nên `r1` và `R1` được SPICE thông dịch là một.

SPICE cho phép dùng tiền tố hệ mét khi chỉ định giá trị linh kiện, đây là một tính năng rất tiện. Tuy nhiên, quy ước tiền tố mà SPICE dùng có phần khác với các ký hiệu hệ mét chuẩn, chủ yếu vì netlist bị giới hạn trong các ký tự ASCII chuẩn (loại trừ các chữ cái Hy Lạp như µ cho tiền tố ”micro”) và vì SPICE không phân biệt chữ hoa chữ thường (caseinsensitive), nên ”m” (ký hiệu chuẩn của ”milli”) và ”M” (ký hiệu chuẩn của ”Mega”) được thông dịch như nhau. Dưới đây là vài ví dụ về các tiền tố được dùng trong netlist SPICE:

`r1 1 0 2t` (Điện trở R<sub>1</sub>, 2t = 2 Tera-ohms = 2 TΩ)<br>`r2 1 0 4g` (Điện trở R<sub>2</sub>, 4g = 4 Giga-ohms = 4 GΩ)<br>`r3 1 0 47meg` (Điện trở R<sub>3</sub>, 47meg = 47 Mega-ohms = 47 MΩ)<br>`r4 1 0 3.3k` (Điện trở R<sub>4</sub>, 3.3k = 3.3 kilo-ohms = 3.3 kΩ)<br>`r5 1 0 55m` (Điện trở R<sub>5</sub>, 55m = 55 milli-ohms = 55 mΩ)<br>`r6 1 0 10u` (Điện trở R<sub>6</sub>, 10u = 10 micro-ohms 10 µΩ)<br>`r7 1 0 30n` (Điện trở R<sub>7</sub>, 30n = 30 nano-ohms = 30 nΩ)<br>`r8 1 0 5p` (Điện trở R<sub>8</sub>, 5p = 5 pico-ohms = 5 pΩ)<br>`r9 1 0 250f` (Điện trở R<sub>9</sub>, 250f = 250 femto-ohms = 250 fΩ)

Ký hiệu khoa học cũng được phép dùng khi chỉ định giá trị linh kiện. Ví dụ:

`r10 1 0 4.7e3` (Điện trở R<sub>10</sub>, 4.7e3 = 4.7 x 10<sup>3</sup> ohm = 4.7 kilo-ohms = 4.7 kΩ)<br>`r11 1 0 1e-12` (Điện trở R<sub>11</sub>, 1e-12 = 1 x 10<sup>−12</sup> ohm = 1 pico-ohm = 1 pΩ)

Đơn vị (ohm, volt, farad, henry, v.v.) được xác định tự động theo loại linh kiện được chỉ định. SPICE ”biết” rằng mọi ví dụ ở trên đều là ”ohm” vì chúng đều là điện trở (r1, r2, r3, . . . ). Nếu chúng là tụ điện, các giá trị sẽ được hiểu là ”farad,” nếu là cuộn cảm thì là ”henry,” v.v.

### 7.5.1 Linh kiện thụ động

**TỤ ĐIỆN (CAPACITORS)**

```
General form:  c[name] [node1] [node2] [value] ic=[initial voltage]
Example 1:     c1 12 33 10u
Example 2:     c1 12 33 10u ic=3.5
```

**Nhận xét:** Biến ”điều kiện ban đầu” (”initial condition”, `ic=`) là điện áp của tụ điện tính theo đơn vị *volt* tại lúc bắt đầu phân tích DC. Đây là một giá trị tùy chọn, với điện áp ban đầu được giả định bằng không nếu không chỉ định. Giá trị dòng điện ban đầu của tụ điện chỉ được SPICE thông dịch nếu tùy chọn phân tích `.tran` được gọi (với tùy chọn ”`uic`”).

**CUỘN CẢM (INDUCTORS)**

```
General form:  l[name] [node1] [node2] [value] ic=[initial current]
Example 1:     l1 12 33 133m
Example 2:     l1 12 33 133m ic=12.7m
```

**Nhận xét:** Biến ”điều kiện ban đầu” (”initial condition”, `ic=`) là dòng điện của cuộn cảm tính theo đơn vị *ampe* tại lúc bắt đầu phân tích DC. Đây là một giá trị tùy chọn, với dòng điện ban đầu được giả định bằng không nếu không chỉ định. Giá trị dòng điện ban đầu của cuộn cảm chỉ được SPICE thông dịch nếu tùy chọn phân tích .tran được gọi.

**GHÉP CUỘN CẢM (biến áp) (INDUCTOR COUPLING (transformers))**

```
General form:  k[name] l[name] l[name] [coupling factor]
Example 1:     k1 l1 l2 0.999
```

**Nhận xét:** SPICE chỉ cho phép giá trị hệ số ghép nằm giữa 0 và 1 (không tính hai đầu – non-inclusive), với 0 biểu diễn không có ghép và 1 biểu diễn ghép hoàn hảo. Thứ tự chỉ định các cuộn cảm được ghép (l1, l2 hay l2, l1) không quan trọng.

**ĐIỆN TRỞ (RESISTORS)**

```
General form:  r[name] [node1] [node2] [value]
Example:       rload 23 15 3.3k
```

**Nhận xét:** Phòng khi bạn thắc mắc, trong SPICE không có khai báo công suất tiêu tán định mức của điện trở. Mọi linh kiện đều được giả định là không thể phá hủy. Giá mà đời thực cũng dễ dãi như vậy!

### 7.5.2 Linh kiện tích cực

Mọi linh kiện bán dẫn đều phải có các đặc tính điện được mô tả trong một dòng bắt đầu bằng chữ ”`.model`”, dòng này cho SPICE biết chính xác linh kiện sẽ hoạt động thế nào. Tham số nào không được định nghĩa rõ ràng trong card `.model` sẽ nhận giá trị mặc định được lập trình sẵn trong SPICE. Tuy nhiên, card `.model` *bắt buộc* phải có, và ít nhất phải chỉ định tên model và loại linh kiện (d, npn, pnp, njf, pjf, nmos, hoặc pmos).

**DIODE (DIODES)**

```
General form:  d[name] [anode] [cathode] [model]
Example:       d1 1 2 mod1
```

**CÁC MODEL DIODE (DIODE MODELS):**

```
General form:  .model [modelname] d [parmtr1=x] [parmtr2=x] . . .
Example:       .model mod1 d
Example:       .model mod2 d vj=0.65 rs=1.3
```

¡hypertarget¿diodeparameter¡/hypertarget¿<br>*Định nghĩa tham số:*<br>`is` = dòng điện bão hòa tính bằng ampe<br>`rs` = điện trở tiếp giáp tính bằng ohm<br>`n` = hệ số phát xạ (không thứ nguyên)<br>`tt` = thời gian chuyển tiếp tính bằng giây<br>`cjo` = điện dung tiếp giáp khi phân cực không (zero-bias), tính bằng farad<br>`vj` = điện thế tiếp giáp tính bằng volt<br>`m` = hệ số phân bậc (không thứ nguyên)<br>`eg` = năng lượng kích hoạt tính bằng electron-volts<br>`xti` = số mũ nhiệt độ của dòng điện bão hòa (saturation-current) (không thứ nguyên)<br>`kf` = hệ số nhiễu nhấp nháy (flicker noise) (không thứ nguyên)<br>`af` = số mũ nhiễu nhấp nháy (không thứ nguyên)<br>`fc` = hệ số điện dung miền nghèo khi phân cực thuận (forward-bias) (không thứ nguyên)<br>`bv` = điện áp đánh thủng ngược tính bằng volt<br>`ibv` = dòng điện tại điện áp đánh thủng tính bằng ampe

**Nhận xét:** Tên model *bắt buộc* phải bắt đầu bằng một chữ cái, không phải một chữ số. Ví dụ, nếu bạn định chỉ định một model cho diode chỉnh lưu 1N4003, bạn không thể dùng ”1n4003” làm tên model. Một lựa chọn thay thế có thể là ”m1n4003”.

**TRANSISTOR, lưỡng cực tiếp giáp – BJT (TRANSISTORS, bipolar junction – BJT)**

```
General form:  q[name] [collector] [base] [emitter] [model]
Example:       q1 2 3 0 mod1
```

**CÁC MODEL TRANSISTOR BJT (BJT TRANSISTOR MODELS):**

```
General form:  .model [modelname] [npn or pnp] [parmtr1=x] . . .
Example:       .model mod1 pnp
Example:       .model mod2 npn bf=75 is=1e-14
```

Các ví dụ model trình bày ở trên rất chung chung. Để mô hình hóa chính xác các transistor ngoài đời thực (real-life), cần nhiều tham số hơn. Hãy xem hai ví dụ này, cho các transistor phổ biến 2N2222 và 2N2907 (các ký tự ”`+`”) biểu diễn dấu nối dòng (line-continuation) trong SPICE, khi bạn muốn tách một dòng (card) thành hai hay nhiều dòng riêng trong trình soạn thảo văn bản:

```
Example:       .model m2n2222 npn is=19f bf=150 vaf=100 ikf=.18
+                     ise=50p ne=2.5 br=7.5 var=6.4 ikr=12m
+                     isc=8.7p nc=1.2 rb=50 re=0.4 rc=0.4 cje=26p
+                     tf=0.5n cjc=11p tr=7n xtb=1.5 kf=0.032f af=1

Example:       .model m2n2907 pnp is=1.1p bf=200 nf=1.2 vaf=50
+                     ikf=0.1 ise=13p ne=1.9 br=6 rc=0.6 cje=23p
+                     vje=0.85 mje=1.25 tf=0.5n cjc=19p vjc=0.5
+                     mjc=0.2 tr=34n xtb=1.5
```

*Định nghĩa tham số:*<br>`is` = dòng điện bão hòa truyền dẫn tính bằng ampe<br>`bf` = Beta thuận cực đại lý tưởng (không thứ nguyên)<br>`nf` = hệ số phát xạ dòng điện thuận (không thứ nguyên)<br>`vaf` = điện áp Early thuận tính bằng volt<br>`ikf` = điểm gãy của sự suy giảm Beta thuận ở dòng điện cao (high-current), tính bằng ampe<br>`ise` = dòng điện bão hòa rò B-E tính bằng ampe<br>`ne` = hệ số phát xạ rò B-E (không thứ nguyên)<br>`br` = Beta ngược cực đại lý tưởng (không thứ nguyên)<br>`nr` = hệ số phát xạ dòng điện ngược (không thứ nguyên)<br>`bar` = điện áp Early ngược tính bằng volt<br>`ikr`ikr = điểm gãy của sự suy giảm Beta ngược ở dòng điện cao (high-current), tính bằng ampe<br>`isc`isc = dòng điện bão hòa rò B-C tính bằng ampe<br>`nc` = hệ số phát xạ rò B-C (không thứ nguyên)<br>`rb` = điện trở base khi phân cực không, tính bằng ohm<br>`irb` = dòng điện tại đó điện trở base bằng giá trị nửa chừng, tính bằng ampe<br>`rbm` = điện trở base cực tiểu ở dòng điện cao, tính bằng ohm<br>`re` = điện trở emitter tính bằng ohm<br>`rc` = điện trở collector tính bằng ohm<br>`cje` = điện dung miền nghèo B-E khi phân cực không (zero-bias), tính bằng farad<br>`vje` = điện thế nội (built-in) B-E tính bằng volt<br>`mje` = hệ số mũ tiếp giáp B-E (không thứ nguyên)<br>`tf` = thời gian chuyển tiếp thuận lý tưởng (giây)<br>`xtf` = hệ số phụ thuộc của thời gian chuyển tiếp vào phân cực (không thứ nguyên)<br>`vtf` = sự phụ thuộc của thời gian chuyển tiếp vào điện áp B-C, tính bằng volt<br>`itf` = ảnh hưởng của tham số dòng điện cao (high-current) lên thời gian chuyển tiếp, tính bằng ampe<br>`ptf` = pha dư tại f=1/(transit time)(2)(pi) Hz, tính bằng độ<br>`cjc` = điện dung miền nghèo B-C khi phân cực không (zero-bias), tính bằng farad<br>`vjc` = điện thế nội (built-in) B-C tính bằng volt<br>`mjc` = hệ số mũ tiếp giáp B-C (không thứ nguyên)<br>`xjcj` = tỉ lệ điện dung miền nghèo B-C nối vào nút base (không thứ nguyên)<br>`tr` = thời gian chuyển tiếp ngược lý tưởng tính bằng giây<br>`cjs` = điện dung collector-substrate khi phân cực không (zero-bias), tính bằng farad<br>`vjs` = điện thế nội (built-in) của tiếp giáp substrate tính bằng volt<br>`mjs` = hệ số mũ tiếp giáp substrate (không thứ nguyên)<br>`xtb` = số mũ nhiệt độ của Beta thuận/ngược<br>`eg` = độ rộng vùng cấm cho ảnh hưởng của nhiệt độ lên dòng điện bão hòa truyền dẫn, tính bằng electron-volts<br>`xti` = số mũ nhiệt độ cho ảnh hưởng lên dòng điện bão hòa truyền dẫn (không thứ nguyên)<br>`kf` = hệ số nhiễu nhấp nháy (không thứ nguyên)<br>`af` = số mũ nhiễu nhấp nháy (không thứ nguyên)<br>`fc` = hệ số trong công thức điện dung miền nghèo khi phân cực thuận (forward-bias) (không thứ nguyên)

**Nhận xét:** Cũng như với diode, tên model đặt cho một loại transistor cụ thể *bắt buộc* phải bắt đầu bằng một chữ cái, không phải một chữ số. Đó là lý do các ví dụ ở trên cho các loại BJT 2N2222 và 2N2907 lần lượt được đặt tên là ”m2n2222” và ”q2n2907” *(ghi chú: đúng là m2n2907)*.

Như bạn thấy, SPICE cho phép chỉ định rất chi tiết các đặc tính của transistor. Nhiều đặc tính được liệt kê ở trên vượt xa phạm vi và mối quan tâm của sinh viên điện tử mới bắt đầu, và thậm chí không hữu ích nếu không biết các phương trình SPICE dùng để mô hình hóa transistor BJT. Những ai muốn tìm hiểu thêm về mô hình hóa transistor trong SPICE có thể tham khảo các sách khác, chẳng hạn *The Spice Book* của Andrei Vladimirescu (ISBN 0-471-60926-9).

**JFET, transistor hiệu ứng trường tiếp giáp (junction field-effect transistor)**

```
General form:  j[name] [drain] [gate] [source] [model]
Example:       j1 2 3 0 mod1
```

**CÁC MODEL TRANSISTOR JFET (JFET TRANSISTOR MODELS):**

```
General form:     .model [modelname] [njf or pjf] [parmtr1=x] . . .
Example:          .model mod1 pjf
Example:          .model mod2 njf lambda=1e-5 pb=0.75
```

*Định nghĩa tham số:*<br>`vto` = điện áp ngưỡng tính bằng volt<br>`beta` = tham số độ dẫn truyền tính bằng amps/volts<sup>2</sup><br>`lambda` = tham số điều biến độ dài kênh theo đơn vị 1/volt<br>`rd` = điện trở drain tính bằng ohm<br>`rs` = điện trở source tính bằng ohm<br>`cgs` = điện dung tiếp giáp G-S khi phân cực không (zero-bias), tính bằng farad<br>`cgd` = điện dung tiếp giáp G-D khi phân cực không (zero-bias), tính bằng farad<br>`pb` = điện thế tiếp giáp gate tính bằng volt<br>`is` = dòng điện bão hòa tiếp giáp gate tính bằng ampe<br>`kf` = hệ số nhiễu nhấp nháy (không thứ nguyên)<br>`af` = số mũ nhiễu nhấp nháy (không thứ nguyên)<br>`fc` = hệ số điện dung miền nghèo khi phân cực thuận (forward-bias) (không thứ nguyên)

**MOSFET, transistor**

```
General form:  m[name] [drain] [gate] [source] [substrate] [model]
Example:       m1 2 3 0 0 mod1
```

**CÁC MODEL TRANSISTOR MOSFET (MOSFET TRANSISTOR MODELS):**

```
General form:  .model [modelname] [nmos or pmos] [parmtr1=x] . . .
Example:       .model mod1 pmos
Example:       .model mod2 nmos level=2 phi=0.65 rd=1.5
Example:       .model mod3 nmos vto=-1   (depletion)
Example:       .model mod4 nmos vto=1    (enhancement)
Example:       .model mod5 pmos vto=1    (depletion)
Example:       .model mod6 pmos vto=-1   (enhancement)
```

**Nhận xét:** Để phân biệt giữa transistor chế độ tăng cường (enhancement mode) và transistor depletion-mode (còn gọi là chế độ depletion-enhancement), tham số model ”`vto`” (điện áp ngưỡng khi phân cực không (zero-bias)) phải được chỉ định. Giá trị mặc định của nó là không, nhưng một giá trị dương (ví dụ +1 volt) trên một transistor P-channel hoặc một giá trị âm (-1 volt) trên một transistor N-channel sẽ chỉ định transistor đó là một linh kiện *chế độ depletion* (còn gọi là *chế độ depletion-enhancement*). Ngược lại, một giá trị âm trên một transistor P-channel hoặc một giá trị dương trên một transistor N-channel sẽ chỉ định transistor đó là một linh kiện *chế độ tăng cường* (*enhancement mode*).

Hãy nhớ rằng transistor chế độ tăng cường là linh kiện thường tắt (normally-off), và phải được bật lên bằng cách đặt điện áp gate. Các transistor Depletion-mode thường ở trạng thái ”bật,” nhưng có thể bị ”thắt” (”pinched off”) cũng như được tăng cường lên mức dòng điện drain lớn hơn nhờ điện áp gate đặt vào, do đó có tên gọi khác là MOSFET ”depletion-enhancement”. Tham số ”`vto`” chỉ định điện áp gate ngưỡng để MOSFET dẫn.

### 7.5.3 Nguồn

**NGUỒN ĐIỆN ÁP SIN AC (khi dùng card .ac để chỉ định tần số) (AC SINEWAVE VOLTAGE SOURCES):**

```
General form:  v[name] [+node] [-node] ac [voltage] [phase] sin
Example 1:     v1 1 0 ac 12 sin
Example 2:     v1 1 0 ac 12 240 sin   (12 V ∠ 240°)
```

**Nhận xét:** Cách chỉ định nguồn điện áp AC này hiệu quả nếu bạn dùng nhiều nguồn có góc pha khác nhau, nhưng tất cả cùng tần số. Nếu bạn cần chỉ định các nguồn có tần số khác nhau trong cùng một mạch, bạn phải dùng cách tiếp theo!

**NGUỒN ĐIỆN ÁP SIN AC (khi KHÔNG dùng card .ac để chỉ định tần số):**

```
General form:  v[name] [+node] [-node] sin([offset] [voltage]
+               [freq] [delay] [damping factor])
Example 1:     v1 1 0 sin(0 12 60 0 0)
```

*Định nghĩa tham số:*<br>`offset` = điện áp phân cực DC, làm dịch dạng sóng AC đi một điện áp xác định.<br>`voltage` = giá trị điện áp AC đỉnh của dạng sóng.<br>`freq` = tần số tính bằng Hertz.<br>`delay` = thời gian trễ, hay độ lệch pha của dạng sóng, tính bằng giây.<br>`damping factor` = một hệ số dùng để tạo các dạng sóng có biên độ suy giảm dần.

**Nhận xét:** Cách chỉ định nguồn điện áp AC này hiệu quả nếu bạn dùng nhiều nguồn có tần số khác nhau. Tuy nhiên, việc biểu diễn độ lệch pha thì khá rắc rối, đòi hỏi phải dùng hệ số *delay*.

**NGUỒN ĐIỆN ÁP DC (khi dùng card .dc để chỉ định điện áp):**

```
General form:  v[name] [+node] [-node] dc
Example 1:     v1 1 0 dc
```

**Nhận xét:** Nếu bạn muốn SPICE xuất các điện áp *không* tham chiếu theo nút 0, bạn phải dùng tùy chọn phân tích `.dc`, và để dùng tùy chọn này bạn phải chỉ định ít nhất một nguồn DC theo cách này.

**NGUỒN ĐIỆN ÁP DC (khi KHÔNG dùng card .dc để chỉ định điện áp):**

```
General form:  v[name] [+node] [-node] dc [voltage]
Example 1:     v1 1 0 dc 12
```

**Nhận xét:** Không có gì đáng chú ý ở đây!

**NGUỒN ĐIỆN ÁP XUNG (PULSE VOLTAGE SOURCES)**

```
General form:  v[name] [+node] [-node] pulse ([i] [p] [td] [tr]
+              [tf] [pw] [pd])
```

*Định nghĩa tham số:*<br>`i` = giá trị ban đầu<br>`p` = giá trị xung<br>`td` = thời gian trễ (mọi tham số thời gian tính bằng giây)<br>`tr` = thời gian lên<br>`tf` = thời gian xuống<br>`pw` = độ rộng xung<br>`pd` = chu kỳ

```
Example 1:     v1 1 0 pulse (-3 3 0 0 0 10m 20m)
```

**Nhận xét:** Example 1 là một sóng vuông hoàn hảo dao động giữa -3 và +3 volt, với thời gian lên và xuống bằng không, chu kỳ 20 mili giây và chu kỳ làm việc 50 phần trăm (+3 volt trong 10 ms, rồi -3 volt trong 10 ms).

**NGUỒN DÒNG ĐIỆN SIN AC (khi dùng card .ac để chỉ định tần số):**

```
General form:  i[name] [+node] [-node] ac [current] [phase] sin
Example 1:     i1 1 0 ac 3 sin        (3 amps)
Example 2:     i1 1 0 ac 1m 240 sin   (1 mA ∠ 240°)
```

**Nhận xét:** Các nhận xét như với nguồn điện áp AC cũng áp dụng ở đây (và ở ví dụ tiếp theo).

**NGUỒN DÒNG ĐIỆN SIN AC (khi KHÔNG dùng card .ac để chỉ định tần số):**

```
General form:  i[name] [+node] [-node] sin([offset]
+              [current] [freq] 0 0)
Example 1:     i1 1 0 sin(0 1.5 60 0 0)
```

**NGUỒN DÒNG ĐIỆN DC (khi dùng card .dc để chỉ định dòng điện):**

```
General form:  i[name] [+node] [-node] dc
Example 1:     i1 1 0 dc
```

**NGUỒN DÒNG ĐIỆN DC (khi KHÔNG dùng card .dc để chỉ định dòng điện):**

```
General form:  i[name] [+node] [-node] dc [current]
Example 1:     i1 1 0 dc 12
```

**Nhận xét:** Mặc dù mọi sách đều nói rằng nút đầu tiên được cho của nguồn dòng điện DC là nút dương, thực tế tôi lại không thấy vậy. Trên thực tế, một nguồn dòng điện DC trong SPICE đẩy dòng điện theo cùng chiều như một nguồn điện áp (pin) khi nút *âm* của nó được chỉ định trước.

**NGUỒN DÒNG ĐIỆN XUNG (PULSE CURRENT SOURCES)**

```
General form:  i[name] [+node] [-node] pulse ([i] [p] [td] [tr]
+              [tf] [pw] [pd])
```

*Định nghĩa tham số:*<br>`i` = giá trị ban đầu<br>`p` = giá trị xung<br>`td` = thời gian trễ<br>`tr` = thời gian lên<br>`tf` = thời gian xuống<br>`pw` = độ rộng xung<br>`pd` = chu kỳ

```
Example 1:     i1 1 0 pulse (-3m 3m 0 0 0 17m 34m)
```

**Nhận xét:** Example 1 là một sóng vuông hoàn hảo dao động giữa -3 mA và +3 mA, với thời gian lên và xuống bằng không, chu kỳ 34 mili giây và chu kỳ làm việc 50 phần trăm (+3 mA trong 17 ms, rồi -3 mA trong 17 ms).

**NGUỒN ĐIỆN ÁP (phụ thuộc) (VOLTAGE SOURCES (dependent)):**

```
General form:  e[name] [out+node] [out-node] [in+node] [in-node]
+               [gain]
Example 1:     e1 2 0 1 2 999k
```

**Nhận xét:** Nguồn điện áp phụ thuộc rất tốt để mô phỏng bộ khuếch đại thuật toán (operational amplifier). Example 1 cho thấy một nguồn như vậy được cấu hình thế nào để dùng làm bộ theo điện áp (voltage follower), với đầu vào đảo nối với đầu ra (nút 2) để tạo hồi tiếp âm, và đầu vào không đảo đi vào ở nút 1. Hệ số khuếch đại được đặt ở một giá trị cao tùy ý là 999,000. Tuy nhiên, cần lưu ý một điều: SPICE không coi đầu vào của một nguồn phụ thuộc là một tải, nên một nguồn điện áp chỉ nối vào đầu vào của một nguồn điện áp phụ thuộc sẽ bị hiểu là ”hở mạch.” Xem các ví dụ mạch op-amp để biết thêm chi tiết.

**NGUỒN DÒNG ĐIỆN (phụ thuộc) (CURRENT SOURCES (dependent)):**

## 7.6 Các tùy chọn phân tích

**PHÂN TÍCH AC (AC ANALYSIS):**

```
General form:  .ac [curve] [points] [start] [final]
Example 1:     .ac lin 1 1000 1000
```

**Nhận xét:** Trường [curve] có thể là ”lin” (tuyến tính), ”dec” (decade), hoặc ”oct” (octave), chỉ định tính (phi) tuyến của việc quét tần số. ¡points¿ chỉ định số điểm trong dải quét tần số mà tại đó thực hiện phân tích (với quét decade là số điểm trên mỗi decade; với octave là số điểm trên mỗi octave). Các trường [start] và [final] lần lượt chỉ định tần số bắt đầu và kết thúc của việc quét. Một lưu ý cuối: giá trị ”start” không được bằng không!

**PHÂN TÍCH DC (DC ANALYSIS):**

```
General form:     .dc [source] [start] [final] [increment]
Example 1:        .dc vin 1.5 15 0.5
```

**Nhận xét:** Card .dc là cần thiết nếu bạn muốn in hoặc vẽ bất kỳ điện áp nào giữa hai nút khác không. Nếu không, phân tích ”tín hiệu nhỏ” (”small-signal”) mặc định chỉ in ra điện áp giữa mỗi nút khác không và nút không.

**PHÂN TÍCH QUÁ ĐỘ (TRANSIENT ANALYSIS):**

```
General form:  .tran [increment] [stop time] [start time]
+                    [comp interval]
Example 1:     .tran 1m 50m uic
Example 2:     .tran .5m 32m 0 .01m
```

**Nhận xét:** Example 1 có bước thời gian 1 mili giây và thời điểm dừng 50 mili giây (khi chỉ chỉ định hai tham số, chúng lần lượt là *bước thời gian* và *thời điểm dừng*). Example 2 có bước thời gian 0.5 mili giây, thời điểm dừng 32 mili giây, thời điểm bắt đầu 0 mili giây (không trễ khi bắt đầu) và khoảng tính toán 0.01 mili giây.

Giá trị mặc định của thời điểm bắt đầu là không. Phân tích quá độ *luôn luôn* bắt đầu tại thời điểm không, nhưng việc lưu dữ liệu chỉ diễn ra giữa thời điểm bắt đầu và thời điểm dừng. Khoảng xuất dữ liệu là bước thời gian, hoặc (thời điểm dừng - thời điểm bắt đầu)/50, tùy giá trị nào nhỏ nhất. Tuy nhiên, biến khoảng tính toán có thể được dùng để ép một khoảng tính toán nhỏ hơn cả hai. Với tổng số khoảng lớn, biến `itl5` trong card `.options` có thể được đặt lên một số cao hơn. Tùy chọn ”`uic`” bảo SPICE ”dùng các điều kiện ban đầu” (”use initial conditions”).

**XUẤT ĐỒ THỊ (PLOT OUTPUT):**

```
General form:  .plot [type] [output1] [output2] . . . [output n]
Example 1:     .plot dc v(1,2) i(v2)
Example 2:     .plot ac v(3,4) vp(3,4) i(v1) ip(v1)
Example 3:     .plot tran v(4,5) i(v2)
```

**Nhận xét:** SPICE không xử lý được quá tám yêu cầu điểm dữ liệu trên một card `.plot` hoặc `.print`. Nếu cần hơn tám điểm dữ liệu, hãy dùng nhiều card!

Ngoài ra, đây là một lưu ý quan trọng khi dùng SPICE phiên bản 3: nếu bạn đang thực hiện phân tích AC và yêu cầu SPICE vẽ một điện áp AC như trong example #2, lệnh `v(3,4)` sẽ chỉ xuất thành phần *thực* của một số phức dạng đại số (rectangular-form)! SPICE phiên bản 2 xuất độ lớn *cực* của một số phức: một đại lượng có ý nghĩa hơn nhiều nếu chỉ yêu cầu một đại lượng duy nhất. Để buộc SPICE3 cho bạn độ lớn cực, bạn sẽ phải viết lại (re-write) đối số của `.print` hoặc `.plot` như sau: `vm(3,4)`.

**XUẤT BẢN IN (PRINT OUTPUT):**

```
General form:  .print [type] [output1] [output2] . . . [output n]
Example 1:     .print dc v(1,2) i(v2)
Example 2:     .print ac v(2,4) i(vinput) vp(2,3)
Example 3:     .print tran v(4,5) i(v2)
```

**Nhận xét:** SPICE không xử lý được quá tám yêu cầu điểm dữ liệu trên một card `.plot` hoặc `.print`. Nếu cần hơn tám điểm dữ liệu, hãy dùng nhiều card!

**PHÂN TÍCH FOURIER (FOURIER ANALYSIS):**

```
General form:  .four [freq] [output1] [output2] . . . [output n]
Example 1:     .four 60 v(1,2)
```

**Nhận xét:** Card `.four` dựa vào việc có card `.tran` ở đâu đó trong deck, với các khoảng thời gian thích hợp để phân tích đủ số chu kỳ. Ngoài ra, SPICE có thể bị ”crash” nếu không thực hiện một phân tích `.plot` cùng với phân tích `.four`, kể cả khi mọi tham số `.tran` đều đúng về mặt kỹ thuật. Cuối cùng, tùy chọn phân tích `.four` chỉ hoạt động khi tần số của nguồn AC được chỉ định trong dòng card của nguồn đó, và *không* phải trong một dòng tùy chọn phân tích `.ac`.

Việc đưa một biến khoảng tính toán vào card `.tran` giúp phân tích chính xác hơn. Phân tích Fourier của điện áp hoặc dòng điện được chỉ định được thực hiện đến hài bậc 9, với giá trị [freq] là tần số cơ bản, hay tần số bắt đầu của phổ phân tích.

**LINH TINH (MISCELLANEOUS):**

```
General form:  .options [option1] [option2]
Example 1:     .options limpts=500
Example 2:     .options itl5=0
Example 3:     .options method=gear
Example 4:     .options list
Example 5:     .options nopage
Example 6:     .options numdgt=6
```

**Nhận xét:** Có rất nhiều tùy chọn có thể chỉ định bằng card này. Có lẽ tùy chọn mà người mới dùng SPICE cần nhất là thiết lập ”`limpts`”. Khi chạy một mô phỏng cần in hoặc vẽ hơn 201 điểm, giới hạn điểm tính toán này phải được tăng lên, nếu không SPICE sẽ dừng phân tích. Ví dụ ở trên (`limpts=500`) bảo SPICE cấp phát đủ bộ nhớ để xử lý ít nhất 500 điểm tính toán trong bất kỳ loại phân tích nào được chỉ định (DC, AC, hoặc quá độ).

Trong example 2, ta thấy một biến *lặp* (`itl5`) được đặt giá trị 0. Thực ra có sáu biến lặp khác nhau mà người dùng có thể điều chỉnh. Chúng kiểm soát giới hạn chu trình lặp khi giải các phương trình phi tuyến. Biến `itl5` đặt số lần lặp tối đa cho một phân tích quá độ. Tương tự biến `limpts`, `itl5` thường cần được đặt khi một khoảng tính toán nhỏ đã được chỉ định trên card `.tran`. Đặt `itl5` bằng 0 sẽ tắt hoàn toàn giới hạn, cho phép máy tính dùng vô hạn chu trình lặp (thời gian vô hạn) để tính toán phân tích. *Cảnh báo: điều này có thể dẫn đến thời gian mô phỏng dài!*

Example 3 với ”`method=gear`” đặt phương pháp tích phân số được SPICE dùng. Mặc định là ”trapezoid” (hình thang) chứ không phải ”gear,” trong đó trapezoid là một phép xấp xỉ hình học đơn giản của diện tích dưới đường cong, có được bằng cách cắt đường cong thành các hình thang để xấp xỉ hình dạng. Phương pháp ”gear” dựa trên các phương trình đa thức bậc hai (second-order) trở lên và được đặt theo tên C.W. Gear (*Numerical Integration of Stiff Ordinary Equations*, Report 221, Department of Computer Science, University of Illinois, Urbana). Phương pháp tích phân Gear đòi hỏi máy tính nhiều hơn (”tốn kém” về tính toán) và đôi khi sẽ cho kết quả hơi khác so với phương pháp hình thang.

Tùy chọn ”`list`” trong example 4 cho một bản tóm tắt chi tiết về mọi linh kiện của mạch và giá trị tương ứng của chúng trong đầu ra cuối cùng.

Theo mặc định, SPICE sẽ chèn các mã điều khiển ngắt trang (page-break) ASCII vào đầu ra để tách các phần khác nhau của phân tích. Chỉ định tùy chọn ”`nopage`” (example 5) sẽ ngăn việc phân trang như vậy.

Tùy chọn ”`numdgt`” trong example 6 chỉ định số chữ số có nghĩa được xuất ra khi dùng một trong các tùy chọn xuất dữ liệu ”`.print`”. SPICE mặc định độ chính xác 4 chữ số có nghĩa.

**ĐIỀU KHIỂN ĐỘ RỘNG (WIDTH CONTROL):**

```
General form:  .width in=[columns] out=[columns]
Example 1:     .width out=80
```

**Nhận xét:** Card `.width` có thể dùng để điều khiển độ rộng các dòng văn bản đầu ra khi phân tích. Điều này đặc biệt tiện khi vẽ đồ thị bằng card `.plot`. Giá trị mặc định là 120, có thể gây vấn đề trên các màn hình terminal 80 ký tự (80-character) nếu không được đặt thành 80 bằng lệnh này.

## 7.7 Những điểm kỳ quặc (Quirks)

*”Rác vào, rác ra.”* **Khuyết danh**

SPICE là một phần mềm rất đáng tin cậy, nhưng nó có những điểm kỳ quặc nho nhỏ cần thời gian để làm quen. ”Kỳ quặc” (”quirk”) ở đây tôi muốn nói đến một đòi hỏi đặt ra cho người dùng, phải viết source file theo một cách nhất định để nó chạy mà không báo lỗi. Tôi *không* có ý nói đến bất kỳ khiếm khuyết nào của SPICE gây ra kết quả sai hoặc gây hiểu nhầm: cái đó nên gọi đúng hơn là ”bug.” Nói đến bug, SPICE cũng có vài cái.

Một số (hoặc tất cả) những điểm kỳ quặc này có thể chỉ có ở SPICE phiên bản 2g6, phiên bản duy nhất mà tôi đã dùng nhiều. Chúng có thể đã được sửa ở các phiên bản sau.

### 7.7.1 Một khởi đầu tốt

SPICE đòi hỏi source file phải bắt đầu bằng một thứ gì đó khác với ”card” đầu tiên trong ”deck” mô tả mạch. Ký tự đầu tiên này trong source file có thể là một ký tự xuống dòng, một dòng tiêu đề, hoặc một chú thích: chỉ cần phải có *thứ gì đó* ở đó trước dòng chỉ định linh kiện (component-specifying) đầu tiên của file. Nếu không, SPICE sẽ từ chối thực hiện phân tích, khẳng định rằng có một lỗi nghiêm trọng (chẳng hạn kết nối nút không đúng) trong ”deck.”

### 7.7.2 Một kết thúc tốt

SPICE đòi hỏi dòng `.end` ở cuối source file không được kết thúc bằng ký tự xuống dòng (linefeed) hoặc ký tự về đầu dòng (carriage return). Nói cách khác, khi gõ xong ”`.end`” bạn không nên nhấn phím **[Enter]** trên bàn phím. Con trỏ trong trình soạn thảo văn bản nên dừng ngay bên phải chữ ”d” sau ”`.end`” và không đi xa hơn. Nếu không để ý điểm kỳ quặc này, bạn sẽ nhận được thông báo lỗi ”*missing .end card*” ở cuối đầu ra phân tích. Kết quả phân tích mạch thực tế không bị ảnh hưởng bởi lỗi này, nên tôi thường bỏ qua thông báo đó. Tuy nhiên, nếu bạn muốn nhận được một đầu ra ”hoàn hảo”, bạn phải để ý đến đặc điểm riêng này.

### 7.7.3 Phải có nút 0

Bạn được tự do rất nhiều trong việc đánh số các nút của mạch, nhưng bạn *bắt buộc* phải có một nút 0 ở đâu đó trong netlist thì SPICE mới chạy. Nút 0 là nút mặc định cho đất của mạch, và là điểm tham chiếu cho mọi điện áp được chỉ định tại các vị trí một nút.

Khi SPICE thực hiện phân tích DC đơn giản, đầu ra sẽ chứa danh sách điện áp tại mọi nút khác không (non-zero) trong mạch. Điểm tham chiếu (đất) cho mọi số đo điện áp này là nút 0. Ví dụ:

```
node    voltage    node     voltage
(  1)   15.0000    (  2)    0.6522
```

Trong phân tích này, có một điện áp DC 15 volt giữa nút 1 và đất (nút 0), và một điện áp DC 0.6522 volt giữa nút 2 và đất (nút 0). Trong cả hai trường hợp, cực tính điện áp là âm tại nút 0 so với nút kia (nói cách khác, cả nút 1 và nút 2 đều dương so với nút 0).

### 7.7.4 Tránh hở mạch

SPICE không xử lý được hở mạch dưới bất kỳ hình thức nào. Ví dụ, nếu netlist của bạn chỉ định một mạch có nguồn điện áp bị hở, SPICE sẽ từ chối thực hiện phân tích. Một ví dụ điển hình của loại lỗi này xảy ra khi ”nối” một nguồn điện áp vào đầu vào của một nguồn phụ thuộc điện áp (voltage-dependent) (dùng để mô phỏng một bộ khuếch đại thuật toán). SPICE cần thấy một đường dẫn hoàn chỉnh cho dòng điện, nên tôi thường nối một điện trở giá trị cao (high-value) (gọi nó là `rbogus`!) song song với nguồn điện áp để làm tải tối thiểu.

### 7.7.5 Tránh một số vòng linh kiện

SPICE không xử lý được một số vòng linh kiện liền mạch trong mạch, cụ thể là nguồn điện áp và cuộn cảm. Các vòng sau sẽ khiến SPICE hủy phân tích:

![](images/p087_1.png)

```
netlist
l1 2 4 10m
l2 2 4 50m
l3 2 4 25m
```

![](images/p087_2.png)

```
netlist
v1 1 0 dc 12
l1 1 0 150m
```

![](images/p088_1.png)

```
netlist
c1 5 6 33u
c2 6 7 47u
```

Lý do SPICE không xử lý được những tình huống này xuất phát từ cách nó thực hiện phân tích DC: coi mọi cuộn cảm là ngắn mạch và mọi tụ điện là hở mạch. Vì ngắn mạch (short-circuits, 0 Ω) và hở mạch (điện trở vô hạn) hoặc chứa hoặc sinh ra các giá trị vô hạn trong toán học, máy tính đơn giản là không xử lý được chúng, nên SPICE sẽ dừng phân tích nếu xảy ra bất kỳ tình huống nào trong số này.

Để làm cho các cấu hình linh kiện này được SPICE chấp nhận, bạn phải chèn các điện trở có giá trị phù hợp vào những vị trí phù hợp, loại bỏ các chỗ ngắn mạch (short-circuits) và hở mạch (open-circuits) tương ứng. Nếu cần một điện trở nối tiếp, hãy chọn giá trị điện trở rất thấp. Ngược lại, nếu cần một điện trở song song, hãy chọn giá trị điện trở rất cao. Ví dụ:

Để sửa vấn đề cuộn cảm song song, hãy chèn một điện trở giá trị rất thấp (low-value) nối tiếp với mỗi cuộn cảm gây lỗi.

![](images/p089_1.png)

```
original netlist
l1 2 4 10m
l2 2 4 50m
l3 2 4 25m
```

```
fixed netlist
rbogus1 2 3 1e-12
rbogus2 2 5 1e-12
l1 3 4 10m
l2 2 4 50m
l3 5 4 25m
```

Các điện trở có điện trở cực thấp (low-resistance) R<sub>bogus1</sub> và R<sub>bogus2</sub> (mỗi cái chỉ có điện trở 1 pico-ohm) ”phá vỡ” các kết nối song song trực tiếp vốn có giữa L<sub>1</sub>, L<sub>2</sub> và L<sub>3</sub>. Điều quan trọng là phải chọn điện trở rất thấp ở đây để hoạt động của mạch không bị ảnh hưởng đáng kể bởi ”bản sửa”.

Để sửa vòng nguồn điện áp / cuộn cảm, hãy chèn một điện trở giá trị rất thấp (low-value) nối tiếp với hai linh kiện đó.

![](images/p090_1.png)

```
original netlist
v1 1 0 dc 12
l1 1 0 150m
```

```
fixed netlist
v1 1 0 dc 12
l1 2 0 150m
rbogus 1 2 1e-12
```

Cũng như ví dụ trước với các cuộn cảm song song, điều quan trọng là điện trở hiệu chỉnh (R<sub>bogus</sub>) phải có điện trở rất thấp, để không ảnh hưởng đáng kể đến hoạt động của mạch.

Để sửa mạch tụ điện nối tiếp, một trong các tụ điện phải có một điện trở mắc song song (shunt) với nó. SPICE cần một đường dẫn dòng điện DC đến mỗi tụ điện để phân tích.

![](images/p091_1.png)

```
original netlist
c1 5 6 33u
c2 6 7 47u

fixed netlist
c1 5 6 33u
c2 6 7 47u
rbogus 6 7 9e12
```

Giá trị R<sub>bogus</sub> 9 Tera-ohms tạo một đường dẫn dòng điện DC đến C<sub>1</sub> (và vòng qua C<sub>2</sub>) mà không ảnh hưởng đáng kể đến hoạt động của mạch.

### 7.7.6 Đo dòng điện

Mặc dù việc in hoặc vẽ điện áp trong SPICE khá dễ, việc xuất giá trị dòng điện khó hơn một chút. Các phép đo điện áp được chỉ định bằng cách khai báo các nút mạch thích hợp. Ví dụ, nếu ta muốn biết điện áp trên một tụ điện có hai chân nối giữa nút 4 và nút 7, ta có thể viết câu lệnh `.print` của mình như sau:

![](images/p091_2.png)

```
c1 4 7 22u
.print ac v(4,7)
```

Tuy nhiên, nếu ta muốn SPICE đo *dòng điện* qua tụ điện đó, việc này không dễ như vậy. Dòng điện trong SPICE phải được chỉ định theo một nguồn điện áp, không phải theo một linh kiện tùy ý. Ví dụ:

![](images/p092_1.png)

```
c1 4 7 22u
vinput 6 4 ac 1 sin
.print ac i(vinput)
```

Card `.print` này bảo SPICE in dòng điện qua nguồn điện áp V<sub>input</sub>, mà tình cờ cũng chính là dòng điện qua tụ điện của ta giữa nút 4 và nút 7. Nhưng nếu trong mạch không có nguồn điện áp nào như vậy để làm tham chiếu cho phép đo dòng điện thì sao? Một giải pháp là chèn một điện trở shunt vào mạch và đo điện áp trên nó. Trong trường hợp này, tôi chọn giá trị điện trở shunt 1 Ω để tạo ra 1 volt cho mỗi ampe dòng điện qua C<sub>1</sub>:

![](images/p092_2.png)

```
c1 4 7 22u
rshunt 6 4 1
.print ac v(6,4)
```

Tuy nhiên, việc chèn vào mạch một điện trở thêm đủ lớn để tạo ra một sụt áp có ý nghĩa với dải dòng điện dự kiến có thể ảnh hưởng xấu đến mạch. Một giải pháp tốt hơn cho SPICE là như sau, dù ngoài đời thực không ai tìm đến một giải pháp đo dòng điện như vậy:

![](images/p092_3.png)

```
c1 4 7 22u
vbogus 6 4 dc 0
.print ac i(vbogus)
```

Việc chèn một nguồn điện áp DC ”bogus” (”giả”) bằng không volt hoàn toàn không ảnh hưởng đến hoạt động của mạch, nhưng lại tạo ra một chỗ tiện lợi để SPICE đo dòng điện. Thú vị là việc V<sub>bogus</sub> là một nguồn DC không quan trọng khi ta muốn đo dòng điện AC! Việc SPICE sẽ xuất ra một số đo dòng điện AC được quyết định bởi chỉ định ”`ac`” trong card `.print` chứ không bởi thứ gì khác.

Cũng cần lưu ý rằng cách SPICE gán cực tính cho các phép đo dòng điện hơi kỳ lạ. Hãy lấy mạch sau làm ví dụ:

![](images/p093_1.png)

```
example
v1 1 0
r1 1 2 5k
r2 2 0 5k
.dc v1 10 10 1
.print dc i(v1)
.end
```

Với điện áp tổng 10 volt và điện trở tổng 10 kΩ, bạn có thể nghĩ SPICE sẽ cho biết có 1 mA (1e-03) dòng điện qua nguồn điện áp V<sub>1</sub>, nhưng thực tế SPICE sẽ xuất ra giá trị *âm* 1 mA (-1e-03)! SPICE coi dòng điện đi ra từ đầu âm của một nguồn điện áp DC (chiều bình thường) là một giá trị dòng điện âm chứ không phải dương. Có những lúc tôi thêm một nguồn điện áp ”bogus” vào một mạch DC như thế này chỉ để khiến SPICE xuất ra một giá trị dòng điện *dương*:

![](images/p093_2.png)

```
example
v1 1 0
r1 1 2 5k
r2 2 3 5k
vbogus 3 0 dc 0
.dc v1 10 10 1
.print dc i(vbogus)
.end
```

Hãy để ý cách V<sub>bogus</sub> được đặt sao cho dòng điện của mạch sẽ đi vào cực dương của nó (nút 3) và đi ra cực âm của nó (nút 0). Hướng đặt này sẽ bảo đảm giá trị đầu ra dương cho dòng điện của mạch.

### 7.7.7 Phân tích Fourier

Khi thực hiện phân tích Fourier (miền tần số – frequency-domain) trên một dạng sóng, tôi thấy cần phải in hoặc vẽ dạng sóng đó bằng card `.print` hoặc `.plot` tương ứng. Nếu bạn không in hoặc vẽ nó, SPICE sẽ tạm dừng một lúc trong khi phân tích rồi hủy công việc sau khi xuất ra ”initial transient solution”.

Ngoài ra, khi phân tích một sóng vuông được tạo bởi hàm nguồn ”`pulse`”, bạn phải cho dạng sóng một thời gian lên và xuống hữu hạn nào đó, nếu không kết quả phân tích Fourier sẽ sai. Vì lý do nào đó, một sóng vuông hoàn hảo với thời gian lên/xuống bằng không lại tạo ra các hài *chẵn* ở mức đáng kể theo tùy chọn phân tích Fourier của SPICE, điều không đúng với sóng vuông thực.

## 7.8 Các mạch và netlist ví dụ

Các mạch sau đây là những netlist đã thử trước (pre-tested) cho SPICE 2g6, kèm theo mô tả ngắn khi cần. Bạn cứ thoải mái ”copy” và ”paste” bất kỳ netlist nào vào source file SPICE của riêng bạn để phân tích và/hoặc sửa đổi. Mục tiêu của tôi ở đây có hai: đưa ra các ví dụ thực tế về thiết kế netlist SPICE để giúp hiểu rõ hơn cú pháp netlist SPICE, và cho thấy netlist SPICE có thể đơn giản và gọn đến mức nào khi phân tích các mạch đơn giản.

Mọi danh sách đầu ra của các ví dụ này đều đã được ”cắt gọn” thông tin thừa, để trình bày đầu ra SPICE ngắn gọn nhất có thể. Tôi làm vậy chủ yếu để tiết kiệm chỗ trong tài liệu này. Đầu ra SPICE điển hình chứa rất nhiều tiêu đề và thông tin tóm tắt không nhất thiết liên quan đến công việc đang làm. Vì vậy đừng ngạc nhiên khi bạn tự chạy một mô phỏng và thấy đầu ra không trông *chính xác* như những gì tôi trình bày ở đây!

### 7.8.1 Mạng điện trở DC nhiều nguồn (Multiple-source), phần 1

![](images/p094_1.png)

Không có card `.dc` và card `.print` hoặc `.plot`, đầu ra của netlist này sẽ chỉ hiển thị điện áp tại các nút 1, 2 và 3 (tất nhiên là so với nút 0).

**Netlist:**

```
Multiple dc sources
v1 1 0 dc 24
v2 3 0 dc 15
r1 1 2 10k
r2 2 3 8.1k
r3 2 0 4.7k
.end
```

**Đầu ra:**

```
node    voltage    node     voltage   node    voltage
(  1)   24.0000    (  2)    9.7470    (  3)   15.0000

voltage source currents
name       current
v1       -1.425E-03
v2       -6.485E-04

total power dissipation   4.39E-02  watts
```

### 7.8.2 Mạng điện trở DC nhiều nguồn (Multiple-source), phần 2

![](images/p095_1.png)

Bằng cách thêm một card phân tích `.dc` và chỉ định nguồn V<sub>1</sub> từ 24 volt đến 24 volt trong 1 bước (nói cách khác, 24 volt cố định), ta có thể dùng phân tích card `.print` để in ra điện áp giữa hai điểm bất kỳ ta muốn. Kỳ lạ là khi tùy chọn phân tích `.dc` được gọi, các bản in điện áp mặc định của từng nút (so với đất) biến mất, nên rốt cuộc ta phải chỉ định rõ chúng trong card `.print` thì mới thấy được chúng.

**Netlist:**

```
Multiple dc sources
v1 1 0
v2 3 0 15
r1 1 2 10k
r2 2 3 8.1k
r3 2 0 4.7k
.dc v1 24 24 1
.print dc v(1) v(2) v(3) v(1,2) v(2,3)
.end
```

**Đầu ra:**

```
v1           v(1)        v(2)        v(3)        v(1,2)      v(2,3)
2.400E+01    2.400E+01   9.747E+00   1.500E+01   1.425E+01  -5.253E+00
```

### 7.8.3 Mạch hằng số thời gian (time-constant) RC

![](images/p096_1.png)

Để phân tích DC, các điều kiện ban đầu của mọi linh kiện phản kháng (C hoặc L) phải được chỉ định (điện áp cho tụ điện, dòng điện cho cuộn cảm). Điều này được cung cấp bởi trường dữ liệu cuối cùng của mỗi card tụ điện (`ic=0`). Để thực hiện một phân tích DC, tùy chọn phân tích `.tran` (”*transient*”) phải được chỉ định, với trường dữ liệu đầu tiên chỉ định bước thời gian tính bằng giây, trường thứ hai chỉ định tổng khoảng thời gian phân tích tính bằng giây, và ”`uic`” bảo nó ”dùng các điều kiện ban đầu” khi phân tích.

**Netlist:**

```
RC time delay circuit
v1 1 0 dc 10
c1 1 2 47u ic=0
c2 1 2 22u ic=0
r1 2 0 3.3k
.tran .05 1 uic
.print tran v(1,2)
.end
```

**Đầu ra:**

```
time          v(1,2)
0.000E+00     7.701E-06
5.000E-02     1.967E+00
1.000E-01     3.551E+00
1.500E-01     4.824E+00
2.000E-01     5.844E+00
2.500E-01     6.664E+00
3.000E-01     7.322E+00
3.500E-01     7.851E+00
4.000E-01     8.274E+00
4.500E-01     8.615E+00
5.000E-01     8.888E+00
5.500E-01     9.107E+00
6.000E-01     9.283E+00
6.500E-01     9.425E+00
7.000E-01     9.538E+00
7.500E-01     9.629E+00
8.000E-01     9.702E+00
8.500E-01     9.761E+00
9.000E-01     9.808E+00
9.500E-01     9.846E+00
1.000E+00     9.877E+00
```

### 7.8.4 Vẽ và phân tích một điện áp sin AC đơn giản

![](images/p097_1.png)

Bài tập này cho thấy cách thiết lập đúng để vẽ các giá trị tức thời của một nguồn điện áp sin (sine-wave) bằng hàm `.plot` (như một phân tích *quá độ*). Không có gì ngạc nhiên, phân tích Fourier trong deck này cũng đòi hỏi tùy chọn phân tích `.tran` (quá độ) được chỉ định trên một khoảng thời gian thích hợp. Khoảng thời gian trong deck cụ thể này cho phép một phân tích Fourier với độ chính xác khá kém. Phân tích quá độ được thực hiện qua càng nhiều chu kỳ của tần số cơ bản thì phân tích Fourier sẽ càng chính xác. Đây không phải là một điểm kỳ quặc của SPICE, mà là một nguyên lý cơ bản của dạng sóng.

**Netlist:**

```
v1 1 0 sin(0 15 60 0 0)
rload 1 0 10k
* change tran card to the following for better Fourier precision
* .tran 1m 30m .01m     and include .options card:
* .options itl5=30000
.tran 1m 30m
.plot tran v(1)
.four 60 v(1)
.end
```

**Đầu ra:**

```
time      v(1)     -2.000E+01  -1.000E+01    0.000E+00    1.000E+01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  0.000E+00 .         .             *             .       .
1.000E-03  5.487E+00 .         .             .       *     .       .
2.000E-03  1.025E+01 .         .             .             *       .
3.000E-03  1.350E+01 .         .             .             .    *  .
4.000E-03  1.488E+01 .         .             .             .      *.
5.000E-03  1.425E+01 .         .             .             .     * .
6.000E-03  1.150E+01 .         .             .             . *     .
7.000E-03  7.184E+00 .         .             .         *   .       .
8.000E-03  1.879E+00 .         .             .  *          .       .
9.000E-03 -3.714E+00 .         .        *    .             .       .
1.000E-02 -8.762E+00 .         . *           .             .       .
1.100E-02 -1.265E+01 .     *   .             .             .       .
1.200E-02 -1.466E+01 .  *      .             .             .       .
1.300E-02 -1.465E+01 .  *      .             .             .       .
1.400E-02 -1.265E+01 .     *   .             .             .       .
1.500E-02 -8.769E+00 .         . *           .             .       .
1.600E-02 -3.709E+00 .         .        *    .             .       .
1.700E-02  1.876E+00 .         .             .  *          .       .
1.800E-02  7.191E+00 .         .             .         *   .       .
1.900E-02  1.149E+01 .         .             .             . *     .
2.000E-02  1.425E+01 .         .             .             .     * .
2.100E-02  1.489E+01 .         .             .             .      *.
2.200E-02  1.349E+01 .         .             .             .    *  .
2.300E-02  1.026E+01 .         .             .             *       .
2.400E-02  5.491E+00 .         .             .       *     .       .
2.500E-02  1.553E-03 .         .             *             .       .
2.600E-02 -5.514E+00 .         .     *       .             .       .
2.700E-02 -1.022E+01 .         *             .             .       .
2.800E-02 -1.349E+01 .    *    .             .             .       .
2.900E-02 -1.495E+01 .  *      .             .             .       .
3.000E-02 -1.427E+01 .   *     .             .             .       .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

```
fourier components of transient response v(1)
dc component =  -1.885E-03
harmonic   frequency    fourier    normalized    phase     normalized
no            (hz)     component    component    (deg)    phase (deg)
1          6.000E+01   1.494E+01     1.000000   -71.998       0.000
2          1.200E+02   1.886E-02     0.001262   -50.162      21.836
3          1.800E+02   1.346E-03     0.000090   102.674     174.671
4          2.400E+02   1.799E-02     0.001204   -10.866      61.132
5          3.000E+02   3.604E-03     0.000241   160.923     232.921
6          3.600E+02   5.642E-03     0.000378  -176.247    -104.250
7          4.200E+02   2.095E-03     0.000140   122.661     194.658
8          4.800E+02   4.574E-03     0.000306  -143.754     -71.757
9          5.400E+02   4.896E-03     0.000328  -129.418     -57.420
total harmonic distortion =      0.186350  percent
```

### 7.8.5 Mạch điện trở-tụ điện (resistor-capacitor) AC đơn giản

![](images/p099_1.png)

Card `.ac` chỉ định các điểm phân tích ac từ 60Hz đến 60Hz, tại một điểm duy nhất. Tất nhiên, card này hữu ích hơn một chút cho phân tích nhiều tần số (multi-frequency), khi một dải tần số có thể được phân tích theo từng bước. Card `.print` xuất ra điện áp AC giữa nút 1 và nút 2, và điện áp AC giữa nút 2 và đất.

**Netlist:**

```
Demo of a simple AC circuit
v1 1 0 ac 12 sin
r1 1 2 30
c1 2 0 100u
.ac lin 1 60 60
.print ac v(1,2) v(2)
.end
```

**Đầu ra:**

```
freq          v(1,2)      v(2)
6.000E+01     8.990E+00   7.949E+00
```

### 7.8.6 Bộ lọc thông thấp (Low-pass)

![](images/p099_2.png)

Bộ lọc low-pass này chặn AC và cho DC đi qua đến điện trở R<sub>load</sub>. Là loại bộ lọc điển hình dùng để triệt độ gợn từ một mạch chỉnh lưu, nó thực ra có một tần số cộng hưởng, nên về mặt kỹ thuật nó là một bộ lọc band-pass. Tuy vậy, nó vẫn hoạt động tốt trong việc cho DC đi qua và chặn các hài tần số cao (high-frequency) sinh ra bởi quá trình chỉnh lưu AC-to-DC. Hiệu năng của nó được đo bằng một nguồn AC quét từ 500 Hz đến 15 kHz. Nếu muốn, card `.print` có thể được thay thế hoặc bổ sung bằng một card `.plot` để hiển thị điện áp AC tại nút 4 dưới dạng đồ thị.

**Netlist:**

```
Lowpass filter
v1 2 1 ac 24 sin
v2 1 0 dc 24
rload 4 0 1k
l1 2 3 100m
l2 3 4 250m
c1 3 0 100u
.ac lin 30 500 15k
.print ac v(4)
.plot ac v(4)
.end

freq          v(4)
5.000E+02     1.935E-01
1.000E+03     3.275E-02
1.500E+03     1.057E-02
2.000E+03     4.614E-03
2.500E+03     2.402E-03
3.000E+03     1.403E-03
3.500E+03     8.884E-04
4.000E+03     5.973E-04
4.500E+03     4.206E-04
5.000E+03     3.072E-04
5.500E+03     2.311E-04
6.000E+03     1.782E-04
6.500E+03     1.403E-04
7.000E+03     1.124E-04
7.500E+03     9.141E-05
8.000E+03     7.536E-05
8.500E+03     6.285E-05
9.000E+03     5.296E-05
9.500E+03     4.504E-05
1.000E+04     3.863E-05
1.050E+04     3.337E-05
1.100E+04     2.903E-05
1.150E+04     2.541E-05
1.200E+04     2.237E-05
1.250E+04     1.979E-05
1.300E+04     1.760E-05
1.350E+04     1.571E-05
1.400E+04     1.409E-05
1.450E+04     1.268E-05
1.500E+04     1.146E-05
```

```
freq       v(4)  1.000E-06     1.000E-04    1.000E-02    1.000E+00
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

5.000E+02  1.935E-01 .             .             .        *    .
1.000E+03  3.275E-02 .             .             .   *         .
1.500E+03  1.057E-02 .             .             *             .
2.000E+03  4.614E-03 .             .           * .             .
2.500E+03  2.402E-03 .             .         *   .             .
3.000E+03  1.403E-03 .             .       *     .             .
3.500E+03  8.884E-04 .             .      *      .             .
4.000E+03  5.973E-04 .             .    *        .             .
4.500E+03  4.206E-04 .             .   *         .             .
5.000E+03  3.072E-04 .             .  *          .             .
5.500E+03  2.311E-04 .             .  *          .             .
6.000E+03  1.782E-04 .             . *           .             .
6.500E+03  1.403E-04 .             .*            .             .
7.000E+03  1.124E-04 .             *             .             .
7.500E+03  9.141E-05 .             *             .             .
8.000E+03  7.536E-05 .            *.             .             .
8.500E+03  6.285E-05 .            *.             .             .
9.000E+03  5.296E-05 .           * .             .             .
9.500E+03  4.504E-05 .           * .             .             .
1.000E+04  3.863E-05 .          *  .             .             .
1.050E+04  3.337E-05 .          *  .             .             .
1.100E+04  2.903E-05 .         *   .             .             .
1.150E+04  2.541E-05 .         *   .             .             .
1.200E+04  2.237E-05 .        *    .             .             .
1.250E+04  1.979E-05 .        *    .             .             .
1.300E+04  1.760E-05 .        *    .             .             .
1.350E+04  1.571E-05 .       *     .             .             .
1.400E+04  1.409E-05 .       *     .             .             .
1.450E+04  1.268E-05 .       *     .             .             .
1.500E+04  1.146E-05 .      *      .             .             .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

### 7.8.7 Mạng AC nhiều nguồn (Multiple-source)

![](images/p102_1.png)

Một trong những đặc điểm riêng của SPICE là nó không xử lý được bất kỳ vòng nào trong mạch chỉ gồm toàn các nguồn điện áp và cuộn cảm mắc nối tiếp. Do đó, ”vòng” V<sub>1</sub>-L<sub>1</sub>-L<sub>2</sub>-V<sub>2</sub>-V<sub>1</sub> là không chấp nhận được. Để khắc phục, tôi phải chèn một điện trở có điện trở *thấp* vào đâu đó trong vòng đó để phá vỡ nó. Vì vậy, ta có R<sub>bogus</sub> giữa 3 và 4 (với điện trở 1 pico-ohm), và V<sub>2</sub> giữa 4 và 0. Mạch ở trên là thiết kế ban đầu, còn mạch ở dưới có R<sub>bogus</sub> được chèn vào để tránh lỗi SPICE.

![](images/p102_2.png)

**Netlist:**

```
Multiple ac source
v1 1 0 ac 55 0 sin
v2 4 0 ac 43 25 sin
l1 1 2 450m
c1 2 0 330u
l2 2 3 150m
rbogus 3 4 1e-12
.ac lin 1 30 30
.print ac v(2)
.end
```

**Đầu ra:**

```
freq          v(2)
3.000E+01     1.413E+02
```

### 7.8.8 Minh họa độ lệch pha AC

![](images/p103_1.png)

Dòng điện qua mỗi nhánh được chỉ thị bằng sụt áp trên mỗi điện trở shunt tương ứng (1 ampe = 1 volt qua 1 Ω), được xuất ra bởi các số hạng `v(1,2)` và `v(1,3)` của card `.print`. Pha của các dòng điện qua mỗi nhánh được chỉ thị bằng pha của sụt áp trên mỗi điện trở shunt tương ứng, được xuất ra bởi các số hạng `vp(1,2)` và `vp(1,3)` trong card `.print`.

**Netlist:**

```
phase shift
v1 1 0 ac 4 sin
rshunt1 1 2 1
rshunt2 1 3 1
l1 2 0 1
r1 3 0 6.3k
.ac lin 1 1000 1000
.print ac v(1,2) v(1,3) vp(1,2) vp(1,3)
.end
```

**Đầu ra:**

```
freq          v(1,2)      v(1,3)      vp(1,2)     vp(1,3)
1.000E+03     6.366E-04   6.349E-04  -9.000E+01   0.000E+00
```

### 7.8.9 Mạch biến áp

![](images/p104_1.png)

SPICE hiểu biến áp là một tập hợp các cuộn cảm ghép hỗ cảm với nhau. Vì vậy, để mô phỏng một biến áp trong SPICE, bạn phải chỉ định cuộn sơ cấp và cuộn thứ cấp là các cuộn cảm riêng, rồi bảo SPICE liên kết chúng với nhau bằng một card ”`k`” chỉ định hằng số ghép. Để mô phỏng biến áp lý tưởng, hằng số ghép sẽ bằng đơn vị (1). Tuy nhiên, SPICE không xử lý được giá trị này, nên ta dùng một giá trị như 0.999 làm hệ số ghép.

Lưu ý rằng *mọi* cặp cuộn dây phải được ghép bằng card `k` riêng của chúng thì mô phỏng mới hoạt động đúng. Với biến áp hai cuộn dây (two-winding), một card `k` là đủ. Với biến áp ba cuộn dây (three-winding), phải chỉ định ba card `k` (để liên kết L<sub>1</sub> với L<sub>2</sub>, L<sub>2</sub> với L<sub>3</sub>, và L<sub>1</sub> với L<sub>3</sub>).

Tỉ số điện cảm L<sub>1</sub>/L<sub>2</sub> bằng 100:1 cho tỉ số biến đổi điện áp hạ áp (step-down) 10:1. Với 120 volt đầu vào, ta sẽ thấy 12 volt ra ở cuộn L<sub>2</sub>. Tỉ số điện cảm L<sub>1</sub>/L<sub>3</sub> bằng 100:25 (4:1) cho tỉ số biến đổi điện áp hạ áp (step-down) 2:1, sẽ cho ta 60 volt ra ở cuộn L<sub>3</sub> với 120 volt đầu vào.

**Netlist:**

```
transformer
v1 1 0 ac 120 sin
rbogus0 1 6 1e-3
l1 6 0 100
l2 2 4 1
l3 3 5 25
k1 l1 l2 0.999
k2 l2 l3 0.999
k3 l1 l3 0.999
r1 2 4 1000
r2 3 5 1000
rbogus1 5 0 1e10
rbogus2 4 0 1e10
.ac lin 1 60 60
.print ac v(1,0) v(2,0) v(3,0)
.end
```

**Đầu ra:**

```
freq          v(1)        v(2)        v(3)
6.000E+01     1.200E+02   1.199E+01   5.993E+01
```

Trong ví dụ này, R<sub>bogus0</sub> là một điện trở giá trị rất thấp (low-value), dùng để phá vỡ vòng nguồn/cuộn cảm của V<sub>1</sub>/L<sub>1</sub>. R<sub>bogus1</sub> và R<sub>bogus2</sub> là các điện trở giá trị rất cao (high-value), cần thiết để tạo đường dẫn DC xuống đất trên mỗi mạch cách ly. Cũng lưu ý rằng một phía của mạch sơ cấp được nối đất trực tiếp. Nếu không có các tham chiếu đất này, SPICE sẽ báo lỗi!

### 7.8.10 Mạch chỉnh lưu cầu toàn sóng (Full-wave)

![](images/p105_1.png)

Diode, cũng như mọi linh kiện bán dẫn trong SPICE, phải được mô hình hóa để SPICE biết mọi chi tiết vụn vặt (nitty-gritty) về cách chúng phải hoạt động. May thay, SPICE có sẵn một vài model chung, và diode là cái cơ bản nhất. Hãy để ý card `.model` chỉ đơn giản chỉ định ”`d`” làm model diode chung cho `mod1`. Một lần nữa, vì ở đây ta vẽ dạng sóng, ta cần chỉ định mọi tham số của nguồn AC trong một card duy nhất và in/vẽ mọi giá trị bằng tùy chọn `.tran`.

**Netlist:**

```
fullwave bridge rectifier
v1 1 0 sin(0 15 60 0 0)
rload 1 0 10k
d1 1 2 mod1
d2 0 2 mod1
d3 3 1 mod1
d4 3 0 mod1
.model mod1 d
.tran .5m 25m
.plot tran v(1,0) v(2,3)
.end
```

**Đầu ra:**

```
legend:
*: v(1)
+: v(2,3)
time      v(1)
(*)--------- -2.000E+01  -1.000E+01   0.000E+00   1.000E+01  2.000E+01
(+)--------- -5.000E+00   0.000E+00   5.000E+00   1.000E+01  1.500E+01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  0.000E+00 .       +            *            .           .
5.000E-04  2.806E+00 .       .      +     .   *        .           .
1.000E-03  5.483E+00 .       .            +      *     .           .
1.500E-03  7.929E+00 .       .            .     +   *  .           .
2.000E-03  1.013E+01 .       .            .           +*           .
2.500E-03  1.198E+01 .       .            .            .  * +      .
3.000E-03  1.338E+01 .       .            .            .    *  +   .
3.500E-03  1.435E+01 .       .            .            .     *    +.
4.000E-03  1.476E+01 .       .            .            .      *    +
4.500E-03  1.470E+01 .       .            .            .      *    +
5.000E-03  1.406E+01 .       .            .            .     *   + .
5.500E-03  1.299E+01 .       .            .            .   *  +    .
6.000E-03  1.139E+01 .       .            .            . *+        .
6.500E-03  9.455E+00 .       .            .         + *.           .
7.000E-03  7.113E+00 .       .            .   +    *   .           .
7.500E-03  4.591E+00 .       .           +.    *       .           .
8.000E-03  1.841E+00 .       .   +        . *          .           .
8.500E-03 -9.177E-01 .       .  +        *.            .           .
9.000E-03 -3.689E+00 .       .        *+  .            .           .
9.500E-03 -6.380E+00 .       .    *       . +          .           .
1.000E-02 -8.784E+00 .       . *          .        +   .           .
1.050E-02 -1.075E+01 .      *.            .            .+          .
1.100E-02 -1.255E+01 .   *   .            .            .     +     .
1.150E-02 -1.372E+01 .  *    .            .            .        +  .
1.200E-02 -1.460E+01 . *     .            .            .           +
1.250E-02 -1.476E+01 .*      .            .            .           +
1.300E-02 -1.460E+01 . *     .            .            .           +
1.350E-02 -1.373E+01 .  *    .            .            .        +  .
1.400E-02 -1.254E+01 .   *   .            .            .     +     .
1.450E-02 -1.077E+01 .      *.            .            .+          .
1.500E-02 -8.726E+00 .       . *          .       +    .           .
1.550E-02 -6.293E+00 .       .    *       . +          .           .
1.600E-02 -3.684E+00 .       .        x   .            .           .
1.650E-02 -9.361E-01 .       .      +    *.            .           .
1.700E-02  1.875E+00 .       .      +     . *          .           .
1.750E-02  4.552E+00 .       .           +.    *       .           .
1.800E-02  7.170E+00 .       .            .   +    *   .           .
1.850E-02  9.401E+00 .       .            .         + *.           .
1.900E-02  1.146E+01 .       .            .            . *+        .
1.950E-02  1.293E+01 .       .            .            .   *  +    .
2.000E-02  1.414E+01 .       .            .            .     *    +.
2.050E-02  1.464E+01 .       .            .            .     *     +
2.100E-02  1.483E+01 .       .            .            .      *    +
2.150E-02  1.430E+01 .       .            .            .     *    +.
2.200E-02  1.344E+01 .       .            .            .    *   +  .
2.250E-02  1.195E+01 .       .            .            .  *+       .
2.300E-02  1.016E+01 .       .            .           +*           .
2.350E-02  7.917E+00 .       .            .     +   *  .           .
2.400E-02  5.460E+00 .       .            +      *     .           .
2.450E-02  2.809E+00 .       .      +     .  *         .           .
2.500E-02 -8.297E-04 .       +            *            .           .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

### 7.8.11 Mạch khuếch đại transistor BJT base chung (Common-base)

![](images/p107_1.png)

Phân tích này quét điện áp đầu vào (Vin) từ 0 đến 5 volt theo các bước 0.1 volt, rồi in ra điện áp giữa chân collector và chân emitter của transistor, v(2,3). Transistor (Q1) là loại NPN với Beta thuận bằng 50.

**Netlist:**

```
Common-base BJT amplifier
vsupply 1 0 dc 24
vin 0 4 dc
rc 1 2 800
re 3 4 100
q1 2 0 3 mod1
.model mod1 npn bf=50
.dc vin 0 5 0.1
.print dc v(2,3)
.plot dc v(2,3)
.end
```

**Đầu ra:**

```
vin           v(2,3)
0.000E+00     2.400E+01
1.000E-01     2.410E+01
2.000E-01     2.420E+01
3.000E-01     2.430E+01
4.000E-01     2.440E+01
5.000E-01     2.450E+01
6.000E-01     2.460E+01
7.000E-01     2.466E+01
8.000E-01     2.439E+01
9.000E-01     2.383E+01
1.000E+00     2.317E+01
1.100E+00     2.246E+01
1.200E+00     2.174E+01
1.300E+00     2.101E+01
1.400E+00     2.026E+01
1.500E+00     1.951E+01
1.600E+00     1.876E+01
1.700E+00     1.800E+01
1.800E+00     1.724E+01
1.900E+00     1.648E+01
2.000E+00     1.572E+01
2.100E+00     1.495E+01
2.200E+00     1.418E+01
2.300E+00     1.342E+01
2.400E+00     1.265E+01
2.500E+00     1.188E+01
2.600E+00     1.110E+01
2.700E+00     1.033E+01
2.800E+00     9.560E+00
2.900E+00     8.787E+00
3.000E+00     8.014E+00
3.100E+00     7.240E+00
3.200E+00     6.465E+00
3.300E+00     5.691E+00
3.400E+00     4.915E+00
3.500E+00     4.140E+00
3.600E+00     3.364E+00
3.700E+00     2.588E+00
3.800E+00     1.811E+00
3.900E+00     1.034E+00
4.000E+00     2.587E-01
4.100E+00     9.744E-02
4.200E+00     7.815E-02
4.300E+00     6.806E-02
4.400E+00     6.141E-02
4.500E+00     5.657E-02
4.600E+00     5.281E-02
4.700E+00     4.981E-02
4.800E+00     4.734E-02
4.900E+00     4.525E-02
5.000E+00     4.346E-02
vin        v(2,3) 0.000E+00    1.000E+01    2.000E+01     3.000E+01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  2.400E+01 .             .             .     *       .
1.000E-01  2.410E+01 .             .             .     *       .
2.000E-01  2.420E+01 .             .             .     *       .
3.000E-01  2.430E+01 .             .             .     *       .
4.000E-01  2.440E+01 .             .             .     *       .
5.000E-01  2.450E+01 .             .             .     *       .
6.000E-01  2.460E+01 .             .             .     *       .
7.000E-01  2.466E+01 .             .             .      *      .
8.000E-01  2.439E+01 .             .             .     *       .
9.000E-01  2.383E+01 .             .             .    *        .
1.000E+00  2.317E+01 .             .             .   *         .
1.100E+00  2.246E+01 .             .             .  *          .
1.200E+00  2.174E+01 .             .             . *           .
1.300E+00  2.101E+01 .             .             .*            .
1.400E+00  2.026E+01 .             .             *             .
1.500E+00  1.951E+01 .             .            *.             .
1.600E+00  1.876E+01 .             .           * .             .
1.700E+00  1.800E+01 .             .          *  .             .
1.800E+00  1.724E+01 .             .         *   .             .
1.900E+00  1.648E+01 .             .        *    .             .
2.000E+00  1.572E+01 .             .       *     .             .
2.100E+00  1.495E+01 .             .      *      .             .
2.200E+00  1.418E+01 .             .     *       .             .
2.300E+00  1.342E+01 .             .    *        .             .
2.400E+00  1.265E+01 .             .   *         .             .
2.500E+00  1.188E+01 .             .  *          .             .
2.600E+00  1.110E+01 .             . *           .             .
2.700E+00  1.033E+01 .             *             .             .
2.800E+00  9.560E+00 .            *.             .             .
2.900E+00  8.787E+00 .           * .             .             .
3.000E+00  8.014E+00 .          *  .             .             .
3.100E+00  7.240E+00 .         *   .             .             .
3.200E+00  6.465E+00 .        *    .             .             .
3.300E+00  5.691E+00 .       *     .             .             .
3.400E+00  4.915E+00 .      *      .             .             .
3.500E+00  4.140E+00 .     *       .             .             .
3.600E+00  3.364E+00 .    *        .             .             .
3.700E+00  2.588E+00 .   *         .             .             .
3.800E+00  1.811E+00 .  *          .             .             .
3.900E+00  1.034E+00 .*            .             .             .
4.000E+00  2.587E-01 *             .             .             .
4.100E+00  9.744E-02 *             .             .             .
4.200E+00  7.815E-02 *             .             .             .
4.300E+00  6.806E-02 *             .             .             .
4.400E+00  6.141E-02 *             .             .             .
4.500E+00  5.657E-02 *             .             .             .
4.600E+00  5.281E-02 *             .             .             .
4.700E+00  4.981E-02 *             .             .             .
4.800E+00  4.734E-02 *             .             .             .
4.900E+00  4.525E-02 *             .             .             .
5.000E+00  4.346E-02 *             .             .             .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

### 7.8.12 Mạch khuếch đại JFET source chung (Common-source) có tự phân cực (self-bias)

![](images/p110_1.png)

**Netlist:**

```
common source jfet amplifier
vin 1 0 sin(0 1 60 0 0)
vdd 3 0 dc 20
rdrain 3 2 10k
rsource 4 0 1k
j1 2 1 4 mod1
.model mod1 njf
.tran 1m 30m
.plot tran v(2,0) v(1,0)
.end
```

**Đầu ra:**

```
legend:
*: v(2)
+: v(1)
time      v(2)
(*)---------  1.400E+01    1.600E+01   1.800E+01  2.000E+01 2.200E+01
(+)--------- -1.000E+00   -5.000E-01   0.000E+00  5.000E-01 1.000E+00
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  1.708E+01 .           .     *    +          .           .
1.000E-03  1.609E+01 .           .*         .        + .           .
2.000E-03  1.516E+01 .       *   .          .          .  +        .
3.000E-03  1.448E+01 .  *        .          .          .        +  .
4.000E-03  1.419E+01 .*          .          .          .           +
5.000E-03  1.432E+01 . *         .          .          .          +.
6.000E-03  1.490E+01 .     *     .          .          .    +      .
7.000E-03  1.577E+01 .         * .          .         +.           .
8.000E-03  1.676E+01 .           .  *       .  +       .           .
9.000E-03  1.768E+01 .           .    +    *.          .           .
1.000E-02  1.841E+01 .         + .          . *        .           .
1.100E-02  1.890E+01 .   +       .          .    *     .           .
1.200E-02  1.912E+01 .+          .          .      *   .           .
1.300E-02  1.912E+01 .+          .          .      *   .           .
1.400E-02  1.890E+01 .   +       .          .    *     .           .
1.500E-02  1.842E+01 .         + .          . *        .           .
1.600E-02  1.768E+01 .           .    +    *.          .           .
1.700E-02  1.676E+01 .           .  *       .  +       .           .
1.800E-02  1.577E+01 .         * .          .         +.           .
1.900E-02  1.491E+01 .     *     .          .          .    +      .
2.000E-02  1.432E+01 . *         .          .          .          +.
2.100E-02  1.419E+01 .*          .          .          .           +
2.200E-02  1.449E+01 .  *        .          .          .        +  .
2.300E-02  1.516E+01 .       *   .          .          .  +        .
2.400E-02  1.609E+01 .           .*         .        + .           .
2.500E-02  1.708E+01 .           .     *    +          .           .
2.600E-02  1.796E+01 .           . +        *          .           .
2.700E-02  1.861E+01 .        +  .          .  *       .           .
2.800E-02  1.900E+01 .  +        .          .     *    .           .
2.900E-02  1.916E+01 +           .          .      *   .           .
3.000E-02  1.908E+01 .+          .          .      *   .           .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

### 7.8.13 Mạch op-amp đảo

![](images/p111_1.png)

Để mô phỏng một bộ khuếch đại thuật toán lý tưởng trong SPICE, ta dùng một nguồn điện áp phụ thuộc điện áp (voltage-dependent) làm bộ khuếch đại vi sai với hệ số khuếch đại cực cao. Card ”`e`” thiết lập nguồn điện áp phụ thuộc với bốn nút, 3 và 0 cho đầu ra điện áp, và 1 và 0 cho đầu vào điện áp. Không cần nguồn cấp cho nguồn điện áp phụ thuộc, khác với một bộ khuếch đại thuật toán thực. Hệ số khuếch đại điện áp trong trường hợp này được đặt ở 999,000. Nguồn điện áp đầu vào (V<sub>1</sub>) quét từ 0 đến 3.5 volt theo các bước 0.05 volt.

**Netlist:**

```
Inverting opamp
v1 2 0 dc
e 3 0 0 1 999k
r1 3 1 3.29k
r2 1 2 1.18k
.dc v1 0 3.5 0.05
.print dc v(3,0)
.end
```

**Đầu ra:**

```
v1            v(3)
0.000E+00     0.000E+00
5.000E-02    -1.394E-01
1.000E-01    -2.788E-01
1.500E-01    -4.182E-01
2.000E-01    -5.576E-01
2.500E-01    -6.970E-01
3.000E-01    -8.364E-01
3.500E-01    -9.758E-01
4.000E-01    -1.115E+00
4.500E-01    -1.255E+00
5.000E-01    -1.394E+00
5.500E-01    -1.533E+00
6.000E-01    -1.673E+00
6.500E-01    -1.812E+00
7.000E-01    -1.952E+00
7.500E-01    -2.091E+00
8.000E-01    -2.231E+00
8.500E-01    -2.370E+00
9.000E-01    -2.509E+00
9.500E-01    -2.649E+00
1.000E+00    -2.788E+00
1.050E+00    -2.928E+00
1.100E+00    -3.067E+00
1.150E+00    -3.206E+00
1.200E+00    -3.346E+00
1.250E+00    -3.485E+00
1.300E+00    -3.625E+00
1.350E+00    -3.764E+00
1.400E+00    -3.903E+00
1.450E+00    -4.043E+00
1.500E+00    -4.182E+00
1.550E+00    -4.322E+00
1.600E+00    -4.461E+00
1.650E+00    -4.600E+00
1.700E+00    -4.740E+00
1.750E+00    -4.879E+00
1.800E+00    -5.019E+00
1.850E+00    -5.158E+00
1.900E+00    -5.297E+00
1.950E+00    -5.437E+00
2.000E+00    -5.576E+00
2.050E+00    -5.716E+00
2.100E+00    -5.855E+00
2.150E+00    -5.994E+00
2.200E+00    -6.134E+00
2.250E+00    -6.273E+00
2.300E+00    -6.413E+00
2.350E+00    -6.552E+00
2.400E+00    -6.692E+00
2.450E+00    -6.831E+00
2.500E+00    -6.970E+00
2.550E+00    -7.110E+00
2.600E+00    -7.249E+00
2.650E+00    -7.389E+00
2.700E+00    -7.528E+00
2.750E+00    -7.667E+00
2.800E+00    -7.807E+00
2.850E+00    -7.946E+00
2.900E+00    -8.086E+00
2.950E+00    -8.225E+00
3.000E+00    -8.364E+00
3.050E+00    -8.504E+00
3.100E+00    -8.643E+00
3.150E+00    -8.783E+00
3.200E+00    -8.922E+00
3.250E+00    -9.061E+00
3.300E+00    -9.201E+00
3.350E+00    -9.340E+00
3.400E+00    -9.480E+00
3.450E+00    -9.619E+00
3.500E+00    -9.758E+00
```

### 7.8.14 Mạch op-amp không đảo

![](images/p114_1.png)

Một ví dụ khác về điểm kỳ quặc của SPICE: vì nguồn điện áp phụ thuộc ”`e`” không được coi là một tải đối với nguồn điện áp V<sub>1</sub>, SPICE hiểu rằng V<sub>1</sub> bị hở mạch (open-circuited) và sẽ từ chối phân tích nó. Cách sửa là nối R<sub>bogus</sub> song song với V<sub>1</sub> để làm tải DC. Vì được nối trực tiếp qua V<sub>1</sub>, điện trở của R<sub>bogus</sub> không quan trọng đối với hoạt động của mạch, nên 10 kΩ là được. Tôi quyết định hoàn toàn không quét điện áp đầu vào V<sub>1</sub> trong mạch này để giữ cho netlist và danh sách đầu ra đơn giản.

**Netlist:**

```
noninverting opamp
v1 2 0 dc 5
rbogus 2 0 10k
e 3 0 2 1 999k
r1 3 1 20k
r2 1 0 10k
.end
```

**Đầu ra:**

```
node     voltage   node     voltage   node    voltage
(  1)    5.0000    (  2)    5.0000    (  3)   15.0000
```

### 7.8.15 Bộ khuếch đại đo lường (instrumentation amplifier)

![](images/p115_1.png)

Hãy để ý các điện trở có điện trở rất cao (high-resistance) R<sub>bogus1</sub> và R<sub>bogus2</sub> trong netlist (không vẽ trong sơ đồ cho gọn) mắc qua mỗi nguồn điện áp đầu vào, để SPICE không nghĩ rằng V<sub>1</sub> và V<sub>2</sub> bị hở mạch (open-circuited), giống như trong các ví dụ mạch op-amp khác.

**Netlist:**

```
Instrumentation amplifier
v1 1 0
rbogus1 1 0 9e12
v2 4 0 dc 5
rbogus2 4 0 9e12
e1 3 0 1 2 999k
e2 6 0 4 5 999k
e3 9 0 8 7 999k
rload 9 0 10k
r1 2 3 10k
rgain 2 5 10k
r2 5 6 10k
r3 3 7 10k
r4 7 9 10k
r5 6 8 10k
r6 8 0 10k
.dc v1 0 10 1
.print dc v(9) v(3,6)
.end
```

**Đầu ra:**

```
v1            v(9)        v(3,6)
0.000E+00     1.500E+01  -1.500E+01
1.000E+00     1.200E+01  -1.200E+01
2.000E+00     9.000E+00  -9.000E+00
3.000E+00     6.000E+00  -6.000E+00
4.000E+00     3.000E+00  -3.000E+00
5.000E+00     9.955E-11  -9.956E-11
6.000E+00    -3.000E+00   3.000E+00
7.000E+00    -6.000E+00   6.000E+00
8.000E+00    -9.000E+00   9.000E+00
9.000E+00    -1.200E+01   1.200E+01
1.000E+01    -1.500E+01   1.500E+01
```

### 7.8.16 Mạch tích phân Op-amp với đầu vào sóng sin

![](images/p116_1.png)

**Netlist:**

```
Integrator with sinewave input
vin 1 0 sin (0 15 60 0 0)
r1 1 2 10k
c1 2 3 150u ic=0
e 3 0 0 2 999k
.tran 1m 30m uic
.plot tran v(1,0) v(3,0)
.end
```

**Đầu ra:**

```
legend:
*: v(1)
+: v(3)
time       v(1)
(*)-------- -2.000E+01    -1.000E+01     0.000E+00     1.000E+01
(+)-------- -6.000E-02    -4.000E-02    -2.000E-02     0.000E+00
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  6.536E-08 .        .             *             +       .
1.000E-03  5.516E+00 .        .             .       *    +.       .
2.000E-03  1.021E+01 .        .             .        +    *       .
3.000E-03  1.350E+01 .        .             .  +          .    *  .
4.000E-03  1.495E+01 .        .          +  .             .      *.
5.000E-03  1.418E+01 .        .   +         .             .     * .
6.000E-03  1.150E+01 .      + .             .             . *     .
7.000E-03  7.214E+00 . +      .             .         *   .       .
8.000E-03  1.867E+00 .+       .             .  *          .       .
9.000E-03 -3.709E+00 . +      .        *    .             .       .
1.000E-02 -8.805E+00 .   +    . *           .             .       .
1.100E-02 -1.259E+01 .    *   +             .             .       .
1.200E-02 -1.466E+01 . *      .     +       .             .       .
1.300E-02 -1.471E+01 . *      .            +.             .       .
1.400E-02 -1.259E+01 .    *   .             .    +        .       .
1.500E-02 -8.774E+00 .        . *           .         +   .       .
1.600E-02 -3.723E+00 .        .        *    .            +.       .
1.700E-02  1.870E+00 .        .             .  *          +       .
1.800E-02  7.188E+00 .        .             .         * + .       .
1.900E-02  1.154E+01 .        .             .      +      . *     .
2.000E-02  1.418E+01 .        .             .+            .     * .
2.100E-02  1.490E+01 .        .       +     .             .      *.
2.200E-02  1.355E+01 .        . +           .             .    *  .
2.300E-02  1.020E+01 .    +   .             .             *       .
2.400E-02  5.496E+00 . +      .             .       *     .       .
2.500E-02 -1.486E-03 .+       .             *             .       .
2.600E-02 -5.489E+00 . +      .     *       .             .       .
2.700E-02 -1.021E+01 .    +   *             .             .       .
2.800E-02 -1.355E+01 .   *    . +           .             .       .
2.900E-02 -1.488E+01 . *      .       +     .             .       .
3.000E-02 -1.427E+01 .  *     .             .+            .       .
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

### 7.8.17 Mạch tích phân Op-amp với đầu vào sóng vuông

![](images/p118_1.png)

**Netlist:**

```
Integrator with squarewave input
vin 1 0 pulse (-1 1 0 0 0 10m 20m)
r1 1 2 1k
c1 2 3 150u ic=0
e 3 0 0 2 999k
.tran 1m 50m uic
.plot tran v(1,0) v(3,0)
.end
```

**Đầu ra:**

```
legend:
*: v(1)
+: v(3)
time       v(1)
(*)-------- -1.000E+00   -5.000E-01     0.000E+00  5.000E-01  1.000E+00
(+)-------- -1.000E-01   -5.000E-02     0.000E+00  5.000E-02  1.000E-01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00 -1.000E+00 *         .             +           .         .
1.000E-03  1.000E+00 .         .             +           .         *
2.000E-03  1.000E+00 .         .           + .           .         *
3.000E-03  1.000E+00 .         .         +   .           .         *
4.000E-03  1.000E+00 .         .       +     .           .         *
5.000E-03  1.000E+00 .         .      +      .           .         *
6.000E-03  1.000E+00 .         .    +        .           .         *
7.000E-03  1.000E+00 .         .  +          .           .         *
8.000E-03  1.000E+00 .         .+            .           .         *
9.000E-03  1.000E+00 .        +.             .           .         *
1.000E-02  1.000E+00 .      +  .             .           .         *
1.100E-02  1.000E+00 .    +    .             .           .         *
1.200E-02 -1.000E+00 *    +    .             .           .         .
1.300E-02 -1.000E+00 *      +  .             .           .         .
1.400E-02 -1.000E+00 *        +.             .           .         .
1.500E-02 -1.000E+00 *         .+            .           .         .
1.600E-02 -1.000E+00 *         .  +          .           .         .
1.700E-02 -1.000E+00 *         .    +        .           .         .
1.800E-02 -1.000E+00 *         .      +      .           .         .
1.900E-02 -1.000E+00 *         .       +     .           .         .
2.000E-02 -1.000E+00 *         .         +   .           .         .
2.100E-02  1.000E+00 .         .         +   .           .         *
2.200E-02  1.000E+00 .         .       +     .           .         *
2.300E-02  1.000E+00 .         .      +      .           .         *
2.400E-02  1.000E+00 .         .    +        .           .         *
2.500E-02  1.000E+00 .         .  +          .           .         *
2.600E-02  1.000E+00 .         .+            .           .         *
2.700E-02  1.000E+00 .        +.             .           .         *
2.800E-02  1.000E+00 .      +  .             .           .         *
2.900E-02  1.000E+00 .    +    .             .           .         *
3.000E-02  1.000E+00 .  +      .             .           .         *
3.100E-02  1.000E+00 . +       .             .           .         *
3.200E-02 -1.000E+00 * +       .             .           .         .
3.300E-02 -1.000E+00 *  +      .             .           .         .
3.400E-02 -1.000E+00 *    +    .             .           .         .
3.500E-02 -1.000E+00 *      +  .             .           .         .
3.600E-02 -1.000E+00 *        +.             .           .         .
3.700E-02 -1.000E+00 *         .+            .           .         .
3.800E-02 -1.000E+00 *         .  +          .           .         .
3.900E-02 -1.000E+00 *         .    +        .           .         .
4.000E-02 -1.000E+00 *         .      +      .           .         .
4.100E-02  1.000E+00 .         .      +      .           .         *
4.200E-02  1.000E+00 .         .    +        .           .         *
4.300E-02  1.000E+00 .         .  +          .           .         *
4.400E-02  1.000E+00 .         .+            .           .         *
4.500E-02  1.000E+00 .        +.             .           .         *
4.600E-02  1.000E+00 .      +  .             .           .         *
4.700E-02  1.000E+00 .    +    .             .           .         *
4.800E-02  1.000E+00 .  +      .             .           .         *
4.900E-02  1.000E+00 . +       .             .           .         *
5.000E-02  1.000E+00 +         .             .           .         *
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```
