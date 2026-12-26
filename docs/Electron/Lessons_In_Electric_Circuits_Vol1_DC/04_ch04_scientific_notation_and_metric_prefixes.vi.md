# Chương 4: KÝ HIỆU KHOA HỌC VÀ TIỀN TỐ METRIC

## 4.1 Ký hiệu khoa học

Trong nhiều ngành khoa học và kỹ thuật, ta phải xử lý những đại lượng số rất lớn và rất nhỏ. Một số đại lượng có độ lớn đến mức khó tưởng tượng (mind-boggling), hoặc cực nhỏ hoặc cực lớn. Lấy ví dụ khối lượng của một proton, một trong các hạt cấu thành hạt nhân nguyên tử:

Khối lượng proton = 0.00000000000000000000000167 gram

Hoặc, hãy xét số electron đi qua một điểm trong mạch mỗi giây với dòng điện ổn định 1 amp:

1 amp = 6,250,000,000,000,000,000 electron mỗi giây

Nhiều số không quá, phải không? Hiển nhiên, việc phải xử lý quá nhiều chữ số không trong những con số như thế này có thể khá rối rắm, ngay cả khi có máy tính bỏ túi và máy tính hỗ trợ.

Hãy để ý hai con số đó và sự thưa thớt tương đối của các chữ số khác không (non-zero) trong chúng. Với khối lượng proton, tất cả những gì ta có là ”167” đứng sau dấu thập phân và 23 số không. Với số electron mỗi giây trong 1 amp, ta có ”625” theo sau là 16 số không. Ta gọi dải các chữ số khác không (non-zero) (từ chữ số đầu tới chữ số cuối), cộng với bất kỳ chữ số không nào *không* chỉ dùng để giữ chỗ, là các ”chữ số có nghĩa” (”significant digits”) của một số.

Các chữ số có nghĩa trong một phép đo thực tế (real-world) thường phản ánh độ chính xác của phép đo đó. Ví dụ, nếu ta nói một chiếc ô tô nặng 3,000 pound, có lẽ ta không có ý rằng chiếc xe đó nặng *đúng* 3,000 pound, mà là ta đã làm tròn khối lượng của nó tới một giá trị tiện nói và tiện nhớ hơn. Con số làm tròn 3,000 đó chỉ có một chữ số có nghĩa: chữ ”3” ở đầu – các số không chỉ đóng vai trò giữ chỗ. Tuy nhiên, nếu ta nói chiếc xe nặng 3,005 pound, việc khối lượng không được làm tròn tới hàng nghìn pound gần nhất cho ta biết rằng hai số không ở giữa không chỉ là giữ chỗ, mà cả bốn chữ số của số ”3,005” đều có nghĩa đối với độ chính xác mà nó biểu diễn. Do đó, số ”3,005” được nói là có *bốn* chữ số có nghĩa.

Tương tự, những con số có nhiều chữ số không không nhất thiết biểu diễn một đại lượng thực tế (real-world) chính xác tới tận dấu thập phân. Khi biết là như vậy, có thể viết con số đó theo một kiểu ”viết tắt” toán học để dễ xử lý hơn. Kiểu ”viết tắt” này được gọi là *ký hiệu khoa học* (scientific notation).

Với ký hiệu khoa học, một số được viết bằng cách biểu diễn các chữ số có nghĩa của nó thành một đại lượng nằm giữa 1 và 10 (hoặc -1 và -10, với số âm), và các số không ”giữ chỗ” được tính bằng một thừa số luỹ thừa của mười (power-of-ten). Ví dụ:

1 amp = 6,250,000,000,000,000,000 electron mỗi giây

*. . . có thể được biểu diễn thành . . .*

1 amp = 6.25 x 10<sup>18</sup> electron mỗi giây

10 mũ 18 (10<sup>18</sup>) nghĩa là 10 nhân với chính nó 18 lần, hay một chữ ”1” theo sau là 18 số không. Nhân với 6.25, nó trông như ”625” theo sau là 16 số không (lấy 6.25 và dời dấu thập phân 18 chỗ sang phải). Ưu điểm của ký hiệu khoa học là hiển nhiên: con số không còn cồng kềnh khi viết ra giấy, và các chữ số có nghĩa dễ nhận ra.

Nhưng còn những số rất nhỏ, như khối lượng proton tính bằng gram thì sao? Ta vẫn có thể dùng ký hiệu khoa học, chỉ khác là dùng luỹ thừa của mười (power-of-ten) âm thay vì dương, để dời dấu thập phân sang trái thay vì sang phải:

Khối lượng proton = 0.00000000000000000000000167 gram

. . . có thể được biểu diễn thành . . .

Khối lượng proton = 1.67 x 10<sup>−24</sup> gram

10 mũ -24 (10<sup>−24</sup>) nghĩa là nghịch đảo (1/x) của 10 nhân với chính nó 24 lần, hay một chữ ”1” đứng sau dấu thập phân và 23 số không. Nhân với 1.67, nó trông như ”167” đứng sau dấu thập phân và 23 số không. Cũng như trường hợp số rất lớn, con người xử lý kiểu ký hiệu ”viết tắt” này dễ hơn nhiều. Như trường hợp trước, các chữ số có nghĩa trong đại lượng này được thể hiện rõ ràng.

Vì các chữ số có nghĩa được biểu diễn ”riêng”, tách khỏi thừa số luỹ thừa của mười (power-of-ten), có thể dễ dàng thể hiện mức độ chính xác ngay cả khi con số trông tròn. Lấy ví dụ chiếc xe 3,000 pound, ta có thể biểu diễn con số làm tròn 3,000 bằng ký hiệu khoa học như sau:

khối lượng xe = 3 x 10<sup>3</sup> pound

Nếu chiếc xe thực sự nặng 3,005 pound (chính xác tới pound gần nhất) và ta muốn có thể biểu diễn toàn bộ độ chính xác của phép đo đó, con số theo ký hiệu khoa học có thể viết như sau:

khối lượng xe = 3.005 x 10<sup>3</sup> pound

Tuy nhiên, nếu chiếc xe thực sự nặng đúng 3,000 pound (chính xác tới pound gần nhất) thì sao? Nếu ta viết khối lượng của nó ở dạng ”bình thường” (3,000 lbs), sẽ không nhất thiết rõ ràng rằng con số này quả thực chính xác tới pound gần nhất chứ không chỉ được làm tròn tới hàng nghìn pound gần nhất, hay tới hàng trăm pound gần nhất, hay tới hàng chục pound gần nhất. Ngược lại, ký hiệu khoa học cho phép ta thể hiện rằng cả bốn chữ số đều có nghĩa mà không gây hiểu lầm:

khối lượng xe = 3.000 x 10<sup>3</sup> pound

Vì chẳng có lý do gì để thêm các số không thừa vào bên phải dấu thập phân (các số không giữ chỗ là không cần thiết với ký hiệu khoa học), ta biết các số không đó *phải* có nghĩa đối với độ chính xác của con số.

## 4.2 Số học với ký hiệu khoa học

Lợi ích của ký hiệu khoa học không dừng lại ở chỗ dễ viết và thể hiện được độ chính xác. Kiểu ký hiệu này cũng rất thích hợp cho các bài toán nhân và chia. Giả sử ta muốn biết có bao nhiêu electron chảy qua một điểm trong một mạch có dòng điện 1 amp trong 25 giây. Nếu ta biết số electron mỗi giây trong mạch (mà ta biết), thì tất cả những gì cần làm là nhân đại lượng đó với số giây (25) để có câu trả lời là tổng số electron:

(6,250,000,000,000,000,000 electron mỗi giây) x (25 giây) = 156,250,000,000,000,000,000 electron đi qua trong 25 giây

Dùng ký hiệu khoa học, ta có thể viết bài toán như sau:

(6.25 x 10<sup>18</sup> electron mỗi giây) x (25 giây)

Nếu ta lấy ”6.25” nhân với 25, ta được 156.25. Vậy, câu trả lời có thể viết là:

156.25 x 10<sup>18</sup> electron

Tuy nhiên, nếu muốn giữ đúng quy ước chuẩn của ký hiệu khoa học, ta phải biểu diễn các chữ số có nghĩa thành một số nằm giữa 1 và 10. Trong trường hợp này, ta sẽ nói ”1.5625” nhân với một luỹ thừa của mười (power-of-ten) nào đó. Để có 1.5625 từ 156.25, ta phải dời dấu thập phân hai chỗ sang trái. Để bù lại mà không làm thay đổi giá trị của số, ta phải tăng số mũ lên hai nấc (10 mũ 20 thay vì 10 mũ 18):

1.5625 x 10<sup>20</sup> electron

Nếu ta muốn xem có bao nhiêu electron đi qua trong 3,600 giây (1 giờ) thì sao? Để công việc dễ hơn, ta cũng có thể viết thời gian bằng ký hiệu khoa học:

(6.25 x 10<sup>18</sup> electron mỗi giây) x (3.6 x 10<sup>3</sup> giây)

Để nhân, ta phải lấy hai bộ chữ số có nghĩa (6.25 và 3.6) nhân với nhau; và ta cần lấy hai luỹ thừa của mười (powers-of-ten) nhân với nhau. Lấy 6.25 nhân 3.6, ta được 22.5. Lấy 10<sup>18</sup> nhân 10<sup>3</sup>, ta được 10<sup>21</sup> (số mũ của các luỹ thừa cùng cơ số thì cộng lại). Vậy, câu trả lời là:

22.5 x 10<sup>21</sup> electron

. . . hay đúng chuẩn hơn . . .

2.25 x 10<sup>22</sup> electron

Để minh hoạ phép chia với ký hiệu khoa học, ta có thể tính ”ngược” bài toán vừa rồi để tìm xem mất bao lâu để ngần ấy electron đi qua ở dòng điện 1 amp:

(2.25 x 10<sup>22</sup> electron) / (6.25 x 10<sup>18</sup> electron mỗi giây)

Cũng như phép nhân, ta có thể xử lý các chữ số có nghĩa và các luỹ thừa của mười (powers-of-ten) ở các bước riêng (hãy nhớ rằng khi chia các luỹ thừa của mười (powers-of-ten) thì trừ các số mũ):

(2.25 / 6.25) x (10<sup>22</sup> / 10<sup>18</sup>)

Và câu trả lời là: 0.36 x 10<sup>4</sup>, hay 3.6 x 10<sup>3</sup>, giây. Bạn có thể thấy ta đã đi tới cùng một lượng thời gian (3600 giây). Giờ, có thể bạn đang thắc mắc tất cả những việc này để làm gì khi ta đã có máy tính điện tử có thể tự động làm toán. À, hồi các nhà khoa học và kỹ sư còn dùng các máy tính analog ”thước loga” (”slide rule”), những kỹ thuật này là không thể thiếu. Phần số học ”khó” (xử lý các chữ số có nghĩa) được thực hiện bằng thước loga, còn các luỹ thừa của mười (powers-of-ten) có thể tính mà không cần trợ giúp gì, vì chúng chẳng qua chỉ là phép cộng và trừ đơn giản.

- **ÔN TẬP:**
- Các chữ số có nghĩa biểu thị độ chính xác thực tế (real-world) của một số.
- Ký hiệu khoa học là một phương pháp ”viết tắt” để biểu diễn những số rất lớn và rất nhỏ ở dạng dễ xử lý (easily-handled).
- Khi nhân hai số viết bằng ký hiệu khoa học, bạn có thể nhân hai con số chữ số có nghĩa và tìm luỹ thừa của mười (power-of-ten) bằng cách cộng các số mũ.
- Khi chia hai số viết bằng ký hiệu khoa học, bạn có thể chia hai con số chữ số có nghĩa và tìm luỹ thừa của mười (power-of-ten) bằng cách trừ các số mũ.

## 4.3 Ký hiệu metric

Hệ metric, ngoài việc là một tập hợp các đơn vị đo cho đủ loại đại lượng vật lý, còn được xây dựng xoay quanh khái niệm ký hiệu khoa học. Khác biệt chính là các luỹ thừa của mười (powers-of-ten) được biểu diễn bằng các tiền tố chữ cái thay vì bằng các luỹ thừa của mười (powers-of-ten) viết ra đầy đủ. Trục số sau cho thấy một số tiền tố thông dụng hơn và các luỹ thừa của mười (powers-of-ten) tương ứng:

![](images/p133_1.png)

Nhìn vào thang này, ta có thể thấy 2.5 Gigabyte nghĩa là 2.5 x 10<sup>9</sup> byte, hay 2.5 tỷ byte. Tương tự, 3.21 picoamp nghĩa là 3.21 x 10<sup>−12</sup> amp, hay 3.21 phần nghìn tỷ của một amp.

Còn có các tiền tố metric khác để ký hiệu các luỹ thừa của mười cho các thừa số cực nhỏ và cực lớn. Ở đầu cực nhỏ của dải, *femto* (f) = 10<sup>−15</sup>, *atto* (a) = 10<sup>−18</sup>, *zepto* (z) = 10<sup>−21</sup>, và *yocto* (y) = 10<sup>−24</sup>. Ở đầu cực lớn của dải, *Peta* (P) = 10<sup>15</sup>, *Exa* (E) = 10<sup>18</sup>, *Zetta* (Z) = 10<sup>21</sup>, và *Yotta* (Y) = 10<sup>24</sup>.

Vì các tiền tố chính trong hệ metric chỉ các luỹ thừa của 10 là bội số của 3 (từ ”kilo” trở lên, và từ ”milli” trở xuống), ký hiệu metric khác ký hiệu khoa học thông thường ở chỗ các chữ số có nghĩa có thể nằm bất kỳ đâu giữa 1 và 1000, tuỳ theo tiền tố được chọn. Ví dụ, nếu một mẫu thí nghiệm nặng 0.000267 gram, ký hiệu khoa học và ký hiệu metric sẽ biểu diễn nó khác nhau:

2.67 x 10<sup>−4</sup> gram (ký hiệu khoa học)

267 µgram (ký hiệu metric)

Cùng con số đó cũng có thể biểu diễn là 0.267 milligram (0.267 mg), dù thường thấy hơn là các chữ số có nghĩa được biểu diễn thành một con số lớn hơn 1.

Trong những năm gần đây, một kiểu ký hiệu metric mới cho các đại lượng điện đã xuất hiện, nhằm tránh dùng dấu thập phân. Vì dấu thập phân (”.”) dễ bị đọc nhầm và/hoặc bị ”mất” do chất lượng in kém, các đại lượng như 4.7 k có thể bị nhầm thành 47 k. Ký hiệu mới thay dấu thập phân bằng ký tự tiền tố metric, nên ”4.7 k” được in thành ”4k7”. Con số cuối cùng của ví dụ trước, ”0.267 m”, sẽ được biểu diễn theo ký hiệu mới là ”0m267”.

- **ÔN TẬP:**
- Hệ ký hiệu metric dùng các tiền tố chữ cái để biểu diễn một số luỹ thừa của mười (powers-of-ten) nhất định thay cho ký hiệu khoa học dài dòng hơn.

## 4.4 Chuyển đổi tiền tố metric

Để biểu diễn một đại lượng bằng một tiền tố metric khác với tiền tố ban đầu, tất cả những gì cần làm là dời dấu thập phân sang phải hoặc sang trái tuỳ theo cần thiết. Hãy để ý rằng ”trục số” tiền tố metric ở mục trước được sắp xếp từ lớn tới nhỏ, từ trái sang phải. Cách sắp xếp này được chọn có chủ ý để dễ nhớ bạn cần dời dấu thập phân theo hướng nào cho một phép chuyển đổi bất kỳ.

Bài toán ví dụ: biểu diễn 0.000023 amp theo microamp.

0.000023 amp (không có tiền tố, chỉ là đơn vị amp thuần)

Từ UNITS tới micro trên trục số là 6 chỗ (luỹ thừa của mười) sang phải, nên ta cần dời dấu thập phân 6 chỗ sang phải:

0.000023 amp = 23. , tức 23 microamp (µA)

Bài toán ví dụ: biểu diễn 304,212 volt theo kilovolt.

304,212 volt (không có tiền tố, chỉ là đơn vị volt thuần)

Từ vị trí *(none)* (không có tiền tố) tới vị trí *kilo* trên trục số là 3 chỗ (luỹ thừa của mười) sang trái, nên ta cần dời dấu thập phân 3 chỗ sang trái:

304,212. = 304.212 kilovolt (kV)

Bài toán ví dụ: biểu diễn 50.3 Mega-ohms theo milli-ohms.

50.3 M ohm (mega = 10<sup>6</sup>)

Từ mega tới milli là 9 chỗ (luỹ thừa của mười) sang phải (từ 10 mũ 6 tới 10 mũ -3), nên ta cần dời dấu thập phân 9 chỗ sang phải:

50.3 M ohm = 50,300,000,000 milli-ohms (mΩ)

- **ÔN TẬP:**
- Hãy theo trục số tiền tố metric để biết cần dời dấu thập phân theo hướng nào khi chuyển đổi.
- Một số không có dấu thập phân hiển thị thì có một dấu thập phân ngầm định ngay bên phải chữ số tận cùng bên phải (tức là với số 436, dấu thập phân ở bên phải chữ số 6, như thế này: 436.)

## 4.5 Dùng máy tính cầm tay

Để nhập các số viết bằng ký hiệu khoa học vào máy tính cầm tay, thường có một nút ghi ”E” hoặc ”EE” dùng để nhập đúng luỹ thừa của mười. Ví dụ, để nhập khối lượng proton tính bằng gram (1.67 x 10<sup>−24</sup> gram) vào máy tính cầm tay, tôi sẽ bấm các phím sau:

```
[1]  [.]  [6]  [7]  [EE]  [2]  [4]  [+/-]
```

Phím [+/-] đổi dấu của số mũ (24) thành -24. Một số máy tính cho phép dùng phím trừ [-] để làm việc này, nhưng tôi thích phím ”đổi dấu” [+/-] hơn vì nó nhất quán hơn với cách dùng phím đó trong các ngữ cảnh khác.

Nếu muốn nhập một số âm bằng ký hiệu khoa học vào máy tính cầm tay, tôi sẽ phải cẩn thận với cách dùng phím [+/-], kẻo đổi dấu số mũ chứ không phải giá trị chữ số có nghĩa. Hãy chú ý ví dụ này:

Số cần nhập: -3.221 x 10<sup>−15</sup>:

```
[3]  [.]  [2]  [2]  [1]  [+/-]  [EE]  [1]  [5]  [+/-]
```

Lần bấm [+/-] thứ nhất đổi giá trị nhập từ 3.221 thành -3.221; lần bấm [+/-] thứ hai đổi số mũ từ 15 thành -15.

Hiển thị ký hiệu metric và ký hiệu khoa học trên máy tính cầm tay lại là chuyện khác. Việc này đòi hỏi đổi tuỳ chọn hiển thị từ chế độ dấu thập phân ”cố định” (”fixed”) bình thường sang chế độ ”khoa học” (”scientific”) hoặc ”kỹ thuật” (”engineering”). Sách hướng dẫn máy tính sẽ cho bạn biết cách đặt từng chế độ hiển thị.

Các chế độ hiển thị này cho máy tính biết cách biểu diễn một số bất kỳ trên màn hiển thị số. Giá trị thực của số hoàn toàn không bị ảnh hưởng bởi việc chọn chế độ hiển thị – chỉ là cách con số hiện ra với người dùng máy tính. Tương tự, cách nhập số vào máy tính cũng không thay đổi theo các chế độ hiển thị khác nhau. Luỹ thừa của mười thường được biểu diễn bằng một cặp chữ số ở góc trên bên phải (upper-right hand) của màn hình, và chỉ hiện ra ở chế độ ”scientific” và ”engineering”.

Khác biệt giữa chế độ hiển thị ”scientific” và ”engineering” chính là khác biệt giữa ký hiệu khoa học và ký hiệu metric. Ở chế độ ”scientific”, phần hiển thị luỹ thừa của mười (power-of-ten) được đặt sao cho số chính trên màn hình luôn là một giá trị nằm giữa 1 và 10 (hoặc -1 và -10 với số âm). Ở chế độ ”engineering”, các luỹ thừa của mười (powers-of-ten) được đặt để hiển thị theo bội số của 3, để biểu diễn các tiền tố metric chính. Người dùng chỉ cần thuộc vài tổ hợp tiền tố/số mũ, và máy tính của họ sẽ ”nói” bằng metric!

```
POWER       METRIC PREFIX
-----       -------------
12 ......... Tera  (T)
9 .......... Giga  (G)
6 .......... Mega  (M)
3 .......... Kilo  (k)
0 .......... UNITS (plain)
-3 ......... milli (m)
-6 ......... micro (u)
-9 ......... nano  (n)
-12 ........ pico  (p)
```

- **ÔN TẬP:**
- Dùng phím [EE] để nhập luỹ thừa của mười.
- Dùng chế độ ”scientific” hoặc ”engineering” để hiển thị luỹ thừa của mười, lần lượt theo ký hiệu khoa học hoặc ký hiệu metric.

## 4.6 Ký hiệu khoa học trong SPICE

Chương trình máy tính mô phỏng mạch SPICE dùng ký hiệu khoa học để hiển thị thông tin đầu ra, và có thể hiểu cả ký hiệu khoa học lẫn tiền tố metric trong các file mô tả mạch. Để có thể hiểu được các phân tích SPICE xuyên suốt cuốn sách này, bạn phải hiểu được ký hiệu dùng để biểu diễn các biến điện áp, dòng điện, v.v. trong chương trình.

Hãy bắt đầu với một mạch rất đơn giản gồm một nguồn điện áp (một pin) và một resistor:

![](images/p136_1.png)

Để mô phỏng mạch này bằng SPICE, trước tiên ta phải gán số node cho mọi điểm riêng biệt trong mạch, rồi liệt kê các linh kiện cùng số node tương ứng để máy tính biết linh kiện nào được nối với linh kiện nào, và nối thế nào. Với một mạch đơn giản cỡ này, dùng SPICE có vẻ như dao mổ trâu giết gà, nhưng nó phục vụ mục đích minh hoạ cách dùng ký hiệu khoa học trong thực tế:

![](images/p137_1.png)

Gõ ra một file mô tả mạch, hay *netlist*, cho mạch này, ta được:

```
simple circuit
v1 1 0 dc 24
r1 1 0 5
.end
```

Dòng ”`v1 1 0 dc 24`” mô tả pin, đặt giữa node 1 và 0, với điện áp DC 24 volt. Dòng ”`r1 1 0 5`” mô tả resistor 5 Ω đặt giữa node 1 và 0.

Dùng máy tính chạy phân tích SPICE trên file mô tả mạch này, ta được kết quả sau:

```
node   voltage
(  1)   24.0000

voltage source currents
name       current
v1       -4.800E+00
total power dissipation   1.15E+02  watts
```

SPICE cho ta biết điện áp ”tại” node số 1 (thực ra, điều này nghĩa là điện áp giữa node 1 và 0, node 0 là điểm tham chiếu mặc định cho mọi phép đo điện áp) bằng 24 volt. Dòng điện qua pin ”v1” được hiển thị là -4.800E+00 amp. Đây là cách SPICE biểu thị ký hiệu khoa học. Điều nó thực sự muốn nói là ”-4.800 x 10<sup>0</sup> amp,” hay đơn giản là -4.800 amp. Giá trị âm của dòng điện ở đây là do một đặc điểm kỳ quặc của SPICE và không cho biết điều gì đáng kể về chính mạch. ”Tổng power tiêu tán” (”total power dissipation”) được cho là 1.15E+02 watt, nghĩa là ”1.15 x 10<sup>2</sup> watt,” hay 115 watt.

Hãy sửa mạch ví dụ để nó có một resistor 5 kΩ (5 kilo-ohm, hay 5,000 ohm) thay vì resistor 5 Ω và xem điều gì xảy ra.

![](images/p137_2.png)

Lại là file mô tả mạch của ta, hay ”netlist”:

```
simple circuit
v1 1 0 dc 24
r1 1 0 5k
.end
```

Chữ ”k” theo sau số 5 trên dòng của resistor cho SPICE biết đó là giá trị 5 kΩ, không phải 5 Ω. Hãy xem ta được kết quả gì khi chạy nó qua máy tính:

```
node   voltage
(  1)   24.0000

voltage source currents
name       current
v1        -4.800E-03
total power dissipation   1.15E-01  watts
```

Tất nhiên, điện áp pin không thay đổi so với lần mô phỏng đầu: nó vẫn là 24 volt. Ngược lại, dòng điện trong mạch lần này nhỏ hơn nhiều vì ta đã làm resistor có giá trị lớn hơn, khiến electron khó chảy hơn. SPICE cho ta biết dòng điện lần này bằng -4.800E-03 amp, hay -4.800 x 10<sup>−3</sup> amp. Điều này tương đương với việc lấy số -4.8 và dời dấu thập phân ba chỗ sang trái.

Tất nhiên, nếu ta nhận ra rằng 10<sup>−3</sup> giống với tiền tố metric ”milli”, ta có thể viết con số thành -4.8 milliamp, hay -4.8 mA.

Nhìn vào ”tổng power tiêu tán” (”total power dissipation”) mà SPICE cho ở lần mô phỏng thứ hai này, ta thấy nó là 1.15E-01 watt, hay 1.15 x 10<sup>−1</sup> watt. Số mũ -1 tương ứng với tiền tố metric ”deci”, nhưng nói chung trong điện tử ta giới hạn việc dùng tiền tố metric ở những tiền tố gắn với các luỹ thừa của mười là bội số của ba (mười mũ . . . -12, -9, -6, -3, 3, 6, 9, 12, v.v.). Vì vậy, nếu muốn theo quy ước này, ta phải biểu diễn con số power tiêu tán này là 0.115 watt hay 115 milliwatt (115 mW) thay vì 1.15 deciwatt (1.15 dW).

Có lẽ cách dễ nhất để chuyển một con số từ ký hiệu khoa học sang tiền tố metric thông dụng là dùng máy tính khoa học đặt ở chế độ hiển thị ”engineering” hoặc ”metric”. Chỉ cần đặt máy tính ở chế độ hiển thị đó, gõ bất kỳ con số ký hiệu khoa học nào vào bằng các phím đúng (xem sách hướng dẫn sử dụng), nhấn phím ”bằng” (”equals”) hoặc ”enter”, và nó sẽ hiển thị cùng con số đó theo ký hiệu engineering/metric.

Một lần nữa, tôi sẽ dùng SPICE làm phương pháp minh hoạ các khái niệm về mạch xuyên suốt cuốn sách này. Vì vậy, hiểu ký hiệu khoa học là có lợi nhất cho bạn để có thể dễ dàng hiểu định dạng dữ liệu đầu ra của nó.

## 4.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
